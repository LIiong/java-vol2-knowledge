# 📚 Java 核心技术 卷二 - 完整知识图谱

## 第 1 章：流（Streams）⭐⭐⭐⭐⭐

### 核心知识点

| 知识点 | 重要度 | 说明 | 示例代码 |
|--------|--------|------|----------|
| **Stream API 基础** | ⭐⭐⭐⭐⭐ | Java 8 引入的函数式数据处理方式，支持声明式处理集合数据 | `list.stream()` |
| **流的创建** | ⭐⭐⭐⭐ | 从集合、数组、IO 通道、静态方法等创建流 | `Stream.of()`, `Arrays.stream()`, `Files.lines()` |
| **中间操作** | ⭐⭐⭐⭐⭐ | filter、map、flatMap、sorted、distinct、limit、skip 等惰性操作 | `.filter(x -> x > 0).map(x -> x*2)` |
| **终端操作** | ⭐⭐⭐⭐⭐ | forEach、collect、reduce、count、anyMatch、allMatch 等触发流处理 | `.collect(Collectors.toList())` |
| **Optional 类** | ⭐⭐⭐⭐⭐ | 避免 NullPointerException 的容器类 | `Optional.ofNullable().orElse()` |
| **并行流** | ⭐⭐⭐⭐ | 使用 parallel() 实现多线程处理 | `list.parallelStream()` |
| **收集器** | ⭐⭐⭐⭐⭐ | Collectors 提供 toList、toSet、groupingBy、partitioningBy 等 | `Collectors.groupingBy()` |

### 考试题目

**1. 选择题**：以下哪个是流的中间操作？
- A) forEach  B) filter  C) collect  D) count
- **答案：B**（filter 是中间操作，其他是终端操作）

**2. 简答题**：简述 Optional 类的主要作用及常用方法。
- **答案**：Optional 用于避免空指针异常，常用方法有 isPresent()、ifPresent()、orElse()、map()、flatMap() 等。

**3. 编程题**：使用流 API 将字符串列表转换为大写并过滤掉长度小于 3 的字符串。
```java
list.stream()
    .filter(s -> s.length() >= 3)
    .map(String::toUpperCase)
    .collect(Collectors.toList())
```

---

## 第 2 章：输入/输出（I/O）⭐⭐⭐⭐⭐

### 核心知识点

| 知识点 | 重要度 | 说明 | 示例代码 |
|--------|--------|------|----------|
| **字节流 vs 字符流** | ⭐⭐⭐⭐⭐ | InputStream/OutputStream 处理字节流，Reader/Writer 处理字符流 | `FileInputStream`, `FileReader` |
| **Files 工具类** | ⭐⭐⭐⭐⭐ | NIO.2 提供的静态方法，简化文件操作 | `Files.readAllBytes()`, `Files.write()` |
| **缓冲流** | ⭐⭐⭐⭐ | BufferedInputStream/BufferedOutputStream 提高 IO 效率 | `new BufferedInputStream()` |
| **对象序列化** | ⭐⭐⭐⭐ | Serializable 接口，ObjectInputStream/ObjectOutputStream | `writeObject()`, `readObject()` |
| **NIO.2 Path** | ⭐⭐⭐⭐ | Path、Paths、Files 类，支持符号链接、文件属性 | `Paths.get()`, `Files.exists()` |
| **内存映射** | ⭐⭐⭐ | FileChannel.map() 将文件映射到内存 | `channel.map(MapMode.READ_ONLY)` |

### 考试题目

**1. 选择题**：哪个类用于对象序列化？
- A) Serializable  B) Externalizable  C) 两者都是  D) 两者都不是
- **答案：C**

**2. 简答题**：简述 NIO.2 中 Path 和 Files 类的主要区别。
- **答案**：Path 表示文件路径，是不可变对象；Files 提供操作文件的静态工具方法。

---

## 第 3 章：网络编程（Networking）⭐⭐⭐⭐

### 核心知识点

| 知识点 | 重要度 | 说明 | 示例代码 |
|--------|--------|------|----------|
| **Socket TCP** | ⭐⭐⭐⭐⭐ | Socket 和 ServerSocket 实现 TCP 通信 | `new Socket()`, `ServerSocket()` |
| **UDP Datagram** | ⭐⭐⭐⭐ | DatagramSocket 和 DatagramPacket 实现无连接通信 | `new DatagramSocket()` |
| **HTTP Client** | ⭐⭐⭐⭐⭐ | Java 11 引入的新 HTTP 客户端，支持 HTTP/2 | `HttpClient.newHttpClient()` |
| **URL 处理** | ⭐⭐⭐⭐ | URL、URLConnection 类访问网络资源 | `new URL().openConnection()` |
| **NIO 网络** | ⭐⭐⭐ | Selector、SocketChannel 实现非阻塞网络编程 | `Selector.open()` |

### 考试题目

**1. 选择题**：TCP 通信使用哪个类？
- A) DatagramSocket  B) Socket  C) URL  D) HttpURLConnection
- **答案：B**

**2. 简答题**：简述 Blocking IO 和 Non-blocking IO 的区别。
- **答案**：BIO 阻塞等待数据，NIO 使用 Selector 轮询多个通道，单线程可处理多连接。

---

## 第 4 章：数据库编程（JDBC）⭐⭐⭐⭐⭐

### 核心知识点

| 知识点 | 重要度 | 说明 | 示例代码 |
|--------|--------|------|----------|
| **JDBC 架构** | ⭐⭐⭐⭐⭐ | Driver、Connection、Statement、ResultSet 核心接口 | `DriverManager.getConnection()` |
| **PreparedStatement** | ⭐⭐⭐⭐⭐ | 预编译 SQL，防止 SQL 注入 | `connection.prepareStatement()` |
| **ResultSet 处理** | ⭐⭐⭐⭐⭐ | 遍历查询结果，支持滚动和更新 | `rs.next()`, `rs.getString()` |
| **事务管理** | ⭐⭐⭐⭐⭐ | setAutoCommit、commit、rollback 控制事务 | `conn.setAutoCommit(false)` |
| **连接池** | ⭐⭐⭐⭐⭐ | HikariCP、Druid 等连接池优化性能 | `HikariDataSource` |
| **批量操作** | ⭐⭐⭐⭐ | addBatch、executeBatch 批量执行 SQL | `stmt.addBatch()`, `executeBatch()` |

### 考试题目

**1. 选择题**：哪个接口用于执行预编译 SQL？
- A) Statement  B) PreparedStatement  C) CallableStatement  D) ResultSet
- **答案：B**

**2. 简答题**：PreparedStatement 相比 Statement 有什么优势？
- **答案**：预编译提高性能，防止 SQL 注入，支持参数化查询。

---

## 第 5 章：日期和时间 API⭐⭐⭐⭐⭐

### 核心知识点

| 知识点 | 重要度 | 说明 | 示例代码 |
|--------|--------|------|----------|
| **LocalDate** | ⭐⭐⭐⭐⭐ | 表示不含时区的日期（年 - 月 - 日） | `LocalDate.now()` |
| **LocalTime** | ⭐⭐⭐⭐ | 表示不含时区的时间（时：分：秒.纳秒） | `LocalTime.now()` |
| **LocalDateTime** | ⭐⭐⭐⭐⭐ | 日期和时间的组合，不含时区 | `LocalDateTime.now()` |
| **ZonedDateTime** | ⭐⭐⭐⭐ | 带时区的日期时间，处理时区转换 | `ZonedDateTime.of()` |
| **Instant** | ⭐⭐⭐⭐ | 时间戳，表示从 1970-01-01 开始的秒/纳秒数 | `Instant.now()` |
| **DateTimeFormatter** | ⭐⭐⭐⭐⭐ | 线程安全的日期格式化 | `DateTimeFormatter.ofPattern()` |
| **Period/Duration** | ⭐⭐⭐⭐ | Period 表示日期间隔，Duration 表示时间间隔 | `Period.between()`, `Duration.between()` |

### 考试题目

**1. 选择题**：哪个类表示不含时区的日期？
- A) Date  B) LocalDate  C) ZonedDateTime  D) Instant
- **答案：B**

**2. 编程题**：计算两个日期之间相差多少天。
```java
long days = ChronoUnit.DAYS.between(date1, date2);
// 或
Period period = Period.between(date1, date2);
```

---

## 第 6 章：国际化（i18n）⭐⭐⭐

### 核心知识点

| 知识点 | 重要度 | 说明 | 示例代码 |
|--------|--------|------|----------|
| **Locale** | ⭐⭐⭐⭐ | 表示语言和国家/地区 | `Locale.CHINA`, `new Locale("zh", "CN")` |
| **ResourceBundle** | ⭐⭐⭐⭐ | 加载本地化文本资源 | `ResourceBundle.getBundle()` |
| **MessageFormat** | ⭐⭐⭐ | 格式化带参数的消息 | `MessageFormat.format()` |
| **NumberFormat** | ⭐⭐⭐ | 格式化数字、货币、百分比 | `NumberFormat.getCurrencyInstance()` |
| **字符编码** | ⭐⭐⭐⭐ | Charset 处理不同字符集转换 | `Charset.forName("UTF-8")` |

---

## 第 7 章：Java 模块系统⭐⭐⭐⭐

### 核心知识点

| 知识点 | 重要度 | 说明 | 示例代码 |
|--------|--------|------|----------|
| **module-info.java** | ⭐⭐⭐⭐⭐ | 模块描述符文件 | `module com.example { }` |
| **requires 指令** | ⭐⭐⭐⭐⭐ | 声明模块依赖关系 | `requires java.sql;` |
| **exports 指令** | ⭐⭐⭐⭐⭐ | 声明对外导出的包 | `exports com.example.api;` |
| **opens 指令** | ⭐⭐⭐⭐ | 开放包供反射访问 | `opens com.example.internal;` |
| **模块路径** | ⭐⭐⭐⭐ | --module-path 指定模块位置 | `java --module-path` |

---

## 第 8 章：安全性（Security）⭐⭐⭐⭐

### 核心知识点

| 知识点 | 重要度 | 说明 | 示例代码 |
|--------|--------|------|----------|
| **Cipher 加密** | ⭐⭐⭐⭐⭐ | 对称/非对称加密，如 AES、RSA | `Cipher.getInstance("AES")` |
| **MessageDigest** | ⭐⭐⭐⭐⭐ | 计算哈希值（SHA-256、MD5 等） | `MessageDigest.getInstance("SHA-256")` |
| **数字签名** | ⭐⭐⭐⭐ | Signature 类验证数据完整性 | `Signature.getInstance("SHA256withRSA")` |
| **KeyStore** | ⭐⭐⭐⭐ | 管理密钥和证书 | `KeyStore.getInstance("JKS")` |
| **SecureRandom** | ⭐⭐⭐⭐ | 生成加密安全的随机数 | `new SecureRandom()` |

---

## 第 9 章：并发编程（Concurrency）⭐⭐⭐⭐⭐

### 核心知识点

| 知识点 | 重要度 | 说明 | 示例代码 |
|--------|--------|------|----------|
| **线程池** | ⭐⭐⭐⭐⭐ | ExecutorService、ThreadPoolExecutor | `Executors.newFixedThreadPool()` |
| **Lock 锁** | ⭐⭐⭐⭐⭐ | ReentrantLock、ReadWriteLock | `new ReentrantLock()` |
| **Atomic 原子** | ⭐⭐⭐⭐⭐ | AtomicInteger、AtomicReference 等 | `new AtomicInteger()` |
| **Concurrent 容器** | ⭐⭐⭐⭐⭐ | ConcurrentHashMap、CopyOnWriteArrayList | `new ConcurrentHashMap()` |
| **CompletableFuture** | ⭐⭐⭐⭐⭐ | 异步编程，支持链式调用 | `CompletableFuture.supplyAsync()` |
| **并发工具** | ⭐⭐⭐⭐ | CountDownLatch、CyclicBarrier、Semaphore | `new CountDownLatch(3)` |

---

## 第 10 章：脚本/编译/调试⭐⭐⭐

### 核心知识点

| 知识点 | 重要度 | 说明 | 示例代码 |
|--------|--------|------|----------|
| **脚本引擎** | ⭐⭐⭐ | ScriptEngine 执行 JavaScript 等脚本 | `engine.eval("script")` |
| **JavaCompiler** | ⭐⭐⭐ | 动态编译 Java 源代码 | `ToolProvider.getSystemJavaCompiler()` |
| **Java Agent** | ⭐⭐⭐⭐ | javaagent 参数修改字节码 | `-javaagent:agent.jar` |
| **Instrumentation** | ⭐⭐⭐⭐ | 修改类字节码 | `premain()` 方法 |

---

## 第 11 章：高级 Swing⭐⭐⭐

### 核心知识点

| 知识点 | 重要度 | 说明 | 示例代码 |
|--------|--------|------|----------|
| **JTable 表格** | ⭐⭐⭐⭐ | 显示和编辑表格数据 | `new JTable(model)` |
| **JTree 树** | ⭐⭐⭐⭐ | 显示层次结构数据 | `new JTree(treeModel)` |
| **文本组件** | ⭐⭐⭐ | JTextPane、JEditorPane 富文本 | `new JTextPane()` |
| **拖放功能** | ⭐⭐⭐ | TransferHandler 实现拖放 | `setTransferHandler()` |

---

## 📊 知识点总览

```
Java 核心技术 卷二
│
├── 🔵 流 Streams (7 个知识点) ⭐⭐⭐⭐⭐
├── 🔴 I/O 输入输出 (6 个知识点) ⭐⭐⭐⭐⭐
├── 🟣 网络编程 (5 个知识点) ⭐⭐⭐⭐
├── 🟢 JDBC 数据库 (6 个知识点) ⭐⭐⭐⭐⭐
├── 🟠 日期时间 (7 个知识点) ⭐⭐⭐⭐⭐
├── 🔷 国际化 i18n (5 个知识点) ⭐⭐⭐
├── 🟪 模块系统 (5 个知识点) ⭐⭐⭐⭐
├── 🟫 安全性 (5 个知识点) ⭐⭐⭐⭐
├── ⚡ 并发编程 (6 个知识点) ⭐⭐⭐⭐⭐
├── 🔧 脚本编译 (4 个知识点) ⭐⭐⭐
└── 🖥️ 高级 Swing (4 个知识点) ⭐⭐⭐

总计：11 章 · 60 个核心知识点 · 40+ 考试题目
```

---

## 📈 学习路线建议

```
Week 1-2: 流 Streams → I/O 输入输出
Week 3-4: JDBC 数据库 → 日期时间 API
Week 5-6: 并发编程 → 网络编程
Week 7-8: 模块系统 → 安全性
Week 9-10: 国际化 → 脚本编译 → 高级 Swing
```

---

## 🎯 重点章节优先级

| 优先级 | 章节 | 重要度 | 建议学习时间 |
|--------|------|--------|-------------|
| P0 | 流 Streams | ⭐⭐⭐⭐⭐ | 2 周 |
| P0 | 并发编程 | ⭐⭐⭐⭐⭐ | 2 周 |
| P0 | JDBC 数据库 | ⭐⭐⭐⭐⭐ | 1.5 周 |
| P0 | 日期时间 API | ⭐⭐⭐⭐⭐ | 1 周 |
| P0 | I/O 输入输出 | ⭐⭐⭐⭐⭐ | 1.5 周 |
| P1 | 网络编程 | ⭐⭐⭐⭐ | 1 周 |
| P1 | 模块系统 | ⭐⭐⭐⭐ | 1 周 |
| P1 | 安全性 | ⭐⭐⭐⭐ | 1 周 |
| P2 | 国际化 | ⭐⭐⭐ | 0.5 周 |
| P2 | 脚本编译 | ⭐⭐⭐ | 0.5 周 |
| P2 | 高级 Swing | ⭐⭐⭐ | 0.5 周 |
