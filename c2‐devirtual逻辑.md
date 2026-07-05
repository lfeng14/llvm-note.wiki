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

  START --> INIT["读 MDO profile<br/>site_count / receiver_count"]
  INIT --> DTRACE{DTrace probes enabled?}

  DTRACE -->|yes| NO_INLINE["disable inline"]
  DTRACE -->|no| INTR

  NO_INLINE --> INTR

  INTR{allow_inline and allow_intrinsics?}

  INTR -->|yes| FIND["find intrinsic"]
  INTR -->|no| MH

  FIND --> HAS_INTR{intrinsic found?}

  HAS_INTR -->|yes| PRED
  HAS_INTR -->|no| MH

  PRED{intrinsic is predicated?}

  PRED -->|yes| RECUR1["fallback inline path"]
  PRED -->|no| VIRT_DISP

  RECUR1 --> MERGE_PRED["merge intrinsic + fallback"]

  VIRT_DISP{intrinsic needs virtual dispatch?}

  VIRT_DISP -->|yes| SAVE_INTR["save intrinsic cg"]
  VIRT_DISP -->|no| RET_INTR

  SAVE_INTR --> MH

  DELAY_VEC{delay vector inlining?}
  VIRT_DISP --> DELAY_VEC

  DELAY_VEC -->|yes| RET_LATE_VEC
  DELAY_VEC -->|no| RET_INTR

  RET_LATE_VEC["late vector inline"]
  RET_INTR["return intrinsic cg"]

  MH{MethodHandle intrinsic call?}

  MH -->|yes| RET_MH
  MH -->|no| ALLOW_INL

  RET_MH["method handle call path"]

  ALLOW_INL{inline allowed?}

  ALLOW_INL -->|no| FALLBACK
  ALLOW_INL -->|yes| STATIC

  STATIC{static bind or no dispatch?}

  STATIC -->|yes| OK_INLINE
  STATIC -->|no| PROFILE

  OK_INLINE --> CHECK{inline OK?}
  CHECK -->|yes| FOR_INLINE
  CHECK -->|no| PROFILE

  FOR_INLINE["build inline strategy"]

  GUARD{virtual/interface call?}

  FOR_INLINE --> GUARD

  GUARD -->|yes| GUARDED
  GUARD -->|no| SIMPLE

  GUARDED["guarded call + uncommon trap"]
  SIMPLE["direct inline"]

  PROFILE{has profile info?}

  PROFILE -->|yes| SPEC
  PROFILE -->|no| CHA

  SPEC["speculative receiver type"]

  SPEC --> RESOLVE_SPEC["resolve by speculation"]
  RESOLVE_SPEC --> RESOLVE_PROF

  RESOLVE_PROF{profile based dispatch}

  RESOLVE_PROF -->|monomorphic or major receiver| HIT
  RESOLVE_PROF -->|bimorphic| BI
  RESOLVE_PROF -->|other| CHA

  HIT["inline hot target"]
  BI["two target inline"]

  CHA{CHA or interface resolution}

  CHA -->|unique implementor| CHA_HIT
  CHA -->|no| FALLBACK

  CHA_HIT["CHA inline target"]

  FALLBACK["virtual or direct fallback"]

  style START fill:#e8f4fd
  style HIT fill:#d4edda
  style CHA_HIT fill:#d4edda
  style FALLBACK fill:#fff3cd
```

### 一句话

**先 CHA 尽量把调用变成非 dispatch；还是虚调用时，再用 profile 投机 devirtual；interface 还有一条 CHA 补救。** 不是「静态和 profile 各做一遍同一件事」，而是**静态绑定了就不走 profile 那条虚调用分支**。