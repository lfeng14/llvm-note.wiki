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
- `Lab_lab` 优化前后差异表

  | 编号 | 差异 | 为何改动 | 备注（相关知识点） |
  |------|------|----------|------------------|
  | 1 | **模块范围**：`.ll` 含整份 template（~1135 行 runtime stub）；`_optimized.ll` 仅 `Lab_lab`（~81 行） | dump 时机不同：前者抽象解释器直出，后者 `llvm::jeandle::optimize(O3)` 后只保留本方法 | JeandleDumpIR 会出两个文件；优化 pass 在单函数视图上工作 |
  | 2 | **基本块结构**：`entry → bci_0 → bci_8` 三跳；优化后 `entry` 直接做 `x==0` 分支 | CFG 简化、块合并（SimplifyCFG 等） | 语义等价；`bci_*` 标签来自字节码 bci，优化后部分标签消失 |
  | 3 | **if (x==0) 条件**：`icmp ne` + 热边去 `bci_8` | 块合并后改成 `icmp eq` + 冷边去 trap | 逻辑对偶；PGO 权重顺序随之对调 |
  | 4 | **`branch_weights`**：`6784, 1` → `1, 6784` | 条件翻转后，prof 元数据按 **true/false  successor 顺序** 重挂 | `JeandleUseProfile` 默认 true；无 MDO 时 fallback 为 9:1 |
  | 5 | **x==0 冷路径**：仍是 `unstable_if_trap`，但无 `return 1` | **unstable-if 剪枝**：profile 显示该边几乎不走，不编译 `return 1` | 真触发则 deopt 回解释器执行 `return 1`；`-187` = `Reason_unstable_if` |
  | 6 | **trap 形态**：`deoptimize.i32` + `ret %4` | **RS4GC** 改为 `gc.statepoint` → `@__llvm_deoptimize` + `unreachable` | intrinsic 不能直接出 StackMap；`ret` 仅满足 IR 规则，运行时不返回 |
  | 7 | **trap 新增 `"gc-live"(%1)`** | statepoint 统一为 GC safepoint，pin 参数 oop | OopMap 走 `gc-live`；deopt bundle 管解释器帧还原 |
  | 8 | **deopt 栈顶 `%0` → `0`** | 走 `unstable_if_trap` 时已知 `x==0`，常量传播（CVP/SCCP） | deopt @ bci 3 时操作数栈上 int 为 0 |
  | 9 | **`helper(p)` 调用**：`invoke @Lab_helper` + `#12` 属性 | **Inline** 把 `helper` 展平为 `%1==null` 分支 | `#12`：`invokestatic`、`statepoint-id=0`、static_call patch 等 |
  | 10 | **helper 逻辑**：无显式 null 检查块 | 内联后 `icmp eq %1, null`；非 null 直跳返回路径 | `helper`：`p==null ? 0 : 1`；热路径 `o` 非 null → 恒为 1 |
  | 11 | **新增 `unstable_if_trap.i`** | 内联 helper 后，`p==null` 也是 profile 冷边，再剪枝为 deopt | deopt @ bci 11；bundle 带 **MethodType + helper method id**（inlinee scope） |
  | 12 | **异常路径 `bci_11_unwind_dest`**：landingpad + `install_exceptional_return` | 无 `invoke` 即无 unwind；EH 块被 DCE | Jeandle EH：TLS exception_oop → 改返回地址进异常 stub |
  | 13 | **正常返回路径**：`invoke` 返回 `%3` → poll → `ret %3` | 内联 + 常量折叠：非 null 路径 **`ret i32 1`** | 与 Java `return helper(p)` 在热路径上一致（`o` 非 null） |
  | 14 | **safepoint_poll**：`call @jeandle.safepoint_poll()` | **lower-phase** 展开为 TLS poll word + 分支 + statepoint | 根方法 **ireturn 前**必 poll；poll word 在 `JavaThread` TLS |
  | 15 | **poll 慢路径**：无（藏在 JavaOp 里） | 显式 `load` poll word → `do_safepoint.i` → `statepoint @safepoint_handler` | 快路径跳过 call；需 GC 时进 safepoint_handler |
  | 16 | **entry 增 TLS  setup** | safepoint_poll lower 需读 `JavaThread` poll 字段 | `read_register(x28)` + offset 1160；aarch64 TLS |
  | 17 | **deopt @ bci 14 栈值**：`i32 %3` → `i32 1` | helper 结果被常量折叠为 1 | bci 14 = `ireturn`；deopt 还原「栈顶有返回值 1」 |
  | 18 | **invoke deopt @ bci 11**：locals 多为 `T_ILLEGAL` | 内联后该 statepoint 挪到 `unstable_if_trap.i`，并补 inlinee 元数据 | dead local 用 `T_ILLEGAL+0` 不 pin 值 |
  | 19 | **函数属性**：无 → `local_unnamed_addr`；`%1` 增 `captures(address_is_null)` | LLVM 优化推断：函数无别名、参数可非 null 分析 | 利于内联和分支优化 |
  | 20 | **`@Lab_helper` declare** | 内联后函数体内无引用 | 优化 dump 只保留 live 声明 |
  | 21 | **StackMap** | 两版 IR 均无；优化后 statepoint 更多且 oop 位置变 | StackMap 在 **object file `.llvm_stackmaps`**，装 nmethod 时解析为 PcDesc/OopMap |
  | 22 | **`OrigPcSlot`** | 两版均为 `alloca`，均无 `store` | 仅占栈槽位；**deopt 运行时** `set_original_pc()` 写入 |


  控制流对照（Java → 两版 IR）

  ```text
  Java:
    if (x==0) return 1;
    return helper(o);   // o 非 null → 1

  优化前:
    x!=0? → invoke helper → poll → ret %3
    x==0? → deoptimize (无 return 1)

  优化后:
    x==0? → statepoint deopt
    x!=0 && p==null? → statepoint deopt (内联 helper 冷边)
    x!=0 && p!=null? → poll → ret 1
  ```

- 相关语义
```
grep -E 'deopt|statepoint|OrigPcSlot|experimental.deoptimize' $IR/Lab_lab_1783059983265.ll | head -20
declare hotspotcc void @__llvm_deoptimize(i32)
  %slow_alloc_obj = call hotspotcc ptr addrspace(1) @new_instance(ptr %klass, ptr %current_thread) [ "deopt"() ]
  %slow_array_oop = call hotspotcc ptr addrspace(1) @new_array(ptr %array_klass, i32 %length, ptr %current_thread) [ "deopt"() ]
  call hotspotcc void @safepoint_handler(ptr %3) [ "deopt"() ]
  %OrigPcSlot = alloca i64, align 8
  %3 = invoke hotspotcc i32 @"Lab_helper(Ljava/lang/Object;)I"(ptr addrspace(1) %1) #12 [ "deopt"(i32 11, i32 11, i64 99, i64 0, i64 4294967395, i64 0, i64 8589934691, i64 0, i64 12884901987, i64 0, i64 327695, ptr %OrigPcSlot) ]
  %4 = call hotspotcc i32 (...) @llvm.experimental.deoptimize.i32(i32 -187) [ "deopt"(i32 3, i32 3, i64 99, i64 0, i64 4294967308, ptr addrspace(1) %1, i64 8589934691, i64 0, i64 12884901987, i64 0, i64 65546, i32 %0, i64 327695, ptr %OrigPcSlot) ]
  call hotspotcc void @jeandle.safepoint_poll() [ "deopt"(i32 14, i32 14, i64 99, i64 0, i64 4294967395, i64 0, i64 8589934691, i64 0, i64 12884901987, i64 0, i64 65546, i32 %3, i64 327695, ptr %OrigPcSlot) ]
declare hotspotcc i32 @llvm.experimental.deoptimize.i32(...)
attributes #12 = { "bytecode"="invokestatic" "call-stub"="static_call" "declared-holder"="254246164514896" "monomorphic-target" "statepoint-id"="0" "statepoint-num-patch-bytes"="4" }

```