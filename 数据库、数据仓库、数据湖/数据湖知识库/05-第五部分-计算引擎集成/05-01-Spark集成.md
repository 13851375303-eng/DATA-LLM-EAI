---
tags:
  - 数据湖
  - 计算引擎
  - Spark
created: 2026-11-29
chapter: 5.1
---

# Spark：读写 Iceberg / Hudi / Delta

## 1. 接入方式与依赖

```sql
-- spark-sql / submit 启动参数
spark-sql \
  --packages org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:1.6.1 \
  --conf spark.sql.extensions=org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions \
  --conf spark.sql.catalog.demo=org.apache.iceberg.spark.SparkCatalog \
  --conf spark.sql.catalog.demo.type=rest \
  --conf spark.sql.catalog.demo.uri=http://catalog.internal:8181/ \
  --conf spark.sql.catalog.demo.warehouse=s3://dw-lake-warehouse/
```

| 配置 | 说明 |
| --- | --- |
| `spark.sql.extensions` | 启用 DDL 扩展（CREATE TABLE、CALL 过程） |
| `spark.sql.catalog.<name>.type` | rest / hive / jdbc / nessie / glue |
| `spark.sql.defaultCatalog` | 默认 catalog，避免到处写全限定名 |

Hudi / Delta 同理通过 packages + 对应 catalog/extension 接入，**版本矩阵见附录**——Spark、Iceberg 运行时、JDK 三者版本必须匹配，否则运行期报 `NoSuchMethodError`。

## 2. 读

```sql
-- 指定快照 / 时间旅行
SELECT * FROM demo.dwd.dwd_trade_order_di
FOR SYSTEM_TIME AS OF TIMESTAMP '2026-11-28 10:00:00';

-- 只读需要的列与分区（Iceberg 自动下推）
SELECT order_id, amount FROM demo.dwd.dwd_trade_order_di
WHERE dt = '2026-11-28' AND city = '北京';

-- 增量读：两个快照之间的变化（append-only 表最可靠）
SELECT * FROM demo.dwd.dwd_trade_order_di
FOR SYSTEM_VERSION AS OF 100 EXCEPT
SELECT * FROM demo.dwd.dwd_trade_order_di
FOR SYSTEM_VERSION AS OF 90;
```

**读取注意**：Iceberg 表给 Spark 的并行度由 manifest 里的文件与 split 大小决定，小文件多 → task 爆炸；用 `spark.sql.files.maxPartitionBytes` 兜底合并小文件读取。

## 3. 写

```sql
-- 建表（分区演化友好写法：分区写在表定义里，不是目录字符串）
CREATE TABLE demo.dwd.dwd_trade_order_di (
  order_id    string,
  user_id     string,
  amount      decimal(18,2),
  ts          timestamp
) USING iceberg
PARTITIONED BY (days(ts))          -- 隐藏分区转换
LOCATION 's3://dw-lake-warehouse/dwd/trade/dwd_trade_order_di/';

-- 追加写
INSERT INTO demo.dwd.dwd_trade_order_di
SELECT ... FROM ods WHERE dt = '2026-11-28';

-- 覆盖写（只影响 dt 分区）
INSERT OVERWRITE demo.dwd.dwd_trade_order_di
SELECT ... WHERE dt = '2026-11-28';

-- 行级更新/删除（Iceberg v2）
MERGE INTO demo.dwd.dwd_trade_order_di t
USING demo.ods.ods_order_updates s ON t.order_id = s.order_id
WHEN MATCHED THEN UPDATE SET t.status = s.status
WHEN NOT MATCHED THEN INSERT *;
```

**写入规范**
1. 批量重跑用 `INSERT OVERWRITE`（只覆盖指定分区），不用"删表重建"。
2. 写放大控制：目标文件大小 `write.target-file-size-bytes=512MB`（写入前在表属性里配好）。
3. 大宽表写入按 `write.distribution-mode=hash` 分布，减少后续重排。
4. **不要用 `saveAsTable` 写湖表**——它会走 Hive 兼容路径，破坏表格式语义。

## 4. 合并与清理（对应 3.2 维护动作）

```sql
-- 小文件合并
CALL demo.system.rewrite_data_files('demo.dwd.dwd_trade_order_di',
  options => map('max-concurrent-file-group-rewrites','8'));

-- 快照过期
CALL demo.system.expire_snapshots('demo.dwd.dwd_trade_order_di',
  TIMESTAMP '2026-11-21 00:00:00');

-- 孤儿文件清理（任务失败残留）
CALL demo.system.remove_orphan_files('demo.dwd.dwd_trade_order_di');

-- manifest 合并
CALL demo.system.rewrite_manifests('demo.dwd.dwd_trade_order_di');
```

Delta 侧对应 `OPTIMIZE` / `VACUUM`，Hudi 侧用 compaction / clustering 任务（见 3.3）。

## 5. DDL 速查

| 操作 | Iceberg | 说明 |
| --- | --- | --- |
| 加列 | `ALTER TABLE t ADD COLUMN c STRING` | 不重写数据 |
| 删列 | `ALTER TABLE t DROP COLUMN c` | v2 逻辑删除 |
| 改类型 | `ALTER TABLE t ALTER COLUMN c TYPE bigint` | 仅允许提升 |
| 重命名列 | `ALTER TABLE t RENAME COLUMN a TO b` | 慎用，多引擎兼容风险 |
| 改分区 | `ALTER TABLE t REPLACE PARTITION SPEC (...)` | 分区演化 |
| 建分支 | `ALTER TABLE t CREATE BRANCH br` | 实验/修复 |

## 6. 常见坑

| 坑 | 表现 | 处理 |
| --- | --- | --- |
| 版本不匹配 | `NoSuchMethodError` / 表解析失败 | 按附录兼容矩阵对版本 |
| 提交冲突 | `CommitFailedException` | 合并写任务、降低频率、检查双跑 |
| 小文件 | 任务数爆炸、查询慢 | 写入端控制 + 定期 `rewrite_data_files` |
| `INSERT OVERWRITE` 覆盖范围不符预期 | 误删其他分区数据 | 确认分区过滤条件与 partition spec 一致 |
| 动态分区溢出 | 分区数过多导致内存溢出 | 限制分区数 / 用 bucket 替代 |
| 手工动 `metadata/` | 表损坏 | 只走 SQL；损坏用 `rollback` 或重建登记 |
