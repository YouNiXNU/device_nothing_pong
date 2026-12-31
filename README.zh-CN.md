<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<!-- Copyright (C) 2026 The YouNiXNU Project -->

<p align="center">
  <a href="README.md">English</a> | 简体中文
</p>

# YouNiXNU pong

属于 [YouNiXNU](https://github.com/YouNiXNU/manifest)。Nothing Phone (2)（`pong`，SM8475 / 骁龙 8+ Gen 1）。

目标：**macOS 27.3（`26C5035r`）**（`uni_pong-macos27-reference`，16K 页）。

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `device.toml` | 设备标识与 SM8475 平台引用（`hardware/qcom/sm8475`） |
| `BoardConfig.toml` | 启动参数、内核入口与 DTB/ADT 配置 |
| `products.toml` | `uni_pong` 产品定义与 `macos27` 构建配置 |
| `dts/pong.dts` | 板级 DTS（引用 `sm8475.dtsi`） |
| `adt/macos27.toml` | ADT 与 payload 配置（含 `lp-sip0 = 2` 以支持 ANE helper 访问缓存） |
| `configs/pong_macos_defconfig` | 内核 defconfig |
| `patches/xnu-12377/` | 56 条设备专用 XNU 补丁与声明式 `series.toml`（已去除并入 `kernel/common` 的通用补丁） |
| `local_manifests/` | 本地清单片段（`pong.xml`、`pong-kernel.xml`） |

## 构建（L1-L3）

```sh
source build/envsetup.sh
lunch uni_pong-macos27-reference
m nothing
m dtb
m kernel-prep
```

## 许可证

BSD-2-Clause-Patent，详见 [LICENSE](LICENSE)。导入的文件与补丁保留各自原有许可证。
