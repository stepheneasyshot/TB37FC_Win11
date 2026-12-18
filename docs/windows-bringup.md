# Windows 11 ARM64 驱动与单系统验收

[返回项目首页](../README.md) · [设备基线](device-baseline.md) · [UEFI 移植设计](uefi-port.md) · [同平台案例](snapdragon-870-windows.md)

**最重要的验证点是 Windows 接管存储后仍能读到同一块磁盘。** UEFI 菜单使用固件中的 UFS 驱动。Windows 接管后，磁盘能否访问取决于 ACPI 描述、启动驱动和电源依赖。先让 ARM64 Windows PE（WinPE）只读枚举磁盘，再讨论系统部署。

以下为针对 TB371FC 的验证计划。已核对[实机 Android 拓扑](adb-2026-12-18.md)、公开源码和[同版本线刷包](zui-16.0.474.md)。所有 UEFI 与 Windows 验收项均待本机验证。

## 1. UFS 存储接管

- **UEFI 侧**　逐个枚举真实 UFS LUN，记录 BlockSize、LastBlock、设备路径、GPT 主备头和分区名称。首轮只读，先对照[Android 的六个 LUN 与 91 项映射](data/adb-2026-12-18/partitions.csv)和[Fastboot 分区字节数](data/fastboot-2026-12-18/partitions.csv)，再与同机 GPT 备份交叉比对。禁止套用小米的盘号、扇区数或分区脚本。
- **资源比对**　[联想主树][ufs]记录 UFS 控制器 0x01D84000、ICE 0x01D90000，GIC SPI 为 0x109。加 32 后是 0x129，与 [pipa UFS0][dsdt] 的 ACPI 中断相符。这是可复用的线索。联想 DT 分开描述控制器和 ICE，pipa ACPI 合并成长度为 `0x14000` 的窗口。须核实驱动实际访问范围和资源冲突。
- **供电**　[联想 overlay 的符号修正表][rails]将 VCC、VCCQ、VCCQ2 分别连接 PM8150 L17、L6、S4，PHY 另用 L5/L9。小米补丁只修部分电源投票，须进一步核对电压和时序。
- **Windows 侧**　`UFS0._STA` 依赖 `STOR`，`_DEP` 原指向 `PEP0`。检查 [Kona ACPI 更新库][update]定位 ChipInfo、SMEM、PlatformInfo 三个协议是否成功，缺失时会提前返回。记录最终 STOR、PUS3、设备 ID 和依赖项，确认 WinPE 自身能重复读 GPT。UEFI 读盘成功仍不能证明 Windows 启动盘驱动可用。

## 2. 制作 TB371FC 的 Windows ACPI 表

从 [pipa 表清单][acpi]及 [pipa_k 表清单][ktables]核对 DSDT、SSDT、APIC、GTDT、FACP、PPTT、DBG2 和 CSRT。后续涉及 PCIe 时再验证 MCFG、IORT 和 SMMU 映射。可参考 [make_pipa_k.py][script] 的修复目的，避免按固定字节位置修改目标 AML。

1. 按 [Kona BSP](https://github.com/WOA-Project/windows_silicon_qcom_kona) 实际使用的 INF 验证 `_HID` 和 `_UID`。PEP0 的 QCOM0519 与 PEPH 内的 DEV_0519 要与驱动预期同步，目标为 QCOM2519 时两处都要匹配。UFS0 原本为 QCOM24A5，不能按统一前缀重写全部节点。
2. 检查 UFS0、PEP0、SCM0 依赖顺序，保留启动日志。小米脚本提供的依赖替换只是特定故障下的实验，不能直接设作本机默认值。
3. 先屏蔽未验证的板级外设。联想 [DTBO][pm] 含 PM8009，不能套用 pipa 因移除该 PMIC 制作的包计数修补。逐项检查电源资源、包计数与校验和。

### 先分清电源管理故障与存储故障

Windows 电源引擎插件（PEP）参与平台电源和时钟管理。小米平板 6 将 [QualcommPEP](https://github.com/NikkaGames/QualcommPEP) 移植到 SM8250，详见 [pipa 的 PEP 记录](https://github.com/nishant713/woa-pipa-v2/blob/main/docs/PEP_FINDINGS.md)。应逐项确认板级电源资源，不因文件名含 8250 就认定驱动可用。

| 现象 | 优先核对 | 依据 |
|---|---|---|
| UEFI 看到盘，WinPE 看不到 | UFS0 是否启用、ACPI 最终资源、启动驱动是否匹配、PEP 和 SCM 依赖 | [UFS0 声明][dsdt]、[固件更新代码][update] |
| 更换电源驱动后停在启动画面或蓝屏 `0x7B` | 与上一次可启动配置比较，确认系统盘的前置设备能否在启动期就绪。保留原始错误码、崩溃参数和调试记录 | [K40 的调试记录](https://github.com/zhishixuebao-0791/K40_Win11/blob/main/Alioth-Engineering/notes/dead-ends-and-breakthroughs.md) |
| 设备管理器中 PEP 出现 Code 31 | 核对 PEPH 与设备 ID 是否一致、包元素计数、资源解析和驱动初始化日志 | [pipa 的 ACPI 修复说明][script] |
| 启用串行总线后卡死 | 核对每个串行引擎的协议、引脚和时钟，先移除不属于本板的参考平台节点 | [小米 QUP 调试记录][qup] |

以上是根据其他设备记录整理的排查顺序。尚未在目标机观察到这些 Windows 故障。

## 3. 外设差异与驱动移植

UEFI 只需支持初期引导、调试与必要输入。触控、网络、音频和 GPU 在 Windows 下需要分别验证对应的 ACPI 节点、驱动与固件。可按[固件索引](data/zui-16.0.474/firmware-index.csv)在本包的 vendor、modem、bluetooth 和 XBL 中定位板级资料。下表汇总[联想 DTBO][overlay]、[板级驱动记录][hardware]与[小米平板 6 项目][woa]的差异。

| 外设 | 数据依据与建议 |
|---|---|
| USB、按键 | 先验证实体按键和可靠重启，再分别测试 USB 设备模式、主机模式、VBUS 和角色切换。联想 [硬件表][hardware]列出 DWC3、PM8150B、PS5169 和 FSA4480。不能由 ADB 正常推定 UEFI USB 键鼠可用 |
| 触控 | [pipa][qup] 用 SPI4、0x990000、IRQ GPIO39。联想使用 [SPI14、0x880000][spi]，[复位 GPIO56、IRQ GPIO68][touch]。本机为[天马 NT36532，触控固件 0x1A](adb-2026-12-18.md#面板供应商和触控版本)。分别核对控制器中断和触摸芯片中断，重做管脚、时钟、固件及坐标方向。其他批次仍应单独识别 |
| 背光 | 小米单路 I²C11。联想 [两颗 KTZ8866][bl]各在 I²C5 和 I²C11，地址均为 0x11。两侧共享使能引脚，验证亮度同步与息屏恢复 |
| Wi-Fi、蓝牙 | [实机 wlan0 路径](adb-2026-12-18.md#wi-fi-和蓝牙)指向 `0x1C00000` 下的 `0000:01:00.0`，与[主树][wifi]及[Linux 板级实现][linuxport]一致。按 PCIe0 建模，仍需硬件 ID、蓝牙 UART6、使能 GPIO 和板级校准文件。不能直接沿用小米的 `bd_pipa255.elf` |
| 音频与电池 | 联想 [板级实现][linuxport]使用四颗 TFA9894、MM8013 电量计。[本机汇总](data/adb-2026-12-18/hardware-summary.txt)报告 WCD938X、TFA98XX 和 `tfa98xx_QS.cnt`。小米使用 AW88261。联想的功放参数、PM8150B 充电控制及电量估算需独立验证 |
| GPU | 先保留基础显示，等内存、PEP、SMMU、温控和供电稳定后再接 Adreno 驱动。[pipa 作者][woa]说明其部分 GPU 代码未公开，不作为首版前提 |

### 验证重点

- **输入与网络**　先保留 USB 键鼠调试能力。触控需检查四角坐标、多点、息屏唤醒和显示驱动接管后的恢复。无线网络至少区分芯片枚举、关联、地址获取和实际联网四项结果。
- **显示与 GPU**　分别记录基础显示、桌面窗口管理器（DWM）合成和应用渲染使用的适配器。小米的[测试日志](https://github.com/nishant713/woa-pipa-v2/blob/main/docs/STATUS_LOG.md)记录过触控复位和固定高频，不能以桌面帧率代替兼容性、功耗和温控测试。
- **电源**　分别检查电量读取、接入供电、拔插、充电控制、温度监测和待机恢复。读到电量百分比只能证明电量计通路工作。

## 4. 逐阶段验收

| 阶段 | 通过标准 | 失败时优先排查 |
|---|---|---|
| 离线准备 | 已保存相同构建的恢复材料。镜像反解与目标格式一致。RAM 区间无重叠。核心 DXE 来源明确 | 头格式、DTBO、页大小、FD 大小、板号、恢复途径 |
| 早期启动 | 能区分 BootShim、SEC、DXE 各阶段，屏幕四角的测试色块位置正确，日志连续 | ABL、搬移、x0、堆栈覆盖、GOP 行宽 |
| UEFI | 可重复冷启动到菜单，能退出或重启。只读识别全部预期 LUN 和 GPT | RAM 协议、SMEM、时钟、UFS DXE |
| Windows PE | 能引导 ARM64 WinPE，稳定读内置盘，至少有一种输入方式 | 最终 ACPI、PEP/SCM、UFS 驱动、USB |
| Windows 桌面 | 记录系统构建、驱动版本及可用外设，脱离电脑后可重复冷启动、关机和重启 | 引导入口、ESP、启动盘驱动、关机与重启时的电源状态 |

### 单系统验收条件

以下检查面向最终只保留 Windows 的用途。每项均应附实测记录，仍有缺口时保留 Android 恢复入口。

- [ ] 拔掉电脑后能从完全关机状态启动 Windows，并可以正常关机、重启。记录是否依赖外部工具、手动选槽或重新加载 UEFI。
- [ ] UEFI、WinPE 和已安装 Windows 对系统盘的容量与分区边界认知一致，冷启动后仍然可读写。
- [ ] 有可持续使用的输入、显示和联网方式，明确记录是否依赖扩展坞、外接键鼠或网卡。
- [ ] 已验证电池供电、充电、温控和息屏恢复，明确未支持的睡眠或唤醒模式。
- [ ] 已验证从启动失败状态恢复的路径，离线备份可读，已保存必要固件、校准数据和原厂引导组件。
- [ ] 已根据本机 GPT 单独评审需要保留与可回收的空间，确认没有运行时依赖残留在待删除区域。

### 每次实测建议记录

| 记录项 | 需要保留的信息 |
|---|---|
| 环境 | 日期、型号、ZUI 完整构建、活动槽、面板与容量、供电方式 |
| 输入 | UEFI、DTB、DTBO、ACPI 和驱动的来源及散列，Windows 构建与架构 |
| 改动 | 相对最近一次可用配置的差异，测试目的和预期结果 |
| 结果 | 最后一个成功阶段、脱敏日志、错误码、LUN 与 GPT 比对结果、重启后是否复现 |
| 恢复 | 能否退出或恢复到原系统，哪些现象仍待复核 |

本计划不指定 Windows 的分区编号或磁盘写入命令。实际分区布局以[本机基线与恢复材料](device-baseline.md)为准。

[woa]: https://github.com/nishant713/woa-pipa-v2
[acpi]: https://github.com/Project-Silicium/Silicium-ACPI/blob/main/Platforms/Xiaomi/pipa/AcpiTables.inf
[dsdt]: https://github.com/Project-Silicium/Silicium-ACPI/blob/main/Platforms/Xiaomi/pipa/Decompiled/DSDT.dsl#L60-L96
[update]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Silicon/Qualcomm/KonaPkg/Library/AcpiTableUpdateLib/AcpiTableUpdate.c
[ktables]: https://github.com/nishant713/woa-pipa-v2/blob/main/acpi/pipa_k/AcpiTables.inf
[script]: https://github.com/nishant713/woa-pipa-v2/blob/main/acpi/make_pipa_k.py
[qup]: https://github.com/nishant713/woa-pipa-v2/blob/main/docs/PIPA_QUP_MAP.md
[overlay]: https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc-overlay.dts#L1-L7
[ufs]: https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc.dts#L3674-L3686
[rails]: https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc-overlay.dts#L9704-L9715
[pm]: https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc-overlay.dts#L1698-L1726
[bl]: https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc-overlay.dts#L9250-L9280
[spi]: https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc.dts#L21775-L21787
[touch]: https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc-overlay.dts#L8313-L8323
[wifi]: https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc.dts#L5985-L5996
[hardware]: https://github.com/cyjin-yl/tb371fc-index/blob/main/docs/hardware.md
[linuxport]: https://github.com/cyjin-yl/tb371fc-mainline/blob/main/patches/tb371fc/0002-arm64-dts-qcom-sm8250-add-Lenovo-TB371FC.patch
