# Mini-Spark 学习计划

## 项目目标
通过手搓一个简化版的 Spark 系统，深入理解 Spark 的核心原理，包括 RDD、调度、执行、容错等机制。

---

## 阶段一：基础准备（Week 1）

### 1.1 项目初始化
- [ ] 搭建 Maven/Gradle 项目结构
- [ ] 配置 Java 版本（推荐 Java 8+）
- [ ] 添加必要的依赖（序列化库、日志框架等）
- [ ] 创建基础包结构

### 1.2 核心概念理解
**学习重点：**
- RDD (Resilient Distributed Dataset) 是什么？
- RDD 的五大特性：分区列表、依赖关系、函数、分区器、优先位置
- 窄依赖 vs 宽依赖
- 转换操作 vs 行动操作
- Lazy Evaluation（懒加载）机制

**实践目标：**
- 理解为什么需要 RDD
- 理解 Spark 的计算模型

---

## 阶段二：RDD 核心实现（Week 2-3）

### 2.1 RDD 抽象类设计
- [ ] 定义 RDD 抽象类
  - `compute(partition: Partition)` - 计算分区数据
  - `getPartitions()` - 获取分区列表
  - `getDependencies()` - 获取依赖关系
- [ ] 实现基础属性
  - 分区列表
  - 依赖关系
  - 分区器（可选）
  - 检查点/持久化标记

### 2.2 实现第一个具体 RDD：ParallelCollectionRDD
- [ ] 实现数据分片（partition）
- [ ] 实现 compute 方法
- [ ] 测试：可以创建并读取数据

### 2.3 实现依赖关系系统
- [ ] 定义 Dependency 接口
- [ ] 实现 NarrowDependency（OneToOneDependency, RangeDependency）
- [ ] 实现 ShuffleDependency（宽依赖）
- [ ] 在 RDD 中维护依赖链

### 2.4 实现基础转换操作（Transformations）
- [ ] `map(f: T => U)` - 映射
- [ ] `filter(f: T => Boolean)` - 过滤
- [ ] `flatMap(f: T => Iterable[U])` - 扁平映射
- [ ] 实现 MapPartitionsRDD

**关键点：**
- 所有转换操作都是 Lazy 的
- 转换操作创建新的 RDD，不立即执行
- 理解 RDD 的血缘关系（Lineage）

---

## 阶段三：行动操作与执行引擎（Week 4-5）

### 3.1 实现行动操作（Actions）
- [ ] `collect()` - 收集所有结果
- [ ] `count()` - 计数
- [ ] `take(n)` - 取前 n 个
- [ ] `reduce(f: (T, T) => T)` - 归约
- [ ] `foreach(f: T => Unit)` - 遍历

**关键点：**
- 行动操作触发实际计算
- 需要设计执行引擎来调度和执行任务

### 3.2 简单的执行引擎设计
- [ ] Task 抽象（ShuffleMapTask, ResultTask）
- [ ] TaskContext - 任务上下文
- [ ] 简单的单机执行器（LocalExecutor）
- [ ] 任务调度器（简单的 FIFO 调度）

### 3.3 DAG（有向无环图）构建
- [ ] 实现 Stage 概念
  - ShuffleMapStage
  - ResultStage
- [ ] DAGScheduler（简化版）
  - Stage 划分算法
  - 理解 Stage 如何通过 Shuffle 边界划分

**学习重点：**
- 为什么需要 Stage？
- Stage 划分算法（从后往前，遇到 Shuffle 边界就分 Stage）
- Stage 之间的依赖关系

---

## 阶段四：Shuffle 机制（Week 6-7）

### 4.1 Shuffle 基础理解
- [ ] 理解 Shuffle 的作用
- [ ] Hash Shuffle vs Sort Shuffle
- [ ] 实现简化版的 Hash Shuffle

### 4.2 Shuffle 实现
- [ ] ShuffleWriter
  - 将 map 任务输出写入本地文件
- [ ] ShuffleReader
  - 从各个 map 任务的输出读取数据
- [ ] ShuffleManager（简化版）

### 4.3 实现宽依赖操作
- [ ] `groupByKey()` - 按键分组
- [ ] `reduceByKey()` - 按键归约
- [ ] `join()` - 连接操作

**关键点：**
- 理解 Shuffle 的性能瓶颈
- 理解为什么需要 Combiner（map-side reduce）
- 理解数据倾斜问题

---

## 阶段五：缓存与持久化（Week 8）

### 5.1 缓存机制
- [ ] StorageLevel 定义（MEMORY_ONLY, MEMORY_AND_DISK 等）
- [ ] BlockManager（简化版）
  - 内存存储
  - 磁盘存储（可选）
- [ ] RDD 持久化：`persist()`, `cache()`, `unpersist()`

### 5.2 检查点（Checkpoint）
- [ ] Checkpoint 机制理解
- [ ] 实现简化版的 Checkpoint
- [ ] Checkpoint 与 Cache 的区别

**学习重点：**
- 何时使用 Cache？何时使用 Checkpoint？
- 缓存如何加速计算
- 缓存的内存管理

---

## 阶段六：容错机制（Week 9）

### 6.1 Lineage（血缘关系）
- [ ] RDD 的血缘关系追踪
- [ ] 如何通过 Lineage 重建丢失的分区

### 6.2 容错恢复
- [ ] Task 失败重试机制
- [ ] Stage 失败重试机制
- [ ] 通过 Lineage 重新计算丢失的数据

**学习重点：**
- 理解 Spark 的容错模型
- 理解为什么不需要数据复制（通过 Lineage 重建）
- 理解容错的开销

---

## 阶段七：优化与进阶（Week 10-12）

### 7.1 序列化优化
- [ ] Java 序列化 vs Kryo 序列化
- [ ] 序列化在 Spark 中的重要性
- [ ] 实现序列化接口

### 7.2 分区优化
- [ ] 分区器（Partitioner）
  - HashPartitioner
  - RangePartitioner（可选）
- [ ] `coalesce()` 和 `repartition()`
- [ ] 分区数的选择策略

### 7.3 数据本地性（Locality）
- [ ] 理解数据本地性的重要性
- [ ] 实现简单的本地性调度策略

### 7.4 其他高级特性（可选）
- [ ] 广播变量（Broadcast Variables）
- [ ] 累加器（Accumulators）
- [ ] 自定义分区器

---

## 阶段八：测试与总结（Week 13-14）

### 8.1 编写测试用例
- [ ] 单元测试各种 RDD 操作
- [ ] 集成测试完整的数据处理流程
- [ ] 性能测试（对比真实 Spark）

### 8.2 文档与总结
- [ ] 架构设计文档
- [ ] 核心算法说明
- [ ] 与真实 Spark 的对比
- [ ] 学习心得总结

---

## 学习建议

### 阅读材料
1. **Spark 官方文档**：理解 API 和概念
2. **Spark 源码**：GitHub 上 Spark 2.x 或 3.x 的源码（重点关注 core 模块）
3. **论文**：
   - Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing
   - Spark SQL: Relational Data Processing in Spark

### 实现原则
1. **先实现，再优化**：先让功能跑通，再考虑性能
2. **简化优先**：不必实现 Spark 的所有功能，专注于核心原理
3. **测试驱动**：每实现一个功能，就写测试验证
4. **理解优先**：遇到不理解的地方，停下来研究，不要盲目编码

### 关键难点
1. **DAG 调度**：理解 Stage 划分算法
2. **Shuffle**：理解数据在节点间如何传输
3. **容错**：理解 Lineage 如何用于容错
4. **内存管理**：理解 Spark 的内存模型

---

## 项目结构建议

```
mini-spark/
├── src/main/java/com/minispark/
│   ├── rdd/
│   │   ├── RDD.java                    # RDD 抽象类
│   │   ├── ParallelCollectionRDD.java # 并行集合 RDD
│   │   ├── MapPartitionsRDD.java      # Map 分区 RDD
│   │   └── ...
│   ├── dependency/
│   │   ├── Dependency.java            # 依赖抽象
│   │   ├── NarrowDependency.java      # 窄依赖
│   │   └── ShuffleDependency.java     # 宽依赖
│   ├── scheduler/
│   │   ├── DAGScheduler.java          # DAG 调度器
│   │   ├── TaskScheduler.java         # 任务调度器
│   │   └── Stage.java                 # Stage 定义
│   ├── executor/
│   │   ├── Executor.java              # 执行器
│   │   ├── Task.java                  # 任务定义
│   │   └── TaskContext.java           # 任务上下文
│   ├── shuffle/
│   │   ├── ShuffleManager.java        # Shuffle 管理器
│   │   ├── ShuffleWriter.java         # Shuffle 写入
│   │   └── ShuffleReader.java         # Shuffle 读取
│   ├── storage/
│   │   ├── BlockManager.java          # 块管理器
│   │   └── StorageLevel.java          # 存储级别
│   └── SparkContext.java              # Spark 上下文
├── src/test/java/                     # 测试代码
└── README.md                          # 项目说明
```

---

## 里程碑检查点

### 里程碑 1：基础 RDD（Week 3 结束）
- [x] 可以创建 RDD
- [x] 可以实现 map、filter 等基础转换
- [x] 可以实现 collect、count 等基础行动操作

### 里程碑 2：执行引擎（Week 5 结束）
- [x] 可以执行简单的 DAG
- [x] 可以划分 Stage
- [x] 可以调度和执行任务

### 里程碑 3：Shuffle（Week 7 结束）
- [x] 可以实现 groupByKey、reduceByKey
- [x] 可以实现 join 操作
- [x] 数据可以在分区间正确传输

### 里程碑 4：完整系统（Week 12 结束）
- [x] 支持缓存和持久化
- [x] 支持容错恢复
- [x] 可以运行完整的 Spark 程序

---

## 常见问题 FAQ

### Q: 为什么从 RDD 开始，而不是 DataFrame？
A: RDD 是 Spark 最核心的数据抽象，理解了 RDD 才能理解 Spark 的本质。DataFrame/Dataset 是在 RDD 基础上的更高层抽象。

### Q: 需要实现分布式吗？
A: 初期可以只实现单机版本，重点理解核心原理。如果时间充裕，可以在后期添加简单的分布式支持。

### Q: 性能需要达到真实 Spark 的水平吗？
A: 不需要。这个项目的目标是理解原理，而不是性能。可以接受 10x 甚至 100x 的性能差距。

### Q: 需要实现所有的 RDD 操作吗？
A: 不需要。实现最核心的几个操作即可（map、filter、reduce、groupByKey 等），这些足够理解原理。

---

**祝你学习顺利！记住：理解原理比实现完整更重要。** 🚀

