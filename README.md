# NotchIsland

A free Mac menu-bar app that turns the top of your screen into a small "island": music, timer, system stats, drives, clipboard history, screenshots, a healthy-work reminder, and a whole set of Touch Bar modes.

Made by **[Alariny Labs](https://yahya.alariny.org/)**.

> **Status: early release.** Built and tested on a MacBook Pro 13" M1 (2020). It should work on other Apple Silicon Macs, but I have not tested M2 to M5 yet. If it works (or not) on your Mac, please tell me with the issue template.

## Download
Get the latest `NotchIsland-<version>.zip` from the **[Releases](../../releases)** page.

## Install
1. Unzip the file and drag **NotchIsland.app** into your **Applications** folder.
2. The app is not signed by Apple (no paid developer account yet), so the first time: **right-click the app → Open → Open**.
   If macOS still refuses, run this once in Terminal:
   `xattr -dr com.apple.quarantine /Applications/NotchIsland.app`
3. Hover over the top-center of your screen. The capsule icon in the menu bar has **Start at login**, snippet and shortcut editors, and Quit.

Requires macOS 13 (Ventura) or newer. Built for Apple Silicon (M1 to M5); the release notes say whether an Intel build is included.

## What it does
| Tab | What you get |
|---|---|
| Health | Healthy work mode: after 30 min of real work, a full-screen 2-minute rest screen (times are adjustable) |
| Touch Bar | Visualizer, camel/cat/dog pets that fight and jump, system graph, pomodoro, clipboard, runner game, ambient colors, snippets, shortcuts, window snap, next calendar event, calculator, word suggestions, draw pad, reaction test, **motion flow, network flow, key rain (every key you press lights up in RGB colors), ruler in mm** (only on Macs that have a Touch Bar) |
| Music | Now playing with controls, when macOS lets the app read it |
| Timer | Countdown with presets |
| System | CPU load, RAM details, swap, temperatures, fans (if your Mac has one), volume, keep awake |
| Sensors | Every temperature sensor your Mac exposes, battery, fans, plus an optional keyboard-backlight fade (dims when idle, lights up when you type). Only shows what your Mac has |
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
| Input Monitoring | Word suggestions, Key rain and the keyboard-light fade. Key presses are never saved or sent anywhere |
| Calendar | Next event |
| Automation (System Events) | Snap windows |

Nothing leaves your Mac. See [PRIVACY.md](PRIVACY.md).

## Known limits
- **Music tab:** newer macOS versions block apps like this from reading "now playing", so the tab hides itself when no song can be read.
- **Fan control** is experimental and asks for your admin password each time. Auto or a restart restores normal control.
- **Keyboard light** changes the whole keyboard at once (Macs have one light zone, not one per key) and uses a private macOS feature; it hides itself when your Mac does not support it.
- **Tilt / screen-angle sensors** are not used: many Macs, including the 2020 M1 13", do not have them.
- **Touch Bar** modes use a private macOS feature that a future update could break.
- **Rest screen** is a soft block: it covers the screen and disables quitting and app switching, but cannot stop a hard power-off.
- Not available on the Mac App Store.

## Work with Alariny Labs
Have a tool idea, a bug, or want to collaborate? Use the [issue templates](../../issues/new/choose) or reach me at **https://yahya.alariny.org/**.

## License
Free to use. See [LICENSE](LICENSE). The source code is not published.
