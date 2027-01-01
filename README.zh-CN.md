<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<!-- Copyright (C) 2026 The YouNiXNU Project -->

<p align="center">
  <a href="README.md">English</a> | 简体中文
</p>

# YouNiXNU pong

[YouNiXNU](https://github.com/YouNiXNU/manifest) 机型仓库：Nothing Phone (2)（`pong`，SM8475 / Cape）。

目标系统：**macOS 27.3 (`26C5035r`)**（`uni_pong-macos27-reference`，16K 页）。

SoC 公共仓库：[`YouNiXNU/sm8475_common`](https://github.com/YouNiXNU/sm8475_common)（`hardware/qcom/sm8475`）。

## 当前状态

| 阶段 | 状态 | 说明 |
| --- | --- | --- |
| 配置与输入 (L1) | 已验证 | 基于 `build` `49ece72b` 通过 `m nothing` |
| XNU 源码树 (L2) | 已验证 | 100 个 UCK 提交 + 2 SoC + 77 OS + 56 机型补丁 |
| DTB 与 ADT (L3) | 已验证 | `hardware.dtb`（`df4d9e41b6ac`）与归一化 ADT（`d12774fd180c`，25 节点）；单段 DT 已实机验证可启动 |
| 内核与 prelink (L4) | 已验证 | Linux 交叉冷构建：144 MiB `arm64e` `kernel.macho` + 18/18 驱动归档 |
| 打包与启动 (L5) | 已验证（临时启动） | 基于 YouNiXNU `kernel.macho`、`hardware.dtb`、`root-policies.bin` 与 `bootimg` 通过 `fastboot boot` 正常进入 macOS 27.3 |

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `device.toml` | 机型标识与 SM8475（`sm8475_common`）平台引用 |
| `BoardConfig.toml` | 启动参数、内核入口、分区布局与 DTB/ADT 配置 |
| `products.toml` | `uni_pong` 产品定义（`macos27` 内核、prelink、`driver_patches`、`package`） |
| `dts/pong.dts` | 机型 DTS（引用 `sm8475.dtsi`） |
| `adt/macos27.toml` | ADT 与 payload 配置（含 `lp-sip0 = 2`） |
| `configs/pong_macos_defconfig` | 内核 defconfig |
| `patches/xnu-12377/` | 56 个机型专用 XNU 补丁与 `series.toml` |
| `patches/drivers/ArmCpu/` | 声明式 CoW 补丁（`PongCpuPolicy.h`、64 SPI 槽位、IRQ 风暴防护） |
| `local_manifests/` | 本地清单片段（`pong.xml`、`pong-kernel.xml`） |

## 构建

### 1. 同步工作区

轻量 L1-L3 检查使用 `pong.xml`；完整内核、prelink 与打包使用 `pong-kernel.xml`：

```sh
repo init -u https://github.com/YouNiXNU/manifest -b main -m default.xml
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/YouNiXNU/device_nothing_pong/main/local_manifests/pong-kernel.xml \
  -o .repo/local_manifests/pong-kernel.xml
repo sync
```

### 2. 配置与验证 (L1-L3)

```sh
source build/envsetup.sh
lunch uni_pong-macos27-reference
m nothing
m dtb
m kernel-prep
```

### 3. 构建内核 (L4)

```sh
m -j16 kernel
```

产物：`out/uni_pong-macos27/global__reference/kernel/obj/kernel.macho`。

### 4. 打包说明 (L5)

`[product.releases.macos27.package]` 已按 `uni-legacy-package` 声明式对齐；`UniXNU-pong`（当前远端 `c71373df`）、Pong 的 `NativeMetal`（`pong/a730-r35`）分支及 `DarwinBoot` `PongUsbOwnership.h` 覆盖层仍待同步远端。`boot_menu_theme` 设为 `oc-like` 以对齐当前 `build/uni/schema.py`。

## 许可证

BSD-2-Clause-Patent，详见 [LICENSE](LICENSE)。`patches/` 下导入的补丁保留原始许可证与作者声明；蜂窝以太网模块（`external/drivers/EthernetCellular`）独立采用 AGPL-3.0-only。
