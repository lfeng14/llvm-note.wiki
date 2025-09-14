#### 逻辑
- 遍历module里面函数(提前保存next支持边迭代边修改)
- 过滤alwaysinline属性函数
- 向上找到调用点，执行inline
- 更新analysis
- 遍历结束



在 LLVM 中，获取 Analysis（分析）信息的接口在 **Old Pass Manager（老接口）** 和 **New Pass Manager（新接口，NPM）** 中有显著差异。这些差异体现在设计理念、API 风格、依赖管理和使用方式上。以下从核心区别、代码示例和迁移要点三个方面详细说明：


### 一、核心差异对比
| 维度                | 老接口（Old Pass Manager）                          | 新接口（New Pass Manager，NPM）                  |
|---------------------|---------------------------------------------------|------------------------------------------------|
| **设计理念**         | 基于继承和虚函数，Pass 是“自包含”的实体，通过重写方法实现逻辑。 | 基于组合和函数式设计，Analysis 与 Transform 分离，依赖显式传递。 |
| **依赖声明方式**     | 必须在 `getAnalysisUsage()` 中通过 `addRequired<>()` 显式声明依赖。 | 无需提前声明依赖，通过 `AnalysisManager` 动态获取，依赖自动触发计算。 |
| **获取分析结果**     | 通过 `getAnalysis<AnalysisType>()` 方法获取。         | 通过 `AnalysisManager::getResult<AnalysisType>(IRUnit)` 获取。 |
| **IR 单元绑定**      | Pass 与固定 IR 单元（如 `FunctionPass` 绑定到函数）强耦合。 | Analysis 和 Transform 可灵活支持不同 IR 单元（函数、模块、基本块等）。 |
| **缓存机制**         | 依赖 `PassManager` 内部隐式缓存，缓存逻辑复杂。        | `AnalysisManager` 显式管理缓存，支持按需失效和重新计算。 |
| **扩展性**           | 扩展新 IR 单元（如基本块级 Pass）需修改框架核心代码。   | 支持自定义 IR 单元，扩展性强。                    |
| **当前状态**         | 逐步被废弃，LLVM 14+ 推荐使用新接口。                | 官方推荐，持续维护，支持新特性（如 ML 驱动优化）。  |


#### 疑问点
- 遍历顺序有关系吗 ？
  回答；没关系，因为xxx