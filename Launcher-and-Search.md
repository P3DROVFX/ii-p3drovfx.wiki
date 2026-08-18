# Launcher & Search

Tap **Super**, start typing. The launcher in ii-p3drovfx is a full command surface for the desktop: apps, files, windows, math, unit conversion, clipboard history, emoji, translations, downloads, system power actions — all from one search field, most of it without even needing a prefix.

In Connect mode the search interface lives inside the [[Dynamic Island|Bar-and-Dynamic-Island]]; otherwise it shares its surface with the [[Overview|Overview-and-Workspaces]], with the workspace view gracefully stepping aside as you type.

## Five things to try right now

1. **Tap Super**, type the first letters of an app, **Enter**. That's the core loop.
2. Type `sqrt(2)*100` — then try `120 usd to eur`. Live results, no prefix.
3. Type `reboot` — note how the first Enter asks *"Are you sure?"* instead of firing.
4. Press **Super + V** — the clipboard manager, with image previews and smart per-type actions.
5. Type `!` and paste a video URL — a full yt-dlp download manager appears.

The rest of this page is the map of everything else it can do.

---

## The essentials

* **Apps** — fuzzy-searched from your desktop entries, with optional *frecency* ranking (frequently + recently used apps first), sloppy-match and Levenshtein options for the typo-prone, and a pinned-apps grid.
* **Math, no prefix needed** — type `2*(3+4)`, `sqrt(2)`, `sin(45)` and the result appears live in the preview. Simple arithmetic is evaluated instantly in-shell; anything fancier goes through **qalc**, which also unlocks **unit and currency conversion**: `120 usd to eur`, `50c to f`, `3 miles in km`.
* **Web search** — anything else falls through to your configured engine (Google by default, base URL configurable, with a site-exclusion list).
* **Aliases** — define your own shortcuts that expand into commands or searches.

### System controls, with a safety net

Type `lock`, `suspend`, `reboot`, `poweroff` or `restart` (Quickshell) and the matching power action appears. Critical ones don't fire blindly: the first Enter turns the entry into *"Reboot PC (Are you sure?)"* and only a second Enter/click executes — typing anything else or moving away cancels. Fewer accidental shutdowns, zero extra dialogs.

---

## Prefixes: the power-user layer

Every specialized mode has a configurable prefix (defaults shown):

| Prefix | Mode |
|--------|------|
| `>` | Apps only |
| `/` | Shell **actions** (see below) |
| `=` | Calculator |
| `?` | Web search |
| `#` | Window search — find and focus any open window |
| `,` | **File search** — indexed search under your home directory |
| `~` | File browser — navigate the filesystem inline |
| `;` | Clipboard history |
| `:` | Emoji |
| `*` | Material Symbols — search the icon font, copy the glyph |
| `<` | Bluetooth manager |
| `@` | Translator |
| `!` | Media downloader |
| `$` | Run a shell command |

A "default actions" row can also surface the common modes without remembering any of this.

### `/` actions

Small shell verbs, typed: `/dark` and `/light` switch the color scheme, `/accentcolor` sets an accent, `/wallpaper` and `/konachanwallpaper` change the background, `/todo` adds a task, `/settings` opens Settings, `/wipeclipboard` clears clipboard history, `/superpaste 4i` pastes your last 4 clipboard images in one go, `/genius` fetches lyrics, `/songrec` starts music recognition… and you can extend the list with **your own user action scripts**.

### Rich panels

Several prefixes open full panels rather than a result list:

* **Clipboard** (`;`, or **Super+V** directly) — a two-pane clipboard manager with image previews, metadata, and smart *detectors* that recognize hex colors, URLs, emails, phone numbers, JSON, file paths, markdown and more, offering per-type actions. Panel width, column ratio, preview sizes — all configurable.
* **Emoji** (`:`, or **Super+.**) — searchable emoji picker.
* **Material Symbols** (`*`) — the entire Material icon set, searchable.
* **Bluetooth** (`<`) — device list and connection management inline.
* **Translator** (`@`) — live translation as you type.
* **Media downloader** (`!`) — paste a URL and download via **yt-dlp**, with format/resolution/codec selection, concurrent download limits, metadata embedding, thumbnails, chapters, optional aria2c, proxy and rate-limit support. A proper download manager hiding behind an exclamation mark.
* **File search** (`,`) — results under your configured directory (default `/home`), with an option to **blur file preview thumbnails** (for those streaming or presenting).

### Suggestions

An optional suggestions panel greets you before you type: frecent apps, aliases, and (optionally) recent commands, with a per-section limit. There's also an optional **now-playing bubble** showing the current track right in the search surface.

---

## Behavior and appearance

The search window's base width/height, vertical position (and a centered position style) are configurable, and results outside the app list can be slightly delayed (`nonAppResultDelay`) to keep app matching instant. In **Connect mode** the search drops out of the island; in default mode it's its own surface above the Overview.

**Circle to Search**: the [[Region Selector|Screenshot-Editor]]'s image-search action feeds the configured reverse-image-search engine (Google Lens by default) — with the circular gesture selection enabled by default.

Configuration lives in **Settings → Launcher** (behavior, prefixes, suggestions, clipboard panel, file search) with persistent options under `Config.options.search` and pinned apps under `Config.options.launcher`.

---

## Under the hood

* `services/LauncherSearch.qml` — the search brain: query routing, prefix dispatch, math evaluation (JS fast-path + `qalc`), system controls with the confirmation flow, actions, aliases, frecency.
* `modules/ii/overview/SearchWidget.qml` + `SearchBar.qml` + `SearchItem.qml` — the search surface and result rendering.
* `modules/ii/overview/` panels — `ClipboardPanel`, `EmojiPanel`, `MaterialSymbolsPanel`, `BluetoothPanel`, `TranslatorPanel`, `MediaDownloaderPanel`, `SuggestionsPanel`, `AppGridWidget`.
* `services/Cliphist.qml`, `services/Emojis.qml`, `services/Translation.qml`, `services/MediaDownloaderService.qml`, `services/AppSearch.qml` — the backing services.

(If you're looking for the *Settings* search — the one that finds and highlights configuration cards — that's a separate system, `services/SearchRegistry.qml`.)

---

## Related pages

* [[Overview & Workspaces|Overview-and-Workspaces]]
* [[Bar & Dynamic Island|Bar-and-Dynamic-Island]]
* [[Screenshot Editor|Screenshot-Editor]]
* [[Keybinds]]
* [[AI Integration|AI-Integration]]

[← Back to Home](Home)
