# omascale-ng for Omarchy

omascale-ng provides a native Omarchy status bar widget and an interactive panel for Tailscale. You can manage connections, choose routes, find devices, and view network measurements.

A tailnet is your Tailscale network. A peer is another device on that network. An exit node routes internet traffic for other devices.

<p align="center">
  Tailscale<br>
  <img src="preview.png" alt="Tailscale tab with exit node routing and peer devices" width="480"/>
</p>

<p align="center">
  Wi-Fi<br>
  <img src="preview-wifi.png" alt="Wi-Fi tab with autoconnect and trusted network rules" width="480"/>
</p>


## Features

The panel provides these controls:

- Wi-Fi automation connects Tailscale on saved networks and disconnects it on trusted networks. You can enable automation and edit both lists in the panel. A manual disconnect pauses automatic connections until Wi-Fi changes.
- Exit node controls show the active route. You can select any exit node advertised on your tailnet or select Direct with one click.
- Local network controls let you toggle `--exit-node-allow-lan-access` while you route traffic through an exit node.
- Address controls copy your Tailscale IPv4 address or the address of a peer with one click. When Tailscale is disconnected, the panel shows and copies your local outgoing IPv4 address if available. The bar shows Off.
- A ping measures the time for a response. You can ping any peer with `tailscale ping --c 1 <ip>`. The panel shows the round-trip time in milliseconds and whether traffic travels directly or through a DERP relay. A DERP relay forwards traffic between devices.
- Device controls show the tailnet machine name. If the operating system hostname differs, the panel shows it in parentheses. A hostname identifies a device by name. You can search by machine name, operating system hostname, full DNS name, or IPv4 address. The filters are All, Online, Exit Nodes, and Offline.
- The plugin uses your existing Tailscale installation and permissions without elevated privileges. Requests for status only read data. When Wi-Fi automation is enabled, the plugin can connect or disconnect Tailscale during periodic status updates.

## Requirements

The plugin uses these programs:

- Omarchy with the Quattro shell and plugin support, built on Quickshell.
- The Tailscale command-line program at `/usr/bin/tailscale` and a running `tailscaled` service. Tailscale must already be authenticated, and the current user must have permission to manage it.
- Python 3.10 or later. The helper uses only the standard library and needs no pip dependencies. The helper is the program that runs system commands.
- The `wl-copy` program at `/usr/bin/wl-copy`, which Omarchy includes by default.
- NetworkManager and `nmcli`, which are optional unless you use Wi-Fi automation.
- The `ip` program from iproute2, which is optional. The plugin uses it to show the local IPv4 address when Tailscale is disconnected.
- The `notify-send` program, which is optional. It provides desktop notifications after connection, exit node, and clipboard actions.

The plugin does not install Tailscale, grant operator permissions, or provide an interactive login. Operator permissions let a user manage Tailscale. Before installation, make sure that `tailscale status` works on your computer.

## Installation

On your Omarchy computer, install and enable the plugin:

```bash
omarchy plugin add https://github.com/7ang0n1n3/omascale-ng.git --enable
```

For a manual installation, run these commands from the directory that contains this repository:

```bash
mkdir -p ~/.config/omarchy/plugins/omascale-ng/bin
cp manifest.json Panel.qml OmaScaleNgIcon.qml icon.png preview.png preview-wifi.png README.md LICENSE \
  ~/.config/omarchy/plugins/omascale-ng/
install -m 755 bin/omascale-ng ~/.config/omarchy/plugins/omascale-ng/bin/
omarchy shell shell rescanPlugins
omarchy plugin enable omascale-ng
```

The plugin ID is `omascale-ng`. IPC lets programs send commands to each other. The IPC target is also `omascale-ng`. The plugin stores its configuration and current state in `~/.local/state/omarchy/omascale-ng/`.

Click the bar widget to open the panel. The Tailscale tab contains connection, exit node, search, and peer controls. The Wi-Fi tab contains network automation and saved rules. Tabs stay visible while their content scrolls.

You can also control the panel through shell IPC on your Omarchy computer:

```bash
omarchy shell omascale-ng toggle
omarchy shell omascale-ng open
omarchy shell omascale-ng close
omarchy shell omascale-ng refresh
```

The `refresh` command updates the status and runs Wi-Fi automation if enabled. To update a manual installation, repeat the copy and install commands above. Then run `omarchy-restart-shell` to reload the QML files that define the interface.

This project is based on [OmaScale by Carl Kaufman](https://github.com/CJKaufman/omarchy-omascale). It uses a separate plugin ID and state directory. You can install it alongside the original plugin.

## Removal

On your Omarchy computer, disable and remove the plugin:

```bash
omarchy plugin disable omascale-ng
omarchy plugin remove omascale-ng --yes
omarchy-restart-shell
```

Removal leaves `~/.local/state/omarchy/omascale-ng/` intact. This directory includes your saved Wi-Fi rules. Removal does not disconnect Tailscale or reset its routing preferences.

## Security

The helper limits which programs it runs, how long commands run, and how it stores data. It also restricts accepted input. The following sections describe these safeguards and their limits.

### System programs

The helper searches for system utilities at fixed absolute paths in `/usr/bin`, `/bin`, and `/usr/local/bin`. An absolute path gives the full file location. A symbolic link points to another file or directory.

Each candidate must be an executable regular file or an accepted symbolic link. The file must belong to root or the current user. Neither the file nor its parent directory can allow every user to write to it.

The helper does not use `$PATH` to find utilities. Its `#!/usr/bin/env python3` launcher does use `$PATH` to find Python. `$PATH` lists directories where programs look for commands.

### Command limits

Tailscale, Wi-Fi, and route queries use `run_cmd_result()` or `run_cmd_bounded()`. These functions read output without waiting for more data and set command deadlines of 2–10 seconds. They limit combined standard output and error output to 256 KiB. If a command exceeds either limit, the helper terminates the process and collects its exit status.

Clipboard commands have a separate communication timeout of 2 seconds. Notification calls have no explicit timeout. The helper passes arguments as lists and does not run these commands through a shell.

### Stored data

During directory setup, the helper makes sure that the current user owns each directory below `~`. It creates missing directories with mode `0o700` and applies that mode to the final plugin directory. Mode `0o700` gives only the owner access to a directory. The helper leaves permissions on existing parent directories unchanged.

If setup finds symbolic links at those directory paths, it removes them before it creates directories. When the helper reads state files, it rejects symbolic links and files owned by another user. State files hold saved configuration and current state.

The helper writes state through temporary files with mode `0o600`. Mode `0o600` permits only the owner to read and write. The helper opens these files with `O_WRONLY | O_CREAT | O_EXCL | O_NOFOLLOW | O_CLOEXEC`. It calls `os.fsync()` before `os.replace()` to save the data before it replaces the destination file. The replacement is atomic, so readers do not see a partial replacement.

### Input limits

The helper examines characters and formats in exit node and IP arguments before it passes them to Tailscale. This process does not fully establish whether an IP address is valid. The helper converts local network access inputs to a boolean, a true or false value.

Wi-Fi names must contain 1–32 UTF-8 bytes without control characters. A control character represents an action instead of visible text. Each list can contain at most 100 entries.

## Configuration

You can change the plugin configuration through the Omarchy shell or `~/.config/omarchy/shell.json`. The refresh interval controls how often the plugin requests status. The address control determines whether the bar shows your Tailscale IPv4 address.

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `refreshIntervalSec` | `integer` | `10` | Seconds between background status updates. The range is 5 to 300. |
| `showIpOnBar` | `boolean` | `false` | Shows the Tailscale IPv4 address of this device on the bar while connected. When disconnected, the bar shows `Off`. |

### Wi-Fi automation

Before you use Wi-Fi automation, connect and authenticate Tailscale through its normal process. The current user must already have permission to manage Tailscale. Automation is off by default.

To add a rule and enable automation:

1. Open the omascale-ng panel.
2. Select the Wi-Fi tab.
3. Find Wi-Fi Automation.
4. Choose Autoconnect network or Trusted network (disconnect).
5. To save the active network, choose Add current Wi-Fi.
6. To save another network, enter its name in the panel.
7. If you entered a name, click Add.
8. Turn on the automation switch.

To delete a saved network, use Remove in the Wi-Fi tab. Names must match exactly, including case and spaces. An SSID is a Wi-Fi network name. The name does not prove the identity of a network.

On a trusted network, Tailscale disconnects automatically. Trusted rules take priority if a network appears in both lists or any active Wi-Fi adapter uses a trusted network. If you turn Tailscale on manually there, the next status update disconnects it again. To keep Tailscale connected on a trusted network, disable Wi-Fi automation. Automatic disconnect preserves your login, exit node, and routing preferences for the next connection.

While the widget is loaded, it reads the active Wi-Fi network every `refreshIntervalSec` seconds. On a saved network, it resumes a stopped Tailscale connection that is already authenticated. It preserves existing routing preferences and never starts an interactive login.

After a failed attempt, automation waits at least 60 seconds before it tries again. It runs plain `tailscale up` to preserve saved preferences. The helper enforces a deadline of 10 seconds. If a command fails, the panel shows the error output from Tailscale.

If you join an unlisted network, switch to Ethernet, or disable automation, the Tailscale connection stays unchanged. A manual disconnect through omascale-ng pauses automatic connections until the plugin detects a different Wi-Fi connection. The plugin cannot detect Wi-Fi changes that occur entirely between status updates.

The plugin saves the automation switch and network lists separately in `~/.local/state/omarchy/omascale-ng/wifi.json` with private file permissions. The helper also supports the following commands. Run them from the plugin directory:

```bash
bin/omascale-ng wifi add "Office Wi-Fi"
bin/omascale-ng wifi enabled true
bin/omascale-ng wifi remove "Office Wi-Fi"
bin/omascale-ng wifi trust "Home Wi-Fi"
bin/omascale-ng wifi untrust "Home Wi-Fi"
bin/omascale-ng wifi enabled false
```

---

MIT License. Copyright (c) 2026 7ANG0N1N3.<br>
MIT License. Copyright (c) 2026 Carl Kaufman.
