# Acer Swift 3 SF314-56 Hackintosh EFI

[English](README.md) | [Türkçe](README.tr.md)

![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue?style=for-the-badge)
![macOS](https://img.shields.io/badge/macOS-Sequoia%2015.8.1-brightgreen?style=for-the-badge)
![SMBIOS](https://img.shields.io/badge/SMBIOS-MacBookPro15%2C2-lightgrey?style=for-the-badge)

Acer Swift 3 SF314-56, `Strongbow_WL` anakart için OpenCore 1.0.8 EFI dosyaları. macOS Sequoia 15.8.1 ve `MacBookPro15,2` SMBIOS ile kullanılıyor.

<img src="assets/about-this-mac.jpg" alt="Acer Swift 3 SF314-56 Bu Mac Hakkında" width="350">

Boot etmeden önce [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) ile kendinize yeni bir `MacBookPro15,2` SMBIOS üretip `EFI/OC/config.plist` içindeki `PlatformInfo > Generic` altındaki `SystemSerialNumber`, `MLB`, `SystemUUID` ve `ROM` alanlarını doldurun. Repodaki dosyada bu alanlar yer tutucu olarak bırakıldı.

## Donanım

| Bileşen | Model |
| :--- | :--- |
| Laptop | Acer Swift 3 SF314-56, `Strongbow_WL` |
| İşlemci | Intel Core i3-8145U Whiskey Lake, 2C/4T |
| Grafik | Intel UHD Graphics 620, 2048 MB |
| Bellek | 12 GB DDR4 2400 MHz |
| Ses | Realtek ALC256, `alcid=66` |
| Wi-Fi / Bluetooth | Intel Wireless-AC 9560 CNVi |
| Touchpad | ELAN0504 I2C |
| Depolama | NVMe SSD, `NVMeFix.kext` ile TRIM açık |
| macOS / OpenCore | Sequoia 15.8.1 / OpenCore 1.0.8 |

## Durum

Çalışanlar:
- `AAPL,ig-platform-id = 00009B3E` ile Intel UHD 620 grafik hızlandırma, `igfxrpsc=1` ile GPU RPS saat kontrolü, `SSDT-PNLF` ve `BrightnessKeys.kext` ile ekran parlaklığı tuşları, `con1` ve `con2` için `00080000` HDMI port tipi. Apple GuC `igfxfw=2` bu anakartta S3 uyku dönüşünde siyah ekrana yol açtığı için kapalı bırakıldı.
- `SSDT-PLUG`, `CPUFriend.kext` ve `CPUFriendDataProvider.kext` ile boşta 800 MHz LFM, `0x80` EPP ve 3.9 GHz turbo işlemci güç yönetimi
- `USBMap.kext` ile 14 portluk USB haritası, `HS07` kamera ve `HS10` Bluetooth dahili `255` tipinde, ayrıca 2100 mA akım limiti için `SSDT-USBX.aml`
- `SSDT-SBUS-MCHC.aml` ile SMBus ve MCHC, ayrıca AWAC, EC, PMC ve HPET yamaları
- `VoodooI2C` ve `VoodooI2CHID` ile çoklu parmak touchpad, bu anakartta GPIO modu kastığı için `-vi2c-force-polling` aktif, ayrıca `VoodooPS2Controller` ile klavye
- `AppleALC` ve `alcid=66` ile hoparlör, kulaklık girişi ve dahili mikrofon
- `itlwm.kext` ve [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases) ile Wi-Fi, `IntelBluetoothFirmware`, `IntelBTPatcher` ve `BlueToolFixup` ile Bluetooth
- `SMCBatteryManager` ile pil yüzdesi ve uyku/uyanma

Çalışmayanlar:
- `itlwm` kaynaklı Intel Wi-Fi kısıtlaması nedeniyle AirDrop, Handoff ve Continuity
- Parmak izi okuyucu

## BIOS ayarları

- Touchpad: `I2C` / `Advanced`, çünkü `Basic` yapılırsa çoklu parmak hareketleri çalışmaz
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
