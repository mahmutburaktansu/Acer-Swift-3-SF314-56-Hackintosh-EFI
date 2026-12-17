# Acer Swift 3 SF314-56 Hackintosh EFI

[English](README.md) | [Türkçe](README.tr.md)

![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue?style=for-the-badge)
![macOS](https://img.shields.io/badge/macOS-Sequoia%2015.8.1-brightgreen?style=for-the-badge)
![SMBIOS](https://img.shields.io/badge/SMBIOS-MacBookPro15%2C2-lightgrey?style=for-the-badge)

OpenCore 1.0.8 EFI for the Acer Swift 3 SF314-56, `Strongbow_WL` board, running macOS Sequoia 15.8.1 with `MacBookPro15,2` SMBIOS.

<img src="assets/about-this-mac.jpg" alt="About This Mac on Acer Swift 3 SF314-56" width="350">

Before booting, generate your own `MacBookPro15,2` SMBIOS values with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and fill in `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` under `PlatformInfo > Generic` in `EFI/OC/config.plist`. They are left as placeholders in this repo.

## Hardware

| Component | Spec |
| :--- | :--- |
| Laptop | Acer Swift 3 SF314-56, `Strongbow_WL` |
| CPU | Intel Core i3-8145U Whiskey Lake, 2C/4T |
| Graphics | Intel UHD Graphics 620, 2048 MB |
| RAM | 12 GB DDR4 2400 MHz |
| Audio | Realtek ALC256, `alcid=66` |
| Wi-Fi / Bluetooth | Intel Wireless-AC 9560 CNVi |
| Touchpad | ELAN0504 I2C |
| Storage | NVMe SSD with `NVMeFix.kext`, TRIM enabled |
| macOS / OpenCore | Sequoia 15.8.1 / OpenCore 1.0.8 |

## Status

Working:
- Intel UHD 620 acceleration with `AAPL,ig-platform-id = 00009B3E`, RPS clock control via `igfxrpsc=1`, backlight and brightness keys with `SSDT-PNLF` and `BrightnessKeys.kext`, and HDMI connector type `00080000` on `con1` and `con2`. Apple GuC `igfxfw=2` is intentionally omitted because it causes S3 sleep/wake black screens on this board.
- CPU power management via `SSDT-PLUG`, `CPUFriend.kext`, and `CPUFriendDataProvider.kext` with 800 MHz LFM, `0x80` EPP, and 3.9 GHz turbo
- USB ports mapped with `USBMap.kext` across 14 ports, with the webcam on `HS07` and Bluetooth on `HS10` set to internal type `255`, plus `SSDT-USBX.aml` for 2100 mA power limits
- SMBus and MCHC via `SSDT-SBUS-MCHC.aml`, along with AWAC, EC, PMC, and HPET fixes
- Multi-touch trackpad via `VoodooI2C` and `VoodooI2CHID` with `-vi2c-force-polling`, since GPIO interrupt mode lags on this board, plus keyboard via `VoodooPS2Controller`
- Speakers, headphone jack, and internal mic via `AppleALC` with `alcid=66`
- Wi-Fi via `itlwm.kext` with [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases), and Bluetooth via `IntelBluetoothFirmware`, `IntelBTPatcher`, and `BlueToolFixup`
- Battery readout via `SMCBatteryManager` and sleep/wake

Not working:
- AirDrop, Handoff, and Continuity due to Intel Wi-Fi limitations with `itlwm`
- Fingerprint reader

## BIOS settings

- Touchpad: `I2C` / `Advanced`, because switching to `Basic` disables multi-touch gestures
- SATA Mode: `AHCI`
- Secure Boot: `Disabled`
- Fast Boot: `Disabled`

## Setup notes

1. Grab the zip from [Releases](../../releases) or clone this repo.
2. Open `EFI/OC/config.plist` and put in your own `MacBookPro15,2` serial, MLB, UUID, and ROM from GenSMBIOS.
3. Install [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases) to manage Wi-Fi connections.
4. Run this in Terminal to disable hibernation and extra wake triggers:
   ```bash
   sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 proximitywake 0 tcpkeepalive 0 powernap 0
   ```
5. For YouTube in Chromium browsers, install `enhanced-h264ify` and block VP8/VP9/AV1 so UHD 620 handles H.264 decoding in hardware instead of maxing out the CPU.

## Credits

[Acidanthera](https://github.com/acidanthera), [Dortania](https://dortania.github.io/OpenCore-Install-Guide/), [OpenIntelWireless](https://github.com/OpenIntelWireless), [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C), and [CorpNewt](https://github.com/corpnewt).
