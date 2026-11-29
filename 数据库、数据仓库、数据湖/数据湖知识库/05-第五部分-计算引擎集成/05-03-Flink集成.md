---
tags:
  - 数据湖
  - 计算引擎
  - Flink
created: 2026-11-29
chapter: 5.3
---

# Flink：CDC 实时入湖、流读湖表、流批一体

## 1. 定位

湖仓的**实时写入通道**：MySQL binlog、埋点日志经 Flink 处理，以 append 或主键 upsert 写入湖表（Iceberg / Hudi / Paimon）。流批一体场景下，Flink 写、Spark 批处理重算、Trino 查——共用同一份表。

## 2. CDC 实时入湖（最典型链路）

```text
MySQL binlog → Flink CDC（Debezium 内核）→ Kafka（削峰缓冲）→ Flink 清洗/宽表
             → 湖表 upsert（Iceberg v2 MOR / Hudi MOR / Paimon 主键表）
```

```sql
-- Flink SQL：CDC 入湖（示意）
CREATE TABLE mysql_orders (
  order_id  STRING PRIMARY KEY NOT ENFORCED,
  user_id   STRING,
  amount    DECIMAL(18,2),
  ts        TIMESTAMP(3)
) WITH (
  'connector' = 'mysql-cdc',
  'hostname' = 'mysql.prod.internal',
  'database-name' = 'trade',
  'table-name' = 'orders'
);

CREATE TABLE lake_orders (
  order_id  STRING,
  user_id   STRING,
  amount    DECIMAL(18,2),
  ts        TIMESTAMP(3),
  PRIMARY KEY (order_id) NOT ENFORCED
) WITH (
  'connector' = 'iceberg',
  'catalog-type' = 'rest',
  'uri' = 'http://catalog.internal:8181/',
  'write.upsert.enabled' = 'true',     -- 主键 upsert（v2 MOR）
  'format-version' = '2'
);

INSERT INTO lake_orders SELECT * FROM mysql_orders;
```

**选型提示**：高频 upsert 的实时链路，Iceberg 可做但 **Paimon 更顺手**（LSM 设计，写放大与 compaction 都更友好）；Hudi MOR 也是成熟选择。见 3.5 决策树。

## 3. checkpoint 与提交：小文件的根源

| 机制 | 说明 |
| --- | --- |
| checkpoint = commit | Flink 每次 checkpoint 完成，湖表提交一次（一个快照） |
| 每个并行度写文件 | 每次 checkpoint，每个 subtask 至少产出一个数据文件 |
| 小文件公式 | 文件数 ≈ 并行度 × checkpoint 次数（并行度 64、1 分钟一次 → 一天 9 万+） |

**控制手段**

```properties
-- 关键配置
execution.checkpointing.interval: 5min      # 间隔拉长（数据量允许的话）
sink.parallelism: 8                          # 控制并行度
# 表侧：
write.target-file-size-bytes: 512MB          # 目标文件大小
table.exec.state.ttl / compaction 策略       # Paimon 侧后台合并
```

**规范**：实时入湖表必须配 Compaction 任务（Paimon 后台自动 / Hudi 异步），否则 30 天后查询必崩。

## 4. 流读湖表（增量消费）

| 能力 | 说明 |
| --- | --- |
| Iceberg 流读 | 监控新快照，消费 append 数据（`streaming=true`），upsert 表流读能力有限 |
| Hudi 增量读 | Incremental Query，按 commit 时间取变更（见 3.3） |
| Paimon 流读 | 主键表天然可流读 changelog（+I/-U/+D），是做下游同步的理想源 |

典型用途：湖上 ODS 表变更流 → 下游数仓分层、缓存刷新、搜索索引同步。

## 5. 流批一体（Paimon 路线）

```text
Flink 实时写 Paimon ODS（主键表，分钟级新鲜度）
   │
   ├─ Flink 流式聚合 → Paimon DWS（实时大屏）
   ├─ Spark 批处理 → 重算/补偿 → 覆盖写 DWD/DWS（修正实时链路）
   └─ Trino/Doris 查询（BI 与即席）
```

**收益**：实时、离线用同一套表与口径，消灭"实时离线两套数"的对账噩梦。
**代价**：主键表 compaction、快照、小文件治理一样都不能少，运维密度高于纯离线。

## 6. 常见坑

| 坑 | 表现 | 处理 |
| --- | --- | --- |
| 小文件爆炸 | 查询与提交都变慢 | 控制并行度与 checkpoint 间隔 + 后台 compaction |
| checkpoint 失败 → 提交失败 | 任务反复重启、数据延迟 | 检查对象存储限流、扩大 checkpoint 超时 |
| 主键选择错误 | upsert 退化为全表扫描定位 | 主键必须是更新定位键，评估 Paimon bucket |
| 乱序与迟到 | 状态错乱、聚合不准 | 时间语义与 watermark 设置（见 3.3 附录） |
| 双写覆盖 | 批处理重算覆盖实时写入 | 批任务只覆盖历史分区（`INSERT OVERWRITE` 按 dt），实时只写当前 |
| 状态膨胀 | 大状态导致 checkpoint 巨慢 | 状态 TTL、压缩、状态后端选型 |

## 7. 一句话

**Flink 是湖的"实时水管"**：入湖靠它，流读靠它，流批一体也靠它。管好 checkpoint（=提交）与小文件，实时链路就稳了一半。
