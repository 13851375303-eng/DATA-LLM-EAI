---
tags:
  - 数据湖
  - 表格式
  - Iceberg
created: 2026-11-28
chapter: 3.2
---

# Apache Iceberg：核心架构、读写流程与生产要点

## 1. 定位

**引擎中立的多引擎湖仓表格式**：Netflix 开源、Apache 顶级项目，由开放规范驱动，Spark/Flink/Trino/Presto/Doris/StarRocks/PyIceberg 都能按同一份元数据读同一张表。

选型直觉：**离线批处理为主、多引擎共享、不想被任何一个引擎绑定 → Iceberg**。

## 2. 元数据四层

```text
Catalog（表名 → 当前 metadata.json 位置，唯一需要 CAS 切换的指针）
   │
metadata.json（表属性：schema、partition spec、快照列表、统计汇总）
   │
snapshot（一次提交：manifest list 清单 + 提交时间 + 摘要统计）
   │
manifest list（Avro，快照 → manifest 列表，每个 manifest 记录所属分区范围）
   │
manifest（Avro，一批数据文件清单：路径、分区值、min/max、null 数、记录数）
   │
data file（Parquet / ORC，真正的数据）
```

### 物理上长什么样（对象存储目录）

```text
s3://warehouse/dwd/dwd_trade_order_di/
├── metadata/
│   ├── v1.metadata.json              # 老版本元数据
│   ├── v2.metadata.json              # 当前版本（含最新 snapshot）
│   ├── snap-1234567890-1.avro        # manifest list
│   ├── 8d1a...-m0.avro               # manifest 文件
│   └── version-hint.text             # 版本提示（加速定位，部分 catalog 不用）
└── data/
    └── dt=2026-11-28/
        └── 00000-0-xxxx.parquet
```

**排障常识**：`metadata/` 只占很小体积但决定"表是什么"；`data/` 里的文件只有被某个 manifest 引用才属于表，手工放入的文件是孤儿。

## 3. 写路径（一次 commit 发生了什么）

```text
1. 读当前快照与表属性（schema、partition spec）
2. 写新的 data file（Parquet）          —— 此时对读者不可见
3. 写新的 manifest（登记新文件与统计）
4. 写新的 manifest list（新 snapshot 引用新 manifest）
5. 生成新的 metadata.json（快照列表 +1）
6. 通过 Catalog 原子地把「当前 metadata 指针」从旧换新（CAS）
   —— 失败（并发冲突）→ 丢弃这次的文件，重试整个流程
```

**并发写冲突的表现**：任务日志出现 `CommitFailedException` / `ConcurrentWriters` 类错误，自动重试几次后成功属正常；若持续失败，多半是多个任务在写同一张表且提交频繁，需要合并写入口或降低频率。

## 4. 读路径

```text
1. Catalog 查 metadata 位置 → 读 metadata.json → 取最新 snapshot
2. 读 manifest list → 按分区范围挑出需要的 manifest
3. 读 manifest → 按文件级 min/max 统计跳过不命中的 data file
4. 读命中的 Parquet → 列裁剪 + 谓词下推到 row group
```

**性能的两条生命线**：manifest 里的统计信息（决定能跳多少文件）和数据文件大小（决定打开多少个文件）。统计缺失或小文件泛滥，读路径直接退化。

## 5. 核心能力

### 快照、时间旅行、回滚

```sql
-- 时间旅行：按快照或时间戳读历史
SELECT * FROM dwd_trade_order_di
FOR SYSTEM_TIME AS OF TIMESTAMP '2026-11-28 10:00:00';

-- 查看快照
SELECT * FROM dwd_trade_order_di.snapshots;      -- Spark SQL / Dremio 语法

-- 回滚（SPARK 语法示例）
CALL system.rollback_to_snapshot('dwd.dwd_trade_order_di', 1234567890123456789);
```

快照是**表级**版本：每次提交一个。回滚只是把当前指针指向旧快照，成本极低。

### 分支与标签（1.2+）

```sql
-- 建分支做实验/修复，不影响主线
ALTER TABLE dwd_trade_order_di CREATE BRANCH fix_20261128;
ALTER TABLE dwd_trade_order_di CREATE TAG monthly_202610;
```

生产用途：月度对账固定一个 TAG、重大变更前留分支、实验性重跑在分支上进行。

### 分区演化（不重写数据）

```sql
-- 把按天分区改为按 bucket(16) 分区：历史文件保持原样，新文件按新规则写
ALTER TABLE dwd_trade_order_di
REPLACE PARTITION SPEC (bucket(16, order_id));
```

**隐藏分区**：分区由转换函数推导（`days(ts)`、`bucket(16, id)`、`truncate(10, city)`），查询时不需要知道分区列，写错分区列与数据不一致的经典事故被结构性地消灭。

### schema 演化

| 操作 | 是否重写数据 | 注意 |
| --- | --- | --- |
| 加列 / 加嵌套字段 | 否 | 旧文件该列为 NULL，读取时按默认值/空值处理 |
| 删列 | 否（v2 逻辑删除） | 旧文件仍含该列，读取时忽略 |
| 改列类型 | 仅限允许的提升（如 int→long） | 不允许的变更（如 string→int）会报错 |
| 重命名列 | 否 | **最危险的演化**：所有引擎必须支持同一语义，否则出现"同一列两个名字"，生产上尽量不用 |

### 行级更新与删除

| 模式 | 机制 | 适用 |
| --- | --- | --- |
| Copy-on-Write（默认） | 重写受影响的数据文件，删除旧文件 | 读多写少、批处理 |
| Merge-on-Read | 写 `equality delete` / `position delete` 文件，读时合并 | 高频更新、CDC 场景 |

v1 只支持 COW；**v2 才支持 MOR（delete 文件）**。表的 format-version 决定能力，建表时就要定，中途升级有兼容约束。

### ACID 怎么实现的

- **A（原子性）**：提交 = CAS 切换 metadata 指针，要么全生效要么全不生效。
- **C（一致性）**：读者只读快照内的文件集合，看不到未提交文件。
- **I（隔离性）**：快照隔离，写入重试解决冲突。
- **D（持久性）**：元数据与数据文件落对象存储后指针才切换。

## 6. 常用配置项

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `write.format.default` | parquet | 数据文件格式（orc/avro） |
| `write.target-file-size-bytes` | 512MB | 写入目标文件大小，防小文件 |
| `write.delete.mode` | copy-on-write | 更新删除模式 |
| `write.distribution-mode` | hash | 写入分布：hash / range / none |
| `write.metadata.delete-after-commit.enabled` | true | 提交后清理旧元数据 |
| `history.expire.max-snapshot-age-ms` | 5 天 | 快照过期时间 |
| `write.parquet.compression-codec` | zstd（新版本默认） | 压缩算法 |
| `commit.retry.num-retries` | 4 | 提交冲突重试次数 |

## 7. 维护动作（必须纳入调度，否则元数据膨胀）

| 动作 | 语句（Spark 语法示意） | 频率 |
| --- | --- | --- |
| 快照过期 | `CALL system.expire_snapshots('dwd.t', TIMESTAMP '2026-11-21')` | 每天 |
| 孤儿文件清理 | `CALL system.remove_orphan_files('dwd.t')` | 每周 |
| manifest 合并 | `CALL system.rewrite_manifests('dwd.t')` | 每周或按体积 |
| 小文件合并 | `CALL system.rewrite_data_files('dwd.t')` | 按小文件数阈值 |
| 统计收集 | `ANALYZE TABLE dwd.t COMPUTE STATISTICS` | 每次大写入后 |

## 8. 常见坑

| 坑 | 表现 | 处理 |
| --- | --- | --- |
| 快照堆积 | `metadata/` 目录膨胀，写入变慢 | 配 `expire_snapshots` 定时任务，保留 3~7 个 |
| manifest 膨胀 | 写放大、规划变慢 | `rewrite_manifests` 合并 |
| 小文件 | 查询慢、任务数爆炸 | 写入端控制 + `rewrite_data_files` |
| 提交冲突 | `CommitFailedException` 频繁 | 合并写任务、错峰调度、检查是否双跑 |
| 多引擎 schema 不同步 | 引擎 A 加列引擎 B 报错 | 统一走 Catalog + schema 变更评审 |
| 对象存储最终一致 | 偶发读不到新快照 | 换强一致存储 / 关闭激进缓存 |
| 手工往 data/ 塞文件 | 文件被当孤儿，查询看不见 | 永远通过 SQL/API 写入 |
| 升级 format-version | 老引擎读不了 v2 表 | 升级前核对所有引擎的 Iceberg 版本 |

## 9. 版本兼容

- **表格式版本**：v1 / v2（v2 支持 delete 文件、更多 schema 演化）。
- **引擎侧**：Iceberg 是"规范 + 各引擎实现"，跨引擎兼容取决于各引擎内置的 Iceberg 版本，**升级任何一侧前先在附录的兼容矩阵核对**。
- **Catalog 协议**：REST Catalog 是跨引擎的事实标准（见 4.3）。
