---
date: 2026-01-13
tags:
  - java
  - collection
  - hashmap
  - interview
---

# ☕ Java HashMap 全方位指南

HashMap 是 Java 集合框架中最重要的一员，也是面试中**必问**的数据结构。它基于 **哈希表** 实现，允许 `null` 键和 `null` 值。

---

## 1. 实战语法 (Syntax & Usage)

在 LeetCode 刷题或开发中，熟练掌握以下 API 能极大提升效率。

### 1.1 基础定义与初始化

```java
// 推荐：使用接口引用
Map<String, Integer> map = new HashMap<>();

// 指定初始容量 (避免频繁扩容，提升性能)
// 如果你预计存 1000 个元素，建议初始化：1000 / 0.75 + 1 = 1334
Map<String, Integer> map = new HashMap<>(1334);
```

### 1.2 增删改查 (CRUD)

```java
map.put("Apple", 1);
map.put("Banana", 2);

// 获取值，如果不存在返回 null
Integer count = map.get("Apple"); 

// ⭐ 刷题神器：获取值，如果不存在返回默认值 (避免空指针)
int val = map.getOrDefault("Orange", 0); 

// 判断是否存在
boolean hasKey = map.containsKey("Apple");
boolean hasValue = map.containsValue(1);

// 删除
map.remove("Apple");
```

### 1.3 遍历方式 (Iteration)

> [!tip] 最佳实践 推荐使用 `entrySet()` 进行遍历，效率最高（一次性拿到 Key 和 Value）。

```java
// 方式 1: EntrySet (推荐)
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    String k = entry.getKey();
    Integer v = entry.getValue();
}

// 方式 2: KeySet (如果只需要 Key)
for (String key : map.keySet()) { ... }

// 方式 3: ForEach (Java 8 Lambda)
map.forEach((k, v) -> System.out.println(k + ": " + v));
```

### 1.4 高阶技巧 (Java 8+)

```java
// 如果 Key 不存在，则计算并存入 (常用于构建缓存/图的邻接表)
map.computeIfAbsent("ListKey", k -> new ArrayList<>()).add("Value");

// 计数器更新神器 (Word Count 场景)
// 原义：如果有 "Apple"，则值 +1；如果没有，则存入 1
map.merge("Apple", 1, Integer::sum);
```

---

## 2. 核心原理与底层结构 (Under the Hood)

### 2.1 存储结构演进

|版本|实现方式|解决冲突|插入方式|
|---|---|---|---|
|**Java 7**|数组 + 链表|拉链法|**头插法** (容易死循环)|
|**Java 8+**|数组 + 链表 + **红黑树**|拉链法 + 树化|**尾插法** (解决死循环)|

### 2.2 关键参数

- **Capacity (容量)**: 数组长度，默认 16，必须是 2的幂。
- **LoadFactor (负载因子)**: 默认 0.75。衡量 HashMap 的拥挤程度。
- **Threshold (扩容阈值)**: `Capacity * LoadFactor`。超过此值触发 `resize()`。
- **TREEIFY_THRESHOLD**: 链表转红黑树阈值，默认为 **8** (且数组长度 >= 64)。
- **UNTREEIFY_THRESHOLD**: 红黑树退化为链表阈值，默认为 **6**。

### 2.3 Put 方法执行流程 (Mermaid)

``` mermaid 
graph TD
    Start((Put Start)) --> Hash["步骤1：计算哈希 h ^ (h >>> 16)"]
    Hash --> Index["步骤2：计算下标 i = (n-1) & hash"]
    Index --> Empty{步骤3： 桶是否为空?}
    
    Empty -- 是 --> NewNode[直接插入新节点]
    Empty -- 否 --> Collision{Key 是否已存在?}
    
    Collision -- 是 --> Update[覆盖旧的 Value]
    Collision -- 否 --> IsTree{当前是红黑树吗?}
    
    IsTree -- 是 --> TreeInsert[执行红黑树插入]
    IsTree -- 否 --> ChainInsert[执行链表尾插]
    
    ChainInsert --> CheckTree{链表长度 >= 8?}
    CheckTree -- 是 --> Treeify[转为红黑树]
    CheckTree -- 否 --> CheckSize
    
    NewNode --> CheckSize
    Update --> CheckSize
    TreeInsert --> CheckSize
    
    CheckSize{Size > Threshold?}
    CheckSize -- 是 --> Resize["步骤5：触发扩容 (x2)"]
    CheckSize -- 否 --> End((结束))
```

---

## 3. 重点难点解析 (Difficulties)

### 3.1 为什么容量必须是 2 的幂？

> [!question] 为什么不用 `hash % length`？ 计算机做位运算 `&` 比取模 `%` 快得多。 当 `length` 为 2^n 时，`hash % length` 等价于 **`hash & (length - 1)`**。 例如：16 (10000) - 1 = 15 (01111)。`&` 操作能快速截取低位作为下标。

### 3.2 为什么 Java 8 要引入红黑树？

- **问题**: 在极端哈希冲突下（所有 Key 都在同一个桶），链表长度过长，查找退化为 O(n)。
- **解决**: 红黑树是平衡二叉查找树，查找复杂度稳定在 O(log n)。
- **代价**: 树节点占用的空间是普通节点的 2 倍，所以只有在链表太长时才转换。

### 3.3 为什么重写 equals 必须重写 hashCode？

这是 HashMap 正常工作的前提：

1. **定位**: `hashCode` 决定对象在数组的哪个桶（Bucket）。
2. **确定**: `equals` 决定在桶（链表）中到底是哪个节点。

- 如果不重写 `hashCode`，两个业务上相等的对象（如 `new Person("Tom")` 和 `new Person("Tom")`）会算出不同的 Hash 值，导致无法找到对应的 Value，出现**内存泄露**或逻辑错误。

---

## 4. 常见考题 (Interview Checklist)

- [ ] **HashMap 是线程安全的吗？**
    
    - 不是。多线程下 Put 可能导致数据丢失；Java 7 扩容可能导致死循环（CPU 100%）。
    - **解决**: 使用 `ConcurrentHashMap`。
- [ ] **Java 8 对扩容做了什么优化？**
    
    - Java 7 需要重新计算每个元素的 Hash 值。
    - Java 8 不需要重算。只需要看 Hash 值新增的那一位是 0 还是 1。
        - **0**: 留在原地。
        - **1**: 移动到 `原索引 + 旧数组长度` 的位置。
- [ ] **HashMap 的 Key 可以是 null 吗？**
    
    - 可以。Key 为 null 时，固定存放在 `index = 0` 的位置。
- [ ] **一般用什么对象做 Key？**
    
    - **String** 或 **Integer**。因为它们是**不可变（Immutable）**的，创建后 Hash 值不会变，且重写了规范的 `hashCode` 和 `equals`。
    - 如果用可变对象做 Key，修改对象属性导致 Hash 值变化，就再也取不到 Value 了。

---

## 5. 对比 (Comparison)

|特性|HashMap|Hashtable|ConcurrentHashMap|LinkedHashMap|
|---|---|---|---|---|
|**线程安全**|❌ 否|✅ 是 (全表锁)|✅ 是 (分段/CAS)|❌ 否|
|**Null Key**|✅ 允许|❌ 不允许|❌ 不允许|✅ 允许|
|**有序性**|❌ 无序|❌ 无序|❌ 无序|✅ 插入顺序|
|**效率**|高|低 (已被淘汰)|高|略低于 HashMap|

---

**Obsidian 使用建议**：

- 遇到多线程问题，链接到 [[ConcurrentHashMap]] 笔记。
- 遇到红黑树原理，链接到 [[Red-Black Tree]] 笔记。