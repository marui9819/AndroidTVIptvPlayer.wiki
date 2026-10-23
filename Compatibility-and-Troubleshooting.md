# 设备兼容性与播放故障排查 / Compatibility and Troubleshooting

## 中文：兼容范围

应用最低版本为 Android 5.0（API 21）。面向 Android TV、电视盒子和 Android 手机；界面按遥控器与触摸操作分别适配。对 Android 6/7、MStar 等较旧电视，播放器会采用较保守的缓冲、解码器和后台任务策略。设备型号、ROM、编解码器和节目源差异很大，因此“可安装”不等于所有频道都能播放，也不能保证每个频道持续流畅。

### 低配置设备的限制

- 4K、高帧率、HEVC/AV1、5.1 声道及高码率流可能超出老电视的解码能力。
- 播放清晰度取决于源站提供的变体；低配置设备建议先选用 720p/1080p、H.264、AAC、立体声的合法测试流。
- 关闭不需要的后台检测或 EPG 加载，并确保电视留有足够内存与散热空间。
- 斗鱼、虎牙等平台的签名 URL、CDN、接口和转码策略可能变化；平台端变化会导致解析或接片失败。

## 常见问题

### 一直缓冲、播放失败或自动退出

1. 用同一设备测试一个你有权使用的稳定 HLS 测试流，确认网络与播放器基本正常。
2. 检查源是否过期、需要登录、地域受限或要求特定请求头；不要公开发布带令牌的 URL。
3. 记录频道显示名称、设备型号、Android 版本、应用版本、发生时间和复现步骤。
4. 如启用诊断日志，分享前先移除订阅地址、认证参数、IP、个人信息和观看记录。

### 有画面但没有声音

可能原因包括源本身没有音轨、音频编码不受设备硬件解码器支持、声道布局不兼容、轨道切换或平台返回的流变体不同。对比同一频道另一种授权源和另一设备；若可复现，提供是否有画面、静音发生时间、设备/Android/API 与应用版本。不要上传私有播放 URL。

### 画面变形、冻结或音画不同步

先测试另一条分辨率和编码格式明确的合法流，并尝试停止后重新进入频道。若只在频道续签、切换源或切片边界后发生，报告触发动作和大致间隔。老旧厂商解码器可能在分辨率变化或长时间播放时出现设备特定问题。

### 手机画中画或旋转问题

确认 Android 系统和厂商 ROM 支持 PiP；从系统设置允许应用画中画。部分系统会限制后台播放或在省电模式下结束应用。请同时报告手机型号、Android 版本和屏幕方向。

## 提交有效问题报告

请附应用版本、设备型号、Android 版本/API、频道名称（可匿名化）、发生时间、预期与实际结果、复现步骤，以及精简且脱敏的日志。不要附真实节目源 URL、访问令牌、Cookie、家庭公网地址或完整用户数据库。

## English: compatibility

The minimum supported OS is Android 5.0 (API 21). The app targets Android TV, TV boxes, and Android phones, with separate remote-first and touch-friendly interactions. Older Android 6/7 and MStar devices receive conservative buffering, decoder, and background-work settings. Installability does not guarantee that every stream works: device model, ROM, codecs, and source behavior vary.

### Low-spec device limits

- 4K, high-frame-rate, HEVC/AV1, 5.1-channel, and high-bitrate streams may exceed older decoders.
- Available quality depends on the provider. For lawful testing on older TVs, start with 720p/1080p H.264, AAC, stereo streams.
- Disable background checks or EPG work you do not need, and leave adequate memory and ventilation.
- Platform signatures, CDNs, APIs, and transcoding policies for services such as Douyu and Huya can change and break resolution or segment continuity.

## Common issues

### Buffering, playback failure, or returning to the home screen

1. Test a stable HLS sample you are authorized to use on the same device.
2. Check whether the URL expired, requires authentication, is region-restricted, or needs request headers. Never post tokenized URLs publicly.
3. Record the displayed channel name, device, Android and app versions, time, and reproduction steps.
4. If diagnostics are enabled, redact subscription URLs, auth parameters, IP addresses, personal data, and viewing history before sharing.

### Video without sound

The source may lack an audio track, use a codec or channel layout unsupported by the hardware decoder, or return a different rendition after a refresh. Compare another authorized source and another device. Report whether video remains visible and when silence begins, plus device/OS/API/app versions. Do not upload private playback URLs.

### Distorted/frozen video or audio/video desynchronization

Try a lawful stream with a known resolution and codec, then stop and reopen the channel. If the issue follows a refresh, source switch, or segment boundary, report the action and approximate interval. Legacy vendor decoders can have device-specific problems after resolution changes or long playback.

### Phone PiP or rotation

Confirm that Android and the vendor ROM support PiP, and allow it in system settings. Some ROMs restrict background playback or stop apps in battery-saving mode. Include the phone model, Android version, and orientation.

## Useful issue reports

Include app version, device model, Android version/API, an anonymized channel label, time, expected and actual behavior, reproduction steps, and a short redacted log. Never attach real playlist URLs, tokens, cookies, public home IPs, or a complete user database.
