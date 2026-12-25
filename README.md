# Synchronous-FIFO-design-and-Verification
Designed and verified a Synchronous FIFO. Think of it as a queue: the data that goes in first comes out first, with reading and writing on the same clock.  For the design, I built the memory, read and write pointers, and full and empty flags.  For verification, I wrote a testbench to check [writing when full, reading when empty, and reset].
