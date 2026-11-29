---
tags:
  - 数据湖
  - Catalog
created: 2026-11-29
chapter: 4.3
---

# 主流 Catalog：HMS、REST、Polaris、Nessie、JDBC、Glue

## 1. 六个选项一句话

| Catalog | 一句话 | 关键特性 |
| --- | --- | --- |
| **Hive Metastore** | 存量最大、最旧 | 库表映射 + 分区信息；Iceberg/Hudi/Delta 都能在上面登记 |
| **Iceberg REST Catalog** | 跨引擎事实标准 | 开放 HTTP 规范，原生支持原子提交、多引擎一致 |
| **Polaris** | 托管化方向 | Snowflake 捐赠给 Apache 的 Catalog，内置权限模型，支持开源自建 |
| **Nessie** | git 式版本化 Catalog | 分支/标签/合并，元数据本身带版本历史 |
| **JDBC Catalog** | 最轻量 | 元数据存关系库，实现简单，适合自建与验证 |
| **Glue** | AWS 托管 | 免运维、与 AWS 权限体系集成、非 AWS 环境不可用 |

## 2. 详细对比

| 维度 | HMS | REST | Polaris | Nessie | JDBC | Glue |
| --- | --- | --- | --- | --- | --- | --- |
| 部署形态 | 自建服务 + 关系库 | 开源服务（如 Gravitino 等实现）/托管 | 自建或托管 | 自建服务 + 存储 | 纯关系库 | 云托管 |
| 原子提交 | 非原生（靠锁/条件写） | 规范要求原子 CAS | 支持 | 支持（事务） | 靠关系库事务 | 支持 |
| 多引擎 | 全支持（接口老） | Spark/Flink/Trino/新引擎 | Spark/Trino/Flink 逐渐齐全 | Spark/Flink/PyIceberg | 引擎侧实现 | AWS 全家桶 |
| 版本化 | 无 | 无（快照在表格式里） | 无 | **有（分支/合并/标签）** | 无 | 无 |
| 权限 | 弱，外挂 Ranger | 视实现 | **内置 RBAC** | 弱 | 自建 | 集成 IAM/Lake Formation |
| 运维成本 | 高（老组件，坑多） | 中 | 低（托管）/中 | 中 | 低 | 极低 |
| 适用 | 存量 Hive 资产 | **新湖仓默认** | 需要细粒度权限的中大规模团队 | 实验、数据修复、版本化治理 | 小团队快速起步 | AWS 用户 |

## 3. 关键机制差异

### HMS 的三个硬伤
1. **非原子提交**：Iceberg 在 HMS 上提交靠锁 + 条件写，高并发下冲突率高。
2. **目录语义**：HMS 把对象存储目录当作"位置"，与表格式"指针"模型不契合，出现"表在但文件找不到"类问题。
3. **多引擎各写各的**：Hive 语义和 Spark/Trino 对同一张表的理解不一致。

### REST Catalog 为什么是事实标准
- 开放 HTTP API：`GET /v1/{prefix}/namespaces`、`POST .../tables/{table}`（commit）、`GET .../tables/{table}`。
- 提交接口直接承载"新 metadata 指针切换"的原子语义，多引擎按同一规范实现，一致性最好。
- 自建常见实现：Gravitino、Polaris（开源模式）等，或用云厂商托管 REST Catalog。

### Nessie 的版本化
- 每次提交 = 一条 commit，支持 branch / tag / merge。
- 典型用法：生产主线分支 + 实验分支（重算不污染主线）+ 修复分支，验证后 merge 回主线。
- **注意**：Nessie 版本 ≠ 表格式快照。Nessie 管"指针历史"，快照管"数据版本"，两者叠加可做更细的回滚与审计。

### JDBC Catalog
- 元数据全存 MySQL/PG 表，SQL 可查（`iceberg_tables` 等）。
- 事务由关系库保证，实现简单、排障直观。
- 缺点：无权限模型、无血缘、规模大了性能一般。**适合小团队与验证环境**。

## 4. 选型建议

| 团队形态 | 建议 |
| --- | --- |
| 从零新建湖仓 | **REST Catalog**（自建 Gravitino/Polaris 或云托管），避开 HMS 历史包袱 |
| 已有 Hive 数仓与大量 Hive 表 | 保留 HMS 过渡：新表走 REST，老表在 HMS 上登记，逐步迁移 |
| 需要列级权限、多团队隔离 | **Polaris**（内置 RBAC）或云托管方案 |
| 需要分支式实验/数据修复 | **Nessie**（可只用于实验命名空间） |
| 小团队、快速起步 | JDBC Catalog |
| AWS 全托管 | Glue |

## 5. 生产要点

| 要点 | 说明 |
| --- | --- |
| 高可用 | Catalog 服务多副本；后端关系库主从 + 定期备份 |
| 与存储解耦 | Catalog 数据库和湖存储分开备份；Catalog 丢了可以从 metadata 重建登记 |
| 多 Catalog 隔离 | 生产/测试分 Catalog 或分命名空间，防误写 |
| 权限挂 Catalog | 建表、提交、查询权限统一在 Catalog 层判定（见 8.1） |
| 迁移成本意识 | 换 Catalog 要重建所有表的登记信息——**首次选型要想远一点** |

## 6. 常见坑

| 坑 | 表现 | 处理 |
| --- | --- | --- |
| HMS 上高并发提交 | `AlreadyExistsException` / 锁等待 | 迁移 REST 或降低提交并发 |
| Catalog 与表格式版本不匹配 | 新引擎写 v2 表，老 Catalog/引擎读不了 | 升级前核对兼容矩阵（见附录） |
| 多 Catalog 并存 | 同表两边登记，口径漂移 | 一张表只属于一个 Catalog |
| 缓存陈旧 | 新表查不到、提交失败 | 控制引擎侧元数据缓存 TTL |
| 元数据库单点 | Catalog 挂掉全链路停摆 | 主从 + 监控 + 备份演练 |
