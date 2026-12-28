# NotchIsland

A free Mac app that turns the top of your screen into a small "island" with a timer, system stats, sensors, drives, clipboard history, screenshots and a healthy-work reminder. It also adds animated Touch Bar modes, and seven live clocks you can use as **screen savers** and **wallpapers**.

Made by **[Alariny Labs](https://yahya.alariny.org/)**.

![The 3D worker clock: two workers with a ladder changing 11:35 to 11:36](images/worker-clock.png)

*The 3D worker clock. A small crew changes the digits by hand, just in time for the next minute.*

**[Download](../../releases)** · **[What's new](CHANGELOG.md)** · **[Privacy](PRIVACY.md)** · **[Report a problem](../../issues/new/choose)**

> **Early release.** Built and tested on one Mac: a MacBook Pro 13" M1 (2020). It should work on other Apple Silicon Macs, but I have not tested M2 to M5, Macs with a notch, or Intel. If it works (or not) on your Mac, please tell me with the issue template.

## Install
1. Download `NotchIsland-<version>.zip` from **[Releases](../../releases)** and unzip it.
2. Drag **NotchIsland.app** into your **Applications** folder.
3. Open it. macOS will block it the first time, because the app is not notarized by Apple (I have no paid developer account yet).
   Go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway**. On macOS 14 or older, you can also right-click the app and choose **Open**.
4. Hover over the top-center of your screen. The capsule icon in the menu bar has **Start at login**, the snippet and shortcut editors, and Quit.

If macOS still refuses, run this once in Terminal:

```
xattr -dr com.apple.quarantine /Applications/NotchIsland.app
```

**Needs:** macOS 13 (Ventura) or newer. Live wallpapers need macOS 26 or newer. The release notes say which processors each version supports.

**Updating:** quit NotchIsland, then replace the old app with the new one. If you added screen savers, open the moon tab and click **Update** on each one.

## What it does
| Tab | What you get |
|---|---|
| Health | After 30 minutes of real work, a full-screen 2-minute rest screen. You can change both times |
| Touch Bar | Visualizer, pets, runner game, system graph, pomodoro, clipboard, snippets, shortcuts, window snap, next calendar event, calculator, word suggestions, draw pad, reaction test, motion and network flow, key rain and a ruler. Only on Macs with a Touch Bar |
| Music | Now playing with controls, when macOS lets the app read it |
| Timer | Any time in hours, minutes and seconds, with presets and quick add buttons |
| System | CPU load, memory, swap, temperatures, fans (if your Mac has one), volume, keep awake |
| Sensors | Every temperature sensor your Mac exposes, battery and fans, plus an optional keyboard light that dims when you stop typing |
| Clocks (moon) | Seven clocks to preview and add to your Mac as screen savers |
| Clipboard | Last 200 copies, saved on your Mac. Star items to keep them on top |
| Screenshot | Area or full screen to the Desktop, or area to the clipboard |
| Drives | Every drive with its free space and an eject button |
| Apps | Running apps with a Stop button |

Features your Mac has no hardware for hide themselves.

## Clocks: screen savers and live wallpapers
Worker clock (3D), Big clock, Desert caravan, Camel runner, Coral reef, Orbit clock and Aurora.

**As a screen saver**
1. Open the moon tab, pick a clock and click **Preview**. Move the mouse to close it.
2. Click **Add to my Mac**. The Wallpaper page of System Settings opens.
3. Click **Screen Saver** and choose your clock.

The start time and the password are in System Settings > Lock Screen. **Remove from my Mac** takes the clock out again.

**As a live wallpaper (macOS 26 or newer, experimental)**

Open System Settings > Wallpaper and pick a clock from the **NotchIsland** group. A moving wallpaper uses some battery; Big clock is the lightest.

## Rest screen password
The rest screen can only be skipped with a password. In this public version it is always **`123456`**. If you want a version with your own password, [contact me](https://yahya.alariny.org/).

## Permissions
macOS asks for these only when you use the feature.

| Permission | Used for |
|---|---|
| Screen & System Audio Recording | Touch Bar visualizer and ambient colors (sound level only), your own screenshots, and the Anghami song title |
| Accessibility | Pasting snippets and clipboard items, typing a suggested word |
| Input Monitoring | Word suggestions, key rain and the keyboard light. Key presses are never saved or sent |
| Calendar | Next event |
| Automation (System Events) | Window snap |

Nothing leaves your Mac. See [PRIVACY.md](PRIVACY.md).

## Known limits
- **Private macOS features:** live wallpapers, Touch Bar modes and the keyboard light use parts of macOS that Apple does not document. A macOS update can break them.
- **Music:** newer macOS versions block apps like this from reading the current song. The tab hides itself when it can't read one.
- **Fan control** is experimental and asks for your admin password each time. Auto or a restart brings back normal control.
- **Keyboard light** changes the whole keyboard at once, not single keys.
- **Rest screen** is a soft block. It covers the screen and stops quitting and app switching, but it can't stop a hard power-off.

## Uninstall
1. If you use a NotchIsland wallpaper or screen saver, choose another one in System Settings first.
2. In the moon tab, click **Remove from my Mac** for each clock you added.
3. Turn off **Start at login** in the menu, quit the app and move it to the Trash.
4. To delete your saved clipboard history too, remove `~/Library/Application Support/NotchIsland`.

## Work with Alariny Labs
Do you have a tool idea, a bug, or want to work together? Use the [issue templates](../../issues/new/choose) or reach me at **https://yahya.alariny.org/**.

## License and credits
NotchIsland is free to use. See [LICENSE](LICENSE). The source code is not published.

It includes parts of these open-source projects, all under the MIT license: [three.js](https://github.com/mrdoob/three.js) (3D worker clock), [Phosphene](https://github.com/kageroumado/phosphene) and [Loopscape](https://github.com/akklimoff/loopscape) (live wallpapers). Their license texts are inside the app and in [THIRD-PARTY.txt](THIRD-PARTY.txt).
