---
tags:
  - 数据仓库
  - Spark
created: 2026-11-29
chapter: 5.3
---

# Spark 批处理建模实战

## 1. Spark 在数仓中的角色

**批处理主力**：ODS→DWD→DWS→ADS 的每日建模任务。湖仓一体后，Spark 直接读写湖表（Iceberg/Hudi），数仓分层跑在湖上（见湖篇 5.1）。

## 2. 建模任务标准骨架

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("dws_trade_user_1d") \
    .config("spark.sql.shuffle.partitions", "400") \
    .getOrCreate()

DT = "2026-11-28"          # 调度传入

# 1) 读 DWD 明细（只读必要列与分区）
df = spark.sql(f"""
    SELECT user_id, city, amount, quantity
    FROM dwd.dwd_trade_order_di
    WHERE dt = '{DT}'
""")

# 2) 聚合计算（DWS 粒度：用户 × 日）
agg = df.groupBy("user_id", "city").agg(
    F.count("*").alias("order_cnt"),
    F.sum("amount").alias("gmv"),
    F.sum("quantity").alias("quantity")
)

# 3) 覆盖写目标分区（幂等，可重跑）
agg.write \
    .mode("overwrite") \
    .insertInto("dws.dws_trade_user_1d", overwrite=True)  # 按 dt 分区覆盖

# 4) 收尾
spark.sql("ANALYZE TABLE dws.dws_trade_user_1d COMPUTE STATISTICS")
```

## 3. 编写规范

| 规范 | 说明 |
| --- | --- |
| 只读必要列与分区 | 列裁剪 + 分区过滤写在第一步 |
| 覆盖写不删表 | `INSERT OVERWRITE PARTITION(dt)` 幂等重跑 |
| 大任务拆小 | 单任务 > 2 小时考虑拆并行 |
| 中间结果物化 | 被多个下游复用的中间表落盘，禁止重复计算 |
| 参数显式设置 | shuffle 分区数、广播阈值、内存写死在任务里 |

## 4. 关键参数

```python
.config("spark.sql.shuffle.partitions", "400")          # 2~3 倍核数
.config("spark.sql.autoBroadcastJoinThreshold", "100MB") # 小表广播
.config("spark.sql.adaptive.enabled", "true")           # AQE：动态分区合并/倾斜处理
.config("spark.sql.adaptive.coalescePartitions.enabled", "true")
.config("spark.executor.memory", "8g")
.config("spark.executor.cores", "4")
```

## 5. 与 Hive 的差异速记

| 维度 | Hive on MR | Spark SQL |
| --- | --- | --- |
| 中间结果 | 落盘 | 内存为主 |
| 迭代任务 | 慢（每步落盘） | 快（DAG 内存复用） |
| 调优重点 | reduce 数、倾斜参数 | shuffle 分区、AQE、内存 |
| SQL 兼容 | HiveQL | 大多兼容 + 更多函数 |

## 6. 常见坑

| 坑 | 处理 |
| --- | --- |
| 默认 shuffle 分区 200 不适配 | 按数据量与核数显式设置 |
| 动态分区全表覆盖 | 覆盖写必须带分区条件（见 6.5 回刷） |
| 大表 join 大表 | 提前聚合/宽表化；评估 broadcast 与 bucket join |
| 数据倾斜 | AQE + 打散 key（见 7.3） |
| OOM | 检查 executor 内存与数据倾斜；GC 调优 |
