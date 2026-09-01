# Edit Mode

**Edit Mode** is a layout editor for the whole desktop: press **Super + Shift + E** (or right-click the wallpaper → **Edit layout**) and the screen you're on shrinks into a card with a drawer beside it. While it's open you drag things instead of using them — desktop widgets, bar widgets, dock icons and even the lock screen's islands — and every change lands in the same config file the settings pages write, so nothing here is a separate "layout" you have to keep in sync.

Leave with **Escape**, the same shortcut, or the **Done** button. Escape steps back one thing at a time: it first cancels a drag in flight, then closes a menu, then closes the drawer, and only then leaves the mode.

---

## What you can edit

| Surface | How |
|---|---|
| **Desktop widgets** | Drag to move (grid + snap guides as usual). Right-click a widget for **Pin**, its lock-screen behaviour, and **Remove**. Add new ones from the drawer's **Widgets** section — drop them where you want, or click to place at a default spot. Drop a widget onto the drawer to remove it. |
| **Bar** | Every bar widget becomes a handle. Drag within a list or across the three of them (left, center, right); a bar shows where it'll land. Right-click for **Center this** (center list only) and **Remove**. Add from the drawer's **Bar** section, choosing the target list first. |
| **Dock** | Drag icons to reorder pinned apps; drop one on the drawer to unpin. Add pinned apps from the drawer's **Dock** section. |
| **Lock screen** | Switch the tab above the card to **Lockscreen**. The card renders your real lock screen — wallpaper treatment, blur, islands and the lock palette — without starting any authentication. Widgets moved here keep a lock-only position; the drawer's **Lock screen** section toggles which islands show and which widgets appear on the lock. Drag the icons inside an island to reorder it (the password field stays put). **Use desktop layout** forgets the lock-only positions. |

Right-clicking an empty stretch of the **bar** or the **wallpaper** opens a small menu, in and out of the mode. Its first row goes straight into the mode with the drawer already open on whatever you clicked — **Desktop widgets** from the wallpaper, **Bar widgets** from the bar — and clicking it again while the mode is on just swaps the drawer to the other catalogue. Under it sit **Edit layout** / **Done editing** and **Settings**; the wallpaper's menu also offers **Wallpaper & style**.

---

## Undo and redo

**Ctrl + Z** / **Ctrl + Shift + Z** (or the toolbar arrows) walk back through everything done in the current session of the mode — moves, adds, removes, reorders, island toggles. The history is dropped when you leave the mode; what's on disk at that point is the layout.

---

## Multi-monitor

The mode edits the monitor that had focus when you opened it. Other screens keep their desktops at full size and are untouched; leave the mode and open it again on another screen to edit that one.

---

## Motion and reduced motion

Everything the mode animates — the card shrinking, the drawer, menus, drop indicators — follows the shell's animation tiers, so **Appearance → Reduced motion** and the animation speed setting apply to it exactly as they do to the rest of the shell.

---

## Where it's stored

All of it is plain config in `~/.config/illogical-impulse/config.json`, the same keys the settings pages use:

| Key | What |
|---|---|
| `background.activeWidgets` | desktop widgets, their positions, lock behaviour and lock-only positions |
| `background.widgets.enableSnap` | the snap toggle in the toolbar |
| `bar.layouts.{left,center,right}` | the bar lists |
| `dock.order`, `dock.pinnedApps` | the dock |
| `lock.islands.{main,left,right}` | island draw order — leave a key out (or empty) to get the default order; unknown ids are ignored but kept |
| `lock.nowPlaying`, `lock.sports`, `lock.showAlarm`, `lock.showWeather`, `lock.showLockedText`, `lock.security.fingerprint.showIndicator` | the island toggles |

An older shell reading a config written by the mode just ignores the keys it doesn't know; nothing else is rewritten.

---

## Troubleshooting

* **Nothing happens on Super + Shift + E** — the bind lives in the Hyprland keybinds; if you've overridden it in `~/.config/hypr/custom/`, use the wallpaper right-click menu instead, or bind the `quickshell:editModeToggle` global shortcut to another key.
* **The lock preview looks different from the real lock** — the preview uses the same surface and config, but not the live session (no media, no real fingerprint state). Layout and order are exact; content is placeholder.
* **Contract tests** (for contributors): `python3 -m unittest discover -s scripts/tests -p 'test_edit_mode_*.py'` plus `test_lock_preview_contract.py` and `test_lock_islands_contract.py` pin the mode's write scope, the preview's isolation from PAM and the island defaults.
