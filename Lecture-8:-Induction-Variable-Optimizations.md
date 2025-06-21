- 概念介绍
  - 支配集
  - 回边
- 功能
  - 用更简单的指令替换原来的计算方式。
  - 减少归纳变量的数目，降低寄存器压力。
  - 归纳变量替换，使变量和循环索引之间的关系变得明确，便于其他优化分析（如依赖性分析）
源码：llvm\lib\Transforms\Scalar\IndVarSimplify.cpp

- 参考
- https://heapdump.cn/article/4137887