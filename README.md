# Y700 四代 · HyperOS 4.0.4.0 · GKI Root 刷机包

**一句话**：这个文件夹里就是你现在要用的东西 —— 9008 刷 `boot.img` 到 `boot_a`，开机就有内核态 root。

---

## 一、现在要刷的（就这 4 个文件）

| 文件 | 大小 | 说明 |
|---|---:|---|
| **`boot.img`** | 100,663,296 B | **刷这个** → `boot_a` |
| `BakaSU_v1.0.0_35353.apk` | 11,227,592 B | root 管理器，刷完开机后安装 |
| `ksu_module_susfs.zip` | 911,676 B | SUSFS 隐藏配置模块，管理器里刷 |
| `verify.txt` | — | 本次镜像的完整验证报告 |
| `source/Image-6.6.118-KSU35304` | 37,001,728 B | 内核原件（重建时用，不必刷） |

**sha256（刷前核对）**

```
b4370524ce710086fef30daf87482632b0b00c569d804bd9b27f3489c3da4fea  boot.img
8ce12e8b723688d621de829dce4236a96caa9381f4e3d615ee94799da4cd7be7  BakaSU_v1.0.0_35353.apk
56af4807b7ceceb93dad0bdcc4897882a7f033ce6701a17b788db4e24a5704cc  ksu_module_susfs.zip
```

---

## 二、刷机步骤

1. **进 9008**：平板完全关机 → 按住「音量上 + 音量下」→ 插 USB
2. **只刷 `boot_a`**，写入 `boot.img`
   - ⚠ 不要碰 `boot_b`
   - ⚠ 不要用 XML 模式重刷整包
3. 刷完重启。**第一次开机 1~3 分钟属正常**
4. 开机后装 `BakaSU_v1.0.0_35353.apk` → 打开应该显示「内核已安装」
5. 管理器里「模块」→ 从本地安装 → 选 `ksu_module_susfs.zip` → 重启
6. 打开 SUSFS WebUI 配隐藏项

**回退**：9008 刷回移植包自带的 `images/boot.img` 到 `boot_a`（不清数据，不会变砖）。

---

## 三、这个镜像是什么

| 项 | 值 |
|---|---|
| 适用机型 | 联想拯救者 Y700 四代（TB322FC / elden / SM8750P） |
| 适用系统 | HyperOS 4.0.4.0（GUF296 移植包，Android 17） |
| 内核版本串 | `6.6.118-android15-8-g350f378eb496-ab14943902-4k` |
| 内核来源 | qingjiu1337 `KSU35304-6.6.118-24` 的 `Image-6.6.118-KSU35304` |
| Root | CONFIG_KSU=y（BakaSU / KernelSU 系，CONFIG_KSU_MULTI_MANAGER_SUPPORT=y） |
| 隐藏 | CONFIG_KSU_SUSFS=y + 10 项子功能全 y（编进内核，不是模块） |
| 签名 | AVB SHA256_RSA4096 + AOSP testkey（公钥 sha1 `2597c218…f011`） |
| rollback_index | 1769904000（与移植包内 boot.img 一致） |
| 布局 | boot header v4 / header_size 1584 / ramdisk 0 / cmdline 空 |
| 内核起点 | **4096（页对齐）** ← 这是上一版出错的点 |
| 制作方式 | **GitHub Actions + avbtool 1.3.0**（不是手写字节） |

---

## 四、怎么重做一版（换内核时用）

**不用再建流程，已经在仓库里了：**

```
https://github.com/giguber/y700-boot-builder
文件：.github/workflows/build-boot.yml
```

打开仓库 → Actions → `Build boot (avbtool) — Y700 HyperOS 4.0.4.0` → **Run workflow**，填 4 个参数：

| 参数 | 说明 | 当前值 |
|---|---|---|
| `kernel_url` | 新内核 Image 的直链 | qingjiu1337 的 Image |
| `kernel_sha256` | 内核 sha256（留空则自动计算） | `167cbff7…54d4` |
| `require_version` | **必须含的版本串，不符直接红叉** | `6.6.118-…-ab14943902-4k` |
| `tag` | 产物命名 | 随便，如 `v2` |

跑完在 Actions 的 Artifact 里下 `boot-<tag>.zip`，解出的 `boot.img` 就是成品。

**骨架参数（rollback / salt / props / 分区大小）已经固化在 workflow 里，不用管。**
仓库里还有 `testkey.pem`（AOSP testkey，公开密钥材料）。

如果骨架要改（比如换包/换系统版本），改 workflow 里这三处：

```
--partition_size 100663296
--rollback_index 1769904000
--salt 9fe4df8bcf60c6cc8b644594fd366a1cd96fe802f26d83e3ea62cf2a6d54faca
--prop com.android.build.boot.os_version:15
--prop com.android.build.boot.fingerprint:Xiaomi/piano/piano:15/...
--prop com.android.build.boot.security_patch:2026-02-01
```

---

## 五、验证标准（每次出镜像必须过）

workflow 里自动跑了这几项，人工复查也照这个来：

| 检查 | 判据 |
|---|---|
| 内核区 | `d[4096:4096+kernel_size]` 与输入的 Image **逐字节相同** |
| 页对齐 | `1584..4096` 全零，内核起点 = 4096 |
| magic | @4096 是 `MZ`，@4096+56 是 `ARMd` |
| 分区哈希 | `sha256(salt + d[:orig_size])` == descriptor 里的 digest |
| AVB 签名 | SHA256_RSA4096 用 testkey 公钥验通过 |
| vbmeta hash | header 的 hash 字段 == `sha256(header256 + aux_block)` |
| 唯一性 | 全镜像只有一个 `AVB0`、一个 `AVBf` |
| 内核配置 | 13 项 KSU/SUSFS 全 `=y`，LOCALVERSION 对得上 |

本次报告：`verify.txt`（43 项全 PASS）。

---

## 六、踩过的坑（别再犯）

| 坑 | 后果 | 教训 |
|---|---|---|
| 内核起点算成 **4088**（忘了补零到 4096） | 内核 MZ 头被切掉 8 字节 → **卡开机** | 必须页对齐；用 `mkbootimg`/avbtool，别手写偏移 |
| 重签后忘了更新 vbmeta 的 **hash 字段** | vbmeta 自身不自洽 | 用 `avbtool add_hash_footer`，它会一起算 |
| 只做"自洽性验证" | 错位 8 字节的镜像签名照样通过 | 必做「内核 vs 上游逐字节对比」 |
| 手写解析脚本偏移算错 | 报假错/读假值 | 每次同时验一个已知正确的参照物 |
