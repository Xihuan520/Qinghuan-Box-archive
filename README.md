<div align="center">

<img src="assets/images/icon.png" alt="Qinghuan Box" width="88">

# Qinghuan Box

A multi-platform proxy client based on the mihomo (Clash.Meta) core. Simple to use, open source and ad-free.

**English** · [简体中文](README_zh_CN.md)

[![Release](https://img.shields.io/github/v/release/Xihuan520/Qinghuan-Box?style=flat-square&label=release)](https://github.com/Xihuan520/Qinghuan-Box/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Xihuan520/Qinghuan-Box/total?style=flat-square&logo=github)](https://github.com/Xihuan520/Qinghuan-Box/releases)
[![License](https://img.shields.io/github/license/Xihuan520/Qinghuan-Box?style=flat-square)](LICENSE)

[Download](#download) · [Changelog](CHANGELOG.md) · [Build from source](#build-from-source)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="snapshots/preview-dark.png">
  <img alt="Qinghuan Box real-device UI: dashboard, proxies and toolbox" src="snapshots/preview.png" width="100%">
</picture>

## Features

- **One app for Android, Windows, macOS and Linux**, with x64 and ARM64 builds on desktop.
- **mihomo (Clash.Meta) core** with rule routing, proxy groups, latency tests, system proxy and TUN mode.
- **Profiles** from a subscription link or a file, with a built-in editor, override scripts and custom rules, proxies and proxy groups.
- **Live views** of connections, requests, DNS queries and logs.
- **Material You design** with dynamic color, light/dark themes, continuous corners and adaptive layouts.
- **Backup and restore** through WebDAV or a local file.
- **Platform touches**: Quick Settings tile and per-app proxy on Android; tray menu and global hotkeys on desktop.
- **Multi-language**: Chinese, English, Русский, Español and العربية, switchable in settings.
- **Open source and ad-free**, licensed under GPL-3.0.

## Download

Get the latest build from [GitHub Releases](https://github.com/Xihuan520/Qinghuan-Box/releases/latest).

| Platform | Packages | Notes |
| --- | --- | --- |
| Android | APK for `arm64`, `armv7` and `amd64` | Most phones use `arm64` |
| Windows 10+ | Installer (`.exe`) or portable `.zip`, x64 and ARM64 | Pick ARM64 on Snapdragon laptops |
| macOS 12+ | DMG for Apple Silicon and Intel | See the first-launch note below |
| Linux | `.deb`, `.rpm` and AppImage, x64 and ARM64 | See the tray note below |

**macOS first launch**

The app is not notarized, so macOS may block it on first open. After dragging it to Applications, run
`xattr -dr com.apple.quarantine /Applications/FlClash*.app`, or choose Open Anyway under System Settings > Privacy & Security.

**Linux tray icon**

The tray icon uses StatusNotifierItem. KDE Plasma, XFCE and most panels show it as is; GNOME needs the AppIndicator and KStatusNotifierItem Support extension.

**Unattended desktop**

The core starts only after the disclaimer is accepted. In a headless environment, set
`FLCLASH_ACCEPT_DISCLAIMER=1` to accept it on first launch.

## Usage

**Import a profile from a link.** The `clash://install-config?url=...` form works, as do the `clashmeta://` and `flclash://` schemes.

```text
clash://install-config?url=<URL-encoded subscription link>
```

**Automate on Android.** Tasker, MacroDroid and similar apps can start, stop or toggle the proxy via these actions:

```text
com.follow.clash.action.START
com.follow.clash.action.STOP
com.follow.clash.action.TOGGLE
```

From a computer, the same works over adb:

```bash
adb shell am start -a com.follow.clash.action.TOGGLE
```

## Build from source

You need [Flutter](https://docs.flutter.dev/get-started/install) 3.50 (release builds use 3.50.1),
[Go](https://go.dev/dl/) 1.27 and [Rust](https://www.rust-lang.org/) via rustup. Each desktop platform builds on its own host; Android builds anywhere.

```bash
git clone --recursive https://github.com/Xihuan520/Qinghuan-Box.git
cd Qinghuan-Box
flutter pub get
dart run tool/package.dart android   # or windows, macos, linux
```

Packages land in `dist/`. The Go core and Rust libraries are compiled during the Flutter build.

| Platform | Also needed |
| --- | --- |
| Android | Android SDK with NDK; add `--arch arm64` for a single ABI |
| Windows | GCC (MinGW-w64) and [Inno Setup](https://jrsoftware.org/isinfo.php) 6 |
| macOS | Xcode and Node.js |
| Linux | Debian/Ubuntu build packages and appimagetool |

Run `dart run tool/package.dart --help` for more options.

## Disclaimer

This software is a network proxy tool only. It does not provide any proxy nodes, subscriptions or network access services, and it does not guarantee the availability, security or content of third-party services. Use it in compliance with the laws and regulations of your region; you bear the risks of use.

## Support

Report bugs and request features on [GitHub Issues](https://github.com/Xihuan520/Qinghuan-Box/issues).

<a href="https://star-history.com/#Xihuan520/Qinghuan-Box&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Xihuan520/Qinghuan-Box&type=Date&theme=dark">
    <img alt="Star history" src="https://api.star-history.com/svg?repos=Xihuan520/Qinghuan-Box&type=Date" width="640">
  </picture>
</a>

## License

Released under the [GPL-3.0 license](LICENSE).
