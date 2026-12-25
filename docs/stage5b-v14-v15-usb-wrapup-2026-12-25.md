# 阶段 5B-2C 收尾：v14 取证闭环、`RoleSwitchMode=1` 对照与 v15 UEFI USB Host 踩坑记录（2026-12-25）

2026-12-25 · [返回首页](../README.md) · [v14 首测记录](stage5b-v14-usb-nopep-2026-12-23.md) · [v13 PEP 排查](stage5b-v13-pep-debug-2026-12-21.md)

> **项目状态：已暂停推进。** 本文沉淀 2026-12-25 当日完成的 v14 全量取证、单变量对照实验、路线 A/B 底细调研、v15/v15b UEFI `UsbConfigDxe` 实测踩坑，以及后续随时恢复桌面或重启推进的精确交接状态。

---

## 1. v14 只读取证闭环（鼠标无反应的精确根因）

通过专用只读导出 WinPE（`out/tb371fc-ufs-esp-v14-export.img`，配合 `v12-nours`，对 `C:` 全程零写入）回读并校验全部 16 份日志、事件日志及离线注册表（解包至本地 `D:\Dev\TB371FC_UEFI\scratch\v14_evidence\`），同时完整备份了 v14 首启后的 Windows ESP（`flash_v14_usb/windows_esp_after_v14boot1.img`）。

### 已证实的硬件与驱动状态（`qcpep Start = 4`）

| 实例 ID | 驱动 / 扩展 INF | 服务 | Kernel-PnP Event 410 | 状态 |
| --- | --- | --- | --- | --- |
| `ACPI\QCOM250B\0` | `oem2.inf` (`qcscm8250.inf`) | `qcscm` | 已启动 | ✅ 正常 |
| `ACPI\QCOM250C\1` | `oem4.inf` (`qcspmi8250.inf`) | `qcspmi` | 已启动 | ✅ 正常 |
| `ACPI\QCOM250D\0` | `oem3.inf` (`qcgpio8250.inf`) | `qcgpio` | 已启动 | ✅ 正常 |
| `ACPI\QCOM2597\0` | `urssynopsys.inf` + 扩展 `oem20.inf` (`qcursext.inf`) | `UrsSynopsys` | 已启动 | ✅ 正常 |

- 全系统唯一问题设备仍是无关的 `ACPI\SSDE\2&daba3ff&0`（Code 28），高通与 USB 父设备 **0 报错**。
- `oem17.inf`（`QcXhciFilter8250.inf`，匹配 `URS\QCOM2597&HOST`）已就绪在 DriverStore 中。
- **鼠标无反应的精确根因（Layer 2 — 角色切换模式）**：
  - 扩展 INF `oem20.inf`（`qcursext.inf`）匹配 `ACPI\QCOMFFE1` 后，在 `ControlSet001\Enum\ACPI\QCOM2597\0\Device Parameters` 写入了 **`RoleSwitchMode = 0x3`**（外部 Type-C UCM/PD 动态切换模式）。
  - 当前 DSDT 尚未启用 PM8150B Type-C 控制器（`UCP0`），`UrsSynopsys` 无限期等待外部角色事件，导致离线注册表中 `Enum\URS`、`Enum\USB`、`Enum\USBXHCI`、`Enum\HID` **全部为空**（零子设备枚举）。

---

## 2. 控制变量 A/B 实验：`RoleSwitchMode: 3 → 1`

通过离线 WinPE 镜像（`out/tb371fc-ufs-esp-v14-forcehost.img`）将 `ControlSet001\Enum\ACPI\QCOM2597\0\Device Parameters\RoleSwitchMode` 改为 **`0x1`（强制 Host 模式）**，保持 `qcpep Start = 0x4`，预埋在线诊断脚本 `C:\TB371FC\v14check_host.cmd`（`RunOnce`），并确认通过 `diskpart remove letter=C` 干净卸载刷盘。随后恢复 `v14-usb-nopep` 与 Windows ESP（双向 SHA-256 一致）重启实测。

- **实测结果**：**仅修改这 1 个 DWORD**，同一版 `v14-usb-nopep` 立刻从“正常进桌面”变为**“卡在 Project Silicium 转圈页面并循环重启”**。
- **闭环结论**：与[阶段 4](stage4-winpe-usb-2026-12-19.md) WinPE 启用 `URS0` 时的卡转圈重启**完全同源**：
  - `RoleSwitchMode = 1` 触发 `UrsSynopsys` 在启动阶段立即拉起 `URS\QCOM2597&HOST` → `USBXHCI`（及 `QcXhciFilter8250.sys`）；
  - 但此时 **`0x0A600000`（DWC3/xHCI）的 `USB3_GDSC` 电源域与 GCC 时钟均未开启**（UEFI `UsbConfigDxe` 默认未启动 Port 0，且 Windows 侧 `qcpep` 保持禁用），驱动访问未上电/未开时钟的 MMIO 触发 ARM64 总线挂死与看门狗重启。

---

## 3. 双路线实机底细调研

### 路线 B：`qcpep8250.sys` `0x101`（高成本深坑）
- 扫描已有转储 `040124-36312-01.dmp`（573 KB）：`qcpep8250.sys` 基址范围仅在已加载模块表命中 3 处（基址/入口/末址），主蓝屏核栈无返回帧，证实 CPU #4（`KryoGold0`）是在内核早期硬件访问中直接锁死。
- 对照同为 SM8250-AC 的 `woa-pipa` 社区实践：零售版 SM8250-AC 平板固件与高通 MTP 参考板在 **LMh/OSM 寄存器总线、GLINK `rpm_requests`、Command-DB 电源轨** 上存在底层差异，`qcpep8250.sys` 即使在具备在线内核调试的情况下仍是长期阻塞项；且 `qcpep.wd8250.inf` 附带的 `PPMSettings-8250Profiles.wd.ppkg` 会导致不可恢复的 `CRITICAL_PROCESS_DIED`。
- 本机 `DSDT_v13b_pepmin.dsl` 的 `PEPH` 已正确使用 `DEV_2519`，但 `qcpep.wd8250.inf` `LDCV` 表仍缺 `0x01E1`、`PEP0.INTR` 仍沿用 `0x86000000`。在没有 USB 网卡 / KDNET 在线调试前硬攻 `qcpep` 投入产出比极低。

### 路线 A：UEFI `UsbConfigDxe` 强制 Host + 保活时钟/VBUS
对本机原厂 `Binaries/tb371fc/QcomPkg/Drivers/UsbConfigDxe/UsbConfigDxe.efi`（94,208 B）与 `UsbInitDxe.efi`（32,768 B）做 ARM64 反汇编，查明内部机制：
1. `UsbConfigDxe.efi` 在 `0x4370..0x43dc` 调用 `gRT->GetVariable(L"UsbConfigPrimaryPort", gQcomTokenSpaceGuid, NULL, &1, &mode)`（其中 `gQcomTokenSpaceGuid` = `882f8c2b-9646-435f-8de5-f208ff80c1bd`）；变量缺失时回退静态默认表 **`0x15358` = `[3, 3]`**（Dual-Role，不主动启动 Port 0）。
2. `UsbConfigDxe.efi` 自身无 `ExitBootServices` 关断回调；`UsbInitDxe.efi`（`0x17fc..0x1828`）通过 `CreateEventEx` 注册 `UsbInitExitBootService` → `UsbInitStopController`。
3. `UsbStartController`（`0x4ed8..0x525c`）真实分支：`cmp w8, #4; b.ne 0x50b0` —— **`mode = 1`（`*ModeType = 8`, `mode_enum = 1`）对应 Host Client Handle（主机模式）**，`mode = 2`（`*ModeType = 16`, `mode_enum = 4`）对应 Peripheral Client Handle（从设备模式）。

---

## 4. v15 / v15b 实测与全量踩坑清单

| 编号 | 现象 / 问题 | 根因 | 教训 / 规避规范 |
| --- | --- | --- | --- |
| 1 | `v14` 导出脚本 `mountvol S: /p` 报“参数错误” | WinPE 下对内置 ESP 分区盘符执行 `mountvol /p` 易触发参数错误 | 统一改用 `diskpart` `select volume <X>` → `remove letter=<X>`，在 `v14-export` 与 `v14-forcehost` 中均 100% 干净刷盘卸载 |
| 2 | `step5_flash_v15_usbhost.ps1` 首轮 `QSaharaServer` 15 秒超时 | 脚本先用 `fh_loader` 探测了处于 Sahara 模式的 `COM5`，发出的 Firehose XML 污染了 Sahara 状态机 | 刚进入 9008 时必须**先执行干净的 `QSaharaServer` 握手**，不要先用 `fh_loader` 盲探 |
| 3 | 反汇编 `UsbStartController` 时一度把 `mode = 1` 和 `mode = 2` 判反，多编刷了一轮 `v15b` | 扫读 `0x4ed8: cmp w8, #4` 时忽略了下一条是 `b.ne 0x50b0`（跳转到 Host Handle）而非 `b.eq` | 涉及二进制跳转分支判定时，必须把 `cmp` 与紧随的条件跳转指令（`b.eq` vs `b.ne`）连同目标地址一起完整打印复核 |
| 4 | `v15-usbhost-nopep`（`mode = 1` 真 Host + 摘除 `UsbInitDxe`）与 `v15b-usbhost-real`（`mode = 2`）刷入后，**USB 口均无 5V 供电且仍卡在 Project Silicium 界面** | 在 `RELEASE` 静默构型下看不到 UEFI 实时输出，无法区分是 `UsbConfigInit` 在 `0x4540..0x45d0`（`ChargerEx` 检查）跳过了启动、`UsbStartController` 内部 `EnableVbus`/`IOMMU` 报错，还是 Windows 侧 `QcXhciFilter8250.sys` 卡死 | **严禁在 `RELEASE` 静默构型下盲调 UEFI 驱动！** 任何 UEFI DXE 行为验证（尤其是 USB/VBUS/时钟）必须先用 `DEBUG` 构型把屏幕实时日志打出来，1 轮定位后再切 `RELEASE` |

---

## 5. 本地产物与设备暂停状态索引

### 本地构建与备份索引（位于 `D:\Dev\TB371FC_UEFI\`）

| 路径 | SHA-256 | 说明 |
| --- | --- | --- |
| `out/tb371fc-ufs-esp-v14-export.img` | `E2CBBDD29A0F6E804AD47981B000833C28B87BA60C68E708CC1BFE87EF8F775B` | v14 只读取证 WinPE ESP |
| `flash_v14_usb/windows_esp_after_v14boot1.img` | `F0F1742D42352E669F4A8795EEB7C65C2CC588799B18C3B85EA09E36C296DC17` | v14 首启后的完整 Windows 11 ESP 备份 |
| `out/tb371fc-ufs-esp-v14-forcehost.img` | `C0F6E8D80559ED078F87253877E32CFE8FE273809C90A2BB176EC7A303139B19` | 离线写入 `RoleSwitchMode=1` + `v14check_host.cmd` 的 WinPE ESP |
| `out/tb371fc-uefi-rel-v15-usbhost-nopep-recovery.img` | `65A461C85FD32C80AEEBEB570CE59FCFFC4473A33683C37CD6B84432F58FF25A` | `UsbConfigDxe` `0x15358=1`（Host）+ 禁用 `UsbInitDxe` + `v14` DSDT（RELEASE） |
| `out/tb371fc-uefi-rel-v15b-usbhost-real-recovery.img` | `A0997DE640BE97AEDE5D8DA4E4C765B3DD472E273A7E12CD582E49A71D43E46B` | `UsbConfigDxe` `0x15358=2` + 禁用 `UsbInitDxe` + `v14` DSDT（RELEASE） |

### 暂停时平板当前分区状态与快速恢复路径

- **当前板载状态**：`recovery_a` = `v15b-usbhost-real`；`esp` = Windows 11 引导；`win`（`C:`）= Windows 11 Pro（`qcpep Start = 4`、`RoleSwitchMode = 1`）。LUN 0 前 14 个原厂分区（`ssd`..`rawdump`）、`D:` 及 LUN 1–5 全程未触碰。
- **若需快速恢复可正常进桌面的 Windows 11**：进入 9008 后仅将已双启通关的 `out/tb371fc-uefi-rel-v13a-nopep-recovery.img`（`12ADB3A6...04F774C`，不含 `URS0`）刷回 `recovery_a` 即可直接进桌面。
- **若日后重启 USB Host 攻关**：先编译 **`DEBUG` 构型**的 `v15-debug-usbhost`（`0x15358 = 1` + 禁用 `UsbInitDxe`）查看 `UsbConfigDxe` / `UsbPwrCtrlDxe` / `XhciDxe` 屏幕日志；若 UEFI 侧正常而 Windows 仍卡转圈，再离线禁用 `QcXhciFilter` 下层筛选以排除 PEP 依赖。
- **若需还原原厂 Android（ZUI 16）**：LUN 0 原始主备 GPT 完整备份位于 `D:\Dev\TB371FC_UEFI\backup_lun0_gpt_2026-12-20\`。
