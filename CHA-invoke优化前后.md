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

# 1. 编译 Java
javac VirtualCallDemo.java

# 2. 跑 Jeandle 并 dump IR
mkdir -p ir-dump

JAVA=/home/franz/src/jdk21-c3-jit/build/linux-aarch64-fastdebug/images/jdk/bin/java

$JAVA \
  -XX:+UnlockDiagnosticVMOptions \
  -XX:+UseJeandleCompiler \
  -XX:+JeandleDumpIR \
  -XX:-Inline \
  -XX:JeandleDumpDirectory=$PWD/ir-dump \
  -XX:-BackgroundCompilation \
  -Xbatch \
  -XX:CompileCommand=compileonly,VirtualCallDemo::dispatch \
  -XX:CompileCommand=compileonly,VirtualCallDemo.main \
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
  %3 = getelementptr inbounds i8, ptr addrspace(1) %0, i32 8
  %4 = load ptr, ptr addrspace(1) %3, align 8
  %5 = icmp eq ptr %4, inttoptr (i64 652851807232 to ptr)
  br i1 %5, label %bci_2_profile_receiver_hit, label %bci_2_profile_receiver_miss, !prof !9

bci_2_null_check_fail:                            ; preds = %bci_0
  %6 = call hotspotcc i32 (...) @llvm.experimental.deoptimize.i32(i32 -10) [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 65548, ptr addrspace(1) %0, i64 4295032842, i32 %1, i64 327695, ptr %OrigPcSlot) ]
  ret i32 %6
  
bci_2_profile_receiver_hit:                       ; preds = %bci_2_null_check_pass
  %7 = invoke hotspotcc i32 @"VirtualCallDemo$Circle_area(I)I"(ptr addrspace(1) %0, i32 %1) #12 [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 327695, ptr %OrigPcSlot) ]
          to label %bci_2_normal_dest unwind label %bci_2_unwind_dest

bci_2_profile_receiver_miss:                      ; preds = %bci_2_null_check_pass
  %8 = call hotspotcc i32 (...) @llvm.experimental.deoptimize.i32(i32 -34) [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 65548, ptr addrspace(1) %0, i64 4295032842, i32 %1, i64 327695, ptr %OrigPcSlot) ]
  ret i32 %8

bci_2_unwind_dest:                                ; preds = %bci_2_profile_receiver_hit
  %9 = landingpad i64 
          cleanup
  %10 = load volatile ptr addrspace(1), ptr addrspace(2) inttoptr (i64 1352 to ptr addrspace(2)), align 8
  store volatile ptr addrspace(1) null, ptr addrspace(2) inttoptr (i64 1352 to ptr addrspace(2)), align 8
  %11 = call hotspotcc ptr @jeandle.current_thread()
  call hotspotcc void @install_exceptional_return(ptr addrspace(1) %10, ptr %11)
  ret i32 0
  
bci_2_normal_dest:                                ; preds = %bci_2_profile_receiver_hit
  call hotspotcc void @jeandle.safepoint_poll() [ "deopt"(i32 7, i32 7, i64 99, i64 0, i64 4294967395, i64 0, i64 65546, i32 %7, i64 327695, ptr %OrigPcSlot) ]
  ret i32 %7
} 
```
- noinline 优化
```
define hotspotcc i32 @"VirtualCallDemo_dispatch(LVirtualCallDemo$Shape;I)I"(ptr addrspace(1) %0, i32 %1) local_unnamed_addr #1 gc "hotspotgc" personality ptr @jeandle.personality {
entry:
  %tls.base = call i64 @llvm.read_register.i64(metadata !0)
  %tls.base.ptr = inttoptr i64 %tls.base to ptr addrspace(2)
  %.tls.ptr = getelementptr inbounds i8, ptr addrspace(2) %tls.base.ptr, i64 ptrtoint (ptr addrspace(2) inttoptr (i64 1352 to ptr addrspace(2)) to i64)
  %.tls.ptr6 = getelementptr inbounds i8, ptr addrspace(2) %tls.base.ptr, i64 ptrtoint (ptr addrspace(2) inttoptr (i64 1160 to ptr addrspace(2)) to i64)
  %OrigPcSlot = alloca i64, align 8
  %2 = icmp eq ptr addrspace(1) %0, null
  br i1 %2, label %bci_2_null_check_fail, label %bci_2_null_check_pass, !make.implicit !7

bci_2_null_check_pass:                            ; preds = %entry
  %3 = getelementptr inbounds nuw i8, ptr addrspace(1) %0, i64 8
  %4 = load ptr, ptr addrspace(1) %3, align 8
  %5 = icmp eq ptr %4, inttoptr (i64 893369975808 to ptr)
  br i1 %5, label %bci_2_profile_receiver_hit, label %bci_2_profile_receiver_miss, !prof !8

bci_2_null_check_fail:                            ; preds = %entry
  %safepoint_token = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (i32)) @__llvm_deoptimize, i32 1, i32 0, i32 -10, i32 0, i32 0) [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 65548, ptr addrspace(1) null, i64 4295032842, i32 %1, i64 327695, ptr %OrigPcSlot) ]
  unreachable

bci_2_profile_receiver_hit:                       ; preds = %bci_2_null_check_pass
  %statepoint_token = invoke hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 0, i32 4, ptr elementtype(i32 (ptr addrspace(1), i32)) @"VirtualCallDemo$Circle_area(I)I", i32 2, i32 0, ptr addrspace(1) nonnull %0, i32 %1, i32 0, i32 0) #4 [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 327695, ptr %OrigPcSlot), "gc-live"(ptr addrspace(1) %0) ]
          to label %bci_2_normal_dest unwind label %bci_2_unwind_dest

bci_2_profile_receiver_miss:                      ; preds = %bci_2_null_check_pass
  %safepoint_token1 = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (i32)) @__llvm_deoptimize, i32 1, i32 0, i32 -34, i32 0, i32 0) [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 65548, ptr addrspace(1) %0, i64 4295032842, i32 %1, i64 327695, ptr %OrigPcSlot), "gc-live"(ptr addrspace(1) %0) ]
  unreachable

common.ret:                                       ; preds = %do_safepoint.i, %bci_2_normal_dest, %bci_2_unwind_dest
  %common.ret.op = phi i32 [ 0, %bci_2_unwind_dest ], [ %10, %bci_2_normal_dest ], [ %10, %do_safepoint.i ]
  ret i32 %common.ret.op

bci_2_unwind_dest:                                ; preds = %bci_2_profile_receiver_hit
  %6 = landingpad token
          cleanup
  %7 = load volatile ptr addrspace(1), ptr addrspace(2) %.tls.ptr, align 8
  store volatile ptr addrspace(1) null, ptr addrspace(2) %.tls.ptr, align 8
  %8 = call i64 @llvm.read_register.i64(metadata !0)
  %9 = inttoptr i64 %8 to ptr
  %statepoint_token3 = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (ptr addrspace(1), ptr)) @install_exceptional_return, i32 2, i32 0, ptr addrspace(1) %7, ptr %9, i32 0, i32 0) [ "gc-live"(ptr addrspace(1) %7) ]
  br label %common.ret

bci_2_normal_dest:                                ; preds = %bci_2_profile_receiver_hit
  %10 = call i32 @llvm.experimental.gc.result.i32(token %statepoint_token)
  %11 = load volatile i64, ptr addrspace(2) %.tls.ptr6, align 8
  %12 = and i64 %11, 1
  %.not.i = icmp eq i64 %12, 0
  br i1 %.not.i, label %common.ret, label %do_safepoint.i

do_safepoint.i:                                   ; preds = %bci_2_normal_dest
  %13 = call i64 @llvm.read_register.i64(metadata !0)
  %14 = inttoptr i64 %13 to ptr
  %statepoint_token5 = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (ptr)) @safepoint_handler, i32 1, i32 0, ptr %14, i32 0, i32 0) [ "deopt"(i32 7, i32 7, i64 99, i64 0, i64 4294967395, i64 0, i64 65546, i32 %10, i64 327695, ptr %OrigPcSlot) ]
  br label %common.ret
}
```
- +inline 优化后
```
define hotspotcc i32 @"VirtualCallDemo_dispatch(LVirtualCallDemo$Shape;I)I"(ptr addrspace(1) captures(address_is_null) %0, i32 %1) local_unnamed_addr #1 gc "hotspotgc" personality ptr @jeandle.personality {
entry:
  %tls.base = call i64 @llvm.read_register.i64(metadata !0)
  %tls.base.ptr = inttoptr i64 %tls.base to ptr addrspace(2)
  %.tls.ptr = getelementptr inbounds i8, ptr addrspace(2) %tls.base.ptr, i64 ptrtoint (ptr addrspace(2) inttoptr (i64 1160 to ptr addrspace(2)) to i64)
  %OrigPcSlot = alloca i64, align 8
  %2 = icmp eq ptr addrspace(1) %0, null
  br i1 %2, label %bci_2_null_check_fail, label %bci_2_null_check_pass, !make.implicit !7

bci_2_null_check_pass:                            ; preds = %entry
  %3 = getelementptr inbounds nuw i8, ptr addrspace(1) %0, i64 8
  %4 = load ptr, ptr addrspace(1) %3, align 8
  %5 = icmp eq ptr %4, inttoptr (i64 652851807232 to ptr)
  br i1 %5, label %bci_2_profile_receiver_hit, label %bci_2_profile_receiver_miss, !prof !8

bci_2_null_check_fail:                            ; preds = %entry
  %safepoint_token = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (i32)) @__llvm_deoptimize, i32 1, i32 0, i32 -10, i32 0, i32 0) [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 65548, ptr addrspace(1) null, i64 4295032842, i32 %1, i64 327695, ptr %OrigPcSlot) ]
  unreachable

bci_2_profile_receiver_hit:                       ; preds = %bci_2_null_check_pass
  %6 = add i32 %1, 1
  %7 = load volatile i64, ptr addrspace(2) %.tls.ptr, align 8
  %8 = and i64 %7, 1
  %.not.i = icmp eq i64 %8, 0
  br i1 %.not.i, label %jeandle.safepoint_poll.exit, label %do_safepoint.i

do_safepoint.i:                                   ; preds = %bci_2_profile_receiver_hit
  %9 = call i64 @llvm.read_register.i64(metadata !0)
  %10 = inttoptr i64 %9 to ptr
  %statepoint_token = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (ptr)) @safepoint_handler, i32 1, i32 0, ptr %10, i32 0, i32 0) [ "deopt"(i32 7, i32 7, i64 99, i64 0, i64 4294967395, i64 0, i64 65546, i32 %6, i64 327695, ptr %OrigPcSlot) ]
  br label %jeandle.safepoint_poll.exit

jeandle.safepoint_poll.exit:                      ; preds = %bci_2_profile_receiver_hit, %do_safepoint.i
  ret i32 %6

bci_2_profile_receiver_miss:                      ; preds = %bci_2_null_check_pass
  %safepoint_token2 = call hotspotcc token (i64, i32, ptr, i32, i32, ...) @llvm.experimental.gc.statepoint.p0(i64 2882400000, i32 0, ptr elementtype(void (i32)) @__llvm_deoptimize, i32 1, i32 0, i32 -34, i32 0, i32 0) [ "deopt"(i32 2, i32 2, i64 99, i64 0, i64 4294967395, i64 0, i64 65548, ptr addrspace(1) %0, i64 4295032842, i32 %1, i64 327695, ptr %OrigPcSlot), "gc-live"(ptr addrspace(1) %0) ]
  unreachable
}

```

- 从invokecall改为了
