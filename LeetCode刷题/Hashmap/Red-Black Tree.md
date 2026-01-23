---
date: 2026-01-13
tags:
  - data-structure
  - tree
  - algorithm
  - java
  - interview
---


---

# 🌳 红黑树 (Red-Black Tree) 完全解析

红黑树是一种**自平衡**的二叉查找树，广泛应用于 Java 集合框架（HashMap、TreeMap）、Linux 内核、C++ STL 等核心组件中。

> **核心价值**: 在 $O(\log n)$ 时间内完成插入、删除、查找操作，且保证最坏情况下的性能稳定。

---

## 1. 为什么需要红黑树？

### 1.1 二叉查找树 (BST) 的问题

**二叉查找树规则**:

- 左子树所有节点 < 根节点
- 右子树所有节点 > 根节点

**退化问题**: 插入有序序列 `[1, 2, 3, 4, 5]` 会退化成**链表**：

```
1
 \
  2
   \
    3
     \
      4
       \
        5
```

- 查找时间复杂度退化为 $O(n)$

### 1.2 平衡二叉树 (AVL) 的问题

**AVL 树规则**:

- 任意节点的左右子树高度差 ≤ 1
- 通过旋转保持**严格平衡**

**问题**:

- **插入/删除成本高**: 每次操作可能需要多次旋转
- **适合读多写少**的场景

### 1.3 红黑树的优势

**设计哲学**: 牺牲严格平衡，换取更少的旋转操作

|特性|AVL 树|红黑树|
|---|---|---|
|**平衡性**|严格平衡|近似平衡|
|**最坏高度**|$1.44 \log n$|$2 \log n$|
|**查找速度**|略快|略慢|
|**插入/删除**|慢 (多次旋转)|快 (最多 3 次旋转)|
|**适用场景**|读多写少|**读写均衡**|

**结论**: 红黑树在**工程实践**中更受欢迎，因为它的综合性能更优。

---

## 2. 红黑树的五大铁律

红黑树通过以下 5 条规则保证平衡性：

> [!important] 红黑树五大规则
> 
> 1. **节点是红色或黑色**
> 2. **根节点是黑色**
> 3. **所有叶子节点 (NIL) 是黑色** (叶子是虚拟的空节点)
> 4. **红色节点的两个子节点必须是黑色** (不能有连续的红色节点)
> 5. **从任一节点到其所有叶子节点的路径，包含相同数量的黑色节点** (黑色平衡)

**记忆口诀**:

- 根叶黑 (根和叶子是黑的)
- 不红红 (红色节点不能连续)
- 黑路同 (所有路径黑色节点数相同)

---

## 3. 核心操作

### 3.1 左旋 (Left Rotate)

**场景**: 右子树过高，需要"提升"右子节点

**操作前**:

```
    x (pivot)
     \
      y
     / \
    T2  T3
```

**操作后**:

```
      y (new root)
     / \
    x   T3
     \
     T2
```

**Java 伪代码**:

```java
void leftRotate(Node x) {
    Node y = x.right;        // y 是 x 的右子节点
    x.right = y.left;        // y 的左子树变成 x 的右子树
    if (y.left != null)
        y.left.parent = x;
    
    y.parent = x.parent;     // y 替代 x 的位置
    if (x.parent == null)
        root = y;
    else if (x == x.parent.left)
        x.parent.left = y;
    else
        x.parent.right = y;
    
    y.left = x;              // x 变成 y 的左子节点
    x.parent = y;
}
```

### 3.2 右旋 (Right Rotate)

**场景**: 左子树过高，需要"提升"左子节点

**操作前**:

```
      y (pivot)
     /
    x
   / \
  T1  T2
```

**操作后**:

```
    x (new root)
   / \
  T1  y
     /
    T2
```

**Java 伪代码**:

```java
void rightRotate(Node y) {
    Node x = y.left;
    y.left = x.right;
    if (x.right != null)
        x.right.parent = y;
    
    x.parent = y.parent;
    if (y.parent == null)
        root = x;
    else if (y == y.parent.right)
        y.parent.right = x;
    else
        y.parent.left = x;
    
    x.right = y;
    y.parent = x;
}
```

---

## 4. 插入操作详解

### 4.1 插入流程

```mermaid
graph TD
    Start((插入新节点 N)) --> Color[1. 新节点染成红色]
    Color --> Root{是根节点?}
    Root -- Yes --> BlackRoot[染成黑色, 结束]
    Root -- No --> ParentBlack{父节点是黑色?}
    ParentBlack -- Yes --> End1[无需调整, 结束]
    ParentBlack -- No --> Uncle{叔叔节点颜色?}
    Uncle -- 红色 --> Case1[情况1: 变色]
    Uncle -- 黑色/null --> Position{N 的位置?}
    Position -- 左左 --> Case2[情况2: 右旋 + 变色]
    Position -- 右右 --> Case3[情况3: 左旋 + 变色]
    Position -- 左右 --> Case4[情况4: 左旋 -> 右旋 + 变色]
    Position -- 右左 --> Case5[情况5: 右旋 -> 左旋 + 变色]
    Case1 --> Recurse[递归检查祖父节点]
    Case2 --> End2((结束))
    Case3 --> End2
    Case4 --> End2
    Case5 --> End2
    Recurse --> Root
```

### 4.2 插入修复的三种情况

#### 情况 1: 叔叔是红色

```
      G(黑)              G(红)
     /  \              /  \
   P(红) U(红)  =>   P(黑) U(黑)
   /                 /
 N(红)             N(红)
```

**操作**:

- 父节点和叔叔节点变黑
- 祖父节点变红
- 将祖父节点作为新的当前节点，继续检查

#### 情况 2: 叔叔是黑色，N 是左子节点

```
      G(黑)            P(黑)
     /                /  \
   P(红)      =>    N(红) G(红)
   /
 N(红)
```

**操作**:

- 对祖父节点右旋
- 父节点变黑，祖父节点变红

#### 情况 3: 叔叔是黑色，N 是右子节点

```
    G(黑)            G(黑)
   /                /
 P(红)      =>    N(红)
   \              /
   N(红)        P(红)
```

**操作**:

- 先对父节点左旋，转换为情况 2
- 再按情况 2 处理

---

## 5. Java HashMap 中的应用

### 5.1 树化条件

在 Java 8+ 的 HashMap 中，链表会在以下条件下转为红黑树：

```java
static final int TREEIFY_THRESHOLD = 8;   // 链表长度 >= 8
static final int MIN_TREEIFY_CAPACITY = 64; // 数组长度 >= 64

// 链表转树的代码片段
if (binCount >= TREEIFY_THRESHOLD - 1) {
    treeifyBin(tab, hash);
}
```

**为什么是 8？**

- 泊松分布计算：正常情况下，链表长度达到 8 的概率不到千万分之一
- 8 是性能和空间的平衡点 (树节点大小是普通节点的 2 倍)

### 5.2 退化条件

树节点数量 ≤ 6 时，退化回链表：

```java
static final int UNTREEIFY_THRESHOLD = 6;
```

**为什么不是 8？**

- 避免频繁转换 (防止在 8 附近反复树化/链表化)

### 5.3 TreeNode 结构

```java
static final class TreeNode<K,V> extends LinkedHashMap.Entry<K,V> {
    TreeNode<K,V> parent;  // 父节点
    TreeNode<K,V> left;    // 左子节点
    TreeNode<K,V> right;   // 右子节点
    TreeNode<K,V> prev;    // 前驱节点 (维护删除后的链表)
    boolean red;           // 颜色标记
}
```

---

## 6. 时间复杂度分析

|操作|平均|最坏|
|---|---|---|
|**查找**|$O(\log n)$|$O(\log n)$|
|**插入**|$O(\log n)$|$O(\log n)$|
|**删除**|$O(\log n)$|$O(\log n)$|

**最坏情况证明**:

- 红黑树的黑色高度为 $h$
- 根据规则 5，所有路径的黑色节点数相同
- 最长路径（红黑交替）：$2h$
- 最短路径（全黑）：$h$
- 因此树高 $\leq 2 \log(n+1)$，保证 $O(\log n)$

---

## 7. 常见面试问题

### Q1: 为什么新插入的节点是红色？

- **黑色会破坏规则 5**: 增加一个黑色节点会导致某条路径的黑色节点数 +1
- **红色只可能破坏规则 4**: 出现连续红色节点，更容易修复（变色 + 旋转）

### Q2: 红黑树和 AVL 树如何选择？

- **AVL**: 查询密集型应用（如数据库索引）
- **红黑树**: 插入删除频繁的应用（如 Java 集合）

### Q3: 为什么 HashMap 不直接用红黑树？

- **空间开销**: TreeNode 是普通 Node 的 2 倍大
- **小数据量性能**: 链表长度 < 8 时，遍历比树查找更快
- **哈希分布**: 好的哈希函数下，冲突很少，大部分桶只有 1 个节点

### Q4: 删除操作有多复杂？

- 比插入更复杂，需要考虑 6 种情况
- 核心思想：维持黑色节点数平衡
- 实际应用中，删除操作较少（HashMap 扩容时会重建）

---

## 8. 可视化工具

推荐在线工具：

- [Red-Black Tree Visualization](https://www.cs.usfca.edu/~galles/visualization/RedBlack.html)
- 可以逐步观察插入、删除时的旋转和变色过程

---

## 9. 代码实现要点

```java
class RedBlackTree<K extends Comparable<K>, V> {
    private static final boolean RED = true;
    private static final boolean BLACK = false;
    
    class Node {
        K key;
        V value;
        Node left, right, parent;
        boolean color;
        
        Node(K key, V value, boolean color) {
            this.key = key;
            this.value = value;
            this.color = color;
        }
    }
    
    private Node root;
    
    // 插入节点
    public void put(K key, V value) {
        Node newNode = new Node(key, value, RED); // 新节点默认红色
        // ... BST 插入逻辑
        fixAfterInsertion(newNode); // 修复红黑树性质
    }
    
    // 插入后修复
    private void fixAfterInsertion(Node x) {
        while (x != null && x != root && x.parent.color == RED) {
            if (x.parent == x.parent.parent.left) {
                Node uncle = x.parent.parent.right;
                if (isRed(uncle)) { // 情况 1
                    setColor(x.parent, BLACK);
                    setColor(uncle, BLACK);
                    setColor(x.parent.parent, RED);
                    x = x.parent.parent;
                } else {
                    if (x == x.parent.right) { // 情况 3
                        x = x.parent;
                        leftRotate(x);
                    }
                    // 情况 2
                    setColor(x.parent, BLACK);
                    setColor(x.parent.parent, RED);
                    rightRotate(x.parent.parent);
                }
            } else {
                // 对称情况
            }
        }
        root.color = BLACK; // 规则 2：根节点必须是黑色
    }
}
```

---

**相关笔记链接**:

- [[HashMap]] - 红黑树的实际应用
- [[AVL Tree]] - 另一种平衡树
- [[B-Tree]] - 数据库索引常用结构