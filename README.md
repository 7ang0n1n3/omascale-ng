# omascale-ng for Omarchy

A native Omarchy status bar widget and interactive network control panel for Tailscale. Replaces basic on/off toggles with full routing management, exit node selection, peer discovery, latency pinging, and telemetry.

<p align="center">
  <strong>Tailscale</strong><br>
  <img src="preview.png" alt="Tailscale tab with exit node routing and peer devices" width="480"/>
</p>

<p align="center">
  <strong>Wi-Fi</strong><br>
  <img src="preview-wifi.png" alt="Wi-Fi tab with autoconnect and trusted network rules" width="480"/>
</p>

---

## Features

- 📶 **Wi-Fi Automation:** Connect Tailscale on saved Wi-Fi networks and disconnect on trusted networks, with an opt-in switch and editable lists in the panel. Manual disconnect pauses autoconnect until Wi-Fi changes.
- 🌐 **Exit Node Management:** View active exit node routing, switch instantly between any exit nodes advertised on your tailnet, or revert to a Direct connection with a single click.
- 🏠 **Local LAN Access Toggle:** Easily toggle `--exit-node-allow-lan-access` right from the control panel while routing through an exit node.
- 📋 **1-Click IPv4 Copying:** Copy your Tailscale IPv4 or a peer's IPv4. While disconnected, the panel displays and copies your local outgoing IPv4 when available; the bar shows **Off**.
- ⚡ **Live Latency & Route Probing:** Ping any peer on demand (`tailscale ping --c 1 <ip>`) to view actual roundtrip latency (ms) and determine whether traffic is flowing over a direct connection or relayed via a DERP node.
- 🔍 **Device Names, Search & Filters:** Displays the tailnet machine name, with the OS hostname in parentheses when it differs. Search by machine name, OS hostname, full DNS name, or IPv4, and filter by All, Online, Exit Nodes, or Offline.
- 🛡️ **Unprivileged Plugin:** Uses your existing Tailscale installation and permissions. Status queries are read-only; enabled Wi-Fi automation can connect or disconnect Tailscale during polling.

---

## Dependencies & Requirements

- **Omarchy with the Quattro shell and plugin support** (built on Quickshell)
- **Tailscale CLI** (`/usr/bin/tailscale`) and a running **`tailscaled`** service, already authenticated and manageable by the current user
- **Python 3.10+** (standard library only; no pip dependencies)
- **`wl-copy`** (`/usr/bin/wl-copy`, default in Omarchy)
- **NetworkManager / `nmcli`** (optional; required for Wi-Fi automation)
- **`ip`** from iproute2 (optional; used to show the local IPv4 while disconnected)
- **`notify-send`** (optional; desktop notifications after connection, exit node, and clipboard actions)

The plugin does not install Tailscale, configure operator permissions, or provide an
interactive login flow. Confirm that `tailscale status` works before installation.

---

## Installation

Install and enable the plugin:

```bash
omarchy plugin add https://github.com/7ang0n1n3/omascale-ng.git --enable
```

Alternatively, install manually from this checkout:

```bash
mkdir -p ~/.config/omarchy/plugins/omascale-ng/bin
cp manifest.json Panel.qml OmaScaleNgIcon.qml icon.png preview.png preview-wifi.png README.md LICENSE \
  ~/.config/omarchy/plugins/omascale-ng/
install -m 755 bin/omascale-ng ~/.config/omarchy/plugins/omascale-ng/bin/
omarchy shell shell rescanPlugins
omarchy plugin enable omascale-ng
```

The plugin ID and IPC target are `omascale-ng`. Settings and runtime state use
`~/.local/state/omarchy/omascale-ng/`.

Click the bar widget to open the panel. The **Tailscale** tab contains connection,
exit node, search, and peer controls. The **Wi-Fi** tab contains network automation
and saved rules. Tabs stay visible while their content scrolls.
You can also control the panel through shell IPC:

```bash
omarchy shell omascale-ng toggle
omarchy shell omascale-ng open
omarchy shell omascale-ng close
omarchy shell omascale-ng refresh
```

`refresh` runs a status sync, including Wi-Fi automation when enabled. To update a
manual installation, repeat the copy/install commands above and restart the shell
with `omarchy-restart-shell` to reload the QML.

Based on [OmaScale by Carl Kaufman](https://github.com/CJKaufman/omarchy-omascale).
This fork uses a separate plugin ID and state directory and can be installed
alongside the original plugin.

---

## Removal

To disable and remove the plugin:

```bash
omarchy plugin disable omascale-ng
omarchy plugin remove omascale-ng --yes
omarchy-restart-shell
```

Removal leaves `~/.local/state/omarchy/omascale-ng/` intact, including saved Wi-Fi
rules. It does not disconnect Tailscale or reset its routing preferences.

---

## Security Model & Hardening

The helper includes these safeguards:

1. **Trusted Absolute Binaries:**
   - System utilities are searched at fixed absolute paths in `/usr/bin`, `/bin`, and `/usr/local/bin`.
   - Candidates must be executable regular files (or accepted symlinks), owned by root or the current user, and not world-writable. The candidate's parent directory must not be world-writable.
   - Utility lookup does not use `$PATH`; the helper's `#!/usr/bin/env python3` launcher does use it to locate Python.

2. **Bounded Subprocess Execution:**
   - Tailscale, Wi-Fi, and route queries use `run_cmd_result()` or its `run_cmd_bounded()` wrapper, with non-blocking reads and per-command deadlines of 2–10 seconds.
   - These wrappers cap combined stdout/stderr at 256 KiB and kill and reap the child on timeout or output overflow.
   - Clipboard execution has a separate 2-second communication timeout; notification calls have no explicit timeout.
   - Subprocesses receive argument lists without a shell.

3. **Owned No-Follow State Storage:**
   - Directory setup checks current-user ownership for each component below `~`, creates missing directories with mode `0o700`, and enforces that mode on the final plugin directory. Existing ancestor permissions are left unchanged.
   - Setup removes symlinks encountered at those directory paths before creating directories. State-file reads reject symlinks and files owned by another user.
   - State writes use atomic temporary file descriptors with `O_WRONLY | O_CREAT | O_EXCL | O_NOFOLLOW | O_CLOEXEC` at mode `0o600`.
   - Explicit `os.fsync()` prior to atomic `os.replace()`.

4. **Input Sanitization:**
   - Exit node and IP arguments pass character/format checks before reaching Tailscale; IP checks are not full address validation. LAN access inputs are converted to a boolean.
   - Wi-Fi names must be 1–32 UTF-8 bytes without control characters, with at most 100 entries per list.

---

## Settings

Configurable via Omarchy shell settings or `~/.config/omarchy/shell.json`:

| Setting Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `refreshIntervalSec` | `integer` | `10` | Frequency in seconds for background status polling (5 to 300). |
| `showIpOnBar` | `boolean` | `false` | Displays this device's Tailscale IPv4 on the bar while connected. When disconnected, the bar shows `Off`. |

### Wi-Fi automation

Open the omascale-ng panel, select the **Wi-Fi** tab, and find **Wi-Fi Automation**. Choose **Autoconnect network**
or **Trusted network (disconnect)**, then choose **Add current Wi-Fi** or enter a
network name and click **Add**. Turn on the switch to enable automation.
Use **Remove** to delete a saved network. Names match exactly, including case and spaces.

On a trusted network, Tailscale disconnects automatically. Trusted rules take priority
if a network is in both lists, or if multiple Wi-Fi adapters include a trusted network.
Turning Tailscale on manually while on a trusted network will be undone by the next poll;
disable Wi-Fi automation to keep it connected there. Automatic disconnect preserves
your login, exit node, and routing preferences for the next connection.

While the widget is loaded, its background poller checks the active Wi-Fi network
every `refreshIntervalSec` seconds. On a saved network it resumes a stopped,
already authenticated Tailscale connection, preserving existing routing preferences.
It never starts an interactive login. Failed attempts wait at least 60 seconds
before retrying. Autoconnect runs plain `tailscale up` to preserve saved preferences,
with a 10-second deadline enforced by the helper. Command failures show Tailscale's
error output in the panel. Connect and authenticate Tailscale normally before using this feature;
the current user must already have permission to manage Tailscale.

Joining an unlisted network, switching to Ethernet, or disabling automation leaves
Tailscale's connection unchanged. A manual disconnect through omascale-ng pauses
autoconnect until a different Wi-Fi connection is observed. Wi-Fi changes that
occur entirely between polls cannot be detected. An SSID is a network name,
not proof of a network's identity.

Autoconnect defaults to off. Its switch and saved networks persist separately in
`~/.local/state/omarchy/omascale-ng/wifi.json` with private file permissions.
The helper also supports these commands (run from the plugin directory):

```bash
bin/omascale-ng wifi add "Office Wi-Fi"
bin/omascale-ng wifi enabled true
bin/omascale-ng wifi remove "Office Wi-Fi"
bin/omascale-ng wifi trust "Home Wi-Fi"
bin/omascale-ng wifi untrust "Home Wi-Fi"
bin/omascale-ng wifi enabled false
```

---

## License

MIT License. Copyright (c) 2026 7ANG0N1N3.<br>
MIT License. Copyright (c) 2026 Carl Kaufman.
