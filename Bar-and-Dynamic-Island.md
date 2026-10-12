# Bar & Dynamic Island

The **Bar** is the part of ii-p3drovfx you'll look at the most, so it's built to be shaped rather than accepted: every widget, layout area, visual style and popup on it is assembled from your configuration, not hardcoded. Want a centered clock, a floating pill, a vertical bar on the right edge, or almost nothing at all? All of that is a few clicks away in Settings.

On top of the classic bar concept, ii-p3drovfx adds its own take on the **Dynamic Island** — from a bar that morphs into an adaptive pill, all the way to a fully independent floating activity hub that surfaces media, notifications, file transfers, AI agents and live progress as they happen.

> **Looking for code-level maps?** This page explains what the features do and how to configure them. For auto-generated diagrams and source-linked exploration of the same subsystems, see [ii-p3drovfx on DeepWiki](https://deepwiki.com/P3DROVFX/ii-p3drovfx/1-overview).

---

## One name, three features

"Dynamic Island" shows up in three different places in ii-p3drovfx, and they are **not** the same thing. Getting this straight first will save you some confusion in Settings:

| # | Feature | What it is | Where |
|---|---------|-----------|-------|
| 1 | **Dynamic Island corner style** | A *shape* for the normal Bar: it becomes a centered pill that grows and shrinks with its content | **Settings → Bar → Corner style** |
| 2 | **Floating Dynamic Island** | A completely separate floating surface that reacts to system activity. Requires **Connect** shell mode | **Settings → Dynamic Island** |
| 3 | **Dynamic Island in Bar Center** | The floating island from #2, visually docked into the center of the normal Bar. Uses **Default** shell mode | **Settings → Dynamic Island** |

The first one is still your regular Bar, just wearing a different outfit. The other two are an independent Wayland surface (`modules/ii/dynamicIsland/`) that has its own lifecycle, its own widgets and its own priorities — more on that in the second half of this page.

### About "Dynamic Island in Bar Center"

This mode gives you the best of both: a persistent Bar with an event-driven island living in its center. Because two surfaces have to visually agree with each other, enabling it automatically applies a set of compatibility constraints:

* The Bar moves to the top and shell mode switches to **Default**
* The standalone Floating Dynamic Island is disabled
* Bar auto-hide is disabled and center Bar widgets are hidden
* The Bar background is locked to **Transparent** or **Islands**
* The **Wrapped** and **Edge** screen-rounding modes are locked out (they would float above the island)

These options stay constrained while the mode is active, so you can't accidentally break the illusion. Search stays independent from the island in this mode — it keeps its normal surface.

---

## Quick start

**Shape your Bar** — everything happens in Settings (**Super + I**) → **Bar**:

1. Pick a **position** (top, bottom, or a vertical edge) and a **corner style** — *Hug*, *Float*, *Rect*, or the *Dynamic Island* pill.
2. Pick a **background style** (*Visible*, *Adaptive*, *Transparent*, *Islands*).
3. Arrange the **left / center / right widget lists** — every entry can be shown, hidden or reordered, and many widgets offer multiple visual styles.
4. **Super + J** toggles the Bar any time; scrolling on it adjusts volume or brightness if you leave those enabled.

**Turn on the Floating Dynamic Island:**

1. Open **Settings → Dynamic Island**. The floating island needs **Connect** shell mode — if you're not in it, the page offers a *Switch to connect mode* button right there.
2. Enable **Floating Dynamic Island**.
3. That's it — it wakes up on its own: play some music, let a notification arrive, or start a screen recording and watch it appear. **Hover** to expand (or enable *click-to-expand* for deliberate interaction).
4. Try dragging a file from your file manager onto it — it becomes a LocalSend / KDE Connect sharing surface.

**Prefer the island docked in the Bar?** Set the Bar position to *Top*, its background to *Transparent* or *Islands*, clear the center widget area, then enable **Dynamic Island in Bar Center** — the page lists anything still missing, and the constraints are enforced automatically while the mode is active.

---

## The Bar

### Position and size

The Bar can sit on any screen edge — top, bottom, or vertically on the left/right. Horizontal and vertical layouts share one configuration, and there are separate size controls for bar height (horizontal) and bar width (vertical). A few features care about position: *Dynamic Island in Bar Center* needs the Bar at the top, and a horizontal Dynamic Island corner style can't be combined with Connect mode (the shell switches back to Default automatically and tells you why).

### Shell modes

Two shell modes exist, and a couple of features hang off this choice:

* **Default** — the Bar and other surfaces are independent windows. Required by *Dynamic Island in Bar Center*.
* **Connect** — the Bar, sidebars and search share one connected visual environment. Required by the *Floating Dynamic Island*.

### Corner styles

Four looks for the Bar container, under **Settings → Bar → Corner style**:

* **Hug** — the classic edge-attached bar, with rounded decorators where it meets the desktop
* **Float** — detached from the edge with breathing room around it (optional drop shadow)
* **Rect** — a flat, no-nonsense rectangle
* **Dynamic Island** — a centered pill whose width is computed from the actual content instead of spanning the monitor

The Dynamic Island style can space its left/center/right sections automatically (**Auto spacing** derives a balanced gap from the free screen width), or you can set horizontal and vertical spacing by hand.

### Background styles

The Bar background has four behaviors:

* **Visible** — always draw the background surface
* **Adaptive** — the background turns transparent when the current workspace has no regular tiled window (state comes from the shared `HyprlandData` service)
* **Transparent** — no surface at all, with an optional soft blur/dim glow underneath to keep the widgets readable
* **Islands** — each widget group gets its own separated background instead of one continuous strip

A couple of geometry rules are enforced for you: **Islands** can't be combined with the Rect or Dynamic Island corner styles, and the Bar drop shadow is disabled while Connect mode and transparency are both active (to keep the bar color consistent with the sidebar policies panel).

### Group styles and expressive colors

Widget groups inside the Bar have their own style — **Pills**, **Island** (opaque even on a transparent bar) or **Transparent** — plus an **Expressive group color** toggle that paints group backgrounds with the Material primary-container color.

If you want the whole Bar to lean harder into Material You, enable **Expressive bar colors** and pick a theme: **Content**, **Vibrant**, **Secondary** or **Surface**. The selected theme is resolved through the shared `BarThemes` system, so the Bar re-tints itself whenever your wallpaper palette changes.

### Fake screen rounding

ii-p3drovfx can simulate rounded screen corners around the Bar. The modes are **No**, **Yes** (always), **When not fullscreen**, **Wrapped** (a full frame around the screen, with configurable thickness) and **Edge**. As mentioned above, Wrapped and Edge are locked while *Dynamic Island in Bar Center* is active.

### Layout: left, center, right

Bar widgets live in three configurable areas — left, center and right — each an ordered list where every entry can be shown, hidden or moved. In vertical mode the same three areas simply become top, middle and bottom.

Reordering is live: while you drag a widget in [[Edit Mode|Edit-Mode]] the row parts around the pointer, the other widgets slide out of the way and a slot the shape of the widget marks where it will land — the bar keeps its width throughout, so nothing else wanders under the pointer.

The center area supports one neat trick: a widget can be flagged as **centered**. Everything before it goes left of center, the flagged widget sits at the exact geometric center, and everything after goes right — so your clock stays perfectly centered even when the two sides have different amounts of content. (With the Islands background this is disabled so widgets can follow the island layout, and *Dynamic Island in Bar Center* hides the center area entirely.)

### Available widgets

The Bar's component registry currently offers:

| Category | Widgets |
|----------|---------|
| Navigation & shell | Policies panel button, Dashboard panel button, Workspaces, Search bar, Dock to Panel, Power button |
| Window & media | Active window, Music player, Sports |
| System info | System monitor, Weather, Battery, Bluetooth devices, System tray, Keyboard layout, Port watcher, Privacy pill, AI plan usage |
| Time | Clock, Date, Timer (Pomodoro, stopwatch and countdown) |
| Activity indicators | Screen recording, Screen sharing, Phone (scrcpy), Dictation, Mode indicator, Shell update |
| Utilities | Utility buttons |

A few of the newer ones, briefly: the **shell update** indicator stays invisible while you are up to date and shows a single symbol when the fork has new commits — hover for the count, click to open the updater in a terminal (see [[System Integration|System-Integration]]); the **mode indicator** shows the active [[mode|Modes-and-Routines]] (left-click opens the manager, right-click ends the mode); the **dictation** pill shows while dictation is running — elapsed time and language, with a popup to insert or discard what was said; the **timer** widget got a new design and now shows countdowns as well as the Pomodoro.

### Per-widget styles

Many widgets ship more than one visual implementation, selected in **Settings → Bar** (and stored under `Config.options.bar.styles`):

* **Workspaces** — Default, Minimal, Expressive, Dock, Index
* **Music player** — Default, Expressive, Neural, Ring, Tonal
* **Clock** — Default, Material, Expressive, Neural, Relief
* **Date** and **Search bar** — Default, Expressive, Neural
* **Weather** — Default, Expressive, Horizon, Tessera
* **Utility buttons** — Default, Expressive, Segments
* **Dashboard panel button** — Default, Expressive, Orbs
* **Policies panel button** — Default, Expressive, Outline
* **Power button** — Default, Expressive, Solid, Dot
* **Screen recording indicator** — Default, Expressive, Neural
* **Battery** and **Keyboard layout** — Default, Material, Expressive
* Most others (Active window, System monitor, System tray, Bluetooth, Sports, Timer, Port watcher, AI plan usage) — Default, Expressive

The phone-mirroring and mode indicators are always expressive — it's meant to be noticed. The actual QML implementation for a widget + style combination is resolved dynamically by `BarComponent.qml`.

### Expressive colour modes

Almost every expressive widget can pick its own Material role instead of sharing one tint: **Primary**, **Primary container**, **Secondary**, **Secondary container**, **Tertiary**, **Tertiary container**, **Neutral** or **Neutral container**, chosen under *Colour treatment* on each widget's settings card (stored as a `colorMode` under that widget's block in `Config.options.bar`). The recording indicator's Expressive design also comes in *Capsule*, *Badge* and *Ribbon* variants; its Neural design comes in *Duo*, *Slab* and *Meter*, tinted *Alert*, *Tonal*, *Vibrant* or *Neutral* instead.

A couple of widget details worth knowing: the **active window** title can animate between windows (*Animate title change*, `Config.options.bar.activeWindow.animateTransition`); the **battery** popup's time estimate shows days when the number is that large, and *Color battery by power profile* can be switched off; the **dashboard panel button** (Expressive and Orbs styles) can show a power-profile dial that only appears once you leave Balanced (*Show Power profile*, off by default).

### Scroll actions

The Bar doubles as a big input surface: you can scroll anywhere on it to change **volume** or **brightness** (each individually toggleable). Quick adjustments without opening a single popup.

### Tooltips and popups

Several Bar widgets have rich popups (weather, battery, Bluetooth, keyboard layout, media…). Global popup behavior is configurable: click-to-show instead of hover, compact popups, a popup scale independent from the shell scale, close delay, and individual switches for the color picker, Bluetooth connection and keyboard-layout transition popups.

### Auto-hide

With auto-hide enabled, the Bar slides off-screen until you want it. It comes back when the pointer approaches the edge, while a sidebar is open, or — if enabled — while you hold **Super** (with a configurable delay, handy for glancing at the time mid-keybind). How eager the edge is comes from four presets — **Instant**, **Hold**, **Wide edge** and **Cautious** — each setting a trigger-area width and hold delay you can then fine-tune (`Config.options.bar.autoHide.mode`, `hoverRegionWidth`, `hoverDelay`). The **Push windows** option decides whether the reserved Wayland exclusion zone collapses along with the Bar or keeps tiled windows where they are.

### Fullscreen awareness

The Bar watches Hyprland workspaces and toplevels. When a fullscreen window owns the active workspace, the Bar drops its input mask so clicks pass straight through to the app — no more invisible strip eating your clicks in games.

### Multi-monitor

By default you get one Bar per monitor. You can restrict it with a screen list, or pin it to a single display picked from the monitors Quickshell currently sees. The Floating Dynamic Island has its own independent single-monitor option, so Bar, island and desktop widgets can each live on different screens.

---

## The Floating Dynamic Island

The **Floating Dynamic Island** is an independent, event-driven activity surface. Instead of rendering Bar widgets, it listens to the whole shell — and wakes up when something worth showing happens.

It's loaded lazily: the (fairly heavy) panel is only created when the Floating Dynamic Island or *Dynamic Island in Bar Center* is enabled. Everyone else pays nothing for it.

### How it wakes up

With auto-hide on, the island stays out of the way until activity reveals it: a new notification, a media change, a Bluetooth or Wi-Fi connection, the battery starting to charge, a workspace switch, a screen recording, a running timer, an active AI agent, a file transfer, a live progress job… Short events show briefly and dismiss themselves; continuous activities (a recording, a Pomodoro, a transfer) keep the island alive as long as they run.

### Contracted and expanded

Every island widget has two faces:

* **Contracted** — glanceable: an icon, a short status, a timer, a progress arc, the current track
* **Expanded** — the interactive version: media controls, clipboard history, device pickers, transfer actions, audio output selection, calendar details, AI session info

Hovering expands the island; if you prefer deliberate interaction there's a **click-to-expand** option instead. Each module's contracted height is individually configurable, and an **Extra compact** profile makes the whole surface shorter and denser without every widget reimplementing its layout.

### Multiple activities at once

The island isn't limited to one thing. It builds an active list from the current shell state — battery event + notification + running timer can all coexist — and when expanded it composes them together. Priority ordering (highest first) is:

**OSD → Notification → LocalSend → Live progress → Clipboard → Workspaces → Keyboard → Wi-Fi → Bluetooth → Stopwatch/Pomodoro → Recording → Media → Calendar → Checklist → Audio → Home fallback**

So a volume change always wins the surface for a moment, and the calendar only shows when nothing more urgent is happening.

### Status notches

Short-lived system states, individually toggleable: **Workspaces** (workspace switches), **Keyboard layout** changes, **Wi-Fi** connection changes, **Bluetooth** connect/disconnect events, and **Battery** charging events.

### Activity notches

The longer-lived modules:

* **Media** — the active MPRIS session with album art, track info, playback state and synced lyrics. Album art gets special treatment: incoming artwork is preloaded, transitions run between current/previous/pending images, and a cache-busting counter handles players that reuse the same artwork URL across tracks (a classic QML refresh trap). Remote art is cached locally before the fancier visual effects touch it.
* **Notifications** — shell notifications rendered island-style.
* **OSD** — volume, brightness, per-player volume and gamma changes render directly in the island with top display priority.
* **Screen recording** — current recording state, always at hand to stop it.
* **AI status** — active AI sessions (see below).
* **Timer / Stopwatch** — Pomodoro and stopwatch stay persistent while running, via the shared `TimerService`.
* **Clipboard** — clipboard activity without opening the full clipboard interface.
* **LocalSend share** — file staging, device selection and transfer progress (see below).
* **Checklist** — a tiny to-do surface. Two mutually exclusive persistence modes: *always visible when contracted*, or *only when expanded*.
* **Calendar** — the friendly fallback when nothing else is happening, and a participant in the expanded view.
* **Audio output** — quick output-device interaction in the expanded island.
* **Live progress** — desktop jobs, unified (see below).

### AI status

The AI notch merges two worlds through `AiStatusService.qml`:

1. **The built-in ii AI chat** — while it's generating, the island can show the active model, runtime, thinking/streaming state and token counts.
2. **External AI agents** — a background Python monitor (`ai_status_monitor.py`) scans processes and surfaces supported tools *only while they look busy* (based on process activity and child tool execution, not just "the app is open"). Currently detected: **Antigravity** (and its CLI), **Command Code**, **Claude CLI**, **Gemini CLI**, **Aider** and **Goose**. OpenCode processes are deliberately ignored.

Contracted mode shows agent icons, a name or agent count, and runtime; expanded mode lists every concurrent session with its identity, source, model and activity — and the island's height adapts to the number of agents.

### Live progress

The Live Progress notch turns compatible desktop jobs into one centralized activity. Two sources feed it:

* KDE's `org.kde.JobViewServer` D-Bus interface (watched by `jobview_monitor.py`)
* Progress hints embedded in desktop notifications

Both are normalized by `ProgressService.qml` into one job model, so a Dolphin copy and a browser download look the same in the island: application, percentage, current operation, bytes processed/total, speed, ETA. Completed jobs linger briefly so you actually see them finish.

### Drop files on it: LocalSend & KDE Connect

The island is a first-class file-sharing target. Drag files from your file manager toward it and it expands into a sharing surface with up to two destinations:

* **LocalSend** — staging, device selection, sending, transfer progress, plus incoming-transfer accept/decline. The contracted island keeps showing transfer status after you've let go of the files.
* **KDE Connect** — when enabled and a reachable device exists, the same drop surface offers your phone as the second destination. (This column can be disabled independently in Settings.)

No opening apps, no picking files in a dialog — drag, drop, done.

### Search integration

In Connect mode with the Floating Dynamic Island active, **Search lives inside the island**: it grows to hold the whole search interface. While search is open, important running activities — notifications, Bluetooth events, an active recording, a running timer — stay visible in a persistent strip at the bottom instead of vanishing.

With *Dynamic Island in Bar Center*, search deliberately stays outside the island (that mode runs the Default shell architecture).

### Misc options

Drop shadow, extra compact mode, click-to-expand, and a single-monitor restriction (independent from the Bar's) all live in **Settings → Dynamic Island**, alongside per-notch enable switches and contracted heights, organized into *Dynamic Island in Bar Center*, *Floating Dynamic Island*, *Status Notches*, *Activity Notches* and *Misc*.

---

## Under the hood

The two subsystems are deliberately separate: the Bar renders configuration, the island renders *events*. They stay visually consistent because both consume the same Config, Appearance tokens and shared services.

**Normal Bar** — `modules/ii/bar/`:

| File | Role |
|------|------|
| `Bar.qml` | Entry point — creates a Bar per allowed monitor, exposes IPC / global-shortcut open/close/toggle |
| `core/BarWindow.qml` | Wayland surfaces, space reservation & exclusion zone, auto-hide, fullscreen detection, input mask, wrapped-frame integration |
| `BarContent.qml` | Visual orchestrator: monitor context, active-window tracking, style dispatch |
| `core/BarContext.qml` | Reactive state: background visibility, island style, search activity/width, frame thickness |
| `core/BarLayout.qml` | Splits the configured lists into effective left / center / right |
| `core/BarStyleLoader.qml` | Loads the active style: `HugStyle`, `FloatStyle`, `RectStyle` or `DynamicIslandStyle` (in `bar/styles/`) |
| `BarComponent.qml` | Maps a registry entry + selected style to the actual widget implementation |
| `registry/BarWidgetRegistry.qml` | Per-widget style lookup and padding rules |

The list of components available to the layout editor (with icons and display names) lives in `modules/common/BarComponentRegistry.qml`, and the widgets themselves under `bar/widgets/`.

**Floating Dynamic Island** — `modules/ii/dynamicIsland/`:

| File | Role |
|------|------|
| `DynamicIsland.qml` | Tiny lazy-loading entry point |
| `DynamicIslandPanel.qml` | The orchestrator: activity detection & arbitration, reveal/auto-hide, hover expansion, multi-widget composition, dynamic sizing, drag-and-drop state |
| `widgets/FloatingNotch*.qml` | One file per activity surface: `FloatingNotchMedia`, `FloatingNotchNotification`, `FloatingNotchLocalSend`, `FloatingNotchAiStatus`, `FloatingNotchProgress`, `FloatingNotchBluetooth`, `FloatingNotchTimer`, and friends |

The island reimplements nothing it can borrow: MPRIS, Notifications, Network, BluetoothStatus, Battery, TimerService, AiStatusService, ProgressService, LocalSend, the KDE Connect service and HyprlandData are the same singletons used by the Bar, the Dashboard and everything else — which is exactly why they all agree with each other.

---

## Related pages

* [[Sidebar Dashboard|Sidebar-Dashboard]]
* [[Customization]]
* [[Desktop Widgets|Desktop-Widgets]]
* [[Overview & Workspaces|Overview-and-Workspaces]]
* [[Launcher & Search|Launcher-and-Search]]
* [[System Integration|System-Integration]]
* [[Phone Integration|Phone-Integration]]
* [[Screen Capture & Recording|Screen-Capture-and-Recording]]
* [[AI Integration|AI-Integration]]
* [[Clock App|Clock-App]]
* [[Weather]] · [[Sports Scores|Sports-Scores]]
* [[Port Watcher and Docker|Port-Watcher-and-Docker]]
* [[Network]] · [[Earbuds]]
* [[Dictation]] · [[Music Recognition|Music-Recognition]]
* [[Clipboard]]

[← Back to Home](Home)
