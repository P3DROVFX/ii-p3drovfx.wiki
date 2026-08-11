<html><head></head><body><h1>Sidebar Dashboard</h1><p>The <strong>Sidebar Dashboard</strong> is one of the main control surfaces in ii-p3drovfx.</p><p>It combines system controls, notifications, Quick Toggles and productivity widgets in a single Material 3 interface, with extensive customization available directly from Settings.</p><blockquote></blockquote><hr><h2>Overview</h2><p>The Sidebar Dashboard is divided into four main areas:</p><ul><li><p><strong>Header</strong></p></li><li><p><strong>Quick Toggles &amp; Sliders</strong></p></li><li><p><strong>Notifications</strong></p></li><li><p><strong>Bottom Widgets</strong></p><ul><li><p>Calendar</p></li><li><p>To Do</p></li><li><p>Timer</p></li></ul></li></ul><p>Each section is implemented independently, allowing parts of the Dashboard to be loaded, updated or configured without treating the entire sidebar as a single component.</p><hr><h2>Sidebar behavior</h2><p>The Dashboard is displayed as a Wayland panel and can be positioned on either side of the screen.</p><p>Available position modes include:</p>
Setting | Behavior
-- | --
Default | Uses the default control-sidebar position
Inverted | Uses the opposite sidebar position
Left | Forces the Dashboard to the left side
Right | Forces the Dashboard to the right side

<p>When a dialog is opened, the Dashboard transitions its interface to emphasize the selected control.</p><blockquote></blockquote><hr><h1>Notifications</h1><p>The center section of the Dashboard contains the integrated notification list.</p><p>Notifications are presented directly inside the sidebar instead of requiring a separate standalone notification center.</p><p>This section occupies the flexible space between the Quick Settings area and the bottom productivity widgets.</p><blockquote></blockquote><hr><h1>Calendar, To Do and Timer</h1><p>The lower section of the Dashboard contains three productivity pages.</p><h2>Calendar</h2><p>Provides the integrated calendar interface and date-related information.</p>## To Do

The built-in **To Do** widget is more than a local task list. It can operate either as a standalone task manager or as a frontend for **TickTick**.

The interface separates tasks into:

* Unfinished tasks
* Completed tasks

Tasks with due dates are automatically prioritized in the list, while tasks without dates remain available as regular entries.

### TickTick Sync

ii-p3drovfx includes native integration with the **TickTick Open API**.

When TickTick is configured, the Dashboard automatically switches from the local task database to the user's TickTick Inbox.

Actions performed directly from the Dashboard are synchronized with TickTick, including:

* Creating tasks
* Completing tasks
* Deleting tasks
* Refreshing the task list

This means tasks created from the Sidebar can immediately become part of the user's normal TickTick workflow on other devices.

The service also refreshes automatically every few minutes.

### Sync status

A cloud indicator is displayed directly inside the To Do interface.

Its state shows whether TickTick is:

* Connected and synchronized
* Currently synchronizing
* Not configured

The indicator can also be clicked to manually refresh TickTick.

If TickTick has not been configured yet, clicking it opens the appropriate Settings page.

> 📸 **Screenshot placeholder — TickTick Sync**
> Add a screenshot showing the To Do widget with the TickTick cloud status indicator.

### Local fallback

TickTick is completely optional.

When no TickTick credentials are available, the same To Do interface automatically falls back to ii-p3drovfx's local task storage.

This allows the widget to remain fully usable without any external account.

### Authentication and credential storage

TickTick can be configured directly from the graphical Settings interface.

The setup page provides:

* TickTick Client ID
* Client Secret
* Access Token
* Link to the TickTick Developer Center
* Browser-based authorization and token generation

Credentials are stored through the shell's secure keyring integration, with `.env` support available as a fallback.

This allows TickTick to remain integrated with the shell without storing API credentials directly inside the main `config.json`.
<h2>Timer</h2><p>Provides the integrated Timer / Pomodoro interface.</p><p>The selected page is persisted, allowing the Dashboard to remember the previously active productivity tool.</p><p>The entire section can also be collapsed.</p><p>When collapsed, it becomes a compact row containing date and remaining-task information.</p><p>The section also supports keyboard navigation with:</p><ul><li><p><code>Ctrl + Page Up</code></p></li><li><p><code>Ctrl + Page Down</code></p></li></ul><blockquote></blockquote><hr><h1>Screen Corner Controls</h1><p>The Sidebar Dashboard can also be integrated into screen-corner interactions.</p><p>Settings include options for:</p><ul><li><p>Enabling corner activation</p></li><li><p>Opening on hover</p></li><li><p>Requiring the absolute screen corner</p></li><li><p>Changing the vertical offset</p></li><li><p>Moving the activation region to the bottom</p></li><li><p>Using scrolling for value controls such as volume and brightness</p></li><li><p>Visualizing the active corner region</p></li><li><p>Configuring activation-region width</p></li><li><p>Configuring activation-region height</p></li></ul><p>This allows the edge of the screen to act as an additional interaction surface for the shell.</p><hr><h1>Material You integration</h1><p>The Dashboard uses the same appearance system as the rest of ii-p3drovfx.</p><p>Its surfaces, colors, typography and animations react to the active shell theme.</p><p>When expressive bar colors are enabled, the Dashboard can also use the currently selected expressive color theme.</p><p>This keeps the sidebar visually integrated with the rest of the desktop.</p><hr><h1>Configuration</h1><p>Most Dashboard options can be changed from the graphical Settings application.</p><h2>Settings → Sidebars</h2><p>Available options include:</p><ul><li><p>Sidebar position</p></li><li><p>Keep sidebar loaded</p></li><li><p>Quick Toggle style</p></li><li><p>Android grid columns</p></li><li><p>Three-state capsule controls</p></li><li><p>Fixed sliders</p></li><li><p>Brightness slider</p></li><li><p>Gamma slider</p></li><li><p>Volume slider</p></li><li><p>Microphone slider</p></li><li><p>Slider orientation</p></li><li><p>Screen corner activation</p></li></ul><h2>Settings → User Profile</h2><p>Available options include:</p><ul><li><p>Profile picture</p></li><li><p>Custom name</p></li><li><p>Custom greeting</p></li><li><p>Avatar shape</p></li><li><p>Avatar color</p></li><li><p>Dashboard profile image type</p></li><li><p>Dashboard header text mode</p></li><li><p>Custom header text</p></li></ul><p>The corresponding persistent configuration is primarily stored under <code>Config.options.sidebar</code>.</p><hr><h1>Architecture</h1><p>The primary implementation is located in:</p><p><code>modules/ii/sidebarDashboard/</code></p><p>Important components include:</p><h3><code>SidebarDashboard.qml</code></h3><p>Creates and controls the Wayland sidebar window.</p><p>Responsibilities include:</p><ul><li><p>Panel positioning</p></li><li><p>Keyboard focus</p></li><li><p>Dismiss behavior</p></li><li><p>Left/right positioning</p></li><li><p>Content lifecycle</p></li></ul><h3><code>SidebarDashboardContent.qml</code></h3><p>Coordinates the main visible Dashboard interface.</p><p>It manages:</p><ul><li><p>Header</p></li><li><p>Quick Toggles</p></li><li><p>Notifications</p></li><li><p>Bottom widgets</p></li><li><p>Integrated dialogs</p></li></ul><h3><code>quickToggles/AndroidQuickPanel.qml</code></h3><p>Implements the Android-style Quick Settings system.</p><p>Responsibilities include:</p><ul><li><p>Grid layout</p></li><li><p>Multiple pages</p></li><li><p>Page navigation</p></li><li><p>Dynamic height</p></li><li><p>Edit Mode</p></li><li><p>Moving toggles between pages</p></li><li><p>Fixed sliders</p></li></ul><h3><code>CenterWidgetGroup.qml</code></h3><p>Hosts the Dashboard notification list.</p><h3><code>BottomWidgetGroup.qml</code></h3><p>Manages:</p><ul><li><p>Calendar</p></li><li><p>To Do</p></li><li><p>Timer</p></li><li><p>Selected tab persistence</p></li><li><p>Collapsed state</p></li></ul><h3><code>SidebarsConfig.qml</code></h3><p>Provides the graphical configuration interface for sidebar behavior and Quick Toggles.</p><h3><code>UserProfileConfig.qml</code></h3><p>Provides profile settings and Dashboard header customization.</p><hr><h1>Related pages</h1><ul><li><p>[[Home]]</p></li><li><p>[[Screenshot Editor|Screenshot-Editor]]</p></li><li><p>[[Video Editor|Video-Editor]]</p></li><li><p>[[Customization]]</p></li><li><p>[[Notifications]]</p></li><li><p>[[System Integration|System-Integration]]</p></li></ul><hr><p><a>← Back to Home</a></p></body></html>