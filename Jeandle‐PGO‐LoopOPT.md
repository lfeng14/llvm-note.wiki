#### HotSpot C2有哪些基于PGO的Loop优化
```text
MDO Profile
      ↓
Branch Probability
      ↓
Trip Count Estimation
      ↓
Unroll / Peel / Unswitch
      ↓
RCE / Loop Predicate
      ↓
更少分支、更少检查、更高向量化机会
```

其中 **Trip Count 是整个 Loop Cost Model 的核心输入**，决定 Unroll、Peeling、RCE 和 Counted Loop 拆分是否值得执行。

PGO只是需要latch BB的branch weigths metadata ?
trip count（循环迭代次数）影响它们的收益评估，但不是它们成立的前提条件。

$$ \text{Trip Count} \approx \frac{\text{回边权重}}{\text{退出权重}} \quad (\text{即 } \frac{backedge}{exit}) $$

回边权重、推出边权重对应：branch weigths metadata
```
...
br i1 %5, label %6, label %10, !prof !36
...
!36 = !{!"branch_weights", i32 1001, i32 2}
```
---
C2 的循环优化从字节码解析阶段开始利用 Profile（MDO），贯穿 Loop 分析、Unroll、Peeling、RCE、Unswitch 等整个优化流水线。

###### 1. Profile 注入 IR

字节码解析阶段将 MDO 中的 taken/not-taken 计数写入 `IfNode::_prob` 和 `IfNode::_fcnt`。

* `Parse::dynamic_branch_prediction()`
* `Parse::branch_prediction()`

作用：

* 计算分支概率（Branch Probability）
* 计算执行频次（Execution Frequency）
* 为后续所有 Loop PGO 优化提供基础数据

---

###### 2. Trip Count 估算

`PhaseIdealLoop` 构建 `IdealLoopTree` 后，通过 Profile 估算循环平均迭代次数（Trip Count）。

* `IdealLoopTree::compute_profile_trip_cnt()`

作用：

* 推导平均迭代次数
* 决定是否拆分为 Pre/Main/Post Loop
* 为 Unroll、Peeling、RCE 提供成本模型输入

---

###### 3. Loop Unroll（循环展开）

* `policy_maximally_unroll()`
* `policy_unroll()`

利用 Trip Count：

* 小循环 → 完全展开（Full Unroll）
* 普通循环 → 2x/4x Unroll
* 控制展开后的 Node Budget
* 配合 SLP/Vectorization 提升并行度

---

###### 4. Loop Peeling（循环剥离）

* `policy_peeling()`
* `do_peeling()`

作用：

* 将第一次迭代单独剥离
* 消除循环头部冷分支
* 将稳定成立的条件转换为 Loop Predicate

收益：

```text
Loop 内分支
↓
Loop 外一次检查
↓
Loop Body 更干净
```

---

###### 5. Range Check Elimination（RCE）+ Loop Predicate

核心文件：

* `loopPredicate.cpp`
* `policy_range_check()`

作用：

* 将 Range Check / Null Check 提升到循环入口
* 利用 Profile 判断检查是否几乎总成功
* 主循环中彻底消除边界检查

失败时：

```text
Profile Guard
    ↓
Deoptimization
    ↓
Interpreter / Recompile
```

与 Jeandle 中：

* Reason_profile_predicated
* Reason_unstable_if

属于同类设计思想。

---

###### 6. Loop Unswitch（循环外提）

作用：

将循环内的 Loop-Invariant Branch 提到循环外：

```c
for (...) {
    if (flag) ...
}
```

↓

```c
if (flag)
    for (...)
else
    for (...)
```

Profile 用于：

* 判断是否值得复制循环体
* 选择 Hot Path
* 优化 Block Layout

---

###### 7. Counted Loop Limit Check 消除

通过：

* `insert_pre_post_loops()`

将：

```c
i < limit
```

从 Main Loop 中移出：

```text
Pre Loop
    ↓
Main Loop（无 Limit Check）
    ↓
Post Loop
```

Profile Trip Count 用于决定：

* 是否拆分循环
* 是否保留零次迭代保护
* Unroll 因子选择

#### 优化示例
- 当前的jeandle已经将branch_weights传递给llvm，所以我理解不需做其他
- C2 / LLVM PGO Loop 优化对照表

| # | C2 PGO 点                                  | 侧        | 文件                                                                                                                                                                                                                             | 函数 / 类                                                                                                                                                                                                                         |
| - | ----------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1 | 分支预测注入                                    | JDK      | `src/hotspot/share/jeandle/jeandleAbstractInterpreter.cpp`                                                                                                                                                                     | `attach_branch_weights (L1590)`<br>`attach_switch_weights (L1617)`<br>`attach_profile_branch_weights (L2484)`<br>调用点：`do_if_branch (L1752)`、`lookup_switch (L1894)`、`table_switch (L1929)`<br>`function_entry_count` 注入 (L958) |
| 2 | 循环识别 + trip count 估算                      | LLVM     | `llvm/lib/Analysis/LoopInfo.cpp`<br>`llvm/lib/Analysis/ScalarEvolution.cpp`<br>`llvm/lib/Analysis/BlockFrequencyInfo.cpp`<br>`llvm/lib/Analysis/BranchProbabilityInfo.cpp`<br>`llvm/include/llvm/Transforms/Utils/LoopUtils.h` | `LoopInfo`<br>`ScalarEvolution`<br>`BlockFrequencyInfo`<br>`BranchProbabilityInfo`<br>`getLoopEstimatedTripCount`                                                                                                              |
| 3 | 循环展开 (unroll)                             | LLVM     | `llvm/lib/Transforms/Scalar/LoopUnrollPass.cpp`                                                                                                                                                                                | `LoopUnrollPass`（含 `LoopFullUnroll`）                                                                                                                                                                                           |
| 4 | 循环剥离 (peeling)                            | LLVM     | `llvm/lib/Transforms/Utils/LoopPeel.cpp`                                                                                                                                                                                       | `peelLoop`                                                                                                                                                                                                                     |
| 5 | Range check elimination + loop predicates | 两侧       | JDK：`src/hotspot/share/jeandle/jeandleAbstractInterpreter.cpp`<br>LLVM：`llvm/lib/Transforms/Scalar/InductiveRangeCheckElimination.cpp`<br>`llvm/lib/Transforms/Scalar/LoopPredication.cpp`                                     | JDK：`emit_profile_guard` / `emit_profile_uncommon_trap_guard (L2492+)`、`try_emit_unstable_if_trap`、`do_if_branch` RC 发射点<br>LLVM：`InductiveRangeCheckElimination`、`LoopPredication`                                            |
| 6 | Loop unswitching                          | LLVM     | `llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp`                                                                                                                                                                            | `SimpleLoopUnswitchPass`                                                                                                                                                                                                       |
| 7 | Counted loop limit check 消除               | LLVM（自动） | `llvm/lib/Transforms/Scalar/IndVarSimplify.cpp`<br>（配合 #2 ScalarEvolution + #3 unroll）                                                                                                                                         | `IndVarSimplify`                                                         

- Java exmpale
```
public class MinLoop {
    static int sink;

    // 1. 简单 counted loop —— 看 unroll / induction var simplify
    static int sumLoop(int n) {
        int s = 0;
        for (int i = 0; i < n; i++) {
            s += i;
        }
        return s;
    }

    // 2. 带数组访问 —— 看 RC + IRCE / LoopPredication
    static int arrLoop(int[] a) {
        int s = 0;
        for (int i = 0; i < a.length; i++) {
            s += a[i];
        }
        return s;
    }

    // 3. 循环内不变分支 —— 看 LoopUnswitch
    static int unswitchLoop(int[] a, boolean flag) {
        int s = 0;
        for (int i = 0; i < a.length; i++) {
            if (flag) s += a[i];
            else s -= a[i];
        }
        return s;
    }

    public static void main(String[] args) {
        int[] arr = new int[1024];
        for (int i = 0; i < arr.length; i++) arr[i] = i;
        // 大量预热以让 MDO 成熟
        for (int i = 0; i < 50_000; i++) {
            sink += sumLoop(100);
            sink += arrLoop(arr);
            sink += unswitchLoop(arr, true);
        }
        System.out.println("sink=" + sink);
    }
}
```
```
# /tmp/jeandle_loop_check/MinLoop.java 里有三个循环
export JAVA=/home/franz/src/jeandle-jdk/build/linux-aarch64-fastdebug/images/jdk/bin/java
javac MinLoop.java
$JAVA \
  -XX:+UnlockDiagnosticVMOptions -XX:+UseJeandleCompiler \
  -XX:+JeandleUseProfile \
  -XX:+JeandleDumpIR -XX:JeandleDumpDirectory=./dump \
  -XX:CompileCommand=compileonly,MinLoop::* \
  MinLoop
```
- un-opt
```

define hotspotcc i32 @"MinLoop_arrLoop([I)I"(ptr %0) #6 gc "hotspotgc" personality ptr @jeandle.personality !prof !2 {
entry:
  %OrigPcSlot = alloca i64, align 8
  br label %osr_migration

bci_4:                                            ; preds = %bci_13_boundary_check_pass, %osr_entry_check_locals_done
  %1 = phi ptr addrspace(1) [ %7, %osr_entry_check_locals_done ], [ %1, %bci_13_boundary_check_pass ]
  %2 = phi i32 [ %9, %osr_entry_check_locals_done ], [ %21, %bci_13_boundary_check_pass ]
  %3 = phi i32 [ %11, %osr_entry_check_locals_done ], [ %22, %bci_13_boundary_check_pass ]
  %4 = icmp eq ptr addrspace(1) %1, null
  br i1 %4, label %bci_6_null_check_fail, label %bci_6_null_check_pass, !make.implicit !3

bci_10:                                           ; preds = %bci_6_null_check_pass
  %5 = icmp eq ptr addrspace(1) %1, null
  br i1 %5, label %bci_13_null_check_fail, label %bci_13_null_check_pass, !make.implicit !3

bci_22:                                           ; preds = %bci_6_null_check_pass
  call hotspotcc void @jeandle.safepoint_poll() [ "deopt"(i32 23, i64 99, i32 0, i64 4294967395, i32 0, i64 8589934691, i32 0, i64 65546, i32 %2, i64 327695, ptr %OrigPcSlot) ]
  ret i32 %2

osr_migration:                                    ; preds = %entry
  %6 = getelementptr inbounds i8, ptr %0, i64 16
  %7 = load atomic ptr addrspace(1), ptr %6 unordered, align 8
  %8 = getelementptr inbounds i8, ptr %0, i64 8
  %9 = load atomic i32, ptr %8 unordered, align 4
  %10 = getelementptr inbounds i8, ptr %0, i64 0
  %11 = load atomic i32, ptr %10 unordered, align 4
  call void inttoptr (i64 260911223464976 to ptr)(ptr %0)
  br label %osr_entry_check_local_0

osr_entry_check_local_0:                          ; preds = %osr_migration
  %12 = call hotspotcc i1 @jeandle.checkcast(ptr inttoptr (i64 260906582419552 to ptr), ptr addrspace(1) %7)
  br i1 %12, label %osr_entry_check_locals_done, label %osr_entry_trap_block

osr_entry_trap_block:                             ; preds = %osr_entry_check_local_0
  %13 = call hotspotcc i32 (...) @llvm.experimental.deoptimize.i32(i32 -115) [ "deopt"(i32 4, i64 12, ptr addrspace(1) %7, i64 4294967306, i32 %9, i64 8589934602, i32 %11, i64 327695, ptr %OrigPcSlot) ]
  ret i32 %13

osr_entry_check_locals_done:                      ; preds = %osr_entry_check_local_0
  br label %bci_4

bci_6_null_check_pass:                            ; preds = %bci_4
  %14 = call hotspotcc i32 @jeandle.arraylength(ptr addrspace(1) %1)
  %15 = icmp sge i32 %3, %14
  br i1 %15, label %bci_22, label %bci_10, !prof !4

bci_6_null_check_fail:                            ; preds = %bci_4
  %16 = call hotspotcc i32 (...) @llvm.experimental.deoptimize.i32(i32 -10) [ "deopt"(i32 6, i64 12, ptr addrspace(1) %1, i64 4294967306, i32 %2, i64 8589934602, i32 %3, i64 65546, i32 %3, i64 4295032844, ptr addrspace(1) %1, i64 327695, ptr %OrigPcSlot) ]
  ret i32 %16

bci_13_null_check_pass:                           ; preds = %bci_10
  %17 = call hotspotcc i32 @jeandle.arraylength(ptr addrspace(1) %1)
  %18 = icmp uge i32 %3, %17
  br i1 %18, label %bci_13_boundary_check_fail, label %bci_13_boundary_check_pass

bci_13_null_check_fail:                           ; preds = %bci_10
  %19 = call hotspotcc i32 (...) @llvm.experimental.deoptimize.i32(i32 -10) [ "deopt"(i32 13, i64 12, ptr addrspace(1) %1, i64 4294967395, i32 0, i64 8589934602, i32 %3, i64 65546, i32 %2, i64 4295032844, ptr addrspace(1) %1, i64 8590000138, i32 %3, i64 327695, ptr %OrigPcSlot) ]
  ret i32 %19

bci_13_boundary_check_pass:                       ; preds = %bci_13_null_check_pass
  %array_element_base = getelementptr inbounds i8, ptr addrspace(1) %1, i32 24
  %array_element_address = getelementptr inbounds i32, ptr addrspace(1) %array_element_base, i32 %3
  %20 = load atomic i32, ptr addrspace(1) %array_element_address unordered, align 4
  %21 = add i32 %2, %20
  %22 = add i32 %3, 1
  call hotspotcc void @jeandle.safepoint_poll() [ "deopt"(i32 19, i64 12, ptr addrspace(1) %1, i64 4294967306, i32 %21, i64 8589934602, i32 %22, i64 327695, ptr %OrigPcSlot) ]
  br label %bci_4

bci_13_boundary_check_fail:                       ; preds = %bci_13_null_check_pass
  %23 = call hotspotcc i32 (...) @llvm.experimental.deoptimize.i32(i32 -26) [ "deopt"(i32 13, i64 12, ptr addrspace(1) %1, i64 4294967395, i32 0, i64 8589934602, i32 %3, i64 65546, i32 %2, i64 4295032844, ptr addrspace(1) %1, i64 8590000138, i32 %3, i64 327695, ptr %OrigPcSlot) ]
  ret i32 %23
}

declare hotspotcc void @__llvm_deoptimize(i32)

declare i32 @llvm.experimental.deoptimize.i32(...)

attributes #0 = { noinline "lower-phase"="0" }
attributes #1 = { "lower-phase"="0" }
attributes #2 = { noinline "lower-phase"="1" }
attributes #3 = { "lower-phase"="1" }
attributes #4 = { nocallback nofree nounwind willreturn memory(argmem: write) }
attributes #5 = { nocallback nofree nosync nounwind willreturn memory(read) }
attributes #6 = { "disable-tail-calls"="true" }
attributes #7 = { "gc-leaf-function" }

!current-thread = !{!0}
!stack-pointer = !{!1}
!java-method-compilation = !{}

!0 = !{!"x28"}
!1 = !{!"sp"}
!2 = !{!"function_entry_count", i64 1101}
!3 = !{}
!4 = !{!"branch_weights", i32 1154, i32 1181889}
```
- opt
```
define hotspotcc i32 @"MinLoop_arrLoop([I)I"(ptr %0) local_unnamed_addr #1 gc "hotspotgc" personality ptr @jeandle.personality !prof !2 {
entry:
  %tls.base = call i64 @llvm.read_register.i64(metadata !0)
  %tls.base.ptr = inttoptr i64 %tls.base to ptr addrspace(2)
  %.tls.ptr = getelementptr inbounds i8, ptr addrspace(2) %tls.base.ptr, i64 ptrtoint (ptr addrspace(2) inttoptr (i64 1160 to ptr addrspace(2)) to i64)
  %OrigPcSlot = alloca i64, align 8
  %1 = getelementptr inbounds nuw i8, ptr %0, i64 16
  %2 = load atomic ptr addrspace(1), ptr %1 unordered, align 8
  %3 = getelementptr inbounds nuw i8, ptr %0, i64 8
  %4 = load atomic i32, ptr %3 unordered, align 8
  %5 = load atomic i32, ptr %0 unordered, align 8
  %statepoint_token = call token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (ptr)) inttoptr (i64 260911223464976 to ptr), i32 1, i32 0, ptr nonnull %0, i32 0, i32 0) [ "gc-live"(ptr addrspace(1) %2) ]
  %6 = call coldcc ptr addrspace(1) @llvm.experimental.gc.relocate.p1(token %statepoint_token, i32 0, i32 0) ; (%2, %2)
  %is_null.i = icmp eq ptr addrspace(1) %6, null
  br i1 %is_null.i, label %bci_6_null_check_fail, label %check_subtype.i

bci_22:                                           ; preds = %jeandle.safepoint_poll.exit, %bci_6_null_check_pass.lr.ph
  %.us-phi = phi i32 [ %4, %bci_6_null_check_pass.lr.ph ], [ %18, %jeandle.safepoint_poll.exit ]
  %7 = load volatile i64, ptr addrspace(2) %.tls.ptr, align 8
  %8 = and i64 %7, 1
  %.not.i40 = icmp eq i64 %8, 0
  br i1 %.not.i40, label %jeandle.safepoint_poll.exit42, label %do_safepoint.i41

do_safepoint.i41:                                 ; preds = %bci_22
  %9 = call i64 @llvm.read_register.i64(metadata !0)
  %10 = inttoptr i64 %9 to ptr
  %statepoint_token43 = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (ptr)) @safepoint_handler, i32 1, i32 0, ptr %10, i32 0, i32 0) [ "deopt"(i32 23, i64 99, i32 0, i64 4294967395, i32 0, i64 8589934691, i32 0, i64 65546, i32 %.us-phi, i64 327695, ptr %OrigPcSlot) ]
  br label %jeandle.safepoint_poll.exit42

jeandle.safepoint_poll.exit42:                    ; preds = %bci_22, %do_safepoint.i41
  ret i32 %.us-phi

check_subtype.i:                                  ; preds = %entry
  %klass_addr.i.i = getelementptr inbounds nuw i8, ptr addrspace(1) %6, i64 8
  %klass.i.i = load atomic ptr, ptr addrspace(1) %klass_addr.i.i unordered, align 8
  %is_same_klass.i.i = icmp eq ptr %klass.i.i, inttoptr (i64 260906582419552 to ptr)
  br i1 %is_same_klass.i.i, label %jeandle.check_instanceof.exit, label %check_primary_supers.i.i

check_primary_supers.i.i:                         ; preds = %check_subtype.i
  %super_check_offset.i.i = load atomic i32, ptr inttoptr (i64 260906582419576 to ptr) unordered, align 4
  %11 = sext i32 %super_check_offset.i.i to i64
  %super_check_addr.i.i = getelementptr inbounds i8, ptr %klass.i.i, i64 %11
  %super_check.i.i = load atomic ptr, ptr %super_check_addr.i.i unordered, align 8
  %is_super_match.i.i = icmp eq ptr inttoptr (i64 260906582419552 to ptr), %super_check.i.i
  br i1 %is_super_match.i.i, label %jeandle.check_instanceof.exit, label %check_secondary_supers.i.i

check_secondary_supers.i.i:                       ; preds = %check_primary_supers.i.i
  %has_secondary.i.i = icmp eq i32 %super_check_offset.i.i, 40
  br i1 %has_secondary.i.i, label %slow_path.i.i, label %jeandle.check_instanceof.exit

slow_path.i.i:                                    ; preds = %check_secondary_supers.i.i
  %secondary_supers_addr.i.i.i = getelementptr inbounds nuw i8, ptr %klass.i.i, i64 48
  %secondary_supers.i.i.i = load atomic ptr, ptr %secondary_supers_addr.i.i.i unordered, align 8
  %length.i.i.i = load atomic i32, ptr %secondary_supers.i.i.i unordered, align 4
  %base_addr.i.i.i = getelementptr inbounds nuw i8, ptr %secondary_supers.i.i.i, i64 8
  %scan_done.i.i2.i = icmp eq i32 %length.i.i.i, 0
  br i1 %scan_done.i.i2.i, label %jeandle.check_instanceof.exit, label %loop_body.i.i.i

scan_loop.i.i.i:                                  ; preds = %loop_body.i.i.i
  %next_index.i.i.i = add nuw i32 %index.i.i3.i, 1
  %scan_done.i.i.i = icmp eq i32 %next_index.i.i.i, %length.i.i.i
  br i1 %scan_done.i.i.i, label %jeandle.check_instanceof.exit, label %loop_body.i.i.i

loop_body.i.i.i:                                  ; preds = %scan_loop.i.i.i, %slow_path.i.i
  %index.i.i3.i = phi i32 [ %next_index.i.i.i, %scan_loop.i.i.i ], [ 0, %slow_path.i.i ]
  %12 = sext i32 %index.i.i3.i to i64
  %current_ptr.i.i.i = getelementptr ptr, ptr %base_addr.i.i.i, i64 %12
  %current_klass.i.i.i = load atomic ptr, ptr %current_ptr.i.i.i unordered, align 8
  %is_match.i.i.i = icmp eq ptr inttoptr (i64 260906582419552 to ptr), %current_klass.i.i.i
  br i1 %is_match.i.i.i, label %return_true.i.i.i, label %scan_loop.i.i.i

return_true.i.i.i:                                ; preds = %loop_body.i.i.i
  %secondary_super_cache_addr.i.i.i = getelementptr inbounds nuw i8, ptr %klass.i.i, i64 40
  store atomic ptr inttoptr (i64 260906582419552 to ptr), ptr %secondary_super_cache_addr.i.i.i unordered, align 8
  br label %jeandle.check_instanceof.exit

jeandle.check_instanceof.exit:                    ; preds = %check_subtype.i, %check_primary_supers.i.i, %check_secondary_supers.i.i, %slow_path.i.i, %scan_loop.i.i.i, %return_true.i.i.i
  %is_subtype1.i = phi i1 [ true, %return_true.i.i.i ], [ true, %check_primary_supers.i.i ], [ true, %check_subtype.i ], [ false, %check_secondary_supers.i.i ], [ false, %slow_path.i.i ], [ false, %scan_loop.i.i.i ]
  br i1 %is_subtype1.i, label %bci_6_null_check_pass.lr.ph, label %osr_entry_trap_block

osr_entry_trap_block:                             ; preds = %jeandle.check_instanceof.exit
  %safepoint_token = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (i32)) @__llvm_deoptimize, i32 1, i32 0, i32 -115, i32 0, i32 0) [ "deopt"(i32 4, i64 12, ptr addrspace(1) %6, i64 4294967306, i32 %4, i64 8589934602, i32 %5, i64 327695, ptr %OrigPcSlot), "gc-live"(ptr addrspace(1) %6) ]
  %13 = call coldcc ptr addrspace(1) @llvm.experimental.gc.relocate.p1(token %safepoint_token, i32 0, i32 0) ; (%6, %6)
  unreachable

bci_6_null_check_pass.lr.ph:                      ; preds = %jeandle.check_instanceof.exit
  %length_addr.i1 = getelementptr inbounds nuw i8, ptr addrspace(1) %6, i64 16
  %array_element_base = getelementptr inbounds nuw i8, ptr addrspace(1) %6, i64 24
  %length.i215 = load atomic i32, ptr addrspace(1) %length_addr.i1 unordered, align 4
  %.not16 = icmp slt i32 %5, %length.i215
  br i1 %.not16, label %bci_13_null_check_pass.preheader, label %bci_22, !prof !3

bci_13_null_check_pass.preheader:                 ; preds = %bci_6_null_check_pass.lr.ph
  %14 = sext i32 %5 to i64
  br label %bci_13_null_check_pass

bci_6_null_check_fail:                            ; preds = %entry
  %safepoint_token44 = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (i32)) @__llvm_deoptimize, i32 1, i32 0, i32 -10, i32 0, i32 0) [ "deopt"(i32 6, i64 12, ptr addrspace(1) null, i64 4294967306, i32 %4, i64 8589934602, i32 %5, i64 65546, i32 %5, i64 4295032844, ptr addrspace(1) null, i64 327695, ptr %OrigPcSlot) ]
  unreachable

bci_13_null_check_pass:                           ; preds = %bci_13_null_check_pass.preheader, %jeandle.safepoint_poll.exit
  %.048 = phi ptr addrspace(1) [ %length_addr.i1, %bci_13_null_check_pass.preheader ], [ %.149, %jeandle.safepoint_poll.exit ]
  %.0 = phi ptr addrspace(1) [ %6, %bci_13_null_check_pass.preheader ], [ %.1, %jeandle.safepoint_poll.exit ]
  %indvars.iv = phi i64 [ %14, %bci_13_null_check_pass.preheader ], [ %indvars.iv.next, %jeandle.safepoint_poll.exit ]
  %length.i217 = phi i32 [ %length.i215, %bci_13_null_check_pass.preheader ], [ %length.i2, %jeandle.safepoint_poll.exit ]
  %15 = phi i32 [ %4, %bci_13_null_check_pass.preheader ], [ %18, %jeandle.safepoint_poll.exit ]
  %16 = trunc nsw i64 %indvars.iv to i32
  %.not4 = icmp ugt i32 %length.i217, %16
  br i1 %.not4, label %bci_13_boundary_check_pass, label %bci_13_boundary_check_fail

bci_13_boundary_check_pass:                       ; preds = %bci_13_null_check_pass
  %array_element_base.remat = getelementptr inbounds nuw i8, ptr addrspace(1) %.0, i64 24
  %array_element_address = getelementptr inbounds i32, ptr addrspace(1) %array_element_base.remat, i64 %indvars.iv
  %17 = load atomic i32, ptr addrspace(1) %array_element_address unordered, align 4
  %18 = add i32 %17, %15
  %indvars.iv.next = add nuw nsw i64 %indvars.iv, 1
  %19 = trunc nsw i64 %indvars.iv.next to i32
  %20 = load volatile i64, ptr addrspace(2) %.tls.ptr, align 8
  %21 = and i64 %20, 1
  %.not.i = icmp eq i64 %21, 0
  br i1 %.not.i, label %jeandle.safepoint_poll.exit, label %do_safepoint.i

do_safepoint.i:                                   ; preds = %bci_13_boundary_check_pass
  %22 = call i64 @llvm.read_register.i64(metadata !0)
  %23 = inttoptr i64 %22 to ptr
  %statepoint_token46 = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (ptr)) @safepoint_handler, i32 1, i32 0, ptr %23, i32 0, i32 0) [ "deopt"(i32 19, i64 12, ptr addrspace(1) %.0, i64 4294967306, i32 %18, i64 8589934602, i32 %19, i64 327695, ptr %OrigPcSlot), "gc-live"(ptr addrspace(1) %.0) ]
  %24 = call coldcc ptr addrspace(1) @llvm.experimental.gc.relocate.p1(token %statepoint_token46, i32 0, i32 0) ; (%.0, %.0)
  %length_addr.i1.remat = getelementptr inbounds nuw i8, ptr addrspace(1) %24, i64 16
  br label %jeandle.safepoint_poll.exit

jeandle.safepoint_poll.exit:                      ; preds = %bci_13_boundary_check_pass, %do_safepoint.i
  %.149 = phi ptr addrspace(1) [ %.048, %bci_13_boundary_check_pass ], [ %length_addr.i1.remat, %do_safepoint.i ]
  %.1 = phi ptr addrspace(1) [ %.0, %bci_13_boundary_check_pass ], [ %24, %do_safepoint.i ]
  %length.i2 = load atomic i32, ptr addrspace(1) %.149 unordered, align 4
  %25 = sext i32 %length.i2 to i64
  %.not = icmp slt i64 %indvars.iv.next, %25
  br i1 %.not, label %bci_13_null_check_pass, label %bci_22, !prof !4

bci_13_boundary_check_fail:                       ; preds = %bci_13_null_check_pass
  %safepoint_token47 = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (i32)) @__llvm_deoptimize, i32 1, i32 0, i32 -26, i32 0, i32 0) [ "deopt"(i32 13, i64 12, ptr addrspace(1) %.0, i64 4294967395, i32 0, i64 8589934602, i32 %16, i64 65546, i32 %15, i64 4295032844, ptr addrspace(1) %.0, i64 8590000138, i32 %16, i64 327695, ptr %OrigPcSlot), "gc-live"(ptr addrspace(1) %.0) ]
  %26 = call coldcc ptr addrspace(1) @llvm.experimental.gc.relocate.p1(token %safepoint_token47, i32 0, i32 0) ; (%.0, %.0)
  unreachable
}

declare i32 @llvm.experimental.deoptimize.i32(...)

declare void @__tmp_use(...)

declare token @llvm.experimental.gc.statepoint.p0(i64 immarg, i32 immarg, ptr, i32 immarg, i32 immarg, ...)

; Function Attrs: nocallback nofree nosync nounwind willreturn memory(none)
declare ptr addrspace(1) @llvm.experimental.gc.relocate.p1(token, i32 immarg, i32 immarg) #2

declare void @__llvm_deoptimize(i32)

attributes #0 = { nocallback nofree nosync nounwind willreturn memory(read) }
attributes #1 = { "disable-tail-calls"="true" }
attributes #2 = { nocallback nofree nosync nounwind willreturn memory(none) }

!current-thread = !{!0}
!stack-pointer = !{!1}
!java-method-compilation = !{}

!0 = !{!"x28"}
!1 = !{!"sp"}
!2 = !{!"function_entry_count", i64 1101}
!3 = !{!"branch_weights", i32 1153, i32 1}
!4 = !{!"branch_weights", i32 1180736, i32 1153}
```
- 可以看到IR 末尾attatch了循环的trip count信息，找个cpp例子验证权重信息是类似的
```
// loop.c
int main() {
    for(int i = 0; i < 1000; i++ ) {
        // 循环体为空
    }
    return 0;
}
```

```
clang -O0 -fprofile-instr-generate -S -emit-llvm loop.c -o loop.instr.ll
clang -O0 -fprofile-instr-generate loop.instr.ll -o loop.instr
./loop.instr
llvm-profdata merge -output=loop.profdata default.profraw
clang -O0 -fprofile-instr-use=loop.profdata -S -emit-llvm loop.c -o loop.opt.ll
cat loop.opt.ll
```

```
; Function Attrs: noinline nounwind optnone uwtable
define dso_local i32 @main() #0 !prof !35 {
  %1 = alloca i32, align 4
  %2 = alloca i32, align 4
  store i32 0, ptr %1, align 4
  store i32 0, ptr %2, align 4
  br label %3

3:                                                ; preds = %7, %0
  %4 = load i32, ptr %2, align 4
  %5 = icmp slt i32 %4, 1000
  br i1 %5, label %6, label %10, !prof !36

6:                                                ; preds = %3
  br label %7

7:                                                ; preds = %6
  %8 = load i32, ptr %2, align 4
  %9 = add nsw i32 %8, 1
  store i32 %9, ptr %2, align 4
  br label %3, !llvm.loop !37

10:                                               ; preds = %3
  ret i32 0
}

attributes #0 = { noinline nounwind optnone uwtable "frame-pointer"="non-leaf" "no-trapping-math"="true" "stack-protector-buffer-size"="8" "target-cpu"="generic" "target-features"="+fp-armv8,+neon,+outline-atomics,+v8a,-fmv" }

!llvm.module.flags = !{!0, !29, !30, !31, !32, !33}
!llvm.ident = !{!34}

!0 = !{i32 1, !"ProfileSummary", !1}
!1 = !{!2, !3, !4, !5, !6, !7, !8, !9, !10, !11}
!2 = !{!"ProfileFormat", !"InstrProf"}
!3 = !{!"TotalCount", i64 1001}
!4 = !{!"MaxCount", i64 1000}
!5 = !{!"MaxInternalCount", i64 1000}
!6 = !{!"MaxFunctionCount", i64 1}
!7 = !{!"NumCounts", i64 2}
!8 = !{!"NumFunctions", i64 1}
!9 = !{!"IsPartialProfile", i64 0}
!10 = !{!"PartialProfileRatio", double 0.000000e+00}
!11 = !{!"DetailedSummary", !12}
!12 = !{!13, !14, !15, !16, !17, !18, !19, !20, !21, !22, !23, !24, !25, !26, !27, !28}
!13 = !{i32 10000, i64 1000, i32 1}
!14 = !{i32 100000, i64 1000, i32 1}
!15 = !{i32 200000, i64 1000, i32 1}
!16 = !{i32 300000, i64 1000, i32 1}
!17 = !{i32 400000, i64 1000, i32 1}
!18 = !{i32 500000, i64 1000, i32 1}
!19 = !{i32 600000, i64 1000, i32 1}
!20 = !{i32 700000, i64 1000, i32 1}
!21 = !{i32 800000, i64 1000, i32 1}
!22 = !{i32 900000, i64 1000, i32 1}
!23 = !{i32 950000, i64 1000, i32 1}
!24 = !{i32 990000, i64 1000, i32 1}
!25 = !{i32 999000, i64 1000, i32 1}
!26 = !{i32 999900, i64 1000, i32 1}
!27 = !{i32 999990, i64 1000, i32 1}
!28 = !{i32 999999, i64 1000, i32 1}
!29 = !{i32 1, !"wchar_size", i32 4}
!30 = !{i32 8, !"PIC Level", i32 2}
!31 = !{i32 7, !"PIE Level", i32 2}
!32 = !{i32 7, !"uwtable", i32 2}
!33 = !{i32 7, !"frame-pointer", i32 1}
!34 = !{!"Ubuntu clang version 18.1.3 (1ubuntu1)"}
!35 = !{!"function_entry_count", i64 1}
!36 = !{!"branch_weights", i32 1001, i32 2}             <==== 格式一样，同样用于计算trip count
!37 = distinct !{!37, !38}
!38 = !{!"llvm.loop.mustprogress"}
```