- java示例
```
public class VirtualCallDemo {

    interface Shape {
        int area(int x);
    }

    static final class Circle implements Shape {
        @Override
        public int area(int x) {
            return x + 1;
        }
    }

    // 只编译这个方法，IR 里能看到虚调
    static int dispatch(Shape shape, int x) {
        return shape.area(x);   // invokeinterface
    }

    public static void main(String[] args) {
        Shape[] shapes = new Shape[4];
        for (int i = 0; i < shapes.length; i++) {
            shapes[i] = new Circle();
        }
        int sum = 0;
        for (int r = 0; r < 5_000; r++) {
            for (Shape s : shapes) {
                sum += dispatch(s, 42);
            }
        }
        System.out.println("sum=" + sum);
    }
}
```

- 编译前后
```
cd /home/franz/src/jdk21-c3-jit/lab

javac VirtualCallDemo.java
mkdir -p ir-dump
rm -f ir-dump/VirtualCallDemo_dispatch*.ll

JAVA=/home/franz/src/jdk21-c3-jit/build/linux-aarch64-fastdebug/images/jdk/bin/java

# 禁止inline
$JAVA \
  -XX:+UnlockDiagnosticVMOptions \
  -XX:+UseJeandleCompiler \
  -XX:-Inline \
  -XX:+JeandleDumpIR \
  -XX:JeandleDumpDirectory=$PWD/ir-dump \
  -XX:-BackgroundCompilation \
  -Xbatch \
  -XX:-TieredCompilation \
  -Xcomp \
  -XX:CompileCommand=compileonly,VirtualCallDemo::dispatch \
  -XX:+PrintCompilation \
  VirtualCallDemo

```

- 优化前
```
define hotspotcc i32 @"VirtualCallDemo_dispatch(LVirtualCallDemo$Shape;I)I"(ptr addrspace(1) %0, i32 %1) #9 gc "hotspotgc" personality ptr @jeandle.personality {
entry:
  %OrigPcSlot = alloca i64, align 8
  br label %bci_0

bci_0:                                            ; preds = %entry
  %2 = icmp eq ptr addrspace(1) %0, null
  br i1 %2, label %bci_2_null_check_fail, label %bci_2_null_check_pass, !make.implicit !8

bci_2_null_check_pass:                            ; preds = %bci_0
  %3 = invoke hotspotcc i32 @"__jeandle_dynamic_call.VirtualCallDemo$Shape_area(I)I"(ptr addrspace(1) %0, i32 %1) #12 [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 327695, ptr %OrigPcSlot) ]
          to label %bci_2_normal_dest unwind label %bci_2_unwind_dest

bci_2_null_check_fail:                            ; preds = %bci_0
  %4 = call hotspotcc i32 (...) @llvm.experimental.deoptimize.i32(i32 -10) [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 65548, ptr addrspace(1) %0, i64 4295032842, i32 %1, i64 327695, ptr %OrigPcSlot) ]
  ret i32 %4

bci_2_unwind_dest:                                ; preds = %bci_2_null_check_pass
  %5 = landingpad i64
          cleanup
  %6 = load volatile ptr addrspace(1), ptr addrspace(2) inttoptr (i64 1352 to ptr addrspace(2)), align 8
  store volatile ptr addrspace(1) null, ptr addrspace(2) inttoptr (i64 1352 to ptr addrspace(2)), align 8
  %7 = call hotspotcc ptr @jeandle.current_thread()
  call hotspotcc void @install_exceptional_return(ptr addrspace(1) %6, ptr %7)
  ret i32 0

bci_2_normal_dest:                                ; preds = %bci_2_null_check_pass
  call hotspotcc void @jeandle.safepoint_poll() [ "deopt"(i32 7, i32 7, i64 99, i64 0, i64 4294967395, i64 0, i64 65546, i32 %3, i64 327695, ptr %OrigPcSlot) ]
  ret i32 %3
}
```
- noinline 优化
```
define hotspotcc i32 @"VirtualCallDemo_dispatch(LVirtualCallDemo$Shape;I)I"(ptr addrspace(1) %0, i32 %1) local_unnamed_addr #1 gc "hotspotgc" personality ptr @jeandle.personality {
entry:
  %tls.base = call i64 @llvm.read_register.i64(metadata !0)
  %tls.base.ptr = inttoptr i64 %tls.base to ptr addrspace(2)
  %.tls.ptr = getelementptr inbounds i8, ptr addrspace(2) %tls.base.ptr, i64 ptrtoint (ptr addrspace(2) inttoptr (i64 1352 to ptr addrspace(2)) to i64)
  %.tls.ptr7 = getelementptr inbounds i8, ptr addrspace(2) %tls.base.ptr, i64 ptrtoint (ptr addrspace(2) inttoptr (i64 1160 to ptr addrspace(2)) to i64)
  %OrigPcSlot = alloca i64, align 8
  %2 = icmp eq ptr addrspace(1) %0, null
  br i1 %2, label %bci_2_null_check_fail, label %check_subtype.i, !make.implicit !7

check_subtype.i:                                  ; preds = %entry
  %klass_addr.i.i = getelementptr inbounds nuw i8, ptr addrspace(1) %0, i64 8
  %narrow.i.i = load atomic i32, ptr addrspace(1) %klass_addr.i.i unordered, align 4
  %3 = zext i32 %narrow.i.i to i64
  %4 = or disjoint i64 %3, 309237645312
  %5 = inttoptr i64 %4 to ptr
  %is_same_klass.i.i = icmp eq i32 %narrow.i.i, 16778240
  br i1 %is_same_klass.i.i, label %bci_cha_2_check_receiver_pass, label %check_primary_supers.i.i

check_primary_supers.i.i:                         ; preds = %check_subtype.i
  %super_check_offset.i.i = load atomic i32, ptr inttoptr (i64 309254423576 to ptr) unordered, align 8
  %6 = sext i32 %super_check_offset.i.i to i64
  %super_check_addr.i.i = getelementptr inbounds i8, ptr %5, i64 %6
  %super_check.i.i = load atomic ptr, ptr %super_check_addr.i.i unordered, align 8
  %is_super_match.i.i = icmp eq ptr %super_check.i.i, inttoptr (i64 309254423552 to ptr)
  br i1 %is_super_match.i.i, label %bci_cha_2_check_receiver_pass, label %check_secondary_supers.i.i

check_secondary_supers.i.i:                       ; preds = %check_primary_supers.i.i
  %has_secondary.i.i = icmp eq i32 %super_check_offset.i.i, 40
  br i1 %has_secondary.i.i, label %slow_path.i.i, label %bci_cha_2_check_receiver_fail

slow_path.i.i:                                    ; preds = %check_secondary_supers.i.i
  %secondary_supers_addr.i.i.i = getelementptr inbounds nuw i8, ptr %5, i64 48
  %secondary_supers.i.i.i = load atomic ptr, ptr %secondary_supers_addr.i.i.i unordered, align 8
  %length.i.i.i = load atomic i32, ptr %secondary_supers.i.i.i unordered, align 4
  %base_addr.i.i.i = getelementptr inbounds nuw i8, ptr %secondary_supers.i.i.i, i64 8
  %scan_done.i.i2.i = icmp eq i32 %length.i.i.i, 0
  br i1 %scan_done.i.i2.i, label %bci_cha_2_check_receiver_fail, label %loop_body.i.i.i

loop_body.i.i.i:                                  ; preds = %slow_path.i.i, %continue_loop.i.i.i
  %index.i.i3.i = phi i32 [ %next_index.i.i.i, %continue_loop.i.i.i ], [ 0, %slow_path.i.i ]
  %7 = sext i32 %index.i.i3.i to i64
  %current_ptr.i.i4.i = getelementptr ptr, ptr %base_addr.i.i.i, i64 %7
  %current_klass.i.i.i = load atomic ptr, ptr %current_ptr.i.i4.i unordered, align 8
  %is_match.i.i.not.i = icmp eq ptr %current_klass.i.i.i, inttoptr (i64 309254423552 to ptr)
  br i1 %is_match.i.i.not.i, label %return_true.i.i.i, label %continue_loop.i.i.i

continue_loop.i.i.i:                              ; preds = %loop_body.i.i.i
  %next_index.i.i.i = add nuw i32 %index.i.i3.i, 1
  %scan_done.i.i.i = icmp eq i32 %next_index.i.i.i, %length.i.i.i
  br i1 %scan_done.i.i.i, label %bci_cha_2_check_receiver_fail, label %loop_body.i.i.i

return_true.i.i.i:                                ; preds = %loop_body.i.i.i
  %secondary_super_cache_addr.i.i.i = getelementptr inbounds nuw i8, ptr %5, i64 40
  store atomic ptr inttoptr (i64 309254423552 to ptr), ptr %secondary_super_cache_addr.i.i.i unordered, align 8
  br label %bci_cha_2_check_receiver_pass

bci_cha_2_check_receiver_fail:                    ; preds = %continue_loop.i.i.i, %slow_path.i.i, %check_secondary_supers.i.i
  %safepoint_token = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (i32)) @__llvm_deoptimize, i32 1, i32 0, i32 -33, i32 0, i32 0) [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 65548, ptr addrspace(1) %0, i64 4295032842, i32 %1, i64 327695, ptr %OrigPcSlot), "gc-live"(ptr addrspace(1) %0) ]
  unreachable

bci_cha_2_check_receiver_pass:                    ; preds = %return_true.i.i.i, %check_primary_supers.i.i, %check_subtype.i
  %statepoint_token = invoke hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 0, i32 4, ptr elementtype(i32 (ptr addrspace(1), i32)) @"VirtualCallDemo$Circle_area(I)I", i32 2, i32 0, ptr addrspace(1) nonnull %0, i32 %1, i32 0, i32 0) #4 [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 327695, ptr %OrigPcSlot), "gc-live"(ptr addrspace(1) %0) ]
          to label %bci_2_normal_dest unwind label %bci_2_unwind_dest

bci_2_null_check_fail:                            ; preds = %entry
  %safepoint_token2 = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (i32)) @__llvm_deoptimize, i32 1, i32 0, i32 -10, i32 0, i32 0) [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 65548, ptr addrspace(1) null, i64 4295032842, i32 %1, i64 327695, ptr %OrigPcSlot) ]
  unreachable

common.ret:                                       ; preds = %do_safepoint.i, %bci_2_normal_dest, %bci_2_unwind_dest
  %common.ret.op = phi i32 [ 0, %bci_2_unwind_dest ], [ %12, %bci_2_normal_dest ], [ %12, %do_safepoint.i ]
  ret i32 %common.ret.op

bci_2_unwind_dest:                                ; preds = %bci_cha_2_check_receiver_pass
  %8 = landingpad token
          cleanup
  %9 = load volatile ptr addrspace(1), ptr addrspace(2) %.tls.ptr, align 8
  store volatile ptr addrspace(1) null, ptr addrspace(2) %.tls.ptr, align 8
  %10 = call i64 @llvm.read_register.i64(metadata !0)
  %11 = inttoptr i64 %10 to ptr
  %statepoint_token4 = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (ptr addrspace(1), ptr)) @install_exceptional_return, i32 2, i32 0, ptr addrspace(1) %9, ptr %11, i32 0, i32 0) [ "gc-live"(ptr addrspace(1) %9) ]
  br label %common.ret

bci_2_normal_dest:                                ; preds = %bci_cha_2_check_receiver_pass
  %12 = call i32 @llvm.experimental.gc.result.i32(token %statepoint_token)
  %13 = load volatile i64, ptr addrspace(2) %.tls.ptr7, align 8
  %14 = and i64 %13, 1
  %.not.i = icmp eq i64 %14, 0
  br i1 %.not.i, label %common.ret, label %do_safepoint.i

do_safepoint.i:                                   ; preds = %bci_2_normal_dest
  %15 = call i64 @llvm.read_register.i64(metadata !0)
  %16 = inttoptr i64 %15 to ptr
  %statepoint_token6 = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (ptr)) @safepoint_handler, i32 1, i32 0, ptr %16, i32 0, i32 0) [ "deopt"(i32 7, i32 7, i64 99, i64 0, i64 4294967395, i64 0, i64 65546, i32 %12, i64 327695, ptr %OrigPcSlot) ]
  br label %common.ret
}
```
- +inline 优化后,将cycle_area 生成ir，内联进来

- cha 将从dynamic_call改为了llvm.experiment
```
bci_2_null_check_pass:                            ; preds = %bci_0
  %3 = invoke hotspotcc i32 @"__jeandle_dynamic_call.VirtualCallDemo$Shape_area(I)I"(ptr addrspace(1) %0, i32 %1) #12 [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 327695, ptr %OrigPcSlot) ]
          to label %bci_2_normal_dest unwind label %bci_2_unwind_dest

优化后：

bci_cha_2_check_receiver_pass:                    ; preds = %return_true.i.i.i, %check_primary_supers.i.i, %check_subtype.i
  %statepoint_token = invoke hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 0, i32 4, ptr elementtype(i32 (ptr addrspace(1), i32)) @"VirtualCallDemo$Circle_area(I)I", i32 2, i32 0, ptr addrspace(1) nonnull %0, i32 %1, i32 0, i32 0) #4 [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 327695, ptr %OrigPcSlot), "gc-live"(ptr addrspace(1) %0) ]
          to label %bci_2_normal_dest unwind label %bci_2_unwind_dest
```
