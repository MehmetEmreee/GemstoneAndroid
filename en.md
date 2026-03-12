# Flashing Android to the T3 Gemstone O1 Board

*Flash Android to eMMC on the T3 Gemstone O1 using the SD card boot method*

> **Tip:** By the end of this section, you will know how to flash Android onto the T3 Gemstone O1's eMMC storage using the SD card boot method.

- **Board:** T3 Gemstone O1
- **Android:** 16 (SDK 36) — Build BP2A.250605.031.A3
- **Kernel:** 6.12
- **Method:** SD Card Boot → U-Boot → Fastboot → eMMC Flash

### Prerequisites

Before starting, make sure you have the following:

- Host PC running Linux (Ubuntu recommended)
- `adb` and `fastboot` tools installed
- `picocom` installed for serial console access
- USB cable connected to the board's USB Host port
- Debug UART/Serial connected (`/dev/ttyUSB0`)
- Android prebuilt package: `AM67Ax_userdebug_11.00.01_emmc.tgz` (Download from [TI's official site](https://www.ti.com/tool/download/PROCESSOR-SDK-ANDROID-AM67A/11.00.01))
- SD card (8 GB or larger, FAT32)

---

## Flashing Procedure

### 1. Configure DIP Switch Settings

The boot mode is controlled by DIP switches SW2 and SW3. `1 = ON`, `0 = OFF`.

| Boot Mode | SW2 (12345678) | SW3 (12345678) |
| :--- | :--- | :--- |
| **SD Card** | `11000010` | `01000000` |
| **eMMC** | `11010011` | `00000000` |

> **Warning:**
> **Always power cycle the board after changing DIP switches.**

### 2. Flash the Android Image

Set DIP switches to **SD Card mode** (see step 1), insert the SD card, and power on the board.

```bash
sudo picocom -b 115200 -r -l /dev/ttyUSB0
```

When you see `Hit any key to stop autoboot`, press any key to enter the U-Boot prompt. At the U-Boot prompt (`=>`), run the following commands to erase eMMC and configure fastboot:

```text
=> mmc dev 0 0
=> mmc erase 0 0x10000
=> mmc dev 0 1
=> mmc erase 0 0x10000
=> env default -a
=> setenv mmcdev 1; saveenv; reset;
```

After reset, the board will boot again from the SD card. Interrupt autoboot again and start fastboot:

```text
=> fastboot 0
```

Open a new terminal on the host PC, navigate to the prebuilt directory, and run the flash script:

```bash
cd AM67Ax_userdebug_11.00.01_emmc/
sudo ./flashall.sh --board am67a-evm --sdcard=/dev/mmcblk0
```

The script will flash all partitions sequentially. Expected output:

```text
Flashing tiboot3.....     OKAY
Flashing bootloader.....  OKAY
Flashing Boot Image       OKAY
Flashing Super Image      OKAY
...
```

> **Note:**
> `** Bad device specification mmc xxx_a **` warnings are harmless. U-Boot tries alternate partition names first, then falls back to the correct name.

### 3. Boot from eMMC

Remove the SD card from the board, then change DIP switches to **eMMC mode** (see step 1). Power cycle the board and monitor the serial console:

```bash
sudo picocom -b 115200 -r -l /dev/ttyUSB0
```

You should see:

```text
Trying to boot from MMC1
...
Starting kernel ...
```

First boot takes approximately 2–3 minutes as Android initializes dalvik cache and system services. Once boot logs appear on the serial console, press **Enter** to get the shell prompt:

```text
console:/ $
```

If you see this prompt, Android is successfully installed and running.

### 4. Verify the Installation

Optionally, connect via ADB and verify the build information:

```bash
adb shell
getprop ro.build.version.release   # Android version
getprop ro.build.version.sdk       # SDK level
getprop ro.product.model           # Device model
getprop ro.build.display.id        # Full build ID
getprop ro.kernel.version          # Kernel version
```

---

## U-Boot Command Reference

Reference table of all U-Boot commands used during the flashing procedure.

| Command | Description |
| :--- | :--- |
| `mmc dev 0 0` | Switch to eMMC device, user partition |
| `mmc erase 0 0x10000` | Erase 65536 blocks starting at block 0 |
| `mmc dev 0 1` | Switch to eMMC device, boot partition |
| `env default -a` | Reset all environment variables |
| `setenv mmcdev 1` | Set boot device to mmc1 (eMMC) |
| `saveenv` | Save environment to persistent storage |
| `reset` | Reboot the board |
| `fastboot 0` | Start fastboot on USB port 0 |
