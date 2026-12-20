# 阶段 4 记录：内置 UFS WinPE 突破、ACPI/内存踩坑与首见 Windows 内核（2026-12-20）

本页沉淀阶段 4 从 WinPE U 盘方案、USB Host 排查、切换内置 UFS WinPE ESP，到一路打通 `bootmgfw.efi` → `winload.efi` → `ntoskrnl.exe`（出现 Windows 转圈与 `CLOCK_WATCHDOG_TIMEOUT (0x101)`）的全部实测结果与踩坑台账。

## 一、阶段 4 核心突破里程碑

1. **内置 UFS GPT 安全重构（已实机刷入并校验 SHA-256）**：
   - 原始 LUN 0 主备 GPT 完整备份于 `D:\Dev\TB371FC_UEFI\backup_lun0_gpt_2026-12-20\`（CRC 校验通过）。
   - 由 `scripts\make_lun0_winpe_gpt.py` 保留前 14 个分区（`ssd`..`rawdump`）逐字节不动，仅将原 Android `userdata` 拆为：
     - `esp`（`c12a7328-f81f-11d2-ba4b-00a0c93ec93b`）：LBA `3308072..3570215`（`1 GiB`），写入 `tb371fc-ufs-pe-4kn.img`（4Kn FAT32，`fsck.fat -n` 干净，含 `bootaa64.efi` / `BCD` / `boot.sdi` / `boot.wim` 索引 1 + `startnet.cmd`）。
     - `win`（`ebd0a0a2-b9e5-4433-87c0-68b6b72699c7`）：LBA `3570216..30693370`（约 `103.47 GiB`），供阶段 5 完整 Windows 11 ARM64 部署。
2. **首次进入 Windows 11 ARM64 内核（`DEBUG v10-tzremoved`）**：
   - 在修复 `AcpiTables.inf` GUID 并补齐 `MemoryMapLib.c` 实机 `removed_region` 保留区后，成功穿过 `AcpiPlatform.efi` → `RamManagerDxe.efi` → `MsBootPolicy.efi` → `bootmgfw.efi` → `winload.efi` → `ExitBootServices` → `ntoskrnl.exe`。
   - **实机画面**：已出现 Windows 转圈动画，随后停转并循环重启；其中一次弹出 Win11 新式黑底蓝屏：**`Stop code: CLOCK_WATCHDOG_TIMEOUT (0x101)`**。
3. **关键静态核查结果**：
   - `boot.wim` 内 Win11 `26300` `winload.efi`（`.text` `VA=0x1000`, `Size=0x2A5E00`）经脚本验证：`BL 0x5930 -> 0x80`（`nxt=0xD2800002`）精确匹配 `Winload.h` 的 **`Germanium`** 特征，且 PE 头 `0xFB0..0x1000` 全零，可容纳 `TransferToKernelShellCode`。
   - `Kona/APIC.aml`：8 核 `MPIDR 0x000..0x700`、`GICD=0x17A00000`、`GICR=0x17A60000`、`MSI=0x17A10000`。
   - `Kona/FACP.aml`：`HW_REDUCED=1`、`LOW_POWER_S0=1`、`ARM_BOOT_ARCH=0x1`（SMC PSCI）。

## 二、WinPE 镜像与前期准备（保留备查）

1. **Windows 11 ARM64 镜像**（`C:\Users\zhanf\Downloads\Windows11_Client_arm64_zh-cn_26300_9457.iso`，只读挂载 `G:\`）：
   - `efi\boot\bootaa64.efi`：`3,120,648 B`；`sources\boot.wim`：`700,187,372 B`（索引 1 WinPE，索引 2 Windows Setup）；`sources\install.wim`：`7,864,545,655 B`。
2. **U 盘制作脚本（`D:\Dev\TB371FC_UEFI\scripts\`）**：
   - `make_winpe_usb.ps1`（单一 `24 GiB FAT32` + `dism /Split-Image /FileSize:3800` + `osk.exe` 屏幕键盘与只读采集）与 `patch_winpe_idx2.ps1`（补注索引 2）。
3. **ACPI 对比与基线**：
   - 原 `pipa` 衍生 `DSDT.aml` 备份为 `DSDT.aml.pipa-bak`（`436,197 B`，SHA-256 `2C3C823A010EE6D93FA49B90658BF354D3D01C9B61C47FBB2E29F19327536125`）。
   - 当前基线使用兄弟机型 `9707f` 极简 `DSDT.aml`（`5,194 B`，SHA-256 `6C3BAAC71F13B067A3B87622A323772BEAE4C265958D4EDF40517DC907B16F4B`），`UFS0`（`0x01D84000`, `0x0001C000`, IRQ `0x129`）无 `PEP0` 依赖。

## 三、阶段 4 全量踩坑与经验台账

| # | 问题现象 | 根因 | 修复 / 规避措施 |
|---|---|---|---|
| 1 | `diskpart` 创建第 2 分区失败，报 `非空可移动磁盘不支持此操作 (-2147211941)` | Windows 对部分可移动 U 盘在 `MBR` 下不支持双分区 | 改为**单一 `24 GiB FAT32` 分区** + `dism /Split-Image /FileSize:3800` 切分 `install.swm` |
| 2 | `make_winpe_usb.ps1` 误挂载 `boot.wim` 索引 1 | 中文版 `dism` 输出 `索引: 2`，原正则仅匹配英文 | 正则改为 `(Index\|索引)\s*[:：]\s*2`；另备 `patch_winpe_idx2.ps1` |
| 3 | `Copy-Item` 替换 `DSDT.aml` 后首轮重编 `FVMAIN` 体积不变 | 保留了旧 `LastWriteTime`，`make` 跳过重新打包 | 替换二进制表后必须更新时间戳、清理 `Build/.../AcpiTables` 与 `FV/Ffs/*` 缓存，并核对 `FVMAIN` 字节数 |
| 4 | 扩展坞 + U 盘 + 鼠标在 UEFI 下不亮灯、未进 WinPE | 高清录屏抓获 `UsbConfigDxe.efi` 输出 `UsbConfigInit, not start on port: 0/1, mode 0`（注：插 PC 数据线后可见 `connectstate: ATT`） | 切换**内置 UFS WinPE ESP** 路线绕开 UEFI USB Host；USB Host 待后续单独排查 |
| 5 | `QSaharaServer` 在 `COM5` 卡住（0 bytes） | `COM5` 上 Firehose 编程器已在运行 | 调 `QSaharaServer` 时加超时保护，超时后直接调用 `fh_loader.exe` |
| 6 | `make_lun0_winpe_gpt.py` 报 `Orig entry CRC mismatch` | 高通 4Kn UFS 备 GPT 表项位于 `30693371`（备份头内偏移 +1 扇区，非 +4） | 修正偏移后重新核对全部 CRC |
| 7 | `v7-minacpi` 录屏抽帧前 14 帧误判停在 Logo，漏看最后 `0.5s` | 均匀抽帧最后仅采到 `7.66s`，而 `bootmgfw.efi` 在 `7.70s–8.23s` 才启动 | 录屏排查卡点时必须补抽**末尾边界帧**；另注意 WinRT `GetThumbnailAsync($ts, 0, 0, ...)` 原生分辨率可避免竖屏绿边 |
| 8 | `AcpiPlatform.efi` 启动报 `Aborted`，切换 `pipa`/`9707f` `DSDT.aml` 无任何变化 | **`tb371fc/AcpiTables.inf` 的 `FILE_GUID` 误写为 `231C3591-CFEE-462A-AFB5-AD939AD5FE0B`**，而 `MdeModulePkg.dec` 默认 `PcdAcpiTableStorageFile` 为 `7E374E25-8E01-4FEE-87F2-390C23C606CD`，导致**一张 ACPI 表都没装上** | 将 `tb371fc/AcpiTables.inf` 改为 `7E374E25-8E01-4FEE-87F2-390C23C606CD` 并清缓存重编；修复后 `AcpiPlatform.efi` 返回 `00000001`（`EFI_REQUEST_UNLOAD_IMAGE` = `DXE_ERROR(1)`，安装完毕正常卸载） |
| 9 | `v8-acpiguid` 中 `bootmgfw.efi` 在 `ConvertPages: failed to find range 10200000 - 102FFF` 后无声卡死 | 在 `KernelErrataPatcherLib.c` 加临时 `[D]` 钩子（`v9-bootdiag`）抓到最后一行：`[D] AllocPg t=2 mt=1 pg=0x2FA *m=80D00000 -> Success`。`0x80D00000` 落在阶段 1B 实机 FDT `removed_region@80b00000`（`0x80B00000..0x85E00000`）缺口内！此前只保留了 `uefiplatLA.cfg` 的 `TZApps Reserved`（`0x82400000+0x03A00000`），**`RamManagerDxe` 把 `0x80B00000..0x82400000`（25 MiB）误映射为可用 RAM**，写入即触发 TZ/XPU 无声锁死 | 在 `MemoryMapLib.c` 保留原 `TZApps Reserved`（`0x82400000+0x03A00000`）不动，补齐 `Removed TZ Gap`（`0x80B00000+0x01900000`）与 `TZ PIL Gap`（`0x85E00000+0x00400000`），均设为 `HobOnlyNoCacheSetting`；`check_memmap.py` 确认 DDR 0 重叠、0 命中空洞 |
| 10 | `v10-tzremoved` 进入 Windows 转圈后停转循环重启，偶现 **`CLOCK_WATCHDOG_TIMEOUT (0x101)`** | 待实测验证：首要嫌疑为借用的 `9707f` `DSDT.dsl` 中 `CPU0..CPU7` 的 `C3`/`C4` 与 `CLUS` `D4` / `SYSM` `DRIPS` 深睡 `_LPI` 状态在 TB371FC 原厂 TZ/PSCI 下无法正常唤醒从核 | 方案 2：将 `DRIPS`、`D4`、`C3`、`C4` 的 `_LPI` `Flags` 改为 `Zero`（仅保留 `C1` WFI）编译实测 `v11-nolpi`；备选再测 `BCD` `numproc 1` 或 `pipa` 原版 `DSDT.aml` |

## 四、镜像校验台账（`D:\Dev\TB371FC_UEFI\out\`）

| 镜像 | 大小 | SHA-256 | 结果 |
|---|---:|---|---|
| `tb371fc-uefi-debug-v7-minacpi-recovery.img` | `100 MiB` | `D20B72B058E1C1423232CE54179A6D456A056DFD9C318230B7A53121696FBCA2` | `AcpiPlatform` `Aborted`；`bootmgfw.efi` 卡住 |
| `tb371fc-uefi-debug-v8-acpiguid-recovery.img` | `100 MiB` | `3276ABCBF9A353D578B90F04212A28DF60BA7D6B99BF1F66B07614EB1743E92A` | `AcpiPlatform` 修复（`00000001`）；`bootmgfw.efi` 仍卡住 |
| `tb371fc-uefi-debug-v9-bootdiag-recovery.img` | `100 MiB` | `5D3268C0C5F9DFB6BBE9E39FC0B34BCB559291FACD15D8C55F38E5C3919B39BF` | `[D]` 钩子抓获 `AllocPg *m=80D00000` 致命根因 |
| `tb371fc-uefi-debug-v10-tzremoved-recovery.img` | `100 MiB` | `4AECC624AD7D9DB5F58603719ADD380016ACC09CD64B08DC44603BEB7BDE99A1` | **首进 Windows 转圈与 `CLOCK_WATCHDOG_TIMEOUT (0x101)`** |
| `tb371fc-ufs-pe-4kn.img` | `1 GiB` | `E60F7C9E6D4DF4F33C68000FCC9EECD74C45BE23C4D6E6069BD36C25688E9AE2` | 已刷入 LUN 0 `esp`（LBA `3308072..3570215`） |

> **临时改动提醒**：`KernelErrataPatcherLib.c` 目前仍保留 `[D]` 诊断钩子（方便观察 `[WINLOAD]` / `EBS`），待 WinPE 稳定启动后再清理还原并产出干净 `RELEASE` 包。

## 五、本轮后续步骤

1. 在 `tb371fc/Decompiled/DSDT.dsl` 禁用 `DRIPS`、`D4`、`C3`、`C4` 的 `_LPI`（仅保留 `C1` WFI），用 `iasl` 重编 `DSDT.aml` 并保留 `DSDT.aml.9707f-bak`。
2. 清理 ACPI 缓存后编译并刷写 `DEBUG v11-nolpi`，验证 `CLOCK_WATCHDOG_TIMEOUT (0x101)` 是否消失并成功进入 WinPE `startnet.cmd`。
3. 若仍出现 `0x101`，按二分法检查 `[WINLOAD]` 补丁日志、测试 `BCD` `numproc 1` 或切换 `pipa` 原版 `DSDT.aml`。
