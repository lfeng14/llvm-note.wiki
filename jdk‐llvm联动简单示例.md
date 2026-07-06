- java示例
  ```
  public class Lab {
      static int lab(int x, Object o) {
          int a = x;
          if (a == 0) {
              return 1;
          }
          Object p = o;
          return helper(p);
      }

      static int helper(Object p) {
          return p == null ? 0 : 1;
      }

      public static void main(String[] args) {
          Object o = new Object();
          int sum = 0;
          for (int i = 0; i < 20_000; i++) {
              sum += lab(i, o);
          }
          System.out.println("sum=" + sum);
      }
  }
  ```
- 测试命令
  ```
  export JDK=/home/franz/src/jdk21-c3-jit/build/linux-aarch64-fastdebug/jdk
  export IR=/home/franz/src/jdk21-c3-jit/lab/ir

  "$JDK/bin/java" \
    -XX:+UnlockDiagnosticVMOptions \
    -XX:+UseJeandleCompiler \
    -XX:-TieredCompilation \
    -Xbatch \
    -XX:+JeandleUseProfile \
    -XX:CompileCommand=compileonly,Lab::lab \
    -XX:+JeandleDumpIR \
    -XX:JeandleDumpDirectory="$IR" \
    Lab
  ```

- 对比llvm优化前ir：ir/Lab_lab_1783059983265.ll与优化后ir：ir/Lab_lab_1783059983265_optimized.ll
  ```
  define hotspotcc i32 @"Lab_lab(ILjava/lang/Object;)I"(i32 %0, ptr addrspace(1) align 8 "java-klass"="206158697032" %1) #9 gc "hotspotgc" personality ptr @jeandle.personality {
  entry:
    %OrigPcSlot = alloca i64, align 8
    br label %bci_0

  bci_0:                                            ; preds = %entry
    %2 = icmp ne i32 %0, 0
    br i1 %2, label %bci_8, label %unstable_if_trap, !prof !9

  bci_8:                                            ; preds = %bci_0
    %3 = invoke hotspotcc i32 @"Lab_helper(Ljava/lang/Object;)I"(ptr addrspace(1) %1) #12 [ "deopt"(i32 11, i32 11, i64 99, i64 0, i64 4294967395, i64 0, i64 8589934691, i64 0, i64 12884901987, i64 0, i64 327695, ptr %OrigPcSlot) ]
            to label %bci_11_normal_dest unwind label %bci_11_unwind_dest

  unstable_if_trap:                                 ; preds = %bci_0
    %4 = call hotspotcc i32 (...) @llvm.experimental.deoptimize.i32(i32 -187) [ "deopt"(i32 3, i32 3, i64 99, i64 0, i64 4294967308, ptr addrspace(1) %1, i64 8589934691, i64 0, i64 12884901987, i64 0, i64 65546, i32 %0, i64 327695, ptr %OrigPcSlot) ]
    ret i32 %4

  bci_11_unwind_dest:                               ; preds = %bci_8
    %5 = landingpad i64
            cleanup
    %6 = load volatile ptr addrspace(1), ptr addrspace(2) inttoptr (i64 1352 to ptr addrspace(2)), align 8
    store volatile ptr addrspace(1) null, ptr addrspace(2) inttoptr (i64 1352 to ptr addrspace(2)), align 8
    %7 = call hotspotcc ptr @jeandle.current_thread()
    call hotspotcc void @install_exceptional_return(ptr addrspace(1) %6, ptr %7)
    ret i32 0

  bci_11_normal_dest:                               ; preds = %bci_8
    call hotspotcc void @jeandle.safepoint_poll() [ "deopt"(i32 14, i32 14, i64 99, i64 0, i64 4294967395, i64 0, i64 8589934691, i64 0, i64 12884901987, i64 0, i64 65546, i32 %3, i64 327695, ptr %OrigPcSlot) ]
    ret i32 %3
  }
  ```
  llvm优化后：
  ```
  define hotspotcc i32 @"Lab_lab(ILjava/lang/Object;)I"(i32 %0, ptr addrspace(1) align 8 captures(address_is_null) "java-klass"="206158697032" %1) local_unnamed_addr #1 gc "hotspotgc" personality ptr @jeandle.personality {
  entry:
    %tls.base = call i64 @llvm.read_register.i64(metadata !0)
    %tls.base.ptr = inttoptr i64 %tls.base to ptr addrspace(2)
    %.tls.ptr = getelementptr inbounds i8, ptr addrspace(2) %tls.base.ptr, i64 ptrtoint (ptr addrspace(2) inttoptr (i64 1160 to ptr addrspace(2)) to i64)
    %OrigPcSlot = alloca i64, align 8
    %.not = icmp eq i32 %0, 0
    br i1 %.not, label %unstable_if_trap, label %bci_8, !prof !7

  bci_8:                                            ; preds = %entry
    %.not1 = icmp eq ptr addrspace(1) %1, null
    br i1 %.not1, label %unstable_if_trap.i, label %bci_11_normal_dest, !prof !8

  unstable_if_trap.i:                               ; preds = %bci_8
    %safepoint_token = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (i32)) @__llvm_deoptimize, i32 1, i32 0, i32 -187, i32 0, i32 0) [ "deopt"(i32 11, i32 11, i64 99, i64 0, i64 4294967395, i64 0, i64 8589934691, i64 0, i64 12884901987, i64 0, i64 327695, ptr %OrigPcSlot, i64 393233, i64 254246164518584, i32 1, i32 1, i64 99, i64 0, i64 65548, ptr addrspace(1) null) ]
    unreachable

  unstable_if_trap:                                 ; preds = %entry
    %safepoint_token3 = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (i32)) @__llvm_deoptimize, i32 1, i32 0, i32 -187, i32 0, i32 0) [ "deopt"(i32 3, i32 3, i64 99, i64 0, i64 4294967308, ptr addrspace(1) %1, i64 8589934691, i64 0, i64 12884901987, i64 0, i64 65546, i32 0, i64 327695, ptr %OrigPcSlot), "gc-live"(ptr addrspace(1) %1) ]
    unreachable

  bci_11_normal_dest:                               ; preds = %bci_8
    %2 = load volatile i64, ptr addrspace(2) %.tls.ptr, align 8
    %3 = and i64 %2, 1
    %.not.i = icmp eq i64 %3, 0
    br i1 %.not.i, label %jeandle.safepoint_poll.exit, label %do_safepoint.i

  do_safepoint.i:                                   ; preds = %bci_11_normal_dest
    %4 = call i64 @llvm.read_register.i64(metadata !0)
    %5 = inttoptr i64 %4 to ptr
    %statepoint_token = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (ptr)) @safepoint_handler, i32 1, i32 0, ptr %5, i32 0, i32 0) [ "deopt"(i32 14, i32 14, i64 99, i64 0, i64 4294967395, i64 0, i64 8589934691, i64 0, i64 12884901987, i64 0, i64 65546, i32 1, i64 327695, ptr %OrigPcSlot) ]
    br label %jeandle.safepoint_poll.exit

  jeandle.safepoint_poll.exit:                      ; preds = %bci_11_normal_dest, %do_safepoint.i
    ret i32 1
  }
  ```
-  `Lab_lab` 优化前后差异表

    （仅对比函数体；`.ll` 另含整份 template，` _optimized.ll` 只保留本函数。）

    | 编号 | 优化前 | 优化后 | 差异 | 为何改动 | 备注 |
    |:---:|--------|--------|------|----------|------|
    | 1 | `entry → bci_0` 两块 | `entry` 单块完成 `x==0` 判断 | 少一块，入口合并 | CFG 简化 / 块合并 pass | bci 标签块是抽象解释器按字节码切的，优化后可合并 |
    | 2 | `icmp ne %0, 0`，热边去 `bci_8` | `icmp eq %0, 0`，冷边去 trap | 条件取反 | InstCombine 等规范化 | 语义等价；配合 branch_weights 顺序对调 |
    | 3 | `branch_weights` 6784, 1（热=非零） | 1, 6784（冷=零在前） | 权重顺序反转 | 与 `eq/ ne` 对调一致 | 来自 MDO；`JeandleUseProfile` 默认 true |
    | 4 | `invoke @Lab_helper(%1)` + EH | `icmp eq %1, null` 内联 helper | 外部调用 → 空检查 | **Inline** pass | `helper` 仅 `p==null?0:1`，可内联 |
    | 5 | invoke 带 `#12`（statepoint-id 等） | 无 invoke | 调用点 metadata 消失 | 内联后无 call site | 装码 patch / reloc 针对 call；内联后不需要 |
    | 6 | `bci_11_unwind_dest` + landingpad | **无** unwind 块 | 异常路径删除 | 内联后无 `invoke` | 原 EH 仅服务 `helper` 调用 |
    | 7 | TLS 读 exception_oop + `install_exceptional_return` | 无 | 异常出口整段删掉 | 同上 | Jeandle EH：invoke unwind → 装异常返回 |
    | 8 | 冷边仅 `unstable_if_trap`（x==0） | 另增 `unstable_if_trap.i`（p==null） | 多一条 deopt 冷边 | 内联 helper 后暴露 null 检查 | profile 认为 p==null 也几乎不发生 |
    | 9 | x==0：`deoptimize.i32` + `ret %4` | `gc.statepoint` → `@__llvm_deoptimize` + `unreachable` | intrinsic → statepoint | **RS4GC** | trap 永不返回；`ret` 仅满足优化前 IR 规则 |
    | 10 | deopt @ bci **3**（if 处） | 同 bci 3 | bci 不变 | unstable-if 剪枝保留 if 锚点 | deopt 后解释器从 bci 3 重跑 → `return 1` |
    | 11 | deopt bundle 栈槽 `i32 %0` | 同槽 `i32 0` | SSA 常量折叠 | 到 trap 时已知 `%0==0` | CVP/SCCP 路径敏感优化 |
    | 12 | 无 `gc-live` | `"gc-live"(%1)` | 显式 pin oop | RS4GC 为 StackMap 建 OopMap | deopt bundle 管解释器帧；gc-live 管 GC |
    | 13 | helper null 路径：invoke 正常返回 0 | `unstable_if_trap.i` deopt @ bci **11** | 返回 0 → deopt | 冷边 uncommon_trap | 内联 deopt bundle 带 **MethodType + method id**（inlinee scope） |
    | 14 | `call @jeandle.safepoint_poll()` | TLS load poll word + 分支 + statepoint | JavaOp lower | SafepointPoll lowering + RS4GC | poll word 在 `JavaThread` 偏移 1160 |
    | 15 | safepoint 一条 call | 快路径跳过 / `do_safepoint.i` 慢路径 | 展开 fast/slow | 与 C1/C2 poll 类似 | 慢路径 `statepoint → safepoint_handler` |
    | 16 | deopt @ bci **14**，栈顶 `%3`（helper 返回值） | 同 bci 14，栈顶 **`i32 1`** | 返回值被常量化 | 内联 + 常量折叠 | 对应 Java `ireturn`；非 null 必为 1 |
    | 17 | `ret i32 %3` | `ret i32 1` | 动态返回 → 常量 | 热路径 `%1!=null` 时 helper 恒为 1 | 你的 main 里 `o` 非 null，热路径即全程序行为 |
    | 18 | 5 个基本块（含 EH） | 7 个块（含 poll 快慢路径） | 块数重排 | 内联增 trap、poll 展开 | 块名仍带 bci / 语义标签 |
    | 19 | `%OrigPcSlot = alloca`，无 store | 同 | 无变化 | 设计如此 | runtime deopt 时 `set_original_pc()` 写入 |
    | 20 | deopt 在 IR 层（operand bundle） | 同 + codegen 出 `.llvm_stackmaps` | IR 仍无 StackMap 文本 | StackMap 是 codegen 产物 | 装 nmethod 时 `parse_stackmap` → PcDesc/OopMap |
    | 21 | 无 TLS /setup | entry 读 `x28` + poll word 指针 | 新增 TLS 访问 | safepoint_poll lower | `!0 = !{"x28"}` = current thread reg |
    | 22 | 普通函数属性 `#9` | `local_unnamed_addr`；`captures(address_is_null)` | 附加 LLVM 属性 | 优化推断 | 利于别名分析 / 内联 |
    | 23 | 模块内 `declare @Lab_helper` | 函数体内无 helper 引用 | callee 消失 | 内联后 dead declare 被剥离 | dump 只含 `Lab_lab` |
    | 24 | x==0 冷边：无 `return 1` | 仍无 `return 1` | 冷边始终 deopt | **unstable-if 剪枝** | `return 1` 在解释器；JIT 赌 x≠0 |
    | 25 | 热路径：call helper + poll + ret | null 检查 + poll + `ret 1` | 调用开销消除 | O3 pipeline（inline、DCE 等） | 对应 `sum=20000` 的热路径 |

    控制流对照（简图）

    - **优化前：**
    ```text
    entry → bci_0: if x!=0 → bci_8: invoke helper → poll → ret %3
                        └→ unstable_if_trap (deopt, bci 3)
             bci_8 unwind → EH
    ```

    - **优化后：**
    ```text
    entry: if x==0 → unstable_if_trap (statepoint deopt, bci 3)
           else → bci_8: if p==null → unstable_if_trap.i (deopt, bci 11)
                      else → poll → ret 1
    ```

    相关 Pass / 文档（查代码用）

    | 改动类型 | 位置 |
    |----------|------|
    | 抽象解释器直出 | `jeandleAbstractInterpreter.cpp` |
    | O3 + RS4GC | `jeandle-llvm/llvm/lib/Jeandle/Pipeline.cpp` |
    | deoptimize → statepoint | `RewriteStatepointsForGC.cpp` |
    | StackMap 解析 | `jeandleCompiledCode.cpp` |
    | 文档 | `jeandle-docs/.../GC/Safepoint.md`、`.../deoptimize/Deoptimize.md` |

- invoke种类介绍
    | 字节码 | 指令 | 典型场景 | 小例子 |
    |--------|------|----------|--------|
    | **invokevirtual** | 虚方法调用 | 实例方法，按 **receiver 实际类型** 分派（vtable） | `dog.bark()` — 声明类型可能是 `Animal`，运行时走 `Dog.bark` |
    | **invokeinterface** | 接口方法调用 | 接口类型 receiver，按 **实际实现类** 分派（itable） | `Receiver r = new Dog(); r.dispatch(1);` |
    | **invokespecial** | 特殊调用 | `private`、`<init>` 构造、`super.xxx()` | `super(42);` 或同类 private 方法 |
    | **invokestatic** | 静态调用 | 无 receiver，类方法 | `Math.max(a, b);` |
    | **invokedynamic** | 动态链接调用 | 编译期不定目标，**bootstrap 在运行时** 绑定（lambda、MethodHandle、String concat 等） | `() -> x + 1` 编译后走 `invokedynamic` + `LambdaMetafactory` |

    - 补充对比（常混淆）

    | | invokevirtual | invokeinterface |
    |---|---------------|-----------------|
    | 声明 holder | 类 | 接口 |
    | 分派 | vtable | itable |
    | 例子 | `obj.toString()`（obj 是类类型） | `list.size()`（`List` 接口） |

    | | invokespecial | invokevirtual |
    |---|---------------|---------------|
    | 绑定 | 编译期绑定到 **固定实现** | 运行时多态 |
    | 例子 | `super.hashCode()` | `this.hashCode()`（子类可能 override） |

    - invokedynamic 例子（最短）

    ```java
    Runnable r = () -> System.out.println("hi");
    // javap 可见：invokedynamic run:()Ljava/lang/Runnable;
    r.run();
    ```

    **HotSpot 里一共 5 种 invoke 字节码**；Jeandle/C2 还会遇到 MethodHandle 的 `linkToVirtual` / `linkToInterface` 等 **intrinsic**，那是 MH 内部实现，不是第 6 种用户字节码。