# KEYFACTS — KSU35354 版（与 35304 并存）

## 本次产物（2026-12-29）

| 项 | 值 |
|---|---|
| boot.img | 100,663,296 B / sha256 `5a71f706677f0a7eeaed62395dd565fb0c7ae0f9cad2d6047333c658337994cb` |
| 内核 Image | `Image-6.6.118-KSU35354` 37,001,728 B / sha256 `9c223006aac2f72e33dfb90852d96259ce9963c75c1c909aeaa3cf21b9de93ef` |
| 管理器 APK | `BakaSU_v1.0.0_35354-arm64-v8a-release.apk` 11,227,592 B / sha256 `738d8625a65ae5a907423805382615082015b0f361b368804944da1fdb2d0fe0` |

## 版本对应（均 BakaSU 官方 main 提交）

| KSU_VERSION | 提交 | 日期 UTC |
|---|---|---|
| 35354 | `177b0144` | 2026-12-27 15:07 |
| 35353 | `591cb528` | 2026-12-26 07:39 |
| 35304 | 早期 6.6.118 之前 | 2026-12-06 |

公式：`KSU_VERSION := 30000 + git rev-list --count HEAD + 700`

## 校验（15 项全过）

- `len==100663296`
- header ANDROID! / v4 / 1584
- kernel_size 37001728
- kernel@4096 == Image35354
- MZ@4096 + ARMd
- 1584..4096 全 0
- orig_size 37005824 / voff 37007360 / vsz 2368
- AVB0 + AVBf
- 256+576+1536==2368
- header hash ok
- rollback 1769904000
- salt == 原版 `9fe4df8b...`
- digest = sha256(salt+pre-37005824) = c1f5987e...
- fingerprint prop WPYCNXM
- sha256 5a71f706...94cb

## 内核配置

与 35304 逐项相同（KSU / SUSFS / MULTI_MANAGER / MODVERSIONS / LOCALVERSION 等 13 项）。
唯一差异：35354 去掉了 35304 中的 `CONFIG_KSU_TOOLKIT_SUPPORT`（上游已移除）。

## 管理器签名

两个 APK 证书长度 0x0377 (887)，sha256 `d3469712b6214462764a1d8d3e5cbe1d6819a0b629791b9f4101867821f1df64`，
与内核白名单 `EXPECTED_HASH_BAKASU` 完全匹配。
