# GPT-Launcher

把常用的 ChatGPT 项目放到桌面。比如给「论文写作」生成一个图标，之后点它就能打开这个项目。Windows 入口使用默认浏览器，Android 入口优先打开 ChatGPT App，若 App 无法处理链接，则交给系统选择可打开它的应用。打开项目时，请使用有权访问该项目的 ChatGPT 账号。

![示例：在 Windows 上制作入口，安装到 Android 平板后从桌面打开项目](docs/images/workflow.svg)

## 1. 打开生成器

| 制作设备 | 准备与启动 |
| --- | --- |
| Windows 电脑 | 安装 Python 3.10+（含 Tkinter 和 SQLite）。完整解压 `GPT-Launcher-Builder.zip`，双击 `builder.cmd`。导入自定义图片或生成 APK 还需要完整 JDK。 |
| Android 手机或平板 | 在 Android 8.0 或更高版本的设备上安装 `GPT-Launcher-Android.apk`，打开 **GPT Launcher Builder**。安装后可离线制作入口。 |

当前 GitHub 仓库提供使用说明和流程图，生成器安装包尚未发布到 GitHub。

## 2. 设置项目和图标

1. 在 ChatGPT 中打开目标项目，复制项目主页链接，格式如 `https://chatgpt.com/g/g-p-项目ID/project`。
2. 在生成器中点 **新建项目**，填写 **桌面显示名称** 并粘贴链接。应用标识（包名）已自动生成，首次保存前可以修改。每个项目保留独立标识，就能在桌面并排使用。
3. 选择图标并查看预览。选 **系统图标**，可搜索 31 个内置线条图案并选用 8 种颜色之一。选 **自定义图片**，可直接使用 PNG 或 JPG，保留原色、比例和 PNG 透明区域。

## 3. 生成并使用桌面入口

| 制作设备 → 目标桌面 | 操作步骤 |
| --- | --- |
| Windows → Windows | 目标选 **Windows 桌面**，点 **创建到 Windows 桌面**。回到电脑桌面，双击新图标。 |
| Windows → Android | 目标选 **Android 桌面**，点 **生成 APK**。完成后点 **定位文件**，将选中的项目 APK 传到手机或平板，用文件管理器点开安装，再点桌面上的项目图标。 |
| Android → Android | 目标选 **Android 桌面**，点 **生成 APK**，选择保存位置。打开文件管理器，到刚才的位置点开项目 APK 安装，再点新图标。 |
| Android → Windows | 目标选 **Windows 桌面**，点 **生成 Windows 入口** 并保存 ZIP。传到电脑后完整解压，双击其中的 `Install.cmd`，再从电脑桌面打开项目。 |

Windows 生成的 APK 和快捷方式 ZIP 都在 `output` 目录。Android 上的生成器 APK 只需安装一次，之后每个项目安装各自生成的 APK。项目入口无需 API Key，也不申请网络或存储权限。

## 更新已有入口

在原设备的 **我的项目** 中打开已保存的项目，修改名称、链接或图标，再按原方式生成。Windows 桌面入口会在重新创建或运行安装脚本时更新。Android 入口需安装新生成的 APK。同一生成器会沿用项目的包名和签名，支持覆盖更新。

要保留后续更新能力，请保留 Windows 生成器的 `projects` 和 `.signing` 目录。Android 签名密钥保存在本机，卸载生成器或清除其数据会失去原密钥。

<details>
<summary>Windows 构建环境与常见问题</summary>

- **缺少 JDK**：将 `JAVA_HOME` 指向完整 JDK 安装目录。本项目已用 Python 3.12 和 JDK 26 验证。
- **首次生成 APK**：脚本优先复用 Android SDK Platform 35 和 Build Tools 35.0.0。若自动下载失败，可将 Google 官方压缩包按原文件名放在 `builder.cmd` 同级目录，重新生成。[Platform 35](https://dl.google.com/android/repository/platform-35_r02.zip) · [Build Tools 35.0.0](https://dl.google.com/android/repository/build-tools_r35_windows.zip)
- **从源码构建**：在项目根目录运行 `python scripts/build_mobile.py` 生成 Android 生成器。要构建已保存项目的入口，运行 `.\build.cmd --project <包名>`，将占位符替换为该项目的实际包名。
- **运行验证**：构建 Android 生成器后，运行 `python tests/test_matrix.py`，检查 APK 签名、图标和 Windows 快捷方式。

</details>

**验证进度**：独立项目入口已在小米平板 6 Pro 上验证。Windows 桌面快捷方式和两端的导出逻辑已在电脑上测试，新版 Android 生成器已通过 APK 验签，平板端从选图到安装的完整流程待实测。
