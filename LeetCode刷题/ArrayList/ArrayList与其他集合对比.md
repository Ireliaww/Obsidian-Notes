# ArrayList与其他集合对比

> 返回 [[Java ArrayList 知识体系]]

## ArrayList vs LinkedList

| 特性 | ArrayList | LinkedList |
|------|-----------|-----------|
| 底层实现 | 动态数组 | 双向链表 |
| 随机访问 | ✅ O(1) | ❌ O(n) |
| 头部插入 | ❌ O(n) | ✅ O(1) |
| 尾部插入 | ✅ O(1) | ✅ O(1) |
| 中间插入 | ❌ O(n) | ⚠️ O(n) 查找 + O(1) 插入 |
| 内存占用 | 较小 | 较大（节点开销） |
| 适用场景 | 读多写少 | 写多读少 |

### 选择建议

```java
// ✅ 使用 ArrayList
- 频繁随机访问（get）
- 只在末尾添加/删除
- 遍历操作多
- 内存敏感

// ✅ 使用 LinkedList  
- 频繁在头部/中间插入删除
- 实现队列/栈
- 不需要随机访问
```

---

## ArrayList vs Vector

| 特性 | ArrayList | Vector |
|------|-----------|--------|
| 线程安全 | ❌ 否 | ✅ 是 |
| 性能 | 快 | 慢（同步开销） |
| 扩容因子 | 1.5倍 | 2倍 |
| 推荐使用 | ✅ 是 | ❌ 过时 |

### 线程安全的替代方案

```java
// ❌ 不推荐: Vector
Vector<String> vector = new Vector<>();

// ✅ 推荐方案 1: Collections.synchronizedList
List<String> list = Collections.synchronizedList(new ArrayList<>());

// ✅ 推荐方案 2: CopyOnWriteArrayList (读多写少)
List<String> list = new CopyOnWriteArrayList<>();
```

---

## ArrayList vs 数组

| 特性 | ArrayList | 数组 |
|------|-----------|------|
| 大小 | 动态 | 固定 |
| 类型 | 对象（泛型） | 基本类型+对象 |
| API | 丰富 | 简单 |
| 性能 | 稍慢（包装） | 快 |

### 何时使用数组

```java
// ✅ 使用数组
- 大小固定
- 需要基本类型（性能关键）
- 简单数据存储

// ✅ 使用 ArrayList
- 大小不确定
- 需要丰富的API
- 面向对象设计
```

---

## 性能对比测试

```java
// 随机访问测试 (n=100万)
ArrayList: 5ms
LinkedList: 超时（太慢）

// 末尾添加测试 (n=100万)
ArrayList: 45ms
LinkedList: 38ms

// 头部插入测试 (n=10万)
ArrayList: 1200ms
LinkedList: 12ms
```

---

**上一篇**: [[ArrayList常用方法详解]]  
**下一篇**: [[ArrayList源码解析]]

#Java #ArrayList #集合对比
