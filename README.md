# TWRP device tree — Redmi 13R 5G / 13C 5G / POCO M6 5G (`air`)

Team Win Recovery Project device tree for the Xiaomi `air` family (MediaTek MT6835 Dimensity 6100+), for building a TWRP recovery image from source.

| | |
|---|---|
| Codename | `air` |
| Models | Redmi 13R 5G, Redmi 13C 5G, POCO M6 5G |
| Chipset | MediaTek MT6835 Dimensity 6100+ (6 nm) |
| CPU | 2×2.2 GHz Cortex-A76 + 6×2.0 GHz Cortex-A55 |
| GPU | Mali-G57 MC2 |
| RAM / storage | 4/6/8 GB · 128/256 GB UFS 2.2 |
| Display | IPS LCD, 90 Hz |
| Shipped Android | 13 (API 33) |
| Partitioning | dynamic partitions + virtual A/B |
| Boot header | v4 |

## What is in the tree

| Path | What |
|---|---|
| `BoardConfig.mk` | board config: `TARGET_BOARD_PLATFORM := mt6835`, kernel base `0x3fff8000`, page size 4096, boot header v4, prebuilt DTB |
| `device.mk` | shipping API 33, dynamic partitions, virtual A/B (`virtual_ab_ota.mk`) |
| `twrp_air.mk` | the product makefile; lunch target is `twrp_air-eng` |
| `AndroidProducts.mk` | declares the product and the lunch choice |
| `recovery/` | recovery root files |
| `prebuilt/` | prebuilt kernel DTB used by `BOARD_MKBOOTIMG_ARGS` |
| `bootctrl/`, `mtk_plpath_utils/` | boot control HAL and MediaTek partition-path helpers |
| `system.prop` | system properties |

## Build

TWRP minimal manifest, then:

```sh
# from the root of your TWRP source tree
git clone https://github.com/vbs-0/twrp_xiaomi_air device/xiaomi/air

source build/envsetup.sh
lunch twrp_air-eng
mka recoveryimage
```

The image lands in `out/target/product/air/recovery.img`.

Requirements: a Linux build host (or WSL2), ~100 GB of disk, and the usual AOSP dependencies (`repo`, JDK 11, `libncurses`, `libssl`, …). The device uses a prebuilt DTB, so no kernel source is needed.

## Flash

```sh
adb reboot bootloader
fastboot flash recovery recovery.img        # or: fastboot boot recovery.img to try it first
fastboot reboot recovery
```

On virtual-A/B devices recovery often lives in the boot ramdisk rather than a `recovery` partition — check `fastboot getvar all` for your firmware before flashing, and keep a copy of the stock `boot.img`.

## Notes

- `BoardConfig.mk` expects the tree at `device/xiaomi/air`; change `DEVICE_PATH` if you place it elsewhere.
- Status: work in progress. The tree is not a finished, daily-driver recovery — treat the build as a starting point and verify decryption and internal storage on your own firmware version.
- Related repositories: [`device_xiaomi_air`](https://github.com/vbs-0/device_xiaomi_air) (ROM device tree), [`vendor_xiaomi_air`](https://github.com/vbs-0/vendor_xiaomi_air) (blobs), [`air-kernel`](https://github.com/vbs-0/air-kernel) (stock kernel pieces).

## Credits

Created by vbs ND · Telegram [@vbs_1](https://t.me/vbs_1)

```
Copyright (C) 2024 The TWRP Open Source Project
SPDX-License-Identifier: Apache-2.0
```
