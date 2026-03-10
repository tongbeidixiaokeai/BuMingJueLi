# DR-02 SQL 基本查询：SELECT、WHERE、ORDER BY、GROUP BY、分页与聚合

## 问题

刚开始写 SQL 时，`SELECT`、`WHERE`、`ORDER BY`、`GROUP BY`、分页和聚合这些语句看起来都不难，但一组合起来就容易混乱。它们分别在解决什么问题，实际查询又该按什么思路去理解？

## 结论

1. `SELECT` 负责决定“最后要返回哪些列”，而不是决定“先处理哪一步”；SQL 的书写顺序和逻辑处理顺序不是一回事。
2. `WHERE` 用于在分组前过滤原始行，适合处理单行条件；聚合后的筛选不应放在 `WHERE`。
3. `ORDER BY` 解决结果集的排序问题，不写它就不应该假设结果天然有固定顺序。
4. `GROUP BY` 用于把多行压缩成分组结果，通常和 `COUNT`、`SUM`、`AVG`、`MAX`、`MIN` 等聚合函数一起理解。
5. 分页的本质不是“随便截一段”，而是“在确定排序规则后稳定地取结果集的某一段”；没有稳定排序的分页不可靠。

## 证据

- 当前目录的 [学习任务计划](./学习任务计划.md) 把 DR-02 放在 DR-01 之后，说明在理解表结构与约束之后，下一步就是把结构认知接到最基本的查询模型上。
- SQL 学习最常见的问题不是语法背不住，而是不清楚过滤、分组、排序和分页分别在数据流的哪一层生效，这会直接导致错误查询或错误预期。
- 后续的 Join、索引、执行计划优化，都会建立在“当前查询到底想先筛什么、再分什么、最后怎么排”的清晰模型上。

## 先建立一个最小心智模型

可以先把一条常见查询想成这样：

1. 从哪张表拿数据
2. 先筛掉哪些行
3. 是否需要分组
4. 是否需要做聚合计算
5. 最后返回哪些列
6. 如何排序
7. 取第几页

虽然 SQL 写出来通常是：

```sql
SELECT ...
FROM ...
WHERE ...
GROUP BY ...
ORDER BY ...
LIMIT ...
```

但逻辑理解上，更接近：

```text
FROM -> WHERE -> GROUP BY -> 聚合 -> SELECT -> ORDER BY -> 分页
```

这个顺序不需要死背细节，但至少要知道：

- `SELECT` 不是最先执行的概念层
- `WHERE` 先于分组
- 排序通常晚于筛选和分组
- 分页通常建立在最终结果集之上

## 1. SELECT 在决定“返回什么”

最基础的查询：

```sql
SELECT id, name, city
FROM users;
```

它回答的是：

- 从 `users` 表取数据
- 最终只返回 `id`、`name`、`city` 这几列

常见误区：

- `SELECT *` 虽然方便，但在长期代码和排查里可读性较差，也容易多取无用列
- `SELECT` 写在最前面，不代表它在理解上是第一步发生的动作

更稳妥的习惯是：

- 明确写出你真正需要的列
- 想清楚结果集是给人看、给接口返回，还是给下一层处理

## 2. WHERE 在决定“保留哪些原始行”

```sql
SELECT id, name, city
FROM users
WHERE city = 'Shanghai';
```

`WHERE` 处理的是逐行判断。

只有满足条件的原始行，才会进入后续阶段。常见用途：

- 精确匹配
- 范围过滤
- 空值判断
- 多条件组合

例如：

```sql
SELECT id, name, age
FROM users
WHERE age >= 18
  AND city = 'Shanghai';
```

要注意：

- `WHERE` 是分组前过滤
- 不能直接在 `WHERE` 里用聚合结果做判断，例如 `COUNT(*) > 1`

## 3. ORDER BY 在决定“结果怎么排”

```sql
SELECT id, name, created_at
FROM users
ORDER BY created_at DESC;
```

这表示按创建时间倒序排列，新的在前。

可以多列排序：

```sql
SELECT id, name, city, created_at
FROM users
ORDER BY city ASC, created_at DESC;
```

意思是：

- 先按 `city` 排
- 同一个 `city` 内再按 `created_at` 倒序排

关键点：

- 如果不写 `ORDER BY`，就不要假设数据库会按插入顺序、主键顺序或你“看起来像”的顺序返回
- 分页前最好先确定稳定排序，否则翻页结果可能漂移

## 4. GROUP BY 在决定“按什么口径汇总”

假设要统计每个城市有多少用户：

```sql
SELECT city, COUNT(*) AS user_count
FROM users
GROUP BY city;
```

这时 SQL 不再按“每行用户”返回，而是按“每个城市一组”返回。

可以把它理解成：

- 先按 `city` 把行分堆
- 对每一堆计算 `COUNT(*)`

常见聚合函数：

- `COUNT(*)`：计数
- `SUM(amount)`：求和
- `AVG(score)`：平均值
- `MAX(created_at)`：最大值
- `MIN(price)`：最小值

例如：

```sql
SELECT city, AVG(age) AS avg_age, COUNT(*) AS user_count
FROM users
GROUP BY city;
```

这表示每个城市输出一行，并附带平均年龄和人数。

一个重要规则是：

- 出现在 `SELECT` 里的非聚合列，通常必须出现在 `GROUP BY` 里

否则你就在要求数据库回答一个不明确的问题：

- 既然按城市分组了，那某一组里具体要返回哪个 `name`？

## 5. 聚合后的筛选不要放在 WHERE

如果要找“用户数大于 10 的城市”，错误直觉常常会写成：

```sql
-- 错误思路示意
SELECT city, COUNT(*) AS user_count
FROM users
WHERE COUNT(*) > 10
GROUP BY city;
```

这里的问题是：

- `WHERE` 处理原始行时，`COUNT(*)` 这个分组结果还没形成

正确思路应该放到聚合之后的筛选阶段：

```sql
SELECT city, COUNT(*) AS user_count
FROM users
GROUP BY city
HAVING COUNT(*) > 10;
```

最小区分可以记成：

- `WHERE`：筛原始行
- `HAVING`：筛分组结果

## 6. 分页先想清“按什么顺序取哪一段”

分页的核心不是只取 10 条，而是稳定地取“第 N 页那 10 条”。

例如：

```sql
SELECT id, name, created_at
FROM users
ORDER BY created_at DESC, id DESC
LIMIT 10 OFFSET 20;
```

这表示：

- 先按创建时间倒序
- 如果创建时间相同，再按 `id` 倒序
- 跳过前 20 条
- 再取 10 条

这通常可以理解成第 3 页，每页 10 条。

为什么要强调稳定排序：

- 如果只有 `ORDER BY created_at DESC`，而很多记录时间相同，翻页时边界可能不稳定
- 所以常常要补一个次级排序键，例如主键 `id`

## 一个完整例子

```sql
SELECT city, COUNT(*) AS user_count
FROM users
WHERE created_at >= '2026-01-01'
GROUP BY city
HAVING COUNT(*) >= 2
ORDER BY user_count DESC, city ASC
LIMIT 5 OFFSET 0;
```

可以按下面理解：

1. 从 `users` 表取数据
2. 先只保留 `2026-01-01` 之后创建的用户
3. 按城市分组
4. 统计每个城市的人数
5. 只保留人数至少 2 的城市
6. 按人数倒序、城市名升序排列
7. 取前 5 条

## 容易混淆的点

### `WHERE` 和 `HAVING` 不是一个东西

- `WHERE` 面向原始行
- `HAVING` 面向分组结果

如果这个区别不清，聚合查询几乎一定会写乱。

### 没有 `GROUP BY` 也可以有聚合

```sql
SELECT COUNT(*) AS total_users
FROM users;
```

这时相当于“把整张表当成一个整体来聚合”。

### 排序和分页经常绑在一起

没有排序的分页通常是不稳定的。只要出现分页，就应该主动问自己：

- 我到底按什么规则定义“前 10 条”？

### SQL 书写顺序不是逻辑理解顺序

新手很容易因为 `SELECT` 写在第一行，就以为它最先决定一切。更好的理解方式是：

- 先有数据来源
- 再有过滤和分组
- 最后决定返回哪些列和怎么展示

## 最小实践

```sql
SELECT city, COUNT(*) AS user_count
FROM users
WHERE age >= 18
GROUP BY city
ORDER BY user_count DESC, city ASC
LIMIT 10 OFFSET 0;
```

练习要求：

- 用自己的话解释这条查询每一部分分别在做什么。
- 判断如果把 `WHERE age >= 18` 去掉，结果口径会发生什么变化。
- 尝试改写成“统计每个城市 2026 年注册用户数量”的版本。
- 再写一条你自己的查询，至少同时包含过滤、排序、分页中的两项。

## 下一步

- 继续写 DR-03：补一篇“一对一、一对多、多对多与常见 Join 的最小关系模型”笔记，把单表查询推进到多表关系查询。