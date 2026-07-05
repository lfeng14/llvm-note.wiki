### 关键概念
-   **morphism** 表示：在这个虚调用点，运行时 **`this` 实际出现过几种不同的类型**。

    - 取值含义

    | morphism | 术语 | 意思 |
    |----------|------|------|
    | **1** | 单态 (monomorphic) | 几乎总是同一种类型，如总是 `Dog` |
    | **2** | 双态 (bimorphic) | 两种类型，如 `Dog` 和 `Cat` |
    | **0**（或未设置） | 多态 (polymorphic) | 三种及以上，或 profile 槽位不够用 |

    解释器/C1 在 MDO 里最多记 **2 种** receiver 类型（`TypeProfileWidth`，`MorphismLimit = 2`）。出现第 3 种时记不下，就当成多态处理。

    - 怎么算出来的

      `ciMethod::call_profile_at_bci` 里数 MDO 里填了几个非空的 receiver 槽：

      ```476:517:src/hotspot/share/ci/ciMethod.cpp
              for (uint i = 0; i < call->row_limit(); i++) {
                ciKlass* receiver = call->receiver(i);
                if (receiver == nullptr)  continue;
                morphism++;
              }
              ...
                   result._morphism = morphism;  // 只有 1 或 2 时才设置
      ```

    - C2 怎么用

      在 `call_generator` 里决定能不能做类型投机 inline：

      ```222:224:src/hotspot/share/opto/doCall.cpp
                (have_major_receiver || morphism == 1 ||
                 (morphism == 2 && UseBimorphicInlining))) {
      ```

      - **morphism == 1**：inline 一种类型，失败走 uncommon trap  
      - **morphism == 2**：两种都 inline（bimorphic inline），失败走慢路径  
      - **morphism == 0**：不做类型投机，走普通虚调用  

    - 和 site_count / receiver_count 的关系

      - **site_count**：调用点总共执行多少次  
      - **receiver_count**：某一种类型出现了多少次  
      - **morphism**：一共有几种类型（1、2，或更多归为 0）

      举例：`obj.foo()` 跑了 1000 次，900 次 `Dog`、100 次 `Cat` → morphism=2，receiver_count(0)=900，site_count=1000。
 

- call_generator结果：
  `CallGenerator::for_*` 工厂方法速查

  | 函数名 | 中文含义 | 生成的 IR 行为 |
  |--------|----------|----------------|
  | `for_inline` | 内联 | 递归 parse 被调方法字节码 |
  | `for_direct_call` | 直接调用 | 静态/已解析目标，无 vtable |
  | `for_virtual_call` | 虚调用 | vtable/itable 动态分派 |
  | `for_uncommon_trap` | 罕见陷阱 | miss 路径 deopt 回解释器 |
  | `for_guarded_call` | 带守卫的调用 | 先做 klass/subtype 检查，失败走 trap |
  | `for_predicted_call` | 预测分派 | klass 匹配走 hit，否则 miss（profile 去虚化核心） |
  | `for_predicated_intrinsic` | 条件 intrinsic | 条件成立走 intrinsic，否则 fallback |
  | `for_method_handle_call` | MH 调用 | `MethodHandle.invoke*` 专用 |
  | `for_late_inline` | 延迟内联 | 先发出调用，优化 pass 后再 inline |
  | `for_late_inline_virtual` | 延迟虚调用内联 | 虚调用 + 后续尝试 inline |

#### do_call流程图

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

#### call_generator流程图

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