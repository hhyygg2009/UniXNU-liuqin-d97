# liuqin userdata 真实 extent（2026-11-14 量得）

结论：**`first_lba = 0x2A1600`（2,758,144），`last_lba = 0x1D143FA`（30,491,642），4 KiB 扇区，共 27,733,499 扇区 = 113,596,411,904 B = 105.795 GiB。**

已写进 `board.toml [userdata]`，并附带 `device = "/dev/block/sda35"`。这份文档是那两个值的推导依据，也给 `porting.toml` 的 storage area 做证据。

## 来源：同版本原厂线刷包，不是设备

设备侧读不到：本机所有 `/sys/class/block/*/start`、`/proc/partitions`、`/proc/cmdline` 对 shell 全部 `Permission denied`（见 `../device-info/adb-2026-11-12.txt` 那次采集）。但同版本线刷包里带着 GPT。

需要自备 **`liuqin_images_V14.0.9.0.TMYCNXM`**（小米平板 6 Pro 的 V14.0.9.0.TMYCNXM 官方线刷包，解开后约 7.2 GB），用到其中这几个文件：

```
images/gpt_both0.bin        45056 B   LUN 0（含主 GPT + 备份 GPT）
images/gpt_main0.bin        24576 B   LUN 0 的主 GPT，单独一份
images/gpt_both1..5.bin     45056 B   其余 5 个 LUN
```

这 6 个文件是 UFS 各 LUN 的 GPT，分区数 35 + 5 + 5 + 5 + 76 + 6 = **132**，与解锁后 `fastboot getvar all` 报的 132 个 `partition-size` 完全对应（变量表见 `../device-info/fastboot-getvar-2026-11-14.txt`，序列号已脱敏）。

## 为什么 LUN 0 就是 sda

- LUN 0 表有 35 个分区，最后一项（entry 34）正是 `userdata`，即第 35 号 → `/dev/block/by-name/userdata -> /dev/block/sda35`。
- LUN 4 表（76 个分区）的第 13 项是 `boot_a`（第 14 号）、第 24 项是 `vendor_boot_a`（第 25 号），对应 2026-11-12 adb 会话记录的 `boot_a = sde14`、`vendor_boot_a = sde25`。Android 按 LUN 顺序命名为 sda/sdb/…/sde，所以 **sda = LUN 0**，sde = LUN 4。

## 为什么末端要借 fastboot 补

LUN 0 表里 userdata 记成 `first_lba = 2758144`、`last_lba = 2758143`（= first − 1），这是**生长到分区末尾**的标记；同时该表头的 `alternate_lba` 只有 2758148，对应 10.5 GiB 的"模板盘"，不是本机实际容量（同一份 GPT 要供 128/256/512 GB 多个 SKU）。所以末端用解锁后实测的 `partition-size:userdata = 0x1A72DFB000` 补：

```
first_lba = 0x2A1600                        = 2,758,144   (1 MiB 对齐)
sectors   = 0x1A72DFB                       = 27,733,499
last_lba  = 0x2A1600 + 0x1A72DFB - 1 = 0x1D143FA = 30,491,642
```

## 四项互证

1. 该表 userdata 之上的 **34 个分区**，由 `first/last` 推出的尺寸与 `fastboot getvar all` 的 `partition-size` **逐字节相同**（解析脚本逐项比对，全部 `ok`）。
2. `gpt_main0.bin`（主 GPT 单独一份）给出同样的 `first_lba = 2758144`。
3. `gpt_both4.bin` 的 `boot_a` 大小 201,326,592 B，与原厂 `images/boot.img` 一致；条目号 13/24 与 `sde14`/`sde25` 吻合。
4. 反推 LUN 0 总量 = (last_lba + 1 + 34) × 4096 = **124.89 GB**，正是 128 GB 机型的可用容量；userdata 的 105.795 GiB 与 `df -k /data` 的 110,930,924 KiB（105.8 GiB）只差 3 MiB（f2fs 元数据）。

## 复核方式

```bash
python tools/parse-gpt.py <线刷包>/images/gpt_both0.bin \
  --fastboot device-info/fastboot-getvar-2026-11-14.txt --name userdata
```

脚本按 CRC32 自校验，能自动识别 512/4096 扇区与"仅表头"的文件。

## 教训

先前用「1 MiB 对齐 + 132 个分区顺序累加」算出的 `0x91400` 是错的：132 个分区分布在 6 个 LUN 上，`sda` 只承载其中 35 个。分 LUN 归档之前，任何累加推算都不成立。

## ⚠️ 2026-12-09 补充：`last_lba` 是 per-device 的，不能跨机沿用

上面「借 fastboot 补」得到的 `0x1D143FA` 来自**作者那台机器**的 `partition-size:userdata = 0x1A72DFB000`。同一份原厂 V14 线刷包刷到**另一台 128 GB 平板**上，实测：

```
fastboot getvar partition-size:userdata = 0x1A72DF9000   （比作者少 0x2000 = 8192 B）
÷4096 = 27,733,497；last_lba = first + n - 1 = 0x1D143F8   （比作者少 2 个 4K 扇区）
```

`findRootLayout()`（`drivers/NativeUfs/RootLayout.h`）从 **LUN 0 GPT 分区表项实读** first/last，再与编译期常量 `kPongUserdataLast4k` 做**严格相等**比较。沿用作者的 `0x1D143FA` 会让本机差 2 扇区、直接失败：

```
GPT/read lba=2a1600 userdata=2a1600..1d143f8 magic=SHNGROOT manifest=0
PONG_UFS TRANSPORT: Pong userdata geometry changed
WINDOWS found=3 prepared=0 published=0 bytes=0
IO reads=0 failures=0 pubPhase=0 window=4294967295
PONG_UFS: no media published; continue boot
panic(cpu 0): Failed to mount root device @IOSKit/IOSInit.cpp:976
```

**根因**：`userdata` 是生长到分区末尾（grow-to-end）的分区，其结束 LBA 取决于前面所有分区的总占用与尾部对齐余量；不同机型的 `super`/`metadata` 等前置分区尺寸或 fastboot 对 grow-to-end 的上报口径会有几个扇区的抖动。定长分区（`boot_a`、`misc`）不受影响。

**每台新机器必须**：
1. `fastboot getvar partition-size:userdata`，按 `first + size/4096 - 1` 算出本机 `last_lba`；
2. 同步改 `board.toml [userdata] last_lba` **和** `drivers/NativeUfs/PongUfsTransport.cpp` 的 `kPongUserdataLast4k`（两处必须一致）；
3. 用本机 GPT 实读值验证——不要相信"同 SKU 就一样"。

更稳妥的做法是让驱动只校验 `userdataFirst == 常量 && userdataLast <= 盘尾`，或直接从 SHNGROOT 清单读边界、GPT 仅作上限，避免每台都要改常量重编。（见 commit `18d6994`）
