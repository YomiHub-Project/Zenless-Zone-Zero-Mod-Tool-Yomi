<p align="center">
  <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode"><img width=120px height=120px src="https://raw.githubusercontent.com/YomiHub-Project/Yomi-Logo/main/Yomi-Game%20Mode.png" alt="Yomi-Game Mod Launcher"></a>
  <img width=96px height=96px src="https://yomihub-project.github.io/Yomi-Website/game-mod/icons/zzz.png" alt="Zenless Zone Zero">
</p>

<h3 align="center">Zenless-Zone-Zero-Mod-Tool-Yomi</h3>

<div align="center">

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![Extension](https://img.shields.io/badge/extension-zzz%201.0.3-blue.svg)](extension.json)
[![Launcher](https://img.shields.io/badge/launcher-%E2%89%A5%200.0.2-orange.svg)](https://github.com/YomiHub-Project/Yomi-Game-Mode/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

</div>

---

<p align="center"> Extension <b>Zenless Zone Zero</b> cho <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode">Yomi-Game Mod Launcher</a>: Bộ cài mod ZZMI (3Dmigoto) cho Zenless Zone Zero.
    <br> Zenless Zone Zero extension for Yomi-Game Mod Launcher: ZZMI (3Dmigoto) mod tool for Zenless Zone Zero.
</p>

## 📝 Mục lục / Table of Contents
- [Giới thiệu / About](#about)
- [Bắt đầu / Getting Started](#getting_started)
- [Sử dụng / Usage](#usage)
- [Kiểm thử / Running the tests](#tests)
- [Phát hành / Deployment](#deployment)
- [Xây dựng bằng / Built Using](#built_using)
- [Đóng góp / Contributing](#contributing)
- [Tác giả / Authors](#authors)
- [Ghi nhận / Acknowledgements](#acknowledgement)

## 🧐 Giới thiệu / About <a name = "about"></a>
Mỗi game trong Yomi-Game Mod Launcher là một *extension* (mô hình kho extension của Aniyomi / Mangayomi / Nekoyomi).
Kho này chỉ chứa tệp mô tả `extension.json` (dữ liệu, **không có mã thực thi**). Từ launcher **0.0.5**, extension **không còn được nhúng sẵn**: launcher đọc danh sách từ website [Yomi-Website / game-mod](https://yomihub-project.github.io/Yomi-Website/game-mod/) rồi tải `extension.json` từ kho này.

| | |
|---|---|
| Mã extension | `zzz` |
| Phiên bản | `1.0.3` (cần launcher ≥ `0.0.2`) |
| Kiểu mod | 3Dmigoto (ZZMI) |
| Tệp game | `ZenlessZoneZero.exe`, `ZenlessZoneZeroBeta.exe` |
| Nguồn tìm mod | GameBanana (game id 19567); Nexus Mods (`zenlesszonezero`); ModDB, ModWorkshop (tìm toàn trang theo tên game) |


- Chỉ hỗ trợ **mod hình ảnh/skin**. Không có bot, macro, chỉnh bộ nhớ, vượt anti-cheat hay gian lận.

## 🏁 Bắt đầu / Getting Started <a name = "getting_started"></a>
### Yêu cầu / Prerequisites
- [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode/releases/latest) ≥ `0.0.2` (Windows 7 SP1+ x86/x64, Windows 10+ ARM64, Linux qua Wine/Proton).
- Đã cài Zenless Zone Zero bản PC.

### Cài đặt / Installing
1. Mở launcher → **Cài đặt → Extension → Kho Extension** → chọn **Zenless Zone Zero** → **Cài đặt** (hoặc **Cài tất cả extension chính thức**).
2. Hoặc **Thêm Repo Extension** → dán `YomiHub-Project/Zenless-Zone-Zero-Mod-Tool-Yomi` (hoặc link website `https://yomihub-project.github.io/Yomi-Website/game-mod/`).

Open the launcher → **Settings → Extensions → Extension catalog** → **Zenless Zone Zero** → **Install**, or **Add extension repo** → `YomiHub-Project/Zenless-Zone-Zero-Mod-Tool-Yomi`.

## 🎈 Sử dụng / Usage <a name="usage"></a>
1. Chọn **Zenless Zone Zero** ở thanh bên → **Tự dò** hoặc **Chọn tệp game**.
2. **Nhập mod** (.zip/.7z/.rar/.tar/.gz/.xz/.cab/.iso, tệp chia phần, hoặc thư mục) hoặc **Tìm mod** trên các website ở trên.
3. Bật/tắt mod, preset, Mod Menu/Skin Menu (chỉ đổi skin), **Chạy game**.
4. Bật/tắt extension này: **Cài đặt → Extension** (game ẩn/hiện ở thanh bên, mod được giữ nguyên).

> ⚠️ Mod có thể vi phạm điều khoản dịch vụ của game. Người dùng tự chịu rủi ro với tài khoản của mình.

## 🔧 Kiểm thử / Running the tests <a name = "tests"></a>
Launcher kiểm tra `extension.json` khi cài (JSON hợp lệ, `id` an toàn, tên exe không chứa đường dẫn, `assetRoot`/`pakSubdir` không thoát khỏi thư mục game, `minAppVersion`). Kiểm thử tự động: `YomiGameModLauncher.exe --selftest --exit --ext-dir <thư mục chứa extension.json>`.

## 🚀 Phát hành / Deployment <a name = "deployment"></a>
Sửa `extension.json` → tăng `version` → push lên `main` → cập nhật số phiên bản trong `game-mod/extensions.json` của [Yomi-Website](https://github.com/YomiHub-Project/Yomi-Website). Launcher hiện **"Có bản cập nhật"** trong Cài đặt → Extension.

## ⛏️ Xây dựng bằng / Built Using <a name = "built_using"></a>
- JSON (schema 1) — [Hướng dẫn tạo Extension](https://github.com/YomiHub-Project/Yomi-Game-Mode/blob/main/docs/EXTENSION_GUIDE.md)
- [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode) — C++17 / Win32 native

## 🤝 Đóng góp / Contributing <a name = "contributing"></a>
Mở issue hoặc pull request. Mọi thay đổi phải giữ nguyên tắc: chỉ mod hình ảnh, không gian lận, không đóng gói tài sản thương hiệu.

## ✍️ Tác giả / Authors <a name = "authors"></a>
- [YomiHub-Project](https://github.com/YomiHub-Project) — Publisher: **Yomi-Project** (extension, manifest, launcher).
- Tác giả các dự án GitHub liên quan tới game này / Authors of the related GitHub projects:
  - [leotorrez/ZZ-Model-Importer](https://github.com/leotorrez/ZZ-Model-Importer) — tác giả **leotorrez**, giấy phép GPL-3.0 (đã tích hợp)
  - [Tian-W001/PeakyModManager_v3](https://github.com/Tian-W001/PeakyModManager_v3) — tác giả **Tian-W001**, giấy phép MIT (đã tích hợp: preset)
  - [leotorrez/ZZ-Model-Importer-Assets](https://github.com/leotorrez/ZZ-Model-Importer-Assets) — tác giả **leotorrez**, giấy phép GPL-3.0 (tham khảo)
- Danh sách đầy đủ (gồm trình quản lý mod, công cụ chung, phần mềm đi kèm, dự án không tích hợp và lý do): **[CREDITS.md](CREDITS.md)**.

## 🎉 Ghi nhận / Acknowledgements <a name = "acknowledgement"></a>
- Mô hình extension: aniyomiorg/aniyomi, kodjodevf/mangayomi, Seguaz/Nekoyomi. Quản lý mod: SpectrumQT/XXMI-Launcher, SilvVF/HoyoModManagerGo, jpbhatt21 & uyujkk/Integrated Mod Manager, Nexus-Mods/NexusMods.App.
- Tên, logo và nhãn hiệu game thuộc về chủ sở hữu tương ứng; dự án không liên kết với nhà phát hành.

## Giấy phép / License
GPL-3.0 — xem [LICENSE](LICENSE).
