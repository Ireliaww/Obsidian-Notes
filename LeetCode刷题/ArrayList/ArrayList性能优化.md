# ArrayList性能优化

> 返回 [[Java ArrayList 知识体系]]

## 1. 预估容量 ⭐⭐⭐

```java
// ❌ 不预估，频繁扩容
List<String> list = new ArrayList<>();
for (int i = 0; i < 10000; i++) {
    list.add("item");  // 约扩容17次
}

// ✅ 预估容量
List<String> list = new ArrayList<>(10000);
for (int i = 0; i < 10000; i++) {
    list.add("item");  // 0次扩容，快约2倍
}
```

**性能提升**: 约 **50-100%**

---

## 2. 批量操作

```java
// ❌ 逐个添加
for (String item : otherList) {
    list.add(item);
}

// ✅ 批量添加
list.addAll(otherList);  // 一次性扩容
```

---

## 3. 选择正确的遍历方式

```java
// ✅ 随机访问: 索引遍历最快
for (int i = 0; i < list.size(); i++) {
    process(list.get(i));
}

// ✅ 顺序访问: 增强for或forEach
for (String item : list) {
    process(item);
}

list.forEach(item -> process(item));
```

---

## 4. 避免不必要的装箱

```java
// ❌ 自动装箱开销
List<Integer> list = new ArrayList<>();
for (int i = 0; i < 10000; i++) {
    list.add(i);  // 每次装箱
}

// ✅ 使用 IntStream
int[] array = IntStream.range(0, 10000).toArray();
```

---

## 5. 及时清理

```java
// 大数据处理后清理
List<BigObject> temp = new ArrayList<>();
// ... 处理数据
temp.clear();  // 释放引用，帮助GC
temp = null;   // 更彻底
```

---

## 6. trimToSize() 节省内存

```java
List<String> list = new ArrayList<>(10000);
// 只添加了100个元素
for (int i = 0; i < 100; i++) {
    list.add("item");
}

// 释放多余空间
list.trimToSize();  // 容量从10000降到100
```

**使用场景**: 
- 数据加载完成后
- 长期驻留内存的列表

---

## 7. 避免在循环中创建ArrayList

```java
// ❌ 每次循环创建新列表
for (User user : users) {
    List<String> temp = new ArrayList<>();  // 重复创建
    // ...
}

// ✅ 复用列表
List<String> temp = new ArrayList<>();
for (User user : users) {
    temp.clear();  // 清空复用
    // ...
}
```

---

## 8. 移除元素优化

```java
// ❌ 正向遍历删除（索引问题）
for (int i = 0; i < list.size(); i++) {
    if (condition) {
        list.remove(i);  // 后续元素前移，可能漏删
    }
}

// ✅ 倒序遍历删除
for (int i = list.size() - 1; i >= 0; i--) {
    if (condition) {
        list.remove(i);
    }
}

// ✅ 使用 removeIf (推荐)
list.removeIf(item -> condition);
```

---

## 9. subList() 注意事项

```java
List<String> sub = list.subList(0, 10);
// ⚠️ subList 返回的是视图，不是副本
// 修改 sub 会影响原列表

// 如果需要独立副本
List<String> copy = new ArrayList<>(list.subList(0, 10));
```

---

## 10. 性能测试

```java
// 测试不同容量的性能
int n = 1000000;

// 不预估: ~85ms
long start = System.currentTimeMillis();
List<Integer> list1 = new ArrayList<>();
for (int i = 0; i < n; i++) list1.add(i);
System.out.println(System.currentTimeMillis() - start);

// 预估容量: ~42ms (快约2倍)
start = System.currentTimeMillis();
List<Integer> list2 = new ArrayList<>(n);
for (int i = 0; i < n; i++) list2.add(i);
System.out.println(System.currentTimeMillis() - start);
```

---

## 时间复杂度分析

| 操作 | 最好 | 最坏 | 均摊 |
|------|------|------|------|
| get(i) | O(1) | O(1) | O(1) |
| add(e) | O(1) | O(n) | O(1) |
| add(i,e) | O(1) | O(n) | O(n) |
| remove(i) | O(1) | O(n) | O(n) |
| contains(e) | O(1) | O(n) | O(n) |

---

## 最佳实践清单

- [x] 已知大小时预估容量
- [x] 批量操作使用 addAll
- [x] 正确选择遍历方式
- [x] 避免频繁扩容
- [x] 删除元素倒序或用 removeIf
- [x] 大量数据后 trimToSize
- [x] 复用临时列表
- [x] 注意 subList 是视图

---

**上一篇**: [[ArrayList实战应用]]  
**返回**: [[Java ArrayList 知识体系]]

#Java #ArrayList #性能优化
