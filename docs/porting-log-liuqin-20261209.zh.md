# liuqin 实机启动 iPadOS 18.7.10 —— 完整排障记录（2026-12-08 ~ 12-09）

设备：小米平板 6 Pro（liuqin），SM8475 / Snapdragon 8+ Gen 1，**128 GB / 8 GB RAM**，序列号脱敏。
目标：`document97/UniXNU-liuqin` 分支 `liuqin`，iPadOS 18.7.10（22H374 / Darwin 24），原生 2.8K（1800×2880）。
结果：**纯内存 `fastboot boot` 进入 iPadOS 桌面，触控实时响应，三卷 APFS 全部挂载、Data 可写、launchd 服务栈正常运行，零 panic。**

本记录聚焦**两个 per-device 阻塞 bug**——它们与上游声称的实机状态不冲突（作者在**他自己的机器**上验证过），但对第二台机器是硬阻塞。

---

## 阶段回顾：从卡死到进系统

| 现象 | 根因 | 处置 |
|---|---|---|
| `fastboot boot` 停在 `HANDOFF EXIT RETURN 0`，XNU 第一条指令都没进去 | fork 落后上游 **62 个 commit**（缺 UFS 全系列修复、8 核 SMP timebase 同步、USB-CDC console、APFS Data 卷支持等） | 同步到上游 HEAD `5d54ec5`，重编 → XNU 跑进内核深处 |
| 进到 `Still waiting for root device` → `Failed to mount root device @IOSKit/IOSInit.cpp:976` | **Bug 1**：`kPongUserdataLast4k` 与本机 GPT 差 2 扇区 | commit `18d6994` |
| 挂载成功但 launchd 反复 `/System/Library/... error=2` | **Bug 2**：`ci-volume-layout.json` 是另一台机器的 SystemOS/Data UUID | commit `34f6787` |
| — | 两处修复后 | **进入桌面** ✅ |

---

## Bug 1：userdata 末扇区差 2，UFS 拒绝发布根卷

### 症状（USB-CDC 串口日志）
```
PONG_UFS: transport ready LUN=0 block=4096 blocks=30491648; WRITE(10) FUA=enabled   ← 控制器/容量都正常
GPT/read lba=2a1600 userdata=2a1600..1d143f8 magic=SHNGROOT manifest=0              ← GPT 实读末扇区 …3f8
PONG_UFS TRANSPORT: Pong userdata geometry changed                                  ← 卡在这
WINDOWS found=3 prepared=0 published=0 bytes=0 policies=0 verify=ffffffff
IO reads=0 failures=0 pubPhase=0 window=4294967295                                   ← 一次 I/O 都没发出
PONG_UFS: no media published; continue boot
rootvnode is not set  (反复刷)
Still waiting for root device
panic(cpu 0): Failed to mount root device @IOSKit/IOSInit.cpp:976
```

### 根因
`findRootLayout()`（`drivers/NativeUfs/RootLayout.h:135-136`）从 **LUN 0 GPT 分区表项实读** first/last，与编译期常量做**严格相等**比较：

```c
if (layout.userdataFirst != kPongUserdataFirst4k ||
    layout.userdataLast  != kPongUserdataLast4k)      // 必须完全相等
        return transportFailure("Pong userdata geometry changed");
```

| | last（4K LBA） |
|---|---|
| 本机 GPT 实读 / `fastboot partition-size:userdata = 0x1A72DF9000` | **`0x1D143F8`** |
| 上游常量 + `board.toml last_lba`（作者机器值） | `0x1D143FA` |

差 2 扇区 = 8192 B。详见 [`userdata-geometry.zh.md`](userdata-geometry.zh.md) 的 2026-12-09 补充节。

### 修复（commit `18d6994`）
```c
- kPongUserdataLast4k = 0x1d143faULL,
+ kPongUserdataLast4k = 0x1d143f8ULL,
```
同步把 `board.toml [userdata] last_lba` 也改成本机值（保持一致，供未来重刷 userdata）。

---

## Bug 2：SystemOS/Data UUID 是另一台机器的，用户态读不到 /System

### 症状（Bug 1 修好后）
```
PONG APFS: SystemOS E350E6E6-142B-427A-99CA-55B3F4D4FBF6, liamount=5s   ← 在找别人机器的卷
launchd: ... /System/Library/LaunchDaemons/... error=2                   （反复出现）
```

根卷（OS）UUID `B07DF049…` 两台机器恰好相同，所以能挂载、能跑到 launchd；但 SystemOS/Data 不同，导致 `/System` 下文件全部 `error=2`。

### 根因
仓库里 commit 的 `ci-volume-layout.json` 携带的是**上游作者设备**（run `46603935169`）的卷 UUID。它既喂给 userdata 镜像侧，也经 `PONG_VOLUME_LAYOUT` 进 kernel/ADT；驱动按这些 UUID 绑定 SystemOS/Data 窗口。本机刷的是 fork run `47842941625` 的 userdata，UUID 不同。

### 修复（commit `34f6787`）
把 `ci-volume-layout.json` 改回本机已刷卷的真实 UUID：

| 卷 | 本机真实 UUID |
|---|---|
| os | `B07DF049-7AD9-47B5-9F8F-9EE728056398`（两台相同） |
| systemos | `5E73A7E0-CC1F-4356-9B48-E6D26767763D` |
| data | `2E59A846-2194-47BF-9573-E1AB3D76EBF6` |

### 修复后（成功日志）
```
PONG APFS: UUID 5E73A7E0-... bound to SystemOS UFS window /dev/disk3s1
PONG APFS: SystemOS mount return error=0 result=0
PONG APFS: Data mount PASS path=/private/var device=/dev/disk4s1 rw=1 bytes=8589934592
Pong init: exec original /sbin/launchd.ios
...
liuqin touch: finger 0 at 16500, 15280 (of 18000 x 28800), width 12   ← 手指实时坐标，UI 在收输入
tx_flush: disk4 xid 664 tx stats: # 660 ...                            ← Data 卷持续写入（活系统）
```
最终日志 20,530 行：`panic` = 0、`Failed to mount` = 0、`geometry changed` = 0、`error=2` = 0。

---

## 通用经验（给下一台机器 / 下一个移植者）

1. **判断移植状态看仓库 HEAD，不看自动生成的设备页。** `unixnu.com/zh/devices/*` 是按某个旧 commit 生成的快照，可能显示 "planned / never booted"，与 README 声称的实机状态矛盾——以仓库为准。
2. **per-device 常量清单**（换机器必查）：`board.toml [userdata] last_lba`、`drivers/NativeUfs/PongUfsTransport.cpp kPongUserdataLast4k`、`ci-volume-layout.json` 三个卷 UUID。它们的值都随设备变，上游按单机提交。
3. **抓完整内核日志的正确姿势**（CDC 是实时串口，早期打印在 gadget 枚举前就发完）：
   - 放开权限：`echo 'SUBSYSTEM=="tty", KERNEL=="ttyACM*", MODE="0666"' | sudo tee /etc/udev/rules.d/99-pong-console.rules && sudo udevadm control --reload-rules`
   - **启动前**先挂 root 抓取服务（轮询等 `/dev/ttyACM0` 出现并拉 DTR），见 `scripts/capture-pong-usb-console.py`
   - 再 `fastboot boot`。本次就是靠完整日志一击定位两处根因
4. **pstore/ramoops 在 TWRP 下读不到**：TWRP 无 `/dev/mem`、pstore 后端非 ramoops（原厂 pstore 只在 Android 内核里）。别指望这条路。
5. **`fastboot boot` 只认 ABL 下载模式**；panic 后可能落到 fastbootd（`is-userspace: no` 才能 boot），报 `Unrecognized command boot` 就是这个，需回 ABL。
6. **快速迭代**：改内核/驱动用 `reuse_userdata_run=<userdata run id>` 跳过 ~29 分钟的 userdata 构建；ccache 按预处理源码命中，只改 1 个 `.cpp` 时其余编译单元全走缓存。
7. **别用照片 OCR 判读内核日志**：屏幕反光会造出根本不存在的词，本轮据此误判过方向——务必以串口文本为准。

---

## 复现命令（本 fork）

```bash
# 触发仅重编内核/boot 镜像、复用已刷 userdata
gh workflow run package.yml -R <fork> --ref liuqin \
  -f os=ipados-18.7.10-22H374 -f reuse_userdata_run=<userdata-run-id>

# 产物解密（AES-256 7z，口令见仓库 secret）后：
python scripts/check-pongfat-crc.py <...>/liuqin-xnu-initial.img   # CRC 自检
fastboot boot <...>/liuqin-xnu-initial.img                         # ABL 下载模式下纯内存启动
```

## 红线（勿犯）
- 从不 `fastboot oem lock`；从不用原厂 `flash_all`（会重写 GPT）
- 只用 `fastboot boot`，从不 `fastboot flash boot`
- 任何本地改动 `liuqin-xnu-initial.img` 后必须重算 PONGFAT1 CRC32（`check-pongfat-crc.py --fix`），否则 UEFI 静默丢弃 payload
