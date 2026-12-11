<div align="center">

<img src="assets/images/icon.png" alt="清欢盒子" width="88">

# 清欢盒子 Qinghuan Box

基于 mihomo（Clash.Meta）内核的多平台代理客户端，简单易用，开源无广告。

**简体中文** · [English](README.md)

[![Release](https://img.shields.io/github/v/release/Xihuan520/Qinghuan-Box?style=flat-square&label=release)](https://github.com/Xihuan520/Qinghuan-Box/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Xihuan520/Qinghuan-Box/total?style=flat-square&logo=github)](https://github.com/Xihuan520/Qinghuan-Box/releases)
[![License](https://img.shields.io/github/license/Xihuan520/Qinghuan-Box?style=flat-square)](LICENSE)

[下载](#下载) · [更新日志](CHANGELOG.md) · [从源码构建](#从源码构建)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="snapshots/preview-dark.png">
  <img alt="清欢盒子真机界面：仪表盘、代理节点与工具箱" src="snapshots/preview.png" width="100%">
</picture>

## 功能

- **一个应用覆盖 Android、Windows、macOS 和 Linux**，桌面端同时提供 x64 与 ARM64 版本。
- **mihomo（Clash.Meta）内核**：规则分流、代理组、延迟测试、系统代理与 TUN 模式。
- **配置管理**：通过订阅链接或文件导入配置，内置编辑器，支持覆写脚本以及自定义规则、代理和代理组。
- **实时查看**连接、请求、DNS 查询和日志。
- **Material You 设计**：支持动态取色、浅色与深色主题、连续曲率圆角，布局随屏幕自适应。
- **备份与恢复**：通过 WebDAV 或本地文件。
- **平台细节**：Android 快捷设置磁贴、分应用代理；桌面端托盘菜单与全局快捷键。
- **多语言**：中文、English、Русский、Español、العربية 可在设置中切换。
- **开源无广告**，以 GPL-3.0 协议发布。

## 下载

从 [GitHub Releases](https://github.com/Xihuan520/Qinghuan-Box/releases/latest) 获取最新版本。

| 平台 | 安装包 | 说明 |
| --- | --- | --- |
| Android | `arm64`（arm64-v8a）、`armv7`（armeabi-v7a）、`amd64`（x86_64）三种 APK | 绝大多数手机选 `arm64` |
| Windows 10 及以上 | 安装版（`.exe`）或便携版（`.zip`），分 x64 与 ARM64 | 骁龙等 ARM 架构笔记本选 ARM64 |
| macOS 12 及以上 | DMG，分 Apple Silicon 与 Intel | 首次打开如被拦截，见下方说明 |
| Linux | `.deb`、`.rpm` 和 AppImage，分 x64 与 ARM64 | 托盘依赖见下方说明 |

**macOS 首次打开**

应用未经 Apple 公证，首次打开可能被系统拦截。拖入“应用程序”后运行
`xattr -dr com.apple.quarantine /Applications/FlClash*.app`，或在“系统设置 > 隐私与安全性”中选择“仍要打开”。

**Linux 托盘图标**

托盘图标基于 StatusNotifierItem。KDE Plasma、XFCE 与多数面板可直接显示；GNOME 需安装 AppIndicator and KStatusNotifierItem Support 扩展。

**无人值守环境**

首次启动需接受免责声明。在容器等无界面环境中，可设置环境变量
`FLCLASH_ACCEPT_DISCLAIMER=1` 自动接受。

## 使用

**通过链接导入配置。** 打开下面格式的链接即可导入订阅，`clashmeta://`、`flclash://` 协议同样可用。

```text
clash://install-config?url=<经过 URL 编码的订阅链接>
```

**Android 自动化。** 可通过 Tasker、MacroDroid 等应用启动以下 Action：

```text
com.follow.clash.action.START
com.follow.clash.action.STOP
com.follow.clash.action.TOGGLE
```

也可以通过 adb 触发：

```bash
adb shell am start -a com.follow.clash.action.TOGGLE
```

## 从源码构建

需要 [Flutter](https://docs.flutter.dev/get-started/install) 3.50（正式构建使用 3.50.1）、[Go](https://go.dev/dl/) 1.27，
以及通过 rustup 安装的 [Rust](https://www.rust-lang.org/)。桌面端需在对应系统上构建，Android 可在任意系统构建。

```bash
git clone --recursive https://github.com/Xihuan520/Qinghuan-Box.git
cd Qinghuan-Box
flutter pub get
dart run tool/package.dart android   # 或 windows、macos、linux
```

安装包输出到 `dist/`，Go 内核与 Rust 库会在 Flutter 构建过程中一并编译。

| 平台 | 额外依赖 |
| --- | --- |
| Android | 带 NDK 的 Android SDK；加 `--arch arm64` 只构建单个 ABI |
| Windows | GCC（MinGW-w64）与 [Inno Setup](https://jrsoftware.org/isinfo.php) 6 |
| macOS | Xcode 与 Node.js |
| Linux | Debian/Ubuntu 构建依赖与 appimagetool |

更多参数可运行 `dart run tool/package.dart --help` 查看。

## 免责声明

本软件仅为网络代理工具，不提供任何代理节点、订阅或网络接入服务，也不为第三方服务的可用性、安全性或内容负责。请遵守所在地区的法律法规，自行承担使用风险。

## 支持

问题反馈与功能建议请提交到 [GitHub Issues](https://github.com/Xihuan520/Qinghuan-Box/issues)。

<a href="https://star-history.com/#Xihuan520/Qinghuan-Box&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Xihuan520/Qinghuan-Box&type=Date&theme=dark">
    <img alt="Star history" src="https://api.star-history.com/svg?repos=Xihuan520/Qinghuan-Box&type=Date" width="640">
  </picture>
</a>

## 许可证

本项目以 [GPL-3.0 协议](LICENSE)开源。
