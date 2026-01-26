# 📊 LeetCode 刷题仪表板

> 🎯 使用 Dataview 自动统计和可视化刷题进度

---

## 📈 总体统计（自动更新）

### 完成情况总览

```dataview
TABLE WITHOUT ID
    choice(difficulty = "简单", "🟢", choice(difficulty = "中等", "🟡", "🔴")) as "难度",
    length(rows) as "已完成",
    choice(difficulty = "简单", 100, choice(difficulty = "中等", 150, 50)) as "目标",
    round(length(rows) * 100 / choice(difficulty = "简单", 100, choice(difficulty = "中等", 150, 50)), 1) + "%" as "进度"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
GROUP BY difficulty
SORT difficulty ASC
```

### 总计

```dataview
TABLE WITHOUT ID
    "📝 总题数" as "统计项",
    length(rows) as "已完成",
    300 as "目标",
    round(length(rows) * 100 / 300, 1) + "%" as "进度"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
```

---

## 🔥 最近完成（Top 10）

```dataview
TABLE WITHOUT ID
    file.link as "题目",
    difficulty as "难度",
    tags as "标签",
    完成日期 as "日期",
    用时 as "用时"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
SORT 完成日期 DESC
LIMIT 10
```

---

## 📅 本周完成（自动）

```dataview
TABLE WITHOUT ID
    file.link as "题目",
    difficulty as "难度",
    完成日期 as "日期"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
    AND 完成日期 >= date(today) - dur(7 days)
SORT 完成日期 DESC
```

---

## 📅 本月完成（自动）

```dataview
TABLE WITHOUT ID
    file.link as "题目",
    difficulty as "难度",
    完成日期 as "日期"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
    AND 完成日期 >= date(today) - dur(30 days)
SORT 完成日期 DESC
```

---

## 🏷️ 按知识点分类（自动）

### 树相关题目

```dataview
TABLE WITHOUT ID
    file.link as "题目",
    difficulty as "难度",
    完成日期 as "日期",
    choice(contains(file.tags, "已完成"), "✅", "⬜") as "状态"
FROM "leetcode_tracker"
WHERE contains(file.tags, "树")
SORT difficulty ASC, 完成日期 DESC
```

### 数组相关题目

```dataview
TABLE WITHOUT ID
    file.link as "题目",
    difficulty as "难度",
    完成日期 as "日期",
    choice(contains(file.tags, "已完成"), "✅", "⬜") as "状态"
FROM "leetcode_tracker"
WHERE contains(file.tags, "数组")
SORT difficulty ASC, 完成日期 DESC
```

### 动态规划题目

```dataview
TABLE WITHOUT ID
    file.link as "题目",
    difficulty as "难度",
    完成日期 as "日期",
    choice(contains(file.tags, "已完成"), "✅", "⬜") as "状态"
FROM "leetcode_tracker"
WHERE contains(file.tags, "动态规划")
SORT difficulty ASC, 完成日期 DESC
```

---

## 🔄 需要复习的题目（自动提醒）

### 今天需要复习

```dataview
TABLE WITHOUT ID
    file.link as "题目",
    difficulty as "难度",
    完成日期 as "完成日期",
    choice(date(完成日期) + dur(1 day) = date(today), "第1次", 
    choice(date(完成日期) + dur(3 days) = date(today), "第2次",
    choice(date(完成日期) + dur(7 days) = date(today), "第3次",
    choice(date(完成日期) + dur(30 days) = date(today), "第4次", "")))) as "复习次数"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
    AND (
        date(完成日期) + dur(1 day) = date(today) OR
        date(完成日期) + dur(3 days) = date(today) OR
        date(完成日期) + dur(7 days) = date(today) OR
        date(完成日期) + dur(30 days) = date(today)
    )
SORT 完成日期 ASC
```

### 本周需要复习

```dataview
TABLE WITHOUT ID
    file.link as "题目",
    difficulty as "难度",
    完成日期 as "完成日期",
    choice(date(完成日期) + dur(1 day) >= date(today) AND date(完成日期) + dur(1 day) <= date(today) + dur(7 days), "第1次", 
    choice(date(完成日期) + dur(3 days) >= date(today) AND date(完成日期) + dur(3 days) <= date(today) + dur(7 days), "第2次",
    choice(date(完成日期) + dur(7 days) >= date(today) AND date(完成日期) + dur(7 days) <= date(today) + dur(7 days), "第3次",
    choice(date(完成日期) + dur(30 days) >= date(today) AND date(完成日期) + dur(30 days) <= date(today) + dur(7 days), "第4次", "")))) as "复习次数"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
    AND (
        (date(完成日期) + dur(1 day) >= date(today) AND date(完成日期) + dur(1 day) <= date(today) + dur(7 days)) OR
        (date(完成日期) + dur(3 days) >= date(today) AND date(完成日期) + dur(3 days) <= date(today) + dur(7 days)) OR
        (date(完成日期) + dur(7 days) >= date(today) AND date(完成日期) + dur(7 days) <= date(today) + dur(7 days)) OR
        (date(完成日期) + dur(30 days) >= date(today) AND date(完成日期) + dur(30 days) <= date(today) + dur(7 days))
    )
SORT 完成日期 ASC
```

---

## 📊 按难度统计（详细）

### 简单题

```dataview
TABLE WITHOUT ID
    file.link as "题目",
    tags as "标签",
    完成日期 as "日期",
    用时 as "用时"
FROM "leetcode_tracker"
WHERE difficulty = "简单"
    AND contains(file.tags, "已完成")
SORT 完成日期 DESC
```

**完成进度**：

```dataview
TABLE WITHOUT ID
    "简单题总数: " + length(rows) as "统计"
FROM "leetcode_tracker"
WHERE difficulty = "简单" AND contains(file.tags, "已完成")
```

### 中等题

```dataview
TABLE WITHOUT ID
    file.link as "题目",
    tags as "标签",
    完成日期 as "日期",
    用时 as "用时"
FROM "leetcode_tracker"
WHERE difficulty = "中等"
    AND contains(file.tags, "已完成")
SORT 完成日期 DESC
```

### 困难题

```dataview
TABLE WITHOUT ID
    file.link as "题目",
    tags as "标签",
    完成日期 as "日期",
    用时 as "用时"
FROM "leetcode_tracker"
WHERE difficulty = "困难"
    AND contains(file.tags, "已完成")
SORT 完成日期 DESC
```

---

## 🎯 刷题效率分析

### 一次通过 vs 多次尝试

```dataview
TABLE WITHOUT ID
    choice(通过情况 = "一次通过", "✅", "⚠️") as "状态",
    length(rows) as "题数"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
GROUP BY 通过情况
```

### 平均用时（分钟）

```dataview
TABLE WITHOUT ID
    difficulty as "难度",
    round(sum(rows.用时) / length(rows), 0) + " 分钟" as "平均用时"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
    AND 用时 != null
GROUP BY difficulty
```

---

## 📆 每日打卡日历

### 最近30天打卡

```dataview
TABLE WITHOUT ID
    完成日期 as "日期",
    length(rows) as "题数",
    choice(length(rows) >= 1, "✅", "❌") as "是否打卡"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
    AND 完成日期 >= date(today) - dur(30 days)
GROUP BY 完成日期
SORT 完成日期 DESC
```

### 连续打卡天数（需手动统计）

查看上面的打卡记录，计算连续 ✅ 的天数。

---

## 🏆 成就系统

### 已解锁成就

```dataview
TABLE WITHOUT ID
    choice(length(rows) >= 1, "🌟", "⬜") + " 完成第1题" as "成就",
    choice(length(rows) >= 1, "已解锁", "未解锁") as "状态"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
```

```dataview
TABLE WITHOUT ID
    choice(length(rows) >= 10, "🌟", "⬜") + " 完成10题" as "成就",
    choice(length(rows) >= 10, "已解锁", "未解锁") as "状态",
    length(rows) + "/10" as "进度"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
```

```dataview
TABLE WITHOUT ID
    choice(length(rows) >= 50, "🌟", "⬜") + " 完成50题" as "成就",
    choice(length(rows) >= 50, "已解锁", "未解锁") as "状态",
    length(rows) + "/50" as "进度"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
```

```dataview
TABLE WITHOUT ID
    choice(length(rows) >= 100, "🎯", "⬜") + " 完成100题" as "成就",
    choice(length(rows) >= 100, "已解锁", "未解锁") as "状态",
    length(rows) + "/100" as "进度"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
```

### 专题成就

```dataview
TABLE WITHOUT ID
    choice(length(rows) >= 20, "🎯", "⬜") + " 树专题20题" as "成就",
    choice(length(rows) >= 20, "已解锁", "未解锁") as "状态",
    length(rows) + "/20" as "进度"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成") AND contains(file.tags, "树")
```

---

## 💡 使用说明

### 如何让统计生效？

在每个题目笔记的 **开头** 添加元数据（YAML frontmatter）：

```yaml
---
difficulty: 简单
tags:
  - 已完成
  - 树
  - 递归
完成日期: 2026-01-24
用时: 30
通过情况: 一次通过
---
```

### 元数据字段说明

| 字段 | 类型 | 示例 | 说明 |
|------|------|------|------|
| `difficulty` | 文本 | 简单/中等/困难 | 题目难度 |
| `tags` | 列表 | - 已完成<br>- 树 | 标签（必须包含 `已完成`） |
| `完成日期` | 日期 | 2026-01-24 | 完成日期（YYYY-MM-DD） |
| `用时` | 数字 | 30 | 用时（分钟） |
| `通过情况` | 文本 | 一次通过/多次尝试 | 通过情况 |

### 示例：完整的题目笔记

```markdown
---
difficulty: 简单
tags:
  - 已完成
  - 树
  - 递归
  - DFS
完成日期: 2026-01-24
用时: 30
通过情况: 一次通过
题号: 104
---

# 104. 二叉树的最大深度

## 题目描述
[...]

## 代码实现
[...]
```

---

## 🎨 自定义查询

### 查询模板

您可以根据需要修改 Dataview 查询：

```dataview
TABLE WITHOUT ID
    file.link as "题目",
    difficulty as "难度"
FROM "leetcode_tracker"
WHERE [条件]
SORT [排序字段] DESC
```

### 常用条件

- `contains(file.tags, "已完成")` - 已完成的题
- `difficulty = "简单"` - 简单题
- `完成日期 >= date(today) - dur(7 days)` - 最近7天
- `contains(file.tags, "树")` - 树相关

---

返回 [[LeetCode刷题记录]]

#LeetCode #Dataview #自动化
