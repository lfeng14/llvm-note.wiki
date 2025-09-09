LLVM 中的 **Pass** 是编译器优化和分析的核心单元，分为 **分析型 Pass（Analysis Pass）** 和 **优化型 Pass（Optimization Pass）**。分析型 Pass 负责收集程序信息（不修改 IR），优化型 Pass 基于这些信息修改 IR 以提升性能、减小体积等。对于初学者，建议先掌握以下核心 Pass，理解它们的作用和相互关系：


### 一、基础概念：Pass 的层级
LLVM Pass 按作用范围分为多个层级（从大到小）：  
- **ModulePass**：作用于整个模块（`Module`，对应一个编译单元，包含多个函数）；  
- **FunctionPass**：作用于单个函数（`Function`）；  
- **LoopPass**：作用于函数内的循环（`Loop`）；  
- **BasicBlockPass**：作用于基本块（`BasicBlock`，函数内的连续指令块）。  


### 二、核心分析型 Pass（Analysis Pass）
分析型 Pass 是优化的“眼睛”，它们收集的信息是优化 Pass 的决策依据。初学者需重点理解：  

#### 1. **支配树分析（Dominator Tree Analysis）**  
- **作用**：计算函数内基本块的“支配关系”（若从函数入口到基本块 B 的所有路径都经过 A，则 A 支配 B）。  
- **应用**：是循环识别、控制流优化（如 CFG 简化）、内存优化的基础。例如，循环的“循环头”（Loop Header）一定是循环内所有其他基本块的支配者。  
- **获取方式**：通过 `DominatorTreeAnalysis` 类，在优化 Pass 中可通过 `getAnalysis<DominatorTreeWrapperPass>()` 获取。  


#### 2. **循环分析（Loop Analysis）**  
- **作用**：识别函数内的循环结构（如 `for`、`while` 对应的 IR 结构），并分析循环属性（如是否是嵌套循环、是否有退出条件）。  
- **应用**：所有循环优化的前提（如循环展开、循环不变代码外提）。例如，`LoopInfo` 类可枚举函数内的所有循环。  
- **示例**：通过 `LoopInfo` 可判断一个基本块是否属于循环，或获取循环的入口/出口块。  


#### 3. **别名分析（Alias Analysis, AA）**  
- **作用**：判断两个指针是否“别名”（即指向同一块内存）。例如，`%p` 和 `%q` 是否可能指向同一地址。  
- **应用**：内存优化的核心（如删除冗余存储、重排内存操作）。例如，若 `%p` 和 `%q` 不别名，可安全地交换 `store i32 1, i32* %p` 和 `store i32 2, i32* %q` 的顺序。  
- **常见实现**：`BasicAA`（基础别名分析）、`SteensgaardAA`（快速但保守的分析）、`TBAA`（类型基于的别名分析）。  


#### 4. **调用图分析（Call Graph Analysis）**  
- **作用**：构建函数间的调用关系图（`CallGraph`），记录“谁调用了谁”（如 `A()` 调用 `B()`，则图中有一条 `A → B` 的边）。  
- **应用**：内联优化（决定哪些函数该被内联）、死函数消除（删除无人调用的函数）、跨函数分析（如全局优化）。  


#### 5. **基本块频率分析（Basic Block Frequency Info, BFI）**  
- **作用**：基于程序运行时的 Profile 数据，计算每个基本块的执行频率（热点程度）。  
- **应用**：指导优化优先级（优先优化高频执行的代码）。例如，热点基本块的指令重排可提升缓存利用率。  


### 三、核心优化型 Pass（Optimization Pass）
优化型 Pass 基于分析结果修改 IR，直接影响代码质量。初学者需掌握以下基础优化：  

#### 1. **死代码消除（Dead Code Elimination, DCE）**  
- **作用**：删除“死代码”——即不影响程序输出的代码（如未被使用的变量、不会执行的指令）。  
- **示例**：  
  ```llvm
  ; 优化前：%a 未被使用
  define i32 @foo() {
    %a = add i32 1, 2  ; 死代码
    ret i32 0
  }
  
  ; DCE 优化后：删除 %a 的定义
  define i32 @foo() {
    ret i32 0
  }
  ```  


#### 2. **常量传播（Constant Propagation）**  
- **作用**：将常量值“传播”到使用它的地方，简化计算。  
- **示例**：  
  ```llvm
  ; 优化前：%x 是常量 5
  define i32 @foo() {
    %x = add i32 2, 3    ; %x = 5（常量）
    %y = mul i32 %x, 4   ; 使用 %x
    ret i32 %y
  }
  
  ; 常量传播后：直接替换为常量计算
  define i32 @foo() {
    %y = mul i32 5, 4    ; 5*4=20
    ret i32 %y
  }
  ```  


#### 3. **指令组合（Instruction Combining）**  
- **作用**：合并或简化冗余指令，生成更高效的 IR。例如，将 `add i32 %a, 0` 简化为 `%a`，或 `mul i32 %a, 2` 替换为 `shl i32 %a, 1`（左移更高效）。  
- **示例**：  
  ```llvm
  ; 优化前：冗余指令
  define i32 @foo(i32 %a) {
    %b = add i32 %a, 5
    %c = add i32 %b, -5  ; 等价于 %a
    ret i32 %c
  }
  
  ; 指令组合后：简化为直接返回 %a
  define i32 @foo(i32 %a) {
    ret i32 %a
  }
  ```  


#### 4. **循环不变代码外提（Loop Invariant Code Motion, LICM）**  
- **作用**：将循环中“不变的代码”（每次迭代计算结果相同的代码）移到循环外，减少重复计算。  
- **示例**：  
  ```llvm
  ; 优化前：%c 在循环内重复计算（不变）
  define i32 @foo(i32 %n) {
  entry:
    br label %loop
  
  loop:
    %i = phi i32 [0, %entry], [%i+1, %loop]
    %c = add i32 10, 20  ; 循环不变（值为 30）
    %sum = add i32 %i, %c
    %exit = icmp slt i32 %i, %n
    br i1 %exit, label %loop, label %ret
  
  ret:
    ret i32 %sum
  }
  
  ; LICM 优化后：%c 移到循环外
  define i32 @foo(i32 %n) {
  entry:
    %c = add i32 10, 20  ; 外提后仅计算一次
    br label %loop
  
  loop:
    %i = phi i32 [0, %entry], [%i+1, %loop]
    %sum = add i32 %i, %c
    %exit = icmp slt i32 %i, %n
    br i1 %exit, label %loop, label %ret
  
  ret:
    ret i32 %sum
  }
  ```  


#### 5. **内联（Inlining）**  
- **作用**：将被调用函数的代码“嵌入”到调用点（替代函数调用指令），减少函数调用开销（如参数传递、栈操作）。  
- **示例**：  
  ```llvm
  ; 优化前：call 指令调用 @add
  define i32 @add(i32 %a, i32 %b) {
    %sum = add i32 %a, %b
    ret i32 %sum
  }
  
  define i32 @foo() {
    %x = call i32 @add(i32 2, i32 3)
    ret i32 %x
  }
  
  ; 内联后：@add 的代码直接嵌入 @foo
  define i32 @foo() {
    %sum = add i32 2, 3  ; 内联 @add 的逻辑
    ret i32 %sum
  }
  ```  


#### 6. **全局值编号（Global Value Numbering, GVN）**  
- **作用**：识别等价的表达式（计算结果相同），消除冗余计算。  
- **示例**：  
  ```llvm
  ; 优化前：两次相同的 add 计算
  define i32 @foo(i32 %a, i32 %b) {
    %x = add i32 %a, %b
    %y = add i32 %a, %b  ; 与 %x 等价
    %z = mul i32 %x, %y
    ret i32 %z
  }
  
  ; GVN 优化后：复用 %x 的结果，删除 %y
  define i32 @foo(i32 %a, i32 %b) {
    %x = add i32 %a, %b
    %z = mul i32 %x, %x  ; 复用 %x
    ret i32 %z
  }
  ```  


### 四、如何实践：通过 `opt` 工具运行 Pass
LLVM 提供 `opt` 工具可直接运行上述 Pass，方便观察效果。例如：  
```bash
# 对 input.ll 运行常量传播和死代码消除，输出优化后的 IR 到 output.ll
opt -constprop -dce input.ll -S -o output.ll

# 运行循环分析并打印循环信息（需先加载分析 Pass）
opt -disable-output -print-loops input.ll
```

通过 `opt -help` 可查看所有支持的 Pass，结合实际 IR 文件调试，能快速理解各 Pass 的作用。


### 总结
初学者应先掌握：  
- 分析型 Pass：支配树、循环分析、别名分析（理解“编译器如何看代码”）；  
- 优化型 Pass：死代码消除、常量传播、指令组合、内联（理解“编译器如何改代码”）。  

这些是 LLVM 优化的基础，后续复杂优化（如向量化、自动并行化）都依赖这些核心机制。