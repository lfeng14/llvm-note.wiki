- 例子

```
cat provable.c
#include <stdio.h>
typedef int (*binop)(int, int);
int __attribute__((noinline)) op_add(int a, int b) { return a + b; }

static binop fp = op_add;            /* static，外部不可见，无人写它 */

int __attribute__((noinline)) loop(int n) {
    int s = 0;
    for (int i = 0; i < n; i++) s += fp(i, i + 1);
    return s;
}
int main(void) { printf("%d\n", loop(10)); return 0; }
```

```
cat written.c
#include <stdio.h>
typedef int (*binop)(int, int);
int __attribute__((noinline)) op_add(int a, int b) { return a + b; }

static binop g_op = op_add;          /* 改成 static */

int __attribute__((noinline)) loop(int n) {
    int s = 0;
    for (int i = 0; i < n; i++) s += g_op(i, i + 1);
    return s;
}
int main(int argc, char **argv) {
    g_op = (argc > 1) ? op_add : op_add;
    printf("%d\n", loop(10));
    return 0;
}
```

```
cat blocked.c 
#include <stdio.h>
typedef int (*binop)(int, int);
int __attribute__((noinline)) op_add(int a, int b) { return a + b; }

binop g_op = op_add;                 /* 外部链接，地址可被别处访问 */

int __attribute__((noinline)) loop(int n) {
    int s = 0;
    for (int i = 0; i < n; i++) s += g_op(i, i + 1);
    return s;
}
int main(int argc, char **argv) {
    g_op = (argc > 1) ? op_add : op_add;   /* 运行期写入 */
    printf("%d\n", loop(10));               /* ← 不透明调用夹在写与读之间 */
    return 0;
}
```

```
clang -O2  -S -emit-llvm provable.c -o after.ll

cat after.ll | grep call
  %9 = tail call i32 @op_add(i32 noundef %6, i32 noundef %8)
  %1 = tail call i32 @loop(i32 noundef 10)
  %2 = tail call i32 (ptr, ...) @printf(ptr noundef nonnull dereferenceable(1) @.str, i32 noundef %1)


clang -O2  -S -emit-llvm written.c -o after.ll

cat after.ll | grep call
  %9 = tail call i32 @op_add(i32 noundef %6, i32 noundef %8)
  %3 = tail call i32 @loop(i32 noundef 10)
  %4 = tail call i32 (ptr, ...) @printf(ptr noundef nonnull dereferenceable(1) @.str, i32 noundef %3)

clang -O2  -S -emit-llvm blocked.c -o after.ll

cat after.ll | grep call
  %10 = tail call i32 %8(i32 noundef %6, i32 noundef %9) #4
  %3 = tail call i32 @loop(i32 noundef 10)
  %4 = tail call i32 (ptr, ...) @printf(ptr noundef nonnull dereferenceable(1) @.str, i32 noundef %3)

clang -O2  -S -emit-llvm blocked.c -o after.ll

# 使能profile信息
clang -O2 -fprofile-generate blocked.c -o after && ./after
llvm-profdata merge default_179138780651530656_0.profraw -o prof.profdata
clang -O2 -fprofile-use=prof.profdata blocked.c -o after


clang -O2 -fprofile-use=prof.profdata blocked.c -S -emit-llvm -o after.ll
# 生成守卫
 7:                                                ; preds = %3, %18
  %8 = phi ptr [ %19, %18 ], [ %4, %3 ]
  %9 = phi i32 [ %11, %18 ], [ 0, %3 ]
  %10 = phi i32 [ %21, %18 ], [ 0, %3 ]
  %11 = add nuw nsw i32 %9, 1
  %12 = icmp eq ptr %8, @op_add
  br i1 %12, label %13, label %15, !prof !47

13:                                               ; preds = %7
  %14 = tail call i32 @op_add(i32 noundef %9, i32 noundef %11) #4
  br label %18

15:                                               ; preds = %7
  %16 = tail call i32 %8(i32 noundef %9, i32 noundef %11) #4
  %17 = load ptr, ptr @g_op, align 8, !tbaa !43
  br label %18

!47 = !{!"branch_weights", i32 10, i32 0}

# 禁用icp
clang -O2 -fprofile-use=prof.profdata blocked.c -S -emit-llvm -o after.ll -mllvm -disable-icp
# 未生成守卫
%10 = tail call i32 %8(i32 noundef %6, i32 noundef %9) #4, !prof !47
!47 = !{!"VP", i32 0, i64 10, i64 148587254767718166, i64 10}
```

- profile 间接调用类型
```
include/llvm/ProfileData/InstrProfData.inc#L203
/* For indirect function call value profiling, the addresses of the target
 * functions are profiled by the instrumented code. The target addresses are
 * written in the raw profile data and converted to target function name's MD5
 * hash by the profile reader during deserialization.  Typically, this happens
 * when the raw profile data is read during profile merging.
 *
 * For this remapping the ProfData is used.  ProfData contains both the function
 * name hash and the function address.
 */
VALUE_PROF_KIND(IPVK_IndirectCallTarget, 0, "indirect call target")
```

- 称为守卫条件
```
bool ICallPromotionAnalysis::isPromotionProfitable(uint64_t Count,
                                                   uint64_t TotalCount,
                                                   uint64_t RemainingCount) {
  return Count >= ICPMinimumCountThreshold &&
         Count * 100 >= ICPRemainingPercentThreshold * RemainingCount &&
         Count * 100 >= ICPTotalPercentThreshold * TotalCount;
}
```

- 默认三个守卫，如果要放开
```
clang -O2 -fprofile-use=nt4.profdata \
  -mllvm -icp-max-annotations=4 -mllvm -icp-max-prom=4   # 缺一不可
```