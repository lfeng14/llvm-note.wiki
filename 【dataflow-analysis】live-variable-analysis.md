##### 为什么需要
 - 分析变量在后面有没使用到，如果没有了，那么可以腾出寄存器给需要的变量使用。

##### 如何实现
 - 关注的是变量，所以bit mask标记的是变量。只要变量被使用到，则会一直传上去直到被重新负责并且不再使用。
 - 迭代更新原则：只要后继有变化则更新。   

![image](https://github.com/user-attachments/assets/10a1a2e1-d230-4cbc-95ff-76fb2e7b793e)

 - 为什么是后向遍历，因为在使用点往前推才知道变量的寄存器是否可以覆盖。
![image](https://github.com/user-attachments/assets/b54ff131-ce53-488d-80cd-24219fdd1102)

![image](https://github.com/user-attachments/assets/bc9474de-0176-4d1c-a9e0-a03503f20009)

![image](https://github.com/user-attachments/assets/3722a3ed-d725-4344-bcaf-41f3e1178d21)
 最终态，B1 100 1001表示x p k在B1 out是活跃的，其他是dead，比如y是dead寄存器可以覆盖。
