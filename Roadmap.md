**[DISCLAIMER: THIS PAGE AS BEEN ARCHIVED AND IS NOT MAINTAINED ANYMORE]**

---

The following points refer to tests done with the PS4 5.00 kernel on Orbital.

## Status

- [x] Kernel
  - [x] Emulator survives `hammer_time`.
  - [x] Emulator survives driver initialization.
  - [x] Emulator survives `start_init` (boots first userland process).
- [ ] Userspace.
  - [x] Emulator survives `/mini-syscore.elf`.
  - [x] Emulator survives `/SceAvControl.elf`.
  - [x] Emulator survives `/safemode.elf`.
  - [ ] Emulator survives `/system/sys/SceSysCore.elf`.
  - [ ] ...

## Tasks

- [ ] Emulator.
  - [x] Adding Vulkan support to QEMU.
- [ ] Bootloader.
  - [x] Added support for decrypted kernel images.
  - [ ] Added support for encrypted kernel images.
- [ ] Kernel
  - [x] Kernel debugging with symbols [[1]](https://github.com/AlexAltea/orbital/blob/master/tools/patch-sections-4xx.py).
- [ ] Hardware
  - [x] Emulating Aeolia's UART interface.
  - [x] Emulating Aeolia's SFlash interface. (partial).
  - [ ] Implemented Liverpool GC/Starsha.
    - [x] Implemented IH ringbuffer.
    - [x] Implemented Command Processor.
    - [ ] Processing SAMU commands (30% completed).
    - [x] Vulkan backend for GFX engine (requires more work!).
    - [x] GCN-to-SPIRV translator (requires more work!).
- [ ] High-Level Emulation.
  - [ ] SBL ACMgr (0/? completed).
  - [ ] SBL AuthMgr (3/5 completed).
- [ ] Virtualization.
  - [x] Added guest debugging to HAXM.
  - [x] Added AMD MSR support to HAXM.
  - [x] Added required CPU features support to HAXM.
  - [x] Added `bextr` instruction to KVM.
  - [x] Added `bextr` instruction to HAXM.
  - [ ] Extended HAXM API for overriding MSR values and CPUID leaves.
- [ ] Tools.
  - [x] PS4 HDD creation tool.
  - [ ] Dumper.
    - [x] Released 5.00 payload
    - [ ] Released 4.55 payload
    - [x] Released 5.00 exploit
    - [ ] Released 4.55 exploit

## Optimizations

While these are not part of the roadmap, these are ideas worth experimenting with:

- [ ] **Hypervisor**: During each VM-exit event, several functions are called to save/load the guest/host state. These functions are heavily dependent in the host features and thus contain lots of conditional branching, and in some hypervisor like HAXM even dozens of CPUID calls. Since these features stay constant, we could improve performance by JIT-compiling said functions to remove all conditional code and feature checks.

- [ ] **GPU**: Sometimes the drivers dispatch INDIRECT_BUFFER and INDIRECT_BUFFER_CONST packets with size=1. The only packets that are 1-byte in size are PM4 type-2 packets, which means we could detect this head of time, and skip the INDIRECT_BUFFER* instruction, thus preventing wasting resources in mapping the buffer into host virtual memory.