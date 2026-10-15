# FileExplorer user guide

The screenshots and manual show the current development interface. The [latest public release](https://github.com/60plus/Decky-FileExplorer/releases/latest) may not include every feature shown yet.

![FileExplorer: Two panels. One controller.](https://raw.githubusercontent.com/60plus/Decky-FileExplorer/main/images/cover.png)

Manage files on your **SteamOS PC or handheld** without leaving Gaming Mode.
FileExplorer opens two folders side by side, with controller controls for copying,
archive browsing, text editing, image previews, audio/video playback and network shares.

This manual describes **FileExplorer**. The screenshots were captured from the
installed plugin on a SteamOS PC and ROG Ally handheld, using demonstration files and real LAN discovery
results. Steam supplies the button glyphs for the active controller.

## Choose a guide

| I want to… | Guide |
| --- | --- |
| Install the plugin or update the installed ZIP | [Installation](https://github.com/60plus/Decky-FileExplorer/wiki/Installation) |
| Choose a Handheld or Steam PC profile and customize it | [First setup](https://github.com/60plus/Decky-FileExplorer/wiki/First-Setup) |
| Learn the controls and use the two panels | [Everyday use](https://github.com/60plus/Decky-FileExplorer/wiki/Daily-Use) |
| Set up the layout, keyboard and controller hints on a handheld | [Handheld guide](https://github.com/60plus/Decky-FileExplorer/wiki/Handheld-Guide) |
| Copy or move files and leave a transfer running | [Copying and background jobs](https://github.com/60plus/Decky-FileExplorer/wiki/Copy-and-Background-Jobs) |
| Create an archive, browse it or extract selected files | [Archives](https://github.com/60plus/Decky-FileExplorer/wiki/Archives) |
| Add a non-Steam application or open a game's folder | [Steam integration](https://github.com/60plus/Decky-FileExplorer/wiki/Steam-Integration) |
| Edit TXT, CFG, JSON or other small text files | [Text editor](https://github.com/60plus/Decky-FileExplorer/wiki/Text-Editor) |
| View pictures and switch between them with the controller | [Image viewer](https://github.com/60plus/Decky-FileExplorer/wiki/Image-Viewer) |
| Play audio and video with the controller | [Media player](https://github.com/60plus/Decky-FileExplorer/wiki/Media-Player) |
| Check audio, video and text file support | [Supported formats](https://github.com/60plus/Decky-FileExplorer/wiki/Supported-Formats) |
| Browse all handheld feature screenshots | [Handheld gallery](https://github.com/60plus/Decky-FileExplorer/wiki/Handheld-Gallery) |
| Find a NAS, connect to SMB or open a mounted share | [Network shares](https://github.com/60plus/Decky-FileExplorer/wiki/Network-Shares) |
| Show hidden files, change sorting or empty Trash | [Settings and Trash](https://github.com/60plus/Decky-FileExplorer/wiki/Settings-and-Trash) |
| Understand the implementation | [How it works](https://github.com/60plus/Decky-FileExplorer/wiki/How-It-Works) |
| Resolve an error or collect useful diagnostics | [Troubleshooting](https://github.com/60plus/Decky-FileExplorer/wiki/Troubleshooting) |

## Your first copy

1. Open **Decky → FileExplorer → Launch FileExplorer**.
2. Use **L1 / LB** for the left panel and open your source folder.
3. Use **R1 / RB** for the right panel and open the destination folder.
4. Return to the source panel. Press **X** on each item you want to copy.
5. Press **Y**, check the destination in the confirmation and choose **Copy**.

The copy continues if you close FileExplorer. Reopen it to see progress, or let
the notifications report **25%, 50%, 75% and completion**.

| SteamOS PC | SteamOS handheld |
| --- | --- |
| [![Two file panels on PC](https://raw.githubusercontent.com/60plus/Decky-FileExplorer/main/images/screenshots/pc-two-panels-c507ff7187f6.png)](https://github.com/60plus/Decky-FileExplorer/blob/main/images/screenshots/pc-two-panels-c507ff7187f6.png) | [![Two file panels on handheld](https://raw.githubusercontent.com/60plus/Decky-FileExplorer/main/images/screenshots/handheld-two-panels-f825575c3911.png)](https://github.com/60plus/Decky-FileExplorer/blob/main/images/screenshots/handheld-two-panels-f825575c3911.png) |

## What this version includes

The compact Decky sidebar contains **Launch FileExplorer**, **Settings**, **Update**
and **About**. The file manager fills the available space on handhelds and smaller
screens, and uses a centered window on large displays. The other pages stay in
the sidebar. About shows the version, plugin icon and 60plus logo.

The **Update** page checks the
[latest release](https://github.com/60plus/Decky-FileExplorer/releases/latest),
verifies the download and opens Decky's installation prompt. Startup checks notify
once per OS boot when an update is available and can be disabled in Settings.

The recorded test environments are a **SteamOS PC and a ROG Ally handheld**, both
running **SteamOS 3.8.28 with Decky Loader 3.2.10**. See the
[verification notes](https://github.com/60plus/Decky-FileExplorer/blob/main/docs/TESTING.md) for the checks and their limits. Browse the
[PC gallery](https://github.com/60plus/Decky-FileExplorer/blob/main/docs/SCREENSHOTS.md) or [handheld gallery](https://github.com/60plus/Decky-FileExplorer/wiki/Handheld-Gallery), or start
with the [handheld setup and controls guide](https://github.com/60plus/Decky-FileExplorer/wiki/Handheld-Guide).
