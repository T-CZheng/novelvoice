# NovelVoice

[中文](#中文) | [English](#english)

---

## 中文

个人 TXT 小说阅读器，支持朗读（中文 / English）。单个 HTML 文件，无需安装，无需服务器。

### 功能
- 导入 TXT（UTF-8，自动尝试 GBK），自动识别章节
- 书库、搜索、最近阅读、书签、阅读进度自动保存
- 三种主题（Warm Light / Sepia / Dark），可调字号和行距
- 朗读：使用浏览器语音（实验性），男声 / 女声，0.75x 到 2.0x 语速，当前段落高亮
- 情感分析预览（只分析文字，不会改变声音）

### 使用
用浏览器打开 `index.html`，或部署到 GitHub Pages。书和阅读进度只保存在你自己浏览器的本地存储（IndexedDB）里，不会上传到任何地方。

### 注意
- 朗读使用浏览器自带语音，音质取决于设备。电脑版 Edge 的在线语音最自然；手机上用的是系统语音，通常比较机械。
- 如果设备没有中文语音，请先在系统设置里安装。
- 电脑和手机的书库各自独立，不会同步。
- 在无痕窗口里使用，或浏览器退出时清除站点数据，书库会丢失。
- 目前没有情感朗读和逐字高亮，这两项需要云端语音服务支持。

---

## English

A personal TXT novel reader with text-to-speech (Chinese and English). One HTML file. No installation and no server needed.

### Features
- Import TXT files (UTF-8, with an automatic GBK fallback) and detect chapters automatically
- Library, search, recently read, bookmarks, and automatic reading-progress saving
- Three themes (Warm Light, Sepia, Dark) with adjustable font size and line spacing
- Read-aloud using browser speech (experimental): male and female voices, 0.75x to 2.0x speed, and highlighting of the paragraph being read
- Emotion analysis preview (analyzes the text only; it does not change how the voice sounds)

### Usage
Open `index.html` in a browser, or deploy it with GitHub Pages. Your books and reading progress are stored only in your own browser's local storage (IndexedDB). Nothing is uploaded anywhere.

### Notes
- Speech uses the browser's built-in voices, so quality depends on your device. Desktop Edge's online voices sound the most natural; phones use system voices, which are often more robotic.
- If your device has no Chinese voice, install one in your system settings first.
- Your library on a computer and on a phone are separate and do not sync.
- Using a private window, or having the browser clear site data on exit, will wipe your library.
- Emotional narration and word-by-word highlighting are not implemented yet. Both need a cloud TTS service.
