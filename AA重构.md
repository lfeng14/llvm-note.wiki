**本地分支已用原生 TBAA（Type-Based Alias Analysis，基于类型的别名分析）处理普通 primitive 实例字段的访存。** JavaHeapAA 继续处理裸地址、动态数组下标、对象身份、精确 `Klass` 和调用副作用。

*Which Java AA facts do `dev` and the local branch use, where are they attached, and which can reuse TBAA?*

对照官方 `dev` `e8a9a6aa8c` 和本地 `25fb0e36a0`。本地基于 `f553dcc633`，两者之间的 `dev` 新增了 !337 锁粗化，下表涉及的 AA 规则没有变化。

| # | AA 分析场景（伪代码） | `dev` AA 事实或标识 | 本地 AA 事实或标识 | 挂载位置 | 动作 | TBAA 能否复用及当前状态 |
|---|---|---|---|---|---|---|
| 1 | `read(a.x)` 与 `write(b.y)`，`x/y` 是普通 primitive 实例字段 | `java-field-offset`、`java-field-size`、实际访问宽度 | 保留原事实，新增按**字段字节偏移和宽度**构建的 `!tbaa` | Java 标识在 GEP，`!tbaa` 在 `load/store` | 两笔访存的字段范围不相交时返回 `NoAlias`。 | **能，已用。** 自定义 Java 字段节点，复用原生 TBAA 的查询和合并。 |
| 2 | `read(a.ref1)` 与 `write(b.ref2)`，两笔是引用字段访问 | 结构化字段偏移、大小和实际访问宽度 | 沿用 `dev` | 字段 GEP | 根据已证明的引用槽位范围判断是否重叠。 | **部分能，未接入。** 已证明的普通引用槽位可以设计访问标签，GC 的读写效果仍由 JavaHeapAA 判断。 |
| 3 | `gep %Box, a, 0, 2` → `gep i8, a, 16`，或 GVN 合并两个等价字段 GEP | 字段标识在原 GEP 上 | 用 `JavaFieldProvenance` 保存等价改写的事实，合并时取共有事实 | 改写后或保留下来的 GEP | 保住字段偏移、大小及仍成立的 safepoint 事实。 | **访存侧能，已随 #1 生效。** 原 `load/store` 留下时可继续使用其 `!tbaa`，GEP 自身的事实仍由本地逻辑迁移。 |
| 4 | `select(c, &a.x, &b.x)` → `&select(c, a, b).x`，`phi` 同理 | 各输入 GEP 分别带字段事实 | InstCombine 在新 GEP 重建共有偏移、大小及满足条件的 safepoint 标识 | 合流后新建的 GEP | 验证各输入的对象相对偏移一致，再保留共有事实。 | **访存侧能。** 普通 primitive 字段已标记，地址合流继续用本地逻辑。 |
| 5 | `read(a[0])` 与 `write(b[1])`，或 `a[i]` 中 `i` 被折成 `0` | `java-array-element-offset`，满足条件时还有 `size`、`primitive` | InstCombine 把符合条件的动态元素地址重建为常量元素地址 | 元素 GEP | 按常量字节区间和实际访问宽度判断是否重叠。 | **能覆盖部分，未接入。** 固定槽位和数组存储类别可用合法的 TBAA 布局描述。 |
| 6 | `read(a[i])` 与 `write(b[j])`，查询点能证明 `i != j` | `java-array-element-dynamic`、`stride`，以及 GEP 的 SSA 下标 | 沿用 `dev` | 元素 GEP，`i/j` 是操作数 | 同一迭代内，数组数据起始偏移和步长一致且访问宽度不超过步长时，用下标不等推出 `NoAlias`。 | **不能替代下标证明。** TBAA 可描述元素类别，`i != j` 仍由 JavaHeapAA 判断。 |
| 7 | `read(a.x)` 与 `write(nativeAddr)` | `addrspace(0/1)`、`inbounds` 路径和类型或结构化访问证明 | 沿用 `dev` |  | 先确认 AS1 一侧确实是 Java 堆地址，再判定它和 native 地址不相交。 | **不能替代。** 当前使用地址空间和堆来源证明。 |
| 8 | `read(a.x)` 与 `write(b.x)`，`a/b` 的 `Klass` 不相容 | `java-klass`、`java-klass-exact`、支配查询点的类型检查，以及引用字段声明类型恢复 | 沿用 `dev` 的类型分析 | 引用 `load`、参数或调用返回值属性、类型检查或 `assume_java_type` | 判断两个基对象的类型范围是否相交，类型不相容时返回 `NoAlias`。 | **不能。** `!tbaa` 描述访问类别，基对象的运行时类型范围由 JavaType 提供。 |
| 9 | `r = load holder.ref` 带精确 `Klass`，GVN 用已有引用 `v` 替换 `r` | 精确类型在旧 `load` 上，等价 load 合并可保留双方一致的类型 | 转发时用 `jeandle.assume_java_type` 保住旧 `load` 的精确类型 | 原引用 `load` → `assume_java_type` 调用的返回值属性，压缩 oop 在已有解码后补 | 只把精确类型传给原 `load` 的使用者。 | **不能。** 即使保留访存标签，也需要给替代后的 SSA 引用恢复类型。 |
| 10 | `a = new A(); b = new A(); read(a.x); write(b.x)`，分配模板已内联 | 高层分配调用返回值的 `noalias`，可沿 `phi/select` 找来源 | 新增 `jeandle.fresh-allocation-return`，覆盖 TLAB 快路径和 runtime 慢路径 | `noalias` 在调用返回值，新标识在 `jeandle.tlab_allocation_result`、`new_instance/new_array` 的函数声明 | 沿合流值收集分配来源，两组来源无交集时返回 `NoAlias`。 | **不能。** 两个新对象的 `x` 可以共享同一个 TBAA 标签，分配来源继续由 JavaHeapAA 判断。 |
| 11 | `a2 = relocate(sp,a); b2 = relocate(sp,b); AA(a2.x,b2.x)` | 原引用 `a/b` 有类型与分配来源 | 从同一 statepoint、同一后继路径的两个 base oop 回溯原引用 |  | 复用重定位前的 `Klass` 和新分配来源证明。 | **不能替代。** 已支持上述回溯条件，跨 statepoint、跨迭代和派生指针未扩展。 |
| 12 | `read(a.x); safepoint(); read(a.x)`，也适用于合格的 primitive 数组元素 | `java-field-safepoint-invariant`、`java-array-element-primitive` 和可信 safepoint 契约 | 沿用 `dev`，字段地址改写时按 #3/#4 保留有效事实 | 字段或元素 GEP，runtime safepoint handler 有函数属性 | 对证明成立的范围返回 `Ref`，允许消除重复读，同时让退优化仍能观察此前的写入。 | **不能替代。** 这里需要表达某个 safepoint 对指定位置可读且不写。 |
| 13 | `read(a.ref); safepoint_poll(); read(a.ref)` | `java-field-safepoint-invariant` 的 `oop` 类别，普通完整引用 `load` 可带 `jeandle.logical-access` | 沿用 `dev` 的完整引用检查和高层 poll 契约 | 引用槽位 GEP，`load` 上的私有 `!alias.scope` | 证明完整 oop 的 Java 逻辑值跨高层 poll 不变时返回 `Ref`。 | **不能替代。** TBAA 标签无法表达逻辑引用值保持不变、物理地址仍可能被 GC 更新。 |
| 14 | `read(a.x)` 与 `check_instanceof(b)`，或与 `new_array(n)` / runtime 分配调用 | 可信调用及结构化字段事实，分配场景另需 `jeandle-allocation-without-jvmti` 等条件 | 沿用 `dev` | 字段或元素 GEP，调用及被调用函数属性 | 对符合条件的位置返回 `Ref`，分配场景还要求位置来自预先存在的函数参数。 | **不能用访问标签直接替代。** 已由 JavaHeapAA 的调用契约处理。 |
| 15 | `read(a.x)` 与 `pre_barrier(&b.ref)` / `post_barrier(b)` | `jeandle-java-heap-read/write`，pre-barrier 另有槽位类别和访问宽度 | 沿用 `dev` | 被调用函数属性，槽位宽度在 call site | post-barrier 对已证明的 Java 堆位置返回 `NoModRef`，pre-barrier 用槽位地址发起 AA 查询后返回 `Ref` 或 `NoModRef`。 | **不能直接替代。** pre-barrier 的槽位 `MemoryLocation` 由地址和宽度构造，没有 `!tbaa` 标签。 |
| 16 | `gep a.stableRef` 被等价改写，涉及 !335 的 holder | 无 `java-stable-field-holder` | 增加该标识的迁移规则，等价改写和合并只保留仍有效的 holder | 字段 GEP | 让已有的声明类证明经过受支持的 GEP 改写后仍可用。 | **不能替代。** 本地已预留标识迁移，!335 的生成与 AA 消费逻辑尚未接入。 |

**自定义 TBAA 可以定义节点 ID、类型层级和访问路径，标签结构和别名语义仍由 LLVM 规定。** LLVM 合并访存时保留双方共有的标签事实。一侧没有标签，合并后的访存就没有这份 TBAA 证明。当前本地实现的范围是 #1，以及 #3/#4 中仍保留原访存的情况。 [LLVM TBAA 文档](https://llvm.org/docs/LangRef.html#tbaa-metadata) · [LLVM 标签合并](/Users/feng/.codex/worktrees/javaheap-tbaa-high-frequency-20261209/jdk21-c3-jit/jeandle-llvm/llvm/lib/Analysis/TypeBasedAliasAnalysis.cpp:679)

[JavaHeapAA 查询入口](/Users/feng/.codex/worktrees/javaheap-tbaa-high-frequency-20261209/jdk21-c3-jit/jeandle-llvm/llvm/lib/Analysis/JavaHeapAliasAnalysis.cpp:1230) · [调用副作用查询](/Users/feng/.codex/worktrees/javaheap-tbaa-high-frequency-20261209/jdk21-c3-jit/jeandle-llvm/llvm/lib/Analysis/JavaHeapAliasAnalysis.cpp:1401) · [本地 TBAA 生成逻辑](/Users/feng/.codex/worktrees/javaheap-tbaa-high-frequency-20261209/jdk21-c3-jit/src/hotspot/share/jeandle/jeandleAbstractInterpreter.cpp:3458)