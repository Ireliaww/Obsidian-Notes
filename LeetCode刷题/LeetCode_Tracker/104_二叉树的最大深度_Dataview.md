---
difficulty: 简单
tags:
  - 已完成
  - 树
  - DFS
  - 递归
完成日期: 2026-01-24
用时: 5
通过情况: 一次通过
题号: 104
链接: https://leetcode.com/problems/maximum-depth-of-binary-tree/
---

# 104. 二叉树的最大深度

## 📋 题目信息

- **难度**：简单
- **标签**：#树 #DFS #递归
- **链接**：https://leetcode.com/problems/maximum-depth-of-binary-tree/
- **完成日期**：2026-01-24
- **用时**：5分钟
- **通过情况**：✅ 一次通过

---

## 📖 题目描述

给定一个二叉树，找出其最大深度。

二叉树的深度为根节点到最远叶子节点的最长路径上的节点数。

**说明**: 叶子节点是指没有子节点的节点。

**示例**：

```
给定二叉树 [3,9,20,null,null,15,7]

    3
   / \
  9  20
    /  \
   15   7

返回它的最大深度 3
```

---

## 💡 思路分析

### 初步想法

这是一道非常经典的递归题。树的最大深度 = max(左子树深度, 右子树深度) + 1。

### 最优解法

**核心思想**：
- 使用递归（DFS）
- 分治思想：问题分解为左右子树的子问题

**算法步骤**：
1. 如果节点为空，返回深度0
2. 递归计算左子树深度
3. 递归计算右子树深度
4. 返回 max(左深度, 右深度) + 1

**时间复杂度**：O(n) - 访问每个节点一次  
**空间复杂度**：O(h) - 递归栈深度，h为树高

---

## 💻 代码实现

### 方法1：递归（DFS）⭐ 推荐

```java
class Solution {
    public int maxDepth(TreeNode root) {
        // 终止条件：空节点深度为0
        if (root == null) {
            return 0;
        }
        
        // 递归计算左右子树深度
        int leftDepth = maxDepth(root.left);
        int rightDepth = maxDepth(root.right);
        
        // 返回较大值 + 1（当前层）
        return Math.max(leftDepth, rightDepth) + 1;
    }
}

// 简化版
class Solution {
    public int maxDepth(TreeNode root) {
        return root == null ? 0 : 
               Math.max(maxDepth(root.left), maxDepth(root.right)) + 1;
    }
}
```

### 方法2：迭代（BFS）

```java
class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) return 0;
        
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        int depth = 0;
        
        while (!queue.isEmpty()) {
            int size = queue.size();
            depth++;  // 每处理完一层，深度+1
            
            for (int i = 0; i < size; i++) {
                TreeNode node = queue.poll();
                if (node.left != null) queue.offer(node.left);
                if (node.right != null) queue.offer(node.right);
            }
        }
        
        return depth;
    }
}
```

### Python实现

```python
class Solution:
    def maxDepth(self, root: TreeNode) -> int:
        if not root:
            return 0
        return max(self.maxDepth(root.left), self.maxDepth(root.right)) + 1
```

---

## ⚠️ 易错点

1. **空节点处理**：
   - 忘记判断 `root == null`
   - 正确：空节点返回0，而不是-1或1

2. **递归理解**：
   - 不要纠结递归过程
   - 相信递归会返回正确结果

---

## 📊 方法对比

| 方法 | 时间复杂度 | 空间复杂度 | 优点 | 缺点 |
|------|----------|-----------|------|------|
| 递归DFS | O(n) | O(h) | 代码简洁 | 栈空间 |
| 迭代BFS | O(n) | O(w) | 避免栈溢出 | 代码复杂 |

w为树的最大宽度

---

## 🔗 相关题目

- [[111_二叉树的最小深度]] - 类似题，但要注意叶子节点定义
- [[559_N叉树的最大深度]] - N叉树版本
- [[110_平衡二叉树]] - 需要用到最大深度的概念

---

## 📚 知识点总结

### 本题涉及的知识点

- [x] 数据结构：二叉树
- [x] 算法技巧：递归、DFS、BFS
- [x] 数学原理：分治思想

### 递归三要素模板

```java
// 模板
int recursive(TreeNode root) {
    // 1. 终止条件
    if (root == null) return 基础情况;
    
    // 2. 递归左右子树
    int left = recursive(root.left);
    int right = recursive(root.right);
    
    // 3. 处理当前层
    return process(left, right);
}
```

---

## 🔄 复习记录

- [x] 第1次复习（1天后）- 日期：2026-01-25 ✅
- [ ] 第2次复习（3天后）- 日期：2026-01-27
- [ ] 第3次复习（7天后）- 日期：2026-01-31
- [ ] 第4次复习（30天后）- 日期：2026-02-23

---

## 💭 反思与收获

### 做题过程

- ✅ 立即想到递归解法
- ✅ 一次通过，无错误
- ✅ 代码简洁优雅

### 收获

- 巩固了树的递归模板
- 理解了分治思想
- 这是最基础的树题，必须秒杀

---

返回 [[树题目]] | [[LeetCode刷题记录]] | [[刷题仪表板_Dataview]]

#LeetCode #树 #递归 #简单 #已完成
