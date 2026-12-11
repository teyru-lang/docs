---
title: "還沒有的東西"
description: "標準程式庫之外、一個真實程式會撞到的整層能力：哪些在做、哪些沒有，以及沒有的那一層現在用什麼替代。"
---

這一頁回答一個問題：**拿 Teyru 寫一個真的服務或工具，會在哪裡停下來？**
它不列語言缺口的細節（那在[語言參考](/docs/language) §13），也不列單一 API 的
差異（在 §11 的套件表）；它列的是**整層**——一層能力不存在時，不是少一個方法，
是那個工作得換做法。

每一列都寫「現在有什麼」，因為「沒有 JDBC」不等於「不能連資料庫」，它等於
「連資料庫的那一段要自己寫」。沒有實測支撐的敘述不寫在這裡。

## 資料與互通

| 能力 | 現況 | 現在怎麼做 |
|---|---|---|
| SQL 存取（JDBC、連線池、ORM、migration） | **子集**：`java.sql` 形狀（`DriverManager`／`Connection`／`Statement`／`PreparedStatement`／`ResultSet`）接 SQLite，執行期以 `dlopen` 載入系統的 `libsqlite3.so.0`，不連結、不用標頭；載入不到（Windows 也走這條）就具名 `SQLException`。連線池（`lib/72` 的 `SimplePool`／`DataSource`）與 migration runner（`Migrator`）有；ORM-lite 有（`lib/82`：`@Table`／`@Id`／`@Column` 標註的 mapper，insert／update by id／delete by id／find by id／find all／`findWhere`（參數綁定，不拼接進 SQL），`createTable` 只發 `CREATE TABLE IF NOT EXISTS`），但無關聯（no relations：無外鍵、join、集合、巢狀 entity，也無繼承欄位；一個整數 `@Id`，entity 需有無參建構子） | 直接用；Postgres／MySQL 或超出 ORM-lite 的映射得自己寫（連線池與 migration 用 `SimplePool`／`Migrator`，皆只對 SQLite），或透過 `ProcessBuilder` 呼叫 `psql` |
| XML、YAML、TOML、CSV | **有**（`lib/56`–`lib/59`）：四個讀寫器，各自拒絕未實作的建構，XML 的 `DOCTYPE` 是防 XXE 的具名拒絕 | 直接用；規範在[語言參考](/docs/language) §11 |
| 子行程 | **有**：`ProcessBuilder`／`Process`，三個串流、目錄、環境、結束碼 | 直接用；沒有 shell 介入，要 shell 就寫 `sh -c` |

## 密碼學

| 能力 | 現況 |
|---|---|
| 雜湊 | **有**：MD5、SHA-1／224／256／384／512 與 SHA3-224／256／384／512（`lib/75`，純 Teyru 的 Keccak-f[1600] sponge）。SHAKE128／SHAKE256 是具名拒絕（`MessageDigest` 承諾固定長度，SHAKE 輸出無固定長度；OpenJDK 21 對這兩個名字同樣回 `NoSuchAlgorithmException`） |
| 對稱式加密 | **有**：AES-128／192／256 於 ECB／CBC／CTR／GCM，PKCS#5 填充，GCM 的 tag 先驗過才回明文 |
| 非對稱 | **有**：RSA PKCS#1 v1.5 的**驗證與簽章產生**（`Signature`，私鑰運算走 CRT）與 `Cipher` 的雙向運算；不做金鑰生成，金鑰由 DER 讀入 |
| HMAC、CSPRNG | **有**：`Mac`（六種 Hmac*）、`SecureRandom`（`getrandom`／`/dev/urandom`／`BCryptGenRandom`，沒有來源時拋例外而不是回零） |
| X.509 憑證解析、`KeyStore` | **解析、驗證、簡單鏈檢查與 JKS／PKCS12 `KeyStore` 有**：`CertificateFactory`／`X509Certificate`（`lib/64`）只解析 RSA 憑證；`verify` 只做 SHA256withRSA（其他簽章 OID 具名拒絕）；`validateChain` 是簡單鏈檢查（每環由下一環簽名、末環自簽且為呼叫者的信任錨、每環在有效窗內），不是 `CertPathBuilder` 或 PKIX validator（無憑證池路徑建構、無撤銷、無名稱約束）。JKS 讀寫（`lib/71`，與 keytool 互通）；PKCS12 讀寫有（`lib/76`：讀現代 PBES2／PBKDF2 與舊式 PKCS#12 PBE，寫入只出現代形式——PBKDF2-HMAC-SHA256＋AES-256-CBC＋SHA-256 MAC，OpenJDK 21 讀得回來）。TLS 本身仍整包交給 OpenSSL |

## 網路

| 能力 | 現況 |
|---|---|
| 同步 socket、TLS、HTTP/1.1 客戶端與伺服器、WebSocket | **有** |
| 非阻塞 I/O 與 `Selector` | **有**（`java.nio` 的 heap `ByteBuffer`、三個 channel、`poll`／`WSAPoll` 的 selector） |
| HTTP/2、HTTP/3、SSE | HTTP/2 **有**（`lib/73`：多路複用客戶端——`openStream` 不等答案即開新流、reader 執行緒解多路；伺服器每流一執行緒跑 handler，可亂序回答；h2c prior-knowledge 與 TLS ALPN `h2`；雙向 trailers；flow control 會補窗——每個 DATA 被消費後以 `WINDOW_UPDATE` 還回 stream 與 connection 的窗，送端等 peer 的 `WINDOW_UPDATE`，窗在送出逾時內不開回 `Http2FlowControlException`；限制是 body 兩邊皆整包緩衝在記憶體（無串流 body API）、`PUSH_PROMISE` 兩邊皆具名拒絕）；HTTP/3 **有**（`lib/74`：framing 與 QPACK over QUIC，transport 是 dlopen 的 ngtcp2，載入不到具名拒絕；ngtcp2 1.16 與 1.22 皆支援；session resumption、0-RTT 與 client migration 已接線（被拒的 early data 本層不重送，factory 拋 `Http3TransportException`，呼叫者需在新連線重試；伺服器不發 `NEW_TOKEN`，首連線先 Retry）；限制是 client 憑證不作用、peer 僅在給了 trust 憑證路徑時驗證，不給就不驗證（loopback 測試形狀））；SSE **客戶端與伺服器有**（`EventSource` 與 `SseServer`／`SseServerConnection`，`lib/65`：客戶端逐事件增量解析、`retry:` 已解析並攜帶但無自動重連（重連是呼叫者的迴圈）；伺服器一次 `accept()` 一條連線，由呼叫 `send` 的執行緒寫出，要並發串流就由呼叫者每連線自起執行緒 `accept`） | HTTP/1.1 的 keep-alive、chunked 與 gzip 有；SSE 伺服器直接用 `SseServer` |
| 非同步 channel、`FileChannel`、`Charset` | 非同步 channel **有**（`lib/70`：handler 在 pool 執行緒上跑）；`FileChannel` **有**（定位讀寫、`transferTo`；POSIX 上有真實 advisory locking——`flock` 的 `LOCK_EX`／`LOCK_SH` 整檔鎖（flock 無位元組範圍，`position`／`size` 只記在 `FileLock` 物件上）、`tryLock` 被他行程占用時回 null、`lock()` 等待、同行程對同檔再鎖拋 `OverlappingFileLockException`；Windows 無 flock 兩者皆具名 `IOException` 拒絕）；`Charset` **有**（`java.nio.charset`，六種標準編碼，`lib/63`） | 直接用前兩者；非同步檔案 I/O 自己用 `Thread` 包 `FileChannel` |
| 執行緒池與同步器 | **有**：`Executors`、`CountDownLatch`、`Semaphore`、`CyclicBarrier`、`ReentrantLock`、`ReentrantReadWriteLock`、`Exchanger`、`Phaser`、`CompletionService`、`TimeUnit`、`ThreadFactory`、`CompletableFuture`（鏈、`allOf`／`anyOf`、`exceptionally`／`handle`、`orTimeout`／`completeOnTimeout`）、`Atomic*`、`AtomicIntegerFieldUpdater`／`AtomicLongFieldUpdater`／`AtomicReferenceFieldUpdater`、`ConcurrentHashMap`、`ForkJoinPool`／`ForkJoinTask`／`RecursiveTask`／`RecursiveAction`（per-worker deque：擁有者取尾、竊取取頭，join 會幫忙跑佇列）；`parallelStream()`／`parallel()` 只有 `forEach`、`count`、`reduce`、`collect`、`toList` 五個終端操作走 common pool（`lib/22`、`t357`），`forEachOrdered` 保持循序，無界來源的 parallel 終端操作拋 `IllegalStateException` |

## 文字、資料與地區

| 能力 | 現況 |
|---|---|
| 正則表達式 | **有**：前後視、反向參考、具名群組、佔有量詞、原子群組、旗標、`\p{...}`；`\h`／`\H`／`\v`／`\V`、具名子集以外的 `\p{...}`（含區塊）是具名拒絕 |
| JSON | **有**：樹狀 API、Gson 形狀的綁定、串流的 `JsonReader`／`JsonWriter` |
| 地區化 | **有**：`Locale` 帶著 47 個 locale 的數字、百分比、貨幣、日期 pattern、名稱、紀元與數字系統（全部讀自 OpenJDK 21，`t335_locale_table` 逐行對照）；**唯一的刻意差異**是不輸出 bidi 控制字元（U+061C／U+200E／U+200F）。`ResourceBundle` **有子集**（`lib/77`：只載 `.properties` 檔、從工作目錄找（非 classpath）、無 compiled class bundle、無 `ResourceBundleControl`，候選鏈為請求 locale→預設 locale→root）；`Collator` **有子集**（`lib/79`：四個強度，root 規則套用所有 locale，折疊表涵蓋 Latin-1 與 Latin Extended-A，表外程式碼順序比較，無 de 電話簿序、拼音序等 exotic tailoring）；`BreakIterator` **有子集**（`lib/80`：簡化 UAX #29 的字元／詞／句子邊界，locale 參數接受但不用（root 規則）、不查字典、無 `getLineInstance`、Hangul jamo 不保持成段） |
| Base64 | **有**：基本、URL-safe、MIME 三種編碼與解碼 |
| 日期時間 | **有**：`Instant`、`LocalDate` 家族、`ZoneId`（讀主機 tzdata）；`java.util.Date`／`Calendar`／`GregorianCalendar` **有子集**（`lib/78`：always proleptic Gregorian（無 Buddhist／Japanese calendar、無 1582 cutover，`getGregorianChange` 拋 `UnsupportedOperationException`）、美國式週欄位（週日為首、`minimalDaysInFirstWeek` 1）、lenient 預設 true 且可關；`clear()`／`clear(int)`／`roll(int, int)` 拋 `UnsupportedOperationException`，`getMinimum`／`getMaximum` 系列未有，`Date.parse`／`toGMTString`／`toLocaleString` 未有；`TimeZone` 是 Date／Calendar 需要的子集） |

## 工具與可觀測性

| 能力 | 現況 |
|---|---|
| 測試 | **有**：`teyru test`，見[測試規範](/docs/testing) |
| 日誌 | **有**：`java.util.logging` 形狀（等級、handler、formatter、JSON 格式） |
| 堆疊追蹤 | **有（有限）**：`Throwable.getStackTrace()`／`printStackTrace()` 在 throw 時捕獲位址，第一次讀時以 ELF symtab 解出類別與方法名（test `t351`）；`-g` 建置有真實行號（DWARF，`#line` 已發出），非 `-g` 沒有行號 | 直接用；要行號只能靠 `-g` 的 DWARF 餵給外部工具 |
| 指標、trace、profiler | **Profiler 有子集**：`Profiler`（`lib/83`，SIGPROF／setitimer 採樣，預設 5 ms；`TEYRU_PROFILE=1` 或數字（微秒）於啟動時啟動、結束時印到 stderr；`start()`／`stop()`／`dump()` 回 top self frames 與 top caller frames 報告；無 ELF symtab 的平台 sampler 不可用（`start` 後 `isRunning()` 仍 false 由報告說明））。指標與 trace 仍未內建；`-g` 的 DWARF 讓 `perf` 之類的外部工具看得到原始碼行 |
| 套件生態 | **有**：`teyru.mod` 與 `teyru get`（見[模組](/docs/modules)），取用靠 import path |

## 刻意不做

以下不是待辦，是產品契約的取捨，都保留在本頁：

- **Java 序列化（`Serializable`／`ObjectStream`）刻意不做**：那是把 JVM 的類別描述寫進位元組，與原生執行檔的模型不相容；替代是自己的格式（JSON 綁定已經有）或 `DataOutputStream` 的明確格式。
- **JAR、JDK 類別庫、JNI 具名拒絕**：這是產品契約的取捨（沒有 JVM），不是待辦；原生互通用 C 的 `native` 方法，見[原生互通](/docs/native)。
- **中央套件索引刻意不做**：沒有一個公開的中央索引站，取用靠 import path。
- **darwin/* 從未執行**：只到「編譯並連結」——這裡沒有 macOS，**沒有任何一行程式在它上面跑過**。這是本頁唯一「不知道」而不是「沒有」的一格。
- **stripped 與非 Linux 平台的堆疊追蹤刻意不做**：stripped binary 與非 Linux 平台 trace 為空，不偽造。
- **閏秒刻意不做，與 Java 一致**：不建模 leap seconds。

## 平台

| 目標 | 現況 |
|---|---|
| linux/amd64 | **完整**：整套測試 |
| linux/arm64 | **在 qemu 下有整套的結果**（2026-09-17 量的 250 項，0 不符；HEAD 現為 375 支程式） |
| windows/amd64 | **交叉編譯並在 Wine 下跑**（2026-10-20 量的 318 支，0 不符；HEAD 現為 375 支程式）；碰 TLS 的程式是具名拒絕（mingw-w64 沒有 OpenSSL） |
