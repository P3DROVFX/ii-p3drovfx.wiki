# Customization

Customization is one of the core ideas behind **ii-p3drovfx**.

Instead of requiring users to constantly edit QML files, a large part of the shell can be configured directly through the graphical **Settings** application.

Colors, wallpapers, animations, fonts, bars, sidebars, desktop widgets, window behavior, media interfaces and many other parts of the shell are connected to persistent configuration and can be changed independently.

---

## Overview

The main customization areas include:

* Material You colors and themes
* Wallpaper-based dynamic theming
* Light and dark mode
* Night Light
* OpenRGB integration
* Transparency and blur
* System rounding
* Animation speed
* Fonts
* Themed icons
* Bar layout and appearance
* Dynamic Island
* Sidebar layout
* Dock behavior and appearance
* Wallpaper effects
* Media Mode
* Desktop Widgets
* Widget Extensions
* User Profile
* Presets

Most user preferences are stored in:

`~/.config/illogical-impulse/config.json`

The Settings interface modifies this configuration through the shell's `Config` system, so most options persist automatically.

---

# Material You

ii-p3drovfx uses **Material You / Material 3 Expressive** as its primary visual system.

Instead of each module choosing its own independent colors, components normally derive their colors from shared Material tokens.

This allows the shell to change appearance globally when the active palette changes.

Examples of shared color roles include:

* Primary
* Secondary
* Tertiary
* Surface
* Primary Container
* Secondary Container
* Error
* Layer surfaces

This shared palette is used across the bar, sidebars, widgets, popups, Settings and other shell surfaces.

---

# Colors and Themes

The main color configuration is available under:

**Settings → Colors & Themes**

The page includes controls for:

* Wallpaper selection
* Light / Dark theme
* Generated themes
* Built-in themes
* Custom themes
* Color generation engine
* Automatic Dark Mode
* Night Light
* Wallpaper theming
* OpenRGB

Some palette changes expose a **Restart Shell** action when the current Quickshell instance needs to be reloaded to fully apply the change.

---

# Wallpaper-based Theming

ii-p3drovfx can generate its color scheme from the active wallpaper.

This is handled through the shell's Material You color pipeline and **Matugen** integration.

Wallpaper theming can be applied to different parts of the environment independently.

Available targets include:

* Shell and utilities
* Qt applications
* Terminal

Qt and terminal theming depend on the main Shell & Utilities theming pipeline being enabled.

---

## Color Engine

Two color-generation pipelines are currently available.

### ii-vynx

Uses the original ii-vynx wallpaper/color pipeline.

### Fork

Uses the alternative color-generation pipeline maintained by the fork.

This option exists so the user can switch color implementations without manually changing scripts.

The selected engine is also respected by other features such as Presets when a saved configuration is restored.

---

# Light and Dark Mode

Light and dark mode can be changed manually or automatically.

Automatic Dark Mode supports configurable:

* Start time
* End time

This allows the shell to move between its light and dark Material palettes according to a daily schedule.

---

# Night Light

Night Light can also operate manually or through a schedule.

Configurable options include:

* Automatic activation
* Start time
* End time
* Color temperature
* Manual state persistence

Manual Night Light state can be configured to persist:

* Never
* Until reboot
* Always

This allows the user to decide whether temporary manual overrides should survive shell or system restarts.

---

# Anti-Flashbang

ii-p3drovfx includes an **Anti-Flashbang light filter**.

This option is intended to reduce sudden bright visual changes when using a dark desktop environment.

It is managed alongside the other light and display comfort settings.

---

# Separate Wallpapers

The wallpaper system can maintain different images for different visual contexts.

## Separate Lockscreen Wallpaper

A dedicated wallpaper can be used on the lock screen.

The lockscreen wallpaper participates in its own Material color handling instead of simply displaying a different image over the desktop palette.

Desktop and lockscreen wallpapers can also be swapped directly from Settings.

## Separate Light Mode Wallpaper

A different wallpaper can be used when the shell enters Light Mode.

In this configuration:

* The normal wallpaper acts as the Dark Mode wallpaper
* A second wallpaper is used for Light Mode

The two can also be swapped from Settings.

This makes automatic Light / Dark Mode capable of changing both the shell palette and the desktop background.

---

# OpenRGB Integration

ii-p3drovfx can connect the active appearance system to **OpenRGB**.

When enabled, the Settings interface can query available OpenRGB devices and display them directly inside the shell configuration.

Detected devices can be individually enabled or disabled for color integration.

The configuration keeps information about:

* OpenRGB integration state
* Apply-on-startup behavior
* Detected devices
* Per-device enable state

This allows the Material You color environment to extend beyond the monitor into compatible RGB hardware.

OpenRGB must be installed and accessible for this integration to work.

---

# System Rounding

The global interface corner radius can be adjusted under the interface settings.

The available range currently goes from:

`0 px → 48 px`

Setting the radius to `0` also enables the shell's sharp appearance mode.

Because many components use shared `Appearance.rounding` values, changing the global radius affects a large portion of the shell rather than only one window.

---

# Animation Speed

The global animation multiplier can be adjusted between approximately:

`0.25× → 2.5×`

This changes the general pace of shell animations that use the shared Appearance animation system.

Users can therefore choose between:

* Faster and more immediate transitions
* Default Material motion
* Slower and more expressive animations

Scroll animations can also be enabled or disabled separately.

---

# Fonts

ii-p3drovfx provides configurable typography roles rather than relying on one font for everything.

Custom font management can be enabled from Settings.

The shell exposes separate font roles for:

* Main UI
* Numbers
* Titles
* Monospace content
* Nerd Font icons
* Reading
* Expressive typography

Default typography currently uses families such as:

* Google Sans Flex
* JetBrainsMono Nerd Font
* Readex Pro
* Space Grotesk

Custom fonts can replace these roles independently.

---

## Font Roundness

Variable fonts that support it can also use the shell's **Full font roundness** option.

For compatible fonts such as Google Sans Flex, this applies the rounded variation used by the interface.

---

# Themed Icons

The interface includes experimental dynamically themed application icons.

When enabled, ii-p3drovfx can use a selected base icon theme and recolor it using the generated Material palette.

A base icon theme can be selected from the themes detected by the shell.

The theme can then be regenerated and applied from Settings.

There is also an option to automatically restart Quickshell after the icon theme changes.

---

# Interface Details

Additional visual details include options such as:

* Colorful scrollbars
* Scroll animations inside Settings
* Scroll fade gradient masks

These controls do not fundamentally change the shell layout, but allow smaller details of the interface to match the preferred visual style.

---

# Transparency and Blur

Window and shell transparency can be controlled under:

**Settings → Windows → Transparency & Blur**

Available controls include:

* Enable transparency
* Automatically calculate transparency
* Transparency in popups
* Background transparency
* Content transparency
* Blur size
* Ignore Alpha

When automatic transparency is enabled, the shell can derive transparency behavior from the active wallpaper colors.

Manual background and content transparency controls become available when automatic calculation is disabled.

Heavy blur configurations may have a noticeable GPU and battery cost.

---

# Window Gaps and Borders

The same configuration area exposes Hyprland-related appearance options.

## Gaps

Users can configure:

* Gaps In
* Gaps Out

## Borders

Window borders can be completely disabled or configured with a custom width.

The active border color can follow several Material palette roles:

* Primary
* Secondary
* Tertiary
* Primary Container
* Surface

This keeps Hyprland window decoration visually synchronized with the shell palette.

---

# Bar Customization

The bar is one of the most configurable interface components.

Its main settings are available under:

**Settings → Bar**

---

## Bar Position

The bar can be placed at:

* Top
* Bottom
* Left
* Right

Horizontal and vertical layouts are therefore handled by the same configuration system.

Bar height and, when vertical, bar width can also be adjusted.

---

## Shell Mode

Two shell-layout modes are available.

### Default

Uses the traditional independent panel layout.

### Connect

Allows compatible surfaces such as search, OSD and other shell elements to visually connect with the bar.

Some advanced Dynamic Island features depend on Connect mode.

---

## Corner Styles

The bar supports multiple structural styles.

### Hug

A compact style that follows the screen edge.

### Float

A floating bar presentation.

### Rect

A more rectangular toolbar-like presentation.

### Dynamic Island

Transforms the central bar structure into a Dynamic Island-style layout.

---

## Group Styles

Bar widget groups can also use different visual treatments:

* Pills
* Island
* Transparent

An **Expressive group color** option can replace neutral group surfaces with Material primary-container colors.

---

## Bar Background

Available bar background modes include:

### Visible

Keeps the bar background visible.

### Adaptive

Changes bar background behavior according to the active desktop/window state.

### Transparent

Removes the normal solid bar background.

An optional blur/dim glow can be placed underneath the transparent bar.

### Islands

Splits bar content into separated visual islands.

Some corner-style combinations are intentionally disabled when Islands mode is active to prevent incompatible layouts.

---

# Expressive Bar Colors

The bar can use stronger Material You colors instead of neutral surface colors.

Available expressive themes currently include:

* Content
* Vibrant
* Secondary
* Surface

This allows the bar to become one of the primary color accents of the desktop.

---

# Fake Screen Rounding

ii-p3drovfx can simulate rounded display corners at the shell level.

Available modes include:

* No rounding
* Always
* When not fullscreen
* Wrapped Frame
* Edge

Wrapped mode also provides configurable frame thickness.

Some modes are automatically restricted when they conflict with specific Dynamic Island layouts.

---

# Dynamic Island

The Dynamic Island has its own dedicated Settings page because it contains significantly more configuration than a normal bar style.

There are two main deployment modes.

## Dynamic Island in Bar Center

The island can be integrated into the center of the normal top bar.

When enabled, the shell automatically applies the required layout constraints, including:

* Top bar
* Compatible bar background
* Default shell mode
* Hidden center bar widgets
* Compatible screen rounding mode
* Disabled bar auto-hide

This prevents the user from accidentally creating combinations that visually conflict with the island.

---

## Floating Dynamic Island

The Dynamic Island can alternatively exist as an independent floating surface.

This mode supports options such as:

* Auto-hide
* Drop shadow
* Single-monitor mode
* Monitor selection
* Extra Compact Mode

When auto-hide is enabled, shell events can temporarily reveal the island.

---

## Status and Activity Notches

Individual Dynamic Island integrations can be enabled or disabled.

Examples include:

* Workspaces
* Keyboard layout
* Wi-Fi
* Bluetooth
* Battery charging
* Media
* Notifications
* Volume / Brightness OSD
* Screen recording
* AI status
* Timer / Stopwatch

Many of these modules also expose their own contracted-height configuration.

This allows the island to behave as an event-driven status surface rather than simply being a static bar.

---

# Sidebar Customization

Sidebar configuration is available under:

**Settings → Sidebars**

The left Policies sidebar can selectively expose modules such as:

* AI
* Weeb
* Wallpaper Browser
* Translator
* Media Player
* Phone

Some modules support more than a simple enabled / disabled state.

For example, AI can use a Local mode and the Weeb section can use its Closet mode.

---

## Sidebar Position

The two sidebar surfaces can be arranged using:

* Default
* Inverted
* Left
* Right

The control sidebar also supports options such as:

* Keep content loaded
* Media Player inside the volume dialog

---

## Quick Settings

The Dashboard Quick Settings can use:

* Classic layout
* Android layout

The Android version supports configurable grid columns and three-state capsule controls.

Frequently used sliders can remain fixed above the page area or be used inside Quick Toggle pages.

Fixed sliders include:

* Brightness
* Gamma
* Volume
* Microphone

A vertical slider layout is also available.

For more information, see [[Sidebar Dashboard|Sidebar-Dashboard]].

---

# Dock Customization

The Dock has its own dedicated configuration page.

Behavior options include:

* Enable / disable
* Show only on focused monitor
* Smart auto-grouping
* Isolate monitors
* Window previews
* App name tooltips
* Hover to reveal
* Pinned on startup

Window previews and app-name tooltips are mutually exclusive display modes.

---

## Dock Content

Optional Dock elements include:

* Media widget
* Weather widget
* Notification badges
* Dividers
* Overview button
* Pin button
* Trash button

---

## Dock Appearance

Dock visuals can also be adjusted.

Available options include:

* Tint dock icons
* Dim inactive icons
* Icon spacing
* Dock corner radius
* Widget corner radius
* macOS-style icon magnification
* Magnification intensity

---

## Adaptive Icon Shapes

Dock icons can be cropped using Material shapes.

The available masks include many Material 3 shapes such as:

* Circle
* Square
* Pill
* Diamond
* Pentagon
* Heart
* Cookie shapes
* Clover shapes
* Burst shapes
* Flower
* Puffy
* Pixel Circle
* Bun

This allows the Dock to use Material-style adaptive icon geometry independently from the original application icon shape.

---

# Wallpaper and Background

Background customization goes far beyond selecting an image.

The main controls are available under:

**Settings → Background**

---

# Parallax Engine

Static wallpapers can participate in workspace and sidebar movement.

Options include:

* Vertical movement
* Workspace-dependent parallax
* Wallpaper looping
* Invert horizontal movement
* Invert vertical movement
* Sidebar-dependent movement
* Parallax intensity
* Preferred wallpaper zoom

Some of these effects are automatically unavailable for video wallpapers.

---

# Wallpaper Transitions

Wallpaper changes can use animated transitions.

Available styles currently include:

* Random
* Crossfade
* Circle Pit
* Circle Select
* Magic
* Peel
* Transition
* Pixelate
* Stripes

Wallpaper-change animation can also be disabled completely.

---

# Wallpaper Blur

The wallpaper can automatically blur when a window is open.

Blur intensity is configurable.

This feature can also affect the visual relationship between the wallpaper and desktop widgets.

---

# Overview Background Effects

The background supports experimental transitions when Overview or Cheatsheet is opened.

Available background zoom styles include:

* Gnome Like
* Default
* Zoom In

The shell can optionally scale window previews together with the wallpaper.

Window screencopies can either:

* Freeze when the overview opens
* Remain live

Keeping previews live provides more visual continuity but can use additional system resources.

---

# Media Mode

ii-p3drovfx includes a dedicated full-screen **Media Mode**.

It can be toggled independently from the normal desktop and includes extensive appearance controls.

Configurable elements include:

* Synchronized lyrics
* Media player switcher
* Audio visualizers
* Track progress seekbar
* Volume control
* Animated background
* Album-art opacity
* Background Material shape
* Shell recoloring from album art
* Lyric highlight style
* Per-monitor activation

Visualizer modes currently include:

* Off
* Waves
* Bars
* Radial

The background can also use a large collection of Material 3 shapes.

---

# Music Video Background

A particularly distinctive Media Mode feature is **Music Video Background**.

Instead of using only blurred album artwork, ii-p3drovfx can search for the current song's music video and play it behind the Media Mode interface.

The integration uses:

* `yt-dlp`
* `mpvpaper`

Configurable options include:

* Enable / disable
* Maximum video resolution
* Background dim opacity
* Video color-sampling interval
* Background dimming

This allows the full-screen media experience to use actual music-video content while preserving readable UI overlays.

---

# Desktop Widgets

Desktop Widgets are managed from:

**Settings → Widgets**

The widget system is designed as a configurable desktop canvas rather than a collection of fixed wallpaper elements.

Global controls include:

* 10 px alignment grid
* Layout snap alignment
* Global widget scale
* Lock widget positions
* Single-monitor mode
* Target monitor
* Widget color scheme

Global widget scaling currently supports approximately:

`0.5× → 2.0×`

---

## Widget Categories

Built-in widgets are organized into categories such as:

* Clocks
* Media Players
* Weather
* Date & Calendar
* Photo
* Devices & Bluetooth
* Utility
* System
* Resources

Each widget can provide its own additional configuration page.

The Settings interface also loads widget previews lazily to avoid keeping every widget renderer active at the same time.

---

# Widget Color Schemes

Desktop Widgets can use their own shared color-scheme selection.

This is useful when widgets should visually complement the global Material palette without necessarily using exactly the same surface treatment as the rest of the shell.

Individual widgets can also expose expressive-color options when implemented by that widget.

---

# Widget Extensions

ii-p3drovfx includes an extension system for installing additional desktop widgets.

A widget extension can be installed from:

* GitHub URL
* Local absolute path

Installed extensions can be:

* Enabled or disabled
* Added to the desktop
* Removed from the desktop
* Configured
* Updated
* Reloaded
* Uninstalled

Local extensions provide a Reload action, while Git-based extensions can be updated from their repository.

---

## Schema-driven Widget Settings

Extensions can provide a configuration schema.

When available, ii-p3drovfx generates an appropriate Settings interface for that extension instead of requiring every third-party widget to manually implement a complete settings page.

---

## Lock Screen Behavior

Active Widget Extensions can define how they behave when the desktop becomes locked.

Available behaviors include:

### Hide

Hide the widget on the lock screen.

### Keep

Keep the widget visible in its normal fixed position.

### Center

Display the widget centered on the lock screen.

### Lock Only

Display the widget only while the system is locked.

---

# Community Widgets

The Widget Manager can also discover compatible widgets from GitHub.

The Community Widgets section displays repository information such as:

* Widget name
* Author
* Description
* Stars
* Installation state

Compatible community widgets can then be installed directly from the Settings interface.

This turns the desktop widget architecture into an extensible system rather than restricting users to widgets shipped directly with the shell.

For more information, see [[Desktop Widgets|Desktop-Widgets]].

---

# User Profile

The shell identity shown in areas such as the Dashboard can be customized under:

**Settings → User Profile**

Available profile image styles include:

### Initial

Uses the user's identity / initial.

### Expressive

Uses an expressive Material shape with the user's initial.

### Custom

Uses a user-selected image.

Custom images are stored in the ii configuration directory.

---

## Name and Greeting

The profile can define:

* Custom name
* Custom greeting

Leaving the name empty allows the system username to be used as a fallback.

---

## Avatar Colors

The profile avatar can follow different Material roles:

* Primary
* Secondary
* Tertiary
* Error

Because these are palette roles rather than fixed colors, the avatar remains compatible with dynamic Material You themes.

---

## Avatar Shapes

Available avatar shapes include:

* Cookie 9 Sided
* Cookie 12 Sided
* Circle
* Clover 4 Leaf
* Burst
* Heart
* Bun

---

## Dashboard Header

The Dashboard can independently choose what appears in its identity header.

Profile image modes include:

* User Profile
* Distro Icon
* None

Header text modes include:

* Username
* Uptime
* Custom Text
* None

This means the user profile can exist without necessarily being displayed in the Dashboard.

---

# Presets

ii-p3drovfx includes a **Preset Manager** for saving complete shell configurations.

Presets are stored under:

`~/.config/illogical-impulse/presets/`

Creating a preset saves the current:

`config.json`

If the active wallpaper is a local file, the wallpaper is copied into the preset as well.

---

## Loading Presets

Loading a preset replaces the active configuration with the saved preset configuration.

The shell then reapplies the wallpaper/color pipeline using whichever Color Engine is stored inside that preset.

This means a preset can represent significantly more than a simple color theme.

It can preserve combinations of:

* Appearance
* Bar configuration
* Sidebar configuration
* Widgets
* Dock settings
* Wallpaper
* Services
* Interface preferences
* Other values stored in `config.json`

---

# Import and Export

Presets can be exported and shared.

## Export

Export produces a `.zip` containing:

* Sanitized `config.json`
* Associated wallpaper, when available

The configuration is sanitized before export so machine-specific paths can be handled more safely.

## Import

The Preset Manager accepts:

* `.zip`
* `.json`

Imported configurations are also sanitized before being stored.

## Delete

Presets and their associated wallpaper copies can be removed directly from the manager.

---

# Manual Configuration

The graphical Settings application exposes a very large part of ii-p3drovfx, but **not every configuration value is necessarily available through the UI**.

The main persistent configuration file remains:

`~/.config/illogical-impulse/config.json`

The Presets page itself explicitly provides access to this path for advanced users.

Manual editing is therefore still useful for:

* Experimental options
* Recently added features without a Settings control
* Advanced configuration
* Troubleshooting
* Values intentionally not exposed in the graphical interface

Care should be taken when changing nested configuration structures manually.

---

# Persistent vs Runtime State

Not every shell value belongs in `config.json`.

ii-p3drovfx separates different types of state.

## `Config.qml`

Stores persistent user preferences.

Examples:

* Theme preferences
* Bar layout
* Widget configuration
* Sidebar behavior
* Appearance settings

## `Persistent.qml`

Stores persistent internal UI state that is not normally considered a user-facing preference.

Examples may include remembered tabs or other internal UI choices.

## `GlobalStates.qml`

Stores temporary runtime state.

Examples include whether a popup, sidebar or editor is currently open.

Runtime state is not intended to survive a shell restart.

---

# Settings Architecture

The Settings application is itself modular.

Large configuration areas are separated into dedicated pages such as:

* Colors & Themes
* Bar
* Dynamic Island
* Sidebars
* Dock
* Background
* Widgets
* Windows
* Workspaces
* Displays
* User Profile
* Screen Capture
* Notifications
* Lock Screen
* Core Services
* Privacy
* Tasks & Accounts
* Presets
* About & Updates

Dense areas can also open smaller sub-pages instead of placing every control inside one extremely long settings screen.

---

# Settings Search and Navigation

The Settings system supports navigation between related configuration areas.

Modules can link directly to another page or even highlight a specific configuration section.

This is used throughout Settings for relationships such as:

* Background → Window Blur
* Background → Lock Screen Blur
* Bar → Dynamic Island
* Widgets → Lock Screen Widgets

The Settings search system can also navigate to matching sections and visually highlight the relevant configuration card.

---

# Configuration Philosophy

The goal of ii-p3drovfx customization is not to expose arbitrary visual constants.

Instead, major components share common systems for:

* Material colors
* Typography
* Rounding
* Motion
* Configuration persistence
* Monitor awareness
* Theme generation

As a result, changing a global design preference can affect multiple modules consistently.

A different Material palette can update the entire shell.

A different rounding value can reshape numerous surfaces.

A different animation multiplier can change motion throughout the interface.

And a Preset can replace many of these choices together as a complete desktop configuration.

---

# Related Pages

* [[Home]]
* [[Sidebar Dashboard|Sidebar-Dashboard]]
* [[Desktop Widgets|Desktop-Widgets]]
* [[Bar & Dynamic Island|Bar-and-Dynamic-Island]]
* [[Wallpaper System|Wallpaper-System]]
* [[Overview & Workspaces|Overview-and-Workspaces]]
* [[System Integration|System-Integration]]
* [[Screenshot Editor|Screenshot-Editor]]
* [[Video Editor|Video-Editor]]

---

[← Back to Home](Home)
