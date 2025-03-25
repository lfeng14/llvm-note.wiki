#### 总体流程
- 词法解析
- 语法解析
- 语义解析
- 生成AST
- 生成ir(ir里面会调用scan_read write_print外部函数)
- 编译后执行，输出ir
- 交给后端llc，创建目标文件

#### 流程设计
- 词法、语法检查后输出AST
- 语义根据AST，预检判断下一个是不是符号期望token
- 最后根据AST生成ir，未生成代码

#### 疑问一、如何做词法、语法解析

#### 疑问二、如何做语义解析


#### 知识点
- 使用到的设计模式，访问者模式：将相同的操作放到一个visitor类里，然后根据入参来重载对应的visit。
```
  virtual void accept(ASTVisitor &V) override {
    V.visit(*this);
  }
```
#### 操作
- 编译
```
makdir build && cd build
cmake -GNinja -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DLLVM_DIR=/home/luofeng/llvm-project/install/  ../
ninja
# 输出calc
```

- AST转为的ir
```
./src/calc "with a: a*3"
; ModuleID = 'calc.expr'
source_filename = "calc.expr"

@a.str = private constant [2 x i8] c"a\00"

define i32 @main(i32 %0, ptr %1) {
entry:
  %2 = call i32 @calc_read(ptr @a.str)
  %3 = mul nsw i32 %2, 3
  call void @calc_write(i32 %3)
  ret i32 0
}

declare i32 @calc_read(ptr)

declare void @calc_write(i32)
```
- 运行：
```
./calc "with a,b,c: c*(a+b)" | llc -filetype=obj -relocation-model=pic -o=expr.o
clang -o expr expr.o ../../rtcalc.c
./expr
Enter a value for a: 1
Enter a value for b: 2
Enter a value for c: 3
The result is: 9
```
#### 课后习题
- 练习不同表达式，比如支持括号等，加减乘除的优先级，输出告警信息，自己做个计算器。

#### 课后感言
你已经开发了第一个基于llvm的编译器

