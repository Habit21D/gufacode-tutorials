# SQL 语句速查表（中文完整版）

> 收藏本页，SQL 查询语法一查就懂。系统学习 → [古法编程 · SQL 数据库教程](https://www.gufacode.com/sql/index.html)

SQL（结构化查询语言）是操作关系型数据库的标准语言。本速查表覆盖查询、增删改、连接、聚合等核心语法。

---

## 一、查询基础

```sql
SELECT column1, column2 FROM users;      -- 查询指定列
SELECT * FROM users;                     -- 查询所有列
SELECT DISTINCT city FROM users;        -- 去重
SELECT name AS 姓名 FROM users;          -- 起别名
```

## 二、条件过滤 WHERE

```sql
SELECT * FROM users WHERE age > 18;
SELECT * FROM users WHERE age BETWEEN 18 AND 30;
SELECT * FROM users WHERE city IN ('北京', '上海');
SELECT * FROM users WHERE name LIKE '张%';   -- % 通配任意字符
SELECT * FROM users WHERE email IS NULL;
SELECT * FROM users WHERE age > 18 AND city = '北京';
```

| 运算符 | 说明 |
|--------|------|
| `=` `!=` `<` `>` `<=` `>=` | 比较 |
| `BETWEEN a AND b` | 范围 |
| `IN (...)` | 在集合中 |
| `LIKE 'a%'` | 模糊匹配（% 任意、_ 单字符） |
| `IS NULL` / `IS NOT NULL` | 空值判断 |
| `AND` `OR` `NOT` | 逻辑组合 |

## 三、排序与分页

```sql
SELECT * FROM users ORDER BY age DESC;          -- 降序
SELECT * FROM users ORDER BY city ASC, age DESC;
SELECT * FROM users LIMIT 10;                   -- 取 10 条
SELECT * FROM users LIMIT 10 OFFSET 20;         -- 跳过 20 取 10
```

## 四、聚合函数与分组

```sql
SELECT COUNT(*) FROM users;
SELECT AVG(age), MAX(age), MIN(age), SUM(salary) FROM users;
SELECT city, COUNT(*) FROM users GROUP BY city;
SELECT city, COUNT(*) FROM users
  GROUP BY city HAVING COUNT(*) > 5;    -- 分组后过滤用 HAVING
```

> 💡 `WHERE` 在分组前过滤行，`HAVING` 在分组后过滤组。

## 五、表连接 JOIN

```sql
-- 内连接：两表都匹配的行
SELECT u.name, o.amount FROM users u
  INNER JOIN orders o ON u.id = o.user_id;

-- 左连接：保留左表所有行
SELECT u.name, o.amount FROM users u
  LEFT JOIN orders o ON u.id = o.user_id;
```

| 类型 | 说明 |
|------|------|
| `INNER JOIN` | 只返回两表匹配的行 |
| `LEFT JOIN` | 左表全保留，右表无匹配填 NULL |
| `RIGHT JOIN` | 右表全保留 |
| `FULL JOIN` | 两表全保留 |

## 六、增删改

```sql
-- 插入
INSERT INTO users (name, age) VALUES ('张三', 25);
INSERT INTO users (name, age) VALUES ('李四', 30), ('王五', 28);

-- 更新
UPDATE users SET age = 26 WHERE name = '张三';

-- 删除
DELETE FROM users WHERE age < 18;
```

> ⚠️ `UPDATE` / `DELETE` 不加 `WHERE` 会作用于整张表，务必先用 `SELECT` 验证条件。

## 七、建表与约束

```sql
CREATE TABLE users (
  id      SERIAL PRIMARY KEY,
  name    VARCHAR(50) NOT NULL,
  email   VARCHAR(100) UNIQUE,
  age     INT DEFAULT 0,
  city_id INT REFERENCES cities(id)
);

ALTER TABLE users ADD COLUMN phone VARCHAR(20);
DROP TABLE users;
CREATE INDEX idx_city ON users(city_id);   -- 建索引提升查询速度
```

---

## 常见场景速查

**查每个分类下最新一条**：用窗口函数 `ROW_NUMBER() OVER (PARTITION BY category ORDER BY created_at DESC)`

**统计去重数量**：`COUNT(DISTINCT column)`

**处理 NULL 默认值**：`COALESCE(column, '默认值')`

**子查询**：`SELECT * FROM users WHERE id IN (SELECT user_id FROM orders)`

---

📖 **想深入理解索引原理、事务、窗口函数与查询优化？**

👉 [**古法编程 · SQL 数据库完全教程**](https://www.gufacode.com/sql/index.html)（10 章，含详细名词解释，完全免费）

数据库进阶还可看 → [PostgreSQL 实战](https://www.gufacode.com/postgresql/index.html) · [Redis 实战](https://www.gufacode.com/redis/index.html)

更多免费中文编程教程 → [www.gufacode.com](https://www.gufacode.com)
