---
tags:
  - 数据湖
  - 计算引擎
  - MPP
created: 2026-11-29
chapter: 5.4
---

# Doris / ClickHouse：外表对接数据湖与查询加速

## 1. 为什么需要 MPP 加速层

| 直接查湖（Trino/Spark） | 湖 + MPP 加速层（Doris/ClickHouse/StarRocks） |
| --- | --- |
| 秒级（明细扫描） | 亚秒级（本地物化/缓存） |
| 几十并发即到瓶颈 | 高并发看板可扛 |
| 每次查询扫描对象存储 | 热数据在本地，不扫远端 |

**定位**：湖是"数据底座"，MPP 是"服务层"。BI 看板、用户画像点查、指标 API 走 MPP；深度分析与回溯走湖。二者是组合，不是替代。

## 2. Doris：Catalog 直查湖表

```sql
-- 建 Iceberg Catalog（Doris 2.1+ 支持）
CREATE CATALOG lake PROPERTIES (
  "type" = "iceberg",
  "iceberg.catalog.type" = "rest",
  "iceberg.catalog.uri" = "http://catalog.internal:8181/"
);

-- 直接查湖表
SELECT ... FROM lake.dwd.dwd_trade_order_di WHERE dt = '2026-11-28';

-- 加速：物化到 Doris 内部表（近实时同步）
CREATE MATERIALIZED VIEW ads_sale_mv
REFRESH ASYNC EVERY (INTERVAL 5 MINUTE)
AS SELECT ... FROM lake.dws.dws_trade_user_1d;
```

| 能力 | 说明 |
| --- | --- |
| 多源 Catalog | iceberg / hudi / paimon / hive / mysql / es |
| 异步物化视图 | 湖表 → Doris 内部表近实时刷新，看板亚秒 |
| 谓词下推 | 分区裁剪下推到湖侧，减少扫描 |
| 数据缓存 | 热文件缓存本地，避免反复扫对象存储 |

**注意**：直查湖表适合低并发即席；高并发看板必须走物化视图，否则对象存储与湖元数据会先扛不住。

## 3. ClickHouse：外部表与表函数

```sql
-- S3 表函数直接读湖上 Parquet
SELECT count() FROM s3(
  's3://dw-lake-warehouse/dwd/trade/dwd_trade_order_di/dt=2026-11-28/*.parquet',
  'AccessKey', 'SecretKey'
);

-- 或通过 Iceberg 表函数（新版本）
SELECT ... FROM iceberg('s3://dw-lake-warehouse/dwd/trade/dwd_trade_order_di');
```

| 能力 | 说明 |
| --- | --- |
| 直读 Parquet | 适合一次性分析与样本提取 |
| 物化表 | `CREATE TABLE ... AS SELECT` 把结果固化到本地（MergeTree） |
| 刷新方式 | 定时任务重跑物化（无内置异步物化视图，需调度配合） |
| 适合场景 | 日志分析、漏斗、明细钻取、UDF 密集计算 |

## 4. 加速层的三个设计问题

### 同步延迟
湖表 → MPP 物化存在分钟级延迟。**看板必须标注数据时间**（`数据截至 HH:mm`），否则口径纠纷不断。

### 更新机制
| 方案 | 做法 | 适用 |
| --- | --- | --- |
| 全量重刷 | 每天重跑物化 | 数据量小、T+1 足够 |
| 增量同步 | 按分区增量 upsert | Doris 异步物化视图、定时 INSERT 增量分区 |
| 实时写入 | 双写：Flink 同时写湖与 MPP | 分钟级新鲜度要求 |

### 一致性
湖与 MPP 会短暂不一致（同步窗口）。对账方案：每天比对湖表与物化表的总量与关键指标，差异超阈值告警。

## 5. 选型对比

| | Doris | ClickHouse |
| --- | --- | --- |
| 湖对接 | 多源 Catalog + 异步物化视图，体验完整 | 表函数直读 + 手动物化 |
| 更新能力 | 主键模型 upsert 强 | 更新弱（删除+重插） |
| 并发点查 | 强 | 中 |
| 分析深度（宽表扫描、聚合） | 强 | 极强 |
| 运维 | 中 | 中（分片数、ZooKeeper 治理） |
| 湖仓加速定位 | 服务层/看板层 | 分析型加速、日志场景 |

**组合实践**：Doris 做看板与指标服务，ClickHouse 做日志与明细分析，湖做统一底座——按负载分工，不要一个引擎硬扛全部。

## 6. 常见坑

| 坑 | 表现 | 处理 |
| --- | --- | --- |
| 直查湖表做高并发看板 | 对象存储被打爆、看板抖动 | 必须物化；限制直查并发 |
| 同步延迟无标注 | 业务投诉"数据不对" | 看板标注数据时间 + 延迟监控 |
| 物化视图无限膨胀 | MPP 存储成本逼近数仓 | 物化只覆盖热数据 + TTL |
| 口径漂移 | 湖上口径改了 MPP 没改 | 物化 SQL 纳入口径字典管理（见 4.5） |
| 全量重刷抖动 | 重刷期间查询变慢 | 增量 + 错峰 + 分区替换 |
