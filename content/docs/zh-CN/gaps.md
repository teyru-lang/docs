---
title: "还没有的东西"
description: "标准库之外、一个真实程序会撞到的整层能力：哪些在做、哪些没有，以及没有的那一层现在用什么替代。"
---

这一页回答一个问题：**拿 Teyru 写一个真的服务或工具，会在哪里停下来？**
它不列语言缺口的细节（那在[语言参考](/docs/language) §13），也不列单一 API 的
差异（在 §11 的包表）；它列的是**整层**——一层能力不存在时，不是少一个方法，
是那个工作得换做法。

每一列都写「现在有什么」，因为「没有 JDBC」不等于「不能连数据库」，它等于
「连数据库的那一段要自己写」。没有实测支撑的叙述不写在这里。

## 数据与互通

| 能力 | 现况 | 现在怎么做 |
|---|---|---|
| SQL 访问（JDBC、连接池、ORM、migration） | **子集**：`java.sql` 形状（`DriverManager`／`Connection`／`Statement`／`PreparedStatement`／`ResultSet`）接 SQLite，运行期以 `dlopen` 载入系统的 `libsqlite3.so.0`，不链接、不用头文件；载入不到（Windows 也走这条）就具名 `SQLException`。连接池（`lib/72` 的 `SimplePool`／`DataSource`）与 migration runner（`Migrator`）有；ORM-lite 有（`lib/82`：`@Table`／`@Id`／`@Column` 注解的 mapper，insert／update by id／delete by id／find by id／find all／`findWhere`（参数绑定，不拼接进 SQL），`createTable` 只发 `CREATE TABLE IF NOT EXISTS`），但无关联（no relations：无外键、join、集合、嵌套 entity，也无继承字段；一个整数 `@Id`，entity 需有无参构造器） | 直接用；Postgres／MySQL 或超出 ORM-lite 的映射得自己写（连接池与 migration 用 `SimplePool`／`Migrator`，皆只对 SQLite），或通过 `ProcessBuilder` 调用 `psql` |
| XML、YAML、TOML、CSV | **有**（`lib/56`–`lib/59`）：四个读写器，各自拒绝未实现的构造，XML 的 `DOCTYPE` 是防 XXE 的具名拒绝 | 直接用；规范在[语言参考](/docs/language) §11 |
| 子进程 | **有**：`ProcessBuilder`／`Process`，三个流、目录、环境、退出码 | 直接用；没有 shell 介入，要 shell 就写 `sh -c` |

## 密码学

| 能力 | 现况 |
|---|---|
| 杂凑 | **有**：MD5、SHA-1／224／256／384／512 与 SHA3-224／256／384／512（`lib/75`，纯 Teyru 的 Keccak-f[1600] sponge）。SHAKE128／SHAKE256 是具名拒绝（`MessageDigest` 承诺固定长度，SHAKE 输出无固定长度；OpenJDK 21 对这两个名字同样回 `NoSuchAlgorithmException`） |
| 对称加密 | **有**：AES-128／192／256 于 ECB／CBC／CTR／GCM，PKCS#5 填充，GCM 的 tag 先验证才回明文 |
| 非对称 | **有**：RSA PKCS#1 v1.5 的**验证与签名产生**（`Signature`，私钥运算走 CRT）与 `Cipher` 的双向运算；不做密钥生成，密钥由 DER 读入 |
| HMAC、CSPRNG | **有**：`Mac`（六种 Hmac*）、`SecureRandom`（`getrandom`／`/dev/urandom`／`BCryptGenRandom`，没有来源时抛异常而不是回零） |
| X.509 凭证解析、`KeyStore` | **解析、验证、简单链检查与 JKS／PKCS12 `KeyStore` 有**：`CertificateFactory`／`X509Certificate`（`lib/64`）只解析 RSA 证书；`verify` 只做 SHA256withRSA（其他签名 OID 具名拒绝）；`validateChain` 是简单链检查（每环由下一环签名、末环自签名且为调用者的信任锚、每环在有效窗内），不是 `CertPathBuilder` 或 PKIX validator（无证书池路径构建、无撤销、无名称约束）。JKS 读写（`lib/71`，与 keytool 互通）；PKCS12 读写有（`lib/76`：读现代 PBES2／PBKDF2 与旧式 PKCS#12 PBE，写入只出现代形式——PBKDF2-HMAC-SHA256＋AES-256-CBC＋SHA-256 MAC，OpenJDK 21 读得回来）。TLS 本身仍整包交给 OpenSSL |

## 网络

| 能力 | 现况 |
|---|---|
| 同步 socket、TLS、HTTP/1.1 客户端与服务器、WebSocket | **有** |
| 非阻塞 I/O 与 `Selector` | **有**（`java.nio` 的 heap `ByteBuffer`、三个 channel、`poll`／`WSAPoll` 的 selector） |
| HTTP/2、HTTP/3、SSE | HTTP/2 **有**（`lib/73`：多路复用客户端——`openStream` 不等答案即开新流、reader 线程解多路；服务器每流一线程跑 handler，可乱序回答；h2c prior-knowledge 与 TLS ALPN `h2`；双向 trailers；流控会补窗——每个 DATA 被消费后以 `WINDOW_UPDATE` 还回 stream 与 connection 的窗，发送端等 peer 的 `WINDOW_UPDATE`，窗在发送超时内不打开回 `Http2FlowControlException`；限制是 body 两边皆整包缓冲在内存（无流式 body API）、`PUSH_PROMISE` 两边皆具名拒绝）；HTTP/3 **有**（`lib/74`：framing 与 QPACK over QUIC，transport 是 dlopen 的 ngtcp2，载入不到具名拒绝；ngtcp2 1.16 与 1.22 皆支持；session resumption、0-RTT 与 client migration 已接线（被拒的 early data 本层不重送，factory 抛 `Http3TransportException`，调用者需在新连接重试；服务器不发 `NEW_TOKEN`，首连接先 Retry）；限制是 client 证书不起作用、peer 仅在给了 trust 证书路径时验证，不给就不验证（loopback 测试形状））；SSE **客户端与服务器有**（`EventSource` 与 `SseServer`／`SseServerConnection`，`lib/65`：客户端逐事件增量解析、`retry:` 已解析并携带但无自动重连（重连是调用者的循环）；服务器一次 `accept()` 一条连接，由调用 `send` 的线程写出，要并发流就由调用者每连接自起线程 `accept`） | HTTP/1.1 的 keep-alive、chunked 与 gzip 有；SSE 服务器直接用 `SseServer` |
| 非同步 channel、`FileChannel`、`Charset` | 非同步 channel **有**（`lib/70`：handler 在 pool 线程上跑）；`FileChannel` **有**（定位读写、`transferTo`；POSIX 上有真实 advisory locking——`flock` 的 `LOCK_EX`／`LOCK_SH` 整文件锁（flock 无字节范围，`position`／`size` 只记在 `FileLock` 对象上）、`tryLock` 被他进程占用时回 null、`lock()` 等待、同进程对同文件再锁抛 `OverlappingFileLockException`；Windows 无 flock 两者皆具名 `IOException` 拒绝）；`Charset` **有**（`java.nio.charset`，六种标准编码，`lib/63`） | 直接用前两者；非同步文件 I/O 自己用 `Thread` 包 `FileChannel` |
| 线程池与同步器 | **有**：`Executors`、`CountDownLatch`、`Semaphore`、`CyclicBarrier`、`ReentrantLock`、`ReentrantReadWriteLock`、`Exchanger`、`Phaser`、`CompletionService`、`TimeUnit`、`ThreadFactory`、`CompletableFuture`（链、`allOf`／`anyOf`、`exceptionally`／`handle`、`orTimeout`／`completeOnTimeout`）、`Atomic*`、`AtomicIntegerFieldUpdater`／`AtomicLongFieldUpdater`／`AtomicReferenceFieldUpdater`、`ConcurrentHashMap`、`ForkJoinPool`／`ForkJoinTask`／`RecursiveTask`／`RecursiveAction`（per-worker deque：拥有者取尾、窃取取头，join 会帮忙跑队列）；`parallelStream()`／`parallel()` 只有 `forEach`、`count`、`reduce`、`collect`、`toList` 五个终端操作走 common pool（`lib/22`、`t357`），`forEachOrdered` 保持顺序，无界来源的 parallel 终端操作抛 `IllegalStateException` |

## 文字、数据与地区

| 能力 | 现况 |
|---|---|
| 正则表达式 | **有**：环视、反向引用、具名组、占有量词、原子组、旗标、`\p{...}`；`\h`／`\H`／`\v`／`\V`、具名子集以外的 `\p{...}`（含区块）是具名拒绝 |
| JSON | **有**：树状 API、Gson 形状的绑定、串流的 `JsonReader`／`JsonWriter` |
| 地区化 | **有**：`Locale` 带着 47 个 locale 的数字、百分比、货币、日期 pattern、名称、纪元与数字系统（全部读自 OpenJDK 21，`t335_locale_table` 逐行对照）；**唯一的刻意差异**是不输出 bidi 控制字符（U+061C／U+200E／U+200F）。`ResourceBundle` **有子集**（`lib/77`：只载 `.properties` 文件、从工作目录找（非 classpath）、无 compiled class bundle、无 `ResourceBundleControl`，候选链为请求 locale→默认 locale→root）；`Collator` **有子集**（`lib/79`：四个强度，root 规则套用所有 locale，折叠表涵盖 Latin-1 与 Latin Extended-A，表外代码顺序比较，无 de 电话簿序、拼音序等 exotic tailoring）；`BreakIterator` **有子集**（`lib/80`：简化 UAX #29 的字符／词／句子边界，locale 参数接受但不用（root 规则）、不查字典、无 `getLineInstance`、Hangul jamo 不保持成段） |
| Base64 | **有**：基本、URL-safe、MIME 三种编码与解码 |
| 日期时间 | **有**：`Instant`、`LocalDate` 家族、`ZoneId`（读主机 tzdata）；`java.util.Date`／`Calendar`／`GregorianCalendar` **有子集**（`lib/78`：always proleptic Gregorian（无 Buddhist／Japanese calendar、无 1582 cutover，`getGregorianChange` 抛 `UnsupportedOperationException`）、美式周字段（周日为首、`minimalDaysInFirstWeek` 1）、lenient 默认 true 且可关；`clear()`／`clear(int)`／`roll(int, int)` 抛 `UnsupportedOperationException`，`getMinimum`／`getMaximum` 系列未有，`Date.parse`／`toGMTString`／`toLocaleString` 未有；`TimeZone` 是 Date／Calendar 需要的子集） |

## 工具与可观测性

| 能力 | 现况 |
|---|---|
| 测试 | **有**：`teyru test`，见[测试规范](/docs/testing) |
| 日志 | **有**：`java.util.logging` 形状（等级、handler、formatter、JSON 格式） |
| 堆栈追踪 | **有（有限）**：`Throwable.getStackTrace()`／`printStackTrace()` 在 throw 时捕获地址，第一次读时以 ELF symtab 解出类名与方法名（test `t351`）；`-g` 构建有真实行号（DWARF、`#line` 已发出），非 `-g` 没有行号 | 直接用；要行号只能靠 `-g` 的 DWARF 喂给外部工具 |
| 指标、trace、profiler | **Profiler 有子集**：`Profiler`（`lib/83`，SIGPROF／setitimer 采样，默认 5 ms；`TEYRU_PROFILE=1` 或数字（微秒）于启动时启动、结束时印到 stderr；`start()`／`stop()`／`dump()` 回 top self frames 与 top caller frames 报告；无 ELF symtab 的平台 sampler 不可用（`start` 后 `isRunning()` 仍 false 由报告说明））。指标与 trace 仍未内建；`-g` 的 DWARF 让 `perf` 之类的外部工具看得到源代码行 |
| 套件生态 | **有**：`teyru.mod` 与 `teyru get`（见[模块](/docs/modules)），取用靠 import path |

## 刻意不做

以下不是待办，是产品契约的取舍，都保留在本页：

- **Java 序列化（`Serializable`／`ObjectStream`）刻意不做**：那是把 JVM 的类描述写进字节，与原生可执行文件的模型不相容；替代是自己的格式（JSON 绑定已经有）或 `DataOutputStream` 的明确格式。
- **JAR、JDK 类库、JNI 具名拒绝**：这是产品契约的取舍（没有 JVM），不是待办；原生互通用 C 的 `native` 方法，见[原生互通](/docs/native)。
- **中央套件索引刻意不做**：没有一个公开的中央索引站，取用靠 import path。
- **darwin/* 从未运行**：只到「编译并链接」——这里没有 macOS，**没有任何一行程序在它上面跑过**。这是本页唯一「不知道」而不是「没有」的一格。
- **stripped 与非 Linux 平台的堆栈追踪刻意不做**：stripped binary 与非 Linux 平台 trace 为空，不伪造。
- **闰秒刻意不做，与 Java 一致**：不建模 leap seconds。

## 平台

| 目标 | 现况 |
|---|---|
| linux/amd64 | **完整**：整套测试 |
| linux/arm64 | **在 qemu 下有整套的结果**（2026-09-17 量的 250 项，0 不符；HEAD 现为 375 支程序） |
| windows/amd64 | **交叉编译并在 Wine 下跑**（2026-10-20 量的 318 支，0 不符；HEAD 现为 375 支程序）；碰 TLS 的程序是具名拒绝（mingw-w64 没有 OpenSSL） |
