
![image](https://github.com/user-attachments/assets/33230eaf-96e6-4cf1-b160-016f84c3bd88)
![image](https://github.com/user-attachments/assets/ee86220a-8f9e-4da0-92bf-94bf889dbf36)
![image](https://github.com/user-attachments/assets/e09eff31-6a93-4469-ba25-1a298f57c217)


- 并非所有不变语句都能移动，移动条件
![image](https://github.com/user-attachments/assets/af01b7ac-28bb-4f37-8e27-58ee06454ce6)

- 该条件是循环优化中的一种启发式策略，通过牺牲部分安全性来换取性能提升，适用于变量生命周期明确且异常风险可控的场景。其核心是利用活跃变量分析和异常检测，在保证程序正确性的前提下，灵活放宽传统代码移动的严格限制。
  - 按照之前理解，语句只有dominate 出口才允许被外提；但如果变量在循环后未被继续使用则也允许外提。
  - 外提后不会引发异常，比如除0、数组访问这种。
![image](https://github.com/user-attachments/assets/5d16a5e1-19e0-4fd9-bff3-22dd9cb20d35)
- 除了语句外提，还可以提取公共子表达式到preheader计算，也能减少计算量。
  - 公共子表达式表达式外提后是否改变了循环内语义
  - 公共子表达式循环内需至少执行一次，否则可能导致性能劣化
![image](https://github.com/user-attachments/assets/9b14337f-c5cb-4c99-9269-f5aaa64cb201)
- Partial Redundancy Elimination (PRE)
  - 局部冗余转为完全冗余,然后当作公共子表达式来优化；左边路径相同语句计算两次，右边路径没有计算。
![image](https://github.com/user-attachments/assets/de661f7e-cf92-479c-aefa-2d2f6714b92f)
  - 哪里插入 ？ 
    - 不增加到其他路径p的计算量，否则引起性能劣化。实际影响寄存器生命周期长度，增加拷贝，引入依赖导致优化策略的局限性。
   
![image](https://github.com/user-attachments/assets/ecf3bb1c-c9a9-4247-a83d-ac88f7bc48f4)
