### 1. 进 `call_generator` 之前（静态优先）

`Parse::do_call` 先调 **`optimize_virtual_call` → `optimize_inlining`**（CHA）：

- `can_be_statically_bound` / `find_monomorphic_target` / exact receiver  
- 成功 → `call_does_dispatch = false`，`callee` 换成**具体方法**

这是**编译期静态去虚拟化**，不依赖 profile。

### 2. `call_generator` 内部（仍虚调用才走 profile）

| 顺序 | 条件 | 手段 |
|------|------|------|
| ① | `!call_does_dispatch` | 直接 **inline**（CHA 已绑定） |
| ② | 仍 `call_does_dispatch` | **Type Profile** → `PredictedCallGenerator` |
| ③ | 仍失败 + `invokeinterface` | 再试 **CHA 唯一 implementor** |
| ④ | 兜底 | `virtual_call` / `late_inline_virtual` |

```mermaid
flowchart TD
  A[Parse::do_call] --> B{invokevirtual / interface?}
  B -->|是| C[optimize_virtual_call / CHA]
  B -->|否| D[call_generator 静态/特殊调用]
  C --> E[Compile::call_generator]
  E --> F{Type Profile / CHA / 投机类型}
  F -->|单态/双态| G[PredictedCallGenerator]
  F -->|interface 唯一实现| H[for_guarded_call + CHA dep]
  F -->|失败| I[VirtualCallGenerator / LateInlineVirtual]
  G --> J[type_check_receiver]
  J -->|命中| K[inline / direct call]
  J -->|未命中| L[uncommon_trap 或 virtual call]
```

```mermaid
flowchart TD
  START([call_generator 入口]) --> PRE[读 profile / 打 log]
  PRE --> I1{allow_inline && allow_intrinsics?}

  I1 -->|是| INTR[find_intrinsic]
  INTR -->|命中| IRET{intrinsic 类型?}
  IRET -->|普通 intrinsic| RET_I[return intrinsic / late_inline]
  IRET -->|does_virtual_dispatch| HOLD[暂存 cg_intrinsic，继续往下]
  IRET -->|predicated| REC1[递归 call_generator 拼 predicated_intrinsic]

  I1 -->|否| MH
  HOLD --> MH
  REC1 --> MH

  MH{callee 是 MethodHandle?} -->|是| RET_MH[return for_method_handle_call]
  MH -->|否| AI{allow_inline?}

  AI -->|否| FALL
  AI -->|是| ND{call_does_dispatch == false?}

  ND -->|是| INLINE[InlineTree::ok_to_inline → for_inline]
  INLINE -->|成功| G1{invokevirtual 字节码?}
  G1 -->|是| RET_GI[return guarded_call + inline]
  G1 -->|否| RET_IN[return inline / late_inline 变体]

  ND -->|否| TP{虚调用 + profile + UseTypeProfile?}
  TP -->|单态/major/双态| PRED[resolve receiver → 递归 call_generator 得 hit_cg]
  PRED --> RET_PC[return PredictedCallGenerator<br/>klass check + hit / miss]

  TP -->|否| CHA{invokeinterface + 唯一 implementor?}
  CHA -->|是| RET_CHA[return guarded_call + CHA inline]

  CHA -->|否| I2{cg_intrinsic 还在?}
  I2 -->|是| RET_I2[return cg_intrinsic]

  I2 -->|否| FALL
  FALL{call_does_dispatch?}
  FALL -->|是| RET_V[return late_inline_virtual / virtual_call]
  FALL -->|否| RET_D[return direct_call ± guarded_call]
```

```mermaid
flowchart TD
  START(["Compile::call_generator<br/>选择本次调用的代码生成策略"])

  START --> INIT["读 MDO profile<br/>caller->call_profile_at_bci(bci)<br/>site_count / receiver_count"]
  INIT --> DTRACE{dtrace_method_probes?<br/>DTrace 探针开启?}
  DTRACE -->|是| NO_INLINE["allow_inline = false<br/>禁止内联"]
  DTRACE -->|否| INTR
  NO_INLINE --> INTR

  INTR{allow_inline && allow_intrinsics?<br/>允许内联且允许 intrinsic?}
  INTR -->|是| FIND["find_intrinsic(callee)<br/>查 intrinsic 表<br/>Math.sin / arraycopy 等"]
  FIND --> HAS_INTR{找到 intrinsic?}
  HAS_INTR -->|是| PRED{is_predicated?<br/>带前提条件的 intrinsic?}
  PRED -->|是| RECUR1["递归 call_generator<br/>找 fallback 内联路径"]
  RECUR1 --> MERGE_PRED["for_predicated_intrinsic<br/>条件成立走 intrinsic，否则走内联"]
  PRED -->|否| VIRT_DISP{does_virtual_dispatch?<br/>intrinsic 本身还要虚分派?}
  VIRT_DISP -->|是| SAVE_INTR["cg_intrinsic = cg<br/>暂存，先尝试 profile 去虚化"]
  VIRT_DISP -->|否| DELAY_VEC{should_delay_vector_inlining?<br/>向量 intrinsic 延迟内联?}
  DELAY_VEC -->|是| RET_LATE_VEC["return for_late_inline<br/>延迟内联队列"]
  DELAY_VEC -->|否| RET_INTR["return cg<br/>直接返回 intrinsic"]
  HAS_INTR -->|否| MH
  SAVE_INTR --> MH
  INTR -->|否| MH

  MH{callee->is_method_handle_intrinsic?<br/>MethodHandle 调用?}
  MH -->|是| RET_MH["return for_method_handle_call<br/>MH 专用路径（非普通内联）"]
  MH -->|否| ALLOW_INL

  ALLOW_INL{allow_inline?<br/>允许内联?}
  ALLOW_INL -->|否| FALLBACK
  ALLOW_INL -->|是| STATIC{!call_does_dispatch?<br/>已静态绑定 / 非虚分派?}

  STATIC -->|是| OK_INLINE["InlineTree::ok_to_inline<br/>检查深度/大小/递归等"]
  OK_INLINE --> CAN_INLINE{通过?}
  CAN_INLINE -->|是| FOR_INLINE["for_inline(callee)<br/>生成内联策略"]
  FOR_INLINE --> GUARD1{is_virtual_or_interface<br/>且非 static?<br/>优化过的虚调用需 receiver 约束?}
  GUARD1 -->|是| GUARDED1["for_guarded_call(holder, trap, inline)<br/>receiver 类型不对 → uncommon_trap"]
  GUARD1 -->|否| DELAY1{should_delay_*?<br/>String/Boxing/Vector 延迟内联?}
  GUARDED1 --> DELAY1
  DELAY1 -->|延迟| RET_LATE["return for_late_inline / for_string_late_inline 等"]
  DELAY1 -->|否| RET_INLINE["return 内联 CallGenerator"]
  CAN_INLINE -->|否| PROFILE

  STATIC -->|否| PROFILE

  PROFILE{call_does_dispatch && site_count>0 && UseTypeProfile?<br/>虚分派 + 有 profile?}
  PROFILE -->|是| SPEC{speculative_receiver_type<br/>IGVA 推测 receiver 类型?}
  SPEC -->|有且 trap 未超限| RESOLVE_SPEC["callee->resolve_invoke(spec_type)<br/>按推测类型解析具体方法<br/>morphism 强制为 1"]
  SPEC -->|无或失败| RESOLVE_PROF
  RESOLVE_SPEC --> RESOLVE_PROF

  RESOLVE_PROF{have_major_receiver || morphism==1<br/>|| morphism==2 && UseBimorphicInlining?<br/>major / 单态 / 双态?}
  RESOLVE_PROF -->|是| RESOLVE0["resolve_invoke(profile.receiver(0))<br/>解析第一个 profile receiver 的目标方法"]
  RESOLVE_PROF -->|否| CHA_IF
  RESOLVE0 --> HAS_RM{receiver_method != null?}
  HAS_RM -->|否| CHA_IF
  HAS_RM -->|是| HIT["递归 call_generator(receiver_method)<br/>为 hit 路径生成策略（通常内联）"]
  HIT --> HIT_OK{hit_cg != null?}
  HIT_OK -->|否| CHA_IF
  HIT_OK -->|是| BI{morphism==2 && UseBimorphicInlining?<br/>双态?}
  BI -->|是| NEXT["resolve_invoke(receiver(1))<br/>+ 递归 call_generator → next_hit_cg"]
  BI -->|否| MISS_SEL
  NEXT --> MISS_SEL

  MISS_SEL{单态/双态且 trap 未超限?<br/>too_many_traps_or_recompiles?}
  MISS_SEL -->|是| MISS_TRAP["for_uncommon_trap<br/>miss → deopt 重编译"]
  MISS_SEL -->|否| MISS_VIRT["for_late_inline_virtual<br/>或 for_virtual_call<br/>miss → 普通虚调用"]
  MISS_TRAP --> PRED2
  MISS_VIRT --> PRED2

  PRED2{next_hit_cg != null?<br/>双态第二条 fast path?}
  PRED2 -->|是| PRED_B["for_predicted_call(receiver(1), miss, next_hit)<br/>klass 匹配 → 第二目标"]
  PRED2 -->|否| PRED_A
  PRED_B --> PRED_A["for_predicted_call(receiver(0), miss, hit)<br/>klass 匹配 → 第一目标<br/>否则走 miss"]
  PRED_A --> RET_PRED["return PredictedCallGenerator"]
  PROFILE -->|否| CHA_IF

  CHA_IF{invokeinterface && call_does_dispatch?<br/>接口调用?}
  CHA_IF -->|是| UNIQUE["unique_implementor()<br/>接口唯一实现类 CHA"]
  UNIQUE --> HAS_UNI{有唯一实现?}
  HAS_UNI -->|是| CHA_TARGET["find_monomorphic_target<br/>找唯一 concrete 方法"]
  CHA_TARGET --> CHA_HIT["call_generator(cha_target) → hit_cg"]
  CHA_HIT --> CHA_GUARD["for_guarded_call(constraint, uncommon_trap, hit)<br/>类型检查 + 记录 dependency"]
  CHA_GUARD --> RET_CHA["return guarded CHA 策略"]
  HAS_UNI -->|否| INTR_FALL
  CHA_IF -->|否| INTR_FALL

  INTR_FALL{cg_intrinsic != null?<br/>之前暂存的虚分派 intrinsic?}
  INTR_FALL -->|是| RET_INTR2["return cg_intrinsic"]
  INTR_FALL -->|否| FALLBACK

  FALLBACK{call_does_dispatch?<br/>仍需虚分派?}
  FALLBACK -->|是| RET_VCALL["for_late_inline_virtual<br/>或 for_virtual_call<br/>普通虚调用（vtable/itable）"]
  FALLBACK -->|否| RET_DIRECT["for_direct_call<br/>直接调用 + 可选 for_guarded_call<br/>（CHA 已静态绑定的情况）"]

  style START fill:#e8f4fd
  style RET_PRED fill:#d4edda
  style RET_CHA fill:#d4edda
  style RET_INLINE fill:#d4edda
  style RET_VCALL fill:#fff3cd
  style RET_DIRECT fill:#fff3cd
```

### 一句话

**先 CHA 尽量把调用变成非 dispatch；还是虚调用时，再用 profile 投机 devirtual；interface 还有一条 CHA 补救。** 不是「静态和 profile 各做一遍同一件事」，而是**静态绑定了就不走 profile 那条虚调用分支**。