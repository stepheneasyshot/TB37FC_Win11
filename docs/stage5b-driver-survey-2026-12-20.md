# 阶段 5B 调研记录：SM8250-AC 驱动物料、HID 对齐与分步推进方案（2026-12-20）

本页沉淀阶段 5A 通关（[stage5a-win11-desktop-2026-12-20.md](stage5a-win11-desktop-2026-12-20.md)）后的**阶段 5B 驱动集成前置调研**：可用开源物料索引、本地已完成准备的脚本与索引、实测发现的关键避坑点，以及下次接续的最小增量执行路线。

## 一、可用物料与本地仓库索引

> **访问提示**：宿主机直连 `github.com:443` 易超时，本机存在系统代理（`localhost:15236`）。使用 `git -c http.proxy=http://127.0.0.1:15236 -c https.proxy=http://127.0.0.1:15236` 并搭配 `--depth 1 --filter=blob:none --no-checkout` 可在数秒内完成索引拉取（勿修改全局 git 配置，勿盲目全量克隆大体积二进制仓库）。

| 仓库 | 本地路径（`D:\Dev\TB371FC_UEFI\drivers_ref\`） | 固定提交 | 文件数 | 调研结论与用途 |
|---|---|---|---:|---|
| [WOA-Project/windows_silicon_qcom_kona](https://github.com/WOA-Project/windows_silicon_qcom_kona) | `windows_silicon_qcom_kona/` | `22221a0` | 873 | **主力硅片驱动来源**（含完整 SM8250 `QCOM25xx` 系列 INF：PEP、SCM、GPIO、SPMI、I2C、SPI、PMIC、USB、PCIe、SMMU/IOMMU、Adreno 650 DXKM） |
| [lgs3137/windows_oem_xiaomi_elish](https://github.com/lgs3137/windows_oem_xiaomi_elish) | `windows_oem_xiaomi_elish/` | `f5c2f47` | 1051 | **参考依赖加载顺序**（`Platform/Kona/01_SCM`..`16_ResetProtection` 清晰编号）；**严禁盲拷小米板级外设包** |
| [NikkaGames/QualcommPEP](https://github.com/NikkaGames/QualcommPEP) | `QualcommPEP/` | `164141a` | 446 | **暂不采用**：README 明确 `sm8250` 分支目前为**空**（仅 `sm8845` 活跃） |
| `sjkxciuciu/WOA-AT-ELISH` | 未拉取（仅 `ls-remote` 可达） | `ba8a747` | — | 后续 GPU / WDDM / Mesa 协作参考 |
| `nishant713/woa-pipa-v2`、`zhishixuebao-0791/K40_Win11` | 未拉取（直连超时，未走代理重试） | — | — | 后续需要对照 `pipa` / `alioth` 调试笔记时再经代理拉取 |

### 本地已就绪的阶段 5B 脚本

- `D:\Dev\TB371FC_UEFI\scratch\ufs-pe\startnet_5blog.cmd`：只读体检脚本（无 `more` 阻塞，自动查找 `WIN11` 分区并打印 `C:\TB371FC\logs\extend.log`、`diskpart list volume`、`setup.log`、`pnp_problem.txt` 前 20 行）。
- `D:\Dev\TB371FC_UEFI\scripts\build_esp_5blog.sh`：构建 1 GiB 只读诊断 `esp` 镜像 `tb371fc-ufs-esp-5blog.img`（尚未执行构建/刷写）。

### `windows_silicon_qcom_kona` 核心硅片 INF 清单（按层级）

- **基础平台与电源**：
  - `Drivers/SOC/System/SCM/qcscm8250.inf`
  - `Drivers/SOC/GPIO/qcgpio8250.inf`
  - `Drivers/SOC/SPMI/qcspmi8250.inf`
  - `Drivers/SOC/ACPI/qcabd.inf`
  - `Drivers/SOC/System/BusAccessModule/qckmbam8250.inf`
  - `Drivers/SOC/System/CacheController/qcsyscache8250.inf`
  - `Drivers/SOC/Buses/GLINK/qcglink8250.inf`
  - `Drivers/SOC/Buses/GPI/qcgpi8250.inf`
  - `Drivers/SOC/PowerManagement/qcpep.wd8250.inf`（与 `Extensions/PowerManagement/qcpepextension8250.inf`；注意区分 `.wd` 桌面版与 `.wp`）
  - `Drivers/SOC/IOMMU/qciommu8250.inf`、`Drivers/SOC/SMMU/qcsmmu8250.inf`
- **串行总线**：
  - `Drivers/SOC/I2C/qci2c8250.inf`、`Drivers/SOC/SPI/qcspi8250.inf`、`Drivers/SOC/UART/qcuart8250.inf`
- **PMIC**：
  - `Drivers/SOC/PMIC/Core/qcpmic8250.inf`、`Extension/qcpmicext8250.inf`、`Apps/qcpmicapps8250.inf`、`GPIO/qcpmicgpio8250.inf`、`ExternalIC/qcpmicEIC8250.inf`、`GLINK/QcPmicGlink8250.inf`、`TypeCController/qcpmictcc8250.inf`
- **USB**：
  - `Drivers/USBHost/QcXhciFilter8250.inf`、`Extensions/USB/DualRoleExtension/qcursext.inf`
  - `Drivers/USB/TypeCPortManager/qcusbctcpm8250.inf`、`Drivers/USB/UCSI/qcusbcucsi8250.inf`
  - `Drivers/USBFn/SuperSpeedController/qcusbfn8250.inf`、`SuperSpeedFilter/QcUsbFnSsFilter8250.inf`
- **PCIe / 显示**：
  - `Drivers/SOC/PCIe/qcppx8250.inf`
  - `Drivers/Graphics/DXKM/qcdx8250.inf`（后期阶段，基础稳定后再接入）

参考 `windows_oem_xiaomi_elish` 的基础依赖顺序：`01_SCM` → `02_GPIO` → `03_SPMI` → `04_ACPI (qcabd)` → `05_BAM` → `06_GLINK` → `07_GPI` → `08_I2C` → `09_PMIC_Core` → `10_PMIC_Ext` → `11_PMIC_Apps` → `12_PMIC_GPIO` → `13_ADC` → `14_PMIC_TypeC` → `15_TypeCPortManager` → `16_RPEN`。

## 二、ACPI `_HID` 与板级硬件差异（关键避坑点）

对比当前 `tb371fc`、`pipa`、`alioth` 三份 `DSDT.dsl` 与 `windows_silicon_qcom_kona` 的 INF 后，确认以下**必须规避的坑位**：

| # | 避坑点 | 实测证据 | 处理规范 |
|---|---|---|---|
| 1 | **`QCOM05xx` 与 `QCOM25xx` 前缀不兼容** | 当前 `tb371fc` `DSDT.dsl` 仅含 `UFS0`（`QCOM24A5`）和禁用的 `URS0`（`QCOM0497`）；`pipa` `DSDT.dsl` 使用 **`QCOM05xx`**，而 `windows_silicon_qcom_kona` 与 `alioth` 均使用 **`QCOM25xx`** | 编写 `tb371fc` 增量 `DSDT.dsl` 时，必须逐项对齐选定驱动 INF 的真实 `_HID`，特别是 **`PEP0`（`QCOM2519`）与其 `PEPH` 表内设备 ID 需同步一致** |
| 2 | **`URS0` 硬件 ID 不匹配** | 当前 `tb371fc` 的 `URS0` 为 `QCOM0497`（来自 `9707f` 模板），而 `QcXhciFilter8250.inf` 匹配 **`URS\QCOM2597&HOST`**、`URS\QCOM2598&HOST`、`ACPI\QCOM25A6`、`ACPI\QCOM2575` | 恢复 `URS0` 前必须先备齐 PEP/时钟/USB 驱动依赖，并将 `_HID` 对齐到 `QCOM2597`（或对应 Host 模式 ID） |
| 3 | **切勿盲拷小米外设节点或驱动** | `pipa`/`elish` 的触控、背光、电量计、功放、Wi-Fi 校准均与 TB371FC 不同 | 严格以本机 [serial-buses.csv](data/adb-2026-12-18/serial-buses.csv) 与 [windows-bringup.md](windows-bringup.md) 为准逐项建模 |
| 4 | **`NikkaGames/QualcommPEP` 暂无 SM8250 实现** | `sm8250` 分支为空 | 直接使用 `windows_silicon_qcom_kona` 的 `qcpep.wd8250.inf` |
| 5 | **防止重现 `0x7B` / 挂死** | 阶段 4 已知未带时钟/PEP 驱动开启 `URS0` 会直接卡死；启用未经验证的 QUP/PEP 也可能引发启动崩溃 | 坚持**单层增量验证**，每次改动前保留可一键刷回的 `1 GiB` WinPE 救援 `esp`（约 `30 s`），绝不重刷 `32 GiB` 系统盘 |
| 6 | **全量克隆硅片仓库过慢** | 直接 `git clone --depth 1` 因含大量二进制超过 3 分钟未完 | 先 `--filter=blob:none --no-checkout` 拉索引，再按目录 `sparse-checkout` 仅检出所需驱动 |

### 已核对的 `windows_silicon_qcom_kona` INF `_HID` 对照表

| 模块 | `windows_silicon_qcom_kona` INF 匹配 ID | `pipa` `DSDT.dsl`（勿直接照搬） | `tb371fc` 现状 |
|---|---|---|---|
| `PEP0` / `TSENS` | `ACPI\QCOM2519`（及 `QCOM253B..2541`） | `QCOM0519` | 未声明 |
| `SCM0` | `ACPI\QCOM250B` | `QCOM050B` | 未声明 |
| `GIO0` | `ACPI\QCOM250D` | `QCOM050D` | 未声明 |
| `I2Cx` | `ACPI\QCOM2511` | `QCOM0511` | 未声明 |
| `SPIx` | `ACPI\QCOM250F` | `QCOM050F` | 未声明 |
| `URS0` / USB Host | `URS\QCOM2597&HOST` / `QCOM2598&HOST` / `ACPI\QCOM25A6` / `QCOM2575` | `QCOM0597` (`URS1`) | `QCOM0497`（`_STA=Zero`） |
| `qcursext` | `ACPI\QCOMFFE1` | — | 未声明 |
| `QPPX` (PCIe) | `ACPI\QCOM25A2` | `QCOM05A2` | 未声明 |

### TB371FC 独有板级外设对照（来自实机 [serial-buses.csv](data/adb-2026-12-18/serial-buses.csv)）

| 外设 | 总线 / MMIO | 地址 / 引脚 / 芯片 |
|---|---|---|
| 触控 | `SPI14` (`qupv3_se14_spi`) / `0x880000` | 天马 `NT36532`（`NVT-ts`），reset GPIO56，IRQ GPIO68 |
| 背光（双路） | `I2C5` (`0x994000`) + `I2C11` (`0xA8C000`) | 两颗 `KTZ8866`，地址均为 `0x11` |
| 电量计 | `I2C3` (`0x98C000`) | `MM8013`，地址 `0x55` |
| 充电 IC | `I2C16` (`0x888000`) | `SMB1396`，地址 `0x34` |
| 音频功放 | `I2C15` (`0x884000`) | 四颗 `TFA9894` / `tfa98xx`，地址 `0x34..0x37` |
| Type-C 音频开关 | `I2C19` (`0x894000`) | `FSA4480`，地址 `0x42` |
| USB Redriver | `I2C9` (`0xA84000`) / `I2C15` (`0x884000`) | `0x28` / `0x1C` |
| Wi-Fi | `PCIe0` / `0x1C00000` | `0000:01:00.0`（待后续核对 PCI ID 与校准文件） |

## 三、下次接续的执行步骤（阶段 5B 路线）

1. **5B-0 首启体检**：执行 `build_esp_5blog.sh` 构建 `tb371fc-ufs-esp-5blog.img`（`1 GiB`），刷入读取 `C:\TB371FC\logs\*`，核验 `C:` 是否已扩至 `103.47 GiB` 及 `pnp_problem.txt` 完整内容（之后用 `fixclean` 或单独 `bcdboot` 恢复直进 Win11）。
2. **5B-1 稀疏检出核心驱动**：经代理从 `windows_silicon_qcom_kona` 稀疏检出上述基础平台、总线、PMIC、USB 驱动目录（暂不拉 Camera/Cellular/Audio/Graphics）。
3. **5B-2 最小增量 ACPI + 离线注入**：基于 `QCOM25xx` 给 `tb371fc/Decompiled/DSDT.dsl` 增量补齐 `SCM0`、`GIO0`、`SPMI`、`PEP0`、`URS0`（对齐 `QCOM2597`），通过 WinPE 执行 `dism /Image:C:\ /Add-Driver` 离线注入对应驱动并验证能否稳进桌面且**解锁 USB Host 有线键鼠/扩展坞**。
4. **5B-3 板级外设逐项点亮**：触控 `NT36532`（`SPI14`）→ 双路 `KTZ8866` 背光 & `MM8013`/`SMB1396` 电池充电 → `PCIe0` Wi-Fi / 蓝牙 → `Adreno 650` GPU / `TFA9894` 音频 → 逐步回归深睡 `_LPI`。
