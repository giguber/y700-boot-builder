# 踩坑台账（PITFALLS）— Y700 四代 HyperOS 4.0.4.0 GKI boot

> 写给后来的人（和后来的 AI）。每条都是**真发生过**的，附发生时间与当时后果。
> 改 workflow 前先读完这份。

---

## P1 ★致命：内核起点不是 4096，卡开机

- **发生**：2026-12-28 第一版手写重打包。
- **现象**：刷进 boot_a 后开机卡住，只能重刷 XML 全量包恢复（数据未丢）。
- **根因**：boot header 声明 `header_size=1584`，但内核实际从 **4088** 开始（不是页对齐 4096）。
  内核前 8 字节是 ARM64 Image 的 EFI/MZ 头 `4d5a40fa195c7414`，被切掉 8 字节，内核整体错位。
- **教训**：以 boot header_size 为基准，把内核写到**下一个 4096 页对齐边界**（1584 → 4096）。
  不要手算偏移；用代码写 `hdr = bytearray(4096)` 然后 `hdr[0:8]=b'ANDROID!'`，
  内核自然从 4096 开始。
- **验证**：`kernel@4096 == Image` 逐字节相等；`d[4096:4098]==b'MZ'`；`d[4096+56:4096+60]==b'ARMd'`；`1584..4096` 全零。
- **参照**：和 qingjiu1337 的签名成品对比前 4096 字节，应该完全一致（我们已验：一致）。

## P2：签名只做“自洽”验证，抓不到错位

- **现象**：错位 8 字节的镜像，AVB 验签照样通过（因为 hash 是对错位后的内容算的）。
- **教训**：自洽性（digest=sha256(salt+image)）只能证明“签名和内容对应”，
  证明不了“内容是对的”。**必须**加一条“内容 vs 上游输入逐字节比较”。

## P3 ★：fingerprint 少写了一个 X（本轮在排查中被发现）

- **发生**：2026-12-28 17:46 run 52350826587 产出的 boot.img（上一版交付）。
- **缺陷**：`com.android.build.boot.fingerprint` 写成了
  `Xiaomi/piano/piano:15/AQ3A.250226.002/OS3.0.307.0.WPYCNM:user/release-keys`（74 字节）
  正确是 `...OS3.0.307.0.WPYCNXM:...`（75 字节）。Xiaomi 中国版后缀格式是 `…CNXM`（含 X）。
- **影响**：prop 只是给系统看的标签，libavb 校验时不比对 prop，**不影响验签、不影响开机**。
  但属于抄错，按“不许有任何缺点”的要求必须修。
- **怎么发现的**：把旧 boot-gki.img 当参照物，逐字节比 vbmeta 描述符，发现 `value_len` 75 vs 74。
- **修法**：workflow 里把 prop 提到 `env:` 常量，并在 verify 步骤加**硬断言**
  `assert props == EXP`（三个 prop 逐字相等，不等直接红叉）。
- **另**：移植包原版 / 旧 boot-gki.img 的 props 是 `WPYCNXM`；qingjiu1337 成品是 `ZUXOS_1.5.10.183_260401_PRC`。
  我们采用移植包原版那套（因为刷进去的系统是它）。

## P4：`|| true` 吞错

- **原 workflow 的毛病**：`avbtool add_hash_footer ... --do_not_append_vbmeta_image || true`
  为了“先试跑一次单独输出 vbmeta”，加了 `|| true`，等于把报错吞掉。
- **教训**：构建脚本不要 `|| true`。真要试跑就单独一步，失败就红叉。新版已删掉这个多余调用。

## P5：解析脚本自己写错，报假错

当时我用 Python 手解 vbmeta，连错五次，每次都当成了镜像的毛病：

| 错误 | 现象 | 正确做法 |
|---|---|---|
| vbmeta 头字段用小端读 | auth/aux 变成天文数字 | **AVB 结构全是 大端 `>`** |
| footer 字段偏移用 `len-56` | 读到垃圾 | footer 在文件最后 64 字节，字段从 `len-52` 起：`orig,voff,vsz = unpack('>QQQ', d, len(d)-52)` |
| 描述符步进漏算父头 | 第 2 个描述符就解错 | `off = off + 16 + num_bytes`（num_bytes 不含 16 字节父头） |
| 把 `num_bytes` 当字符串长 | digest 位置错 | 同上 |
| property 值从 key 后面直接读 | 值少 1 个字符（看着像真缺陷！） | 布局是 `key + \0 + value + \0`，读 value 要 `+1` 跳过分隔符 |

- **教训**：解析脚本报错时，先怀疑脚本。**最好找一个已知正确的参照物同时解**，对照着看。
- 还有一次把 `desc tag 2` 当 chain（其实是 HASH），tag 对照表：
  `0=PROPERTY 1=HASHTREE 2=HASH 3=KERNEL_CMDLINE 4=CHAIN_PARTITION`。

## P6：`avbtool.py` 不是可执行文件

- 三次连错：
  1. `avbtool.py` 在 googlesource 上 404（路径改了）
  2. `git clone android.googlesource.com/platform/external/avb` 本地执行超时
  3. 把二进制 avbtool 当 Python 脚本跑，报 `bad magic number b'\xa7\r\r\n'`
- 正解：`git clone --depth 1 https://android.googlesource.com/kernel/prebuilts/build-tools`
  取 `linux-x86/bin/avbtool`（这是个打包好的二进制/zipapp，直接 `chmod +x` 就能跑）。

## P7：用错了签名的 rollback_index

- qingjiu1337 的成品 rollback 是 1738713600，**低于**移植包的 1769904000。
  直接拿来用会触发回滚保护。→ 只取它的 **kernel**，用自己的骨架重新签。
- 骨架参数（partition_size / salt / rollback_index / props）**全部继承移植包原版**，改一项都可能出问题。

## P8：把坏镜像留在 Release 上

- `giguber/y700-flash-vault` 的 `v-4.0.4.0-boot-gki` 里那个 `boot-gki.img`，
  就是 P1 那个错位 8 字节的坏镜像（kernel@4096 处是 8 个零字节、无 MZ 头、ARMd 在 48 不是 56）。
- **已改名**：`boot-gki.BROKEN-do-not-flash.img`。别下它。
- 教训：坏产物要及时标记，否则后来人（包括 AI）会误下。

---

## 已排除的疑点（看着像毛病，实际没问题）— 不要再查一遍

| 疑点 | 结论 | 依据 |
|---|---|---|
| 内核里搜不到 `35304` / `BakaSU` 字符串 | 正常 | KSU 版本是编译期宏，不进二进制。BakaSU 能被认靠 `CONFIG_KSU_MULTI_MANAGER_SUPPORT=y` |
| `original_image_size` 不是页对齐（37005824 vs 4096 对齐的 37007360） | 正常 | libavb 只按 hash descriptor 里的 image_size 算哈希，不要求页对齐 |
| `rollback_index_location=0` 但 vbmeta.img 里 boot 的链式 loc=3 | 正确 | libavb：只有主 vbmeta 才读自己 header 的 location，链式分区由主 vbmeta 提供 |
| `props` 值“少字符” | 假警报 | 解析脚本漏了 NUL 分隔符，按正确偏移读是完整的 |
| qingjiu 成品 props 是 `ZUXOS_...` | 与本次无关 | 我们用的是移植包原版那套 props |
| vbmeta 大小 2368 vs 旧 2432 | 正常 | 旧的是 4096 对齐填充后的，多出 64 字节全零 |

---

## 验证清单（每次出镜像必须过，共 51 项）

已内置在 workflow 的 **Verify (independent python checks)** 步骤，失败则红叉。要点：

1. 长度 100663296；`ANDROID!`；header_version 4；header_size 1584；cmdline 全零；`1584..4096` 全零
2. `kernel@4096 == Image` 逐字节；`MZ@4096`；`ARMd@+56`；版本串含 `6.6.118-android15-8-g350f378eb496-ab14943902-4k`
3. `orig == 4096 + kernel_size`；gap 全零；vbmeta 后到 footer 前全零；`AVB0`/`AVBf` 各唯一
4. auth 576 / aux 1536 / alg 2 / rollback 1769904000 / `vsz == 256+auth+aux`
5. `sha256(header256 + aux) == vbmeta header 的 hash 字段`
6. hash descriptor：image_size == orig、partition 是 `boot`、`sha256(salt + d[:orig]) == digest`、salt 一致、flags 0
7. RSA-4096 签名用 testkey 公钥验通过；公钥 sha1 == `2597c218aae470a130f61162feaae70afd97f011`
8. **三个 prop 逐字相等（硬断言）**
9. 内核配置 13 项 KSU/SUSFS 均 `=y`，`CONFIG_LOCALVERSION` 对得上

**刷前必须再核**：`sha256sum boot.img` == 本次 Actions 输出里的 sha256。
