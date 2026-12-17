<h1 align="center">RISC-V UEFI Boot Chain</h1>
<p align="center">
  <img src="docs/assets/arch.svg" alt="arch: RV64">
  <img src="docs/assets/firmware.svg" alt="firmware: Rust">
  <img src="docs/assets/platform.svg" alt="platform: QEMU virt">
  <img src="docs/assets/boot.svg" alt="boot: Linux">
</p>
<p align="center"><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>
<p align="center"><a href="#getting-started">Getting started</a> · <a href="#architecture">Architecture</a> · <a href="#linux-handoff">Linux handoff</a> · <a href="#compatibility">Compatibility</a> · <a href="#roadmap">Roadmap</a> · <a href="#contributing">Contributing</a></p>

**riscv-uefi-boot** connects RustSBI to a UEFI boot environment on RISC-V. We built **RustLoader**, the S-mode stage that turns a hart ID and a device tree into the memory layout and hand-off data Patina needs. We also maintain the QEMU platform code, assemble the firmware volume and integrate the boot media.

**Development status.** On QEMU `virt`, the boot manager can start UEFI Shell 2.2 or boot Linux `6.12.107-patina` into a BusyBox 1.36.1 shell. Both RustSBI and OpenSBI have reached these endpoints.

> **Documentation preview.** This repository contains the project description and editable diagrams. Firmware sources and build scripts are planned in stages. Images and test harnesses are absent. 

## Getting started

Firmware developers can trace the handoff from SBI to DXE below. Kernel developers should first identify the boot target when comparing console output. A hardware thread is called a *hart* in RISC-V.

| Development mode | What the guest does | What counts as completion |
| --- | --- | --- |
| `uefi-shell` | Launches the Shell application in the firmware volume | `Shell>`, commands and application return. The host stops QEMU via QMP. |
| `linux-auto` | Boots the EFI kernel with a small initramfs | PID 1 reports kernel and online CPU count, then powers off. |
| `linux-shell` | Starts `/init` and a serial BusyBox `ash` session | Online CPUs, pthread execution and joins, then poweroff. |

The reference build uses Linux, Python 3.10+, Make, RISC-V GNU cross tools, Rust `nightly-2026-07-21` with `rust-src`, and QEMU 10.2.4. The Loader targets `riscv64imac-unknown-none-elf`. DXE uses a custom RV64 target and a patched EDK II GenFw to convert ELF to PE/COFF. Firmware uses integer LP64 and Linux user space uses LP64D.

A reproducible walkthrough needs a matching Patina revision, tool and source checksums, the platform configuration and a paired Loader, Core and firmware volume. We plan to document how to obtain those inputs and publish tested commands and serial checkpoints. The development launcher checks the exact QEMU binary. A matching version string alone is insufficient.

## Architecture

The RISC-V Supervisor Binary Interface (SBI) lets supervisor software request machine-mode services. UEFI applications expect a system table, protocols and image services. RustLoader and the platform entry bridge these interfaces so that existing EFI drivers and the Linux EFI Stub can use a Rust DXE Core.

![Boot control branches at BDS. DXE requests SBI TIME and Linux uses SBI HSM.](docs/assets/architecture.svg)


Solid arrows trace boot and driver dispatch. Dashed arrows show calls back to the resident SBI implementation. DXE runs on the boot hart in S-mode. Only Linux brings up the other harts.

### From reset to boot selection

1. **RustSBI.** QEMU supplies the selected dynamic firmware as BIOS and RustLoader as its kernel payload. RustSBI initializes M-mode and enters the Loader with the selected hart ID in `a0` and the device tree blob (DTB) address in `a1`. OpenSBI can fill the same slot.
2. **RustLoader.** Early assembly establishes a single boot context, stack and BSS. Rust code parses CPUs, RAM and reservations from the DTB, prepares memory for DXE and relocates the embedded RV64 Core PE using `DIR64` fixups. It then writes the final Hand-Off Blocks (HOBs) for resources, allocations and the firmware volume, synchronizes instruction fetch and calls the platform EFI entry with one physical HOB-list pointer. This is platform-specific pre-DXE work. Full SEC and PEI phases are outside its scope.
3. **Patina RV64.** The platform entry supplies early console and device tree handling and calls `Core::entry_point`. The Driver Execution Environment (DXE) initializes CPU and memory services, publishes the device tree and RISC-V Boot Protocol, and dispatches Rust components and EFI drivers.
4. **Firmware volume (FV).** The build packages the Core, drivers and Shell as firmware files (FFS). The Loader takes its initial Core from the paired embedded PE. DXE discovers the FV through the HOB list and uses driver dependency expressions to determine what can run. Selected EDK II modules provide device paths, console, variables, timing and boot management.
5. **Boot Manager.** The platform BootMedia driver writes `Boot0018` and `BootOrder`. EDK II `BdsDxe` performs Boot Device Selection (BDS). It can start the FV Shell directly. For Linux, BootMedia exposes the kernel via `LoadFile` and the initramfs via `LoadFile2`. The Shell is optional.

## Linux handoff

![Linux EFI path from SBI initialization through ExitBootServices to PID 1](docs/assets/boot-flow.svg)


The EFI Stub is part of Linux. It obtains the boot hart ID, reads the device tree from the configuration table and fetches the initrd. It uses the memory map key to call `ExitBootServices`. After success, the kernel takes over paging and traps, uses SBI Hart State Management (HSM) for secondary harts on SMP configurations, and runs `/init`.

Useful serial landmarks are `EFI stub: Booting Linux Kernel...`, `Linux version 6.12.107-patina` and `Run /init as init process`. The first establishes EFI entry only. The development tests also checked the return from `ExitBootServices` and the guest's final state. Shell-only sessions never make this transition.

## Compatibility

The recorded development matrix covers **QEMU 10.2.4 virt/TCG, 512 MiB, 1, 2 or 4 harts**. Each SBI ran all three modes at each hart count. All 12 Linux runs powered down and all 6 UEFI Shell runs returned to firmware before host shutdown. These results belong to one paired build.

| SBI | Firmware and platform | Status and limits |
| --- | --- | --- |
| RustSBI | Prototyper dynamic, banner 0.4.1, `ee559644`, QEMU virt | **Main path** · Shell, EFI Stub, kernel and user space verified in development. |
| OpenSBI | Generic `FW_DYNAMIC` v1.7, `a32a9106`, QEMU virt | **Verified alternative** · Same endpoints with a source-built image. Earlier prebuilt images have separate provenance. |
| SeSBI | Version and platform undecided | **developing**  |under developing|

| Target | Status | Boot interface or remaining work |
| --- | --- | --- |
| Linux 6.12.107 | Verified | Upstream source with local configuration, `6.12.107-patina`, EFI Stub and two initramfs profiles above. |
| Linux `6.12.107+deb13-riscv64` | Verified | A Debian kernel reached BusyBox 1.36.1 with a separate initramfs. A full Debian system remains untested. |
| Other Linux LTS and newer kernels | Planned | Check the RV64 EFI image, boot hart protocol, DTB and initrd handoff for each build. |
| Ubuntu, Debian, Fedora, openEuler | Planned | Test each distribution's EFI loader, disk and filesystem drivers, root filesystem and login. |
| Asterinas | Planned | Determine its RV64 entry and memory handoff requirements and whether it needs an EFI adapter. |
| FreeBSD and other RISC-V systems | Under investigation | Check loader ABI, EFI media access, device tree and SBI assumptions per OS. |

**Known limits.** Physical boards, firmware multiprocessing, general ACPI support and full UEFI conformance remain outside the verified scope.

## Roadmap

![Planned source release, firmware maintenance, wider platform support and regression automation](docs/assets/roadmap.svg)


We plan to publish the basic chain first, maintain RustLoader alongside pinned Patina updates, and expand EFI storage and filesystem coverage. Each new SBI, SeSBI proposal, OS image or physical board needs its own boot record. Automated builds should test both the interactive Shell and the Linux handoff on every supported configuration.

## Contributing

Documentation corrections and porting reports are welcome. Include the board or QEMU version, hart count, SBI revision, selected mode, last successful stage and a short sanitized serial excerpt. For future code changes, keep Loader, platform and driver changes reviewable separately and record which combinations you retested.

### Acknowledgements and licensing

The chain builds on [RustSBI](https://github.com/rustsbi/rustsbi), [OpenSBI](https://github.com/riscv-software-src/opensbi), [Patina](https://github.com/OpenDevicePartnership/patina), [EDK II](https://github.com/tianocore/edk2) (`edk2-stable202505`) and [corosensei](https://github.com/Amanieu/corosensei). [QEMU](https://www.qemu.org/), [Linux](https://www.kernel.org/), musl and [BusyBox](https://busybox.net/) provide the emulator and guest environment. Static badges come from [Shields.io](https://shields.io/).

The public project license is pending confirmation. Upstream copyrights and licenses remain with their respective projects, including Apache-2.0 for Patina, MulanPSL-2.0 or MIT for RustSBI, BSD-2-Clause for OpenSBI and BSD-2-Clause-Patent plus per-file terms for EDK II. 
