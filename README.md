<div align="center">
  <img src="assets/banner.svg" alt="LineageOS 24.0 × BlueOS 1.1 for Samsung Galaxy A26 (a26x)" width="100%" />

  <br/><br/>

  **English** · [Русский](README.ru.md)

  <br/>

  [![Android 17](https://img.shields.io/badge/Android-17-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/leftcodek/Lineage24-a26/releases)
  [![LineageOS 24.0](https://img.shields.io/badge/LineageOS-24.0-167C80?style=for-the-badge&logo=lineageos&logoColor=white)](https://github.com/leftcodek/Lineage24-a26/releases)
  [![BlueOS 1.1](https://img.shields.io/badge/BlueOS-1.1-22D3EE?style=for-the-badge&logoColor=0b1120)](https://github.com/m89wppy/BlueOS)
  [![Device](https://img.shields.io/badge/Device-a26x%20(SM--A266B)-334155?style=for-the-badge)](https://github.com/leftcodek/Lineage24-a26)
  [![Latest Release](https://img.shields.io/github/v/release/leftcodek/Lineage24-a26?style=for-the-badge&label=Release&color=3B82F6)](https://github.com/leftcodek/Lineage24-a26/releases/latest)
  [![Downloads](https://img.shields.io/github/downloads/leftcodek/Lineage24-a26/total?style=for-the-badge&color=6366F1)](https://github.com/leftcodek/Lineage24-a26/releases)

  <p>Unofficial <strong>LineageOS 24.0</strong> and <strong>BlueOS 1.1</strong> recovery builds for the <strong>Samsung Galaxy A26 5G (SM-A266B / <code>a26x</code>)</strong>.</p>

  [Releases](https://github.com/leftcodek/Lineage24-a26/releases) · [Installation](#-installation) · [Device Specs](#-device-specifications) · [Report a Bug](https://github.com/leftcodek/Lineage24-a26/issues/new?template=bug_report.md)
</div>

---

> [!WARNING]
> **Flash at your own risk.** Make sure your bootloader is unlocked and back up all important data before flashing. These are **unofficial** builds provided without warranty.

## 📦 Available Builds

| ROM | Base | Variant | Tag prefix | Notes |
| --- | --- | --- | --- | --- |
| **LineageOS 24.0** | Android 17 (`lineage-24.0`) | `userdebug` | `lineage24-a26x-*` | Clean base LineageOS build |
| **BlueOS 1.1** | LineageOS 24.0 + [`m89wppy/BlueOS`](https://github.com/m89wppy/BlueOS) | `userdebug` | `blueos1.1-a26x-*` | Built on top of the verified base tree |

Each release includes:
- Recovery flashable `.zip` (`lineage-*.zip` or `BlueOS-*.zip`)
- Partition images (when present): `boot.img`, `init_boot.img`, `vendor_boot.img`, `recovery.img`
- `SHA256SUMS.txt` for integrity verification

> [!NOTE]
> GitHub Releases limits individual assets to **2 GiB**. If a ZIP exceeds 1900 MiB, it is automatically uploaded as `.part00`, `.part01`, etc. Rejoin it before flashing:
> ```bash
> cat <rom>.zip.part* > <rom>.zip
> sha256sum -c SHA256SUMS.txt
> ```

## 📱 Device Specifications

| Field | Value |
| --- | --- |
| **Device** | Samsung Galaxy A26 5G |
| **Model** | `SM-A266B` |
| **Codename** | `a26x` |
| **Platform** | `erd8835` |
| **Architecture** | `arm64` (`armv8-a`, runtime `cortex-a78`) |
| **Boot / Init Boot Header** | `v4` |

## 📲 Installation

### First-time install (coming from stock / another ROM)
1. Download the ZIP and matching `recovery.img` (plus `boot.img` / `init_boot.img` / `vendor_boot.img` if needed) from [Releases](https://github.com/leftcodek/Lineage24-a26/releases).
2. Verify checksums:
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
3. Boot into recovery from this build.
4. Perform **Factory reset → Format data/factory reset**.
5. Select **Apply update → Apply from ADB**, then sideload:
   ```bash
   adb sideload <rom>.zip
   ```
6. Reboot to system.

### Updating
- You can dirty-flash a newer build of the **same ROM** signed with the **same keys** via `adb sideload` without wiping data.
- Switching between **LineageOS** and **BlueOS** (or changing signing keys) requires a data wipe.

## 🛠 Build Reference

| Item | Value |
| --- | --- |
| **Target** | `lineage_a26x-userdebug` |
| **Build host user** | `leftcodek` |
| **Device tree** | `device/samsung/a26x` @ `4185b30` |
| **Vendor tree** | `vendor/samsung/a26x` @ `bb39978` |
| **BlueOS source** | [`m89wppy/BlueOS`](https://github.com/m89wppy/BlueOS) |

## 🙏 Credits

- **[LineageOS](https://lineageos.org/)** — base OS and build system
- **[BlueOS (`m89wppy/BlueOS`)](https://github.com/m89wppy/BlueOS)** — BlueOS patches, design, widgets & configs
- **[@leftcodek](https://github.com/leftcodek)** — `a26x` builds and releases

---

<div align="center">
  <sub>Unofficial builds for Samsung Galaxy A26 5G (<code>a26x</code>) · Not affiliated with Samsung or LineageOS.</sub>
</div>
