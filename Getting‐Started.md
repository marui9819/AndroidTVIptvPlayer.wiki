# 首次安装与快速开始 / Getting Started

## 中文

### 安装要求

- Android TV 与 Android 手机：最低 Android 5.0 / API 21。
- 当前公开包为 Debug APK，侧载安装。若签名与已安装包不一致，先备份本机订阅后卸载旧包，再安装新包。
- [下载 5xingTV 2.9.124](https://github.com/marui9819/AndroidTVIptvPlayer/releases/download/v2.9.124/5xingTV-v2.9.124-debug.apk)。

### 首次添加节目源

1. 在首页打开“订阅管理”或“导入播放列表”。
2. 添加本地 M3U/M3U8、JSON、TXT 文件或你有权使用的远程播放列表地址。
3. 为订阅设置名称并启用；返回播放界面后按分类浏览频道。
4. 若电视显示节目源二维码，手机连接同一局域网后扫码，可新增或编辑列表并同步到电视；不需要电脑服务。

新安装没有默认节目源，也没有演示频道。项目不会提供可直接播放的节目内容。

### 播放与常用设置

- 在频道列表中选中频道并按确定键播放。
- 设置中可以调整画面比例、频道名/时间/版本显示、音视频预检、缺音恢复、频道历史数量和定时关闭。
- 自动故障后切换开关默认关闭；关闭时播放器会按当前恢复策略重试，不会因单次重试失败就自动跳到别的频道。
- 手机支持竖屏、全屏及系统 PiP；PiP 需要 Android 8.0/API 26 及系统支持。

### 订阅自动刷新

可为订阅开启自动刷新并设置间隔。刷新失败时会按有限次数重试，并保留最后一次有效内容；管理页会显示失败状态。请避免对没有刷新许可的远程服务设置过短间隔。

## English

### Install

- Minimum Android version: Android 5.0 / API 21. The current download is a debug sideload APK.
- If Android reports a signature mismatch, back up local playlists and uninstall the differently signed build before installing.
- [Download 5xingTV 2.9.124](https://github.com/marui9819/AndroidTVIptvPlayer/releases/download/v2.9.124/5xingTV-v2.9.124-debug.apk).

### Add your first playlist

1. Open Subscription Management or Import Playlist from the home screen.
2. Add a local M3U/M3U8, JSON, or TXT file, or a remote playlist URL you are authorized to use.
3. Name and enable the subscription, then return to the player and browse by group.
4. If the TV shows a playlist QR code, scan it with a phone on the same LAN to add or edit playlists and sync them to the TV. No PC service is required.

A fresh installation includes no default playlist or demo channels. No playable programme content is supplied by the project.

### Playback and settings

- Select a channel in the list and press OK to play.
- Settings include picture scaling, channel/time/version overlays, audio/video preflight, missing-audio recovery, history size, and a sleep timer.
- Automatic channel switching after recovery is off by default. With it off, the player follows its retry policy without jumping to another channel after one failed retry.
- Phones support portrait, full screen, and system PiP. PiP requires Android 8.0/API 26 and device support.

### Scheduled playlist refresh

Each subscription can have an automatic refresh interval. Failed refreshes receive a bounded number of retries, and the last valid playlist is retained. Avoid aggressive refresh schedules for services that do not permit them.