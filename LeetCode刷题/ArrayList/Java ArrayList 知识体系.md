# Java ArrayList 知识体系

> 💡 ArrayList 是 Java 中最常用的集合类之一，掌握它是学习 Java 集合框架的基础

## 📚 知识导航

### 核心概念
- [[ArrayList基础与原理]] - ArrayList 的本质、底层实现、与数组的区别
- [[ArrayList扩容机制]] - 动态扩容原理、性能影响

### 常用操作
- [[ArrayList常用方法详解]] - 增删改查、遍历、排序等核心API
- [[ArrayList与其他集合对比]] - 与 LinkedList、Vector、数组的对比

### 进阶内容
- [[ArrayList源码解析]] - 深入理解源码实现
- [[ArrayList面试题精选]] - 高频面试题及详解
- [[ArrayList实战应用]] - 真实项目中的使用场景
- [[ArrayList性能优化]] - 性能陷阱与最佳实践

## 🎯 学习路线

### 初学者路线
1. 先阅读 [[ArrayList基础与原理]]
2. 掌握 [[ArrayList常用方法详解]]
3. 了解 [[ArrayList扩容机制]]
4. 对比 [[ArrayList与其他集合对比]]

### 面试准备路线
1. 复习 [[ArrayList基础与原理]]
2. 深入 [[ArrayList扩容机制]]
3. 研究 [[ArrayList源码解析]]
4. 刷完 [[ArrayList面试题精选]]

### 实战路线
1. 浏览 [[ArrayList实战应用]]
2. 应用 [[ArrayList性能优化]]
3. 参考 [[ArrayList常用方法详解]]

## 📊 知识图谱

```
ArrayList 知识体系
├── 基础概念
│   ├── 底层数组实现
│   ├── 动态扩容机制
│   ├── 线程不安全
│   └── 随机访问快
├── 核心特性
│   ├── 有序性
│   ├── 可重复
│   ├── 允许 null
│   └── 索引访问
├── 常用操作
│   ├── 增加：add, addAll
│   ├── 删除：remove, clear
│   ├── 修改：set
│   ├── 查询：get, indexOf
│   └── 遍历：for, iterator, forEach
└── 性能特点
    ├── 查询：O(1)
    ├── 插入：O(n)
    ├── 删除：O(n)
    └── 扩容：O(n)
```

## 🔥 重点知识点

| 知识点 | 重要程度 | 难度 | 文档 |
|--------|---------|------|------|
| ArrayList 底层实现 | ⭐⭐⭐⭐⭐ | ⭐⭐ | [[ArrayList基础与原理]] |
| 扩容机制 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | [[ArrayList扩容机制]] |
| 线程安全问题 | ⭐⭐⭐⭐ | ⭐⭐⭐ | [[ArrayList面试题精选]] |
| vs LinkedList | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | [[ArrayList与其他集合对比]] |
| 性能优化 | ⭐⭐⭐⭐ | ⭐⭐⭐ | [[ArrayList性能优化]] |

## 💡 快速参考

### 创建 ArrayList

```java
// 方式 1：无参构造（默认容量 10）
List<String> list = new ArrayList<>();

// 方式 2：指定初始容量
List<String> list = new ArrayList<>(100);

// 方式 3：从集合创建
List<String> list = new ArrayList<>(Arrays.asList("a", "b", "c"));

// 方式 4：使用 List.of (JDK 9+，不可变)
List<String> immutable = List.of("a", "b", "c");
List<String> list = new ArrayList<>(immutable);
```

### 常用操作速查

```java
// 添加
list.add("element");              // 末尾添加
list.add(0, "element");           // 指定位置添加

// 删除
list.remove(0);                   // 按索引删除
list.remove("element");           // 按对象删除
list.clear();                     // 清空

// 查询
String s = list.get(0);           // 获取元素
int index = list.indexOf("a");    // 查找索引
boolean has = list.contains("a"); // 是否包含

// 修改
list.set(0, "new");              // 替换元素

// 遍历
for (String s : list) { }         // 增强 for
list.forEach(s -> {});            // Lambda
```

### 时间复杂度速查

| 操作 | 时间复杂度 | 说明 |
|------|----------|------|
| `get(i)` | O(1) | 直接数组访问 |
| `add(e)` | O(1) 均摊 | 末尾添加，可能触发扩容 |
| `add(i, e)` | O(n) | 需要移动元素 |
| `remove(i)` | O(n) | 需要移动元素 |
| `contains(e)` | O(n) | 需要遍历查找 |
| `indexOf(e)` | O(n) | 需要遍历查找 |

更多详见 [[ArrayList性能优化#时间复杂度分析]]

## 🚀 快速上手示例

### 基础使用

```java
// 创建
List<String> fruits = new ArrayList<>();

// 添加
fruits.add("Apple");
fruits.add("Banana");
fruits.add("Orange");

// 访问
String first = fruits.get(0);  // "Apple"

// 修改
fruits.set(1, "Blueberry");   // ["Apple", "Blueberry", "Orange"]

// 删除
fruits.remove(0);             // ["Blueberry", "Orange"]

// 遍历
for (String fruit : fruits) {
    System.out.println(fruit);
}

// 大小
int size = fruits.size();     // 2
```

### 常见陷阱

```java
// ❌ 错误 1：遍历时删除
for (String s : list) {
    if (s.equals("remove")) {
        list.remove(s);  // ConcurrentModificationException
    }
}

// ✅ 正确方式
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (it.next().equals("remove")) {
        it.remove();
    }
}

// ❌ 错误 2：不预估容量
List<String> list = new ArrayList<>();  // 默认 10，会多次扩容
for (int i = 0; i < 10000; i++) {
    list.add("item");
}

// ✅ 正确方式
List<String> list = new ArrayList<>(10000);  // 预分配容量
```

详见 [[ArrayList性能优化#常见陷阱]]

## 🆚 ArrayList vs 其他集合

| 特性 | ArrayList | LinkedList | Vector | 数组 |
|------|-----------|-----------|--------|------|
| 底层实现 | 数组 | 双向链表 | 数组 | 原生数组 |
| 随机访问 | ✅ 快 O(1) | ❌ 慢 O(n) | ✅ 快 O(1) | ✅ 快 O(1) |
| 插入删除 | ❌ 慢 O(n) | ✅ 快 O(1) | ❌ 慢 O(n) | ❌ 慢 O(n) |
| 线程安全 | ❌ 否 | ❌ 否 | ✅ 是 | ❌ 否 |
| 动态扩容 | ✅ 自动 | ✅ 自动 | ✅ 自动 | ❌ 固定 |
| 内存开销 | 小 | 大（节点） | 小 | 最小 |

详见 [[ArrayList与其他集合对比]]

## 📖 推荐阅读顺序

### 第一天：基础
- [ ] [[ArrayList基础与原理]]
- [ ] [[ArrayList常用方法详解]]

### 第二天：原理
- [ ] [[ArrayList扩容机制]]
- [ ] [[ArrayList与其他集合对比]]

### 第三天：进阶
- [ ] [[ArrayList源码解析]]
- [ ] [[ArrayList性能优化]]

### 第四天：实战
- [ ] [[ArrayList实战应用]]
- [ ] [[ArrayList面试题精选]]

## 🏷️ 标签

#Java #集合 #ArrayList #数据结构 #基础

---

最后更新：2026-01-23
