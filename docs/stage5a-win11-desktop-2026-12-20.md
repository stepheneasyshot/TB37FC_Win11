# 阶段 5A 通关记录：Windows 11 Pro ARM64 内置 4Kn UFS 首进桌面（2026-12-20）

本页沉淀阶段 5A 将 **Windows 11 专业版 ARM64（Build `26300.9457`，`zh-CN`）** 部署至联想 TB371FC 内部 4Kn UFS `win` 分区，并通过真机 WinPE `bcdboot` 原生修复与 `Panther` 队列重置，**全程零重刷 32 GiB** 一次性打通进入完整桌面的全过程与踩坑台账。

## 一、阶段 5A 通关里程碑（PASSED）

1. **基线固件（沿用阶段 4 通关版本）**：
   - `recovery_a`：`tb371fc-uefi-rel-v12-nours-recovery.img`（干净 `RELEASE`，SHA-256 `8DB51A396D2B5B99D97C4115743FA84F68EFADB7E96E554FD590B1B0F3C13A3F`，`URS0._STA = Zero` + 禁用 18 项深睡 `_LPI` + `Removed TZ Gap` / `TZ PIL Gap`）。
   - 未触碰 `PrimaryGPT`、`BackupGPT`、`recovery_a`、LUN 0 前 14 项分区、`D:`（LUN 4）以及 LUN 1–5。
2. **32 GiB 4Kn NTFS 系统镜像构建与刷写校验（`D:\Dev\TB371FC_UEFI\out\tb371fc-win11-pro-4kn-32g.img`）**：
   - 源镜像：`Windows11_Client_arm64_zh-cn_26300_9457.iso` → `sources\install.wim` **Index 3（Windows 11 Pro ARM64）**。
   - 真实 4Kn 分区参数：`mkfs.ntfs -f -F -s 4096 -c 4096 -p 3570216 -H 255 -S 63 -L WIN11`（`bps=4096`、`spc=1`、`spt=63`、`heads=255`、`hidden=3570216`、`total_sectors=8388607`，经 `ntfsfix -n` 校验干净）。
   - 注入无人值守与首启脚本：
     - `Windows\Panther\unattend.xml`：`zh-CN`、`China Standard Time`、`TB371FC-WIN11`，跳过 OOBE/NRO/TPM/RAM/SecureBoot 检查，创建本地管理员 `Admin`（空密码自动登录），禁用休眠，执行 `C:\TB371FC\first_logon.cmd`。
     - `Windows\Setup\Scripts\SetupComplete.cmd`：关闭休眠/睡眠/熄屏超时/快速启动（`HiberbootEnabled=0`）/UAC（`EnableLUA=0`），启用 `testsigning` / `nointegritychecks` / `ignoreallfailures` / `recoveryenabled=no`，执行 `diskpart /s C:\TB371FC\extend_win.txt` 将 `C:` 从 `32 GiB` 扩至 `103.47 GiB`。
     - `TB371FC\first_logon.cmd`：采集 `systeminfo` / `bcdedit` / `pnputil /enum-devices /problem` / `diskpart` 至 `C:\TB371FC\logs\`，自动启动屏幕键盘 `osk.exe` 与诊断 `cmd` 窗口。
   - 实机写入与 `getsha256digest` 校验（`COM5`）：`967.52 s`（`33.87 MB/s`），设备端与宿主机 SHA-256 完全一致。
3. **成功进入完整 Windows 11 Pro 桌面（实拍确认）**：
   - 中文 `Windows 11 专业版`（`测试模式` 水印）、开始菜单、Microsoft Edge、回收站、`Admin` 自动登录均正常呈现。
   - `osk.exe`（屏幕键盘）与诊断 `cmd` 窗口随 `FirstLogonCommands` 自动弹出，确认 `SetupComplete.cmd` + `oobeSystem` 全链路完整走通。
   - 当前阶段尚未集成 USB / 触控 / GPU / Wi-Fi / 音频驱动（`URS0._STA = Zero`），外接键鼠与触屏暂不可用属预期现象，转入阶段 5B 驱动点亮。

## 二、阶段 5A 全量踩坑与经验台账

| # | 问题现象 | 根因 | 修复 / 经验沉淀 |
|---|---|---|---|
| 1 | `mkfs.ntfs` 警告 `sectors per track=0, heads=0 — Windows will not be able to boot` | 未显式指定几何参数，默认 `S=0 / H=0` | 显式传入 `-H 255 -S 63` 并加 BPB 断言（`bps=4096`、`spt=63`、`heads=255`、`hidden=3570216`） |
| 2 | `make_stage5a_bcd.ps1` 调用 `Set-ItemProperty` 报 `PermissionDenied`（`不允许所请求的注册表访问权`） | Windows 对已加载的 BCD hive 子项设有严格 ACL（Administrators 默认只读） | `bcdedit` 步骤实际已完成落盘，改在未加载的 hive 文件上直接离线替换 16 字节 GUID 并验证 `regf` 头校验和（`0xe34a3848`）保持一致 |
| 3 | `run_stage5a_flash.ps1` 在 `Sahara protocol completed` 后误报 `QSaharaServer failed with exit code !` | PowerShell 5.1 中 `Start-Process -PassThru` 带重定向时，若未再次无参 `WaitForExit()`，`$p.ExitCode` 可能为 `$null` | 无参 `WaitForExit()` 后同时核对日志含 `Sahara protocol completed`；增加 `-SkipSahara` 与预计算 SHA-256 参数避免重复哈希 |
| 4 | 首次启动停在中文 `准备就绪`，弹窗 `Windows 安装程序无法将 Windows 配置为在此计算机的硬件上运行` | 通过 1 GiB 只读诊断 WinPE 读取 `C:\Windows\Panther\setuperr.log` 命中唯一致命错误：`SYSPRP BCD: File is not system store`（`0xC0000098`）。原因是以 WinPE `pe_bcd_orig` 派生的 `BCD` 缺少 `\Description\System = 1` 且 `KeyName` 为 `BCD00000001`（非 `BCD00000000`） | 弃用手工派生 BCD，改在真机 WinPE 调用微软原生 **`bcdboot.exe C:\Windows /s S: /f UEFI /l zh-CN`**，并兜底校验 `Description\System=1`、`TreatAsSystem=1`、`KeyName=BCD00000000` 与全部启动参数 |
| 5 | 原生 `bcdboot` 后重启弹出 `Windows 无法完成安装` / `计算机意外地重新启动` | 1. 第 2 次诊断 WinPE 读取 `SYSTEM\Setup` 并对比原厂 `install.wim` Index 3 发现：首次失败将 `SetupType` 改为 `2`（原厂 `1`）、`GeneralizationState` 改为 `6`（原厂 `4`），并遗留 `ChildCompletion\setup.exe = 1`（原厂不存在）；<br>2. 第 3 次诊断 WinPE 实证 `UnattendGC\setuperr.log` 报 `Found failed generalization state [6]`，且在还原 `GeneralizationState=4` 后因只归档了 `setup*.log`、**未清理 `C:\Windows\Panther\` 残留队列文件（`contents*.dir` / `MainQueueOnline`）**，触发 `PANTHR Couldn't find queue 'MainQueueOnline'` / `WdsExecuteWorkQueue failed [gle=0x6]` | 在 `tb371fc-ufs-esp-fixclean.img`（`startnet_fixclean.cmd`）中执行完整三联修复：① 原生 `bcdboot` + `System=1` / `TreatAsSystem=1`；② **将整个 `C:\Windows\Panther\` 移至 `Panther.old\`，新建空目录仅拷回 `unattend.xml`**；③ 按 `install.wim` 原厂值重置 `SetupType=1`、`SetupPhase=4`、`SystemSetupInProgress=1`、`OOBEInProgress=1`、`RestartSetup=0`、`CmdLine=oobe\windeploy.exe`、`GeneralizationState=4`，删除 `ChildCompletion` / `UnattendPasses` / `Audit`。**一次重启直进桌面！** |
| 6 | 只读诊断脚本 `diaglog` 打印 `此时不应有)。` | `cmd` 的 `if (...)` 代码块内 `echo (missing)` 的右括号提前闭合了语句块 | 后续诊断脚本统一去掉 `if (...)` 块内未转义括号，改用单行 `if exist ...` / `if not exist ...` |

### 原厂 `install.wim` Index 3 `SYSTEM\Setup` 对照基线（防复发留档）

| 注册表值 | 原厂 `install.wim` Index 3 | 首次失败后脏值 |
|---|---|---|
| `Setup\SetupType` | `0x1` | `0x2` |
| `Setup\SetupPhase` | `0x4` | `0x4` |
| `Setup\SystemSetupInProgress` | `0x1` | `0x1` |
| `Setup\OOBEInProgress` | `0x1` | `0x1` |
| `Setup\CmdLine` | `oobe\windeploy.exe` | `oobe\windeploy.exe` |
| `Setup\Status\SysprepStatus\GeneralizationState` | `0x4` | `0x6` |
| `Setup\Status\ChildCompletion` | 不存在 | `setup.exe = 0x1` |

> **关键经验**：涉及「离线应用 `install.wim` 后首启 Setup 失败需要重试」时，切忌只改 `GeneralizationState`（更不要盲猜 `7`），必须**先核对源 `install.wim` 原厂值**，并**连同 `C:\Windows\Panther\` 队列目录一并重置（仅保留 `unattend.xml`）**；另通过 1 GiB WinPE 诊断 `esp`（约 30 s 刷写）读取与修复 `C:\`，比反复重刷 32 GiB 系统分区高效数十倍。

## 三、阶段 5A 镜像与 SHA-256 台账（`D:\Dev\TB371FC_UEFI\out\`）

| 镜像 | 大小 | SHA-256 | 用途 / 结果 |
|---|---:|---|---|
| `tb371fc-win11-pro-4kn-32g.img` | `32 GiB` | `8645DC669F37B62F287DCE919F5F64037D6FBCC2E8EBB8619C22B5E82053603E` | `install.wim` Index 3 4Kn NTFS，已写入 `win` 前 `32 GiB` 并校验一致 |
| `tb371fc-ufs-esp-win11.img` | `1 GiB` | `DE5F054F0AC0E8618716DC62793534F3912E1E8484A71D964888D52CA35C2F08` | 初版双启动 `esp`（因缺 `System=1` 被 `spbcd.dll` 拒绝） |
| `tb371fc-ufs-esp-diaglog.img` | `1 GiB` | `6CF9882CF43C9F7E4777AD300CE42DD43AA77EEB82BB2C8535B5D0B883E76039` | 只读日志 WinPE #1（抓获 `File is not system store`） |
| `tb371fc-ufs-esp-fixbcd.img` | `1 GiB` | `97268FBD3F1926B18FF1C33D7E1E6C98721E6809D9061DAD54B226619DDAED14` | 原生 `bcdboot` 修复 `esp`（触发脏状态弹窗） |
| `tb371fc-ufs-esp-diag2.img` | `1 GiB` | `6FBD6B84ABF0DC3206B3C29AEA83D2233CB6D18ADE0F83F47D2EB6CCA3D1CA93` | 只读日志 WinPE #2（抓获 `SetupType=2` / `GeneralizationState=6`） |
| `tb371fc-ufs-esp-fixall.img` | `1 GiB` | `DCE284DC858E66FEB97DBE69248DEA15EB2906CF89045A1DA15EA10788F765CC` | 重置注册表但未清 `Panther\` 队列 |
| `tb371fc-ufs-esp-diag3.img` | `1 GiB` | `5235FEEE0DF035202983FA3A8EFDED6166557674CCB38297AFB6F91BFE08A01A` | 只读日志 WinPE #3（抓获 `MainQueueOnline` 缺失） |
| **`tb371fc-ufs-esp-fixclean.img`** | `1 GiB` | `432A84CE7348A7B4D9CFC9867CA28709D36CFC0DA00820C9021E834362D85447` | **阶段 5A 通关：原生 `bcdboot` + 清空 `Panther\` + 原厂 `Setup` 状态，直进 Win11 桌面** |

> **注**：当前平板 `esp` 上运行的是 `fixclean` 启动脚本；`tb371fc-ufs-esp-fixclean.img` 的 `BCD` 已在真机上由 `bcdboot.exe` 重建为标准 Windows 11 系统存储（因此平板现已自动直入 Windows 11 Pro，后续如需进入 WinPE 可再刷回诊断/救援 `esp`）。

## 四、阶段 5B 驱动集成入口（下一步计划）

按「先可交互、再基础平台、最后多媒体/无线」原则推进，**绝不盲拷小米 `pipa`/`elish` 整包**：

1. **首启体检**：通过 WinPE 读取 `C:\TB371FC\logs\`（`extend.log` 核验 `C:` 是否已扩至 `103.47 GiB`、`systeminfo.txt`、`pnp_problem.txt`、`diskpart.txt`、`bcdedit.txt`）。
2. **SM8250-AC（`kona`）核心平台与总线**：调研并适配 `WOA-Project/windows_silicon_qcom_kona`、`NikkaGames/QualcommPEP`（PEP / Clock / Power / TLMM GPIO / SPI / I2C / BAM / QUP）。
3. **USB Host（`URS0`）**：在备好高通 URS/Synopsys xHCI 与时钟/PEP 依赖后，再从 `DSDT.dsl` 恢复 `URS0`（解锁有线键鼠、扩展坞与 U 盘，大幅降低后续调试成本）。
4. **触控 `NT36532`（`SPI14`，`0x880000`，reset GPIO56，IRQ GPIO68）**：实现免外接外设操作桌面。
5. **背光 `KTZ8866` / 电池充电 / 温度传感器**。
6. **PCIe0 Wi-Fi / 蓝牙**。
7. **Adreno 650 GPU / 音频 `TFA9894` / 深睡 `_LPI` 逐步回归验证**。
