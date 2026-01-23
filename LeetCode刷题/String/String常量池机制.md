# String常量池机制

> 返回 [[Java String 知识体系]]

## 什么是字符串常量池？

字符串常量池（String Pool / String Constant Pool）是 JVM 为了**优化字符串存储**而设计的一块特殊内存区域，用于存储字符串字面量。

### 常量池的位置

| JDK 版本 | 位置 | 说明 |
|---------|------|------|
| JDK 6 及之前 | 方法区（永久代） | 容易 OOM，且 GC 效率低 |
| JDK 7 | 堆内存 | 移到堆中，可以被 GC 回收 |
| JDK 8+ | 堆内存 | 永久代被元空间替代，常量池仍在堆中 |

```
JDK 6:
┌─────────────┐
│   堆内存    │
├─────────────┤
│   方法区    │
│ ┌─────────┐ │
│ │常量池   │ │  ← String Pool
│ └─────────┘ │
└─────────────┘

JDK 7+:
┌─────────────┐
│   堆内存    │
│ ┌─────────┐ │
│ │常量池   │ │  ← String Pool
│ └─────────┘ │
├─────────────┤
│  元空间     │
└─────────────┘
```

## 字面量 vs new String()

### 字面量方式（推荐）

```java
String s1 = "Hello";
String s2 = "Hello";

// 过程：
// 1. JVM 检查常量池中是否存在 "Hello"
// 2. 如果存在，直接返回引用
// 3. 如果不存在，在常量池中创建 "Hello"，然后返回引用

System.out.println(s1 == s2);  // true ← 指向同一对象
```

### new String() 方式（不推荐）

```java
String s3 = new String("Hello");
String s4 = new String("Hello");

// 过程：
// 1. 在常量池中创建/查找 "Hello"（如果不存在）
// 2. 在堆中创建新的 String 对象
// 3. 返回堆中对象的引用

System.out.println(s3 == s4);  // false ← 不同对象
System.out.println(s3 == s1);  // false ← s3 在堆，s1 在常量池
```

### 内存示意图

```
常量池（堆内存的一部分）
┌────────────┐
│  "Hello"   │ ← s1, s2 指向这里
└────────────┘

堆内存（普通区域）
┌────────────┐
│ new String │ ← s3 指向这里
│  value → "Hello"
└────────────┘
┌────────────┐
│ new String │ ← s4 指向这里
│  value → "Hello"
└────────────┘
```

### 对象创建个数分析

```java
// 问题：创建了几个对象？
String s = new String("abc");

// 答案：1 或 2 个
// - 如果常量池中已有 "abc"：1 个（堆中的对象）
// - 如果常量池中没有 "abc"：2 个（常量池 + 堆）
```

详见 [[String面试题精选#对象个数问题]]

## intern() 方法

### 作用

将字符串对象放入常量池，或返回常量池中已存在的引用。

```java
public native String intern();
```

### 工作原理

```java
String s1 = new String("Hello");  // 堆中创建对象
String s2 = s1.intern();          // 尝试放入常量池

// 过程：
// 1. 检查常量池中是否存在 "Hello"
// 2. 如果存在，返回常量池中的引用
// 3. 如果不存在，将当前字符串加入常量池并返回引用

String s3 = "Hello";              // 字面量
System.out.println(s2 == s3);     // true ← 都指向常量池
System.out.println(s1 == s3);     // false ← s1 在堆中
```

### intern() 示例

```java
// 示例 1：基本用法
String s1 = new String("abc");
String s2 = "abc";
System.out.println(s1 == s2);           // false

String s3 = s1.intern();
System.out.println(s3 == s2);           // true
System.out.println(s1 == s2);           // false（s1 仍在堆中）

// 示例 2：运行时拼接
String s4 = new String("ab") + new String("cd");
String s5 = s4.intern();
String s6 = "abcd";
System.out.println(s5 == s6);           // true
```

### JDK 6 vs JDK 7+ 的区别

```java
String s1 = new String("1") + new String("1");
s1.intern();
String s2 = "11";
System.out.println(s1 == s2);

// JDK 6: false
// 原因：intern() 会在常量池创建新对象（复制），s1 仍指向堆

// JDK 7+: true
// 原因：intern() 不复制，而是在常量池中存储堆对象的引用
```

### 使用场景

```java
// ✅ 适合：大量重复字符串
List<String> logs = new ArrayList<>();
for (int i = 0; i < 100000; i++) {
    String level = new String("ERROR").intern();  // 复用常量池
    logs.add(level);
}

// ❌ 不适合：字符串都不同
for (int i = 0; i < 100000; i++) {
    String id = ("ID-" + i).intern();  // 每个都不同，浪费性能
}
```

⚠️ **注意**：intern() 有性能开销，需权衡使用

详见 [[String性能优化技巧#intern使用]]

## 字符串拼接与常量池

### 编译期常量拼接

```java
// 编译期确定 → 进入常量池
String s1 = "Hello" + "World";
String s2 = "HelloWorld";
System.out.println(s1 == s2);  // true

// 等价于（编译器优化）
String s1 = "HelloWorld";
```

### 运行时拼接

```java
// 变量拼接 → 不进入常量池（使用 StringBuilder）
String a = "Hello";
String b = "World";
String s3 = a + b;
String s4 = "HelloWorld";
System.out.println(s3 == s4);  // false

// 编译器转换为：
String s3 = new StringBuilder().append(a).append(b).toString();
```

### final 变量拼接

```java
// final 变量 → 编译期确定 → 进入常量池
final String c = "Hello";
final String d = "World";
String s5 = c + d;
String s6 = "HelloWorld";
System.out.println(s5 == s6);  // true

// 原因：final 变量是常量，编译期优化
```

### 复杂示例

```java
String s1 = "ab";
String s2 = "abc";
String s3 = s1 + "c";
System.out.println(s3 == s2);           // false（变量拼接）

final String s4 = "ab";
String s5 = s4 + "c";
System.out.println(s5 == s2);           // true（final 常量）

String s6 = "ab" + "c";
System.out.println(s6 == s2);           // true（字面量拼接）

String s7 = new String("ab") + "c";
System.out.println(s7 == s2);           // false（包含 new）
```

## 常量池的底层实现

### 数据结构

常量池内部使用 **HashTable** 实现：
- Key: 字符串的 hashCode
- Value: 字符串对象的引用

```java
// 简化的常量池模型
class StringPool {
    private static HashTable<Integer, String> pool = new HashTable<>();
    
    public static String intern(String s) {
        int hash = s.hashCode();
        String cached = pool.get(hash);
        if (cached != null && cached.equals(s)) {
            return cached;  // 返回已存在的
        }
        pool.put(hash, s);  // 加入常量池
        return s;
    }
}
```

### 常量池大小

JDK 7+ 可以通过参数调整常量池大小：

```bash
# 查看默认大小
java -XX:+PrintFlagsFinal -version | grep StringTableSize

# 设置常量池大小（桶的数量）
java -XX:StringTableSize=1000003 MyApp
```

推荐设置为质数，提高散列效率。

## 常见陷阱

### 陷阱 1：误用 == 比较

```java
// ❌ 错误
String input = getUserInput();  // 可能来自网络、文件等
if (input == "admin") {  // 可能 false（不在常量池）
    // ...
}

// ✅ 正确
if ("admin".equals(input)) {  // 比较内容
    // ...
}
```

详见 [[String常用方法大全#比较方法]]

### 陷阱 2：过度依赖常量池

```java
// ❌ 不要这样做
String s1 = new String("test").intern();  // 多此一举

// ✅ 直接用字面量
String s1 = "test";
```

### 陷阱 3：常量池溢出

```java
// JDK 6 可能导致 PermGen OutOfMemoryError
for (int i = 0; i < Integer.MAX_VALUE; i++) {
    String.valueOf(i).intern();  // 持续往常量池放新字符串
}

// JDK 7+ 在堆中，可以 GC，但仍可能 OOM
```

## 内存优化建议

### ✅ 推荐做法

```java
// 1. 使用字面量
String s = "constant";  // 而不是 new String("constant")

// 2. 复用字符串常量
public static final String ERROR = "ERROR";
public static final String WARN = "WARN";

// 3. 大量重复字符串使用 intern()
String level = new String(bytes, "UTF-8").intern();
```

### ❌ 避免

```java
// 1. 避免不必要的 new String()
String s = new String("test");  // 浪费

// 2. 避免对动态字符串 intern()
for (int i = 0; i < 1000000; i++) {
    String.valueOf(i).intern();  // 每个都不同，没意义
}
```

## 实战案例

### 案例 1：配置常量

```java
// ✅ 好的实践
public class Config {
    public static final String ENV_DEV = "development";
    public static final String ENV_PROD = "production";
}

// 使用
if (Config.ENV_DEV.equals(env)) {
    // ...
}
```

### 案例 2：日志级别

```java
// ✅ 复用常量池对象
public enum LogLevel {
    ERROR("ERROR"),
    WARN("WARN"),
    INFO("INFO");
    
    private final String level;
    
    LogLevel(String level) {
        this.level = level;  // 字面量，在常量池
    }
}
```

### 案例 3：数据库字段名

```java
// ✅ 避免重复创建
public class UserTable {
    public static final String COLUMN_ID = "id";
    public static final String COLUMN_NAME = "name";
    public static final String COLUMN_EMAIL = "email";
}
```

## 相关笔记

- [[String基础与不可变性]] - 理解 String 的本质
- [[String面试题精选#常量池相关]] - 面试高频题
- [[String性能优化技巧#常量池优化]] - 实战优化技巧

## 小测验

1. 下面代码输出什么？
```java
String s1 = "abc";
String s2 = new String("abc");
System.out.println(s1 == s2);
System.out.println(s1 == s2.intern());
```

<details>
<summary>点击查看答案</summary>

```
false  // s1 在常量池，s2 在堆
true   // s2.intern() 返回常量池引用，与 s1 相同
```
</details>

2. 下面创建了几个对象？
```java
String s1 = "a" + "b" + "c";
String s2 = "abc";
```

<details>
<summary>点击查看答案</summary>

1 个对象（常量池中的 "abc"）

编译器优化：`"a" + "b" + "c"` → `"abc"`
</details>

3. JDK 7 之后，常量池在哪里？

<details>
<summary>点击查看答案</summary>

堆内存中（JDK 6 在方法区/永久代）
</details>

---

**上一篇**：[[String基础与不可变性]]  
**下一篇**：[[String常用方法大全]]

#Java #String #常量池 #JVM #内存优化
