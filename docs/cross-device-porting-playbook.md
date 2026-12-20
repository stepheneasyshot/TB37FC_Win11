# 跨设备 OS 移植通用实战手册（Windows / Linux / macOS·UniXNU）

本页从 TB371FC（SM8250-AC）阶段 0–5B 的全部真实踩坑中，提炼出**可直接复用于其他 ARM 平板 / 掌机 / 手机项目**的通用方法论、防坑清单与 OS 专项差异表。

> 核心原则：**先建无损恢复闭环 → 再拿真机运行时定值 → 最小增量逐层点亮 → 每轮单变量可观测验证。**

## 一、全 OS 通用方法论（Windows / Linux / macOS·UniXNU 均适用）

### 1. 安全边界与恢复闭环（开干前必须做完）
- **先测通救砖闭环**：确认实体按键强关与底层下载模式（如高通 9008 / MTK BROM）可稳定进退，写回原厂镜像并校验设备端哈希通过后才开始改实验分区。
- **单分区迭代**：早期探索严禁碰 `xbl`、`abl`、`boot`、`dtbo`、`vbmeta`、`super`、`persist`、`metadata`、`D:`（如 LUN 4 等原厂分区）和主备 GPT；优先只刷 `recovery_a`。
- **绝不写死通信端口**：换线/换口后 COM 口会漂移（如 `COM4` → `COM5`）；刷写脚本必须动态枚举设备，给握手工具（如 `QSaharaServer`）加超时保护（15s），**并且设备端 `getsha256digest` 与宿主机 SHA-256 完全一致后才发 `--reset`**。
- **先审随包刷机脚本与 `oem` 命令**：原厂脚本常引用缺失文件或全盘擦除 GPT；`fastboot oem xxx` 未经逆向验证不要当作「只读查询」（本机 `oem display-cmdline` 实际是写操作）。

### 2. 硬件事实采集：不要信旧机型，也不要只信静态 DTB
- **优先用零依赖裸机探针直读 ABL 交接现场**（比改 Android `user` 构建 ramdisk/`sepolicy` 快得多）：
  - 入口寄存器：`PC`、`SP`、`X0`（实时 FDT）、`CurrentEL`、`SPSel`、`SCTLR_EL1`
  - **关键硬件陷阱**：当 `SCTLR_EL1.M=0`（MMU 关闭）时，所有内存按 `Device-nGnRnE` 处理，**任意非自然对齐的 `LDR`/`STR` 都会立刻 Alignment Fault**；在开 MMU 前必须只用 `LDRB`/自然对齐读取。
  - **显示四要素**：`FrameBufferBase`、宽×高、行跨度（stride）、像素格式，并用**四角色块**验证物理方向与跨度。
  - **内存全景**：物理 DRAM 分段与空洞（如本机 69 MiB 空洞 `[0xBBB00000, 0xC0000000)`）、全部 `reserved-memory`（区分固定 `reg` 与动态 `size` 节点）。
- **容器与签名核对**：Android `boot` 头版本（v0/v2/v3/v4）、页大小、内核压缩格式、DTB/DTBO、`AVB0`/`AVBf` 页脚要与原厂镜像逐字节核对结构。

### 3. 内存图与固件/UEFI 移植高频坑（尤其是高通 Mu-Silicium）
| 常见现象 | 根因模式 | 跨设备通解 |
|---|---|---|
| `RELEASE` 静默卡厂商 Logo，`DEBUG` 正常或能报位置 | `ValidateMemoryMap()` 重叠触发 `CpuDeadLoop()`，而 `RELEASE` 定义了 `MDEPKG_NDEBUG` 且无串口 | 建自动化 `check_memmap.py`：每次改内存表必查 **0 重叠、0 对齐错误、0 落入物理空洞** |
| 在线拆分 2 MiB 块映射时触发未定义指令异常 | 拆分自身代码页时未将新页表刷到 PoC、未失效全部 TLB、或重开 MMU 后未刷 I-Cache | 开/关 MMU 与改页表路径必须做完整 `WriteBackDataCacheRange` + `tlbi vmalle1` + `ic iallu; dsb nsh; isb` |
| 某原厂 DXE 初始化后无限重启 | ① DXE 按**硬编码字符串标签**查内存区（如 `TzDxeLA` 硬找 `"TZApps Reserved"`，用 FDT 节点名 `"REMOVED_REGION"` 就 `ASSERT` 死循环）；② 可选 TA 驱动依赖缺失；③ `uefipil.cfg` 的 `[AUTO]` 项试图加载原厂 `ABL` 触发 `target panic` | 交叉反汇编/扫描提取出的原厂 DXE 字符串表，保留原厂 `uefiplatLA.cfg` 标签名；禁用非必需 TA DXE；清理 `RawFiles/*.cfg` 中依赖原厂链的 `[AUTO]` 项 |
| `AllocatePoolPages` 失败、`Bds`/`RTC`/`AcpiPlatform` 未加载 | 高分辨率（如 `2944×1840×4`）下默认 `DXE Heap`（如 51 MiB）不够用 | 对照实测空闲 DRAM 区间，直接把 `DXE Heap` 留足（建议 >128 MiB） |
| 改了 ACPI/二进制但重编后 `FVMAIN` 大小不变 | 复制覆盖文件保留了旧 `LastWriteTime`，增量构建跳过重新打包 | 替换二进制输入后必须 `touch`、清 `Build/.../AcpiTables` 与 `FV/Ffs/*`、`FVMAIN*`，并核对打包后载荷 SHA-256 |
| 改了 `DSDT.aml` 真机行为完全不变 | `AcpiTables.inf` 的 `FILE_GUID` 与 `PcdAcpiTableStorageFile` 默认 GUID 不一致，导致**一张 ACPI 表都没装上** | 核对 `AcpiPlatform` 返回值与 `Guid.xref`；`00000001`（`EFI_REQUEST_UNLOAD_IMAGE`）反而是正常自卸载 |
| OS 启动加载器在某地址无声锁死 | 实机 `reserved-memory` 区间未在 `MemoryMapLib` 完整标出，OS 被分配到 TZ/受保护区（如本机 `0x80D00000`） | 保留原厂 DXE 标签区间不动，把**缺口子区间**逐段用 `HobOnlyNoCacheSetting` 封死 |
| 电源键在 UEFI 菜单里无法确认 | 不同厂商 `ButtonsDxe.efi` 映射的键码不同，菜单只认 `CHAR_CARRIAGE_RETURN` | 不要假设电源键等同 `Enter`；尽早准备键鼠或依靠默认启动顺序自动引导 |

### 4. 调试效率与证据工程化
- **高频故障要留「单行打印钩子」**：静默挂死时，加 3–5 行临时 `[D]` 钩子（如打印 `ELR/LR`、最后一次 `AllocPages` 返回地址）往往一次就能锁定根因，事后 `git checkout --` 清理再发干净 `RELEASE`。
- **录屏分析必须抽末尾边界帧**：均匀抽帧极易漏掉最后 `0.5s` 的关键跳转（曾导致误判停在 Logo，实际已进 `bootmgfw.efi`）。
- **构建脚本防隐形坑**：PowerShell 5.1 默认写入带 UTF-8 BOM（会导致 EDK2 解析报 `KeyError`）；PowerShell 5.1 传复杂引号/管道给 `wsl -- sh -c` 会吃引号——一律写成 `.py`/`.sh` 文件执行。
- **分层调试，用小分区修大系统**：当 32+ GiB 系统盘已写好，**千万别动辄重刷全盘**；用一个 `1 GiB`（约 30s）的救援/诊断小分区（WinPE 或 Linux initramfs）去读日志、修引导、改配置，效率高出数十倍。

### 5. 存储与分区原则
- **4Kn（`4096 B/sector`）意识**：现代 UFS 绝大多数是原生 4Kn；建分区表、算备份 GPT 偏移、格式化 FAT32/NTFS、做磁盘镜像时，**扇区大小必须全程显式设为 `4096`**（如 `losetup -b 4096`、`mkfs.ntfs -s 4096`、`mkfs.fat -S 4096`）。
- **分区改动先核对原厂主备 GPT 布局**：不同芯片备份 GPT 表项起始偏移可能并非想象值，脚本必须同时校验原/新主备头 CRC 与表项 CRC。

### 6. 资料与仓库安全
- 大体积驱动/固件仓库先 `--depth 1 --filter=blob:none --no-checkout` 拉索引，再按目录 `sparse-checkout`（本机代理走单次 `git -c http.proxy=...`，不污染全局配置）。
- 沉淀文档仓库**只存文本、脱敏台账与可复现脚本**，提交前做大小写敏感扫描，严禁混入设备序列号、芯片序列号、MAC、磁盘/分区唯一 GUID、私钥 `.pfx` 或原厂二进制。

---

## 二、Windows on ARM 移植专属经验

| 环节 | 坑位 | 复用做法 |
|---|---|---|
| 制作 4Kn 系统镜像 | `mkfs.ntfs` 默认 `sectors per track=0, heads=0`，Windows 无法启动 | 显式加 `-H 255 -S 63 -p <起始LBA>` 并用 Python 断言 BPB 字段；做完跑 `ntfsfix -n` |
| 制作/修改 `BCD` | 从 WinPE 派生的 `BCD` 缺 `Description\System=1`（`KeyName!=BCD00000000`），Setup 报 `File is not system store (0xC0000098)`；已加载 BCD hive 对管理员只读 | 优先在真机 WinPE 里跑微软原生 **`bcdboot.exe C:\Windows /s S: /f UEFI /l zh-CN`**，并兜底校验 `System=1`、`TreatAsSystem=1`、`KeyName=BCD00000000` |
| 离线部署 `install.wim` 后首启 Setup 失败 | 失败一次后 `SYSTEM\Setup` 被改脏（如 `SetupType=2`、`GeneralizationState=6`、残留 `ChildCompletion`），且 `C:\Windows\Panther\` 留有旧队列 `MainQueueOnline` | 切勿盲猜 `GeneralizationState=7`！先查源 `install.wim` 原厂 `SYSTEM` hive 对齐值，**同时清空整个 `C:\Windows\Panther\`（仅保留 `unattend.xml`）** |
| 未带时钟/PEP 驱动启动卡死或 `CLOCK_WATCHDOG_TIMEOUT (0x101)` | 收件箱驱动（如 `urssynopsys.inf` 匹配 `URS0` `PNP0CA1`）访问了未上电/未开时钟的控制器 MMIO | 用 `numproc 1` 快速排除多核锅；先对未适配的控制器设 `Method (_STA) { Return (Zero) }` 进系统，**等 PEP/时钟/专属驱动齐备后再逐个放开** |
| 驱动包 `_HID` 与来源仓库对齐 | 同一 SoC 不同世代 BSP 的 `_HID` 前缀可能完全不同（如 `pipa` 用 `QCOM05xx`，`windows_silicon_qcom_kona` 用 `QCOM25xx`） | **先锁定驱动仓库，扫描所有 `.inf` 的真实 `_HID` 再写 `DSDT`**；`PEP0` 与其内部 `PEPH` 设备 ID 必须同步一致 |
| 精简版 WinPE 离线注驱动 | `boot.wim` Index 1 缺进程外 COM 代理，连调用完整 `C:\...\dism.exe` 也报 `0x80004002` | 改用 **WinPE 暂存 + `SOFTWARE\...\RunOnce` + Windows 在线 `pnputil /add-driver ... /subdirs /install`** |
| **自签名驱动依然弹红框（最隐蔽！）** | ① 社区证书常为不完整链（`CERT_TRUST_IS_PARTIAL_CHAIN`）；② **平板 RTC 时钟常停在旧年份（如 `2024-04-01`），若证书 `NotBefore` 是宿主机当前年份（如 `2026`），会被当成「尚未生效的未来证书」拒签** | 用 `signtool` 重签 `.cat`（保留 `.inf`/`.sys` 原哈希），自签名证书务必指定 **`-NotBefore 2020-01-01 -NotAfter 2040-01-01`**，删 `.pfx` 只带公钥 `.cer` 到平板导入 `Root` + `TrustedPublisher` |
| 没有键鼠/触控时的无人值守 | OOBE 卡死、UAC 弹窗、无法查看结果 | `unattend.xml` 跳过 OOBE 并自动登录本地管理员；`SetupComplete.cmd` 关 UAC/休眠/快速启动并扩容 `C:`；`FirstLogonCommands` 拉起 `osk.exe` 和大号 `cmd` 结果窗 |
| 远程控制规划 | USB 控制器未启用前，USB-C 口无法枚举串口/网卡/KDNET | **把 `PEP0` → `URS0`（USB-C）列为最高优先级外设里程碑**，USB 通了即可接键鼠/扩展坞乃至 USB 网卡/SSH/KDNET |

---

## 三、迁移到 Linux / macOS（UniXNU 等）时哪些经验直接适用、哪些会变化

| 维度 | Linux Mainline | macOS / UniXNU |
|---|---|---|
| **100% 直接复用** | 救砖闭环、裸机探针、DRAM 空洞与 `reserved-memory` 实测、MMU/对齐规则、4Kn GPT、`recovery_a` v2+AVB 封装、原厂面板/触控/背光/音频/Wi-Fi 硬件拓扑采集 | 同左！尤其 `BootShim`、`SCTLR_EL1.M=0` 对齐、GOP 四要素、`UEFI` 内存图防重叠与 `ArmMmuLib` 补丁、原厂 `uefiplatLA.cfg` 标签名 |
| **硬件描述机制差异** | **不用 ACPI `DSDT`**，直接用 **DTS/DTB** 描述时钟、电源域、TLMM 引脚、SPI/I2C/PCIe/USB（但同样遵守「先关未验证外设、逐个放开」原则） | 若走 UniXNU / 自定义 UEFI 引导，需把实测内存图、GOP、中断、外设总线按目标内核设备树 / 引导参数表（ADT/DT）建模 |
| **早期输入与调试** | 优先带 `simplefb` + `initramfs`（串口/USB gadget RNDIS/SSH），同样用 **1 GiB 小救援分区**快速迭代，别反复写全盘根文件系统 | 同样优先确保帧缓冲日志可见、异常寄存器可打印（`ELR`/`ESR`/`FAR`/`LR`）与快速回滚通道 |
| **时钟/供电与外设驱动** | 通常依赖高通 `rpmh`/`gcc`/regulator/interconnect；**同样不要盲抄兄弟机型 DTS**（触控总线/IRQ/双路背光/功放/Wi-Fi `bdwlan` 校准必须按本机核对） | 同样需逐项核对供电轨、复位/中断 GPIO、固件与校准文件，先保最小启动链稳定，再接高风险子系统（USB 角色切换、GPU、深睡） |

## 四、新设备立项 10 分钟自检卡

1. 备份：原厂 `recovery`/`boot`/`dtbo`/`vbmeta`/全 LUN GPT + 主备 CRC。
2. 救砖：实测实体按键进底层下载模式并成功回写一次 `recovery` + 校验哈希。
3. 探针：跑通裸机探针拿下 `EL`/`SCTLR_EL1`、DRAM 分段与空洞、`reserved-memory`、GOP 四要素。
4. 基线：记录本机所有串行总线/外设（触控 IC+总线+reset/IRQ、背光、电量计、充电、功放、Wi-Fi PCI/SDIO 路径、RTC 默认年份）。
5. 迭代：先建小救援分区（`1 GiB`），每步只改一个变量、每次改内存表必跑自动校验、每个镜像记 SHA-256 与实测现象、每个解决的问题当场回填踩坑表。
