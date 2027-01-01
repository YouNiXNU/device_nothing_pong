<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<!-- Copyright (C) 2026 The YouNiXNU Project -->

<p align="center">
  English | <a href="README.zh-CN.md">简体中文</a>
</p>

# YouNiXNU pong

Part of [YouNiXNU](https://github.com/YouNiXNU/manifest). Nothing Phone (2) (`pong`, SM8475 / Cape).

Target: **macOS 27.3 (`26C5035r`)** (`uni_pong-macos27-reference` and `uni_pong-macos27-no_cellular`, 16K pages).

SoC repository: [`YouNiXNU/sm8475_common`](https://github.com/YouNiXNU/sm8475_common) (`hardware/qcom/sm8475`).

## Open PR Dependencies

Until the following pull requests merge, use `manifests/pong-standalone.xml` (additive `local_manifests/pong-kernel.xml` does not override `default.xml`):

| Repo | PR | Pinned SHA | Purpose |
| --- | --- | --- | --- |
| `YouNiXNU/build` | [#1](https://github.com/YouNiXNU/build/pull/1) | `0757820a5583fc919f88e50adfe737774d335d05` | Accept `grub` `boot_menu_theme` and bundle disposable `unixnu` GRUB/arm64e/ADT/NativeMetal overlay patches (no `UniXNU` PR/fork needed) |
| `Chengdong-Yu/UniXNU-pong` | [#6](https://github.com/Chengdong-Yu/UniXNU-pong/pull/6) / [#7](https://github.com/Chengdong-Yu/UniXNU-pong/pull/7) (merged) | `ee0038f967c3ac83ebe11e7ee1d5511938a2f635` | Flat `ethernet-celluar-common` mount, `XNU_PONG_CELLULAR=0`, `PONG_SLPI_DIR`, `PONG_IRIS_DEPS`, `lp-sip0 = 2`, NPU updates |
| `Chengdong-Yu/uefi-pong` | [#7](https://github.com/Chengdong-Yu/uefi-pong/pull/7) (merged) | `af5f6927f756cca180b9cbe73c4785d1ffc374e5` | 256 MiB initrd cap, modem/RMTFS reservations, and Menu.c key-drain/debounce |
| `YouNiXNU/kernel_common` | [#1](https://github.com/YouNiXNU/kernel_common/pull/1) (optional) | `829e086c` default | Generic Linux cross-build patches; default `829e086c` already builds Pong |

## Layout

| Path | Contents |
| --- | --- |
| `device.toml` | Device identity and SM8475 (`sm8475_common`) platform reference |
| `BoardConfig.toml` | Boot arguments, kernel entry, partition layout, and DTB/ADT config |
| `products.toml` | `uni_pong` product definition (`macos27`, `config_fragments`, `driver_patches`, `uefi_submodules`, `package`) |
| `configs/pong_macos_defconfig` | Kernel defconfig (link archive lists split into `configs/archives*.config`) |
| `configs/archives.config` / `archives_no_cellular.config` | Full (18 archives) vs `no_cellular` (17 archives) `CONFIG_XNU_EXTRA_LD_ARCHIVES` |
| `variants/no_cellular.toml` | Disables `ethernet-celluar-common` archive and `pong_modem=1` metadata (note: `legacy_package.py` does not rewrite `board.toml` `kernel_args` for variant removals) |
| `dts/pong.dts` | Board DTS including `sm8475.dtsi` |
| `adt/macos27.toml` | ADT and payload config (`lp-sip0 = 2`) |
| `patches/xnu-12377/` | 56 device-specific XNU patches and `series.toml` |
| `patches/drivers/ArmCpu/` | Declarative CoW patch (`PongCpuPolicy.h`, 64 SPI slots, IRQ storm guard) |
| `patches/drivers/DarwinBoot/` | Declarative CoW patch (`PongUsbOwnership.h`, boot handoff and DMA) |
| `drivers/PongPower/` | Pong board power/platform resources driver (overrides `external/unixnu-pong/drivers/PongPower`, adds `pong_rpmh_lock()`/`unlock()`) |
| `local_manifests/` | Additive overlays for `default.xml` (`pong.xml`, `pong-kernel.xml`) |
| `manifests/pong-standalone.xml` | Complete standalone manifest pinning all open PR SHAs for fresh GitHub-only sync |

## Build

### 1. Sync from GitHub (fresh workspace)

```sh
mkdir -p younixnu-pong && cd younixnu-pong
repo init -u https://github.com/YouNiXNU/manifest -b main -m default.xml
curl -fsSL https://raw.githubusercontent.com/YouNiXNU/device_nothing_pong/main/manifests/pong-standalone.xml \
  -o .repo/manifests/pong-standalone.xml
repo init -m pong-standalone.xml
repo sync --no-tags --no-clone-bundle -c -j6
```

Once the open PRs merge into `default.xml` and upstream `main`, use `local_manifests/pong-kernel.xml` as an additive overlay instead.

### 2. Required User-Supplied Inputs

Source repositories on GitHub do not redistribute proprietary firmware, Apple SDK/IPSW content, or local toolchains. Provide these via environment variables / local caches:

- Linux cross toolchain (`clang`/`lld`/`cctools`, macOS SDK headers, `TianoCompress` for UEFI)
- External OSS source caches (if building offline or behind restricted network):
  - `apple-oss-distributions/Libc` (`899a3b2d52d95d75e05fb286a5e64975ec3de757`, sparse `include`)
  - `llvm/llvm-project` (`58c46bae21181fb4240cf964461bea738d96d50e`, sparse `compiler-rt/lib/profile`, `compiler-rt/include/profile`)
  - `apple-oss-distributions/IONetworkingFamily` (`bb910e2b458939f6b1f53c0fa6907f258b431ea4`)
  - `gregkh/linux` (`458c6079fc1d41d564c37679c8ace02cd83ee817`, sparse `drivers/bus/mhi`, `drivers/net/wireless/ath/ath11k`, `drivers/soc/qcom`, `include`)
  - Optional `PONG_IRIS_DEPS` pointing to cached `QcomIris/deps/linux` (otherwise fetched and SHA-256 verified by `fetch-sources.py`)
- Proprietary Pong firmware & macOS `26C5035r` root/IPSW inputs:
  - `adsp.mbn`, `wifi-fw/qca6490`, `bt-firmware`, `vpu20_4v.mbn` (`PONG_VIDEO_FIRMWARE`), `tfa98xx.cnt` (`PONG_AUDIO_CONTAINER`), `isc.dbr`, `data.dbr`
  - `PONG_SLPI_DIR` containing `PongSlpiFirmware.z` and `PongSensorsSeed.z` (optional for kernel-only builds, required for ADT `boot_files`)
  - `verified-root-26C5035r` (`App/`, `OS/`, `SystemOS/`) for L5 data/trust packaging
  - Set `PONG_SHENG_ROOT=$PWD/external/refer/UniXNU-sheng`, `PONG_QCA_BLUETOOTH_DIR=$PWD/external/drivers/QcaBluetooth`, `PONG_WIFI_SHARED=$PWD/external/drivers/Ath12kWifi`, and `PONG_HID_EVENT_SERVICE_ABI` as needed

### 3. Build (L1-L4)

```sh
source build/envsetup.sh
lunch uni_pong-macos27-reference
m nothing
m dtb
m kernel-prep
m -j16 kernel
```

For the no-cellular variant:

```sh
lunch uni_pong-macos27-no_cellular
m nothing
m -j16 kernel
```

### 4. UEFI & Packaging (L5)

- `products.toml` mounts `external/uefi-deps/Device-Binaries` (`8a0af9f6`) at `Binaries` and applies `patches/drivers/DarwinBoot/0001-pong-boot-handoff-and-dma.patch` via CoW during both `m kernel` and `m package`.
- **NativeMetal gap**: `pong-kernel.xml` / `pong-standalone.xml` pin upstream `UniXNU/NativeMetal` (`f9a06cd3`), which does not contain Pong's Adreno 730 target (local `pong/a730-r35` / `5bf4200` fork is unpublished). Supply a paired `--gpu-addon` and `--owner-trust-cache` for full L5 packaging.

## License

BSD-2-Clause-Patent (aligned with `YouNiXNU/device_xiaomi_sheng`). See [LICENSE](LICENSE). Imported files and patches under `patches/` keep their original licenses and authorship notices. Cellular Ethernet (`YouNiXNU/ethernet-celluar-common`, mounted at `external/drivers/ethernet-celluar-common`) is licensed separately under AGPL-3.0-only.
