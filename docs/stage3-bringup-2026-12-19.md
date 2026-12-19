# 阶段 3 实机首启调试与踩坑台账（2026-12-19）

本页沉淀 TB371FC 阶段 3（仅刷写 `recovery_a`）联调过程中已解决的问题、根因、修复改动、构建镜像台账与防复发门禁，避免同类问题在后续迭代或回归中再次出现。

> **安全边界：** 所有实机刷写仅针对 LUN 0 的 `recovery_a`（`start_sector=3154440`，`num_partition_sectors=25600`，`SECTOR_SIZE_IN_BYTES=4096`），严禁触碰 `xbl`、`abl`、`boot_a`、`dtbo_a`、`vbmeta`、`super`、`persist`、`metadata`、`userdata` 或任何 GPT。

## 一、已解决问题与根因台账

| # | 问题现象 | 阶段/镜像 | 根因 | 修复措施 | 实机验证 | 防复发措施 |
|---|---|---|---|---|---|---|
| 1 | EDK2 构建报 `KeyError: 'BASE_NAME'` | 阶段 2 首次构建 | PowerShell 5.1 写出的 9 个文件带 UTF-8 BOM（`\xef\xbb\xbf`） | 清除 `tb371fcPkg/` 及 `Silicium-ACPI/Platforms/Lenovo/tb371fc/AcpiTables.inf` 的 BOM | ✅ 已通过编译 | 生成/编辑 INF、DSC、FDF、INC、TOML 时统一使用无 BOM UTF-8 |
| 2 | 刷入后**卡厂商开机画面 2 分钟**，无任何日志 | `v1 RELEASE` (`tb371fc-uefi-recovery.img`) | `MemoryMapLib.c` 同时包含 `HYP`（`0x80000000+0x600000`）与 `IPC SHM`（`0x805D0000+0x20000`），`ValidateMemoryMap()` 检测到 `>=0x80000000` 区间重叠直接调用 `CpuDeadLoop()`；而 `RELEASE` 定义 `MDEPKG_NDEBUG` 且使用 Null 串口库，导致静默挂死 | 从 `MemoryMapLib.c` 移除 `IPC SHM`（保留 `HYP`），并补齐原厂 `uefiplatLA.cfg` 缺失的 `MCCC_MCCC_MSTR`（`0x090BA000+0x00006000`）；新增校验脚本 `D:\Dev\TB371FC_UEFI\scripts\check_memmap.py` | ✅ `v2 DEBUG` 越过内存校验并进入 DXE | 每次改动 `MemoryMapLib.c` 后必跑 `check_memmap.py`，确认 DDR 区间 0 重叠、0 未对齐、0 落入 69 MiB 空洞 |
| 3 | `ArmCpuDxe` 触发未定义异常：`ESR: EC 0x00 IL 0x1 ISS 0x00000000`，`ELR=0x9A536170`、`LR=0x9A5364A0` | `v2 DEBUG` / `diag` | `ArmMmuLib` 在线拆分覆盖 `ArmCpuDxe` 自身代码页的 2 MiB 块映射（`[0x9A400000, 0x9A600000)`）时：1）未在 `ReplaceTableEntry` 前将新页表刷出到 PoC；2）关 MMU 路径只做单页 `tlbi vaae1`/`vae2` 而未失效全部 TLB；3）重开 MMU 后未失效指令缓存 | 修改 `Mu_Basecore/UefiCpuPkg/Library/ArmMmuLib/AArch64/ArmMmuLibCore.c`（`TableIsLive && IsBlockEntry` 时执行 `WriteBackDataCacheRange(TranslationTable, EFI_PAGE_SIZE)`）与 `ArmMmuLibReplaceEntry.S`（改为 `tlbi vmalle1` / `tlbi alle2` 并在 `msr sctlr_elx` + `isb` 后增加 `ic iallu; dsb nsh; isb`） | ✅ **`debug-v3` 彻底越过 `ArmCpuDxe`**，一路跑通至 `UFSDxe` | 将上述补丁纳入仓库/补丁管理，升级 `Mu_Basecore` 时必须复核 |
| 4 | `debug-v3` 在 `UFSDxe` 枚举后循环重启；`rel-v3` 同样无输出循环重启 | `debug-v3` / `rel-v3` | 1）`rel-v3`（零 framebuffer 日志开销）也重启，排除 `FrameBufferSerialPortLib` 慢速刷屏触发看门狗；2）交叉扫描 51 个本机原厂 DXE 发现：**`TzDxeLA.efi`（`UFSDxe` → `Fat` 之后）硬编码查找 `"TZApps Reserved"`**（反汇编 `0x3030..0x305c`，找不到即触发 `QseeComDxe.c:131` `ASSERT` 死循环 `b 0x305c`），而此前 `MemoryMapLib.c` 沿用 FDT 节点名 `"REMOVED_REGION"`（`0x80B00000+0x05300000`），没有任何 DXE 引用 | 将 `MemoryMapLib.c` 第 34 行改为与原厂 `uefiplatLA.cfg` 第 18 行完全一致的 `{"TZApps Reserved", 0x82400000, 0x03A00000, HobOnlyNoCacheSetting, MEM_RES, UNCACHEABLE, Reserv, UNCACHED_UNBUFFERED_XN}`（`check_memmap.py` 校验通过） | ✅ **`debug-v4` 已越过 `UFSDxe`、`Fat.efi`、`TzDxe.efi`、`VariableRuntimeDxe.efi`** | 新增 DXE 区域名交叉扫描流程，严禁直接用 Android FDT 节点名替代原厂 `uefiplatLA.cfg` 标签 |
| 5 | `debug-v4` 在 `FeatureEnablerDxe.efi` 后报 `ASSERT_EFI_ERROR (Status = Device Error)` 并循环重启 | `debug-v4` | `FeatureEnablerDxe.efi` 初始化时会调用 `TzDxeLA`（`QseeCom`）尝试加载 `featenabler_a` / `featenabler` TA（对应 LUN 4 分区）；静态扫描确认其余 50 个原厂 DXE 及 `Mu-Silicium/Silicon/` 均无对 `FeatureEnablerDxe` 的依赖 | 在 `APRIORI.inc` 与 `DXE.inc` 中禁用 `FeatureEnablerDxe.inf` | ✅ **`debug-v5` 已越过 `VariableRuntimeDxe`、`DDRInfoDxe`、`SPI`、`I2C`、`SimpleFbDxe`** | 仅保留首启必需 DXE，可选 TA 类驱动失败时优先隔离验证 |
| 6 | `debug-v5` 经过 `SimpleFbDxe` 清屏后报 `pil-abl Failed to read from partition` / `Auto processing of uefipil.cfg failed. Calling target panic` 并循环重启 | `debug-v5` | `Binaries/tb371fc/RawFiles/uefipil.cfg` 的 `[AUTO]` 保留了原厂 `ABL` 项；`PILDxe.efi`（`0x15d8..0x15ec`）自动加载 `abl_a` 失败后直接调用 `target panic`（`0x4490`） | 注释掉 `uefipil.cfg` 第 36 行 `[AUTO]` 下的 `ABL`（`#ABL`）；反汇编确认无 `[AUTO]` 项时不会调用 `target panic` | ✅ **`debug-v6` 不再循环重启，彻底越过 `PILDxe`** | 提取原厂 `RawFiles/*.cfg` 后必检 `[AUTO]`、`[RETAIL]` 等自启项是否依赖原厂 Android 链 |
| 7 | `debug-v6` 停在 `AllocatePoolPages: failed to allocate 9..11 pages`、`Bds/Capsule/Monotonic Counter/RTC Arch Protocol not present!!`、`DxeMain.c(581)` `ASSERT_EFI_ERROR (Status = Not Found)` | `debug-v6` | `DXE Heap`（`0x98900000+0x03300000`，仅 51 MiB）耗尽，导致 `BdsDxe`、`CapsuleRuntimeDxe`、`EmbeddedMonotonicCounter`、`RealTimeClockRuntimeDxe`、`AcpiPlatform`、`BGRT`、`SetupBrowser` 无法加载 | 核对实机 `runtime-memory-map.csv` 确认 `[0x90500000, 0x9BC00000)` 无任何保留节点，将 `DXE Heap` 扩为 2 MiB 对齐的 `0x90600000+0x0B600000`（**182 MiB**），`check_memmap.py` 校验通过 | ✅ **已实测进入 UEFI Boot Manager 菜单（`Internal Storage` / `USB Storage` / `FFU Mode` / `Mass Storage Mode` / `Power Off` / `Exit`），音量键可上下调节** | 高分辨率（`2944×1840×4`）平台务必留足 `DXE Heap`（>128 MiB） |
| 8 | UEFI Boot Manager 菜单中**电源键无法确认选择**；无 OS 时 `Failed to Find an Operating System!` 后触发重启 | `debug-v7` | `BootManagerMenu.c:1166` 仅响应 `CHAR_CARRIAGE_RETURN`，TB371FC 原厂 `ButtonsDxe.efi` 电源键未发出该键码；`BootManager.c:224` 调用 `EfiResetShutdown` 但当前 `ResetSystemRuntimeDxe` 走 PSCI 路径，在 `misc=boot-recovery` 下表现为主板复位回 UEFI | 暂不阻塞阶段 4：`MsBootOptionsLib.c:246-247` 默认顺序为 `Internal Storage` → `USB Storage`，插 FAT32 启动 U 盘可自动跳过空的内部引导进入 WinPE；后续可按需接入外接键盘或适配 `ResetRuntimeDxe` | ℹ️ 已知非阻塞项（待阶段 4 后按需优化） | 在记录本机按键行为前不假设电源键等同 `Enter` |

## 二、阶段 3 实机里程碑（`debug-v3`）

`tb371fc-uefi-debug-v3-recovery.img` 实机三张过程截图已确认：

- **早期引导与 HOB**：`Project Silicium for Lenovo Xiaoxin Pad Pro 12.7`、`Firmware Version 4.2`、`HOBLIST address in DXE = 0x9AB95018`，主要 `Memory Allocation` 区间（`0x80000000..0x805FFFFF`、`0x80600000..`、`0x98900000..0x9BBFFFFF`、`0x9BC00000..0x9BFFFFFF`、`0x9FC00000..0x9FEFFFFF`、`0xB0000000..0xB007FFFF`）全部正常。
- **核心 DXE**：`PcdDxe` → `EnvDxe` → `ReportStatusCodeRouterRuntimeDxe` → `StatusCodeHandlerRuntimeDxe` → `RuntimeDxe` → **`ArmCpuDxe`** 全部通过。
- **平台与存储 DXE**：`HWIODxeDriver` → `ChipInfo` → `PlatformInfoDxeDriver` → `HALIOMMU` → `ULogDxe` → `CmdDbDxe` → `PwrUtilsDxe` → `NpaDxe` → `RpmhDxe` → `PdcDxe` → `VcsDxe` → `ClockDxe` → `SPMI` → `ShmBridgeDxe` → `ScmDxe` → `DALTLMM` → `ResetSystemRuntimeDxe` → `PmicDxe`（`PM0: 30, PM1: 32, PM2: 39, PM3: 33`）→ `DiskIoDxe` → `PartitionDxe` → `EnglishDxe` → `SdccDxe` → **`UFSDxe.efi`** 全部加载并打印：
  - `UFS INQUIRY ID: SAMSUNG KLUDG4UHGC-B0E1 1001`
  - `UFS Boot LUN: 1`
- **非致命提示记录**：`Rpmh Sleep callback registration failed, Status = 0x8000000000000003` 与 `UFS Sleep callback registration failed, Status = 0x8000000000000003` 均为 `EFI_UNSUPPORTED`（`0x8000000000000003`），反汇编 `UFSDxe.efi` `0x2c18..0x2c34` 确认失败后仅打日志并跳转继续执行。

## 三、镜像构建与验证台账

所有产物均位于 `D:\Dev\TB371FC_UEFI\out\`（均已完成 v2 + `AVB0`/`AVBf` 打包与回环校验）：

| 镜像文件 | 大小 (B) | 编译时间 | SHA-256 | 实测结果 |
|---|---:|---|---|---|
| `tb371fc-uefi-recovery.img` | 104857600 | 2026-12-19 13:18 | `b36a113946757312f1ce958d5190154e0f62ba6994af5bfc1f8d9fefa793f351` | v1 `RELEASE`：卡开机画面 2 分钟（问题 #2） |
| `tb371fc-uefi-debug-recovery.img` | 104857600 | 2026-12-19 13:41 | `e18f4dc56bd72384f3d66f4d1fcc052388d76c1c9e6798b314245e1312664543` | v2 `DEBUG`：`ArmCpuDxe` 崩溃（问题 #3） |
| `tb371fc-uefi-diag-recovery.img` | 104857600 | 2026-12-19 13:55 | `a4aaa313f5012ec8e18c6d54b6aae53eeccb73ee4e3cbcc723933d1dfc89c255` | 临时 `[DIAG]` 打印，捕获 `ELR`/`LR`/`X0..X3`/`X8` |
| `tb371fc-uefi-rel-v2-recovery.img` | 104857600 | 2026-12-19 14:03 | `32b09e97e5b7ff3711a3f698f968a57f4ca50934fb0b6d709e3d488ce7fb21dd` | 未独立刷测（已被 v3 取代） |
| `tb371fc-uefi-debug-v3-recovery.img` | 104857600 | 2026-12-19 14:33 | `37e43cc2d8992dbd50892f3810a2ce52137977705cef219c62a1d63d974849f3` | 越过 `ArmCpuDxe` 并识别 UFS，随后循环重启（问题 #4） |
| `tb371fc-uefi-rel-v3-recovery.img` | 104857600 | 2026-12-19 14:33 | `e26483bc1521e8e3fdf50e42625cffbe6b631e24f8c6a874bf27ef5beb888389` | 无日志同样循环重启，排除看门狗超时（问题 #4） |
| `tb371fc-uefi-debug-v4-recovery.img` | 104857600 | 2026-12-19 20:25 | `658aa71c826d8127c3a5f3071a14e141f7279867f8a3c4f25b2f2fa89abc086a` | 通过 `UFSDxe`、`Fat`、`TzDxe`、`VariableRuntimeDxe`，在 `FeatureEnablerDxe` 报 `ASSERT_EFI_ERROR (Status = Device Error)`（问题 #5） |
| `tb371fc-uefi-debug-v5-recovery.img` | 104857600 | 2026-12-19 21:00 | `abd5b5ff4f2c056d7a4b42cf5a95578a613704ce57fa2d218d34630c08594ca3` | 通过 `DDRInfoDxe`、`SPI`、`I2C`、`SimpleFbDxe`，在 `PILDxe` 因 `[AUTO] ABL` 触发 `target panic`（问题 #6） |
| `tb371fc-uefi-debug-v6-recovery.img` | 104857600 | 2026-12-19 21:18 | `70622b67ccbb29125939a3b0ad18e6ed597077fb3af5a595ed11a21a8153510d` | **不再重启！** 到达 `DxeMain.c(581)`，因 51 MiB `DXE Heap` 耗尽停下（问题 #7） |
| `tb371fc-uefi-debug-v7-recovery.img` | 104857600 | 2026-12-19 21:37 | `bb25b2987b2ed36b8baefe974e12eda89724aa645dce867f68851cba8660d769` | ✅ **阶段 3 门禁通过**：Logo + Boot Manager 菜单 + 音量键上下调节均正常（当前已刷在 `recovery_a`） |
| `tb371fc-uefi-rel-v7-recovery.img` | 104857600 | 2026-12-19 22:16 | `bfda9b098d2d4e2101c8d97e13044d00c90122ac8b7c739e54bdd7b1fc71ce47` | **干净 `RELEASE` 版**（已清理 `[DIAG]`，182 MiB `DXE Heap`，回环校验通过，保留 `pipa` DSDT） |
| `tb371fc-uefi-rel-v7-minacpi-recovery.img` | 104857600 | 2026-12-19 23:01 | `5d4655b379163cae58d4c62d8d7690bf423f80d47262bcfe11a64714be06dcff` | **极简 DSDT `RELEASE` 版**（换用 `9707f` 5,194 B `DSDT.aml`，`UFS0` 无 `PEP0` 依赖，`FVMAIN` 下降 431,008 B，回环校验通过，待进 WinPE 测试） |

## 四、其他已记录的环境与代码注意点

- **编译环境变量**：WSL2 中必须使用 `CLANG_BIN=/usr/bin/`（不要设 `CLANGPDB_AARCH64_PREFIX=aarch64-linux-gnu-`）。
- **增量编译时间戳陷阱**：用 `Copy-Item` 覆盖 `DSDT.aml` 等二进制输入时会保留旧 `LastWriteTime`，导致 `make` 跳过重新打包；替换后必须更新文件时间戳、清理 `Build/.../AcpiTables` 与 `FV/Ffs/*` 缓存并核对 `FVMAIN` 字节数变化。
- **打包脚本运行环境**：`D:\Dev\TB371FC_UEFI\scripts\verify_and_package.py` 内含 Windows 绝对路径（`D:\...`），必须在 Windows Python 下执行，不要在 WSL2 Python 下执行。
- **COM 口动态检测**：换线或换口后高通 9008 端口会变化（例如从 `COM4` 变为 `COM5`），每次刷写前必须动态枚举 `QDLoader 9008 (COMn)`，严禁写死端口号。
- **`FrameBufferSerialPortLib` 性能特征**：`DEBUG` 模式下 `AdvanceNewLine` 每行延时 `10 ms`（`PcdFrameBufferDelay|10000`），且每次 `SerialPortWrite` 均对整块 36 MiB `Display Reserved` 执行 `WriteBackInvalidateDataCacheRange`；正式 `RELEASE` 不受影响。
- **临时改动已清理**：`Mu_Basecore/UefiCpuPkg/Library/CpuExceptionHandlerLib/AArch64/CpuExceptionHandlerLib.c` 的 3 行 `[DIAG]` 寄存器打印已还原；`Mu_Basecore` 仅保留 `ArmMmuLibCore.c` 与 `ArmMmuLibReplaceEntry.S` 两处正式修复。
- **阶段 4 WinPE 准备备注**：
  - `Silicium-ACPI/Platforms/Lenovo/tb371fc/DSDT.aml`（`436,197 B`）目前仍为 `pipa` 衍生完整表，兄弟机型 `9707f/DSDT.aml` 仅 `5,194 B`，进 WinPE 前需重点核对 `UFS0`/`PEP0`/`SCM0`/`PM8009` 与 USB Host 节点。
  - 若仅有鼠标、扩展坞与 U 盘（暂无有线键盘），可在 `boot.wim` 的 `startnet.cmd` 中自动落盘只读 `diskpart`/`pnputil` 日志并拉起 `osk.exe`（屏幕键盘）。

## 五、每次修改 / 构建 / 刷写前防复发检查清单

1. **改文件**：确认无 UTF-8 BOM（尤其 PowerShell 生成的 `.inf`/`.dsc`/`.fdf`/`.inc`/`.toml`）。
2. **改内存图**：运行 `check_memmap.py`，确认 `>=0x80000000` 区间 0 重叠、0 未对齐、0 落入 69 MiB 空洞；并确保原厂 DXE 引用的标签名（`TZApps Reserved`、`MCCC_MCCC_MSTR`、`CPU Vectors`、`Display Reserved`、`SMEM` 等）未被误改。
3. **打包**：在 Windows Python 运行 `verify_and_package.py --target DEBUG|RELEASE --name <base>`，核对回环校验全部 `PASSED`。
4. **刷写**：动态检测 9008 COM 口 → 检查 XML 仅包含 `recovery_a` → `getsha256digest` 与本地镜像 SHA-256 完全一致后才执行 `--reset`。
5. **沉淀**：每次发现新问题或实机状态变化后，及时回填本页问题表与镜像台账。
