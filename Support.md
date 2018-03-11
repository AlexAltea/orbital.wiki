> How does Orbital work without having SAMU keys?

Until keys are dumped, decryption with SAMU will be "_emulated_" by hashing encrypted input blobs and returning decrypted blobs previously obtained from the actual console.


> My kernel dump crashes shortly after booting. Why?

Kernel ELFs generated from memory dumps will **not** work since writable segments might have been modified into a state where booting is not possible. Please generate proper binaries offline by decrypting ELF segments with SAMU on your actual console, not by dumping memory.
