# Mac Tools downloads

[Download the latest Mac Tools release](https://github.com/diamondplated/mac-tools-releases/releases/latest)

Mac Tools is one native Mac app that installs, opens, updates, and configures nine apps:

| App | What it does | Requires |
| --- | --- | --- |
| DockPeek | Dock window previews, an ⌥Tab window switcher, Dock click actions, and saved window layouts | macOS 14+ |
| ScreenWren | Screenshots, region recording, markup, redaction, and text recognition | macOS 26+ |
| ScrollSplit | Mouse-wheel direction, speed, and side buttons, without changing trackpad gestures | macOS 14+ |
| LinkRoutes | Send websites to chosen browsers and profiles, and files to chosen apps | macOS 14+ |
| StayLit | Keep the Mac awake, and use the brightness and volume keys with an external display | macOS 14+ |
| MixBar | A volume slider, mute, and output device for each app | macOS 14.2+ |
| RightHere | New File, Open Terminal Here, and Copy Path in Finder's right-click menu | macOS 14+ |
| Latent | Folder-first photo viewer with local enhancement | macOS 14+, Apple silicon |
| Sift | Explore CSV, Parquet, JSON, and Excel files | macOS 14+ |

Mac Tools itself requires macOS 14 or newer.

All nine apps are included in the download, so installing them works offline. Open Mac Tools and use the **Library** to install, update, or open each one.

Releases from 1.7.0 on are signed with an Apple Developer ID and **notarized by Apple**, so macOS opens them without the "Open Anyway" step. Releases up to 1.6.0 used the project's own local certificate. Updating from one of those makes macOS ask for each app's permissions once more.

Mac Tools updates itself automatically and verifies the signed update feed and downloaded archive against its embedded release key. After it updates, choose **Update** in the Library to install the newer versions of your apps.

The standalone ScreenWren releases are no longer updated; ScreenWren now ships only in Mac Tools.

This repository contains public downloads, release metadata, and update feeds. Application source is public at [diamondplated/mac-apps](https://github.com/diamondplated/mac-apps). Signing keys and credentials are not published. To report a security problem, see [SECURITY.md](SECURITY.md).
