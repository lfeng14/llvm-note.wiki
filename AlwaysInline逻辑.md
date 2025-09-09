#### 逻辑
- 遍历module里面函数(提前保存next支持边迭代边修改)
- 过滤alwaysinline属性函数
- 向上找到调用点，执行inline
- 更新analysis
- 遍历结束

#### 疑问点
- 遍历顺序有关系吗 ？
  回答；没关系，因为xxx