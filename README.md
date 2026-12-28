# FirstKernel-kevxngg

Linux **6.18.68** kernel for the **Redmi Note 13 4G** (`sapphire` / `sapphiren`, Snapdragon 685).

It is a fork of [FirstKernel-4-Sapphire](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire) by **[Angelpro09xd](https://github.com/Angelpro09xd)**, who created the kernel and ported it to 6.18. This fork adds fixes, more root options and tests on a real phone. The original documentation (source layout, drivers, the 5.15 tree) is in [README-FirstKernel.md](README-FirstKernel.md).

**Links:** [Download the kernel](../../actions/workflows/build-sapphire.yml) · [Root manager apps](#variants) · [How to install](#install) · [Original project](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire)

## Changes in this fork

**Memory**
- `watermark_scale_factor` is never lower than 30. Some ROMs set it to 1, which leaves almost no free memory in reserve: apps then wait for memory and the log fills with allocation failures.

**Stability**
- `rpm_master_stat` is removed: reading its statistics rebooted the test phone, 3 times out of 3.
- `wlan` and other Qualcomm modules: memory leaks, reference leaks and wrong null/error checks fixed.
- `qrtr`: more simultaneous lookups, and waiting clients no longer hang when the table is full.
- `qseecom` and `mem_buf`: secure memory and version detection work as on 5.15. The fingerprint and the screen lock depend on them.

**Display and touch**
- High brightness levels and dimming of the sapphire panel; the panel now tells the Xiaomi display layer when it sleeps, wakes or changes refresh rate.
- `/sys/android_lcd`, needed by the FPC fingerprint service, is back.
- Safer touch test and debug nodes: a stack overflow is fixed and they are no longer writable by every app.

**Root and packaging**
- Variants for KowSU, KernelSU-Next, SukiSU-Ultra, KernelSU, BakaSU and no root.
- One zip with every variant, chosen with the volume keys.
- SUSFS 2.4.0 in the BakaSU variant.

CPU and GPU frequencies and the governor tuning are the original ones. Other governor settings were tested and used the same or more power without being smoother.

Some of these fixes come from other public forks and were reviewed before being added. Their authors are kept in the commit history.

## Variants

The manager app and the kernel must use the same KernelSU protocol. With another version the app asks for an update and works with limits.

| Variant | Manager app | Download the app | Status |
|---|---|---|---|
| `kowsu` (default) | [KowSU](https://github.com/KOWX712/KernelSU) 3.3.2-47 (32814) | [build 32814](https://github.com/KOWX712/KernelSU/actions/runs/52273005831) (`manager` file, GitHub login) or the [Telegram channel](https://t.me/kowsu_build) | Tested on the phone |
| `ksunext` | [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) v3.4.2 | [v3.4.2](https://github.com/KernelSU-Next/KernelSU-Next/releases/tag/v3.4.2) | Not tested on the phone yet |
| `sukisu` | [SukiSU](https://github.com/SukiSU-Nova/SukiSU-Nova) v3.0.0 | [v3.0.0](https://github.com/SukiSU-Nova/SukiSU-Nova/releases/tag/v3.0.0) | Not tested on the phone yet |
| `ksu` | [KernelSU](https://github.com/tiann/KernelSU) v3.3.2 | [v3.3.2](https://github.com/tiann/KernelSU/releases/tag/v3.3.2) | Not tested on the phone yet |
| `bakasu` | [BakaSU](https://github.com/Baka-SU/BakaSU) v1.0.0, with SUSFS 2.4.0 | [v1.0.0](https://github.com/Baka-SU/BakaSU/releases/tag/v1.0.0) | Not tested on the phone yet |
| `noksu` | none | | Not tested on the phone yet |

Where there are several files, choose the one for `arm64-v8a`. Install only the app of the variant you use, and do not use its "Install" button: the root is already in the kernel.

## Tests

Phone: Redmi Note 13 4G (23129RAA4G, 8 GB), Lunaris (Android 16), KowSU variant, 28 December 2026. No other ROM has been tested.

**Checked**
- Boots in 57 s, SELinux enforcing, root and modules (COPG, Zygisk Next) active.
- Wi-Fi, mobile data, 39 sensors, 7 camera devices, 120 Hz display and USB charging.
- OrangeFox boots with this kernel and can install it.
- On the first build of this fork: camera preview, speaker, vibration, fingerprint unlock, and short sessions of Fortnite and 8 Ball Pool without crashes.

**Measured**

| Test | Before | After |
|---|---|---|
| Waits for memory, allocating 600 MB | about 340 (value 1, set by the ROM) | 0 (value 30) |
| Time of that same test | 1150 ms | 945 ms |
| Time asleep, screen off and unplugged | not measured | 88 % (232 of 263 s, first build) |
| Opening Settings, average of 5 | 745 ms (5.15) | 679 ms (first build), 798 ms (current) |
| Janky frames, scrolling Settings | 1.77 % (5.15) | 1.72 % (first build), 1.88 % (current) |

The last two rows vary between runs: read them as "the same smoothness as 5.15". Battery life and game performance have **not** been compared with 5.15, so no gain is claimed there.

**Not tested:** calls, microphone, Bluetooth audio, IR blaster and USB tethering. NFC has not been tested either: the test phone has no NFC.

## Install

You need an unlocked bootloader and a recovery that installs zips, such as OrangeFox.

1. Back up `boot`, `vendor_boot`, `vendor_dlkm`, `vbmeta` and `vbmeta_system` of your active slot, and keep the copy on a computer.
2. Download the zip from the latest successful run in [Actions](../../actions/workflows/build-sapphire.yml) (GitHub login needed). GitHub wraps it in another zip: extract that one first.
3. Install the `FirstKernel-kevxngg-…-sapphire-….zip` file from recovery.
4. With the all-in-one zip, press **volume −** to move to the next root and **volume +** to install it. If nothing is pressed for 90 seconds, it stops without changing anything.
5. Reboot and install the manager app of your variant.

The installer replaces the kernel, its modules in `vendor_boot` and `vendor_dlkm`, and turns off verification in `vbmeta` and `vbmeta_system`. It does not touch your data.

**To go back**, restore the partitions you saved, all from the same backup.

## Build

Run the [Build FirstKernel-kevxngg 6.18 (sapphire)](../../actions/workflows/build-sapphire.yml) workflow in your fork and choose the variant; `all` also makes the all-in-one zip. It takes about an hour.

The build scripts are in [`kernel_platform/ci`](kernel_platform/ci). The versions of each root are pinned in [`build_sapphire_ci.sh`](kernel_platform/ci/scripts/build_sapphire_ci.sh).

## Credits

[Angelpro09xd](https://github.com/Angelpro09xd), creator of FirstKernel for sapphire.

## License

GPL-2.0, like the Linux kernel.
