People can contribute to Orbital either by directly contributing with code, or by running tests on their consoles. For any questions, join us on: *#orbital-emu @ freenode* (IRC).

* __Dump all kernel environment variables__. The specific PS4 software version is not relevant although 5.00 is preferred. Kernel environment variables can be dumped via `kenv` as follows.
  ```c
  int len = kenv(KENV_DUMP, NULL, NULL, 0);
  char* buf = malloc(len);
  kenv(KENV_DUMP, NULL, buf, len);
  printf(buf);
  ```

* __Decrypt the 5.00 Retail/REC PUP__. More information at: https://github.com/idc/ps4-pup_decrypt.

* __Solve issues__ with the label: [`contributors`](https://github.com/AlexAltea/orbital/labels/contributors).
