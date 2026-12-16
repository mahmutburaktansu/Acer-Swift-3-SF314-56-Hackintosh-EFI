# Acer Swift 3 SF314-56 — OpenCore Hackintosh EFI

<p align="center">
  <strong>🇬🇧 English</strong> &nbsp;|&nbsp; <a href="README.tr.md">🇹🇷 Türkçe</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OpenCore-1.0.8-blue?style=for-the-badge" alt="OpenCore 1.0.8" />
  <img src="https://img.shields.io/badge/macOS-Sequoia%2015.8.1-brightgreen?style=for-the-badge" alt="macOS Sequoia 15.8.1" />
  <img src="https://img.shields.io/badge/SMBIOS-MacBookPro15%2C2-lightgrey?style=for-the-badge" alt="SMBIOS MacBookPro15,2" />
</p>

<p align="center">
  <img src="assets/about-this-mac.jpg" alt="About This Mac - macOS Sequoia 15.8.1 on Acer Swift 3 SF314-56" width="360" />
</p>

Clean, tested, and daily-driver-ready **OpenCore 1.0.8** EFI for the **Acer Swift 3 SF314-56** (`Strongbow_WL`), verified on **macOS Sequoia 15.8.1**.

> [!IMPORTANT]
> **Generate your own SMBIOS before booting!**
> Personal identifiers (`SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM`) have been stripped from `EFI/OC/config.plist` for privacy and Apple ID safety.
> Before booting or signing in to iCloud/iMessage/FaceTime, use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate fresh **`MacBookPro15,2`** values and enter them under `PlatformInfo → Generic`.

---

## Hardware Specifications

| Component | Details |
| :--- | :--- |
| **Laptop Model** | Acer Swift 3 SF314-56 (Motherboard: `Strongbow_WL`) |
| **CPU** | Intel Core i3-8145U (Whiskey Lake, 2C/4T, up to 3.9 GHz Turbo) |
| **iGPU** | Intel UHD Graphics 620 (2048 MB, `AAPL,ig-platform-id = 00009B3E`, `igfxfw=2`) |
| **RAM** | 12 GB DDR4 2400 MHz |
| **Audio** | Realtek ALC256 (`AppleALC`, `alcid=66`) |
| **Wi-Fi / Bluetooth** | Intel Wireless-AC 9560 CNVi (`itlwm` + HeliPort / `IntelBluetoothFirmware` + `BlueToolFixup`) |
| **Touchpad** | ELAN0504 I2C (`VoodooI2C` + `VoodooI2CHID`, `-vi2c-force-polling`) |
| **Storage** | NVMe SSD (`NVMeFix.kext`, TRIM enabled) |
| **SMBIOS** | `MacBookPro15,2` |

---

## What Works

- **Full Graphics Acceleration & Smooth UI:** Intel UHD 620 with Metal acceleration, Apple GuC firmware scheduler (`igfxfw=2`), brightness & backlight keys (`SSDT-PNLF` + `BrightnessKeys.kext`), and HDMI connector patching (`con1`/`con2` → `00080000`).
- **CPU Power Management:** Native XCPM + HWP (`SSDT-PLUG`) paired with `CPUFriend` + `CPUFriendDataProvider` tuned to **800 MHz LFM** (idle floor) and **Balanced EPP (`0x80`)**, keeping full **3.9 GHz Turbo** intact.
- **USB Ports & Power:** Custom `USBMap.kext` (14 ports, within the 15-port limit) with the internal HD WebCam (`HS07`) and Intel Bluetooth (`HS10`) marked as internal (`UsbConnector=255`), plus `SSDT-USBX.aml` (2100 mA power limits).
- **Native Motherboard Devices:** Native AppleSMBus & MCHC (`SSDT-SBUS-MCHC.aml`), AWAC/RTC (`SSDT-AWAC.aml`), EC (`SSDT-EC.aml`), PMC (`SSDT-PMC.aml`), and HPET/IRQ fixes (`SSDT-HPET.aml`).
- **Touchpad & Keyboard:** Full multi-touch trackpad gestures via `VoodooI2C` (`-vi2c-force-polling`) and PS/2 keyboard via `VoodooPS2Controller`.
- **Audio:** Built-in speakers, headphone jack, and internal microphone (`AppleALC`, `alcid=66`).
- **Wi-Fi & Bluetooth:** Stable Wi-Fi via `itlwm.kext` (requires [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases)); native Bluetooth via `IntelBluetoothFirmware`, `IntelBTPatcher`, and `BlueToolFixup`.
- **Battery & Sleep/Wake:** Accurate battery reporting (`SMCBatteryManager`) and clean sleep/wake with recommended `pmset` settings.

### Notes / Limitations
- **AirDrop / Continuity / Handoff:** Not supported with Intel Wi-Fi (`itlwm`).
- **Fingerprint Reader:** Not supported on macOS.

---

## Required BIOS Settings

- **Touchpad:** `I2C` / `Advanced` *(Do **not** switch to `Basic` / PS2, or multi-touch gestures will stop working)*
- **SATA Mode:** `AHCI`
- **Secure Boot:** `Disabled`
- **Fast Boot:** `Disabled`

---

## Installation & Post-Install Steps

1. Download the latest `EFI.zip` from the [**Releases**](../../releases) page (or clone this repository).
2. Open `EFI/OC/config.plist` with ProperTree or OpenCore Auxiliary Tools and fill in fresh **`MacBookPro15,2`** values (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) generated with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS).
3. Install [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases) to connect to Wi-Fi networks using `itlwm.kext`.
4. Apply the recommended sleep/hibernation settings in Terminal:
   ```bash
   sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 proximitywake 0 tcpkeepalive 0 powernap 0
   ```
5. **Smooth YouTube / Browser Video:** Intel UHD 620 decodes H.264 in hardware but lacks hardware AV1 decoding. Install the **enhanced-h264ify** browser extension and block VP8/VP9/AV1 for cool, stutter-free playback.

---

## Credits

- [Acidanthera](https://github.com/acidanthera) for OpenCore, Lilu, VirtualSMC, WhateverGreen, AppleALC, CPUFriend, NVMeFix, and BrightnessKeys
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) for the OpenCore Install & Post-Install Guides
- [OpenIntelWireless](https://github.com/OpenIntelWireless) for `itlwm`, HeliPort, and `IntelBluetoothFirmware`
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) for I2C trackpad support
- [CorpNewt](https://github.com/corpnewt) for `USBMap` and `GenSMBIOS`
