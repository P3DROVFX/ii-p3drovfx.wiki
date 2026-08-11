<html><head></head><body><h1>Overview &amp; Workspaces</h1><p>The <strong>Overview</strong> is ii-p3drovfx's visual workspace and window-management surface.</p><p>It provides a zoomed representation of the current Hyprland workspace environment where windows can be inspected, focused, closed, moved between workspaces and rearranged directly through drag-and-drop.</p><p>Rather than using a fixed workspace visualization, ii-p3drovfx automatically adapts the Overview to the active Hyprland layout and supports both traditional grid-based workspaces and the Hyprland scrolling layout.</p><hr><h1>DeepWiki Architecture Companion</h1><p>This page focuses on how the Overview and workspace-management features behave from the user's perspective.</p><p>For repository-wide architecture diagrams, source relationships and automatically generated implementation analysis, use the existing DeepWiki documentation:</p><p><a href="https://deepwiki.com/P3DROVFX/ii-p3drovfx/1-overview">Open ii-p3drovfx on DeepWiki</a></p><p>A useful way to read both documentation systems is:</p><p><strong>GitHub Wiki</strong></p><p>→ What the feature does<br>→ How to use it<br>→ Which options affect it<br>→ ii-p3drovfx-specific extensions</p><p><strong>DeepWiki</strong></p><p>→ Which components implement it<br>→ Source relationships<br>→ Generated architecture flows<br>→ Repository-level implementation details</p><p>The architecture flows below can therefore be used as an orientation map before exploring the corresponding implementation through DeepWiki.</p><hr><h1>Overview at a Glance</h1><p>The Overview combines three major concepts:</p><ol><li><p><strong>Workspace visualization</strong></p></li><li><p><strong>Window management</strong></p></li><li><p><strong>Search entry point</strong></p></li></ol><p>When no search query or specialized search mode is active, the workspace representation becomes the primary content.</p><p>The Overview is tightly integrated with Hyprland rather than maintaining its own independent model of windows and workspaces.</p><hr><h1>Opening the Overview</h1><p>The standard configuration exposes <strong>Super</strong> as the main Overview shortcut.</p><p>The Overview can also be controlled through Quickshell global shortcuts and IPC.</p><p>Supported actions include:</p><ul><li><p>Open</p></li><li><p>Close</p></li><li><p>Toggle</p></li><li><p>Open search-only mode</p></li><li><p>Set a search query</p></li><li><p>Open specific search modes</p></li></ul><p>The runtime state itself is controlled through:</p><p><code>GlobalStates.overviewOpen</code></p><hr><h1>Focused Monitor Behavior</h1><p>The Overview is monitor-aware.</p><p>Although the Overview infrastructure remains available globally, the expensive visual <code>PanelWindow</code> is created only for the currently focused monitor while it is needed.</p><p>This avoids keeping a full Overview rendering tree permanently active for every monitor.</p><p>When the Overview closes, its visual surface remains alive only long enough to finish its closing animation before being unloaded.</p><hr><h1>Overview Layout Modes</h1><p>ii-p3drovfx provides two fundamentally different workspace representations.</p><h2>Classic Overview</h2><p>Used with traditional Hyprland workspace layouts.</p><p>Workspaces are displayed as a configurable grid.</p><h2>Scrolling Overview</h2><p>Used when Hyprland reports the active layout as:</p><p><code>scrolling</code></p><p>Instead of presenting workspaces as a conventional grid, ii-p3drovfx uses a vertically navigable workspace representation designed around Hyprland's scrolling behavior.</p><p>The mode is selected automatically.</p><p>There is no need to manually switch the Overview every time the Hyprland layout changes.</p><hr><h1>Classic Overview</h1><p>The Classic Overview displays multiple workspaces at once as scaled desktop cells.</p><p>Each workspace reproduces the monitor's effective dimensions while accounting for:</p><ul><li><p>Monitor scale</p></li><li><p>Monitor transformation</p></li><li><p>Reserved screen areas</p></li><li><p>Bar / shell geometry</p></li></ul><p>The number of visible workspace cells is controlled by:</p><ul><li><p>Rows</p></li><li><p>Columns</p></li></ul><p>This makes the Overview usable as anything from a compact workspace strip to a large multi-row grid.</p><hr><h1>Automatic Scaling</h1><p>By default, ii-p3drovfx automatically calculates an appropriate Overview scale from the configured number of rows and columns.</p><p>As more workspaces are displayed simultaneously, their previews become smaller.</p><p>A global <strong>Auto-Scale Factor</strong> can then fine-tune the calculated result.</p><p>For users who prefer direct control, automatic scaling can be disabled and replaced with a custom scale percentage.</p><p>Settings:</p><p><strong>Settings → Overview → Overview Configuration</strong></p><p>Available controls include:</p><ul><li><p>Manual Scale</p></li><li><p>Auto-Scale Factor</p></li><li><p>Custom Scale</p></li></ul><hr><h1>Workspace Ordering</h1><p>The Classic Overview can reverse both axes independently.</p><h2>Horizontal Direction</h2><ul><li><p>Left to Right</p></li><li><p>Right to Left</p></li></ul><h2>Vertical Direction</h2><ul><li><p>Top-down</p></li><li><p>Bottom-up</p></li></ul><p>The workspace IDs themselves remain Hyprland workspaces; only their visual placement changes.</p><hr><h1>Workspace Groups</h1><p>The Overview does not assume that every workspace number must appear simultaneously.</p><p>The visible workspaces are organized into groups based on:</p><p><strong>rows × columns</strong></p><p>For example, a <code>2 × 5</code> Overview shows ten workspaces at a time.</p><p>When the active workspace belongs to a later group, the Overview calculates the corresponding range instead of permanently rendering an unlimited list.</p><hr><h1>Window Previews</h1><p>Each Hyprland window can be represented by a scaled preview inside its workspace.</p><p>Window previews use Wayland screencopy through Quickshell.</p><p>They can be enabled or disabled from:</p><p><strong>Settings → Overview → Show window previews</strong></p><hr><h2>Frozen vs Live Preview</h2><p>By default, window previews do not need to continuously capture every frame.</p><p>This significantly reduces the cost of rendering the Overview.</p><p>ii-p3drovfx can recapture a window when its geometry changes, including cases where Hyprland silently retiled a window after another application was moved into the workspace.</p><p>When the <strong>Keep screencopy live</strong> option is enabled, previews can instead remain live.</p><p>This option is primarily related to the Overview zoom-animation system.</p><hr><h1>Window Icons</h1><p>Application icons can be displayed over window previews.</p><p>Options include:</p><ul><li><p>Show icons</p></li><li><p>Center icons</p></li></ul><p>Application icons are resolved through the shell's application index using the window class reported by Hyprland.</p><p>When a window becomes very small in the Overview, the icon automatically occupies a larger proportion of the preview so that the application remains identifiable.</p><hr><h1>Focusing a Window</h1><p>Left-clicking a window preview focuses the real Hyprland window.</p><p>The Overview then closes.</p><p>Flow:</p><p><strong>Click window preview</strong></p><p>→ resolve Hyprland window address</p><p>→ dispatch focus command</p><p>→ focus real window</p><p>→ close Overview</p><hr><h1>Closing a Window</h1><p>Middle-clicking a window preview sends a close request to the corresponding Hyprland window.</p><p>This makes basic window management possible without first switching to the workspace containing the application.</p><hr><h1>Dragging Windows Between Workspaces</h1><p>Window previews are draggable.</p><p>Dragging a window over another workspace moves the real Hyprland window to that workspace.</p><p>Flow:</p><p><strong>Drag window</strong></p><p>→ enter target workspace</p><p>→ highlight destination</p><p>→ release</p><p>→ Hyprland moves the window</p><p>→ Overview refreshes window state</p><p>The move is performed without automatically following the window to its new workspace.</p><hr><h1>Swapping Windows</h1><p>A window can also be dropped directly over another window.</p><p>When both windows belong to the same workspace, ii-p3drovfx asks Hyprland to swap their positions.</p><p>Flow:</p><p><strong>Window A</strong></p><p>→ drag over Window B</p><p>→ release</p><p>→ Hyprland window swap</p><p>This gives the Overview direct control over tiled layout arrangement.</p><hr><h1>Moving and Swapping Across Workspaces</h1><p>Dropping a window over another window in a different workspace combines two operations:</p><ol><li><p>Move the dragged window to the target workspace</p></li><li><p>Swap it with the selected target window</p></li></ol><p>The Overview refreshes its Hyprland state after the operation so the visual layout follows the real compositor state.</p><hr><h1>Floating Windows</h1><p>Floating windows are also represented according to their real position inside the workspace.</p><p>When moved through the Overview, their relative position can be converted back into monitor coordinates instead of forcing them into a tiled layout.</p><p>This helps preserve the spatial behavior expected from floating applications.</p><hr><h1>Active Workspace Indicator</h1><p>The currently active workspace is outlined using the active Material color.</p><p>The indicator animates between workspace cells when the active workspace changes.</p><p>In scrolling mode, the indicator instead follows the active window representation.</p><hr><h1>Cascade Entrance Animation</h1><p>The Classic Overview supports an optional <strong>Cascade Workspace Entrance</strong>.</p><p>Instead of every workspace appearing simultaneously, cells enter with a short staggered delay.</p><p>Each workspace receives:</p><ul><li><p>Opacity transition</p></li><li><p>Position transition</p></li><li><p>Scale transition</p></li></ul><p>The effect can be disabled from Settings.</p><hr><h1>Overview Animation Styles</h1><p>Three main entrance styles are available.</p><h2>Slide + Bounce</h2><p>Uses a stronger spatial entrance with a small overshoot.</p><h2>Smooth Slide</h2><p>Uses a more restrained sliding transition.</p><h2>Zoom In</h2><p>Combines scale and opacity for a centered zoom-like entrance.</p><p>Some search configurations automatically favor the zoom behavior to keep transitions visually coherent with the search interface.</p><hr><h1>Overview Zoom System</h1><p>ii-p3drovfx can go beyond scaling only the Overview cards.</p><p>An experimental background integration can visually zoom the desktop when the Overview or Cheatsheet opens.</p><p>Available styles include:</p><ul><li><p>Gnome Like</p></li><li><p>Default</p></li><li><p>Zoom In</p></li></ul><p>Depending on the selected mode, the system can coordinate:</p><ul><li><p>Wallpaper scaling</p></li><li><p>Window screencopies</p></li><li><p>Overview</p></li><li><p>Desktop background</p></li><li><p>Compositor blur</p></li></ul><p>This makes opening the Overview feel like temporarily moving the entire desktop into a workspace-management layer.</p><hr><h1>Window Zoom with Wallpaper</h1><p>With compatible static wallpapers, window previews can participate in the wallpaper zoom animation.</p><p>This produces a more spatial transition where the current desktop appears to move away while the Overview interface appears above it.</p><p>A separate option determines whether those window captures remain live or freeze during the transition.</p><hr><h1>Video Wallpaper Compatibility</h1><p>Some Overview background effects require a static image.</p><p>When a video wallpaper or Wallpaper Engine background is active, ii-p3drovfx automatically restricts incompatible zoom styles.</p><p>The normal default zoom remains available because it can scale the existing video plane directly.</p><p>Effects that depend on static-image processing are disabled until a compatible wallpaper is active again.</p><hr><h1>Scrolling Overview</h1><p>When:</p><p><code>Persistent.states.hyprland.layout === "scrolling"</code></p><p>the normal grid is replaced by:</p><p><code>ScrollingOverviewWidget.qml</code></p><p>This interface is designed specifically around the spatial behavior of Hyprland's scrolling layout.</p><hr><h1>Scrolling Workspace Navigation</h1><p>The Scrolling Overview displays a sequence of workspace surfaces vertically.</p><p>The currently selected workspace expands horizontally relative to the surrounding workspace cards.</p><p>This makes the active workspace easier to identify without breaking the continuous visual flow.</p><hr><h2>Mouse Wheel</h2><p>Normal wheel scrolling navigates the workspace sequence.</p><p>The Overview updates its internal scroll position while preserving the relationship between workspace previews and the active workspace.</p><hr><h2>Shift + Wheel</h2><p>Holding <strong>Shift</strong> while scrolling changes the horizontal window offset inside the active scrolling workspace.</p><p>This is useful when the scrolling layout contains windows extending beyond the central visible area.</p><hr><h1>Scrolling Window Representation</h1><p>Tiled windows in Scrolling mode are positioned according to their real Hyprland geometry.</p><p>The Overview tracks:</p><ul><li><p>Window width</p></li><li><p>Window position</p></li><li><p>Workspace</p></li><li><p>Previously focused window</p></li><li><p>Current active window</p></li></ul><p>The last focused window is used as a reference when centering the scrolling layout representation.</p><p>Floating windows retain a position based on their real monitor coordinates.</p><hr><h1>Scrolling Mode Interactions</h1><p>The same core window-management interactions remain available.</p><p>Users can:</p><ul><li><p>Focus windows</p></li><li><p>Close windows</p></li><li><p>Drag windows</p></li><li><p>Move them between workspaces</p></li><li><p>Swap tiled windows</p></li></ul><p>This keeps the interaction model consistent between Classic and Scrolling modes even though their visual representations are fundamentally different.</p><hr><h1>Workspace Map</h1><p>Multi-monitor Hyprland setups can assign independent workspace ranges to different monitors.</p><p>This is handled through <strong>Workspace Map</strong>.</p><p>Settings:</p><p><strong>Settings → Workspaces → Display Options → Use workspace map</strong></p><p>Each monitor can receive a starting workspace.</p><p>For example:</p>
Monitor | Start
-- | --
Monitor 1 | 1
Monitor 2 | 11
Monitor 3 | 21

<p>Together, they turn Hyprland workspaces from simple numbered desktops into a broader workspace-management system.</p><hr><h1>Related Pages</h1><ul><li><p>[[Home]]</p></li><li><p>[[Bar &amp; Dynamic Island|Bar-and-Dynamic-Island]]</p></li><li><p>[[Launcher &amp; Search|Launcher-and-Search]]</p></li><li><p>[[Desktop Widgets|Desktop-Widgets]]</p></li><li><p>[[Customization]]</p></li><li><p>[[System Integration|System-Integration]]</p></li><li><p>[[Keybinds]]</p></li></ul><hr><p><a>← Back to Home</a></p></body></html># Overview & Workspaces

The **Overview** is ii-p3drovfx's visual workspace and window-management surface.

It provides a zoomed representation of the current Hyprland workspace environment where windows can be inspected, focused, closed, moved between workspaces and rearranged directly through drag-and-drop.

Rather than using a fixed workspace visualization, ii-p3drovfx automatically adapts the Overview to the active Hyprland layout and supports both traditional grid-based workspaces and the Hyprland scrolling layout.

---

# DeepWiki Architecture Companion

This page focuses on how the Overview and workspace-management features behave from the user's perspective.

For repository-wide architecture diagrams, source relationships and automatically generated implementation analysis, use the existing DeepWiki documentation:

[[Open ii-p3drovfx on DeepWiki](https://deepwiki.com/P3DROVFX/ii-p3drovfx/1-overview)](https://deepwiki.com/P3DROVFX/ii-p3drovfx/1-overview)

A useful way to read both documentation systems is:

**GitHub Wiki**

→ What the feature does
→ How to use it
→ Which options affect it
→ ii-p3drovfx-specific extensions

**DeepWiki**

→ Which components implement it
→ Source relationships
→ Generated architecture flows
→ Repository-level implementation details

The architecture flows below can therefore be used as an orientation map before exploring the corresponding implementation through DeepWiki.

---

# Overview at a Glance

The Overview combines three major concepts:

1. **Workspace visualization**
2. **Window management**
3. **Search entry point**

When no search query or specialized search mode is active, the workspace representation becomes the primary content.

The Overview is tightly integrated with Hyprland rather than maintaining its own independent model of windows and workspaces.

---

# Opening the Overview

The standard configuration exposes **Super** as the main Overview shortcut.

The Overview can also be controlled through Quickshell global shortcuts and IPC.

Supported actions include:

* Open
* Close
* Toggle
* Open search-only mode
* Set a search query
* Open specific search modes

The runtime state itself is controlled through:

`GlobalStates.overviewOpen`

---

# Focused Monitor Behavior

The Overview is monitor-aware.

Although the Overview infrastructure remains available globally, the expensive visual `PanelWindow` is created only for the currently focused monitor while it is needed.

This avoids keeping a full Overview rendering tree permanently active for every monitor.

When the Overview closes, its visual surface remains alive only long enough to finish its closing animation before being unloaded.

---

# Overview Layout Modes

ii-p3drovfx provides two fundamentally different workspace representations.

## Classic Overview

Used with traditional Hyprland workspace layouts.

Workspaces are displayed as a configurable grid.

## Scrolling Overview

Used when Hyprland reports the active layout as:

`scrolling`

Instead of presenting workspaces as a conventional grid, ii-p3drovfx uses a vertically navigable workspace representation designed around Hyprland's scrolling behavior.

The mode is selected automatically.

There is no need to manually switch the Overview every time the Hyprland layout changes.

---

# Classic Overview

The Classic Overview displays multiple workspaces at once as scaled desktop cells.

Each workspace reproduces the monitor's effective dimensions while accounting for:

* Monitor scale
* Monitor transformation
* Reserved screen areas
* Bar / shell geometry

The number of visible workspace cells is controlled by:

* Rows
* Columns

This makes the Overview usable as anything from a compact workspace strip to a large multi-row grid.

---

# Automatic Scaling

By default, ii-p3drovfx automatically calculates an appropriate Overview scale from the configured number of rows and columns.

As more workspaces are displayed simultaneously, their previews become smaller.

A global **Auto-Scale Factor** can then fine-tune the calculated result.

For users who prefer direct control, automatic scaling can be disabled and replaced with a custom scale percentage.

Settings:

**Settings → Overview → Overview Configuration**

Available controls include:

* Manual Scale
* Auto-Scale Factor
* Custom Scale

---

# Workspace Ordering

The Classic Overview can reverse both axes independently.

## Horizontal Direction

* Left to Right
* Right to Left

## Vertical Direction

* Top-down
* Bottom-up

The workspace IDs themselves remain Hyprland workspaces; only their visual placement changes.

---

# Workspace Groups

The Overview does not assume that every workspace number must appear simultaneously.

The visible workspaces are organized into groups based on:

**rows × columns**

For example, a `2 × 5` Overview shows ten workspaces at a time.

When the active workspace belongs to a later group, the Overview calculates the corresponding range instead of permanently rendering an unlimited list.

---

# Window Previews

Each Hyprland window can be represented by a scaled preview inside its workspace.

Window previews use Wayland screencopy through Quickshell.

They can be enabled or disabled from:

**Settings → Overview → Show window previews**

---

## Frozen vs Live Preview

By default, window previews do not need to continuously capture every frame.

This significantly reduces the cost of rendering the Overview.

ii-p3drovfx can recapture a window when its geometry changes, including cases where Hyprland silently retiled a window after another application was moved into the workspace.

When the **Keep screencopy live** option is enabled, previews can instead remain live.

This option is primarily related to the Overview zoom-animation system.

---

# Window Icons

Application icons can be displayed over window previews.

Options include:

* Show icons
* Center icons

Application icons are resolved through the shell's application index using the window class reported by Hyprland.

When a window becomes very small in the Overview, the icon automatically occupies a larger proportion of the preview so that the application remains identifiable.

---

# Focusing a Window

Left-clicking a window preview focuses the real Hyprland window.

The Overview then closes.

Flow:

**Click window preview**

→ resolve Hyprland window address

→ dispatch focus command

→ focus real window

→ close Overview

---

# Closing a Window

Middle-clicking a window preview sends a close request to the corresponding Hyprland window.

This makes basic window management possible without first switching to the workspace containing the application.

---

# Dragging Windows Between Workspaces

Window previews are draggable.

Dragging a window over another workspace moves the real Hyprland window to that workspace.

Flow:

**Drag window**

→ enter target workspace

→ highlight destination

→ release

→ Hyprland moves the window

→ Overview refreshes window state

The move is performed without automatically following the window to its new workspace.

---

# Swapping Windows

A window can also be dropped directly over another window.

When both windows belong to the same workspace, ii-p3drovfx asks Hyprland to swap their positions.

Flow:

**Window A**

→ drag over Window B

→ release

→ Hyprland window swap

This gives the Overview direct control over tiled layout arrangement.

---

# Moving and Swapping Across Workspaces

Dropping a window over another window in a different workspace combines two operations:

1. Move the dragged window to the target workspace
2. Swap it with the selected target window

The Overview refreshes its Hyprland state after the operation so the visual layout follows the real compositor state.

---

# Floating Windows

Floating windows are also represented according to their real position inside the workspace.

When moved through the Overview, their relative position can be converted back into monitor coordinates instead of forcing them into a tiled layout.

This helps preserve the spatial behavior expected from floating applications.

---

# Active Workspace Indicator

The currently active workspace is outlined using the active Material color.

The indicator animates between workspace cells when the active workspace changes.

In scrolling mode, the indicator instead follows the active window representation.

---

# Cascade Entrance Animation

The Classic Overview supports an optional **Cascade Workspace Entrance**.

Instead of every workspace appearing simultaneously, cells enter with a short staggered delay.

Each workspace receives:

* Opacity transition
* Position transition
* Scale transition

The effect can be disabled from Settings.

---

# Overview Animation Styles

Three main entrance styles are available.

## Slide + Bounce

Uses a stronger spatial entrance with a small overshoot.

## Smooth Slide

Uses a more restrained sliding transition.

## Zoom In

Combines scale and opacity for a centered zoom-like entrance.

Some search configurations automatically favor the zoom behavior to keep transitions visually coherent with the search interface.

---

# Overview Zoom System

ii-p3drovfx can go beyond scaling only the Overview cards.

An experimental background integration can visually zoom the desktop when the Overview or Cheatsheet opens.

Available styles include:

* Gnome Like
* Default
* Zoom In

Depending on the selected mode, the system can coordinate:

* Wallpaper scaling
* Window screencopies
* Overview
* Desktop background
* Compositor blur

This makes opening the Overview feel like temporarily moving the entire desktop into a workspace-management layer.

---

# Window Zoom with Wallpaper

With compatible static wallpapers, window previews can participate in the wallpaper zoom animation.

This produces a more spatial transition where the current desktop appears to move away while the Overview interface appears above it.

A separate option determines whether those window captures remain live or freeze during the transition.

---

# Video Wallpaper Compatibility

Some Overview background effects require a static image.

When a video wallpaper or Wallpaper Engine background is active, ii-p3drovfx automatically restricts incompatible zoom styles.

The normal default zoom remains available because it can scale the existing video plane directly.

Effects that depend on static-image processing are disabled until a compatible wallpaper is active again.

---

# Scrolling Overview

When:

`Persistent.states.hyprland.layout === "scrolling"`

the normal grid is replaced by:

`ScrollingOverviewWidget.qml`

This interface is designed specifically around the spatial behavior of Hyprland's scrolling layout.

---

# Scrolling Workspace Navigation

The Scrolling Overview displays a sequence of workspace surfaces vertically.

The currently selected workspace expands horizontally relative to the surrounding workspace cards.

This makes the active workspace easier to identify without breaking the continuous visual flow.

---

## Mouse Wheel

Normal wheel scrolling navigates the workspace sequence.

The Overview updates its internal scroll position while preserving the relationship between workspace previews and the active workspace.

---

## Shift + Wheel

Holding **Shift** while scrolling changes the horizontal window offset inside the active scrolling workspace.

This is useful when the scrolling layout contains windows extending beyond the central visible area.

---

# Scrolling Window Representation

Tiled windows in Scrolling mode are positioned according to their real Hyprland geometry.

The Overview tracks:

* Window width
* Window position
* Workspace
* Previously focused window
* Current active window

The last focused window is used as a reference when centering the scrolling layout representation.

Floating windows retain a position based on their real monitor coordinates.

---

# Scrolling Mode Interactions

The same core window-management interactions remain available.

Users can:

* Focus windows
* Close windows
* Drag windows
* Move them between workspaces
* Swap tiled windows

This keeps the interaction model consistent between Classic and Scrolling modes even though their visual representations are fundamentally different.

---

# Workspace Map

Multi-monitor Hyprland setups can assign independent workspace ranges to different monitors.

This is handled through **Workspace Map**.

Settings:

**Settings → Workspaces → Display Options → Use workspace map**

Each monitor can receive a starting workspace.

For example:

| Monitor   | Start |
| --------- | ----: |
| Monitor 1 |     1 |
| Monitor 2 |    11 |
| Monitor 3 |    21 |

The exact values remain user-configurable.

---

# Overview Workspace Map Synchronization

Workspace Map can optionally be synchronized with the Overview.

Enable:

**Sync overview map**

When active, the same monitor ranges used by the Bar workspace widget are applied to the Overview.

This prevents the Overview on one monitor from accidentally showing the workspace range intended for another display.

---

# Workspace Map Flow

**Monitor**

→ Hyprland monitor index

→ Workspace Map

→ monitor workspace offset

→ active workspace group

→ Overview workspace range

This same concept is reused by other workspace-management tools in ii-p3drovfx.

---

# Workspace Bar Integration

Workspace configuration is shared with the Bar.

The Bar workspace widget can display:

* Workspace numbers
* Application icons
* Dynamic workspaces
* Custom number styles
* Material shapes
* Workspace counts

The Overview consumes part of the same workspace configuration so the two surfaces remain consistent.

---

# Dynamic Workspaces

The Bar can optionally hide empty workspaces and show only workspaces that currently contain windows.

This affects the persistent Bar workspace representation rather than changing Hyprland itself.

When Dynamic Workspaces is disabled, the number of workspace indicators can be configured directly.

---

# Workspace App Icons

The Bar workspace indicator can display icons for applications occupying each workspace.

Icons can optionally receive a monochrome Material tint.

The tint percentage can also be customized.

---

# Workspace Number Styles

Workspace labels are not restricted to Arabic numerals.

Available presets include:

* Normal
* Han characters
* Roman numerals

This changes their presentation while keeping the underlying Hyprland workspace IDs intact.

---

# Active Workspace Shapes

The Bar's active-workspace indicator can use Material Shapes.

The shape can be selected from the shared Material shape catalog, including forms such as:

* Circle
* Pill
* Diamond
* Clover
* Cookies
* Burst
* Heart
* Pixel Circle

A random active-indicator shape mode is also available when a fixed Material Shape is not being used.

---

# Workspace Profiles

**Workspace Profiles** are an advanced ii-p3drovfx workspace-management feature.

They are not part of the visual Overview itself.

Instead, they extend the workspace system by allowing complete working environments to be captured and restored from the **Workspaces tab of the Cheatsheet**.

A profile can represent setups such as:

* Development
* Gaming
* Design
* Study
* Streaming
* Communication

---

# Saving a Workspace Profile

The Workspaces interface contains a **New snapshot** action.

Creating a snapshot captures the current workspace arrangement into a reusable profile.

Profiles can contain metadata such as:

* Name
* Emoji
* Description
* Saved windows
* Target workspaces
* Application launch behavior

Profiles are stored separately from the main shell configuration.

---

# Workspace Profile Storage

Profiles are stored as individual JSON files under:

`~/.config/illogical-impulse/workspace_profiles/`

Because they are independent files, profiles can be backed up or synchronized separately from the main ii-p3drovfx configuration.

---

# Workspace Profile Manager

The QML interface communicates with:

`WorkspaceProfileService.qml`

which delegates the heavy workspace operations to a native Rust backend:

`workspace_profile_manager`

The QML service acts as the bridge between:

**Cheatsheet UI**

→ **WorkspaceProfileService**

→ **Rust backend**

→ **Hyprland**

→ **profile JSON files**

---

# Profile Management

The Workspaces tab can:

* Create snapshots
* Restore profiles
* Rename profiles
* Delete profiles
* Pin profiles
* Change profile emoji
* Change profile description

Profiles can also be filtered through the built-in search field.

---

# Profile Shortcuts

Visible profiles receive quick keyboard shortcuts.

The first profiles can be restored with:

* `Ctrl + 1`
* `Ctrl + 2`
* ...
* `Ctrl + 9`

The Workspaces tab also provides shortcuts for:

* Creating a new snapshot
* Searching profiles
* Deleting numbered profiles

---

# Editing Profile Applications

Profiles are more than static lists.

The profile editor can manage individual application entries.

Per-window data can include:

* Application class
* Target workspace
* Automatic launch behavior
* Launch command

This allows a profile to describe applications that are not currently running when the profile is restored.

---

# Restoring a Workspace Profile

The restore flow is approximately:

**Select profile**

→ WorkspaceProfileService starts restore

→ native workspace manager reads profile

→ match existing applications

→ move matched windows to saved workspaces

→ optionally launch missing applications

→ place newly created windows into their configured workspace

This allows a working environment to be reconstructed instead of merely switching to one workspace.

---

# Missing Applications

A saved application does not necessarily need to already be running.

Profiles can store:

* `autolaunch`
* `launchCmd`

When configured, the backend can start the missing application while restoring the profile and wait for the corresponding window before moving it to the desired workspace.

---

# Profile Cleanup Behavior

Profiles also support advanced restoration policies for applications that do not belong to the saved layout.

These options are exposed internally as:

* Close others
* Kill others

They are intentionally more aggressive than ordinary workspace switching and should be configured per profile according to the desired restoration behavior.

---

# Native Workspace Profile Backend

Workspace Profiles use a Rust backend instead of implementing complex process and compositor orchestration directly in QML.

The backend source is located under:

`scripts/hyprland/workspace_profile_manager_src/`

The UI can detect when the compiled binary is unavailable and presents the build command required to compile it with Cargo.

---

# Workspace Compactor

ii-p3drovfx includes a second native workspace utility: **Workspace Compactor**.

It solves a different problem from Workspace Profiles.

Imagine the focused monitor currently has occupied workspaces:

`1, 3, 5`

Running the compactor reorganizes them into:

`1, 2, 3`

without separating windows that originally belonged to the same workspace.

---

# What the Workspace Compactor Preserves

The compactor is designed to preserve as much of the existing layout as possible.

It keeps:

* Windows grouped by workspace
* Window order
* Floating-window geometry
* Active workspace relationship

Tiled geometry is replayed on a best-effort basis so Hyprland can reconstruct a layout close to the original one.

Special and named workspaces are not compacted.

---

# Workspace Compactor and Multi-Monitor

The compactor only operates on the **focused monitor**.

Its `1..N` concept is relative to that monitor's configured workspace range.

If Workspace Map is enabled, the utility reads the same workspace mapping used by the Bar.

This means a secondary monitor using a range such as:

`11–20`

is compacted inside that monitor's range rather than moving its windows into the primary monitor's workspaces.

---

# Workspace Compactor Shortcut

The default integration exposes:

`Ctrl + Super + C`

for:

**Compact workspaces into 1..N**

The native binary is intentionally built locally rather than shipped precompiled.

Settings provides the Cargo build command required to install it.

Rust is the only build requirement for this utility.

---

# Overview and Search

The Overview and Launcher share the same main surface.

The search field lives above the workspace representation.

When a normal query starts, the workspace Overview is hidden and the interface transitions into search results.

When the query is cleared, the workspace Overview returns with its own reveal animation.

This transition is explicitly managed so returning from Search does not cause the Overview to suddenly appear without animation.

---

# Specialized Search Entry Points

The Overview controller also exposes direct entry points for specialized search modes such as:

* Clipboard
* Emoji
* Bluetooth
* Material Symbols

These modes are selected through configured search prefixes.

Their detailed behavior is documented separately in:

[[Launcher & Search|Launcher-and-Search]]

---

# Search-Only Mode

The shell can open the search interface without displaying workspace previews.

This is exposed as **Search Only Mode**.

It uses the same underlying Overview/Search infrastructure while suppressing the workspace portion.

---

# Connect Mode Interaction

When Search Connect Mode is active, the normal per-monitor Overview search surface is not used in the same way.

Search state can instead be routed into the connected search interface.

This allows Search to integrate with compatible shell surfaces such as the Dynamic Island without duplicating another search window.

See:

[[Bar & Dynamic Island|Bar-and-Dynamic-Island]]

and

[[Launcher & Search|Launcher-and-Search]]

for the full interaction model.

---

# Architecture Flow

The primary Overview pipeline is:

**Global shortcut / IPC**

→ `GlobalStates.overviewOpen`

→ `Overview.qml`

→ focused-monitor Overview `PanelWindow`

→ Search surface

→ Overview mode selection

→ Classic or Scrolling Overview

→ `HyprlandData` + `ToplevelManager`

→ `OverviewWindow`

→ real Hyprland windows

---

# Classic Overview Flow

**Hyprland workspaces**

→ monitor workspace range

→ rows × columns

→ workspace cells

→ filtered toplevel windows

→ scaled `OverviewWindow` previews

→ drag / focus / close interactions

---

# Scrolling Overview Flow

**Hyprland scrolling layout**

→ `Persistent.states.hyprland.layout`

→ `ScrollingOverviewWidget`

→ workspace sequence

→ focused-window reference

→ horizontally positioned window stream

→ scroll / drag / focus interactions

---

# Window Drag Flow

**User drags OverviewWindow**

→ detect target workspace or target window

→ Hyprland move / swap dispatch

→ Hyprland updates layout

→ `HyprlandData.updateWindowList()`

→ preview geometry updates

→ screencopy recapture when required

This is one of the key reasons the Overview depends heavily on the centralized `HyprlandData` service.

---

# Workspace Profile Flow

**Current desktop layout**

→ New Snapshot

→ `WorkspaceProfileService`

→ Rust `workspace_profile_manager`

→ JSON profile

Later:

**Saved profile**

→ Restore

→ Rust backend

→ existing and launched applications

→ Hyprland workspace placement

→ reconstructed working environment

---

# Workspace Compactor Flow

**Focused monitor**

→ detect occupied workspace IDs

→ calculate monitor workspace range

→ remove gaps

→ preserve window groups

→ restore floating geometry

→ restore active workspace relationship

---

# Architecture

The main Overview implementation is located under:

`modules/ii/overview/`

Important components include:

## `Overview.qml`

Main controller and Wayland surface management.

Responsible for:

* Per-monitor lifecycle
* Keyboard focus
* Opening and closing
* Search integration
* Overview animations
* Classic / Scrolling mode selection
* IPC
* Global shortcuts

## `OverviewWidget.qml`

Classic grid Overview.

Responsible for:

* Workspace grid
* Auto scaling
* Workspace grouping
* Window positioning
* Drag-and-drop
* Workspace focus
* Window swaps
* Active workspace indicator

## `ScrollingOverviewWidget.qml`

Scrolling-layout representation.

Responsible for:

* Scrolling workspace sequence
* Horizontal window positioning
* Wheel navigation
* Active-window alignment
* Drag-and-drop
* Scrolling-layout workspace interaction

## `OverviewWindow.qml`

Shared visual representation of a real Hyprland window.

Responsible for:

* Geometry scaling
* Screencopy
* App icon
* Monitor scaling
* Rounding
* Preview recapture
* Interaction state

---

# Shared Hyprland State

The Overview does not repeatedly query Hyprland independently from every component.

It relies primarily on:

`HyprlandData.qml`

This shared service exposes reactive information about:

* Monitors
* Workspaces
* Windows
* Active window
* Window addresses
* Window geometry

This state is then combined with Quickshell's `ToplevelManager` to connect Overview previews with their real Wayland windows.

---

# Configuration

Overview settings are available under:

**Settings → Overview**

Main options include:

### General

* Enable Overview
* Show icons
* Show window previews
* Center icons

### Scaling

* Automatic scaling
* Auto-Scale Factor
* Manual Scale

### Animation

* Slide + Bounce
* Smooth Slide
* Zoom In
* Cascade Workspace Entrance

### Classic Layout

* Rows
* Columns
* Horizontal direction
* Vertical direction

### Desktop Zoom

* Overview zoom animation
* Background zoom style
* Scale windows with wallpaper
* Live screencopy

---

# Workspace Configuration

Workspace settings are available under:

**Settings → Workspaces**

Main options include:

### Multi-Monitor

* Workspace Map
* Overview Map synchronization
* Per-monitor starting workspace

### Display

* Always show numbers
* Show application icons
* Icon tint
* Dynamic Workspaces
* Number of workspaces shown
* Maximum window count

### Number Presentation

* Normal
* Han characters
* Roman numerals

### Shape Customization

* Icon shape masks
* Active indicator Material Shape
* Random active indicator shape

### Advanced

* Dock Workspace Style
* Workspace Compactor

---

# Overview vs Workspace Profiles

These two features solve different problems.

| Feature             | Purpose                                                    |
| ------------------- | ---------------------------------------------------------- |
| Overview            | Manipulate the windows and workspaces that exist right now |
| Workspace Profiles  | Save and reconstruct a complete workspace arrangement      |
| Workspace Compactor | Remove gaps from the current workspace numbering           |
| Workspace Map       | Assign independent workspace ranges to monitors            |

Together, they turn Hyprland workspaces from simple numbered desktops into a broader workspace-management system.

---

# Related Pages

* [[Home]]
* [[Bar & Dynamic Island|Bar-and-Dynamic-Island]]
* [[Launcher & Search|Launcher-and-Search]]
* [[Desktop Widgets|Desktop-Widgets]]
* [[Customization]]
* [[System Integration|System-Integration]]
* [[Keybinds]]

---

[← Back to Home](Home)