# 联想 TB371FC 原生 Linux 移植调研与 Windows 11 ARM64 记录

目标设备是联想小新 Pad Pro 12.7 骁龙版（2023，Snapdragon 870 / SM8250-AC）。当前目标是用原生 Linux 完整替换 Windows，从内置 UFS 独立启动，无需电脑或 microSD。

**[Linux 案例与替换方案 · 2026-12-25](docs/linux-tb371fc-2026-12-25.md)**　建议以 PadTop 的 Ubuntu 桌面和 USB 适配为基础，改用现有 `win` 分区承载 ext4 根文件系统。已核对同型号案例、启动脚本和本机布局。当前仅完成调研，尚未构建、刷写或清除 Windows。

## Windows 移植留档

**当前进度 · 2026-12-25（已暂停推进）**　已完成 [阶段 0–1B](docs/handoff-2026-12-19.md)、[阶段 2 离线构建](docs/stage2-build-2026-12-19.md)、[阶段 3 UEFI 首启门禁](docs/stage3-bringup-2026-12-19.md)、[阶段 4 内置 UFS ARM64 WinPE 通关](docs/stage4-winpe-usb-2026-12-19.md)、[阶段 5A Windows 11 Pro 首进桌面](docs/stage5a-win11-desktop-2026-12-20.md) 与 **[阶段 5B-0 / 5B-2A 核心驱动入库](docs/stage5b-driverstore-2026-12-21.md)**（`C:` 已扩满 `103 GB`，**20/20** `QCOM25xx` 核心硅片/PMIC/USB 驱动静默入库）。

**[阶段 5B-2C 收尾 · 2026-12-25](docs/stage5b-v14-v15-usb-wrapup-2026-12-25.md)**　已完成 `v14` 全部 16 份日志与离线注册表取证（`QCOM250B`/`QCOM250C`/`QCOM250D`/`QCOM2597` 均零报错启动，鼠标无反应根因为 `qcursext.inf` 写入 `RoleSwitchMode=3` 等待 `UCP0`）；单变量改为 `RoleSwitchMode=1` 后复现未上电/未开时钟的转圈重启；随后完成 `qcpep` 与 `UsbConfigDxe` 反汇编调研及 `v15`/`v15b` 实测（RELEASE 静默模式下仍无 5V 供电且卡 Silicium 界面）。项目现已暂停，所有踩坑记录、镜像索引与快速恢复桌面/原厂路径见[收尾文档](docs/stage5b-v14-v15-usb-wrapup-2026-12-25.md)。

> **暂勿运行随包刷机脚本。** 它引用的 `FHLoaderErase.xml` 在样本中缺失，后续指令会写入 GPT 和用户数据区。详见[恢复脚本审查](docs/zui-16.0.474.md#恢复脚本审查)。

## 技术文档

| 文档 | 内容 |
|---|---|
| [TB371FC 原生 Linux 案例与替换方案](docs/linux-tb371fc-2026-12-25.md) | 同机型 Ubuntu、Fedora、Arch 实测范围，USB Host 证据，内置 UFS [分区与验收计划](docs/linux-tb371fc-2026-12-25.md#tests) |
| [设备基线与刷机前置条件](docs/device-baseline.md) | 本机 ADB 结果、只读采集命令、原厂镜像、备份与恢复条件 |
| [TB371FC 实机采集记录](docs/adb-2026-12-18.md) | AVB 摘要、分区映射、保留内存、[天马面板与触控版本](docs/adb-2026-12-18.md#面板供应商和触控版本)、外设拓扑及[缺失资料获取方法](docs/adb-2026-12-18.md#如何补齐缺失资料) |
| [Bootloader 实机核查](docs/fastboot-2026-12-18.md) | Fastboot 变量、A/B 槽与快照状态、91 项物理分区容量及模板核对 |
| [9008 只读核查与固件补充](docs/edl-2026-12-19.md) | 9008 通路实测、6 LUN 几何与主备 GPT、A/B 槽摘要、`abl.elf` 命令表、`uefiplatLA.cfg` 与无线线索 |
| [裸机交接探针与内存布局实测](docs/handoff-2026-12-19.md) | 阶段 0 盘点、9008 恢复闭环、EL1/`SCTLR_EL1` 交接寄存器、DRAM 两段与空洞、35 项实时 `reserved-memory`、GOP 实参 |
| [阶段 2：`tb371fcPkg` 操作指南](docs/stage2-mu-silicium-plan.md) | WSL2 编译环境、相对 `pipaPkg` 的 5 处实测差异（含 `BootShim.S` 坑位）、51 个 EFI 提取与 v2+AVB 打包流程 |
| [阶段 2 构建与物料记录](docs/stage2-build-2026-12-19.md) | 固定提交基线、踩坑修复、`SILICIUM_UEFI.fd` 与 `100 MiB` 镜像校验摘要、阶段 3 刷入清单 |
| [阶段 3 首启调试与踩坑台账](docs/stage3-bringup-2026-12-19.md) | BOM、`MemoryMapLib` 重叠、`ArmMmuLib` 拆分崩溃、`"TZApps Reserved"` 标签缺失等已解决问题台账、镜像 SHA-256 与防复发清单 |
| [阶段 4 通关记录与全量踩坑台账](docs/stage4-winpe-usb-2026-12-19.md) | LUN 0 GPT 重构、`AcpiTables.inf` GUID、`0x80D00000` 锁死、`URS0._STA=Zero` 破案、6 LUN `diskpart` 实证 |
| [阶段 5A 首进桌面与踩坑台账](docs/stage5a-win11-desktop-2026-12-20.md) | 4Kn NTFS 部署、`bcdboot` 系统存储、`GeneralizationState=4` 原厂还原、`Panther` 队列重置、直进 Win11 Pro 桌面 |
| [阶段 5B 驱动调研与避坑清单](docs/stage5b-driver-survey-2026-12-20.md) | `windows_silicon_qcom_kona` 核心 INF 索引、`QCOM25xx` HID 对齐、`QualcommPEP` 空分支避坑、TB371FC 外设路线 |
| [阶段 5B-0/5B-2A 体检与驱动入库](docs/stage5b-driverstore-2026-12-21.md) | `C:` 扩满 `103 GB`、WinPE `dism 0x80004002`、平板 RTC `2024-04-01` 证书踩坑、20/20 驱动静默入库 |
| [阶段 5B-2B PEP 与蓝屏排查](docs/stage5b-v13-pep-debug-2026-12-21.md) | 十轮启动对照、CPU #4 超时、ESP 回读路径、转储与事件时间线、USB-C 验证计划 |
| [阶段 5B-2C v14 USB 首测](docs/stage5b-v14-usb-nopep-2026-12-23.md) | 本机中断映射、ESP 卸载报错与离线复核、Windows 桌面证据、Host 分层排查和验收条件 |
| [阶段 5B-2C 收尾与 v15 USB 踩坑](docs/stage5b-v14-v15-usb-wrapup-2026-12-25.md) | v14 取证闭环、`RoleSwitchMode=1` 对照、`qcpep`/`UsbConfigDxe` 反汇编、v15/v15b 踩坑与暂停恢复指引 |
| [跨设备 OS 移植通用实战手册](docs/cross-device-porting-playbook.md) | 从 TB371FC 提炼的可复用方法论：通用防坑清单、Win11 专属陷阱、Linux/macOS·UniXNU 迁移对照与新设备自检卡 |
| [下一步未知项推进计划](docs/next-steps-plan.md) | 剩余 6 项运行时未知项、阶段 1A/1B `recovery_a` 探针设计、安全红线与回滚口诀 |
| [ZUI 16.0.474 固件核查](docs/zui-16.0.474.md) | 镜像摘要、分区模板、设备树、XBL 配置、51 个 EFI 模块对照和外设固件索引 |
| [UEFI 移植设计](docs/uefi-port.md) | 从小米平板 6 建立联想板包，逐文件分析镜像封装、内存、显示和 DXE 驱动 |
| [Windows 驱动与单系统验收](docs/windows-bringup.md) | UFS 接管、ACPI、电源管理、外设差异、故障排查与验收清单 |
| [骁龙 870 原生 Windows 案例](docs/snapdragon-870-windows.md) | 六组设备的公开记录，区分已进桌面、仅标注可启动和部分驱动可用 |

## Windows 移植路线（暂停）

以小米平板 6（`pipa`）的 Mu-Silicium 启动框架为基础，按 TB371FC 设备树和原厂固件建立独立板包。两机的 UFS 地址和中断相符，但镜像封装、内存保留区、触控总线与背光接线均需单独核对。

1. **离线构建 `tb371fcPkg`（已完成）。** 已基于阶段 1B 真机定值与本机 `xbl.elf` 的 51 个 DXE 模块完成编译与 `100 MiB` v2 + `AVB0`/`AVBf` 封装校验（见[阶段 2 构建与物料记录](docs/stage2-build-2026-12-19.md)）。
2. **首个实机目标。** 进入 UEFI 菜单，显示连续日志，能够重启并只读识别真实 UFS 与分区表。
3. **Windows 接管。** 从 ARM64 WinPE 再次识别系统盘，验证输入设备，再开展完整系统与驱动测试。
4. **单系统验收。** 验证脱离电脑冷启动、充电、温控和恢复能力，再根据本机分区布局规划空间回收。

> **保留 Android 恢复入口。** [同型号的实机记录](https://github.com/oproskyrin/TB371FC-6.12/blob/main/docs/U_BOOT_PORT.md)指出原厂 ABL 不支持主机发起的 `fastboot boot`。目标机的这一能力尚待核实。不要直接套用小米的镜像、槽位或分区脚本。

## 参考资料

下列项目按用途归类。各篇文档另附对应源码、设备树、补丁和测试日志的链接。部分项目依赖本地固件或未公开的驱动，引用仓库不代表其产物可直接用于 TB371FC。

### UEFI、ACPI 与 Windows 平台驱动

| 项目 | 参考内容 |
|---|---|
| [Project-Silicium/Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium) · [设备状态表](https://github.com/Project-Silicium/Mu-Silicium/blob/main/Status.md) | UEFI 主工程、Kona 平台、pipa 板包与各机型的 Windows 支持状态 |
| [Project-Silicium/Silicium-ACPI](https://github.com/Project-Silicium/Silicium-ACPI) | Kona 公共表和 pipa 的 DSDT、设备依赖、硬件 ID |
| [Project-Silicium/Device-Binaries](https://github.com/Project-Silicium/Device-Binaries) | 各机型 EFI 二进制模块目录和依赖对照 |
| [WOA-Project/windows_silicon_qcom_kona](https://github.com/WOA-Project/windows_silicon_qcom_kona) · [NikkaGames/QualcommPEP](https://github.com/NikkaGames/QualcommPEP) | Kona 平台驱动与电源引擎插件参考 |
| [nishant713/woa-pipa-v2](https://github.com/nishant713/woa-pipa-v2) · [前期工程](https://github.com/nishant713/woa-pipa) · [DevEslam1/woa-pipa](https://github.com/DevEslam1/woa-pipa) | 小米平板 6 的 UEFI 补丁、ACPI 修改、驱动和实测限制 |

### TB371FC 板级资料

| 项目 | 参考内容 |
|---|---|
| [tb371fc-desktop/devicetree](https://github.com/tb371fc-desktop/devicetree/tree/tb371fc/qcom/original) | 原厂设备树与覆盖层，核对板号、保留内存、UFS 供电和外设走线 |
| [moluanshanhe/uefi-tb371fc-](https://github.com/moluanshanhe/uefi-tb371fc-) · [配套适配补丁](https://github.com/moluanshanhe/UniXNU-tb371fc-hajimi/blob/main/patches/uefi-tb371fc/tb371fc-2944x1840.patch) | `j716fPkg` 目录内的 TB371FC 显示与早期交接代码。旧机内存假设需复核 |
| [UniXNU/UniXNU](https://github.com/UniXNU/UniXNU) · [xiuyityer/UniXNU-tb371fc](https://github.com/xiuyityer/UniXNU-tb371fc) | 其他操作系统的实机启动、BootShim、图形输出与 V135 镜像打包 |
| [oproskyrin/TB371FC-6.12](https://github.com/oproskyrin/TB371FC-6.12) | 裸机棋盘格实测、recovery v2 封装和原厂 ABL 限制 |
| [cyjin-yl/tb371fc-index](https://github.com/cyjin-yl/tb371fc-index) · [cyjin-yl/tb371fc-mainline](https://github.com/cyjin-yl/tb371fc-mainline) | 硬件清单、Linux 板级实现、显示和外设调试记录 |
| [Xpsoted/android_device_lenovo_TB371FC](https://github.com/Xpsoted/android_device_lenovo_TB371FC) · [TWRP 设备树](https://github.com/Xpsoted/android_device_lenovo_TB371FC-TWRP) | Android 与 recovery 的板级配置、分区挂载和设备树对照 |
| [LarrysGIT/Root_TB371FC](https://github.com/LarrysGIT/Root_TB371FC/blob/main/README_CN.md) | 较早 ZUI 版本的解锁与高通 9008 恢复记录 |

### 其他骁龙 870 实机项目

| 机型 | 项目与用途 |
|---|---|
| 小米平板 5 Pro Wi-Fi · `elish` | [lgs3137/windows_oem_xiaomi_elish](https://github.com/lgs3137/windows_oem_xiaomi_elish) 提供板级驱动资料，[sjkxciuciu/WOA-AT-ELISH](https://github.com/sjkxciuciu/WOA-AT-ELISH) 记录 Adreno 650、WDDM 和 Mesa 的协作方式 |
| Redmi K40 / POCO F3 · `alioth` | [zhishixuebao-0791/K40_Win11](https://github.com/zhishixuebao-0791/K40_Win11) 的实机日志、[quyunze0215/K40_Win11](https://github.com/quyunze0215/K40_Win11) 的镜像说明和 [jungdesign/alioth-woa-drivers](https://github.com/jungdesign/alioth-woa-drivers) 的电源实验 |
| POCO F4 / Redmi K40S · `munch` | [olzhas0986/WoA-xiaomi-munch](https://github.com/olzhas0986/WoA-xiaomi-munch) 的内置 UFS 启动记录、[0xSelenicDove/edk2-msm-munch](https://github.com/0xSelenicDove/edk2-msm-munch) 的双启动与触控适配、[woa-installer](https://github.com/0xSelenicDove/woa-installer) 的安装流程 |

### 官方资料与工具

- [联想 TB371FC 用户指南](https://iknow.lenovo.com.cn/spider/detail/kd/417237)
- [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) 和 [Android 启动加载器锁定与解锁](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking)
- [微软 Windows 11 Arm64 镜像](https://www.microsoft.com/zh-cn/software-download/windows11arm64)
