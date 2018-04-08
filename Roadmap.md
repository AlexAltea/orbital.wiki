The following points refer to tests done with the PS4 5.00 kernel on Orbital.

## Status

- [ ] Kernel
  - [x] Emulator survives `hammer_time`.
  - [x] Emulator survives driver initialization.
  - [ ] ...
- [ ] Userspace.
  - [ ] Emulator survives `/mini-syscore.elf`.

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
    - [ ] Vulkan backend for GFX engine.
    - [ ] GCN-to-SPIRV translator.
- [ ] High-Level Emulation.
  - [ ] SBL ACMgr (0/? completed).
  - [ ] SBL AuthMgr (1/5 completed).
- [ ] Virtualization.
  - [ ] Added guest debugging to HAXM.
  - [ ] Added `bextr` instruction to KVM.
  - [ ] Added `bextr` instruction to HAXM.
- [ ] Tools.
  - [x] PS4 HDD creation tool.
  - [ ] Dumper.
    - [x] Released 5.00 payload
    - [ ] Released 4.55 payload
    - [ ] Released 5.00 exploit
    - [ ] Released 4.55 exploit
