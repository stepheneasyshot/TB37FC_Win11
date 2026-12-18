# TB371FC 设备基线与刷机前置条件

[返回项目首页](../README.md) · [UEFI 移植设计](uefi-port.md) · [Windows 验收计划](windows-bringup.md)

记录日期为 2026-12-18。目标设备是[联想小新 Pad Pro 12.7 骁龙版（2023）](https://iknow.lenovo.com.cn/spider/detail/kd/417237)。目标是脱离电脑后能从内置 UFS 独立启动 Windows 11 ARM64，最终只保留 Windows 作为用户操作系统。

**当前可以开展离线移植。** 本机已解锁。还缺少与当前固件匹配的恢复材料、实际分区布局和可验证的 UEFI 启动入口，暂不具备删除 Android 的条件。

## 1. 本机实测记录

以下值来自同一次 Android ADB 会话。两项锁状态一致，当前无需重复执行解锁操作。

| 查询 | 返回值 | 解释 |
|---|---|---|
| `ro.product.model` | `TB371FC` | 机型 |
| `ro.product.device` | `TB371FC` | Android 设备标识 |
| `ro.board.platform` | `kona` | 骁龙 870 所在的平台系列 |
| `ro.build.display.id` | `TB371FC_CN_OPEN_USER_Q00028.1_U_ZUI_16.0.474_ST_241129` | 查找原厂包、比对镜像时使用完整构建号 |
| `ro.boot.flash.locked` | `0` | 系统报告启动加载器已解锁 |
| `ro.boot.vbmeta.device_state` | `unlocked` | 与上一项相符 |
| `ro.boot.slot_suffix` | `_a` | 采集时的活动槽。写入前需重新读，不能据此假定 B 槽空闲 |
| `cat /proc/partitions` | `Permission denied` | 当前 shell 无权读此文件。容量、分区和 Root 状态仍未知 |

[UniXNU 测试记录][unixnu]中的机器为 8 GB + 128 GB，Bootloader 产品名为 `spinel`。当前实机仅确认了表中的 Android 属性。其他机器的内存、容量、面板批次、产品名和启动槽均不能补进本机记录。

## 2. 分阶段检查

| 时间点 | 需要确认 | 当前状态 |
|---|---|---|
| 离线分析 | 设备型号、平台、固件版本、解锁状态 | 已记录 |
| 制作镜像前 | 原厂镜像的来源与散列、镜像头、设备树、内存保留区、核心 EFI 模块 | 有公开样本，待比对本机 |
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

```sh
adb shell getprop ro.boot.bootloader
adb shell getprop ro.boot.hardware.sku
adb shell getprop ro.boot.dtbo_idx
adb shell getprop ro.boot.dynamic_partitions
adb shell 'grep MemTotal /proc/meminfo'
adb shell 'ls -l /dev/block/by-name'
adb shell 'ls /sys/class/block'
adb shell 'for d in /sys/block/sd?; do echo "$d"; cat "$d/size" "$d/queue/logical_block_size"; done'
adb shell 'ls /sys/firmware/devicetree/base/reserved-memory'
adb shell 'ls -l /sys/bus/pci/devices'
```

- `MemTotal` 反映系统能用的内存，无法给出固件搬移地址。`reserved-memory` 列出来的是节点名称，精确区间还需看运行时设备树的 `reg` 属性和固件 RAM 分区信息。
- `/sys/block/sd*/size` 按 512 字节扇区计数。容量按 `size × 512` 计算。`logical_block_size` 单独表示逻辑块大小。不要再用逻辑块大小乘一次。
- `by-name` 的符号链接有助于识别分区与槽位。能列出名称不代表能直接读取原始块设备。PCI 设备路径用于核实 Wi-Fi 所在根端口。

共享结果时只保留必要的型号、版本和资源信息。序列号、MAC、设备密钥、校准数据、账号及整盘镜像留在本地。

## 4. 单系统边界

目标启动链为 `原厂 Boot ROM → XBL / ABL → 自定义 UEFI → Windows Boot Manager → Windows 11 ARM64`。原厂信任区和硬件固件仍为启动与运行提供服务。参考机器的部分固件还位于 `modem` 和 `vendor`，需审计其依赖并保存所需文件。[硬件与固件分布][hardware]

最终布局需要容纳原厂必要分区、UEFI 启动入口、EFI 系统分区（ESP）、Windows 系统卷，以及按实际恢复方案确定的恢复空间。目前未确定其所在 LUN、起止扇区或大小。先保留 Android 恢复入口，在[单系统验收条件](windows-bringup.md#单系统验收条件)满足后再规划空间回收。

[probe]: https://github.com/oproskyrin/TB371FC-6.12/blob/main/docs/U_BOOT_PORT.md
[unixnu]: https://github.com/xiuyityer/UniXNU-tb371fc
[hardware]: https://github.com/cyjin-yl/tb371fc-index/blob/main/docs/hardware.md
