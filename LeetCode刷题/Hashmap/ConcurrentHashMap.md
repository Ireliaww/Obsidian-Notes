---
date: 2026-01-13
tags:
  - java
  - collection
  - concurrency
  - interview
---


---

# 🔒 ConcurrentHashMap 并发编程核心

ConcurrentHashMap 是 Java 并发包中最重要的线程安全容器，专为高并发场景设计。它在保证线程安全的同时，提供了远超 Hashtable 的性能。

---

## 1. 为什么需要 ConcurrentHashMap？

### 1.1 HashMap 的问题

- **❌ 线程不安全**: 多线程 put 会导致数据丢失
- **❌ 死循环风险**: Java 7 中，并发扩容可能导致链表成环，CPU 100%
- **❌ 数据不一致**: 可能读到脏数据或 null

### 1.2 Hashtable 的问题

- **✅ 线程安全**: 所有方法都加了 `synchronized`
- **❌ 性能极低**: 全表锁，任何操作都会锁住整个表
- **❌ 已过时**: JDK 1.0 遗留产物，不推荐使用

### 1.3 ConcurrentHashMap 的优势

- **✅ 线程安全**: 通过分段锁 / CAS 实现
- **✅ 高性能**: 读操作几乎无锁，写操作细粒度锁
- **✅ 现代化**: 支持 Java 8+ 函数式编程

---

## 2. 核心原理演进

### 2.1 Java 7 实现：分段锁 (Segment)

```
ConcurrentHashMap
    ├── Segment[0] (继承 ReentrantLock)
    │   └── HashEntry[] (小型 HashMap)
    ├── Segment[1]
    │   └── HashEntry[]
    └── Segment[15]
        └── HashEntry[]
```

**核心思想**:

- 将整个 Map 分成 16 个 Segment (默认值，可配置为 2^n)
- 每个 Segment 独立加锁，互不影响
- **并发度 = Segment 数量** (默认 16 个线程可同时写)

**问题**:

- 结构复杂，维护困难
- Segment 数量初始化后不可变，无法根据并发情况动态调整
- 统计 size() 需要锁所有 Segment，成本高

### 2.2 Java 8+ 实现：Node + CAS + synchronized

**结构简化**:

```
数组 (Node[])
    ├── Node (链表节点)
    ├── TreeNode (红黑树节点)
    └── ForwardingNode (扩容标记)
```

**锁粒度更细**:

- 放弃 Segment，直接锁**桶 (Bucket)**
- 只在发生哈希冲突时，才对**当前桶的头节点**加 `synchronized`
- 没有冲突时，使用 **CAS** 无锁插入

**关键优化**:

|操作|实现方式|锁开销|
|---|---|---|
|**读操作 (get)**|volatile 读 + 无锁|✅ 无锁|
|**插入空桶**|CAS|✅ 无锁|
|**插入有冲突**|synchronized (头节点)|⚠️ 细粒度锁|
|**扩容**|多线程协作|⚠️ 分段并发|

---

## 3. 核心方法详解

### 3.1 put 方法流程

```mermaid
graph TD
    Start((put K,V)) --> CalcHash[计算 Hash]
    CalcHash --> CheckTable{table 初始化?}
    CheckTable -- No --> InitTable[initTable 初始化]
    CheckTable -- Yes --> FindBucket
    InitTable --> FindBucket[定位桶位置]
    FindBucket --> BucketEmpty{桶为空?}
    BucketEmpty -- Yes --> CAS[CAS 插入新节点]
    BucketEmpty -- No --> Expanding{正在扩容?}
    Expanding -- Yes --> HelpTransfer[协助扩容]
    Expanding -- No --> Lock[synchronized 锁住头节点]
    Lock --> IsTree{红黑树?}
    IsTree -- Yes --> TreePut[树节点插入]
    IsTree -- No --> ChainPut[链表尾插]
    ChainPut --> CheckTreeify{链表长度 >= 8?}
    CheckTreeify -- Yes --> Treeify[转红黑树]
    CheckTreeify -- No --> AddCount
    CAS --> AddCount
    HelpTransfer --> AddCount
    TreePut --> AddCount
    Treeify --> AddCount[addCount 计数]
    AddCount --> CheckResize{需要扩容?}
    CheckResize -- Yes --> Transfer[多线程扩容]
    CheckResize -- No --> End((End))
```

### 3.2 get 方法 (几乎无锁)

```java
public V get(Object key) {
    Node<K,V>[] tab; 
    Node<K,V> e; 
    int n, eh; 
    K ek;
    
    int h = spread(key.hashCode()); // 扰动函数
    
    // 关键：table 和 Node.val 都是 volatile，保证可见性
    if ((tab = table) != null && (n = tab.length) > 0 &&
        (e = tabAt(tab, (n - 1) & h)) != null) {
        
        // 头节点匹配
        if ((eh = e.hash) == h) {
            if ((ek = e.key) == key || (ek != null && key.equals(ek)))
                return e.val;
        }
        // hash < 0 说明是树节点或扩容节点
        else if (eh < 0)
            return (p = e.find(h, key)) != null ? p.val : null;
        
        // 遍历链表
        while ((e = e.next) != null) {
            if (e.hash == h &&
                ((ek = e.key) == key || (ek != null && key.equals(ek))))
                return e.val;
        }
    }
    return null;
}
```

**为什么读不需要加锁？**

- `table` 和 `Node.val` 都用 `volatile` 修饰
- volatile 保证**内存可见性**：写线程修改后，读线程立即可见
- 使用 `Unsafe.getObjectVolatile()` 读取数组元素

### 3.3 扩容机制 (transfer)

**Java 8 的革命性改进：多线程协作扩容**

1. **扩容触发**: 当 `元素数量 > 阈值` 或 `链表长度 >= 8 但数组长度 < 64`
2. **分段并发**:
    - 将旧数组分成多个区间
    - 多个线程同时处理不同区间
    - 使用 `ForwardingNode` 标记已迁移的桶
3. **迁移规则**:
    - 与 HashMap 相同：根据 hash 新增位是 0 或 1
    - 0 → 原位置
    - 1 → 原位置 + 旧容量

---

## 4. 关键设计细节

### 4.1 CAS 操作

```java
// 使用 Unsafe 的 CAS 操作，无锁插入
static final <K,V> boolean casTabAt(Node<K,V>[] tab, int i,
                                     Node<K,V> c, Node<K,V> v) {
    return U.compareAndSetObject(tab, ((long)i << ASHIFT) + ABASE, c, v);
}
```

**CAS (Compare-And-Swap)**:

- 原子操作：比较内存值，相等则替换
- CPU 指令级支持，无需加锁
- 适用于低冲突场景

### 4.2 为什么不允许 null 键值？

- **设计哲学**: Doug Lea 认为 null 会引起二义性
- **并发问题**: `map.get(key) == null` 无法区分：
    - key 不存在？
    - key 存在但 value 为 null？
- 在并发环境下，无法通过 `containsKey()` 再次检查（可能已被其他线程修改）

### 4.3 size() 的挑战

**问题**: 并发环境下，如何统计准确的元素数量？

**Java 7 方案**:

- 尝试 2 次不加锁统计
- 如果两次结果一致，返回
- 否则锁住所有 Segment 再统计

**Java 8 方案**:

- 使用 `baseCount` + `CounterCell[]` 分段计数
- 类似 LongAdder 的设计，减少竞争
- 调用 `size()` 时汇总所有计数器

---

## 5. 常用 API

### 5.1 基础操作

```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();

// 线程安全的 put
map.put("key", 1);

// 线程安全的 get (无锁)
Integer val = map.get("key");

// 原子操作：不存在才插入
map.putIfAbsent("key", 2); // 返回 1，不会覆盖
```

### 5.2 原子更新操作 (Java 8+)

```java
// 计数器：原子 +1
map.merge("counter", 1, Integer::sum);

// 条件更新：只有值为 1 时才替换为 2
map.replace("key", 1, 2);

// 原子计算：不存在时初始化，存在时累加
map.compute("key", (k, v) -> v == null ? 1 : v + 1);
```

---

## 6. 面试高频问题

### Q1: ConcurrentHashMap 和 Hashtable 的区别？

|特性|ConcurrentHashMap|Hashtable|
|---|---|---|
|**锁机制**|分段锁 / CAS + synchronized|全表锁 (synchronized)|
|**并发度**|高 (桶级别)|低 (表级别)|
|**读性能**|无锁读|加锁读|
|**null 支持**|不允许|不允许|
|**推荐度**|✅ 推荐|❌ 过时|

### Q2: Java 7 和 Java 8 的区别？

|维度|Java 7|Java 8|
|---|---|---|
|**结构**|Segment + HashEntry|Node + 红黑树|
|**锁粒度**|Segment 级 (粗)|桶级 (细)|
|**并发度**|Segment 数量 (固定)|桶数量 (动态)|
|**扩容**|单线程|多线程协作|

### Q3: 为什么 get 不需要加锁？

- `volatile` 保证可见性
- 数组和节点的 `val` 都是 volatile
- 写操作的修改会立即对读操作可见

### Q4: ConcurrentHashMap 能完全替代 synchronized 吗？

**不能！** ConcurrentHashMap 只保证单个操作的原子性，无法保证**复合操作**的原子性。

```java
// ❌ 非原子操作，有并发问题
if (!map.containsKey("key")) {
    map.put("key", value); // 中间可能被其他线程插入
}

// ✅ 原子操作
map.putIfAbsent("key", value);
```

---

## 7. 最佳实践

### 7.1 初始化容量

```java
// 预估元素数量，避免扩容
int expectedSize = 10000;
int initialCapacity = (int) (expectedSize / 0.75) + 1;
ConcurrentHashMap<K, V> map = new ConcurrentHashMap<>(initialCapacity);
```

### 7.2 选择合适的数据结构

- **读多写少**: ConcurrentHashMap
- **写多读少**: 考虑 `CopyOnWriteArrayList` (适合小数据量)
- **需要排序**: `ConcurrentSkipListMap`
- **高并发计数**: `LongAdder` 而非 `AtomicLong`

---

**相关笔记链接**:

- [[HashMap]] - 单线程版本
- [[Red-Black Tree]] - 树化机制
- [[Java 并发编程]] - 锁与 CAS