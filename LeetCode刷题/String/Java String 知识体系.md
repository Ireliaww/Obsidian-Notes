# Java String 知识体系

> 💡 Java中最常用的类之一，掌握String是Java基础的重要一环

## 📚 知识导航

### 核心概念
- [[String基础与不可变性]] - String的本质、为什么不可变
- [[String常量池机制]] - 内存优化、intern()方法、字面量vs new

### 常用操作
- [[String常用方法大全]] - 10大类方法详解
- [[StringBuilder与StringBuffer]] - 可变字符串、性能优化

### 进阶内容
- [[String面试题精选]] - 高频面试题及详解
- [[String实际应用场景]] - 真实项目中的使用案例
- [[String性能优化技巧]] - 最佳实践与常见陷阱

## 🎯 学习路线

### 初学者路线
1. 先阅读 [[String基础与不可变性]]
2. 掌握 [[String常用方法大全]]
3. 了解 [[StringBuilder与StringBuffer]]

### 面试准备路线
1. 复习 [[String常量池机制]]
2. 刷完 [[String面试题精选]]
3. 查看 [[String性能优化技巧]]

### 实战路线
1. 浏览 [[String实际应用场景]]
2. 应用 [[String性能优化技巧]]
3. 参考 [[String常用方法大全]]

## 📊 知识图谱

```
String知识体系
├── 基础概念
│   ├── 不可变性
│   ├── 底层实现
│   └── 常量池机制
├── 核心API
│   ├── 比较和查找
│   ├── 截取和分割
│   ├── 替换和格式化
│   └── 编码转换
├── 可变字符串
│   ├── StringBuilder
│   └── StringBuffer
└── 实战应用
    ├── 文本处理
    ├── 数据解析
    └── 性能优化
```

## 🔥 重点知识点

| 知识点 | 重要程度 | 难度 | 文档 |
|--------|---------|------|------|
| String不可变性 | ⭐⭐⭐⭐⭐ | ⭐⭐ | [[String基础与不可变性]] |
| 字符串常量池 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | [[String常量池机制]] |
| == vs equals | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | [[String面试题精选]] |
| StringBuilder | ⭐⭐⭐⭐ | ⭐⭐ | [[StringBuilder与StringBuffer]] |
| 性能优化 | ⭐⭐⭐⭐ | ⭐⭐⭐ | [[String性能优化技巧]] |

## 💡 快速参考

### 什么时候用什么？

```java
// 少量拼接 → 直接使用 +
String s = "Hello " + name;

// 循环拼接 → StringBuilder
StringBuilder sb = new StringBuilder();
for (String item : list) {
    sb.append(item);
}

// 多个元素拼接 → String.join
String result = String.join(", ", items);

// 多线程拼接 → StringBuffer
StringBuffer sb = new StringBuffer();
```

### 常见错误速查

❌ `if (s == "admin")` → ✅ `if ("admin".equals(s))`  
❌ `String s = new String("text")` → ✅ `String s = "text"`  
❌ 循环中 `s += item` → ✅ 使用 `StringBuilder`

更多请查看 [[String性能优化技巧#常见陷阱]]

## 🏷️ 标签

#Java #String #基础 #面试

---

最后更新：2026-01-23
