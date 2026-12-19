# 阶段 2 操作指南：离线搭建 Mu-Silicium `tb371fcPkg`

[返回首页](../README.md) · [裸机交接探针实测](handoff-2026-12-19.md) · [UEFI 移植设计](uefi-port.md) · [9008 只读核查](edl-2026-12-19.md) · [Windows 验收](windows-bringup.md)

**阶段 1 的全部硬件定值（U1–U4）已齐备，现可正式在 WSL2 `Ubuntu-22.04` 中离线构建 `Platforms/Lenovo/tb371fcPkg/`。** 本文档基于上游 `Project-Silicium/Mu-Silicium` 的 `pipaPkg` 实读源码与本机实测数据，给出可执行的操作顺序与已核对的精准差异。

## 1. 主机环境盘点（2026-12-19）

- **磁盘空间**：`D:` 可用 **544.4 GB**（推荐将 Mu-Silicium 源码与构建目录放在 `D:\Dev\TB371FC_UEFI\`，与本文档仓库解耦），`C:` 可用 159.5 GB。
- **已有工具**：`git`（`2.55`）、`python`（`3.14`）、`adb` / `fastboot`、**WSL2 `Ubuntu-22.04`**、Qualcomm 9008 驱动（`COM4` 闭环已验证）。
- **缺失的 Windows 原生编译链**：无 `clang`、`aarch64-linux-gnu-gcc`、`nasm`、`iasl`、`dotnet` — **因此统一在 WSL2 `Ubuntu-22.04` 中执行 Mu-Silicium 编译**，在 Windows 侧使用 `fh_loader.exe` 刷入 `recovery_a` 测试。

### 1.1 WSL2 依赖安装与拉仓（首次）

```bash
# 在 WSL2 Ubuntu-22.04 内执行
sudo apt update
sudo apt install -y build-essential uuid-dev iasl nasm git python3 python3-pip \
    python3-venv gcc-aarch64-linux-gnu g++-aarch64-linux-gnu clang llvm lld \
    device-tree-compiler mono-devel dotnet-sdk-8.0

mkdir -p /mnt/d/Dev/TB371FC_UEFI && cd /mnt/d/Dev/TB371FC_UEFI
git clone --recursive https://github.com/Project-Silicium/Mu-Silicium.git
```

> 若 `dotnet-sdk-8.0` 在 Ubuntu 22.04 默认源缺失，按微软官方源或 `Mu-Silicium` README 安装对应 `stuart` / `python3 -m pip install -r pip-requirements.txt` 依赖。

## 2. 从 `pipaPkg` 派生的 5 处关键实测差异

### 2.1 `BootShim/BootShim.S`（关键避坑！）

已实读上游 `BootShim/BootShim.S`，发现它直接把 ARM64 Image 头的 `text_offset` 写成了 `FD_BASE`（`0x9FC00000`）：

```asm
_StackBase:
  .quad FD_BASE         /* pipa: 0x9FC00000 -> TB371FC 必须改为 0x00080000！ */
_StackSize:
  .quad FD_SIZE         /* 0x00300000 */
  .quad 0               /* Flags -> TB371FC 建议设为 0x0A (LE, 4K page, anywhere) */
```

- **原因**：阶段 1B 实测证实 TB371FC ABL **严格按 `text_offset` 加载载荷**（`text_offset=0x80000` 时落到 `0xA0080000`，入口 `PC=0xA0080040`）。沿用 `0x9FC00000` 会导致 ABL 错位加载或直接拒绝。
- **对齐安全**：入口处于 `EL1`、`SCTLR_EL1.M=0`（Device-nGnRnE）。`_CopyLoop` 中 `ldp/stp x2, x3, [x4/x5], #16` 天然满足 8 字节对齐（`_Payload` 有 `.align 4`，`FD_BASE=0x9FC00000` 和 `FD_SIZE=0x300000` 均为 16 的倍数），且 `BootShim.S` 全程未改动 `x0`（保留实时 FDT `0xAF5D0000`）。

### 2.2 `MemoryMapLib.c`（相对上游 `pipaPkg` 的实测修正）

全部 24 项 `[RegisterMap]` 与 `pipaPkg` **100% 一致**。以下为 DDR 与保留区的关键差异（依据 [runtime-memory-map.csv](data/handoff-2026-12-19/runtime-memory-map.csv) 与 [uefiplatLA.cfg](data/edl-2026-12-19/uefiplatLA.cfg)）：

| 区域 | `pipaPkg` 上游 | TB371FC 实测定稿 | 依据 |
|---|---|---|---|
| `XBL_AOP / BOOT INFO` | 无 | `0x80700000 + 0x00160000` | 实机 FDT `xbl_aop_region@80700000` |
| `XBL Log Buffer` | `0x80880000 + 0x10000`（标 `GPU PRR`） | `0x80880000 + 0x00014000` | 实机 FDT（取较大范围 80 KiB） |
| `PIL Reserved` | `0x86200000 + 0x0C500000` | `0x86200000 + 0x05D00000` | `uefiplatLA.cfg` + 实机 FDT（止于 `0x8BF00000`） |
| `CDSP Secure Heap` | 合并在 PIL 内（另列 `ADSP RPC`） | `0x8BF00000 + 0x04600000` | 实机 FDT（止于 `0x90500000`） |
| `Sched Heap` | 无 | `0x9BC00000 + 0x00400000` | `uefiplatLA.cfg`；ABL 入口 `SP=0x9BC29E90` 正落在此区 |
| `SEC Heap` / `CPU Vectors` / `MMU PageTables` / `Log Buffer` | 未单列（仅列 Stack 与 Info Blk） | `0x9FF00000+0x8C000`、`0x9FF8C000+0x1000`、`0x9FF8D000+0x3000`、`0x9FFF7000+0x8000` | `uefiplatLA.cfg` 逐项一致 |
| `BOOT_LOG_REGION` | 无 | `0xB0000000 + 0x00080000` | 实机 FDT `boot_log_region@0` |
| **DRAM 空洞** | — | **`[0xBBB00000, 0xC0000000)`（69 MiB）** | 实机 `/memory/reg` 两段间物理空洞，严禁加入 `AddMem` |
| **可用 DRAM Bank 0 / 1** | — | `[0x80000000, 0xBBB00000)`（955 MiB）+ `[0xC0000000, 0x280000000)`（7.00 GiB） | 实机 `/memory/reg` 合计 `7.9326 GiB` |

> **首版保守策略**：`UEFI FD` 沿用 `0x9FC00000 + 0x00300000`（3 MiB），已实证完全避开 `CONT_SPLASH+DFPS`（止于 `0x9E400000`）、`Sched Heap`（`0x9BC00000..0x9C000000`）、加载源 `0xA0080000`、实时 FDT（`[0xAF5D0000, 0xAF6BD9E4)`）与 `initrd`（`[0xAF7D1000, 0xAFFFEEF5)`）。

### 2.3 `ConfigurationMapLib.c`（相对上游 `pipaPkg` 仅 4 项差异）

| 参数 | `pipaPkg` | TB371FC（来自 `uefiplatLA.cfg`） |
|---|---:|---:|
| `SecPagePoolCount` | `0x800` | **`0x680`** |
| `EnableUfsIOC` | `1` | **`0`** |
| `EnableLogFsSyncInRetail` | `0x1` | **`0x0`** |
| `EnableDisplayImageFv` | `0x0` | **`0x1`** |

其余 27 项参数与上游 `pipaPkg` 完全相同。

### 2.4 显示与 `tb371fc.dsc`

```ini
[Defines]
  SOC_TYPE = 2
  USE_CUSTOM_DISPLAY_DRIVER = 0

[PcdsFixedAtBuild]
  gSiliciumPkgTokenSpaceGuid.PcdFrameBufferWidth|2944
  gSiliciumPkgTokenSpaceGuid.PcdFrameBufferHeight|1840
  gSiliciumPkgTokenSpaceGuid.PcdFrameBufferColorDepth|32
```

已实测确认 `0x9C000000`、`Stride = 11776`、`BGRX32`、横屏正向。

### 2.5 51 个 EFI 模块提取与 `recovery_a` 封装

1. **提取本机 EFI 二进制**：按 [pipa-dxe.csv](data/zui-16.0.474/pipa-dxe.csv) 的 51 个 `FILE_GUID` 从本地 `TB371_ZUI_16.0.474_Tool\image\xbl.elf` 解包至 `Mu-Silicium/Binaries/tb371fc/`（**绝不混用小米 `pipa` 的 PE32**）。
   - 重点关注：`UFSDxe` 的联想 DEPEX 仅依赖 `SMEM`；`UsbDeviceDxe` / `UsbInitDxe` / `UsbMsdDxe` 不在联想 APRIORI 内，首版先验证屏幕日志、按键、重启和只读 UFS。
2. **绕开 `pipa.toml` 与 `build_uefi.py` 的 v1 封装陷阱**：
   - `pipa.toml` 使用 `header_version = 1` + `gzip` + `append_dtb = true`；
   - **TB371FC 实测必须使用**：`header_version = 2`、`pagesize = 4096`、**未压缩** `BootShim + FD` 二进制放入 `kernel` 段、原厂 `recovery_dtbo` 与 `dtb`、满 `100 MiB` 补齐并附带标准 **`AVB0`（`algorithm NONE`、`sha256`、`com.android.build.recovery.fingerprint`）+ `AVBf` 页脚**（直接复用阶段 1B 已实机验证通过的纯 Python 打包脚本逻辑）。

## 3. 阶段 2 → 阶段 3 执行顺序与门禁

1. **环境就绪**：在 WSL2 `Ubuntu-22.04` 完成依赖安装与 `Mu-Silicium` 克隆（放在 `/mnt/d/Dev/TB371FC_UEFI/`）。
2. **提取 `Binaries/tb371fc/`**：用 Python 从本地 `xbl.elf` 按 GUID 导出全部 51 个 DXE 模块并核对 DEPEX。
3. **建立 `Platforms/Lenovo/tb371fcPkg/`**：从 `pipaPkg` 复制并按第 2 节改动 `BootShim.S`、`MemoryMapLib.c`、`ConfigurationMapLib.c`、`tb371fc.dsc`、`tb371fc.fdf`、`DeviceBuild.py` 与 `Silicium-ACPI/Platforms/Lenovo/tb371fc/`（首版先沿用 Kona 基础表 + `UFS0` 检查）。
4. **编译并封装 `tb371fc-uefi-recovery.img`**：产出 `FD` 后经 TB371FC v2 + `AVB0`/`AVBf` 打包脚本输出 100 MiB 镜像并做反解校验。
5. **阶段 3 首个实机门禁**（仍仅写 `recovery_a`，9008 随时 2.6s 回滚）：
   - [ ] 屏幕亮出 UEFI 启动日志与菜单（四角/方向/文字正常）；
   - [ ] 可通过实体按键操作菜单并正常重启；
   - [ ] 只读枚举出全部 6 个 UFS LUN（核对与 [lun-geometry.csv](data/edl-2026-12-19/lun-geometry.csv) 及 [live-gpt.csv](data/edl-2026-12-19/live-gpt.csv) 一致）；
   - [ ] 顺便读取 PCIe0 `0000:01:00.0` 的 `vendor`/`device`/`subsystem_vendor`/`subsystem_device`（补齐最后一个未知项 **U5**）。

> **提示**：开始阶段 2 编译期间，平板可先留在当前状态或随时经 9008（2.6s）刷回原厂 `recovery.img` 并清除 `misc` 的 `boot-recovery` 标志正常使用 Android。

> **完成记录（2026-12-19）**：本阶段 1–4 步已全部离线完成并通过回读校验（`tb371fc-uefi-recovery.img`，`100 MiB`，SHA-256 `b36a113946757312f1ce958d5190154e0f62ba6994af5bfc1f8d9fefa793f351`）。固定提交、补丁、踩坑修复与产物摘要详见[阶段 2 构建与物料记录](stage2-build-2026-12-19.md)。
