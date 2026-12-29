# FirstKernel-kevxngg

[Español](README.md) · **English**

Linux **6.18.68** kernel for the **Redmi Note 13 4G** (`sapphire` / `sapphiren`, Snapdragon 685).

It is a fork of [FirstKernel-4-Sapphire](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire) by **[Angelpro09xd](https://github.com/Angelpro09xd)**, who brought the Android 6.18 kernel to this phone and ported its drivers (charging, battery, touch and camera, among others). This fork adds fixes and more root options. The original documentation (source layout and drivers) is in [README-FirstKernel.md](README-FirstKernel.md).

**Links:** [Improvements](#improvements) · [Errors found](#errors-found) · [Download](../../releases) · [How to install](#how-to-install) · [How to go back](#how-to-go-back) · [Root managers](#root-managers) · [Known issues](#known-issues) · [Original project](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire)

## Improvements

**Display**
- High brightness levels and dimming of the sapphire panel.
- The panel tells the Xiaomi display layer when it sleeps, wakes or changes refresh rate.

**Root and installation**
- Variants with KowSU, KernelSU-Next, SukiSU, KernelSU, BakaSU and no root.
- One zip with every variant, chosen with the volume keys.
- SUSFS 2.4.0 in the BakaSU variant.

CPU and GPU frequencies and the CPU tuning are the original ones.

## Errors found

### Fixed

**The phone took more than 2 minutes to boot**
- **What happened:** on some boots, Android kept waiting for the sound until the system restarted itself internally.
- **Cause:** the sound service opens the file `/dev/msm_audio_ion` only once, and sometimes it did so a few milliseconds before the file existed.
- **Fix:** the file is created when the audio module loads, before anything needs it ([b9579b5](../../commit/b9579b56b)).

**The phone rebooted itself right after booting**
- **What happened:** Android reached the home screen and rebooted shortly after, with the error `Checkpoint commit failed`.
- **Cause:** the internal disks were all detected at once and sometimes swapped names (`sda`, `sdb`…). Android applied the permissions to the wrong disk and could not confirm the boot.
- **Fix:** the disks are detected one by one, always in the same order ([746ada1](../../commit/746ada118)).

**Reading some statistics rebooted the phone**
- **What happened:** the phone rebooted when something read the `rpm_master_stat` statistics.
- **Cause:** the exact reason is unknown. The module only offers diagnostic counters, and the phone does not need it.
- **Fix:** the module is removed ([d2db399](../../commit/d2db3991e)).

**Apps had to wait for memory**
- **What happened:** short waits, and a log full of memory errors.
- **Cause:** some ROMs set `watermark_scale_factor` to 1, which leaves almost no free memory in reserve.
- **Fix:** the kernel never lets it go below 30 ([47d81c7](../../commit/47d81c760)).

**The infrared remote control did not send the signals**
- **What happened:** the phone sent nothing with most remotes.
- **Cause:** the `spidev` driver rejected signals longer than 4096 bytes, and a normal code takes much more.
- **Fix:** the emitter accepts signals of up to 256 KB, at the speed the phone expects ([f2865a1](../../commit/f2865a134)).

**Internet could not be shared over USB**
- **What happened:** after turning it on, the computer got no connection.
- **Cause:** the ROM asks for the USB function `gsi.rndis`, and the kernel did not have it.
- **Fix:** RNDIS is enabled and also offered under that name ([1b07d3d](../../commit/1b07d3d12)).

**Other errors fixed in the code**
- `wlan` and other Qualcomm modules: memory that was never freed and wrong error checks.
- `qrtr`, which connects the processor with the modem and other components: programs could hang when its lookup table was full. It now takes more lookups and reports when they do not fit.
- `qseecom` and `mem_buf`: secure memory and version detection failed. The fingerprint and the screen lock depend on them.
- Touch: a memory overflow in the test files, which any app could also write to.
- FPC fingerprint: `/sys/android_lcd`, needed by its service, was missing.
- Temperature: the `thermal_message` files used by the temperature services of the ROM were missing.
- I2C: the Xiaomi timings for the connection with some chips are back.

Some of these fixes come from other public forks and were reviewed before being added. Their authors are kept in the commit history.

### Known issues

- **USB-C headphones:** sound is not confirmed yet. The kernel now includes the module that connects them to the audio processor (`snd_usb_audio_qmi`, [14448a7](../../commit/14448a765)). If you have a pair, tell us in an issue.
- **Version without NFC:** some ROMs try to start NFC even if the phone does not have it, and that service crashes once at boot. Nothing else is affected.
- **Modules after changing root:** with KernelSU-Next and SukiSU they do not load until the second boot. Open the manager and reboot.

If you find another one, open an [issue](../../issues) with your ROM, the root variant and the steps to repeat it.

## Root managers

The manager is the app that grants root and installs modules. The app and the kernel must use the same KernelSU protocol; otherwise the app asks for an update and works with limits. These versions match:

| Variant | Manager | Version |
|---|---|---|
| KowSU | [KowSU](https://github.com/KOWX712/KernelSU) 3.3.2-47 (32814) | [Build 32814](https://github.com/KOWX712/KernelSU/actions/runs/52273005831) (`manager` file, GitHub account needed) or its [Telegram channel](https://t.me/kowsu_build) |
| KernelSU-Next | [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) | [v3.4.2](https://github.com/KernelSU-Next/KernelSU-Next/releases/tag/v3.4.2) |
| SukiSU-Ultra | [SukiSU](https://github.com/SukiSU-Nova/SukiSU-Nova) | [v3.0.0](https://github.com/SukiSU-Nova/SukiSU-Nova/releases/tag/v3.0.0) |
| KernelSU | [KernelSU](https://github.com/tiann/KernelSU) | [v3.3.2](https://github.com/tiann/KernelSU/releases/tag/v3.3.2) |
| BakaSU, with SUSFS | [BakaSU](https://github.com/Baka-SU/BakaSU) | [v1.0.0](https://github.com/Baka-SU/BakaSU/releases/tag/v1.0.0) |
| NoKSU (no root) | None | |

## How to install

### 1. What you need

- A Redmi Note 13 4G (`sapphire` or `sapphiren`) with an **unlocked bootloader**.
- A **recovery that installs zips**. For example, OrangeFox.
- A computer with [adb and fastboot](https://developer.android.com/tools/releases/platform-tools), and a USB cable.
- Enough battery: better above 50 %.

### 2. Make a backup

Enter recovery, connect the phone to the computer and check which slot you use:

```sh
adb shell getprop ro.boot.slot_suffix
```

It answers `_a` or `_b`. With `_b`, save these partitions; if it is `_a`, change every `_b` to `_a`:

```sh
adb pull /dev/block/by-name/boot_b boot_b.img
adb pull /dev/block/by-name/vendor_boot_b vendor_boot_b.img
adb pull /dev/block/by-name/vbmeta_b vbmeta_b.img
adb pull /dev/block/by-name/vbmeta_system_b vbmeta_system_b.img
adb pull /dev/block/mapper/vendor_dlkm_b vendor_dlkm_b.img
```

Check that the five files are on the computer and are not empty. Back up your photos and files too.

### 3. Download the kernel

Open the [latest release](../../releases) and download one zip:
- The one named after your root manager (`NoKSU` has no root).
- Or the one marked `ALL`, with every root in one file.

### 4. Install the kernel

1. Copy the zip to the phone and enter recovery.
2. Choose the zip in recovery and install it.
3. The zip with every root shows a menu:
   - **Volume −**: next one.
   - **Volume +**: install the marked one.
   - If you press nothing for 90 seconds, it stops **without changing anything**.
4. When `installed. Reboot to system.` appears, reboot. The first boot can take a little longer.

The installer changes the kernel and its modules (`boot`, `vendor_boot` and `vendor_dlkm`) and turns off verification in `vbmeta` and `vbmeta_system`. It does not erase your data.

### 5. Install the root manager

1. Download the APK of **your** variant from the [managers table](#root-managers). If there are several files, use the `arm64-v8a` one.
2. Open it on the phone, and allow apps from that source if Android asks.
3. Open the app. It must say that it is **working**, and the kernel version must be `6.18.68-FirstKernel-kevxngg`.
4. **Do not press "Install" inside the manager**: the root is already in the kernel.
5. Grant root only to apps you trust, in the superuser section.

To change to another variant, install the new kernel and then its manager. Open the manager once and **reboot again**: after changing root, the modules may not load until the second boot (it happens with KernelSU-Next and SukiSU). You may have to grant the root permissions again.

### If something fails

- **The app asks to update the kernel or the manager:** the versions do not match. Use the ones in the table.
- **The app says it is not installed:** the manager does not belong to the variant you installed.
- **It does not boot:** enter the bootloader (powered off, hold volume − and power) and follow the steps to go back.

## How to go back

Use the backup of step 2, always of the same slot. With the phone in the bootloader:

```sh
fastboot flash boot_b boot_b.img
fastboot flash vendor_boot_b vendor_boot_b.img
fastboot flash vbmeta_b vbmeta_b.img
fastboot flash vbmeta_system_b vbmeta_system_b.img
fastboot reboot fastboot
```

The phone changes to another screen, called fastbootd. There:

```sh
fastboot flash vendor_dlkm_b vendor_dlkm_b.img
fastboot reboot
```

Restore the five partitions: the kernel and its modules must be of the same version.

## How to build

Fork the repository, run [Build FirstKernel-kevxngg 6.18 (sapphire)](../../actions/workflows/build-sapphire.yml) in Actions and choose the variant. `all` also makes the zip with every root. It takes about an hour.

The scripts are in [`kernel_platform/ci`](kernel_platform/ci), and the versions of each root in [`build_sapphire_ci.sh`](kernel_platform/ci/scripts/build_sapphire_ci.sh).

## Credits

This kernel exists thanks to the work of:

- **Linux and Google:** the base kernel, [Android Common Kernel](https://android.googlesource.com/kernel/common) (`android17-6.18-lts`).
- **Qualcomm and Xiaomi:** the original source code of the drivers.
- **[zaneeeene](https://github.com/zaneeeene/android_kernel_618_for_sm6225):** the 6.18 project for the SM6225 processor that CronoXRemix starts from.
- **[SanketRohilla](https://github.com/SanketRohilla/android_kernel_xiaomi_sm6225_6.18):** CronoXRemix, the 6.18 kernel for the Redmi Note 12 4G, which has the same processor. The Qualcomm base and the build system come from it.
- **[Angelpro09xd](https://github.com/Angelpro09xd):** FirstKernel. Brought all of that to the Redmi Note 13 4G and ported the drivers specific to this phone.

## License

[GPL-2.0](LICENSE), like the Linux kernel.
