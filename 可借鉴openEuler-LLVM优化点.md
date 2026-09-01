按“对 C3 JIT 性能的相关性”整理。前提是：相关 LLVM patch 已移植到 C3 使用的 `jeandle-llvm`；C3 并不会自动使用另一套 openEuler LLVM。

| 编号 | 优化中文名 | 使能前提 | 使能/效果示例 | 架构范围 | 对 C3 是否有帮助 |
|---|---|---|---|---|---|
| 1 | HIP09/HIP12 CPU 调度模型 | AArch64 HiSilicon；使用 `-mcpu=hip09/hip12`，或 C3 正确识别 host CPU | 优化前：通用调度；优化后：启用 HIP09/HIP12 专用指令融合、流水线资源模型 | AArch64、HiSilicon 专用 | **有潜力**。若 C3 在对应硬件上使用该模型，可改善指令调度 |
| 2 | LDP/STP 成对访存优化 | AArch64；相关 patch 已移植；通常在 `-O2/-O3` codegen 阶段启用 | 优化前：`ldr x1,[p]` + `ldr x2,[p,#8]`；优化后：`ldp x1,x2,[p]` | AArch64 专用 | **潜在收益较高**。适合 C3 生成的相邻字段/数组访存，但当前 C3 LLVM 需确认是否包含 patch |
| 3 | 交错内存访问向量化 | `-O2/-O3` 向量化开启；循环存在规则交错访问 | 优化前：标量写 `dst[3*i]、dst[3*i+1]、dst[3*i+2]`；优化后：向量加载 + `shuffle` + 向量 store | 主要是 AArch64 后端增强 | **条件性有帮助**。需要 C3 IR 保留规则交错访问 |
| 4 | 首个不匹配字节循环向量化 | AArch64 loop-idiom pass 开启；通常需要 SVE/scalable vector | 优化前：逐字节比较并提前 `return`；优化后：一次比较一批字节，再找第一个 mismatch lane | AArch64，主要针对 SVE | **条件性有帮助**。`Arrays.mismatch` 等 intrinsic 可能绕过该 pass |
| 5 | LoopVersioningLICM 重叠优化 | 需启用 `-loop-versioning-overlap`，并满足固定步长、单 load/store 等严格条件 | 优化前：每轮 `*dst = *src`；优化后：检测特定重叠关系后，将首次 load 提到循环外 | LLVM loop pass；当前实现偏 AArch64/HiSilicon | **当前帮助较小**。C3 只有生成类似 memcpy-loop IR 才可能命中 |
| 6 | malloc/free 合并 | `-enable-malloc-merge=true`；固定大小、不逃逸、唯一 free；HiSilicon 子架构 | 优化前：`malloc(16)` + `malloc(32)`；优化后：`malloc(48)` 后切分使用 | AArch64、HiSilicon 专用 | **基本无直接帮助**。Java 分配走 TLAB/GC，不是 libc `malloc` |
| 7 | 预取增强（range/PGO） | range intrinsic 需显式调用；PGO 版本需 ARM SPE、hints 文件及 `AArch64InsertPrefetch` | 优化前：`ldr a[i]`；优化后：提前插入 `prfm a[i+64]` | 主要是 AArch64 | **普通静态预取可能有帮助**；PGO 自动预取当前 C3 没有直接接入证据 |
| 8 | Pseudo Probe / ICP profile 支持 | 需生成 pseudo probe，并接入 `perf/ARM SPE → llvm-profgen → SamplePGO` | 间接调用 `fp(x)`；profile 显示目标为 `foo` 后，优化为 `if(fp==foo) foo(x); else fp(x)` | LLVM 通用机制，AArch64 有后端插入 | **当前无直接收益**。C3 使用 HotSpot MDO，未接入 LLVM SamplePGO |
| 9 | 字节序 load/store 减少 | 使用 `-aarch64-endianness-opts`；存在字节拼接/拆分模式 | 优化前：3 次 `ldrb`；优化后：`ldrh` + `ldrb` + `rev16` | AArch64 专用 | **收益有限且场景化**。只对 C3 生成的字节序转换代码有效 |
| 10 | ThinLTO SplitModule | 使用 ThinLTO，并启用相应 SplitModule patch | 优化前：一个大模块串行 backend；优化后：按调用图拆成多个 partition 并行编译 | LLVM/ThinLTO 通用机制 | **对 C3 运行时无帮助**。主要改善 AOT 编译时间和内存 |

优先级上，针对 C3 运行时性能，建议重点验证：

1. **LDP/STP 成对访存**
2. **HIP09/HIP12 调度模型**
3. **交错访问向量化**
4. **Loop idiom transform**

而 `malloc merge`、`ThinLTO SplitModule`、`Pseudo Probe` 当前基本属于**无直接 C3 运行时收益**的项目。