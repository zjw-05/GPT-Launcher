# GPT-Launcher

给每个 ChatGPT 项目一个独立的桌面图标。Windows 入口用默认浏览器打开项目，Android 入口优先打开 ChatGPT App。

| 在哪里制作 | Windows 桌面入口 | Android 桌面入口 |
| --- | --- | --- |
| Windows 生成器 | 直接在电脑桌面创建快捷方式 | 生成 APK，传到手机或平板安装 |
| Android 生成器 | 导出 ZIP，传到电脑解压并双击 `Install.cmd` | 在手机或平板生成 APK，点开安装 |

![在 Windows 上为 Android 平板制作项目入口](docs/images/workflow.svg)

## 使用方法

1. 在 Windows 双击 `builder.cmd`，或在 Android 8.0 及以上设备安装 `GPT-Launcher-Android.apk`。
2. 新建项目，填写桌面名称并粘贴 ChatGPT 项目链接。
3. 选择**系统图标**（31 个可搜索图案，8 种颜色）或**自定义图片**（PNG / JPG 保留原色和比例），再选择目标平台并生成。

更新已安装的 Android 入口时，用原设备上的同一生成器打开已保存的项目，重新生成即可沿用原签名。

## 验证进度

独立入口已在小米平板 6 Pro 上验证。新版 Android 生成器已构建并验签，平板端完整操作待实测。当前仓库提供说明与流程图，安装包待发布。
