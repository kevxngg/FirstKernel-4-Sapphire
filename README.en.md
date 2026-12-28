# FirstKernel-kevxngg

[Español](README.md) · **English**

Linux **6.18.68** kernel for the **Redmi Note 13 4G** (`sapphire` / `sapphiren`, Snapdragon 685).

It is a fork of [FirstKernel-4-Sapphire](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire) by **[Angelpro09xd](https://github.com/Angelpro09xd)**, the creator of FirstKernel, who adapted it to 6.18 for this phone. This fork adds fixes and more root options. The original documentation (source layout, drivers and the 5.15 version) is in [README-FirstKernel.md](README-FirstKernel.md).

**Links:** [Root managers](#root-managers) · [Known issues](#known-issues) · [Original project](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire)

## Changes in this fork

**Memory**
- `watermark_scale_factor` is never lower than 30. Some ROMs set it to 1, which leaves almost no free memory in reserve: apps then have to wait and the log fills with memory errors.

**Stability**
- Audio: the file opened by the sound service (`/dev/msm_audio_ion`) is created when the module loads. It used to appear too late: sometimes Android kept waiting for it and the phone took more than 2 minutes to boot.
- Storage: the internal disks are always detected in the same order. Sometimes they swapped names and Android rebooted itself right after booting (`Checkpoint commit failed`).
- `rpm_master_stat` is removed: reading its statistics rebooted the phone.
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

CPU and GPU frequencies and the CPU tuning are the original ones.

Some of these fixes come from other public forks and were reviewed before being added. Their authors are kept in the commit history.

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

## Known issues

- **NFC on phones without it:** the ROM's NFC service crashes once on every boot. It also happened on 5.15 and nothing else is affected.
- **Modules after changing root:** with KernelSU-Next and SukiSU they do not load until the second boot. Open the manager and reboot.

If you find another one, open an [issue](../../issues) with your ROM, the root variant and the steps to repeat it.

## How to build

Fork the repository, run [Build FirstKernel-kevxngg 6.18 (sapphire)](../../actions/workflows/build-sapphire.yml) in Actions and choose the variant. `all` also makes the zip with every root. It takes about an hour.

The scripts are in [`kernel_platform/ci`](kernel_platform/ci), and the versions of each root in [`build_sapphire_ci.sh`](kernel_platform/ci/scripts/build_sapphire_ci.sh).

## Credits

[Angelpro09xd](https://github.com/Angelpro09xd), creator of FirstKernel for sapphire.

## License

GPL-2.0, like the Linux kernel.
