# 阶段 5B-2B：`v13-pep` 核心 ACPI 定位与 `qcpep8250.sys` `0x101` 排查记录（2026-12-21）

## 1. 背景与目标

在阶段 5B-2A 完成 20 枚 `QCOM25xx` 核心驱动静默入库（`oem1.inf`..`oem20.inf`，`EXIT=0`）后，阶段 5B-2B 向 `tb371fc` DSDT 引入 `ABD`（`QCOM2527`）、`PEP0`（`QCOM2519` / `PNP0D80`）、`SCM0`（`QCOM250B`）、`SPMI`（`QCOM250C`）、`GIO0`（`QCOM250D`），保持 `UFS0` 独立且 `URS0._STA=Zero`。

十轮对照中，`v13a-nopep` 连续两次进入 Windows 11 桌面。`v13b-pepmin` 禁用 `qcpep` 后也能进入桌面，按需加载时两组参数均出现 `CLOCK_WATCHDOG_TIMEOUT (0x101)`。**优先排查 `qcpep` 初始化与平台资源的交互，具体卡死函数仍未定位。**

[返回首页](../README.md) · [转储与事件证据](#dump-evidence) · [交接与待验证方案](#handoff)

---

## 2. 实验矩阵（时间顺序）

| 轮次 | `recovery_a` UEFI | `esp` / 系统状态 | 现象 | 结论 |
| --- | --- | --- | --- | --- |
| 1 | `v13-pep`（`DSDT.aml` `9,381 B`，32 项 `STNX`） | 原 `5b2-ok`（Win11 Pro，未绑 `QCOM25xx`） | **首启正常进桌面** | 首启尚未以 `BOOT_START` 加载新绑定驱动，容易产生“已通过”假象 |
| 2 | `v13-pep` | `v13-chk`（WinPE `boot.wim` Index 1） | 卡在 Silicium 转圈，不重启 | `v13-pep` 下精简 WinPE 不可靠，后续所有 WinPE 阶段统一先切回 `v12-nours` |
| 3 | `v13-pep` | `v13-stage`（WinPE 执行 `bcdboot` 后硬关机） | 仍卡 Silicium 转圈 | 需排除“`S:` 未刷盘误进 WinPE”与“`v13-pep` 二启挂死”两种假设 |
| 4 | `v12-nours`（**不碰 `esp`**） | 同上 `esp` | **直进 Win11 桌面**并弹出 `TB371FC v13-pep PnP Status`（无 `ACPI\QCOM*`，仅 `ACPI\SSDE` Code 28） | 同一 ESP 在 `v12-nours` 可用，优先排查新增 ACPI 设备及驱动绑定 |
| 5 | `v13a-nopep`（去 `PEP0`/`ABD`，留 `SCM0`+`SPMI`+`GIO0`，`5,627 B`） | Win11 Pro | **首启进桌面 ✅，强制关机二启仍进桌面 ✅** | 保留这三个设备作为对照，重点排查新增的 `PEP0` / `ABD` |
| 6 | `v13b-pepmin`（恢复 `PEP0`+`ABD`，`STNX` 收敛为真实存在的 4 项，`9,212 B`） | Win11 Pro | 卡 Silicium 转圈 | 仅收敛 `STNX` 不足以解决挂死 |
| 7 | `v12-nours` → WinPE `sos-v13b` → `v13b-pepmin` | 确认 `qcpep`/`qcscm`/`qcspmi`/`qcgpio` 均为 `Start=0x0`；开启 `sos`+`bootlog`+`bootuxdisabled`+`AutoReboot=0` | 画面定格在 Silicium（**无转圈动画、无蓝屏**）；`NO ntbtlog.txt FOUND!` | 非蓝屏、极早阶段无声挂死 |
| 8 | `v12-nours` → WinPE `ntbt`（设 `qcpep Start=0x4` 禁用）→ `v13b-pepmin` | 确认 `qcpep Start=0x4`、`FLUSHED` 完成 | **直进 Win11 桌面 ✅** | 保留 `PEP0` 和 `ABD`、禁用 `qcpep` 后恢复启动，驱动加载路径成为首要排查对象 |
| 9 | `v12-nours` → WinPE `pep-safe`（`Start=0x3` + 10 项安全参数）→ `v13b-pepmin` | `qcpep` 改为 `DEMAND_START` | **蓝屏 `CLOCK_WATCHDOG_TIMEOUT (0x101)`，转储 `100% 完成`**（已生成 `C:\Windows\Minidump\040124-36312-01.dmp`） | 取得可分析的崩溃转储，详见第 5 节 |
| 10 | `v12-nours` → WinPE `pep-safe2`（已确认 `[OK] qcpep SAFE2 FLUSHED`）→ `v13b-pepmin` | `pep-safe2`，设置 24 项以上的驱动参数 | 仍报 `0x101`，屏幕显示转储完成 | 此参数组合未消除故障。没有逐项证明驱动采纳了这些设置 |

---

## 3. 今日核心踩坑清单（防复发）

### 坑 1：新增 `SERVICE_BOOT_START` 设备必须做「双启验证」
- **现象**：`v13-pep` 首次进桌面正常，此后每次开机（含再次刷回）必卡转圈。
- **根因**：`qcpep8250.sys`、`qcscm8250.sys`、`qcspmi8250.sys`、`qcgpio.sys` 的 INF 均为 `StartType = 0`（`SERVICE_BOOT_START`）。首启时设备刚被发现、尚未以 `BOOT_START` 在内核极早期启动；二启才真正触发挂死。
- **规范**：凡是引入或修改 ACPI 核心设备，**必须**强制关机再开机完成二次启动验证后，才能记为 PASS。

### 坑 2：对照驱动二进制核查参数名称和路径
- 第一版 `pep-safe` 写入 `EnableACPILPIPEP`，二进制中的拼写为 `EnableAcpiLpiPEP`。仅凭拼写大小写不同，不能认定此前设置无效。
- **同时发现漏设的 10+ 个真实开关**（均已从 `qcpep8250.sys` 提取验证 `utf16=1`）：
  - `DisableIdleCallbacks`、`DisableL2Collapse`、`DisableL2GDHS`、`DisableL2Ret`
  - `DisableVddMin`、`DisablePerfConstraintReporting`、`DisableLMHIntensityRead`、`DisableTransientResponse`
  - `DisableAVS`、`DisablePhaseScaling`、`DisablePEPQDSSLogs`
  - `DirectedPState\EnableDirectedPStateFeatures`（位于 `Parameters\DirectedPState` 子键）
- 从二进制提取的字符串只作为待核查项。参数是否被读取、取值是否有效以及运行时走到哪个分支，仍需独立验证。

### 坑 3：WinPE 脚本停机前必须强制刷盘并等待 `[OK]` 标志
- **现象**：第一轮 `ntbt` 诊断截图停在 `reg add ... Start=4` 的 `操作成功完成。`，未等 `reg unload` → `diskpart` → `bcdboot` → `mountvol S: /p` → `=== [OK] ... FLUSHED ===` 结束就切回 9008，导致流程未走完、浪费一轮刷写。
- **规范**：
  1. 凡是不自动重启的 WinPE 脚本，末尾必须加 `mountvol S: /p` 显式刷盘卸载；
  2. 明确打印 `=== [OK] ... FLUSHED ===` 作为唯一安全切 9008 的信号；
  3. 避免在 `cmd.exe` `echo` 文本里写未转义的 `&`（会被当成命令分隔符，如 `READY & FLUSHED!` 报错）。

### 坑 4：无声转圈挂死优先用 `bootuxdisabled Yes` + `AutoReboot=0` + `Start=0x3`
- 默认情况下，Silicium logo 和转圈动画会遮盖内核启动阶段；`Start=0x0` 卡死在时钟看门狗启用前则表现为永久静默挂死。
- 将怀疑驱动降为 `Start=0x3`（`DEMAND_START`）并开启 `bootuxdisabled Yes`、`AutoReboot=0`、`bootlog Yes` 后，静默挂死立刻显影为 **`CLOCK_WATCHDOG_TIMEOUT (0x101)`** 并成功落盘 `040124-36312-01.dmp`。

### 坑 5：`PEP0.STNX` 不得虚报未实现的方法
- `pipa` 原表 `STNX` 含 32 项，但裁剪版 `v13-pep` 仅保留了 `OPMD`/`DVMM`/`BPMD`/`LPMD`；对照同为 SM8250-AC 的 `alioth` `DSDT.dsl`，`STNX` 只应列出真实存在的方法（`"DMPO", "MMVD", "DMPB", "DMPL"`）。
- 虽然单独收敛 `STNX` 未消除挂死，但保留收敛版本可避免后续触发未定义方法调用。

### 坑 6：本机 `PEP0.INTR` 中的 `0x86000000` 需重点留意
- 对照 [运行时内存图](data/handoff-2026-12-19/runtime-memory-map.csv) 与 [保留内存](data/adb-2026-12-18/reserved-memory.csv)：
  - `xbl_aop_region`: `0x80700000 + 0x00160000`
  - `AOP CMD DB`: `0x80860000 + 0x00020000`
  - `removed_region`: `0x80B00000 + 0x05300000`（止于 `0x85E00000`）
  - `pil_camera_region`: `0x86200000 + 0x00500000`
- `pipa`/`alioth` 共用的 `PEP0.INTR` 硬编码了 `0x86000000`（长 `0x00200000`），该段落在联想 TB371FC 未显式保留的 4 MiB 空档 `0x85E00000..0x86200000` 内。后续恢复 PEP 调试时需核对该区域的归属，目前没有证据表明 CPU #4 卡在这段地址。

### 坑 7：备选线索 — `APRIORI.inc` 已包含 `UsbConfigDxe` / `UsbInitDxe`
- 核查 `tb371fcPkg/Include/APRIORI.inc` 发现 `UsbPwrCtrlDxe`、`UsbfnDwc3Dxe`、`UsbConfigDxe`、`UsbInitDxe` 均已在预排列表内。驱动在预排列表中只说明有初始化机会，Windows 接管时的供电、时钟和 PHY 状态仍需实测。

### 坑 8：宿主机 PowerShell 5.1 脚本卫生
- 避免在 PowerShell 双引号里内联 `python -c "..."`（引号转义极易触发 `SyntaxError`）；统一落盘为独立 `.py` 文件执行。
- 所有 `git` / `dism` / `wimupdate` 路径统一使用真实目录 `D:\Dev\TB371FC_UEFI\`；`DeviceBuild.py` 必须以 WSL2 默认普通用户运行，禁止 `wsl -u root`。

### 坑 9：`fh_loader <read>` 输出目录与日志膨胀
- **现象**：`pull_esp_dump.ps1` 传了 `--search_path=out\`，但 `<read>` 实际将 `esp_readback_dump.img` 写到了当前工作目录 `flash_stage5a_win11_2026-12-20\`，导致脚本末尾在 `out\` 校验时退出码为 1；同时 `--loglevel=2` 在 `1 GiB` 回读时对每 `8192 B` 分片输出一条 `DEBUG`，单次日志膨胀至约 `28.9 MB`。
- **规范**：后续 `<read>` 脚本应在 XML 中显式指定完整输出路径（或从 CWD 取文件），使用默认日志级别，并在读取后补做 `getsha256digest` 核对。

---

## 4. 关键产物索引（位于 `D:\Dev\TB371FC_UEFI\`）

| 产物 | 说明 | SHA-256 |
| --- | --- | --- |
| `out/tb371fc-uefi-rel-v12-nours-recovery.img` | WinPE 专用安全基座（不含 `PEP0`/`SCM0`/`SPMI`/`GIO0`/`URS0`） | `8DB51A39...3C13A3F` |
| `out/tb371fc-uefi-rel-v13-pep-recovery.img` | 初版 `v13-pep`（32 项 `STNX`，已备份 `DSDT.aml.v13-pep-bak`） | `F2CF5A47...4CB7C94` |
| `out/tb371fc-uefi-rel-v13a-nopep-recovery.img` | 仅 `SCM0`+`SPMI`+`GIO0`（双启 PASS） | `12ADB3A6...04F774C` |
| `out/tb371fc-uefi-rel-v13b-pepmin-recovery.img` | 含 `PEP0`+`ABD`（4 项 `STNX`，`Start=0x4` PASS） | `D4EA729C...974705D` |
| `out/tb371fc-ufs-esp-pep-safe2.img` | 24+ 项二进制提取安全开关 + `RunOnce` PnP 检查（已刷盘执行） | `527264EE...5E7A13` |
| `out/tb371fc-ufs-esp-getdump.img` | WinPE 提取工具镜像，启动后会写入导出文件 | `6ECCCB8B...4524B` |

<a id="dump-evidence"></a>

## 5. 转储与事件证据（2026-12-21 晚）

### 回读结果与退出码 1

`v12-nours` 和 `getdump` 写入并校验后，WinPE 将转储、系统事件及诊断日志复制到 ESP 的 `\dumps\`。本次回读共提取 11 个文件，其中 `040124-36312-01.dmp` 为 573,069 字节，`System.evtx` 为 1,118,208 字节。另有 4 个本地解析脚本，不计入导出数量。

| 核对项 | 结果 |
| --- | --- |
| Firehose | 任务 2903 日志显示 `All Finished Successfully`。回读镜像实际大小为 1,073,741,824 字节 |
| PowerShell | `pull_esp_dump.ps1` 第 27 行在 `out\` 查找文件，`Get-Item` 报错，退出码为 1 |
| 实际位置 | 工作目录下的 `flash_stage5a_win11_2026-12-20\esp_readback_dump.img`。已从中解包并解析关键文件，未记录完整回读镜像与设备的哈希比对 |
| 证据保管 | `scratch\pulled_dumps\` 保存本机导出文件及解析脚本。镜像、转储、原始日志和设备标识均留在仓库外 |

同名文件用途不同。回读镜像含诊断数据，`getdump` 用于启动 WinPE，两者都不能当作正常的 Windows 11 引导备份。

### 崩溃现场

| 项目 | 记录 |
| --- | --- |
| BugCheck | `CLOCK_WATCHDOG_TIMEOUT (0x101)`，ARM64，8 个逻辑处理器 |
| 参数 | `Arg1=0x18`，`Arg2=0`，`Arg3=0xffff808059fdd980`，`Arg4=0x04` |
| 未响应处理器 | CPU #4，按本机拓扑对应首个大核 `KryoGold0`。该编号不能直接确定故障指令 |
| 模块 | 解析到 143 项，链表末项为 `qcpep8250.sys`，基址 `0xfffff8039b8d0000`，入口 RVA `0x1535c0`。本轮关注的高通驱动中未见 `qcscm`、`qcspmi`、`qcgpio` 或 `qcabd` |

转储和事件 1001 的四个参数一致。主 `CONTEXT_ARM64` 记录（偏移 `0x348`）显示 `PC=0xfffff8039d45af2c`（`ntoskrnl.exe+0x25af2c`）、`SP=0xfffff80398c62180`，属于执行蓝屏的处理器而非 `Arg3`/`Arg4` 指向的 CPU #4。**模块链表末项和入口地址无法证明 CPU #4 当时正在该入口执行。** 已导出的一个小型转储也不能分别代表两次蓝屏。后续若继续定位，先用匹配的符号核对挂起核的上下文、栈和中断状态。

### 系统日志时间线

日志日期为平板 RTC 的 **2024-04-01**。实验日期为 **2026-12-21**。以下时刻按导出文件中的记录解释。

| 设备时间 | 事件 | 可确认的事实 |
| --- | --- | --- |
| 16:51:41–42 | 7045 | 记录了 `qcabd`、`qcspmi`、`qcscm`、`qcgpio` 的服务安装 |
| 16:51:43 | 7045 | 记录了 Qualcomm PEP 服务安装。此事件无法确定驱动开始执行的时刻 |
| 16:51:53 | 6008 所指的上次关机时间 | 系统记录异常关机，具体触发蓝屏的时刻仍不确定 |
| 16:51:53–59 | 55 | `Kernel-Processor-Power` 报告 8 个逻辑核均为 `ACPI Idle (LPI) States (4 状态)`、`性能状态类型: None`、`标称频率(MHz): 1517`（与 `DSDT_v13b_pepmin.dsl` 每核保留 4 项 `_LPI` 一致，其中仅 C1 WFI 启用、C2/C3/C4 `Flags=0`） |
| 16:51:59 | 1001 | WER 记录 `0x101`、四个参数和转储文件名 |

### 芯片匹配线索

对 `qcpep.wd8250.inf` 的 `LDCV` 数据检索命中 `53 01` 和 `69 01`，未命中 `E1 01`。这与原会话对 `0x0153`、`0x0169`、`0x01E1` 的小端搜索一致。仍需解码字段、核实本机实际上报的芯片标识及驱动匹配逻辑，才能判断是否存在平台不兼容。仅凭字节搜索不能认定表内只有两种芯片，也不能将缺失项定为蓝屏原因。

<a id="handoff"></a>

## 6. 本轮结束状态与下轮计划（2026-12-21）

> **2026-12-23 更新**　Windows 引导已恢复，v14 首次进入桌面。下表保留当时的候选方案。本机最终采用的第二路中断为 `0xA2`，详见 [v14 实测记录](stage5b-v14-usb-nopep-2026-12-23.md) 和 [后续验证步骤](stage5b-v14-usb-nopep-2026-12-23.md#next)。

**截至本轮最后一次操作**，平板已回到 9008，`recovery_a` 最后写入 `v12-nours`，`esp` 保留导出转储的 WinPE 环境，内置 `win` 分区已部署 Windows 11 Pro。下轮先复核实际状态。此前两次进入桌面的固件是 `v13a-nopep`，不要与当前 WinPE 固件混淆。

`startnet_getdump.cmd` 在加载离线 SYSTEM 成功后尝试将 `ControlSet001\Services\qcpep\Start` 写为 `4`。脚本没有逐项检查写入、卸载和刷盘返回值。屏幕出现 `[OK]` 也不能替代回读。恢复 Windows 引导前应核对有效控制集和 `qcpep` 的实际值。

### 阶段 5B-2C · `v14-usb-nopep`（原始计划）

目标是在继续禁用 `qcpep` 的条件下，验证 Windows 能否接管 USB-C Host。参考机 `pipa` 的 `URS0` 未显式声明对 `PEP0` 的 `_DEP`，可据此设计对照实验。供电、时钟和 PHY 仍可能依赖平台初始化。

| 项目 | 现有记录 | 下轮待核实 |
| --- | --- | --- |
| 基线 | `v13a-nopep` 保留 `SCM0`、`SPMI`、`GIO0`，未引入 `PEP0` 和 `ABD` | 保持该基线与 UFS 配置，单独验证 `URS0` |
| 主控制器 | `ro.boot.usbcontroller=a600000.dwc3`，`USB30_PRIM` 基址 `0x0A600000` | 对照本机设备树中的资源名、顺序及中断映射 |
| `URS0` 中断 | 现有 `DSDT_v13a_nopep.dsl` 模板仍继承自 `9707f`（`0xA5, 0xA2, 0xE4, 0xE2, 0xE1`） | `pipa` 候选为 `0xA5, 0xA3, 0x211, 0x20F, 0x20E`。尚无本机验证，须先对照本机原厂设备树 `a600000.dwc3` 核定，不能直接二选一替换 |
| 设备匹配 | 基线 `_STA=Zero` | 候选 `_HID=QCOM2597`、`_CID={"PNP0CA1","QCOMFFE1"}`、`_STA=0x0F`。已核对 `scratch/drivers_5b2/` 内 INF：`QcXhciFilter8250.inf:40` 匹配 `URS\QCOM2597&HOST`，`QcUsbFnSsFilter8250.inf:40` 匹配 `URS\QCOM2597&FUNCTION`，`qcursext.inf:15` 匹配 `ACPI\QCOMFFE1`（另：`qcusbfn8250.inf:39` 匹配 `URS\QCOM2598&FUNCTION`） |

下轮先恢复并验证 Windows 11 引导基线，再单独测试候选 ACPI。记录首启和再次冷启动能否进入桌面、设备绑定及问题码、USB 控制器和根集线器是否出现，以及鼠标、键盘、网卡各自的识别结果。若启动异常，Windows 对照使用 `v13a-nopep`，WinPE 诊断使用 `v12-nours`，分别配套对应的 ESP。
