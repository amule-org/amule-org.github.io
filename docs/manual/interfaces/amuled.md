---
id: amuled
title: amuled — Headless Daemon
---

`amuled` is the headless version of aMule. It runs without any graphical interface and is designed for servers, NAS devices, or any machine where a GUI is unavailable or undesirable.

## Overview

`amuled` is a fully featured aMule client with the GUI stripped out. Without the graphical layer it has significantly reduced memory and CPU requirements and can run without an X server entirely. It is controlled exclusively through remote interfaces:

- [`amulegui`](./gui/amulegui.md) — graphical remote GUI (same interface as `amule`)
- [`amuleapi`](./amuleapi/index.md) — REST API + browser Web UI daemon (the modern replacement for `amuleweb`)
- [`amulecmd`](./amulecmd.md) — command-line interface
- [`amuleweb`](./amuleweb.md) — browser-based HTTP interface

All remote interfaces communicate with `amuled` through the **[External Connections (EC)](../../developer/ec-protocol.md)** protocol on TCP port 4712 (configurable).

## Command-Line Options

`amuled` accepts the following options:

| Short | Long | Description |
|---|---|---|
| `-v` | `--version` | Display the current version number and exit. |
| `-h` | `--help` | Display the list of options and exit. |
| `-c <dir>` | `--config-dir=<dir>` | Read the configuration from `<dir>` instead of the default `~/.aMule/`. |
| | `--log-file=<file>` | Write the log to `<file>` for this run only (overrides `LogFilePath`; see [Log File](#log-file)) |
| `-o` | `--log-stdout` | Print log messages to stdout (ignored when the daemon forks to background). |
| `-r` | `--reset-config` | Reset the configuration to default values (the old config is backed up with a `.backup` suffix). |
| `-e` | `--ec-config` | Configure [External Connections (EC)](../../developer/ec-protocol.md) interactively. |
| `-f` | `--full-daemon` | Fork to background (daemonize). Without this flag `amuled` stays in the foreground. |
| `-p <file>` | `--pid-file=<file>` | After forking, write the daemon's PID to `<file>` so a service manager can track it. |
| `-w <path>` | `--use-amuleweb=<path>` | Specify the location of the `amuleweb` binary. |
| `-i` | `--enable-stdin` | Do not close stdin (closed by default). Not available on Windows. |
| `-d` | `--disable-fatal` | Don't catch fatal exceptions or block exit on assertions (useful under systemd / watchdog scripts). Not available on Windows. |
| `-t <n>` | `--category=<n>` | Set the category for passed eD2k links. |
| | `--configure-autostart=on\|off` | Enable or disable starting `amuled` on user login, then exit. The OS-specific store is selected automatically: Windows registry Run key, macOS LaunchAgent, Linux/BSD XDG `.desktop` autostart entry. On a headless server, use a [system service](#running-as-a-system-service) instead. See [Starting aMule Automatically](../configuration/autostart.md). |
| | `--configure-protocols=<value>` | Enable or disable aMule as the current user's default handler for `ed2k://` and `magnet:` links, then exit. `<value>` is `on` or `off` for both schemes, or `ed2k:on`, `ed2k:off`, `magnet:on` or `magnet:off` for one of them. The OS-specific store is selected automatically: Windows registry, macOS LaunchServices, Linux/BSD XDG `mimeapps.list`. |
| | `--configure-file-assoc=on\|off` | Enable or disable aMule as the current user's handler for `.emulecollection` files, then exit. Uses the same OS-specific stores as `--configure-protocols`. |

The `--configure-*` options exit with status `0` on success and `1` on failure (including an unknown value), so scripts and installers can check the result.

One or more links may be passed as positional arguments: an [eD2k file link](../../p2p-networks/ed2k/links.md) is added to the download queue, an eD2k server or serverlist link to the server list, and a magnet link (it must contain the eD2k hash and file length) to the download queue. The argument can also be the path to an `.emulecollection` file, or a `file://` URL naming one, in which case every link it contains is added to the download queue. If an `amuled` is already running with the same configuration, the links are handed to it and the new process exits quietly.

:::note
Do not set an excessively high `MaxConnections` value in [`amule.conf`](../configuration/config-files/amule-conf.md). The default is around **500** and `amuled` adapts the recommended maximum to your operating system's capabilities. Setting it far too high wastes resources and can degrade performance.
:::

## Installation

See [Installation](../installation/index.md) for pre-built packages, or [Compilation](../../developer/compilation/index.md) to build `amuled` from source.

## Configuration

### First Run

Start `amuled` once with the `--ec-config` flag to configure External Connections interactively:

```bash
amuled --ec-config
```

Alternatively, run `amuled` once normally — it will create [`~/.aMule/amule.conf`](../configuration/config-files/amule-conf.md) with defaults — then quit and edit the file manually.

`amuled` cannot run without External Connections: if `AcceptExternalConnections` is off or no `ECPassword` is set, it logs an error explaining how to fix it and exits.

### Key [`amule.conf`](../configuration/config-files/amule-conf.md) Settings

The relevant section is [`[ExternalConnect]`](../configuration/config-files/amule-conf.md#externalconnect-section):

```ini
[ExternalConnect]
AcceptExternalConnections=1
ECPassword=56f491c56340a6fa5c158863c6bfb39f
ECPort=4712
```

**Generating the ECPassword hash:**

```bash
echo -n yourpassword | md5sum | cut -d ' ' -f 1
```

Copy the output (without trailing whitespace) into `ECPassword`.

By default, a new configuration listens for EC connections on the local machine only (`ECAddress=127.0.0.1`); an `amule.conf` created by an older version keeps the value it already had (usually empty = all interfaces). To accept EC connections from other machines, clear the address (empty = listen on all interfaces) or set it to the IP address of one local interface:

```ini
ECAddress=
```

## Starting amuled

By default `amuled` runs in the **foreground**. Add `-o` to print log messages to stdout:

```bash
amuled -o
```

Use `-f` to **fork to the background** (daemonize). When it forks, `amuled` detaches from the controlling terminal and closes stdin/stdout/stderr, so logging to stdout is disabled automatically. If startup fails, `amuled -f` prints the reason and exits with status `1`. Combine it with `-p` to write a PID file that a service manager can track:

```bash
amuled -f -p /run/amuled/amuled.pid
```

:::note
aMule creates a single-instance lock at `~/.aMule/muleLock` to prevent a second instance from starting with the same configuration. This is **not** a manageable PID file — use `-p` if you need one.
:::

## Log File

`amuled` writes its log to `logfile` in the configuration directory; the previous run's log is kept as `logfile.bak`. To keep the log elsewhere (for example on a RAM-backed filesystem), set `LogFilePath` under `[eMule]` in [`amule.conf`](../configuration/config-files/amule-conf.md), or pass `--log-file=<file>` for a single run. A relative path is resolved against the configuration directory, and the parent directory must already exist; changes to `LogFilePath` take effect after a restart.

## Settings Reserved to the Daemon Host

Remote interfaces administer aMule, not the machine it runs on, so some settings can only be changed on the host that runs `amuled`, by editing its configuration files:

- **Folders remote clients may use.** A remote interface ([`amulegui`](./gui/amulegui.md), [`amuleapi`](./amuleapi/index.md), EC scripts) can set the incoming, temporary, shared and category download folders only at or below a folder listed in `allowed-remote-dirs.dat` in the configuration directory (one absolute path per line). The file is **empty or absent by default**, so every remote folder change is refused; folders already configured keep working. In the monolithic [`amule`](./gui/amule.md), edit the list under [Preferences → Remote Controls](./gui/preferences.md#remote-controls) (**Folders remote clients may use**); on a daemon-only install (such as a container), edit the file and restart `amuled`.
- **Daemon-local paths and policies.** The `ffprobe` path (`FFProbePath`), the online-signature folder (`OSDirectory`) and **Follow symbolic links in shared folders** (`FollowSymlinksInShares`) cannot be changed over EC or `amuleapi`; remote interfaces show them read-only. Likewise, a remote client can set the [`amuleweb`](./amuleweb.md) template only to a template name, not to a path.

## Chat Spam Protection

`amuled` applies the chat spam filter and the chat CAPTCHA to incoming messages, like the monolithic `amule`. Both are on by default (`AdvancedSpamFilter=1` and `MessageUseCaptchas=1` under `[eMule]` in [`amule.conf`](../configuration/config-files/amule-conf.md)). Switch them with **Enable advanced spam filter** and **Require a CAPTCHA for first messages from non-friends** under [Preferences → Filters](./gui/preferences.md#filters) from `amulegui` or the [Web UI](./amuleapi/web-ui.md). CAPTCHAs that other peers send can be answered from `amulegui`, `amuleapi` and the Web UI.

## Verify Local Data

**Verify Local Data** re-hashes a shared file's on-disk data against the MD4 (and, when a hashset is available, [AICH](../../p2p-networks/ed2k/aich.md)) hashes aMule has stored for it, to detect data that no longer matches. `amuled` has no interface of its own, so the operation is requested by a remote interface and run by the daemon:

- [`amulegui`](./gui/amulegui.md) — right-click the file in [Shared Files → Verify Local Data](./gui/shared-files.md#other-menu-options). While the file is being re-hashed, its **Source Availability** bar shows the progress.
- [`amuleapi`](./amuleapi/index.md) — `POST /api/v1/shared/{hash}/verify`, also available from the Web UI.

The result is written to the daemon log (read it with `amulecmd -c "show log"`), as `Verify Local Data (MD4 & AICH): Result OK for <path>` or `Verify Local Data (MD4 & AICH): ERRORS FOUND! <path> Failed blocks: …` (`(MD4)` instead of `(MD4 & AICH)` when no AICH hashset was checked). A file that cannot be checked (for example, one that is still downloading) is skipped with a log line explaining why. `amulecmd` has no command for this operation.

## Running as a System Service

On modern Linux distributions the init system is **systemd**, so that is the recommended way to run `amuled` unattended; Gentoo uses **OpenRC** instead.

:::tip
Many distributions package `amuled` with a ready-made service (for example Debian/Ubuntu's `amule-daemon` package). If you installed aMule through your package manager, use that service instead of writing your own. The `amule-daemon` package from the [aMule APT repository](../installation/index.md#apt-repository-debian-and-ubuntu) has none: use the systemd unit below.
:::

### systemd (modern Linux)

Create `/etc/systemd/system/amuled.service`:

```ini
[Unit]
Description=aMule Daemon
After=network.target

[Service]
Type=simple
User=amule
ExecStart=/usr/bin/amuled -o -d
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

:::note
Do **not** pass `-f` here. With `Type=simple`, systemd expects `amuled` to stay in the foreground; forking to background would make systemd lose track of the process. Run it in the foreground with `-o` so log messages go to the journal, and `-d` so it behaves well under the service manager. (If you prefer the classic forking style, use `Type=forking`, `ExecStart=/usr/bin/amuled -f -p /run/amuled/amuled.pid` and `PIDFile=/run/amuled/amuled.pid` instead.)
:::

Enable and start:

```bash
systemctl enable amuled
systemctl start amuled
```

Replace `User=amule` with the name of a user that has already run `amule` or `amuled` once to generate a configuration.

### Gentoo (OpenRC)

Save the following as `/etc/init.d/amuled` and make it executable (`chmod 755 /etc/init.d/amuled`):

```bash
#!/sbin/openrc-run

name="amuled"
description="aMule Daemon"
command="/usr/bin/amuled"
command_args="-o -d"
command_user="amule"        # A user that has run amule once to configure it.
command_background="yes"
pidfile="/run/amuled.pid"

depend() {
    need net
}
```

OpenRC runs `amuled` in the foreground (`-o -d`) and handles backgrounding and the PID file itself (`command_background`). Enable and start it with:

```bash
rc-update add amuled default
rc-service amuled start
```

## Connecting Remotely

Once `amuled` is running with EC enabled, connect to it using any of the remote interfaces:

| Interface | Command / URL |
|---|---|
| GUI | `amulegui` |
| REST / Web UI | `http://hostname:4713` (after starting `amuleapi`) |
| CLI | `amulecmd -h hostname -p 4712 -P yourpassword` |
| Web | `http://hostname:4711` (after starting `amuleweb`) |

See the individual pages for [amulegui](./gui/amulegui.md), [amuleapi](./amuleapi/index.md), [amulecmd](./amulecmd.md), and [amuleweb](./amuleweb.md) for full setup instructions.

To connect from another machine, make sure the EC port (and the `amuleweb` HTTP port, if used) is reachable: see [Network Connectivity](../configuration/network-connectivity.md) for the full list of ports and [Firewall](../configuration/firewall.md) for how to open them.
