# 构建、版本与贡献 / Build, Releases and Contribution

## 中文：本地构建

### 环境准备

- Android Studio，或兼容的命令行 Android SDK。
- JDK 17（以仓库当前 Gradle/Android Gradle Plugin 配置为准）。
- 安装仓库 Gradle Wrapper 指定版本所需的 Android SDK 与 Build Tools；当前项目使用 compile/target SDK 34。
- 克隆本仓库后，在项目根目录执行命令。首次构建需要联网下载 Gradle 和 Maven 依赖。

### 生成 Debug APK

macOS / Linux：

    ./gradlew assembleDebug

Windows PowerShell：

    .\gradlew.bat assembleDebug

生成文件通常位于：

    app/build/outputs/apk/debug/app-debug.apk

这是用于测试和手动安装的 Debug 构建。它不等同于经过商店签名、发布渠道验证的正式发行包。安装前检查应用 ID、版本号和设备兼容性；升级时保留签名一致性。

### 版本号

版本名称和内部版本号在 app 模块的 Gradle 配置中维护（通常为 versionName 与 versionCode）。发布新 APK 前递增内部版本号并更新版本名称，再通过 CI 或本地 Gradle 构建生成安装包。不要仅凭文件名判断 APK 版本；可在 Android 应用信息中核对版本。

### GitHub Actions 与 Release

仓库的 Actions 页面显示自动构建状态和日志；Release 页面提供已发布 APK 与版本说明。下载前核对 Release 标签、资产名称与校验值。Debug APK 仅供自行评估；不要把 Debug 包描述为 Google Play 或其他商店正式签名版。

## 贡献流程

1. 先搜索现有 Issue，并提供 Android 版本、设备型号、应用版本和可复现步骤。
2. 对行为变化说明目标设备与遥控器/触摸操作；优先保持 Android TV 遥控操作明确、焦点高亮可见。
3. 代码修改集中在一个主题；提交前检查差异、资源和最低 API 兼容性。
4. 播放器修改应在模拟器之外尽量用目标电视/手机验证；模拟器成功不能证明厂商解码器兼容。
5. 不提交 APK 之外的大型生成文件、播放列表、数据库、日志、密钥或用户数据。

## 安全与版权

请勿把未获授权的播放列表、流 URL、平台令牌、Cookie、设备日志或个人数据提交到公开仓库或 Issue。只贡献播放器与管理功能；节目源由使用者自行提供，并自行确认权利与服务条款。

## English: local build

### Prerequisites

- Android Studio or a compatible command-line Android SDK.
- JDK 17, subject to the Gradle and Android Gradle Plugin versions pinned by the repository.
- Android SDK and Build Tools required by the Gradle Wrapper; the project currently compiles/targets SDK 34.
- Clone the repository and run commands from its root. The first build downloads Gradle and Maven dependencies.

### Build a debug APK

macOS / Linux:

    ./gradlew assembleDebug

Windows PowerShell:

    .\gradlew.bat assembleDebug

The APK is normally written to:

    app/build/outputs/apk/debug/app-debug.apk

This is a debug build for evaluation and sideloading, not a store-signed production release. Verify the application ID, version, and device compatibility before installing. Updates require a compatible signing identity.

### Versioning

The app module’s Gradle configuration maintains the version name and internal version code (commonly versionName and versionCode). Increment the internal code and update the displayed version for each new APK, then build locally or through CI. Do not infer the installed version from the filename alone; check Android app information.

### GitHub Actions and releases

Use Actions for build status and logs, and Releases for published APKs and release notes. Verify the release tag, asset name, and checksum before installation. Describe debug APKs accurately; they are not Google Play or other store-signed packages.

## Contributing

1. Search existing issues first. Include Android version, device model, app version, and reproducible steps.
2. For behavior changes, state the target device and remote/touch interaction. Keep TV focus and selection states obvious.
3. Keep changes focused and review resources and minimum-API compatibility.
4. Validate player changes on target TVs/phones when possible. Emulator success does not prove vendor-decoder compatibility.
5. Do not commit generated bulk files, playlists, stream URLs, databases, logs, secrets, or user data.

## Safety and copyright

Never submit unauthorized playlists, stream URLs, platform tokens, cookies, device logs, or personal data to the public repository or issues. Contributions should improve the player and management tools; users supply sources and verify their own rights and service terms.
