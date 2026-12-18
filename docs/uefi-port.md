# 从小米平板 6 的 Mu-Silicium 移植到 TB371FC

[返回项目首页](../README.md) · [设备基线](device-baseline.md) · [Windows 接管与验收](windows-bringup.md)

**首个里程碑是从联想启动加载器进入可重复启动的 UEFI 菜单，显示日志并只读识别内置 UFS。** 以小米平板 6（`pipa`）的 Windows 引导流程为基础，新建联想板包。保留已知可用的原厂启动链，暂不变更 Android 分区布局。

## 1. 复用范围与证据

| 来源 | 可以借鉴 | 尚不能证明 |
|---|---|---|
| [小米平板 6 Windows 项目][woa] | [Kona 公共平台][kona]、固件模块加载顺序、ACPI、Windows 驱动调试经验 | 联想可用小米镜像、启动指令或分区脚本 |
| [TB371FC 裸机探针][probe] | 原厂 ABL 执行 ARM64 程序并画出全屏棋盘格，能继承已有帧缓冲 | 完整 U-Boot、UEFI 或 Windows 已在目标 ZUI 上启动 |
| [联想派生 DSC][lds]、[显示驱动][lgop] | 虽保留 `j716fPkg` 目录名，实际有 TB371FC 的 SMBIOS、显示参数和 GOP 检查 | 整份内存表适用。其[表头][lmap]仍提及 TB-J716F 和实验地址 |
| [UniXNU 记录][unixnu] | 作者报告另一台 TB371FC 可启动 iPadOS，能使用触控、GPU 和存储 | 固件可直接用于 Windows。[作者说明](https://github.com/xiuyityer/UniXNU-tb371fc/blob/main/docs/BUILDING.md)还列出重建所需的私有输入 |

下图标出建议的验证顺序。ABL 是 Android 启动加载器，BootShim 将固件搬到计划地址，SEC 负责早期初始化，DXE 加载固件驱动。Windows 取得控制权后需要自己的存储与外设驱动。

```text
原厂 XBL / ABL
    └─ Android 镜像头 + 本机 DTB / DTBO
        └─ BootShim → SEC → DXE
                            ├─ GOP 图形输出、按键、日志、重启
                            ├─ UFS Block I/O → 只读枚举磁盘
                            └─ ACPI 表 → Windows Boot Manager → ARM64 WinPE
```

## 2. 建议修改清单

路径相对 [Mu-Silicium 主仓][mu]。建议板包名为 `Platforms/Lenovo/tb371fcPkg/`。使用 `tb371fc` 作工程名。[本机 Android](adb-2026-12-18.md) 报告 `ro.product.board=spinel`，[Bootloader 实测](fastboot-2026-12-18.md)返回 `product=spinel`。

阅读清单时，DSC 定义平台配置和组件，FDF 决定固件镜像实际包含的模块，INF 描述单个模块。DTB 是编译后的设备树，DTBO 是设备树覆盖层。Windows 还要从 ACPI 表获取设备与资源信息。

| 顺序 | 文件或组件 | 改动和验证标准 |
|---|---|---|
| 1 | [DeviceBuild.py][dev]、[pipa.dsc][dsc]、[pipa.fdf][fdf]、pipa.dec | 建独立板包标识、GUID、构建路径、平台名、库绑定和 SMBIOS 信息，调整 Lenovo 与 Silicium-ACPI 搜索路径。保留 AARCH64、SOC_TYPE=2 和 [KonaPkg][kona] 的八核、GIC、计时器基础配置。DSC、FDF 都要引用联想 ACPI 包 |
| 2 | [Resources/Configs/pipa.toml][toml]、Resources/DTBs、[build_uefi.py][build] | 新增本机配置和 DTB。核对 boot/recovery 镜像格式、页大小、基址和偏移。补足打包参数传递，生成后反向拆包对照，见第 3 节 |
| 3 | [BootShim.S][shim]、[ModuleEntryPoint.S][entry]、[Sec.c][sec] | 保留入口 x0，检查固件搬移和栈，验证 FDT 与 initrd 生命周期。将联想检查隔离为板级逻辑，避免无条件修改其他平台 |
| 4 | [MemoryMapLib.c][map]、[ConfigurationMapLib.c][cfg] | 重新划定 FD、DXE 堆、栈、CPU 向量、保留内存与 MMIO。核对 SMEM、UFS、USB、充电和电源策略，不能把静态设备树空值当成真实 RAM |
| 5 | DSC 的帧缓冲参数、[SimpleFb.c][fb] | 首版沿用 ABL 已点亮的屏幕，保持 USE_CUSTOM_DISPLAY_DRIVER=0。确认图形输出协议 GOP 的像素格式、四角、行长和字色均正确 |
| 6 | [APRIORI.inc][ap]、[DXE.inc][dx]、[RAW.inc][raw]、Binaries | 逐项核对高通二进制模块与协议依赖。首版排除小米面板、充电和电池参数，先验证内存、控制台、重启，再验证 UFS 和 USB |
| 7 | [Silicium-ACPI][acpi] 下的 Platforms/Lenovo/tb371fc、[AcpiTableUpdate.c][update] | 制作本机 DSDT 与 AcpiTables.inf。保留 Kona 基础表，核对固件运行时更新、Windows 硬件 ID、UFS0、PEP0、SCM0、USB、SMMU 和中断。外设按本板数据逐个加入 |

在 [DeviceBuild.py][dev] 中核对 `PackagesSupported`、`Scopes`、`PackagesPath`、`PRODUCT_NAME` 与 `ACTIVE_PLATFORM`。尤其要检查 DSC 和 FDF 两处的 `AcpiTables.inf`，防止构建联想镜像时仍然打包小米 DSDT。

下面是拟议的上游工程布局。此仓库只保存调研文档，尚未创建这些源码目录。

```text
Mu-Silicium/
├── Platforms/
│   ├── Xiaomi/pipaPkg/                  原样保留以供对照
│   └── Lenovo/tb371fcPkg/
│       ├── DeviceBuild.py
│       ├── tb371fc.dec
│       ├── tb371fc.dsc
│       ├── tb371fc.fdf
│       ├── Include/                     APRIORI.inc、DXE.inc、RAW.inc
│       └── Library/                     MemoryMapLib、ConfigurationMapLib
├── Resources/
│   ├── Configs/tb371fc.toml
│   └── DTBs/tb371fc.dtb
├── Binaries/tb371fc/                    依实际模块来源建立
└── Silicium-ACPI/Platforms/Lenovo/tb371fc/
    ├── AcpiTables.inf
    └── DSDT.aml                         保留可维护的 ASL 源文件
```

## 3. 引导与内存交接

### 3.1 联想 ABL 和镜像封装

[小米构建说明][pbuild]使用临时启动。[TB371FC 实机记录][probe]称其原厂 ABL 不支持主机发起的 `fastboot boot`。作者的 recovery v2 裸机程序能画棋盘格，但早期 U-Boot 候选曾在可观测初始化前失败。不能把后续加载器带的 fastboot 等同于原厂支持。目标机的 ZUI 16.0.474 尚未单独验证这个能力。

已拆解[同版本线刷包](zui-16.0.474.md#打包参数)。boot 和 recovery 都使用 v2 头、4096 字节页、未压缩的 ARM64 内核、gzip ramdisk 和独立 DTB 段。recovery 还内嵌 4299963 字节的 DTBO。[Fastboot 容量实测](fastboot-2026-12-18.md#2-容量交叉检查)确认 boot 为 96 MiB、recovery 为 100 MiB，A/B 同名分区等大。以[联想 recovery 打包脚本][rpack]与裸机绘图记录为参照，先离线验证封装。B 槽没有启动成功标记，不能预设为试刷入口。

直接改 TOML 仍有两处容易遗漏的问题。

- [Mu 打包封装][build]固定使用 Resources/ramdisk，参数映射未转发 pagesize 和 recovery_dtbo，且用 `if value` 判断，数值 0 会丢失。若配置明确要求 0，应与“未设置”区分。底层 [mkbootimg.py][mk] 默认页大小为 2048，v2 还会检查独立 DTB 非空。即便把配置文件改成 4096，也必须验证最终文件头。
- [小米配置][toml]为 v1、gzip 后追加 DTB。[UniXNU V135 脚本][v135]也有 v1、2048 字节页的封装，但使用自己的 BootShim 和空 ramdisk。它和联想 recovery v2 的独立 DTB、原 recovery DTBO 不能混用。

[小米 DTS][pdts]的 board-id 为 0x34。[联想原厂主 DTS 样本][stock]为 0，msm-id 为 0x164 / 0x20001，[原厂 overlay][overlay]为 0x0B。[实机启动属性](data/adb-2026-12-18/boot-properties.txt)确认本次选中[包内 DTB 0 和 DTBO 2](zui-16.0.474.md#确认匹配的主树和覆盖层)。离线分析按此组合进行，首次重封装仍保留原始完整 DTB 段和 DTBO 表。ABL 对 RAM、initrd 等字段的运行时修改尚待核对。Windows 仍需 ACPI。

**离线检查方法**　将同一原厂镜像拆包、按解析出的参数封装后再拆包。逐字段比对头部、各段偏移、有效长度和 DTB/DTBO 内容，单独核对 AVB 描述及分区容量。记录差异原因，不能只凭打包程序正常退出判断原厂能引导。

### 3.2 BootShim 与 SEC 之间

[BootShim][shim] 按地址递增方向搬移固件镜像（FD），每轮 16 字节，共复制 `FD_SIZE` 字节。核对源地址、目标地址、长度及对齐，避免覆盖未读源数据、运行时设备树（FDT）、初始内存盘或启动日志。前一阶段已经覆盖的内容，进入 C 代码后无法修复。

[上游入口汇编][entry]会复用 x0 并清栈，[SecEntry][sec]没有接收 FDT 的参数。如果要使用 ABL 传入的设备树，需要在入口寄存器首次被改写前保存 x0，将指针传给板级校验逻辑，并在 HobConstructor 和内存分配之前保留有效区间。参考 [EarlyHandoff 的校验顺序][handoff]，避免继承其旧机 RAM 边界和 XNU 专属窗口。

| 项目 | 公开样本与[本包 XBL](zui-16.0.474.md#内存和配置) | 移植判断 |
|---|---|---|
| 固件 FD | 小米为 0x9FC00000 + 3 MiB。[联想派生表][lmap]把这片标作 FD Reserved，另选 0xCE000000 + 7 MiB。[V135][v135]同基址却用 32 MiB | 暂不指定本机 FD 加载地址。核对实机 RAM 后，BootShim、FDF、TOML、映射表、打包脚本和实际 FD 长度必须一致 |
| DXE 堆 | [小米内存表][map]和联想 XBL 都是 `[0x98900000, 0x9BC00000)`，51 MiB。联想另列 `[0x9BC00000, 0x9C000000)` 作 Sched Heap | 两段相邻，没有重叠。单独标记这 4 MiB，核对启动阶段的实际占用。联想派生表中 `0xC0000000` 起的 224 MiB 是实验配置 |
| PIL 与 CDSP | 两机 PIL 保留区都始于 `0x86200000`，小米表长度为 `0x0C500000`，联想 XBL 为 `0x05D00000`。本包 DTB 0 另在 `0x8BF00000` 起保留 70 MiB CDSP 安全堆 | 不能把 XBL 表中未列出的后续空间视为空闲 RAM。比对运行时设备树和固件内存图 |
| XBL 日志 | [联想 DTS][reserv]为 0x80880000 + 0x14000，小米相同起点命名为 GPU PRR | 派生表写的是 0x80884000 + 0x10000，起点晚 16 KiB。先保留完整样本范围，待实机核对 |
| 栈和向量 | 小米与联想派生表都将栈放在 `0x9FF90000`，大小 `0x40000`。派生表另将 CPU 向量放在 `0x9FF8C000` | 连同页表、日志、Info Blk 一起核对，避免清栈覆盖入口数据 |
| 其他保留区 | [主树][reserv]列出 HYP、AOP、SMEM、TZ、PIL 等。静态 /memory/reg 全零。[实机 35 个保留节点](data/adb-2026-12-18/reserved-memory.csv)名称与 DTB 0 相符，属性值不可读 | 结合运行时 FDT 与高通 RAM 分区协议，逐项对比保留范围、属性和最终 EFI 内存图 |

### 3.3 继承屏幕显示

[裸机绘图][probe]、[Linux DTS][linux]和[联想 GOP][lgop]给出相符的显示参数。[本机 SurfaceFlinger](adb-2026-12-18.md#显示和输入) 报告帧缓冲坐标空间 2944 × 1840，旋转 270°。建议首版使用下列参数，ABL 交接时仍需确认地址、行跨度和像素格式。

| 字段 | 小米平板 6 | TB371FC |
|---|---:|---:|
| PcdFrameBufferWidth × Height | 1800 × 2880 | 2944 × 1840 |
| PcdFrameBufferColorDepth | 32 | 32 |
| FrameBufferBase | 0x9C000000 | 0x9C000000 |
| 每行字节数 | 7200 | 11776 |
| GOP 像素格式 | BGRX32 | BGRX32 |

根据[小米 DSC][dsc]与[联想 DSC][lds]，下列参数可作为新板包的初始配置，分两段放入 DSC 对应章节。`SOC_TYPE` 和 `USE_CUSTOM_DISPLAY_DRIVER` 与 pipa 保持一致。

```ini
[Defines]
  SOC_TYPE = 2
  USE_CUSTOM_DISPLAY_DRIVER = 0

[PcdsFixedAtBuild]
  gSiliciumPkgTokenSpaceGuid.PcdFrameBufferWidth|2944
  gSiliciumPkgTokenSpaceGuid.PcdFrameBufferHeight|1840
  gSiliciumPkgTokenSpaceGuid.PcdFrameBufferColorDepth|32
```

[SimpleFbDxe][fb] 将 `PixelsPerScanLine` 设为像素宽度，32 位时采用 `PixelBlueGreenRedReserved8BitPerColor`。先确认实际行长等于 `2944 × 4` 字节。如果固件有额外行填充，需同时修正行跨度、帧缓冲大小与绘图寻址。

可绘制的一帧为 21,667,840 字节。[原厂内存描述][splash]的 splash 占 35 MiB，后接 1 MiB 动态刷新率数据，另有嵌套的显示转储区。合并保留范围为 `[0x9C000000, 0x9E400000)`，共 36 MiB。只向单帧范围写图案。初期不重新初始化双 DSI、面板供电和背光。

## 4. 固件模块和依赖顺序

小米 [0001 补丁][ramfix]将 RamManagerDxe 提前到 SmemDxe 之后，同时改动 QTEE、TZApps 与 CPU Vectors。上游 FDF 已包含该驱动，重点是调度时机。需记录 [RAM 分区协议][ramlib]何时出现、动态内存范围、ShmBridge/TzDxe 执行前剩余内存。小米的保留地址不得随补丁整段照搬。

静态统计 pipa 的 APRIORI 与 DXE 清单，合计引用 51 个去重的 Binaries/pipa INF 路径，包含条件项。核查的 [Device-Binaries][bin] 目录树未发现 tb371fc 或 spinel。按文件 GUID 在本包 XBL 中找到了[全部 51 项](data/zui-16.0.474/pipa-dxe.csv)，PE32 摘要均与小米不同。`UFSDxe` 的 DEPEX 和三个 USB 模块的预排方式存在差异，详见[依赖和调度顺序](zui-16.0.474.md#51-个-efi-模块)。优先核对联想模块的接口、配置、预排顺序和板级依赖。

[RAW.inc][raw] 在显示条件块外仍打包 QcomChargerCfg、SecParti、uefipil 和小米电池资料。仅关闭自定义显示不能去掉这些配置。[联想 UniXNU DXE 清单][ldxe]包含 DarwinBoot 和内嵌盘路径，不能用来证明 Windows 所需的真实 UFS Block I/O 已经可用。

### 模块核对清单

| 顺序 | 核对对象 | 可观察的结果 |
|---|---|---|
| 1 | EnvDxe、SmemDxe、RamManagerDxe | 能定位 RAM 分区协议，保留区没有进入可分配内存 |
| 2 | ChipInfo、PlatformInfo、ClockDxe、PMIC、SCM、ShmBridge 和 TzDxe | 对应协议可定位，日志越过时钟、电源和共享内存初始化 |
| 3 | SimpleFbDxe、按键、重启与 UEFI 菜单 | 屏幕能显示阶段标记，能从菜单退出或重启 |
| 4 | UFSDxe、磁盘与分区驱动、FAT | 记录真实 UFS 的设备路径、逻辑块大小、容量和分区表，区别于内嵌 RAM 盘 |
| 5 | USB 设备和主机驱动、Type-C 供电 | 记录设备枚举和键鼠输入结果，分开测试主机模式与设备模式 |

如果只有屏幕显示但没有 RAM 协议、真实 UFS 或重启能力，先补齐缺失的固件依赖。通过后进入 [Windows 存储接管和外设验证](windows-bringup.md)。

[mu]: https://github.com/Project-Silicium/Mu-Silicium
[woa]: https://github.com/nishant713/woa-pipa-v2
[probe]: https://github.com/oproskyrin/TB371FC-6.12/blob/main/docs/U_BOOT_PORT.md
[rpack]: https://github.com/oproskyrin/TB371FC-6.12/blob/main/scripts/package-u-boot-stage0-recovery.sh
[linux]: https://github.com/oproskyrin/TB371FC-6.12/blob/main/mainline-port/arch/arm64/boot/dts/qcom/sm8250-lenovo-tb371fc.dts#L17-L61
[unixnu]: https://github.com/xiuyityer/UniXNU-tb371fc
[v135]: https://github.com/xiuyityer/UniXNU-tb371fc/blob/main/scripts/build_v135.py#L81-L105
[lds]: https://github.com/moluanshanhe/uefi-tb371fc-/blob/main/Platforms/Lenovo/j716fPkg/j716f.dsc#L47-L78
[lgop]: https://github.com/moluanshanhe/uefi-tb371fc-/blob/main/Platforms/Lenovo/j716fPkg/Drivers/J716fInheritedFbDxe/J716fInheritedFb.c#L87-L117
[lmap]: https://github.com/moluanshanhe/uefi-tb371fc-/blob/main/Platforms/Lenovo/j716fPkg/Library/MemoryMapLib/MemoryMapLib.c#L1-L56
[handoff]: https://github.com/moluanshanhe/uefi-tb371fc-/blob/main/Platforms/Lenovo/j716fPkg/Library/J716fEarlyHandoffLib/README.md
[ldxe]: https://github.com/moluanshanhe/uefi-tb371fc-/blob/main/Platforms/Lenovo/j716fPkg/Include/ENTRY_V15_DXE.inc
[dev]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Platforms/Xiaomi/pipaPkg/DeviceBuild.py
[dsc]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Platforms/Xiaomi/pipaPkg/pipa.dsc
[fdf]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Platforms/Xiaomi/pipaPkg/pipa.fdf
[kona]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Silicon/Qualcomm/KonaPkg/KonaPkg.dsc.inc
[toml]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Resources/Configs/pipa.toml
[pdts]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Resources/DTBs/pipa.dts#L1-L17
[build]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/build_uefi.py#L240-L360
[mk]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Resources/Scripts/mkbootimg.py#L249-L263
[shim]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/BootShim/BootShim.S
[entry]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Silicon/Silicium/SiliciumPkg/Sec/AArch64/ModuleEntryPoint.S
[sec]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Silicon/Silicium/SiliciumPkg/Sec/Sec.c#L54-L88
[map]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Platforms/Xiaomi/pipaPkg/Library/MemoryMapLib/MemoryMapLib.c
[cfg]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Platforms/Xiaomi/pipaPkg/Library/ConfigurationMapLib/ConfigurationMapLib.c
[fb]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Silicon/Silicium/SiliciumPkg/Drivers/SimpleFbDxe/SimpleFb.c#L88-L185
[ap]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Platforms/Xiaomi/pipaPkg/Include/APRIORI.inc
[dx]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Platforms/Xiaomi/pipaPkg/Include/DXE.inc
[raw]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Platforms/Xiaomi/pipaPkg/Include/RAW.inc#L185-L231
[acpi]: https://github.com/Project-Silicium/Silicium-ACPI/blob/main/Platforms/Xiaomi/pipa/AcpiTables.inf
[update]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Silicon/Qualcomm/KonaPkg/Library/AcpiTableUpdateLib/AcpiTableUpdate.c
[ramlib]: https://github.com/Project-Silicium/Mu-Silicium/blob/main/Silicon/Qualcomm/QcomPkg/Library/RamManagerLib/RamManager.c
[pbuild]: https://github.com/nishant713/woa-pipa-v2/blob/main/uefi/BUILD.md
[ramfix]: https://github.com/nishant713/woa-pipa-v2/blob/main/uefi/patches/0001-pipa-fix-boot-ram-manager.patch
[stock]: https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc.dts#L1-L16
[overlay]: https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc-overlay.dts#L1-L7
[reserv]: https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc.dts#L24148-L24296
[splash]: https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc.dts#L24310-L24326
[bin]: https://github.com/Project-Silicium/Device-Binaries
