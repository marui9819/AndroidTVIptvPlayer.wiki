# 节目源、台标、EPG 与合规 / Sources, Logos, EPG and Legal Use

## 中文：项目不提供节目内容

源码、APK 与 Wiki 均不内置直播源、频道 URL、节目列表、直播片段、EPG 或台标。应用提供播放器与管理工具，由用户添加自己有权使用的媒体来源。

### 怎样查找可合法使用的节目源

- 优先向电视台、运营商或版权方获取官方免费流、授权订阅或明确允许的测试地址。
- 可在 GitHub 或互联网使用频道名称、地区、语言与 `official live stream`、`M3U`、`HLS` 等词搜索技术说明；逐条核对来源网站、许可、服务条款和适用法规。
- GitHub 仓库公开、能访问或标有“免费”，都不能单独证明其有转播权。不要绕过登录、付费或 DRM，不要抓取、打包或传播未经授权的直播地址。
- 临时测试结束后，删除本地播放列表和不再需要的频道地址。

### 台标与商标

优先使用电视台官方媒体包并遵守其使用条款。也可在 [Wikimedia Commons](https://commons.wikimedia.org/) 查找单个允许复用的文件；阅读每个文件页的许可证、署名要求和商标说明。仅为播放列表添加 Logo 不代表获得商标或内容授权。

### EPG / 节目表

优先使用电视台官网、运营商或获授权 EPG 服务发布的节目表。EPG 常用 XMLTV 格式，可参考 [XMLTV 格式说明](https://wiki.xmltv.org/index.php/XMLTVFormat)。[iptv-org/epg](https://github.com/iptv-org/epg) 是一个 EPG 获取工具与数据项目，可用于了解工具链和格式；它不代表其中每个数据源都适用于你的使用目的。使用之前请查清各站点条款及数据权利。

### 添加到播放器

在订阅管理中添加文件或远程地址，按列表格式导入；需要节目单时再配置获授权的 EPG 地址。电视显示 QR 后，手机同 LAN 扫码即可编辑和新增订阅，无须电脑中转。不要把私人 URL、带令牌地址或个人订阅列表贴到公开 Issue。

## English: no programme content is bundled

The source code, APK, and wiki do not include live streams, channel URLs, playlists, stream segments, EPG data, or logos. The app supplies playback and management tools; users add media sources they are entitled to access.

### Finding lawful sources

- Prefer official free streams, licensed subscriptions, or test URLs supplied by broadcasters, operators, or rights holders.
- Search GitHub and the web using a channel name, region/language, and terms such as `official live stream`, `M3U`, or `HLS`; verify the origin, license, service terms, and applicable laws for every item.
- A public or accessible GitHub repository, or a “free” label, does not by itself establish redistribution rights. Do not bypass login, payment, or DRM, and do not scrape, package, or redistribute unauthorized streams.
- Remove local playlist entries and test URLs when testing is complete.

### Logos and trademarks

Prefer official broadcaster media kits and follow their terms. You may also search [Wikimedia Commons](https://commons.wikimedia.org/), but inspect the license, attribution requirements, and trademark notes on each file page. Adding a logo to a playlist does not grant rights to the mark or programme content.

### EPG / programme schedules

Prefer official broadcaster schedules or licensed EPG providers. XMLTV is a common format; see the [XMLTV format reference](https://wiki.xmltv.org/index.php/XMLTVFormat). [iptv-org/epg](https://github.com/iptv-org/epg) is an EPG retrieval/tooling project that can help explain workflows and formats; it is not a blanket endorsement of every upstream data source. Review each provider’s terms and data rights.

### Add sources

Add a file or remote URL in Subscription Management. Configure a licensed EPG URL only when you have a source. A phone on the same LAN can scan the TV’s QR code to edit or add subscriptions without a PC relay. Never post private URLs, tokenized links, or personal subscription lists in public issues.