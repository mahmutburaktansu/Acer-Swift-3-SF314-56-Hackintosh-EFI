# Acer Swift 3 SF314-56 — OpenCore Hackintosh EFI

<p align="center">
  <a href="README.md">🇬🇧 English</a> &nbsp;|&nbsp; <strong>🇹🇷 Türkçe</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OpenCore-1.0.8-blue?style=for-the-badge" alt="OpenCore 1.0.8" />
  <img src="https://img.shields.io/badge/macOS-Sequoia%2015.8.1-brightgreen?style=for-the-badge" alt="macOS Sequoia 15.8.1" />
  <img src="https://img.shields.io/badge/SMBIOS-MacBookPro15%2C2-lightgrey?style=for-the-badge" alt="SMBIOS MacBookPro15,2" />
</p>

<p align="center">
  <img src="assets/about-this-mac.jpg" alt="Bu Mac Hakkında - Acer Swift 3 SF314-56 üzerinde macOS Sequoia 15.8.1" width="360" />
</p>

**Acer Swift 3 SF314-56** (`Strongbow_WL`) için hazırlanmış, günlük kullanıma uygun, temiz ve test edilmiş **OpenCore 1.0.8** EFI paketi. **macOS Sequoia 15.8.1** üzerinde doğrulanmıştır.

> [!IMPORTANT]
> **Sistemi başlatmadan önce kendi SMBIOS bilgilerinizi oluşturun!**
> Gizlilik ve Apple ID güvenliği nedeniyle `EFI/OC/config.plist` içindeki kişisel kimlik bilgileri (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) temizlenmiştir.
> Boot etmeden veya iCloud/iMessage/FaceTime'a giriş yapmadan önce [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) ile **`MacBookPro15,2`** için yeni değerler üretip `PlatformInfo → Generic` altına girin.

---

## Donanım Özellikleri

| Bileşen | Detay |
| :--- | :--- |
| **Model** | Acer Swift 3 SF314-56 (Anakart: `Strongbow_WL`) |
| **İşlemci** | Intel Core i3-8145U (Whiskey Lake, 2 Çekirdek / 4 İzlek, 3.9 GHz Turbo) |
| **Ekran Kartı** | Intel UHD Graphics 620 (2048 MB, `AAPL,ig-platform-id = 00009B3E`, `igfxfw=2`) |
| **Bellek** | 12 GB DDR4 2400 MHz |
| **Ses** | Realtek ALC256 (`AppleALC`, `alcid=66`) |
| **Wi-Fi / Bluetooth** | Intel Wireless-AC 9560 CNVi (`itlwm` + HeliPort / `IntelBluetoothFirmware` + `BlueToolFixup`) |
| **Touchpad** | ELAN0504 I2C (`VoodooI2C` + `VoodooI2CHID`, `-vi2c-force-polling`) |
| **Depolama** | NVMe SSD (`NVMeFix.kext`, TRIM aktif) |
| **SMBIOS** | `MacBookPro15,2` |

---

## Çalışan Özellikler

- **Tam Grafik Hızlandırma & Akıcı Arayüz:** Intel UHD 620 Metal hızlandırma, Apple GuC donanım zamanlayıcısı (`igfxfw=2`), parlaklık kontrolü ve kısayol tuşları (`SSDT-PNLF` + `BrightnessKeys.kext`), harici HDMI çıkış yaması (`con1`/`con2` → `00080000`).
- **İşlemci Güç Yönetimi:** Yerel XCPM + HWP (`SSDT-PLUG`) ile birlikte `CPUFriend` + `CPUFriendDataProvider` sayesinde boşta **800 MHz** taban hızı ve **Dengeli EPP (`0x80`)** profili (tam **3.9 GHz Turbo** korunur).
- **USB Port Haritası & Güç:** 15 port sınırına uygun özel `USBMap.kext` (14 port); dahili HD WebCam (`HS07`) ve Intel Bluetooth (`HS10`) dahili (`UsbConnector=255`) olarak tanımlı, ayrıca `SSDT-USBX.aml` (2100 mA akım limitleri).
- **Anakart Aygıtları:** Yerel AppleSMBus ve MCHC (`SSDT-SBUS-MCHC.aml`), AWAC/RTC (`SSDT-AWAC.aml`), EC (`SSDT-EC.aml`), PMC (`SSDT-PMC.aml`) ve HPET/IRQ yamaları (`SSDT-HPET.aml`).
- **Touchpad & Klavye:** `VoodooI2C` (`-vi2c-force-polling`) ile tam çoklu parmak trackpad hareketleri ve `VoodooPS2Controller` ile klavye.
- **Ses:** Dahili hoparlör, kulaklık girişi ve dahili mikrofon (`AppleALC`, `alcid=66`).
- **Wi-Fi & Bluetooth:** `itlwm.kext` ile stabil Wi-Fi ([HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases) gerektirir); `IntelBluetoothFirmware`, `IntelBTPatcher` ve `BlueToolFixup` ile doğal Bluetooth.
- **Pil & Uyku/Uyanma:** Pil yüzdesi takibi (`SMCBatteryManager`) ve önerilen `pmset` ayarlarıyla sorunsuz uyku/uyanma.

### Notlar / Kısıtlamalar
- **AirDrop / Continuity / Handoff:** Intel Wi-Fi (`itlwm`) ile desteklenmez.
- **Parmak İzi Okuyucu:** macOS üzerinde çalışmaz.

---

## Gerekli BIOS Ayarları

- **Touchpad:** `I2C` / `Advanced` *(`Basic` / PS2 yapmayın, yoksa çoklu parmak hareketleri çalışmaz)*
- **SATA Mode:** `AHCI`
- **Secure Boot:** `Disabled`
- **Fast Boot:** `Disabled`

---

## Kurulum & Kurulum Sonrası Adımlar

1. [**Releases**](../../releases) sayfasından güncel `EFI.zip` paketini indirin (veya bu repoyu klonlayın).
2. `EFI/OC/config.plist` dosyasını ProperTree veya OpenCore Auxiliary Tools ile açıp [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) ile ürettiğiniz **`MacBookPro15,2`** değerlerini (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) girin.
3. Wi-Fi ağlarına bağlanmak için [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases) uygulamasını kurun.
4. Sorunsuz uyku için Terminal'de önerilen güç ayarlarını uygulayın:
   ```bash
   sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 proximitywake 0 tcpkeepalive 0 powernap 0
   ```
5. **Akıcı YouTube / Tarayıcı Videoları:** Intel UHD 620, H.264 videoları donanımdan çözer ancak AV1 için donanım desteği yoktur. Tarayıcınıza **enhanced-h264ify** eklentisini kurup VP8/VP9/AV1'i engellemeniz önerilir.

---

## Teşekkürler

- OpenCore, Lilu, VirtualSMC, WhateverGreen, AppleALC, CPUFriend, NVMeFix ve BrightnessKeys için [Acidanthera](https://github.com/acidanthera)
- OpenCore kurulum rehberleri için [Dortania](https://dortania.github.io/OpenCore-Install-Guide/)
- `itlwm`, HeliPort ve `IntelBluetoothFirmware` için [OpenIntelWireless](https://github.com/OpenIntelWireless)
- I2C touchpad desteği için [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)
- `USBMap` ve `GenSMBIOS` için [CorpNewt](https://github.com/corpnewt)
