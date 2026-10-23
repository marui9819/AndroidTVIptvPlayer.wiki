# 5xingTV / AndroidTVIptvPlayer Wiki

本 Wiki 为 Android TV 与 Android 手机上的 5xingTV 本地 IPTV 播放器提供使用、遥控器操作、兼容性、节目源合规、构建、隐私和故障排查说明。请只添加自己有权访问的节目源。

- 当前版本：2.9.124（versionCode 414），应用 ID：com.tvplayer.app，最低 Android 5.0 / API 21。
- [下载当前 Debug APK](https://github.com/marui9819/AndroidTVIptvPlayer/releases/download/v2.9.124/5xingTV-v2.9.124-debug.apk) · [所有版本](https://github.com/marui9819/AndroidTVIptvPlayer/releases)。
- 本仓库与 APK 不包含频道清单、直播 URL、直播内容、EPG 或台标。

## Wiki 导航

- [首次安装与快速开始](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/Getting%E2%80%90Started) / Getting started
- [电视遥控器操作](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/TV%E2%80%90Remote%E2%80%90Controls) / TV remote controls
- [节目源、台标、EPG 与合规](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/Sources%E2%80%90EPG%E2%80%90and%E2%80%90Legal%E2%80%90Use) / Sources, logos, EPG and legal use
- [设备兼容性与播放故障排查](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/Compatibility-and-Troubleshooting) / Compatibility and troubleshooting
- [构建、版本与贡献](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/Build-and-Contribute) / Build, releases and contribution
- [架构、隐私与诊断](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/Architecture-Privacy-and-Diagnostics) / Architecture, privacy and diagnostics

## 项目定位

播放器为电视遥控器和手机触摸操作提供界面。重点优化 Android 6/7、MStar 等较旧电视的缓冲策略、解码器使用与后台负载；也支持手机竖屏、横屏全屏和系统 PiP。它可管理数百个由用户添加的频道，并适配斗鱼、虎牙等第三方直播平台地址解析。实际播放受源站、平台接口、网络、ROM 与硬件解码器影响，不能保证每个频道或每台设备持续可用。

播放器使用 ExoPlayer 2.18.7 和 Android MediaCodec，不提供媒体内容，不构建视频中转或转码服务器。

## 重要说明：节目源由用户提供

首次安装不预置节目源。请在订阅管理中导入自己拥有、获授权或依法可访问的播放列表。互联网或 GitHub 上公开可找到的 URL 并不自动表示允许转播、下载或再分发。请阅读来源的许可和服务条款；不要在公开 Issue、截图或日志中粘贴私人订阅 URL、令牌或含观看信息的记录。测试后删除不再需要的临时来源。详细说明见[节目源、台标、EPG 与合规](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/Sources%E2%80%90EPG%E2%80%90and%E2%80%90Legal%E2%80%90Use)。

## 参与项目

如果项目对你有帮助，请为仓库点 **Star**。欢迎提交设备型号、Android 版本和可复现步骤；排障报告请移除私人节目源地址、认证参数和个人信息。

## English

This wiki documents 5xingTV, a local IPTV player for Android TV and Android phones. It covers setup, remote controls, compatibility, lawful playlist use, builds, privacy, and troubleshooting. Add only sources you are authorized to use.

- Current version: 2.9.124 (versionCode 414), application ID com.tvplayer.app, minimum Android 5.0 / API 21.
- [Download the current Debug APK](https://github.com/marui9819/AndroidTVIptvPlayer/releases/download/v2.9.124/5xingTV-v2.9.124-debug.apk) · [All releases](https://github.com/marui9819/AndroidTVIptvPlayer/releases).
- The repository and APK contain no channel list, stream URL, programme content, EPG data, or channel logos.

### Wiki navigation

- [Getting Started](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/Getting%E2%80%90Started)
- [TV Remote Controls](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/TV%E2%80%90Remote%E2%80%90Controls)
- [Sources, Logos, EPG and Legal Use](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/Sources%E2%80%90EPG%E2%80%90and%E2%80%90Legal%E2%80%90Use)
- [Compatibility and Troubleshooting](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/Compatibility-and-Troubleshooting)
- [Build, Releases and Contribution](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/Build-and-Contribute)
- [Architecture, Privacy and Diagnostics](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/Architecture-Privacy-and-Diagnostics)

### Project overview

The player provides a remote-first TV interface and touch-friendly phone layouts. It focuses on older Android 6/7 and low-spec MStar TVs by tuning buffering, decoder use, and background work; it also supports phone portrait, landscape full screen, and system PiP. Users can manage hundreds of channels they add themselves, and the app includes stream-resolution adapters for services such as Douyu and Huya. Real playback depends on the source, platform APIs, network, ROM, and hardware decoders; uninterrupted playback is not guaranteed on every channel or device.

The player uses ExoPlayer 2.18.7 and Android MediaCodec. It does not provide media content or run a video relay/transcoding server.

### User-provided sources

No playlist is bundled with a fresh install. Import a list you own, are licensed to use, or may lawfully access. A URL being publicly visible on GitHub or the web does not grant rebroadcast, download, or redistribution rights. Review source licenses and terms. Do not paste private subscription URLs, tokens, or viewing data into public issues, screenshots, or logs. Remove temporary test sources when no longer needed. See [Sources, Logos, EPG and Legal Use](https://github.com/marui9819/AndroidTVIptvPlayer/wiki/Sources%E2%80%90EPG%E2%80%90and%E2%80%90Legal%E2%80%90Use).

### Contribute

If this project is useful, please **Star the repository**. Device models, Android versions, and reproducible steps are welcome. Remove private source URLs, authentication parameters, and personal information from diagnostic reports.
