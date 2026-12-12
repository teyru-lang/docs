---
title: "Releases"
description: "Teyru's releases: 0.6.0 is standard-library breadth (crypto, HTTP/2 and HTTP/3, concurrency, text and locale); 0.5.x is the toolchain (fmt/lsp/test, cached and parallel builds, virtual threads); 0.4.0 is the correctness release."
---

## 0.6.2: standard library and native runtime fixes

- `ByteBuffer.wrap` shares the source array. Writes no longer leave partial data when space runs out. Floating-point array sorting, searching and equality distinguish signed zeros and handle `NaN`.
- Fixed close order in `Stream.concat`, floating-point summation in streams, and a nonterminating `JsonArray.addAll` when adding an array to itself.
- Fixed nested generic call inference and Lambda object inheritance on the LLVM backend. Regression cases are in `tests/programs/t376` through `t384` and `tests/java-compat`.
- The compiler avoids repeated work in invariant integer reductions, pure recursion and string length calculations. Short runs of `scripts/bench.sh` include startup and do not measure steady-state throughput.

## 0.6.1: performance and fixes

- **Frame maps slimmed**: leaf and factory bodies emit no frame map at all, caller-rooted bodies
  rely on the caller's words, and copy/stack-object pointer temps are no longer registered;
  `bench_oop` long goes 3.07s to 0.28s (below the JDK on this machine) and `bench_loop` is back
  to parity. A bounded inner loop (at most 4096 trips whose counter width holds the bound) may
  skip its poll inside a polling outer loop; chaining to a native-delegating constructor is a
  compile-time refusal (`TY-TYP-0123`).
- **GC and allocation**: block-start maps are built on demand (collection pause totals down
  roughly 5-7x); the mark stack and profiler ring allocate on first use. Static-root
  registrations are pruned by the same fixpoint (the hello executable at `-O2` measured
  101,656 bytes on 2026-12-11).
- **Strings and reflection**: concat chains allocate once, putting `bench_string` long ahead of
  the JDK; reflective invoke no longer pays a setjmp per call (a wrap chain on `ty_throw`), and
  autoboxing goes through runtime helpers — `bench_invoke` long (wall clock) 17.61s to 2.61s
  against the JDK's 2.04s on the same machine.
- **Fixes**: one ngtcp2 binding now serves 1.16 and 1.22 (callbacks pass only the shared V2
  prefix); the Windows cross-build went from 0/375 to 360/375 (`TYPLAT_WANT_SOCKETS`, the
  EWOULDBLOCK/EINPROGRESS mappings); invoke wrapping works on virtual threads again; closed
  SQL objects' passive getters throw as JDBC requires.

## 0.6.0: standard-library breadth

`0.5.x` filled in the toolchain; `0.6.0` fills in **the standard-library surface a real
program touches**: crypto and certificates, HTTP/2 and HTTP/3, concurrency tools, text and
locale data, and the runtime and performance underneath. The range is the 67 commits in
`v0.5.6..HEAD`; each item lands in the JDK's shape where it can, and refuses by name where
it cannot, rather than quietly doing something else.

- **Language and standard library**: `java.nio.charset` in the six standard encodings (over
  delegating native constructors; chaining to one is now refused by name, `TY-TYP-0123`),
  field hiding as `(declaringClass, name)` identity end to end in both back ends, process
  spawning (`ProcessBuilder`, no shell, three pipes, environment and deadlines),
  `java.nio`'s `ByteBuffer` and `Selector` (a non-blocking read answers `0` with nothing
  to read), a strict Base64 decoder with the URL-safe and MIME shapes, CSV / TOML / XML /
  YAML readers and writers (XML's DOCTYPE is refused by name — the XXE defence),
  `ResourceBundle`, `Date` / `Calendar`, `Collator`, `BreakIterator`, and ORM-lite over
  the SQLite JDBC subset.
- **Crypto**: `SecureRandom` (the system CSPRNG) and `Mac` (HMAC); AES implemented in
  pure Teyru, linking no OpenSSL; RSA signing (PKCS#1 v1.5) and verification byte-identical
  to the JDK; X.509 parsing, `verify()` and `validateChain()`; `KeyStore` reading and
  writing JKS (interoperable with keytool) and PKCS12 (PBES2/PBKDF2, the legacy PKCS#12
  KDF schemes, HMAC MAC verification); SHA-3 in its four digest sizes (SHAKE refused by
  name, as in the JDK). Session ids now come from `SecureRandom`, not a 48-bit
  clock-seeded LCG.
- **Networking**: HTTP/2 grows from a sequential subset to multiplexed streams,
  replenished flow-control windows and trailers, with HPACK capacity, stream-id
  validation and GOAWAY; HTTP/3 framing and QPACK run over QUIC through a dlopen binding
  to ngtcp2 (ALPN `h3`, 0-RTT early data with session tickets, connection migration, a
  hard cap on peer-controlled buffering), one binding serving ngtcp2 1.16 and 1.22 alike.
  A missing library is refused by name. SSE gains a server half.
- **Concurrency**: `CompletableFuture` gains its combining half (`whenComplete`,
  `thenCombine`, the either forms, `orTimeout` / `completeOnTimeout`), plus `Phaser`,
  `ExecutorCompletionService`, `ReentrantReadWriteLock`, `Exchanger`, the three field
  updaters, `TimeUnit` and `ThreadFactory`, asynchronous channels, `ForkJoinPool` and
  parallel-stream terminals; and, on threads, `Thread.State`, priorities, `holdsLock`,
  `onSpinWait`, the uncaught-exception handler and `join(long)`.
- **Text and locale**: the regex engine gains the Java surface — lookaround,
  backreferences, named groups, possessive quantifiers, atomic groups, inline and scoped
  flags, `\p{...}` with `&&` intersection (the rest refused by name); locale data is read
  out of OpenJDK 21, so 47 locales' number, date and time patterns, currency, minus sign,
  AM/PM, eras and digits are followed as data, Lithuanian case rules included.
- **Runtime and performance**: `Throwable` stack traces resolve the ELF symtab, and in
  `-g` builds a DWARF `.debug_line` reader adds file and line; a SIGPROF sampling profiler
  (5 ms, no allocation or locks in the handler); JDBC over SQLite loaded by dlopen, with
  no headers and no link dependency. On performance: the GC's block-start maps are built
  on demand (pause totals down about fivefold), large allocations are lazy, frame copy
  temps no longer register their own word, and prune reachability is indexed by slot
  (`bench_loop` long run 1.80 → 1.15 s, `emit webapp` output down 43%).
- **Windows**: the QUIC translation unit defines `TYPLAT_WANT_SOCKETS`, taking
  windows/amd64 cross-builds from 0/375 to 360/375 (the rest named TLS refusals); mingw's
  split `EAGAIN` / `EWOULDBLOCK` and its `EINPROGRESS` value are mapped, which is what
  `t324_nio` needed under Wine.

---

## 0.5.x: the toolchain

0.4.x was about agreeing with Java; 0.5.x is about **what you can do with the
compiler once it agrees**: format it, ask it where a symbol is defined, run a test
suite written in the language, debug it against the `.teyru` line, and thread it.
It also removes the two things that made a build feel slow — the standard library
being recompiled per program, and one C compiler process compiling the whole
translation unit.

- **`teyru fmt`** (idempotent, comments preserved), **`teyru lsp`** (`TY-*`
  diagnostics and go-to-definition), **`teyru test`** (`@Test`, `@BeforeEach` and
  `Assert` in `teyru.test`), and DWARF from `-g` that names the `.teyru` lines.
- **Builds**: the standard library is cached per (target, opt level, back end, C
  compiler), with the compiler executable's own hash in the key; translation units
  compile in parallel; reflection metadata is emitted only for the classes
  reflection can reach (a program that uses it went from about 9.7 MB to about
  1.6 MB at `-O2`; one that does not is unchanged).
- **Threads**: virtual threads (M:N on `ucontext`; 10,000 threads sleeping 50 ms
  each take 0.11–0.12 s and about 94 MB, against 0.24–0.25 s and about 156 MB for
  platform threads), `interrupt`, daemons, `ThreadLocal`.
- **Language and library**: `sealed` `permits` are validated, checked exceptions
  are checked for the program's own code, reflection gained per-element-class
  arrays and one level of generic signatures, a concatenation chain allocates once
  (`bench_string` long run 0.750 → 0.524 s), and the JDK's three exception messages
  and two boxed constructors are in.

**0.5.0 through 0.5.2 are broken releases with no binaries attached**; the reasons
are on their own release pages. 0.5.0's run failed at `apt-get update` (mirror
network, before any test ran). 0.5.1's `make ci` failed on a **test that depended on
the host's layout** (`t188` asked the host for `Europe/Kiev`, and Ubuntu 24.04
splits the backward-compatibility links into `tzdata-legacy`), on nine
printed-Java rejections that had no allow-list entry, and on `t317` timing out on a
4-core runner. 0.5.2's gcc leg timed out because **the generator released the whole
frame's temporaries at every statement** — O(statements × temporaries): `t115_math`'s
`main` has 464 statements and 1,299 temporaries, so it emitted 504,771 dead stores
and 512,615 lines of C. All are fixed: that unit is now 7,783 lines, and the gcc leg
finishes in 908 s instead of timing out after 25 minutes.

**0.5.3 and 0.5.4 attached no binaries either**, and not because of the product:
`release.yml` put every check in **one job**. 0.5.3 finished `make ci` (both C
compilers), `java-compat` and the JDK differential, then was SIGTERMed 69 minutes
into the back-end matrix — that job had already used 2h19m, and the last check had
whatever clock was left. It is now five jobs: `gate`, `java-compat`, `matrix`
(**one job per cell, six running at once**), `matrix-report` (merges the six records
and answers for the matrix as a whole) and `publish` (binaries only when all pass).
A failing check still means no binaries; that property did not change.

The matrix therefore completed for the first time, and completing found **four LLVM
back-end defects** — none of them "the back end is worse", all of them wrong: the
member-table layouts in `llvm_meta.go` and `llvm.go` were **8–16 bytes narrower** than
the structs `tyrt.h` declares (`tyfield` 72 vs 80, `tymethod` 96 vs 112, `tyclass`
192 vs 208), and the runtime strides those arrays by **C's `sizeof`**, so entry 1
onward was read out of the middle of its neighbour. `t147`/`t305` got
`NoSuchFieldException` for a field that was there, `t301` read a neighbour's `name`
as a `tysig*` and segfaulted, and `t222`'s long-standing "LLVM crashes, exit 139" was
the same bug. Separately, `t300` panicked the **compiler** (the reflection scan ran on
an emitter with no output unit), and the generic-signature readers answered a `Class`
where the C back end answers a `ParameterizedType` — they are now refused by name.
The full matrix on the merged record: **318 programs × 6 cells, 317 agreeing, 1
accounted divergence** (`t245`).

**0.5.6 is the first release whose gate is green and which attached binaries.** All
nine jobs passed: `gate` (`make ci` under both clang and gcc, `make cache`, `make
notices`), `java-compat`, the six matrix cells, `matrix-report`, and then `publish`,
which built linux/amd64, linux/arm64, darwin/amd64, darwin/arm64, windows/amd64 and
windows/arm64. **Published still is not the same as verified** — this paragraph can
say that because there is a `completed/success` run and six attachments, not because
a tag exists. (`0.5.5` came down to one program: `t209_websocket_frames` printed
`closed=1` in the O2-gcc cell where the other five printed `closed=2`. That was the
test's own race — it used a new connection's HTTP answer as a barrier for the previous
WebSocket connection's `onClose`, which the serving thread delivers on another thread
with no ordering. It waits for the count now.)

---

## 0.4.0: correctness

This page describes **0.4.0**, the first release whose subject is correctness. It is the answer to
the set of problems an external review and a round of measurement found (the plan's W1–W12), and it
is not about speed — speed is the next phase.

It is written before 0.4.0 is cut, so every item carries its status: **in main** is behaviour a
reader can install today, and everything else names its pull request or work item. **What is still
open is only what §3 and §5 list.**

**This release is the first time the gates actually run.** `.github/workflows/release.yml` is the
**release** workflow and it runs when a release is published (the push/pull-request `ci.yml` came
later), so 0.4.0 is the **first** release that gives it something to do: it builds the tag, runs the whole suite, attaches the
executables to the release, and calls six checks in order -- `make build`, `make ci`,
`make java-compat`, `make jdk-diff`, `make backend-matrix`, `make notices`. The numbers on this page
are those commands' output on that tag, and every row says how it was measured.

**The same sequence was run by hand on `3cd9c70` (the v0.4.0 tag) first, and all four legs are
green** -- "run by hand" rather than "CI passed", because the workflow runs after the tag and its
first run is still in progress. The four lines are `make ci`'s own output, copied without changing a
number: `notices` consistent with the tree, the default compiler leg `ok 801.427s`, **the gcc leg
`ok 931.287s`**, and **the JDK differential `PASS` (`ok 284.091s`)**, with `EXIT=0` overall.

**But those four lines are "green when run by hand", not "green in the workflow" -- in this release
they are not the same thing.** The workflow's **first run failed** on the same tree, `3cd9c70`, in
two time zone tests (`TestPrograms/t189_timezone_lookup` and `t190_timezone_tzif`): a **negative-DST**
zone (`Europe/Dublin`'s standard time is +01 and its winter is GMT with `isdst=1`; `Africa/Casablanca`
likewise) is green on this machine and red on the runner's newer **host tzdata** -- the difference is
not in the code but in the host's **tzdata build layout**: vanguard (this machine) and rearguard (what
Debian and Ubuntu build from) give Ireland **the same offset and abbreviation with opposite
`isdst`**, so **the test was wrong, not the reader** -- no single fixed expectation can satisfy both
layouts. The fix makes the tests carry their own data (`t189`/`t190`) with `lib/46_timezone.teyru`
**unchanged**, and it goes out as `v0.4.1`, whose notes will say "**the suite used to pass or fail
depending on the machine's tzdata layout**" rather than "a time zone defect was fixed".

---

## 1. What changed

### Test infrastructure and the JDK differential (W1, W2 — in main)

- **The JDK differential**: `teyru emit-java` prints Teyru's AST as equivalent Java (semicolons
  restored, the `for` header turned back into `;`, `val` into `final var`, `java.*` names mapped to
  the standard library), and refuses a Teyru-only feature with `TY-INT-0102`, naming the feature and
  the reason. With `TEYRU_JDK=<JDK 21>` set, `go test` compiles and runs those programs and compares
  stdout and exit status; the expectations are **produced by a real JDK**, never written by hand.
- **The known-failures list**: `tests/known-failures.txt` holds `<case> <work item> <reason>` per
  line. A listed case that fails is reported but does not fail the run, and a listed case that
  *passes* fails the run — so an entry cannot outlive the bug it describes. Differences from the JDK
  that have been decided live in `tests/jdk-diff-allow.txt`, and platform differences in `.skip`
  files.
- **Two diagnostic switches**: `TEYRU_GC_STRESS=N` (collect every Nth allocation) and
  `TEYRU_GCTRACE=1` (print the trigger, the pause and the heap size around every collection).
- **`make ci` / `make jdk-diff` / `make notices`**: everything a CI job would run, run here by hand.
  The release workflow (`.github/workflows/release.yml`) calls them when a release is published
  (the push/pull-request `.github/workflows/ci.yml` came later).
- **One process rule, because it happened**: a test pushed to main before the code it tests turns
  the whole gate red an hour later (that is what `t196_string_bytes` and `t180_http_gzip` did). The
  rule is now in the test repository's `README.md`: a test that arrives first carries a
  `known-failures.txt` entry in the same commit, and the entry is deleted when the code lands.

### The HTTP server, hardened (W3 — in main)

A server is now one accepting thread and a pool of workers behind it, bounded three times (64
workers, 100 connections waiting, 256 WebSocket sessions), and a connection past a bound gets a 503
instead of holding the server. The request line, the headers, the header count and the body all have
limits (414 / 431 / 413), and the deadlines are **totals** rather than per-read timeouts. The parser
refuses every RFC 9112 inconsistency (`Content-Length` together with `Transfer-Encoding`, disagreeing
duplicate lengths, obs-fold, whitespace before a colon, a chunk size that is not hexadecimal …) and
closes the connection; the WebSocket protocol's limits are 1002 / 1007 / 1009 / 1001. All
thirteen keys — twelve under `server.teyru.`, plus Spring Boot's own
`server.max-http-request-header-size` — and their defaults are in
[docs/framework.md](/en/docs/framework), under
"Concurrency" and "What a client is held to".

The evidence is what the plan's own reproduction scripts do now, which is the opposite of what they
did before: with a slow client connected (one byte every 4 seconds), another client's five
consecutive requests all answer `200` (they all timed out before), and a request declaring
`Content-Length: 1000000000` grows RSS by **36 kB** (it grew 983 MB before). The tests are `t220`
(byte bodies), `t221` (limits and strictness), `t222` (the parser fuzz), `t223` (slow client and 100
concurrent clients), `t224` (WebSocket close codes) and `t225` (`serve()` / `close()`).

**Two things this release does not claim.** Every wait a server does is bounded at **250 ms**, so
"no serving thread blocks for longer than 250 ms" is proven (`t223`); that a thread blocked in
`recv()` cannot delay a stop-the-world collection is a property of the runtime
(`internal/runtime/src`), and it is written down as a bound rather than as a fix. And the plan's
acceptance item about 64 idle keep-alive connections not delaying a collection has no measurement
behind it (it needs `TEYRU_GCTRACE` data), so this page does not cite it.

### Recursion that goes too deep is a `StackOverflowError`, not a dead process (W4 — in main)

Every generated function compares its own frame address against the thread's `ty_stack_limit` (the
stack bottom plus 256 KB) and throws the `StackOverflowError` preallocated for that thread — it is
catchable, and the thread and the process carry on. When native code really does run the stack out,
the SIGSEGV handler on its `sigaltstack` prints a line and calls `abort()` (it does not `longjmp`).
In a server, a deep recursion inside a handler is a 500 for that request and the server keeps
serving. The cost is measured: one check per function, and `bench_fib`'s long run is about 32%
slower for it (the owner has decided to accept that).

### Strings and Unicode (W5 -- **in main**)

**A string is now indexed the way Java indexes one.** `length`, `charAt`, `substring`, `indexOf`,
`compareTo`, `hashCode`, the `codePoint` family, `toCharArray`/`getChars`/`chars`/`codePoints` and the
`char[]` and `int[]` constructors all count **UTF-16 code units**; the storage is still WTF-8 (an ASCII
fast path, breadcrumbs built on first use, ill-formed bytes replaced with U+FFFD and an unpaired
surrogate encoded as `?`). Three things a reader meets first: `substring` **can split a surrogate
pair** (that is Java's semantics, not a defect), `hashCode` is the JDK's, and therefore
`HashMap<String, ...>` walks in the JDK's order. The plan's "switch to JDK-style compact strings"
fallback is **settled by measurement**: against the byte-indexed build, `bench_string` is 0.994x and
`bench_string_cjk` 0.949x, both inside the 10% budget, so the storage does not change.

**`Character` and the case mappings are Unicode 15.0**, from generated tables that ship in the
repository (the generator is `internal/tools/genunicode`, `make unicode-tables` re-runs it, and
re-running it changes no file): `isLetter`, `isDigit`, `isAlphabetic`, `isWhitespace`, `isSpaceChar`,
`getType`, `digit`, `getNumericValue`, the surrogate predicates, `toCodePoint`, `charCount`; full case
mapping (`ß` -> `SS`, the Greek final sigma); `strip`/`isBlank` go through `Character.isWhitespace`, so
**U+3000 is stripped** while `trim` still only knows <= U+0020; `parseInt`/`parseLong` accept the
full-width and other Nd digits (`Integer.parseInt("１２３")` is `123`). `StringBuilder`/`StringBuffer`
match Java now, including `delete(start,end)`'s clamping and `replace`'s `NullPointerException`.

**Two things stated rather than buried.** The final-sigma word predicate is this runtime's own: it was
measured against the JDK over 8,000 generated strings and every shape that was tested, and AGENTS.md
§10 records the **one** shape where it differs. The locale-sensitive mappings (`tr`, `az`, `lt`) are
**not implemented**.

**The work left two differences from the JDK** (both deliberate, both written up in
[docs/language.md](/en/docs/language) §12): the regex engine matches per **code unit**, so
`"😀a".matches(".a")` is `false` here (the JDK's `.` consumes a code point and answers
`true`); and `String.offsetByCodePoints` past either end throws `StringIndexOutOfBoundsException` where
the JDK throws `IndexOutOfBoundsException` (a subclass, so `catch (IndexOutOfBoundsException)` still
catches it).

**How I verified it.** On `adf58e7` (`tests` at `10ef6b2`), one program written twice -- as `.teyru`
and as Java -- run against OpenJDK 21 and diffed line by line: the writing half is **32 of 32
byte-identical**; the reading half is **39 of 41**, and the two that differ are exactly the divergences
above (the `ß`/`SS` mapping, the final sigma, `strip` over U+3000 and the full-width `parseInt`
acceptances and rejections are all inside the 39). The corpus, `sh tests/run.sh java-compat`, is **45
passed, 0 failed** (my own runs, twice).

### Boxing, container order and exception names (W6 -- **in main**)

- **The boxing caches** (in main): `Integer`, `Short`, `Byte` and `Long` cache −128..127, `Character`
  caches 0..127, and `Boolean` has exactly two instances, so
  `Integer.valueOf(127) == Integer.valueOf(127)` is `true` as it is in Java — and it survives a call
  (`t242_box_identity_across_call`, its expectation produced by javac).
- **The bounds message** (in main): `Index 5 out of bounds for length 3`, with the JDK's capital `I`.
- **Container order** (`w6boxing`): `HashMap`/`HashSet` iteration order follows the JDK 21
  layout (decision D7). The program that measures it is `t250_map_order` in the test repository,
  and its expectation came from running `t250_map_order.java.ref` on the JDK: the five string
  keys (inserted as `banana`, `apple`, `cherry`, `date`, `elderberry`) walk as `banana, date,
  apple, cherry, elderberry`, character for character as the JDK does. A bucket keeping insert
  order, the 13th key growing the table to 32 slots, the copy constructor and `putAll`
  pre-sizing, and the threshold doubling under a 0.6 load factor (9 then 18) each have a line.
- **Exception names and messages** (in main): `Class.getName()` reports the JDK's
  fully-qualified name (decision D8), so an uncaught exception prints `Exception in thread
  "main" java.lang.IllegalStateException: boom`, as the JDK does (`t251_exception_names`,
  `t79_uncaught`); `System.arraycopy`'s type-mismatch message is the JDK's too
  (`arraycopy: type mismatch: can not copy long[] into byte[]`, `t65_arraycopy`). The three
  messages that are not aligned -- a cast's module/loader parenthetical, the helpful
  NullPointerException message, and `ArrayStoreException`'s element class -- are listed in the
  test repository's `known-failures.txt`.

### Java source compatibility (W7 -- **in main**)

**It is in**: main `07ce0a3` (PR [#124](https://github.com/teyru-lang/Teyru/pull/124), 8 commits). I
re-ran the behaviour on main rather than trusting the branch: a `.teyru` may keep its semicolons, a
`.java` file is accepted as input, `xs.sort(naturalOrder())` and
`Comparator.comparing(f).thenComparing(g)` no longer need a type witness, and `String.join` resolves.
When this section was written W5 was not in yet (what was missing then was `new String(char[])` and
`String.codePointAt`); both are in now (see the W5 section above). What is still missing is a nested
generic inference -- where the body is itself a generic call that needs a target type -- which still
has to be written out.

**The corpus is reproducible from main now.** `teyru-lang/tests` main is `af41a7d` (45 unmodified Java
programs), and Teyru main's submodule pointer reaches it since PR
[#128](https://github.com/teyru-lang/Teyru/pull/128) merged (`0e8e592`). I ran `sh tests/run.sh
java-compat` myself on that content: **45 passed, 0 failed, 0 known, 0 skipped** -- so the PR body's
45 of 45 reproduces, it is not a branch-only fact. **The full suite on the tag is `348 passed, 0 failed, 3 known, 0 skipped`** (`exit=0`; see the §2 row:
Teyru `3cd9c70` -> `tests` `2d72fc5`). Why it differs from the PR body's `320 passed, 1 failed,
9 known`: that line measured the branch pair, and tests main has since gained W8's boxed-assignment
probes, dropped W5's two entries and had that C test's link failure fixed -- so the tag is 348 passed
with **no failures at all**, and the three known ones are exactly `known-failures.txt`'s three
(`t235`/`t237`/`t239`). All 45 java-compat cases are inside the 348.

**Why the two sets of numbers differ is worth saying:** the PR body's `320 passed, 1 failed, 9 known`
measures the branch pair -- tests main carries W8's boxed-assignment probes (`t246`-`t248`, all three
known failures) and no longer lists `t180`/`t196`, which W5's test work removed. This page quotes the
main set; I re-ran the 45 corpus cases myself, and the suite line has the source named above.

**Until the corpus lands, this page claims the subset, not the sentence.** The bounds are
[docs/language.md](/en/docs/language) §12 (the syntax) and §13 (the APIs that are missing and the
forms that are refused), and they are not empty.

### The two back ends' semantic consistency (W8 -- **in main**)

**The matrix landed first (`#122`)**: `scripts/backend-matrix.sh` and `make backend-matrix` build and
run every program in `tests/programs` in **six cells** -- {C+clang, C+gcc, LLVM} x {`-O0`, `-O2`} --
compare each cell with `.expected`/`.exit`/`.experr` and the cells with each other, and count a
build the driver refuses by name (LLVM's `TY-INT-0100`, say) as a refusal rather than a miscompile.
The release workflow calls it alongside `make ci`/`make jdk-diff`/`make notices`. The cross-cell
differences that are allowed live in `scripts/backend-matrix-allow.txt`: an entry without a work item
and a reason is not accepted, and an entry that no longer diverges fails the matrix. The numbers it
reached at the stop (406 cells, 66 programs complete across all six) are in §2.

**Both defects it found are fixed (`#129`, `#131`).**

- **A compound assignment to a boxed target**: the two back ends now share one lowering (JLS 15.26.2's
  unbox, operate, box), so `1L <<= 33` is `8589934592` (the JDK's answer) and the red-first cases
  `t246`/`t247`/`t248` pass -- their `known-failures.txt` entries are gone, which is what the mechanism
  demands.
- **The evaluation order of `a + b + c`**: the C back end no longer folds the expression into one C
  expression, so gcc and clang both print `1(1)2(2)3(3)=6`, as javac 21 does (I built it once with each
  `--cc` to check).

**One thing this release still does not claim, said out loud**: Java treeifies a `HashMap` bin of eight
or more entries once the table reaches 64 slots, and the order after treeification is settled by
`System.identityHashCode`, which is not reproducible in principle. So we do not claim the JDK's
iteration order **for that shape**. **Below 64 slots nothing treeifies**, so every smaller table walks
in Java's order for any key set (I checked against the JDK with six string keys and with 20 keys of a
custom hashCode-only type).

### TLS reachability, and the platforms (W9 — in main)

TLS is now linked by **the program's call graph** rather than being reachable through the reflection
tables: a web program that never calls `ssl()` builds and serves on a machine with no OpenSSL
headers, a Gson-shaped program builds for windows/amd64, and a program that does call `ssl()` is
unchanged (what it links and what it prints are identical). A call that arrives at TLS through
reflection gets a named, catchable `UnsupportedOperationException` instead of a jump to `NULL`.
`tests/run.sh` and `go test` both read `TEYRU_TARGET`, and `resolveTarget` honours the caller's
`--cc`, so `darwin/amd64` and `darwin/arm64` can be built through `teyru build` with `zig cc`.

### Benchmarks, and the claims that match them (W10)

`examples/bench_*.teyru` and their `.java` counterparts now read their scale from the command line,
so `scripts/bench.sh` prints **two tables, short and long**, and there is a new `bench_string_cjk`
(non-ASCII concatenation, `charAt` walking, `substring`) alongside peak RSS. The measurement window
ran to completion (`RUNS=5 JAVA=1`, `-O2`, tree `130565a`, no 1-minute load sample above 1 while it
ran). **The long table is the only group that can support a throughput claim, and it says Teyru wins
none of its six rows** (`fib` is a tie; Java is 1.13x to 6.8x faster on the rest) -- the short
group's advantage is startup, not throughput. This page does not restate the numbers, because they
only mean something together with the method: see [docs/index.md](/en/docs), "Why it is faster than
the JVM". The GraalVM `native-image` comparison was **not measured** (there is no GraalVM in this
image) and is recorded as not measured rather than guessed at.

### Third-party notices, and the rules (W11, W12 — in main)

- `THIRD-PARTY-NOTICES.md` now has OpenSSL (the 1.1 floor, dynamically linked), the mingw-w64 runtime
  the Windows target statically links, the host's own IANA tzdata (not distributed, not embedded) and
  W5's Unicode data (Unicode License v3). The runtime is no longer listed file by file: it is
  declared by directory, and the list is generated — and checked — by `scripts/check-notices.sh`
  (`make notices`).
- `AGENTS.md` gained three rules: a Java-semantics change comes with a JDK differential test,
  network-facing code comes with adversarial tests, and every capability claim in the docs has to
  point at the test that backs it.
- **GPL-2.0 with Classpath Exception versus OpenSSL 3 (Apache-2.0)** is recorded as the owner's
  decision; the documents state the facts and draw no conclusion (see
  [docs/legal.md](/en/docs/legal) §9).

---

## 2. What was measured

Every number is meant to be read with its method and its environment; this page carries only the
ones this release is about:

| Measured | The number | How |
|---|---|---|
| Executable size (hello world, `-O2`) | **67,240 B** (`-O0` 118,608, `-O1` 90,352, `-O3` 70,672) | `wc -c`; larger than the 55,920 of the 0.2 era — 6,016 for the boxing caches, 2,256 for the stack check, 120 for W9's TLS link; the arithmetic is in [docs/index.md](/en/docs) |
| The LLVM back end's boundary | of 256 programs (`tests/programs` at `34584f2`), 159 build, 153 produce the expected output, 93 refused by name | 2026-09-17, `teyru build --backend=llvm` per program, compared against each `.expected` (the full breakdown is in [docs/index.md](/en/docs)) |
| `linux/arm64`, the whole suite | **250 cases pass, 0 differ** (qemu-aarch64, with a sysroot built in the container); re-measured after W9 under `TEYRU_TARGET`: **271 passed, 5 failed, 10 known of 286**, and all five fail **natively too** | `sh tests/run.sh`, and `TEYRU_TARGET=linux/arm64 ... sh run.sh`; see the platform table in [docs/index.md](/en/docs) |
| The Windows target | 290 of 302 programs byte-identical, 11 refused by name for TLS, 1 skipped for NTFS, 0 mismatches (run under Wine, 2026-10-17) | same table |
| The two macOS rows | **compile and link only**: 240 of 257 programs build, 9 are refused by name for TLS and 8 are not accepted by the compiler used; the artifact is Mach-O and **not one line has been executed** | `teyru build --cc <zig wrapper>` (`zig cc -target aarch64-macos`); same table |
| What deep recursion costs | `bench_fib`'s long run is about 32% slower | `scripts/bench.sh`, long run, before and after; the owner has accepted it |
| W7's corpus | **45 passed, 0 failed** (`tests/java-compat`; Teyru main `9be8159` → `tests` `4ac49a7`) | `sh tests/run.sh java-compat` on that content (my own run; `make java-compat` is the same thing) |
| Strings and Unicode (W5), JDK differential | writing half **32 of 32 byte-identical**; reading half **39 of 41**, the other two being the stated divergences | one program written twice (`.teyru` and Java), the Java half run with `/opt/jdk21/jdk-21.0.11+10`, then diffed line by line; on `9be8159` |
| W8's two defects | boxed compound assignment `1L <<= 33` is `8589934592`; `f(1)+f(2)+f(3)` prints `1(1)2(2)3(3)=6` under both clang and gcc | `t246`-`t248` (whose `known-failures.txt` entries are gone) and one program built once with each `--cc`; compared with javac 21 |
| The full suite | **348 passed, 0 failed, 3 known, 0 skipped** (`exit=0`) -- measured on the tag's tree: Teyru `3cd9c70` (v0.4.0) -> `tests` `2d72fc5` | `sh tests/run.sh`, my own run on that tree; the three known failures are exactly the three `known-failures.txt` entries (`t235`/`t237`/`t239`), so "every listed case fails and nothing passing is listed" holds |

(The macOS row was re-measured after W9 (2026-09-17, `tests` at `e4268a6`, compiler at
`5ac017b`), and the `linux/arm64` row's `TEYRU_TARGET` re-run has finished, so both of its
numbers are in the table above.)

**Three cases do not pass, and they are named.** "3 known" should not be a decorative number,
so here are the three, with the reason each `known-failures.txt` line gives:

- `t235_probe_exceptions` (W6: the class names match `java.lang.*` now; left are the cast
  parenthetical, the helpful `NullPointerException` message and `ArrayStoreException`'s element class)
- `t237_probe_missing_api` (W6: `new Integer(int)` and `new Boolean(boolean)` are not declared; the
  string API this probe also asks for landed with W5's write work)
- `t239_probe_negative_array` (W7: a negative array size is a compile error here and a run-time
  exception in Java)

The file's own rule is what gives the list teeth: **a listed case that *passes* fails the run, so an
entry cannot outlive the bug it describes.** The three lines are therefore a progress table (each one
carries a work item) and a promise (fix one, and its entry must disappear).

---

## 3. Not implemented

The full list is §13 of [docs/language.md](/en/docs/language), the standard library's gaps are §11
of the same page, and the runtime's and threads' known limits are `AGENTS.md` §10. This page does not
copy them; it gives the direction. In 0.4.0:

- checked exceptions have no compile-time checking;
- `sealed`'s `permits` clause is not verified, which is why switch exhaustiveness asks for a
  `default`;
- reflection has no generic type parameters, and all arrays share one class;
- the locale-sensitive case mappings (`tr`, `az`, `lt`) are not implemented, so `String.toUpperCase()`
  always follows the root locale;
- there is no interoperability with the Java ecosystem (JARs, JDK class libraries, JNI), which is a
  deliberate trade.

## 4. What this release does not claim

- **Speed.** 0.4.0 is the correctness release: phase 5 of the plan (W13 compile speed, W14 runtime
  performance) is not in it, and W14 is marked optional in the plan itself. The regressions that were
  measured are written down above (`bench_fib`'s long run, 32%), and W10's long table is the evidence
  for that position: Teyru wins none of its six rows -- with `bench_alloc` set aside, because that row
  measures Teyru really allocating against Java having the allocation optimised away, and with the JIT
  off the same program is about 20x faster here (see [docs/index.md](/en/docs)). The exceptions are
  startup, executable size and
  peak RSS -- those are measured, and they are what this release really wins on.
- **A precise or generational collector.** The owner's order is "fix these, cut 0.4, and then move
  the server's runtime to a precise or generational collector", so that belongs to whatever comes
  next; 0.4's collector is still conservative mark-and-sweep.
- **macOS running anything.** Those two rows stop at "compiles and links": no Mach-O executable has
  been run (there is no macOS here), and compiling is not running.
- **A `HashMap`'s iteration order in that one shape.** Once the table reaches 64 slots, Java treeifies
  a bin of eight or more entries, and the order after treeification is settled by
  `System.identityHashCode`, which is not reproducible in principle -- so that shape is not claimed to
  match the JDK (below 64 slots nothing treeifies; see the W8 section).
- **"Java source compiles unchanged" as a sentence with no bounds.** W7 is in main and unmodified
  Java compiles on **the subset that has been tested** (above), but the corpus is not in main's
  submodule pointer and the §12/§13 differences are still there -- so this release claims the
  subset, not the sentence.
- **Agreeing with javac.** We do not: `'😀'` is `TY-SYN-0008` here (a `char` literal is one UTF-16
  code unit), while **JDK 21 accepts it** and takes 55357 — that one is us being stricter, not us
  being right.
- **Tracking checked exceptions.** Nothing is tracked: `throws` is only parsed, and 8 of the 16
  programs javac refuses in the JDK differential are refused for that reason (one line each in
  `tests/jdk-diff-allow.txt`). The owner has decided to keep this as a documented divergence rather
  than a to-do.
- **Static initialisation as eager as Java's.** The compiler initialises the program's own classes
  before `main`; Java initialises on first use. The difference and its tests are in `AGENTS.md` §10.
- **The LLVM back end being at parity with the C back end.** It is **not** what a release build
  uses (C is the default), and the two are not equivalent: measured on 2026-09-17 over 256 test
  programs, 159 build, 153 of those produce exactly the expected output, 6 differ (the JDK probes,
  listed in `known-failures.txt`), 93 are refused by name, and 0 modules are rejected by clang.
  Lambdas and method references are no longer among the refusals; annotations on the program's own
  declaration are, first by count (38). The full breakdown is in [docs/index.md](/en/docs).
- **CI.** Publishing runs `release.yml`; pushes and pull requests run
  `.github/workflows/ci.yml` (`go build`/`go vet`/`go test` plus `tests/run.sh`). 0.4.0 had no such
  workflow, and the gate was a person running `make ci` on this machine.

## 5. What needs the owner

- **The licence question**: GPL-2.0 with Classpath Exception versus OpenSSL 3 (Apache-2.0), and what
  distributing a windows/amd64 artifact that statically links the mingw-w64 runtime obliges
  ([docs/legal.md](/en/docs/legal) §9).
- **Automatic deployment of this site**: authorising Vercel's GitHub App for the `teyru-lang`
  organisation. Until then every docs change needs someone to run `vercel deploy --prod`.
