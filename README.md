# PadFlow 下载中心

用 DualSense 手柄操作 Mac 和 Windows 桌面。坐在沙发上就能移动鼠标、切换应用、输入中文和控制视频。

[Mac 0.22.0 测试版](#mac) · [Windows 0.4.0 预览版](#windows) · [所有版本](https://github.com/RicardoM-Lang/PadFlow-Downloads/releases)

<a id="mac"></a>

## Mac 0.22.0 测试版

适用于 Apple 芯片 Mac（M 系列），需 macOS 14 或更高版本。不支持 Intel Mac。

> [!WARNING]
> **未公证测试版**。应用使用临时签名（ad hoc），没有 Developer ID 签名和 Apple 公证，macOS 可能阻止打开。需要正式签名版的用户请等待后续发布。

**[下载 Mac 测试版 DMG](https://github.com/RicardoM-Lang/PadFlow-Downloads/releases/download/mac-v0.22.0/PadFlow-Mac-0.22.0-arm64-unnotarized.dmg)** · [试用说明](https://github.com/RicardoM-Lang/PadFlow-Downloads/releases/tag/mac-v0.22.0) · [SHA-256 校验值](https://github.com/RicardoM-Lang/PadFlow-Downloads/releases/download/mac-v0.22.0/SHA256SUMS.txt)

退出旧版，打开 DMG，把 PadFlow 拖入 Applications（应用程序），然后从「应用程序」启动。若系统阻止打开，请先核对下载来源和校验值，参阅 [Apple 的安全说明](https://support.apple.com/zh-cn/102445)。

<a id="windows"></a>

## Windows 0.4.0 预览版

适用于 Windows 10 和 Windows 11。下载一个 ZIP，完整解压后运行 `PadFlow.exe`。无需安装，也无需管理员权限。

| 你的电脑 | 下载 |
| --- | --- |
| 搭载 Intel 或 AMD 的 64 位电脑 | **[下载 x64 版](https://github.com/RicardoM-Lang/PadFlow-Downloads/releases/download/windows-v0.4.0/PadFlow-Windows-0.4.0-x64.zip)** |
| 搭载骁龙等 ARM 处理器的 Windows 电脑 | **[下载 ARM64 版](https://github.com/RicardoM-Lang/PadFlow-Downloads/releases/download/windows-v0.4.0/PadFlow-Windows-0.4.0-arm64.zip)** |

不确定选哪个？打开 Windows「设置 → 系统 → 关于」，查看「系统类型」中的处理器架构。

[查看本版更新](https://github.com/RicardoM-Lang/PadFlow-Downloads/releases/tag/windows-v0.4.0) · [SHA-256 校验值](https://github.com/RicardoM-Lang/PadFlow-Downloads/releases/download/windows-v0.4.0/SHA256SUMS.txt) · [所有版本](https://github.com/RicardoM-Lang/PadFlow-Downloads/releases)

> [!IMPORTANT]
> 这是未签名的预览版，Windows 可能会提示发布者未知。x64 版在 Wine 环境下做过测试，ARM64 版已完成构建和文件校验。两个版本都还需要在 Windows 真机上验证手柄操作和游戏切换。

<a id="第一次使用"></a>

### Windows 第一次使用

1. 如果旧版正在运行，右键单击系统托盘里的 PadFlow 图标，选择「退出」。
2. 解压下载的 ZIP，打开 `PadFlow.exe`。建议先用 USB 数据线连接标准 DualSense 手柄。
3. 桌面控制默认关闭。先在「上手体验」中试按键，熟悉后开启「控制 Windows」，再让摇杆回到中心。
4. 用左摇杆移动指针，按 × 点击。短按 L3 切换应用，在输入框里长按 L3 打开键盘。按 **Ctrl + Shift + F10** 暂停桌面控制。

在面板中按 **Ctrl + 7** 打开「桌面与游戏」，可以设置性能档位、按应用调整方向键，或添加需要暂停桌面控制的游戏。完整操作说明见压缩包内的 `README.md`。

---

本仓库仅提供下载与说明。GitHub 自动生成的 “Source code” 压缩包只含本仓库的说明文件。Mac 用户请选择 DMG，Windows 用户请选择对应架构的 ZIP。
