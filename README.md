<div align="center">

<img src="assets/aexyr-avatar.webp" alt="AEXYR Desktop" width="200">

# ÆXYR Desktop

**The native desktop companion for AEXYR.**

*Run and manage AEXYR AI platform instances from a native application on Windows, Linux, and macOS — without installing or configuring Docker yourself.*

![Version](https://img.shields.io/badge/Version-0.4.0-blue)
![Platforms](https://img.shields.io/badge/Platforms-Windows_%7C_Linux_%7C_macOS-4A154B)
![Architectures](https://img.shields.io/badge/Architectures-AMD64_%7C_ARM64-2496ED)
![License](https://img.shields.io/badge/License-Free_to_Use-blue)
![Companion](https://img.shields.io/badge/AEXYR_Platform-v1.6.0-9edfca)

---

**[Download](https://github.com/axonstellar/aexyr-desktop/releases/latest)** · **[AEXYR Platform](https://github.com/axonstellar/AEXYR)** · **[Third-Party Notices](THIRD-PARTY-NOTICES.md)** · **[Release notes](https://github.com/axonstellar/aexyr-desktop/releases/tag/v0.4.0)**

</div>

---

## Statement from AxonStellar

> Running a sovereign AI platform on your own hardware should not require you to become a container administrator.
>
> The AEXYR platform ships as a Linux-native application designed for operators who want complete control over where their code runs and where their data lives. That design is non-negotiable — but the installation experience does not have to carry that same weight.
>
> AEXYR Desktop exists to close the gap between "here is a Docker image" and "here is an AI platform I can actually use." Download the installer for your operating system. Launch it. Click a button. A private virtual machine provisions on your hardware, pulls the AEXYR platform image, and starts the agent. No Docker Desktop. No WSL configuration. No container runtime to install. No terminal commands to remember. Just the AEXYR interface you came to use.
>
> We built Desktop because the distance between a well-designed platform and a well-adopted platform is almost always installation friction. Removing that friction without compromising isolation, security, or sovereignty was a worthwhile engineering project.
>
> — **AxonStellar LLC**

---

## Overview

AEXYR Desktop is a native application for Windows, Linux, and macOS that manages AEXYR AI platform instances. It provides two capabilities:

1. **My Computer** — a private local virtual machine on your hardware that runs the AEXYR platform. First launch downloads the AEXYR platform image, creates a 16 GiB persistent workspace, and starts the agent. No user-managed Docker required. The VM uses platform-native virtualization: Apple Virtualization.framework on macOS, Firecracker + KVM on Linux, and QEMU + Microsoft Hypervisor Platform on Windows.

2. **Remote Instances** — connect to AEXYR instances running elsewhere: on your local network (private IPv4 over HTTP), on the public internet (HTTPS), or behind a Cloudflare Tunnel. Multiple remote instances can be managed side-by-side with the local VM. Each remote connection validates the target serves a genuine AEXYR login page before saving.

Desktop downloads the platform separately the first time you start **My Computer** (about 2.95–2.97 GB compressed). Connecting to a remote instance does not require this download.

**Desktop is free to download and use. Proprietary software, source not published.** The AEXYR platform that Desktop manages is a separate commercial product. AEXYR includes a 10-day free trial; after that, continued use requires an AEXYR license. See [Licensing](#licensing).

---

## New in v0.4.0

### Preview a project in ÆXYR Browser

Start a web service inside **My Computer**, then click its local link or open **ÆXYR Browser** and enter the port. The example below shows Creative Studio running on port `9552` beside the agent that built it. You can preview services on ports `9551–9580` without publishing them to the internet. Use the toolbar to zoom, inspect the page, or allow supported CDN assets for that service.

<img src="screenshots/v040-aexyr-browser.png" alt="ÆXYR Browser previewing Creative Studio on port 9552 beside the macOS Desktop console" width="960">

### Adjust resources in Private VM Settings

Select **My Computer → Private VM Settings** to see live CPU, memory and disk usage. Save a new processor or memory allocation, then stop and start My Computer to apply it. The panel shows whether the running VM matches your saved settings.

<img src="screenshots/v040-private-vm-settings.png" alt="Private VM Settings on Apple Silicon showing a running VM with 4 vCPUs and 8 GiB of RAM, live usage and allocation sliders" width="800">

### More changes

- **Local AI inference:** Opt in to connect My Computer to supported model servers running on your host, such as Ollama or LM Studio. Presets vary by operating system.
- **Background operation:** Restore Desktop from the system tray or macOS menu bar. Status indicators show which local and remote instances are available.
- **Everyday controls:** Save downloads with a native file dialog, zoom the console, and drag elements onto the Page Builder canvas on Linux and macOS.

## Screenshots

<div align="center">

### Windows AMD64

<img src="screenshots/windows-05-aexyr-workspace.png" alt="AEXYR Desktop on Windows" width="800">

*Full AEXYR workspace loaded inside the native Windows Desktop shell.*

### macOS Apple Silicon

<img src="screenshots/macos-05-aexyr-workspace.png" alt="AEXYR Desktop on macOS" width="800">

*AEXYR workspace on macOS Apple Silicon.*

### Linux ARM64 (NVIDIA DGX Spark)

<img src="screenshots/linux-arm64-05-aexyr-workspace.png" alt="AEXYR Desktop on Linux ARM64" width="800">

*AEXYR workspace on Ubuntu ARM64 (NVIDIA DGX Spark) with music playing.*

### Linux AMD64 (Pop!_OS)

<img src="screenshots/linux-amd64-05-aexyr-workspace.png" alt="AEXYR Desktop on Linux AMD64" width="800">

*AEXYR workspace on Pop!_OS 22.04 AMD64 with Cloudflare tunnel active.*

</div>

---

## Features

### Native application on every supported platform

Built with Tauri v2 and Rust. No Electron. No bundled Chromium. The application uses the operating system native webview on each platform: WKWebView on macOS, WebKitGTK on Linux, and Microsoft Edge WebView2 on Windows.

### Private local virtual machine — My Computer

Provisions a private Linux virtual machine on your hardware and runs the AEXYR platform inside it. First launch downloads the AEXYR platform image (approximately 2.97 GB) from the public GitHub Container Registry anonymously, extracts it offline into a disposable rootfs, and starts the agent with a 16 GiB persistent workspace.

Subsequent launches reuse the local workspace. No Docker Desktop installation. No WSL configuration. No user-managed container runtime.

### Authenticated private communication

Desktop uses an authenticated private channel to communicate with the local VM. Opening a preview does not publish the guest service to your network.

### Remote instance management

Add AEXYR instances from your LAN or the public internet. Each remote address is validated with an anonymous HTTP request that checks the target serves an AEXYR login page before the profile is saved. Supports private IPv4 HTTP for LAN use and HTTPS for public endpoints.

### Multi-instance workflow

Manage a local VM and multiple remote AEXYR instances from the same application. Each instance has its own console, independent connection lifecycle, and reconnection behavior.

<div align="center">
<img src="screenshots/windows-06-multi-instance.png" alt="Multi-instance view" width="800">

*Managing a local VM alongside multiple remote AEXYR instances.*
</div>

### Persistent workspace survives updates

Desktop keeps the workspace separate from application files. Back up important projects and data before upgrading.

### Free to download and use

ÆXYR Desktop is free to download and use for any purpose — personal, commercial, educational, or non-profit. It is proprietary software published by AxonStellar LLC; the source code is not published, and contributions through source-code pull requests are not accepted. Bug reports and feature requests via the public issue tracker are welcome. See [EULA.md](EULA.md) for the full terms of use. The AEXYR platform instances that Desktop manages are separate commercial products governed by their own license.

---

## Quick Start

### Local VM resource requirements

| Resource | Minimum (default) | Recommended |
|---|---:|---:|
| Virtual processors | **2 vCPUs** | **4 vCPUs** |
| Memory (RAM) | **4 GiB** | **8 GiB** |

You can allocate additional CPU and memory as desired through **Private VM Settings**, subject to your computer’s available resources. Save your changes and restart **My Computer** to apply them.

> These figures are allocations for the private VM, not total installed system memory. Your operating system and other applications need additional resources. Remote-only connections do not require a local VM.

Download the installer for your platform and compare its SHA-256 hash with [SHA256SUMS](https://github.com/axonstellar/aexyr-desktop/releases/download/v0.4.0/SHA256SUMS) before installing. The automatic GitHub source archives contain documentation, not the application.

**Upgrading?** Stop My Computer, quit Desktop completely, and back up your workspace first. See [Desktop updates](#desktop-updates).

### Windows AMD64

**System requirements**

- Windows 11 x64 (also compatible with Windows 10 x64)
- Intel or AMD x86-64 CPU with hardware virtualization enabled in UEFI/BIOS
- Windows Hypervisor Platform feature enabled (`Turn Windows features on or off`)
- Local VM: [2 vCPUs and 4 GiB minimum · 4 vCPUs and 8 GiB recommended](#local-vm-resource-requirements)
- Approximately 25 GiB free disk space for first-run local VM
- WebView2 Runtime (pre-installed on Windows 11)

**Download**

- [`AEXYR-Desktop-Setup-0.4.0-x64.exe`](https://github.com/axonstellar/aexyr-desktop/releases/download/v0.4.0/AEXYR-Desktop-Setup-0.4.0-x64.exe) — 74,077,875 bytes
- SHA-256: `0d9c6d6a0c1418f829d6e07e5f1825c233c4243ba6fb6cdc9c218bbd2842ab1f`

**Install**

```powershell
Get-FileHash .\AEXYR-Desktop-Setup-0.4.0-x64.exe -Algorithm SHA256
```

Run the installer and follow the NSIS wizard. Desktop installs per-user to `%LOCALAPPDATA%\Programs\AEXYR Desktop\` and registers in Programs and Features.

> **Windows signing:** This installer is unsigned. Verify the checksum before installation.

<div align="center">
<img src="screenshots/windows-01-connect-to-aexyr.png" alt="Windows Connect to AEXYR" width="700">
</div>

---

### Linux AMD64

**Reference distribution:** Pop!_OS 22.04 LTS (Ubuntu 22.04 base). Compatible with other Ubuntu 22.04+ derivatives.

**System requirements**

- Linux 5.15+ kernel with KVM support (`/dev/kvm` accessible to your user)
- Intel or AMD x86-64 CPU with hardware virtualization enabled in UEFI/BIOS
- `libwebkit2gtk-4.1-0`, `libgtk-3-0`, `libayatana-appindicator3-1`
- Local VM: [2 vCPUs and 4 GiB minimum · 4 vCPUs and 8 GiB recommended](#local-vm-resource-requirements)
- Approximately 25 GiB free disk space for first-run local VM
- X11 or XWayland session

**Download**

- [`aexyr-desktop_0.4.0_amd64.deb`](https://github.com/axonstellar/aexyr-desktop/releases/download/v0.4.0/aexyr-desktop_0.4.0_amd64.deb) — 33,326,744 bytes
- SHA-256: `04a66f2e75e1b84ef7f3d66af47cb32d642d9a11537ac8b8c71e506014e319c5`

**Install**

```bash
sha256sum aexyr-desktop_0.4.0_amd64.deb
sudo apt install ./aexyr-desktop_0.4.0_amd64.deb

```

Desktop installs to `/opt/axonstellar/aexyr-desktop/` with workspace at `~/.local/share/com.axonstellar.aexyr.desktop/`. Launch from your application menu or run `aexyr-desktop`.

<div align="center">
<img src="screenshots/linux-amd64-01-connect-to-aexyr.png" alt="Linux AMD64 Connect to AEXYR" width="700">
</div>

---

### Linux ARM64

**Reference hardware:** NVIDIA DGX Spark running Ubuntu 24.04 LTS ARM64 (Noble). Compatible with other Ubuntu 24.04+ ARM64 derivatives.

**System requirements**

- Linux 5.15+ kernel with KVM support (`/dev/kvm` accessible to your user)
- ARM64/aarch64 CPU with hardware virtualization enabled
- `libwebkit2gtk-4.1-0`, `libgtk-3-0`, `libayatana-appindicator3-1`
- Local VM: [2 vCPUs and 4 GiB minimum · 4 vCPUs and 8 GiB recommended](#local-vm-resource-requirements)
- Approximately 25 GiB free disk space for first-run local VM
- X11 or XWayland session; set `WEBKIT_DISABLE_DMABUF_RENDERER=1` on systems with NVIDIA GPUs (set automatically by the launcher)

**Download**

- [`aexyr-desktop_0.4.0_arm64.deb`](https://github.com/axonstellar/aexyr-desktop/releases/download/v0.4.0/aexyr-desktop_0.4.0_arm64.deb) — 29,738,276 bytes
- SHA-256: `e067b2523b0586232563320d4b7bd8ab40cd8d693b103b6d7f321e64c111f43f`

**Install**

```bash
sha256sum aexyr-desktop_0.4.0_arm64.deb
sudo apt install ./aexyr-desktop_0.4.0_arm64.deb

```

Same install layout as Linux AMD64. Launch from your application menu or run `aexyr-desktop`.

<div align="center">
<img src="screenshots/linux-arm64-01-connect-to-aexyr.png" alt="Linux ARM64 Connect to AEXYR" width="700">
</div>

---

### macOS Apple Silicon

**Reference hardware:** MacBook Pro M5 Max, macOS 14+ (Sonoma or later). Requires Apple Silicon (M1, M2, M3, M4, M5 series).

**System requirements**

- macOS 14.0 (Sonoma) or later
- Apple Silicon (ARM64) processor — Intel Macs are not supported
- Local VM: [2 vCPUs and 4 GiB minimum · 4 vCPUs and 8 GiB recommended](#local-vm-resource-requirements)
- Approximately 25 GiB free disk space for first-run local VM

**Download**

- [`AEXYR-Desktop-0.4.0-arm64.dmg`](https://github.com/axonstellar/aexyr-desktop/releases/download/v0.4.0/AEXYR-Desktop-0.4.0-arm64.dmg) — 33,125,294 bytes
- SHA-256: `e5fd022cb368d444ed7ca95049f48ab84c17d11f865847ab5fb8a7f3217cc40c`

**Install**

```bash
shasum -a 256 AEXYR-Desktop-0.4.0-arm64.dmg
```

Open the DMG, drag `AEXYR Desktop.app` to Applications, eject the DMG, and launch from Applications.

> **macOS signing:** The application is ad-hoc signed and not notarized. Check the download source and checksum before opening it.

<div align="center">
<img src="screenshots/macos-01-connect-to-aexyr.png" alt="macOS Connect to AEXYR" width="700">
</div>

---

## My Computer — Local Virtual Machine

"My Computer" is the local AEXYR instance that runs inside a private virtual machine on your hardware. Desktop manages its full lifecycle: provisioning, startup, shutdown, workspace persistence, and runtime replacement on update.

### Platform virtualization matrix

| Platform | Virtualization backend | Guest architecture | AEXYR image |
|---|---|---|---|
| Windows AMD64 | QEMU + Microsoft Hypervisor Platform (WHPX) | Linux x86-64 | `linux/amd64` |
| Linux AMD64 | Firecracker + KVM | Linux x86-64 | `linux/amd64` |
| Linux ARM64 | Firecracker + KVM | Linux ARM64 | `linux/arm64` |
| macOS Apple Silicon | Apple Virtualization.framework | Linux ARM64 | `linux/arm64` |

### First-run provisioning

<div align="center">
<img src="screenshots/windows-02-my-computer-offline.png" alt="My Computer offline" width="700">

*Local VM listed as offline before first provisioning.*
</div>

On first launch, click **Start My Computer**. Desktop will:

1. Verify platform virtualization is available and your user has permission to use it.
2. Download the AEXYR platform image from the public GitHub Container Registry (anonymous, approximately 2.97 GB).
3. Extract OCI layers into a disposable rootfs.
4. Create a 16 GiB persistent workspace file for your projects and data.
5. Boot the Linux guest with AEXYR starting automatically.
6. Open the AEXYR login screen inside the Desktop window.

<div align="center">
<img src="screenshots/linux-amd64-03-starting.png" alt="My Computer starting" width="700">

*My Computer starting — live provisioning progress.*
</div>

First-run provisioning typically takes 3–10 minutes depending on your network speed and hardware. Subsequent launches start in approximately 30–120 seconds because the image is already downloaded and the workspace is persistent.

### Resource allocation

New installations use the [minimum allocation](#local-vm-resource-requirements) by default. Existing saved allocations are retained. You can increase CPU and memory in **Private VM Settings** to suit your workload and available host resources.

### Shutdown and restart

When the tray or menu bar is available, closing the window leaves My Computer running. Use **Stop My Computer** to stop the VM or **Quit** to shut down Desktop completely.

---

## Remote Instances

Desktop can connect to any AEXYR instance you can reach over the network. Adding a remote instance validates the target serves a genuine AEXYR login page before saving.

### Supported remote address types

| Address type | Example | Validation |
|---|---|---|
| Private IPv4 (LAN) | `http://192.168.1.50:9594` | HTTP title check |
| Public HTTPS | `https://aexyr.example.com` | HTTPS title check with full chain verification |
| Cloudflare Tunnel | `https://aexyr.example.cloudflareaccess.com` | HTTPS title check |
| localhost (same machine) | `http://127.0.0.1:9594` | HTTP title check |

### Login-page validation

Desktop sends an anonymous HTTP GET / request and verifies the response HTML title is exactly `Login - ÆXYR`. This prevents accidentally saving an unrelated URL as an AEXYR instance. Validation failure is clearly surfaced and the profile is not saved.

### Multiple remote instances

You can configure as many remote instances as you want. Each has:

- Its own display name and URL
- Independent login session
- Independent connection lifecycle and reconnection behavior
- Shared sidebar for easy switching alongside the local VM

### Credentials

Desktop does not store AEXYR login credentials. Each instance uses the AEXYR cookie-based session, managed by the embedded webview. You log in to each instance as you would in a browser.

---

## Architecture

### Native shell

- **Framework:** Tauri v2 with `wry` webview binding
- **Language:** Rust (host) + platform-native helpers (Swift on macOS, Go on all platforms)
- **Rendering:** OS-native webview — WKWebView (macOS), WebKitGTK (Linux), WebView2 (Windows)
- **Installed footprint:** approximately 30 MB

### Virtualization layer

Each platform uses the most native, lowest-overhead virtualization available:

- **macOS Apple Silicon:** Apple Virtualization.framework via a bundled Swift helper. Direct hardware virtualization on Apple Silicon with no translation layer.
- **Linux (AMD64 + ARM64):** Firecracker microVM + KVM. Minimal attack surface, boot in seconds, no emulated devices beyond what AEXYR needs.
- **Windows AMD64:** QEMU + Microsoft Hypervisor Platform (WHPX). Hardware virtualization without requiring Hyper-V installation.

### Guest Linux image

Desktop anonymously retrieves a pinned platform image from `ghcr.io/axonstellar/aexyr` (v1.6.0 for this release). No GitHub account is required.

### Host and guest communication

Desktop talks to the guest over a private VirtIO console channel authenticated with a per-boot HMAC key. No ports are published to the host network. No external network traffic is required for Desktop-to-VM communication.

### Guest to internet

The guest reaches the internet through a provider-specific network relay on the host that resolves and forwards traffic to approved AI provider endpoints (OpenRouter, OpenAI, Anthropic, Groq, Mistral, and others) and infrastructure services (Let’s Encrypt ACME, Cloudflare APIs, Cloudflare Tunnels). The relay uses the host DNS resolver so no custom DNS configuration is needed in the guest.

---

## Persistent Data

Desktop separates application binaries from user workspace. Uninstalling Desktop never touches your workspace.

| Platform | Application binaries | Workspace (persistent) |
|---|---|---|
| Windows | `%LOCALAPPDATA%\Programs\AEXYR Desktop\` | `%LOCALAPPDATA%\AxonStellar\AEXYR\` |
| Linux (AMD64 + ARM64) | `/opt/axonstellar/aexyr-desktop/` | `~/.local/share/com.axonstellar.aexyr.desktop/` |
| macOS | `/Applications/AEXYR Desktop.app` | `~/Library/Application Support/com.axonstellar.aexyr.desktop/` |

The workspace directory contains the local VM disk image, remote instance profiles, cached AEXYR platform layers, and logs. On uninstall, only the application binaries directory is removed. To fully reset Desktop including all workspace data, delete the workspace directory manually.

---

## Configuration

### AI providers

AEXYR AI provider configuration is managed inside the AEXYR interface, not by Desktop. Log in to any instance and visit Settings to add API keys for OpenRouter, OpenAI, Anthropic, Groq, Mistral, Google, or other supported providers. API keys are stored inside the AEXYR instance workspace and never leave it.

### Remote instance profiles

Remote instance profiles (display name, URL) are stored in the Desktop workspace directory. They are not synchronized across installations. Each remote address is validated on save; stored profiles are not re-validated on every launch.

### Local VM settings

| Setting | Default | Range |
|---|---|---|
| vCPUs | 2 | 2–32, subject to host limits |
| RAM | 4 GiB | 4–64 GiB, subject to available memory |
| Workspace disk | 16 GiB | Fixed |
| AEXYR image version | pinned release | manual override not currently exposed |

Save your changes and restart My Computer to apply them. The disk cannot be resized in this release.

---

## Updates

### Desktop updates

Download the [latest installer](https://github.com/axonstellar/aexyr-desktop/releases/latest). Stop My Computer, quit Desktop, and back up your workspace. Upgrade without uninstalling. On macOS, move the old `ÆXYR Desktop.app` out of Applications before copying `AEXYR Desktop.app`. Never run both against the same workspace.

### AEXYR platform updates

**Private VM Settings → Platform Image → Check now** compares registry metadata with the pinned image for your architecture. Checking does not download a replacement or migrate your workspace.

### Workspace preservation

Desktop reuses your workspace across normal restarts and upgrades. Keep a separate backup of irreplaceable data.

---

## Licensing

### ÆXYR Desktop

ÆXYR Desktop is proprietary software, published by AxonStellar LLC and distributed free of charge for any use. See [LICENSE](LICENSE) for the summary and [EULA.md](EULA.md) for the full End User License Agreement.

You may download, install, and use ÆXYR Desktop under the terms of the EULA for personal, commercial, educational, and non-profit purposes. Unmodified redistribution (such as mirrors, package repositories, and enterprise internal distribution) is permitted. Modification, repackaging, and redistribution of modified copies require prior written permission.

The ÆXYR and ÆXYR Desktop names, Æ ligature artwork, aexyr-avatar illustration, and AxonStellar name and marks are trademarks of AxonStellar LLC.

### AEXYR AI platform instances

The AEXYR AI platform image that Desktop downloads and manages is a separate, commercial product published by AxonStellar LLC under its own proprietary license.

Every AEXYR instance includes a **10-day free trial** with full, unrestricted access. No credit card required, no feature gates. After the trial, continued use of that instance requires a purchased AEXYR license. A one-time payment of $49.99 grants a permanent AEXYR license.

The trial and license apply to the AEXYR instance, not to Desktop. Desktop remains free regardless of AEXYR license state.

See [github.com/axonstellar/AEXYR](https://github.com/axonstellar/AEXYR) for the AEXYR platform license terms.

### Third-party components

Desktop incorporates open-source components and platform-native APIs. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for attribution and applicable licenses.

---

## Support

- **Issues:** [GitHub Issues](https://github.com/axonstellar/aexyr-desktop/issues)
- **Source:** [github.com/axonstellar/aexyr-desktop](https://github.com/axonstellar/aexyr-desktop)
- **AEXYR platform:** [github.com/axonstellar/AEXYR](https://github.com/axonstellar/AEXYR)
- **Email:** contact@axonstellar.com

---

<div align="center">

*Synaptic grid synced. All nodes online. Traffic is flowing.* 🚀

**[Download ÆXYR Desktop →](https://github.com/axonstellar/aexyr-desktop/releases/latest)**

</div>
