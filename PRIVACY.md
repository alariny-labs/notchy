# Privacy

NotchIsland runs entirely on your Mac.

- It does not send any data anywhere, and has no analytics or accounts. The 3D worker clock is a small web page stored inside the app and never goes online. Its wallpaper version has a "network" entitlement only because macOS needs it to show any web page, even a local one.
- **Screen savers:** "Add to my Mac" copies a clock to `~/Library/Screen Savers`. "Remove from my Mac" deletes it.
- **Clipboard history** is saved only on your Mac at `~/Library/Application Support/NotchIsland/clips.json` (readable only by you). Items marked secret by password managers are skipped. Use **Clear** in the Clipboard tab to remove unstarred items, or delete that file.
- **Word suggestions** (opt-in Touch Bar mode) keep the word you are typing in memory only, never save it, and macOS blocks key reading in password fields.
- **Audio capture** (Visualizer, Ambient) only measures loudness to animate the Touch Bar. Nothing is recorded or stored.
- **Settings** (position, healthy-work times, snippets, shortcuts) are saved locally in your user folder.

Questions: https://yahya.alariny.org/
