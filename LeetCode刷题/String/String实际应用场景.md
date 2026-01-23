# String实际应用场景

> 返回 [[Java String 知识体系]]

本文总结了 String 在实际项目开发中的常见应用场景和最佳实践。

## 目录

- [[#1. 字符串分割和解析]]
- [[#2. 文本处理和清洗]]
- [[#3. 路径处理]]
- [[#4. 字符串校验]]
- [[#5. 模板字符串]]
- [[#6. 编码和加密]]
- [[#7. 日志处理]]
- [[#8. 数据序列化]]

---

## 1. 字符串分割和解析

### CSV 解析

```java
// 基础解析
public User parseCSV(String csv) {
    String[] fields = csv.split(",");
    User user = new User();
    user.setName(fields[0]);
    user.setAge(Integer.parseInt(fields[1]));
    user.setEmail(fields[2]);
    return user;
}

// 处理包含逗号的字段（使用正则）
public String[] parseCSVLine(String line) {
    // 处理引号内的逗号
    return line.split(",(?=([^\"]*\"[^\"]*\")*[^\"]*$)");
}

// 批量解析
public List<User> parseCSVFile(String content) {
    String[] lines = content.split("\n");
    List<User> users = new ArrayList<>();
    
    for (int i = 1; i < lines.length; i++) {  // 跳过标题行
        String[] fields = lines[i].split(",");
        User user = new User(fields[0], 
                           Integer.parseInt(fields[1]), 
                           fields[2]);
        users.add(user);
    }
    
    return users;
}
```

### URL 参数解析

```java
// 解析 URL 查询参数
public Map<String, String> parseQueryString(String url) {
    Map<String, String> params = new HashMap<>();
    
    int queryStart = url.indexOf("?");
    if (queryStart == -1) return params;
    
    String query = url.substring(queryStart + 1);
    String[] pairs = query.split("&");
    
    for (String pair : pairs) {
        String[] kv = pair.split("=");
        if (kv.length == 2) {
            params.put(kv[0], kv[1]);
        }
    }
    
    return params;
}

// 使用示例
String url = "http://api.example.com/users?name=Alice&age=25&city=NYC";
Map<String, String> params = parseQueryString(url);
// {name=Alice, age=25, city=NYC}
```

### JSON 简单解析（不推荐生产环境）

```java
// 简单的 JSON 字段提取（生产环境请用 Jackson/Gson）
public String extractJSONField(String json, String field) {
    String key = "\"" + field + "\":";
    int start = json.indexOf(key);
    if (start == -1) return null;
    
    start += key.length();
    
    // 跳过空白
    while (start < json.length() && Character.isWhitespace(json.charAt(start))) {
        start++;
    }
    
    // 判断值类型
    if (json.charAt(start) == '"') {  // 字符串值
        start++;
        int end = json.indexOf('"', start);
        return json.substring(start, end);
    } else {  // 数字或布尔值
        int end = start;
        while (end < json.length() && 
               !",}]".contains(String.valueOf(json.charAt(end)))) {
            end++;
        }
        return json.substring(start, end).trim();
    }
}

// 使用示例
String json = "{\"name\":\"Alice\",\"age\":25,\"active\":true}";
String name = extractJSONField(json, "name");  // "Alice"
String age = extractJSONField(json, "age");    // "25"
```

### 配置文件解析

```java
// .properties 格式解析
public Map<String, String> parseProperties(String content) {
    Map<String, String> props = new HashMap<>();
    String[] lines = content.split("\n");
    
    for (String line : lines) {
        line = line.trim();
        
        // 跳过注释和空行
        if (line.isEmpty() || line.startsWith("#")) {
            continue;
        }
        
        // 解析 key=value
        int equalsIndex = line.indexOf("=");
        if (equalsIndex > 0) {
            String key = line.substring(0, equalsIndex).trim();
            String value = line.substring(equalsIndex + 1).trim();
            props.put(key, value);
        }
    }
    
    return props;
}

// 使用示例
String config = """
    # Database Configuration
    db.host=localhost
    db.port=3306
    db.name=mydb
    """;
Map<String, String> props = parseProperties(config);
```

---

## 2. 文本处理和清洗

### 数据清洗

```java
// 移除特殊字符
public String cleanText(String text) {
    // 只保留字母、数字和空格
    return text.replaceAll("[^a-zA-Z0-9\\s]", "");
}

// 规范化空白
public String normalizeWhitespace(String text) {
    // 将多个空白字符替换为单个空格
    return text.replaceAll("\\s+", " ").trim();
}

// 移除 HTML 标签
public String stripHTML(String html) {
    return html.replaceAll("<[^>]*>", "");
}

// 提取数字
public String extractNumbers(String text) {
    return text.replaceAll("[^0-9]", "");
}

// 使用示例
String messy = "  Hello   \n World!  @#$  123  ";
String clean = normalizeWhitespace(cleanText(messy));
// "Hello World 123"
```

### 文本转换

```java
// 驼峰转下划线
public String camelToSnake(String camelCase) {
    return camelCase
        .replaceAll("([a-z])([A-Z])", "$1_$2")
        .toLowerCase();
}

// 下划线转驼峰
public String snakeToCamel(String snakeCase) {
    StringBuilder result = new StringBuilder();
    boolean capitalizeNext = false;
    
    for (char c : snakeCase.toCharArray()) {
        if (c == '_') {
            capitalizeNext = true;
        } else {
            if (capitalizeNext) {
                result.append(Character.toUpperCase(c));
                capitalizeNext = false;
            } else {
                result.append(c);
            }
        }
    }
    
    return result.toString();
}

// 使用示例
String camel = "userName";
String snake = camelToSnake(camel);  // "user_name"
String back = snakeToCamel(snake);   // "userName"
```

### 敏感信息脱敏

```java
// 手机号脱敏
public String maskPhone(String phone) {
    if (phone == null || phone.length() != 11) {
        return phone;
    }
    return phone.substring(0, 3) + "****" + phone.substring(7);
}

// 邮箱脱敏
public String maskEmail(String email) {
    int atIndex = email.indexOf("@");
    if (atIndex <= 1) return email;
    
    String username = email.substring(0, atIndex);
    String domain = email.substring(atIndex);
    
    int visibleLength = Math.min(2, username.length() - 1);
    String masked = username.substring(0, visibleLength) + 
                   "***" + 
                   username.substring(username.length() - 1);
    
    return masked + domain;
}

// 身份证脱敏
public String maskIDCard(String idCard) {
    if (idCard == null || idCard.length() < 8) {
        return idCard;
    }
    return idCard.substring(0, 4) + 
           "**********" + 
           idCard.substring(idCard.length() - 4);
}

// 使用示例
maskPhone("13812345678");        // "138****5678"
maskEmail("alice@example.com");  // "al***e@example.com"
maskIDCard("110101199001011234"); // "1101**********1234"
```

---

## 3. 路径处理

### 文件路径操作

```java
// 拼接路径
public String joinPath(String... parts) {
    return String.join("/", parts);
}

// 提取文件名
public String getFileName(String path) {
    int lastSlash = Math.max(path.lastIndexOf("/"), path.lastIndexOf("\\"));
    return lastSlash >= 0 ? path.substring(lastSlash + 1) : path;
}

// 提取文件扩展名
public String getFileExtension(String filename) {
    int lastDot = filename.lastIndexOf(".");
    return lastDot >= 0 ? filename.substring(lastDot + 1) : "";
}

// 提取文件名（不含扩展名）
public String getFileBaseName(String filename) {
    int lastDot = filename.lastIndexOf(".");
    int lastSlash = Math.max(filename.lastIndexOf("/"), 
                            filename.lastIndexOf("\\"));
    
    int start = lastSlash + 1;
    int end = lastDot > lastSlash ? lastDot : filename.length();
    
    return filename.substring(start, end);
}

// 使用示例
String path = "/home/user/documents/report.pdf";
String fileName = getFileName(path);        // "report.pdf"
String baseName = getFileBaseName(path);    // "report"
String extension = getFileExtension(path);  // "pdf"
```

### URL 处理

```java
// 提取协议
public String getProtocol(String url) {
    int colonIndex = url.indexOf(":");
    return colonIndex > 0 ? url.substring(0, colonIndex) : null;
}

// 提取域名
public String getDomain(String url) {
    int start = url.indexOf("://");
    if (start == -1) start = 0;
    else start += 3;
    
    int end = url.indexOf("/", start);
    if (end == -1) end = url.indexOf("?", start);
    if (end == -1) end = url.length();
    
    return url.substring(start, end);
}

// 提取路径
public String getPath(String url) {
    int start = url.indexOf("://");
    if (start != -1) {
        start = url.indexOf("/", start + 3);
    } else {
        start = url.indexOf("/");
    }
    
    if (start == -1) return "/";
    
    int end = url.indexOf("?", start);
    if (end == -1) end = url.length();
    
    return url.substring(start, end);
}

// 使用示例
String url = "https://example.com/api/users?id=123";
String protocol = getProtocol(url);  // "https"
String domain = getDomain(url);      // "example.com"
String path = getPath(url);          // "/api/users"
```

💡 **推荐**：实际项目中使用 `java.nio.file.Paths` 和 `java.net.URL`

---

## 4. 字符串校验

### 格式验证

```java
// 邮箱验证
public boolean isValidEmail(String email) {
    if (email == null || email.isEmpty()) return false;
    String regex = "^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$";
    return email.matches(regex);
}

// 手机号验证（中国）
public boolean isValidPhone(String phone) {
    if (phone == null) return false;
    // 1 开头，第二位 3-9，共 11 位
    return phone.matches("^1[3-9]\\d{9}$");
}

// 身份证验证（简单版）
public boolean isValidIDCard(String idCard) {
    if (idCard == null) return false;
    // 15 位或 18 位
    return idCard.matches("^(\\d{15}|\\d{17}[\\dXx])$");
}

// URL 验证
public boolean isValidURL(String url) {
    if (url == null) return false;
    return url.matches("^https?://[\\w.-]+(:\\d+)?(/.*)?$");
}

// IP 地址验证
public boolean isValidIP(String ip) {
    if (ip == null) return false;
    String[] parts = ip.split("\\.");
    if (parts.length != 4) return false;
    
    for (String part : parts) {
        try {
            int num = Integer.parseInt(part);
            if (num < 0 || num > 255) return false;
        } catch (NumberFormatException e) {
            return false;
        }
    }
    return true;
}
```

### 密码强度验证

```java
// 密码强度检查
public enum PasswordStrength {
    WEAK, MEDIUM, STRONG
}

public PasswordStrength checkPasswordStrength(String password) {
    if (password == null || password.length() < 6) {
        return PasswordStrength.WEAK;
    }
    
    int score = 0;
    
    // 长度加分
    if (password.length() >= 8) score++;
    if (password.length() >= 12) score++;
    
    // 包含小写字母
    if (password.matches(".*[a-z].*")) score++;
    
    // 包含大写字母
    if (password.matches(".*[A-Z].*")) score++;
    
    // 包含数字
    if (password.matches(".*\\d.*")) score++;
    
    // 包含特殊字符
    if (password.matches(".*[^a-zA-Z0-9].*")) score++;
    
    if (score <= 2) return PasswordStrength.WEAK;
    if (score <= 4) return PasswordStrength.MEDIUM;
    return PasswordStrength.STRONG;
}

// 密码要求验证
public boolean isStrongPassword(String password) {
    // 至少 8 位，包含大小写字母、数字和特殊字符
    return password != null &&
           password.length() >= 8 &&
           password.matches("^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@$!%*?&])[A-Za-z\\d@$!%*?&]{8,}$");
}
```

---

## 5. 模板字符串

### 简单模板替换

```java
// 基础模板
public String fillTemplate(String template, Map<String, String> values) {
    String result = template;
    for (Map.Entry<String, String> entry : values.entrySet()) {
        String placeholder = "{" + entry.getKey() + "}";
        result = result.replace(placeholder, entry.getValue());
    }
    return result;
}

// 使用示例
String template = "Hello, {name}! You are {age} years old.";
Map<String, String> values = new HashMap<>();
values.put("name", "Alice");
values.put("age", "25");
String message = fillTemplate(template, values);
// "Hello, Alice! You are 25 years old."
```

### 邮件模板

```java
// 邮件模板类
public class EmailTemplate {
    private String subject;
    private String body;
    
    public EmailTemplate(String subject, String body) {
        this.subject = subject;
        this.body = body;
    }
    
    public String fill(Map<String, String> values) {
        String filledBody = body;
        for (Map.Entry<String, String> entry : values.entrySet()) {
            String placeholder = "{{" + entry.getKey() + "}}";
            filledBody = filledBody.replace(placeholder, entry.getValue());
        }
        return filledBody;
    }
}

// 使用示例
String welcomeEmailTemplate = """
    Dear {{name}},
    
    Welcome to {{company}}!
    Your account has been created successfully.
    
    Username: {{username}}
    Temporary Password: {{tempPassword}}
    
    Best regards,
    The {{company}} Team
    """;

EmailTemplate template = new EmailTemplate(
    "Welcome to Our Service",
    welcomeEmailTemplate
);

Map<String, String> values = Map.of(
    "name", "Alice",
    "company", "TechCorp",
    "username", "alice123",
    "tempPassword", "Temp@123"
);

String email = template.fill(values);
```

### SQL 模板

```java
// SQL 查询构建器
public class SQLBuilder {
    public String buildSelect(String table, List<String> columns, 
                             Map<String, Object> conditions) {
        StringBuilder sql = new StringBuilder("SELECT ");
        
        // 列名
        sql.append(columns.isEmpty() ? "*" : String.join(", ", columns));
        sql.append(" FROM ").append(table);
        
        // WHERE 条件
        if (!conditions.isEmpty()) {
            sql.append(" WHERE ");
            List<String> whereClauses = new ArrayList<>();
            for (String key : conditions.keySet()) {
                whereClauses.add(key + " = ?");
            }
            sql.append(String.join(" AND ", whereClauses));
        }
        
        return sql.toString();
    }
}

// 使用示例
SQLBuilder builder = new SQLBuilder();
List<String> columns = Arrays.asList("id", "name", "email");
Map<String, Object> conditions = Map.of("status", "active", "age", 25);

String sql = builder.buildSelect("users", columns, conditions);
// "SELECT id, name, email FROM users WHERE status = ? AND age = ?"
```

---

## 6. 编码和加密

### Base64 编码

```java
// Base64 编码/解码
public String encodeBase64(String text) {
    return Base64.getEncoder().encodeToString(text.getBytes());
}

public String decodeBase64(String encoded) {
    byte[] decoded = Base64.getDecoder().decode(encoded);
    return new String(decoded);
}

// 使用示例
String original = "Hello World";
String encoded = encodeBase64(original);  // "SGVsbG8gV29ybGQ="
String decoded = decodeBase64(encoded);   // "Hello World"
```

### URL 编码

```java
// URL 编码/解码
public String encodeURL(String text) {
    try {
        return URLEncoder.encode(text, "UTF-8");
    } catch (UnsupportedEncodingException e) {
        throw new RuntimeException(e);
    }
}

public String decodeURL(String encoded) {
    try {
        return URLDecoder.decode(encoded, "UTF-8");
    } catch (UnsupportedEncodingException e) {
        throw new RuntimeException(e);
    }
}

// 使用示例
String text = "Hello World!";
String encoded = encodeURL(text);  // "Hello+World%21"
```

### MD5 / SHA 哈希

```java
// MD5 哈希
public String md5(String input) {
    try {
        MessageDigest md = MessageDigest.getInstance("MD5");
        byte[] hash = md.digest(input.getBytes());
        
        StringBuilder hex = new StringBuilder();
        for (byte b : hash) {
            hex.append(String.format("%02x", b));
        }
        return hex.toString();
    } catch (NoSuchAlgorithmException e) {
        throw new RuntimeException(e);
    }
}

// SHA-256 哈希
public String sha256(String input) {
    try {
        MessageDigest md = MessageDigest.getInstance("SHA-256");
        byte[] hash = md.digest(input.getBytes());
        
        StringBuilder hex = new StringBuilder();
        for (byte b : hash) {
            hex.append(String.format("%02x", b));
        }
        return hex.toString();
    } catch (NoSuchAlgorithmException e) {
        throw new RuntimeException(e);
    }
}
```

---

## 7. 日志处理

### 日志格式化

```java
// 日志构建器
public class LogBuilder {
    private final StringBuilder log = new StringBuilder();
    
    public LogBuilder timestamp() {
        log.append("[").append(LocalDateTime.now()).append("] ");
        return this;
    }
    
    public LogBuilder level(String level) {
        log.append("[").append(level).append("] ");
        return this;
    }
    
    public LogBuilder message(String message) {
        log.append(message);
        return this;
    }
    
    public LogBuilder keyValue(String key, Object value) {
        log.append(" ").append(key).append("=").append(value);
        return this;
    }
    
    public String build() {
        return log.toString();
    }
}

// 使用示例
String log = new LogBuilder()
    .timestamp()
    .level("INFO")
    .message("User login")
    .keyValue("userId", 123)
    .keyValue("ip", "192.168.1.1")
    .build();
// "[2026-01-23T10:30:00] [INFO] User login userId=123 ip=192.168.1.1"
```

### 日志解析

```java
// 解析访问日志
public class AccessLog {
    public String ip;
    public String method;
    public String path;
    public int statusCode;
    
    public static AccessLog parse(String line) {
        // 格式: 192.168.1.1 GET /api/users 200
        String[] parts = line.split("\\s+");
        
        AccessLog log = new AccessLog();
        log.ip = parts[0];
        log.method = parts[1];
        log.path = parts[2];
        log.statusCode = Integer.parseInt(parts[3]);
        
        return log;
    }
}
```

---

## 8. 数据序列化

### CSV 生成

```java
// CSV 生成器
public String generateCSV(List<User> users) {
    StringBuilder csv = new StringBuilder();
    csv.append("ID,Name,Email,Age\n");
    
    for (User user : users) {
        csv.append(user.getId()).append(",");
        csv.append(escapeCSV(user.getName())).append(",");
        csv.append(user.getEmail()).append(",");
        csv.append(user.getAge()).append("\n");
    }
    
    return csv.toString();
}

// CSV 字段转义
private String escapeCSV(String field) {
    if (field.contains(",") || field.contains("\"") || field.contains("\n")) {
        return "\"" + field.replace("\"", "\"\"") + "\"";
    }
    return field;
}
```

### 简单 XML 生成

```java
// XML 生成器（简单场景）
public String toXML(User user) {
    StringBuilder xml = new StringBuilder();
    xml.append("<user>");
    xml.append("<id>").append(user.getId()).append("</id>");
    xml.append("<name>").append(escapeXML(user.getName())).append("</name>");
    xml.append("<email>").append(user.getEmail()).append("</email>");
    xml.append("</user>");
    return xml.toString();
}

private String escapeXML(String text) {
    return text.replace("&", "&amp;")
              .replace("<", "&lt;")
              .replace(">", "&gt;")
              .replace("\"", "&quot;")
              .replace("'", "&apos;");
}
```

---

## 工具类汇总

```java
// 字符串工具类
public class StringUtils {
    
    // 判空（null 或空字符串）
    public static boolean isEmpty(String s) {
        return s == null || s.isEmpty();
    }
    
    // 判空（包括空白）
    public static boolean isBlank(String s) {
        return s == null || s.trim().isEmpty();
    }
    
    // 首字母大写
    public static String capitalize(String s) {
        if (isEmpty(s)) return s;
        return s.substring(0, 1).toUpperCase() + s.substring(1);
    }
    
    // 截断字符串
    public static String truncate(String s, int maxLength) {
        if (s == null || s.length() <= maxLength) return s;
        return s.substring(0, maxLength) + "...";
    }
    
    // 填充字符串
    public static String pad(String s, int length, char padChar, boolean left) {
        if (s.length() >= length) return s;
        
        int padLength = length - s.length();
        String padding = String.valueOf(padChar).repeat(padLength);
        
        return left ? padding + s : s + padding;
    }
}
```

---

## 相关笔记

- [[String常用方法大全]] - String API 详解
- [[String性能优化技巧]] - 性能优化建议
- [[StringBuilder与StringBuffer]] - 字符串拼接工具

## 练习项目

尝试实现以下小工具：

1. **日志分析器**：解析 Web 服务器访问日志
2. **配置解析器**：解析 .properties 或 .ini 文件
3. **模板引擎**：简单的文本模板替换系统
4. **数据验证器**：常见格式的验证工具
5. **文本转换器**：驼峰、下划线等命名转换

---

**上一篇**：[[String面试题精选]]  
**下一篇**：[[String性能优化技巧]]

#Java #String #实战 #应用场景
