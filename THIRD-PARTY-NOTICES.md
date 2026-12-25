# Third-Party Software Notices

XYR Desktop is MIT-licensed and incorporates open-source components and
platform-native APIs. This document provides attribution for all meaningful
third-party software used in the Desktop application and its managed runtime.

AEXYR Desktop as a whole is distributed under the MIT License — see
[LICENSE](LICENSE). Individual components below retain their own licenses.

---

## Rust runtime and framework

| Component | License | URL |
|---|---|---|
| Rust standard library | Apache-2.0 OR MIT | https://www.rust-lang.org |
| Tauri v2 | Apache-2.0 OR MIT | https://tauri.app |
| tauri-build | Apache-2.0 OR MIT | https://github.com/tauri-apps/tauri |
| serde, serde_json | Apache-2.0 OR MIT | https://serde.rs |
| sha2 | Apache-2.0 OR MIT | https://github.com/RustCrypto/hashes |
| url | Apache-2.0 OR MIT | https://github.com/servo/rust-url |
| reqwest | Apache-2.0 OR MIT | https://github.com/seanmonstar/reqwest |
| rustls | Apache-2.0 OR ISC OR MIT | https://github.com/rustls/rustls |
| dom_query | MIT | https://github.com/niklak/dom_query |

Full transitive dependency manifests are preserved in each platform's
`Cargo.lock` file in the source tree.

## Platform-specific native integration

| Component | Platform | License | URL |
|---|---|---|---|
| windows-sys | Windows | Apache-2.0 OR MIT | https://github.com/microsoft/windows-rs |
| gtk-rs (gtk, gio, glib) | Linux | MIT | https://gtk-rs.org |
| webkit2gtk-rs | Linux | MIT | https://github.com/tauri-apps/webkit2gtk-rs |
| Swift runtime | macOS | Apache-2.0 | https://www.swift.org |

## Virtualization backends

The local VM ("My Computer") uses platform-native virtualization. ÆXYR
Desktop integrates with these components but does not redistribute their
source code; they are provided by the host operating system or downloaded
on first use.

| Component | Platform | License | URL |
|---|---|---|---|
| Apple Virtualization.framework | macOS Apple Silicon | Apple SDK | https://developer.apple.com/documentation/virtualization |
| Firecracker | Linux | Apache-2.0 | https://github.com/firecracker-microvm/firecracker |
| QEMU | Windows | GPL-2.0-or-later | https://www.qemu.org |
| Microsoft Hypervisor Platform (WHPX) | Windows | Windows SDK | https://learn.microsoft.com/virtualization/api/ |
| KVM (Linux kernel module) | Linux | GPL-2.0 | https://www.kernel.org |

## WebView renderers

XYR Desktop embeds the platform-native webview on each operating system.

| Component | Platform | License | URL |
|---|---|---|---|
| WKWebView (WebKit) | macOS | BSD-2-Clause / LGPL-2.1 | https://webkit.org |
| WebKitGTK | Linux | LGPL-2.0-or-later | https://webkitgtk.org |
| Microsoft Edge WebView2 | Windows | Microsoft software | https://developer.microsoft.com/microsoft-edge/webview2/ |

## Container runtime and OCI tooling

The local VM extracts and runs an OCI image using standard container tooling
distributed under permissive licenses.

| Component | License | URL |
|---|---|---|
| runc | Apache-2.0 | https://github.com/opencontainers/runc |
| containerd (static derivation used for offline extraction) | Apache-2.0 | https://containerd.io |
| OCI Image Specification | Apache-2.0 | https://github.com/opencontainers/image-spec |
| OCI Runtime Specification | Apache-2.0 | https://github.com/opencontainers/runtime-spec |

## Installer frameworks

| Component | Platform | License | URL |
|---|---|---|---|
| NSIS (Nullsoft Scriptable Install System) | Windows | zlib | https://nsis.sourceforge.io |
| `dpkg` / Debian packaging tools | Linux | GPL-2.0-or-later | https://www.debian.org |
| Apple `pkgbuild` / `hdiutil` | macOS | Apple SDK | https://developer.apple.com |

## Guest operating system

The local VM boots a Linux guest derived from publicly available sources.

| Component | License | URL |
|---|---|---|
| Linux kernel | GPL-2.0 | https://www.kernel.org |
| GNU C Library (glibc) | LGPL-2.1-or-later | https://www.gnu.org/software/libc/ |
| Standard GNU userland | GPL-2.0-or-later / LGPL | https://www.gnu.org |

## AEXYR AI Platform (managed, not redistributed)

The AEXYR AI platform image that Desktop downloads and manages is a separate,
commercial product published by AxonStellar LLC. Desktop pulls an immutable,
pinned release of this image from the public GitHub Container Registry on
first use. ÆXYR Desktop does not include, embed, or redistribute the AEXYR
platform image or its source code.

See https://github.com/axonstellar/AEXYR for the AEXYR platform license.

## Branding and assets

The ÆXYR name, ÆXYR Desktop name, Æ ligature artwork, aexyr-avatar
illustration, and AxonStellar name and marks are trademarks of
AxonStellar LLC. The MIT license covering this repository does not grant
trademark rights. Forks must not represent themselves as ÆXYR Desktop or
AxonStellar products.

## License text availability

Full license texts for all components listed above are available through
each project's upstream repository. Many of these licenses require that
their full text accompany redistributions of the licensed software — if you
distribute binaries built from this repository that include any GPL or
LGPL components statically linked, you must comply with those licenses
separately.

## Reporting omissions

If you identify a third-party component that should be listed here but is
missing, please open an issue at
https://github.com/axonstellar/aexyr-desktop/issues
