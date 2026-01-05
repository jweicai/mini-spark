# Mini-Spark

一个用于学习 Spark 核心原理的简化版 Spark 实现项目。

## 项目简介

这是一个教学性质的项目，目标是通过手搓一个简化版的 Spark 系统，深入理解 Spark 的核心原理，包括：

- RDD（Resilient Distributed Dataset）的设计与实现
- DAG 调度机制
- Stage 划分算法
- Shuffle 机制
- 容错与 Lineage
- 缓存与持久化
- 任务调度与执行

## 学习计划

详细的学习计划请查看 [LEARNING_PLAN.md](./LEARNING_PLAN.md)

学习计划分为 8 个阶段，从基础 RDD 实现到完整的执行引擎，预计需要 12-14 周的时间。

## 项目结构

```
mini-spark/
├── src/main/java/com/minispark/
│   ├── rdd/              # RDD 相关类
│   ├── dependency/       # 依赖关系
│   ├── scheduler/        # 调度器
│   ├── executor/         # 执行器
│   ├── shuffle/          # Shuffle 机制
│   ├── storage/          # 存储与缓存
│   └── SparkContext.java # Spark 上下文
├── src/test/java/        # 测试代码
├── LEARNING_PLAN.md      # 详细学习计划
└── README.md            # 本文件
```

## 快速开始

### 环境要求

- JDK 8 或更高版本
- Maven 3.6+ 或 Gradle 6+

### 构建项目

```bash
mvn clean compile
```

### 运行测试

```bash
mvn test
```

## 学习目标

通过这个项目，你将深入理解：

1. **RDD 的本质**：为什么需要 RDD？RDD 如何实现容错？
2. **Lazy Evaluation**：为什么 Spark 采用懒加载？如何实现？
3. **DAG 调度**：如何将 RDD 操作转换为 DAG？如何划分 Stage？
4. **Shuffle**：数据如何在节点间传输？如何优化 Shuffle？
5. **容错机制**：如何通过 Lineage 实现容错？与数据复制的区别是什么？

## 参考资源

- [Spark 官方文档](https://spark.apache.org/docs/latest/)
- [Spark 源码](https://github.com/apache/spark)
- [Resilient Distributed Datasets 论文](https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf)

## 注意事项

- 本项目专注于理解原理，不追求性能
- 实现简化版本即可，不必实现所有功能
- 重点在于理解，而不是功能的完整性
- 建议结合 Spark 源码一起学习

## 许可证

本项目仅用于学习目的。

---

**开始你的 Spark 学习之旅吧！** 🚀

