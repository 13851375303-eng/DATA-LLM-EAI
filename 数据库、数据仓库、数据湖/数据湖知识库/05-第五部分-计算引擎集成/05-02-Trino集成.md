---
tags:
  - 数据湖
  - 计算引擎
  - Trino
created: 2026-11-29
chapter: 5.2
---

# Trino（Presto）：查询数据湖、谓词下推、并发与资源隔离

## 1. 定位

**交互式查询引擎**：毫秒级规划 + 秒级明细扫描，给分析师和即席查询用。湖仓里的角色是"自助查询入口"，不是重批处理工具。

## 2. 接入 Iceberg / Hudi / Delta

```properties
# catalog/iceberg.properties
connector.name=iceberg
iceberg.catalog.type=rest
iceberg.rest-catalog.uri=http://catalog.internal:8181/
iceberg.rest-catalog.warehouse=s3://dw-lake-warehouse/

# catalog/delta.properties（Delta Lake）
connector.name=delta_lake
hive.metastore.uri=thrift://hms:9083

# catalog/hudi.properties（Hudi 经 HMS 或独立 catalog）
connector.name=hudi
hive.metastore.uri=thrift://hms:9083
```

**多 catalog 并存**是常态：一个 Trino 集群同时挂 iceberg / delta / hive / mysql / es 多个 catalog，跨源联邦查询（`join` 湖表和业务库维表）就是靠这个。

## 3. 谓词下推与统计

| 能力 | 说明 |
| --- | --- |
| 分区裁剪 | 从 Iceberg partition spec 自动推导（含隐藏分区转换） |
| 文件跳过 | 用 manifest 里文件级 min/max 跳过 |
| row group 下推 | 命中文件后按 Parquet footer 再跳 |
| 动态过滤 | join 时把小表过滤结果广播去裁剪大表扫描（`enable_dynamic_filtering`） |
| 统计依赖 | 表统计缺失时 join 顺序只能瞎猜——定期 `ANALYZE` |

**验证下推**：

```sql
EXPLAIN ANALYZE SELECT ... FROM iceberg.demo.dwd.dwd_trade_order_di
WHERE dt='2026-11-28' AND city='北京';
-- 看 scan 阶段实际输入的字节数；输入 << 表总量 = 下推生效
```

## 4. 并发与资源隔离

```properties
# 资源组：把"分析师即席"与"定时报表"隔离，互不拖垮
resource-groups.json 示例：
{
  "rootGroups": [
    {"name": "ad-hoc",  "hardConcurrencyLimit": 30, "softMemoryLimit": "60%",
     "subGroups": [{"name": "${USER}", "hardConcurrencyLimit": 5}]},
    {"name": "scheduled", "hardConcurrencyLimit": 10, "schedulingPolicy": "fair"}
  ]
}
```

| 配置 | 作用 |
| --- | --- |
| `hardConcurrencyLimit` | 组内同时运行查询数上限，超限排队 |
| `softMemoryLimit` | 组内存软上限，超过触发逐出/排队 |
| 按用户子组 | 防止单个分析师 20 条大查询占满集群 |
| `query.max-memory` | 单查询内存上限，超限 kill |

## 5. 加速手段

| 手段 | 说明 |
| --- | --- |
| 物化视图 | 高频聚合查询预计算，自动改写路由 |
| 本地缓存 | `cache.enabled`，热数据缓存到 worker 本地盘，第二次扫不走对象存储 |
| 广播 join | 小维表自动广播，避免大表 shuffle |
| 列裁剪 | 只扫 SELECT 涉及的列 |
| 分片大小 | `iceberg.minimum-assigned-split-weight` 控制并行度 |

## 6. 常见坑

| 坑 | 表现 | 处理 |
| --- | --- | --- |
| 全表扫 | 分析师不带分区条件 → 集群被打爆 | 视图注入默认分区、资源组限流、慢查询告警 |
| 小文件 | scan 阶段打开几十万文件 | 湖侧治理（合并小文件），Trino 只是受害者 |
| 内存溢出 | 大 join / 大 sort 爆 worker | `join-distribution-type` 调整、物化视图、限制单查询内存 |
| 元数据缓存陈旧 | 新分区查不到 | `iceberg.metadata-cache-ttl` 调低，或 `REFRESH` |
| 权限失控 | 直接给生产库账号 | 资源组 + 只读账号 + 敏感表列脱敏（见 8.2） |
| 版本滞后 | 新 Iceberg 特性不可用 | 升级 Trino 前核对 Iceberg 支持矩阵 |

## 7. 与 Presto 的关系

Trino 是 Presto 社区的分叉（2020 年改名），两者 SQL 方言基本一致；选型时默认 Trino（社区活跃、Iceberg 支持更新快），存量 Presto 环境按团队节奏迁移。

## 8. 一句话

**Trino 是湖仓的"分析师之门"**：接得住即席查询的关键不是引擎速度，而是**分区意识 + 资源组 + 慢查询治理**——后三者是运维工作，不是安装工作。
