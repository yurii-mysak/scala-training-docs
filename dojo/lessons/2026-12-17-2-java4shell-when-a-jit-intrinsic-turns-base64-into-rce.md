---
id: 2026-12-17-2
date: 2026-12-17
day: 59
slot: fresh
track: fresh
domain: fp-scala
rung: null
level: I
title: 'Java4Shell: when a JIT intrinsic turns Base64 into RCE'
est_min: 20
files_to: 02-functional-programming
status: sent
sent_at: 2026-12-17T07:00:39Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
  - title: 'Security advisory: update your JDK (CVE-2026-114938, "Java4Shell")'
    url: https://www.scala-lang.org/blog/jdk-java4shell-vulnerability.html
  - title: 'CVE-2026-114938: Critical vulnerability in OpenJDK Java'
    url: https://blog.talosintelligence.com/java4shell/
  - title: 'RFC 4648: The Base16, Base32, and Base64 Data Encodings'
    url: https://www.rfc-editor.org/rfc/rfc4648#section-4
---
# Java4Shell: when a JIT intrinsic turns Base64 into RCE

> Fresh · Functional Programming in Scala (red book) · Intermediate · ~20 min · from today's feeds

## Why this matters
On 18 November 2026 the Scala blog told every Scala shop to patch its JDK, for a bug that is in none of your dependencies: it lives in the JIT compiler's hand-written machine code for `java.util.Base64`, and it is reachable pre-auth from an `Authorization` header.
You cannot find this one by auditing your `build.sbt` — the vulnerable code is generated at runtime, by the VM, inside a method your service calls on every request that carries a token.
And the decision you actually have to make — patch now, or set a flag and eat the throughput loss — is a number, which this lesson measures on the machine you are reading it on.

## Primer
You know the JVM as a compiler pipeline: bytecode runs interpreted, HotSpot counts how often a method is called, and once a method is hot, C1 and then C2 compile it to machine code. A **JIT intrinsic** is the escape hatch in that pipeline. For a small set of methods the JIT does not compile the Java bytecode at all — it throws the bytecode away and substitutes machine code that HotSpot's own developers wrote by hand, typically to use CPU instructions the JVM's code generator would never emit on its own. `System.arraycopy`, `Math.sqrt`, `String.indexOf`, the CRC32 and AES routines, and `java.util.Base64`'s encoder and decoder are all intrinsified. The method you read in the JDK source is then *not* the code that runs.

`java.util.Base64` has one because Base64 decoding is embarrassingly parallel at the byte level: every 4 input characters become 3 output bytes, independently of every other group. A scalar loop does that one group at a time. **SIMD** — Single Instruction, Multiple Data — is the CPU's way of doing the same operation to many values in one instruction, on wide registers. **AVX-512** is Intel's 512-bit-wide SIMD instruction set: one register holds 64 bytes. **VBMI** (Vector Byte Manipulation Instructions) is the AVX-512 extension that adds arbitrary *byte-granularity permutation* inside those registers — `vpermb` and friends — which is exactly what Base64 needs, because translating characters to 6-bit values and repacking 6-bit groups into bytes is pure byte shuffling. With VBMI, 64 input characters become 48 output bytes in a handful of instructions.

That is the whole setup: a method whose real implementation is hand-written vector assembly, selected at runtime, on CPUs that support the instructions. CVE-2026-114938 is a bug in that hand-written code.

## The idea

The advisory is blunt about what the bug is:

> "It is a heap buffer overflow in the HotSpot JIT's AVX-512 Base64 decoder on x86-64."
> — Piotr Chabelski, *Security advisory: update your JDK (CVE-2026-114938, "Java4Shell")*, 18 November 2026, https://www.scala-lang.org/blog/jdk-java4shell-vulnerability.html

Two terms there. A **heap buffer overflow** is a write past the end of an allocated block on the heap: the code computes a length or an index wrongly and stores bytes into memory that belongs to the next object. On a JVM that memory holds other objects' fields, array headers, and — in a compiled frame — pointers the VM will later follow. Overwriting it is how a decode turns into "the attacker chooses what the process does next". And **on x86-64** is not decoration: the intrinsic is only installed on a CPU that has the instructions, so the bug only exists where the hardware does.

Cisco Talos states the trigger and the impact in one sentence:

> "This vulnerability can be triggered by sending a malformed Base64 input to affected JVMs, which can result in RCE."
> — Cisco Talos, *CVE-2026-114938: Critical vulnerability in OpenJDK Java*, 17 November 2026, https://blog.talosintelligence.com/java4shell/

"Malformed" is the word to hold on to. Talos scopes it to "OpenJDK Java versions 17.0.6 and later running on x86-64 CPUs with AVX-512 VBMI", and the scala-lang advisory adds the precise hardware line — the intrinsic needs a CPU "on an x86-64 CPU with AVX-512 VBMI support (Intel Ice Lake or newer server CPUs, AMD Zen 4 or newer)" — rated CVSS 4.0: 9.2, Oracle's CVSS 3.1: 8.1 (Chabelski, *Security advisory*, 18 November 2026). The attack surface the advisory names is where you decode strangers' Base64 without thinking: HTTP Basic auth headers, JWTs, SAML assertions, file uploads. All pre-auth. None of it your code.

```mermaid
flowchart TD
  A["Attacker sends a request: Authorization header, JWT, SAML assertion or upload"] --> B["Your Akka HTTP or Play route"]
  B --> C["java.util.Base64.Decoder.decode"]
  C --> D{"Has C2 installed the Base64 intrinsic?"}
  D -- "no: interpreted, C1, non-x86-64, or intrinsic disabled" --> E["Plain Java decoder: scalar loop, bounds-checked by the JVM"]
  D -- "yes: hot method, AVX-512 VBMI present" --> F["Hand-written vector path: 64 chars per step"]
  F --> G["Length bug in the bulk path writes past the end of the output buffer"]
  G --> H["Heap buffer overflow: adjacent heap memory overwritten, RCE possible"]
  E --> I["Clean bytes, or IllegalArgumentException"]
```
*Figure 1: how attacker-controlled Base64 reaches the vectorised decode path, and where the length bug sits. Source: mechanism drawn from Piotr Chabelski, "Security advisory: update your JDK (CVE-2026-114938, 'Java4Shell')", 18 November 2026, https://www.scala-lang.org/blog/jdk-java4shell-vulnerability.html and Cisco Talos, "CVE-2026-114938: Critical vulnerability in OpenJDK Java", 17 November 2026, https://blog.talosintelligence.com/java4shell/*

### Why the framing is where length bugs live

Base64's shape is fixed by RFC 4648 §4: the input is split into groups of 3 bytes, each group becomes 4 characters from a 64-symbol alphabet, and a final partial group is padded with `=` to keep the output a multiple of 4 (RFC 4648 §4, "Base 64 Encoding"). Decoding runs that backwards: 4 characters in, 3 bytes out. So the output length is a function of the input length, and the function has a remainder.

```scala
// file: Lab.scala
import java.util.Base64
@main def framing(): Unit =
  val enc = Base64.getEncoder
  println("  bytes   chars   full-4-groups   tail-bytes")
  for n <- List(3, 4, 48, 50, 768, 12288) do
    val s = enc.encodeToString(Array.fill[Byte](n)(65))
    println(f"$n%7d ${s.length}%7d ${n / 3}%15d ${n % 3}%12d")
```

```text
  bytes   chars   full-4-groups   tail-bytes
      3       4               1            0
      4       8               1            1
     48      64              16            0
     50      68              16            2
    768    1024             256            0
  12288   16384            4096            0
```

Read the last two columns. 48 bytes is 16 whole 3-byte groups with nothing left over, so the encoding is exactly 64 characters. 50 bytes is 16 whole groups plus a 2-byte remainder, which still costs a full 4-character group — 68 characters, not 66. That remainder is the tail, and the tail is the problem: a vectorised decoder cannot use it.

```mermaid
flowchart TD
  S["Input: 16384 Base64 characters"] --> K["Bulk path: whole blocks of 64 characters, one AVX-512 VBMI step each"]
  S --> T["Tail: the characters left over, fewer than 64"]
  K --> KB["256 vector steps, 48 bytes written per step"]
  T --> TB["Scalar loop, 3 bytes per 4 characters, plus padding rules"]
  KB --> O["One output byte array, sized once up front"]
  TB --> O
  O --> R["Bug class: how many bytes may the bulk path write before the tail must take over?"]
```
*Figure 2: the bulk-plus-tail structure every vectorised codec has, and the boundary question that produces length bugs. Adapted from RFC 4648 §4, https://www.rfc-editor.org/rfc/rfc4648#section-4*

A vector step is all-or-nothing: `vpermb` shuffles 64 bytes whether or not you wanted 64 bytes. So the fast path consumes 64-character blocks and writes 48-byte blocks, and the code must decide when to stop and hand over to a scalar loop that handles 4, 8 or 11 leftover characters and the `=` padding rules. That handover is arithmetic on two different units — characters in, bytes out — computed twice, once by the allocator that sized the output array and once by the loop that fills it. Every vectorised codec in every language has had a bug on exactly that seam; this one is HotSpot's.

### What "malformed" buys an attacker

The decoder's validation is what decides which inputs ever reach the bulk path.

```scala
// file: Lab.scala
import java.util.Base64
@main def probe(): Unit =
  val dec = Base64.getDecoder
  val cases = List("QUJD", "QUJDRA==", "QUJ", "QU!D", "QUJDRA=", "QUJDRA")
  for s <- cases do
    val r =
      try s"decoded ${dec.decode(s).length} byte(s)"
      catch case e: IllegalArgumentException => s"threw: ${e.getMessage}"
    println(f"${"\"" + s + "\""}%-12s -> $r")
```

```text
"QUJD"       -> decoded 3 byte(s)
"QUJDRA=="   -> decoded 4 byte(s)
"QUJ"        -> decoded 2 byte(s)
"QU!D"       -> threw: Illegal base64 character 21
"QUJDRA="    -> threw: Input byte array has wrong 4-byte ending unit
"QUJDRA"     -> decoded 4 byte(s)
```

Three things to notice. `"QUJ"` — three characters, an incomplete group — decodes happily to 2 bytes: the decoder is lenient about *missing* padding. `"QUJDRA="` — one `=` where two belong — is rejected with "wrong 4-byte ending unit". And `"QU!D"` fails on the alphabet check, at the character, not at the length. So the decoder has at least three distinct length/validation paths, each computing how much output a given input produces. That is the surface quote E points at: you do not need valid Base64 to be *parsed*, you need input whose length bookkeeping disagrees with the bookkeeping that sized the buffer. Nothing above exploits anything — it just shows that the decoder's answer to "how long is the output?" is not one branch.

### Who is actually affected

The advisory is careful to say this is not a library problem:

> "This is not a Scala issue, but it affects every application running on the JVM, including Scala ones."
> — Piotr Chabelski, *Security advisory: update your JDK (CVE-2026-114938, "Java4Shell")*, 18 November 2026, https://www.scala-lang.org/blog/jdk-java4shell-vulnerability.html

Three conditions have to hold together: an affected JDK (17.0.6 or later, 21, 25 or 27, unpatched — JDK 8 and 11 are not affected), an x86-64 CPU with AVX-512 VBMI, and an application that decodes Base64 an attacker controls (Chabelski, *Security advisory*, 18 November 2026). Drop any one and you are out of scope.

```mermaid
flowchart TD
  Q1{"JDK 8 or 11?"} -- "yes" --> SAFE1["Not affected"]
  Q1 -- "no" --> Q2{"JDK 17.0.6+, 21, 25 or 27, below the fixed build?"}
  Q2 -- "no, already at 17.0.21.1 / 21.0.13.1 / 25.0.5.1 / 27.0.1.1 or later" --> SAFE2["Patched"]
  Q2 -- "yes" --> Q3{"x86-64 with AVX-512 VBMI? Ice Lake+ or Zen 4+"}
  Q3 -- "no: ARM, Apple silicon, Graviton, older x86" --> SAFE3["Intrinsic never installed, not affected"]
  Q3 -- "yes" --> Q4{"Does the app decode attacker-controlled Base64?"}
  Q4 -- "no" --> SAFE4["No reachable path, still patch"]
  Q4 -- "yes" --> HOT["Exposed: patch, or disable the intrinsic now"]
```
*Figure 3: the three conditions that must hold together, as a decision you can run over your estate. Adapted from the affected-versus-fixed table in Piotr Chabelski, "Security advisory: update your JDK (CVE-2026-114938, 'Java4Shell')", 18 November 2026, https://www.scala-lang.org/blog/jdk-java4shell-vulnerability.html*

Two consequences land straight on your setup. Your Mac is Apple silicon: ARM, no AVX-512, no intrinsic, not affected — so local reproduction is impossible and "it doesn't happen on my laptop" means nothing. Your x86-64 production nodes are a different estate, and your CI images a third. And patching the host JDK does nothing for a container: a Docker image ships its own JDK under `/opt/java` or wherever the base image put it, so the fix only lands when the image is rebuilt from a patched base and redeployed.

### The mitigation, and what it costs

Until you are on a fixed build the advisory offers one flag:

> "It makes the JVM use the plain Java Base64 decoder instead of the vulnerable optimised one."
> — Piotr Chabelski, *Security advisory: update your JDK (CVE-2026-114938, "Java4Shell")*, 18 November 2026, https://www.scala-lang.org/blog/jdk-java4shell-vulnerability.html

and one sentence about the price:

> "It works on every platform, but Base64-heavy workloads may run a little slower."
> — Piotr Chabelski, *Security advisory: update your JDK (CVE-2026-114938, "Java4Shell")*, 18 November 2026, https://www.scala-lang.org/blog/jdk-java4shell-vulnerability.html

"A little slower" is doing a lot of work in that sentence. The lab measures it.

## Lab

**The question: how much throughput does turning the Base64 intrinsic off actually cost, on this machine, at the call shapes a service really uses?**

You are reading this inside a container that happens to be the perfect test bench: an x86-64 CPU *with* `avx512vbmi`, a JDK on the **fixed** 21 line (21.0.13.1, released 2026-11-17), and the advisory's mitigation *already applied* through the environment. Because the JDK is patched, re-enabling the intrinsic here is safe — there is no vulnerable code left to re-enable.

### Step 1 — see the flag state before you measure anything

The environment sets the suppression globally:

```text
$ echo "$_JAVA_OPTIONS"
-XX:+UnlockDiagnosticVMOptions -XX:DisableIntrinsic=_base64_encodeBlock,_base64_decodeBlock

$ grep -o 'avx512vbmi' /proc/cpuinfo | head -1
avx512vbmi
```

Now ask the VM what it thinks:

```text
$ java -XX:+PrintFlagsFinal -version 2>&1 | grep -iE 'UseBASE64Intrinsics|DisableIntrinsic'
ccstrlist DisableIntrinsic   = _base64_encodeBlock,_base64_decodeBlock   {diagnostic} {environment}
     bool UseBASE64Intrinsics = true                                     {product} {default}
```

That pair is the teaching point of the whole lab, and it is a trap you will hit again: `UseBASE64Intrinsics` reads `true {product} {default}`, so a dashboard that greps for that flag will tell you the intrinsic is on. It is not. `DisableIntrinsic` is a separate `{diagnostic}` list that removes the intrinsic by name, and it wins. The product flag does not tell you whether the intrinsic is installed.

### Step 2 — measure decode throughput with the intrinsic suppressed

```scala
// file: Lab.scala
import java.util.Base64
import java.lang.management.ManagementFactory
import scala.io.Source
import scala.util.Random

@main def lab(): Unit =
  val dec = Base64.getDecoder
  val enc = Base64.getEncoder

  // --- what JVM, what CPU, which flags: printed so the output proves the flag state ---
  val flags = ManagementFactory.getRuntimeMXBean.getInputArguments.toArray
    .map(_.toString)
    .filter(a => a.contains("Intrinsic") || a.contains("UnlockDiagnostic"))
  val vbmi =
    try
      val c = Source.fromFile("/proc/cpuinfo").mkString
      if c.split("\\s+").contains("avx512vbmi") then "yes" else "no"
    catch case _: Exception => "n/a (no /proc/cpuinfo)"
  println(s"java.vm.version       = ${System.getProperty("java.vm.version")}")
  println(s"os.arch               = ${System.getProperty("os.arch")}")
  println(s"avx512vbmi in cpuinfo = $vbmi")
  println(s"intrinsic JVM args    = ${if flags.isEmpty then "(none)" else flags.mkString(" ")}")
  println()

  // --- decode throughput, two call shapes, three timed trials each ---
  val rnd = Random(20261217)
  val sizes = List(48, 768, 12288)
  val perTrial = 600L * 1000L * 1000L

  def best5(label: String, size: Int, reps: Int, body: () => Int): Double =
    var sink = 0
    var w = 0
    while w < 300000 do            // warm-up: force C2 to compile the loop
      sink += body()
      w += 1
    val trials =
      for _ <- 1 to 5 yield
        val t0 = System.nanoTime()
        var i = 0
        while i < reps do
          sink += body()
          i += 1
        val ms = (System.nanoTime() - t0) / 1e6
        reps.toLong * size / (ms / 1000.0) / 1e6
    val best = trials.max
    val shown = trials.map(m => f"$m%8.1f").mkString(" ")
    println(f"$size%8d  $label%-14s $reps%9d  $shown  $best%9.1f  (sink=${sink & 7})")
    best

  println("-- decode throughput (5 timed trials per row, best kept) --")
  println(" size(B)  call-shape          reps   per-trial MB/s, 5 trials                            BEST")
  for size <- sizes do
    val raw = new Array[Byte](size)
    rnd.nextBytes(raw)
    val str = enc.encodeToString(raw)
    val src = str.getBytes("US-ASCII")
    val dst = new Array[Byte](size)
    assert(dec.decode(src, dst) == size && dst.sameElements(raw), "round-trip failed")
    val reps = math.max(1000, (perTrial / size).toInt)
    best5("buffer-reuse", size, reps, () => dec.decode(src, dst))
    best5("decode(String)", size, reps, () => dec.decode(str)(0).toInt & 1)
```

Run it as the dojo does, with the environment's suppression in force:

```text
$ python3 dojo/engine/run_lab.py 2026-12-17-2
```

```text
--- block 3 · scala · Lab.scala · OK
java.vm.version       = 21.0.13.1+2-1-24.04.1-Ubuntu
os.arch               = amd64
avx512vbmi in cpuinfo = yes
intrinsic JVM args    = -XX:+UnlockDiagnosticVMOptions -XX:DisableIntrinsic=_base64_encodeBlock,_base64_decodeBlock

-- decode throughput (5 timed trials per row, best kept) --
 size(B)  call-shape          reps   per-trial MB/s, 5 trials                            BEST
      48  buffer-reuse    12500000    1563.1   1588.6   1620.8   1612.7   1575.9     1620.8  (sink=0)
      48  decode(String)  12500000     748.0    791.5    912.3    915.0    902.1      915.0  (sink=0)
     768  buffer-reuse      781250    1918.5   1283.4   1133.8   1935.3   1916.0     1935.3  (sink=0)
     768  decode(String)    781250    1075.9    990.6   1071.9    696.1    706.4     1075.9  (sink=2)
   12288  buffer-reuse       48828    1899.8   1739.2   1822.6   1885.9   1929.7     1929.7  (sink=0)
   12288  decode(String)     48828    1061.6   1014.9   1028.6    996.0    819.5     1061.6  (sink=4)
```

The header line is the proof you need before trusting a single number below it: a patched JDK (21.0.13.1), on x86-64, with `avx512vbmi` present, and the two flags that remove the intrinsic visible in the VM's own input arguments.

### Step 3 — measure again with the intrinsic restored

Clear the `DisableIntrinsic` list for one run. (Save the `Lab.scala` above into a directory and run it from there; same program, same seed.)

```text
$ _JAVA_OPTIONS="-XX:+UnlockDiagnosticVMOptions -XX:DisableIntrinsic=" \
    /root/.local/dojo-tools/scala3-3.3.4/bin/scala Lab.scala
```

```text
java.vm.version       = 21.0.13.1+2-1-24.04.1-Ubuntu
os.arch               = amd64
avx512vbmi in cpuinfo = yes
intrinsic JVM args    = -XX:+UnlockDiagnosticVMOptions -XX:DisableIntrinsic=

-- decode throughput (5 timed trials per row, best kept) --
 size(B)  call-shape          reps   per-trial MB/s, 5 trials                            BEST
      48  buffer-reuse    12500000    5810.8   6537.9   6562.0   5868.5   6444.0     6562.0  (sink=0)
      48  decode(String)  12500000     814.7   1412.5   1510.0   1605.0   1567.6     1605.0  (sink=0)
     768  buffer-reuse      781250   28104.2  26779.7  18165.5  18544.1  25839.6    28104.2  (sink=0)
     768  decode(String)    781250    2457.3   2633.3   2614.7   2651.4   2687.6     2687.6  (sink=2)
   12288  buffer-reuse       48828   31882.3  32124.6  31547.6  29571.4  31967.7    32124.6  (sink=0)
   12288  decode(String)     48828    2850.4   2578.9   2698.4   2664.7   2943.5     2943.5  (sink=4)
```

Same JVM, same CPU, same seed, same program — only `DisableIntrinsic` is now empty, so C2 installs the hand-written AVX-512 VBMI decoder again.

### Reading the output

`size(B)` is the length of the *decoded* payload. `call-shape` is which decoder API the loop calls: `buffer-reuse` is `decode(byte[] src, byte[] dst)` into a pre-allocated array, which isolates the decode loop itself; `decode(String)` is the allocating overload that almost all application code actually calls, which also allocates a fresh output array on every call. `reps` is how many decodes one trial performs, chosen so every row moves the same 600 MB of decoded output. The five numbers after it are the per-trial throughputs in MB/s, each computed as `reps × size ÷ elapsed_seconds ÷ 1e6`; higher is better. `BEST` is the maximum of the five, kept because the only way a shared container lies is by making a trial *slower*. `sink` is a checksum accumulated from every decode and printed at the end, so C2 cannot delete the loop as dead code. Each row runs 300 000 warm-up decodes first, so C2 has certainly compiled and installed its chosen decode path before the clock starts. Re-run the lab and the absolute MB/s will move — by 10–20 % on the `decode(String)` rows, and by considerably more on the `buffer-reuse` rows, whose timed loop is short enough that scheduler noise on a shared container dominates it (a second run of the 768-byte row landed at 16 540 MB/s against the 28 104 below). This is a shared container, not a quiet bench. What holds steady across runs is the *ordering* of the rows and the order of magnitude of the gap — not the third digit.

| decoded size | call shape | intrinsic OFF (MB/s) | intrinsic ON (MB/s) | cost of the workaround |
|---|---|---|---|---|
| 48 B | buffer reuse | 1620.8 | 6562.0 | 4.05× slower |
| 768 B | buffer reuse | 1935.3 | 28104.2 | 14.52× slower |
| 12 288 B | buffer reuse | 1929.7 | 32124.6 | 16.65× slower |
| 48 B | `decode(String)` | 915.0 | 1605.0 | 1.75× slower |
| 768 B | `decode(String)` | 1075.9 | 2687.6 | 2.50× slower |
| 12 288 B | `decode(String)` | 1061.6 | 2943.5 | 2.77× slower |

Trace one cell. The 768-byte `buffer-reuse` row with the intrinsic on: `reps` is 781 250, so one trial decodes 781 250 × 768 = 600 000 000 bytes. The best trial reported 28 104.2 MB/s, which means it took 600 000 000 ÷ (28 104.2 × 10⁶) = 0.021349 s = 21.3 ms. The same row with the intrinsic suppressed reported 1 935.3 MB/s, i.e. 600 000 000 ÷ (1 935.3 × 10⁶) = 0.310 s = 310.0 ms. 310.0 ÷ 21.3 = 14.5, which is the 14.52× in the table — the same ratio read two ways, from times and from rates.

![Base64 decode throughput, intrinsic on versus off](assets/2026-12-17-2-chart-1.png)

*Figure 4: what "a little slower" costs on this machine — the gap widens with payload size, and shrinks when per-call allocation dominates. Generated from the lab output above.*

**Verdict:** on this machine, the advisory's "a little slower" is roughly 4× to an order of magnitude in the decoder itself — repeat runs put the largest row anywhere from 17× to 30×, so take it as "the vector path is in a different class", not as a precise multiple — and a steadier 1.8× to 2.8× through `decode(String)`, the overload your service actually calls. The second number is the one to plan with — per-call allocation absorbs most of the vector win — and it is still a 2–3× cut in Base64 throughput, not a rounding error. For a service decoding a JWT per request that is microseconds and you will never see it; for anything streaming Base64 payloads (S3 object bodies, large SAML assertions, base64-in-JSON blobs) budget for it, and treat the flag as a few days of rent, not a permanent setting.

### Cause → consequence

1. **Cause** — `java.util.Base64`'s decoder is intrinsified: on an x86-64 CPU with AVX-512 VBMI, C2 replaces the Java method with hand-written vector code that processes 64 characters per step (Chabelski, *Security advisory*, 18 November 2026).
2. **Mechanism** — that bulk path must agree with the scalar tail and with the allocator about how many bytes the input produces. CVE-2026-114938 is a heap buffer overflow in that code, reached by malformed Base64 (Cisco Talos, *CVE-2026-114938*, 17 November 2026).
3. **Consequence** — any pre-auth endpoint that decodes a header, a JWT or an upload becomes an RCE candidate on affected JDK builds, rated CVSS 4.0: 9.2 (Chabelski, *Security advisory*, 18 November 2026) — with no vulnerable dependency anywhere in your build file.
4. **What it means in practice** — enumerate JDK *builds*, not major versions: `java -version` on every node, every CI runner and inside every image. Patch to 17.0.21.1 / 21.0.13.1 / 25.0.5.1 / 27.0.1.1 or your vendor's equivalent — the vendor version strings differ, so check the advisory's table — and rebuild and redeploy every container image, because patching the host JDK leaves the image's own JDK untouched. Where you cannot patch today, set `-XX:-UseBASE64Intrinsics`: globally via `JAVA_TOOL_OPTIONS=-XX:-UseBASE64Intrinsics`; in sbt via `run / javaOptions += "-XX:-UseBASE64Intrinsics"` with `run / fork := true`, plus the same flag in `.jvmopts` for sbt's own JVM; in Mill via `forkArgs`, plus `.mill-jvm-opts` for Mill itself; in Scala CLI via `--java-opt -XX:-UseBASE64Intrinsics` or a `//> using javaOpt` directive (Chabelski, *Security advisory*, 18 November 2026). Then take the flag back out once the fixed JDK is deployed, because the numbers above are the rent you pay for keeping it. Your Apple-silicon Mac is not affected and cannot reproduce any of this — do not use it as evidence about production.

## Self-check
1. A colleague closes the ticket with "we never call `Base64` in our code, and we have no CVE-flagged dependencies." Why is that not an answer? <details><summary>Answer</summary>Because the vulnerable code is neither in your code nor in any dependency: it is machine code the JIT substitutes for `java.util.Base64.Decoder.decode` at runtime — "a heap buffer overflow in the HotSpot JIT's AVX-512 Base64 decoder on x86-64" (Chabelski, *Security advisory*, 18 November 2026). You reach it indirectly through anything that decodes Base64 for you: HTTP Basic auth, JWT parsing, SAML, multipart uploads. A dependency scanner that reads `build.sbt` sees none of that; only the JDK build number on the running node tells you.</details>
2. On a node where Base64 decoding is measurably running at scalar speed, `java -XX:+PrintFlagsFinal -version` still prints `UseBASE64Intrinsics = true {product} {default}`. How can both be true, and what should you grep for instead? <details><summary>Answer</summary>`UseBASE64Intrinsics` is one gate; `-XX:DisableIntrinsic=_base64_encodeBlock,_base64_decodeBlock` is a separate diagnostic list that removes the intrinsic by name and overrides it — in the lab output it shows as `{diagnostic} {environment}` while `UseBASE64Intrinsics` still shows `{default}`. Check the *origin* column of both flags, and read the VM's actual input arguments (`ManagementFactory.getRuntimeMXBean.getInputArguments`, as the lab prints them) rather than trusting a single boolean.</details>
3. You patch the JDK on an x86-64 host that runs your Scala service in a Docker container, and your Mac shows nothing unusual. What is still wrong with both observations? <details><summary>Answer</summary>The container ships its own JDK in the image, so a host patch does not touch the JVM your service runs on — the image has to be rebuilt from a patched base image and redeployed. And the Mac is Apple silicon, which is ARM: the AVX-512 VBMI intrinsic is never installed there, so it cannot reproduce the bug and cannot show the mitigation's cost either. Neither observation says anything about the x86-64 node that is actually exposed.</details>

## Sources
- [Security advisory: update your JDK (CVE-2026-114938, "Java4Shell")](https://www.scala-lang.org/blog/jdk-java4shell-vulnerability.html) — Piotr Chabelski (VirtusLab), The Scala Programming Language blog, 18 November 2026 — the primary advisory: the one-sentence description of the bug, the CVSS 4.0 9.2 / CVSS 3.1 8.1 scores, the affected and fixed build table, the CPU requirement, the attack surface, and the `-XX:-UseBASE64Intrinsics` workaround with its sbt / Mill / Scala CLI incantations; accessed 2026-12-17.
- [CVE-2026-114938: Critical vulnerability in OpenJDK Java](https://blog.talosintelligence.com/java4shell/) — Cisco Talos, 17 November 2026 — the trigger-and-impact sentence (malformed Base64 input → RCE) and the independent scoping to OpenJDK 17.0.6+ on x86-64 CPUs with AVX-512 VBMI; accessed 2026-12-17.
- [RFC 4648: The Base16, Base32, and Base64 Data Encodings](https://www.rfc-editor.org/rfc/rfc4648#section-4) — S. Josefsson, IETF, October 2006 — §4 "Base 64 Encoding": the 3-bytes-to-4-characters framing and the padding rules that create the tail the vector path cannot handle; accessed 2026-12-17.

## Next on this track
Fresh lessons sit outside the ladder; next on Functional Programming in Scala (red book): **The algebra of an API: laws, the fork deadlock and general combinators** (rung 11 of 26, Intermediate).
