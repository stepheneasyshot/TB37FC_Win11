# 阶段 5B-0 与 5B-2A 记录：首启体检通关与 20 个 `QCOM25xx` 核心驱动静默入库（2026-12-21）

本页沉淀阶段 5B 前两步的实机成果、全量踩坑记录与镜像台账：
- **5B-0（PASSED）**：确认 `C:`（`WIN11` NTFS）已满容扩容至 `103 GB`（`103.47 GiB`），6 项 `setup.log` 启动策略全绿，仅 1 个占位设备 `ACPI\SSDE`（Code 28）。
- **5B-2A（PASSED）**：通过 `2020–2040` 自签名证书 + 在线 `pnputil`，**零弹窗、零点击**将来自 `WOA-Project/windows_silicon_qcom_kona` 的 **20 个 `QCOM25xx` 核心硅片 / PMIC / USB 驱动**全部静默安装入 Windows 11 Pro `DriverStore`（`oem1.inf`..`oem20.inf`，`EXIT=0`）。

## 一、5B-0 首启体检实证（`tb371fc-ufs-esp-5blog.img`）

- **`diskpart list volume`**：
  - 卷 0 `C:`（`WIN11`，NTFS）：**`103 GB` 正常**（`extend.log` 提示「盘区的大小小于最小值」证实容量已扩满）。
  - 卷 1（`TB371PE`，FAT32，已隐藏）：`1024 MB` 正常（`esp`）。
  - 卷 2 `D:`（FAT）：`395 MB` 正常（LUN 4 原厂分区，完整未动）。
- **`setup.log`**：6 条指令全部返回 **`操作成功完成。`**（`testsigning on`、`nointegritychecks on`、`ignoreallfailures`、`recoveryenabled no`、`EnableLUA=0`、`HiberbootEnabled=0`）。
- **`pnp_problem.txt`**：全系统仅剩 1 项未驱动设备 `ACPI\SSDE\2&daba3ff&0`（Code 28 / `CM_PROB_FAILED_INSTALL`），无存储/CPU/显示报错。

## 二、5B-2A 已入库的 20 个 `QCOM25xx` 核心驱动（`oem1.inf`..`oem20.inf`）

来源：`WOA-Project/windows_silicon_qcom_kona`（提交 `22221a0`，稀疏检出 37 个 INF / `14.34 MB` 后精选 20 个核心包 / `4.64 MB`，**已排除** `qcpep.wp8250`、`SMMU`/`IOMMU`/`CacheController`、`ufnserialcomposite` 及全部 Camera/Cellular/Audio/Graphics 大目录）。

| 序号目录 | INF 文件 | 匹配硬件 ID |
|---|---|---|
| `00_PEP_wd` | `qcpep.wd8250.inf`（含 `PPMSettings-8250Profiles.wd.ppkg`） | `ACPI\QCOM2519`（及 `TSENS`） |
| `01_SCM` | `qcscm8250.inf` | `ACPI\QCOM250B` |
| `02_GPIO` | `qcgpio8250.inf` | `ACPI\QCOM250D` |
| `03_SPMI` | `qcspmi8250.inf` | `ACPI\QCOM250C` |
| `04_ABD` | `qcabd.inf` | `ACPI\QCOM2527` |
| `05_BAM` | `qckmbam8250.inf` | `ACPI\QCOM250A` |
| `06_GLINK` | `qcglink8250.inf` | `ACPI\QCOM258D` |
| `07_GPI` | `qcgpi8250.inf` | `ACPI\QCOM2593` |
| `08_I2C` | `qci2c8250.inf` | `ACPI\QCOM2511` |
| `09_SPI` | `qcspi8250.inf` | `ACPI\QCOM250F` |
| `10_UART` | `qcuart8250.inf` | `ACPI\QCOM2518` |
| `11_PMIC_Core` | `qcpmic8250.inf` | `ACPI\QCOM252E` |
| `12_PMIC_Ext` | `qcpmicext8250.inf` | `ACPI\QCOM25CE` |
| `13_PMIC_Apps` | `qcpmicapps8250.inf` | `ACPI\QCOM252F` |
| `14_PMIC_GPIO` | `qcpmicgpio8250.inf` | `ACPI\QCOM2530` |
| `15_PEP_Ext` | `qcpepextension8250.inf` | `ACPI\VEN_QCOM&DEV_2519` |
| `16_USB_XhciFilter` | `QcXhciFilter8250.inf` | `URS\QCOM2597&HOST` / `QCOM2598&HOST` / `ACPI\QCOM25A6` / `QCOM2575` |
| `17_USB_Fn` | `qcusbfn8250.inf` | `URS\QCOM2598&FUNCTION` |
| `18_USB_FnFilter` | `QcUsbFnSsFilter8250.inf` | `URS\QCOM2597&FUNCTION` / `QCOM2598&FUNCTION` |
| `19_USB_UrsExt` | `qcursext.inf` | `ACPI\QCOMFFE1` |

> **关键核查**：`pipa` `DSDT.dsl` 的 `QCOM05xx` 与 `windows_silicon_qcom_kona` 的 `QCOM25xx` 共命中 **38 项核心硅片 ID**（严格的 `05xx → 25xx` 映射，含 `DEV_0519 → DEV_2519`），且全部 20 个 `.sys` / `.cat` / `.inf` 实体文件均已校验存在。

## 三、阶段 5B 全量踩坑与经验台账

| # | 问题现象 | 根因 | 最终修复 / 防复发经验 |
|---|---|---|---|
| 1 | WinPE 内运行 `dism /Image:C:\ /Add-Driver` 报 `错误: 0x80004002 不支持此接口` | `boot.wim` Index 1 精简版 WinPE 缺少进程外 COM 代理注册，日志命中 `DismHostLib: Failed to create DismHostManager remote object (hr:0x80004002)`（即便改用 `"C:\Windows\System32\dism.exe"` + `CWD=C:\Windows\System32` + `/ScratchDir:C:\Windows\Temp` 仍走进程外 COM 失败） | 不再依赖精简版 WinPE 离线 `dism`；改用 **WinPE 暂存 + `SOFTWARE\...\RunOnce` + Windows 11 在线 `pnputil /add-driver ... /subdirs /install`**（100% 稳定，且桌面可直接看到结果窗口） |
| 2 | 在线 `pnputil` 弹出红框 `Windows 无法验证此驱动程序软件的发布者` | 20 个 `.cat` 均由 `CN=Windows On Andromeda KMCI Codesigning` 签发，但其上级颁发者 `CN=Windows On Andromeda Production PCA 2023` 不在 `.cat` 链中；仅导入叶子证书到 `Root`/`TrustedPublisher` 仍触发 `CERT_TRUST_IS_PARTIAL_CHAIN` | 使用 Windows SDK `signtool.exe` 生成**纯自签名** `CodeSigningCert`（仅重签 `.cat` 目录文件，保留 `.inf`/`.sys` 内部哈希不变）；生成后立即删除私钥 `.pfx` 并清理宿主机证书库，只将公钥 `.cer` 部署至平板 |
| 3 | **重签为纯自签名证书后，依然弹出红框！** | 从 `dism_c.log` 第一行抓获平板 RTC 时钟为 **`2024-04-01`**，而首张自签名证书 `NotBefore = 2026-12-20`（宿主机当前时间），被平板判定为「尚未生效的未来证书」 | 生成自签名证书时显式指定 **`-NotBefore 2020-01-01 -NotAfter 2040-01-01`**（证书指纹 `1A5BF5BA0BF71C32A8A32318B38AD86E2A914032`，同时覆盖 `2024` 与 `2026`+）；**零红框一次装完 `20 / 20`，`EXIT=0`！** |
| 4 | 宿主机直连 `github.com` 超时 | 本机存在系统代理 `localhost:15236`；同时 `windows_silicon_qcom_kona` 含大量二进制，全量克隆超 3 分钟 | 单次命令加 `git -c http.proxy=http://127.0.0.1:15236 -c https.proxy=http://127.0.0.1:15236`（不改全局配置），配合 `--depth 1 --filter=blob:none --no-checkout` + `sparse-checkout`，12 秒拉齐 37 个核心 INF（`14.34 MB`） |
| 5 | 能否在当前阶段直接用 USB 串口 / 数据线控制平板 | 当前 `DSDT.dsl` 仍处于 `v12-nours`（`URS0._STA = Zero`），USB 控制器关闭，Windows 启动后 USB-C 口无法枚举串口/键鼠/网卡 | 必须先通过 **`v13-pep` → `v14-usb`** 打通 `PEP0` 与 `URS0` 打开 USB-C 口，之后即可接键鼠/扩展坞，或进一步开启 USB 网卡 / KDNET / SSH 远程控制 |

## 四、镜像与校验台账（`D:\Dev\TB371FC_UEFI\out\`）

| 镜像 | 大小 | SHA-256 | 结果 |
|---|---:|---|---|
| `tb371fc-ufs-esp-5blog.img` | `1 GiB` | `F5CF3C62C71ED3E05A004F5D8301DF6201D62E4763E9DFC20EF7BC289BF9C4E3` | **5B-0 通关**：确认 `C:` = `103 GB`、`setup.log` 全绿、仅 `ACPI\SSDE` Code 28 |
| `tb371fc-ufs-esp-5b2-inj.img` | `1 GiB` | `E5877EBE3D91E1217F74701BF38EC0F7E7A2446C4377E0861D2F193451EFDE44` | 精简 WinPE `dism` 报 `0x80004002` |
| `tb371fc-ufs-esp-5b2-pnp.img` | `1 GiB` | `991D57DD66FD766E731DDAAB8980D0E18EB31A784F082DBC5DA651C21C907544` | `RunOnce` + `pnputil` 跑通，弹出 WOA 证书信任框 |
| `tb371fc-ufs-esp-5b2-cert.img` | `1 GiB` | `6BAF158D93C974FB0EA4A22C014550C89778EC5604ED44652455021B9A974966` | 叶子证书部分链仍弹窗 |
| `tb371fc-ufs-esp-5b2-signed.img` | `1 GiB` | `77CF78C1893F8DA1586154FAF1A577FA13B8AF21BBDA0AAE88FDB6ED2988E791` | 自签名 `NotBefore=2026-12-20` 撞上平板 RTC `2024-04-01` |
| `tb371fc-ufs-esp-5b2-dism.img` | `1 GiB` | `8D61B81C22BF485718F5E9E71BEB6FBACC35F1FC2CB4E5E3D0EAD40608D0C7CA` | 完整 `C:\...\dism.exe` 仍走 WinPE 进程外 COM 报 `0x80004002` |
| `tb371fc-ufs-esp-5b2-fix.img` | `1 GiB` | `2F2B0684EBC0F4A9B0B520F85D25FB8CBD5B495324C01EC6FF5542888ADEEE98` | 抓获 `DismHostManager 0x80004002` 与平板 RTC **`2024-04-01`** |
| **`tb371fc-ufs-esp-5b2-ok.img`** | `1 GiB` | `D42FE2D24F7E8E088B2928CD8050C9FEBC40128235BDCBB1DF15587A17C6CC18` | **5B-2A 通关：`2020–2040` 自签名证书 + 20/20 驱动静默入库（`EXIT=0`）** |

> **当前真机状态**：`recovery_a` 仍为干净 `RELEASE v12-nours`（`8DB51A39...`）；`esp` 已通过 `bcdboot` 重建并直入 Windows 11 Pro 桌面；`DriverStore` 已含 `oem1.inf`..`oem20.inf`（全部 20 个 `QCOM25xx` 核心驱动），但尚未启用对应 `DSDT.dsl` 节点。

## 五、下次接续入口（阶段 5B-2B → 5B-2C）

1. **5B-2B（`v13-pep`）**：基于 `pipa` `DSDT.dsl` 抽取 `SCM0`、`GIO0`、`SPMI`、`ABD`、`PEP0`（全部 `QCOM05xx` → `QCOM25xx`、`DEV_0519` → `DEV_2519`），并入 `tb371fc/Decompiled/DSDT.dsl`：
   - **安全原则**：保持 `UFS0` 独立（暂不加 `\_SB.PEP0` 到 `UFS0._DEP`，杜绝 `0x7B`），保持 `URS0._STA = Zero`，先验证 `PEP0`/`SCM0`/`GIO0`/`SPMI` 稳进桌面且无 Code 31。
   - **参考基线**：`pipa` 节点行号已定位——`ABD`（`149..167`）、`PEP0`（`982..3113`）、`SCM0`（`89931..89936`）、`SPMI`（`89960..89990`）、`GIO0`（`89992..90068`）、`URS0`（`94887..95266`）。
2. **5B-2C（`v14-usb`）**：确认 `v13-pep` 稳定后，将 `URS0` `_HID` 对齐至 `QCOM2597`（`_CID` 含 `PNP0CA1`、`QCOMFFE1`）并开启 `_STA = 0x0F`，实测 USB-C Host 有线键鼠 / 扩展坞，进而评估开启 USB 网卡 / SSH / KDNET 远程控制。
3. **5B-3（板级外设）**：`SPI14` 触控 `NT36532` → 双路 `KTZ8866` 背光与电池充电 → `PCIe0` Wi-Fi / BT → `Adreno 650` GPU / `TFA9894` 音频 → 深睡 `_LPI` 回归。
