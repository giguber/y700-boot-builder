# 工作目录（WORKDIR）— 从哪里开始看什么

> 这是这个仓库的入口导览。新来的人（或 AI）按顺序看，5 分钟就能接手。

---

## 文件地图

| 文件 | 什么时候看 |
|---|---|
| **`README.md`** | 第一次来先看这个：做什么用、怎么跑、刷机步骤 |
| **`KEYFACTS.md`** | 要核对镜像对不对：权威期望值全在里面（sha256/偏移/prop/salt），**不用下 96 MiB** |
| **`PITFALLS.md`** | 要改 workflow、或想弄清“为什么这么写”：8 条真实踩坑 + 6 条已排除的非缺陷 |
| **`WORKDIR.md`**（本文件） | 不知道从哪入手时看这个 |
| `.github/workflows/build-boot.yml` | 唯一构建入口，含 51 项自动验证 |
| `skeleton-y700-hyperos4040.json` | 骨架参数人读版 |
| `testkey.pem` | AOSP testkey（公开密钥材料，不是机密） |

## 最快路径

**只想刷机** → 看 Release `v1.0.0-4.0.4.0` 里的 `boot.img` + `README.md` 第四节。

**要重新做一版** → Releases 不用动，去 Actions 跑 `Build boot (avbtool)`，
参数照 `README.md` 第一节填（kernel_url / kernel_sha256 / require_version / tag）。

**要核对一个镜像对不对** → 拿 `KEYFACTS.md` 里的数比，不用下大文件。

**要改代码** → 先读 `PITFALLS.md`，尤其是 P1（4096 页对齐）和 P3（prop 逐字断言）。

## Release 里有什么

`v1.0.0-4.0.4.0`：

| 资产 | 说明 |
|---|---|
| `boot.img` | 成品（100,663,296 B，sha256 `e360b689…8208`）|
| `BakaSU_v1.0.0_35353.apk` | root 管理器 |
| `ksu_module_susfs.zip` | SUSFS 配置模块 |
| `KEYFACTS.md` / `PITFALLS.md` / `README.md` | 同仓库，方便只下 Release 的人 |

## 当前状态（最后更新 2026-12-29）

- 镜像：静态校验 50 项全过（`verify.txt`），RSA-4096 签名数学验证通过
- 适配：内核版本串 = 设备 `uname -r`，一字不差
- **未验证**：这颗内核没在真机上开机跑过（唯一无法静态消除的风险）
- 回退：9008 刷回移植包 `images/boot.img` 到 `boot_a`，不清数据，不会变砖

## 别做这些

- 别下 `y700-flash-vault` 里那个 `boot-gki.BROKEN-do-not-flash.img`（旧坏镜像，已改名标警）
- 别改 `env:` 里的骨架参数（partition_size / salt / rollback_index / 三个 prop）
- 别加 `|| true`
