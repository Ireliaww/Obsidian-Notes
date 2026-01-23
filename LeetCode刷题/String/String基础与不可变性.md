# String基础与不可变性

> 返回 [[Java String 知识体系]]

## 什么是 String？

String 是 Java 中最常用的类之一，用于表示字符串。它是一个**引用类型**，位于 `java.lang` 包中。

### String 的创建方式

```java
// 1. 字面量方式（推荐）⭐
String s1 = "Hello";

// 2. 构造器方式
String s2 = new String("Hello");

// 3. 字符数组
char[] chars = {'H', 'e', 'l', 'l', 'o'};
String s3 = new String(chars);

// 4. 字节数组
byte[] bytes = {72, 101, 108, 108, 111};
String s4 = new String(bytes);
String s5 = new String(bytes, "UTF-8");  // 指定编码
```

💡 **最佳实践**：优先使用字面量方式，详见 [[String常量池机制]]

## String 的本质

### 底层实现

```java
// JDK 8 及之前
public final class String {
    private final char[] value;  // 字符数组存储
    private int hash;            // 缓存 hashCode
}

// JDK 9 及之后（优化）
public final class String {
    private final byte[] value;  // 字节数组存储
    private final byte coder;    // 编码标识（LATIN1 或 UTF16）
    private int hash;
}
```

### 为什么改用 byte[]？

JDK 9 的优化：
- **节省内存**：大多数字符串只包含 Latin1 字符（单字节），使用 byte[] 可节省 50% 内存
- **动态选择编码**：根据内容自动选择 LATIN1 或 UTF16

### 关键特性

- **final 类**：不能被继承
- **final 字段**：value 数组不能被修改
- **没有提供修改方法**：所有方法都返回新对象

## String 的不可变性

### 什么是不可变？

String 一旦创建，其内容就**永远不能改变**。

```java
String s = "Hello";
s = s + " World";  // 并不是修改 s，而是创建新对象

// 内存变化：
// 1. 创建 "Hello" 对象，s 指向它
// 2. 创建 " World" 对象
// 3. 创建 "Hello World" 对象（拼接结果）
// 4. s 指向新对象 "Hello World"
// 5. 原来的 "Hello" 对象（如果没有其他引用）等待 GC
```

### 不可变性示例

```java
// 示例 1：赋值不会改变原对象
String s1 = "abc";
String s2 = s1;
s1 = "def";

System.out.println(s1);  // "def"
System.out.println(s2);  // "abc" ← s2 没有改变

// 示例 2：方法调用不会改变原对象
String str = "Hello";
str.concat(" World");     // 返回新对象，但没有赋值
System.out.println(str);  // 仍然是 "Hello"

// 正确做法
str = str.concat(" World");
System.out.println(str);  // "Hello World"

// 示例 3：大小写转换
String original = "Java";
String upper = original.toUpperCase();
System.out.println(original);  // "Java" ← 原字符串不变
System.out.println(upper);     // "JAVA"
```

### 为什么设计成不可变？

#### 1. 线程安全 🔒

```java
// String 可以安全地在多线程间共享
public class SharedString {
    private String message = "Hello";
    
    // 多个线程同时访问，不需要同步
    public String getMessage() {
        return message;  // 安全！
    }
}

// 对比：如果 String 可变
// 线程 A 读取字符串的同时，线程 B 修改它 → 数据不一致
```

#### 2. 安全性 🛡️

```java
// 例子：用户认证
public void authenticate(String username, String password) {
    // 如果 String 可变，调用者可能在验证后修改
    // 但由于不可变，这里的参数值是安全的
    if (checkCredentials(username, password)) {
        grantAccess(username);  // username 不会被篡改
    }
}
```

#### 3. 可以缓存 HashCode 📦

```java
// String 的 hashCode 只需计算一次
public int hashCode() {
    int h = hash;  // 缓存的 hashCode
    if (h == 0 && value.length > 0) {
        // 第一次调用时计算
        char val[] = value;
        for (int i = 0; i < value.length; i++) {
            h = 31 * h + val[i];
        }
        hash = h;  // 缓存结果
    }
    return h;
}

// 好处：HashMap 等集合性能更好
Map<String, User> map = new HashMap<>();
map.put("alice", user);  // 多次使用相同 key，hashCode 只算一次
```

#### 4. 支持字符串常量池 💾

```java
// 不可变使得多个引用可以安全地指向同一个对象
String s1 = "Hello";
String s2 = "Hello";
// s1 和 s2 指向常量池中的同一个对象，节省内存

// 如果可变，这样做会很危险
s1.modify();  // 假设可以修改
// s2 也会被改变！
```

详见 [[String常量池机制]]

## 不可变带来的问题

### 问题：频繁拼接效率低

```java
// ❌ 性能问题
String result = "";
for (int i = 0; i < 10000; i++) {
    result += i;  // 每次循环创建新对象，产生大量垃圾
}

// 分析：
// 第 1 次循环：创建 "0"
// 第 2 次循环：创建 "01"（丢弃 "0"）
// 第 3 次循环：创建 "012"（丢弃 "01"）
// ...
// 总共创建了 10000 个临时对象！
```

### 解决方案：使用 StringBuilder

```java
// ✅ 高效方式
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(i);  // 在内部 buffer 中修改，不创建新对象
}
String result = sb.toString();  // 最后才创建一个 String 对象
```

详见 [[StringBuilder与StringBuffer]]

## 深入理解：不可变的实现

### 设计要点

1. **类声明为 final**：防止子类破坏不可变性
2. **字段声明为 final**：确保字段初始化后不能重新赋值
3. **字段声明为 private**：防止外部直接访问
4. **不提供 setter 方法**：没有任何修改方法
5. **防御性拷贝**：如果必须返回内部数据，返回副本

```java
// String 的部分源码示例
public final class String {  // 1. final 类
    private final char[] value;  // 2. final 字段，3. private
    
    // 4. 没有 setter
    
    // 5. 防御性拷贝
    public char[] toCharArray() {
        char result[] = new char[value.length];
        System.arraycopy(value, 0, result, 0, value.length);
        return result;  // 返回副本，不是原数组
    }
}
```

## 常见误解

### 误解 1：字符串会被修改

```java
void change(String s) {
    s = "changed";  // 只改变了局部变量 s 的引用
}

String original = "original";
change(original);
System.out.println(original);  // "original" ← 没有改变
```

### 误解 2：通过反射可以修改

```java
// ⚠️ 技术上可行，但千万不要这样做！
String s = "Hello";
Field valueField = String.class.getDeclaredField("value");
valueField.setAccessible(true);
char[] value = (char[]) valueField.get(s);
value[0] = 'h';
System.out.println(s);  // "hello"

// 问题：
// 1. 破坏了 String 的不可变性保证
// 2. 可能影响常量池中的其他引用
// 3. hashCode 缓存失效
// 4. 违反了 Java 设计原则
```

## 相关笔记

- [[String常量池机制]] - 了解字面量与 new 的区别
- [[StringBuilder与StringBuffer]] - 需要可变字符串时使用
- [[String性能优化技巧]] - 避免不必要的对象创建
- [[String面试题精选#不可变性相关]] - 面试常见题目

## 小测验

1. 下面代码创建了几个对象？
```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");
```

<details>
<summary>点击查看答案</summary>

2 个对象：
- 常量池中的 "Hello"（s1 和 s2 共享）
- 堆中的 new String("Hello")（s3 指向）

详见 [[String常量池机制]]
</details>

2. 为什么 String 是不可变的？列出至少 3 个原因。

<details>
<summary>点击查看答案</summary>

1. 线程安全
2. 安全性（防止参数被篡改）
3. 可以缓存 hashCode
4. 支持字符串常量池

详见本文 [[#为什么设计成不可变？]]
</details>

---

**上一篇**：[[Java String 知识体系]]  
**下一篇**：[[String常量池机制]]

#Java #String #不可变性 #基础
