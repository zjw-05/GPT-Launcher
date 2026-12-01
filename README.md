# GPT-Launcher

给每个 ChatGPT 项目一个独立的桌面图标。点击图标即可直达项目。Windows 用默认浏览器打开，Android 优先打开 ChatGPT App。

![在 Windows 上生成项目 APK，安装到 Android 平板后从桌面打开](docs/images/workflow.svg)

## 使用方法

1. **打开生成器**。Windows 解压 `GPT-Launcher-Builder.zip`，双击 `builder.cmd`（需 Python 3.10+，导入图片或生成 APK 还需 JDK）。Android 8.0 及以上设备安装 `GPT-Launcher-Android.apk`。
2. **设置项目**。点「新建项目」，填写桌面名称，粘贴 ChatGPT 项目主页链接。
3. **选择图标**。「系统图标」提供 31 个可搜索的图案和 8 种颜色。「自定义图片」直接使用 PNG 或 JPG，保留原色和比例。
4. **选择目标桌面**，按下表生成入口。

| 在哪里制作 | Windows 桌面入口 | Android 桌面入口 |
| --- | --- | --- |
| Windows 电脑 | 点「创建到 Windows 桌面」 | 点「生成 APK」→「定位文件」，传到手机或平板安装 |
| Android 手机或平板 | 点「生成 Windows 入口」，将 ZIP 传到电脑，解压后双击 `Install.cmd` | 点「生成 APK」并保存，在文件管理器中点开安装 |

更新入口时，在原设备的「我的项目」中修改并重新生成。Android 入口会沿用原签名，可覆盖安装。

当前 GitHub 仓库提供使用说明，生成器安装包待发布。
