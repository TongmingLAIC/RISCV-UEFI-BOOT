<h1 align="center">RISC-V UEFI Boot Chain</h1>
<p align="center">
  <img src="docs/assets/arch.svg" alt="arch: RV64">
  <img src="docs/assets/firmware.svg" alt="firmware: Rust">
  <img src="docs/assets/platform.svg" alt="platform: QEMU virt">
  <img src="docs/assets/boot.svg" alt="boot: Linux">
</p>
<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong></p>
<p align="center"><a href="#快速开始">快速开始</a> · <a href="#架构">架构</a> · <a href="#linux-交接">Linux 交接</a> · <a href="#兼容性">兼容性</a> · <a href="#路线图">路线图</a> · <a href="#参与贡献">参与贡献</a></p>

**riscv-uefi-boot** 把 RustSBI 接入 RISC-V 上的 UEFI 启动环境。我们开发了独立的 S 模式加载器 **RustLoader**，根据 hart ID 和设备树整理内存布局，生成 Patina 所需的交接数据。项目还维护 QEMU 平台代码，负责固件卷组装和启动介质集成。

**开发环境进展**　QEMU `virt` 上的启动管理器可以进入 UEFI Shell 2.2，也可以直接启动 Linux `6.12.107-patina` 并进入 BusyBox 1.36.1 命令行。RustSBI 和 OpenSBI 两条路径都到达过这两个终点。

> **首批仅公开文档。** 当前仓库提供项目介绍和可编辑图源。固件源码、构建脚本、镜像和测试工具尚未随附，源码和构建脚本将分阶段开放。

## 快速开始

固件开发者可以先看下文 SBI 到 DXE 的交接。内核开发者对照串口输出时，请先确认选中了哪个启动目标。RISC-V 将硬件线程称为 *hart*。

| 开发环境模式 | 客体执行内容 | 完成标志 |
| --- | --- | --- |
| `uefi-shell` | 启动固件卷中的 Shell 应用 | 出现 `Shell>`，执行命令并从应用返回。宿主通过 QMP 结束 QEMU。 |
| `linux-auto` | 使用精简 initramfs 启动 EFI 内核 | PID 1 报告内核和在线 CPU 数，随后关机。 |
| `linux-shell` | 运行 `/init` 并进入串口 BusyBox `ash` | 核对在线 CPU，执行 pthread 测试并回收线程，随后关机。 |

参考构建环境包括 Linux、Python 3.10+、Make、RISC-V GNU 交叉工具、带 `rust-src` 的 Rust `nightly-2026-07-21` 和 QEMU 10.2.4。Loader 的目标为 `riscv64imac-unknown-none-elf`。DXE 使用定制 RV64 目标和打过补丁的 EDK II GenFw，将 ELF 转为 PE/COFF。固件采用整数 LP64，Linux 用户空间采用 LP64D。

复现还需要配套的 Patina 修订、工具与源码校验值、平台配置，以及成套的 Loader、Core 和固件卷。计划说明这些输入的获取方式，并发布经验证的命令和串口检查点。开发环境的启动器会核对 QEMU 二进制文件，仅版本号相同仍可能无法启动。

## 架构

RISC-V 的监管者二进制接口（SBI）允许 S 模式软件请求 M 模式服务。UEFI 应用则依赖系统表、协议和映像服务。RustLoader 与平台入口衔接这两类接口，让现有 EFI 驱动和 Linux EFI Stub 能够使用 Rust 编写的 DXE Core。

![启动流程在 BDS 分叉，DXE 调用 SBI TIME，Linux 调用 SBI HSM。](docs/assets/architecture.svg)


实线表示启动和驱动调度，虚线表示对常驻 SBI 实现的调用。DXE 在 S 模式的启动 hart 上运行，其余 hart 由 Linux 启动。

### 从复位到启动项选择

1. **RustSBI**　QEMU 将选定的动态固件作为 BIOS，把 RustLoader 作为 kernel 载荷。RustSBI 初始化 M 模式，进入 Loader 时通过 `a0` 传入启动 hart ID，通过 `a1` 传入设备树二进制文件（DTB）的地址。OpenSBI 可以占用同一个固件位置。
2. **RustLoader**　入口汇编建立单一启动上下文、栈和 BSS。Rust 代码从 DTB 解析 CPU、内存和保留区，为 DXE 准备内存，并用 `DIR64` 重定位内嵌的 RV64 Core PE 映像。随后写入最终交接块（HOB）列表，描述资源、内存分配和固件卷，同步取指后以 HOB 列表的物理指针为唯一参数调用平台 EFI 入口。Loader 只负责当前平台所需的 pre-DXE 工作，不覆盖完整 SEC 和 PEI 阶段。
3. **Patina RV64**　平台入口提供早期串口和设备树处理，调用 `Core::entry_point`。驱动执行环境（DXE）初始化 CPU 和内存服务，发布设备树与 RISC-V Boot Protocol，调度 Rust 组件和 EFI 驱动。
4. **固件卷（FV）**　构建时将 Core、驱动和 Shell 封装为固件文件（FFS）。Loader 首次装载的是随自身配对嵌入的 Core PE。DXE 通过 HOB 列表发现 FV，依据驱动依赖表达式决定可调度的模块。选用的 EDK II 模块提供设备路径、控制台、变量、定时及启动管理等功能。
5. **启动管理器**　平台 BootMedia 驱动写入 `Boot0018` 和 `BootOrder`。EDK II 的 `BdsDxe` 执行启动设备选择（BDS），可以直接启动 FV 内的 Shell。选择 Linux 时，BootMedia 分别通过 `LoadFile` 和 `LoadFile2` 提供内核与 initramfs，无需先进入 Shell。

## Linux 交接

![Linux EFI 路径从 SBI 初始化，经 ExitBootServices 到 PID 1](docs/assets/boot-flow.svg)


EFI Stub 是 Linux 的一部分。它获取启动 hart ID，从配置表读取设备树并加载 initrd，再使用内存映射键调用 `ExitBootServices`。成功后内核接管分页和陷阱，在多 hart 配置上通过 SBI Hart State Management（HSM）启动其余 hart，随后运行 `/init`。

可对照串口中的 `EFI stub: Booting Linux Kernel...`、`Linux version 6.12.107-patina` 和 `Run /init as init process`。第一条只说明已进入 EFI Stub。开发测试还检查了 `ExitBootServices` 返回值和客体最终状态。仅运行 UEFI Shell 时不发生这次交接。

## 兼容性

开发记录覆盖 **QEMU 10.2.4 virt/TCG、512 MiB、1、2 或 4 个 hart**。两种 SBI 在每种 hart 数下都测试了三种模式。12 组 Linux 均正常关机，6 组 UEFI Shell 均返回固件后由宿主停止。结果仅对应这套配对构建。

| SBI | 固件与平台 | 状态与限制 |
| --- | --- | --- |
| RustSBI | Prototyper dynamic，横幅 0.4.1，`ee559644`，QEMU virt | **主线** · 开发环境已验证 Shell、EFI Stub、内核和用户空间。 |
| OpenSBI | Generic `FW_DYNAMIC` v1.7，`a32a9106`，QEMU virt | **已验证的替代路径** · 源码构建的映像到达相同终点。早期预编译映像的来源需单独核对。 |
| SeSBI | 版本与平台待定 | **开发中**  | 正在开发 |

| 目标 | 状态 | 启动接口或待办事项 |
| --- | --- | --- |
| Linux 6.12.107 | 已验证 | 上游源码配合本地配置，版本串为 `6.12.107-patina`，经 EFI Stub 启动上述两种 initramfs。 |
| Linux `6.12.107+deb13-riscv64` | 已验证 | Debian 内核配合单独的 initramfs 到达 BusyBox 1.36.1，完整 Debian 系统尚未验证。 |
| 其他 Linux LTS 和较新内核 | 计划中 | 按构建核对 RV64 EFI 映像、启动 hart 协议、DTB 与 initrd 交接。 |
| Ubuntu、Debian、Fedora、openEuler | 计划中 | 分别验证发行版 EFI 加载器、磁盘和文件系统驱动、根文件系统及登录。 |
| Asterinas | 计划中 | 确认 RV64 入口和内存交接要求，评估是否需要 EFI 适配层。 |
| FreeBSD 及其他 RISC-V 系统 | 调研中 | 按系统核对加载器 ABI、EFI 介质访问、设备树和 SBI 前提。 |

**已知限制**　实体开发板、固件多处理器服务、通用 ACPI 支持和完整 UEFI 符合性均未验证。

## 路线图

![计划分阶段开放源码、维护固件、扩展平台并自动化回归测试](docs/assets/roadmap.svg)


计划先开放基础启动链，持续维护 RustLoader 和配套的 Patina 修订，补充 EFI 存储与文件系统驱动。新增 SBI、SeSBI 方案、系统镜像或实体开发板都要单独记录启动结果。自动化构建将对各支持配置分别回归交互式 Shell 和 Linux 交接。

## 参与贡献

欢迎提交文档勘误和移植报告。请注明开发板或 QEMU 版本、hart 数、SBI 修订、启动模式、最后成功的阶段和简短的脱敏串口片段。后续代码贡献请将 Loader、平台和驱动修改分开供审阅，并记录回归组合。

### 致谢与许可

启动链基于 [RustSBI](https://github.com/rustsbi/rustsbi)、[OpenSBI](https://github.com/riscv-software-src/opensbi)、[Patina](https://github.com/OpenDevicePartnership/patina)、[EDK II](https://github.com/tianocore/edk2)（`edk2-stable202505`）及 [corosensei](https://github.com/Amanieu/corosensei)。[QEMU](https://www.qemu.org/)、[Linux](https://www.kernel.org/)、musl 和 [BusyBox](https://busybox.net/) 提供模拟器及客体环境。静态徽标来自 [Shields.io](https://shields.io/)。

公开项目的自有许可待确认。第三方版权及许可沿用各项目声明，包括 Patina 的 Apache-2.0、RustSBI 的 MulanPSL-2.0 或 MIT、OpenSBI 的 BSD-2-Clause，以及 EDK II 的 BSD-2-Clause-Patent 和逐文件条款。
