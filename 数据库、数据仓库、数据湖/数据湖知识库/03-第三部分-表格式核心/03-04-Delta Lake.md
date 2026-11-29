---
tags:
  - 数据湖
  - 表格式
  - Delta Lake
created: 2026-11-28
chapter: 3.4
---

# Delta Lake：Delta Log、VACUUM、Z-Order 与 Spark 生态

## 1. 定位

**与 Spark 深度绑定的湖仓表格式**：Databricks 主导，Linux 基金会项目。事务模型简洁（事务日志 + 乐观并发），生态上吃 Spark 全家桶红利，开放程度低于 Iceberg（无独立规范，多引擎支持以 Spark 为先）。

选型直觉：**技术栈全 Spark、或有 Databricks 环境 → Delta**；需要多引擎中立 → 选 Iceberg。

## 2. 核心：_delta_log 事务日志

```text
s3://warehouse/dwd/dwd_trade_order_di/
├── _delta_log/
│   ├── 00000000000000000000.json   # 事务日志：每次提交追加一个 JSON 文件
│   ├── 00000000000000000001.json
│   ├── ...
│   └── 00000000000000000010.checkpoint.parquet  # 检查点：合并前 N 个 JSON 的状态快照
└── part-00000-xxxx.parquet         # 数据文件（内容寻址命名，天然去重）
```

**机制要点**
1. 每次写 = 追加一个新 JSON 日志，记录 `add` / `remove` 的文件清单 + 统计信息 + schema 变更。
2. 读取 = 找到最新 checkpoint + 重放其后的 JSON，还原出当前表状态。
3. **并发控制**：提交时 CAS 版本号（`_last_checkpoint` 或 Catalog 侧），冲突则重试。同一张表的高频并发写是小表场景的常见问题。
4. **checkpoint**：日志太长时重放变慢，checkpoint 把状态固化。默认每 10 次提交生成一个，可配置。

**排障常识**：`_delta_log` 是表的一切。手工删除日志文件 = 表损坏。日志里 `add`/`remove` 决定哪些文件属于哪个版本，物理文件被删但日志还引用它 → 查询报 FileNotFoundException。

## 3. 版本与时间漫游

```sql
-- 按版本号
SELECT * FROM delta.`s3://warehouse/dwd/dwd_trade_order_di` VERSION AS OF 10;

-- 按时间戳
SELECT * FROM dwd_trade_order_di TIMESTAMP AS OF '2026-11-28 10:00:00';

-- 查看历史（DESCRIBE HISTORY）
DESCRIBE HISTORY dwd_trade_order_di;   -- 版本、时间、操作、统计
```

与 Iceberg 快照等价：版本 = 提交。`RESTORE TABLE` 可把表回滚到某版本。

## 4. VACUUM：清理过期版本

```sql
-- 删除超过默认保留期（7 天 / 168h）的旧数据文件
VACUUM dwd_trade_order_di;

-- 指定更短保留期（有风险）
VACUUM dwd_trade_order_di RETAIN 48 HOURS;
```

| 要点 | 说明 |
| --- | --- |
| 保留期默认 168 小时 | 保证 7 天内的时间漫游与回滚可用 |
| **风险** | 保留期调太短 + 长任务仍在读旧版本 → 任务失败；无法再回滚到被清理的版本 |
| 规范 | 生产默认 7 天不动；只有明确确认"所有长任务 < 保留期"才缩短 |
| 频率 | 每天定时，防止旧文件无限堆积（与 Iceberg `expire_snapshots` 对应） |

## 5. OPTIMIZE 与 Z-ORDER

```sql
-- 小文件合并（bin-packing）
OPTIMIZE dwd_trade_order_di;

-- 多维聚簇：把多列过滤的局部性一起优化
OPTIMIZE dwd_trade_order_di ZORDER BY (user_id, dt);
```

| 机制 | 解决什么 | 原理 |
| --- | --- | --- |
| OPTIMIZE（bin-packing） | 小文件 | 按目标大小（默认 1GB，可 `delta.targetFileSize` 调小）合并文件 |
| Z-ORDER | 多列过滤时统计失效 | 把多列值做 bit 交织排序，让"任意列组合"的 min/max 都紧凑 → data skipping 有效 |
| 单列排序 | 单列高频过滤 | 按列排序写入，min/max 区间更紧 |

**注意**：Z-ORDER 不是索引，是**排序**。它只对"写入后的静态文件布局"生效，后续追加写入会破坏局部性，需要定期重跑 OPTIMIZE。

## 6. 变更数据（Deletion Vectors）

新版本支持**删除向量**：update/delete 不再重写整个 Parquet，而是在日志里记录"哪些行已删"，读取时按位图过滤。收益：MERGE/UPDATE 成本大幅下降；代价：读取要应用删除向量（有轻微读放大）。

与 Iceberg 的 position delete、Hudi 的 log 思路同源——**表格式都在往"避免重写文件"演进**。

## 7. 常用配置

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `delta.targetFileSize` | 1GB | OPTIMIZE 目标文件大小 |
| `delta.logRetentionDuration` | 30 天 | 日志保留时长 |
| `delta.deletedFileRetentionDuration` | 7 天 | VACUUM 保留期 |
| `delta.checkpointInterval` | 10 | checkpoint 间隔（提交次数） |
| `delta.autoOptimize.optimizeWrite` | false | 写入时自动合并小文件（小表开启，大表慎用） |
| `delta.enableDeletionVectors` | 新版本默认开 | 删除向量 |

## 8. 常见坑

| 坑 | 表现 | 处理 |
| --- | --- | --- |
| VACUUM 删太狠 | 长任务读旧版本失败、回滚失败 | 保留期 ≥ 最长运行任务时长 |
| 日志膨胀 | `_delta_log` 目录巨大、读取变慢 | 控制 checkpoint 间隔；注意日志本身也在累积 |
| 小表高并发写 | `ConcurrentAppendException` 频繁 | 合并写入、串行化、或换支持多写的配置 |
| 数据文件被手工删 | 查询 FileNotFoundException | 只通过 SQL/VACUUM 删文件 |
| 读放大（删除向量滥用） | 大量 delete 后查询变慢 | 定期 OPTIMIZE 重写文件、固化删除 |
| Spark 版本绑定 | 新 Delta 特性需要新 Spark | 升级前核对兼容矩阵 |
| 多引擎读 Delta | Trino/Presto 等支持滞后 | 若必须多引擎，评估 Iceberg |

## 9. 与 Iceberg / Hudi 的本质差异

| | Delta | Iceberg | Hudi |
| --- | --- | --- | --- |
| 元数据模型 | 事务日志（追加 JSON + checkpoint） | 元数据树（metadata → manifest） | Timeline（按操作记账） |
| 并发提交 | 乐观 + 版本号 CAS | 乐观 + metadata 指针 CAS | 乐观 + timeline 时间线 |
| 行级更新 | deletion vectors（新） | delete 文件（v2） | 索引 + log 文件 |
| 多引擎 | Spark 优先，其余滞后 | 最中立、引擎最多 | Spark/Flink 较强 |
| 最佳场景 | Spark/Databricks 全家桶 | 多引擎共享、离线批处理 | 增量、CDC、upsert |
