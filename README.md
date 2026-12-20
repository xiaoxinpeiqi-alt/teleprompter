# AI 悍匪提词器

[简体中文](#简体中文) · [English](#english)

## 简体中文

AI 悍匪提词器是一款免费开源的浏览器提词器，适合录制口播、演讲彩排和补录。读错一句时，按 **←** 退回上一句，准备好后按 **空格键** 从那里继续。

> **选择版本**
>
> 要使用中文界面和“上一句”，请下载[本仓库](https://github.com/xiaoxinpeiqi-alt/teleprompter)的 `index.html`，在本地打开。
>
> [原作者在线演示](https://tolstihindmitry-ops.github.io/teleprompter/)展示的是 Dmitrii Tolstikhin 的原版。下面的操作说明适用于本仓库的改造版。

### 功能

- 单个 HTML 文件即可离线运行，无需注册、安装依赖或启动服务器。
- 简体中文界面，支持粘贴和编辑文稿，点击或轻触提词区即可播放、暂停。
- 可调滚动速度和字号，支持水平镜像，方便使用提词器反光玻璃。
- 支持逐句回退，自动暂停并用橙色高亮整句。

### 运行步骤

1. 下载或克隆本仓库。如果下载的是 ZIP 压缩包，请先解压。
2. 在仓库根目录**双击 `index.html`**。如果系统打开了文本编辑器，请右键选择“打开方式”，再选择浏览器。
3. 确认浏览器标签页标题为“AI 悍匪提词器”。按空格键试播示例，再按一次暂停。

### 编辑文稿与分句

点击 **编辑文稿**，粘贴或输入稿子。**每句结束后手动按 Enter 换行**，把想要单独重读的内容放在同一行。

- 每个非空行算一句。句号、问号等标点不会自动分句。
- 空行和只含空白字符的行会保留显示间距，回退时会跳过。
- 长句随窗口宽度和字号自动折成多行，仍算一句。

例如，下面的文稿有三句，第二句和第三句之间留了一行空白。

```text
第一遍，名字念错了。
第二遍，忘了开麦。

第三遍，终于想起来按录制了。
```

编辑时，空格键正常输入空格。点击 **应用** 后，文稿回到开头，按空格键即可播放。文稿不会自动保存，刷新或关闭页面前请另存一份。

### 回退和续播

1. 当橙色阅读线经过第三句时，点击 **← 上一句** 或按键盘左方向键 **←**。
2. 滚动暂停，提词器跳过空行，把第二句的第一行对准阅读线，整句变成橙色。
3. 再按 **←** 可以继续往前退。到第一句后再按，仍停在第一句。
4. 按 **空格键** 从当前位置继续播放，橙色高亮随即消失。

### 快捷键

在提词区使用以下快捷键。按钮或滑块获得焦点时，部分按键会操作该控件。

| 按键 | 操作 |
| --- | --- |
| 空格键 | 播放、暂停或从当前位置续播 |
| ← | 暂停并回到上一句 |
| ↑ / ↓ | 加快 / 减慢滚动 |
| `+` / `-` | 放大 / 缩小字号 |
| `M` | 开关镜像模式 |
| `R` | 暂停并回到文稿开头 |
| `Esc` | 关闭编辑框，不应用本次修改 |

## English

AI 悍匪提词器 is a free, open-source browser teleprompter for recording videos, rehearsing talks, and doing retakes. If you stumble, press **←** to go back one sentence and **Space** to resume from there.

> **Which version should I open?**
>
> For the Simplified Chinese interface and the Previous Sentence feature, download `index.html` from [this fork](https://github.com/xiaoxinpeiqi-alt/teleprompter) and open it locally.
>
> [Dmitrii Tolstikhin’s online demo](https://tolstihindmitry-ops.github.io/teleprompter/) shows the original project. The instructions below cover this fork.

### Features

- Runs offline from a single HTML file. No account, dependencies, or server required.
- Paste and edit your script in the Chinese interface. Click or tap the reading area to play or pause.
- Adjust scroll speed and font size, or mirror the text horizontally for a teleprompter glass.
- Step back one sentence at a time. Scrolling pauses and the entire target sentence turns orange.

### Run locally

1. Download or clone this repository. If you downloaded a ZIP file, extract it first.
2. **Double-click `index.html`** in the repository root. If it opens in a text editor, right-click the file and choose a browser under **Open with**.
3. Check that the browser tab reads **AI 悍匪提词器**. Press **Space** to play the sample and press it again to pause.

### Edit and format your script

Click **编辑文稿** (Edit script) and paste or type your text. **Press Enter after each sentence** so each passage you want to repeat has its own line.

- Each non-empty line counts as one sentence. Punctuation does not split a line.
- Blank lines and whitespace-only lines preserve visual spacing. Stepping back skips them.
- A long line still counts as one sentence when it wraps to fit the window or font size.

This example has three sentences and a blank line between the second and third.

```text
First take, I said the name wrong.
Second take, I forgot to turn on the mic.

Third take, I finally remembered to hit record.
```

While editing, **Space** inserts a space. Click **应用** (Apply) to return to the start of the script, then press **Space** to play. The page does not save your script automatically. Keep a separate copy before refreshing or closing the page.

### Step back and resume

1. When the orange guide crosses the third sentence, click **← 上一句** (Previous sentence) or press **←** (Left Arrow).
2. Scrolling pauses. The teleprompter skips the blank line, aligns the first line of the second sentence with the guide, and highlights the entire sentence in orange.
3. Press **←** again to step back further. Once you reach the first sentence, pressing **←** keeps you there.
4. Press **Space** to resume from the current position. The orange highlight clears.

### Keyboard shortcuts

Use these shortcuts in the reading area. When a button or slider has focus, some keys operate that control.

| Key | Action |
| --- | --- |
| Space | Play, pause, or resume from the current position |
| ← | Pause and go back one sentence |
| ↑ / ↓ | Increase / decrease scroll speed |
| `+` / `-` | Increase / decrease font size |
| `M` | Toggle mirror mode |
| `R` | Pause and return to the top of the script |
| `Esc` | Close the editor without applying changes |

## 作者与许可 / Credits and license

原作者 / Original author — **Dmitrii Tolstikhin** — building real products with AI, in public.

[原项目 / Original repository](https://github.com/tolstihindmitry-ops/teleprompter) · [LinkedIn](https://www.linkedin.com/in/dmitriitolstoi/)

Copyright (c) 2026 Dmitrii Tolstikhin

本项目采用 [MIT 许可证](LICENSE)。使用、修改或分发时，请保留原版权声明和许可声明。

This project is licensed under the [MIT License](LICENSE). Keep the original copyright and permission notices in copies or substantial portions of the software.
