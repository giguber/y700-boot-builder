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


---

# 附：35304 旧记录（保留）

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
