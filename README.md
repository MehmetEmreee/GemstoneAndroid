# T3 Gemstone O1 Kartına Android Yükleme

*SD kart önyükleme (boot) yöntemini kullanarak T3 Gemstone O1 üzerindeki eMMC'ye Android flaşlama*

> **İpucu:** Bu bölümün sonunda, SD kart önyükleme (boot) yöntemini kullanarak T3 Gemstone O1'in eMMC depolama birimine Android'i nasıl yükleyeceğinizi öğreneceksiniz.

- **Kart:** T3 Gemstone O1
- **Android:** 16 (SDK 36) — Sürüm BP2A.250605.031.A3
- **Çekirdek (Kernel):** 6.12
- **Yöntem:** SD Kart ile Boot → U-Boot → Fastboot → eMMC Flaşlama

### Ön Koşullar

Başlamadan önce aşağıdakilere sahip olduğunuzdan emin olun:

- Linux çalışan ana bilgisayar (Ubuntu önerilir)
- `adb` ve `fastboot` araçlarının yüklü olması
- Seri konsol erişimi için `picocom` yüklü olması
- Kartın USB Host portuna bağlı bir USB kablosu
- Debug UART/Seri bağlantısı (`/dev/ttyUSB0`)
- Android önceden derlenmiş (prebuilt) paketi: `AM67Ax_userdebug_11.00.01_emmc.tgz` ([TI'ın resmi sitesinden](https://www.ti.com/tool/download/PROCESSOR-SDK-ANDROID-AM67A/11.00.01) indirebilirsiniz)
- SD kart (8 GB veya daha büyük, FAT32 formatlı)

---

## Flaşlama Prosedürü

### 1. DIP Switch Ayarlarını Yapılandırma

Boot modu SW2 ve SW3 DIP switchleri ile kontrol edilir. `1 = ON`, `0 = OFF`.

| Boot Modu | SW2 (12345678) | SW3 (12345678) |
| :--- | :--- | :--- |
| **SD Kart** | `11000010` | `01000000` |
| **eMMC** | `11010011` | `00000000` |

> **Uyarı:**
> **DIP switchleri değiştirdikten sonra HER ZAMAN kartın gücünü kesip yeniden verin.**

### 2. Android İmajını Flaşlama

DIP switchlerini **SD Kart moduna** ayarlayın (bkz. 1. adım), SD kartı takın ve karta güç verin.

```bash
sudo picocom -b 115200 -r -l /dev/ttyUSB0
```

`Hit any key to stop autoboot` yazısını gördüğünüzde, herhangi bir tuşa basarak U-Boot komut satırına girin. U-Boot komut satırında (`=>`), eMMC'yi silmek ve fastboot'u yapılandırmak için aşağıdaki komutları çalıştırın:

```text
=> mmc dev 0 0
=> mmc erase 0 0x10000
=> mmc dev 0 1
=> mmc erase 0 0x10000
=> env default -a
=> setenv mmcdev 1; saveenv; reset;
```

Sıfırlamadan sonra, kart yeniden SD karttan boot edecektir. Autoboot işlemini tekrar durdurun ve fastboot'u başlatın:

```text
=> fastboot 0
```

Ana bilgisayarda (Host PC) yeni bir terminal açın, prebuilt dosyalarının bulunduğu dizine gidin ve flaşlama betiğini çalıştırın:

```bash
cd AM67Ax_userdebug_11.00.01_emmc/
sudo ./flashall.sh --board am67a-evm --sdcard=/dev/mmcblk0
```

Betik, tüm bölümleri sırayla flaşlayacaktır. Beklenen çıktı:

```text
Flashing tiboot3.....     OKAY
Flashing bootloader.....  OKAY
Flashing Boot Image       OKAY
Flashing Super Image      OKAY
...
```

> **Not:**
> `** Bad device specification mmc xxx_a **` uyarıları zararsızdır. U-Boot önce alternatif bölüm adlarını dener, ardından doğru ada geri döner.

### 3. eMMC'den Boot Etme

SD kartı karttan çıkarın, ardından DIP switchlerini **eMMC moduna** getirin (bkz. 1. adım). Kartın gücünü kesip yeniden verin ve seri konsolu izleyin:

```bash
sudo picocom -b 115200 -r -l /dev/ttyUSB0
```

Şunu görmelisiniz:

```text
Trying to boot from MMC1
...
Starting kernel ...
```

Android, dalvik önbelleğini ve sistem hizmetlerini başlattığı için ilk boot yaklaşık 2–3 dakika sürer. Seri konsolda boot logları belirdikten sonra, kabuk komut istemine (shell prompt) geçmek için **Enter**'a basın:

```text
console:/ $
```

Eğer bu istemi görüyorsanız, Android başarıyla yüklenmiş ve çalışıyor demektir.

### 4. Kurulumu Doğrulama

İsteğe bağlı olarak, ADB üzerinden bağlanıp derleme bilgilerini doğrulayabilirsiniz:

```bash
adb shell
getprop ro.build.version.release   # Android sürümü
getprop ro.build.version.sdk       # SDK seviyesi
getprop ro.product.model           # Cihaz modeli
getprop ro.build.display.id        # Tam derleme numarası (build ID)
getprop ro.kernel.version          # Çekirdek (Kernel) sürümü
```

---

## U-Boot Komut Referansı

Flaşlama işlemi sırasında kullanılan tüm U-Boot komutlarının referans tablosu.

| Komut | Açıklama |
| :--- | :--- |
| `mmc dev 0 0` | eMMC cihazına geç, user bölümü |
| `mmc erase 0 0x10000` | 0. bloktan başlayarak 65536 bloğu sil |
| `mmc dev 0 1` | eMMC cihazına geç, boot bölümü |
| `env default -a` | Tüm ortam değişkenlerini (environment variables) sıfırla |
| `setenv mmcdev 1` | Boot cihazını mmc1 (eMMC) olarak ayarla |
| `saveenv` | Ortam değişkenlerini kalıcı belleğe kaydet |
| `reset` | Kartı yeniden başlat |
| `fastboot 0` | USB port 0'da fastboot'u başlat |
