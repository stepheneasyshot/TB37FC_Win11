# 下一步未知项推进计划

[返回首页](../README.md) · [9008 实测](edl-2026-12-19.md) · [ADB 实测](adb-2026-12-18.md) · [UEFI 移植设计](uefi-port.md) · [Windows 验收](windows-bringup.md)

基于 [9008 只读核查](edl-2026-12-19.md)，我们已经完成所有离线与只读存储基线（6 个 LUN 几何、91 项实机主备 GPT、A 槽 14/14 摘要验证、`abl.elf` 命令表、`uefiplatLA.cfg`、校准备份及 9008 退出恢复链路）。**下一步唯一真正的硬阻塞项，是需要通过一次可控的 `recovery_a` 测试启动，采集非 root Android 与 9008 都无法获取的运行时信息。**

> **进度更新 · 2026-12-19**：阶段 0、实体按键 9008 恢复闭环与阶段 1B 裸机探针已**实测完成**，**U1–U4 已全部拿到真机定值**，详见 [handoff-2026-12-19.md](handoff-2026-12-19.md) 与 [runtime-memory-map.csv](data/handoff-2026-12-19/runtime-memory-map.csv)。当前仅剩 U5（Wi-Fi 子系统 ID 与 `bdwlan.e*` 匹配）待在后续 UEFI/Linux/Windows 阶段采集，已可直接进入 **阶段 2（离线构建 `tb371fcPkg`）**。

## 1. 剩余未知项清单

| 编号 | 未知项 | 影响模块 | 为什么非 root ADB / 9008 拿不到 |
|---|---|---|---|
| U1 | 运行时物理 RAM 分段（`/memory/reg`） | `BootShim`、`MemoryMapLib.c` | DTB 0 静态全零；运行时节点受 SELinux 限制 |
| U2 | 实际 `reserved-memory/*/reg`（尤其 12 个仅声明 `size` 的动态区，如 `secure_display_region`） | `MemoryMapLib.c`、UEFI 堆/FD 选址 | 运行时节点不可读，无法排除 ABL 动态分配 |
| U3 | ABL → 载荷入口现场：`x0`（FDT 地址）、载荷实际加载地址（PC）、`chosen/linux,initrd-start/end`、`androidboot.*` cmdline | `BootShim.S`、`ModuleEntryPoint.S`、`Sec.c` | 只存在于 ABL 跳转至载荷的一瞬间 |
| U4 | ABL 交接帧缓冲实参（物理地址、真实行跨度 `PixelsPerScanLine`、像素格式、方向） | `SimpleFbDxe` | 需在无 Android SurfaceFlinger 接管前实测 |
| U5 | Wi-Fi `0000:01:00.0` 精确 `vendor`、`device`、`subsystem_vendor`、`subsystem_device` 及实际加载的 `bdwlan.e*` | Windows QCA6390 驱动与板级文件匹配 | Android 非 root SELinux 拒绝读取 PCI config 与 `dmesg` |
| U6 | 蓝牙 UART/GPIO 实际运行时配置与 `vendor` / `modem_a` / `bluetooth_a` 运行期依赖全表 | Windows 蓝牙与单系统空间回收规划 | 需要 root 读 `/vendor/firmware_mnt` 与 `dmesg` 或离线提取镜像 |

> 另注：`oem display-cmdline` 存在于 `abl.elf` 命令表中，进入 Bootloader 时可顺手只读试探一次（无写入风险），但不替代 U1–U4 的实机转储。

## 2. 分阶段推进路线

### 阶段 0：测试通道前置检查（离线 + 无写风险）

1. **确认本地已有材料**：检查 `C:\Users\zhanf\Downloads\LenovoXiaoxinPAD127\lunaris-2.2.3-for-tb371fc\`（及社区 `Xpsoted/android_device_lenovo_TB371FC-TWRP`）是否含现成可 root ADB 的 TB371FC v2 recovery 镜像，避免重复造轮子。
2. **锁定原厂恢复基准**：已确认本地 `image\recovery.img`（104,857,600 B）零填充后 SHA-256 与实机 `recovery_a` 完全匹配（`94649360140db672...`，见 [ab-sha256.csv](data/edl-2026-12-19/ab-sha256.csv)）。
3. **测试分区策略**：**仅使用 `recovery_a`（LUN 0，`LBA 3154440..3180039`，100 MiB）作为首阶段探针槽位**，严禁改动 `xbl_a/b`、`abl_a/b`、`boot_a`、`dtbo_a`、`vbmeta_a`、`super`、`persist` 或任何 GPT。即使探针无法启动，9008 可在约 2.5 秒内把原厂 `recovery.img` 写回 `recovery_a`。
4. **确认 AVB 行为**：本机已解锁（`unlocked=yes`，`verifiedbootstate=orange`），按 AOSP 规则会允许启动未签名/重签名的 `recovery_a`（若实测仍被拦截，再评估仅在恢复测试期间确认原因，不盲改 `vbmeta`）。

### 阶段 1A：Root Linux Recovery 探针（推荐先做，最快覆盖 U1/U2/U5/U6）

目标：通过 `recovery_a` 引导进入一个带 root ADB shell（或极简 initramfs）的 Linux 环境，**不挂载任何可写分区**，一次性采齐运行时系统视图。

- **两条实现路径（二选一，优先 1）**：
  1. **最小复用方案**：使用原厂 `boot.img` / `recovery.img` 解出的 **4.19.157 内核 + 原 DTB 段 + 原 recovery DTBO**，仅修改 `ramdisk`（启用 root `adbd` 或在 `init` 中把采数结果写入 `/tmp` 并保持 USB ADB 在线），严格按 **boot header v2、页大小 4096 B、相同基址字段**重打包为 `< 100 MiB` 镜像。
  2. **现成 Recovery 方案**：若核实 `TWRP` / 社区 `recovery.img` 适配 ZUI 16.0.474（DTB 0 + DTBO 2，天马屏），也可直接用于拿 root ADB shell。注意核对面板驱动与触控是否匹配，即便黑屏只要 ADB 在线即可采数。
- **采集清单（全部只读）**：
  - `/sys/firmware/fdt`（二进制拷贝至本地仓库外分析，提取 `memory/reg`、`reserved-memory/*/reg`、`chosen/*`、`model`、`qcom,board-id`、`qcom,msm-id`）
  - `/proc/iomem`、`/proc/cmdline`、`/proc/partitions`、`/proc/meminfo`
  - `lspci -nnvv` 及 `/sys/bus/pci/devices/0000:01:00.0/{vendor,device,subsystem_vendor,subsystem_device,class,revision,resource}`
  - `dmesg`（重点筛选 `cnss`、`qca6390`、`bdwlan`、`Memory`、`reserved`、`OF: reserved mem`、`splash`、`nt36532`、`ktz8866`、`ufshc`）
  - `ls -la /vendor/firmware_mnt/image/qca6390/` 与 `/vendor/bt_firmware/image/`（复核运行时挂载与权限）
  - `blockdev --getss` / `--getsize64` 交叉复核 `/dev/block/sda..sdf`
- **退出标准**：
  - 本地离线解析完 `/sys/firmware/fdt`、`/proc/iomem` 和 PCIe ID，形成脱敏对照表并归档；
  - 将原厂 `recovery.img` 写回 `recovery_a`，经 `getsha256digest` 核对恢复至 `94649360140db672...`，重启正常进入 Android。

### 阶段 1B：ABL → 载荷裸机交接探针（覆盖 U3/U4，为 `BootShim` 定稿）

在阶段 1A 验证完 `recovery_a` 写/启/回滚闭环并拿到 Linux 内存图后，可选（强烈建议）制作一个极小的 ARM64 裸机探针，按同样 v2 recovery 封装写入 `recovery_a`：

1. 入口第一条指令起保留 `x0`（DTB 物理指针）、`x1–x3`、`sp`、`CurrentEL`、`adr` 获取的**真实加载物理地址 PC**。
2. 在不触碰 `0x9C000000` 以外可疑区域的前提下，使用极简位图字体直接向帧缓冲绘制关键寄存器十六进制值 + 四角色块（验证宽/高 `2944 × 1840`、行跨度 `11776 B`、BGRX32 与方向）。
3. 读出 `x0` 指向的 FDT 头（`magic`、`totalsize`）、`/memory/reg`、`/chosen/linux,initrd-start/end`、`bootargs` 前段，**实锤 BootShim 搬移源区间与目标 FD 地址无重叠**。
4. 若需要留存二进制记录，可拍照记录屏幕十六进制输出（零存储写入），测完立即用 9008 写回原厂 `recovery.img`。

### 阶段 2：锁定离线 UEFI 板包设计参数

拿到 U1–U5 后，立即把 [UEFI 移植设计](uefi-port.md) 中的待定项替换为实机定值：

- 最终确定 `BootShim` 目标 `FD_BASE` / `FD_SIZE`（避开所有实测保留区、FDT、initrd、XBL 日志及搬移源自身）。
- 以 [uefiplatLA.cfg](data/edl-2026-12-19/uefiplatLA.cfg) + 阶段 1A 实测 `reserved-memory` 合成 `Platforms/Lenovo/tb371fcPkg/Library/MemoryMapLib/MemoryMapLib.c` 与 `ConfigurationMapLib.c`。
- 核对 Mu-Silicium `build_uefi.py` 封装缺陷（显式支持 `pagesize=4096`、`header_version=2`、独立 DTB 段与原厂 `recovery DTBO`）。
- 依据 U5 确认 Windows QCA6390 对应的 `bdwlan.e*` 文件与硬件 ID（`PCI\VEN_17CB&DEV_1101&SUBSYS_...`）。

### 阶段 3 & 4：实机里程碑门禁（摘要）

1. **阶段 3（UEFI 菜单门禁）**：写入 `recovery_a` → 进入 UEFI 菜单，屏幕四角与日志连续，可重启，只读枚举全部 6 个 UFS LUN（与 [lun-geometry.csv](data/edl-2026-12-19/lun-geometry.csv) 及 [live-gpt.csv](data/edl-2026-12-19/live-gpt.csv) 完全一致）。
2. **阶段 4（WinPE 存储接管门禁）**：保持 Android 分区不动，通过 ARM64 WinPE 再次只读识别同一块 UFS 并确认输入方式；通过后再进入 [Windows 验收与空间规划](windows-bringup.md)。

## 3. 安全红线与回滚口诀

- **探针阶段禁止触碰**：`xbl_a/b`、`xbl_config_a/b`、`abl_a/b`、`aop_a/b`、`tz_a/b`、`hyp_a/b`、`devcfg_a/b`、`boot_a`、`dtbo_a`、`vbmeta_a`、`vbmeta_system_a`、`super`、`persist`、`metadata`、`userdata`、以及全部 6 个 LUN 的 GPT。
- **任意阶段异常时的标准回滚**（实测可用）：
  1. 若设备停在 Fastboot：直接 `fastboot flash recovery_a <原厂recovery.img>` 后 `fastboot reboot`。
  2. 若设备黑屏或循环重启：关机状态下按住 **音量+** 插入 USB 进入 9008（或长按电源+音量- 8s 强制关机再进），加载 `prog_firehose_ddr.elf` 后使用**仅含单个 `recovery_a` `<program>` 条目**的 XML 写回 `LBA 3154440`（`25600` 块，LUN 0），用 `getsha256digest` 核对恢复为 `94649360140db672...`，再执行 `--reset`。
- **隐私边界**：`/sys/firmware/fdt`、`dmesg`、原始镜像和本地备份目录始终留在仓库外，提交到仓库的文档与 CSV 仅保留硬件布局、地址区间、版本与脱敏哈希。
