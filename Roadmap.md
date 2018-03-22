The following points refer to tests done with the PS4 5.00 kernel on Orbital.

- [x] Implemented bootloader.
- [x] Kernel debugging with symbols [[1]](https://github.com/AlexAltea/orbital/blob/master/tools/patch-sections-4xx.py).
- [x] Successful kernel initialization on `hammer_time`.
- [x] Emulating Aeolia's UART device (partial).
- [x] Successful driver initialization.
- [x] Adding Vulkan support to QEMU.
- [x] Implemented SFlash access (read-only).
- [ ] Implemented Liverpool GC/Starsha.
  - [x] Implemented IH ringbuffer.
  - [x] Implemented Command Processor.
  - [ ] Processing SAMU commands.
  - [ ] Vulkan backend for GFX engine.
- [ ] High-Level Emulation.
  - [ ] SBL ACMgr (0/? completed).
  - [ ] SBL AuthMgr (1/5 completed).
- [x] Added PS4 HDD creation tool
- [ ] ...
