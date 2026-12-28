# 关键字段快照（KEYFACTS）— 不用再下载 96 MiB 镜像就能核对

> 这份是**权威期望值**。任何新产出的 boot.img，拿这几项去比，相等就对，不等就是错。
> 不要为了拿这些折再去下整个 96 MiB 文件——这里已经有全部数字。

---

## 一、身份

| 项 | 值 |
|---|---|
| 机型 | 联想拯救者 Y700 四代（TB322FC / elden / SM8750P） |
| 系统 | HyperOS 4.0.4.0 移植包（Android 17） |
| 槽位 | boot_a |

## 二、成品（本轮修完版）

| 项 | 值 |
|---|---|
| 文件 | `boot.img` |
| 长度 | `100663296`（96 MiB，= boot_a 分区大小） |
| **sha256** | `e360b6895f767a65e075703a4c874088a5e01cb3cd653efabbaec1c240e48208` |
| 来源 | Actions run `52367368448`，artifact `boot-v4` |
| 上一版（有 fingerprint 错字，已废） | sha256 `b4370524…a4fea` |

## 三、boot header（v4）逐字段

| 偏移 | 字段 | 值 |
|---|---:|---|
| 0 | magic | `ANDROID!` |
| 8 | kernel_size | `37001728` |
| 12 | kernel_addr | `0` |
| 16 | ramdisk_size | `0` |
| 20 | ramdisk_addr | `0x630` |
| 24 | second_size | `0` |
| 28 | second_addr | `0` |
| 32 | tags_addr | `0` |
| 36 | page_size | `0` |
| 40 | header_version | `4` |
| 44 | os_version | `0` |
| 20 -> header_size | header_size | `1584` |
| 1580 | signature_size | `0` |

- `44..1580` 的 cmdline 区**全零**
- `1584..4096` **全零**（页对齐零点定义）
- 内核严格从 **4096** 开始
- 这 4096 字节 ↔ qingjiu1337 成品 header **逐字节相同**（已验）

## 四、AVB footer / vbmeta

| 项 | 值 |
|---|---|
| footer | 文件最后 64 字节，magic `AVBf`，version 1.0 |
| original_image_size | `37005824`（= 4096 + kernel_size） |
| vbmeta_offset | `37007360`（64 对齐，中间 1536 字节全零） |
| vbmeta_size | `2368` |
| libavb version | 1.0 |
| algorithm | SHA256_RSA4096 (alg id 2) |
| authentication block | 576 |
| auxiliary block | 1536 |
| rollback_index | `1769904000` |
| rollback_index_location | `0` |
| flags | `0` |
| release_string | `avbtool 1.3.0` |
| hash descriptor image_size | `37005824` |
| hash descriptor partition | `boot` |
| hash descriptor salt | `9fe4df8bcf60c6cc8b644594fd366a1cd96fe802f26d83e3ea62cf2a6d54faca` |
| hash descriptor digest | `06066e6652a39797c1de98534232024eda6136246795910670c5ab3a0b55edfa` |
| 公钥 sha1 | `2597c218aae470a130f61162feaae70afd97f011`（AOSP testkey） |

**注意**：digest 是 `sha256(salt + d[:37005824])` 的结果。换内核后 digest 会变，这是正常的；
但 salt / partition_size / rollback_index / 三个 prop **不能变**。

## 五、三个 prop（逐字，硬要求）

```
com.android.build.boot.os_version      -> 15
com.android.build.boot.fingerprint     -> Xiaomi/piano/piano:15/AQ3A.250226.002/OS3.0.307.0.WPYCNXM:user/release-keys
com.android.build.boot.security_patch  -> 2026-02-01
```

- fingerprint 值长 **75 字节**，结尾是 `WPYCNXM` → 不是 `WPYCNM`（见 PITFALLS P3）
- **只要这 3 条里有一个字的差异，workflow 就会红叉**（已加硬断言）

## 六、内核（= 镜像从 4096 开始那一段）

| 项 | 值 |
|---|---|
| 文件 | `source/Image-6.6.118-KSU35304` |
| 大小 | `37001728` |
| sha256 | `167cbff7abf64eda86e4f7d19c0a100abcb9991016eb619d3709d2799d0054d4` |
| 版本串 | `6.6.118-android15-8-g350f378eb496-ab14943902-4k` |
| 设备 `uname -r` | **完全相同** ✅ |
| vermagic | `6.6.118-android15-8-g350f378eb496-ab14943902-4k SMP preempt mod_unload modversions aarch64` |
| 开头 | `4d5a40fa195c7414`（MZ 头）+ @56 `ARMd` |
| CONFIG_KSU | `y`（MULTI_MANAGER_SUPPORT=y → BakaSU 等任意管理器包名都行） |
| CONFIG_KSU_SUSFS | `y`，10 项子功能全 `y` |
| CONFIG_MODVERSIONS | `y`；`CONFIG_MODULE_SIG_FORCE` **未设** → vendor 模块能加载 |
| CONFIG_LOCALVERSION | `"-android15-8-g350f378eb496-ab14943902-4k"` |

## 七、刷前 30 秒自查

```sh
# 在设备上用 python 算（手机没有 sha256sum）：
python3 -c "import hashlib;print(hashlib.sha256(open('/sdcard/Y700-HyperOS4040/boot.img','rb').read()).hexdigest())"
# 期望：e360b6895f767a65e075703a4c874088a5e01cb3cd653efabbaec1c240e48208
```

不等就别刷。

## 八、命中率（不能把话说满）

静态校验 50 项全过，能证明的是：

- 结构合法（header / footer / vbmeta / 描述符全部符合规范）
- 签名自洽（RSA-4096 验签通过，header hash 自洽）
- 内容正确（内核与上游 Image 逐字节相同，非错位）
- 参数对齐（版本串与设备 `uname -r` 一字不差）

不能证明的是：

- 这颗编译出来的内核（qingjiu1337 的 `KSU35304-6.6.118-24`，2026-12-19 产物）**是否在真机上实际开机**——无公开成功记录。
- SUSFS 在 Android 17 上的实际表现。

**回退方案**：9008 刷回移植包 `images/boot.img` 到 `boot_a`，不清数据，不会变砖（四代无防回滚熔断）。

## 十、SUSFS 版本与模块适配（2026-12-29 核对）

| 项 | 值 |
|---|---|
| 内核内 SUSFS 版本 | **v2.4.0**（字符串 `susfs is initialized! version: v2.4.0`）|
| 内核内 KSU | KernelSU 系，含 `CONFIG_KSU_MULTI_MANAGER_SUPPORT=y` |
| 模块 | `ksu_module_susfs.zip` v1.5.2-CI-a7d3552 (versionCode 105002028) |
| 模块对内核要求 | v2.0.0+ → **满足**（模块所有 `-ge 2` 分支都适用）|

### 内核有 / 没有的 SUSFS 子功能

有（全部 =y）：SUS_PATH / SUS_MOUNT / SUS_KSTAT / SPOOF_UNAME / ENABLE_LOG /
HIDE_KSU_SUSFS_SYMBOLS / SPOOF_CMDLINE_OR_BOOTCONFIG / OPEN_REDIRECT / SUS_MAP / PRIORITY_UID_FILTER

**内核没有**（这些功能不可用，但不影响开机）：
- `CONFIG_KSU_SUSFS_TRY_UMOUNT` — 模块会 `grep -q` 不存在 → 走降级分支。属正常，不影响。
- `CONFIG_KSU_SUSFS_AUTO_ADD_TRY_UMOUNT_FOR_BIND_MOUNT` — 同上。
- `CONFIG_KSU_SUSFS_SUS_SU` — 模块会把它置 `sus_su=-1`（禁用 sus_su），正常。

> **结论**：三项缺失不影响开机，也不影响核心隐藏功能（SUS_PATH / SUS_MOUNT / SUS_MAP /
> OPEN_REDIRECT / SPOOF_UNAME 等全部存在）。模块会自己降级，不会报错卡住。

### 管理器（APK）适配

- APK：`BakaSU_v1.0.0_35353.apk`，包名 `com.resukisu.resukisu`
- 内核内 KSU 版本：35304（取自内核名 `KSU35304-6.6.118-24`）；APK 35353 比它新 49
- APK 里**没有**“kernel too old / 请升级内核”这类硬拒绝字符串，内核侧又开了 MULTI_MANAGER_SUPPORT，
  → 管理器可以正常识别并工作。
- 内核二进制里检不到 `35304` 字串（编译期宏，不进字符串表）是正常的，**不是缺陷**。

## 十一、原版参照物 original-boot.img（2026-12-29 收到）

移植包 `images/boot.img` 原件，已存设备 `/sdcard/Y700-HyperOS4040/original-boot.img`。

| 项 | 值 |
|---|---|
| 大小 | 100,663,296 |
| sha256 | `90753e562e8846661e80ecb91f822fb48440a0a72c7d584b2449b68487216657` |
| kernel_size | 36,731,392（无 KSU，原厂内核）|
| original_image_size | 36,753,408 |
| salt | `7b9f89ccfbc6e6738fa4d4b1e6f8fcd1fde95be093f42270e084e513a0d9d85b` |
| digest | `cb85f9cf4b33b54d8284729122be2aaa8d1a137cd5633d90ad67434187cb462c` |
| rollback_index | 1769904000 |
| props | os_version=15 / security_patch=2026-02-01 / fingerprint=`…OS3.0.307.0.WPYCNXM:…`（75 字节）|
| 公钥 sha1 | `2597c218aae470a130f61162feaae70afd97f011` |

### 与原版逐字段对比的结论

- **header 0..4096 只差 2 字节**（kernel_size 字段），其余 4094 字节完全相同
- 描述符结构完全一致（1 hash + 3 prop，共 504 字节）
- 三个 prop、rollback_index、flags、rbil、auth/aux、算法、release string、公钥：全部相同
- **salt 不同**（原版 `7b9f89cc…` vs 我们 `9fe4df8b…`）—— salt 与 digest 配对即可，不要求与原版相同，不影响验签/开机

### 原版独有的额外结构（我们没带，也不需要）

原版内共 3 个 `AVB0`：

| 偏移 | 名称 | 说明 |
|---|---|---|
| 36737024 | boot | GKI boot signature，覆盖 0..36737024 |
| 36739264 | generic_kernel | GKI boot signature，覆盖内核 0..36731392 |
| 36753408 | 主 vbmeta | bootloader 真正校验的那个 |

额外两个用另一把公钥 `b42c87bedcf600d7bebe3dbade2444e9724c3159`（salt 固定 `d00df00d`），
**不在 AVB 链里**，是给 Android 用户态做“内核是否被改”校验用的，bootloader 不看。

**不需要补**的证据：qingjiu1337 同内核成品 `boot-6.6.118-KSU35304-signed.img`（同款 Image 构建）
在 37007360 处只有 **1 个 AVB0**，我们与它一致。

### 回退（关键）

9008 刷 `original-boot.img` 到 `boot_a`，不清数据。
