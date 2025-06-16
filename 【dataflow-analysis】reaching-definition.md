#### 关键字
- fundation problem
- transform function
- iterative algorithm
- pointer

#### 解决什么问题
- 对于每个定义，是否可以达到某个BB块。
- 经过reaching definition，不仅可以知道哪些变量会传播到某个BB块，还能知道是哪处的定义传播下来的。

#### 直观上理解
- 当前BB块
  - 生成新定义
  - 覆盖同名变量的定义
  - 传播前继BB块的定义
  - 转换方程为：out[b] = Gen[b] U (in[b]-Kill[b])
- 迭代更新原则：只要前继有变化则更新。

#### 如何做
- 构建流图，节点是BB块，边是控制流
- d1 d2 d3...表示赋值语句，kill表示当前BB块内相同变量涉及的赋值语句。也就是说迭代是讨论赋值语句的影响。
- 对于一个s语句：计算outs[s]=f(in[s])=gen[s] U (in[s] - kill[s]) ;kill表示
  - 实际计算中，只要in[B]不变则out[B]就不变;因为BB块内表达式不会变，所以gen、kill是常量，只剩下观察in。
- 最终为了了解某个definition能否达到某个p点。所以先计算到BB块然后再计算到某个赋值语句。
  
![image](https://github.com/user-attachments/assets/1fc2d825-7e44-487f-8d16-e91da64eb726)

- 具体例子 
![image](https://github.com/user-attachments/assets/68eb4978-9448-40d6-81db-b81be004ddbd)
每个out，表示对应definition会走到对应BB块结束，也就是下一个BB块的输入。
![image](https://github.com/user-attachments/assets/828d7969-5897-4cfa-a01c-58b58693525d)

  - 对于B1块，只有d1 d2会流入到B1块中。
控制流程只有这三种情况：串行、分支、汇聚。

#### 思考点
- 为什么最终会收敛 ？
  - transform函数: out[s] = gne[s] U (IN[s] - KILL[s]) 最终到达一个不动点。