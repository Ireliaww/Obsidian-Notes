# String常用方法大全

> 返回 [[Java String 知识体系]]

## 目录

- [[#1. 长度和字符访问]]
- [[#2. 比较方法]]
- [[#3. 查找和检测]]
- [[#4. 截取和分割]]
- [[#5. 替换]]
- [[#6. 大小写转换]]
- [[#7. 去除空白]]
- [[#8. 拼接]]
- [[#9. 格式化]]
- [[#10. 其他实用方法]]

---

## 1. 长度和字符访问

### length()

```java
String s = "Hello World";
int len = s.length();  // 11

// 注意：length() 是方法，不是属性
// 数组是 array.length（属性）
// String 是 s.length()（方法）
```

### charAt(int index)

```java
String s = "Hello";
char c = s.charAt(0);  // 'H'
char c2 = s.charAt(4); // 'o'

// ⚠️ 注意：索引越界会抛出异常
char c3 = s.charAt(10);  // StringIndexOutOfBoundsException
```

### toCharArray()

```java
String s = "Hello";
char[] chars = s.toCharArray();  // ['H', 'e', 'l', 'l', 'o']

// 用途：遍历字符
for (char c : chars) {
    System.out.println(c);
}
```

### getBytes()

```java
String s = "Hello";

// 使用平台默认编码
byte[] bytes1 = s.getBytes();

// 指定编码
byte[] bytes2 = s.getBytes("UTF-8");
byte[] bytes3 = s.getBytes(StandardCharsets.UTF_8);  // JDK 7+
```

---

## 2. 比较方法

### equals() - 内容比较 ⭐

```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");

s1.equals(s2);  // true
s1.equals(s3);  // true

// ⚠️ 注意：区分大小写
"Hello".equals("hello");  // false
```

💡 **最佳实践**：常量放在前面，防止 NPE
```java
// ❌ 可能 NPE
String input = getUserInput();
if (input.equals("admin")) { }

// ✅ 推荐
if ("admin".equals(input)) { }
```

### equalsIgnoreCase() - 忽略大小写

```java
String s1 = "Hello";
String s2 = "hello";

s1.equalsIgnoreCase(s2);  // true
```

### compareTo() - 字典序比较

```java
String s1 = "Apple";
String s2 = "Banana";

int result = s1.compareTo(s2);
// 返回值：
// < 0  : s1 < s2（字典序）
// = 0  : s1 = s2
// > 0  : s1 > s2

s1.compareTo(s2);  // < 0（'A' < 'B'）

// 实际应用：排序
List<String> list = Arrays.asList("Banana", "Apple", "Cherry");
Collections.sort(list);  // 使用 compareTo 排序
// [Apple, Banana, Cherry]
```

### compareToIgnoreCase()

```java
"Apple".compareToIgnoreCase("apple");  // 0
```

### == vs equals

```java
String s1 = "abc";
String s2 = "abc";
String s3 = new String("abc");

// == 比较引用（地址）
s1 == s2;  // true（常量池）
s1 == s3;  // false（不同对象）

// equals 比较内容
s1.equals(s3);  // true
```

详见 [[String常量池机制#字面量 vs new String()]]

---

## 3. 查找和检测

### indexOf() - 查找字符/字符串

```java
String s = "Hello World";

// 查找字符
int index1 = s.indexOf('o');       // 4（第一次出现）
int index2 = s.indexOf('o', 5);    // 7（从索引5开始查找）
int index3 = s.indexOf('x');       // -1（未找到）

// 查找字符串
int index4 = s.indexOf("World");   // 6
int index5 = s.indexOf("world");   // -1（区分大小写）

// 实际应用：判断是否包含
if (s.indexOf("World") != -1) {
    System.out.println("包含 World");
}
```

### lastIndexOf() - 从后往前查找

```java
String s = "Hello World";
int index = s.lastIndexOf('o');  // 7（最后一次出现）

// 提取文件扩展名
String filename = "document.pdf";
int dotIndex = filename.lastIndexOf('.');
String extension = filename.substring(dotIndex + 1);  // "pdf"
```

### contains() - 包含检测

```java
String s = "Hello World";
boolean has = s.contains("World");  // true

// 等价于
boolean has = s.indexOf("World") != -1;
```

### startsWith() / endsWith()

```java
String s = "Hello World";

// 检测开头
s.startsWith("Hello");   // true
s.startsWith("World");   // false

// 检测结尾
s.endsWith("World");     // true
s.endsWith("Hello");     // false

// 实际应用：文件类型判断
String filename = "image.jpg";
if (filename.endsWith(".jpg") || filename.endsWith(".png")) {
    System.out.println("图片文件");
}
```

### isEmpty() / isBlank()

```java
String s1 = "";
String s2 = "  ";
String s3 = "abc";

// isEmpty(): 长度是否为 0
s1.isEmpty();  // true
s2.isEmpty();  // false（包含空格）
s3.isEmpty();  // false

// isBlank(): 是否为空或只包含空白（JDK 11+）
s1.isBlank();  // true
s2.isBlank();  // true
s3.isBlank();  // false

// 实际应用：表单验证
String input = request.getParameter("username");
if (input == null || input.isBlank()) {
    throw new ValidationException("用户名不能为空");
}
```

---

## 4. 截取和分割

### substring() - 截取子串

```java
String s = "Hello World";

// substring(beginIndex): 从 beginIndex 到末尾
String sub1 = s.substring(6);      // "World"

// substring(beginIndex, endIndex): [beginIndex, endIndex)
String sub2 = s.substring(0, 5);   // "Hello"（不包括索引5）
String sub3 = s.substring(6, 11);  // "World"

// ⚠️ 注意：不包括 endIndex
"abc".substring(0, 2);  // "ab"（不是 "abc"）
```

💡 **常用技巧**：提取前缀/后缀
```java
String url = "https://example.com/path";
String protocol = url.substring(0, url.indexOf(":"));  // "https"
String path = url.substring(url.indexOf("/", 8));     // "/path"
```

### split() - 分割字符串 ⭐

```java
// 按分隔符分割
String csv = "apple,banana,orange";
String[] fruits = csv.split(",");
// ["apple", "banana", "orange"]

// 按正则表达式分割
String text = "one  two   three";
String[] words = text.split("\\s+");  // 按空白字符分割
// ["one", "two", "three"]

// 指定分割次数
String s = "a:b:c:d";
String[] parts = s.split(":", 2);
// ["a", "b:c:d"]（最多分成2部分）
```

⚠️ **注意事项**：
```java
// 1. 需要转义特殊字符
String path = "C:\\Users\\Documents";
String[] parts = path.split("\\\\");  // 注意双重转义

// 2. 尾部空字符串会被丢弃
"a,b,c,".split(",");     // ["a", "b", "c"]（长度3，不是4）
"a,b,c,".split(",", -1); // ["a", "b", "c", ""]（长度4）

// 3. 常见分隔符
".".split("\\.");   // 点需要转义
"|".split("\\|");   // 管道符需要转义
```

实际应用示例：
```java
// CSV 解析
String csv = "Alice,25,Engineer";
String[] fields = csv.split(",");
String name = fields[0];
int age = Integer.parseInt(fields[1]);
String job = fields[2];

// 解析 URL 参数
String query = "name=Alice&age=25&city=NYC";
String[] params = query.split("&");
for (String param : params) {
    String[] kv = param.split("=");
    System.out.println(kv[0] + " = " + kv[1]);
}
```

---

## 5. 替换

### replace() - 替换字符/字符串

```java
String s = "Hello World";

// 替换字符
String s1 = s.replace('o', 'O');  // "HellO WOrld"

// 替换字符串（全部替换）
String s2 = s.replace("World", "Java");  // "Hello Java"
String s3 = s.replace("l", "L");         // "HeLLo WorLd"

// 注意：replace 不支持正则
```

### replaceFirst() / replaceAll()

```java
String s = "Hello World";

// 替换第一个匹配（支持正则）
String s1 = s.replaceFirst("l", "L");  // "HeLlo World"

// 替换所有匹配（支持正则）
String s2 = s.replaceAll("l", "L");    // "HeLLo WorLd"

// 正则应用：移除所有数字
String text = "abc123def456";
String result = text.replaceAll("\\d+", "");  // "abcdef"

// 正则应用：替换空白为破折号
String s3 = "Hello   World".replaceAll("\\s+", "-");  // "Hello-World"
```

实际应用：
```java
// 1. 数据清洗
String phone = "(123) 456-7890";
String clean = phone.replaceAll("[^0-9]", "");  // "1234567890"

// 2. HTML 转义
String html = "<p>Hello & goodbye</p>";
String escaped = html.replace("&", "&amp;")
                     .replace("<", "&lt;")
                     .replace(">", "&gt;");

// 3. 路径规范化
String path = "C:\\Users\\Alice\\Documents";
String normalized = path.replace("\\", "/");  // "C:/Users/Alice/Documents"
```

---

## 6. 大小写转换

### toUpperCase() / toLowerCase()

```java
String s = "Hello World";

String upper = s.toUpperCase();  // "HELLO WORLD"
String lower = s.toLowerCase();  // "hello world"

// 注意：原字符串不变（不可变性）
System.out.println(s);  // "Hello World"
```

实际应用：
```java
// 1. 忽略大小写比较（性能较差）
String s1 = "Hello";
String s2 = "HELLO";
if (s1.toLowerCase().equals(s2.toLowerCase())) {
    // 更好的方式：equalsIgnoreCase()
}

// 2. 用户输入规范化
String input = getUserInput().trim().toLowerCase();
if ("yes".equals(input) || "y".equals(input)) {
    // ...
}

// 3. 生成唯一标识
String key = (username + "_" + timestamp).toLowerCase();
```

---

## 7. 去除空白

### trim() - 去除首尾空白

```java
String s = "  Hello World  ";
String trimmed = s.trim();  // "Hello World"

// 只去除 ASCII 空白（空格、制表符、换行等）
"\t Hello \n".trim();  // "Hello"
```

### strip() / stripLeading() / stripTrailing() (JDK 11+)

```java
String s = "  Hello World  ";

// strip(): 去除首尾空白（支持 Unicode 空白）
String stripped = s.strip();  // "Hello World"

// stripLeading(): 只去除开头
String s1 = s.stripLeading();  // "Hello World  "

// stripTrailing(): 只去除结尾
String s2 = s.stripTrailing(); // "  Hello World"

// strip vs trim 的区别
String unicode = "\u2000Hello\u2000";  // Unicode 空白
unicode.trim();   // "\u2000Hello\u2000"（trim 无效）
unicode.strip();  // "Hello"（strip 有效）
```

💡 **推荐**：JDK 11+ 优先使用 `strip()`

---

## 8. 拼接

### + 运算符

```java
// 简单拼接
String s = "Hello" + " " + "World";  // "Hello World"

// 变量拼接
String name = "Alice";
String greeting = "Hello, " + name + "!";  // "Hello, Alice!"

// 混合类型
String msg = "Count: " + 42;  // "Count: 42"
```

编译器优化：
```java
// 代码
String s = "a" + "b" + "c";

// 编译器优化为
String s = "abc";

// 循环拼接会优化为 StringBuilder
String result = "";
for (String item : list) {
    result += item;  // 编译器优化为 StringBuilder
}
```

详见 [[StringBuilder与StringBuffer#性能对比]]

### concat()

```java
String s1 = "Hello";
String s2 = s1.concat(" ").concat("World");  // "Hello World"

// 注意：只能拼接字符串
s1.concat(123);  // 编译错误
```

### String.join() - 连接多个字符串 ⭐

```java
// 用分隔符连接
String result = String.join(", ", "apple", "banana", "orange");
// "apple, banana, orange"

// 连接数组
String[] words = {"Hello", "World"};
String joined = String.join(" ", words);  // "Hello World"

// 连接列表
List<String> list = Arrays.asList("a", "b", "c");
String s = String.join("-", list);  // "a-b-c"
```

实际应用：
```java
// 1. 构建 SQL
List<String> columns = Arrays.asList("id", "name", "email");
String sql = "SELECT " + String.join(", ", columns) + " FROM users";

// 2. 构建 CSV
String csv = String.join(",", values);

// 3. 路径拼接
String path = String.join("/", "home", "user", "documents");
```

---

## 9. 格式化

### String.format() - printf 风格 ⭐

```java
// 基本用法
String formatted = String.format("Name: %s, Age: %d", "Alice", 25);
// "Name: Alice, Age: 25"

// 浮点数格式化
String price = String.format("Price: %.2f", 19.99);  // "Price: 19.99"
String price2 = String.format("Price: %,.2f", 1234.56);  // "Price: 1,234.56"

// 日期格式化
String date = String.format("Date: %tF", new Date());  // "Date: 2026-01-23"

// 对齐和填充
String s1 = String.format("|%10s|", "Hi");   // "|        Hi|"（右对齐）
String s2 = String.format("|%-10s|", "Hi");  // "|Hi        |"（左对齐）
String s3 = String.format("|%010d|", 42);    // "|0000000042|"（补零）
```

常用占位符：
```java
%s  - 字符串
%d  - 整数
%f  - 浮点数
%b  - 布尔值
%c  - 字符
%x  - 十六进制
%o  - 八进制
%e  - 科学计数法
%n  - 换行符（平台相关）
```

### formatted() (JDK 15+)

```java
// 实例方法版本
String msg = "Hello %s, you are %d years old".formatted("Alice", 25);
// "Hello Alice, you are 25 years old"

// 等价于
String msg = String.format("Hello %s, you are %d years old", "Alice", 25);
```

---

## 10. 其他实用方法

### repeat() (JDK 11+)

```java
String s = "abc".repeat(3);  // "abcabcabc"

// 实际应用：生成分隔线
String line = "-".repeat(50);
System.out.println(line);

// 实际应用：缩进
String indent = " ".repeat(4);
String code = indent + "System.out.println();";
```

### matches() - 正则匹配

```java
String s = "12345";
boolean isNumber = s.matches("\\d+");  // true

// 实际应用：验证
boolean isEmail = email.matches("^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$");
boolean isPhone = phone.matches("^1[3-9]\\d{9}$");
```

### valueOf() - 转换为字符串

```java
String s1 = String.valueOf(123);      // "123"
String s2 = String.valueOf(3.14);     // "3.14"
String s3 = String.valueOf(true);     // "true"
String s4 = String.valueOf('A');      // "A"

Object obj = null;
String s5 = String.valueOf(obj);      // "null"（不会 NPE）

// 对比 toString()
obj.toString();  // NullPointerException
```

详见 [[String面试题精选#valueOf vs toString]]

---

## 方法速查表

| 功能 | 方法 | 示例 |
|------|------|------|
| 长度 | `length()` | `"abc".length()` → 3 |
| 获取字符 | `charAt(i)` | `"abc".charAt(0)` → 'a' |
| 比较内容 | `equals()` | `"a".equals("a")` → true |
| 查找 | `indexOf(s)` | `"abc".indexOf("b")` → 1 |
| 包含 | `contains(s)` | `"abc".contains("b")` → true |
| 截取 | `substring(i, j)` | `"abc".substring(0, 2)` → "ab" |
| 分割 | `split(regex)` | `"a,b".split(",")` → ["a","b"] |
| 替换 | `replace(old, new)` | `"abc".replace("a", "x")` → "xbc" |
| 大写 | `toUpperCase()` | `"abc".toUpperCase()` → "ABC" |
| 去空白 | `trim()` / `strip()` | `" a ".trim()` → "a" |
| 拼接 | `join(sep, ...)` | `String.join(",", "a", "b")` → "a,b" |
| 格式化 | `format(fmt, ...)` | `String.format("%s", "a")` → "a" |

## 相关笔记

- [[String基础与不可变性]] - 理解为什么这些方法都返回新对象
- [[String实际应用场景]] - 方法在实际项目中的使用
- [[StringBuilder与StringBuffer]] - 频繁拼接时的替代方案

## 练习题

尝试用 String 方法完成以下任务：

1. 提取 URL `"https://example.com/api/users?id=123"` 中的协议、域名、路径、参数
2. 验证邮箱格式
3. 将驼峰命名 `"userName"` 转为下划线 `"user_name"`
4. 统计字符串中某个字符出现的次数

<details>
<summary>点击查看答案</summary>

```java
// 1. URL 解析
String url = "https://example.com/api/users?id=123";
String protocol = url.substring(0, url.indexOf(":"));
int domainStart = url.indexOf("//") + 2;
int domainEnd = url.indexOf("/", domainStart);
String domain = url.substring(domainStart, domainEnd);
String path = url.substring(domainEnd, url.indexOf("?"));
String query = url.substring(url.indexOf("?") + 1);

// 2. 邮箱验证
boolean isValid = email.matches("^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$");

// 3. 驼峰转下划线
String snake = camel.replaceAll("([a-z])([A-Z])", "$1_$2").toLowerCase();

// 4. 统计字符
int count = s.length() - s.replace("a", "").length();
```
</details>

---

**上一篇**：[[String常量池机制]]  
**下一篇**：[[StringBuilder与StringBuffer]]

#Java #String #API #方法
