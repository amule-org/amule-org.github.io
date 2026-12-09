---
id: index
title: Installation
---

aMule is a multi-platform eD2k / Kad client, officially supported on **Windows, macOS, Linux, FreeBSD and OpenBSD** (x86\_64 and ARM64). As portable C++/wxWidgets code it can usually be compiled on other Unix-like systems and CPU architectures too, though those are not officially supported.

:::tip
Reinstalling aMule or moving it to a new computer? See [Backup and Restore](../migration/backup-restore.md) to keep your settings, credits and downloads.
:::

## Supported Platforms

The project publishes **official pre-built binaries** only for Windows, macOS and Linux; on the other supported platforms aMule is installed through the system package manager or [built from source](#building-from-source). Version and architecture requirements for the official binaries are listed in each platform's section below.

| Platform | Architectures | How to install |
|---|---|---|
| Windows | x64, ARM64 | [Official installer or portable build](#windows) |
| macOS | Apple Silicon, Intel | [Official `.dmg`](#macos) |
| Linux | x64, ARM64 | [Official AppImage, Flatpak or APT repository](#linux), or distribution package |
| FreeBSD | x86\_64, ARM64 | [System package or Ports](#freebsd) |
| OpenBSD | x86\_64 | [System package](#openbsd) |

Additionally, an [unofficial Docker image](#docker) runs aMule on any platform with a container runtime, and an [unofficial Android app](#android) is available.

## Downloads

The latest release is available on the [Downloads](/download) page, which links directly to the [GitHub releases page](https://github.com/amule-org/amule/releases/latest). Each release provides the following artifacts:

- `aMule-<version>-Windows-Setup-x64.exe` — Windows installer for x86\_64
- `aMule-<version>-Windows-Setup-arm64.exe` — Windows installer for ARM64
- `aMule-<version>-Windows-x64.zip` — portable build for Windows x86\_64
- `aMule-<version>-Windows-arm64.zip` — portable build for Windows ARM64
- `aMule-<version>-macOS-universal2.dmg` — Universal2 disk image for macOS (Apple Silicon + Intel)
- `aMule-<version>-Linux-x64.AppImage` — portable Linux binary for x86\_64
- `aMule-<version>-Linux-arm64.AppImage` — portable Linux binary for ARM64
- `aMule-<version>-Linux-x64.flatpak` — Flatpak bundle for x86\_64
- `aMule-<version>-Linux-arm64.flatpak` — Flatpak bundle for ARM64
- `aMule-<version>-Linux-x64-static.tar.gz` — fully static, dependency-free headless build for Linux x86\_64
- `aMule-<version>-Linux-arm64-static.tar.gz` — fully static, dependency-free headless build for Linux ARM64
- `aMule-<version>-src.tar.gz` — official source bundle (preferred over GitHub's auto-generated "Source code" archive; ships pre-rendered man pages)
- **Source code** (`<version>.tar.gz` and `<version>.zip`) — automatically attached by GitHub to every release.

Every release artifact bundles the **complete set of aMule executables**: the interface clients [`amule`](../interfaces/gui/amule.md), [`amuled`](../interfaces/amuled.md), [`amulegui`](../interfaces/gui/amulegui.md), [`amuleapi`](../interfaces/amuleapi/index.md), [`amulecmd`](../interfaces/amulecmd.md) and [`amuleweb`](../interfaces/amuleweb.md), plus the standalone [utilities](../utilities/index.md) `ed2k`, `alc`, `alcc`, `wxcas` and `cas`. Each platform section below covers how to launch a specific component. (The [APT repository](#apt-repository-debian-and-ubuntu) and distribution packages instead split these across several packages, and the Linux [static binaries](#static-binaries) archive is a headless-only exception — it ships just `amuled`, `amuleapi` and `amulecmd`.)

## Windows

aMule is distributed for Windows in two formats: an **installer** (`.exe`) that sets up Start menu shortcuts and an Add or Remove Programs entry, and a **portable** build (`.zip`) that runs from any folder without installation. Both contain the same full set of aMule executables and bundled runtime libraries. Choose whichever fits your workflow.

### Requirements

- Windows 10 or 11
- x64 or ARM64 processor

### Installer

1. Go to the [Downloads](/download) page and click the **Windows** section, or go directly to the [latest release](https://github.com/amule-org/amule/releases/latest).
2. Download the installer that matches your architecture:
   - `aMule-<version>-Windows-Setup-x64.exe` for most PCs (Intel/AMD)
   - `aMule-<version>-Windows-Setup-arm64.exe` for ARM-based Windows devices (Snapdragon X Elite, Surface Pro X, etc.)
3. Run the downloaded `.exe` and follow the on-screen steps. The installer needs administrator rights and installs aMule into `C:\Program Files\aMule\` by default (the executables are in its `bin\` subfolder).
4. On the **Choose Components** page, choose the optional components:

   ![Components page of the Windows installer](/img/docs/installation/windows_installer_components.png)

   | Component | Default | Effect |
   |---|---|---|
   | **aMule (required)** | Always installed | The aMule program files, Start menu shortcuts and the uninstaller. |
   | **Desktop shortcut** | On | An aMule shortcut on the desktop. |
   | **Start aMule when I log in** | Off | Starts aMule automatically when you log in — see [Starting aMule Automatically](../configuration/autostart.md). |
   | **Register aMule for ed2k:// links** | On | Makes aMule the handler for `ed2k://` links clicked in a browser. |
   | **Register aMule for magnet: links** | Off | Makes aMule the handler for `magnet:` links. Leave it off if you use a BitTorrent client: aMule only handles eD2k-compatible magnet links. |
   | **Associate .emulecollection files** | On | Opens `.emulecollection` files with aMule. |

The last four are per-user settings that can be changed later in [Preferences → General](../interfaces/gui/preferences.md#general); see [eD2k and Magnet Links](../configuration/ed2k-magnet-links.md#registering-amule-as-the-link-handler) for the link and file associations.

The installer creates Start menu shortcuts — in a folder you choose on its **Choose Start Menu Folder** page — for **aMule**, **aMule Daemon** ([`amuled`](../interfaces/amuled.md)), **aMuleGUI (remote)** ([`amulegui`](../interfaces/gui/amulegui.md)) and **Uninstall aMule**, and an entry in **Add or Remove Programs** for clean uninstallation. aMule stores its configuration in `%APPDATA%\aMule\` (`C:\Users\<you>\AppData\Roaming\aMule\`). The uninstaller keeps this folder, so your settings and downloads are preserved, unless you tick **Remove user data (config, ED2K servers, Kad nodes, partfiles)** (off by default); to keep a copy anyway, see [Backup and Restore](../migration/backup-restore.md). When you upgrade, your configuration is kept, and autostart and the link and file associations stay as they were unless you change them on the **Choose Components** page.

### Portable

1. Go to the [Downloads](/download) page and click the **Windows** section, or go directly to the [latest release](https://github.com/amule-org/amule/releases/latest).
2. Download the `.zip` file that matches your architecture:
   - `aMule-<version>-Windows-x64.zip` for most PCs (Intel/AMD)
   - `aMule-<version>-Windows-arm64.zip` for ARM-based Windows devices (Snapdragon X Elite, Surface Pro X, etc.)
3. Extract the `.zip` file to a folder of your choice (e.g. `C:\Users\<you>\aMule`). It contains a single `amule-portable-<arch>` folder.
4. Open its `bin` subfolder and run `amule.exe`.

The portable build requires **no installer**; the link and file associations and autostart can be turned on from [Preferences → General](../interfaces/gui/preferences.md#general). aMule stores its configuration in `%APPDATA%\aMule\` (`C:\Users\<you>\AppData\Roaming\aMule\`) and can be moved or deleted by simply moving or deleting the extracted folder.

### SmartScreen Warning

Windows Defender SmartScreen may show a warning when you run the installer or `amule.exe`, because the aMule binaries are not code-signed. This is expected for open-source software distributed outside the Microsoft Store. To proceed:

1. Click **More info** in the SmartScreen dialog.
2. Click **Run anyway**.

## macOS

### Requirements

- macOS 11.0 (Big Sur) or later
- Apple Silicon (M1/M2/M3/M4) or Intel — the `.dmg` contains a Universal2 binary that runs natively on both

### Installation

1. Go to the [Downloads](/download) page and click the **macOS** section, or go directly to the [latest release](https://github.com/amule-org/amule/releases/latest).
2. Download `aMule-<version>-macOS-universal2.dmg`.
3. Open the `.dmg` file. A window appears with two applications — `aMule.app` (the all-in-one client) and `aMuleGUI.app` (the remote GUI that connects to a running `amuled`) — and a shortcut to the `/Applications` folder.
4. Drag `aMule.app` (and `aMuleGUI.app`, if you want the remote GUI) into the `/Applications` folder.
5. Eject the disk image.
6. Open `aMule.app` from `/Applications` or Launchpad.

On macOS 15 and later, the first time aMule reaches your local network macOS asks whether to allow it. Click **Allow**: without it, [UPnP](../configuration/upnp.md) cannot open ports on your router, and aMule or `aMuleGUI.app` cannot reach other computers on your network. If you denied it, turn aMule on again under **System Settings → Privacy & Security → Local Network**.

After installing, see the [macOS configuration guide](../configuration/macos.md) for macOS-specific considerations such as context menus, firewall access, and handling `ed2k://` and `magnet:` links.

### Gatekeeper Warning

The `.dmg` is distributed **unsigned** (the project doesn't have an Apple Developer Program subscription). macOS Gatekeeper will block the first launch with a message like *"aMule cannot be opened because the developer cannot be verified."* The procedure to allow it once depends on the macOS version.

#### macOS 15 (Sequoia) and newer

Apple removed the Control-click → Open bypass in macOS 15. The supported path is now:

1. Double-click `aMule.app` — the warning dialog appears, click **Done** to dismiss.
2. Open **System Settings → Privacy & Security**.
3. Scroll to the security message about aMule being blocked, click **Open Anyway**.
4. Re-launch aMule and confirm in the dialog. macOS remembers the exception; subsequent launches go straight in.

#### macOS 14 (Sonoma) and earlier

Control-click `aMule.app` → **Open** → **Open** in the dialog. macOS remembers the exception; subsequent launches go straight in.

#### Terminal alternative (any macOS version)

Strip the quarantine attribute, no UI clicks required:

```sh
xattr -d com.apple.quarantine /Applications/aMule.app
```

### Additional binaries

The `aMule.app` bundle also includes the other components inside `aMule.app/Contents/MacOS/` — `amuled`, `amuleapi`, `amulecmd`, `amuleweb`, `ed2k`, `alc`, `alcc`, `wxcas` and `cas` — which can be run directly from the terminal:

```sh
/Applications/aMule.app/Contents/MacOS/amuled --version
```

The [Web UI](../interfaces/amuleapi/web-ui.md) assets served by `amuleapi` are in `aMule.app/Contents/Resources/amuleapi-static/`.

## Linux

Linux users can install aMule through five methods: an **AppImage** (self-contained portable binary), a **Flatpak** (sandboxed package), **static binaries** (a fully static, dependency-free headless build), the official **APT repository** (Debian and Ubuntu), or a **distribution package** installed via the system package manager. For headless server setups, see also the static binaries below and the unofficial [Docker image](#docker).

### AppImage

The AppImage is the simplest installation method — no package manager or root access is needed.

**System requirements:** glibc ≥ 2.35. This covers the following distributions (and later versions):

- Ubuntu 22.04 LTS and later
- Debian 12 (Bookworm) and later
- Fedora 38 and later
- openSUSE Leap 15.5 / Tumbleweed
- Arch Linux (rolling)
- Linux Mint 21 and later
- Pop!\_OS 22.04 and later
- Steam Deck (SteamOS 3)
- Raspberry Pi OS (Bookworm)

**Installation:**

1. Go to the [Downloads](/download) page or the [latest release](https://github.com/amule-org/amule/releases/latest).
2. Download the AppImage for your architecture:
   - `aMule-<version>-Linux-x64.AppImage` for standard PCs
   - `aMule-<version>-Linux-arm64.AppImage` for ARM64 boards and devices
3. Make the file executable and run it:

```sh
chmod +x aMule-<version>-Linux-x64.AppImage
./aMule-<version>-Linux-x64.AppImage
```

The AppImage is fully self-contained — it bundles wxWidgets and all required shared libraries. No system libraries need to be installed. To uninstall, delete the `.AppImage` file.

#### Desktop integration

On its first launch the AppImage asks **Add aMule to your application menu?**. Click **Install** to:

- add **aMule** and **aMuleGUI** (the [remote GUI](../interfaces/gui/amulegui.md)) entries to your application menu, with their icons;
- install the `.emulecollection` file type and the desktop entries that the [link and file associations](../configuration/ed2k-magnet-links.md#registering-amule-as-the-link-handler) rely on;
- create a symlink in `~/.local/bin` for each bundled command (`amuled`, `amuleapi`, `amulecmd`, `ed2k`, …), so you can run them by name if `~/.local/bin` is in your `PATH`.

Click **Not now** to skip it for this launch, or tick **Don't ask again** to stop the prompt. The entries point at the AppImage's location; after moving the file, delete `~/.local/share/applications/org.amule.aMule.desktop` so that the prompt appears again.

Tools such as [AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher) can add a menu entry too, but the [link and file associations](../configuration/ed2k-magnet-links.md#registering-amule-as-the-link-handler) need aMule's own desktop integration.

:::caution Known issue in the AppImage

**GTK theme is not applied.** The AppImage bundles its own GTK libraries and does not use the GTK theme installed on the system. The application is functional but may not match the desktop theme.
:::

#### Running other components from the AppImage

The AppImage bundles every aMule executable in a single file. Invoking the AppImage directly runs `amule` (the GUI); the component that runs is otherwise selected by the **name** used to invoke the AppImage — `amuled`, `amulegui`, `amuleapi`, `amulecmd`, `amuleweb`, `ed2k`, `alc`, `alcc`, `wxcas` or `cas`. Passing the component name as an argument (`./aMule-<version>-Linux-x64.AppImage amuled`) does **not** work: it starts the GUI.

The [desktop integration](#desktop-integration) prompt creates these symlinks in `~/.local/bin` for you. To create them by hand, make one symlink per component you want to use, named after the binary:

```sh
# one symlink per component you want — for example:
ln -s aMule-<version>-Linux-x64.AppImage amuled
ln -s aMule-<version>-Linux-x64.AppImage amuleapi
ln -s aMule-<version>-Linux-x64.AppImage amulecmd
ln -s aMule-<version>-Linux-x64.AppImage ed2k
```

Then invoke each symlink directly:

```sh
./amuled
./amuleapi --set-admin-pass-stdin   # ask for the Web UI admin password, store it, then exit
./amuleapi
./amulecmd
./ed2k "ed2k://|file|..."
```

### Flatpak

The Flatpak bundle runs in a sandboxed environment and is suitable for distributions that ship Flatpak support.

**Requirements:** Flatpak. The bundle targets the GNOME 50 runtime (`org.gnome.Platform`), which Flatpak installs automatically when you install the bundle.

**Installation:**

```sh
flatpak install ./aMule-<version>-Linux-x64.flatpak
```

After installation, run aMule with:

```sh
flatpak run org.amule.aMule
```

To install from Flathub (once the submission is accepted):

```sh
flatpak install flathub org.amule.aMule
```

:::note Flatpak sandbox
The Flatpak runs in a sandboxed environment. Network access is granted by default, but access to paths outside the home directory may require additional `--filesystem` permissions. If a component cannot reach a file or socket, pass the needed permission explicitly:

```sh
flatpak run --filesystem=/mnt/data --command=amuled org.amule.aMule
```

Programs installed on the host, such as a video player, are not available inside the sandbox. Completed files still open with the desktop's default application, but [previewing](../interfaces/gui/downloads.md) an unfinished download needs a player the sandbox can run, such as a self-contained player saved in your home folder.
:::

#### Running other components from the Flatpak

The Flatpak bundle also includes every aMule executable. Use the `--command` flag with `flatpak run` to select which binary to execute:

```sh
flatpak run --command=amuled org.amule.aMule
flatpak run --command=amuleapi org.amule.aMule --set-admin-pass-stdin   # ask for the password, store it, then exit
flatpak run --command=amuleapi org.amule.aMule
flatpak run --command=amulecmd org.amule.aMule
flatpak run --command=ed2k org.amule.aMule "ed2k://|file|..."
```

### Static binaries

The static binaries are a **fully static**, precompiled build (linked against musl libc) of aMule's **headless components** — [`amuled`](../interfaces/amuled.md), [`amuleapi`](../interfaces/amuleapi/index.md) (the REST + Web UI daemon) and [`amulecmd`](../interfaces/amulecmd.md). The binaries carry **no shared-library dependencies**, so they run on any x64 or ARM64 Linux system regardless of glibc version or installed libraries — well suited to servers, containers, minimal distributions, and systems too old for the AppImage.

It does **not** include the GUI (`amule`, [`amulegui`](../interfaces/gui/amulegui.md)); for a desktop install use the [AppImage](#appimage) or [Flatpak](#flatpak) instead.

**Installation:**

1. Go to the [Downloads](/download) page or the [latest release](https://github.com/amule-org/amule/releases/latest).
2. Download the tarball for your architecture:
   - `aMule-<version>-Linux-x64-static.tar.gz` for standard PCs
   - `aMule-<version>-Linux-arm64-static.tar.gz` for ARM64 boards and devices
3. Extract it and run the component you need directly:

```sh
tar xzf aMule-<version>-Linux-x64-static.tar.gz
cd aMule-<version>-Linux-x64-static
./amuled
```

See [`amuled` → Configuration](../interfaces/amuled.md#configuration) to set up External Connections before connecting [`amulecmd`](../interfaces/amulecmd.md) or [`amuleapi`](../interfaces/amuleapi/index.md) to it.

The archive extracts to a single `aMule-<version>-Linux-x64-static/` folder containing the `amuled`, `amuleapi` and `amulecmd` binaries (plus the `amuleapi-static/` folder with the bundled Web UI assets, and the license notices). Nothing is installed system-wide; to uninstall, delete the folder. HTTPS downloads (IP filter, [IP2Country](../configuration/ip2country.md) database, server lists) use the host's CA certificate bundle, so install your distribution's `ca-certificates` package on minimal systems.

### APT repository (Debian and Ubuntu)

The aMule Team publishes `.deb` packages of every release in an APT repository hosted on [Cloudsmith](https://cloudsmith.io/~amule-org/repos/amule/). Once it is set up, `apt upgrade` installs new releases.

| Distribution | Architectures |
|---|---|
| Debian 13 (Trixie) | amd64, arm64, armhf, i386, ppc64el, riscv64, s390x |
| Debian 12 (Bookworm) | amd64, arm64, armhf (no 3.2.0 build; from the next release), i386, ppc64el |
| Ubuntu 24.04, 26.04 and 26.10 | amd64, arm64, armhf, ppc64el, riscv64, s390x |
| Ubuntu 22.04 | amd64, arm64, armhf, ppc64el |

Add the repository with Cloudsmith's setup script, then install aMule:

```sh
curl -1sLf 'https://dl.cloudsmith.io/public/amule-org/amule/setup.deb.sh' | sudo -E bash
sudo apt install amule
```

To add it by hand instead of running a script as root:

```sh
sudo apt install curl gpg
. /etc/os-release
curl -1sLf 'https://dl.cloudsmith.io/public/amule-org/amule/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/amule-org-amule-archive-keyring.gpg
curl -1sLf "https://dl.cloudsmith.io/public/amule-org/amule/config.deb.txt?distro=${ID}&codename=${VERSION_CODENAME}" | sudo tee /etc/apt/sources.list.d/amule-org-amule.list
sudo apt update
sudo apt install amule
```

| Package | Contents |
|---|---|
| `amule` | [`amule`](../interfaces/gui/amule.md), the GUI client |
| `amule-daemon` | [`amuled`](../interfaces/amuled.md) and [`amuleapi`](../interfaces/amuleapi/index.md) |
| `amule-utils` | [`amulecmd`](../interfaces/amulecmd.md), `ed2k`, `cas` and `alcc` |
| `amule-utils-gui` | [`amulegui`](../interfaces/gui/amulegui.md), `wxcas` and `alc` |
| `amule-common` | Shared files, installed with any of the above |

For example, a headless server needs `sudo apt install amule-daemon amule-utils`.

The package names match those of Debian and Ubuntu, so they upgrade a distribution install in place. Unlike those packages, they include no [`amuleweb`](../interfaces/amuleweb.md) (replaced by `amuleapi`) and no init script: upgrading `amule-daemon` removes `/etc/init.d/amule-daemon` and `/etc/default/amule-daemon` (a modified copy is kept with a `.dpkg-bak` suffix). To start `amuled` at boot, use a [systemd unit](../interfaces/amuled.md#systemd-modern-linux).

**Nightly builds** of the development version are published in a separate repository, `amule-org/amule-nightly`, which keeps the newest 14 builds. To use it, replace `amule-org/amule` with `amule-org/amule-nightly` and `amule-org-amule` with `amule-org-amule-nightly` in the commands above.

**Derivative distributions** (Linux Mint, Pop!\_OS, 32-bit Raspberry Pi OS, …): the repository has no packages under their name, so `apt` silently installs the distribution's outdated version. Pass the Debian or Ubuntu release they are based on, e.g. `sudo -E distro=ubuntu codename=noble bash` in the setup script, or `distro=ubuntu&codename=noble` in the `config.deb.txt` URL. Ubuntu-based distributions list it as `UBUNTU_CODENAME` in `/etc/os-release`; 32-bit Raspberry Pi OS only needs `distro=debian`, and its armhf packages need an ARMv7 CPU or newer (Pi 2, 3, 4, 5 or Zero 2 W). The 64-bit Raspberry Pi OS works as is.

### Distribution Packages

Many Linux distributions include aMule in their official repositories. The version may lag behind the latest release. To get the most recent version, use the AppImage, the Flatpak or, on Debian and Ubuntu, the [APT repository](#apt-repository-debian-and-ubuntu).

#### Debian and Ubuntu

These packages are outdated. The [APT repository](#apt-repository-debian-and-ubuntu) has the latest release under the same package names.

```sh
sudo apt update
sudo apt install amule
```

To also install the daemon, WebUI, and command-line client:

```sh
sudo apt install amule amule-daemon amule-utils
```

#### Fedora

aMule is available in Fedora's official repositories:

```sh
sudo dnf install amule
```

For a headless setup (daemon, WebUI, and command-line client without the GUI), install the `amule-nogui` subpackage instead:

```sh
sudo dnf install amule-nogui
```

#### Arch Linux

aMule is in the official Arch Linux repository:

```sh
sudo pacman -S amule
```

Alternative and development builds are also available in the [AUR](https://aur.archlinux.org/packages/?K=amule).

#### Gentoo

```sh
emerge -av net-p2p/amule
```

To control which components are built, use USE flags:

```sh
USE="daemon webserver amulecmd nls upnp geoip" emerge -av net-p2p/amule
```

## BSD

### FreeBSD

#### Binary package

```sh
pkg install amule
```

#### Ports Collection

```sh
cd /usr/ports/net-p2p/amule
make config    # select components (daemon, web server, CLI, etc.)
make install clean
```

### OpenBSD

```sh
pkg_add amule
```

### NetBSD

Using pkgin:

```sh
pkgin install amule
```

Using pkgsrc:

```sh
cd /usr/pkgsrc/net/amule
make install clean
```

## Android

There is no official aMule for Android. [aMule for Android](https://github.com/XG-DL/amule-android) is an **unofficial** app with a native Android interface. It has two modes:

- **Local** (default): runs [`amuled`](../interfaces/amuled.md) and [`amuleapi`](../interfaces/amuleapi/index.md) on the phone. Completed downloads are saved to `Downloads/aMule/Complete/`.
- **Remote**: controls an aMule running on another machine over the encrypted [External Connections (EC) protocol](../interfaces/index.md#external-connections-ec-protocol). The remote core must accept external connections with an EC password set, and its EC port (4712 by default) must be reachable from the phone.

It requires an ARM64 device with Android 13 or newer and is installed from the APK on its [releases page](https://github.com/XG-DL/amule-android/releases). It is an independent project, not maintained by the aMule Team, so expect bugs and missing features; report issues on its [own issue tracker](https://github.com/XG-DL/amule-android/issues).

To control an existing aMule from your phone without installing an app, run [`amuleapi`](../interfaces/amuleapi/index.md) next to it and open its [Web UI](../interfaces/amuleapi/web-ui.md) in the phone's browser.

## Docker

An **unofficial Docker image**, maintained by a member of the aMule Team, is available at [ngosang/docker-amule](https://github.com/ngosang/docker-amule). It runs [`amuled`](../interfaces/amuled.md) with [`amuleapi`](../interfaces/amuleapi/index.md) enabled — serving the REST API and browser [Web UI](../interfaces/amuleapi/web-ui.md) on port 4711 — a headless setup suited to home servers and NAS devices. The image is Linux-based, but it runs on any system with a container runtime, including Windows and macOS via [Docker Desktop](https://www.docker.com/products/docker-desktop/). Images are published on [Docker Hub](https://hub.docker.com/r/ngosang/amule) (`ngosang/amule`) and [GitHub Container Registry](https://github.com/ngosang/docker-amule/pkgs/container/amule) for a wide range of architectures (x64, ARM, RISC-V and more).

A minimal Docker Compose setup:

```yaml
services:
  amule:
    image: ngosang/amule
    ports:
      - "4711:4711"     # amuleapi REST API & Web UI
      - "4712:4712"     # External Connections (amulegui, amulecmd, amuleapi)
      - "4662:4662"     # eD2k client-to-client TCP (required for High ID)
      - "4665:4665/udp" # eD2k server UDP (global searches)
      - "4672:4672/udp" # extended eMule protocol and Kademlia UDP
    volumes:
      - /path/to/config:/home/amule/.aMule
      - /path/to/downloads:/downloads
```

Once the container is running, open the [Web UI](../interfaces/amuleapi/web-ui.md) at `http://<host>:4711` or connect [`amulegui`](../interfaces/gui/amulegui.md) to port 4712. See the [repository documentation](https://github.com/ngosang/docker-amule) for the full list of environment variables (user/group IDs, passwords, timezone) and optional features.

:::note Unofficial image
The Docker image is built from the official aMule source code but is **not an official aMule project distribution**. Issues with the image should be reported on its [own issue tracker](https://github.com/ngosang/docker-amule/issues).
:::

## Building from Source

If no pre-built binary is available for your platform, or you want to compile a specific version or custom configuration, see the [Compilation](../../developer/compilation/index.md) documentation for full instructions, dependency lists, and build options for Linux, macOS, Windows, and BSD.

## After Installation

Once aMule is installed, the first launch creates the configuration directory:

| Platform | Path |
|---|---|
| Windows | `%APPDATA%\aMule\` |
| macOS | `~/Library/Application Support/aMule/` |
| Linux / BSD | `~/.aMule/` |

See the [aMule Files Reference](../configuration/config-files/index.md) for a complete description of every file and directory created by aMule.

aMule ships with reasonable defaults and can be used as-is. To connect to the [eD2k network](../../p2p-networks/ed2k/index.md) and start downloading, follow the [Quick Start Guide](../../quickstart-guide.md), which walks through the [first-run setup wizard](../../quickstart-guide.md#setup-wizard) (nickname, bandwidth, networks and ports, bootstrap files, desktop integration and folders), connecting to eD2k and [Kademlia](../../p2p-networks/kademlia.md), and your first search.

aMule can also be set up to [start automatically when you log in](../configuration/autostart.md) and to [open `ed2k://` and `magnet:` links](../configuration/ed2k-magnet-links.md) clicked in your browser; the first-run wizard offers both.

To receive a [High ID](../configuration/network-connectivity.md) (required for optimal connectivity and download speeds), you will need to open aMule's ports on your firewall or router. The [Firewall configuration](../configuration/firewall.md) page explains how to do this.
