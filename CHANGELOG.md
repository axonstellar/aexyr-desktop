# Changelog

All notable user-facing changes to ÆXYR Desktop. Internal engineering history
is tracked separately in the project's local documentation.

This changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.3.0.1] — 2026-12-26

### Changed
- **License correction.** The repository LICENSE has been changed from MIT to a
  proprietary free-to-use license, documented in the new `EULA.md`. ÆXYR
  Desktop is proprietary software distributed free of charge; the source code is
  not published, and contributions through source-code pull requests are not
  accepted. The prior MIT LICENSE was inaccurate because this repository has
  never contained the ÆXYR Desktop source code.
- **README.md** rewritten to accurately describe ÆXYR Desktop as
  proprietary free-to-use software. References to "open source" and
  "MIT-licensed" have been corrected.

### Added
- **`EULA.md`** — the full End User License Agreement governing download,
  installation, and use of the ÆXYR Desktop binaries. Grants free use for
  personal, commercial, educational, and non-profit purposes; permits unmodified
  redistribution; preserves AxonStellar's right to release future versions under
  different terms; no retroactive paywall on already-released free versions.

### Unchanged
- The ÆXYR Desktop v0.3.0 binary installers published in the v0.3.0 GitHub
  Release remain free to use under the terms of the new EULA. No retroactive
  fee, no feature loss, no activation change.
- `THIRD-PARTY-NOTICES.md` is unchanged and continues to credit the open-source
  third-party components incorporated in ÆXYR Desktop.
- The AEXYR AI platform image at `ghcr.io/axonstellar/aexyr` continues under its
  own separate commercial license with its 10-day free trial.

### Rationale
AxonStellar reviewed the licensing arrangement and determined that MIT, which
grants recipients the right to "use, copy, modify, merge, publish, distribute,
sublicense, and sell copies of the Software," cannot meaningfully apply to a
repository that contains only documentation and brand assets — the Software
itself is distributed only as compiled installers. This correction aligns the
published license with what has in practice been a proprietary free-to-use
distribution from the outset.

---

## [0.3.0] — 2026-12-25

### Added
- **Native desktop application** for Windows AMD64, Linux AMD64, Linux ARM64,
  and macOS Apple Silicon.
- **My Computer** — a private local virtual machine that provisions and runs the
  AEXYR AI platform on your own hardware without requiring user-managed Docker.
  Uses platform-native virtualization: Apple Virtualization.framework on macOS,
  Firecracker + KVM on Linux, QEMU + Microsoft Hypervisor Platform on Windows.
- **Remote instance management** — connect to AEXYR instances on your local
  network (private IPv4 HTTP) or on the public internet (HTTPS). Multiple remote
  instances supported side-by-side.
- **Login-page validation** for remote instances. Anonymous HTML title check
  confirms the target serves a genuine AEXYR login page before saving a profile.
  Prevents accidental connection to unrelated websites.
- **Persistent workspace** survives Desktop updates, restarts, and VM runtime
  replacement. Workspace is stored in a dedicated per-user directory and is
  never touched by installer or uninstaller.
- **Authenticated private communication** between the Desktop host process and
  the local VM over a VirtIO console channel with per-boot HMAC authentication.
- **Native installers**: NSIS guided installer for Windows, `.deb` packages for
  Linux, signed DMG for macOS.
- **ÆXYR brand** applied throughout window title, installer, uninstaller,
  system launcher entries, and Windows Programs and Features.

### Changed
- Project unified under the single release version `0.3.0` across all four
  reference platforms.

### Security
- Guest execution isolated from the host OS. Agent-generated code runs inside
  the managed virtual machine, not on the host.
- Workspace storage separated from application binaries. Uninstall removes
  application files only; workspace is preserved.
- All in-session remote-instance verification state cleared when the Desktop
  process exits.

### Known limitations
- Installers are not yet commercially code-signed. Windows SmartScreen and
  macOS Gatekeeper may show "Unknown publisher" warnings. Commercial signing
  is planned for a future release.
- Local VM first-run requires an active internet connection to download the
  AEXYR platform image (approximately 2.97 GB) and roughly 20 GiB of free
  disk space for the persistent workspace.
- AEXYR platform instances (local and remote) are subject to the AEXYR 10-day
  free trial and commercial licensing. Desktop itself remains free regardless
  of AEXYR instance license state.

---

## Earlier versions

Pre-release versions `0.1.x` and `0.2.x` were internal engineering milestones
covering runtime provisioning across the four reference hardware platforms,
two-generation persistence validation, native shell development, and installer
packaging. Those versions were not publicly distributed.

The first publicly distributed release is `0.3.0`.
