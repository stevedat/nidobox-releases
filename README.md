<p align="center">
  <img src="assets/OG-Banner-1200x630.png" alt="NidoBox — Turn any iPad or tablet into a wireless touch display (macOS, Windows & Linux)" width="100%" />
</p>

<p align="center">
  <strong>English</strong> · <a href="docs/README.vi.md">Tiếng Việt</a> · <a href="docs/README.ja.md">日本語</a> · <a href="docs/README.ko.md">한국어</a> · <a href="docs/README.zh.md">简体中文</a> · <a href="docs/README.th.md">ไทย</a> · <a href="docs/README.id.md">Indonesia</a> · <a href="docs/README.de.md">Deutsch</a> · <a href="docs/README.es.md">Español</a> · <a href="docs/README.it.md">Italiano</a> · <a href="docs/README.pt.md">Português</a>
</p>

# NidoBox — Wireless iPad/Tablet Touch Display, NidoDrop LAN, Cross-OS KVM & Native Utility Suite (macOS, Windows & Linux)

[![Latest Release](https://img.shields.io/github/v/release/stevedat/nidobox-releases?style=flat-square&label=Release&color=10b981)](https://github.com/stevedat/nidobox-releases/releases/latest)
[![macOS arm64 & x64](https://img.shields.io/badge/macOS_13%2B-arm64_%26_x64-38bdf8?style=flat-square&logo=apple)](https://github.com/stevedat/nidobox-releases/releases/latest)
[![Windows x64 & ARM64](https://img.shields.io/badge/Windows_10%2F11-x64_%26_ARM64-0078D4?style=flat-square&logo=windows)](https://github.com/stevedat/nidobox-releases/releases/latest)
[![Microsoft Store 7-Day Trial](https://img.shields.io/badge/Microsoft_Store-7--Day_Free_Trial-0ea5e9?style=flat-square&logo=microsoft)](https://apps.microsoft.com/detail/9PM024CLQ2W8)
[![Linux x86_64 & ARM64](https://img.shields.io/badge/Linux-APT_%7C_deb_%7C_rpm_%7C_arch_%7C_flatpak-f97316?style=flat-square&logo=linux)](https://github.com/stevedat/nidobox-releases/releases/latest)
[![Website](https://img.shields.io/badge/Website-tools.nido--holdings.com-6366f1?style=flat-square)](https://tools.nido-holdings.com)

**NidoBox** turns any **iPad, Android tablet, phone, or Smart TV browser** into a **wireless touch display** (zero app, zero cables, remote Touch-Back + Apple Silicon virtual 2nd screen) — packed inside a fast native desktop suite for **macOS 13.0+** (SwiftUI), **Windows 10/11** (Rust + Tauri 2.0 + WebGPU), and **Linux** (GTK4/Libadwaita + static Rust).

## Downloads

| Platform & Silicon | Installer (`v1.5.31`) | Included Capabilities |
| :--- | :--- | :--- |
| **macOS Apple Silicon (`arm64`)** · M1–M4 | [**NidoBox-mac-arm64.dmg**](https://github.com/stevedat/nidobox-releases/releases/latest/download/NidoBox-mac-arm64.dmg) | Full Mac Suite: iPad Screen Share + Virtual 2nd Display + Touch-Back, NidoKVM, NTFS R/W, Capture + OCR, Record, Archive, Cleaner, Shelf (`5.1 MB`) |
| **macOS Intel (`x86_64`)** | [**NidoBox-mac-x64.dmg**](https://github.com/stevedat/nidobox-releases/releases/latest/download/NidoBox-mac-x64.dmg) | Mac Core Edition: NTFS R/W, S.M.A.R.T. Health, NidoDrop LAN (`3.8 MB`) |
| **Windows 10/11 x64 (`x86_64`)** · Intel & AMD | [**NidoBox-win-x64.exe**](https://github.com/stevedat/nidobox-releases/releases/latest/download/NidoBox-win-x64.exe) · [**MS Store (7-Day Trial)**](https://apps.microsoft.com/detail/9PM024CLQ2W8) | Windows x64 Native: iPad/Tablet Screen Share + Touch-Back, NidoKVM, Capture Studio (WebGPU + OCR), Screen Record + Video Studio, Batch Image, Archive (`4.1 MB`) |
| **Windows 11 ARM64 (`aarch64`)** · Snapdragon X | [**NidoBox-win-arm64.exe**](https://github.com/stevedat/nidobox-releases/releases/latest/download/NidoBox-win-arm64.exe) | Windows ARM64 Native (Snapdragon X / Copilot+): Full Windows Suite with Touch-Back Screen Share, zero emulation (`3.7 MB`) |
| **Linux x86_64 (`amd64`)** · Debian/Ubuntu/Fedora/Arch | [**.deb**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox_1.5.31_amd64.deb) · [**.rpm**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.31-1.x86_64.rpm) · [**.pkg.tar.zst**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.31-1-x86_64.pkg.tar.zst) · [**.tar.gz**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.31-linux-x86_64.tar.gz) | Linux x86_64 (Debian/Ubuntu, Fedora/openSUSE, Arch, Portable): GTK4 + Static Rust, iPad/Browser Screen Share + Touch-Back, NidoKVM (Wayland/X11), Capture + OCR, Screen Record + Video Studio, NidoImage, NidoArchive, NTFS Repair |
| **Linux ARM64 (`aarch64`)** · Ubuntu-Nido/RPi/ARM | [**.deb**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox_1.5.31_arm64.deb) · [**.rpm**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.31-1.aarch64.rpm) · [**.pkg.tar.zst**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.31-1-aarch64.pkg.tar.zst) · [**.tar.gz**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.31-linux-aarch64.tar.gz) | Linux ARM64 (Apple VM, Raspberry Pi, ARM Laptops): Native aarch64 static Rust + GTK4 suite |

### Homebrew (macOS)

```bash
brew install --cask stevedat/tap/nidobox
```

### Linux APT Repository (Debian 12+ / Ubuntu 22.04+ / 24.04+ · `amd64` & `arm64`)

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://ubuntu-nido-apt.pages.dev/ubuntu-nido.asc | sudo tee /etc/apt/keyrings/ubuntu-nido.asc >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/ubuntu-nido.asc] https://ubuntu-nido-apt.pages.dev noble main" | sudo tee /etc/apt/sources.list.d/nidobox.list >/dev/null
sudo apt update && sudo apt install -y nidobox
```

## Core Capabilities

- **Wireless iPad & Tablet Touch Display (`macOS, Windows & Linux`):** Cast your full screen, single window, or Apple Silicon **virtual 2nd display** straight to Safari/Chrome via QR + 4-digit PIN with **zero receiver app** — enable **Remote Touch-Back** to tap, scroll, use a virtual trackpad, and type back into Windows, macOS Direct, or Linux over local Wi-Fi.
- **Cross-OS NidoKVM & NidoDrop LAN (`macOS arm64, Windows & Linux`):** Share one mouse, keyboard, and 2-way clipboard across macOS, Windows, and Linux (Wayland & X11) at ~1.4 ms LAN latency with smart `Cmd ↔ Ctrl` mapping, plus high-speed QR file streaming.
- **Kextless NTFS Read/Write (`macOS arm64 & x86_64`):** User-space NTFS mount in `/Volumes` via native Apple `FSKit` (`macOS 15.4+`) or optional user-installed system FUSE-T (zero FUSE-T bundled), with S.M.A.R.T. health and sleep/wake safe flush.
- **Mac Studio Suite (`macOS arm64`):** Archive (`.zip`/`.7z`/`.rar`/`.iso`), Disk Cleaner, Batch Media Converter, Smart Screenshot Markup (Cinema Spotlight, Redact, Curved Callouts, AI Auto-Shield, on-demand OCR), Quick Record Studio (Filmstrip Trimmer, MP4/GIF/.SRT), Window Snap, and Drop Shelf.
- **Windows & Linux Native Editions (`x64 & ARM64`) + Ultra-Low RAM Engine:** ~3 MB Rust + WebGPU Windows app and GTK4/Libadwaita + static musl Linux suite with Kiri-inspired memory management: tray WebView2 teardown (~0 MB UI RAM when closed), compressed Capture Studio undo, 60s idle buffer sleep, and RAM-adaptive batch image workers.
- **NidoDisplay Control, NidoClipboard Pro, Responsive NidoDrop Web & Opt-Out Zero-PII Analytics:** Hardware DDC/CI monitor brightness/volume/input + HiDPI/Keep Awake (`macOS arm64`), clean-room Paste Stack + HEX color swatches + secret masking + on-demand Vision OCR + `⇧⌘V` Quick Drawer (`macOS`), redesigned NidoDrop Mobile/iPad receiver with 7-product Nido Ecosystem Hub & automatic 11-language host sync (`macOS, Windows & Linux`), plus an opt-out analytics toggle in Settings.
- **v1.5.28 — Virtual Notch Drop Shelf (`macOS & Linux/NidoOS`), Full LocalSend v2.1 TLS Interop & Hardened Linux CLI/GUI (`macOS, Windows & Linux`):** Brings macOS-style **Virtual Notch Drop Shelf** to Linux & NidoOS (flush top-edge transparent `22px` bezel, drag-to-top-center auto-peek with Optical Teal drag glow, multi-file **Drag All** handle, **Stealth** hide-when-empty mode, hover-leave auto-hide, and global `Ctrl+Shift+D`), full **LocalSend v2.1** encrypted TLS discovery and bidirectional file/text transfer across macOS, Windows (native Schannel TLS), and Linux/NidoOS (`nidobox drop localsend start --https` background CLI fixed on compiled Cython `.abi3.so`, random 6-digit PINs, GUI transfer toasts + automatic `401` PIN dialog, UFW `53317` LAN rules in `nido-desktop-settings 0.2.96`, and classroom/exam policy enforcement), plus Optical Liquid Glass & `Ctrl+K` Command Palette across all three platforms.
- **v1.5.29 — Airbnb Clean UI, Adaptive Setup Card & 9 Lazy-Loaded Windows Languages (`macOS, Windows & Linux`):** Refines all three platforms to a calm **90% neutral / 10% brand** Airbnb Clean palette with improved WCAG contrast, adds a compact non-blocking **Adaptive Setup Card** at the top of NidoDrop (optional, dismissible, auto-hiding, 100% local · never uses your camera), polishes technical jargon into plain end-user EN/VI copy, upgrades Windows secondary locales (`JA, KO, ZH-Hans, TH, ID, DE, IT, ES, PT`) to **238/638 keys** via lazy dynamic imports (initial JS stays `< 75 kB` gzip), and adds an automated `check-i18n.mjs` gate.
- **v1.5.30 — Full 11-Language Cross-Platform Parity (`macOS, Windows & Linux`):** Synchronizes all 11 languages (`EN, VI, TH, JA, KO, ZH-Hans, ID, DE, IT, ES, PT`) across macOS (**706 keys** × 9 tables + dynamic Setup Card/Drives rules), Windows (**238/638** lazy TS packs), and Linux/Ubuntu (**343/545 = 62.9%** lazy JSON packs under `usr/lib/nidobox/locales/` across `.deb`, `.rpm`, `.pkg.tar.zst`, `.tar.gz`, AUR & Flatpak with 11-language Settings selector), backed by the unified `scripts/check-all-i18n.py` gate.
- **v1.5.31 — 0 MiB Idle Linux/NidoOS RAM, On-Demand Ollama AI & Cross-Platform Refinements (`macOS, Windows & Linux`):** Reclaims idle Linux GTK4 Drop Shelf memory back to **0 MiB PSS** after 15s, yields immediately when `nido-shell` owns the top bar, supports NidoOS `nidoai-gateway 0.2.26` on-demand Ollama & sleeping socket activation without false wakes (90s cold-wake timeout), adds an opt-in background clipboard toggle across all 11 languages, strips 9 AI/account secret env vars from child processes, pins active Windows Direct update cards above the fold, and refines optional `FUSE-T` NTFS guidance on macOS.

## Interface

<p align="center">
  <img src="assets/demo-ipad-touch-cast.gif" alt="NidoBox Wireless iPad & Tablet Screen Share with Remote Touch-Back Demo" width="100%" />
</p>

| Wireless Screen Cast & iPad Touch-Back | NTFS Read/Write & Drop Shelf HUD |
| :---: | :---: |
| <img src="assets/screenshots/02_nidodrop_lan_qr.png" width="100%" alt="NidoBox Wireless Screen Cast and iPad Touch-Back" /> | <img src="assets/screenshots/01_ntfs_drives_rw.png" width="100%" alt="NidoBox NTFS Read/Write & Drop Shelf" /> |
| **Smart Screenshot Markup & Auto-Shield** | **Quick Record Studio & Video Trimmer** |
| <img src="assets/screenshots/05_smart_capture_markup.png" width="100%" alt="NidoBox Smart Capture Markup" /> | <img src="assets/screenshots/06_quick_record_studio.png" width="100%" alt="NidoBox Quick Record Studio" /> |
| **Auto-Updater & System Settings** | **Batch Media, Archive & Companion Apps** |
| <img src="assets/screenshots/03_settings_updater_helper.png" width="100%" alt="NidoBox Settings & Updater" /> | <img src="assets/screenshots/04_vielotus_ecosystem.png" width="100%" alt="NidoBox Studio & Ecosystem" /> |

## Architecture

<p align="center">
  <img src="assets/nidobox-architecture.svg" alt="NidoBox Architecture" width="100%" />
</p>

## Verify Checksums

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt
# Windows PowerShell
Get-FileHash .\NidoBox-win-*.exe -Algorithm SHA256
```
