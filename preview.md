<html><head></head><body><div><div><div>

|能力方向 | LLVM 21 社区状态 | openEuler 增强/差异 | ORC JIT 适用性 | 对 Jeandle 的价值 | 建议|
|-- | -- | -- | -- | -- | --|
|Instrumentation PGO | 已完整支持 | 主要是工具链易用性改进 | 中 | 可复用 profile consumer，但动态注册和代码卸载需适配 | 复用 LLVM 21，定制 JIT 采集端|
|分支权重/函数热度 | 已支持 branch_weights、entry count、ProfileSummary | 暂无关键独有增强 | 很高 | 可直接使用 JVM 分支计数和方法热度驱动 LLVM 优化 | 第一优先级|
|间接调用 Value Profiling | 已支持目标地址和调用频率画像 | 与动态类型画像结合有所增强 | 很高 | 可用于 Java 虚调用、接口调用的投机优化 | 第一优先级|
|间接调用提升 ICP | 已支持按 profile 将间接调用提升为带 guard 的直接调用 | 增加独立 ICP hot threshold，可放宽候选范围 | 很高 | 有利于直接调用、内联和后续常量传播 | 建议移植或在 Jeandle 中重实现|
|ICP 独立热度阈值 | LLVM 21 没有 | -profile-summary-cutoff-hot-icp | 很高 | 不改变全局 hot 标准，单独控制 ICP 激进度 | openEuler 增强中优先级最高|
|动态类型/Receiver Profile | LLVM 21 已有 C++ vtable TypeProf | openEuler 旧分支回合并扩展部分 ICP 行为 | 中 | Java 可借鉴，但不能直接套用 C++ vtable 模型 | 优先使用 JVM 自身 receiver-type profile|
|Vtable-based ICP | LLVM 21 已基本具备 | 支持额外场景和 llvm.public.type.test | 低到中 | 只有 Jeandle 生成 LLVM type metadata 时才生效 | 暂不优先移植|
|llvm.public.type.test ICP | LLVM 21 没有对应扩展 | openEuler 扩展 ICP 对该 intrinsic 的识别 | 低 | 依赖 ThinLTO/WPD 风格 IR，普通 Java JIT 很难直接受益 | 按 Jeandle IR 形态决定|
|SamplePGO/AutoFDO | 已完整支持 | 有少量工具和平台适配 | 中 | 可通过 perf 收集低开销样本，但 JIT 地址关联较复杂 | 第二阶段研究|
|CSSPGO | 已支持上下文敏感 SamplePGO | openEuler 对 AArch64 pseudo-probe 有修复 | 中到高 | 有利于按 Java 调用上下文区分同一方法热点 | AArch64 环境建议验证|
|AArch64 pseudo-probe | LLVM 21 的 AArch64 pipeline 未插入对应 pass | 增加 createPseudoProbeInserter() | 条件性高 | perf+CSSPGO 路线的重要基础 | AArch64 CSSPGO 原型中优先移植|
|ORC Perf/JITDump | LLVM 21 已有 PerfSupportPlugin | 没有发现关键 openEuler 独有增强 | 很高 | 可让 perf 识别 JIT 方法、代码地址和卸载事件 | 建议尽早接入|
|llvm-profgen 页大小 | LLVM 21 硬编码按 4 KiB 处理相关地址对齐 | openEuler 增加可配置 page size | 中 | AArch64 64 KiB 页环境可避免 sample 地址关联错误 | 使用 SamplePGO 时移植|
|.profraw 自动合并 | 需显式运行 llvm-profdata merge | Clang 支持直接读取 profraw 或目录并临时合并 | 低 | 仅简化离线流程，不提升优化质量 | 不建议优先移植|
|compiler-rt profile runtime | 已支持写出、重置及部分动态注册接口 | 暂无决定性的 JIT 增强 | 中 | 可用于 JIT 插桩，但必须解决代码卸载和 profile section 生命周期 | 需要 Jeandle 包装层|
|Stale-profile matching | LLVM 21 已有 SamplePGO stale matching | openEuler 旧分支有上游回合 | 中 | Java 方法频繁变化时有潜在帮助，但需要稳定方法标识 | 离线 SamplePGO 阶段再评估|
|热冷代码布局 | LLVM 21 的 PGO pipeline 已支持 | openEuler BOLT 有额外 AArch64 布局能力 | 高（LLVM pass）/低（BOLT） | LLVM IR/Machine pass 可直接使用；BOLT 不适合动态 code cache | 使用 LLVM 原生布局 pass|
|BOLT | LLVM 21 已有 BOLT | openEuler 有大量 AArch64、内核和插桩增强 | 很低 | 直接重排 JIT code 会影响 stack map、去优化和代码缓存管理 | 不建议直接用于 ORC JIT|

</div></div></div><p>总体建议是优先走：</p><pre dir="ltr"><code>JVM 运行时画像
→ LLVM IR profile metadata
→ ICP/内联/布局优化
→ ORC 热方法重编译</code></pre><p>而不是先走：</p><pre dir="ltr"><code>profraw
→ profdata
→ 重启 JVM
→ 重新 JIT</code></pre><p>前一条路线更符合 Jeandle 的分层编译、方法重编译和去优化机制。</p></body></html>