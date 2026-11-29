---
tags:
  - 数据湖
  - 性能
created: 2026-11-29
chapter: 7.3
---

# 排序、Clustering、Z-Order、布隆索引

## 1. 为什么"布局"比引擎参数更值钱

数据跳过的前提是**统计区间窄**（见 7.2）。统计区间窄的前提是**数据在过滤列上有序**。布局手段（排序/聚簇）做的就是这件事——它直接决定每次查询能跳过多少文件，收益通常比调引擎参数大一个量级。

## 2. 三种布局手段对比

| 手段 | 做法 | 单列过滤 | 多列过滤 | 代价 |
| --- | --- | --- | --- | --- |
| 单列排序 | 按一列全局排序写文件 | 极强 | 弱（其他列仍乱） | 写入变慢、需要重排任务 |
| Z-Order | 多列值 bit 交织排序 | 中强 | 强（任意组合都局部有序） | 重排任务较重 |
| Hilbert / Clustering | 多维聚簇（Hudi clustering、Paimon sort-compact） | 中 | 强 | 同上 |
| 分桶（bucket） | 按哈希固定到 N 个文件 | 等值点查强 | 只对分桶键有效 | 桶数难改 |

## 3. 什么时候用哪个

```text
Q1：有没有单一高频等值过滤列（如 user_id 点查）？
    → bucket(列) 分桶，等值过滤直接命中单个桶文件
Q2：有没有单一高频范围过滤列（如 ts）？
    → 按该列排序写入（顺带提升压缩率）
Q3：有没有多列组合过滤（city + category + dt）？
    → Z-Order（多列 bit 交织）
Q4：实时表、持续写入？
    → Paimon bucket + sort-compact / Hudi clustering（后台渐进整理）
```

**原则**：选 1~2 个查询模式最固定的过滤列做布局，不要贪多。布局是"为高频查询定制"，不是"让所有查询都快"。

## 4. Z-Order 实操

```sql
-- Iceberg：重写数据文件并按多列 Z-order（Spark CALL）
CALL demo.system.rewrite_data_files(
  table => 'demo.dwd.dwd_trade_order_di',
  options => map('sort_order', 'zorder(user_id, dt)')
);

-- Delta：OPTIMIZE + ZORDER BY
OPTIMIZE dwd_trade_order_di ZORDER BY (user_id, dt);

-- Hudi：clustering 任务按指定列排序
hoodie.clustering.plan.strategy.sort.columns = user_id,dt
```

| 注意点 | 说明 |
| --- | --- |
| 不是索引 | Z-order 是排序布局，**后续追加写入会破坏局部性**，需周期性重跑 |
| 列选择 | 2~4 列效果最好；高基数列放前 |
| 成本 | 重写全表或大分区，是重活：错峰执行、按表分级 |
| 验证 | 重排后跑一次 EXPLAIN，对比跳过率提升 |

## 5. 布隆过滤器

### 用在两层

| 层 | 机制 | 收益 |
| --- | --- | --- |
| Parquet 内（footer bloom filter） | 高基数列的"存在性"快速判定，避免 row group 内穷扫 | 点查（`where id=...`）场景显著 |
| 文件级（manifest 侧，部分表格式支持） | 跳过不含目标值的文件 | 高基数点查 |

### 适用与代价

| 项 | 说明 |
| --- | --- |
| 适用 | 高基数列点查（id 类）；低基数列用 min/max 已足够 |
| 代价 | 布隆过滤器占用 footer 空间与内存（`parquet.bloom.filter.enabled` 按列开启） |
| 误判 | 有假阳性（说不存在的一定不存在，说存在的不一定存在），不会丢数据 |

```sql
-- Spark 写 Parquet 时对指定列开布隆（示例）
-- conf: spark.sql.parquet.bloomFilter.enabled=true
-- 列级：bloom_filter_columns 表属性（部分引擎支持）
```

## 6. 布局维护的排期

| 表类型 | 排期 |
| --- | --- |
| 高频点查表 | bucket 定死 + 每周重排一次 |
| 追加型事实表 | 每月重排一次（或写入端排序） |
| 实时主键表 | 表格式后台 sort-compact 自动 |
| 冷表 | 归档前一次性重排 |

**监控指标**：每月抽 Top 10 扫描量表，看跳过率；跳过率 < 20% 的表进入重排队列。

## 7. 常见坑

| 坑 | 说明 |
| --- | --- |
| 重排后不验证 | 排序列选错，重排白做还花了重活的钱 |
| 布局贪多 | 5 列 Z-order 收益趋零，成本翻倍 |
| 依赖一次性布局 | 追加写三个月后局部性消失，查询回到全扫 |
| 布隆全列开启 | footer 膨胀、内存吃紧；只对点查列开 |
| 重排与业务写冲突 | 同一分区同时重排与写入 → 提交冲突；分时窗口 |
