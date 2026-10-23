# 架构、隐私与诊断 / Architecture, Privacy and Diagnostics

## 中文：应用架构

- **界面与交互：** Android TV 页面按遥控器方向键、确定键和返回键设计；手机提供触摸、竖屏/横屏和系统画中画等交互。
- **播放：** 使用 ExoPlayer 2.18.7 与 Android MediaCodec 解码。应用直接向用户配置的节目源或平台 CDN 请求媒体；项目不附带转码服务器、云端中转或直播内容。
- **平台解析：** Huya 与 Douyu resolver 将用户输入的平台房间/地址解析为可交给播放器的流信息。平台签名、接口、CDN 与直播政策可能变化，解析成功和持续播放均受平台端控制。
- **订阅与频道：** Room SQLite 数据库保存订阅、频道及频道状态；应用设置保存在本机偏好配置中。首次安装不附带频道列表。
- **手机管理：** 电视显示节目源管理二维码后，手机浏览器通过同一局域网直接打开电视上的本地管理页，可编辑、新增和保存订阅；不需要电脑或外部云服务。二维码含有访问凭据，勿公开分享；仅在可信网络中使用。

## 隐私与诊断

应用的播放日志服务为局域网只读 HTTP 端点，绑定电视当前 LAN IPv4，并在播放进程运行时提供有限大小、经过脱敏的内存日志。它不是云端日志平台；同一局域网内能连接电视的设备可能访问该端点。避免在不可信 Wi-Fi 下使用或分享端点；公开报告前仍应检查日志中是否含设备、频道或网络信息。

订阅地址可能包含账号、令牌或个人信息。请勿把二维码、订阅 URL、Cookie、平台签名参数、日志、数据库或诊断导出上传到公开仓库、Issue 或截图。清除应用数据或卸载可能删除本机保存的订阅和设置；请先用应用提供的方式备份自己有权保存的数据。

## 数据路径概览

    用户提供播放列表 / 平台地址
                ↓
    本机订阅数据库与频道目录
                ↓
    resolver（仅适用平台地址）→ 媒体 URL 与请求头
                ↓
    ExoPlayer → 电视/手机 MediaCodec

    手机浏览器 ──同一局域网、二维码授权──> 电视本地订阅管理页
    浏览器/电脑 ──局域网只读 HTTP──> 播放器有界诊断日志

播放器不接收、托管或分发直播内容，也不把媒体流经由项目服务器转发。

## English: architecture

- **UI and interaction:** Android TV screens are designed for D-pad, select, and back keys. Phones provide touch layouts, portrait/landscape behavior, and Android Picture-in-Picture where supported.
- **Playback:** The app uses ExoPlayer 2.18.7 and Android MediaCodec. It requests media directly from user-configured sources or platform CDNs. This project does not bundle a transcoding server, cloud relay, or live content.
- **Platform resolvers:** Huya and Douyu resolvers turn user-provided room/page addresses into stream information for the player. Platform signatures, APIs, CDNs, and policies can change; availability and continuity remain under provider control.
- **Subscriptions and channels:** A local Room SQLite database stores subscriptions, channels, and channel state; app settings are stored in local preferences. A fresh install includes no channel list.
- **Phone management:** Scan the TV’s source-management QR code with a phone on the same LAN. Its browser connects directly to a local page hosted by the TV to edit, add, and save subscriptions. No PC or external cloud service is required. The QR code carries access credentials: do not publish it, and use it only on a trusted network.

## Privacy and diagnostics

The playback log endpoint is a read-only HTTP service on the TV’s current LAN IPv4 address. While the playback process is running, it serves a size-bounded, sanitized in-memory log. It is not a cloud logging service; devices that can reach the TV on the same LAN may be able to read it. Avoid using or sharing the endpoint on untrusted Wi-Fi, and review logs for device, channel, or network details before making a public report.

Playlist URLs may contain account data, tokens, or other personal information. Do not upload QR codes, subscription URLs, cookies, platform signature parameters, logs, databases, or diagnostic exports to public repositories, issues, or screenshots. Clearing app data or uninstalling may remove local subscriptions and settings; export only data you are entitled to retain.

## Data flow

    User-provided playlist / platform address
                    ↓
    Local subscription database and channel catalog
                    ↓
    Resolver (supported platform URLs only) → media URL and request headers
                    ↓
    ExoPlayer → TV/phone MediaCodec

    Phone browser ──same LAN, QR authorization──> TV's local subscription page
    Browser/computer ──LAN read-only HTTP──> bounded playback diagnostics

The player does not receive, host, or distribute live content, and it does not relay media through a project-operated server.
