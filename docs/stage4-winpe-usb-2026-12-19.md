# 阶段 4 准备记录：ARM64 WinPE U 盘、ACPI 审查与 UEFI USB Host 排查（2026-12-19）

本页沉淀阶段 4 首轮准备结果、踩坑经验、当前实机状态与下次会话的精确接续步骤。

## 一、本轮已完成物料与镜像

1. **Windows 11 ARM64 镜像核查**（`C:\Users\zhanf\Downloads\Windows11_Client_arm64_zh-cn_26300_9457.iso`，只读挂载 `G:\`）：
   - `efi\boot\bootaa64.efi`：`3,120,648 B`
   - `sources\boot.wim`：`700,187,372 B`（约 `668 MiB`；索引 1 为 WinPE，**索引 2 为 Windows Setup ARM64，ISO 默认引导索引 2**）
   - `sources\install.wim`：`7,864,545,655 B`（约 `7.32 GiB`，超过 FAT32 单文件 4 GiB 上限）
2. **U 盘制作脚本（`D:\Dev\TB371FC_UEFI\scripts\`）**：
   - `make_winpe_usb.ps1`：改为**单一 `24 GiB FAT32` 活动分区**（`WINPE_BOOT`），支持 `-SkipRepartition` 与 `-IncludeInstallWim`（调用 `dism /Split-Image /FileSize:3800` 切分 `install.swm`），注入只读采集 `startnet.cmd`（写入 `diskpart` 只读信息、`pnputil`、`systeminfo`、`bcdedit` 至 U 盘 `\logs\` 并启动 `osk.exe` 屏幕键盘供纯鼠标操作）。
   - `patch_winpe_idx2.ps1`：针对已生成的 `boot.wim` 补注**索引 2**的 `winpeshl.ini` → `startnet.cmd` 钩子（不重格式化、不重切 `install.swm`）。
3. **ACPI 对比与备用极简 DSDT 镜像**：
   - 原 `tb371fc/DSDT.aml` 已备份为 `Silicium-ACPI\Platforms\Lenovo\tb371fc\DSDT.aml.pipa-bak`（`436,197 B`，SHA-256 `2C3C823A010EE6D93FA49B90658BF354D3D01C9B61C47FBB2E29F19327536125`）。
     - 该表衍生自小米 `pipa`，`UFS0._DEP` 强依赖 `\_SB.PEP0`（`QCOM0519`），原版 WinPE 缺少 Qcom PEP 驱动时可能无法直接枚举 UFS。
   - 现 `tb371fc/DSDT.aml` 已换为兄弟机型 `9707f`（Lenovo Legion Tab Y700）的极简 SM8250-AC `DSDT.aml`（`5,194 B`，SHA-256 `6C3BAAC71F13B067A3B87622A323772BEAE4C265958D4EDF40517DC907B16F4B`）：`UFS0`（`0x01D84000`, `0x0001C000`, IRQ `0x129`）**无 `PEP0` 依赖**，保留 `CPU0..7` 与 `URS0`（`QCOM0497`, `USB0`/`UFN0`）。
   - 已编译校验 `tb371fc-uefi-rel-v7-minacpi-recovery.img`（`100 MiB`，`FVMAIN` 从 `6,548,336 B` 降至 `6,117,328 B`，净减 `431,008 B`，SHA-256 `5d4655b379163cae58d4c62d8d7690bf423f80d47262bcfe11a64714be06dcff`）。
   - 刷写配置：`D:\Dev\TB371FC_UEFI\flash_stage3_2026-12-19\flash_stage4_rel_v7_minacpi.xml`。

## 二、本轮踩坑与经验沉淀

| # | 问题现象 | 根因 | 修复 / 规避措施 |
|---|---|---|---|
| 1 | `diskpart` 创建第 2 分区失败，报 `非空可移动磁盘不支持此操作 (-2147211941)` | Windows 对部分可移动 U 盘在 `MBR` 下不支持双分区 | 改为**单一 `24 GiB FAT32` 分区** + `dism /Split-Image /FileSize:3800` 切分 `install.swm` |
| 2 | `make_winpe_usb.ps1` 误挂载 `boot.wim` **索引 1** 而非索引 2 | 中文版 `dism` 输出 `索引: 2`，原正则只匹配英文 `Index: 2` | 已将正则修为 `(Index|索引)\s*[:：]\s*2`；现有 U 盘可直接跑 `patch_winpe_idx2.ps1` 补注索引 2 |
| 3 | `Copy-Item` 替换 `DSDT.aml` 后首轮重编 `FVMAIN` 体积不变 | `Copy-Item` 保留旧 `LastWriteTime`，导致 `make` 跳过重新打包 | 替换二进制表后必须更新时间戳、清理 `Build/.../AcpiTables` 与 `FV/Ffs/*` 缓存，并核对 `FVMAIN` 字节数 |
| 4 | 插上扩展坞 + U 盘 + 鼠标后仍显示 `Failed to Find an Operating System!`，且**鼠标灯不亮**；翻面 180° 无效 | **`z_7.10s.png` 实机高清日志抓到根因**：`UsbConfigDxe.efi` 打印 `UsbConfigLibOpenProtocols: PMI version (0x20)` → **`UsbConfigInit, not start on port: 0, mode 0`** 与 **`not start on port: 1, mode 0`**（两个 USB 控制器均未被启动，未切入 Host/DFP 也未拉起 VBUS） | 下轮优先通过 `gQcomUsbConfigProtocolGuid` / `UsbConfigInit` 强制启动 Host 模式（或给扩展坞接 PD 供电确认 CC 检测是否仍返回 `mode 0`）；并保留**内部 UFS 直接引导 WinPE ESP** 备选路线 |

## 三、当前设备与工作区状态（交接快照）

- **平板 `recovery_a` 当前刷入镜像**：`tb371fc-uefi-rel-v7-minacpi-recovery.img` 之后为抓 USB 日志已刷回 **`tb371fc-uefi-debug-v7-recovery.img`**（`COM5`，`getsha256digest` 已核对 `BB25B2987B2ED36B8BAEFE974E12EDA89724AA645DCE867F68851CBA8660D769`）。
- **WSL2 子系统盘**：本轮末尾处于未连接状态（`E:\WSL\Ubuntu-22.04\ext4.vhdx` 离线）。
- **USB 日志录屏（已破案）**：高清横屏录屏 `media_1797695646358_1971071c.mp4`（`13.63s`）以原生分辨率抽帧后（`GetThumbnailAsync($ts, 0, 0, ...)`），`z_7.10s.png` 清晰记录全部 USB 驱动加载正常（`UsbPwrCtrlDxe`、`QcomChargerDxeLA` `BATT_ID_2 = 99682`、`XhciPciEmulation`、`XhciDxe`、`UsbBusDxe`、`UsbKbDxe`、`UsbMassStorageDxe`），但 `UsbConfigDxe.efi` 输出：
  - `UsbConfigLibOpenProtocols: PMI version (0x20)`
  - `23, UsbConfigInit: UsbConfigInit, not start on port: 0, mode 0`
  - `23, UsbConfigInit: UsbConfigInit, not start on port: 1, mode 0`
  - （附注：`SPSSDxe` 报 `Load Error` 后被跳过，非致命。）

## 四、下次会话精确接续步骤

1. **先确认 U 盘状态**：在电脑核实 `WINPE_BOOT` 是否已完成 `install*.swm` 切分，并确认已运行 `patch_winpe_idx2.ps1`（将 `winpeshl.ini` → `startnet.cmd` 注入 `boot.wim` 索引 2）。
2. **定位 USB Host / VBUS**：
   - 如扩展坞有 **PD 供电口**，先插充电器测试鼠标是否亮灯；
   - 若仍不亮，**横屏**拍摄当前 `debug-v7` 中 `UsbPwrCtrlDxe` / `QcomChargerDxe` / `XhciDxe` / `UsbConfigDxe` / `UsbInitDxe` 打印行（关注 `DFP`/`UFP` 与 `Vbus`/`GetTypeCPortStatus` 报错），或用 `ffmpeg` 正确旋转/裁剪已上传的录屏视频读取。
3. **两条并行推进选项**：
   - **路径 A**：修通 UEFI `USB Host` / 换带供电扩展坞，从 `USB Storage` 自动引导 ARM64 WinPE，读取 U 盘 `\logs\` 中的只读报告；
   - **路径 B**：若 `TB371FC` 在 UEFI 下暂不具备 `USB Host`，改走 `Internal Storage` 路线（在单独评审 GPT 与备份方案后，利用内部 UFS 测试极简 WinPE ESP，绕开 UEFI USB Host）。
4. **注意**：后续若重新编译 `rel-v7-minacpi` 或 `debug-v7-minacpi`，先插回 Ubuntu 移动硬盘，并注意 `tb371fc/DSDT.aml` 当前已切换为 `9707f` 极简版（原表在 `DSDT.aml.pipa-bak`）。
