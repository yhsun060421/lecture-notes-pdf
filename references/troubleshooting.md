# 故障排查

按"症状 → 判据 → 处置"组织。这些都是真实踩过的坑。

---

## 一、下载

### 视频文件大小正确但内容空洞

**症状**：`ls` 显示 885 MB，`ffprobe` 报 `moov atom not found`，播放器打不开或只能播开头几秒。

**判据**：抽文件中间 1 MB 看非零字节占比：

```powershell
python -c "f=open(r'<文件>','rb');f.seek(<size>//2);d=f.read(1048576);print(round(sum(b!=0 for b in d)/len(d),3))"
```

占比远低于 1 就确认是空洞文件。

**根因**：用 `f.truncate(total)` 预分配后单线程顺序写，中途异常但文件大小已经是最终值，看起来"下完了"。

**处置**：删掉，把直链重新粘贴进 Motrix 重下（8 连接）。不要试图修补空洞文件。只有 Motrix 不可用且用户明确同意时，才用 `scripts/download_chunked.py`（8 MB 分块 + 每块独立 Range + 状态文件，输出 `ALL_OK` 才算成功）。

### 不支持 Range

**症状**：`curl -sI -H "Range: bytes=0-1"` 返回 `200` 而不是 `206`，响应头没有 `Content-Range`。

**处置**：只能单线程下载。在 Motrix 里把该任务的连接数设为 1（或直接用 `curl -C -` 断点续传），不要开 8 连接——服务器会忽略 Range，实际仍按单线程跑。

### aria2 任务一直 `active` 但不增长

**判据**：`aria2.tellStatus` 里 `connections` 为 0 且 `errorCode` 有值（常见 22 = HTTP 响应头异常，可能签名过期）。

**处置**：重新取直链（签名通常几小时过期），删旧任务重建。

### Motrix 粘贴链接后没反应

**判据**：Motrix「正在下载」里没有新任务，或任务瞬间变成「已停止」。

**处置**：
- 确认粘贴的是**完整直链**（含 `?auth_key=...`），不要少了 query；
- 确认链接没有过期（重新从播放页取一次）；
- 链接里有 `&` 时，图形界面直接粘贴没问题，走 PowerShell 时要用引号包住；
- 若 Motrix 开了「剪贴板监控」，关掉再手动新建任务，避免重复弹窗。

### Motrix 速度上不去

**判据**：`aria2.tellStatus` 里 `connections < 8` 或 `downloadSpeed` 长期低于 1 MB/s。

**处置**：
- 源站不支持 Range 时多连接无效，改单连接（见上一条）；
- 检查是否被本机其他下载占满带宽；
- 换 `min-split-size` 为 `8M`、`split` 为 `8`，不要开 16 以上，源站常限单 IP 连接数。

---

## 二、转写

### 转写结果只覆盖课程的后半段

**症状**：音频时长明明 1:50:00，听悟返回的稿子第一句却从 `55:02` 开始，前 55 分钟一句话没有。

**根因**：ECNU 播放页每个小节渲染**两个 `<video>`（双机位）**，其中**一路的音轨全程静音**。
按 `performance.getEntriesByType("resource")` 取"第一个 mp4"或"最长的那路"都可能抽到静音轨。

**判据**：抽音频前先分段验音量，任何一段低于 -60 dB 就是静音轨：

```bash
for s in 0 1800 3300 5400; do
  ffmpeg -ss $s -t 120 -i "$AUDIO" -af volumedetect -f null - 2>&1 | grep mean_volume
done
```

**处置**：回到播放页，用 `video.currentSrc` 取**另一路**的直链，经 Motrix 下载后单独抽音频，
与已有片段用 `ffmpeg -f concat -safe 0 -c copy` 拼接。拼接后必须再跑一遍上面的分段验音量，
每段都在 -30 dB 上下才算可用。**不要**拿半份稿去生成讲义——模型不会报错，只会默默少讲一半。

### 点「上传音视频」没有文件选择框

**根因**：听悟的上传是一个三步 UI，不是直接弹选择器。

**处置**：必须依次点「上传音视频」→「上传本地音视频文件」→「点击 / 拖拽」。第三步才触发隐藏的 `input[type=file]`。用 `scripts/js/tingwu_upload.js`。

### 点「上传音视频」时 `locator.click` 一直超时

**症状**：`Timeout 10000ms exceeded`，调用日志停在 `click action done` → `waiting for scheduled navigations to finish`，
但弹窗其实已经开出来了；后续步骤全乱套（第二次点在「导入阿里云盘文件」上，弹出来的是 `about:blank` 之类的无关面板）。

**根因**：听悟的首页点击会挂起一个永不结束的导航（埋点跳转），Playwright 的 `click` 动作后默认要等导航结束。

**处置**：不要用默认的 `locator.click()`。两条等效的路子：

```js
// 路子一：页面内原生 click，绕开动作性检查与导航等待
await page.evaluate(() => {
  const el = [...document.querySelectorAll("span,div")]
    .find(e => (e.innerText || "").trim() === "上传音视频");
  el.click();
});
```

```js
// 路子二：force + noWaitAfter
await page.getByText("上传音视频", {exact: true}).first()
  .click({force: true, noWaitAfter: true});
```

第二层点「上传本地音视频文件」之后，页面里就会出现 `.ant-modal` 和一个 `input[type=file]`，
**直接 `setInputFiles()`，不用再点第三层**，成功率最高：

```js
const h = await page.$("input[type=file]");
await h.setInputFiles("C:/path/to/lecture.mp3");
// 随后点弹窗里的「开始转写」
```

判据：弹窗文本里出现 `文件数量：1/50` 与你上传的文件名（带大小），才算真的进去了。

### 上传成功但一直"排队中"

**根因**：文件只是进了列表，**还没点「开始转写」**。

**处置**：调用 `scripts/js/tingwu_start.js`，页面出现"转写中，预计剩余 xx:xx"才算真的开始。

### 导出的文本只有两三千字

**根因**：转写页是虚拟列表，`document.body.innerText` 只包含视口附近的节点；「导出」按钮的菜单也常常点不出来。

**处置**：走接口 `POST /api/trans/getTransResult?c=web`，body `{"transId":"<id>"}`。详见主文档 3.3。

### 接口返回 405 / `TRS.InvalidTrans`

- `GET` → 必须 `POST`
- `{"transIds":[...]}` → 必须单个 `transId`
- `data.result` 是字符串 → 要再 `JSON.parse` 一次

### 结果太长，CLI 返回 resourceId

**处置**：`tabbit-cli resource --offset <nextOffset> --max-bytes 20000` 循环读到 `eof=true`，把各片 `data` 拼接再 `json.loads`。注意 `offsetUnit=4` 表示 UTF-16 code units。

---

## 三、Tabbit 生成

### 单次程序 180 秒超时

**根因**：上传 txt + 引用视频 + 灌长 prompt 放一个程序里必超。

**处置**：拆三步，每步一个 `--request-id`（见 `scripts/submit_to_tabbit.py`）。

### 长 prompt 被截断

**根因**：`locator.fill()` 对富文本编辑器会触发校验或只写第一段。

**处置**：用 `document.execCommand("insertText", false, text)`，文本经 base64 传入，避免引号/换行导致 JS 语法错误。

### 输入框有 20 000 字符硬上限（超限静默失败）

**判据**：`insertText` 返回了、`Run` 也点了，但页面仍停在 `https://web.tabbit.com/newtab`，
输入框右下角计数器显示 `36671/20000` 之类；不报错、不弹窗，**只是不发出去**。

**根因**：Tabbit composer 对单条消息有 20 000 字符上限，超限时 Run 被静默拒绝。

**处置**：

1. 提交前先算字数（Python 里 `len(open(p,encoding='utf-8').read())`），**留 1 000 字余量**。
2. 超了不要把素材全塞进 prompt。优先级：任务书 → 老师笔记逐页要点 → 语音稿精编
   （课堂脉络 + 时间戳 + 可直接引用的原话摘录），原始逐句语音稿不进 prompt。
   实测 2.5 小时的课压到 4 500 字的「语音稿精编」即可覆盖全部定理、证明步骤与例题数据。
3. 复用已挂好附件/视频引用的页面重发时（`--steps 3`），灌之前必须先清空 composer，
   否则上一版残留会叠在上面继续超限：

```js
el.focus();
document.execCommand("selectAll", false, null);
document.execCommand("delete", false, null);
document.execCommand("insertText", false, text);
```

4. STEP3 的返回值里加一个 `attached` 字段（`full.includes(附件文件名)`）和 `url`，
   用它们判定「到底发没发出去」，不要只看 `sent: true`。

### 任务模式 agent 读不到 `file://` 视频标签页

**现象**：视频已经按规范拖进浏览器、标签页确实存在（可在页面列表里看到
`file:///.../xx_board.mp4`），但 agent 回报「视频标签页不在可操作页面集合中，
历史为空，截图也超时」，随后卡在「我先记录这个阻塞点」。

**根因**：云端任务的页面集合只包含它自己开的会话页；用户手动打开的
`file://` 本地页不在集合内，既不能截图也不能取 `currentTime`。

**正确做法（2026-11 版 UI）**：改用**本地任务 + 视频页右上角 Chat 面板**——
把视频拖进 Tabbit 播放，点右上角「Chat」打开右侧面板，模式选「本地任务」，
在该面板里发起任务。详见 SKILL.md §5.5.1。云端任务无论怎么 @ 引用视频，都是无效的。

**兜底**（没有额度、或面板不可用时）：

1. 板书线由本地 ffmpeg 抽帧、人/AI 直接看，结论写进 prompt。
2. 把「沙箱里看不到附件，不要去找」写进 prompt，否则模型会花大量步骤全盘搜索 mp4/txt/pdf
   最后报告素材缺失。
3. 语音稿同理：不要让模型去沙箱找 txt，把清洗后语音稿的**精编版内联进 prompt**。
4. 交付说明里如实记录素材边界（哪条线是逐帧实看、哪条线是笔记+语音交叉整理）。

### 周额度用尽（2026-11 新增，最容易误判成「脚本坏了」）

**现象**：任务书发出去了、会话也建了，但模型迟迟不产出；或会话里出现
「本周用量已用尽 用量将在 mm/dd HH:00 恢复，在此之前仍可免费使用默认模型回答」；
本地任务则回「当前模型用量已用尽。请增加额度或等待用量恢复后发送『继续』」。
此时 agent 仍会继续在沙箱里改 HTML，但**产物落不了盘**，给出的下载链接是拼接的，实际 404。

**查法**（浏览器里带登录态）：

```js
fetch("/api/commerce/quota/v1/usage?user_id=<你的 user_id>")
// {"usage_percentage":"100.00%","remaining_reset_hours":"47.5", ...}
```

**处置**：额度 100% 时不要再提交新任务，也不要相信模型给的 `cdn.tabbit.ai/artifacts/...`
链接（拼出来的，404）。等恢复时间到了再跑，或让用户加额度/用重置券。

### 交付下载：从「生成的文件」面板拿预签名链接（2026-11 版）

**现象**：`fetch_pdf.py` 报 `no-card`；会话里给的 `cdn.tabbit.ai/artifacts/<文件名>.pdf` 直接
curl 返回 404（COS 里是 `NoSuchKey`）。

**真正可用的路径**：会话页底部「生成的文件」面板，每行有「新标签页打开 / 下载」两个图标按钮。
直接点会跳到 `chrome-extension://…/viewer.html?file=<预签名 COS URL>`，把 `file=` 后面的
URL 取出来就能下载：

```js
// 先挂钩子，再点该行的按钮，避免依赖坐标
window.__urls = [];
window.open = u => { window.__urls.push(String(u)); return null; };
document.querySelectorAll("...")  // 找到以文件名开头的行，点击其 button
// 过滤 __urls 里含 myqcloud 的项，decodeURIComponent 后取 file= 之后的部分
```


### 会话页 `waitUntil: "networkidle"` 永远等不到

**现象**：`page.goto(sessionUrl, {waitUntil:"networkidle"})` 60 秒超时。

**根因**：会话页是长连接流式渲染，网络永远不会 idle。

**处置**：

```js
await p.goto(url, {waitUntil: "domcontentloaded", timeout: 40000});
await p.waitForTimeout(12000);
for (let i = 0; i < 8; i++) { await p.mouse.wheel(0, 2000); await p.waitForTimeout(400); }
// 再用 document.body.innerText 判断 running / 任务已取消 / pdfReady
```

### 会话页发消息 / 取消任务只能按坐标点

**现象**：会话页没有 `Run` 按钮；`getByRole("button", {name:"取消"})` 拿到空；
补发的文字进了输入框却发不出去。

**处置**：

- 输入框右下角是一个 **32×32 的方块**：空闲时是**橙色停止键**（点 = 取消任务），
  输入框有文字时变成**上箭头**（点 = 发送）。实测坐标约 `(1062, 794)`（1080p 窗口）。
- 先截图确认方块当前形态再点，不要盲点；点完用 `innerText` 是否出现「任务已取消」
  或 `composerLen` 是否归零来验证。
- 补发消息后一定要回读 `composerLen` 与消息出现次数，确认不是「还留在输入框」。

### 任务被平台自动取消

**判据**：页面出现「任务已取消」。

**处置**：检查引用是否成功（视频标题是否出现在引用区）、TXT 是否上传完成。重新提交时换新 `request-id`。

### 轮询文件库一直没新文件

**判据**：`created_at` 没有晚于提交时间的项。

**处置**：先看会话页是否有「任务错误」；再确认任务是否还在执行。PDF 生成通常 20–50 分钟，别过早判失败。

---

## 四、取回与质检

### 从文件库 file_id 换下载链接返回 `file.notFound`

**根因**：预签名接口只认 COS 对象，不认文件库条目。

**处置**：打开会话页，点附件卡片的「下载」，用 CDP 监听 `Network.requestWillBeSent` 抓 `myqcloud.com` URL。用 `scripts/fetch_pdf.py`。

### 引号数量不相等

**判据**：`“` 与 `”` 差 1–3 个。

**处置**：多数是跨页引用（左引号在上一页末尾、右引号在下一页开头），属正常。差值超过 5 再回看。

### 术语错字命中

**判据**：`check_pdf.py` 的 `hits` 非空。

**处置**：看上下文位置。在附录"转写原样 → 应为"对照表里属**刻意保留**；出现在正文说明模型直接抄了听悟错字，必须重生成。

### 出现 `#` 开头的行

**根因**：LaTeX 宏参数写坏或 `#` 未转义。

**处置**：直接返工。在重生成 prompt 里追加"上一版出现以 # 开头的乱码行，请检查所有宏参数与特殊字符转义"。

---

## 五、收尾

### 关不掉某个标签页

三种情况：

1. **`chrome.tabs.remove is not a function`** —— `tabbit.evaluate` 只有只读 `chrome.*`，改用 Playwright `page.close()`（需 `--tab` 收购）
2. **`CROSS_WINDOW_CLAIM`** —— 该标签在另一个窗口。换一个新任务名收购（新任务未绑定窗口），或直接跳过
3. **`CLAIM_FAILED` + 页面显示"正在与 Gemini 分享"** —— 扩展页或被其他会话占用，Playwright 无法接管。用 UIA 点标签的「关闭」按钮：

```powershell
powershell -File scripts\close_tab_uia.ps1 -TitleLike "*复习讲义*"
```

### 批量关标签时全部失败

**根因**：ID 列表是 CRLF 行尾，`read` 进来的 id 末尾带 `\r`，传给 CLI 变成无效 ID。

**判据**：`file ids.txt` 显示 `with CRLF line terminators`。

**处置**：`tr -d '\r' < ids.txt > ids2.txt`，或脚本里 `id=${id%$'\r'}`。

### 文件删不掉，提示 `Device or resource busy`

**根因**：还有下载进程持有句柄。

**处置**：先用 `Process`/`Get-CimInstance` 确认是哪个 python/curl 在跑，结束后再删。不要直接 `rm -rf` 硬删。

---

## 六、环境

### `python` 不是 Anaconda

**症状**：`import pymupdf` 失败，`ModuleNotFoundError`。

**根因**：Git Bash 的 `python` 指向 `C:\msys64\mingw64\bin\python.exe`。

**处置**：一律写全路径 `D:\Anaconda\python.exe`，并加 `-I`。

### 控制台中文乱码

**根因**：Windows 控制台默认 GBK。

**处置**：不要直接 `print` 中文。把结果写 UTF-8 文件，再用 Read 工具读。

```python
open("out.txt", "w", encoding="utf-8").write(text)
```

### Tabbit 任务空闲过期

**症状**：`task.expired`。

**处置**：90 秒无操作会释放所有权（标签保留）。重新用同名任务 + 新 `request-id` 即可继续，不需要重建页面。

---

## 七、HTML 排版与 A4 打印

> 更完整的规范见 [html-layout.md](html-layout.md)。

### PDF 里底纹、色块全变白

**根因**：Playwright 打印没开 `printBackground`，或 CSS 没写 `print-color-adjust: exact`。

**处置**：`page.pdf({printBackground: true, ...})`，并在 CSS 里给 `*` 加 `-webkit-print-color-adjust: exact; print-color-adjust: exact;`。

### 公式位置一片空白 / 还是 `\(...\)` 原文

**根因**：没等 MathJax 渲染完就打印。

**处置**：`await page.evaluate(() => MathJax.startup.promise)` 之后再 `page.pdf()`；行间公式确认用的是 `\[...\]`。

### 某一页出现字面量 `\(...\)`，而且原句后半截跟着消失

**症状**：PDF 第 19 页印出「再取 `\(|\Delta z|d/2\)`。于是被积函数……」，而源码里写的是
「再取 \(|\Delta z|<d/2\)，则对一切 \(z\in C\) 有 \(|z-a-\Delta z|\ge d-|\Delta z|>d/2\)」——
中间整整一段没了。整套稿子只有这一处泄漏，特别容易误判成「MathJax 偶发没渲染」。

**根因**：数学定界符里写了**裸 `<` 且紧跟字母**（这里 `<d/2`）。HTML 解析器把它当作一个
开始标签，一路吞到下一个 `>`（正好是后面那个 `\Delta z|>d/2` 里的 `>`），中间的正文和
反斜杠定界符一起被销毁；MathJax 拿到残缺的 `\(`，干脆原样输出。

**判据**：源 HTML 里搜 `\\\([^)]*<[A-Za-z]`；或 PDF 里出现 `\(` 的同时，句子在某个 `<`
的位置断掉了。

**处置**：数学环境里的 `<` 一律写成 `&lt;`（HTML 解码后 MathJax 拿到的仍是 `<`，渲染正常）。
`<` 后面跟数字或符号（`<2`、`<|z|`）不会被当成标签，但统一转义最省心。改完重打之前，
顺手在源文件里全局扫一遍上面那条正则，别只修命中的那一处。

### 拿模型的 `p*.html` 在本地重打，页码跟原 PDF 对不上

**症状**：源文件下载下来一字未改，本机 Chromium 重打出来页数一样，但标题所在页整体差一页。

**根因**：会话里上传的 HTML 往往不是最终 PDF 的那一版——模型在两遍目录之间改过字号/字体，
上传的是改后版本，PDF 是改前打的。再加上沙箱用 Noto CJK、本机回退微软雅黑，行宽也会变。

**处置**：不要指望逐页复刻。按「两遍法」重算：先打一版，用 `pymupdf` 按**字号**（h2 约 19.6pt、
h3 约 12.2pt）定位每个标题的真实页，回填封面目录的 `<span class="pg">`，再打第二版，最后
逐条比对目录与页脚是否一致。按正文文字匹配会误命中目录页本身和正文里的同名短语。

### 成品封面、盒子跟样板完全不是一回事

**根因**：模型只看提示词文字、没拿到样板文件。纯文字描述「深蓝封面 + 五色盒子」，
不同模型的理解完全不同，实测三节课全部走了样。

**处置**：提交时把对应的样板 HTML 作为「样式参考」附件一起上传，并在提示词**最前面**写
「先读我上传的 `reference_lecture_*.html`，CSS 变量与组件类名原样照抄」。
同时明确一句「样板里的课程名/章节/例题都是占位，必须整段换成本讲内容」，
否则模型会连样板的示例主题一起抄进成品。

### 公式放大后是空心轮廓 / 毛边

**根因**：MathJax 用了 `tex-svg.js`（字形是路径），Chromium 打印时加了同色发丝描边；或页面里有 `-webkit-text-stroke`。

**处置**：换 `tex-chtml.js`；全站搜 `text-stroke`、`paint-order: stroke`、`text-shadow` 并删除。用 `check_pdf.py --style html-*` 看 `text_strokes` 是否为 0。

### 每一页都重复同一个页眉，或页眉错位

**根因**：用 `position: fixed` 做页眉页脚。

**处置**：改用 Playwright 的 `displayHeaderFooter` + `headerTemplate` / `footerTemplate`；Chromium 命令行模式改用 `@page` 边距 + 打印后加页码。

### 目录页码全错

**根因**：用 `offsetTop` 粗算，但文档里有封面色块、强制分页或浮动元素。

**处置**：第一遍打印后，用 `pymupdf` 逐页搜索标题文本得到真实页码，再回填目录打第二遍；交付前抽查前 5 条。

### 黑白版打印出来有颜色

**根因**：CSS 里残留彩色变量，或嵌入了彩色 SVG / emoji。

**处置**：`check_pdf.py --style html-bw` 看 `color_pages`；逐页排查 `#1d4ed8` 这类彩色值、彩色 emoji、彩色 SVG 填充。

### 内容被裁掉 / 右侧溢出

**根因**：`body { overflow: hidden }`、固定高度、或长公式没有换行。

**处置**：删掉 `overflow: hidden` 和固定高度；长公式用 `aligned` 换行；`check_pdf.py` 的 `text_outside_page` 必须为 0。
