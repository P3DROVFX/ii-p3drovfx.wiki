# Port Watcher and Docker

Two developer-oriented bar widgets: **Port Watcher** shows which TCP/UDP ports your own applications are serving on (a dev server on 5173, a database, a game lobby) and lets you open, copy or stop them; the **Docker** section of the **Resources** popup lists your containers with start / stop / logs / shell buttons. Neither needs an account; Port Watcher uses `ss` (always present), Docker needs the `docker` CLI (optional `docker` feature of the installer).

## Port Watcher

### What it shows

A bar widget (two designs, *Default* and *Expressive*; Settings → Bar → *Port watcher*) with the number of served ports, and a popup listing each one: **port, protocol, owning process, connection count, and whether it is exposed** — reachable from the network (bound to all interfaces) instead of only from `localhost`. It collapses `ss` output into one row per (protocol, port, process), names well-known services (SSH on 22, …) and counts the live connections each is serving, capped at 200 ports. Many ephemeral sockets a desktop opens are filtered out so the list means *"things I'm serving"*.

### Actions on a row

| Action | What it does |
|--------|--------------|
| **Open** | Opens `http://localhost:<port>` (HTTPS for 443) in your browser — TCP ports only |
| **Copy address** | Copies `localhost:<port>`, or `0.0.0.0:<port>` for an exposed one |
| **Stop** | Sends the owning process `SIGTERM`; **Force stop** sends `SIGKILL` |

Stopping is deliberately strict: the helper (`scripts/portwatcher.py`) only acts on processes **owned by your own user**, re-verifies the process identity (PID *and* start time, via a pidfd where the kernel supports it) before signalling so a recycled PID can't be hit, and refuses protected processes (`systemd`, `qs`/`quickshell`, `Hyprland`). Anything else shows "This process cannot be managed from your session."

### Filters (Settings → Bar → Port watcher)

All filters are applied in the shell on the cached scan, so toggling one is instant and never re-runs `ss`.

| Option (`bar.portWatcher.*`) | Default | Meaning |
|------------------------------|---------|---------|
| `enabled`, `autoRefresh`, `refreshInterval` | on, on, 5000 ms (min 2 s) | Scanning |
| `showTcp`, `showUdp`, `showLoopback` | on | Protocols; ports bound only to localhost |
| `showSystem` | off | Ports without an owning user process (system daemons, other users) |
| `exposedOnly` | off | Only ports reachable from the network |
| `minPort` / `maxPort` | 1 / 32767 | The port range; above 32767 is the kernel's ephemeral range |
| `watchPorts` | empty | Only these ports — comma-separated ports or ranges, e.g. `3000, 5173, 8000-8999` |
| `ignorePorts`, `ignoreProcesses` | empty | Never show these, e.g. `53, 5353, 631` / `firefox, syncthing` |
| `sortMode` | `port` | `port`, `process` or `activity` |
| `notifyNewExposed` | off | A notification when a port becomes reachable from the network (the first scan is a baseline and doesn't notify) |
| `hideWhenEmpty` | off | Hide the bar widget while nothing is served |
| `colorMode` | `primary` | Widget colour |

A *Right now* card at the bottom of the settings page shows how many are shown vs. exposed, with a **Rescan now** button.

## Docker

* **Where:** the **Resources** bar widget (CPU / RAM / swap — [[Bar & Dynamic Island|Bar-and-Dynamic-Island]]) gets a Docker badge with the number of running containers (`bar.resources.showDocker`, shown while the daemon is running), and its popup has a **Docker section**.
* **What it lists:** for every container the image, state (*running, paused, stopped*), published ports, uptime and memory (`docker stats`), plus the total RAM used by all running containers.
* **Buttons per container:** **start / stop**, **logs** (opens your terminal running `docker logs -f`, kitty → alacritty → foot → wezterm → gnome-terminal, whichever is found first), **shell** (an interactive `docker exec -it … sh` the same way) and **open in browser** (`http://localhost:<port>` for a published port).
* **Daemon control:** a switch in the popup starts or stops `docker.service` and `docker.socket` through `pkexec` (a polkit prompt), then re-checks after two seconds.
* **Cost:** the service does nothing until a widget asks for it. While enabled it listens to `docker events` (container events) for real-time updates and polls every 60 s as a fallback; the memory statistics are only collected while the popup is open. **Settings → Bar → System monitor → Docker backend → Enable Docker monitoring** (`resources.enableDocker`, on) turns the whole thing off.

Install Docker with `ii-p3drovfx deps add docker` ([[Installer and CLI|Installer-and-CLI]]); you still need to be in the `docker` group, or the commands fail.

## Under the hood

| Piece | Role |
|-------|------|
| `services/PortWatcher.qml`, `scripts/portwatcher.py` | Scan, filters, open / copy, ownership-checked stop |
| `modules/ii/bar/widgets/portWatcher/`, `modules/ii/bar/popups/portWatcher/` | Widget designs and popup (`PortRow`) |
| `modules/settings/configs/widgets/PortWatcherConfig.qml` | Settings sub-page |
| `services/DockerService.qml` | Daemon probe, event stream, container list, actions |
| `modules/ii/bar/widgets/resources/DockerSection.qml` | The popup section |

---

## Related pages

* [[Bar & Dynamic Island|Bar-and-Dynamic-Island]]
* [[Network]]
* [[System Integration|System-Integration]]
* [[Installer and CLI|Installer-and-CLI]]

[← Back to Home](Home)
