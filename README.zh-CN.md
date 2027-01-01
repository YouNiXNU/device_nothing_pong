<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<!-- Copyright (C) 2026 The YouNiXNU Project -->

<p align="center">
  <a href="README.md">English</a> | 简体中文
</p>

# YouNiXNU pong

[YouNiXNU](https://github.com/YouNiXNU/manifest) 机型仓库：Nothing Phone (2)（`pong`，SM8475 / Cape）。

目标系统：**macOS 27.3 (`26C5035r`)**（`uni_pong-macos27-reference` 与 `uni_pong-macos27-no_cellular`，16K 页）。

SoC 公共仓库：[`YouNiXNU/sm8475_common`](https://github.com/YouNiXNU/sm8475_common)（`hardware/qcom/sm8475`）。

## 未合入 PR 依赖

在以下 PR 合入前，请使用独立完整清单 `manifests/pong-standalone.xml`（`local_manifests/pong-kernel.xml` 为增量清单，不覆盖 `default.xml`）：

| 仓库 | PR | 固定 SHA | 说明 |
| --- | --- | --- | --- |
| `YouNiXNU/build` | [#1](https://github.com/YouNiXNU/build/pull/1) | `0757820a5583fc919f88e50adfe737774d335d05` | 允许 `grub` `boot_menu_theme` 并在 `build` 内置 GRUB/arm64e/ADT/NativeMetal 一次性补丁（无需依赖 `UniXNU` PR/fork） |
| `Chengdong-Yu/UniXNU-pong` | [#6](https://github.com/Chengdong-Yu/UniXNU-pong/pull/6) / [#7](https://github.com/Chengdong-Yu/UniXNU-pong/pull/7)（已合入） | `ee0038f967c3ac83ebe11e7ee1d5511938a2f635` | 平铺 `ethernet-celluar-common` 挂载、`XNU_PONG_CELLULAR=0`、`PONG_SLPI_DIR`、`PONG_IRIS_DEPS`、`lp-sip0 = 2`、NPU 更新 |
| `Chengdong-Yu/uefi-pong` | [#7](https://github.com/Chengdong-Yu/uefi-pong/pull/7)（已合入） | `af5f6927f756cca180b9cbe73c4785d1ffc374e5` | 256 MiB initrd 上限、modem/RMTFS 内存预留与 Menu.c 按键去抖/清空 |
| `YouNiXNU/kernel_common` | [#1](https://github.com/YouNiXNU/kernel_common/pull/1)（可选） | 默认 `829e086c` | 通用 Linux 交叉构建补丁；默认 `829e086c` 已可构建 Pong |

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `device.toml` | 机型标识与 SM8475（`sm8475_common`）平台引用 |
| `BoardConfig.toml` | 启动参数、内核入口、分区布局与 DTB/ADT 配置 |
| `products.toml` | `uni_pong` 产品定义（`macos27`、`config_fragments`、`driver_patches`、`uefi_submodules`、`package`） |
| `configs/pong_macos_defconfig` | 内核 defconfig（链接归档清单拆至 `configs/archives*.config`） |
| `configs/archives.config` / `archives_no_cellular.config` | 完整（18 归档）与 `no_cellular`（17 归档）`CONFIG_XNU_EXTRA_LD_ARCHIVES` |
| `variants/no_cellular.toml` | 移除 `ethernet-celluar-common` 归档与 `pong_modem=1` 元数据（注：`legacy_package.py` 暂不自动从 `board.toml` `kernel_args` 移除变体 boot arg） |
| `dts/pong.dts` | 机型 DTS（引用 `sm8475.dtsi`） |
| `adt/macos27.toml` | ADT 与 payload 配置（`lp-sip0 = 2`） |
| `patches/xnu-12377/` | 56 个机型专属 XNU 补丁与 `series.toml` |
| `patches/drivers/ArmCpu/` | 声明式 CoW 补丁（`PongCpuPolicy.h`、64 个 SPI 槽位、IRQ 风暴防护） |
| `patches/drivers/DarwinBoot/` | 声明式 CoW 补丁（`PongUsbOwnership.h`、启动交接与 DMA） |
| `drivers/PongPower/` | Pong 板级电源与平台资源驱动（覆盖 `external/unixnu-pong/drivers/PongPower`，包含 `pong_rpmh_lock()`/`unlock()`） |
| `local_manifests/` | 面向 `default.xml` 的增量清单（`pong.xml`、`pong-kernel.xml`） |
| `manifests/pong-standalone.xml` | 固定全部未合入 PR SHA 的完整独立清单，用于干净目录纯 GitHub 拉取 |

## 构建

### 1. 从 GitHub 同步干净工作区

```sh
mkdir -p younixnu-pong && cd younixnu-pong
repo init -u https://github.com/YouNiXNU/manifest -b main -m default.xml
curl -fsSL https://raw.githubusercontent.com/YouNiXNU/device_nothing_pong/main/manifests/pong-standalone.xml \
  -o .repo/manifests/pong-standalone.xml
repo init -m pong-standalone.xml
repo sync --no-tags --no-clone-bundle -c -j6
```

待上述 PR 合入 `default.xml` 与各上游主分支后，改用增量清单 `local_manifests/pong-kernel.xml`。

### 2. 需用户自备的输入

GitHub 仓库不包含专有固件、Apple SDK/IPSW 内容或本地工具链，请自行准备并配置对应环境变量/缓存：

- Linux 交叉工具链（`clang`/`lld`/`cctools`、macOS SDK 头文件、UEFI 所需的 `TianoCompress`）
- 外部开源源码缓存（离线/受限网络构建时）：
  - `apple-oss-distributions/Libc`（`899a3b2d52d95d75e05fb286a5e64975ec3de757`，sparse `include`）
  - `llvm/llvm-project`（`58c46bae21181fb4240cf964461bea738d96d50e`，sparse `compiler-rt/lib/profile`、`compiler-rt/include/profile`）
  - `apple-oss-distributions/IONetworkingFamily`（`bb910e2b458939f6b1f53c0fa6907f258b431ea4`）
  - `gregkh/linux`（`458c6079fc1d41d564c37679c8ace02cd83ee817`，sparse `drivers/bus/mhi`、`drivers/net/wireless/ath/ath11k`、`drivers/soc/qcom`、`include`）
  - 可选 `PONG_IRIS_DEPS` 指向缓存的 `QcomIris/deps/linux`（未设置时由 `fetch-sources.py` 在线拉取并校验 SHA-256）
- 专有 Pong 固件与 macOS `26C5035r` 系统输入：
  - `adsp.mbn`、`wifi-fw/qca6490`、`bt-firmware`、`vpu20_4v.mbn`（`PONG_VIDEO_FIRMWARE`）、`tfa98xx.cnt`（`PONG_AUDIO_CONTAINER`）、`isc.dbr`、`data.dbr`
  - `PONG_SLPI_DIR`（含 `PongSlpiFirmware.z` 与 `PongSensorsSeed.z`；仅编译内核可不设，打 ADT `boot_files` 必选）
  - `verified-root-26C5035r`（`App/`、`OS/`、`SystemOS/`），用于 L5 数据/信任打包
  - 按需设置 `PONG_SHENG_ROOT=$PWD/external/refer/UniXNU-sheng`、`PONG_QCA_BLUETOOTH_DIR=$PWD/external/drivers/QcaBluetooth`、`PONG_WIFI_SHARED=$PWD/external/drivers/Ath12kWifi` 与 `PONG_HID_EVENT_SERVICE_ABI`

### 3. 构建（L1-L4）

```sh
source build/envsetup.sh
lunch uni_pong-macos27-reference
m nothing
m dtb
m kernel-prep
m -j16 kernel
```

`no_cellular` 变体：

```sh
lunch uni_pong-macos27-no_cellular
m nothing
m -j16 kernel
```

### 4. UEFI 与打包（L5）

- `products.toml` 将 `external/uefi-deps/Device-Binaries`（`8a0af9f6`）挂为 `Binaries`，并在 `m kernel` 与 `m package` 的 CoW 树中自动应用 `patches/drivers/DarwinBoot/0001-pong-boot-handoff-and-dma.patch`。
- **NativeMetal 缺口**：清单固定上游 `UniXNU/NativeMetal`（`f9a06cd3`），其中不包含 Pong 的 Adreno 730 目标（本地 `pong/a730-r35` / `5bf4200` 分支尚未发布）。完整 L5 打包需外部传入配对的 `--gpu-addon` 与 `--owner-trust-cache`。

## 许可证

BSD-2-Clause-Patent（与 `YouNiXNU/device_xiaomi_sheng` 对齐），详见 [LICENSE](LICENSE)。`patches/` 下导入的补丁保留原始许可证与作者声明；蜂窝以太网模块（`YouNiXNU/ethernet-celluar-common`，挂载于 `external/drivers/ethernet-celluar-common`）独立采用 AGPL-3.0-only。
