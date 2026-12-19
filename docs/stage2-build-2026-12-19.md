# 阶段 2 构建与物料记录（2026-12-19）

[返回首页](../README.md) · [阶段 2 操作指南](stage2-mu-silicium-plan.md) · [裸机交接探针实测](handoff-2026-12-19.md) · [9008 只读核查](edl-2026-12-19.md) · [UEFI 移植设计](uefi-port.md)

**离线搭建、编译 `SILICIUM_UEFI.fd` 与 `100 MiB` `recovery_a` 镜像打包校验已全部完成。** 源码、提取的 EFI 二进制与构建产物存放在文档仓库之外的 `D:\Dev\TB371FC_UEFI\`，本文档仅记录可复现的基线提交、踩坑修复、产物摘要与阶段 3 刷入检查项，不含任何设备序列号、MAC 地址、分区 `unique_guid` 或原始固件二进制。

## 1. 源码与子模块固定基线

| 仓库/子模块 | Commit | 备注 |
|---|---|---|
| `Project-Silicium/Mu-Silicium` | `01ab3b326166a2f04d505b655bea8e755560a3b2` | 上游浅克隆 |
| `Common/Mu` | `f136bcd13379f865cae45ab89a4f511aa979e1e3` | 固定提交 |
| `Common/Mu_OEM_Sample` | `9b94609629aa407ee35dd94149529e6b75818677` | 固定提交 |
| `Mu_Basecore` | `b07d7a94e47db621c33f33cbc2ba86119b1c55e1` | 已应用 4 项 `Resources/MuPatches/` 补丁 |
| `Silicon/Silicium/OpensslPkg/Library/OpensslLib/openssl` | `67b5686b4419b4cb8caa502711c41815f5279751` | 固定提交 |
| `Project-Silicium/Silicium-ACPI` | `6b8be4e7d269c0ad3e38d8f04bc997f3633bb806` | 首版沿用 Kona 骨架，`tb371fc/` 目录独立 |

已应用的 `Mu_Basecore` 补丁：`Auth-Service.patch`、`Boot-Manager.patch`、`Timer.patch`、`Usb-Bus.patch`。

## 2. 本机提取物料与板包要点

- **`Binaries/tb371fc/`**：从本机 `ZUI 16.0.474` `xbl.elf`（根 FV 含 GZIP 嵌套引导节 `1d301fe9-be79-4353-91c2-d23bc959ae0c`）提取 **51/51** 个 DXE 模块（SHA-256 全部与 [pipa-dxe.csv](data/zui-16.0.474/pipa-dxe.csv) 精确匹配，含 44 个 `.depex`），以及 8 个 `RawFiles`（`SecParti.cfg`、`uefipil.cfg`、`QcomChargerCfg.cfg`、`BATTERY.PROVISION`、天马/京东方 spinel 面板 XML、`uefiplatLA.cfg`、`logo1.bmp`）。
- **`Platforms/Lenovo/tb371fcPkg/`**：全部使用新建独立平台包 GUID（与 `pipaPkg` 解耦），经 `verify_stage2_tree.py` 校验确认零 `pipa`/`Xiaomi` 残留、51/51 DXE INF、6/6 RAW、7/7 ACPI 表齐备。
  - `MemoryMapLib.c` / `ConfigurationMapLib.c` 均按[阶段 1B 实测](handoff-2026-12-19.md)与 [uefiplatLA.cfg](data/edl-2026-12-19/uefiplatLA.cfg) 对齐，严格避开 `[0xBBB00000, 0xC0000000)` 69 MiB 物理空洞。
  - `BootShim/BootShim.S` 修正为 `text_offset = 0x00080000`、`flags = 0x0000000A`（原版保留为 `BootShim.S.orig`）。
- **辅助脚本（`D:\Dev\TB371FC_UEFI\scripts\`）**：`extract_xbl_fv.py`、`build_binaries_tree.py`、`verify_stage2_tree.py`、`pack_tb371fc_recovery.py`、`verify_and_package.py`。

## 3. 编译环境与踩坑修复

- **环境**：WSL2 `Ubuntu-22.04`，`clang 14.0.0` / `lld-link` / `llvm-lib` / `llvm-rc` / `nasm` / `iasl` / `mono` / `gcc-aarch64-linux-gnu`；Python 依赖 `edk2-pytool-library~=0.23.18`、`edk2-pytool-extensions~=0.31.4`、`antlr4-python3-runtime==4.13.2`、`pefile~=2024.8.26`、`regex>=2024.0`、`coloredlogs`、`tomli`。
- **遇到的问题与修复**：
  1. **WSL2 NAT 模式无法使用宿主 localhost 代理**：改为在 Windows 侧带代理拉取 4 个固定提交子模块（14–17s 完成），避免 WSL2 直连超时。
  2. **`pip-requirements.txt` 依赖冲突**：Ubuntu 22.04 Python 3.10 无 `regex==2026.12.10` wheel，改为显式安装 `regex>=2024.0` 及 `tomli`。
  3. **`CLANGPDB` 工具前缀**：`tools_def.template` 使用 `CLANGPDB_AARCH64_PREFIX = ENV(CLANG_BIN)`，需设 `CLANG_BIN=/usr/bin/`（不要设成 `aarch64-linux-gnu-`）。
  4. **PowerShell 5.1 UTF-8 BOM**：9 个生成文件（含 `DeviceBuild.py`、`tb371fc.{dec,dsc,fdf}`、`APRIORI.inc`、`DXE.inc`、`MemoryMapLib.inf`、`ConfigurationMapLib.inf`、`AcpiTables.inf`）被写入 `\xef\xbb\xbf`，触发 EDK2 `KeyError: 'BASE_NAME'`；批量去 BOM 后通过。
  5. **`stuart_update` 耗时**：依赖工具（`mu_nasm 20016.1.1`、`onecrypto-bin 1.2.0`、`Mu-Basetools v2026080000.0.12`）在 WSL2 9P `/mnt/d/` 下完成校验耗时约 13 分钟，后续正式增量编译仅耗时 `2m28s`。

## 4. 构建命令、空间占用与产物摘要

```bash
cd /mnt/d/Dev/TB371FC_UEFI/Mu-Silicium
export PATH="$HOME/.local/bin:$PATH"
export CLANG_BIN=/usr/bin/
python3 Platforms/Lenovo/tb371fcPkg/DeviceBuild.py \
  TARGET=RELEASE ENABLE_SECUREBOOT=0 \
  FD_BASE=0x9FC00000 FD_SIZE=0x300000 FD_BLOCKS=0x300 DEVICE_MODEL=0
```

- **构建结果**：`Return Code: 0x00000000`，`PROGRESS - Success`，耗时 `2m28s`，`0049 Images Verified`。
- **FV 空间占用**：
  - `FVMAIN`：`99%`（`6,581,072 / 6,582,272 B`，`0x646b50 / 0x647000`，剩余 `1,200 B`）
  - `FVMAIN_COMPACT`：`34%`（`1,075,736 / 3,145,728 B`，`0x106a18 / 0x300000`，剩余 `2,069,992 B`）
- **产物校验摘要**：

| 产物（位于 `D:\Dev\TB371FC_UEFI\`） | 大小 | SHA-256 |
|---|---|---|
| `Mu-Silicium/BootShim/BootShim.bin` | `112 B` (`0x70`) | 已反汇编核对（见下） |
| `Mu-Silicium/Build/tb371fcPkg/RELEASE_CLANGPDB/FV/SILICIUM_UEFI.fd` | `3,145,728 B` (`0x300000`) | `94e89d9d122479d21c16dcdf7f64840352b31767360194e27a9c3a617b72047b` |
| `out/tb371fc-uefi-kernel.bin` | `3,145,840 B` (`0x300070`) | `e4164cb939d7df0eaea89e1bd2f322c4daa3f4bff8ddb745c09730705c9a075d` |
| `out/tb371fc-uefi-recovery.img` | `104,857,600 B` (`100 MiB`) | `b36a113946757312f1ce958d5190154e0f62ba6994af5bfc1f8d9fefa793f351` |

- **`BootShim.bin` 反汇编核对**：
  - `0x00`: `adr x1, 0x70`；`0x04`: `b 0x40`
  - `0x08`: `text_offset = 0x00080000`；`0x10`: `image_size = 0x00300000`；`0x18`: `flags = 0x0000000A`；`0x38`: `ARM\x64`
  - `0x44`: `mov x5, #0x9fc00000`（`0xd2b3f805`）；`0x50`: `mov x6, #0x300000`（`0xd2a00606`）；16 字节对齐 `ldp`/`stp` 搬移循环（兼容 `SCTLR_EL1.M=0`），全程不修改 `x0`（保留实时 FDT `0xAF5D0000`）；`0x68`: `br x5`
- **`tb371fc-uefi-recovery.img` 回读校验**：
  - `ANDROID!` v2 头除 `kernel_size=0x300070`、`dtbo_off=0xb30000` 与重算 SHA-1 `id` 外，其余字段均与原厂 `recovery.img` 一致（`page_size=4096`、`header_size=1660`、`dtb_sz=0x188d93`）。
  - `content_end = 0x10d3000`；`AVB0` vbmeta（`off=0x10d3000`、`640 B`，加盐 SHA-256 与原厂盐匹配）+ `AVBf` footer（`off=0x63fffc0`、`64 B`）；中间间隙全零无残留。

## 5. 阶段 3 待执行门禁与当前设备状态

- **设备当前状态**：`recovery_a` 内暂存阶段 1B 探针 `tb371_handoff_probe_1b_v3.img`（`misc` 含 `boot-recovery`）。原厂 `recovery.img`（SHA-256 `94649360140db672e861729927011984e9714459b4e19c9aab02b7ab79466668`）完好，9008 下 `2.641s` 即可还原。
- **接上平板后的执行清单**：
  1. 进入 9008（`COM4`），**仅刷写 `recovery_a`**（`LUN 0`、`LBA 3154440`、`25600` 扇区）；
  2. 回读 `getsha256digest` 确认等于 `b36a113946757312f1ce958d5190154e0f62ba6994af5bfc1f8d9fefa793f351` 后执行 `--reset`；
  3. 核验：UEFI 菜单/显示方向 → 按键与重启 → 只读枚举 6 个 UFS LUN（核对 [lun-geometry.csv](data/edl-2026-12-19/lun-geometry.csv) / [live-gpt.csv](data/edl-2026-12-19/live-gpt.csv)）→ 读取 PCIe `0000:01:00.0` `subsystem_vendor`/`subsystem_device` 补齐 **U5**。
- **安全红线**：阶段 3 门禁期间严禁写入 `xbl`、`abl`、`boot_a`、`dtbo_a`、`vbmeta`、`super`、`persist`、`metadata`、`userdata` 或任何 LUN GPT。
