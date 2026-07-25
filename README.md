# MusicVault

> 自建音乐整理与播放软件 —— 本地音乐库管理 + 内置播放器

MusicVault 是一款面向本地音乐收藏的整理与播放工具。它扫描你的音乐文件，
自动建立本地曲库（SQLite），缓存封面与艺术家信息，并提供转码能力，
通过内置的本地 Web 界面（默认 `http://127.0.0.1:8777`）进行浏览与播放。

## ✨ 功能特性

> 以下为根据可执行文件分析得出的能力概览，欢迎补充/修正。

- 📚 **本地曲库管理**：基于 SQLite 的音乐库（含 `library.db`），离线可用
- 🔍 **自动扫描整理**：扫描音乐目录，建立曲目 / 专辑 / 艺术家索引
- 🖼️ **封面与艺术家信息缓存**：`covers/`、`artists/` 目录缓存图片资源
- 🔁 **转码支持**：`transcode/` 目录用于音频转码处理
- 🖥️ **内置 Web 界面**：启动后自动在 `http://127.0.0.1:8777` 提供桌面端 UI
- 🪟 **Windows 独立可执行文件**：基于 PyInstaller 打包，无需安装 Python 环境

## 📦 下载与安装

前往 **[Releases](../../releases)** 页面下载最新版的 `MusicVault.exe`，
直接运行即可（Windows 64 位）。

> 首次运行会在程序所在目录生成 `data/` 文件夹，用于存放曲库数据库与缓存，
> 该目录属于个人数据，**不会**提交到本仓库。

## 🚀 使用方法

1. 下载并运行 `MusicVault.exe`
2. 程序启动后自动打开本地界面（或浏览器访问 `http://127.0.0.1:8777`）
3. 在界面中添加你的音乐目录，等待扫描整理完成
4. 浏览、搜索并播放你的音乐

## 🛠️ 技术栈

- Python（PyInstaller 打包为独立 exe）
- [pywebview](https://github.com/r0x0r/pywebview) —— 桌面端 WebView UI
- pythonnet —— .NET 互操作
- SQLite —— 本地曲库存储
- 内置 HTTP 服务（asyncio / http.server）

## 🔧 构建（源码待补充）

> 本项目当前以发布可执行文件为主。若后续补充源码，将在此说明构建步骤
> （例如：`pyinstaller MusicVault.spec`）。

## 📄 许可证

[MIT](LICENSE) © 2026 wwh3300
