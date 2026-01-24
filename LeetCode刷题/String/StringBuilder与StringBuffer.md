# StringBuilder与StringBuffer

> 返回 [[Java String 知识体系]]

## 为什么需要可变字符串？

由于 [[String基础与不可变性|String 是不可变的]]，频繁拼接会创建大量临时对象，效率低下。

### 性能问题示例

```java
// ❌ 低效的字符串拼接
String result = "";
for (int i = 0; i < 10000; i++) {
    result += i;  // 每次循环创建新的 String 对象
}
// 问题：创建了 10000+ 个临时对象，大量 GC 压力
```

**内存分析**：
```
第 1 次循环：创建 "0"
第 2 次循环：创建 "01"，丢弃 "0"
第 3 次循环：创建 "012"，丢弃 "01"
...
第 n 次循环：创建 "0123...n"，丢弃之前的对象

总计创建对象：n 个
总计丢弃对象：n-1 个
```

### 解决方案：StringBuilder

```java
// ✅ 高效的字符串拼接
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(i);  // 在内部 buffer 中修改，不创建新对象
}
String result = sb.toString();  // 最后才创建一个 String 对象
```

## StringBuilder vs StringBuffer

### 核心区别

| 特性 | StringBuilder | StringBuffer |
|------|---------------|--------------|
| **线程安全** | ❌ 否 | ✅ 是（synchronized） |
| **性能** | 更快 | 较慢（同步开销约 10-20%） |
| **引入版本** | JDK 5 | JDK 1.0 |
| **使用场景** | 单线程（推荐） | 多线程 |

### 源码对比

```java
// StringBuilder（无同步）
public StringBuilder append(String str) {
    super.append(str);
    return this;
}

// StringBuffer（有同步）
public synchronized StringBuffer append(String str) {
    super.append(str);
    return this;
}
```

### 选择建议

```java
// ✅ 单线程环境（99% 的情况）
StringBuilder sb = new StringBuilder();

// ✅ 多线程环境
StringBuffer sb = new StringBuffer();

// ⚠️ 或者每个线程使用独立的 StringBuilder
ThreadLocal<StringBuilder> threadLocalSB = 
    ThreadLocal.withInitial(StringBuilder::new);
```

## StringBuilder 详解

### 构造方法

```java
// 1. 无参构造：初始容量 16
StringBuilder sb1 = new StringBuilder();

// 2. 指定容量
StringBuilder sb2 = new StringBuilder(100);

// 3. 传入字符串
StringBuilder sb3 = new StringBuilder("Hello");
// 容量 = 字符串长度 + 16

// 4. 传入 CharSequence
StringBuilder sb4 = new StringBuilder(someCharSequence);
```

💡 **最佳实践**：如果知道大概长度，预分配容量
```java
// ❌ 容量不足，多次扩容
StringBuilder sb = new StringBuilder();  // 容量 16
for (int i = 0; i < 1000; i++) {
    sb.append("word");  // 需要多次扩容
}

// ✅ 预分配足够容量
StringBuilder sb = new StringBuilder(5000);
for (int i = 0; i < 1000; i++) {
    sb.append("word");  // 无需扩容
}
```

### 常用方法

#### 1. append() - 追加 ⭐

```java
StringBuilder sb = new StringBuilder();

// 追加各种类型
sb.append("Hello");
sb.append(" ");
sb.append("World");
sb.append(123);
sb.append(true);
sb.append('!');
sb.append(3.14);

// 链式调用
sb.append("a").append("b").append("c");

// 追加部分字符串
sb.append("Hello World", 0, 5);  // 追加 "Hello"

// 追加字符数组
char[] chars = {'a', 'b', 'c'};
sb.append(chars);
```

#### 2. insert() - 插入

```java
StringBuilder sb = new StringBuilder("Hello World");

// 在指定位置插入
sb.insert(5, " Java");  // "Hello Java World"

// 插入各种类型
sb.insert(0, 123);
sb.insert(0, true);
```

#### 3. delete() / deleteCharAt() - 删除

```java
StringBuilder sb = new StringBuilder("Hello World");

// 删除范围 [start, end)
sb.delete(5, 11);  // "Hello"

// 删除单个字符
sb.deleteCharAt(0);  // "ello"

// 清空
sb.delete(0, sb.length());  // ""
// 或
sb.setLength(0);  // 更高效
```

#### 4. replace() - 替换

```java
StringBuilder sb = new StringBuilder("Hello World");

// 替换范围 [start, end)
sb.replace(6, 11, "Java");  // "Hello Java"
```

#### 5. reverse() - 反转

```java
StringBuilder sb = new StringBuilder("Hello");
sb.reverse();  // "olleH"

// 实际应用：判断回文
boolean isPalindrome(String s) {
    String reversed = new StringBuilder(s).reverse().toString();
    return s.equals(reversed);
}
```

#### 6. 容量和长度

```java
StringBuilder sb = new StringBuilder();

// 长度（当前字符数）
int length = sb.length();

// 容量（内部 buffer 大小）
int capacity = sb.capacity();  // 16（默认）

// 设置长度
sb.setLength(10);  // 截断或扩展到指定长度

// 确保容量
sb.ensureCapacity(100);  // 确保至少有 100 的容量
```

#### 7. 获取和设置字符

```java
StringBuilder sb = new StringBuilder("Hello");

// 获取字符
char c = sb.charAt(0);  // 'H'

// 设置字符
sb.setCharAt(0, 'h');  // "hello"
```

#### 8. toString() - 转为 String

```java
StringBuilder sb = new StringBuilder("Hello");
String s = sb.toString();
```

### 容量扩展机制

```java
// 初始容量
StringBuilder sb = new StringBuilder();  // capacity = 16

// 扩容规则
// 新容量 = (旧容量 × 2) + 2
// 如果还不够，则直接使用需要的容量

// 示例
sb.append("1234567890123456");   // 16 个字符，刚好
sb.append("7");                  // 需要扩容
// 新容量 = (16 × 2) + 2 = 34
```

**源码**：
```java
void expandCapacity(int minimumCapacity) {
    int newCapacity = value.length * 2 + 2;
    if (newCapacity < minimumCapacity) {
        newCapacity = minimumCapacity;
    }
    value = Arrays.copyOf(value, newCapacity);
}
```

💡 **优化建议**：
```java
// 如果知道最终长度，预分配容量避免扩容
int expectedLength = 10000;
StringBuilder sb = new StringBuilder(expectedLength);
```

## 性能对比

### 测试代码

```java
int n = 10000;

// 1. String +
long start = System.currentTimeMillis();
String s = "";
for (int i = 0; i < n; i++) {
    s += i;
}
System.out.println("String +: " + (System.currentTimeMillis() - start) + "ms");

// 2. StringBuilder
start = System.currentTimeMillis();
StringBuilder sb = new StringBuilder();
for (int i = 0; i < n; i++) {
    sb.append(i);
}
String result = sb.toString();
System.out.println("StringBuilder: " + (System.currentTimeMillis() - start) + "ms");

// 3. StringBuffer
start = System.currentTimeMillis();
StringBuffer sbf = new StringBuffer();
for (int i = 0; i < n; i++) {
    sbf.append(i);
}
String result2 = sbf.toString();
System.out.println("StringBuffer: " + (System.currentTimeMillis() - start) + "ms");
```

### 性能结果（参考）

| 方法 | 时间（10000 次） | 相对速度 |
|------|-----------------|---------|
| String + | ~400ms | 1x |
| StringBuilder | ~2ms | 200x ⚡ |
| StringBuffer | ~3ms | 133x |

### 编译器优化

```java
// 简单拼接：编译器自动优化
String s = "a" + "b" + "c";
// 编译为：
String s = "abc";

// 循环拼接：编译器可能优化（JDK 版本不同）
String result = "";
for (String item : list) {
    result += item;
}
// 可能优化为：
StringBuilder sb = new StringBuilder();
for (String item : list) {
    sb.append(item);
}
String result = sb.toString();
```

⚠️ **注意**：不要依赖编译器优化，显式使用 StringBuilder 更清晰

## 实际应用场景

### 1. 动态 SQL 构建

```java
public String buildSelectSQL(String table, List<String> columns, 
                             Map<String, Object> conditions) {
    StringBuilder sql = new StringBuilder("SELECT ");
    
    // 列名
    sql.append(String.join(", ", columns));
    sql.append(" FROM ").append(table);
    
    // WHERE 条件
    if (!conditions.isEmpty()) {
        sql.append(" WHERE ");
        boolean first = true;
        for (Map.Entry<String, Object> entry : conditions.entrySet()) {
            if (!first) sql.append(" AND ");
            sql.append(entry.getKey()).append(" = ?");
            first = false;
        }
    }
    
    return sql.toString();
}
```

### 2. JSON 构建（小规模）

```java
public String toJSON(User user) {
    StringBuilder json = new StringBuilder();
    json.append("{");
    json.append("\"id\":").append(user.getId()).append(",");
    json.append("\"name\":\"").append(user.getName()).append("\",");
    json.append("\"age\":").append(user.getAge());
    json.append("}");
    return json.toString();
}

// 推荐：大规模使用 JSON 库（Jackson, Gson）
```

### 3. 日志拼接

```java
public void logRequest(HttpRequest request) {
    StringBuilder log = new StringBuilder();
    log.append("[").append(new Date()).append("] ");
    log.append(request.getMethod()).append(" ");
    log.append(request.getPath()).append(" ");
    log.append("User: ").append(request.getUser());
    logger.info(log.toString());
}
```

### 4. CSV 生成

```java
public String generateCSV(List<User> users) {
    StringBuilder csv = new StringBuilder();
    csv.append("ID,Name,Email\n");
    
    for (User user : users) {
        csv.append(user.getId()).append(",");
        csv.append(user.getName()).append(",");
        csv.append(user.getEmail()).append("\n");
    }
    
    return csv.toString();
}
```

### 5. 模板填充

```java
public String fillTemplate(String template, Map<String, String> vars) {
    StringBuilder result = new StringBuilder(template);
    
    for (Map.Entry<String, String> entry : vars.entrySet()) {
        String placeholder = "{" + entry.getKey() + "}";
        int index = result.indexOf(placeholder);
        while (index != -1) {
            result.replace(index, index + placeholder.length(), entry.getValue());
            index = result.indexOf(placeholder, index);
        }
    }
    
    return result.toString();
}
```

### 6. HTML 生成

```java
public String generateTable(List<String[]> data) {
    StringBuilder html = new StringBuilder();
    html.append("<table>");
    
    for (String[] row : data) {
        html.append("<tr>");
        for (String cell : row) {
            html.append("<td>").append(cell).append("</td>");
        }
        html.append("</tr>");
    }
    
    html.append("</table>");
    return html.toString();
}
```

## 线程安全问题

### 问题演示

```java
// StringBuilder 不是线程安全的
StringBuilder sb = new StringBuilder();

// 多线程同时 append
for (int i = 0; i < 10; i++) {
    new Thread(() -> {
        for (int j = 0; j < 1000; j++) {
            sb.append("a");
        }
    }).start();
}

Thread.sleep(1000);
System.out.println(sb.length());  // 可能小于 10000
// 可能抛出 ArrayIndexOutOfBoundsException
```

### 解决方案

```java
// 方案 1：使用 StringBuffer
StringBuffer sb = new StringBuffer();

// 方案 2：使用同步
StringBuilder sb = new StringBuilder();
synchronized (sb) {
    sb.append("a");
}

// 方案 3：每个线程使用独立的 StringBuilder（推荐）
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
// 最后合并
```

## 最佳实践

### ✅ 推荐做法

```java
// 1. 循环拼接使用 StringBuilder
StringBuilder sb = new StringBuilder();
for (String item : list) {
    sb.append(item);
}

// 2. 预分配容量
StringBuilder sb = new StringBuilder(expectedLength);

// 3. 使用链式调用
sb.append("a").append("b").append("c");

// 4. 清空复用
sb.setLength(0);  // 比创建新对象更高效

// 5. 单线程用 StringBuilder，多线程用 StringBuffer
```

### ❌ 避免

```java
// 1. 避免在简单场景过度使用
String s = new StringBuilder().append("a").append("b").toString();
// 应该：String s = "a" + "b";

// 2. 避免忘记 toString()
StringBuilder sb = new StringBuilder("test");
System.out.println(sb);  // 不是期望的结果

// 3. 避免多线程共享 StringBuilder
```

## 性能优化技巧

### 1. 容量预估

```java
// ❌ 容量不足
StringBuilder sb = new StringBuilder();  // 默认 16
sb.append(longString);  // 可能多次扩容

// ✅ 预估容量
int estimatedSize = longString.length() + 100;
StringBuilder sb = new StringBuilder(estimatedSize);
```

### 2. 复用 StringBuilder

```java
// ❌ 每次都创建新对象
for (Item item : items) {
    StringBuilder sb = new StringBuilder();
    sb.append(item.getName()).append(": ").append(item.getValue());
    System.out.println(sb.toString());
}

// ✅ 复用对象
StringBuilder sb = new StringBuilder();
for (Item item : items) {
    sb.setLength(0);  // 清空
    sb.append(item.getName()).append(": ").append(item.getValue());
    System.out.println(sb.toString());
}
```

### 3. 批量操作

```java
// ❌ 频繁 append
for (char c : chars) {
    sb.append(c);
}

// ✅ 直接 append 数组
sb.append(chars);
```

## 相关笔记

- [[String基础与不可变性]] - 理解为什么需要可变字符串
- [[String性能优化技巧]] - 更多性能优化建议
- [[String常用方法大全#拼接]] - String 的拼接方法对比

## 小测验

1. StringBuilder 和 StringBuffer 的主要区别是什么？

<details>
<summary>点击查看答案</summary>

StringBuilder 不是线程安全的，性能更好，适合单线程；
StringBuffer 是线程安全的（方法有 synchronized），性能稍差，适合多线程。
</details>

2. StringBuilder 的默认初始容量是多少？扩容规则是什么？

<details>
<summary>点击查看答案</summary>

默认容量：16
扩容规则：新容量 = (旧容量 × 2) + 2
</details>

3. 什么时候应该使用 StringBuilder？

<details>
<summary>点击查看答案</summary>

- 循环中拼接字符串
- 需要频繁修改字符串
- 大量字符串拼接操作
- 性能敏感的场景
</details>

---

**上一篇**：[[String常用方法大全]]  
**下一篇**：[[String面试题精选]]

#Java #String #StringBuilder #StringBuffer #性能优化
