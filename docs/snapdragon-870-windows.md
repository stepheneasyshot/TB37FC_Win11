# 骁龙 870 原生运行 Windows 的实机案例

[返回项目首页](../README.md) · [TB371FC 设备基线](device-baseline.md) · [UEFI 移植设计](uefi-port.md)

核查于 2026 年 12 月 18 日。范围是通过设备上的 UEFI 启动 Windows ARM64，排除安卓桌面模式、远程桌面、虚拟机和游戏转译工具。以下结果来自项目作者的实机记录和维护者的适配表，未独立刷机复现。同一代号下的地区版本合并统计，不代表每个版本都经过测试。

**四组设备有进入 Windows 11 桌面的公开记录，另两款仅查到项目状态表标注可启动。** 对 TB371FC 的移植，最值得复用的是小米平板 6 的启动与驱动调试经验。小米平板 5 Pro Wi-Fi 版提供了 Adreno 650 图形加速案例，K40 的启动故障记录有助于排查电源与存储依赖。

## 六组设备对照

| 设备和代号 | 公开证据 | Windows 下的主要限制 |
| --- | --- | --- |
| POCO F4 / Redmi K40S · `munch` | [6 GB POCO F4 内置存储安装](https://github.com/olzhas0986/WoA-xiaomi-munch)和[另一套 Android 双启动实测](https://github.com/0xSelenicDove/edk2-msm-munch/blob/master/README.zh-CN.md) | 双启动项目能触控，可外接 USB 网卡。缺内置 Wi-Fi、蜂窝和 GPU 加速 |
| Redmi K40 / POCO F3 / Mi 11X · `alioth` | [K40 桌面调试记录](https://github.com/zhishixuebao-0791/K40_Win11/blob/main/Alioth-Engineering/notes/dead-ends-and-breakthroughs.md#L124)和[主线适配表](https://github.com/Project-Silicium/Mu-Silicium/blob/main/Status.md#xiaomi-poco-f3--redmi-k40--mi-11x) | 主线列出触控、扬声器和蓝牙可用。仍缺 WLAN、移动数据和 GPU 加速 |
| 小米平板 5 Pro Wi-Fi · `elish` | [Windows 11 Pro 26300.9457 实测](https://github.com/sjkxciuciu/WOA-AT-ELISH) | 特定驱动组合有 GPU 加速。相机、指纹未完成，复现依赖额外文件 |
| 小米平板 6 标准版 · `pipa` | [Windows 11 Pro 22621 实测](https://github.com/nishant713/woa-pipa-v2) | 桌面 GPU 移植代码未公开，触控有复位记录，待机未完成 |
| 联想拯救者 Y700 初代 · `9707f` | [主线标记 Windows 可启动](https://github.com/Project-Silicium/Mu-Silicium/blob/main/Status.md#lenovo-legion-tab-y700) | 项目不活跃，显示、存储、CPU、USB 主机可用，缺触控、Wi-Fi、充电和 GPU 加速 |
| realme GT Neo 2 · `bitra` | [主线标记 Windows 可启动](https://github.com/Project-Silicium/Mu-Silicium/blob/main/Status.md#realme-gt-neo-2) | 项目不活跃，显示、存储、CPU、USB 主机可用，缺触控、Wi-Fi、充电和 GPU 加速 |

[Mu-Silicium 原始状态表](https://raw.githubusercontent.com/Project-Silicium/Mu-Silicium/main/Status.md)把骁龙 865、865+ 和 870 放在同一节。核对时应按设备代号定位，并区分 UEFI 与 Windows 两栏。后两款仅在本次核查中确认了项目状态，未核实具体 Windows 版本或完整安装记录。芯片型号可对照 [POCO F3 规格](https://www.mi.com/uk/product/poco-f3/specs/)、[realme GT Neo 2 规格](https://www.realme.com/global/realme-gt-neo-2/specs)及[联想社区初代 Y700 实测](https://shop.lenovo.com.cn/stryoutnew/report/119_2.html)。

## 手机的安装与启动记录

### POCO F4 / Redmi K40S

[olzhas0986 的实测表](https://github.com/olzhas0986/WoA-xiaomi-munch/blob/main/STATUS.md)明确给出了设备、系统版本和存储位置。6 GB POCO F4 从内置 UFS 启动 Windows 11 IoT Enterprise LTSC 24H2 ARM64，版本为 26100.1742。系统识别 8 核、约 5.34 GiB 可用内存，能用 USB 鼠标和 U 盘。该项目使用微软基础显示驱动，无触控或 GPU 加速。[源码仓库](https://github.com/olzhas0986/WoA-xiaomi-munch)不附现成 UEFI 或 Windows 镜像。

[0xSelenicDove 的 EDK2 项目](https://github.com/0xSelenicDove/edk2-msm-munch/blob/master/README.zh-CN.md)在一台测试机上保留 A 槽 Android，用 B 槽 UEFI 引导 Windows。其 FocalTech 触控驱动可用，但顶部约 25 像素难以触及，休眠恢复未完成。USB 键鼠、USB 网卡可用，内置 Wi-Fi、蓝牙、蜂窝、音频和电量显示仍未完成。关机或重启可能出现 `INTERNAL_POWER_ERROR`。作者公开了[双系统安装器](https://github.com/0xSelenicDove/woa-installer)和[固件发布页](https://github.com/0xSelenicDove/edk2-msm-munch/releases)，并明确提醒创建系统分区会清空用户数据。

### Redmi K40 / POCO F3 / Mi 11X

[原始调试记录](https://github.com/zhishixuebao-0791/K40_Win11/blob/main/Alioth-Engineering/notes/phase13-validation-and-phase14-plan-20261016.md#L271)提到桌面显示 Build 22621 测试模式水印。2026 年 10 月 22 日，[开发者记录](https://github.com/zhishixuebao-0791/K40_Win11/blob/main/Alioth-Engineering/notes/dead-ends-and-breakthroughs.md#L124)显示 `phase17g-base` 进入桌面，电脑通过 USB 连接 WinDbg。该调试连接本身不能证明内置 Wi-Fi 可用。后续电源管理驱动实验出现过 [0x7B 启动故障](https://github.com/zhishixuebao-0791/K40_Win11/blob/main/Alioth-Engineering/notes/dead-ends-and-breakthroughs.md#L181-L188)。

[Mu-Silicium 主线](https://github.com/Project-Silicium/Mu-Silicium/blob/main/Status.md#xiaomi-poco-f3--redmi-k40--mi-11x)另列出触控、蓝牙、扬声器、部分传感器、电量和 USB 主机可用，充电较慢。同一代号有多套驱动组合，不能据此推断上面的实验镜像自带全部驱动。

K40 的[电源管理排查笔记](https://github.com/zhishixuebao-0791/K40_Win11/blob/main/Alioth-Engineering/notes/dead-ends-and-breakthroughs.md)还记录了一个与 TB371FC 有关的故障。名为 `qcpep8250.sys` 的驱动访问了另一平台的寄存器，导致 CPU 在初始化时卡死。后续尝试为 PEP0 分配替代驱动时，UFS0 的启动依赖又造成 `0x7B`。应区分这两种故障，保留能进桌面的最小配置和每次改动的日志。[下游产物说明](https://github.com/quyunze0215/K40_Win11)和[实验驱动](https://github.com/jungdesign/alioth-woa-drivers)可用于追踪处理思路。

## 平板的 GPU 加速与复现限制

### 小米平板 5 Pro Wi-Fi 版

机型限定为 M2105K81AC。[lgs3137 的平台仓库](https://github.com/lgs3137/windows_oem_xiaomi_elish)列出触控、Wi-Fi、蓝牙、15～18 W 充电、磁吸键盘、八扬声器、麦克风和传感器支持。其默认配置中 GPU 仅渲染，桌面显示仍在调试。[已知问题](https://github.com/lgs3137/windows_oem_xiaomi_elish/blob/main/Platform/Drivers/README.md)还指出，默认基础显示驱动在系统自动息屏后可能无法唤醒。

[WOA-AT-ELISH 于 2026 年 12 月 13 日公开的实测](https://github.com/sjkxciuciu/WOA-AT-ELISH)采用上述 UEFI 和平台驱动，另加自研 WDDM 驱动与 Mesa。作者报告 Adreno 650 接管显示，桌面窗口管理器在画面变化时达到 100～120 帧/秒，部分 ARM64 和 x64 程序可使用 Direct3D 10/11 加速。该帧率只衡量桌面合成，不能推算游戏性能。

该项目的图形路径为 `应用或 DWM → Direct3D 10/11 → Mesa d3d10umd 与 Zink → Vulkan Turnip → WDDM 内核驱动 → Adreno 650`。复现时要分别测试桌面合成、ARM64 程序和转译运行的 x64 程序。作者还说明 32 位程序、D3D9 和 D3D12 存在限制，详见[兼容性记录](https://github.com/sjkxciuciu/WOA-AT-ELISH/blob/main/BUGS.md)。

这套组合需要另备固件和驱动二进制。作者只在自己的平板上分段验证安装脚本，使用临时 UEFI 引导，重启回安卓后需要电脑再次引导。未验证 5G 版或 12.4 英寸版。[项目说明及限制](https://github.com/sjkxciuciu/WOA-AT-ELISH)

### 小米平板 6 标准版

[woa-pipa-v2 于 2026 年 12 月 14 日更新的状态表](https://github.com/nishant713/woa-pipa-v2)记录 Windows 可进桌面，多点触控、内置 Wi-Fi、蓝牙和扬声器可用。USB 键鼠在关闭 USB 内核调试时可用。右侧扬声器在较高音量下会有杂音，前置相机可供部分浏览器和应用使用。充电行为未充分验证，麦克风、后摄和现代待机未完成。

[GPU 测试记录](https://github.com/nishant713/woa-pipa-v2/blob/main/docs/GPU_ELISH_PORT.md)与[实机日志](https://github.com/nishant713/woa-pipa-v2/blob/main/docs/STATUS_LOG.md)显示，作者移植了 elish 的图形驱动，繁忙桌面约 46～59 帧/秒。其余应用主要由 CPU 绘制，GPU 移植代码仅保留在作者本地。日志还记录了触控控制器复位，以及测试时固定高频、缺少空闲降频和温控降频的问题。作者的 [Windows 与 Ubuntu 双启动](https://github.com/nishant713/woa-pipa-v2/blob/main/docs/LINUX_DUALBOOT.md)通过 ESP 上的 GRUB 菜单切换系统。部署示例已经移除 Android，脚本写死了分区大小，不能将其盘号、槽位或脚本移用到联想平板。

同机型的[其他移植记录](https://github.com/DevEslam1/woa-pipa)曾显示 Wi-Fi 关联成功但不能上网，且作者标注部分结果有待重新验证。对目标板验收时，应分别记录关联、获取地址和实际连通性。

## 对联想 TB371FC 的启示

先核对机身型号和代号，再确认同一项目是否提供配套的 UEFI、ACPI 表、Windows ARM64 驱动，以及对应的系统版本和分区要求。[K40 驱动说明](https://github.com/zhishixuebao-0791/K40_Win11/blob/main/Alioth-Engineering/notes/driver-requirements.md)解释了平台驱动和机型驱动的分工。触控、屏幕、无线网络和音频都可能依赖具体主板，不能仅按骁龙 870 选刷机包。

评估能否日用时，优先确认断开电脑后能否再次启动、内置网络能否联网、息屏能否恢复、充电和温控是否可靠。上述项目均有功能缺口或复现限制，不建议在主力设备上直接尝试。涉及重新分区时，应先备份数据、分区表与原始启动分区，并确认有适用于本机的恢复手段。
