# ArrayList常用方法详解

> 返回 [[Java ArrayList 知识体系]]

本文详细介绍 ArrayList 的所有常用方法及使用示例。

## 目录

- [[#添加元素]]
- [[#删除元素]]
- [[#修改元素]]
- [[#查询元素]]
- [[#遍历方法]]
- [[#排序和其他操作]]

---

## 添加元素

### add(E e) - 末尾添加 ⭐

```java
ArrayList<String> list = new ArrayList<>();
list.add("A");    // true
list.add("B");    // true
// 结果: ["A", "B"]

// 时间复杂度: O(1) 均摊
```

### add(int index, E element) - 插入指定位置

```java
ArrayList<String> list = new ArrayList<>(Arrays.asList("A", "C"));
list.add(1, "B");
// 结果: ["A", "B", "C"]

// 时间复杂度: O(n) - 需要移动后续元素
```

### addAll(Collection c) - 批量添加

```java
List<String> list1 = new ArrayList<>(Arrays.asList("A", "B"));
List<String> list2 = Arrays.asList("C", "D");
list1.addAll(list2);
// 结果: ["A", "B", "C", "D"]
```

---

## 删除元素

### remove(int index) - 按索引删除

```java
ArrayList<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
String removed = list.remove(1);  // 返回 "B"
// 结果: ["A", "C"]

// 时间复杂度: O(n)
```

### remove(Object o) - 按对象删除

```java
ArrayList<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
boolean removed = list.remove("B");  // true
// 结果: ["A", "C"]

// 只删除第一个匹配的元素
```

### clear() - 清空

```java
list.clear();
// 结果: []
```

---

## 修改元素

### set(int index, E element) - 替换元素

```java
ArrayList<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
String old = list.set(1, "X");  // 返回 "B"
// 结果: ["A", "X", "C"]

// 时间复杂度: O(1)
```

---

## 查询元素

### get(int index) - 获取元素 ⭐

```java
String element = list.get(0);
// 时间复杂度: O(1)
```

### contains(Object o) - 是否包含

```java
boolean has = list.contains("A");
// 时间复杂度: O(n)
```

### indexOf(Object o) - 查找索引

```java
int index = list.indexOf("B");  // 返回索引，不存在返回 -1
```

### size() - 获取大小

```java
int count = list.size();
```

### isEmpty() - 是否为空

```java
boolean empty = list.isEmpty();
```

---

## 遍历方法

### 方式1: for 循环

```java
for (int i = 0; i < list.size(); i++) {
    String item = list.get(i);
}
```

### 方式2: 增强 for

```java
for (String item : list) {
    System.out.println(item);
}
```

### 方式3: Iterator

```java
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String item = it.next();
}
```

### 方式4: forEach (Java 8+)

```java
list.forEach(item -> System.out.println(item));
```

---

## 排序和其他操作

### sort() - 排序

```java
list.sort(Comparator.naturalOrder());  // 升序
list.sort(Comparator.reverseOrder());  // 降序
```

### toArray() - 转数组

```java
String[] array = list.toArray(new String[0]);
```

---

**上一篇**: [[ArrayList扩容机制]]  
**下一篇**: [[ArrayList与其他集合对比]]

#Java #ArrayList #API
