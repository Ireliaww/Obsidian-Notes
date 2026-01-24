# ArrayList扩容机制

> 返回 [[Java ArrayList 知识体系]]

## 为什么需要扩容？

ArrayList 基于数组实现，而数组的大小是固定的。当元素数量超过数组容量时，需要创建更大的数组并复制数据。

```java
// 初始容量 10
ArrayList<String> list = new ArrayList<>();

// 添加 11 个元素
for (int i = 0; i < 11; i++) {
    list.add("item" + i);  // 第 11 次 add 触发扩容
}
```

## 扩容的核心源码

### 1. add() 方法

```java
public boolean add(E e) {
    ensureCapacityInternal(size + 1);  // ① 确保容量足够
    elementData[size++] = e;           // ② 添加元素
    return true;
}
```

### 2. ensureCapacityInternal()

```java
private void ensureCapacityInternal(int minCapacity) {
    ensureExplicitCapacity(calculateCapacity(elementData, minCapacity));
}

private static int calculateCapacity(Object[] elementData, int minCapacity) {
    // 如果是默认空数组（无参构造）
    if (elementData == DEFAULTCAPACITY_EMPTY_ELEMENTDATA) {
        // 返回 DEFAULT_CAPACITY(10) 和 minCapacity 的较大值
        return Math.max(DEFAULT_CAPACITY, minCapacity);
    }
    return minCapacity;
}
```

### 3. ensureExplicitCapacity()

```java
private void ensureExplicitCapacity(int minCapacity) {
    modCount++;  // 修改次数 +1（用于 fail-fast）
    
    // 如果最小容量大于当前数组长度，需要扩容
    if (minCapacity - elementData.length > 0)
        grow(minCapacity);
}
```

### 4. grow() - 核心扩容逻辑 ⭐

```java
private void grow(int minCapacity) {
    int oldCapacity = elementData.length;
    
    // 新容量 = 旧容量 + (旧容量 / 2) = 旧容量 * 1.5
    int newCapacity = oldCapacity + (oldCapacity >> 1);
    
    // 如果新容量还不够，直接使用 minCapacity
    if (newCapacity - minCapacity < 0)
        newCapacity = minCapacity;
    
    // 如果新容量超过最大容量
    if (newCapacity - MAX_ARRAY_SIZE > 0)
        newCapacity = hugeCapacity(minCapacity);
    
    // 创建新数组并复制（核心）
    elementData = Arrays.copyOf(elementData, newCapacity);
}

private static int hugeCapacity(int minCapacity) {
    if (minCapacity < 0) // overflow
        throw new OutOfMemoryError();
    return (minCapacity > MAX_ARRAY_SIZE) ?
        Integer.MAX_VALUE :
        MAX_ARRAY_SIZE;
}
```

## 扩容规则详解

### 扩容公式

```java
新容量 = 旧容量 + (旧容量 >> 1)
       = 旧容量 + 旧容量 / 2
       = 旧容量 * 1.5
```

**位运算解释**：
- `>>` 是右移运算符
- `oldCapacity >> 1` 相当于 `oldCapacity / 2`
- 例如：`10 >> 1 = 5`，`20 >> 1 = 10`

### 扩容过程演示

```java
ArrayList<String> list = new ArrayList<>();  // 容量 0

// 第 1 次 add
list.add("A");
// 触发扩容：0 → 10（使用默认容量 DEFAULT_CAPACITY）

// 第 2-10 次 add
for (int i = 0; i < 9; i++) {
    list.add("item");
}
// 不扩容，容量仍为 10

// 第 11 次 add
list.add("B");
// 触发扩容：10 → 15（10 + 10/2）

// 第 16 次 add
list.add("C");
// 触发扩容：15 → 22（15 + 15/2）

// 第 23 次 add
list.add("D");
// 触发扩容：22 → 33（22 + 22/2）
```

### 扩容过程图解

```
初始状态（无参构造）
elementData = []（空数组）
capacity = 0

首次 add
↓
elementData = [null, null, ..., null]（10 个）
capacity = 10
size = 1

第 11 次 add（触发扩容）
↓
创建新数组：capacity = 15
复制旧数组：[0] → [0], [1] → [1], ...
添加新元素：[10] = 新元素
释放旧数组

第 16 次 add（触发扩容）
↓
创建新数组：capacity = 22
复制旧数组
...
```

## 特殊情况

### 1. 指定初始容量

```java
ArrayList<String> list = new ArrayList<>(5);
list.add("A");  // 容量 5，不扩容

for (int i = 0; i < 4; i++) {
    list.add("item");
}
// 容量仍为 5

list.add("B");  // 第 6 个元素
// 扩容：5 → 7（5 + 5/2，向下取整）
```

### 2. addAll() 大批量添加

```java
ArrayList<String> list = new ArrayList<>();
List<String> items = Arrays.asList(new String[100]);

list.addAll(items);
// 一次性扩容到能容纳所有元素的容量
// 而不是多次小幅扩容
```

源码：
```java
public boolean addAll(Collection<? extends E> c) {
    Object[] a = c.toArray();
    int numNew = a.length;
    ensureCapacityInternal(size + numNew);  // 直接扩容到 size + numNew
    System.arraycopy(a, 0, elementData, size, numNew);
    size += numNew;
    return numNew != 0;
}
```

### 3. ensureCapacity() 手动扩容

```java
public void ensureCapacity(int minCapacity) {
    int minExpand = (elementData != DEFAULTCAPACITY_EMPTY_ELEMENTDATA)
        ? 0
        : DEFAULT_CAPACITY;
    
    if (minCapacity > minExpand) {
        ensureExplicitCapacity(minCapacity);
    }
}

// 使用示例
ArrayList<String> list = new ArrayList<>();
list.ensureCapacity(10000);  // 手动扩容到 10000
for (int i = 0; i < 10000; i++) {
    list.add("item");  // 不会触发自动扩容
}
```

💡 **性能优化**：如果知道要添加大量元素，提前调用 `ensureCapacity()` 可以避免多次扩容。

## 扩容的性能开销

### 时间复杂度

```java
// 单次 add
// - 不扩容：O(1)
// - 扩容：O(n)（需要复制所有元素）

// 均摊时间复杂度：O(1)
// 原因：扩容次数相对较少
```

### 扩容次数计算

```java
// 添加 n 个元素，扩容次数：O(log n)

// 示例：添加 1000 个元素
// 容量变化：0 → 10 → 15 → 22 → 33 → 49 → 73 → 109 → 163 → 244 → 366 → 549 → 823 → 1234
// 扩容次数：13 次
```

### 内存开销

```java
ArrayList<String> list = new ArrayList<>();

// 添加 1000 个元素
for (int i = 0; i < 1000; i++) {
    list.add("item" + i);
}

// 最终容量：1234（大于实际需要的 1000）
// 内存浪费：234 * 引用大小（约 234 * 4 = 936 字节）
```

### Arrays.copyOf() 源码

```java
public static <T> T[] copyOf(T[] original, int newLength) {
    return (T[]) copyOf(original, newLength, original.getClass());
}

public static <T,U> T[] copyOf(U[] original, int newLength, Class<? extends T[]> newType) {
    T[] copy = ((Object)newType == (Object)Object[].class)
        ? (T[]) new Object[newLength]
        : (T[]) Array.newInstance(newType.getComponentType(), newLength);
    
    // 底层调用 System.arraycopy（native 方法）
    System.arraycopy(original, 0, copy, 0,
                     Math.min(original.length, newLength));
    return copy;
}
```

**System.arraycopy()**：
- native 方法，由 JVM 实现
- 效率高，比循环复制快
- 时间复杂度 O(n)

## 扩容优化建议

### 1. 预估容量（重要⭐）

```java
// ❌ 不预估，频繁扩容
ArrayList<String> list = new ArrayList<>();
for (int i = 0; i < 10000; i++) {
    list.add("item");
}
// 扩容次数：约 17 次

// ✅ 预估容量
ArrayList<String> list = new ArrayList<>(10000);
for (int i = 0; i < 10000; i++) {
    list.add("item");
}
// 扩容次数：0 次
```

### 2. 批量添加使用 addAll

```java
// ❌ 逐个添加
ArrayList<String> list = new ArrayList<>();
for (String item : otherList) {
    list.add(item);  // 可能多次扩容
}

// ✅ 批量添加
ArrayList<String> list = new ArrayList<>();
list.addAll(otherList);  // 一次扩容
```

### 3. trimToSize() 释放多余空间

```java
ArrayList<String> list = new ArrayList<>(10000);
for (int i = 0; i < 100; i++) {
    list.add("item");
}
// 容量：10000，实际：100，浪费：9900

list.trimToSize();
// 容量：100，实际：100，无浪费
```

源码：
```java
public void trimToSize() {
    modCount++;
    if (size < elementData.length) {
        elementData = (size == 0)
          ? EMPTY_ELEMENTDATA
          : Arrays.copyOf(elementData, size);
    }
}
```

💡 **使用场景**：
- 数据加载完成后，不再添加元素
- 长期驻留内存的列表
- 需要节省内存的场景

## 扩容与性能测试

### 测试代码

```java
public class ArrayListExpandTest {
    public static void main(String[] args) {
        int n = 1000000;
        
        // 测试 1：不预估容量
        long start = System.currentTimeMillis();
        ArrayList<Integer> list1 = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            list1.add(i);
        }
        System.out.println("不预估容量: " + (System.currentTimeMillis() - start) + "ms");
        
        // 测试 2：预估容量
        start = System.currentTimeMillis();
        ArrayList<Integer> list2 = new ArrayList<>(n);
        for (int i = 0; i < n; i++) {
            list2.add(i);
        }
        System.out.println("预估容量: " + (System.currentTimeMillis() - start) + "ms");
        
        // 测试 3：使用 ensureCapacity
        start = System.currentTimeMillis();
        ArrayList<Integer> list3 = new ArrayList<>();
        list3.ensureCapacity(n);
        for (int i = 0; i < n; i++) {
            list3.add(i);
        }
        System.out.println("ensureCapacity: " + (System.currentTimeMillis() - start) + "ms");
    }
}

// 结果（参考，n=1000000）：
// 不预估容量: 85ms
// 预估容量: 42ms      ← 快约 2 倍
// ensureCapacity: 43ms
```

## 扩容过程的完整示例

```java
public class ExpandDemo {
    public static void main(String[] args) {
        ArrayList<String> list = new ArrayList<>();
        
        System.out.println("初始: capacity=0, size=0");
        
        // 第 1 次 add
        list.add("A");
        System.out.println("add(A): capacity=10, size=1");
        
        // 添加到 10 个元素
        for (int i = 0; i < 9; i++) {
            list.add("item" + i);
        }
        System.out.println("add 9 items: capacity=10, size=10");
        
        // 第 11 个元素，触发扩容
        list.add("B");
        System.out.println("add(B): capacity=15, size=11（扩容 10→15）");
        
        // 添加到 15 个元素
        for (int i = 0; i < 4; i++) {
            list.add("item" + i);
        }
        System.out.println("add 4 items: capacity=15, size=15");
        
        // 第 16 个元素，触发扩容
        list.add("C");
        System.out.println("add(C): capacity=22, size=16（扩容 15→22）");
    }
}
```

## 面试常见问题

### Q1: ArrayList 的扩容因子是多少？

**答**：1.5 倍（不是 2 倍）

```java
newCapacity = oldCapacity + (oldCapacity >> 1)
            = oldCapacity * 1.5
```

### Q2: 为什么是 1.5 倍而不是 2 倍？

**答**：
1. **内存利用率**：1.5 倍比 2 倍更节省内存
2. **黄金分割比**：1.5 接近黄金分割（1.618），空间利用较优
3. **历史设计**：ArrayList 最初设计即如此

**对比**：
- HashMap 扩容：2 倍（必须是 2 的幂）
- ArrayList 扩容：1.5 倍

### Q3: 首次扩容的容量是多少？

**答**：
- 无参构造：扩容到 10（`DEFAULT_CAPACITY`）
- 指定容量：扩容到指定容量 * 1.5

### Q4: 扩容的时间复杂度？

**答**：
- 单次扩容：O(n)（需要复制所有元素）
- 均摊复杂度：O(1)

### Q5: 如何避免频繁扩容？

**答**：
1. 构造时指定初始容量
2. 使用 `ensureCapacity()` 手动扩容
3. 批量添加使用 `addAll()`

详见 [[ArrayList面试题精选#扩容相关]]

## 相关笔记

- [[ArrayList基础与原理]] - 理解底层数组结构
- [[ArrayList性能优化]] - 扩容优化实战
- [[ArrayList源码解析]] - 完整源码分析

## 小测验

1. ArrayList 的扩容因子是多少？

<details>
<summary>点击查看答案</summary>

1.5 倍（新容量 = 旧容量 + 旧容量/2）
</details>

2. 无参构造的 ArrayList，首次 add 时容量是多少？

<details>
<summary>点击查看答案</summary>

10（DEFAULT_CAPACITY）
</details>

3. 添加 1000 个元素，大约会扩容多少次？

<details>
<summary>点击查看答案</summary>

约 13-14 次（容量序列：0→10→15→22→33→49→73→109→163→244→366→549→823→1234）
</details>

4. 如何减少扩容次数？

<details>
<summary>点击查看答案</summary>

预估容量：
- `new ArrayList<>(initialCapacity)`
- `list.ensureCapacity(minCapacity)`
</details>

---

**上一篇**：[[ArrayList基础与原理]]  
**下一篇**：[[ArrayList常用方法详解]]

#Java #ArrayList #扩容 #性能优化
