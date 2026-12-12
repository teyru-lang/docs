---
title: "版本与变更"
description: "Teyru 的版本：0.6.0 是标准库的广度（加密、HTTP/2 与 HTTP/3、并发、文本与 locale）；0.5.x 是工具链（fmt／lsp／test、缓存与并行构建、虚拟线程）；0.4.0 是正确性版本。"
---

## 0.6.2：标准库与原生运行时修复

- `ByteBuffer.wrap` 共享源数组。写入空间不足时不再留下部分数据。浮点数组排序、搜索与相等比较能区分正负零，并正确处理 `NaN`。
- 修复 `Stream.concat` 的关闭顺序、浮点流的求和误差，以及 `JsonArray.addAll` 添加自身时无法结束的问题。
- 修复嵌套泛型调用的类型推断，以及 LLVM 后端的 Lambda 对象继承。回归用例见 `tests/programs/t376` 至 `t384` 和 `tests/java-compat`。
- 针对可证明不变的整数循环、纯递归与字符串长度计算减少重复工作。`scripts/bench.sh` 的短程序数字包含启动时间，不能当作稳态吞吐量。

## 0.6.1：性能与修复

- **框架地图减负**：leaf 与 factory 函数整段不建 frame map、caller-rooted 函数只靠调用者的
  字、copy 暂存与 stack-object 指针不再登记；`bench_oop` 长跑 3.07s → 0.28s（本机低于 Java），
  `bench_loop` 回到与 Java 平手。有界内层循环（≤4096 次、计数器宽度容得下时）可在外层循环内
  省略安全点检查；连锁到 native-delegating 构造器一律编译期拒绝（`TY-TYP-0123`）。
- **GC 与分配**：block-start 图改需求构建，收集暂停总和降约 5–7 倍；mark stack 与 profiler
  ring 改首次使用才分配。static-root 注册行由同一 fixpoint 剪掉（hello 执行文件 `-O2` 在
  2026-12-11 量测是 101,656 字节）。
- **字符串与反射**：concat 链一次分配，`bench_string` 长跑反超 Java；反射 invoke 不再每调用付
  setjmp（`ty_throw` 上的包装链），autobox 走 runtime 直盒，`bench_invoke` 长跑（墙钟）
  17.61s → 2.61s（同机 Java 2.04s）。
- **修复**：ngtcp2 1.16 与 1.22 同一绑定可跑（callbacks 只传双方都懂的 V2 前缀）；Windows
  交叉构建 0/375 → 360/375（`TYPLAT_WANT_SOCKETS`、EWOULDBLOCK／EINPROGRESS 映射）；
  虚拟线程上的 invoke 包装恢复；SQL 被动 getter 在关闭后正确报错。

## 0.6.0：标准库的广度

`0.5.x` 补齐工具链；`0.6.0` 补的是**一个真实程序会碰到的标准库表面**：加密与
证书、HTTP/2 与 HTTP/3、并发工具、文本与 locale 数据，以及底层运行时与性能。范围是
`v0.5.6..HEAD` 的 67 个提交；每一项都尽量落在 JDK 的形状上，做不到的具名拒绝，而不是
默默做别的事。

- **语言与标准库**：`java.nio.charset` 六种标准编码（靠 delegating native 构造子，
  链到一个这种构造子现在具名拒绝，`TY-TYP-0123`）、字段隐藏改成
  `(declaringClass, name)` 身份贯穿两个后端、进程生成（`ProcessBuilder`，无 shell、
  三条管道、环境与超时）、`java.nio` 的 `ByteBuffer` 与 `Selector`（非阻塞读取没数据时
  回 `0`）、Base64 解码（strict、URL-safe 与 MIME 形状）、CSV／TOML／XML／YAML 读写
  （XML 的 DOCTYPE 具名拒绝，是 XXE 的防线）、`ResourceBundle`、`Date`／`Calendar`、
  `Collator`、`BreakIterator`，以及 SQLite JDBC 子集上的 ORM-lite。
- **加密**：`SecureRandom`（系统 CSPRNG）与 `Mac`（HMAC）；AES 在纯 Teyru 里实现，
  不链接 OpenSSL；RSA 签名（PKCS#1 v1.5）与验证对 JDK 字节一致；X.509 解析、
  `verify()` 与 `validateChain()`；`KeyStore` 可读写 JKS（与 keytool 互通），PKCS12
  读写含 PBES2／PBKDF2、旧 PKCS#12 KDF 与 HMAC MAC 验证；SHA-3 四种摘要（SHAKE 与
  JDK 一样具名拒绝）。会话 id 改用 `SecureRandom`，不再是 48 位时钟种子的 LCG。
- **网络**：HTTP/2 从顺序子集长成多路复用、流控窗口补给与 trailers，含 HPACK
  定容、stream-id 校验与 GOAWAY；HTTP/3 经 ngtcp2 的 dlopen binding 跑在 QUIC 上
  （ALPN `h3`、0-RTT 早期数据与 session ticket、连接迁移、对端缓冲的硬上限），同一份
  binding 同时服务 ngtcp2 1.16 与 1.22；缺少库时具名拒绝。SSE 补上服务器端。
- **并发**：`CompletableFuture` 补齐组合端（`whenComplete`、`thenCombine`、either 形状、
  `orTimeout`／`completeOnTimeout`）、`Phaser`、`ExecutorCompletionService`、
  `ReentrantReadWriteLock`、`Exchanger`、三种字段更新器、`TimeUnit` 与 `ThreadFactory`、
  异步通道、`ForkJoinPool` 与并行流终端；线程面补上 `Thread.State`、优先级、
  `holdsLock`、`onSpinWait`、未捕获异常处理器与 `join(long)`。
- **文本与 locale**：regex 补齐 Java 表面——lookaround、backreference、命名组、
  possessive 量词、atomic 组、行内与范围 flag、`\p{...}` 与 `&&` 交集（其余具名拒绝）；
  locale 数据改从 OpenJDK 21 读出，47 个 locale 的数字／日期／时间格式、货币、minus、
  AM/PM、era 与数字系统都照数据走，含立陶宛语大小写规则。
- **运行时与性能**：`Throwable` 栈追踪可解析 ELF symtab，`-g` 构建下还有 DWARF
  `.debug_line` 给出文件名与行号；SIGPROF 采样 profiler（5 ms、无分配无锁）；JDBC 经
  dlopen 加载 SQLite、不链接也不需要头文件。性能面：GC 的 block-start 图改成需求构建
  （暂停总时约降五倍）、大分配延迟取得、frame copy temp 不再各自注册、prune 可达性
  改为按 slot 索引（`bench_loop` 长跑 1.80 → 1.15 s、`emit webapp` 产出少 43%）。
- **Windows**：QUIC 翻译单元补上 `TYPLAT_WANT_SOCKETS`，windows/amd64 交叉编译从
  0/375 变成 360/375（其余是具名 TLS 拒绝）；mingw 的 `EAGAIN`／`EWOULDBLOCK` 与
  `EINPROGRESS` 数字差异改为映射，`t324_nio` 在 Wine 下通过。

---

## 0.5.x：工具链

`0.4.x` 处理的是「与 Java 一致」；`0.5.x` 处理的是**一致之后你能拿它做什么**：格式化它、
问它符号在哪、用语言本身写测试、对着 `.teyru` 的行号调试、以及写线程。它同时拿掉两个让
构建变慢的东西——每个程序都重编一次标准库，以及一个 C 编译器进程编完整个编译单元。

- **`teyru fmt`**（幂等、保留注释）、**`teyru lsp`**（`TY-*` 诊断与定义跳转）、
  **`teyru test`**（`@Test`／`@BeforeEach`／`teyru.test` 的 `Assert`），以及 `-g`
  产生的 DWARF 指回 `.teyru` 的行。
- **构建**：标准库以（目标、优化级别、后端、C 编译器）为键缓存，键含编译器可执行文件自己的
  哈希；编译单元按 CPU 数并行；反射元数据只为反射到得了的类发出（用到反射的程序
  `-O2` 从约 9.7 MB 降到约 1.6 MB，没用的不变）。
- **线程**：虚拟线程（`ucontext` 上的 M:N，10,000 条各睡 50 ms 是 0.11–0.12 s／
  约 94 MB，平台线程是 0.24–0.25 s／约 156 MB）、`interrupt`、daemon、`ThreadLocal`。
- **语言与库**：`sealed` 的 `permits` 会验证、程序自己代码的受检异常会检查、
  反射的每元素数组类与一层泛型签名、拼接链一次分配（`bench_string` 长跑 0.750 → 0.524 s）、
  JDK 的三条异常消息与两个装箱构造子。

**0.5.0 到 0.5.2 都是坏的 release，没有附可执行文件**，原因都写在各自的 release 页上：
0.5.0 的 run 在 `apt-get update` 就失败（镜像网络，还没跑到测试）；0.5.1 的 `make ci`
失败在一个**测试对宿主布局的依赖**（`t188` 向宿主要 `Europe/Kiev`，而 Ubuntu 24.04 把
backward 兼容链接拆到 `tzdata-legacy`）、九支 Java 打印后被 javac 拒绝但没有 allow 条目、
以及 `t317` 在 4 核 runner 上超时；0.5.2 的 gcc 腿超时，根因是**生成器每个语句都释放整个
框架的临时变量**（O(语句 × 临时)：`t115_math` 的 `main` 有 464 个语句、1,299 个临时，
于是 504,771 次死存储、512,615 行 C）。三者都修了；`t115_math` 的 C 从 512,615 行降到
7,783 行，gcc 腿从「25 分钟后超时」变成 908 秒跑完。
**0.5.3 与 0.5.4 也没有附可执行文件**，而且原因不在产品：`release.yml` 把每道关卡塞进
**同一个 job**，0.5.3 跑完 `make ci`（两个 C 编译器）、`java-compat` 与 JDK 差分之后，
在 back-end matrix 的第 69 分钟被 SIGTERM——那个 job 的时钟已经用了 2 小时 19 分，最后
一道检查只剩剩下的时间。现在拆成五个 job：`gate`、`java-compat`、`matrix`（**六个 cell
各一个 job，并行跑**）、`matrix-report`（合并六份记录后回答整张矩阵）、`publish`（全部
通过才附可执行文件）。**任一关卡失败仍然没有 binaries**，这条性质没变。

矩阵因此第一次真的跑完，而它一跑完就抓到**四个 LLVM 后端的缺陷**，全都不是「后端比较差」
而是错：`llvm_meta.go` 与 `llvm.go` 手写的成员表布局比 `tyrt.h` 声明的结构**窄 8～16
字节**（`tyfield` 72 对 80、`tymethod` 96 对 112、`tyclass` 192 对 208），而运行时是用
**C 的 `sizeof`** 跨步数组，所以第 1 笔之后都读到邻居的中间——`t147`／`t305` 得到
`NoSuchFieldException`（字段明明在）、`t301` 把邻居的 `name` 当成 `tysig*` 而 SIGSEGV、
`t222` 长年那条「LLVM crash，exit 139」是同一个 bug；另外 `t300` 让**编译器**panic（反射
扫描用一个输出 unit 为 nil 的 emitter，注册 array class 时写了进去），而泛型签名读取
（`Field.getGenericType` 等）原本回 `Class` 而非 `ParameterizedType`，现在改成具名拒绝。
本地合并后的完整矩阵：**318 支 × 6 格，317 一致、1 支既有账目**（`t245`）。

**0.5.6 是第一个关卡全绿、附上可执行文件的 release。** 九个 job 全过：`gate`（`make ci`
在 clang 与 gcc 两个编译器下、`make cache`、`make notices`）、`java-compat`、六个 matrix
cell、`matrix-report`，最后 `publish` 才建出 linux/amd64、linux/arm64、darwin/amd64、
darwin/arm64、windows/amd64、windows/arm64 六个可执行文件。**「已发布」仍然不等于
「已验证」**——这一段之所以可以这样写，是因为有一份 `completed/success` 的 run 与六个附件，
不是因为 tag 存在。（`0.5.5` 差一支程序：`t209_websocket_frames` 在 `O2-gcc` 印出
`closed=1` 而其他五格是 `closed=2`。那是测试的竞态——它拿「新连接的 HTTP 应答」当前一条
WebSocket 连接 `onClose` 的屏障，而 `onClose` 由服务线程交付、应答来自另一个，两者没有顺序。
改成等那个计数。）

---

## 0.4.0：正确性

这一页描述 **0.4.0**：这个项目第一个以「正确性」为主题的版本。它处理的是外部审查与实测
找出的一批问题（计划的 W1–W12），不是速度——速度是下一个阶段的事。

这一页在 0.4.0 发布前写成，所以每一项都标了状态：**已合入 main** 的项目就是读者现在装得到的
行为；其余附上 PR 或工作项。**还没收尾的只有 §3 与 §5 明列的那几项。**

**这一版的关卡第一次真的跑起来。** `.github/workflows/release.yml` 是**发布用**的工作流程，
只在有 release 发布时运行（push／PR 那条 `ci.yml` 是后来才加的），而 0.4.0 是**第一次**有
release 让它跑：它在 tag 上构建、跑整套测试、
把可执行文件附到 release 上，并依次调用六个检查——`make build`、`make ci`、`make java-compat`、
`make jdk-diff`、`make backend-matrix`、`make notices`。这一页引用的数字就是那些指令在同一个 tag
上的输出，每一行都注明它是怎么量的。

**同一串检查在 `3cd9c70`（v0.4.0 的 tag）上先由人跑过一次，四条腿全绿**——说「人跑过」而不是
「CI 通过了」，因为工作流程是 tag 之后才跑的，而且它的首跑还在进行中。四行照抄 `make ci` 自己的
输出，不改数字：`notices` 与树一致、默认编译器那一条 `ok 801.427s`、**gcc 那一条 `ok 931.287s`**、
**JDK differential `PASS`（`ok 284.091s`）**，整体 `EXIT=0`。

**但这四行是「手跑绿」，不是「工作流绿」——这一版两者不是同一件事。** 工作流程在同一棵树
`3cd9c70` 上的**首跑失败**在两支时区测试（`TestPrograms/t189_timezone_lookup`、
`t190_timezone_tzif`）：**负 DST** 的时区（`Europe/Dublin` 的标准时间是 +01、冬天是 GMT 而
`isdst=1`；`Africa/Casablanca` 同理）在这台机器上绿、在 runner 较新的**宿主 tzdata** 上红——
差别不在代码，而在宿主 **tzdata 的构建布局**：vanguard（本机）与 rearguard（Debian／Ubuntu）
对爱尔兰给出**相同的 offset 与缩写、相反的 `isdst`**，所以**错的是测试，不是读取程序**——没有
任何一个固定的期望值能同时满足两种布局。修法是让测试自己带数据（`t189`／`t190`），
`lib/46_timezone.teyru` **一行未改**；这件事走 `v0.4.1`，而它的说明会写成「**套件以前会因为
机器的 tzdata 布局而过或不过**」，不是「修好了一个时区缺陷」。

---

## 1. 改了什么

### 测试基础设施与 JDK 差分（W1、W2，已合入 main）

- **JDK 差分测试**：`teyru emit-java` 把 Teyru 的 AST 打印成等价的 Java（补分号、`for` 头
  换回分号、`val` 换成 `final var`、`java.*` 与标准库对照），翻译不了的 Teyru 专属特性
  以 `TY-INT-0102` 具名拒绝并说明原因。设了 `TEYRU_JDK=<JDK 21>` 时 `go test` 会编译并执行
  那些程序、比对 stdout 与结束状态；期望值是**真的 JDK 跑出来的**，不是手写的。
- **已知失败清单**：`tests/known-failures.txt` 一行一个 `<案例> <工作项> <原因>`；列出的案例
  失败不算失败，**列出却通过**才会让整次跑失败，所以条目不会活得比它描述的 bug 久。
  与 JDK 的差异另外由 `tests/jdk-diff-allow.txt` 决定接受，平台差异由 `.skip` 文件决定。
- **两个诊断开关**：`TEYRU_GC_STRESS=N`（每 N 次分配强制收集一次）、`TEYRU_GCTRACE=1`
  （每次收集打印触发原因、停顿时间与前后堆大小）。
- **`make ci`／`make jdk-diff`／`make notices`**：一次 CI job 会跑的东西，在这里由人跑；发布用
  的 workflow（`.github/workflows/release.yml`）在发布 release 时调用它们（push／PR 上的
  `.github/workflows/ci.yml` 是后来才加的）。
- **一条流程规则，因为它真的发生过**：测试比它要验的代码先推上 main，会让整道关卡在一个
  小时后变红（`t196_string_bytes` 与 `t180_http_gzip` 就是这样）。规则现在写在测试仓库的
  `README.md`：先推的测试必须在同一个提交里带一条 `known-failures.txt` 条目，代码到了再把
  条目删掉。

### HTTP 服务器加固（W3，已合入 main）

一台服务器现在是「一条线程 accept、一串 cached 工作线程回应」，并发有三个上限（工作线程
64、等待队列 100、WebSocket 会话 256），超过的连接得到 503 而不是把服务器拖住。请求行、
头、头个数与请求体都有上限（414／431／413），超时是**总时长**而不是单次读取；解析器对
RFC 9112 的不一致（`Content-Length` 与 `Transfer-Encoding` 同时出现、多个不一致的长度、
obs-fold、冒号前空白、非十六进制的 chunk……）一律拒绝并关闭连接；WebSocket 的协议上限是
1002／1007／1009／1001。全部十三个配置键——十二个 `server.teyru.*`，加上 Spring Boot
自己的 `server.max-http-request-header-size`——与默认值见
[docs/framework.md](/zh-CN/docs/framework) 的〈并发模型〉与〈客户端的限制〉。

证据是那两个外部重现脚本在修好之后得到的相反结果：慢速客户端（一条连接每 4 秒送 1 个字节）
连着时，另一个客户端连续 5 次请求全部 `200`（修正前 5 次全部超时）；一个
`Content-Length: 1000000000` 的请求让 RSS 增长 **36 kB**（修正前 983 MB）。测试是
`t220`（字节请求体）、`t221`（上限与严格性）、`t222`（解析器 fuzz）、`t223`（慢速客户端与
100 个并发客户端）、`t224`（WebSocket 关闭码）、`t225`（`serve()`／`close()`）。

**这一版不宣称两件事。** 服务器的每一个等待都以 **250 毫秒**为上限，所以「没有任何服务线程
会阻塞超过 250 毫秒」是被证明的（`t223`）；「一条阻塞在 `recv()` 的线程不会拖住停止世界
收集」是运行时的性质（`internal/runtime/src`），文件把它写成上限而不是修好的性质。而计划里
「64 条空闲 keep-alive 连接不影响停顿时间」那一条验收没有测量支撑（它需要 `TEYRU_GCTRACE`
的数据），所以这一页不引用它。

### 递归过深是 `StackOverflowError`，不是进程死亡（W4，已合入 main）

每个生成的函数开头拿自己的框架地址跟线程的 `ty_stack_limit`（栈底加 256 KB）比一次，低于
就抛出该线程预先分配的 `StackOverflowError`——可拦截，线程与进程继续跑；原生代码真的把栈
写坏时由 `sigaltstack` 上的 SIGSEGV 处理器打印消息后 `abort()`（不做 longjmp）。在服务器里，
处理函数的深递归是那一个请求得到 500，服务器继续服务下一个。代价是量到的：每个函数多一次
检查，`bench_fib` 长跑因此回退约 32%（owner 已裁决接受）。

### 字符串与 Unicode（W5，**已合入 main**）

**字符串的索引语义现在是 Java 的。** `length`／`charAt`／`substring`／`indexOf`／`compareTo`／
`hashCode`、`codePoint` 家族、`toCharArray`／`getChars`／`chars`／`codePoints`，以及 `char[]` 与
`int[]` 构造函数，全部以 **UTF-16 code unit** 计算；存储仍是 WTF-8（ASCII 走快速路径、面包屑表首次
用到才建，非法字节以 U+FFFD 取代、没有伙伴的代理以 `?` 编出）。读者最常踩到的三件事：`substring`
**可以切开一对代理**（那是 Java 的语义，不是缺陷）、`hashCode` 是 JDK 的，所以
`HashMap<String, …>` 走的是 JDK 的顺序。计划里「改用 JDK 式 compact strings」那个备选方案**由测量
结案**：与字节索引的版本相比 `bench_string` 0.994×、`bench_string_cjk` 0.949×，都在 10% 预算内，
所以不换。

**`Character` 与大小写映射改用 Unicode 15.0**，数据是入库的生成查表（生成器
`internal/tools/genunicode`，`make unicode-tables` 重跑；重跑不会改动任何文件）：
`isLetter`／`isDigit`／`isAlphabetic`／`isWhitespace`／`isSpaceChar`／`getType`／`digit`／
`getNumericValue`／代理判断／`toCodePoint`／`charCount`；完整大小写映射（`ß` → `SS`、希腊语词尾
sigma）；`strip`／`isBlank` 走 `Character.isWhitespace`，所以 **U+3000 会被去掉**，而 `trim` 仍然
只认 ≤ U+0020；`parseInt`／`parseLong` 接受全角与其他 Nd 数字（`Integer.parseInt("１２３")` 是
`123`）。`StringBuilder`／`StringBuffer` 与 Java 一致，包括 `delete(start,end)` 的夹取与 `replace`
的 `NullPointerException`。

**两件要说出来而不是埋起来的事。** 词尾 sigma 的「词」判定是这个运行时自己的：对 JDK 量过 8,000 个
生成的字符串与每个测到的形状都一致，AGENTS.md §10 记下那**一个**已知不同的形状。locale 相关的映射
（`tr`、`az`、`lt`）**没有实现**。

**这一项留下两条与 JDK 的差异**（都是刻意的，写在
[docs/language.md](/zh-CN/docs/language) §12）：regex 引擎逐 **code unit** 比对，所以
`"😀a".matches(".a")` 在这里是 `false`（JDK 的 `.` 吃一个 code point，是 `true`）；
`String.offsetByCodePoints` 走出两端时抛 `StringIndexOutOfBoundsException`（JDK 抛
`IndexOutOfBoundsException`；前者是后者的子类，所以 `catch (IndexOutOfBoundsException)` 仍然拦得到）。

**我是怎么验的。** 在 `adf58e7`（`tests` 指标 `10ef6b2`）上，同一支程序写两次——`.teyru` 与 Java
——用 OpenJDK 21 跑再逐行比对：写的那一半 **32 项逐字节相同**；读的那一半 41 项里 **39 项相同**，
其余两项就是上面那两条已声明的差异（`ß`→`SS`、词尾 sigma、`strip` 的 U+3000、全角 `parseInt` 的接受
与拒绝都在 39 项里面）。语料 `sh tests/run.sh java-compat` 是 **45 过、0 失败**（我自己跑的，两次）。

### 装箱、容器顺序与异常名称（W6，**已合入 main**）

- **装箱缓存**（已合入）：`Integer`／`Short`／`Byte`／`Long` 缓存 −128..127、`Character`
  缓存 0..127、`Boolean` 只有两个实例，所以 `Integer.valueOf(127) == Integer.valueOf(127)`
  与 Java 一样是 `true`；跨过一次调用也不会坏（`t242_box_identity_across_call`，期望值由
  javac 生成）。
- **越界消息**（已合入）：`Index 5 out of bounds for length 3`（大写 `I`，JDK 的句子）。
- **容器顺序**（已合入）：`HashMap`／`HashSet` 的迭代顺序照 JDK 21 的版面（决策 D7）。
  实测程序是测试仓库的 `t250_map_order`，期望值由 JDK 跑 `t250_map_order.java.ref` 生成：
  五个字符串键（依次放入 `banana`、`apple`、`cherry`、`date`、`elderberry`）迭代出
  `banana, date, apple, cherry, elderberry`，与 JDK 逐字相同；同一桶保持插入顺序、第 13 个键
  扩容到 32 桶、复制构造与 `putAll` 的预先定量、负载因子 0.6 的阈值加倍（9 → 18）各有一行。
- **异常名称与消息**（已合入）：`Class.getName()` 报告 JDK 的全限定名（决策 D8），
  未捕获的异常因此打印 `Exception in thread "main" java.lang.IllegalStateException: boom`，
  与 JDK 相同（`t251_exception_names`、`t79_uncaught`）；`System.arraycopy` 的类型不符消息
  也是 JDK 的 `arraycopy: type mismatch: can not copy long[] into byte[]`（`t65_arraycopy`）。
  还没对齐的三条消息（cast 的 module／loader 括号、有帮助的 NullPointerException 消息、
  `ArrayStoreException` 的元素类）写在测试仓库的 `known-failures.txt`。

### Java 源代码相容（W7，**已合入 main**）

**合入了**：main `07ce0a3`（PR [#124](https://github.com/teyru-lang/Teyru/pull/124)，8 个 commit）。
main 上的行为我自己重跑过：`.teyru` 的语句写了分号也编得过、`.java` 文件可以直接作为输入、
`xs.sort(naturalOrder())` 与 `Comparator.comparing(f).thenComparing(g)` 不再需要类型见证、
`String.join` 解析得到。这一节写的时候 W5 还没合入（那时缺的是 `new String(char[])`、
`String.codePointAt`），现在两个都在了（见上面 W5 那一节）；仍然缺的是嵌套的泛型推断
（主体本身是需要目标类型的泛型调用时还是要先把类型写出来）。

**语料现在从 main 就重现得出来。** `teyru-lang/tests` 的 main 是 `af41a7d`（45 支未经修改的 Java
程序），而 Teyru main 的指标在 PR [#128](https://github.com/teyru-lang/Teyru/pull/128) 合入后
（`0e8e592`）指到它。我在 main 的那个内容上自己跑过 `sh tests/run.sh java-compat`：
**45 过、0 失败、0 已知失败、0 跳过**——PR 描述的 45 支全过是重现得出来的，不是只有分支上成立。
**tag 上那一行整套是 `348 过、0 失败、3 已知失败、0 跳过`**（`exit=0`；见 §2 那一行，Teyru
`3cd9c70` → `tests` `2d72fc5`）。为什么与 PR 描述里的 `320 过、1 失败、9 已知失败` 不同：那一行
量的是分支那一对，而 `tests` main 之后多了 W8 的装箱赋值探针、拿掉了 W5 的两条、也修好了那个
C 测试的链接——所以 tag 上是 348 过、**0 失败**，3 条已知失败正好是 `known-failures.txt` 当时的
三条（`t235`／`t237`／`t239`）；45 支 java-compat 在 348 里面。

**两组数字为什么不同，原因要写清楚**：PR 描述里的 `320 过、1 失败、9 已知失败、0 跳过` 量的是
分支那一对——`tests` main 多了 W8 的装箱赋值探针（`t246`–`t248`，三个都是已知失败），而且不再列
`t180`／`t196`（W5 的测试工作把它们拿掉了）。这一页引用 main 的那一组；语料那 45 支我自己重跑过，
整套那一行依照上面标的来源。

**在语料进来之前，这一页宣称的是子集，不是那句话。** 适用范围是
[docs/language.md](/zh-CN/docs/language) §12（语法层）与 §13（缺的 API 与被误拒的写法），
而它们不是空的。
### 两个后端的语义一致性（W8，**已合入 main**）

**矩阵先落地（`#122`）**：`scripts/backend-matrix.sh` 与 `make backend-matrix` 把 `tests/programs` 的
每一支程序在**六个格子**里构建并运行——{C＋clang、C＋gcc、LLVM} × {`-O0`、`-O2`}——每一格与
`.expected`／`.exit`／`.experr` 比，格子之间再互相比；被驱动具名拒绝的构建（例如 LLVM 的
`TY-INT-0100`）算「拒绝」而不是「编错」。发布工作流程会调用它，与 `make ci`／`make jdk-diff`／
`make notices` 并列。允许的跨格差异写在 `scripts/backend-matrix-allow.txt`：没有工作项与原因的条目
不收，而已经不再分歧的条目会让它失败。矩阵量到的停止点数字（406 格、66 支程序六格齐全）留在 §2。

**它找到的两个真实缺陷，两个都修好了（`#129`、`#131`）。**

- **装箱目标的复合赋值**：两个后端现在共用同一个降级（JLS 15.26.2 的拆箱→运算→装箱），所以
  `1L <<= 33` 是 `8589934592`（JDK 的答案），红先测的 `t246`／`t247`／`t248` 现在通过——那三条
  `known-failures.txt` 条目已经删掉。
- **`a + b + c` 的求值顺序**：C 后端不再把表达式折成单个 C 表达式，所以 gcc 与 clang 都打印
  `1(1)2(2)3(3)=6`，与 javac 21 相同（我两个 `--cc` 各建一次验的）。

**一件仍然不宣称的事要写出来**：Java 的 `HashMap` 在表长到 64 格之后，同一个桶超过 8 个元素时会
把它树化，而树化后的顺序由 `System.identityHashCode` 决胜——那个值原则上不可重现。所以那个形状的
迭代顺序我们**不宣称**与 JDK 相同。**64 格以下不会树化**，所以任何更小的表在任何键集合上都走 Java
的顺序（我对照 JDK 验过：六个字符串键，以及 20 个只有 `hashCode` 的自定义键类型）。

### TLS 可达性与平台（W9，已合入 main）

TLS 现在由**程序的调用图**决定要不要链接，不再因为反射表而自动可达：一个不调用 `ssl()` 的
web 程序在没有 OpenSSL 头文件的机器上照样构建与服务，Gson 形状的程序能编译给 windows/amd64，
而真的调用 `ssl()` 的程序行为不变（链接的内容与输出都一样）。通过反射到达 TLS 的调用得到
一个具名、可拦截的 `UnsupportedOperationException`，而不是跳到 `NULL`。`tests/run.sh` 与
`go test` 都读 `TEYRU_TARGET`，`resolveTarget` 也接受调用端给的 `--cc`，所以
`darwin/amd64` 与 `darwin/arm64` 可以用 `zig cc` 通过 `teyru build` 构建。

### 基准与宣称一致（W10）

`examples/bench_*.teyru` 与对应的 `.java` 改成从命令行读规模，`scripts/bench.sh` 因此输出
**短跑与长跑两组表**，并新增 `bench_string_cjk`（非 ASCII 的拼接、`charAt` 遍历、`substring`）
与峰值 RSS；测量窗口跑完了（`RUNS=5 JAVA=1`、`-O2`、树 `130565a`，进入与离开时的 1 分钟
负载都低于 1）。**长跑那一组是唯一能支持吞吐结论的，而它说的是 Teyru 一项都没赢**
（`fib` 平手，其余 Java 快 1.13～6.8 倍）；短跑那组的优势是启动，不是吞吐。这一页不重述
数字，因为它们必须连着测量方法读：见 [docs/index.md](/zh-CN/docs) 的〈为什么比 JVM 快〉。
GraalVM 的 `native-image` 对照**未测**（这台机器上没有 GraalVM），如实写成未测。

### 第三方声明与文件规范（W11、W12，已合入 main）

- `THIRD-PARTY-NOTICES.md` 补上 OpenSSL（版本下限 1.1，动态链接）、Windows 目标静态链接的
  mingw-w64 运行时、主机自己的 IANA tzdata（不分发、不内建）与 W5 的 Unicode 数据（Unicode
  License v3）；运行时不再逐文件列名，而是按目录声明，清单由 `scripts/check-notices.sh`
  （`make notices`）生成、也由同一个脚本核对。
- `AGENTS.md` 增补三条规则：Java 语义的改动必须附 JDK 差分测试、面向外部输入的代码必须附
  对抗测试、文件里的每一条能力声明都要指得到测试。
- **GPL-2.0 with Classpath Exception 与 OpenSSL 3（Apache-2.0）的相容性**列为需要 owner 决定，
  文件只叙述事实、不下结论（见 [docs/legal.md](/zh-CN/docs/legal) §9）。

---

## 2. 量到了什么

数字都连着方法与环境读；这一页只放几个这一版特有的：

| 量到的东西 | 数字 | 怎么量的 |
|---|---|---|
| 可执行文件大小（hello world，`-O2`） | **67,240 B**（`-O0` 118,608、`-O1` 90,352、`-O3` 70,672） | `wc -c`；比 0.2 时代的 55,920 大，三次成长是装箱缓存（+6,016）、栈检查（+2,256）与 W9 的 TLS 链接（+120），量在 [docs/index.md](/zh-CN/docs) |
| LLVM 后端的边界 | `tests/programs`（`34584f2`）256 支里 159 支建得起来、153 支输出相同、93 支具名拒绝 | 2026-09-17，`teyru build --backend=llvm` 逐支跑并与 `.expected` 比（[docs/index.md](/zh-CN/docs) 有完整分类） |
| `linux/arm64` 的整套 | **250 项全过、0 项不符**（qemu-aarch64，容器里的 sysroot 自建）；W9 之后用 `TEYRU_TARGET` 重测：**286 项里 271 过、5 失败、10 已知失败**，而 5 个失败**原生也一样失败** | `sh tests/run.sh` 与 `TEYRU_TARGET=linux/arm64 … sh run.sh`，见 [docs/index.md](/zh-CN/docs) 的平台表 |
| Windows 目标 | 302 支里 290 支逐字节相同、11 支 TLS 具名拒绝、1 支 NTFS 跳过、0 支不符（Wine 下跑，2026-10-17） | 同上 |
| macOS 两列 | **只到「编译并链接」**：257 支里 240 支建得起来、9 支因 TLS 被具名拒绝、8 支那个版本的编译器还不接受；产物是 Mach-O，**没有任何一行被运行过** | `teyru build --cc <zig 包装>`（`zig cc -target aarch64-macos`），见平台表 |
| 递归过深的代价 | `bench_fib` 长跑回退约 32% | `scripts/bench.sh` 长跑前后，owner 已裁决接受 |
| W7 的语料 | **45 支全过、0 失败**（`tests/java-compat`；Teyru main `9be8159` → `tests` `4ac49a7`） | `sh tests/run.sh java-compat`，在 main 上的那个内容跑（我自己跑的；`make java-compat` 是同一件事） |
| 字符串与 Unicode（W5）的 JDK 差分 | 写的一半 **32/32 逐字节相同**；读的一半 **39/41**，其余两项是已声明的差异 | 同一支程序写两次（`.teyru` 与 Java），`/opt/jdk21/jdk-21.0.11+10` 跑 Java 那一半再逐行 diff；在 `9be8159` 上跑 |
| W8 的两个缺陷 | 装箱复合赋值 `1L <<= 33` → `8589934592`；`f(1)+f(2)+f(3)` 在 clang 与 gcc 都打印 `1(1)2(2)3(3)=6` | `t246`–`t248`（已从 `known-failures.txt` 拿掉）与一支 `--cc` 各建一次的程序；与 javac 21 比对 |
| 整套测试 | **348 过、0 失败、3 已知失败、0 跳过**（`exit=0`）——量在 tag 的树上：Teyru `3cd9c70`（v0.4.0）→ `tests` `2d72fc5` | `sh tests/run.sh`，我自己在 tag 那棵树上跑的；3 条已知失败就是 `known-failures.txt` 当时的三条（`t235`／`t237`／`t239`），所以「列出的都失败、没列出的都没漏」成立 |

（macOS 那一列是 W9 之后重测的（2026-09-17，`tests` @ `e4268a6`，编译器 `5ac017b`）；
`linux/arm64` 那一列 W9 之后的 `TEYRU_TARGET` 重测已经跑完，两个数字都写在上面的表里。）

**三条已知失败，具名。** 「3 已知失败」不该是一个装饰用的数字，所以三条都写出来（括号里是
`known-failures.txt` 那一行的原因）：

- `t235_probe_exceptions`（W6：类名已经对上 `java.lang.*`，剩下的是转型的括号注记、有帮助的
  `NullPointerException` 消息，与 `ArrayStoreException` 的元素类）
- `t237_probe_missing_api`（W6：`new Integer(int)` 与 `new Boolean(boolean)` 没有声明；这支探针
  另外要的字符串 API 已经随 W5 的写入那一半到位）
- `t239_probe_negative_array`（W7：负的数组大小在这里是编译错误，在 Java 是运行期异常）

那个文件自己的规则让这份名单有牙齿：**列出的案例如果通过，整次跑就失败——所以一个条目活不过
它描述的那个缺陷**。所以这三行同时是进度表（每一条都挂着工作项）与承诺（哪一条修好，它就必须
从文件里消失）。

---

## 3. 还没实现

完整的清单在 [docs/language.md](/zh-CN/docs/language) §13，与标准库的缺口在同页 §11；
运行时与线程的已知限制在 `AGENTS.md` §10。这一页不复制它们，只说方向。在 0.4.0：

- checked exception 没有编译期检查；
- `sealed` 的 `permits` 子句没有被验证（switch 穷尽性因此要求 `default`）；
- 反射没有泛型类型参数，所有的数组共用一个类；
- 与 Java 生态互通（JAR、JDK 类库、JNI）没有，这是刻意的取舍；
- locale 相关的大小写映射（`tr`、`az`、`lt`）没有实现，`String.toUpperCase()` 一律走 root locale 的规则。

## 4. 这一版不宣称什么

- **速度**。0.4.0 是正确性版本：计划的第 5 阶段（W13 编译速度、W14 运行时性能）不在这一版，
  而且 W14 在计划里本来就是可选的。已经量到的**回退**如实写在上面（`bench_fib` 长跑 32%），
  而 W10 的长跑表就是这个立场的证据：六行里 Teyru 一行都没赢（`bench_alloc` 那一行要排除在外——
  它量的是「Teyru 真的分配」对上「Java 把分配优化掉」，关掉 JIT 之后同一支程序 Teyru 反而快
  约 20 倍，见 [docs/index.md](/zh-CN/docs) 的说明）。唯一的例外是启动、可执行文件
  大小与峰值内存——那三项是量到的，也是这一版真正赢的地方。
- **精确或分代回收器**。owner 的顺序是「先把这些修好、切 0.4，再谈把服务器的运行时换成
  精确或分代的回收器」，所以那是下一个版本的事；0.4 的回收器仍然是保守式标记清除。
- **macOS 可以跑**。那两列只到「编译并链接」：没有任何 Mach-O 可执行文件被运行过（这里没有
  一台 macOS），而「编译成功」不等于「跑得起来」。
- **`HashMap` 在那个形状上的迭代顺序**。表长到 64 格以后、同一个桶超过 8 个元素时 Java 会树化，
  而树化后的顺序由 `System.identityHashCode` 决胜——那个值原则上不可重现，所以那个形状我们不宣称
  与 JDK 相同（64 格以下不会树化，见 W8 那一节）。
- **把「Java 源代码不改就能编译」当成一句没有范围的话**。W7 已合入 main，未经修改的 Java 在
  **测过的子集**上编得过（见上），但语料还没进 main 的 submodule 指标，而 §12／§13 的差别也还在——
  所以这一版宣称的是那个子集，不是那句话。
- **与 javac 一致**。我们不是一致的：`'😀'` 这里是 `TY-SYN-0008`（一个 `char` 字面值只收一个
  UTF-16 code unit），而 JDK 21 **接受**它并取 55357——这一条是我们比 javac 严，不是我们对。
- **checked exception 有被跟踪**。完全没有：`throws` 只被解析，JDK 差分里 javac 拒绝的 16 个
  案例有 8 个是这个原因（`tests/jdk-diff-allow.txt` 逐条写着）。owner 决定把这条留成文件化的
  差异，不是待办事项。
- **静态初始化的急切程度与 Java 相同**。这个编译器在 `main` 之前先初始化程序自己的类，
  Java 是第一次使用时才初始化；语义差异与它的测试写在 `AGENTS.md` §10。
- **LLVM 后端与 C 后端同等**。它**不是**发布构建默认用的后端（默认是 C），而且两者还不同等：
  2026-09-17 实测 256 支测试程序，159 支建得起来、其中 153 支输出与期望完全相同、6 支不同
  （JDK 探针，列在 `known-failures.txt`）、93 支被具名拒绝、0 个模块 clang 不收；lambda 与
  方法引用现在不在拒绝名单里，排在最前面的是要靠注解的声明（38）。完整的拒绝分类见
  [docs/index.md](/zh-CN/docs) 的〈后端与平台〉。
- **有 CI**。发布时跑的是 `release.yml`；push 与 PR 上另有 `.github/workflows/ci.yml` 跑
  `go build`／`go vet`／`go test` 与 `tests/run.sh`。0.4.0 当时没有这一条，关卡是人在这台
  机器上跑 `make ci`。

## 5. 需要 owner 操作或决定

- **许可证**：GPL-2.0 with Classpath Exception 与 OpenSSL 3（Apache-2.0）的相容性，以及分发
  「静态链接了 mingw-w64 运行时」的 windows/amd64 产物时的义务（[docs/legal.md](/zh-CN/docs/legal) §9）。
- **文档站的自动部署**：把 Vercel 的 GitHub App 授权给 `teyru-lang` 组织，在那之前每次文件
  改动都要有人手动 `vercel deploy --prod`。
