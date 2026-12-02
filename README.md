# Trilingo Releases

极简的 macOS 就地划词翻译工具：在任意应用中选中文字，**三指轻点触控板**，译文即在原文旁通透浮现，看完即散。

> 本仓库仅用于公开分发 Trilingo 安装包（`.dmg`）与客户端内置自动更新。

## 下载最新版本

前往 [Latest Release](https://github.com/moeyua/trilingo-releases/releases/latest) 下载最新 `Trilingo-x.y.z-arm64.dmg`。

## 系统要求

- macOS 26 (Tahoe) 或更高版本
- Apple Silicon（arm64）与支持多点触控的触控板
- 自备兼容 OpenAI 或 Anthropic 协议的模型 API Key（或本地 Ollama）

## 安装与首次打开

1. 双击 `.dmg`，将 **Trilingo.app** 拖入右侧 **Applications（应用程序）** 文件夹。
2. 因暂未接入 Apple 公证，首次打开若提示「Apple 无法验证其是否不含恶意软件」，请前往 **系统设置 → 隐私与安全**，滑到底部点击 **「仍要打开」**（或在终端执行 `xattr -cr /Applications/Trilingo.app`）。
3. 后续可在菜单栏或「设置 → 关于」中点击 **「检查更新…」** 自动升级，无需再手动下载。
