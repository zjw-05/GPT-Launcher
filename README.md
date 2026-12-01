# GPT-Launcher

为每个 ChatGPT 项目创建独立桌面入口。Windows 入口使用默认浏览器打开项目；Android 入口优先在 ChatGPT App 中打开。

## 功能

- 管理多个 ChatGPT 项目入口。
- 从 31 个可搜索系统图标和 8 种颜色中选择，或导入 PNG/JPG 图片。
- 在 Windows 或 Android 生成 Android APK、Windows ZIP 入口。
- Android 更新沿用原项目签名，可覆盖安装。

## 操作流程

1. **打开生成器**：Windows 解压 `GPT-Launcher-Builder.zip`，运行 `builder.cmd`（需要 Python 3.10+）。Android 8.0 及以上安装并打开 `GPT-Launcher-Android.apk`。
2. **填写项目**：点「新建项目」，填写桌面名称和 ChatGPT 项目链接。
3. **选择图标**：选系统图标与颜色，或导入 PNG/JPG 图片。系统图标选择器只显示图案；可在搜索框按图标名称或关键词查找。
4. **生成入口**：选择 Android 桌面或 Windows 桌面，然后生成。Windows 版选 Android 会生成 APK，可点「定位文件」查看；选 Windows 会创建桌面快捷方式。Android 版可保存 APK，或保存 Windows ZIP 后传到电脑解压并运行 `Install.cmd`。
5. **安装与更新**：Android 在文件管理器中打开生成的 APK 安装。更新时从「我的项目」打开原项目并重新生成；保留原应用标识即可覆盖更新。

## 流程图

![当前版本的操作流程：填写项目、选择图标和目标、生成并安装入口](docs/images/workflow.svg)
