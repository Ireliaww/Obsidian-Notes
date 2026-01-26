# 📘 Dataview 使用快速指南

> 5分钟学会使用 Dataview 自动化您的刷题笔记

---

## 🚀 第1步：启用 Dataview

1. 打开 Obsidian Settings（设置）
2. 左侧菜单选择 "Community plugins"（社区插件）
3. 找到 "Dataview"，确保已启用 ✅

---

## 📝 第2步：在题目笔记中添加元数据

### 什么是元数据（YAML Frontmatter）？

在笔记**最开头**添加的配置信息，用 `---` 包围。

### 标准模板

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
题号: 104
链接: https://leetcode.com/problems/xxx/
---
```

### 字段说明

| 字段 | 必填 | 格式 | 示例 | 说明 |
|------|------|------|------|------|
| `difficulty` | ✅ | 文本 | 简单/中等/困难 | 题目难度 |
| `tags` | ✅ | 列表 | - 已完成<br>- 树 | **必须包含** `已完成` |
| `完成日期` | ✅ | 日期 | 2026-01-24 | YYYY-MM-DD 格式 |
| `用时` | 推荐 | 数字 | 30 | 分钟数（纯数字） |
| `通过情况` | 推荐 | 文本 | 一次通过 | 一次通过/多次尝试 |
| `题号` | 可选 | 数字 | 104 | LeetCode 题号 |
| `链接` | 可选 | URL | https://... | 题目链接 |

---

## ✅ 第3步：创建第一个题目笔记

### 完整示例

创建文件：`104_二叉树的最大深度.md`

```markdown
---
difficulty: 简单
tags:
  - 已完成
  - 树
  - 递归
完成日期: 2026-01-24
用时: 5
通过情况: 一次通过
题号: 104
---

# 104. 二叉树的最大深度

## 代码实现

​```java
class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) return 0;
        return Math.max(maxDepth(root.left), maxDepth(root.right)) + 1;
    }
}
​```

## 思路

递归：深度 = max(左子树, 右子树) + 1

返回 [[刷题仪表板_Dataview]]
```

---

## 📊 第4步：查看自动统计

打开 `刷题仪表板_Dataview.md`，您会看到：

- ✅ **总体统计** 自动更新（简单1题，总计1题）
- ✅ **最近完成** 显示您刚添加的题目
- ✅ **本周完成** 显示今天完成的题
- ✅ **按知识点分类** 树相关题目列表
- ✅ **成就系统** "完成第1题" 已解锁

---

## 🎯 第5步：继续添加题目

### 方式1：使用模板（推荐）

1. 打开 `题目记录模板_Dataview.md`
2. 复制全部内容
3. 创建新文件 `226_翻转二叉树.md`
4. 粘贴并修改

### 方式2：复制已有题目

1. 复制 `104_二叉树的最大深度_Dataview.md`
2. 重命名为新题目
3. 修改 YAML 和内容

---

## 🔄 复习提醒功能

### 如何使用

1. 完成题目后，记录 `完成日期: 2026-01-24`
2. 第2天（1天后），打开 `刷题仪表板_Dataview.md`
3. 查看 **"今天需要复习"** 部分
4. 会自动显示：104题 需要第1次复习 ✅

### 复习时间表

- 第1次：1天后
- 第2次：3天后
- 第3次：7天后
- 第4次：30天后

---

## 💡 常见问题

### Q1: 为什么统计没有更新？

**检查清单**：

1. ✅ YAML 格式是否正确？
   - 必须在文件**最开头**
   - 用 `---` 包围
   - 缩进正确（tags 下的项目要缩进）

2. ✅ tags 中是否包含 `已完成`？
   ```yaml
   tags:
     - 已完成  ← 必须有这个
     - 树
   ```

3. ✅ 难度是否正确？
   ```yaml
   difficulty: 简单  ← 必须是：简单/中等/困难
   ```

4. ✅ 日期格式是否正确？
   ```yaml
   完成日期: 2026-01-24  ← YYYY-MM-DD 格式
   ```

### Q2: YAML 报错怎么办？

**常见错误**：

```yaml
# ❌ 错误：冒号后没有空格
difficulty:简单

# ✅ 正确
difficulty: 简单

# ❌ 错误：tags 缩进不对
tags:
- 已完成

# ✅ 正确
tags:
  - 已完成

# ❌ 错误：用时写成文本
用时: 30分钟

# ✅ 正确
用时: 30
```

### Q3: 如何批量修改已有题目？

1. 使用 Obsidian 的搜索功能
2. 在每个题目文件开头添加 YAML
3. 或使用 Find & Replace（查找替换）

---

## 🎨 自定义您的仪表板

### 添加新的查询

在 `刷题仪表板_Dataview.md` 任意位置添加：

```markdown
### 我的自定义查询

​```dataview
TABLE WITHOUT ID
    file.link as "题目",
    difficulty as "难度"
FROM "leetcode_tracker"
WHERE contains(file.tags, "已完成")
SORT 完成日期 DESC
LIMIT 5
​```
```

### 修改现有查询

例如，修改 "最近完成" 的数量：

```markdown
# 原来：显示 10 条
LIMIT 10

# 改成：显示 20 条
LIMIT 20
```

---

## 📚 Dataview 语法速查

### 基本结构

```dataview
TABLE/LIST/TASK [字段]
FROM [路径]
WHERE [条件]
SORT [排序]
LIMIT [数量]
```

### 常用条件

```javascript
// 包含标签
contains(file.tags, "已完成")

// 难度
difficulty = "简单"

// 日期范围
完成日期 >= date(2026-01-01)

// 组合条件（AND）
difficulty = "简单" AND contains(file.tags, "树")

// 组合条件（OR）
difficulty = "简单" OR difficulty = "中等"
```

### 常用函数

```javascript
// 日期
date(today)                    // 今天
date(today) - dur(7 days)     // 7天前
date(完成日期) + dur(1 day)    // 完成日期后1天

// 统计
length(rows)                   // 行数
sum(rows.用时)                 // 求和
round(数字, 小数位)            // 四舍五入
```

---

## 🎯 下一步

1. ✅ 完成一道新题
2. ✅ 使用模板创建笔记
3. ✅ 添加正确的 YAML
4. ✅ 打开仪表板查看统计
5. ✅ 坚持每天刷题，看着统计增长！

---

## 🔗 相关资源

- [[刷题仪表板_Dataview]] - 自动统计面板
- [[题目记录模板_Dataview]] - 标准模板
- [[104_二叉树的最大深度_Dataview]] - 示例笔记
- [Dataview 官方文档](https://blacksmithgu.github.io/obsidian-dataview/)

---

返回 [[LeetCode刷题记录]]

#Dataview #教程 #快速入门
