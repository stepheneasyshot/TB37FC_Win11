# 阶段 5B-2B：`v13-pep` 核心 ACPI 定位与 `qcpep8250.sys` `0x101` 排查记录（2026-12-21）

## 1. 背景与目标

在阶段 5B-2A 完成 20 枚 `QCOM25xx` 核心驱动静默入库（`oem1.inf`..`oem20.inf`，`EXIT=0`）后，阶段 5B-2B 向 `tb371fc` DSDT 引入 `ABD`（`QCOM2527`）、`PEP0`（`QCOM2519` / `PNP0D80`）、`SCM0`（`QCOM250B`）、`SPMI`（`QCOM250C`）、`GIO0`（`QCOM250D`），保持 `UFS0` 独立且 `URS0._STA=Zero`。

本轮共经历 9 次真机对照实验，成功将“无声卡死在 Project Silicium 转圈画面”一路拆解定位至 **`qcpep8250.sys` 触发 `CLOCK_WATCHDOG_TIMEOUT (0x101)`**。

---

## 2. 实验矩阵（时间顺序）

| 轮次 | `recovery_a` UEFI | `esp` / 系统状态 | 现象 | 结论 |
| --- | --- | --- | --- | --- |
| 1 | `v13-pep`（`DSDT.aml` `9,381 B`，32 项 `STNX`） | 原 `5b2-ok`（Win11 Pro，未绑 `QCOM25xx`） | **首启正常进桌面** | 首启尚未以 `BOOT_START` 加载新绑定驱动，容易产生“已通过”假象 |
| 2 | `v13-pep` | `v13-chk`（WinPE `boot.wim` Index 1） | 卡在 Silicium 转圈，不重启 | `v13-pep` 下精简 WinPE 不可靠，后续所有 WinPE 阶段统一先切回 `v12-nours` |
| 3 | `v13-pep` | `v13-stage`（WinPE 执行 `bcdboot` 后硬关机） | 仍卡 Silicium 转圈 | 需排除“`S:` 未刷盘误进 WinPE”与“`v13-pep` 二启挂死”两种假设 |
| 4 | `v12-nours`（**不碰 `esp`**） | 同上 `esp` | **直进 Win11 桌面**并弹出 `TB371FC v13-pep PnP Status`（无 `ACPI\QCOM*`，仅 `ACPI\SSDE` Code 28） | **100% 排除 ESP/BCD 未刷盘假设**；挂死 100% 来自 `v13-pep` 新增 ACPI 设备 |
| 5 | `v13a-nopep`（去 `PEP0`/`ABD`，留 `SCM0`+`SPMI`+`GIO0`，`5,627 B`） | Win11 Pro | **首启进桌面 ✅，强制关机二启仍进桌面 ✅** | **`SCM0` / `SPMI` / `GIO0` 全部无罪**，元凶锁定在 `PEP0` / `ABD` |
| 6 | `v13b-pepmin`（恢复 `PEP0`+`ABD`，`STNX` 收敛为真实存在的 4 项，`9,212 B`） | Win11 Pro | 卡 Silicium 转圈 | 仅收敛 `STNX` 不足以解决挂死 |
| 7 | `v12-nours` → WinPE `sos-v13b` → `v13b-pepmin` | 确认 `qcpep`/`qcscm`/`qcspmi`/`qcgpio` 均为 `Start=0x0`；开启 `sos`+`bootlog`+`bootuxdisabled`+`AutoReboot=0` | 画面定格在 Silicium（**无转圈动画、无蓝屏**）；`NO ntbtlog.txt FOUND!` | 非蓝屏、极早阶段无声挂死 |
| 8 | `v12-nours` → WinPE `ntbt`（设 `qcpep Start=0x4` 禁用）→ `v13b-pepmin` | 确认 `qcpep Start=0x4`、`FLUSHED` 完成 | **直进 Win11 桌面 ✅** | **一锤定音**：`acpi.sys`/`ntoskrnl` 接受 `PEP0`/`PNP0D80`/`_CRS`/`ABD`，**唯一元凶是 `qcpep8250.sys`** |
| 9 | `v12-nours` → WinPE `pep-safe`（`Start=0x3` + 10 项安全参数）→ `v13b-pepmin` | `qcpep` 改为 `DEMAND_START` | **蓝屏 `CLOCK_WATCHDOG_TIMEOUT (0x101)`，转储 `100% 完成`**（已生成 `C:\Windows\Minidump\040124-36312-01.dmp`） | 某核在 `qcpep8250.sys` 内卡死未响应时钟中断；改为 `safe2`（二进制提取全部 24+ 个开关）待验证 |

---

## 3. 今日核心踩坑清单（防复发）

### 坑 1：新增 `SERVICE_BOOT_START` 设备必须做「双启验证」
- **现象**：`v13-pep` 首次进桌面正常，此后每次开机（含再次刷回）必卡转圈。
- **根因**：`qcpep8250.sys`、`qcscm8250.sys`、`qcspmi8250.sys`、`qcgpio.sys` 的 INF 均为 `StartType = 0`（`SERVICE_BOOT_START`）。首启时设备刚被发现、尚未以 `BOOT_START` 在内核极早期启动；二启才真正触发挂死。
- **规范**：凡是引入或修改 ACPI 核心设备，**必须**强制关机再开机完成二次启动验证后，才能记为 PASS。

### 坑 2：不要仅凭 `INF` 猜注册表开关大小写，直接扫 `.sys` 二进制
- **现象**：第一版 `pep-safe` 写了 `EnableACPILPIPEP=0`，实测 `qcpep8250.sys` 二进制内根本不存在该全大写字符串；真正读取的 UTF-16LE 键名是 **`EnableAcpiLpiPEP`**。
- **同时发现漏设的 10+ 个真实开关**（均已从 `qcpep8250.sys` 提取验证 `utf16=1`）：
  - `DisableIdleCallbacks`、`DisableL2Collapse`、`DisableL2GDHS`、`DisableL2Ret`
  - `DisableVddMin`、`DisablePerfConstraintReporting`、`DisableLMHIntensityRead`、`DisableTransientResponse`
  - `DisableAVS`、`DisablePhaseScaling`、`DisablePEPQDSSLogs`
  - `DirectedPState\EnableDirectedPStateFeatures`（位于 `Parameters\DirectedPState` 子键）
- **规范**：排查驱动参数前，先对 `.sys` 提取 UTF-16LE 配置键名，避免因大小写或拼写错位白跑一轮刷写。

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
- 对照 `docs/data/edl-2026-12-19/runtime-memory-map.csv` 与 `reserved-memory.csv`：
  - `xbl_aop_region`: `0x80700000 + 0x00160000`
  - `AOP CMD DB`: `0x80860000 + 0x00020000`
  - `removed_region`: `0x80B00000 + 0x05300000`（止于 `0x85E00000`）
  - `pil_camera_region`: `0x86200000 + 0x00500000`
- `pipa`/`alioth` 共用的 `PEP0.INTR` 硬编码了 `0x86000000`（长 `0x00200000`），该段落在联想 TB371FC 未显式保留的 4 MiB 空档 `0x85E00000..0x86200000` 内。若 `pep-safe2` 仍报 `0x101`，这将是首要硬件排查点（同时也可直接拉取 `040124-36312-01.dmp` 用 WinDbg 精确看调用栈）。

### 坑 7：备选线索 — `APRIORI.inc` 已包含 `UsbConfigDxe` / `UsbInitDxe`
- 核查 `tb371fcPkg/Include/APRIORI.inc` 发现 `UsbPwrCtrlDxe`、`UsbfnDwc3Dxe`、`UsbConfigDxe`、`UsbInitDxe` 均已在预排列表内。待 `qcpep8250.sys` 稳定启动（或确认 `URS0` 与 `PEP0` 依赖关系）后，可立即推进 `v14-usb`。

### 坑 8：宿主机 PowerShell 5.1 脚本卫生
- 避免在 PowerShell 双引号里内联 `python -c "..."`（引号转义极易触发 `SyntaxError`）；统一落盘为独立 `.py` 文件执行。
- 所有 `git` / `dism` / `wimupdate` 路径统一使用真实目录 `D:\Dev\TB371FC_UEFI\`；`DeviceBuild.py` 必须以 WSL2 默认普通用户运行，禁止 `wsl -u root`。

---

## 4. 关键产物索引（位于 `D:\Dev\TB371FC_UEFI\`）

| 产物 | 说明 | SHA-256 |
| --- | --- | --- |
| `out/tb371fc-uefi-rel-v12-nours-recovery.img` | WinPE 专用安全基座（不含 `PEP0`/`SCM0`/`SPMI`/`GIO0`/`URS0`） | `8DB51A39...3C13A3F` |
| `out/tb371fc-uefi-rel-v13-pep-recovery.img` | 初版 `v13-pep`（32 项 `STNX`，已备份 `DSDT.aml.v13-pep-bak`） | `F2CF5A47...4CB7C94` |
| `out/tb371fc-uefi-rel-v13a-nopep-recovery.img` | 仅 `SCM0`+`SPMI`+`GIO0`（双启 PASS） | `12ADB3A6...04F774C` |
| `out/tb371fc-uefi-rel-v13b-pepmin-recovery.img` | 含 `PEP0`+`ABD`（4 项 `STNX`，`Start=0x4` PASS） | `D4EA729C...974705D` |
| `out/tb371fc-ufs-esp-pep-safe2.img` | 24+ 项二进制提取安全开关 + `RunOnce` PnP 检查（已刷盘执行） | `527264EE...5E7A13` |

## 5. 待验证 / 下一步

1. 观察刚刷回的 `v13b-pepmin` + `pep-safe2` 开机结果：
   - 若进桌面并弹出 `TB371FC v13-pep PnP Status`：记录 5 个核心设备状态，随后二分恢复必要开关并推进 `v14-usb`；
   - 若仍报 `0x101`：重点排查 `PEP0.INTR` 中的 `0x86000000` / 中断表，必要时通过 WinPE/9008 导出 `C:\Windows\Minidump\040124-36312-01.dmp` 用 WinDbg 定位 `qcpep8250.sys` 精确卡死函数。
