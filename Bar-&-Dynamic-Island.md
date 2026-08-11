<html><head></head><body><h1>Bar &amp; Dynamic Island</h1><p>The <strong>Bar</strong> is the primary persistent control surface in ii-p3drovfx.</p><p>It is not implemented as a fixed collection of indicators. Instead, it is a modular shell surface where widgets, layouts, visual styles, popups, system status and interactive controls are assembled dynamically from the user's configuration.</p><p>ii-p3drovfx also extends the traditional bar concept with several forms of <strong>Dynamic Island</strong>, ranging from a compact bar style to a completely independent activity hub capable of displaying notifications, media, file transfers, AI agents, live progress and other transient system states.</p><hr><h1>DeepWiki Architecture Companion</h1><p>This page focuses on <strong>user-facing behavior, configuration and the architecture of the Bar and Dynamic Island subsystems</strong>.</p><p>For a repository-wide visual architecture map, generated diagrams and direct source relationships, use the existing DeepWiki documentation:</p><p><a href="https://deepwiki.com/P3DROVFX/ii-p3drovfx/1-overview">Open ii-p3drovfx on DeepWiki</a></p><p>The two documentation systems are intended to complement each other:</p>
GitHub Wiki | DeepWiki
-- | --
Feature-oriented documentation | Repository-oriented architecture
User configuration | Generated code relationships
Workflows and integrations | Architecture diagrams
Stable explanations of features | Source-linked implementation exploration
Manual documentation of ii-specific behavior | Automatically generated codebase analysis

<p>This allows information shown in the Dynamic Island to remain consistent with the Dashboard, Bar and other shell surfaces.</p><hr><h1>Combined Architecture Flow</h1><p>At a high level, the complete subsystem can be viewed as two connected pipelines.</p><h2>Persistent Bar</h2><p><strong>Config</strong></p><p>→ layout and style</p><p>→ per-monitor Bar window</p><p>→ Bar context</p><p>→ style renderer</p><p>→ Bar components</p><p>→ interactive widgets and popups</p><h2>Activity Island</h2><p><strong>System services + runtime states</strong></p><p>→ activity detection</p><p>→ Dynamic Island arbitration</p><p>→ active widget list</p><p>→ contracted / expanded composition</p><p>→ contextual controls</p><p>Both pipelines consume the same shared configuration, Appearance tokens and system services.</p><p>This is why the Bar and Dynamic Island can remain visually and behaviorally consistent while still being architecturally independent.</p><hr><h1>Why the Separation Matters</h1><p>Keeping the normal Bar and independent Dynamic Island separate allows ii-p3drovfx to support very different workflows without forcing one component to become responsible for everything.</p><p>The normal Bar is optimized for:</p><ul><li><p>Persistent information</p></li><li><p>Navigation</p></li><li><p>Stable controls</p></li><li><p>Workspace awareness</p></li><li><p>Always-available system state</p></li></ul><p>The Floating Dynamic Island is optimized for:</p><ul><li><p>Temporary activities</p></li><li><p>Contextual information</p></li><li><p>Rich status transitions</p></li><li><p>Live progress</p></li><li><p>Active transfers</p></li><li><p>Notifications</p></li><li><p>AI sessions</p></li><li><p>Media events</p></li></ul><p><strong>Dynamic Island in Bar Center</strong> visually combines the two without merging their internal architecture.</p><hr><h1>Related Pages</h1><ul><li><p>[[Home]]</p></li><li><p>[[Customization]]</p></li><li><p>[[Sidebar Dashboard|Sidebar-Dashboard]]</p></li><li><p>[[Desktop Widgets|Desktop-Widgets]]</p></li><li><p>[[Overview &amp; Workspaces|Overview-and-Workspaces]]</p></li><li><p>[[System Integration|System-Integration]]</p></li><li><p>[[Phone Integration|Phone-Integration]]</p></li><li><p>[[Screen Capture &amp; Recording|Screen-Capture-and-Recording]]</p></li><li><p>[[AI Integration|AI-Integration]]</p></li></ul><hr><p><a>← Back to Home</a></p></body></html># Bar & Dynamic Island

The **Bar** is the primary persistent control surface in ii-p3drovfx.

It is not implemented as a fixed collection of indicators. Instead, it is a modular shell surface where widgets, layouts, visual styles, popups, system status and interactive controls are assembled dynamically from the user's configuration.

ii-p3drovfx also extends the traditional bar concept with several forms of **Dynamic Island**, ranging from a compact bar style to a completely independent activity hub capable of displaying notifications, media, file transfers, AI agents, live progress and other transient system states.

---

# DeepWiki Architecture Companion

This page focuses on **user-facing behavior, configuration and the architecture of the Bar and Dynamic Island subsystems**.

For a repository-wide visual architecture map, generated diagrams and direct source relationships, use the existing DeepWiki documentation:

[[Open ii-p3drovfx on DeepWiki](https://deepwiki.com/P3DROVFX/ii-p3drovfx/1-overview)](https://deepwiki.com/P3DROVFX/ii-p3drovfx/1-overview)

The two documentation systems are intended to complement each other:

| GitHub Wiki                                  | DeepWiki                                  |
| -------------------------------------------- | ----------------------------------------- |
| Feature-oriented documentation               | Repository-oriented architecture          |
| User configuration                           | Generated code relationships              |
| Workflows and integrations                   | Architecture diagrams                     |
| Stable explanations of features              | Source-linked implementation exploration  |
| Manual documentation of ii-specific behavior | Automatically generated codebase analysis |

When exploring implementation details, the DeepWiki overview can therefore be used alongside the architecture flows documented below.

---

# Understanding the Different Dynamic Island Modes

ii-p3drovfx currently contains several related concepts that use the **Dynamic Island** name.

They are not the same feature.

Understanding the distinction is important before configuring the Bar.

## 1. Dynamic Island Bar Style

The first is a **Bar corner style**.

Selecting:

**Settings → Bar → Position and Style → Corner style → Dynamic Island**

changes the normal Bar itself into a centered adaptive pill.

The same normal Bar widgets remain available, but their container changes shape and dynamically adapts its width to the active content.

This mode is still part of the normal Bar architecture.

---

## 2. Floating Dynamic Island

The second is the **Floating Dynamic Island**.

This is a separate Wayland surface implemented under:

`modules/ii/dynamicIsland/`

Rather than containing the normal Bar widget layout, it acts as an event-driven activity hub.

It can display things such as:

* Media
* Notifications
* Volume and brightness OSD
* Screen recording
* AI activity
* File transfers
* Live progress
* Clipboard
* Workspaces
* Bluetooth
* Wi-Fi
* Battery events
* Timers
* Calendar
* Audio devices

The Floating Dynamic Island requires **Connect shell mode**.

---

## 3. Dynamic Island in Bar Center

The third mode uses the same independent Dynamic Island surface but positions it visually over the center of the normal Bar.

It is available from:

**Settings → Dynamic Island → Dynamic Island in Bar Center**

This creates the appearance of a Dynamic Island built directly into the Bar while keeping the two surfaces architecturally separate.

Unlike the normal Floating Dynamic Island, this mode uses the **Default shell mode**.

When enabled, ii-p3drovfx automatically applies several compatibility requirements:

* Bar is moved to the top
* Shell mode is switched to Default
* Normal Floating Dynamic Island is disabled
* Bar auto-hide is disabled
* Center Bar widgets are hidden
* Bar background must use Transparent or Islands
* Incompatible Wrapped / Edge screen-rounding modes are disabled

These options remain constrained while the mode is active so that incompatible layouts cannot break the visual integration.

Search also remains independent from the Dynamic Island in this mode.

---

# Bar Architecture Flow

The normal Bar follows a modular rendering pipeline.

**Configuration**

→ `Bar.qml`

→ one `BarWindow` per allowed monitor

→ `BarContent.qml`

→ `BarContext` + `BarLayout` + `BarThemes`

→ `BarStyleLoader`

→ selected Bar style

→ `BarComponent`

→ individual Bar widget

This separation allows layout, window behavior, styles and individual widgets to evolve independently.

---

# Bar Window

`Bar.qml` is the main entry point.

It creates a Bar instance for each screen allowed by the current monitor configuration.

The Bar can also be controlled through Quickshell IPC and global shortcuts using operations equivalent to:

* Open
* Close
* Toggle

The actual Wayland window behavior is delegated to:

`bar/core/BarWindow.qml`

---

# Wayland Space Reservation

The Bar uses two related Wayland surfaces.

One acts as the visible Bar.

The other reserves desktop space so tiled windows do not overlap the Bar.

This separation makes features such as auto-hide possible without constantly rebuilding the visible Bar.

The reserved area can change dynamically according to the hidden state.

When configured to overlay applications instead of pushing them away, the reserved zone can be reduced accordingly.

---

# Auto-Hide

The Bar supports automatic hiding.

When enabled, the Bar moves outside the visible edge until an activation condition occurs.

Conditions that can keep the Bar visible include:

* Pointer proximity
* Sidebar activity
* Configured Super-key behavior

The Wayland exclusion zone is adjusted together with the hidden state when window pushing is enabled.

This allows auto-hide to change not only the Bar's visual position but also how much screen space Hyprland reserves for it.

---

# Fullscreen Awareness

The Bar monitors Hyprland workspaces and toplevel windows.

When a fullscreen window occupies the active workspace, the Bar can remove its interactive mask and allow input to pass through.

This prevents the shell surface from intercepting clicks over fullscreen applications.

---

# Bar Position

The Bar can be placed on any screen edge:

* Top
* Bottom
* Left
* Right

Horizontal and vertical layouts share the same configuration system.

The interface exposes separate controls for:

* Bar height
* Vertical Bar width

Some features impose position restrictions.

For example, **Dynamic Island in Bar Center** requires the Bar to remain at the top.

---

# Shell Modes

Two shell modes are available.

## Default

Uses the normal independent Bar and shell surfaces.

This mode is also required by **Dynamic Island in Bar Center**.

## Connect

Allows compatible shell surfaces to visually interact more closely with the Bar and search environment.

The independent **Floating Dynamic Island** requires Connect mode.

Search can then become part of the floating island workflow instead of always appearing as a completely separate surface.

---

# Bar Corner Styles

Four primary Bar styles are exposed through Settings.

## Hug

The traditional edge-attached Bar.

It follows the screen edge and can use rounded decorators where the Bar transitions into the desktop.

## Float

Creates a more detached floating presentation.

Spacing and visual separation make the Bar appear independent from the physical display edge.

## Rect

Uses a flatter rectangular toolbar presentation.

## Dynamic Island

Turns the Bar into a centered adaptive pill.

Its width is calculated from the actual content rather than occupying the complete monitor width.

---

# Dynamic Island Bar Style

The Bar-style Dynamic Island is implemented by:

`bar/styles/DynamicIslandStyle.qml`

Unlike the independent Floating Dynamic Island, this component still renders the regular Bar widgets.

Its width is calculated from:

* Left-side content
* Center content
* Right-side content
* Internal padding
* Dynamic section spacing
* Available monitor width

The result is a Bar that grows and shrinks according to its content.

---

## Automatic Spacing

The Dynamic Island Bar style can automatically calculate the spacing between sections.

With **Auto spacing** enabled, the remaining available screen width is used to derive a balanced gap.

Manual spacing can be used instead.

Horizontal and vertical spacing values are maintained separately.

---

# Bar Background Styles

The Bar background can use four main behaviors.

## Visible

The Bar background remains visible.

## Adaptive

The background reacts to the current workspace.

For example, it can become transparent when no normal tiled window is occupying the current workspace.

Window state is read from the shared `HyprlandData` service.

## Transparent

The normal solid surface is removed.

An optional soft blur / dim glow can be placed behind the Bar to preserve readability.

## Islands

Bar groups become visually separated islands instead of sharing one continuous background.

Some combinations of Islands and corner styles are intentionally restricted because their geometry would conflict.

---

# Group Styles

Individual Bar groups can use different container styles:

* Pills
* Island
* Transparent

An additional **Expressive group color** option can use the Material primary-container palette instead of a neutral surface.

---

# Expressive Bar Colors

The Bar can use stronger Material You colors.

Available expressive themes include:

* Content
* Vibrant
* Secondary
* Surface

The selected theme is resolved through the shared `BarThemes` system.

This lets the Bar change together with the active Material You palette rather than relying on fixed colors.

---

# Fake Screen Rounding

ii-p3drovfx can combine the Bar with simulated rounded screen edges.

Available modes include:

* Disabled
* Always
* When not fullscreen
* Wrapped Frame
* Edge

Wrapped Frame also exposes a configurable frame thickness.

Compatibility rules prevent some of these modes from being used with Dynamic Island in Bar Center when their geometry would visually overlap the island.

---

# Bar Layout

Bar components are configurable rather than hardcoded to one position.

Settings exposes three logical layout areas:

* Left
* Center
* Right

In vertical mode these naturally translate into the corresponding vertical arrangement.

---

# Centered Widget Logic

The center layout supports a special `centered` property.

When a component is marked as centered:

**widgets before it**

→ left side

**centered widget**

→ exact center

**widgets after it**

→ right side

This allows a specific widget, such as the clock or media player, to remain geometrically centered even when the amount of content on the two sides differs.

If Islands background mode is active, this explicit centering behavior is disabled so the widgets can follow the island layout.

Dynamic Island in Bar Center hides the normal center layout completely.

---

# Available Bar Components

The current Bar registry includes a large collection of modular components.

## Navigation and Shell

* Policies Panel Button
* Dashboard Panel Button
* Workspaces
* Dock to Panel
* Power Button

## Window and Media

* Active Window
* Music Player
* Sports

## System Information

* System Monitor
* Weather
* Battery
* Bluetooth Devices
* System Tray
* Keyboard Layout

## Time

* Clock
* Date
* Timer & Pomodoro

## Activity Indicators

* Screen Recording
* Screen Sharing
* Phone / scrcpy

## Utilities

* Utility Buttons

Each component can be enabled, disabled or repositioned through the Bar layout.

---

# Per-Widget Styles

Many Bar components provide more than one visual implementation.

Common options include:

* Default
* Expressive

Some components provide additional styles.

### Music Player

* Default
* Expressive
* Neural

### Workspaces

* Default
* Minimal
* Expressive
* Dock

### Clock

* Default
* Material
* Expressive

### Battery

* Default
* Material
* Expressive

### Keyboard Layout

* Default
* Material
* Expressive

The actual QML component is selected dynamically by `BarComponent.qml`.

---

# Per-Widget Settings

Bar widgets with dedicated options can be configured directly from:

**Settings → Bar → Widgets**

The same widget configuration pages can also be reached through contextual interaction with supported Bar widgets.

This avoids creating two separate configuration systems for Settings and the Bar itself.

---

# Scroll Actions

The Bar can act as a large input surface.

Optional scroll actions include:

* Scroll to change volume
* Scroll to change brightness

This provides quick system adjustment without opening a popup.

---

# Popups

Several Bar components can expose richer popup interfaces.

Global popup options include:

* Click instead of hover to show tooltips
* Compact popups
* Popup scale
* Close delay
* Color Picker popup
* Bluetooth connection popup
* Keyboard layout transition popup

The popup scale can be adjusted independently from the overall shell scale.

---

# Multi-Monitor Bar

By default, the Bar architecture supports multiple monitors.

A Bar instance is created for each allowed display.

The configuration can alternatively restrict it to one monitor.

When enabled, the target display can be selected from the monitors detected by Quickshell.

---

# Floating Dynamic Island

The **Floating Dynamic Island** is an independent top-level activity surface.

It is loaded lazily only when either:

* Floating Dynamic Island is enabled

or

* Dynamic Island in Bar Center is enabled

Its primary implementation is:

`modules/ii/dynamicIsland/DynamicIslandPanel.qml`

---

# Floating Dynamic Island Flow

The general runtime flow is:

**System or shell event**

→ shared service / Global State

→ `DynamicIslandPanel`

→ active widget evaluation

→ `getWidgetDetails()`

→ Dynamic Island widget

→ contracted or expanded presentation

For example:

**Bluetooth device connected**

→ `BluetoothStatus`

→ temporary Bluetooth activity state

→ Dynamic Island reveal

→ `FloatingNotchBluetooth.qml`

→ automatic dismissal after the activity window

The same architecture is shared by many unrelated shell events.

---

# Event-Driven Auto-Hide

The Floating Dynamic Island can remain hidden while nothing important is happening.

Activity can temporarily reveal it.

Examples include:

* New notification
* Media change
* Bluetooth connection
* Wi-Fi connection
* Battery charging
* Workspace change
* Screen recording
* Running timer
* AI agent activity
* File transfer
* Live progress job

Continuous activities can keep the island relevant for longer than short status events.

---

# Contracted and Expanded States

Dynamic Island widgets generally implement two interfaces.

## Contracted

Designed for persistent or temporary glanceable information.

Examples include:

* Icon
* Short status
* Timer
* Progress
* Track information
* Device name

## Expanded

Provides the richer interactive interface.

Depending on the active module, this may contain:

* Lists
* Media controls
* Clipboard history
* Device selection
* File transfer actions
* Audio controls
* Calendar information
* AI session details

Hover can expand the island automatically.

The runtime also contains support for click-based expansion behavior.

---

# Multiple Concurrent Activities

The Floating Dynamic Island is not limited to one active service.

`DynamicIslandPanel` builds an active list from the current shell state.

Possible entries include:

* Battery
* Notification
* LocalSend
* Live Progress
* Clipboard
* Workspaces
* Keyboard
* Wi-Fi
* Bluetooth
* Timer / Stopwatch
* Recording
* AI
* Media
* Checklist
* Audio
* Calendar

Multiple eligible modules can therefore coexist when the island is expanded.

This makes the Dynamic Island closer to an **activity surface** than a traditional notification popup.

---

# Dynamic Island Activity Flow

The current ordering is approximately:

**High-priority transient state**

→ OSD / temporary system event

→ transfer or live activity

→ productivity/status activity

→ media

→ persistent utility content

→ calendar/home fallback

The exact visible combination depends on:

* Which modules are enabled
* Current expanded state
* Current shell state
* Whether search is active
* Whether a module has active content

---

# Status Notches

The following short-lived system states can be individually enabled.

## Workspaces

Appears when the active Hyprland workspace changes.

## Keyboard Layout

Displays keyboard-layout changes.

## Wi-Fi

Can appear when the network connection changes.

## Bluetooth

Displays device connection and disconnection events.

## Battery Charging

Displays power and charging events.

Most status modules also expose their own contracted height.

---

# Activity Notches

The Dynamic Island also contains longer-lived activity modules.

## Media

Displays the active MPRIS session.

## Notifications

Integrates normal shell notifications into the island.

## OSD

Volume and brightness information can be rendered directly inside the island.

## Screen Recording

Displays the current recording state.

## AI Status

Displays active AI sessions.

## Timer / Stopwatch

Integrates Pomodoro and Stopwatch activity.

## Clipboard

Displays clipboard activity and history.

## LocalSend Share

Provides file-sharing status and interaction.

## Checklist

Adds a small productivity surface to the island.

## Calendar

Provides calendar information.

## Audio Output

Provides quick audio-output interaction.

## Live Progress

Displays active file or application jobs.

---

# Media Integration

The Dynamic Island media module uses the shared MPRIS controller.

It can display information including:

* Album art
* Track
* Artist
* Playback state
* Synced lyrics

The media module also has separate contracted and expanded interfaces.

---

## Album Art Transitions

The Dynamic Island media widget contains a dedicated album-art transition system.

Instead of replacing the displayed image immediately when the MPRIS URL changes, it tracks:

* Current artwork
* Previous artwork
* Pending artwork

Incoming artwork is preloaded before the transition begins.

The system also uses a cache-busting counter when a player reuses the same artwork URL for multiple tracks.

This avoids a common QML problem where an image fails to refresh because the source string itself did not change.

Remote artwork is cached locally before being used for the richer visual effects.

---

# AI Status Integration

The **AI Status Notch** is one of the ii-p3drovfx-specific Dynamic Island integrations.

It combines two sources:

1. The built-in ii AI service
2. External AI CLI / IDE processes

The resulting sessions are unified by:

`AiStatusService.qml`

---

## Built-in AI

When the internal AI interface is generating a response, it can appear as:

**ii AI Chat**

The service can expose information such as:

* Active model
* Runtime
* Thinking / streaming state
* Input token count
* Output token count

---

## External AI Agents

A background Python monitor scans active processes and only exposes supported tools while they appear to be actively performing work.

Current detection includes:

* Antigravity
* Antigravity CLI
* Command Code
* Claude CLI
* Gemini CLI
* Aider
* Goose

OpenCode-related processes are currently explicitly ignored by the monitor.

Detection uses process activity and child tool execution rather than treating every permanently open AI application as an active task.

---

## AI Notch UI

In contracted mode, the island can show:

* Active agent icons
* Agent name or number of agents
* Session runtime

Expanded mode can show multiple concurrent AI sessions with:

* Agent identity
* Built-in / CLI source
* Model or process information
* Runtime
* Activity visualization

The island's expanded height can adapt according to the number of active agents.

---

# Live Progress

The **Live Progress Notch** turns compatible desktop jobs into a centralized Dynamic Island activity.

The service monitors:

* KDE `org.kde.JobViewServer` jobs through DBus
* Progress information exposed through desktop notification hints

This means operations from compatible applications can be represented independently from the application that started them.

Available progress data can include:

* Application
* Percentage
* Current operation
* Bytes processed
* Total bytes
* Transfer speed
* Estimated remaining time
* Completion state

Completed jobs remain visible briefly before being removed.

---

# Live Progress Flow

**Application starts compatible job**

→ KDE JobViewServer / notification progress hint

→ `jobview_monitor.py` or Notifications

→ `ProgressService.qml`

→ normalized job model

→ `DynamicIslandPanel`

→ `FloatingNotchProgress.qml`

This provides one common UI for progress originating from different applications.

---

# LocalSend and KDE Connect

File sharing is deeply integrated into the Floating Dynamic Island.

Files can be dragged toward the island and used to enter a dedicated sharing workflow.

Two destinations are supported:

* LocalSend
* KDE Connect

The KDE Connect column can be disabled independently from Settings.

---

# File Drop Flow

**Drag files from file manager**

→ Dynamic Island detects the file drop

→ sharing surface expands

→ choose drop side / service

→ files are staged

→ device or destination is resolved

→ send operation begins

→ Dynamic Island displays transfer state

---

## LocalSend

The LocalSend side can display states such as:

* Waiting for files
* Files staged
* Device selection
* Sending
* Transfer progress
* Incoming transfer
* Accept / decline

The contracted interface can continue showing transfer status after the drag interaction has ended.

---

## KDE Connect

When enabled and an active reachable KDE Connect device is available, the same drag surface provides a second destination.

This makes the Dynamic Island a direct desktop file-sharing target rather than requiring the user to open a separate application first.

---

# Search Integration

Search behaves differently depending on the Dynamic Island mode.

## Floating Dynamic Island

When Connect mode is active and the independent Floating Dynamic Island is being used, Search can occupy the island.

The Dynamic Island grows to accommodate the search interface.

---

## Search-Persistent Activities

Some important activities can remain visible while Search is open.

Current persistent types include:

* Notifications
* Bluetooth
* Screen Recording
* Timer / Stopwatch

They are displayed in a persistent area rather than being completely hidden by search.

---

## Dynamic Island in Bar Center

Search does **not** enter the island in this mode.

The normal search surface remains independent while the Dynamic Island visually occupies the center of the Bar.

This is intentional because center-in-Bar mode uses the Default shell architecture rather than Connect mode.

---

# OSD Integration

The island can become the display surface for system OSD information.

Supported OSD sources include:

* Volume
* Brightness
* Player volume
* Gamma

When OSD is active, it receives high display priority so hardware adjustments remain immediately visible.

---

# Clipboard Integration

Clipboard activity can produce its own Dynamic Island module.

The expanded presentation can expose clipboard information without requiring the normal clipboard interface to occupy another separate popup.

---

# Timer and Pomodoro

The Dynamic Island connects to the shared `TimerService`.

Both:

* Pomodoro
* Stopwatch

can become persistent activities while running.

This also allows timer information to remain available while other temporary events appear and disappear.

---

# Checklist

A compact Checklist can be displayed in the Dynamic Island.

Two special persistence modes are available:

### Always visible when contracted

Keeps the Checklist available even while the island is idle.

### Expanded only

Keeps it present whenever the island expands but removes it from the normal contracted state.

The two options are mutually exclusive.

---

# Calendar

Calendar can act as the normal informational fallback of the Floating Dynamic Island when no higher-priority activity is active.

It can also participate in the expanded interface together with other widgets.

---

# Audio Output

When the Dynamic Island is expanded, the Audio module can provide direct audio-output interaction.

This makes the expanded island useful not only for status information but also for small system controls.

---

# Extra Compact Mode

The Floating Dynamic Island includes an **Extra Compact Mode**.

This makes the surface:

* Shorter
* Wider
* More compact vertically
* More aggressive in its concave corner treatment

The compact profile is applied centrally so individual widgets do not need to completely reimplement their layout.

---

# Single-Monitor Dynamic Island

The Floating Dynamic Island can be restricted to one monitor.

When enabled, a target display is selected from the monitors currently available through Quickshell.

This is independent from the Bar's own single-monitor option.

It is therefore possible to configure different monitor behavior for:

* Bar
* Floating Dynamic Island
* Desktop Widgets

---

# Dynamic Island Configuration

The main interface is:

**Settings → Dynamic Island**

Configuration is divided into:

* Dynamic Island in Bar Center
* Floating Dynamic Island
* Status Notches
* Activity Notches
* Misc

Most notch modules can be individually enabled or disabled.

Many also expose their own contracted height.

---

# Bar Configuration

Bar configuration is available under:

**Settings → Bar**

Main areas include:

* Shell Mode
* Position and Style
* Group Style
* Background Style
* Expressive Colors
* Screen Rounding
* Layout
* Behavior
* Scroll Actions
* Tooltips and Popups
* Monitor
* Individual Widget Settings
* Waffle tweaks

---

# Architecture: Normal Bar

The main implementation is organized under:

`modules/ii/bar/`

## `Bar.qml`

Entry point.

Creates Bar instances for allowed monitors and provides IPC / global shortcut controls.

## `core/BarWindow.qml`

Owns:

* Wayland surfaces
* Space reservation
* Exclusive zone
* Auto-hide
* Fullscreen detection
* Input mask
* Wrapped Frame integration

## `BarContent.qml`

Acts as the visual orchestrator.

Provides:

* Monitor context
* Active-window tracking
* BarContext
* BarLayout
* BarThemes
* Style dispatch

## `core/BarContext.qml`

Calculates reactive state such as:

* Background visibility
* Dynamic Island style
* Search activity
* Search width
* Wrapped-frame thickness

## `core/BarLayout.qml`

Splits the configured center model into the effective:

* Left list
* Center list
* Right list

## `core/BarStyleLoader.qml`

Selects the active visual style:

* Hug
* Float
* Rect
* Dynamic Island

## `BarComponent.qml`

Maps registry entries to the actual widget implementation and selected widget style.

## `BarComponentRegistry.qml`

Defines which components are available to the user and which configuration or style options belong to them.

---

# Architecture: Floating Dynamic Island

The independent Dynamic Island is located under:

`modules/ii/dynamicIsland/`

## `DynamicIsland.qml`

Small lazy-loading entry point.

The heavy panel is only created when one of the independent Dynamic Island modes is active.

## `DynamicIslandPanel.qml`

Main runtime orchestrator.

Responsibilities include:

* Monitor handling
* Search integration
* Activity detection
* Activity reveal
* Auto-hide
* Hover expansion
* Widget selection
* Multi-widget composition
* Dynamic dimensions
* LocalSend drag state
* Temporary system status events

## `dynamicIsland/widgets/`

Contains the individual activity surfaces.

Current implementations include:

* `FloatingNotchAiStatus.qml`
* `FloatingNotchAudio.qml`
* `FloatingNotchBattery.qml`
* `FloatingNotchBluetooth.qml`
* `FloatingNotchCalendar.qml`
* `FloatingNotchChecklist.qml`
* `FloatingNotchClipboard.qml`
* `FloatingNotchKeyboard.qml`
* `FloatingNotchLocalSend.qml`
* `FloatingNotchMedia.qml`
* `FloatingNotchNotification.qml`
* `FloatingNotchProgress.qml`
* `FloatingNotchRecording.qml`
* `FloatingNotchTimer.qml`
* `FloatingNotchWifi.qml`
* `FloatingNotchWorkspaces.qml`

---

# Architecture: Service Integration

The Dynamic Island does not independently reimplement every system integration.

Instead, it consumes the same shared services used throughout ii-p3drovfx.

Examples include:

| Service             | Dynamic Island use        |
| ------------------- | ------------------------- |
| MPRIS Controller    | Media                     |
| Notifications       | Notification activity     |
| Network             | Wi-Fi status              |
| BluetoothStatus     | Device events             |
| Battery             | Charging events           |
| TimerService        | Pomodoro / Stopwatch      |
| AiStatusService     | Active AI sessions        |
| ProgressService     | Live desktop jobs         |
| LocalSend           | File transfers            |
| KDE Connect Service | Device sharing            |
| HyprlandData        | Monitor / workspace state |

This allows information shown in the Dynamic Island to remain consistent with the Dashboard, Bar and other shell surfaces.

---

# Combined Architecture Flow

At a high level, the complete subsystem can be viewed as two connected pipelines.

## Persistent Bar

**Config**

→ layout and style

→ per-monitor Bar window

→ Bar context

→ style renderer

→ Bar components

→ interactive widgets and popups

## Activity Island

**System services + runtime states**

→ activity detection

→ Dynamic Island arbitration

→ active widget list

→ contracted / expanded composition

→ contextual controls

Both pipelines consume the same shared configuration, Appearance tokens and system services.

This is why the Bar and Dynamic Island can remain visually and behaviorally consistent while still being architecturally independent.

---

# Why the Separation Matters

Keeping the normal Bar and independent Dynamic Island separate allows ii-p3drovfx to support very different workflows without forcing one component to become responsible for everything.

The normal Bar is optimized for:

* Persistent information
* Navigation
* Stable controls
* Workspace awareness
* Always-available system state

The Floating Dynamic Island is optimized for:

* Temporary activities
* Contextual information
* Rich status transitions
* Live progress
* Active transfers
* Notifications
* AI sessions
* Media events

**Dynamic Island in Bar Center** visually combines the two without merging their internal architecture.

---

# Related Pages

* [[Home]]
* [[Customization]]
* [[Sidebar Dashboard|Sidebar-Dashboard]]
* [[Desktop Widgets|Desktop-Widgets]]
* [[Overview & Workspaces|Overview-and-Workspaces]]
* [[System Integration|System-Integration]]
* [[Phone Integration|Phone-Integration]]
* [[Screen Capture & Recording|Screen-Capture-and-Recording]]
* [[AI Integration|AI-Integration]]

---

[← Back to Home](Home)