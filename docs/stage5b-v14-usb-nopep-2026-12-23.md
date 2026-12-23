# 阶段 5B-2C · TB371FC 恢复 Windows 引导与 v14 USB 首测

2026-12-23 · [首页](../README.md) · [上轮 PEP 蓝屏与转储](stage5b-v13-pep-debug-2026-12-21.md#dump-evidence) · [下一轮取证与验收](#next)

**v14 首启进入桌面，目前能确认 USB 角色切换父设备已枚举。** `recovery_a` 已刷入 `v14-usb-nopep`，内置 ESP 已恢复 Windows 11 引导。`qcpep` 保持禁用，Windows 已识别 `ACPI\QCOM2597\0`。实测鼠标无反应。尚未确认父设备启动状态、Host 子设备、xHCI、根集线器及端口供电，也没有第二次冷启动结果。

**下一步先取回平板上的 `C:\TB371FC\logs\usb-v14-30418.txt`。** 保留当前固件和 Windows 引导作对照，先定位设备树在哪一层中断，再决定是否需要改 ACPI、驱动或供电初始化。

## 1. 桌面照片能证明什么

| 照片中的证据 | 可以确认 | 仍需核实 |
| --- | --- | --- |
| Windows 桌面和 `TB371FC USB status` 窗口 | 本次 Windows 启动、登录及一次性诊断脚本已执行 | 后续冷启动能否重复成功 |
| `Services\qcpep` 下 `Start REG_DWORD 0x4` | 本次运行系统的当前控制集禁用了 `qcpep` | USB 所需时钟、PHY 和电源是否已初始化 |
| `ACPI\QCOM2597\0`、`urssynopsys.inf`、`UrsSynopsys`，兼容 ID 含 `QCOMFFE1` | 父设备已枚举，有驱动和服务关联 | 父设备是否成功启动、问题码、扩展 INF 是否应用、当前角色 |
| 实测鼠标无反应 | 本轮鼠标输入未通过 | 供电、枚举、HID 输入分别在哪一步失败 |

`scratch/v14_usb/v14check.cmd` 由 `RunOnce` 在登录后启动，约 8 秒后采集已连接设备的 ID、服务及问题设备列表。屏幕只显示 `findstr` 命中的行，设备状态和问题码容易被过滤，采样也可能早于插入鼠标。后方 `v13-pep Live PnP` 是旧脚本标题，不能据此判断固件版本。再次开机也不能指望自动重跑本次采集。

## 2. 改动与中断号的依据

从连续两次进桌面的 `v13a-nopep` 起步。保留 `SCM0`、`SPMI`、`GIO0` 和原 UFS 配置，继续排除 `PEP0` 与 `ABD`。`URS0` 的 `_STA` 从 `Zero` 改为 `0x0F`，`_HID` 从 `QCOM0497` 改为 `QCOM2597`，`_CID` 使用 `{"PNP0CA1", "QCOMFFE1"}`。

**同为 SM8250-AC，直接照抄 `pipa` 会把第二路中断改错。** 按[实机采集](adb-2026-12-18.md)的 `dtb_idx=0`、`dtbo_idx=2`，取 ZUI 16.0.474 的 `boot.img` 主 DTB 0 和 `dtbo.img` 第 2 号覆盖层，用 `fdtoverlay` 合并后以 `dtc` 反编译。`scratch/v14_usb/live.dts` 是离线合并结果，未采集引导器运行时修改后的 FDT。

核对 `/soc/ssusb@a600000`、`dwc3@a600000` 与 `qcom,pdc-ranges`。直接接 GIC 的 SPI 编号加 `0x20` 得到 GSI。本机这三路 PDC 引脚落在 `<0x00 0x1E0 0x5E>` 范围，先按 `0x1E0 + 引脚号` 得到 SPI，再加 `0x20`。按名称匹配后，按 `URS0.USB0._CRS` 的资源顺序排列。

| 资源 | 本机来源 | v13a 旧模板 | pipa 候选 | v14 实装 | 触发 |
| --- | --- | --- | --- | --- | --- |
| DWC3 | SPI `0x85` | `0xA5` | `0xA5` | `0xA5` | 电平 |
| `pwr_event_irq` | SPI `0x82` | `0xA2` | `0xA3` | **`0xA2`** | 电平 |
| `ss_phy_irq` | PDC 17 | `0xE4` | `0x211` | `0x211` | 电平 |
| `dm_hs_phy_irq` | PDC 15 | `0xE2` | `0x20F` | `0x20F` | 边沿 |
| `dp_hs_phy_irq` | PDC 14 | `0xE1` | `0x20E` | `0x20E` | 边沿 |

`UFN0` 保留 `0xA5 / 0xA2`。表中数值说明固件如何生成，尚需用 Windows 资源分配与插拔事件验证驱动对顺序和中断的使用。另有一处待查差异，`URS0` 的 `Memory32Fixed` 长度沿用 `0x000FFFFF`，原厂 DT 长度为 `0x00100000`，基址均为 `0x0A600000`。本轮未改长度，尚无证据表明该差异会导致鼠标失效。

**构建复核。** 重编的基线 AML（5627 字节）与已知可启动镜像中的表一致。v14 AML 为 5641 字节，校验和为零。两版 iASL 均为 0 errors、21 warnings、16 remarks。WSL 中用 `scripts/build_v14_usb_nopep.py` 构建 RELEASE，检查最终 100 MiB 包的 AVB 结构，解压后确认目标 DSDT 仅命中一次。构建结束会恢复工作树原有 DSL/AML，追溯版本应查归档表及最终镜像。

## 3. 分阶段刷写与容易误判的报错

起点为 `v12-nours` 和导出转储的 WinPE。核对 LUN 0 主备 GPT 与 CRC，扇区大小 4096 字节。本机 `recovery_a` 起始 LBA 3154440，长度 25600 扇区。第 15 分区 ESP 起始 LBA 3308072，长度 262144 扇区。第 16 分区 `win` 起始 LBA 3570216。这里只记录当次布局，复测前须重新核对。全程未重分区，未整分区重写 `win`。

1. **先恢复引导。** 保留 `v12-nours`，仅写入 1 GiB 临时 WinPE ESP，回读摘要一致后启动。`startnet.cmd` 核对离线 SYSTEM 的 `Select\Current` 与 `Default`，将两者指向的控制集里 `qcpep\Start` 设为 4 并回查，写入一次性诊断任务，再用 `bcdboot` 重建 Windows 引导。屏幕显示默认项 `device` 与 `osdevice` 均为 `partition=C:`，路径为 `\Windows\system32\winload.efi`，`testsigning=Yes`。
2. **在刷盘报错处停下。** 第 5 步 `mountvol S: /p` 返回“参数错误”，出现 `[FAIL] flush ESP`。失败分支又调用一次，故出现两次报错。脚本在 BCD 检查通过后已清除 `SAVED`，这次失败没有自动恢复 WinPE BCD。屏幕能枚举正确引导项，仍需要独立确认落盘内容。
3. **回到 9008，只读核对。** 回读完整 ESP 到 `flash_v14_usb/windows_esp.img`，与设备摘要一致。只读检查 FAT、BCD 及两个 ARM64 EFI 文件。主机 `RegLoadAppKeyW` 返回 1009，初版检查又强制要求 `TreatAsSystem`。改用 `verify_windows_store.py` 离线解析，核对 hive 头校验和、序号 `16/16`、`System=1`、默认加载项在菜单内、两个设备元素均指向本机磁盘和 `win` 分区、`winload.efi` 路径及 `bootaa64.efi`、`bootmgfw.efi` 架构。此次 `TreatAsSystem` 缺失，最终实机仍能启动。后续脚本应分开报告 BCD 验证、卸载结果和持久化验证。
4. **再单独刷固件。** 网络中断后重新探测设备、复核分区及摘要，仅写 `recovery_a`。Firehose 输出过 `ERROR: Trying to free an already freed buffer 0`，也出现 `All Finished`。写后即时校验和独立重连复核均匹配目标镜像，ESP 摘要未变，GPT 核对通过，随后重启进入桌面。其他轮次遇到类似报错仍须逐项核对，不能只看结束语或退出码。

另一次中断发生在写入前的 PowerShell 日志解析。位置参数让 `INFO:` 被当作驱动器名，后续使用 `Select-String -LiteralPath trace_pre_stage.txt -SimpleMatch -Pattern 'INFO: Digest'` 明确区分文件和模式。

<a id="next"></a>

## 4. 下一轮先取证，再按设备层级推进

### 第一步 · 保存本次 Windows 证据

- 优先取回 `C:\TB371FC\logs\usb-v14-30418.txt` 和同目录相关报告，同时保存已安装 Windows 的 `Windows\INF\setupapi.dev.log`、`System.evtx` 及已有的 Kernel-PnP、USB 事件。记录平板系统时间和本次启动区间，避免混入 v13 历史故障。报告尚未读回电脑。
- 若无输入，优先考虑可用的只读离线提取路径。若需借助 9008 切换 WinPE，先回读并校验**当前** Windows ESP，另备专用日志导出环境，配套 `v12-nours`。从离线 Windows 卷复制文件，按 `SYSTEM\Select\Current` 定位有效控制集。WinPE 自身的 PnP 枚举不能代表 v14 下的 Windows。完成后恢复并校验 Windows ESP 与 v14 再做在线测试。
- 旧 `v14-stage` 会写注册表并重建引导，不适合只取日志。[阶段 4](stage4-winpe-usb-2026-12-19.md) 曾在启用 `URS0` 时卡住，WinPE 诊断继续用 `v12-nours`。若 Windows 启动回归，先保留日志与转储，再以 `v13a-nopep` 配 Windows ESP 对照。维持 `qcpep Start=4`，不动 GPT。

### 第二步 · 补齐在线状态

在**平板 Windows 11** 上采集。无输入时可在下轮安排一次性脚本，分别保存未接外设、接入后、拔出后的完整输出及时间。按目标系统 `pnputil /?` 支持的选项分次采集。以下为待执行的只读查询，找到实际子设备实例 ID 后再逐个查关系和驱动栈。

```bat
pnputil /enum-devices /instanceid "ACPI\QCOM2597\0" /relations /services
pnputil /enum-devices /instanceid "ACPI\QCOM2597\0" /stack /drivers
pnputil /enum-devices /instanceid "ACPI\QCOM2597\0" /properties /resources
pnputil /enum-devices /connected /deviceids /services
pnputil /enum-devices /problem
reg query "HKLM\SYSTEM\CurrentControlSet\Enum\ACPI\QCOM2597\0\Device Parameters" /v RoleSwitchMode
```

在 `scratch/drivers_5b2/` 核对到三项匹配关系。驱动包入库只说明可供匹配，安装记录、当前设备配置和实际驱动栈要分别核实。

| 本地 INF | 匹配 ID | 需要核对的实机证据 |
| --- | --- | --- |
| `19_USB_UrsExt/qcursext.inf` | `ACPI\QCOMFFE1` | `.HW` 节声明写入 `RoleSwitchMode=3`。查 SetupAPI 安装段和实例参数，不能凭兼容 ID 或数值认定已处于 Host |
| `16_USB_XhciFilter/QcXhciFilter8250.inf` | `URS\QCOM2597&HOST` | Host 子设备、`QcXhciFilter` 下层筛选驱动、xHCI 状态 |
| `18_USB_FnFilter/QcUsbFnSsFilter8250.inf` | `URS\QCOM2597&FUNCTION` | Function 子设备及 `QcUsbFnSSFilter`，对比插拔前后角色变化 |

### 第三步 · 按第一处异常选择实验

| 观察结果 | 下一步 |
| --- | --- |
| 父设备未启动或有问题码 | 先记下完整问题码、状态和事件，查驱动选择、资源分配、MMIO 长度与中断顺序。先不改角色配置 |
| 父设备正常，接入 OTG 后只有 Function 或无 Host 子设备 | 查扩展 INF 应用记录、角色配置、Type-C CC 接入检测及角色切换事件。对照直连与扩展坞 |
| Host 子设备出现，xHCI 未启动或无根集线器 | 查 Host 子设备问题码、筛选驱动栈、控制器资源，再核对时钟、复位和 PHY 初始化 |
| xHCI 和根集线器正常，插入后无鼠标 VID/PID | 用已验证的直连 OTG 和低功耗有线鼠标复测，记录端口事件，有条件时测 VBUS。鼠标灯不能代替电压测量 |
| 已有鼠标 VID/PID，仍无输入 | 追踪 HID 子设备、鼠标类驱动和问题码，分别验证移动、按键与重插 |

### 验收记录

每轮只改变一个条件。先固定同一只已知正常的鼠标和直连 OTG，比较开机前接入与桌面后热插拔。再保持接入时机不变，换回原无独立供电口的扩展坞。缺失的观测填“未测”，不要推定为失败或成功。

| 检查项 | 本次结果 | 通过条件 |
| --- | --- | --- |
| Windows 稳定性 | 首次进入桌面 | 同版连续两次冷启动进入桌面，确认 `qcpep=4`，无新 `0x101` 或卡转圈 |
| Host 链路 | 仅确认父设备与服务关联 | 父设备、Host 子设备、xHCI、根集线器均已启动，无相关问题码 |
| 外设输入 | 鼠标无反应 | 可见目标 VID/PID 和 HID，移动、点击及拔插恢复均有效。键盘、网卡另记结果 |

## 5. 本地复核索引

工作目录为 `D:\Dev\TB371FC_UEFI\`。镜像、照片、原始日志和注册表仅留本地。`windows_esp.img` 是 **v14 首启前**的 Windows 引导备份，系统运行后 ESP 内容可能变化。临时 WinPE 镜像与这份备份用途不同。

| 路径 | SHA-256 |
| --- | --- |
| `scratch/v14_usb/DSDT_v14_usb_nopep.aml` | `2FB2A6554F824D59A2A72BE4EBC7426900B05CC5542C2AFD5C4387CC1846383F` |
| `out/tb371fc-uefi-rel-v14-usb-nopep-recovery.img` | `D7918776BEBB5F01BBCFCF8AB8255BEE736A36E32E8F62B1B1367416EE7EDF32` |
| `out/tb371fc-ufs-esp-v14-stage.img` | `DB73AE0F611194D223A421C79A7F0836AE61ABEE9DC9EB33FB6529ECC85A175F` |
| `flash_v14_usb/windows_esp.img` | `E8C72A83FF4FFC439DD69A62FEA843251872A474F423DAD2793F6FA788205E08` |

构建与诊断脚本见 `scratch/v14_usb/` 下的 `split.py`、`DSDT_v14_usb_nopep.dsl`、`build_stage.sh`、`startnet.cmd` 和 `v14check.cmd`。刷写记录见 `flash_v14_usb/` 下的 `trace_stage.txt`、`trace_read_windows.txt`、`trace_v14_program.txt`、`trace_v14_verify.txt` 和 `trace_v14_reset.txt`。
