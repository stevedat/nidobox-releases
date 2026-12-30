<p align="center">
  <img src="../assets/OG-Banner-1200x630.png" alt="NidoBox — Turn any iPad or tablet into a wireless touch display (macOS, Windows & Linux)" width="100%" />
</p>

<p align="center">
  <a href="../README.md">English</a> · <strong>Tiếng Việt</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.zh.md">简体中文</a> · <a href="README.th.md">ไทย</a> · <a href="README.id.md">Indonesia</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt.md">Português</a>
</p>

# NidoBox — Biến iPad/Tablet Thành Màn Hình Cảm Ứng Không Dây, NidoDrop LAN, NidoKVM & Đọc/Ghi NTFS (macOS, Windows & Linux)

[![Latest Release](https://img.shields.io/github/v/release/stevedat/nidobox-releases?style=flat-square&label=Release&color=10b981)](https://github.com/stevedat/nidobox-releases/releases/latest)
[![macOS arm64 & x64](https://img.shields.io/badge/macOS_13%2B-arm64_%26_x64-38bdf8?style=flat-square&logo=apple)](https://github.com/stevedat/nidobox-releases/releases/latest)
[![Windows x64 & ARM64](https://img.shields.io/badge/Windows_10%2F11-x64_%26_ARM64-0078D4?style=flat-square&logo=windows)](https://github.com/stevedat/nidobox-releases/releases/latest)
[![Microsoft Store 7-Day Trial](https://img.shields.io/badge/Microsoft_Store-7--Day_Free_Trial-0ea5e9?style=flat-square&logo=microsoft)](https://apps.microsoft.com/detail/9PM024CLQ2W8)
[![Linux x86_64 & ARM64](https://img.shields.io/badge/Linux-APT_%7C_deb_%7C_rpm_%7C_arch_%7C_flatpak-f97316?style=flat-square&logo=linux)](https://github.com/stevedat/nidobox-releases/releases/latest)
[![Website](https://img.shields.io/badge/Website-tools.nido--holdings.com-6366f1?style=flat-square)](https://tools.nido-holdings.com)

**NidoBox** biến bất kỳ **iPad, máy tính bảng Android, điện thoại hay Smart TV** nào thành **màn hình cảm ứng không dây** qua trình duyệt (không cài app nhận, không cáp, hỗ trợ chạm ngược **Touch-Back** và màn hình ảo mở rộng trên Mac chip M) — tích hợp trọn bộ tiện ích nguyên bản cho **macOS 13.0+**, **Windows 10/11** và **Linux**.

## Tải Bộ Cài

| Hệ điều hành & Chip | Bộ cài (`v1.5.31`) | Tính năng bao gồm |
| :--- | :--- | :--- |
| **macOS Apple Silicon (`arm64`)** · M1–M4 | [**NidoBox-mac-arm64.dmg**](https://github.com/stevedat/nidobox-releases/releases/latest/download/NidoBox-mac-arm64.dmg) | Bản Mac đầy đủ: Chiếu màn hình iPad + Màn hình ảo + Touch-Back, NidoKVM, NTFS R/W, Chụp + OCR, Quay màn hình, Giải nén, Dọn đĩa, Khay tạm (`5.1 MB`) |
| **macOS Intel (`x86_64`)** | [**NidoBox-mac-x64.dmg**](https://github.com/stevedat/nidobox-releases/releases/latest/download/NidoBox-mac-x64.dmg) | Bản Mac cốt lõi: NTFS R/W, S.M.A.R.T., NidoDrop LAN (`3.8 MB`) |
| **Windows 10/11 x64 (`x86_64`)** · Intel & AMD | [**NidoBox-win-x64.exe**](https://github.com/stevedat/nidobox-releases/releases/latest/download/NidoBox-win-x64.exe) · [**MS Store (7-Day Trial)**](https://apps.microsoft.com/detail/9PM024CLQ2W8) | Windows x64 Native: Chiếu iPad/Tablet + Touch-Back, NidoKVM, Capture Studio (WebGPU + OCR), Quay & sửa video, Đổi ảnh, Giải nén (`4.1 MB`) |
| **Windows 11 ARM64 (`aarch64`)** · Snapdragon X | [**NidoBox-win-arm64.exe**](https://github.com/stevedat/nidobox-releases/releases/latest/download/NidoBox-win-arm64.exe) | Bản Windows ARM64 Native (Snapdragon X / Copilot+): Trọn bộ Windows kèm Chiếu cảm ứng Touch-Back không giả lập (`3.7 MB`) |
| **Linux x86_64 (`amd64`)** · Debian/Ubuntu/Fedora/Arch | [**.deb**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox_1.5.31_amd64.deb) · [**.rpm**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.31-1.x86_64.rpm) · [**.pkg.tar.zst**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.31-1-x86_64.pkg.tar.zst) · [**.tar.gz**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.31-linux-x86_64.tar.gz) | Linux x86_64 (Debian/Ubuntu, Fedora/openSUSE, Arch, Portable): GTK4 + Rust tĩnh, Chiếu iPad + Touch-Back, NidoKVM (Wayland/X11), Capture + OCR, Quay & sửa video, Đổi ảnh, Giải nén, Cứu hộ NTFS |
| **Linux ARM64 (`aarch64`)** · Ubuntu-Nido/RPi/ARM | [**.deb**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox_1.5.31_arm64.deb) · [**.rpm**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.31-1.aarch64.rpm) · [**.pkg.tar.zst**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.31-1-aarch64.pkg.tar.zst) · [**.tar.gz**](https://github.com/stevedat/nidobox-releases/releases/latest/download/nidobox-1.5.31-linux-aarch64.tar.gz) | Linux ARM64 (VM trên Apple Silicon, Raspberry Pi, Laptop ARM): Trọn bộ Linux nguyên bản aarch64 |

### Cài Qua Homebrew (macOS)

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

## Tính Năng Chính

- **Biến iPad & Tablet Thành Màn Hình Cảm Ứng Không Dây (`macOS, Windows & Linux`):** Chiếu toàn màn hình, 1 cửa sổ hoặc **màn hình phụ ảo mở rộng** (Mac chip M) thẳng sang Safari/Chrome qua mã QR + PIN 4 số — **không cần cài app nhận**. Bật **Touch-Back** để chạm, cuộn, dùng trackpad ảo và gõ phím ngược trực tiếp về Windows, Mac (bản Direct) hoặc Linux qua Wi-Fi nội bộ.
- **NidoKVM Đa Nền Tảng & NidoDrop LAN (`macOS arm64, Windows & Linux`):** Chia sẻ chung 1 chuột, bàn phím và clipboard 2 chiều mượt qua LAN giữa macOS, Windows và Linux (Wayland & X11) kèm đổi phím `Cmd ↔ Ctrl` thông minh và truyền tệp lớn bằng QR.
- **Đọc/Ghi NTFS Không Kext (`macOS arm64 & x86_64`):** Mount trực tiếp vào `/Volumes` qua **Apple `FSKit`** (`macOS 15.4+`) hoặc FUSE-T do người dùng tự cài độc lập (không đóng gói kèm FUSE-T, không cần tắt SIP), theo dõi S.M.A.R.T. và tự `sync` trước khi ngủ.
- **Bộ Công Cụ Mac Studio (`macOS arm64`):** Giải nén/Nén (`.zip`/`.7z`/`.rar`/`.iso`), Dọn ổ đĩa, Chuyển đổi Media, Chụp thông minh (Tiêu điểm, Che mờ, Ghi chú ghim cong, Tự che AI, OCR theo yêu cầu), Biên tập nhanh bản ghi video (`.SRT`/MP4/GIF), Chia cửa sổ và Khay tạm.
- **Windows & Linux Native (`x64 & ARM64`) + Tối Ưu RAM Siêu Nhẹ:** Bộ cài ~3 MB trên Windows và gói đa distro trên Linux với cơ chế tối ưu bộ nhớ kiểu Kiri: hủy hẳn WebView2 khi đóng xuống Tray (~0 MB RAM UI), nén lịch sử Undo Capture Studio, tự ngủ xả buffer sau 60s rảnh và điều tiết luồng đổi ảnh theo RAM máy.
- **NidoDisplay Control, NidoClipboard Pro, Giao Diện NidoDrop Mobile/iPad & Tùy Chọn Phân Tích Không PII:** Điều khiển độ sáng/âm lượng/ngõ vào DDC/CI, HiDPI, Keep Awake (`macOS arm64`), NidoClipboard Pro (Paste Stack, xem trước màu HEX, tự che khóa bí mật, Pinboard, OCR theo yêu cầu, ngăn kéo `⇧⌘V` trên `macOS`), giao diện web NidoDrop mới cho điện thoại/iPad giới thiệu 7 ứng dụng hệ sinh thái Nido và tự đồng bộ 11 ngôn ngữ (`macOS, Windows & Linux`), cùng nút bật/tắt thống kê không PII trong Cài đặt.
- **v1.5.28 — Khay Giữ Tệp Virtual Notch (`macOS & Linux/NidoOS`), LocalSend v2.1 Mã Hóa TLS & Vá Lỗi CLI `--https` (`macOS, Windows & Linux`):** Mang trải nghiệm **Virtual Notch Drop Shelf** chuẩn macOS lên Linux & NidoOS (viền trong suốt bo góc `22px` sát mép trên, tự trồi khi kéo tệp lên giữa cạnh trên kèm viền sáng Optical Teal, **Kéo tất cả**, **Stealth**, tự thu gọn và phím tắt toàn cục `Ctrl+Shift+D`); tích hợp hoàn chỉnh **LocalSend v2.1** mã hóa TLS hai chiều trên macOS, Windows (Schannel TLS) và Linux/NidoOS (vá triệt để lỗi chạy nền `nidobox drop localsend start --https` trên bản Cython `.abi3.so`, sinh mã PIN 6 số ngẫu nhiên an toàn, báo kết quả/lỗi và tự bật ô nhập PIN khi gặp `401` trên GUI Linux, đồng bộ luật UFW `53317` trong `nido-desktop-settings 0.2.96` và chặn chặt trong policy lớp học/phòng thi).
- **v1.5.29 — Giao Diện Airbnb Clean, Thẻ Thiết Lập Nhanh & 9 Ngôn Ngữ Windows Tải Lười (`macOS, Windows & Linux`):** Chuẩn hóa bảng màu **90% trung tính / 10% thương hiệu** trên cả 3 nền tảng kèm cải thiện tương phản WCAG, bổ sung **Adaptive Setup Card** gọn nhẹ không chặn thao tác ở đầu tab NidoDrop (có nút *Để sau*, tự ẩn khi xong, 100% cục bộ · không dùng camera), tinh gọn câu chữ kỹ thuật EN/VI dễ hiểu, mở rộng 9 ngôn ngữ phụ Windows (`JA, KO, ZH-Hans, TH, ID, DE, IT, ES, PT`) lên **238/638 mục** tải động theo nhu cầu (JS khởi tạo vẫn `< 75 kB` gzip) và thêm cổng kiểm tra `check-i18n.mjs`.
- **v1.5.30 — Đồng Bộ Đủ 11 Ngôn Ngữ Đa Nền Tảng (`macOS, Windows & Linux`):** Đồng bộ trọn bộ 11 ngôn ngữ (`EN, VI, TH, JA, KO, ZH-Hans, ID, DE, IT, ES, PT`) trên macOS (**706 chuỗi** × 9 bảng + quy tắc động cho Setup Card/Drives), Windows (**238/638** gói TS tải lười) và Linux/Ubuntu (**343/545 = 62,9%** gói JSON tải lười trong `usr/lib/nidobox/locales/` tích hợp đủ `.deb`, `.rpm`, `.pkg.tar.zst`, `.tar.gz`, AUR & Flatpak kèm danh sách chọn 11 ngôn ngữ trong Cài đặt), kiểm soát bằng cổng hợp nhất `scripts/check-all-i18n.py`.
- **v1.5.31 — Thu Hồi RAM Nền 0 MiB Linux/NidoOS, Tương Thích Ollama On-Demand & Tối Ưu Đa Nền Tảng (`macOS, Windows & Linux`):** Tự thu hồi tiến trình GTK4 Drop Shelf về **0 MiB PSS** sau 15 giây rảnh, thoát gọn khi `nido-shell` đảm nhận thanh trên, tương thích đầy đủ `nidoai-gateway 0.2.26` & Ollama `on-demand` mà không đánh thức nhầm socket khi mở giao diện (nâng timeout cold-wake lên 90 giây), bổ sung công tắc ghi clipboard chạy nền đủ 11 ngôn ngữ, lọc 9 khóa bí mật khỏi tiến trình con, ghim thẻ cập nhật Windows Direct lên đầu trang và tinh chỉnh hướng dẫn `FUSE-T` tùy chọn trên macOS.

## Giao Diện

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

## Kiến Trúc

<p align="center">
  <img src="../assets/nidobox-architecture.svg" alt="NidoBox Architecture" width="100%" />
</p>

## Kiểm Chứng SHA-256

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt
# Windows PowerShell
Get-FileHash .\NidoBox-win-*.exe -Algorithm SHA256
```
