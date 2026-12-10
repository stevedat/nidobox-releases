# Open-Source & Third-Party Notices — NidoBox

**Web version:** https://stevedat.github.io/nidobox-releases/third-party-notices.html

All proprietary components of NidoBox authored by **NIDO HOLDINGS NEXT GENERATION COMPANY LIMITED** are licensed exclusively under [LICENSE](LICENSE) and [TERMS.md](TERMS.md) (All Rights Reserved). Separate third-party open-source or optional system components used per platform are listed below:

---

## 1. Apple Mac App Store Edition (`com.nido.box.mas`)

Compiled in native Swift 6 against official Apple macOS system frameworks (`SwiftUI`, `AppKit`, `ScreenCaptureKit`, `Vision`, `Speech`, `AVFoundation`, `Network`, `DiskArbitration`, and optional Apple `FSKit` on macOS 15.4+) and dynamically linked to macOS system `libarchive` (BSD 2-Clause License, Copyright © Tim Kientzle and contributors). **Zero GPL, UnRAR, or FUSE-T binaries are bundled** (`ITSAppUsesNonExemptEncryption = false`).

## 2. Windows 10/11 Edition (`com.nido.box`)

- **Tauri v2, wry, tao** — MIT OR Apache-2.0 (`https://github.com/tauri-apps/tauri`)
- **React & React DOM** — MIT License (`https://github.com/facebook/react`)
- **Rust crates (`tokio`, `image`, `zip`, `sevenz-rust`, `tar`, `flate2`, `qrcode`, `arboard`, `serde`, `windows-rs`, `sysinfo`, `rayon`)** — MIT / Apache-2.0 (`https://crates.io`)
- **RARLAB UnRAR Source Code (v7.3.2)** — **Freeware License** (non-OSI proprietary source freeware, Copyright © Alexander L. Roshal, `https://www.rarlab.com/rar_add.htm`), statically integrated strictly for inspecting and extracting `.rar` archives (no RAR creation). Full verbatim license text is bundled in `licenses/LICENSE-UNRAR-RARLAB.txt` (NSIS) / `Licenses/LICENSE-UNRAR-RARLAB.txt` (MSIX):
  > UnRAR source code may be used in any software to handle RAR archives without limitations free of charge, but cannot be used to develop RAR (WinRAR) compatible archiver and to re-create RAR compression algorithm, which is proprietary. Distribution of modified UnRAR source code in separate form or as a part of other software is permitted, provided that full text of this paragraph, starting from "UnRAR source code" words, is included in license, or in documentation if license is not available, and in source code comments of resulting package.
- **Zero GPL or FUSE-T binaries are bundled.**

## 3. Direct macOS Installer Edition Only (`.dmg` outside Mac App Store)

- Dynamically links macOS system `libarchive` (BSD 2-Clause License). **Zero UnRAR code or binaries are bundled on macOS.**
- **Tuxera NTFS-3G (`ntfs-3g`, `ntfsfix`, `ntfslabel`, `mkntfs`)** — GNU General Public License v2 or later (**GPLv2+**), executed strictly as unmodified separate command-line processes (`https://github.com/tuxera/ntfs-3g`). The verbatim GNU GPLv2 license text (`COPYING-GPLv2-NTFS3G.txt`) and a 3-year Written Offer (`WRITTEN-OFFER-NTFS3G.txt`) for corresponding source code are bundled inside `NidoBox.app/Contents/Resources/Licenses/`.
- **Optional User-Installed System FUSE Layer (`macOS 13–15.3`):** NidoBox does **not** bundle or distribute FUSE-T (`go-nfsv4`, `libfuse-t.dylib`). On macOS versions prior to Apple `FSKit` (macOS 15.4+), users may optionally install FUSE-T independently from its upstream release (`https://github.com/macos-fuse-t/fuse-t`) under its own upstream license terms.
- **Crisp & FreeDisplay Display Control Adaptation (Direct Apple Silicon only):** Portions of NidoBox's external display DDC/CI (`IOAVService`) and HiDPI override workflow are adapted from [Crisp](https://github.com/didriksg/Crisp) (Copyright © 2026 Didrik Galteland) and [FreeDisplay](https://github.com/huberdf/FreeDisplay) (Copyright © huberdf and contributors) under the **MIT License**. Verbatim MIT license notices are bundled in `NidoBox.app/Contents/Resources/Licenses/LICENSE-MIT-CRISP.txt`.

## 4. Linux Multi-Distro Edition (`com.nidoholdings.NidoBox`)

- **Static Rust Engine (`nidobox-engine` / `nidobox-core`)** — Built with MIT / Apache-2.0 Rust crates and `musl` libc (MIT).
- **RARLAB UnRAR Source Code (v7.3.2)** — **Freeware License** (non-OSI proprietary source freeware, Copyright © Alexander L. Roshal, `https://www.rarlab.com/rar_add.htm`), statically compiled into `nidobox-engine` strictly for reading and extracting `.rar` archives (no RAR compression). Full verbatim license text is installed at `/usr/share/licenses/nidobox/LICENSE-UNRAR-RARLAB.txt` and `/usr/share/doc/nidobox/LICENSE-UNRAR-RARLAB.txt`:
  > UnRAR source code may be used in any software to handle RAR archives without limitations free of charge, but cannot be used to develop RAR (WinRAR) compatible archiver and to re-create RAR compression algorithm, which is proprietary. Distribution of modified UnRAR source code in separate form or as a part of other software is permitted, provided that full text of this paragraph, starting from "UnRAR source code" words, is included in license, or in documentation if license is not available, and in source code comments of resulting package.
- **GTK4, Libadwaita, PyGObject, Pango** — GNU LGPLv2.1+ (provided dynamically by your Linux distribution).
- **Tesseract OCR & `ntfs-3g` (optional system packages)** — Apache-2.0 and GPLv2+, invoked strictly as external system commands only when installed by the user.
