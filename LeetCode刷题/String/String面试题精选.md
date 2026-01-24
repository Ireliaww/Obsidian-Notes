# String面试题精选

> 返回 [[Java String 知识体系]]

## 目录

- [[#1. == 和 equals 的区别]]
- [[#2. String 对象创建个数]]
- [[#3. String 不可变性深入理解]]
- [[#4. StringBuilder 线程安全问题]]
- [[#5. String.valueOf() vs toString()]]
- [[#6. String常量池相关]]
- [[#7. 字符串拼接优化]]
- [[#8. 综合题]]

---

## 1. == 和 equals 的区别

### 面试题

**问**：在 Java 中，`==` 和 `equals()` 有什么区别？请结合 String 举例说明。

### 答案

**== 比较引用（内存地址）**
**equals() 比较内容**

```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");

// == 比较引用
s1 == s2;  // true（常量池，同一对象）
s1 == s3;  // false（s3 在堆中，不同对象）

// equals 比较内容
s1.equals(s2);  // true
s1.equals(s3);  // true
```

### 深入分析

```java
// equals 源码（简化）
public boolean equals(Object obj) {
    if (this == obj) return true;  // 先比较引用
    if (!(obj instanceof String)) return false;
    
    String str = (String) obj;
    int n = value.length;
    if (n != str.value.length) return false;
    
    // 逐个比较字符
    char v1[] = value;
    char v2[] = str.value;
    int i = 0;
    while (n-- != 0) {
        if (v1[i] != v2[i]) return false;
        i++;
    }
    return true;
}
```

### 相关陷阱题

```java
// 陷阱 1：编译期优化
String s1 = "Hello" + "World";
String s2 = "HelloWorld";
System.out.println(s1 == s2);  // true（编译期优化为 "HelloWorld"）

// 陷阱 2：运行时拼接
String a = "Hello";
String b = "World";
String s3 = a + b;
System.out.println(s3 == s2);  // false（运行时拼接，不在常量池）

// 陷阱 3：final 变量
final String c = "Hello";
final String d = "World";
String s4 = c + d;
System.out.println(s4 == s2);  // true（final 是编译期常量）
```

详见 [[String常量池机制]]

---

## 2. String 对象创建个数

### 面试题 2.1

**问**：`String s = new String("abc");` 创建了几个对象？

### 答案

**1 或 2 个**

**分析**：
```java
String s = new String("abc");

// 情况 1：常量池中已有 "abc"
// → 1 个对象（堆中的 new String）

// 情况 2：常量池中没有 "abc"
// → 2 个对象（常量池中的 "abc" + 堆中的 new String）
```

### 面试题 2.2

**问**：下面代码创建了几个对象？
```java
String s1 = "a" + "b" + "c";
```

### 答案

**1 个对象**

编译器优化：`"a" + "b" + "c"` → `"abc"`（在常量池）

### 面试题 2.3 ⭐

**问**：下面代码创建了几个对象？
```java
String s = new String("a") + new String("b");
```

### 答案

**6 个对象**

**详细分析**：
```java
// 1. 常量池："a"（如果之前不存在）
// 2. 常量池："b"（如果之前不存在）
// 3. 堆：new String("a")
// 4. 堆：new String("b")
// 5. 堆：StringBuilder 对象（用于拼接）
// 6. 堆：拼接结果 "ab"

// 注意：拼接结果 "ab" 在堆中，不在常量池
```

### 面试题 2.4

**问**：如何只创建一个对象？

```java
String s = "abc";  // 只创建常量池对象
```

---

## 3. String 不可变性深入理解

### 面试题 3.1

**问**：String 为什么设计成不可变的？至少说出 3 个原因。

### 答案

1. **线程安全**：多线程可以安全共享，无需同步
2. **安全性**：防止参数被篡改（如用户名、密码）
3. **可以缓存 hashCode**：HashMap 等集合性能更好
4. **支持字符串常量池**：节省内存

详见 [[String基础与不可变性#为什么设计成不可变？]]

### 面试题 3.2

**问**：下面代码输出什么？为什么？
```java
public class Test {
    public static void main(String[] args) {
        String s = "Hello";
        change(s);
        System.out.println(s);
    }
    
    public static void change(String s) {
        s = "World";
    }
}
```

### 答案

**输出**：`Hello`

**原因**：
- String 是不可变的
- `change` 方法中的 `s` 是局部变量
- `s = "World"` 只改变了局部变量的引用，不影响原字符串

```
main 方法栈帧           change 方法栈帧
┌────────────┐         ┌────────────┐
│ s → "Hello"│         │ s → "World"│ (局部变量)
└────────────┘         └────────────┘
                              ↓
                        方法结束后消失
```

### 面试题 3.3

**问**：如何让上面的代码输出 "World"？

### 答案

**方案 1：返回值**
```java
public static String change(String s) {
    return "World";
}

String s = "Hello";
s = change(s);  // 重新赋值
System.out.println(s);  // "World"
```

**方案 2：使用可变对象**
```java
public static void change(StringBuilder s) {
    s.setLength(0);
    s.append("World");
}

StringBuilder s = new StringBuilder("Hello");
change(s);
System.out.println(s);  // "World"
```

**方案 3：使用数组或包装类**
```java
public static void change(String[] s) {
    s[0] = "World";
}

String[] s = {"Hello"};
change(s);
System.out.println(s[0]);  // "World"
```

---

## 4. StringBuilder 线程安全问题

### 面试题 4.1

**问**：StringBuilder 是线程安全的吗？如何证明？

### 答案

**不是线程安全的**

**证明代码**：
```java
StringBuilder sb = new StringBuilder();

// 10 个线程，每个 append 1000 次
for (int i = 0; i < 10; i++) {
    new Thread(() -> {
        for (int j = 0; j < 1000; j++) {
            sb.append("a");
        }
    }).start();
}

Thread.sleep(1000);
System.out.println(sb.length());
// 期望：10000
// 实际：可能小于 10000（如 9876）
// 甚至可能抛出 ArrayIndexOutOfBoundsException
```

**原因**：多个线程同时修改内部数组，产生竞态条件。

### 面试题 4.2

**问**：如何解决 StringBuilder 的线程安全问题？

### 答案

**方案 1：使用 StringBuffer**
```java
StringBuffer sb = new StringBuffer();  // 方法都是 synchronized
```

**方案 2：外部同步**
```java
StringBuilder sb = new StringBuilder();
synchronized (sb) {
    sb.append("a");
}
```

**方案 3：每个线程独立 StringBuilder（推荐）**
```java
List<StringBuilder> builders = new ArrayList<>();
for (int i = 0; i < 10; i++) {
    StringBuilder threadSB = new StringBuilder();
    builders.add(threadSB);
    new Thread(() -> {
        for (int j = 0; j < 1000; j++) {
            threadSB.append("a");
        }
    }).start();
}
// 最后合并结果
```

详见 [[StringBuilder与StringBuffer#线程安全问题]]

---

## 5. String.valueOf() vs toString()

### 面试题

**问**：`String.valueOf()` 和 `toString()` 有什么区别？

### 答案

| 特性 | String.valueOf() | toString() |
|------|-----------------|-----------|
| **处理 null** | 返回 `"null"` | 抛出 `NullPointerException` |
| **类型** | 静态方法 | 实例方法 |
| **适用范围** | 所有对象 + 基本类型 | 只适用于对象 |

### 示例

```java
Object obj = null;

// toString()：NPE
String s1 = obj.toString();  // NullPointerException ❌

// String.valueOf()：返回 "null"
String s2 = String.valueOf(obj);  // "null" ✅

// 源码
public static String valueOf(Object obj) {
    return (obj == null) ? "null" : obj.toString();
}
```

### 推荐做法

```java
// ✅ 优先使用 String.valueOf()
String s = String.valueOf(object);

// ✅ 确定对象非 null 时可用 toString()
if (obj != null) {
    String s = obj.toString();
}
```

---

## 6. String常量池相关

### 面试题 6.1

**问**：String 常量池在哪里？JDK 6 和 JDK 7+ 有什么区别？

### 答案

| JDK 版本 | 位置 | 特点 |
|---------|------|------|
| JDK 6 及之前 | 方法区（永久代） | 容易 OOM，GC 效率低 |
| JDK 7+ | 堆内存 | 可以被 GC，容量更大 |

详见 [[String常量池机制#常量池的位置]]

### 面试题 6.2 ⭐

**问**：下面代码输出什么？
```java
String s1 = new String("1") + new String("1");
s1.intern();
String s2 = "11";
System.out.println(s1 == s2);
```

### 答案

**JDK 6**：`false`
**JDK 7+**：`true`

**原因**：
```java
// JDK 6
// s1.intern() 会在常量池创建新对象（复制）
// s2 指向常量池的对象
// s1 仍指向堆中的对象
// → s1 != s2

// JDK 7+
// s1.intern() 不复制，而是在常量池存储堆对象的引用
// s2 从常量池获取，实际指向 s1 指向的堆对象
// → s1 == s2
```

### 面试题 6.3

**问**：`intern()` 方法的作用是什么？什么时候使用？

### 答案

**作用**：
- 如果常量池中已存在，返回常量池引用
- 如果不存在，将字符串加入常量池并返回引用

**使用场景**：
```java
// ✅ 适合：大量重复字符串
List<String> logs = new ArrayList<>();
for (int i = 0; i < 100000; i++) {
    String level = new String("ERROR").intern();  // 复用常量池
    logs.add(level);
}

// ❌ 不适合：字符串都不同
for (int i = 0; i < 100000; i++) {
    String id = ("ID-" + i).intern();  // 浪费性能
}
```

详见 [[String常量池机制#intern() 方法]]

---

## 7. 字符串拼接优化

### 面试题 7.1

**问**：下面三种字符串拼接方式的性能如何？
```java
String s1 = "a" + "b" + "c";

String a = "a", b = "b", c = "c";
String s2 = a + b + c;

StringBuilder sb = new StringBuilder();
sb.append("a").append("b").append("c");
String s3 = sb.toString();
```

### 答案

| 方式 | 性能 | 说明 |
|------|------|------|
| `"a" + "b" + "c"` | 最快 | 编译期优化为 `"abc"` |
| `a + b + c` | 中等 | 编译器优化为 StringBuilder |
| 显式 StringBuilder | 快 | 完全控制，可优化容量 |

**编译后**：
```java
// String s2 = a + b + c;
// 编译为：
String s2 = new StringBuilder()
    .append(a)
    .append(b)
    .append(c)
    .toString();
```

### 面试题 7.2

**问**：为什么循环中字符串拼接要用 StringBuilder？

### 答案

```java
// ❌ 每次循环创建新 StringBuilder
String result = "";
for (int i = 0; i < 1000; i++) {
    result += i;  // 相当于每次：new StringBuilder().append(result).append(i).toString()
}
// 创建了 1000 个 StringBuilder 对象

// ✅ 只创建一个 StringBuilder
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append(i);
}
String result = sb.toString();
// 只创建 1 个 StringBuilder 对象
```

详见 [[StringBuilder与StringBuffer#性能对比]]

---

## 8. 综合题

### 综合题 8.1 ⭐⭐⭐

**问**：分析下面代码的输出，并解释原因。
```java
public class StringTest {
    public static void main(String[] args) {
        String s1 = "abc";
        String s2 = new String("abc");
        String s3 = "ab" + "c";
        String s4 = "ab";
        String s5 = s4 + "c";
        
        System.out.println(s1 == s2);  // ?
        System.out.println(s1 == s3);  // ?
        System.out.println(s1 == s5);  // ?
        System.out.println(s2 == s3);  // ?
        System.out.println(s2.equals(s3));  // ?
    }
}
```

### 答案

```java
System.out.println(s1 == s2);  // false
// s1 在常量池，s2 在堆

System.out.println(s1 == s3);  // true
// "ab" + "c" 编译期优化为 "abc"，都在常量池

System.out.println(s1 == s5);  // false
// s5 = s4 + "c" 是运行时拼接，结果在堆

System.out.println(s2 == s3);  // false
// s2 在堆，s3 在常量池

System.out.println(s2.equals(s3));  // true
// equals 比较内容
```

### 综合题 8.2

**问**：switch 语句支持 String 吗？原理是什么？

### 答案

**JDK 7+ 支持 String**

```java
String day = "Monday";
switch (day) {
    case "Monday":
        System.out.println("工作日");
        break;
    case "Sunday":
        System.out.println("周末");
        break;
}
```

**原理**：编译器转换为 hashCode + equals
```java
// 编译后类似：
int hash = day.hashCode();
switch (hash) {
    case -1068318374:  // "Monday".hashCode()
        if (day.equals("Monday")) {
            System.out.println("工作日");
        }
        break;
    // ...
}
```

### 综合题 8.3

**问**：如何统计字符串中某个字符出现的次数？

### 答案

**方案 1：遍历**
```java
public int count(String s, char c) {
    int count = 0;
    for (int i = 0; i < s.length(); i++) {
        if (s.charAt(i) == c) {
            count++;
        }
    }
    return count;
}
```

**方案 2：replace**
```java
public int count(String s, char c) {
    int originalLength = s.length();
    int newLength = s.replace(String.valueOf(c), "").length();
    return originalLength - newLength;
}
```

**方案 3：Stream (JDK 8+)**
```java
public long count(String s, char c) {
    return s.chars()
            .filter(ch -> ch == c)
            .count();
}
```

---

## 高频面试题清单

### 基础题

- [ ] String 是基本类型吗？
- [ ] String 是可变的吗？
- [ ] == 和 equals 的区别
- [ ] String、StringBuilder、StringBuffer 的区别
- [ ] String 为什么是不可变的？

### 进阶题

- [ ] `new String("abc")` 创建几个对象？
- [ ] String 常量池在哪里？
- [ ] intern() 方法的作用
- [ ] JDK 6 和 JDK 7+ 常量池的区别
- [ ] 字符串拼接的优化

### 综合题

- [ ] 如何反转字符串？
- [ ] 如何判断两个字符串是否是字母异位词？
- [ ] 如何实现字符串的不可变类？
- [ ] String 在 JVM 内存中如何存储？
- [ ] 如何优化大量字符串拼接？

---

## 相关笔记

- [[String基础与不可变性]] - 深入理解不可变性
- [[String常量池机制]] - 常量池详解
- [[StringBuilder与StringBuffer]] - 可变字符串
- [[String性能优化技巧]] - 实战优化

## 模拟面试

尝试在 5 分钟内回答以下问题：

1. 解释 String 的不可变性及其优点
2. 说明 == 和 equals 的区别并举例
3. 分析 `new String("abc")` 创建了几个对象
4. 说明何时使用 StringBuilder

<details>
<summary>查看参考答案</summary>

1. **不可变性**：
   - String 底层是 final char[] 数组
   - 没有提供修改方法
   - 优点：线程安全、可缓存 hashCode、支持常量池

2. **== vs equals**：
   - == 比较引用（内存地址）
   - equals 比较内容
   - 示例：常量池中的字符串 == 为 true

3. **对象个数**：
   - 1 或 2 个
   - 常量池中 1 个（如果之前不存在）
   - 堆中 1 个

4. **StringBuilder**：
   - 循环拼接字符串
   - 频繁修改字符串
   - 性能敏感场景
</details>

---

**上一篇**：[[StringBuilder与StringBuffer]]  
**下一篇**：[[String实际应用场景]]

#Java #String #面试 #常见问题
