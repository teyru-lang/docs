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
| SQL access (JDBC, pooling, ORM, migrations) | **A subset**: a `java.sql`-shaped surface (`DriverManager`/`Connection`/`Statement`/`PreparedStatement`/`ResultSet`) over SQLite, loaded at run time with `dlopen` from the system `libsqlite3.so.0` — no link, no headers; when it cannot be loaded (Windows goes this way too) every entry point throws a named `SQLException`. Pooling (SimplePool/DataSource, lib/72) and a migration runner (Migrator) are present; ORM is absent | Use it directly; Postgres/MySQL, pooling or an ORM are still yours to write, or call `psql` through `ProcessBuilder` |
| XML, YAML, TOML, CSV | **Present** (`lib/56`-`lib/59`): four readers and writers, each refusing what it does not implement; XML's `DOCTYPE` is a named refusal that closes the XXE hole | Use them; the contract is in [the language reference](/docs/language) §11 |
| Java serialization (`Serializable`/`ObjectStream`) | **Absent, deliberately**: it writes the JVM's class description into bytes, which does not fit a native executable | Your own format (JSON binding exists) or an explicit `DataOutputStream` layout |
| JAR, JDK class library, JNI | **Named refusal.** A product-contract trade-off (no JVM), not a to-do | Native interop is a C `native` method; see [native interop](/docs/native) |
| Child processes | **Present**: `ProcessBuilder`/`Process`, three streams, directory, environment, exit status | Use it; there is no shell, so write `sh -c` when you want one |

## Cryptography

| Capability | Status |
|---|---|
| Digests | **Present**: MD5, SHA-1/224/256/384/512 in Teyru. SHA-3 is a **named refusal** -- `NoSuchAlgorithmException` rather than a different hash |
| Symmetric | **Present**: AES-128/192/256 in ECB/CBC/CTR/GCM with PKCS#5 padding; GCM verifies the tag before returning any plaintext |
| Asymmetric | **Present**: RSA PKCS#1 v1.5 **verification and signing** (`Signature`, private operation via CRT) and both directions of `Cipher`; no key generation — keys arrive as DER |
| HMAC, CSPRNG | **Present**: `Mac` (six Hmac*), `SecureRandom` (`getrandom`/`/dev/urandom`/`BCryptGenRandom`; throws rather than returning zeros when there is no source) |
| X.509 parsing, `KeyStore` | **Parsing, verification, chain validation and a JKS `KeyStore` are present**: `CertificateFactory`/`X509Certificate` (`lib/64`, with `verify` and `validateChain`) and JKS read/write (`lib/71`, interoperable with keytool); PKCS12 is refused by name. TLS itself is still handed to OpenSSL whole |

## Networking

| Capability | Status |
|---|---|
| Synchronous sockets, TLS, an HTTP/1.1 client and server, WebSocket | **Present** |
| Non-blocking I/O and `Selector` | **Present** (heap `ByteBuffer`, three channels, a `poll`/`WSAPoll` selector) |
| HTTP/2, HTTP/3, SSE | HTTP/2 **present as a subset** (`lib/73`: sequential single streams, h2c and TLS ALPN `h2`, no multiplexing); HTTP/3 **present** (`lib/74`: framing and QPACK over QUIC, transport is ngtcp2 loaded with dlopen and refuses by name when absent; no 0-RTT or migration); an SSE **client is present** (`EventSource`, `lib/65`, parsed incrementally event by event, no auto-reconnect) | HTTP/1.1 keep-alive, chunked and gzip are there; write the SSE server yourself |
| Asynchronous channels, `FileChannel`, `Charset` | Asynchronous channels **present** (`lib/70`; handlers run on pool threads); `FileChannel` **present** (positioned read/write, `transferTo`; locking refused by name); `Charset` **present** (`java.nio.charset`, the six standard encodings, `lib/63`) | Use the first two directly; wrap `FileChannel` in a `Thread` for async file I/O |
| Executors and synchronizers | **Present**: `Executors`, `CountDownLatch`, `Semaphore`, `CyclicBarrier`, `ReentrantLock`, `ReentrantReadWriteLock`, `Exchanger`, `Phaser`, `CompletionService`, `TimeUnit`, `ThreadFactory`, `CompletableFuture` (chains, `allOf`/`anyOf`, `exceptionally`/`handle`, `orTimeout`/`completeOnTimeout`), `Atomic*`, `AtomicIntegerFieldUpdater`/`AtomicLongFieldUpdater`/`AtomicReferenceFieldUpdater`, `ConcurrentHashMap`, `ForkJoinPool`/`ForkJoinTask`/`RecursiveTask`/`RecursiveAction` (per-worker deques: owner takes the tail, stealing takes the head, a joining thread helps run queued tasks); `parallelStream()`/`parallel()` terminal operations run on the common pool (`lib/22`, `t357`) |

## Text, data and locales

| Capability | Status |
|---|---|
| Regular expressions | **Present**: lookaround, backreferences, named groups, possessive quantifiers, atomic groups, flags, `\p{...}`; `\G`/`\R`/`\X`/POSIX classes are refused by name |
| JSON | **Present**: tree API, Gson-shaped binding, `JsonReader`/`JsonWriter` streaming |
| Localization | **Present**: `Locale` carries 47 locales' number, percent, currency, date and time patterns, names, eras and digit systems (all read out of OpenJDK 21; `t335_locale_table` compares all 47 line by line); the one deliberate difference is that bidi control characters (U+061C/U+200E/U+200F) are not emitted. **Absent**: `Collator`, `BreakIterator`, `ResourceBundle` -- three data sets of their own |
| Base64 | **Present**: basic, URL-safe and MIME, both directions |
| Date and time | **Present**: `Instant`, the `LocalDate` family, `ZoneId` over the host's tzdata; **absent**: `java.util.Date`/`Calendar` and leap seconds |

## Tooling and observability

| Capability | Status |
|---|---|
| Testing | **Present**: `teyru test`; see [the testing standard](/docs/testing) |
| Logging | **Present**: `java.util.logging`-shaped (levels, handlers, formatters, a JSON formatter) |
| Stack traces | **Present, with limits**: `Throwable.getStackTrace()`/`printStackTrace()` capture at throw time and resolve class and method names from the ELF symtab on first read (`t351`); real line numbers in `-g` builds (DWARF, `#line` is emitted), none without `-g`; a stripped binary or a non-Linux platform yields an empty trace | Use it directly; line numbers still mean feeding `-g` DWARF to an external tool |
| Metrics, tracing, a profiler | **Not built in.** `-g`'s DWARF lets an external tool such as `perf` see source lines |
| Package ecosystem | **Present**: `teyru.mod` and `teyru get` (see [modules](/docs/modules)); **absent**: a public central index -- resolution goes through the import path |

## Platforms

| Target | Status |
|---|---|
| linux/amd64 | **Complete**: the whole suite |
| linux/arm64 | **The whole suite under qemu** (250 items measured 2026-09-17, 0 mismatches) |
| windows/amd64 | **Cross-compiled and run under Wine** (318 programs measured 2026-10-20, 0 mismatches); programs that touch TLS are refused by name (mingw-w64 ships no OpenSSL) |
| darwin/* | **Compile and link only**: there is no macOS here, so **not one line has run on it**. This is the one row that is "unknown" rather than "absent" |
