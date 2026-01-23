---
date: 2026-01-13T14:55:00  # 已根据当前时间更新
tags:
  - linked-list
  - algorithm
  - java
---

# Linked List Algorithm (Complete & Detailed)

本文档旨在总结 Java 链表刷题时需要掌握的语法、核心算法模板及底层逻辑。

## 1. 链表语法基础

### 1.1 节点定义
链表是非连续内存结构，每个节点包含数据和指向下一个节点的引用（指针）。

```java
public class ListNode {
    int val;
    ListNode next;
    ListNode() {}
    ListNode(int val) { this.val = val; }
    ListNode(int val, ListNode next) { this.val = val; this.next = next; }
}
```

### 1.2 核心特性对比
| 特性 | 数组 (Array) | 链表 (Linked List) |
| :--- | :--- | :--- |
| **访问速度** | O(1) (支持随机访问) | O(N) (需从头遍历) |
| **增删速度** | O(N) (涉及元素搬移) | O(1) (仅需修改指针指向) |
| **内存分配** | 静态/连续空间 | 动态/离散空间 |

---

## 2. 核心技巧：虚拟头节点 (Dummy Node)

> [!tip] 为什么要用 Dummy Node？
> 在链表操作中，头节点 head 经常会发生变化（比如被删除、或在最前面插入新节点）。引入 dummy 节点后，head 变成了 dummy.next，从而使得所有节点的处理逻辑完全统一，无需特判头节点。

代码示例：
```java
public ListNode removeElements(ListNode head, int val) {
    ListNode dummy = new ListNode(-1);
    dummy.next = head;
    ListNode cur = dummy;
    
    while (cur.next != null) {
        if (cur.next.val == val) {
            cur.next = cur.next.next; // 删除操作
        } else {
            cur = cur.next;
        }
    }
    return dummy.next;
}
```
---

## 3. 重点算法模板与详细解析

### 3.1 链表翻转 (Reverse List)
核心点：在修改 curr.next 之前，必须先暂存原本的 next 节点，否则会断链。


```java
public ListNode reverseList(ListNode head) {
    ListNode prev = null;
    ListNode curr = head;
    while (curr != null) {
        ListNode nextTemp = curr.next; // 1. 暂存：防止丢失后续节点
        curr.next = prev;              // 2. 翻转：指向前驱
        prev = curr;                   // 3. 推进：prev 移动到当前
        curr = nextTemp;               // 4. 推进：curr 移动到下一个
    }
    return prev; 
}
```

### 3.2 快慢指针应用 (Fast & Slow Pointers)

#### A. 寻找链表中点
当快指针 fast 每次走两步，慢指针 slow 每次走一步。当 fast 到达末尾时，slow 正好在中点。

```java
public ListNode findMiddle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
```

#### B. 环形链表判定与入口点

```java
public ListNode detectCycle(ListNode head) {
    ListNode fast = head, slow = head;
    while (fast != null && fast.next != null) {
        fast = fast.next.next;
        slow = slow.next;
        if (fast == slow) { // 1. 确定有环
            ListNode index1 = fast; // 相遇点
            ListNode index2 = head; // 起点
            while (index1 != index2) { // 2. 同步走，再次相遇即为入口
                index1 = index1.next;
                index2 = index2.next;
            }
            return index1;
        }
    }
    return null;
}
```

### 3.3 K 个一组翻转 (Reverse Nodes in k-Group)
难点：局部翻转与宏观递归的结合。


```java
public ListNode reverseKGroup(ListNode head, int k) {
    ListNode node = head;
    for (int i = 0; i < k; i++) {
        if (node == null) return head; // 不足 k 个，不翻转
        node = node.next;
    }
    // 1. 翻转当前 k 个节点
    ListNode newHead = reverse(head, node);
    // 2. 递归连接后续部分
    head.next = reverseKGroup(node, k);
    return newHead;
}

// 辅助：反转区间 [left, right)
private ListNode reverse(ListNode left, ListNode right) {
    ListNode prev = null, curr = left;
    while (curr != right) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```

---

## 4. 重点难点分析

### 4.1 指针丢失与 NPE (NullPointerException)
* 指针丢失：在执行 a.next = b 这种指向修改前，一定要确认是否还需要原本的 a.next。
* NPE 预防：
    * 访问 node.next -> 必须确认 node != null。
    * 访问 node.next.next -> 必须确认 node != null 且 node.next != null。

### 4.2 递归 vs 迭代
* 递归：代码极简，但有 O(N) 栈空间消耗。
* 迭代：面试首选，空间复杂度 O(1)，逻辑更考查对指针移动的控制。

---

## 5. 刷题进度 Checklist

- [ ] [[206. 反转链表]] ⭐
- [ ] [[141. 环形链表]] ⭐
- [ ] [[21. 合并两个有序链表]] ⭐
- [ ] [[19. 删除倒数第N个节点]] ⭐⭐
- [ ] [[25. K个一组翻转链表]] ⭐⭐⭐

---