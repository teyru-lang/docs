---
title: "What is not there yet"
description: "The layers beyond the standard library that a real program hits: which exist, which do not, and what to do instead where one is missing."
---

This page answers one question: **where does a real service or tool written in
Teyru stop?** It is not the detail list of language gaps (that is
[the language reference](/docs/language) §13) and not the per-API differences
(§11's package table); it lists **whole layers** -- when a layer is missing, the
cost is not one method, it is that the job has to be done another way.

Every row says what exists, because "there is no JDBC" does not mean "you cannot
reach a database"; it means "you write the part that reaches a database". Claims
without a measurement are not written here.

## Data and interop

| Capability | Status | What to do now |
|---|---|---|
| SQL access (JDBC, pooling, ORM, migrations) | **A subset**: a `java.sql`-shaped surface (`DriverManager`/`Connection`/`Statement`/`PreparedStatement`/`ResultSet`) over SQLite, loaded at run time with `dlopen` from the system `libsqlite3.so.0` — no link, no headers; when it cannot be loaded (Windows goes this way too) every entry point throws a named `SQLException`. Pooling (`SimplePool`/`DataSource`, `lib/72`) and a migration runner (`Migrator`) are present; an ORM-lite is present (`lib/82`: a mapper over `@Table`/`@Id`/`@Column` annotations with insert, update by id, delete by id, find by id, find all and `findWhere` (parameters bound, never spliced into the SQL text); `createTable` issues only `CREATE TABLE IF NOT EXISTS`), but with no relations (no foreign keys, joins, collections or nested entities, and no inherited fields; one integer `@Id`; an entity needs a no-argument constructor) | Use it directly; Postgres/MySQL or mapping beyond the ORM-lite are still yours to write (pooling and migrations use `SimplePool`/`Migrator`, SQLite only), or call `psql` through `ProcessBuilder` |
| XML, YAML, TOML, CSV | **Present** (`lib/56`-`lib/59`): four readers and writers, each refusing what it does not implement; XML's `DOCTYPE` is a named refusal that closes the XXE hole | Use them; the contract is in [the language reference](/docs/language) §11 |
| Child processes | **Present**: `ProcessBuilder`/`Process`, three streams, directory, environment, exit status | Use it; there is no shell, so write `sh -c` when you want one |

## Cryptography

| Capability | Status |
|---|---|
| Digests | **Present**: MD5, SHA-1/224/256/384/512 and SHA3-224/256/384/512 (`lib/75`, a plain-Teyru Keccak-f[1600] sponge). SHAKE128/SHAKE256 are refused by name (`MessageDigest` promises a fixed length and SHAKE output has none; OpenJDK 21 answers `NoSuchAlgorithmException` for both names too) |
| Symmetric | **Present**: AES-128/192/256 in ECB/CBC/CTR/GCM with PKCS#5 padding; GCM verifies the tag before returning any plaintext |
| Asymmetric | **Present**: RSA PKCS#1 v1.5 **verification and signing** (`Signature`, private operation via CRT) and both directions of `Cipher`; no key generation — keys arrive as DER |
| HMAC, CSPRNG | **Present**: `Mac` (six Hmac*), `SecureRandom` (`getrandom`/`/dev/urandom`/`BCryptGenRandom`; throws rather than returning zeros when there is no source) |
| X.509 parsing, `KeyStore` | **Parsing, verification, a simple chain check and JKS/PKCS12 `KeyStore`s are present**: `CertificateFactory`/`X509Certificate` (`lib/64`) parse RSA certificates only; `verify` is SHA256withRSA only (any other signature OID is refused by OID); `validateChain` is the simple chain check (each link signed by the next, the last link self-signed and among the caller's trust anchors, every link inside its validity window) — not a `CertPathBuilder` or PKIX validator (no path building from a pool, no revocation, no name constraints). JKS read/write (`lib/71`, interoperable with keytool); PKCS12 read/write is present (`lib/76`: reads modern PBES2/PBKDF2 and the legacy PKCS#12 PBEs; writes the modern form only — PBKDF2-HMAC-SHA256 + AES-256-CBC under a SHA-256 MAC, which OpenJDK 21 loads back). TLS itself is still handed to OpenSSL whole |

## Networking

| Capability | Status |
|---|---|
| Synchronous sockets, TLS, an HTTP/1.1 client and server, WebSocket | **Present** |
| Non-blocking I/O and `Selector` | **Present** (heap `ByteBuffer`, three channels, a `poll`/`WSAPoll` selector) |
| HTTP/2, HTTP/3, SSE | HTTP/2 **present** (`lib/73`: a multiplexed client — `openStream` starts a stream by id without waiting for its answer and a reader thread demultiplexes frames to the stream they name; the server runs each request's handler on a fresh thread, so streams may be answered out of order; h2c prior-knowledge and TLS ALPN `h2`; trailers in both directions; flow control replenishes both windows — every DATA frame consumed is handed straight back with `WINDOW_UPDATE` for stream and connection, and a sender waits for the peer's `WINDOW_UPDATE`, failing with `Http2FlowControlException` when the window stays shut past the send timeout; the remaining limits are that bodies are buffered whole in memory on both sides (no streaming body API) and `PUSH_PROMISE` is refused by name on both halves); HTTP/3 **present** (`lib/74`: framing and QPACK over QUIC, transport is ngtcp2 loaded with dlopen and refuses by name when absent; ngtcp2 1.16 and 1.22 are both supported; session resumption, 0-RTT and client migration are wired (rejected early data is not retransmitted by this layer — the factory throws `Http3TransportException` and the caller retries the request on a new connection; the server issues no `NEW_TOKEN`s and answers a first connection with a Retry); the remaining limits are that client certificates do not work and the peer is verified only when a trust certificate path is given — with none it is not verified (the loopback-test shape)); an SSE **client and server are present** (`EventSource` and `SseServer`/`SseServerConnection`, `lib/65`: the client is parsed incrementally event by event, `retry:` fields are parsed and carried but there is no auto-reconnect (reconnecting is the caller's loop); the server accepts one connection at a time and writes frames on whichever thread calls `send`, so concurrent streams mean the caller runs `accept` on its own thread per connection) | HTTP/1.1 keep-alive, chunked and gzip are there; use `SseServer` for the SSE server |
| Asynchronous channels, `FileChannel`, `Charset` | Asynchronous channels **present** (`lib/70`; handlers run on pool threads); `FileChannel` **present** (positioned read/write, `transferTo`; on POSIX there is real advisory locking — whole-file `flock` `LOCK_EX`/`LOCK_SH` (flock has no byte ranges, so `position`/`size` are recorded on the `FileLock` object), `tryLock` answers null when another process holds the lock, `lock()` waits, and a second lock in this process over the same file throws `OverlappingFileLockException`; on Windows, with no flock in the CRT, both refuse by name with an `IOException`); `Charset` **present** (`java.nio.charset`, the six standard encodings, `lib/63`) | Use the first two directly; wrap `FileChannel` in a `Thread` for async file I/O |
| Executors and synchronizers | **Present**: `Executors`, `CountDownLatch`, `Semaphore`, `CyclicBarrier`, `ReentrantLock`, `ReentrantReadWriteLock`, `Exchanger`, `Phaser`, `CompletionService`, `TimeUnit`, `ThreadFactory`, `CompletableFuture` (chains, `allOf`/`anyOf`, `exceptionally`/`handle`, `orTimeout`/`completeOnTimeout`), `Atomic*`, `AtomicIntegerFieldUpdater`/`AtomicLongFieldUpdater`/`AtomicReferenceFieldUpdater`, `ConcurrentHashMap`, `ForkJoinPool`/`ForkJoinTask`/`RecursiveTask`/`RecursiveAction` (per-worker deques: owner takes the tail, stealing takes the head, a joining thread helps run queued tasks); only the `forEach`, `count`, `reduce`, `collect` and `toList` terminal operations of `parallelStream()`/`parallel()` run on the common pool (`lib/22`, `t357`) — `forEachOrdered` stays sequential, and a parallel terminal operation on an unbounded source throws `IllegalStateException` |

## Text, data and locales

| Capability | Status |
|---|---|
| Regular expressions | **Present**: lookaround, backreferences, named groups, possessive quantifiers, atomic groups, flags, `\p{...}`; `\h`/`\H`/`\v`/`\V`, `\p{...}` beyond the named subset (including blocks) are refused by name |
| JSON | **Present**: tree API, Gson-shaped binding, `JsonReader`/`JsonWriter` streaming |
| Localization | **Present**: `Locale` carries 47 locales' number, percent, currency, date and time patterns, names, eras and digit systems (all read out of OpenJDK 21; `t335_locale_table` compares all 47 line by line); the one deliberate difference is that bidi control characters (U+061C/U+200E/U+200F) are not emitted. `ResourceBundle` **present as a subset** (`lib/77`: `.properties` bundles only, searched in the working directory rather than a classpath, no compiled class bundles, no `ResourceBundleControl`; the candidate chain is requested locale, then default locale, then root); `Collator` **present as a subset** (`lib/79`: the four strengths, root rules for every locale, a folding table covering Latin-1 and Latin Extended-A with code-point order outside it, no exotic tailorings such as German phonebook or pinyin order); `BreakIterator` **present as a subset** (`lib/80`: simplified UAX #29 character, word and sentence boundaries, the locale argument accepted and ignored (root rules), no dictionary, no `getLineInstance`, Hangul jamo sequences not kept together) |
| Base64 | **Present**: basic, URL-safe and MIME, both directions |
| Date and time | **Present**: `Instant`, the `LocalDate` family, `ZoneId` over the host's tzdata; `java.util.Date`/`Calendar`/`GregorianCalendar` **present as a subset** (`lib/78`: always proleptic Gregorian — no Buddhist or Japanese calendar and no 1582 cutover, `getGregorianChange` throws `UnsupportedOperationException`; American week fields (Sunday first, `minimalDaysInFirstWeek` 1); lenient by default and switchable off; `clear()`/`clear(int)`/`roll(int, int)` throw `UnsupportedOperationException`, the `getMinimum`/`getMaximum` family is absent, and `Date.parse`/`toGMTString`/`toLocaleString` are absent; `TimeZone` is the subset `Date` and `Calendar` need) |

## Tooling and observability

| Capability | Status |
|---|---|
| Testing | **Present**: `teyru test`; see [the testing standard](/docs/testing) |
| Logging | **Present**: `java.util.logging`-shaped (levels, handlers, formatters, a JSON formatter) |
| Stack traces | **Present, with limits**: `Throwable.getStackTrace()`/`printStackTrace()` capture at throw time and resolve class and method names from the ELF symtab on first read (`t351`); real line numbers in `-g` builds (DWARF, `#line` is emitted), none without `-g` | Use it directly; line numbers still mean feeding `-g` DWARF to an external tool |
| Metrics, tracing, a profiler | **A profiler is present as a subset**: `Profiler` (`lib/83`, a SIGPROF/setitimer sampler, 5 ms by default; `TEYRU_PROFILE=1` or a number (microseconds) arms it at startup and dumps the report to stderr at exit; `start()`/`stop()`/`dump()` return a report with the top self frames and top caller frames; on a platform with no ELF symtab the sampler stays unavailable — `start` leaves `isRunning()` false and the report says so). Metrics and tracing are still not built in; `-g`'s DWARF lets an external tool such as `perf` see source lines |
| Package ecosystem | **Present**: `teyru.mod` and `teyru get` (see [modules](/docs/modules)); resolution goes through the import path |

## Deliberately not done

These are not to-dos; they are product-contract trade-offs, kept on this page:

- **Java serialization (`Serializable`/`ObjectStream`) is deliberately not done**: it writes the JVM's class description into bytes, which does not fit a native executable. Use your own format (JSON binding exists) or an explicit `DataOutputStream` layout.
- **JAR, the JDK class library and JNI are refused by name**: a product-contract trade-off (no JVM), not a to-do. Native interop is a C `native` method; see [native interop](/docs/native).
- **A central package registry is deliberately not done**: there is no public central index; resolution goes through the import path.
- **darwin/* has never run**: compile and link only — there is no macOS here, so **not one line has run on it**. This is the one row that is "unknown" rather than "absent".
- **Stripped and non-Linux stack traces are deliberately not done**: a stripped binary or a non-Linux platform yields an empty trace; nothing is faked.
- **Leap seconds are deliberately not done, matching Java**: leap seconds are not modelled.

## Platforms

| Target | Status |
|---|---|
| linux/amd64 | **Complete**: the whole suite |
| linux/arm64 | **The whole suite under qemu** (250 items measured 2026-09-17, 0 mismatches; 375 programs at HEAD) |
| windows/amd64 | **Cross-compiled and run under Wine** (318 programs measured 2026-10-20, 0 mismatches; 375 programs at HEAD); programs that touch TLS are refused by name (mingw-w64 ships no OpenSSL) |
