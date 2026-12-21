# NotchIsland

A free Mac menu-bar app that turns the top of your screen into a small "island": music, timer, system stats, drives, clipboard history, screenshots, a healthy-work reminder, and a whole set of Touch Bar modes.

Made by **[Alariny Labs](https://yahya.alariny.org/)**.

> **Status: early release.** Built and tested on a MacBook Pro 13" M1 (2020). It should work on other Apple Silicon Macs, but I have not tested M2 to M5 yet. If it works (or not) on your Mac, please tell me with the issue template.

## Download
Get the latest `NotchIsland-<version>.zip` from the **[Releases](../../releases)** page.

## Install
1. Unzip the file and drag **NotchIsland.app** into your **Applications** folder.
2. The app is not signed by Apple (no paid developer account yet), so macOS blocks it the first time:
   - **macOS 15 (Sequoia) or newer:** open the app once and close the warning. Then go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
   - **macOS 13 and 14:** **right-click the app → Open → Open**.

   If macOS still refuses, run this once in Terminal:
   `xattr -dr com.apple.quarantine /Applications/NotchIsland.app`
3. Hover over the top-center of your screen. The capsule icon in the menu bar has **Start at login**, snippet and shortcut editors, and Quit.

Requires macOS 13 (Ventura) or newer. Built for Apple Silicon (M1 to M5); the release notes say whether an Intel build is included.

## What it does
| Tab | What you get |
|---|---|
| Health | Healthy work mode: after 30 min of real work, a full-screen 2-minute rest screen (times are adjustable) |
| Touch Bar | Visualizer, camel/cat/dog pets that fight and jump, system graph, pomodoro, clipboard, runner game, ambient colors, snippets, shortcuts, window snap, next calendar event, calculator, word suggestions, draw pad, reaction test (only on Macs that have a Touch Bar) |
| Music | Now playing with controls, when macOS lets the app read it |
| Timer | Countdown with presets |
| System | CPU load, RAM details, swap, temperatures, fans (if your Mac has one), volume, keep awake |
| Clipboard | Last 200 copies, saved on your Mac, star ★ items to keep them on top |
| Screenshot | Area or full screen to Desktop, or area to clipboard |
| Drives | Every drive with free space and eject |
| Apps | Running apps with a Stop button |

## Healthy work mode password
The rest screen can only be skipped with a password. In this public build it is fixed: **`123456`**.
It cannot be changed in the public version. If you want an editable build, [contact me](https://yahya.alariny.org/).

## Permissions (asked only when you use the feature)
| Permission | Used for |
|---|---|
| Screen & System Audio Recording | Touch Bar visualizer and ambient colors (audio only, never screenshots of your screen) and the Anghami window title |
| Accessibility | Pasting snippets and clipboard items, typing a suggested word |
| Input Monitoring | Word suggestions only |
| Calendar | Next event |
| Automation (System Events) | Snap windows |

Nothing leaves your Mac. See [PRIVACY.md](PRIVACY.md).

## Known limits
- **Music tab:** newer macOS versions block apps like this from reading "now playing", so the tab hides itself when no song can be read.
- **Fan control** is experimental and asks for your admin password each time. Auto or a restart restores normal control.
- **Touch Bar** modes use a private macOS feature that a future update could break.
- **Rest screen** is a soft block: it covers the screen and disables quitting and app switching, but cannot stop a hard power-off.
- Not available on the Mac App Store.

## Work with Alariny Labs
Have a tool idea, a bug, or want to collaborate? Use the [issue templates](../../issues/new/choose) or reach me at **https://yahya.alariny.org/**.

## License
Free to use. See [LICENSE](LICENSE). The source code is not published.
