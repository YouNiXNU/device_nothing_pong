<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<!-- Copyright (C) 2026 The YouNiXNU Project -->

<p align="center">
  English | <a href="README.zh-CN.md">简体中文</a>
</p>

# YouNiXNU pong

Part of [YouNiXNU](https://github.com/YouNiXNU/manifest). Nothing Phone (2) (`pong`, SM8475 / Cape).

Target: **macOS 27.3 (`26C5035r`)** (`uni_pong-macos27-reference`, 16K pages).

SoC repository: [`YouNiXNU/sm8475_common`](https://github.com/YouNiXNU/sm8475_common) (`hardware/qcom/sm8475`).

## Status

| Feature | Status | Details |
| --- | --- | --- |
| Config & inputs (L1) | Verified | `m nothing` passes against `build` `49ece72b` |
| XNU source tree (L2) | Verified | 100 UCK commits + 2 SoC + 77 OS + 56 device patches |
| DTB & ADT (L3) | Verified | `hardware.dtb` (`df4d9e41b6ac`) and normalized ADT (`d12774fd180c`, 25 nodes); single-range DT boots on device |
| Kernel & prelink (L4) | Verified | Clean Linux cross-build: 144 MiB `arm64e` `kernel.macho` + 18/18 driver archives |
| Packaging & boot (L5) | Verified (temporary boot) | Boots macOS 27.3 via `fastboot boot` using YouNiXNU `kernel.macho`, `hardware.dtb`, `root-policies.bin`, and `bootimg` |

## Layout

| Path | Contents |
| --- | --- |
| `device.toml` | Device identity and SM8475 (`sm8475_common`) platform reference |
| `BoardConfig.toml` | Boot arguments, kernel entry, partition layout, and DTB/ADT config |
| `products.toml` | `uni_pong` product definition (`macos27` kernel, prelink, `driver_patches`, `package`) |
| `dts/pong.dts` | Board DTS including `sm8475.dtsi` |
| `adt/macos27.toml` | ADT and payload config (includes `lp-sip0 = 2`) |
| `configs/pong_macos_defconfig` | Kernel defconfig |
| `patches/xnu-12377/` | 56 device-specific XNU patches and `series.toml` |
| `patches/drivers/ArmCpu/` | Declarative CoW patch (`PongCpuPolicy.h`, 64 SPI slots, IRQ storm guard) |
| `local_manifests/` | Local manifest fragments (`pong.xml`, `pong-kernel.xml`) |

## Build

### 1. Sync workspace

Use `pong.xml` for lightweight L1-L3 checks, or `pong-kernel.xml` for kernel, prelink, and packaging:

```sh
repo init -u https://github.com/YouNiXNU/manifest -b main -m default.xml
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/YouNiXNU/device_nothing_pong/main/local_manifests/pong-kernel.xml \
  -o .repo/local_manifests/pong-kernel.xml
repo sync
```

### 2. Configure and verify (L1-L3)

```sh
source build/envsetup.sh
lunch uni_pong-macos27-reference
m nothing
m dtb
m kernel-prep
```

### 3. Build kernel (L4)

```sh
m -j16 kernel
```

Output: `out/uni_pong-macos27/global__reference/kernel/obj/kernel.macho`.

### 4. Packaging (L5)

`[product.releases.macos27.package]` declares the YouNiXNU packaging layout (`uni-legacy-package`). Note that companion repo `UniXNU-pong` (`c71373df`), Pong's `NativeMetal` (`pong/a730-r35`) branch, and Pong's `DarwinBoot` `PongUsbOwnership.h` overlay are still tracked locally pending upstream sync; `boot_menu_theme` is set to `oc-like` to match `build/uni/schema.py`.

## License

BSD-2-Clause-Patent. See [LICENSE](LICENSE). Imported files and patches under `patches/` keep their original licenses and authorship notices. Cellular Ethernet (`external/drivers/EthernetCellular`) is licensed separately under AGPL-3.0-only.
