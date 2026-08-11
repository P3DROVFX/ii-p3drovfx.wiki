# Desktop Widgets

**Desktop Widgets** turn the wallpaper layer in ii-p3drovfx into an interactive desktop surface.

Widgets are not fixed decorations embedded into a wallpaper. They are independent Quickshell components with persistent positioning, Material You theming, drag-and-drop, grid and snap alignment, monitor awareness, lock-screen behavior and individual configuration.

The system also supports **third-party Widget Extensions**, including widgets installed directly from GitHub.

---

## Overview

Desktop Widgets can provide information, controls or direct access to shell features.

The built-in collection currently includes categories such as:

* Clocks
* Media
* Weather
* Date & Calendar
* Photo
* Devices
* Utility
* System
* Resources

Examples range from simple clocks and weather cards to interactive system toggles, e-mail, AI shortcuts, device battery information and context-aware widgets.

Widgets are managed from:

**Settings → Widgets**

---

# Widget Manager

The Widget Manager is the main interface for managing the desktop canvas.

Built-in widgets are grouped by category and displayed with live previews.

Each widget can be added or removed independently.

When a widget provides additional customization, its card can also open a dedicated configuration page.

The preview system is loaded progressively rather than rendering every available widget at once, reducing unnecessary GPU and memory usage while browsing the Widget Manager.

---

# Desktop Canvas

Active widgets live inside a dedicated `WidgetCanvas` rendered over the wallpaper.

The canvas is created independently for the available displays and follows the desktop background layer.

Widgets therefore remain part of the desktop rather than behaving like normal application windows.

The widget layer can also react to other shell states such as:

* Fullscreen applications
* Lock screen
* Overview
* Wallpaper parallax
* Media Mode

---

# Drag and Drop

Widgets using the normal free-placement mode can be repositioned directly on the desktop.

Dragging a widget updates its X and Y coordinates.

When the drag finishes, the final position is written back into the persistent widget configuration.

Each active widget stores information including:

* Instance ID
* Widget ID
* X position
* Y position
* Placement strategy
* Lock-screen behavior

This allows the layout to survive Quickshell restarts.

---

# Lock Widget Positions

Widget movement can be disabled globally using:

**Lock widget positions**

When enabled, widgets remain at their current coordinates and no longer respond to normal desktop dragging.

This is useful after finishing a desktop layout and avoiding accidental repositioning.

---

# Alignment Grid

The desktop can display an optional **10 px alignment grid** while widgets are being moved.

The grid only becomes visible while dragging, keeping the normal desktop clean.

When enabled, widget movement is quantized against the grid rather than using completely arbitrary positions.

This makes it easier to build precise layouts with consistent spacing.

---

# Snap Alignment

Grid alignment and widget snapping are separate systems.

The **Layout Snap Alignment** option allows widgets to magnetically align with nearby widgets.

The system compares the moving widget against the edges of other active widgets and can align:

* Left edges
* Right edges
* Top edges
* Bottom edges
* Adjacent widget boundaries

Visual horizontal or vertical guide lines appear while a valid snap target is active.

The snapping system also uses hysteresis so a widget does not constantly jump in and out of alignment when the cursor moves slightly near a guide.

Grid and snap can be enabled independently or used together.

---

# Global Widget Scale

All desktop widgets share a global scale control.

The current range is approximately:

`0.5× → 2.0×`

This scale is applied by the common widget wrapper rather than requiring each widget to implement its own global scaling logic.

Individual widgets may still provide their own size or layout options in addition to this global scale.

---

# Multi-Monitor Behavior

The widget layer is monitor-aware.

A background widget window is associated with each relevant screen and receives the dimensions of that screen for layout and placement calculations.

The Widget Manager also provides:

**Show widgets only in one monitor**

When enabled, a specific target monitor can be selected.

This is useful for configurations where desktop widgets should exist only on a primary display instead of appearing throughout the multi-monitor background environment.

---

# Fullscreen Behavior

The desktop widget layer is aware of fullscreen Hyprland windows.

When the configured fullscreen hiding behavior is active, widgets can disappear while a fullscreen application is occupying the workspace.

The lock screen remains a separate state and can still display widgets according to each widget's lock behavior.

---

# Wallpaper and Parallax Integration

Desktop Widgets live inside the same background transformation system as the wallpaper.

This allows them to participate in effects such as:

* Wallpaper parallax
* Workspace movement
* Overview transitions
* Background zoom
* Lock-screen transitions

A dedicated widget parallax factor controls how the canvas follows wallpaper movement.

When special desktop states require the wallpaper to become centered, the widget canvas can also move into a centered coordinate system.

---

# Placement Strategies

The common widget architecture supports multiple placement strategies.

The normal user-managed mode is:

### Free

The widget is positioned using saved X and Y coordinates and can be dragged when positions are unlocked.

The architecture also supports wallpaper-aware placement strategies that can calculate positions using image analysis.

These modes can search for relatively quiet or busy areas of the wallpaper and derive an appropriate widget position from the image.

This mechanism is also used when a widget needs to adapt its text color against the underlying wallpaper.

---

# Material You Widget Colors

Desktop Widgets have their own shared **Widget Color Scheme** system.

Instead of every widget hardcoding its own background and accent colors, compatible widgets consume semantic tokens such as:

* Card background
* Text
* Subtext
* Accent
* On-accent
* Pill background
* Inner shape
* Success
* Warning
* Outline

These values remain connected to the active Material You palette.

---

## Widget Color Schemes

The Widget Manager allows the entire desktop widget environment to use a selected color scheme.

Available styles include variations based on Material palette roles such as:

* Default Surface
* Expressive Primary
* Expressive Secondary
* Expressive Tertiary
* Hero Primary
* Vibrant Mix
* Muted Surface
* Inverse Surface

Because these schemes reference Material tokens rather than fixed RGB values, they continue reacting to wallpaper-generated themes.

Changing the Material You palette can therefore recolor compatible widgets automatically.

---

# Shadows and Depth

Desktop widgets can use common shadow settings.

The system supports:

* Outer shadows
* Inner shadows

Compatible widgets use shared shell settings so depth effects can be enabled or disabled consistently.

This is especially useful when switching between flat Material layouts and more dimensional designs.

---

# Lock Screen Behavior

Each active widget can define how it behaves when the system is locked.

Four behaviors are available.

## Hide

The widget disappears on the lock screen.

This is the default behavior for most widgets.

## Keep

The widget remains visible at its normal desktop position.

## Center

The widget becomes visible and moves into the lock-screen center layout.

## Lock Only

The widget remains hidden on the normal desktop and appears only while the system is locked.

---

## Multiple Centered Widgets

More than one widget can use the **Center** behavior.

The lock screen can arrange centered widgets as a group instead of placing every widget directly on top of each other.

The positioning system accounts for the real width or height of each widget and the configured spacing between them.

This makes it possible to build custom lock-screen compositions from ordinary desktop widgets.

---

# Built-in Widgets

The built-in registry contains a large and continuously evolving set of widgets.

The following sections describe the main categories and some notable examples.

---

# Clock Widgets

Clock widgets range from traditional analog designs to experimental Material and wearable-inspired interfaces.

Available designs include examples such as:

* Cookie Clock
* Digital Clock
* Nagasaki Clock
* Nagasaki Text Clock
* Flex Clock
* Hori Clock
* Nothing Digital Clock
* Nothing Wheel Clock
* Word Clock
* Dial Clock
* WearOS Clock
* WearOS Arc Clock
* Concentric Clock
* Month Clock
* Scallop Dot Clock
* Scallop Number Clock
* Circle Pointer Clock
* Triple Ring Clock
* Grid Card Clock
* Expressive Card Clock

Many clocks have dedicated configuration pages for typography, shapes, indicators, colors or other visual details.

---

# Media Widgets

Media widgets connect directly to the shell's active MPRIS player.

Available styles include:

* Circular Media
* Circular Media Watch
* Expressive Media
* Android Media
* CD Media
* Nothing Ring Media
* Compact Media

Depending on the widget, media interfaces can expose information such as:

* Album artwork
* Track title
* Artist
* Playback state
* Track progress
* Lyrics
* Visualizers
* Playback controls

---

## Circular Media Glass Effect

The Circular Media Watch widget includes a specialized **3D glass dome reflection**.

Its visual layer uses vector crescent shapes, blur and masking to simulate light passing across a curved glass surface similar to a smartwatch lens.

The effect is visual only and remains transparent to pointer interactions, so the underlying media controls stay usable.

---

# Weather Widgets

Several weather layouts are available for different desktop compositions.

Examples include:

* Default Weather
* Expressive Weather
* Forecast Weather 2x1
* Weather Card
* Weather Icon Shape
* Weather Pill
* Weather Circle Cookie
* Nothing Weather Circle
* Weather Typography
* Weather Hourly

Layouts range from compact temperature indicators to larger cards containing forecasts and future conditions.

---

# Calendar and Date Widgets

Calendar widgets use the shell's calendar services rather than operating as isolated date displays.

Available designs include:

* Date Card
* Calendar Minimal
* Calendar Month Grid
* Calendar Agenda
* Calendar Next Event
* Calendar Pill
* Calendar Upcoming 3 Days

Some calendar widgets can expose upcoming events instead of simply displaying the current date.

The Calendar Agenda integration can use events exposed through the shell's calendar stack, including the `khal`-based calendar service when configured.

---

# Photo Widgets

Photo widgets provide several layouts for integrating personal images into the Material desktop.

Examples include:

* Photo
* Photo 1x1
* Photo Weather
* Photo Pill Badge
* Photo Minimal Temperature

Some combine an image with live weather information instead of functioning as a simple photo frame.

Material shapes and shared widget colors can also be used as part of the composition.

---

# Device Widgets

The Devices category connects desktop widgets to hardware and phone integrations.

Available examples include:

* Bluetooth Device Battery
* Bluetooth Headphone
* Bluetooth Headphone Cookie
* Bluetooth Fill Cards
* Bluetooth Earbuds Stem
* Mobile Phone Battery
* PC Battery Bars
* PC Battery Cable
* Connected Devices Battery List

These widgets can surface information from services such as:

* Bluetooth
* System battery
* KDE Connect

This makes the desktop itself capable of displaying the battery state of connected accessories and mobile devices.

---

# System Control Widgets

Small system pills can place common Quick Toggle-style controls directly on the wallpaper.

Available examples include:

* Volume Mute
* Wi-Fi
* Bluetooth
* Microphone
* Dark Mode
* Screen Recording
* EasyEffects

These are interactive controls rather than passive information cards.

For example, a desktop can contain a small Wi-Fi or microphone pill without requiring the Dashboard to be opened first.

---

# Resource Widgets

The Resources category provides compact system monitoring.

Available styles include widgets for:

* CPU
* RAM
* Disk

Several visual variants are available, including:

* Resource Pills
* Fill Cards
* Nothing-inspired resource widgets

Depending on the design, widgets can display information such as:

* Usage percentage
* Memory usage
* Disk usage
* Temperature
* Progress fills

---

# Utility Widgets

Utility widgets are where several of the more unusual ii-p3drovfx integrations live.

Examples include:

* Email Inbox
* AI Chat
* Notes
* Quick Actions
* Android Search Bar
* Search Pill
* Quote
* Water Reminder
* At a Glance

---

# At a Glance

**At a Glance** is one of the most integrated desktop widgets in ii-p3drovfx.

Rather than displaying one fixed source of information, it acts as a context-sensitive status surface.

It can receive information from:

* Media / MPRIS
* Calendar
* Sports
* To-Do
* Email
* LocalSend
* KDE Connect
* Weather

The widget maintains a list of currently relevant targets and can switch between them.

---

## Context Priority

Examples of contextual states include:

### Media

Displays the current track and artist while media is playing.

### Calendar

Displays an upcoming event when it is close enough to its configured start window.

### Sports

Can surface an active game and score through the Sports service.

### To-Do

Displays an unfinished task together with the number of pending tasks.

Because this uses the shared `Todo` service, it also benefits from the Dashboard's optional **TickTick synchronization** when TickTick is configured.

### Email

Displays the unread inbox count through the shell's e-mail service.

### LocalSend

Displays an active file transfer.

### KDE Connect

Can surface a connected phone, particularly when its battery becomes low.

### Weather

Date and weather provide the normal fallback when no more important context is active.

---

## Manual Target Switching

When several sources are active, the widget provides navigation controls to manually move between them.

An optional dual-column layout can display two active contexts simultaneously.

---

## Context Actions

Clicking At a Glance can also perform an action associated with the current context.

Examples include:

* Toggle media playback
* Open the To-Do interface
* Open related calendar interfaces
* Refresh weather

This makes the widget both informational and interactive.

---

## File Sharing by Drag and Drop

At a Glance also acts as a file-sharing target.

Files can be dragged directly from a file manager and dropped onto the widget.

ii-p3drovfx then attempts to share them using:

1. **LocalSend**, when available
2. **KDE Connect**, as a fallback when an active device is available

This turns a small desktop status widget into a direct desktop-to-device transfer surface.

---

# Water Reminder

The **Water Reminder** is a hydration tracker integrated into the desktop.

It maintains:

* Daily water goal
* Glasses consumed
* Remaining glasses
* Reminder interval
* Custom reminder message

A button on the widget increments the current daily count.

Progress is shown visually across the widget.

---

## Persistent Daily Tracking

Water consumption is stored through the shell's persistent state system.

The service remembers:

* Glasses consumed
* Current tracked date
* Last reminder time

When a new day begins, the counter automatically resets.

The state also survives shell restarts.

---

## Automatic Notifications

Water Reminder has a background service independent from whether the visual widget is currently being displayed.

At the configured interval, it checks whether the daily goal has already been reached.

If not, it sends a hydration reminder through the system notification stack.

When the final glass is recorded, it can also produce a goal-completed notification.

This means the feature is not merely a decorative progress card; it continues functioning as a reminder service in the background.

---

# Search Pill

The **Search Pill** provides a compact desktop action surface inspired by mobile search widgets.

It contains three configurable action buttons together with a larger outer action.

Available actions currently include:

* Search
* AI Chat
* Music Recognition
* Translator
* Wallpapers
* Phone / KDE Connect
* Cheatsheet
* Clipboard
* Color Picker
* Screenshot

This allows common ii-p3drovfx tools to be launched directly from the wallpaper.

---

## AI Provider Icon

When the Search Pill uses **AI Chat**, its icon can be customized.

Supported visual identities include providers and platforms such as:

* Gemini
* OpenAI
* Claude
* DeepSeek
* OpenCode
* Ollama
* Mistral
* OpenRouter

It can also use several Linux distribution icons.

An **Auto** mode follows the currently active AI provider where supported.

---

# Email Widgets

The Utility category includes desktop inbox widgets.

Available layouts include:

* Email Inbox 1x1
* Email Inbox 2x1

When the shell's e-mail account is authenticated, the widget can display:

* Inbox count
* Unread count
* Sender
* Subject
* Relative message time

The compact interface can show several recent messages directly on the desktop.

When authentication is unavailable, the widget displays an appropriate sign-in state instead of failing silently.

---

# Notes Widgets

Notes can also be placed directly on the wallpaper.

Current layouts include:

* Notes 1x1
* Notes 2x1

These provide direct access to the shell's notes system from the desktop.

---

# Quick Actions

The **Quick Actions** widget provides configurable shortcuts to ii-p3drovfx modules.

Instead of relying entirely on keybinds or the bar, frequently used shell tools can be exposed as a dedicated desktop control surface.

---

# Widget Extensions

Desktop Widgets are not limited to components included in the ii-p3drovfx repository.

The shell includes a dedicated **Widget Extension** system.

Extensions can be installed from:

* GitHub repository URL
* `user/repository` GitHub shorthand
* Local absolute path

A compatible extension must provide a `widget.json` manifest.

---

# Extension Manifest

The `widget.json` file describes the extension.

Supported metadata includes information such as:

* Name
* Description
* Version
* Author
* Category
* Icon
* QML component
* Configuration defaults
* Configuration schema

The actual widget component is loaded dynamically into the same desktop widget architecture used by built-in widgets.

Extension IDs use the namespace:

`ext:<extension-id>`

This prevents them from colliding with normal built-in widget IDs.

---

# Installing from GitHub

Git-based extensions are cloned into the ii user widget directory.

The default location is:

`~/.config/quickshell/ii/user_widgets/`

The installer performs basic manifest validation before the extension is registered.

The extension becomes part of `WidgetsRegistry` and can then appear alongside built-in widgets.

---

# Local Widget Development

A local directory can also be registered directly.

Unlike a Git installation, the local directory is not copied into the user widget directory.

The original path is used directly.

This provides a convenient development workflow:

1. Create or clone a widget locally
2. Register its absolute path
3. Edit its QML source
4. Use **Reload Widget**
5. Inspect the result directly on the desktop

Local widget installations therefore avoid a clone/update cycle during development.

---

# Extension Configuration

Third-party widgets can define configuration options.

Extension configuration values are stored separately from the main `config.json`.

The extension manager uses:

`~/.config/illogical-impulse/widget_extensions.json`

This file contains information such as:

* Installed extensions
* Extension metadata
* Per-extension configuration

Keeping extension state separate also isolates the dynamically shaped third-party configuration from the main typed QML configuration tree.

---

# Schema-Driven Settings

Extensions can provide a `configSchema`.

When one exists, ii-p3drovfx can generate a Settings interface for the extension.

The extension therefore does not need to ship a complete copy of the shell's Settings UI simply to expose normal configuration fields.

Default extension values can also be defined through the manifest and are applied when the widget is first registered.

---

# Extension Management

Installed extensions can be managed directly from Settings.

Available actions include:

* Enable
* Disable
* Add to Desktop
* Remove from Desktop
* Configure
* Update
* Reload
* Uninstall

The available actions depend on how the widget was installed.

---

## Updating Git Widgets

Git-based extensions can be updated from Settings.

Before updating, ii-p3drovfx creates a timestamped backup of the current widget directory.

The update then performs a fast-forward Git pull and reloads the extension manifest.

Widget backups are stored under:

`~/.config/quickshell/ii/user_widgets/.backups/`

---

## Reloading Local Widgets

Local extensions do not use Git update.

Instead, they provide a **Reload** action.

This re-reads the extension's `widget.json` and updates its registration, making it especially useful while developing a widget.

---

# Community Widgets

The Widget Manager includes a **Browse Community Widgets** section.

Community discovery searches GitHub repositories using the topic:

`ii-desktop-widget`

Results can include information such as:

* Repository name
* Author
* Description
* Stars
* Installation state

Compatible widgets can then be installed directly from the Settings interface.

The community browser currently requests up to 30 repositories per discovery query and sorts the GitHub search by stars.

---

## Third-Party Widget Safety

Widget Extensions are executable QML code loaded into the shell.

They should therefore be treated like other software installed on the system.

Only install third-party widgets from sources you trust.

A malicious widget is not equivalent to passive theme data: it may execute processes or access resources available to the user's Quickshell session.

---

# Missing Extensions

The active desktop configuration can reference a widget that is no longer available.

Instead of silently breaking the complete widget canvas, ii-p3drovfx includes a **Missing Widget Placeholder** path.

This allows the desktop architecture to continue operating even when an extension or widget implementation cannot currently be resolved.

---

# Performance

Desktop widgets are designed with several performance considerations.

## Lazy Settings Previews

Widget previews are only instantiated when their category is expanded, and preview creation is staggered.

## Staggered Desktop Changes

When several widgets are added or repositioned as part of a larger configuration change, their transition delays can be staggered instead of starting every animation on the same frame.

This is particularly useful while loading Presets.

## Dedicated Background Layer

Widgets use their own bottom-layer Wayland window rather than being mixed directly into every other shell surface.

## Conditional Visibility

The widget window can avoid rendering when:

* No widgets are active
* The monitor is not the configured target
* A fullscreen state requests widget hiding
* Media Mode temporarily replaces the normal background

---

# Configuration Storage

The active widget layout is primarily stored under:

`Config.options.background.activeWidgets`

An active entry includes values similar to:

```json
{
  "id": "widget_example_123456",
  "widgetId": "example",
  "x": 200,
  "y": 200,
  "placementStrategy": "free",
  "lockBehavior": "hide"
}
```

Global widget preferences are stored under:

`Config.options.background.widgets`

These include settings such as:

* Grid
* Snap
* Global scale
* Position lock
* Monitor restriction
* Widget color scheme
* Per-widget options

Third-party extension metadata and settings are stored separately in:

`widget_extensions.json`

---

# Architecture

The core Desktop Widget implementation is located under:

`modules/ii/background/widgets/`

---

## `WidgetsRegistry.qml`

Acts as the central widget registry.

It contains metadata for built-in widgets and combines them with enabled Widget Extensions.

Registry metadata includes:

* Widget ID
* Name
* Category
* QML component
* Icon
* Description
* Configuration page

---

## `WidgetStateManager.qml`

Synchronizes the persistent `activeWidgets` configuration with the runtime widget model.

Responsibilities include:

* Adding active widgets
* Removing inactive widgets
* Updating coordinates
* Updating placement strategy
* Updating lock behavior
* Staggering larger layout changes
* Migrating older widget configurations

---

## `WidgetDelegate.qml`

Instantiates the correct component for every active widget.

Built-in widgets are mapped to known QML components.

Extension widgets are loaded dynamically from their installed paths.

The delegate also passes shared runtime information such as:

* Screen dimensions
* Widget instance data
* Lock behavior
* Shared widget sizes
* Placement information

---

## `AbstractBackgroundWidget.qml`

Provides the common behavior inherited by desktop widgets.

Responsibilities include:

* Dragging
* Coordinate bounds
* Grid alignment
* Snap alignment
* Position persistence
* Global scaling
* Lock-screen behavior
* Automatic placement
* Wallpaper-aware text color helpers

This common wrapper is what allows very different visual widgets to behave consistently on the desktop.

---

## `WidgetCanvas.qml`

Provides the common interactive canvas.

Responsibilities include:

* Drag state
* 10 px grid rendering
* Snap guide lines

---

## `BackgroundWidgetsWindow.qml`

Creates the Wayland background widget window for each screen.

Responsibilities include:

* Monitor handling
* Fullscreen handling
* Wallpaper transformations
* Parallax
* Overview transformations
* Lock-screen transitions
* Widget canvas hosting

---

## `WidgetColorScheme.qml`

Provides semantic Material color roles for compatible desktop widgets.

This allows many unrelated widgets to respond consistently to the selected widget palette and the active Material You theme.

---

## `WidgetExtensionManager.qml`

Manages third-party widgets.

Responsibilities include:

* Git installation
* Local-path installation
* Manifest loading
* Extension configuration
* Enable / disable
* Update
* Backup
* Uninstall
* Community discovery
* Dynamic registry generation

---

## `scripts/widget_extensions.py`

Handles filesystem and Git operations required by Widget Extensions.

It performs tasks such as:

* Git clone
* Manifest validation
* Local widget registration
* Backups
* Updates
* Community GitHub discovery

---

# Creating Custom Widgets

Built-in desktop widgets normally inherit from:

`AbstractBackgroundWidget`

This automatically connects them to the common desktop widget behavior.

A typical widget therefore receives support for:

* Desktop coordinates
* Dragging
* Global scale
* Lock behavior
* Monitor dimensions
* Grid and snap
* Persistent positioning

Built-in widget designs should use shared Material tokens and `WidgetColorScheme` rather than fixed visual values whenever applicable.

Third-party widgets should use the Widget Extension format instead of requiring modifications directly inside `WidgetsRegistry.qml`.

---

# Related Pages

* [[Home]]
* [[Customization]]
* [[Wallpaper System|Wallpaper-System]]
* [[Sidebar Dashboard|Sidebar-Dashboard]]
* [[Bar & Dynamic Island|Bar-and-Dynamic-Island]]
* [[System Integration|System-Integration]]
* [[Phone Integration|Phone-Integration]]
* [[Overview & Workspaces|Overview-and-Workspaces]]

---

[← Back to Home](Home)
