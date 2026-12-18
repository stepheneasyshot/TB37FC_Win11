# TB371FC · ZUI 16.0.474 固件核查与移植输入

[项目首页](../README.md) · [只读采集](device-baseline.md#3-可重复的只读采集) · [UEFI 移植设计](uefi-port.md) · [Windows 验收](windows-bringup.md)

**2026-12-18　可以开始离线适配，暂不写入设备。** 本地 `TB371_ZUI_16.0.474_Tool` 是一套含高通 9008 刷写材料的 TB371FC 线刷包。[实机 ADB 核查](adb-2026-12-18.md)已确认完整构建号、VBMeta 摘要、设备树索引和分区映射。尚缺独立的联想来源校验、运行时内存区间、实机主备 GPT 和可验证的恢复路径。

> **不要运行随包的 `运行我，刷机.bat`。** 它引用了本目录缺失的 `FHLoaderErase.xml`，未在两次调用之间检查返回值，后续配置涉及六个逻辑单元的主备 GPT、`metadata` 和 `userdata`。即使只想验证 9008 连接，也不能用这个脚本测试。

## 1. 接下来要收集什么

| 阶段 | 仍缺的证据 | 影响的决定 |
|---|---|---|
| Android 正常运行时 | 运行时树的 `model` 和 `board-id` 属性值、Wi-Fi 端点硬件 ID | 已确认 DT 索引、SoC 修订号、QRD 板型、内存与 UFS 档位、[天马面板与触控版本](adb-2026-12-18.md#面板供应商和触控版本) |
| 确定 BootShim 地址前 | 运行时 `/memory/reg`、`reserved-memory/*/reg`、实际传入的 FDT 和 initrd 区间、固件 RAM 分区信息 | 排除日志、显示、调度堆、固件保留区和搬移源区的冲突。普通 ADB 未必能读全 |
| 任何设备写入前 | 各 UFS LUN 容量与逻辑块大小、真实主备 GPT、同机启动链和校准分区备份、可用的退出与恢复入口 | [Bootloader 实测](fastboot-2026-12-18.md)确认 A 槽有成功标记，B 槽未标成功且重试计数为 0。保留当前启动路径 |
| 确认恢复工具时 | 原始下载出处和厂商散列或可信副本、工具版本与签名、缺失 XML 的用途、设备与 programmer 的适配或授权要求 | 确认恢复流程可用，避免用当前脚本做破坏性试验 |
| UEFI 菜单稳定后 | UEFI 和 ARM64 WinPE 分别只读枚举同一块盘，核对 ACPI、存储驱动、供电、输入和重启 | 两个阶段都通过后再规划 Windows 部署。保留 Android 恢复入口直至[单系统验收](windows-bringup.md#单系统验收条件) |

本轮已按[设备基线](device-baseline.md#固件内存磁盘与总线)采集。权限受限项见[剩余前置条件](adb-2026-12-18.md#5-剩余前置条件)。无需为本轮调查解锁第二次、Root、切槽或进入 9008。

## 2. 包的身份和校验边界

| 读取位置 | 结果 |
|---|---|
| `super_4.img` 内 `/system/build.prop` | `ro.build.display.id=TB371FC_CN_OPEN_USER_Q00028.1_U_ZUI_16.0.474_ST_241129`，Android 14，安全补丁 2024-11-05 |
| `super_6.img` 内 `/build.prop` | `ro.product.board=spinel`，`ro.product.vendor.device=TB371FC`，指纹含 `UKQ1.231222.001/ZUI_16.0.474_241129_PRC:user/release-keys`。本机 Fastboot 确认 `product=spinel` |
| `image/MD5_DATA.xml` | 137 项的字节数和 MD5 全部匹配。加上清单自身，`image/` 下共 138 个文件 |
| `vbmeta.img`、`vbmeta_system.img` | 用各自内嵌公钥验证 SHA-256/RSA 签名通过，分别为 4096 位与 2048 位。子公钥与父级链式描述符一致 |
| AVB 哈希描述符 | `boot`、`dtbo`、`recovery` 的有效内容与描述符相符 |
| AVB 哈希树描述符 | 逐个重建 `odm`、`product`、`system`、`system_ext`、`vendor` 的 SHA-256 哈希树，树内容和根摘要均相符 |

以上签名使用包内密钥。未取得独立可信的联想公钥或官方整包哈希，不能由此断定发布渠道、随包工具或本机已安装内容可信。AVB 核查范围仅限表中对象，未验证 XBL、ABL、Firehose 的厂商证书链。参见 [AOSP AVB 设计与验证链](https://android.googlesource.com/platform/external/avb/+/master/README.md)。

[完整 SHA-256 清单](data/zui-16.0.474/image.sha256)以 `image/` 为相对目录，可在 macOS 上复核。同一清单只用于确认文件内容与本次样本一致。进入仓库根目录后执行以下只读检查。

```sh
manifest="$PWD/docs/data/zui-16.0.474/image.sha256"
(cd "$HOME/Desktop/LenovoXiaoxinPAD127/TB371_ZUI_16.0.474_Tool/image" && shasum -a 256 -c "$manifest")
```

### 恢复脚本审查

- 批处理调用 `tool/QSaharaServer.exe` 和 `tool/fh_loader.exe`。两者与 `image/` 中的同名文件 SHA-256 均不同。`MD5_DATA.xml` 只覆盖 `image/` 下的副本。差异本身无法判定工具是否有问题。
- 批处理指定 `prog_firehose_ddr.elf`，再请求 `FHLoaderErase.xml`。在所给目录内未找到该 XML，不能确定执行时由何处提供、是否会成功或实际擦除范围。
- 后续指定 `rawprogram0_save_persist1.xml`、`rawprogram1.xml` 至 `rawprogram5.xml` 和 `patch0.xml` 至 `patch5.xml`。共 55 条非空文件写入项，引用 53 个不同文件，均在目录内。`persist` 的文件名留空，不能据此承诺保留数据。`WIPE_PARTITIONS`、`BLANK_GPT`、`rawprogram4_enable_efuse.xml` 不在这组清单内，不能拿来替代缺失文件。
- 附带的 `port_trace.txt` 同时出现成功结束提示和重复的缓冲区错误。它不能证明当前设备、这套文件和完整恢复步骤已经联调成功。日志及原始设备数据应留在本地。

## 3. 分区和动态分区

[GPT 模板与实际选用的 XML 对照](data/zui-16.0.474/gpt-template.csv)按每个 LUN 独立编号。模板每块 4096 字节，末 LBA 含在区间内。六套主备 GPT 的头和条目数组 CRC32 均通过，同一 LUN 的主备条目数组相同。CSV 中 96 个有名条目包含 91 个非零类型项和 5 个 `last_parti` 占位项。后者类型 GUID 全零，按 [UEFI 的 GPT 定义](https://uefi.org/sites/default/files/resources/UEFI_Spec_2_8_C_Jan_2021.pdf#page=198)不计入在用分区。

| LUN | 关键条目与模板大小 | 对移植的意义 |
|---|---|---|
| 0 | `super` 12 GiB，`recovery_a/b` 各 100 MiB，`vbmeta_system_a/b` 各 64 KiB，另有 `persist`、`metadata`、`userdata` | `userdata` 从 LBA 3308072 开始，模板长度为零。`patch0.xml` 将末 LBA 改为 `NUM_DISK_SECTORS-6.`，容量取决于实际设备 |
| 1、2 | 分别包含 `xbl_a/xbl_config_a` 和 `xbl_b/xbl_config_b` | 保留原厂引导链。不要将自定义 UEFI 写到 XBL |
| 3 | `cdt`、`ddr`、`mdmddr` 等 | 需保留本机配置 |
| 4 | `abl`、`boot`、`dtbo`、`vbmeta` 及多种固件。`boot_a/b` 各 96 MiB，`dtbo_a/b` 各 24 MiB | `dtbo.img` 文件只有 8 MiB。区分镜像有效长度、文件长度和分区容量 |
| 5 | `modemst1/2`、`fsg`、`fsc` 等 | 单独备份本机数据，禁止跨设备套用 |

`super_1.img` 包含逻辑分区元数据。两份 geometry 和三个元数据槽的主备校验通过，六份元数据内容一致。元数据槽数与可启动的系统槽数是不同概念。按元数据定位的物理范围与 XML 中的分片起点及大小相符。各分片间存在间隙，不能直接拼接。

| 文件 | 模板内逻辑分区 | LUN 0 起始 LBA（4096 字节） |
|---|---|---:|
| `super_2.img` | `odm_a` | 8968 |
| `super_3.img` | `product_a` | 9480 |
| `super_4.img` | `system_a` | 158216 |
| `super_5.img` | `system_ext_a` | 1662472 |
| `super_6.img` | `vendor_a` | 1788680 |

模板里这五个对应的 `_b` 逻辑分区都没有分配数据范围。物理分区的写入规则另算。XML 中 `boot_b`、`recovery_b`、`dtbo_b`、`vbmeta_b`、`xbl_b` 和 `abl_b` 的文件名为空，`uefisecapp_b`、`imagefv_b` 却有写入文件。[实机 91 项容量核对](fastboot-2026-12-18.md#2-容量交叉检查)确认 90 个固定长度分区与模板一致，`userdata` 实测为 112,170,184,704 字节。物理 B 槽的分区内容和实际可启动性仍未知。

## 4. 启动镜像与设备树

### 打包参数

下表偏移从各镜像的文件头开始，单位为字节。按 [Android boot header v2](https://source.android.com/docs/core/architecture/bootloader/boot-image-header) 解析，并与 AVB 页脚交叉检查。

| 字段 | `boot.img` | `recovery.img` |
|---|---:|---:|
| 文件长度 | 100663296 | 104857600 |
| 头版本 / 头长度 / 页大小 | 2 / 1660 / 4096 | 2 / 1660 / 4096 |
| 内核偏移 / 长度 | 4096 / 37445648 | 4096 / 37445648 |
| gzip ramdisk 偏移 / 长度 | 37453824 / 1149483 | 37453824 / 8576757 |
| recovery DTBO 偏移 / 长度 | 无 | 46030848 / 4299963 |
| DTB 偏移 / 长度 | 38604800 / 1609107 | 50331648 / 1609107 |
| AVB 原始有效长度 | 40214528 | 51941376 |

- 两份内核相同，可见 ARM64 Image 魔数与 Linux 4.19.157 版本字符串，内核外层没有 gzip 封装。两份 DTB 段也逐字节一致。recovery 内嵌 DTBO 与 `dtbo.img` 开头的 4299963 字节相同。
- 两个头的 `kernel_addr=0x8000`、`ramdisk_addr=0x1000000`、`tags_addr=0x100`、`dtb_addr=0x1F00000`。这些是原文件字段，不能据此决定 BootShim 的物理搬移地址。
- 头中 OS 为 11.0.0，补丁月份为 2024-02。AVB 中 boot 和 vendor 的属性也指向 11 与 2024-02-05。系统分区报告 Android 14 与 2024-11-05。重封装验收时分别比对这些字段，避免用系统版本统一覆盖。
- `abl.elf` 的 `LinuxLoader` 中有 `androidboot.dtb_idx=` 与 `androidboot.dtbo_idx=` 字符串。静态扫描未确认独立的 fastboot 临时启动命令。[同型机实测](https://github.com/oproskyrin/TB371FC-6.12/blob/main/docs/U_BOOT_PORT.md)报告原厂 ABL 不支持 `fastboot boot`，本机测试入口仍未确定。

### 确认匹配的主树和覆盖层

[设备树索引及 SHA-256](data/zui-16.0.474/device-trees.csv)按零起始序号记录。主树偏移相对 DTB 段，覆盖层偏移相对 `dtbo.img`。`boot` 与 `recovery` 都有三份 Kona 主树和一份仅 173 字节、含 `qcom,rtic-id` 的附加 FDT。`dtbo.img` 共 14 项，表项的 id 和 rev 均为零，匹配还需读树内属性。参见 [Android DTBO 表格式](https://source.android.com/docs/core/architecture/dto/partitions)与[启动时索引的含义](https://source.android.com/docs/core/architecture/dto/compile)。

| 对象 | 本包事实 | 判断 |
|---|---|---|
| DTB 0 / 1 / 2 | `msm-id` 分别为 `0x164 0x20001`、`0x164 0x20000`、`0x164 0x10000`。三者 `board-id` 均为 `0 0` | [公开主树](https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc.dts#L1-L16)与 0 号标识相符 |
| DTBO 2 | QRD，`board-id=0x0B 0` | 与[公开覆盖层](https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/original/lenovo-tb371fc-overlay.dts#L1-L7)相符 |
| DTBO 7 | HDK，`board-id=0x1001F 1` | 也有 spinel 面板、Novatek 和 KTZ8866，不能只按外设名称选树 |

**实机启动属性已确认 DTB 0 + DTBO 2。** 下表由该组合的 `__symbols__` 与 `__fixups__` 还原，实机驱动绑定见[外设记录](adb-2026-12-18.md#4-显示触控和其他板级资源)。

| 功能 | 资源及约束 |
|---|---|
| UFS | 主树 `ufshc@1d84000` 为 disabled，覆盖层 fragment 71/72 启用 PHY 和控制器。ICE 为 `0x1D90000`，GIC SPI 为 `0x109`。VCC、VCCQ、VCCQ2 对应 PM8150 的 L17、L6、S4，PHY 使用 L5 和 L9 |
| 显示 | fragment 39/40 分别有 BOE、天马面板节点，各自时序宽高为 1472 × 1840。XBL 的两份 spinel 面板 XML 均给出完整 2944 × 1840。首版沿用已有帧缓冲，不按单路宽度设置 GOP |
| 触控 | fragment 70 指向 QUP SE14 SPI，基址 `0x880000`，Novatek 复位 GPIO56、中断 GPIO68 |
| 背光 | fragment 86/87 指向 SE5 I²C 和 SE11 I²C，基址 `0x994000` 和 `0xA8C000`，两颗 KTZ8866 地址均为 `0x11` |
| 无线 | 主树 QCA6390 节点的 `qcom,wlan-rc-num=0`。实机 `wlan0` 路径已确认 RC0，仍需端点 ID 与板级固件匹配信息 |

## 5. XBL 和小米板包的关键差异

### 内存和配置

在 `xbl.elf` 内找到 `BOOT.XF.3.2-00373-SM8250-2` 版本字符串和 `uefiplat.cfg`。以下是原厂阶段的静态配置，另有 `PlatConfigFileName=uefiplatLA.cfg` 引用，尚未证实所有启动时覆盖项。自定义 UEFI 经 ABL 进入时必须重新确认占用关系。

| 区间或字段 | 样本值 | 移植注意项 |
|---|---|---|
| DXE Heap / Sched Heap | `0x98900000 + 0x03300000` 和 `0x9BC00000 + 0x00400000` | 两段首尾相接，分别为 51 MiB 和 4 MiB。[小米 DXE 堆](https://github.com/Project-Silicium/Mu-Silicium/blob/main/Platforms/Xiaomi/pipaPkg/Library/MemoryMapLib/MemoryMapLib.c#L14-L18)同样止于 `0x9BC00000`（不含），小米表未单列这 4 MiB |
| PIL / CDSP | XBL 的 PIL 为 `0x86200000 + 0x05D00000`。DTB 0 在其后另有 `cdsp_secure_heap@8bf00000`，长 `0x04600000` | 小米 PIL 长 `0x0C500000`，另列 ADSP RPC。不能只按联想 XBL 缩小保留范围，须合并核对本机运行时树 |
| 显示 | `0x9C000000 + 0x02400000` | 与主树 35 MiB splash 和 1 MiB 刷新数据合计一致。8 MiB 显示转储区嵌套其中 |
| 原厂 UEFI FD | `0x9FC00000 + 0x00300000` | 与小米 FD 起点、大小相同。不能证明后继 UEFI 可覆写此区 |
| CPU 向量、页表、栈 | `0x9FF8C000 + 0x1000`、`0x9FF8D000 + 0x3000`、`0x9FF90000 + 0x40000` | 核对 SEC 清栈与入口寄存器保存时机 |
| XBL 日志 | 配置为 `0x80884000 + 0x10000`，主树为 `0x80880000 + 0x14000` | 保守保留主树的较大区间 |
| RAM | DTB 0 中 `/memory/reg` 全零。XBL 的 Kernel 条目为 `0xA0000000 + 0x10000000` | 仍缺实际 RAM 分段、FDT、initrd 和搬移源的范围 |

与 [pipa ConfigurationMapLib](https://github.com/Project-Silicium/Mu-Silicium/blob/main/Platforms/Xiaomi/pipaPkg/Library/ConfigurationMapLib/ConfigurationMapLib.c) 对比，`SecPagePoolCount` 为 `0x680`（小米 `0x800`），`EnableUfsIOC` 为 0（小米 1），`EnableLogFsSyncInRetail` 为 0（小米 1），`EnableDisplayImageFv` 为 1（小米 0）。这些值用于复核模块依赖，不应整表移植。

### 51 个 EFI 模块

从 [APRIORI.inc](https://github.com/Project-Silicium/Mu-Silicium/blob/main/Platforms/Xiaomi/pipaPkg/Include/APRIORI.inc) 与 [DXE.inc](https://github.com/Project-Silicium/Mu-Silicium/blob/main/Platforms/Xiaomi/pipaPkg/Include/DXE.inc) 去重收集 `Binaries/pipa` 下的 51 个 INF，含条件项。读取 [Device-Binaries](https://github.com/Project-Silicium/Device-Binaries/tree/main/pipa) 的 INF，将 `FILE_GUID` 与 XBL 解压后的固件卷文件逐个匹配。按 Git blob ID 比对 PE32 与依赖表达式（DEPEX）段。对照树为 `32a983c6a4df6002597db7fe8cb1750e37081b49`，结果见 [EFI 模块对照表](data/zui-16.0.474/pipa-dxe.csv)。

- **51/51 个文件 GUID 匹配，51 个 PE32 段均与小米版本不同。** 可从本机型包定位所需模块。相同 GUID 不能证明版本、协议行为或板级初始化兼容。
- 43 项 DEPEX 相同，7 项双方均无独立 DEPEX，仅 `UFSDxe` 不同。联想为 [SMEM 协议](https://github.com/Project-Silicium/Mu-Silicium/blob/main/Silicon/Qualcomm/QcomPkg/Include/Protocol/EFISmem.h)，小米为 SMEM 与 `fa5f306b-f47d-4ac4-a47d-882f8204ec30` 同时满足。第二个 GUID 的协议名称未独立确认。
- 联想 XBL 的 APRIORI 共 83 项，按 1 起算，`SmemDxe` 在 10，`ClockDxe` 在 23，`SPMI` 在 24，`PmicDxe` 在 29，`UFSDxe` 在 35。两边都把 UFS 放入预排列表。[EDK II 调度器](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Core/Dxe/Dispatcher/Dispatcher.c#L1414-L1458)会将该列表中的驱动直接排入调度队列。移植时必须记录协议就绪和 UFS 的真实启动结果，不能只靠 DEPEX 预测执行时机。
- 51 项中，`UsbDeviceDxe`、`UsbInitDxe` 和 `UsbMsdDxe` 在联想固件卷存在，但不在其 APRIORI 列表中。首版先验证按键、重启和 UFS，将 USB 主机、设备模式分别调试。`RamManagerDxe` 由 [Mu 的 FDF](https://github.com/Project-Silicium/Mu-Silicium/blob/main/Platforms/Xiaomi/pipaPkg/pipa.fdf#L82-L88) 另行引入，不在 51 项统计中。

## 6. 单系统部署前要保留的固件线索

[外设固件索引](data/zui-16.0.474/firmware-index.csv)记录 73 项候选文件的路径、大小和 SHA-256。筛选范围如下，未包含设备私有数据或固件正文。索引中的文件在 Android 下有对应用途，Windows 驱动能否加载这些格式仍需逐项确认。

| 来源 | 找到的资料 | 仍需核对 |
|---|---|---|
| `super_6.img`，即 vendor | `/vendor/firmware/` 下有 BOE、天马的 8 份 Novatek 文件，Adreno 650 GMU、SQE、ZAP，以及 `tfa98xx_QS.cnt`、`tfa98xx_YC.cnt` | 实机触控版本与 `novatek_ts_tm_fw_6.bin` 相符，报告的功放配置为 `tfa98xx_QS.cnt`。仍需核对驱动要求 |
| `NON-HLOS.bin`，即 modem 镜像 | `/image/qca6390/` 下有 `amss20.bin`、`m3.bin`、`regdb.bin`、`bdwlan.elf` 及多份 `bdwlan.e*`。另有 ADSP、CDSP、SLPI、Venus 的 MDT 和分片 | 确认板号与驱动选取规则。保留完整镜像，单独的 MDT 文件不足以还原分片 |
| `BTFM.bin`，即 bluetooth 镜像 | `/image/` 下存在多组 TLV 和 NVM 文件 | 核对蓝牙芯片修订号、UART、复位与校准 |
| `xbl.elf` | 两份 spinel 面板 XML、充电、PIL、SecParti 和电池配置 | 保留联想配置及依赖关系，逐项排除小米专有参数 |

`/vendor/etc/fstab.qcom` 将 `modem` 和 `bluetooth` 分别挂载到 `/vendor/firmware_mnt` 与 `/vendor/bt_firmware`。这些资源分散在独立分区和动态分区中。回收 Android 空间前，必须先确认可恢复的原始副本、Windows 所需的文件和本机校准数据均已保留。
