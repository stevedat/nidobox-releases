<p align="center">
  <img src="../assets/OG-Banner-1200x630.png" alt="NidoBox — Turn any iPad or tablet into a wireless touch display (macOS, Windows & Linux)" width="100%" />
</p>

<p align="center">
  <a href="../README.md">English</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.zh.md">简体中文</a> · <a href="README.th.md">ไทย</a> · <a href="README.id.md">Indonesia</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <strong>Italiano</strong> · <a href="README.pt.md">Português</a>
</p>

# NidoBox — Lettura/Scrittura NTFS, NidoDrop LAN e Suite Desktop Nativa (macOS & Windows)

[![Latest Release](https://img.shields.io/github/v/release/stevedat/nidobox-releases?style=flat-square&label=Release&color=10b981)](https://github.com/stevedat/nidobox-releases/releases/latest)
[![macOS arm64 & x64](https://img.shields.io/badge/macOS_13%2B-arm64_%26_x64-38bdf8?style=flat-square&logo=apple)](https://github.com/stevedat/nidobox-releases/releases/latest)
[![Windows x64 & ARM64](https://img.shields.io/badge/Windows_10%2F11-x64_%26_ARM64-0078D4?style=flat-square&logo=windows)](https://github.com/stevedat/nidobox-releases/releases/latest)
[![Microsoft Store 7-Day Trial](https://img.shields.io/badge/Microsoft_Store-7--Day_Free_Trial-0ea5e9?style=flat-square&logo=microsoft)](https://apps.microsoft.com/detail/9PM024CLQ2W8)
[![Linux x86_64 & ARM64](https://img.shields.io/badge/Linux-APT_%7C_deb_%7C_rpm_%7C_arch_%7C_flatpak-f97316?style=flat-square&logo=linux)](https://github.com/stevedat/nidobox-releases/releases/latest)
[![Website](https://img.shields.io/badge/Website-tools.nido--holdings.com-6366f1?style=flat-square)](https://tools.nido-holdings.com)

**NidoBox** è una suite nativa per **macOS 13.0+** (SwiftUI) e **Windows 10/11** (Rust + Tauri 2.0 + WebGPU) distribuita in pacchetti dedicati per singola architettura.

## Download

| Piattaforma e Architettura | Installer (`v1.5.18`) | Funzionalità |
| :--- | :--- | :--- |
| **macOS Apple Silicon (`arm64`)** · M1–M4 | [**NidoBox-mac-arm64.dmg**](https://github.com/stevedat/nidobox-releases/releases/latest/download/NidoBox-mac-arm64.dmg) | Mac Suite Completa: NTFS L/S, NidoDrop LAN, Archivi, Cleaner, Media, Capture + OCR, Snap (`4.6 MB`) |
| **macOS Intel (`x86_64`)** | [**NidoBox-mac-x64.dmg**](https://github.com/stevedat/nidobox-releases/releases/latest/download/NidoBox-mac-x64.dmg) | Mac Edizione Core: NTFS L/S, S.M.A.R.T., NidoDrop LAN (`3.4 MB`) |
| **Windows 10/11 x64 (`x86_64`)** · Intel & AMD | [**NidoBox-win-x64.exe**](https://github.com/stevedat/nidobox-releases/releases/latest/download/NidoBox-win-x64.exe) · [**MS Store (7-Day Trial)**](https://apps.microsoft.com/detail/9PM024CLQ2W8) | Windows x64 Nativo: Capture Studio (WebGPU + OCR), NidoDrop LAN, Convertitore Immagini, Archivi, Avvio Automatico (`3.8 MB`) |
| **Windows 11 ARM64 (`aarch64`)** · Snapdragon X | [**NidoBox-win-arm64.exe**](https://github.com/stevedat/nidobox-releases/releases/latest/download/NidoBox-win-arm64.exe) | Windows ARM64 Nativo (Snapdragon X / Copilot+): Suite Windows completa senza emulazione (`3.3 MB`) |
| **Linux x86_64 (`amd64`)** · Debian/Ubuntu/Fedora/Arch | [**.deb**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox_1.5.18_amd64.deb) · [**.rpm**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.18-1.x86_64.rpm) · [**.pkg.tar.zst**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.18-1-x86_64.pkg.tar.zst) · [**.tar.gz**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.18-linux-x86_64.tar.gz) | Linux x86_64 (Debian/Ubuntu, Fedora/openSUSE, Arch, Portable): GTK4 + Static Rust, iPad/Browser Screen Share + Touch-Back, NidoKVM (Wayland/X11), Capture + OCR, Screen Record + Video Studio, NidoImage, NidoArchive, NTFS Repair |
| **Linux ARM64 (`aarch64`)** · Ubuntu-Nido/RPi/ARM | [**.deb**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox_1.5.18_arm64.deb) · [**.rpm**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.18-1.aarch64.rpm) · [**.pkg.tar.zst**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.18-1-aarch64.pkg.tar.zst) · [**.tar.gz**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.18-linux-aarch64.tar.gz) | Linux ARM64 (Apple VM, Raspberry Pi, ARM Laptops): Native aarch64 static Rust + GTK4 suite |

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

## Funzioni Principali

- **NTFS Lettura/Scrittura senza Kext (`macOS arm64 & x86_64`):** Mount in `/Volumes` senza disattivare SIP e diagnostica S.M.A.R.T.
- **NidoDrop LAN Veloce (`macOS & Windows`):** Trasferimento file e appunti su Wi-Fi locale tramite QR + PIN a 4 cifre.
- **Mac Studio Suite (`macOS arm64`):** Archivi, Disk Cleaner, Convertitore Media, Capture + OCR su richiesta, Quick Record Studio e Window Snap.
- **Edizione Windows Nativa (`win-x64 & win-arm64`):** Leggera (~3 MB) in Rust + WebGPU con Capture Studio, note Callout curve, Auto-Shield, OCR su richiesta, conversione batch parallela e avvio in system tray.

## Interfaccia

<p align="center">
  <img src="../assets/demo-ipad-touch-cast.gif" alt="NidoBox Wireless iPad & Tablet Screen Share with Remote Touch-Back Demo" width="100%" />
</p>

| Wireless Screen Cast & iPad Touch-Back | NTFS Read/Write & Drop Shelf HUD |
| :---: | :---: |
| <img src="../assets/screenshots/02_nidodrop_lan_qr.png" width="100%" alt="NidoBox Wireless Screen Cast and iPad Touch-Back" /> | <img src="../assets/screenshots/01_ntfs_drives_rw.png" width="100%" alt="NidoBox NTFS Read/Write & Drop Shelf" /> |
| **Smart Screenshot Markup & Auto-Shield** | **Quick Record Studio & Video Trimmer** |
| <img src="../assets/screenshots/05_smart_capture_markup.png" width="100%" alt="NidoBox Smart Capture Markup" /> | <img src="../assets/screenshots/06_quick_record_studio.png" width="100%" alt="NidoBox Quick Record Studio" /> |
| **Auto-Updater & System Settings** | **Batch Media, Archive & Companion Apps** |
| <img src="../assets/screenshots/03_settings_updater_helper.png" width="100%" alt="NidoBox Settings & Updater" /> | <img src="../assets/screenshots/04_vielotus_ecosystem.png" width="100%" alt="NidoBox Studio & Ecosystem" /> |

## Architettura

<p align="center">
  <img src="../assets/nidobox-architecture.svg" alt="NidoBox Architecture" width="100%" />
</p>

## Verifica SHA-256

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt
# Windows PowerShell
Get-FileHash .\NidoBox-win-*.exe -Algorithm SHA256
```
