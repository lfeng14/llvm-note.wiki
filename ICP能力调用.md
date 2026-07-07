

- include/llvm/ProfileData/InstrProfData.inc#L203
```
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

- 例子

```
cat provable.c
/* 变体 A：静态「可证明」—— fp 是 static、只在初始化赋值、地址未被取。
 * 编译器可证 fp 恒等于 op_add，应做无条件去虚化（无守卫、无回退、无需 PGO）。 */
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
/* 变体 C：介于 A/B 之间——把 g_op 改成 static，但其余和 B 一样（运行期写 + printf 夹中间）。
 * 关键差异：static 且地址未外泄 → printf / 间接调用的被调者都无法写 g_op，
 * 编译器有可能重新“证出” g_op == op_add。看编译器到底证不证得出。 */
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
/* 变体 B：静态「不可证明」—— g_op 外部链接，main 里先写再 printf 再 loop。
 * printf 是不透明外部调用，编译器必须保守假设它可能改写 g_op
 * （外部链接的全局，任何外部函数都能写），于是 loop 内 g_op 取值未知。
 * 这正是 icp_min.c 的形态：数据流证不出，只能靠 ICP 赌。 */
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

# 得加上pgo
clang -O2 -fprofile-generate blocked.c -o after && ./after
llvm-profdata merge default_179138780651530656_0.profraw -o prof.profdata
clang -O2 -fprofile-use=prof.profdata blocked.c -o after

# 生成守卫
 cat after.ll | grep call
  %14 = tail call i32 @op_add(i32 noundef %9, i32 noundef %11) #4
  %16 = tail call i32 %8(i32 noundef %9, i32 noundef %11) #4, !prof !48
  %3 = tail call i32 @loop(i32 noundef 10)
  %4 = tail call i32 (ptr, ...) @printf(ptr noundef nonnull dereferenceable(1) @.str, i32 noundef %3)
```