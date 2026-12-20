# PureC OS

<img src="./logo/purec-logo.svg" width="420">

--- 

## About

PureC OS is an independent, open-source 64-bit operating system written from scratch in C and x86-64 assembly not based on Linux.

- SMP kernel with its own scheduler (EEVDF), page cache and loadable modules
- Own libc and dynamic linker, TCP/IP stack and Wi-Fi drivers, ext2/FAT32
- `pkg` package manager and a native toolchain (GCC, binutils, NASM) that builds the kernel inside the OS itself
- ARM64 (aarch64) port in progress

**Repositories:**
- [PureC-OS](https://github.com/PureC-OS/PureC-OS): kernel
- [PureC-OS-Test-DIST](https://github.com/PureC-OS/PureC-OS-Test-DIST): distribution, desktop and ports
- [PureC-LibC](https://github.com/PureC-OS/PureC-LibC): C library
