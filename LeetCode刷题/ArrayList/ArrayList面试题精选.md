# ArrayList面试题精选

> 返回 [[Java ArrayList 知识体系]]

## 1. ArrayList 底层实现

**问**: ArrayList 的底层数据结构是什么？

**答**: Object 数组 (`Object[] elementData`)

---

## 2. 扩容机制

**问**: ArrayList 如何扩容？扩容因子是多少？

**答**:  
- 扩容因子: **1.5倍**
- 公式: `newCapacity = oldCapacity + (oldCapacity >> 1)`
- 首次扩容: 无参构造初始容量为10

详见 [[ArrayList扩容机制]]

---

## 3. ArrayList vs LinkedList

**问**: 什么时候用 ArrayList，什么时候用 LinkedList？

**答**:
- **ArrayList**: 随机访问频繁（get操作多）
- **LinkedList**: 频繁插入删除（头部/中间操作多）

| 操作 | ArrayList | LinkedList |
|------|-----------|-----------|
| get(i) | O(1) ⭐ | O(n) |
| add(e) | O(1) 均摊 ⭐ | O(1) ⭐ |
| add(0,e) | O(n) | O(1) ⭐ |
| remove(i) | O(n) | O(n) |

---

## 4. 线程安全

**问**: ArrayList 是线程安全的吗？如何实现线程安全？

**答**: 
- **不是**线程安全的
- 解决方案:
  ```java
  // 方案1: Collections.synchronizedList
  List<String> list = Collections.synchronizedList(new ArrayList<>());
  
  // 方案2: CopyOnWriteArrayList (读多写少)
  List<String> list = new CopyOnWriteArrayList<>();
  ```

---

## 5. 遍历删除

**问**: 如何在遍历时安全删除元素？

```java
// ❌ 错误: ConcurrentModificationException
for (String s : list) {
    if (condition) {
        list.remove(s);  // 抛异常
    }
}

// ✅ 方式1: Iterator.remove()
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (condition) {
        it.remove();
    }
}

// ✅ 方式2: removeIf (Java 8+)
list.removeIf(s -> condition);

// ✅ 方式3: 倒序遍历
for (int i = list.size() - 1; i >= 0; i--) {
    if (condition) {
        list.remove(i);
    }
}
```

---

## 6. 初始容量

**问**: ArrayList 默认容量是多少？

**答**: 
- 默认容量: **10** (DEFAULT_CAPACITY)
- 但首次 add 才真正创建数组（延迟初始化）

---

## 7. null 元素

**问**: ArrayList 可以存储 null 吗？

**答**: 可以，而且可以存储多个 null

```java
list.add(null);
list.add("A");
list.add(null);
// [null, "A", null]
```

---

## 8. Arrays.asList() 陷阱

**问**: 以下代码有什么问题？

```java
List<String> list = Arrays.asList("A", "B", "C");
list.add("D");  // ?
```

**答**: 
- 抛出 `UnsupportedOperationException`
- `Arrays.asList()` 返回的是固定大小的 List
- 解决: `List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));`

---

## 9. modCount 作用

**问**: modCount 字段的作用是什么？

**答**: 
- 记录结构性修改次数
- 用于 **fail-fast** 机制
- 检测并发修改，快速失败

---

## 10. 时间复杂度

**问**: ArrayList 各操作的时间复杂度？

| 操作 | 时间复杂度 |
|------|----------|
| get(i) | O(1) |
| add(e) | O(1) 均摊 |
| add(i,e) | O(n) |
| remove(i) | O(n) |
| contains(e) | O(n) |
| set(i,e) | O(1) |

---

## 高频综合题

### 题目1: 删除重复元素

```java
// 删除 ArrayList 中的重复元素
public static <T> List<T> removeDuplicates(List<T> list) {
    return new ArrayList<>(new LinkedHashSet<>(list));
}
```

### 题目2: 两个 ArrayList 交集

```java
public static <T> List<T> intersection(List<T> list1, List<T> list2) {
    List<T> result = new ArrayList<>(list1);
    result.retainAll(list2);
    return result;
}
```

---

**上一篇**: [[ArrayList源码解析]]  
**下一篇**: [[ArrayList实战应用]]

#Java #ArrayList #面试题
