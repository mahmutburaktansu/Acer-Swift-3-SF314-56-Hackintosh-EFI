# Acer Swift 3 SF314-56 Hackintosh EFI

[English](README.md) | [Türkçe](README.tr.md)

![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue?style=for-the-badge)
![macOS](https://img.shields.io/badge/macOS-Sequoia%2015.8.1-brightgreen?style=for-the-badge)
![SMBIOS](https://img.shields.io/badge/SMBIOS-MacBookPro15%2C2-lightgrey?style=for-the-badge)

Acer Swift 3 SF314-56 (`Strongbow_WL`) için OpenCore 1.0.8 EFI dosyaları. macOS Sequoia 15.8.1 ve `MacBookPro15,2` SMBIOS ile kullanılıyor.

<img src="assets/about-this-mac.jpg" alt="Acer Swift 3 SF314-56 Bu Mac Hakkında" width="350">

Boot etmeden önce [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) ile kendinize yeni bir `MacBookPro15,2` SMBIOS üretip `EFI/OC/config.plist` içindeki `PlatformInfo > Generic` altındaki `SystemSerialNumber`, `MLB`, `SystemUUID` ve `ROM` alanlarını doldurun. Repodaki dosyada bu alanlar boş/yer tutucu olarak bırakıldı.

## Donanım

| Bileşen | Model |
| :--- | :--- |
| Laptop | Acer Swift 3 SF314-56 (`Strongbow_WL`) |
| İşlemci | Intel Core i3-8145U (Whiskey Lake, 2C/4T) |
| Grafik | Intel UHD Graphics 620 (2048 MB) |
| Bellek | 12 GB DDR4 2400 MHz |
| Ses | Realtek ALC256 (`alcid=66`) |
| Wi-Fi / Bluetooth | Intel Wireless-AC 9560 CNVi |
| Touchpad | ELAN0504 (I2C) |
| Depolama | NVMe SSD (`NVMeFix.kext`, TRIM açık) |
| macOS / OpenCore | Sequoia 15.8.1 / OpenCore 1.0.8 |

## Durum

Çalışanlar:
- Intel UHD 620 grafik hızlandırma (`AAPL,ig-platform-id = 00009B3E`), Apple GuC firmware (`igfxfw=2`), ekran parlaklığı ve kısayol tuşları (`SSDT-PNLF`, `BrightnessKeys.kext`), HDMI port tipi (`con1` ve `con2` için `00080000`)
- `SSDT-PLUG`, `CPUFriend.kext` ve `CPUFriendDataProvider.kext` ile işlemci güç yönetimi (boşta 800 MHz LFM, `0x80` EPP, 3.9 GHz turbo)
- `USBMap.kext` ile USB port haritası (14 port; `HS07` kamera ve `HS10` Bluetooth dahili `255` olarak ayarlı) ve `SSDT-USBX.aml` (2100 mA limit)
- SMBus ve MCHC (`SSDT-SBUS-MCHC.aml`), AWAC, EC, PMC ve HPET yamaları
- `VoodooI2C` ve `VoodooI2CHID` ile çoklu parmak touchpad (bu anakartta GPIO modu kastığı için `-vi2c-force-polling` kullanılıyor) ve `VoodooPS2Controller` ile klavye
- Hoparlör, kulaklık girişi ve dahili mikrofon (`AppleALC`, `alcid=66`)
- `itlwm.kext` ile Wi-Fi ([HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases) gerekli), `IntelBluetoothFirmware`, `IntelBTPatcher` ve `BlueToolFixup` ile Bluetooth
- Pil yüzdesi (`SMCBatteryManager`) ve uyku/uyanma

Çalışmayanlar:
- AirDrop, Handoff ve Continuity (`itlwm` ile Intel Wi-Fi kısıtlaması)
- Parmak izi okuyucu

## BIOS ayarları

- Touchpad: `I2C` / `Advanced` (`Basic` yapılırsa çoklu parmak hareketleri çalışmaz)
- SATA Mode: `AHCI`
- Secure Boot: `Disabled`
- Fast Boot: `Disabled`

## Kurulum notları

1. [Releases](../../releases) sayfasından zip dosyasını indirin ya da repoyu klonlayın.
2. `EFI/OC/config.plist` dosyasını açıp GenSMBIOS ile ürettiğiniz `MacBookPro15,2` seri numarası, MLB, UUID ve ROM değerlerini girin.
3. Wi-Fi ağlarına bağlanmak için [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases) kurun.
4. Hibernation ve gereksiz uyanma ayarlarını kapatmak için Terminal'de şu komutu çalıştırın:
   ```bash
   sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 proximitywake 0 tcpkeepalive 0 powernap 0
   ```
5. YouTube izlerken işlemciye yük binmemesi için tarayıcıya `enhanced-h264ify` eklentisini kurup VP8/VP9/AV1 kodeklerini engelleyin; UHD 620 H.264 videoyu donanımdan çözer.

## Katkısı olan projeler

[Acidanthera](https://github.com/acidanthera), [Dortania](https://dortania.github.io/OpenCore-Install-Guide/), [OpenIntelWireless](https://github.com/OpenIntelWireless), [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) ve [CorpNewt](https://github.com/corpnewt).
