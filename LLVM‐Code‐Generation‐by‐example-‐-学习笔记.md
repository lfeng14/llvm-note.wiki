- 编译[H2BLB] Hook up the target registry](https://github.com/PacktPublishing/LLVM-Code-Generation-by-example/commit/25fb59788692ab417559d8c90069ff75fb927ac9)输出
```
llc --version
LLVM (http://llvm.org/):
  LLVM version 20.1.1
  Optimized build.
  Default target: aarch64-unknown-linux-gnu
  Host CPU: tsv110

  Registered Targets:
    aarch64     - AArch64 (little endian)
    aarch64_32  - AArch64 (little endian ILP32)
    aarch64_be  - AArch64 (big endian)
    amdgcn      - AMD GCN GPUs
    arm         - ARM
    arm64       - ARM64 (little endian)
    arm64_32    - ARM64 (little endian ILP32)
    armeb       - ARM (big endian)
    avr         - Atmel AVR Microcontroller
    bpf         - BPF (host endian)
    bpfeb       - BPF (big endian)
    bpfel       - BPF (little endian)
    h2blb       - How to build an LLVM backend by example

```
- 或者直接看每个commit的测试用例