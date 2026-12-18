# DoraDock for Mac

你和 AI 共用的本地素材库。做项目时，让 AI 按项目和标签帮你整理图片、视频、配乐和 3D 模型。下次要用，在对话里找回来，在 DoraDock 里预览和管理。

**[下载 Mac 版](https://github.com/DawnLck/doradock-releases/releases/latest/download/DoraDock-arm64.dmg)**　·　[官网和使用指南](https://doradock.vercel.app/)　·　[所有版本](https://github.com/DawnLck/doradock-releases/releases)

## 安装

适用于搭载 Apple 芯片、运行 macOS 13 或更高版本的 Mac。

1. 下载并打开 `DoraDock-arm64.dmg`。
2. 将 DoraDock 拖进「应用程序」文件夹，再从该文件夹启动。
3. 先拖入几份素材。默认只记录文件位置，请保留原文件。

## 让 AI 帮你找素材

在 DoraDock 侧栏底部点「AI 接入」。打开[官网连接指南](https://doradock.vercel.app/#outro-title)，点你在 Mac 上使用的助手，按提示设置。

指南涵盖 Codex、Claude Code、Cursor、Gemini CLI、WorkBuddy、豆包工作、千问办公、MiniMax Code 和 ZCode。其他支持本地 MCP（stdio）的助手也可尝试。只接受网址的版本无法直连。请只接入你信任的助手。

连接后，试着用自己的项目名提问。

> 帮我从 DoraDock 找到「旅行短片」里用过的配乐，告诉我文件名和所在项目。

部分音视频预览和剪辑功能需要 FFmpeg。下载较慢时，可以使用官网安装弹窗里的备用链接。

## 校验文件

可选下载[最新版本的 SHA-256 校验文件](https://github.com/DawnLck/doradock-releases/releases/latest/download/DoraDock-arm64.dmg.sha256)。将它与安装包放在同一目录，在该目录的终端运行以下命令。

```sh
shasum -a 256 -c DoraDock-arm64.dmg.sha256
```

安装请选择 `.dmg` 文件。GitHub 自动生成的 Source code 压缩包只包含本仓库的说明文件。
