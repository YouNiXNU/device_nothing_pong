<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<!-- Copyright (C) 2026 The YouNiXNU Project -->

<p align="center">
  English | <a href="README.zh-CN.md">简体中文</a>
</p>

# YouNiXNU pong

Part of [YouNiXNU](https://github.com/YouNiXNU/manifest). Nothing Phone (2) (`pong`, SM8475 / Snapdragon 8+ Gen 1).

Target: **macOS 27.3 (`26C5035r`)** (`uni_pong-macos27-reference`, 16K pages).

## Layout

| Path | Contents |
| --- | --- |
| `device.toml` | Device identity and SM8475 platform reference (`hardware/qcom/sm8475`) |
| `BoardConfig.toml` | Boot parameters, kernel entry, and DTB/ADT config |
| `products.toml` | `uni_pong` product definition and `macos27` build config |
| `dts/pong.dts` | Board DTS including `sm8475.dtsi` |
| `adt/macos27.toml` | Merged ADT and payload config (includes `lp-sip0 = 2` for ANE helper cache access) |
| `configs/pong_macos_defconfig` | Kernel defconfig |
| `patches/xnu-12377/` | 56 device-specific XNU patches and declarative `series.toml` (common UCK patches deduplicated against `kernel/common`) |
| `local_manifests/` | Local manifest fragments (`pong.xml`, `pong-kernel.xml`) |

## Build (L1-L3)

```sh
source build/envsetup.sh
lunch uni_pong-macos27-reference
m nothing
m dtb
m kernel-prep
```

## License

BSD-2-Clause-Patent. See [LICENSE](LICENSE). Imported files and patches preserve original licenses.
