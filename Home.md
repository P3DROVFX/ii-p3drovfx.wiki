# ii-p3drovfx Wiki

**A highly customizable Material 3 / Material You desktop shell for Hyprland, powered by Quickshell.**

ii-p3drovfx is a heavily customized evolution of [ii-vynx](https://github.com/vaguesyntax/ii-vynx), which itself is based on [illogical-impulse](https://github.com/end-4/dots-hyprland).

The project expands the original shell with new desktop tools, redesigned interfaces, deeper customization, productivity features and tighter system integration — while keeping Material 3 as its main visual language.

---

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/46492395-4bf7-41ea-aa37-84a7960750de" />
</p>

---

## ✨ What makes ii-p3drovfx different?

Rather than being only a collection of widgets, ii-p3drovfx aims to make the shell itself a complete desktop environment layer.

Many actions that would normally require separate applications are integrated directly into the Quickshell interface.

### 📊 Dashboard & Sidebar

The Sidebar Dashboard works as a central control surface for the desktop.

It combines system controls, notifications, widgets and quick settings inside a modular interface with support for different layouts.

Some of its features include:

* Paginated Quick Toggles
* Editable Quick Toggle pages
* Classic and Android-inspired Quick Settings layouts
* Wi-Fi and Bluetooth controls
* Audio input and output controls
* Night Light
* Dark Mode
* LocalSend
* VPN controls
* Tailscale
* DNS over TLS
* Calendar, To-Do and Timer/Pomodoro widgets
* Expandable system dialogs
* Configurable sidebar position and behavior

[[Explore Dashboard & Sidebar|Dashboard-and-Sidebar]]

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/e4076c0e-3a6a-4716-b1a6-19c09a9145f8" />
</p>

---

### 📸 Screenshot Editor

The Region Selector includes an integrated screenshot editing workflow.

After selecting a region of the screen, screenshots can be edited directly inside the shell before being exported.

The editor includes tools for annotations and visual markup, including shapes, arrows, lines, drawing tools, text and blur effects, together with editing history for undo and redo operations.

The screenshot workflow can also display a compact preview overlay after capture for quick actions.

[[Explore Screenshot Editor|Screenshot-Editor]]

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/d631e160-4847-4d89-918a-31895c238fbf" />
</p>

---

### 🎬 Video Editor

ii-p3drovfx includes its own lightweight video editor integrated into the shell.

Videos can be opened through the file picker or simply dragged into the editor.

The editor provides tools for:

* Video preview and playback
* Timeline seeking
* Trim start and end points
* Interactive cropping
* Crop aspect-ratio presets
* Video compression
* File size feedback
* Saving as a new file
* Replacing the original video

This makes it possible to quickly clean up screen recordings without immediately opening a full desktop video editor.

[[Explore Video Editor|Video-Editor]]

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/818dd1df-5e38-48d6-a302-d901f7ee1c06" />
</p>

---

### 🎨 Extensive Customization

Customization is one of the main focuses of ii-p3drovfx.

The Settings interface exposes a large portion of the shell behavior instead of requiring users to manually edit QML files.

The shell includes configuration for areas such as:

* Material You colors and dynamic theming
* Transparency and visual effects
* Animation behavior
* Bar layouts and styles
* Dynamic Island variants
* Vertical and horizontal bars
* Sidebar layouts
* Quick Toggle pages
* Wallpaper behavior
* Desktop widgets
* Widget appearance and scale
* Search and launcher behavior
* Screen capture tools
* Notifications
* Workspaces
* Multi-monitor behavior
* System integrations

Many components react automatically to the active Material You color scheme.

[[Explore Customization|Customization]]

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/b08484f7-78f3-4845-9908-dadc47839f87" />
</p>

---

## 🧩 Desktop Widgets

Widgets can live directly on the wallpaper and are managed through a dedicated desktop widget architecture.

Widgets support features such as positioning, dragging, monitor-aware dimensions, scaling and persistent configuration.

The project includes several categories of widgets for system information, media, productivity and utilities, and also supports external widgets.

[[Explore Desktop Widgets|Desktop-Widgets]]

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/cb5e40e2-b97d-49ce-838c-0b841f0400ea" />
</p>

---

## 🖥️ More than a bar

ii-p3drovfx includes many interconnected modules that together form the desktop experience.

Among them are:

**Bar & Dynamic Island**
Multiple bar layouts, popup systems, workspace controls and expressive Material 3 variants.

**Launcher & Search**
Application search together with additional search modes and shell-integrated actions.

**Overview & Workspaces**
Visual workspace management designed around Hyprland.

**Wallpaper System**
Wallpaper selection, visual effects, desktop widgets and advanced background behavior.

**Notifications**
Integrated notifications with dedicated sidebar and popup interfaces.

**Screen Recording**
Screen capture and recording integrated with the shell and Video Editor workflow.

**Phone Integration**
Desktop integration features built around tools such as KDE Connect and related utilities.

**System Services**
Audio, networking, Bluetooth, brightness, power, media, Hyprland state and many other services are exposed through Quickshell singletons.

More dedicated pages will be added as the wiki grows.

---

## 📚 Wiki Navigation

### Start here

* [[Dashboard & Sidebar|Dashboard-and-Sidebar]]
* [[Screenshot Editor|Screenshot-Editor]]
* [[Video Editor|Video-Editor]]
* [[Customization]]
* [[Desktop Widgets|Desktop-Widgets]]

### Interface

* [[Bar & Dynamic Island|Bar-and-Dynamic-Island]]
* [[Launcher & Search|Launcher-and-Search]]
* [[Overview & Workspaces|Overview-and-Workspaces]]
* [[Wallpaper System|Wallpaper-System]]

### System

* [[System Integration|System-Integration]]
* [[Phone Integration|Phone-Integration]]
* [[Screen Capture & Recording|Screen-Capture-and-Recording]]
* [[Notifications]]

### Reference

* [[Configuration Reference|Configuration-Reference]]
* [[Keybinds]]
* [[Architecture]]
* [[Known Issues|Known-Issues]]

> Pages are being documented progressively. Some links above may not exist yet.

---

## ⚠️ Project status

ii-p3drovfx is an actively developed personal project.

It contains experimental features and large deviations from upstream ii-vynx and illogical-impulse. New functionality may change quickly, and some integrations require additional packages, system configuration or API credentials.

If you encounter a problem specific to ii-p3drovfx, opening an issue in this repository is preferred over reporting it to upstream projects.

---

## 🧬 Project lineage

ii-p3drovfx would not exist without the projects it builds upon:

* **[[end-4 / illogical-impulse](https://github.com/end-4/dots-hyprland)](https://github.com/end-4/dots-hyprland)** — original project and foundation
* **[[vaguesyntax / ii-vynx](https://github.com/vaguesyntax/ii-vynx)](https://github.com/vaguesyntax/ii-vynx)** — project from which ii-p3drovfx was heavily expanded
* **[[Quickshell](https://quickshell.org/)](https://quickshell.org/)** — Qt Quick shell framework
* **[[Hyprland](https://hypr.land/)](https://hypr.land/)** — Wayland compositor

Additional contributors and inspirations are credited in the repository README.

---

<p align="center">
  <strong>ii-p3drovfx</strong><br>
  Material You · Quickshell · Hyprland
</p>