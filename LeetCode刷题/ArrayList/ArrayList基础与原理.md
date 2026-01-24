# ArrayList基础与原理

> 返回 [[Java ArrayList 知识体系]]

## 什么是 ArrayList？

ArrayList 是 Java 集合框架中最常用的类之一，是基于**动态数组**实现的**可变大小**的列表。

### 继承关系

```java
java.lang.Object
  ↳ java.util.AbstractCollection<E>
      ↳ java.util.AbstractList<E>
          ↳ java.util.ArrayList<E>

// 实现的接口
public class ArrayList<E> extends AbstractList<E>
        implements List<E>, RandomAccess, Cloneable, java.io.Serializable
```

### 核心特点

| 特性 | 说明 |
|------|------|
| **有序性** | 元素按添加顺序存储 |
| **可重复** | 允许重复元素 |
| **允许 null** | 可以存储 null 值 |
| **索引访问** | 支持通过索引快速访问 O(1) |
| **动态扩容** | 自动增长容量 |
| **非线程安全** | 多线程需要外部同步 |

## ArrayList 的底层实现

### 核心源码（JDK 8）

```java
public class ArrayList<E> extends AbstractList<E>
        implements List<E>, RandomAccess, Cloneable, java.io.Serializable {
    
    // 默认初始容量
    private static final int DEFAULT_CAPACITY = 10;
    
    // 空数组实例
    private static final Object[] EMPTY_ELEMENTDATA = {};
    
    // 默认空数组实例
    private static final Object[] DEFAULTCAPACITY_EMPTY_ELEMENTDATA = {};
    
    // 存储元素的数组（核心！）
    transient Object[] elementData;
    
    // 实际元素个数
    private int size;
    
    // 最大数组容量（部分 JVM 保留头信息）
    private static final int MAX_ARRAY_SIZE = Integer.MAX_VALUE - 8;
}
```

### 关键字段解析

#### 1. elementData - 核心存储数组

```java
transient Object[] elementData;
```

- **类型**：Object 数组
- **作用**：实际存储元素
- **transient**：不参与序列化（自定义序列化逻辑）
- **容量 vs 大小**：
  - `elementData.length`：数组容量（可用空间）
  - `size`：实际元素个数

```java
// 示例
ArrayList<String> list = new ArrayList<>(10);
// elementData.length = 10（容量）
// size = 0（元素个数）

list.add("A");
// elementData.length = 10（容量不变）
// size = 1（元素个数增加）
```

#### 2. size - 元素个数

```java
private int size;
```

- 当前列表中的元素数量
- 不等于 `elementData.length`（容量）

#### 3. modCount - 修改次数（继承自 AbstractList）

```java
protected transient int modCount = 0;
```

- 记录结构性修改次数
- 用于快速失败（fail-fast）机制
- 详见 [[ArrayList面试题精选#快速失败机制]]

## ArrayList vs 数组

### 数组的局限性

```java
// 1. 固定大小
String[] array = new String[10];
// 无法动态增长，容量固定为 10

// 2. 无法直接获取元素个数
// array.length 是容量，不是实际元素数
String[] array = new String[10];
array[0] = "A";
// 无法知道有多少个非 null 元素

// 3. 操作不便
// 插入、删除需要手动移动元素
```

### ArrayList 的优势

```java
// 1. 动态大小
ArrayList<String> list = new ArrayList<>();
list.add("A");  // 自动扩容
list.add("B");
// 可以无限添加（受内存限制）

// 2. 方便的操作
list.size();           // 获取元素个数
list.contains("A");    // 查找元素
list.remove("A");      // 删除元素
list.clear();          // 清空

// 3. 丰富的 API
list.sort(Comparator.naturalOrder());
list.subList(0, 5);
Collections.reverse(list);
```

### 对比表

| 特性 | 数组 | ArrayList |
|------|------|-----------|
| 大小 | 固定 | 动态 |
| 类型 | 基本类型 + 对象 | 只能对象（泛型） |
| 性能 | 稍快（直接访问） | 稍慢（包装） |
| API | 简单 | 丰富 |
| 安全性 | 越界抛异常 | 越界抛异常 |

## ArrayList 的构造方法

### 1. 无参构造（最常用）

```java
public ArrayList() {
    this.elementData = DEFAULTCAPACITY_EMPTY_ELEMENTDATA;
}

// 使用
ArrayList<String> list = new ArrayList<>();
// 初始时 elementData 是空数组
// 首次 add 时才初始化为容量 10
```

⚠️ **注意**：不是立即创建容量 10 的数组，而是延迟初始化（JDK 7+）

### 2. 指定初始容量

```java
public ArrayList(int initialCapacity) {
    if (initialCapacity > 0) {
        this.elementData = new Object[initialCapacity];
    } else if (initialCapacity == 0) {
        this.elementData = EMPTY_ELEMENTDATA;
    } else {
        throw new IllegalArgumentException("Illegal Capacity: " + initialCapacity);
    }
}

// 使用
ArrayList<String> list = new ArrayList<>(100);
// 立即创建容量为 100 的数组
```

💡 **性能优化**：如果知道大概元素数量，建议预估容量
```java
// ❌ 默认容量，会多次扩容
ArrayList<String> list = new ArrayList<>();
for (int i = 0; i < 10000; i++) {
    list.add("item");  // 会触发多次扩容
}

// ✅ 预估容量，避免扩容
ArrayList<String> list = new ArrayList<>(10000);
for (int i = 0; i < 10000; i++) {
    list.add("item");  // 无需扩容
}
```

详见 [[ArrayList性能优化#容量预估]]

### 3. 从集合创建

```java
public ArrayList(Collection<? extends E> c) {
    elementData = c.toArray();
    if ((size = elementData.length) != 0) {
        // c.toArray 可能不返回 Object[]（Bug 6260652）
        if (elementData.getClass() != Object[].class)
            elementData = Arrays.copyOf(elementData, size, Object[].class);
    } else {
        this.elementData = EMPTY_ELEMENTDATA;
    }
}

// 使用
List<String> original = Arrays.asList("A", "B", "C");
ArrayList<String> copy = new ArrayList<>(original);

// 常见用法：数组转 ArrayList
String[] array = {"A", "B", "C"};
ArrayList<String> list = new ArrayList<>(Arrays.asList(array));
```

## ArrayList 的关键特性

### 1. 有序性

```java
ArrayList<String> list = new ArrayList<>();
list.add("C");
list.add("A");
list.add("B");

System.out.println(list);  // [C, A, B]
// 保持添加顺序
```

### 2. 可重复

```java
ArrayList<String> list = new ArrayList<>();
list.add("A");
list.add("A");
list.add("A");

System.out.println(list);  // [A, A, A]
// 允许重复元素
```

### 3. 允许 null

```java
ArrayList<String> list = new ArrayList<>();
list.add(null);
list.add("A");
list.add(null);

System.out.println(list);  // [null, A, null]
// 可以存储 null
```

### 4. 随机访问（RandomAccess 接口）

```java
public class ArrayList<E> extends AbstractList<E>
        implements List<E>, RandomAccess, ... {
    // RandomAccess 是标记接口（无方法）
    // 表示支持快速随机访问
}

// 用途：某些算法会检查是否实现了 RandomAccess
if (list instanceof RandomAccess) {
    // 使用索引遍历（更快）
    for (int i = 0; i < list.size(); i++) {
        process(list.get(i));
    }
} else {
    // 使用迭代器遍历
    for (E e : list) {
        process(e);
    }
}
```

## ArrayList 的内存布局

### 对象结构

```
ArrayList 对象（堆内存）
┌─────────────────────────┐
│ Object Header (12字节)   │  对象头
├─────────────────────────┤
│ elementData (4字节)      │  引用指向数组
├─────────────────────────┤
│ size (4字节)            │  元素个数
├─────────────────────────┤
│ modCount (4字节)        │  修改次数
├─────────────────────────┤
│ ... 其他字段            │
└─────────────────────────┘
         │
         ↓
elementData 数组（堆内存）
┌─────────────────────────┐
│ 数组头 (16字节)         │
├─────────────────────────┤
│ [0]: 引用 → 元素对象    │  4字节（32位）/8字节（64位）
├─────────────────────────┤
│ [1]: 引用 → 元素对象    │
├─────────────────────────┤
│ [2]: null               │
├─────────────────────────┤
│ ...                     │
└─────────────────────────┘
```

### 内存计算

```java
ArrayList<String> list = new ArrayList<>();
list.add("A");
list.add("B");

// 内存占用（粗略估算，64位JVM，开启压缩指针）：
// ArrayList 对象：约 24 字节
// elementData 数组（容量10）：16 + 10*4 = 56 字节
// 字符串对象 "A"：约 48 字节
// 字符串对象 "B"：约 48 字节
// 总计：约 176 字节
```

## ArrayList 的线程安全问题

### 问题演示

```java
ArrayList<Integer> list = new ArrayList<>();

// 10 个线程同时添加
for (int i = 0; i < 10; i++) {
    new Thread(() -> {
        for (int j = 0; j < 1000; j++) {
            list.add(j);
        }
    }).start();
}

Thread.sleep(1000);
System.out.println(list.size());
// 期望：10000
// 实际：可能小于 10000（数据丢失）
// 或抛出：ArrayIndexOutOfBoundsException
```

### 为什么不安全？

```java
public boolean add(E e) {
    ensureCapacityInternal(size + 1);  // ① 检查容量
    elementData[size++] = e;           // ② 赋值并递增
    return true;
}

// 线程不安全分析：
// 线程 A 执行到 ①，size = 5
// 线程 B 执行到 ①，size = 5（还没被 A 修改）
// 线程 A 执行 ②，elementData[5] = A, size = 6
// 线程 B 执行 ②，elementData[5] = B, size = 6（覆盖了 A）
// 结果：丢失了一个元素，size 少计数
```

### 解决方案

```java
// 方案 1：使用 Vector（不推荐，性能差）
List<String> list = new Vector<>();

// 方案 2：使用 Collections.synchronizedList
List<String> list = Collections.synchronizedList(new ArrayList<>());

// 方案 3：使用 CopyOnWriteArrayList（读多写少）
List<String> list = new CopyOnWriteArrayList<>();

// 方案 4：外部同步
List<String> list = new ArrayList<>();
synchronized (list) {
    list.add("item");
}
```

详见 [[ArrayList面试题精选#线程安全问题]]

## ArrayList 的序列化

### 为什么 elementData 是 transient？

```java
transient Object[] elementData;
```

因为 ArrayList 自定义了序列化逻辑，只序列化实际元素：

```java
private void writeObject(java.io.ObjectOutputStream s)
    throws java.io.IOException {
    int expectedModCount = modCount;
    s.defaultWriteObject();
    
    // 写入 size（实际元素个数）
    s.writeInt(size);
    
    // 只序列化实际元素（不序列化整个数组）
    for (int i = 0; i < size; i++) {
        s.writeObject(elementData[i]);
    }
    
    if (modCount != expectedModCount) {
        throw new ConcurrentModificationException();
    }
}
```

**好处**：
- 节省空间（不序列化空槽位）
- 提高效率

```java
// 示例
ArrayList<String> list = new ArrayList<>(100);  // 容量 100
list.add("A");
list.add("B");
// size = 2

// 如果序列化整个 elementData：需要序列化 100 个槽位
// 自定义序列化：只序列化 2 个元素
```

## 相关笔记

- [[ArrayList扩容机制]] - 深入理解动态扩容
- [[ArrayList常用方法详解]] - API 使用详解
- [[ArrayList源码解析]] - 完整源码分析
- [[ArrayList与其他集合对比]] - 选择合适的集合

## 小测验

1. ArrayList 的底层数据结构是什么？

<details>
<summary>点击查看答案</summary>

Object 数组（`Object[] elementData`）
</details>

2. ArrayList 的默认初始容量是多少？

<details>
<summary>点击查看答案</summary>

10（但延迟初始化，首次 add 时才创建）
</details>

3. ArrayList 是线程安全的吗？

<details>
<summary>点击查看答案</summary>

不是。多线程环境需要使用 Collections.synchronizedList 或 CopyOnWriteArrayList
</details>

4. 为什么 elementData 用 transient 修饰？

<details>
<summary>点击查看答案</summary>

自定义序列化逻辑，只序列化实际元素，不序列化整个数组（节省空间）
</details>

---

**上一篇**：[[Java ArrayList 知识体系]]  
**下一篇**：[[ArrayList扩容机制]]

#Java #ArrayList #集合 #底层原理
