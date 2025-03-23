#### 总体流程
- 词法解析
- 语法解析
- 语义解析
- 生成AST
- 生成ir(ir里面会调用scan_read write_print外部函数)
- 编译后执行，输出ir
- 交给后端llc，创建目标文件

#### 知识点
- 使用到的设计模式，访问者模式：将相同的操作放到一个visitor类里，然后根据入参来重载对应的visit。
```
  virtual void accept(ASTVisitor &V) override {
    V.visit(*this);
  }
```

#### 课后习题
- 练习不同表达式，比如支持括号等，加减乘除的优先级，输出告警信息，自己做个计算器。

#### 课后感言
你已经开发了第一个基于llvm的编译器

