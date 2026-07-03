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
- 对比 ir/Lab_lab_1783059983265.ll  ir/Lab_lab_1783059983265_optimized.ll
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