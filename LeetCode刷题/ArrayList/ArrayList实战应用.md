# ArrayList实战应用

> 返回 [[Java ArrayList 知识体系]]

## 1. 数据去重

```java
// 方式1: 使用 Set
public List<String> removeDuplicates(List<String> list) {
    return new ArrayList<>(new LinkedHashSet<>(list));
}

// 方式2: Stream (Java 8+)
public List<String> removeDuplicates(List<String> list) {
    return list.stream().distinct().collect(Collectors.toList());
}
```

---

## 2. 分页处理

```java
public <T> List<T> getPage(List<T> list, int pageNum, int pageSize) {
    int start = (pageNum - 1) * pageSize;
    int end = Math.min(start + pageSize, list.size());
    
    if (start >= list.size()) {
        return new ArrayList<>();
    }
    
    return list.subList(start, end);
}

// 使用
List<User> page1 = getPage(allUsers, 1, 20);  // 第1页，每页20条
```

---

## 3. 批量处理

```java
// 分批处理大量数据
public void processBatch(List<Data> data, int batchSize) {
    for (int i = 0; i < data.size(); i += batchSize) {
        int end = Math.min(i + batchSize, data.size());
        List<Data> batch = data.subList(i, end);
        
        // 处理这一批数据
        processBatchData(batch);
    }
}
```

---

## 4. 多条件过滤

```java
// 链式过滤
List<User> result = users.stream()
    .filter(u -> u.getAge() > 18)
    .filter(u -> u.getCity().equals("Beijing"))
    .filter(u -> u.isActive())
    .collect(Collectors.toList());
```

---

## 5. 分组统计

```java
// 按字段分组
Map<String, List<User>> byCity = users.stream()
    .collect(Collectors.groupingBy(User::getCity));

// 统计每组数量
Map<String, Long> countByCity = users.stream()
    .collect(Collectors.groupingBy(User::getCity, Collectors.counting()));
```

---

## 6. 排序多个字段

```java
// 多字段排序
list.sort(Comparator
    .comparing(User::getAge)
    .thenComparing(User::getName));

// 自定义排序
list.sort((u1, u2) -> {
    int ageCompare = u1.getAge().compareTo(u2.getAge());
    if (ageCompare != 0) return ageCompare;
    return u1.getName().compareTo(u2.getName());
});
```

---

## 7. 集合转换

```java
// List<String> → List<Integer>
List<Integer> lengths = strings.stream()
    .map(String::length)
    .collect(Collectors.toList());

// List<User> → List<String>
List<String> names = users.stream()
    .map(User::getName)
    .collect(Collectors.toList());
```

---

## 8. 合并多个列表

```java
List<String> combined = new ArrayList<>();
combined.addAll(list1);
combined.addAll(list2);
combined.addAll(list3);

// 或使用 Stream
List<String> combined = Stream.of(list1, list2, list3)
    .flatMap(List::stream)
    .collect(Collectors.toList());
```

---

## 9. 随机打乱

```java
Collections.shuffle(list);
// 使用指定随机数生成器
Collections.shuffle(list, new Random());
```

---

## 10. 查找元素

```java
// 查找第一个满足条件的元素
Optional<User> found = users.stream()
    .filter(u -> u.getAge() > 18)
    .findFirst();

// 查找任意一个
Optional<User> any = users.stream()
    .filter(u -> u.getAge() > 18)
    .findAny();
```

---

**上一篇**: [[ArrayList面试题精选]]  
**下一篇**: [[ArrayList性能优化]]

#Java #ArrayList #实战
