# y700-boot-builder

用 **GitHub Actions + 官方 avbtool** 给联想拯救者 Y700 四代（TB322FC / elden / SM8750P）
HyperOS 4.0.4.0 做“BL 锁定状态下可直接刷入 boot_a 的 GKI root boot 镜像”。

> 为什么在云端做：本地手写偏移出错两次（见 `PITFALLS.md` P1）。用官方 avbtool 生成签名与
> 哈希，可复现、可审、可交接。

---

## 一、跑一次（只有这一步）

仓库 → **Actions** → `Build boot (avbtool) — Y700 HyperOS 4.0.4.0` → **Run workflow**，填：

| 参数 | 当前值 | 说明 |
|---|---|---|
| `kernel_url` | qingjiu1337 `KSU35304-6.6.118-24` 的 Image 直链 | 新内核 Image |
| `kernel_sha256` | `167cbff7…54d4` | 校验用，留空则只打印 |
| `require_version` | `6.6.118-android15-8-g350f378eb496-ab14943902-4k` | 不符直接红叉 |
| `tag` | `v4` | 产物命名 |

跑完在 Artifact 里下载 `boot-<tag>.zip`，里面的 `boot.img` 就是成品（附 `verify.txt` `info.txt` `checks.txt`）。
2026-12-28 最新成功：run `52367368448`，artifact `boot-v4`，sha256 `e360b689…8208`。

---

## 二、骨架参数（已固化在 workflow 的 `env:`，不要乱改）

来自移植包原版 `images/boot.img`：

```
PARTITION_SIZE        100663296        （boot_a 分区大小）
ROLLBACK_INDEX        1769904000
AVB_SALT              9fe4df8bcf60c6cc8b644594fd366a1cd96fe802f26d83e3ea62cf2a6d54faca
PROP_OS_VERSION       15
PROP_FINGERPRINT      Xiaomi/piano/piano:15/AQ3A.250226.002/OS3.0.307.0.WPYCNXM:user/release-keys
PROP_SECURITY_PATCH   2026-02-01
```

格式：header v4 / header_size 1584 / ramdisk 0 / cmdline 全零 / 内核严格从 **4096** 开始。
签名：SHA256_RSA4096 + AOSP testkey（`testkey.pem`，公开密钥材料，非机密）。

---

## 三、文件说明

| 文件 | 用途 |
|---|---|
| `.github/workflows/build-boot.yml` | 唯一入口，含独立验证步骤 |
| `testkey.pem` | AOSP testkey（公私钥均在，可验签） |
| `skeleton-y700-hyperos4040.json` | 骨架参数人读版 |
| `PITFALLS.md` | **踩坑台账，改代码前必读** |

---

## 四、铁律（血泪换的）

1. **内核必须 4096 页对齐**，落后 8 字节就会卡开机（P1）。
2. **必须跟上游输入逐字节比**。只做自洽性验签抓不到错位（P2）。
3. **prop 字符串逐字断音**，一个字母都不能差（P3）。
4. **脚本不要 `|| true`**（P4）。
5. **解析报错先怀疑脚本**，拿已知正确的参照物对照（P5）。
6. **坏产物要标记**，不要留在 Release 里（P8）。

---

## 五、刷机（只给机主本人做，AI 不动手）

9008 → 分区表模式 → **只刷 boot_a**（文件改名 `boot` 不影响内容）→ 重启。
不要碰 boot_b，不要 XML 模式重刷整包。

**回退**：9008 刷回移植包 `images/boot.img` 到 boot_a（不清数据）。四代无防回滚熔断。

**刷前**：核对 `sha256sum boot.img`。
