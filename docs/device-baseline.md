# TB371FC 设备基线与刷机前置条件

[返回项目首页](../README.md) · [UEFI 移植设计](uefi-port.md) · [Windows 验收计划](windows-bringup.md)

记录日期为 2026-12-18。目标设备是[联想小新 Pad Pro 12.7 骁龙版（2023）](https://iknow.lenovo.com.cn/spider/detail/kd/417237)。目标是脱离电脑后能从内置 UFS 独立启动 Windows 11 ARM64，最终只保留 Windows 作为用户操作系统。

**当前可以开展离线移植。** 本机已解锁。[实机采集记录](adb-2026-12-18.md)已核对[同构建号线刷包](zui-16.0.474.md)的 VBMeta 摘要、分区名称及动态分区布局。尚缺原始 GPT、同机备份、恢复流程和可验证的 UEFI 启动入口。随包批处理缺少所引用的 XML，后续指令会写入 GPT 和用户数据区，暂勿运行。

## 1. 本机实测记录

下表汇总初始记录、USB ADB 和[Bootloader 实测](fastboot-2026-12-18.md)。两种环境的解锁状态一致，当前无需重复执行解锁操作。

| 查询 | 返回值 | 解释 |
|---|---|---|
| `ro.product.model` | `TB371FC` | 机型 |
| `ro.product.device` | `TB371FC` | Android 设备标识 |
| `ro.board.platform` | `kona` | 骁龙 870 所在的平台系列 |
| `ro.build.display.id` | `TB371FC_CN_OPEN_USER_Q00028.1_U_ZUI_16.0.474_ST_241129` | 查找原厂包、比对镜像时使用完整构建号 |
| `ro.boot.flash.locked` | `0` | 系统报告启动加载器已解锁 |
| `ro.boot.vbmeta.device_state` | `unlocked` | 与上一项相符 |
| `ro.boot.slot_suffix` | `_a` | 采集时的活动槽。写入前需重新读，不能据此假定 B 槽空闲 |
| `ro.boot.dtb_idx` / `ro.boot.dtbo_idx` | `0` / `2` | 固件中对应 Kona 2.1 与 QRD |
| `ro.product.board` / `ro.soc.model` | `spinel` / `SM8250` | `soc0` 另外报告 SoC ID 356、修订版 2.1 |
| `MemTotal` | 7891120 kB | 约 7.53 GiB。华勤硬件汇总报告 8 GB + 128 GB |
| `hw_summary` 的 `lcm` 和 `ctp` | 天马 NT36532，触控固件 `0x1A` | [只读查询与同版本固件对照](adb-2026-12-18.md#面板供应商和触控版本) |
| UFS 厂商、原始容量 | SAMSUNG，127,984,992,256 字节 | 128 GB 档。没有测得各 LUN 的独立容量 |
| `cat /proc/partitions` | `Permission denied` | 通过 by-name 与 sysfs 链接确认 91 个分区。尚未读取原始 GPT 或物理分区边界 |
| Fastboot `product` / `unlocked` | `spinel` / `yes` | `is-userspace=no`，确认处于 Bootloader fastboot |
| Fastboot 槽位与更新 | A 成功，B 未标成功且重试计数为 0，快照状态 `none` | 留在 A 槽，不能假定 B 槽可恢复 |
| Fastboot 分区大小 | 90 项固定长度与固件模板相符，`userdata` 约 104.47 GiB | [全表](data/fastboot-2026-12-18/partitions.csv)。未读到各 LUN 的独立盘长、GPT 和实际起点 |

本机 Android board 和 Bootloader product 均为 `spinel`，与[同型号测试记录][unixnu]相符。参见[槽位、GPT、运行时内存和外设资料采集方法](adb-2026-12-18.md#如何补齐缺失资料)。

## 2. 分阶段检查

| 时间点 | 需要确认 | 当前状态 |
|---|---|---|
| 离线分析 | 设备型号、平台、固件版本、解锁状态 | 已记录 |
| 制作镜像前 | 原厂镜像的来源与散列、镜像头、设备树、内存保留区、核心 EFI 模块 | 实机已确认 DT 索引和 35 个保留内存节点名称。仍缺独立来源校验和运行时地址值 |
| 第一次设备测试前 | 原厂引导程序（ABL）能接受的镜像格式、测试入口、退出路径、恢复工具和同机备份 | 待确认 |
| 尝试启动 Windows 前 | UEFI 菜单与重启、真实磁盘只读访问、适配的 ACPI、ARM64 启动驱动、可用输入方式 | 待实现 |
| 回收 Android 空间前 | 独立冷启动、重复重启、充电、温控、输入、网络及恢复演练结果 | 待实测 |

### 2.1 主机和工具

- 采集阶段使用可运行 [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) 的电脑、可靠的 USB 数据线和已授权的 ADB 连接。ADB 与 Bootloader 下的 fastboot 需要分别验证。
- 部署阶段建议准备 Windows 10/11 电脑，用于 DISM、启动文件部署和恢复工具。预留约 100 GB 作为工作空间估算，完整设备备份另计，按实际数据量准备。
- 准备供电稳定的 USB-C 扩展坞、USB 键鼠，必要时使用兼容的 USB 网卡。先验证 USB 主机模式和供电，不能预设触控与无线驱动已经可用。
- 从[微软官方下载 Windows 11 Arm64](https://www.microsoft.com/zh-cn/software-download/windows11arm64)，记录版本、版本号与 SHA-256。先确认驱动兼容性，其他设备跑通的 Windows 构建只作对照。

### 2.2 备份和恢复材料

| 需要保存的材料 | 用途及核对方式 |
|---|---|
| 个人文件、应用数据和采用为内部存储的 SD 卡数据 | 在 Android 可解锁时导出并抽查恢复。该机[加密存储记录][hardware]提示，离线复制加密分区后未必能读取文件 |
| 对应构建的原厂包，包含可取得的 `boot`、`recovery`、`dtbo`、`vbmeta`、`xbl` 等镜像 | 比对本机版本、镜像格式和大小，记录来源、槽位、字节数和 SHA-256。另保存本机已经修改过的启动镜像 |
| 每个 UFS 逻辑单元（LUN）的容量、逻辑块大小、分区表和主备 GPT 信息 | 后续与 UEFI 和 Windows PE 的只读枚举结果逐项核对。先确认哪些 LUN 实际包含 GPT |
| 原厂启动链、固件、校准与恢复相关分区的本机备份 | 留在离线备份中，核实从失败状态返回原系统的操作路径。保留设备专属内容，避免跨机写入 |

[TB371FC 解锁与 9008 恢复记录](https://github.com/LarrysGIT/Root_TB371FC/blob/main/README_CN.md)主要涉及较早的 ZUI 15。尚未确认其中的程序、驱动和恢复包适用于 16.0.474。已有解锁标记不能证明高通 9008 紧急下载模式可用，也不能证明原厂 ABL 支持 `fastboot boot`。后者在[同型号实测][probe]中受到限制。

[Android 启动加载器文档](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking)说明了解锁时的数据重置行为。当前调查无需重新解锁、切槽、改动验证设置或取得 Root。若读取原始镜像受限，先从匹配的原厂包做离线分析。

## 3. 可重复的只读采集

在已经授权 ADB 的主机终端执行。命令不修改分区。第一组用于复核本机基线，第二组用于补充仍缺的证据。权限不足、属性为空或路径不存在时记录原始输出，不把缺失字段按零处理。

### 基本身份与启动状态

```sh
adb shell getprop ro.product.model
adb shell getprop ro.product.device
adb shell getprop ro.board.platform
adb shell getprop ro.build.display.id
adb shell getprop ro.boot.flash.locked
adb shell getprop ro.boot.vbmeta.device_state
adb shell getprop ro.boot.slot_suffix
adb shell cat /proc/partitions
```

### 固件、内存、磁盘与总线

本机已完成本轮采集。以下命令供复查，另见[容量、动态分区和拓扑核对命令](adb-2026-12-18.md#6-复核方法)。`/proc/partitions` 无权访问时，可以分开尝试 sysfs 和分区名称链接。命令只查询指定字段，不读取整个设备属性表或完整内核命令行。

```sh
adb shell '
for k in ro.boot.bootloader ro.boot.hardware.sku ro.boot.slot_suffix \
         ro.boot.dtb_idx ro.boot.dtbo_idx ro.boot.dynamic_partitions; do
  echo "$k=$(getprop "$k")"
done
grep MemTotal /proc/meminfo
grep -E "^(lcm:|ctp:|smartpa:|audio_codec:|tfa98xx:)" /sys/class/huaqin/interface/hw_info/hw_summary
base=/sys/firmware/devicetree/base
if [ -r "$base/model" ]; then tr -d "\000" < "$base/model"; echo; fi
for f in "$base/qcom,msm-id" "$base/qcom,board-id" "$base/memory/reg" \
         "$base"/memory@*/reg "$base"/reserved-memory/*/reg; do
  [ -r "$f" ] || continue
  echo "$f"
  od -An -tx1 "$f"
done
for f in /sys/class/graphics/fb0/msm_fb_panel_info /sys/class/graphics/fb0/name \
         /sys/class/drm/card*-DSI-*/panel_name; do
  [ -r "$f" ] || continue
  echo "$f"
  grep -iE "panel_name|boe|tianma|nt36532" "$f"
done
ls -l /dev/block/by-name
ls /sys/class/block
for d in /sys/block/sd?; do
  [ -d "$d" ] || continue
  echo "$d"
  readlink -f "$d/device"
  cat "$d/size" "$d/queue/logical_block_size"
  for p in "$d"/sd*[0-9]; do
    [ -r "$p/start" ] && [ -r "$p/size" ] || continue
    echo "$p start=$(cat "$p/start") size=$(cat "$p/size")"
  done
done
ls -l /sys/bus/pci/devices
'
```

- `dtb_idx` 和 `dtbo_idx` 用来比对[包内设备树清单](data/zui-16.0.474/device-trees.csv)。若有多个覆盖层，保留原顺序。面板路径随内核实现而变，读不到时先留空。
- `MemTotal` 反映系统能用的内存，无法给出固件搬移地址。`od` 输出的是原始字节。按设备树大端单元和父节点的 `#address-cells`、`#size-cells` 解读 `reg`，再与固件 RAM 分区信息核对。脚本会跳过不可读文件。
- sysfs 中的 `start` 和 `size` 均以 512 字节扇区计。容量按 `size × 512` 计算。`logical_block_size` 单独表示逻辑块大小。与[模板](data/zui-16.0.474/gpt-template.csv)比较时先换算成字节，例如 `start × 512` 对照 `start_lba_4096 × 4096`。勿按 `sda` 等盘符直接推断 LUN 编号。
- `by-name` 和磁盘的 `device` 路径用于关联分区、槽位和 SCSI 地址。能列出名称不代表能直接读取原始块设备。PCI 设备路径用于核实 Wi-Fi 所在根端口。

共享结果时只保留必要的型号、版本和资源信息。序列号、MAC、设备密钥、校准数据、账号及整盘镜像留在本地。

## 4. 单系统边界

目标启动链为 `原厂 Boot ROM → XBL / ABL → 自定义 UEFI → Windows Boot Manager → Windows 11 ARM64`。原厂信任区和硬件固件仍为启动与运行提供服务。[本机挂载记录](adb-2026-12-18.md#super-和挂载关系)确认部分固件还位于 `modem_a`、`bluetooth_a` 与 `vendor_a`，需审计其依赖并保存所需文件。[硬件与固件分布][hardware]

最终布局需要容纳原厂必要分区、UEFI 启动入口、EFI 系统分区（ESP）、Windows 系统卷，以及按实际恢复方案确定的恢复空间。目前未确定其所在 LUN、起止扇区或大小。先保留 Android 恢复入口，在[单系统验收条件](windows-bringup.md#单系统验收条件)满足后再规划空间回收。

[probe]: https://github.com/oproskyrin/TB371FC-6.12/blob/main/docs/U_BOOT_PORT.md
[unixnu]: https://github.com/xiuyityer/UniXNU-tb371fc
[hardware]: https://github.com/cyjin-yl/tb371fc-index/blob/main/docs/hardware.md
