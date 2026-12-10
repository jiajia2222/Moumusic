<div align="center">

<img src="platforms/ios/docs/icon.png" width="140" alt="Moumusic" />

# Moumusic


**A source-driven music client for iOS**

SwiftUI · LX User API sources

仅供学习，请支持正版！⚠️

For educational purposes only. Please support the original work! ⚠️

[![Platform](https://img.shields.io/badge/iOS-26%2B-blue?logo=apple)](#system-requirements)
[![Compatibility](https://img.shields.io/badge/iOS%20Compat-15--18-blue?logo=apple)](#system-requirements)
[![Swift](https://img.shields.io/badge/Swift-6.2-F05138?logo=swift&logoColor=white)](platforms/ios/Package.swift)
[![LGPL-3.0](https://img.shields.io/badge/license-LGPL--3.0-orange)](LICENSE)
[![GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-orange)](COPYING)

</div>

[简体中文](README_CN.md) · **English**

**official website**：
https://music.nadev.xyz

Moumusic is an independent iOS music client. It uses Kumone's native SwiftUI experience as the foundation and LX Music Mobile's source protocol. Public catalog data is used for discovery; audio playback is resolved through LX User API sources imported and enabled by the user.

> Moumusic does not bundle third-party source URLs or provide NetEase login. Add only sources you are authorized to use and follow the terms and copyright rules of each service.

> [!NOTE]
> The Android edition is no longer maintained. Historical source code remains in `platforms/android`. Moumusic now focuses on iOS.

## Features

- LX User API source import from JSON, JavaScript or an online URL
- Source availability checks, enable/switch/delete management
- Kuwo, Kugou, QQ Music, NetEase, Migu and aggregate search
- Source-resolved playback with lyrics, artwork and quality selection
- Native iOS player, queue, synced lyrics, lock-screen controls and Control Center playback controls
- 🚗 **CarPlay (optional)** — in-car music playback, requires Apple CarPlay Audio approval and is disabled by default.
- WidgetKit current-lyrics widget for Home Screen and Lock Screen
- Public NetEase catalog: recommendations, discovery, playlists, comments and playlist import
- Simplified Chinese and English interfaces

## Add a source

On iOS, open **Library → Settings → LX Sources**, choose **Import from File** or **Import from Online URL**, then select and test the source.

The app intentionally does not ship a default third-party provider URL. Imported sources are user configuration and remain the user's responsibility.

## Installation

Download the latest builds from [Releases](https://github.com/jiajia2222/Moumusic/releases). iOS releases are unsigned IPAs and must be installed with your own certificate, AltStore, SideStore, TrollStore or another sideloading tool.

### System requirements

- iOS 26+: Full edition.
- iOS 15–18: Compatibility edition.

Some features and visual effects may differ in the compatibility edition.

## Build

Requires macOS and Xcode. XcodeGen is used to generate the app and WidgetKit extension targets:

```sh
cd platforms/ios/ios
xcodegen generate
xcodebuild -project KumoneIOS.xcodeproj -scheme KumoneIOS -configuration Release -sdk iphoneos build
```

#### CarPlay (optional)

CarPlay audio integration is opt-in, with playback queue, shuffle/repeat controls and album/artist navigation. Apple approval for the restricted `com.apple.developer.carplay-audio` entitlement and a matching App ID and provisioning profile are required. Standard builds do not enable CarPlay.

To enable CarPlay and build:

```sh
cd platforms/ios
make configure-carplay
cd ios
xcodegen generate
xcodebuild -project KumoneIOS.xcodeproj -scheme KumoneIOS -configuration Release -sdk iphoneos build
```

Return to the normal build with:

```sh
cd platforms/ios
make configure
```

## Architecture

```text
platforms/ios/
├── Sources/Kumone/
│   ├── Core/API/          NetEase catalog and LX User API bridge
│   ├── Core/Models/       Track models and lyric parsers
│   ├── Core/Player/       Queue, AVPlayer, lyrics and system playback state
│   ├── Core/Storage/      Settings, account and image cache
│   ├── DesignSystem/      SwiftUI colors, cards, glass surfaces and layout
│   └── Features/          Home, search, library, settings and player pages
├── ios/                   iOS app shell and XcodeGen manifest
├── ios/MoumusicWidget/    WidgetKit current-lyrics extension
├── Scripts/               iOS packaging and release helpers
└── docs/                  Icon and product screenshots
```

## Upstream projects

- [Kumone](https://github.com/missuo/kumone) — native SwiftUI music client foundation and iOS UI direction
- [LX Music Mobile](https://github.com/lyswhut/lx-music-mobile) — source protocol

Moumusic-specific changes are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Upstream code and assets retain their original license obligations.

## License

Moumusic includes the complete [LGPL-3.0-only](LICENSE) and [GPL-3.0-only](COPYING) texts. Apply the license stated by each source file or component. Kumone code remains LGPL-3.0-only and LX Music Mobile code remains Apache-2.0; these obligations are not replaced by Moumusic's project documentation.

<h2 align="center">💖 Support Moumusic</h2>

<p align="center">
  If Moumusic is useful to you, support its continued maintenance on Afdian.<br />
  <a href="https://www.ifdian.net/a/moumou2026">
    <img src="https://img.shields.io/badge/Support%20on%20Afdian-ff5c5c?style=for-the-badge&logo=heart&logoColor=white" alt="Support on Afdian" height="36" />
  </a>
</p>

## Star History

<a href="https://www.star-history.com/?type=date&repos=jiajia2222%2FMoumusic">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=jiajia2222/Moumusic&type=date&theme=dark&legend=top-left&sealed_token=7V-vJu1k6AepIoqrFLS3S_DCHmhVCY19DW-BjSBOohycTR2EimUmGUfb4oBZh4-uCd6-9dhU4c3uQEdcKsjrYn0D-zmPWVGpRHLEPiUn3MkSTCH7kxmoKQ" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=jiajia2222/Moumusic&type=date&legend=top-left&sealed_token=7V-vJu1k6AepIoqrFLS3S_DCHmhVCY19DW-BjSBOohycTR2EimUmGUfb4oBZh4-uCd6-9dhU4c3uQEdcKsjrYn0D-zmPWVGpRHLEPiUn3MkSTCH7kxmoKQ" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=jiajia2222/Moumusic&type=date&legend=top-left&sealed_token=7V-vJu1k6AepIoqrFLS3S_DCHmhVCY19DW-BjSBOohycTR2EimUmGUfb4oBZh4-uCd6-9dhU4c3uQEdcKsjrYn0D-zmPWVGpRHLEPiUn3MkSTCH7kxmoKQ" />
 </picture>
</a>
