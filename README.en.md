# FirstKernel-kevxngg

[Español](README.md) · **English**

Linux **6.18.68** kernel for the **Redmi Note 13 4G** (`sapphire` / `sapphiren`, Snapdragon 685).

It is a fork of [FirstKernel-4-Sapphire](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire) by **[Angelpro09xd](https://github.com/Angelpro09xd)**, who created the kernel and ported it to 6.18. This fork adds fixes, more root options and tests on a real phone. The original documentation (source layout, drivers and the 5.15 version) is in [README-FirstKernel.md](README-FirstKernel.md).

**Links:** [Download the kernel](../../actions/runs/52373199132) · [Root managers](#root-managers) · [How to install](#how-to-install) · [How to go back](#how-to-go-back) · [Original project](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire)

## Changes in this fork

**Memory**
- `watermark_scale_factor` is never lower than 30. Some ROMs set it to 1, which leaves almost no free memory in reserve: apps then have to wait and the log fills with memory errors.

**Stability**
- Audio: the file opened by the sound service (`/dev/msm_audio_ion`) is created when the module loads. It used to appear too late: sometimes Android kept waiting for it and the phone took more than 2 minutes to boot.
- Storage: the internal disks are always detected in the same order. Sometimes they swapped names and Android rebooted itself right after booting (`Checkpoint commit failed`).
- `rpm_master_stat` is removed: reading its statistics rebooted the test phone, 3 times out of 3.
- `wlan` and other Qualcomm modules: memory leaks, reference leaks and wrong error checks fixed.
- `qrtr`: more simultaneous lookups, and waiting programs no longer hang when the table is full.
- `qseecom` and `mem_buf`: secure memory and version detection work as on 5.15. The fingerprint and the screen lock depend on them.

**Display and touch**
- High brightness levels and dimming of the sapphire panel. The panel tells the Xiaomi display layer when it sleeps, wakes or changes refresh rate.
- `/sys/android_lcd`, needed by the FPC fingerprint service, is back.
- Safer touch test files: a memory overflow is fixed and they are no longer writable by every app.

**Root and installation**
- Variants with KowSU, KernelSU-Next, SukiSU, KernelSU, BakaSU and no root.
- One zip with every variant, chosen with the volume keys.
- SUSFS 2.4.0 in the BakaSU variant.

CPU and GPU frequencies and the CPU tuning are the original ones. Other settings were tested, but used the same or more power without being smoother.

Some of these fixes come from other public forks and were reviewed before being added. Their authors are kept in the commit history.

## Root managers

The manager is the app that grants root and installs modules. The app and the kernel must use the same KernelSU protocol; otherwise the app asks for an update and works with limits. These versions match:

| Variant | Manager | Download | Status |
|---|---|---|---|
| KowSU | [KowSU](https://github.com/KOWX712/KernelSU) 3.3.2-47 (32814) | [Build 32814](https://github.com/KOWX712/KernelSU/actions/runs/52273005831) (`manager` file, GitHub account needed) or its [Telegram channel](https://t.me/kowsu_build) | Tested on the phone |
| KernelSU-Next | [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) | [v3.4.2](https://github.com/KernelSU-Next/KernelSU-Next/releases/tag/v3.4.2) | Tested on the phone |
| SukiSU-Ultra | [SukiSU](https://github.com/SukiSU-Nova/SukiSU-Nova) | [v3.0.0](https://github.com/SukiSU-Nova/SukiSU-Nova/releases/tag/v3.0.0) | Tested on the phone |
| KernelSU | [KernelSU](https://github.com/tiann/KernelSU) | [v3.3.2](https://github.com/tiann/KernelSU/releases/tag/v3.3.2) | Tested on the phone |
| BakaSU, with SUSFS | [BakaSU](https://github.com/Baka-SU/BakaSU) | [v1.0.0](https://github.com/Baka-SU/BakaSU/releases/tag/v1.0.0) | Tested on the phone |
| NoKSU (no root) | None | | Tested on the phone |

## How to install

### 1. What you need

- A Redmi Note 13 4G (`sapphire` or `sapphiren`) with an **unlocked bootloader**.
- A **recovery that installs zips**. Tested with OrangeFox.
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

1. Sign in to GitHub and open the [28 December 2026 build](../../actions/runs/52373199132). Newer ones are in [Actions](../../actions/workflows/build-sapphire.yml).
2. In **Artifacts**, choose one:
   - `FirstKernel-kevxngg-6.18-all-in-one-sapphire`: every root in one file.
   - `FirstKernel-kevxngg-6.18-<root>-sapphire`: a single root.
3. GitHub wraps it in another zip. **Extract that one first**: the file to install is named `FirstKernel-kevxngg-6.18.68-…-sapphire-….zip`.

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

Restore the five partitions: the kernel and its modules must be of the same version. These steps have not been needed on the test phone yet.

## Tests

Phone: Redmi Note 13 4G (23129RAA4G, 8 GB), Lunaris (Android 16), KowSU variant, 28 December 2026. No other ROM has been tested.

**Checked**
- Boots in 57 s, with SELinux enforcing, root and modules (COPG and Zygisk Next) working.
- Wi-Fi, mobile data, 39 sensors, 7 cameras detected, 120 Hz display and USB charging.
- OrangeFox boots with this kernel and can install it.
- On the first build of this fork: camera preview, speaker, vibration, fingerprint unlock, and short sessions of Fortnite and 8 Ball Pool without crashes.

**Measured**

| Test | Before | After |
|---|---|---|
| Waits for memory, allocating 600 MB | about 340 (value 1, set by the ROM) | 0 (value 30) |
| Time of that same test | 1150 ms | 945 ms |
| Time asleep, unplugged and screen off | not measured | 88 % (232 of 263 s, first build) |
| Opening Settings, average of 5 | 745 ms (5.15) | 679 ms (first build), 798 ms (current) |
| Janky frames, scrolling Settings | 1.77 % (5.15) | 1.72 % (first build), 1.88 % (current) |

The last two rows vary between runs: they mean "the same smoothness as 5.15". Battery life and game performance have **not** been compared with 5.15, so no gain is promised there.

**Not tested:** calls, microphone, Bluetooth audio, IR blaster and USB tethering. NFC has not been tested either: the test phone does not have it.

## Known issues

- **NFC on phones without it:** the ROM's NFC service crashes once on every boot. It also happened on 5.15 and nothing else is affected.
- **Modules after changing root:** with KernelSU-Next and SukiSU they do not load until the second boot. Open the manager and reboot.

Fixed issues are in the notes of each [release](../../releases). If you find another one, open an [issue](../../issues) with your ROM, the root variant and the steps to repeat it.

## How to build

Fork the repository, run [Build FirstKernel-kevxngg 6.18 (sapphire)](../../actions/workflows/build-sapphire.yml) in Actions and choose the variant. `all` also makes the zip with every root. It takes about an hour.

The scripts are in [`kernel_platform/ci`](kernel_platform/ci), and the versions of each root in [`build_sapphire_ci.sh`](kernel_platform/ci/scripts/build_sapphire_ci.sh).

## Credits

[Angelpro09xd](https://github.com/Angelpro09xd), creator of FirstKernel for sapphire.

## License

GPL-2.0, like the Linux kernel.
