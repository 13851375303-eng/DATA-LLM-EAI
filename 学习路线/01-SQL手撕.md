---
tags: [学习路线, SQL, 数据开发]
created: 2026-11-13
周期: W1–W3（2026-11-16 → 2026-12-06）
状态: 未开始
---

# 01 · 阶段一：SQL 手撕能力

> **目标**：面试官扔一道题，你 10–15 分钟内写出能跑的 SQL，不用查语法。
> **时长**：3 周，与「Hadoop 认知」「数仓项目 Part1」并行，每天 40 分钟。
> **为什么最重要**：数据开发日常 80% 的时间在写 SQL，面试 100% 有手撕 SQL，而且这是**最容易学的编程语言**——常用函数就十几个。

---

## 第 0 步：Hadoop 认知（只在第 1 周做，2 天）

不用懂原理，能在脑子里想象出架构轮廓就行。

**任务**
1. B 站挑 3 支 10–15 分钟科普视频（关键词 `Hadoop 科普`、`HDFS 是什么`），看完就关，不做笔记式摘抄。
2. 只回答一个问题：**这些组件分别干什么？**

| 组件 | 一句话（用自己的话写） |
| --- | --- |
| HDFS | 存储：把大文件切成块，分散存在多台机器上 |
| MapReduce | 计算：把任务拆成"分头算 + 汇总"两步 |
| YARN | 资源调度：谁用多少 CPU/内存，由它分配 |
| Hive | 用 SQL 去查 HDFS 上的数据（把 SQL 翻译成 MR/Spark） |
| Spark | 更快的内存计算引擎，能替掉 MR |
| Kafka | 消息队列，实时数据的"传送带" |
| Flink | 实时计算 |
| HBase | 海量数据的随机读写数据库 |
| ZooKeeper | 分布式协调（选主、配置、锁） |

3. 手画一张流程：`业务库/埋点 → 采集(Flume/Sqoop/CDC) → 存储(HDFS) → 计算(Spark/Hive) → 数仓分层 → BI/报表`
4. 听不懂的名词，直接丢给 AI 要"用做饭/快递打比方"的解释。

**验收**：合上笔记，60 秒讲清「HDFS 是什么 / MR 是什么 / YARN 是什么 / Spark 和 MR 差别」。

---

## Step 1：基础语法（第 1–2 周，牛客 35 题）

**只学这些，别贪**

| 类别 | 必须会 |
| --- | --- |
| 取数 | `SELECT col, col AS alias FROM t` |
| 过滤 | `WHERE`、`AND/OR`、`IN`、`BETWEEN`、`LIKE`、`IS NULL` |
| 聚合 | `COUNT / SUM / AVG / MAX / MIN`、`COUNT(DISTINCT)` |
| 分组 | `GROUP BY` + `HAVING`（**HAVING 和 WHERE 的区别是必问**） |
| 排序截断 | `ORDER BY`、`LIMIT`、`ORDER BY ... DESC LIMIT 1` |
| 连接 | `INNER / LEFT / RIGHT JOIN`、`ON vs WHERE` 的坑（**left join 后 where 过滤右表 = 变 inner**） |
| 子查询 | `IN`、`EXISTS`、标量子查询、`FROM` 里的派生表 |
| 条件 | `CASE WHEN ... THEN ... ELSE ... END`（做指标分组/行列转换全靠它） |
| 日期 | `DATE_FORMAT`、`DATEDIFF`、`DATE_SUB`、`DATE_ADD`、`FROM_UNIXTIME` |
| 去重 | `DISTINCT`、`ROW_NUMBER` 去重（大数据场景更常用） |

**做法**
- 牛客「SQL 练习」从**最简单**开始，先让 AI 给一版答案，看"最简单的 SQL 长什么样"。
- 每题流程：**读题 → 自己写 3 分钟（写不出就写思路）→ 看题解 → 关掉重写一遍 → 记错题**。
- **不要装 MySQL / Navicat**（原话：配置环境很容易把心态搞崩）。牛客在线 IDE 足够。

**验收（W2 末）**：牛客累计 35 题；能解释 `WHERE` vs `HAVING`、`LEFT JOIN` 变 `INNER` 的两种写法。

---

## Step 2：窗口函数（第 2 周中，2 天集中）

**这是手撕 SQL 的分水岭。** 学了窗口函数，TopN / 留存 / 环比 / 同时在线全部能解。

| 函数 | 用来干什么 | 典型题 |
| --- | --- | --- |
| `ROW_NUMBER() OVER(PARTITION BY ... ORDER BY ...)` | 组内排名（不重复序号） | 分组取最新一条、去重 |
| `RANK()` / `DENSE_RANK()` | 排名（允许并列 / 并列不占位） | 成绩排名、TopN |
| `LAG(col, n)` / `LEAD(col, n)` | 取上一行 / 下一行 | 环比、连续登录、同比 |
| `SUM() OVER(PARTITION BY ... ORDER BY ...)` | 累计求和（running total） | 累计销售额、漏斗转化 |
| `AVG/COUNT/MAX OVER()` | 组内聚合但不折叠行 | 部门均值对比个人 |
| `NTILE(n)` | 分桶 | 分层抽样、用户分群 |
| `FIRST_VALUE / LAST_VALUE` | 组内首/末值 | 首单、末次登录 |

**三句话记住窗口函数**
1. `PARTITION BY` = 分组（像 GROUP BY，但**不合并行**）
2. `ORDER BY` = 组内排序（决定"上一行"是谁）
3. 窗口 = `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`（默认就是这意思）

**验收**：能用 `ROW_NUMBER` 写"每个部门工资最高的 3 个人"，能用 `LAG` 写"日环比增长率"。

---

## Step 3：四大题型（第 3 周，核心中的核心）

> 图片原话：这几种题**都是有技巧的**，第一遍先看别人怎么做，把思路记下来，然后再自己动手做。

### 题型 1 · TopN / 分组 TopN
```
每个品类销量前 3 的商品
思路：ROW_NUMBER() OVER(PARTITION BY 品类 ORDER BY 销量 DESC) AS rn → 外层 WHERE rn <= 3
陷阱：并列要不要都取？要 → DENSE_RANK
```

### 题型 2 · 留存率（n 日留存）
```
思路：① 求每个用户的首次登录日（min(dt)）作为 cohort
     ② 自连接/left join 出 T+N 日是否活跃
     ③ 留存率 = 当日活跃且属于该 cohort 的人数 / cohort 人数
关键：先用子查询把"首次登录日"打成标签，再按标签分组
```

### 题型 3 · 环比 / 同比
```
环比：(本期 - 上期) / 上期
思路：LAG(amount, 1) OVER(ORDER BY dt) 拿到上期 → 相除
同比：LAG(amount, 12) OVER(...)（按月）
陷阱：除零要 NULLIF / CASE WHEN
```

### 题型 4 · 同时在线最大人数（区间重叠）
```
思路：把"进入"记 +1，"退出"记 -1 → 按时间排序 → 累计求和 → 取最大值
（这是"事件流 + 前缀和"的经典套路，同一套能解"最大并发""会议室数量"）
```

### 加练题型（出现频率次高）
- 连续 N 天登录 / 连续签到（`date_sub(dt, rn)` 做分组键，经典技巧）
- 中位数（`ROW_NUMBER` 双向取，或 `PERCENTILE`）
- 漏斗转化（多步 `CASE WHEN` + `COUNT` 或 `SUM(IF())`）
- 行列转换（`CASE WHEN` + 聚合 / `collect_list` + `explode`）
- 用户连续行为间隔、次日回访、复购率

**验收（G1，W3 末）**：随机抽 3 题（TopN / 留存 / 环比），**15 分钟内**手写出来且逻辑正确，不看答案。

---

## 每日 40 分钟节奏

| 时间 | 内容 |
| --- | --- |
| 5 min | 翻昨天错题本，只看"下次提醒"那一行 |
| 25 min | 新题 1 题（写 → 对答案 → 重写） |
| 10 min | 记错题：卡在哪 / 正确思路 / 一句话提醒 |

---

## 错题本格式（新建 `学习路线/SQL错题本.md`）

```text
## 题号/题型：
- 我的写法：
- 卡在哪：
- 正确思路（一句话）：
- 下次提醒：
- 复做日期：第 1 次 __ / 第 2 次 __ ✅
```

---

## 常见坑（面试官就爱问这些）

1. **`COUNT(*)` vs `COUNT(col)` vs `COUNT(1)`**：前者算所有行，中者跳过 NULL。
2. **`WHERE` 里不能直接用聚合函数**，要用 `HAVING`。
3. **`LEFT JOIN` 后用 `WHERE 右表.col = x`** → 退化成 `INNER JOIN`；想保留左表用 `ON` 里加条件或 `IS NULL` 判断。
4. **`GROUP BY` 后 `SELECT` 只能出现分组列和聚合列**（MySQL 宽松模式会坑你）。
5. **`NULL` 参与比较永远不成立**：`col != 1` 会漏掉 NULL 行。
6. **`ORDER BY` 里有 NULL**：MySQL 升序 NULL 在最前。
7. **窗口函数不能出现在 `WHERE` 里**，必须套一层子查询。
8. **日期加减**：`DATEDIFF(dt1, dt2)` 参数顺序、`DATE_SUB(dt, INTERVAL 1 DAY)` 写法。

---

## 与项目的衔接

W3 开始看数仓项目时，你会遇到大量 ETL SQL（`INSERT OVERWRITE ... SELECT`、`JOIN` 宽表、`collect_list`）。**它就是这些语法的工业版**：不用会写，但要能读懂每一行在干什么——这一步会把你零散的 SQL 知识串成体系。

→ 下一步：[[学习路线/02-离线数仓项目]]
