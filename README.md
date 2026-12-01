# HP 200 300 — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP 200 300** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP 200 300 240 246 250 G6** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-200-300-Hackintosh-EFI/releases/download/latest/HP-200-300-240-246-250-G6-EFI.7z) · [Details](https://ocboot.com/hp-200-300-240-246-250-g6-efi/) |
| **HP 200 300 240 250 G8** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-200-300-Hackintosh-EFI/releases/download/latest/HP-200-300-240-250-G8-EFI.7z) · [Details](https://ocboot.com/hp-200-300-240-250-g8-efi/) |
| **HP 200 300 340 348 G7** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-200-300-Hackintosh-EFI/releases/download/latest/HP-200-300-340-348-G7-EFI.7z) · [Details](https://ocboot.com/hp-200-300-340-348-g7-efi/) |

## Model Notes & BIOS Settings

### HP 200 300 240 246 250 G6

Suitable for entry-level laptops including HP 246 G6, 240 G6, 250 G6, and 14-bs series.

Installation Notes:

1. BIOS Settings: Simply disable Secure Boot.
2. Equipped with a low-power dual-core i3-6006U CPU; performance is modest and best suited for light office tasks.

### HP 200 300 340 348 G7

Designed specifically for HP 348 G7 / 340 G7 business laptops (10th-gen Intel Comet Lake platform), verified working on macOS Sonoma.

Installation Notes:

1. BIOS Version Control: Newer HP BIOS versions force the SATA/NVMe controller into RST RAID mode, preventing macOS from detecting drives. Keep or downgrade the BIOS to version F.21 to retain AHCI support.
2. SSD Note: Stock Samsung PM981 / PM991 NVMe SSDs have compatibility issues and cannot be used for installation; replace with an NVMe SSD from WD, Kingston, or another compatible brand.
3. Audio Note: Uses Realtek ALC236, which differs from the ALC255 in the HP 15s series—do not mix EFIs.

Because HP forces SATA mode to RST, SATA drives cannot be used as the macOS system drive. Furthermore, since newer BIOS updates also lock NVMe SSDs to RST RAID mode, avoid updating the BIOS and stay on the oldest BIOS version: F.21.

Unfortunately, the stock SSD in this model is often a Samsung PM991 or PM981, both among the least compatible drives for Hackintosh. Replacing it is strongly recommended for the best stability. If replacement is not possible, you can try config-hacknvme.plist for unsupported Samsung SSDs, but note that only a recovery-based installation works (not a standard full installer), and you may experience occasional stuttering, fluctuating read/write speeds, boot anomalies, or crashes—making it barely usable.

It is strongly recommended to swap to a Hackintosh-compatible SSD instead of using Samsung stock drives!

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-200-300-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
