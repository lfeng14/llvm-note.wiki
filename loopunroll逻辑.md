### overview
LLVM supports loop unrolling through pragmas in source code, allowing developers to guide the compiler's optimization decisions. These pragmas are typically used with Clang, the C/C++/Objective-C frontend for LLVM.
Key Pragmas for Loop Unrolling:
#pragma clang loop unroll(enable):
This pragma suggests to the compiler that it should attempt to unroll the loop. The extent of unrolling (full or partial) will depend on the compiler's cost model and analysis, unless further specified.
#pragma clang loop unroll(disable) or #pragma clang loop nounroll:
These pragmas explicitly instruct the compiler not to unroll the loop. This can be useful if unrolling a particular loop leads to performance degradation or increased code size without benefit.
#pragma clang loop unroll_count(N):
This pragma directs the compiler to unroll the loop by a specific factor N. The loop body will be duplicated N times, effectively reducing the number of loop iterations.
#pragma clang loop unroll(full):
This pragma instructs the compiler to attempt a complete unrolling of the loop. This is only possible if the loop's trip count (number of iterations) is known at compile time.
How LLVM interprets pragmas:
When these pragmas are encountered, Clang generates corresponding LLVM IR metadata, such as !llvm.loop.unroll.enable, !llvm.loop.unroll.count, or !llvm.loop.unroll.full. The LLVM LoopUnroll pass then uses this metadata to guide its unrolling decisions. While the pragmas provide strong hints, the compiler may still choose to deviate based on its internal cost model and other optimization considerations, especially if the suggested unrolling leads to performance issues or excessive code size. However, user-specified unroll pragmas are generally respected, particularly for fixed-iteration loops.

```
 clang -O0 -S -emit-llvm test.c -o - > test.ll
```
```
cat test.c
int main() {
  int i = 0;
  #pragma clang loop unroll_count(2)
  for (; i < 9; ++i) {
      printf("%d\n", i);
  }
  return 0;
}
```

### 1. 循环结构的核心基本块
以你的`for`循环为例（`for (int i = 0; i < 10; ++i) { ... }`），LLVM会将其拆分为以下逻辑块：

| 基本块       | 作用                                                                 |
|--------------|----------------------------------------------------------------------|
| **Preheader** | 循环的“前置块”，负责循环进入前的准备工作（如初始化），唯一跳转目标是Header。 |
| **Header**    | 循环的“头块”，包含循环条件判断（如`i < 10`），决定继续循环还是退出。       |
| **Loop Body** | 循环的“主体块”，执行循环内部逻辑（如`printf("%d\n", i)`）。              |
| **Latch**     | 循环的“尾块”，负责更新循环变量（如`i++`），然后跳回Header重新判断条件。    |
| **Exit**      | 循环的“退出块”，当循环条件不满足时（如`i >= 10`），从Header跳转至此，执行循环外逻辑。 |


### 2. 对应你的代码的LLVM IR结构示例
假设你的代码被编译为LLVM IR（简化版），其循环结构会类似这样（关键部分注释）：

```llvm
; Preheader：初始化循环变量i=0，然后跳转到Header
preheader:
  %i = alloca i32, align 4
  store i32 0, i32* %i, align 4  ; i = 0（初始化）
  br label %header               ; 跳转到Header

; Header：判断循环条件（i < 10）
header:
  %i_val = load i32, i32* %i, align 4  ; 加载当前i的值
  %cmp = icmp slt i32 %i_val, 10       ; 比较：i < 10？
  br i1 %cmp, label %loop_body, label %exit  ; 条件为真→执行循环体，假→退出

; Loop Body：循环主体（printf逻辑）
loop_body:
  %call = call i32 (i8*, ...) @printf(i8* getelementptr inbounds (...) "%d\n", i32 %i_val)
  br label %latch  ; 执行完主体后跳转到Latch

; Latch：更新循环变量（i++），然后跳回Header重新判断
latch:
  %i_add = add nsw i32 %i_val, 1  ; i = i + 1
  store i32 %i_add, i32* %i, align 4  ; 保存更新后的值
  br label %header  ; 跳回Header重新判断条件

; Exit：循环退出后执行的逻辑（如return 0）
exit:
  ret i32 0
```


### 3. 为什么要这样划分？
LLVM将循环拆分为这些结构化的基本块，是为了让优化Pass（如循环展开、向量化）能更高效地分析和修改循环：
- **Preheader** 确保循环只有一个入口，简化数据流分析；
- **Header** 集中存放循环条件，便于识别循环的“边界”；
- **Latch** 统一处理循环变量更新，便于优化递增逻辑（如强度削减）；
- **Exit** 确保循环只有一个出口，便于循环外的代码分析。


如果启用循环展开（如你用的`#pragma clang loop unroll_count(2)`），LLVM会在这个结构化基础上修改`Loop Body`和`Latch`，将多次循环体逻辑合并，同时调整循环条件和步长（如`i += 2`）。你可以通过`clang -S -emit-llvm -O1 your_code.c`生成IR，直接观察这些块的变化。