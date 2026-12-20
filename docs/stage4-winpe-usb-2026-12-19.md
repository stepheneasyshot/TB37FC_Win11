# 阶段 4 通关记录：内置 UFS ARM64 WinPE 启动与全 6 LUN 原生识别（2026-12-20）

本页沉淀阶段 4 从 WinPE U 盘方案、USB Host 排查、切换内置 UFS WinPE ESP，到一路打通 `bootmgfw.efi` → `winload.efi` → `ntoskrnl.exe` → **ARM64 WinPE（`10.0.26100.9457`）交互命令行并原生识别全部 6 个 UFS LUN** 的完整实测结果与踩坑台账。

## 一、阶段 4 通关里程碑（PASSED）

1. **内置 UFS GPT 安全重构（已实机刷入并校验 SHA-256）**：
   - 原始 LUN 0 主备 GPT 完整备份于 `D:\Dev\TB371FC_UEFI\backup_lun0_gpt_2026-12-20\`（CRC 校验通过）。
   - 由 `scripts\make_lun0_winpe_gpt.py` 保留前 14 个分区（`ssd`..`rawdump`）逐字节不动，仅将原 Android `userdata` 拆为：
     - `esp`（`c12a7328-f81f-11d2-ba4b-00a0c93ec93b`）：LBA `3308072..3570215`（`1 GiB`），4Kn FAT32（`fsck.fat -n` 干净，含 `bootaa64.efi` / `BCD` / `boot.sdi` / `boot.wim` 索引 1 + `startnet.cmd`）。
     - `win`（`ebd0a0a2-b9e5-4433-87c0-68b6b72699c7`）：LBA `3570216..30693370`（约 `103.47 GiB`），供阶段 5 完整 Windows 11 ARM64 部署。
2. **首次进入 ARM64 WinPE 并原生枚举 6 LUN（`DEBUG v12-nours` + `bcd_diag`）**：
   - 全链路：`AcpiPlatform.efi`（`00000001`）→ `RamManagerDxe.efi`（跳过 `0x80B00000..0x86200000`）→ `MsBootPolicy.efi` → `bootmgfw.efi`（`0x90700000`）→ `winload.efi`（`0x91117000`，`Germanium` 补丁生效）→ `ExitBootServices`（`App Log Flush : 0 ms`）→ `ntoskrnl.exe` → **`X:\Windows\System32>`**。
   - **实机 `diskpart`（`storufs.sys`）输出确认 6 LUN 全部联机**：
     - 磁盘 0（`117 GB`, GPT）：`C:` = **`103 GB` `RAW`（`win`）**；卷 1 = 隐藏 **`1024 MB` `FAT32` `TB371PE`（`esp`）**。
     - 磁盘 1（`8 MB`, GPT）、磁盘 2（`8 MB`, GPT）、磁盘 3（`32 MB`, GPT）、磁盘 4（`2048 MB`, GPT，含原厂 `D:` `395 MB` FAT，**绝勿写入或格式化**）、磁盘 5（`32 MB`, GPT）。
3. **关键静态核查结果**：
   - `boot.wim` 内 Win11 `26300` `winload.efi`（`.text` `VA=0x1000`, `Size=0x2A5E00`）：`BL 0x5930 -> 0x80`（`nxt=0xD2800002`）精确匹配 `Winload.h` 的 **`Germanium`** 特征，且 PE 头 `0xFB0..0x1000` 全零，实机已确认注入 `0x91117FB0` 并改写 `0x9111D930`。
   - `ntoskrnl.exe`（`26300`）`0x3aacfc` 的 `PSCI_MEM_PROTECT` 特征经位掩码核对双双命中 `ShellCode.h`（`True`/`True`），在 `0x3aace4`（`pacibsp` 之后）写入 `ret`（`d65f03c0`）。
   - `Kona/APIC.aml`（8 核 `MPIDR 0x000..0x700`、`GICD=0x17A00000`、`GICR=0x17A60000`、`MSI=0x17A10000`）、`Kona/FACP.aml`（`HW_REDUCED=1`、`LOW_POWER_S0=1`、`ARM_BOOT_ARCH=0x1`）、`Kona/PPTT.aml`（`CPU0..7` 挂于父节点 `0x5A`）均完整正常。

## 二、WinPE 镜像与前期准备（保留备查）

1. **Windows 11 ARM64 镜像**（`C:\Users\zhanf\Downloads\Windows11_Client_arm64_zh-cn_26300_9457.iso`，只读挂载 `G:\`）：
   - `efi\boot\bootaa64.efi`：`3,120,648 B`；`sources\boot.wim`：`700,187,372 B`（索引 1 WinPE，索引 2 Windows Setup）；`sources\install.wim`：`7,864,545,655 B`。
2. **U 盘制作脚本（`D:\Dev\TB371FC_UEFI\scripts\`）**：
   - `make_winpe_usb.ps1`（单一 `24 GiB FAT32` + `dism /Split-Image /FileSize:3800` + `osk.exe` 屏幕键盘与只读采集）与 `patch_winpe_idx2.ps1`（补注索引 2）。
3. **ACPI 备份与基线**：
   - 原 `pipa` 衍生 `DSDT.aml` 备份：`DSDT.aml.pipa-bak`（`436,197 B`，SHA-256 `2C3C823A010EE6D93FA49B90658BF354D3D01C9B61C47FBB2E29F19327536125`）。
   - `9707f` 原极简 `DSDT.aml` 备份：`DSDT.aml.9707f-bak`（`5,194 B`，SHA-256 `6C3BAAC71F13B067A3B87622A323772BEAE4C265958D4EDF40517DC907B16F4B`）。
   - 当前通关 `DSDT.aml`（禁用 18 项深睡 `_LPI` + `URS0._STA = Zero`，保留 `UFS0` 与 `C1` WFI）：`5,203 B`，SHA-256 `8B4E3F139365F19BAF3FCF2D8486297E08977657F36126E9C32D2FECE40F9E12`。

## 三、阶段 4 全量踩坑与经验台账

| # | 问题现象 | 根因 | 修复 / 规避措施 |
|---|---|---|---|
| 1 | `diskpart` 创建第 2 分区失败，报 `非空可移动磁盘不支持此操作 (-2147211941)` | Windows 对部分可移动 U 盘在 `MBR` 下不支持双分区 | 改为**单一 `24 GiB FAT32` 分区** + `dism /Split-Image /FileSize:3800` 切分 `install.swm` |
| 2 | `make_winpe_usb.ps1` 误挂载 `boot.wim` 索引 1 | 中文版 `dism` 输出 `索引: 2`，原正则仅匹配英文 | 正则改为 `(Index\|索引)\s*[:：]\s*2`；另备 `patch_winpe_idx2.ps1` |
| 3 | `Copy-Item` 替换 `DSDT.aml` 后首轮重编 `FVMAIN` 体积不变 | 保留了旧 `LastWriteTime`，`make` 跳过重新打包 | 替换/重编 ACPI 后必须更新时间戳、清理 `Build/.../AcpiTables`、`FV/Ffs/7E374E25*`、`FVMAIN*`、`SILICIUM_UEFI.fd`，并核对 `SEC2.2.raw` 载荷 SHA-256 |
| 4 | 扩展坞 + U 盘 + 鼠标在 UEFI 下不亮灯、未进 WinPE | `UsbConfigDxe.efi` 输出 `UsbConfigInit, not start on port: 0/1, mode 0`（插 PC 线后可见 `connectstate: ATT`） | 切换**内置 UFS WinPE ESP** 路线绕开 UEFI USB Host；USB Host 待后续单独排查 |
| 5 | `QSaharaServer` 在 `COM5` 卡住（0 bytes） | `COM5` 上 Firehose 编程器已在运行 | 调 `QSaharaServer` 时加 15s 超时保护，超时后直接调用 `fh_loader.exe` |
| 6 | `make_lun0_winpe_gpt.py` 报 `Orig entry CRC mismatch` | 高通 4Kn UFS 备 GPT 表项位于 `30693371`（备份头内偏移 +1 扇区，非 +4） | 修正偏移后重新核对全部 CRC |
| 7 | `v7-minacpi` 录屏抽帧前 14 帧误判停在 Logo，漏看最后 `0.5s` | 均匀抽帧最后仅采到 `7.66s`，而 `bootmgfw.efi` 在 `7.70s–8.23s` 才启动 | 录屏排查卡点时必须补抽**末尾边界帧**；另 WinRT `GetThumbnailAsync($ts, 0, 0, ...)` 可避免竖屏绿边 |
| 8 | `AcpiPlatform.efi` 启动报 `Aborted`，切换 `pipa`/`9707f` `DSDT.aml` 无任何变化 | **`tb371fc/AcpiTables.inf` 的 `FILE_GUID` 误写为 `231C3591-CFEE-462A-AFB5-AD939AD5FE0B`**，而 `MdeModulePkg.dec` 默认 `PcdAcpiTableStorageFile` 为 `7E374E25-8E01-4FEE-87F2-390C23C606CD`，导致**一张 ACPI 表都没装上** | 将 `tb371fc/AcpiTables.inf` 改为 `7E374E25-8E01-4FEE-87F2-390C23C606CD` 并清缓存重编；修复后返回 `00000001`（`EFI_REQUEST_UNLOAD_IMAGE` = `DXE_ERROR(1)`，正常卸载） |
| 9 | `v8-acpiguid` 中 `bootmgfw.efi` 在 `ConvertPages: failed to find range 10200000 - 102FFF` 后无声卡死 | 在 `KernelErrataPatcherLib.c` 加临时 `[D]` 钩子（`v9-bootdiag`）抓获最后一行：`[D] AllocPg t=2 mt=1 pg=0x2FA *m=80D00000 -> Success`。`0x80D00000` 落在实机 FDT `removed_region@80b00000`（`0x80B00000..0x85E00000`）缺口内，`RamManagerDxe` 把 `0x80B00000..0x82400000`（25 MiB）误映射为可用 RAM | 在 `MemoryMapLib.c` 保留原 `TZApps Reserved`（`0x82400000+0x03A00000`）不动，补齐 `Removed TZ Gap`（`0x80B00000+0x01900000`）与 `TZ PIL Gap`（`0x85E00000+0x00400000`），均为 `HobOnlyNoCacheSetting` |
| 10 | `v10-tzremoved` 与 `v11-nolpi` 进入 Windows 转圈后停转循环重启，偶现 `CLOCK_WATCHDOG_TIMEOUT (0x101)` | 1. 禁用 18 项深睡 `_LPI`（`v11-nolpi`）无效；<br>2. 在 `BCD` 开启 `numproc 1` + `sos Yes` + `disabledynamictick Yes` 后仍停转重启，**彻底排除从核与 `_LPI` 问题**；<br>3. 查 `boot.wim` 内置 INF 发现 **`urssynopsys.inf` 匹配 `URS0`（`ACPI\PNP0CA1`）**，在无 PEP/时钟驱动下访问未启动的 `0x0A600000`（`UsbConfigInit` 留于 `mode 0`），触发总线挂死 / 看门狗重启 | 在 `DSDT.dsl` 对 `URS0` 添加 `Method (_STA) { Return (Zero) }`（**`v12-nours`**），保留 `UFS0`（`ACPI\QCOM24A5`）；**刷入后一次成功直入 ARM64 WinPE 并识别全部 6 个 UFS LUN！**（注：待阶段 5 集成高通 PEP/时钟/USB 驱动后再恢复 `URS0`） |

## 四、镜像校验台账（`D:\Dev\TB371FC_UEFI\out\`）

| 镜像 | 大小 | SHA-256 | 结果 |
|---|---:|---|---|
| `tb371fc-uefi-debug-v7-minacpi-recovery.img` | `100 MiB` | `D20B72B058E1C1423232CE54179A6D456A056DFD9C318230B7A53121696FBCA2` | `AcpiPlatform` `Aborted`；`bootmgfw.efi` 卡住 |
| `tb371fc-uefi-debug-v8-acpiguid-recovery.img` | `100 MiB` | `3276ABCBF9A353D578B90F04212A28DF60BA7D6B99BF1F66B07614EB1743E92A` | `AcpiPlatform` 修复（`00000001`）；`bootmgfw.efi` 仍卡住 |
| `tb371fc-uefi-debug-v9-bootdiag-recovery.img` | `100 MiB` | `5D3268C0C5F9DFB6BBE9E39FC0B34BCB559291FACD15D8C55F38E5C3919B39BF` | `[D]` 钩子抓获 `AllocPg *m=80D00000` 致命根因 |
| `tb371fc-uefi-debug-v10-tzremoved-recovery.img` | `100 MiB` | `4AECC624AD7D9DB5F58603719ADD380016ACC09CD64B08DC44603BEB7BDE99A1` | 首进 Windows 转圈与 `CLOCK_WATCHDOG_TIMEOUT (0x101)` |
| `tb371fc-uefi-debug-v11-nolpi-recovery.img` | `100 MiB` | `D19AB9607613F4B80223579CE423540915F389012295249E0C467D9608CB60FF` | 确认深睡 `_LPI` 非主因；实机证实 `Germanium` 补丁生效 |
| **`tb371fc-uefi-debug-v12-nours-recovery.img`** | `100 MiB` | `7A3D4539667AF9FB8626438F64516F6F62A5C4EB186507F6408BA13ED86438CA` | **阶段 4 通关：直入 WinPE 命令行并识别 6 LUN（单核与 8 核均通过）** |
| **`tb371fc-uefi-rel-v12-nours-recovery.img`** | `100 MiB` | `8DB51A396D2B5B99D97C4115743FA84F68EFADB7E96E554FD590B1B0F3C13A3F` | **干净 `RELEASE`（已移除 `[D]` 钩子，`FVMAIN` `6,117,336 / 6,119,424 B`），已刷入 `recovery_a`** |
| `tb371fc-ufs-pe-4kn.img` | `1 GiB` | `E60F7C9E6D4DF4F33C68000FCC9EECD74C45BE23C4D6E6069BD36C25688E9AE2` | **8 核原版 `BCD`（无 `numproc 1`），已刷入 `esp` 并实机验证通过** |
| `tb371fc-ufs-pe-4kn-diag.img` | `1 GiB` | `204F32F4E8FE346F7B4A90C03EA4F6A56FDD5FE31FC7D489B8D12A975F920CB5` | 诊断 `BCD`（`numproc 1` / `sos Yes` / `disabledynamictick Yes`） |

## 五、收尾结论与阶段 5 入口

1. **8 核验证（PASSED）**：刷回原版 `tb371fc-ufs-pe-4kn.img`（无 `numproc 1`）后成功进入 WinPE 界面，证实 8 核在 `URS0._STA = Zero` + 深睡 `_LPI` 禁用下可稳定运行。
2. **干净 `RELEASE` 基线（已刷入）**：`KernelErrataPatcherLib.c` 已 `git checkout --` 还原，无任何 `[D]` 临时诊断钩子；`RELEASE v12-nours`（`SEC2.2.raw` `DSDT` 载荷 `8B4E3F13...`，整包 SHA-256 `8DB51A396D2B5B99D97C4115743FA84F68EFADB7E96E554FD590B1B0F3C13A3F`）已通过 `getsha256digest` 校验并刷入 `recovery_a`。
3. **阶段 5 准备**：
   - 离线将 `Windows11_Client_arm64_zh-cn_26300_9457.iso` 的 `sources\install.wim` 部署至 `103.47 GiB` `win` 分区（注意 4Kn NTFS，绝勿触碰 `D:` / LUN 1–5）；
   - 配置 `esp` 分区的 `BCD` 指向 `win`（保留 `esp` 中 WinPE 作为应急救援项可选）；
   - 整合/适配 SM8250-AC / TB371FC Windows 驱动（PEP/Clock/UFS、USB Host/Device、触控、Wi-Fi、电池、Adreno 650 GPU、音频），再按需恢复 `URS0` 与深睡 `_LPI`。
