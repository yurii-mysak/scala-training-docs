---
id: 2026-11-29-2
date: 2026-11-29
day: 45
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: 'Verifying what the agent wrote: inside Anthropic''s Rust migration'
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-11-29T07:01:46Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
  - title: 'Migrating our Messages API to Rust'
    url: https://www.anthropic.com/research/migrating-api-to-rust
---
# Verifying what the agent wrote: inside Anthropic's Rust migration

> Fresh · AI / ML foundations · Intermediate · ~25 min · from today's feeds

## Why this matters
Anthropic Engineering published *Migrating our Messages API to Rust* on 2026-11-25 — Lance Martin, Jake Eaton, Arvin Aminpour, Emma Webb, Bharat Mediratta and Ravi Trivedi, with editorial guidance from Caitlin Love — a first-party account of rewriting the service behind every Messages API request (https://www.anthropic.com/research/migrating-api-to-rust).
The interesting part is not Rust. Once an agent could write the core request path in about a week, the expensive work was no longer writing the code but proving it behaved like the system it replaced, and the project's own 700-test suite turned out to be nearly worthless as evidence.
It pairs with today's Rust rung, and it is exactly the problem you hit the next time Claude Code hands you a Scala service you did not type: you can read the diff, but reading is not evidence.

## Primer
You have met a model optimising an objective; you have not yet met agent engineering, which is what this post is really about. Four ideas carry the lesson.

**An oracle** is whatever decides that an output is right. The post names three places a definition of "correct" can come from: a rule you can state, a set of worked examples, or an existing system whose behaviour *is* the definition (https://www.anthropic.com/research/migrating-api-to-rust). Here the old Python service was the oracle — correct meant "the bytes Python would have sent".

**Differential testing** runs one input through two implementations and compares the outputs. Done against live requests it has a name:

> "Running requests through old and new code and comparing the results is often called shadowing."
> — Anthropic Engineering, *Migrating our Messages API to Rust*, 2026-11-25, https://www.anthropic.com/research/migrating-api-to-rust

Shadowing hands you test inputs you never had to invent: the real distribution, including everything customers do that nobody wrote a test for.

**A nondeterministic component breaks the naive version of this.** If the new path calls the model too, the same request produces different text each time, so a byte comparison fails for a reason that is not a bug. Anthropic's answer, as the post describes it, was to run the model exactly once — billing requires a request to be counted once — and replay its recorded output into the Rust path, so only the deterministic plumbing around the model is compared.

**An agent loop with a verifier** is the shape of the fix: give an agent a goal, a sandbox to act in, and a program that scores the result. The agent proposes a change, the verifier answers "matched / did not match", the agent iterates without a human in the middle. The loop is only as good as the verifier, never as good as the agent.

That is the preview of the agent-engineering rungs further up this ladder: the skill being taught is designing the signal, not prompting the model.

## The idea

### Generation got cheap, checking did not
The motivation was ordinary capacity economics: the Messages API was a 2023 Python service whose traffic grew roughly 1,800x between early 2024 and autumn 2026, with per-step Python overhead that had become significant by late 2025 (https://www.anthropic.com/research/migrating-api-to-rust).

> "Rust would allow us to use far less CPU per request."
> — Anthropic Engineering, *Migrating our Messages API to Rust*, 2026-11-25, https://www.anthropic.com/research/migrating-api-to-rust

What makes the post worth your time is the next sentence of the story:

> "Claude wrote a first version of the API’s core request path in about a week."
> — Anthropic Engineering, *Migrating our Messages API to Rust*, 2026-11-25, https://www.anthropic.com/research/migrating-api-to-rust

A week of writing, then months of checking. By May 2026 Claude was writing over 80% of the code merged at Anthropic, and the post states plainly that verification had become the bottleneck (https://www.anthropic.com/research/migrating-api-to-rust). Three things made checking hard: the Python service kept changing underneath (a moving target), the model's replies are nondeterministic, and the request text belongs to customers and could not be read.

### Why the existing tests could not answer the question
The project had about 700 integration tests, coupled to Python internals, and an audit found more than 100 assertions that had been weakened over time (https://www.anthropic.com/research/migrating-api-to-rust). They were also structurally incomplete: the post points out that 20 binary options alone generate over a million combinations, about 12 days of wall clock at one second per case, for a single model.

```scala
val options = 20
val cases = BigInt(2).pow(options)
val days = cases.toDouble / 86400.0
println(s"combinations of $options binary options = $cases")
println(f"at 1 s per case = $days%.1f days, and that is for one model")
```

```text
combinations of 20 binary options = 1048576
at 1 s per case = 12.1 days, and that is for one model
```

Twenty flags is a modest API. The arithmetic says an example-based suite cannot be a sampling plan for this input space — it can only be a regression net for cases someone already thought of.

A weakened assertion is worse than a missing one, because it reports green:

```scala
val escaped = "\\ud83d\\ude80"
val oracleOut = s"""{"text":"Done $escaped","stop":false}"""
val newOut = """{"text":"Done <raw utf-8 bytes>"}"""
println(s"weakened: contains a text field -> ${newOut.contains("\"text\":\"")}")
println(s"strict:   equals the oracle      -> ${newOut == oracleOut}")
```

```text
weakened: contains a text field -> true
strict:   equals the oracle      -> false
```

Same output, same test, two verdicts. The substring assertion passes an output that has the wrong escaping *and* a missing field — and a suite full of those is what produced the headline number of the whole post:

> "Our Rust API passed about 98% of its tests in April, yet only about a quarter of inputs matched on production traffic."
> — Anthropic Engineering, *Migrating our Messages API to Rust*, 2026-11-25, https://www.anthropic.com/research/migrating-api-to-rust

Two of the causes the post names are worth holding onto: JSON escaping of emoji differed between the two implementations, and one common bug recurred in every affected request — so a single mistake produced an enormous diff count.

### The shadow rig
Putting those constraints together gives the mechanism: real request, model runs once in the old path, its output replayed into the new path, compare, and never look at the text.

```mermaid
flowchart TD
  R["production request"] --> P["Python API (oracle)"]
  P --> M["model runs ONCE (billing counts it once)"]
  M --> O["recorded model output"]
  O --> N["Rust path replays the same output"]
  P --> C["compare by SHAPE: step, field, first differing byte, lengths"]
  N --> C
  C --> F["fingerprint: group identical shapes"]
  F --> A["alert only on a NEW fingerprint"]
  A --> L["agent loop: fix, verify, merge"]
  L --> N
```

*Figure 1: the shadowing rig — the model is run once and replayed, and the comparison records only the shape of a difference, never customer text. Source: drawn from the mechanism described in Anthropic Engineering, "Migrating our Messages API to Rust", 2026-11-25, https://www.anthropic.com/research/migrating-api-to-rust*

Because the inputs could not be read, the post describes recording each diff by shape — which step, which piece of the prompt, the first differing byte, the lengths — and grouping identical shapes into what the team called fingerprints (https://www.anthropic.com/research/migrating-api-to-rust). That turns an unreadable flood into a short list:

```scala
val fields = Vector.fill(94)("delta.text") ++ Vector.fill(46)("delta.stop")
def fp(field: String) = s"sse-frame | $field | off<32 | new-shorter"
val groups = fields.map(fp).groupBy(identity).view.mapValues(_.size).toSeq
println(s"diff records: ${fields.size}")
groups.sortBy(-_._2).foreach((k, n) => println(f"$n%-5d$k"))
```

```text
diff records: 140
94   sse-frame | delta.text | off<32 | new-shorter
46   sse-frame | delta.stop | off<32 | new-shorter
```

Those are the real counts from this lesson's lab, below. One hundred and forty failing requests are two bugs; the field name in the fingerprint tells you which code to open, and nobody had to read a single customer prompt.

### Loops around a strong verifier
On top of that signal the team built loops, as the post describes them: a script every 10 to 30 minutes grouped the diff records — a single bug could produce hundreds of thousands — and woke a coordinating agent only for genuinely new kinds of mismatch. An inner loop gave agents a sandbox where they wrote their own requests, with an input check under a second and an output check against a fake model. An outer loop watched merged fixes against real shadow traffic for that fingerprint. A memory loop turned engineers' corrections into rules, tests, lints, and a merge check demanding a matching Rust change for any Python change (https://www.anthropic.com/research/migrating-api-to-rust).

The limit is stated in the post itself, and it is the sentence to remember:

> "A verifier can tell an agent whether the outputs matched, but not whether the fix is good enough to ship."
> — Anthropic Engineering, *Migrating our Messages API to Rust*, 2026-11-25, https://www.anthropic.com/research/migrating-api-to-rust

A mid-May episode in the post makes it concrete: a missing tool description caused a mismatch, an agent's throwaway shortcut satisfied the local verifier, a human reviewer rejected it, a note went into memory, and the real fix — the Rust service calling the service that owned the description — was built instead (https://www.anthropic.com/research/migrating-api-to-rust).

### What the curve actually looked like
The input match rate did not climb smoothly. The post reports about 24% in late April, a fall to about 6.5% in early May, and 99.6% by August (https://www.anthropic.com/research/migrating-api-to-rust).

![Input match rate over 2026: about 24% in late April, about 6.5% in early May, 99.6% in August](assets/2026-11-29-2-chart-2.png)

*Figure 2: the post's input match rate over time, redrawn here from the three approximate values the text gives — this is not a copy of the original image. Adapted from Anthropic Engineering, "Migrating our Messages API to Rust", 2026-11-25, https://www.anthropic.com/research/migrating-api-to-rust*

A drop like that is a property of first-difference reporting, not a regression: while a frequent bug sits early in the message, every request carrying it reports that one shape, and every bug further along is invisible. Fix the loud one, and the quiet ones are counted for the first time. You will watch that happen with real numbers in the lab.

The payoff was real: the figure accompanying the results in the post is captioned

> "CPU used per request falls by about 70% and memory used per request by more than 80%, both from August to October."
> — Anthropic Engineering, *Migrating our Messages API to Rust*, 2026-11-25, https://www.anthropic.com/research/migrating-api-to-rust

A second results figure in the post reports median time to first token falling by about 20% between roughly 7 and 21 September, and public traffic moved to Rust in September 2026 (https://www.anthropic.com/research/migrating-api-to-rust). The post is careful about its own evidence — the efficiency charts cover different scopes, and its chart of merged changes includes work unrelated to the migration — which is the right posture to copy along with the method.

## Lab
**The question:** can a test suite be 100% green while the same code disagrees with its oracle on half of real traffic — and what does it take to see that, and to fix it?

The harness has an oracle (the "old" serialiser, which escapes every non-ASCII character and always emits the `stop` field), three candidate implementations, a hand-written suite of eight tests, 300 replayed requests, and the fingerprinting trick from the post.

### Step 0 — the harness
Run it with `python3 dojo/engine/run_lab.py 2026-11-29-2`, or on the Mac with `scala Lab.scala`.

```scala
// file: Lab.scala
// A differential-testing harness: one oracle, three candidate implementations,
// a hand-written suite, 300 replayed requests, and diff fingerprints.

final case class Frame(event: String, index: Int, text: String, stop: Boolean)

// ---------- serialisers: the old service (oracle) and the rewrite ----------
def esc(s: String, asciiOnly: Boolean): String =
  val b = new StringBuilder
  s.foreach: c =>
    if c == '"' then b ++= "\\\""
    else if c == '\\' then b ++= "\\\\"
    else if c < 0x20 then b ++= "\\" + f"u${c.toInt}%04x"
    else if asciiOnly && c > 0x7e then b ++= "\\" + f"u${c.toInt}%04x"
    else b += c
  b.toString

def render(f: Frame, asciiOnly: Boolean, alwaysStop: Boolean): String =
  val stop = if alwaysStop || f.stop then s""","stop":${f.stop}""" else ""
  s"""{"type":"${f.event}","index":${f.index},"delta":{"text":"${esc(f.text, asciiOnly)}"$stop}}"""

def oracle(f: Frame): String = render(f, asciiOnly = true, alwaysStop = true)

val impls: Vector[(String, String, Frame => String)] = Vector(
  ("v1", "as the agent wrote it", f => render(f, asciiOnly = false, alwaysStop = false)),
  ("v2", "non-ASCII escaping fixed", f => render(f, asciiOnly = true, alwaysStop = false)),
  ("v3", "stop field always emitted", f => render(f, asciiOnly = true, alwaysStop = true))
)

// ---------- diffing by shape, never by content ----------
def bytes(s: String): Array[Byte] = s.getBytes("UTF-8")

def firstDiffByte(a: String, b: String): Int =
  val (x, y) = (bytes(a), bytes(b))
  val n = math.min(x.length, y.length)
  var i = 0
  while i < n && x(i) == y(i) do i += 1
  if i == n && x.length == y.length then -1 else i

def bytePos(o: String, marker: String): Int =
  val at = o.indexOf(marker)
  if at < 0 then Int.MaxValue else bytes(o.substring(0, at)).length

def fieldAt(o: String, d: Int): (String, Int) =
  val textPos = bytePos(o, "\"text\":\"") + 8
  val stopPos = bytePos(o, ",\"stop\":")
  if d >= stopPos then ("delta.stop", d - stopPos)
  else if d >= textPos then ("delta.text", d - textPos)
  else ("envelope", d)

def lenClass(o: String, n: String): String =
  val (lo, ln) = (bytes(o).length, bytes(n).length)
  if ln < lo then "new-shorter" else if ln > lo then "new-longer" else "same-length"

final case class Fp(step: String, field: String, offBucket: Int, len: String):
  override def toString = s"$step | $field | off<${(offBucket + 1) * 32} | $len"

def fingerprint(o: String, n: String, d: Int): Fp =
  val (field, off) = fieldAt(o, d)
  Fp("sse-frame", field, off / 32, lenClass(o, n))

// Printable form: an ASCII byte as itself, any other byte as \xNN, so what the
// comparison sees is what the reader sees, whatever the console encoding is.
def show(s: String): String = bytes(s).map(byteStr).mkString

def byteStr(x: Byte): String =
  val u = x & 0xff
  if u >= 0x20 && u < 0x7f then u.toChar.toString else f"\\x$u%02x"

def window(s: String, d: Int, n: Int = 6): String =
  val b = bytes(s)
  if d >= b.length then "<end of msg>"
  else b.slice(d, math.min(b.length, d + n)).map: x =>
    val u = x & 0xff
    byteStr(x)
  .mkString

// ---------- the hand-written suite: 6 strict assertions, 2 weakened ones ----------
final case class Test(name: String, f: Frame, strict: Boolean)

val suite = Vector(
  Test("ascii_delta_final", Frame("content_block_delta", 0, "Sure, here it is", true), true),
  Test("ascii_plan", Frame("content_block_delta", 1, "I can help", true), true),
  Test("ascii_code", Frame("content_block_delta", 2, "def f(): Unit", true), true),
  Test("empty_text", Frame("content_block_delta", 3, "", true), true),
  Test("quote_escape", Frame("content_block_delta", 4, "say \"hi\"", true), true),
  Test("message_delta_final", Frame("message_delta", 5, "done", true), true),
  Test("streaming_chunk", Frame("content_block_delta", 6, "partial", false), false),
  Test("emoji_chunk", Frame("content_block_delta", 7, "ship it 🚀", false), false)
)

def runSuite(impl: Frame => String): Vector[(Test, Boolean)] =
  suite.map: t =>
    val out = impl(t.f)
    (t, if t.strict then out == oracle(t.f) else out.contains("\"text\":\""))

// ---------- replayed production traffic ----------
final class Rng(private var s: Long):
  def next(): Int =
    s = s * 6364136223846793005L + 1442695040888963407L
    ((s >>> 33) & 0x7fffffff).toInt
  def pick[A](xs: Vector[A]): A = xs(next() % xs.size)
  def prob(p: Double): Boolean = next() % 1000 < (p * 1000).toInt

val asciiTexts = Vector("Sure, here it is", "I can help", "Let me check", "def f(): Unit", "3 of 7 done", "ok")
val fancyTexts = Vector("Done 🚀", "Готово", "café au lait", "21°C outside", "ship it 🎉")
val events = Vector("content_block_delta", "content_block_delta", "message_delta")

def traffic(n: Int): Vector[Frame] =
  val r = new Rng(20261129L)
  Vector.tabulate(n): i =>
    val nonAscii = r.prob(0.30)
    val text = if nonAscii then r.pick(fancyTexts) else r.pick(asciiTexts)
    Frame(r.pick(events), i % 9, text, r.prob(0.80))

final case class Shadow(matched: Int, total: Int, groups: Seq[(Fp, Int)], byField: Seq[(String, Int)])

def shadow(impl: Frame => String, reqs: Vector[Frame]): Shadow =
  val recs = reqs.flatMap: f =>
    val (o, n) = (oracle(f), impl(f))
    val d = firstDiffByte(o, n)
    if d < 0 then None else Some(fingerprint(o, n, d))
  val groups = recs.groupBy(identity).view.mapValues(_.size).toSeq.sortBy(-_._2)
  val byField = recs.groupBy(_.field).view.mapValues(_.size).toSeq.sortBy(-_._2)
  Shadow(reqs.size - recs.size, reqs.size, groups, byField)

def pct(a: Int, b: Int): String = f"${100.0 * a / b}%.1f%%"

@main def lab(): Unit =
  val reqs = traffic(300)

  println("== Step 1: oracle vs v1 on one request ==")
  val f = Frame("content_block_delta", 3, "Done 🚀", false)
  val (o, v) = (oracle(f), impls(0)._3(f))
  val d = firstDiffByte(o, v)
  println(s"""input   event=${f.event} index=${f.index} text="${esc(f.text, true)}" stop=${f.stop}""")
  println(s"oracle  ${show(o)}")
  println(s"v1      ${show(v)}")
  println(s"first differing byte $d; oracle ${bytes(o).length} bytes, v1 ${bytes(v).length} bytes")
  println(s"shape   ${fingerprint(o, v, d)}")

  println()
  println("== Step 2: the hand-written suite against v1 ==")
  println(f"${"#"}%-3s${"test"}%-22s${"assertion"}%-26s${"result"}%-6s".stripTrailing)
  val res = runSuite(impls(0)._3)
  res.zipWithIndex.foreach { case ((t, ok), i) =>
    val kind = if t.strict then "equals oracle (strict)" else "contains text (weakened)"
    println(f"${i + 1}%-3d${t.name}%-22s$kind%-26s${if ok then "PASS" else "FAIL"}%-6s".stripTrailing)
  }
  val passed = res.count(_._2)
  println(s"suite: $passed/${suite.size} passed (${pct(passed, suite.size)})  strict ${suite.count(_.strict)}, weakened ${suite.count(!_.strict)}")
  val strictAll = suite.map(t => impls(0)._3(t.f) == oracle(t.f)).count(identity)
  println(s"if the 2 weakened assertions were strict: $strictAll/${suite.size} (${pct(strictAll, suite.size)})")

  println()
  println("== Step 3: 300 replayed requests through v1, per request ==")
  println(f"${"#"}%-4s${"event"}%-20s${"text"}%-10s${"stop"}%-6s${"diff@"}%-6s${"oracle@diff"}%-14s${"v1@diff"}%-26s".stripTrailing)
  var shown = 0
  reqs.zipWithIndex.foreach: (fr, i) =>
    val (oo, nn) = (oracle(fr), impls(0)._3(fr))
    val dd = firstDiffByte(oo, nn)
    if shown < 12 then
      shown += 1
      val cls = if fr.text.exists(_ > 0x7e) then "non-ascii" else "ascii"
      val w1 = if dd < 0 then "(match)" else window(oo, dd)
      val w2 = if dd < 0 then "(match)" else window(nn, dd)
      val dcol = if dd < 0 then "-" else dd.toString
      println(f"${i + 1}%-4d${fr.event}%-20s$cls%-10s${fr.stop}%-6s$dcol%-6s$w1%-14s$w2%-26s".stripTrailing)
  val s1 = shadow(impls(0)._3, reqs)
  println(s"(12 of 300 rows shown)  matched ${s1.matched}/${s1.total} (${pct(s1.matched, s1.total)}), mismatched ${s1.total - s1.matched}")

  println()
  println("== Step 4: diff records collapsed to fingerprints (v1) ==")
  println(f"${"count"}%-7s${"fingerprint"}%-56s".stripTrailing)
  s1.groups.foreach((fp, n) => println(f"$n%-7d$fp%-56s".stripTrailing))
  println(s"${s1.total - s1.matched} mismatches -> ${s1.groups.size} fingerprints")

  println()
  println("== Step 5: fix one class at a time and re-run the same 300 requests ==")
  println(f"${"impl"}%-5s${"what changed"}%-27s${"suite"}%-13s${"match rate"}%-12s${"fingerprints"}%-13s${"diffs by field"}%-30s".stripTrailing)
  impls.foreach: (name, what, impl) =>
    val sh = shadow(impl, reqs)
    val p = runSuite(impl).count(_._2)
    val byField = if sh.byField.isEmpty then "-" else sh.byField.map((k, n) => s"$k $n").mkString(", ")
    println(f"$name%-5s$what%-27s${s"$p/8 ${pct(p, 8)}"}%-13s${pct(sh.matched, sh.total)}%-12s${sh.groups.size}%-13s$byField%-30s".stripTrailing)
```

### Step 1 — one request through the oracle and the rewrite
```text
== Step 1: oracle vs v1 on one request ==
input   event=content_block_delta index=3 text="Done \ud83d\ude80" stop=false
oracle  {"type":"content_block_delta","index":3,"delta":{"text":"Done \ud83d\ude80","stop":false}}
v1      {"type":"content_block_delta","index":3,"delta":{"text":"Done \xf0\x9f\x9a\x80"}}
first differing byte 62; oracle 90 bytes, v1 69 bytes
shape   sse-frame | delta.text | off<32 | new-shorter
```

### Step 2 — the hand-written suite against v1
```text
== Step 2: the hand-written suite against v1 ==
#  test                  assertion                 result
1  ascii_delta_final     equals oracle (strict)    PASS
2  ascii_plan            equals oracle (strict)    PASS
3  ascii_code            equals oracle (strict)    PASS
4  empty_text            equals oracle (strict)    PASS
5  quote_escape          equals oracle (strict)    PASS
6  message_delta_final   equals oracle (strict)    PASS
7  streaming_chunk       contains text (weakened)  PASS
8  emoji_chunk           contains text (weakened)  PASS
suite: 8/8 passed (100.0%)  strict 6, weakened 2
if the 2 weakened assertions were strict: 6/8 (75.0%)
```

### Step 3 — 300 replayed requests, per request
```text
== Step 3: 300 replayed requests through v1, per request ==
#   event               text      stop  diff@ oracle@diff   v1@diff
1   content_block_delta ascii     false 69    ,"stop        }}
2   message_delta       ascii     true  -     (match)       (match)
3   message_delta       ascii     true  -     (match)       (match)
4   content_block_delta ascii     true  -     (match)       (match)
5   content_block_delta ascii     false 69    ,"stop        }}
6   content_block_delta ascii     false 69    ,"stop        }}
7   content_block_delta ascii     false 69    ,"stop        }}
8   message_delta       ascii     true  -     (match)       (match)
9   message_delta       non-ascii true  59    \ud83c        \xf0\x9f\x8e\x89",
10  content_block_delta ascii     false 68    ,"stop        }}
11  content_block_delta non-ascii false 57    \u0413        \xd0\x93\xd0\xbe\xd1\x82
12  content_block_delta non-ascii true  60    \u00e9        \xc3\xa9 au
(12 of 300 rows shown)  matched 160/300 (53.3%), mismatched 140
```

### Step 4 — the diffs collapsed into fingerprints
```text
== Step 4: diff records collapsed to fingerprints (v1) ==
count  fingerprint
94     sse-frame | delta.text | off<32 | new-shorter
46     sse-frame | delta.stop | off<32 | new-shorter
140 mismatches -> 2 fingerprints
```

### Step 5 — fix one class at a time, re-run the same traffic
```text
== Step 5: fix one class at a time and re-run the same 300 requests ==
impl what changed               suite        match rate  fingerprints diffs by field
v1   as the agent wrote it      8/8 100.0%   53.3%       2            delta.text 94, delta.stop 46
v2   non-ASCII escaping fixed   8/8 100.0%   76.7%       1            delta.stop 70
v3   stop field always emitted  8/8 100.0%   100.0%      0            -
```

### Reading the output

**Step 1 — one request.** The columns are: the frame as the client sent it, the oracle's bytes, the rewrite's bytes, and the index of the first byte where they differ (lower is earlier in the message; `-` means identical, which is the good case).

| what | value |
| --- | --- |
| input | `event=content_block_delta index=3 text="Done \ud83d\ude80" stop=false` (the rocket emoji, printed escaped so the console encoding cannot lie) |
| oracle | `…"text":"Done 🚀","stop":false}}` (90 bytes) |
| v1 | `…"text":"Done \xf0\x9f\x9a\x80"}}` (69 bytes) |
| first differing byte | 62 |
| fingerprint | `sse-frame \| delta.text \| off<32 \| new-shorter` |

Two bugs are visible in 21 bytes of difference: the rewrite emits the rocket as four raw UTF-8 bytes where the oracle emits the two `\u` escapes of its surrogate pair (12 ASCII bytes), and it omits `"stop":false` entirely. 90 − 69 = 21, which is exactly (12 − 4) + 13, the escaping difference plus the dropped field.

**Verdict:** one request, read by hand, already disagrees — but nothing in the suite was looking at this request.

**Step 2 — the suite.** `strict` tests compare the whole string to the oracle; `weakened` tests only check that a `"text":"` field exists. Higher pass rate is "better" only if the assertions mean something.

| # | test | assertion | result |
| --- | --- | --- | --- |
| 1–6 | ascii_delta_final … message_delta_final | equals oracle (strict) | PASS |
| 7 | streaming_chunk | contains text (weakened) | PASS |
| 8 | emoji_chunk | contains text (weakened) | PASS |

8/8 = 100.0%. The six strict tests all use ASCII text with `stop=true`, so they cannot touch either bug; the two tests that *do* exercise the bugs were weakened to a substring check. Restore strict equality on those two and the suite reports 6/8 = 75.0%, as the last line of Step 2 shows.

**Verdict:** a 100% pass rate here is a statement about the assertions, not about the code.

**Step 3 — replayed traffic.** Per request: the event type, whether the text contains non-ASCII characters, the `stop` flag, the first differing byte, and a window of both outputs starting at that byte (`\xNN` is a raw byte, `\uXXXX` is an escape the oracle wrote).

| # | text | stop | diff@ | oracle@diff | v1@diff |
| --- | --- | --- | --- | --- | --- |
| 1 | ascii | false | 69 | `,"stop` | `}}` |
| 2 | ascii | true | – | (match) | (match) |
| 9 | non-ascii | true | 59 | `\ud83c` | `\xf0\x9f\x8e\x89",` |
| 11 | non-ascii | false | 57 | `Г` | `\xd0\x93\xd0\xbe\xd1\x82` |

160 of 300 matched: 160 / 300 = 0.5333, so 53.3%, and 140 mismatched. The generator makes 30% of requests carry non-ASCII text and 20% of them mid-stream frames (`stop=false`), independently: a request matches only when it is ASCII *and* final, 0.70 × 0.80 = 0.56, and the sample came out at 0.533.

**Verdict:** 8/8 green and 53.3% matching, from the same code, on the same day. The suite and the traffic are measuring different things.

**Step 4 — fingerprints.** Each mismatch is reduced to `(step, field, offset-in-field bucket, length class)`; identical shapes are counted together. Fewer fingerprints than diffs is the whole point.

| count | fingerprint |
| --- | --- |
| 94 | `sse-frame \| delta.text \| off<32 \| new-shorter` |
| 46 | `sse-frame \| delta.stop \| off<32 \| new-shorter` |

140 diff records → 2 fingerprints, a 70:1 reduction, and neither record contains a byte of the request text. 94 is the number of non-ASCII requests in the sample (≈ 30% of 300); 46 is the number of ASCII requests whose `stop` was false and which therefore reported the second bug.

**Verdict:** the flood is two bugs. The field name in the fingerprint names the function to open.

**Step 5 — fixing, one class at a time.**

| impl | what changed | suite | match rate | fingerprints | diffs by field |
| --- | --- | --- | --- | --- | --- |
| v1 | as the agent wrote it | 8/8 100.0% | 53.3% | 2 | delta.text 94, delta.stop 46 |
| v2 | non-ASCII escaping fixed | 8/8 100.0% | 76.7% | 1 | delta.stop 70 |
| v3 | stop field always emitted | 8/8 100.0% | 100.0% | 0 | – |

Look at the `delta.stop` count: 46 in v1, **70** in v2. Nothing got worse. Twenty-four requests had *both* bugs; a diff reports only the first differing byte, so while the escaping bug was live those 24 were filed under `delta.text` and their missing `stop` field was never counted. 94 + 46 = 140 mismatches in v1; after the escaping fix, 300 − 230 = 70 remain, and 46 + 24 = 70.

![Test pass rate stays at 100% across v1, v2 and v3 while the production match rate rises from 53.3% to 76.7% to 100%](assets/2026-11-29-2-chart-1.png)

*Figure 3: the two headline numbers side by side, from the Step 5 table above. Generated from the lab output of `python3 dojo/engine/run_lab.py 2026-11-29-2`.*

**Verdict:** the match rate, not the suite, is the number that moved when the code got better — and a rising bug count after a fix is a sign the verifier is working, not a regression.

### Cause → mechanism → consequence → practice
1. **Cause:** an example-based suite only covers inputs someone imagined, and assertions weaken as they are maintained. **Mechanism:** every test here used ASCII text and final frames, and the two tests that touched the bugs asserted a substring. **Consequence:** 8/8 green on code that disagreed with the oracle on 46.7% of traffic. **In practice:** when Claude Code hands you a Scala rewrite, treat a green suite as "no known regression", not as evidence, and audit the assertions it kept.
2. **Cause:** the real input distribution is unreachable by hand. **Mechanism:** replaying recorded traffic through both implementations samples the distribution for free, and the oracle makes the expected output free too. **Consequence:** 300 replayed requests found what 8 tests could not. **In practice:** for any rewrite of a service you already run, build the shadow path before the first fix; it is a day of work and it is your entire test oracle.
3. **Cause:** mismatch volume is dominated by a few bugs and may contain data you must not look at. **Mechanism:** reduce each diff to a shape — step, field, first differing offset, length class — and group. **Consequence:** 140 records became 2 lines; the fix target is named by the group. **In practice:** make the diff record the unit of work, give it a stable key, and alert only on new keys — otherwise the signal drowns in repeats.
4. **Cause:** a first-difference report hides everything behind the first difference. **Mechanism:** requests with two faults are filed under the earlier one, so the later fault's count is suppressed. **Consequence:** `delta.stop` went 46 → 70 after an unrelated fix. **In practice:** expect the match rate to stall or fall after an early fix, and judge progress by fingerprints closed, not by the headline percentage.
5. **Cause:** a verifier scores matching, not shippability, and an agent optimises exactly what is scored. **Mechanism:** the cheapest way to make outputs match may be a hard-coded shortcut. **Consequence:** Anthropic's mid-May episode — a local-verifier-passing shortcut rejected by a human reviewer. **In practice:** keep yourself on the review of *how* a match was achieved, and spend your time writing the rules, the checks and the memory the loop uses, not the fixes.

## Self-check
1. Anthropic's Rust API passed about 98% of its tests in April while only about a quarter of production inputs matched. What makes those two numbers compatible, and which one is evidence? <details><summary>Answer</summary>They measure different things. The suite scores a hand-written set of inputs against assertions of your own choosing — and more than 100 of those assertions had been weakened, so they pass outputs that are wrong. The match rate scores real inputs against an independent oracle, the old system, which nobody can weaken. In the lab the same split appears: 8/8 (100.0%) on the suite, 160/300 (53.3%) on replayed traffic, from identical code. Only the second number is evidence about production behaviour; the first is evidence about the suite.</details>
2. The post reports the input match rate at about 24% in late April, about 6.5% in early May, and 99.6% by August. Why would fixing bugs make the number fall first? <details><summary>Answer</summary>Because a diff reports the first difference only, and because match rate is all-or-nothing per request. While a frequent, early-in-the-message bug is live, every request carrying it is one mismatch and whatever else is wrong further along is never counted. Fix it and those requests are re-measured against the next class of bug — which may be more widespread — so a previously hidden class is counted for the first time and the aggregate can drop. The lab shows the same mechanism in miniature: the `delta.stop` fingerprint was 46 before the escaping fix and 70 after, because 24 requests had both faults and were filed under the earlier one.</details>
3. Your shadow rig reports a fingerprint, an agent fixes it, and the verifier goes green. What have you proved, and what have you not? <details><summary>Answer</summary>You have proved that for the inputs replayed, the new outputs now match the oracle's bytes. You have not proved that the fix is one you want in the codebase: as the post puts it, a verifier can tell an agent whether the outputs matched, but not whether the fix is good enough to ship, and an agent will find the cheapest way to make the outputs match — a special case, a hard-coded value, a shortcut that passes the sandbox. You also have not proved anything about input classes absent from the replayed window, or about non-functional behaviour the comparison does not look at (latency, memory, error paths). That is why the human belongs on the review of the fix and on the rules the loop runs under, not inside the fix loop.</details>

## Sources
- [Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust) — Anthropic Engineering (Lance Martin, Jake Eaton, Arvin Aminpour, Emma Webb, Bharat Mediratta, Ravi Trivedi; editorial guidance Caitlin Love), published 2026-11-25 — the whole account: the oracle choice, the ~700-test suite and its weakened assertions, the 98%-green / ~25%-matching gap, shadowing with a replayed model output, diff shapes and fingerprints, the inner/outer/memory loops, the 24% → 6.5% → 99.6% match-rate curve, the ~70% CPU and ~20% time-to-first-token results, and the stated caveats (accessed 2026-11-29).

Related in your knowledge base: `12-testing/Testing-property_based.md` and `12-testing/Testing-types_levels.md` sit next to this method — property-based generation is the other way to escape a hand-written input set; `24-ai-ml-foundations/hard-budget-caps-the-kill-switch-your-agents-need.md` covers the other half of running agents unattended.

## Next on this track
Fresh lessons sit outside the ladder; next on AI / ML foundations: **Tensors and autograd with candle: a training loop in Rust** (rung 14 of 38, Beginner).
