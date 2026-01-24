# String性能优化技巧

> 返回 [[Java String 知识体系]]

本文总结了 String 使用中的性能优化技巧和常见陷阱。

## 目录

- [[#1. 选择合适的拼接方式]]
- [[#2. 容量预分配]]
- [[#3. 避免不必要的对象创建]]
- [[#4. intern() 的合理使用]]
- [[#5. 正则表达式优化]]
- [[#6. 字符串缓存]]
- [[#7. 常见陷阱]]
- [[#8. 性能测试]]

---

## 1. 选择合适的拼接方式

### 场景分析

```java
// ❌ 场景 1：循环中使用 + （最慢）
String result = "";
for (int i = 0; i < 1000; i++) {
    result += i;  // 每次创建新对象
}
// 时间复杂度：O(n²)
// 创建对象数：1000+

// ✅ 场景 1：使用 StringBuilder
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append(i);
}
String result = sb.toString();
// 时间复杂度：O(n)
// 创建对象数：1（最后的 String）
```

### 选择矩阵

| 场景 | 推荐方式 | 原因 |
|------|---------|------|
| 简单拼接 | `+` 或字面量 | 编译器优化，可读性好 |
| 循环拼接 | `StringBuilder` | 避免重复创建对象 |
| 多个元素拼接 | `String.join()` | 简洁高效 |
| 多线程拼接 | `StringBuffer` | 线程安全 |
| 格式化输出 | `String.format()` | 可读性好 |

### 代码示例

```java
// ✅ 简单拼接：直接用 +
String greeting = "Hello, " + name + "!";

// ✅ 多个元素：用 join
String csv = String.join(",", "apple", "banana", "orange");

// ✅ 循环拼接：用 StringBuilder
StringBuilder sql = new StringBuilder("SELECT ");
sql.append(String.join(", ", columns));
sql.append(" FROM ").append(tableName);

// ✅ 格式化：用 format
String msg = String.format("User %s logged in at %s", name, time);

// ✅ 集合拼接：用 Stream + Collectors
String result = list.stream()
    .collect(Collectors.joining(", "));
```

详见 [[StringBuilder与StringBuffer]]

---

## 2. 容量预分配

### 问题分析

```java
// ❌ 默认容量不足，频繁扩容
StringBuilder sb = new StringBuilder();  // 容量 16
for (int i = 0; i < 10000; i++) {
    sb.append("word");  // 需要多次扩容
}

// 扩容开销：
// - 创建新数组
// - 复制旧数据
// - GC 旧数组
```

### 最佳实践

```java
// ✅ 预估容量
int expectedLength = 10000 * 4;  // 10000 个 "word"
StringBuilder sb = new StringBuilder(expectedLength);
for (int i = 0; i < 10000; i++) {
    sb.append("word");  // 无需扩容
}

// ✅ 使用已知字符串长度
String prefix = "prefix_";
String suffix = "_suffix";
int capacity = prefix.length() + 20 + suffix.length();
StringBuilder sb = new StringBuilder(capacity);
sb.append(prefix).append(someId).append(suffix);
```

### 性能对比

```java
// 测试代码
int iterations = 100000;

// 不预分配
long start = System.currentTimeMillis();
StringBuilder sb1 = new StringBuilder();
for (int i = 0; i < iterations; i++) {
    sb1.append("test");
}
System.out.println("No capacity: " + (System.currentTimeMillis() - start) + "ms");

// 预分配
start = System.currentTimeMillis();
StringBuilder sb2 = new StringBuilder(iterations * 4);
for (int i = 0; i < iterations; i++) {
    sb2.append("test");
}
System.out.println("With capacity: " + (System.currentTimeMillis() - start) + "ms");

// 结果（参考）：
// No capacity: 45ms
// With capacity: 8ms  ← 提升 80%+
```

---

## 3. 避免不必要的对象创建

### 常见错误

```java
// ❌ 错误 1：不必要的 new String()
String s = new String("test");  // 创建 2 个对象

// ✅ 正确：使用字面量
String s = "test";  // 只创建 1 个对象（常量池）

// ❌ 错误 2：重复创建常量
for (User user : users) {
    if (user.getStatus().equals(new String("ACTIVE"))) {  // 每次创建
        // ...
    }
}

// ✅ 正确：使用常量
private static final String STATUS_ACTIVE = "ACTIVE";
for (User user : users) {
    if (STATUS_ACTIVE.equals(user.getStatus())) {
        // ...
    }
}

// ❌ 错误 3：toString() 调用字符串
String s = "test";
String s2 = s.toString();  // 多余调用

// ✅ 正确：直接使用
String s2 = s;
```

### 避免重复转换

```java
// ❌ 重复转换
for (int i = 0; i < 1000; i++) {
    String s = String.valueOf(someNumber);  // 每次都转换
    // 使用 s
}

// ✅ 缓存结果
String s = String.valueOf(someNumber);
for (int i = 0; i < 1000; i++) {
    // 使用 s
}
```

### StringBuilder 复用

```java
// ❌ 每次创建新对象
for (Item item : items) {
    StringBuilder sb = new StringBuilder();
    sb.append(item.getName()).append(": ").append(item.getValue());
    System.out.println(sb.toString());
}

// ✅ 复用对象
StringBuilder sb = new StringBuilder();
for (Item item : items) {
    sb.setLength(0);  // 清空，复用
    sb.append(item.getName()).append(": ").append(item.getValue());
    System.out.println(sb.toString());
}
```

---

## 4. intern() 的合理使用

### 何时使用 intern()

```java
// ✅ 适合：大量重复字符串
List<LogEntry> logs = new ArrayList<>();
for (String line : logLines) {
    String[] parts = line.split("\\s+");
    String level = parts[0].intern();  // "ERROR", "WARN", "INFO" 等
    LogEntry entry = new LogEntry(level, parts[1]);
    logs.add(entry);
}
// 好处：100000 条日志可能只有几个不同的 level 值
```

### 何时不用 intern()

```java
// ❌ 不适合：字符串都不同
for (int i = 0; i < 100000; i++) {
    String id = ("USER-" + UUID.randomUUID()).intern();  // 浪费
}
// 问题：
// 1. 每个 ID 都不同，无法复用
// 2. intern() 有性能开销（查找常量池）
// 3. 常量池膨胀
```

### intern() 性能测试

```java
// 测试：重复字符串 vs 唯一字符串
int count = 100000;
String[] levels = {"ERROR", "WARN", "INFO", "DEBUG"};

// 场景 1：重复字符串使用 intern()
long start = System.currentTimeMillis();
List<String> list1 = new ArrayList<>();
Random random = new Random();
for (int i = 0; i < count; i++) {
    String level = new String(levels[random.nextInt(4)]);
    list1.add(level.intern());
}
System.out.println("With intern (repeated): " + 
                  (System.currentTimeMillis() - start) + "ms");

// 场景 2：唯一字符串使用 intern()
start = System.currentTimeMillis();
List<String> list2 = new ArrayList<>();
for (int i = 0; i < count; i++) {
    String unique = ("STRING-" + i).intern();
    list2.add(unique);
}
System.out.println("With intern (unique): " + 
                  (System.currentTimeMillis() - start) + "ms");

// 结果（参考）：
// With intern (repeated): 15ms  ← 性能提升
// With intern (unique): 350ms   ← 性能下降
```

详见 [[String常量池机制#intern() 方法]]

---

## 5. 正则表达式优化

### 预编译 Pattern

```java
// ❌ 每次都编译正则
for (String text : texts) {
    if (text.matches("\\d+")) {  // 每次编译
        // ...
    }
}

// ✅ 预编译 Pattern
Pattern pattern = Pattern.compile("\\d+");
for (String text : texts) {
    if (pattern.matcher(text).matches()) {
        // ...
    }
}
```

### 性能对比

```java
int iterations = 10000;
String text = "12345";

// 不预编译
long start = System.currentTimeMillis();
for (int i = 0; i < iterations; i++) {
    text.matches("\\d+");
}
System.out.println("No compile: " + (System.currentTimeMillis() - start) + "ms");

// 预编译
Pattern pattern = Pattern.compile("\\d+");
start = System.currentTimeMillis();
for (int i = 0; i < iterations; i++) {
    pattern.matcher(text).matches();
}
System.out.println("Pre-compiled: " + (System.currentTimeMillis() - start) + "ms");

// 结果（参考）：
// No compile: 450ms
// Pre-compiled: 15ms  ← 提升 30 倍
```

### 避免过度使用正则

```java
// ❌ 简单操作使用正则
String s = text.replaceAll("a", "b");

// ✅ 使用 String 方法
String s = text.replace("a", "b");  // 更快

// ❌ 正则分割简单字符
String[] parts = text.split("\\,");

// ✅ 字符串分割
String[] parts = text.split(",");  // 如果不需要正则，去掉转义
```

---

## 6. 字符串缓存

### 静态常量缓存

```java
// ✅ 缓存常用字符串
public class Constants {
    public static final String EMPTY = "";
    public static final String COMMA = ",";
    public static final String NEWLINE = "\n";
    public static final String STATUS_ACTIVE = "ACTIVE";
    public static final String STATUS_INACTIVE = "INACTIVE";
}

// 使用
if (Constants.STATUS_ACTIVE.equals(user.getStatus())) {
    // ...
}
```

### 缓存计算结果

```java
// ❌ 重复计算
public String getFullName() {
    return firstName + " " + lastName;  // 每次都拼接
}

// ✅ 缓存结果
private String fullName;

public String getFullName() {
    if (fullName == null) {
        fullName = firstName + " " + lastName;
    }
    return fullName;
}
```

### ThreadLocal 缓存

```java
// StringBuilder 的线程本地缓存
private static final ThreadLocal<StringBuilder> BUILDER_CACHE = 
    ThreadLocal.withInitial(() -> new StringBuilder(256));

public String format(String template, Object... args) {
    StringBuilder sb = BUILDER_CACHE.get();
    sb.setLength(0);  // 清空复用
    
    // 使用 sb 构建字符串
    // ...
    
    return sb.toString();
}
```

---

## 7. 常见陷阱

### 陷阱 1：substring 的坑（JDK 6）

```java
// JDK 6 中的问题
String large = new String(new char[1000000]);  // 1MB
String small = large.substring(0, 10);
// small 仍然持有 large 的 1MB char[]

// 解决（JDK 6）
String small = new String(large.substring(0, 10));

// JDK 7+ 已修复，substring 会创建新数组
```

### 陷阱 2：split 的边界情况

```java
// 尾部空字符串被丢弃
String s = "a,b,c,";
String[] parts = s.split(",");
// parts.length == 3（不是 4）

// 保留尾部空字符串
String[] parts = s.split(",", -1);
// parts.length == 4
```

### 陷阱 3：字符串池污染

```java
// ❌ 不要对大量不同的字符串 intern()
for (int i = 0; i < 1000000; i++) {
    String s = ("STRING-" + i).intern();  // 污染常量池
}
// 问题：常量池膨胀，查找变慢
```

### 陷阱 4：null 处理

```java
// ❌ 容易 NPE
String input = getUserInput();
if (input.equals("admin")) {  // 如果 input 是 null，NPE
    // ...
}

// ✅ 常量在前
if ("admin".equals(input)) {  // 安全
    // ...
}

// ✅ 显式检查
if (input != null && input.equals("admin")) {
    // ...
}
```

### 陷阱 5：编码问题

```java
// ❌ 使用平台默认编码
byte[] bytes = s.getBytes();  // 平台相关

// ✅ 明确指定编码
byte[] bytes = s.getBytes(StandardCharsets.UTF_8);
```

---

## 8. 性能测试

### 综合性能测试

```java
public class StringPerformanceTest {
    private static final int ITERATIONS = 10000;
    
    public static void main(String[] args) {
        testStringConcat();
        testStringBuilder();
        testStringBuilderWithCapacity();
        testStringJoin();
    }
    
    private static void testStringConcat() {
        long start = System.currentTimeMillis();
        String result = "";
        for (int i = 0; i < ITERATIONS; i++) {
            result += "a";
        }
        System.out.println("String +: " + 
                          (System.currentTimeMillis() - start) + "ms");
    }
    
    private static void testStringBuilder() {
        long start = System.currentTimeMillis();
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < ITERATIONS; i++) {
            sb.append("a");
        }
        String result = sb.toString();
        System.out.println("StringBuilder: " + 
                          (System.currentTimeMillis() - start) + "ms");
    }
    
    private static void testStringBuilderWithCapacity() {
        long start = System.currentTimeMillis();
        StringBuilder sb = new StringBuilder(ITERATIONS);
        for (int i = 0; i < ITERATIONS; i++) {
            sb.append("a");
        }
        String result = sb.toString();
        System.out.println("StringBuilder (capacity): " + 
                          (System.currentTimeMillis() - start) + "ms");
    }
    
    private static void testStringJoin() {
        long start = System.currentTimeMillis();
        String[] parts = new String[ITERATIONS];
        Arrays.fill(parts, "a");
        String result = String.join("", parts);
        System.out.println("String.join: " + 
                          (System.currentTimeMillis() - start) + "ms");
    }
}

// 结果（参考，ITERATIONS=10000）：
// String +:                ~400ms
// StringBuilder:           ~2ms
// StringBuilder (capacity): ~1ms
// String.join:             ~3ms
```

---

## 最佳实践总结

### ✅ DO（推荐做法）

```java
// 1. 使用字面量
String s = "constant";

// 2. 循环拼接用 StringBuilder
StringBuilder sb = new StringBuilder(expectedSize);
for (String item : list) {
    sb.append(item);
}

// 3. 多个元素用 join
String result = String.join(",", elements);

// 4. 预分配容量
StringBuilder sb = new StringBuilder(1000);

// 5. 常量在前比较
if ("admin".equals(input)) { }

// 6. 明确指定编码
bytes = s.getBytes(StandardCharsets.UTF_8);

// 7. 缓存常用字符串
private static final String PREFIX = "USER_";

// 8. 复用 StringBuilder
sb.setLength(0);  // 清空后复用

// 9. 预编译正则
Pattern pattern = Pattern.compile("\\d+");

// 10. 重复字符串使用 intern()
String level = logLevel.intern();
```

### ❌ DON'T（避免）

```java
// 1. 不要用 new String()
String s = new String("text");  // ❌

// 2. 不要在循环中用 +
for (int i = 0; i < n; i++) {
    result += i;  // ❌
}

// 3. 不要重复创建常量
if (s.equals(new String("constant"))) { }  // ❌

// 4. 不要忽略容量
StringBuilder sb = new StringBuilder();  // ❌ 如果知道大小

// 5. 不要过度使用正则
s.replaceAll("a", "b");  // ❌ 应用 replace()

// 6. 不要对唯一字符串 intern()
uuid.toString().intern();  // ❌

// 7. 不要忽略 null 检查
input.equals("admin");  // ❌ 可能 NPE

// 8. 不要使用平台默认编码
s.getBytes();  // ❌
```

---

## 性能优化检查清单

在代码审查时检查以下项：

- [ ] 循环中是否使用 `+` 拼接？→ 改用 `StringBuilder`
- [ ] StringBuilder 是否预分配容量？
- [ ] 是否有不必要的 `new String()`？
- [ ] 常量是否提取为 `static final`？
- [ ] 正则表达式是否预编译？
- [ ] 是否正确处理 `null`？
- [ ] 编码是否明确指定？
- [ ] 是否滥用 `intern()`？
- [ ] StringBuilder 是否可以复用？
- [ ] 简单操作是否误用正则？

---

## 相关笔记

- [[StringBuilder与StringBuffer]] - 可变字符串详解
- [[String基础与不可变性]] - 理解性能问题的根源
- [[String实际应用场景]] - 实战中的优化案例

## 进阶阅读

- 《Effective Java》第 63 条：当心字符串连接的性能
- 《深入理解 Java 虚拟机》字符串常量池章节
- JDK 源码：`java.lang.String`, `java.lang.StringBuilder`

---

**上一篇**：[[String实际应用场景]]  
**返回**：[[Java String 知识体系]]

#Java #String #性能优化 #最佳实践
