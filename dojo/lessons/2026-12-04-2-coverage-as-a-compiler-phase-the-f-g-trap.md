---
id: 2026-12-04-2
date: 2026-12-04
day: 50
slot: fresh
track: fresh
domain: fp-scala
rung: null
level: I
title: 'Coverage as a compiler phase: the f(g()) trap'
est_min: 20
files_to: 02-functional-programming
status: sent
sent_at: 2026-12-04T07:00:24Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources: []
---
# Coverage as a compiler phase: the f(g()) trap

> Fresh · Functional Programming in Scala (red book) · Intermediate · ~20 min · from today's feeds

## Why this matters
Today's item is a Scala Center post by Anatolii Kmetiuk, published Tuesday 17 November 2026, reporting a year of Sovereign Tech Fund work to make Scoverage — Scala's code-coverage tooling — reliable on Scala 3.
The claim travels well beyond Scala: your coverage tool is not a passive observer, it is a compiler phase that rewrites your program before the JVM ever sees it, and a rewrite can change what the program means. A coverage number is therefore itself a measurement that has to be validated.
You spent years as a QA lead signing off on coverage gates; this lesson gives you the failure mode those gates can hide, a 10-call lab that reproduces it in Scala 3, and the Scala Center's answer — run the entire compiler test suite with coverage switched on and see what breaks.

## Primer
**A compiler phase pipeline.** The Scala 3 compiler (dotty) does not translate source to bytecode in one pass. It runs an ordered list of *phases*, each taking the program as a tree and handing a modified tree to the next. The official contributor documentation groups them as `frontendPhases ::: picklerPhases ::: transformPhases ::: backendPhases`: the parser "reads source programs and generates untyped abstract syntax trees", the typer turns those into typed trees, the posttyper performs "checks and cleanups that require a fully typed program", later phases run the pattern matcher and refchecks, erasure "translates all types into types supported directly by the JVM", and the backend emits classfiles (Scala 3 contributor docs, "Compiler Phases", `frontendPhases`/`transformPhases`). The order is fixed, and every phase is written assuming the shape of tree the phases before it produced.

**Instrumentation.** To instrument a program is to rewrite its tree so that it does something extra when it runs — here, call a small side-effecting function (a *probe*) that records "this statement executed". The probe is not in your source; the compiler puts it there. Everything the phase inserts is real code that the later phases must then handle like any other code.

**Statement coverage.** The number a coverage tool reports is the fraction of recorded statements whose probe fired at least once during the test run. The post defines it plainly:

> "Code coverage makes such gaps visible by recording which statements and branches execute during a test run."
>
> — Anatolii Kmetiuk, Scala Center, *Scoverage Hardening in Scala 3: Results and Next Steps*, 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html

So "80% covered" means: 80% of the probes the compiler planted fired. Whether a probe firing really means its statement executed is exactly what today's lesson is about.

## The idea

### Coverage is a phase, not a profiler
Unlearn the model of a coverage tool as an outside observer watching your program run. In Scala 3 it is part of the compiler:

> "The compiler implements coverage as a phase that rewrites the program after type checking."
>
> — Anatolii Kmetiuk, Scala Center, *Scoverage Hardening in Scala 3: Results and Next Steps*, 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html

And its position in the pipeline is the source of all the trouble:

> "Coverage sits early in the compiler phase pipeline. Its transformations therefore interact with many later phases, especially those implementing the capture calculus."
>
> — Anatolii Kmetiuk, Scala Center, *Scoverage Hardening in Scala 3: Results and Next Steps*, 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html

Early means the coverage phase edits trees still full of high-level Scala: by-name parameters, inline methods, quotes, pattern matches, and the capture-tracking annotations of the capture calculus. Every phase after it then has to cope with the probes it inserted. A phase that runs late need only be correct about erased, Java-shaped trees; one that runs early must be correct about the whole language and about every later phase's expectations.

```mermaid
flowchart TD
  A["parser: source text to untyped trees"] --> B["typer: untyped trees become typed trees"]
  B --> C["posttyper: checks that need a fully typed program"]
  C --> D["coverage: rewrite the typed tree, insert probes"]
  D --> E["pickler and inlining: TASTy, inline expansion"]
  E --> F["transform phases: pattern matcher, refchecks, capture calculus"]
  F --> G["erasure: only types the JVM understands"]
  G --> H["backend: JVM classfiles"]
```

*Figure 1: coverage runs just after type checking, so every phase below it must handle the probes it planted. Adapted from Anatolii Kmetiuk, "Scoverage Hardening in Scala 3: Results and Next Steps", 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html*

### The f(g()) trap
Here is the whole problem in one expression. The post starts from `f(g())` and shows the obvious rewrite:

```
probe('f')
f({probe('g'); g()})
```

The bug is immediate: the probe for `f` fires *before* the argument is evaluated, and in a strict language the argument is evaluated before `f` is entered. The post says what happens next: "However, if `g()` throws an exception, `f` is never called." Done by hand in Scala 3:

```scala
val probes = scala.collection.mutable.ArrayBuffer.empty[String]
def probe(id: String): Unit = probes += id
def g(): String = throw new NoSuchElementException("key not found: user")
def f(v: String): Int = v.length
try
  probe("f")
  f({ probe("g"); g() })
catch case e: NoSuchElementException => println(s"g threw: ${e.getMessage}")
println(s"coverage says these ran: ${probes.mkString(",")}")
```

```text
g threw: key not found: user
coverage says these ran: f,g
```

`f` never executed — control left through the exception while evaluating its argument — yet the coverage report lists it as covered. This is a false positive in the one direction that matters: a coverage gate exists to find code no test touches, and here it certifies code no test touched.

### Evaluation order is part of the program's meaning
The exception is the loud case. The quiet case is worse, because nothing fails. Even when `g()` returns normally, the naive instrumentation has reordered the observable events:

```
probe('g')
val liftedG = g()
probe('f')
f(liftedG)
```

That is the post's corrected form, introduced with the reason for it:

> "Coverage needs to preserve evaluation order, so in reality it needs to “lift” the argument `g()` to a val:"
>
> — Anatolii Kmetiuk, Scala Center, *Scoverage Hardening in Scala 3: Results and Next Steps*, 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html

Compare the probe order with the real execution order, first in the naive form with `g()` returning normally:

```scala
val p2 = scala.collection.mutable.ArrayBuffer.empty[String]
val r2 = scala.collection.mutable.ArrayBuffer.empty[String]
def probe2(id: String): Unit = p2 += id
def g2(): String = { r2 += "g"; "db1" }
def f2(v: String): Int = { r2 += "f"; v.length }
probe2("f")
f2({ probe2("g"); g2() })
println(s"probe order: ${p2.mkString(",")}")
println(s"real order:  ${r2.mkString(",")}")
```

```text
probe order: f,g
real order:  g,f
```

The probes claim `f` ran before `g`; the program ran `g` before `f`. Nothing crashed, no test failed, and the recorded history of the program is simply wrong. Now the lifted form:

```scala
val p3 = scala.collection.mutable.ArrayBuffer.empty[String]
val r3 = scala.collection.mutable.ArrayBuffer.empty[String]
def probe3(id: String): Unit = p3 += id
def g3(): String = { r3 += "g"; "db1" }
def f3(v: String): Int = { r3 += "f"; v.length }
probe3("g")
val liftedG = g3()
probe3("f")
f3(liftedG)
println(s"probe order: ${p3.mkString(",")}")
println(s"real order:  ${r3.mkString(",")}")
```

```text
probe order: g,f
real order:  g,f
```

Lifting the argument to a `val` makes the probe sequence equal the execution sequence, and it puts `probe("f")` after the point where `g()` can throw, killing the false positive too. One rewrite fixes both symptoms, because they were one bug: the naive form moved an effect across an evaluation boundary.

```mermaid
flowchart TD
  S["source expression f of g of nothing"] --> N["naive: probe f, then evaluate the argument"]
  S --> L["lifted: probe g, bind the value, probe f"]
  N --> N1["case 1, argument throws: f recorded, f never ran"]
  N1 --> N2["case 2, argument returns: probes f then g, real g then f"]
  L --> L1["case 1, argument throws: only g recorded, the truth"]
  L1 --> L2["case 2, argument returns: probes g then f, matches reality"]
```

*Figure 2: the same expression under two probe placements; under each, the two cases are alternatives, not a sequence. Source: the f(g()) example in Anatolii Kmetiuk, "Scoverage Hardening in Scala 3: Results and Next Steps", 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html*

This is a lesson about purity in disguise. `probe(id)` exists only for its side effect, and the substitution model says you may replace an expression by its value without changing meaning — true of `f(g())` until you staple an effect into the middle of it. The lift restores the property by giving the effect a name and a position: evaluate, bind, record, then call.

### How you earn trust in a rewrite
Scoverage had its own tests; they were not enough, and the post says why: "Before the hardening work, Scoverage was tested by a dedicated suite of coverage tests. However, it failed to test it in interaction with other features." A phase that sits early interacts with everything, so testing it in isolation tests the least interesting part of it.

The fix was to borrow a test suite large enough to contain those interactions — the Scala 3 compiler's own:

> "The idea is, what compiles without coverage, should also compile with coverage, the runtime behavior should be the same, modulo coverage recording."
>
> — Anatolii Kmetiuk, Scala Center, *Scoverage Hardening in Scala 3: Results and Next Steps*, 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html

That is a differential-testing oracle: the suite already encodes correct behaviour, so turning coverage on turns every existing test into a coverage test. The team then ratcheted: "First, we enabled coverage on a test group and recorded failing tests in a dedicated exclusion list" — a list that shrinks as root causes are fixed, so the suite stays green while the debt is paid down. The result it reports:

> "As of the start October 2026, 7,793 out of 7,828 test cases passed with coverage enabled, a 99.55% pass rate. During the work, we have fixed 95 breakages."
>
> — Anatolii Kmetiuk, Scala Center, *Scoverage Hardening in Scala 3: Results and Next Steps*, 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html

And the ratchet is now bolted to CI, which is the part that keeps it from rotting: "The coverage-enabled compiler tests now run on every pull request", while "Nightly and release-tag builds also compile selected projects from the compiler repository with coverage enabled," (Anatolii Kmetiuk, Scala Center, 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html).

### The trade-off: instrument early or instrument late
Instrumenting early makes the reports readable: the tree still looks like the source, so a probe maps cleanly onto a line and a statement. The price is the interaction surface of Figure 1, and the post's own next step is to move the other way:

> "One possible direction is moving instrumentation later in the phase pipeline, after more of the language’s high-level constructs have been processed."
>
> — Anatolii Kmetiuk, Scala Center, *Scoverage Hardening in Scala 3: Results and Next Steps*, 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html

Later means fewer constructs left to get wrong and fewer phases downstream to annoy, at the cost of a tree further from the source, making "which line is this?" harder to answer. The post points at https://github.com/scala/scala3/pull/26895 for the ongoing exploration and adds that "Further work would be to review and redesign the architecture to reduce these interactions."

## Lab
**The question:** on a run where the argument sometimes throws, how many statements does naive instrumentation report as covered that never actually executed — and does lifting the argument to a `val` remove every one of them?

The lab is the `f(g())` rewrite done by hand, both ways, over ten calls, with a second set of counters recording the ground truth of what really ran. `probe(id)` stands in for what the compiler's coverage phase injects; nothing here is Scoverage itself.

### Step 1 — ten calls, each instrumented both ways
`g(key)` looks a key up in a config map and throws `NoSuchElementException` when it is absent; `f(v)` takes its result. Six of the ten keys are present. For each key the program runs the naive rewrite and the lifted rewrite, and prints the probe sequence next to the real execution sequence.

### Step 2 — totals
Count, over the ten calls, how often each probe fired, how often the function really ran, how many recorded hits for `f` were false, and how often the probe order disagreed with the real order.

### Step 3 — the coverage report for one failing call
Take a single call on an absent key, with two recorded statements, and print the percentage each form would report against the percentage that is true.

### Step 4 — the Scala Center's numbers, recomputed
Recompute the post's pass rate from its own two figures so the chart below is backed by printed output.

```scala
// file: Lab.scala
// Coverage instrumentation by hand: the f(g()) trap from the Scoverage hardening post.
// probe(id) is what a coverage compiler phase injects; `ran` is the ground truth of what
// actually executed. Nothing here is Scoverage: it is the rewrite, done by hand, on 10 calls.

import scala.collection.mutable.ArrayBuffer

val probes = ArrayBuffer.empty[String]     // what the coverage report would claim
val ran = ArrayBuffer.empty[String]        // what the JVM actually executed
def probe(id: String): Unit = probes += id

// g() reads a key out of a config map and throws when the key is absent.
val config = Map("host" -> "db1", "port" -> "5432", "db" -> "orders",
                 "tls" -> "on", "pool" -> "16", "region" -> "eu-central-1")
val keys = Seq("host", "port", "user", "pass", "db", "tls", "pool", "retries", "timeout", "region")

def g(key: String): String = { ran += "g"; config(key) }
def f(v: String): Int = { ran += "f"; v.length }

// The naive instrumentation from the post: probe('f'); f({probe('g'); g()})
def naive(key: String): Option[Int] =
  try
    probe("f")
    Some(f({ probe("g"); g(key) }))
  catch case _: NoSuchElementException => None

// The order-preserving instrumentation: lift the argument to a val first.
def lifted(key: String): Option[Int] =
  try
    probe("g")
    val liftedG = g(key)
    probe("f")
    Some(f(liftedG))
  catch case _: NoSuchElementException => None

case class Trial(key: String, present: Boolean, naiveProbes: String, naiveRan: String,
                 liftedProbes: String, liftedRan: String)

def once(key: String, instrument: String => Option[Int]): (String, String) =
  probes.clear(); ran.clear()
  instrument(key)
  (probes.mkString(","), ran.mkString(","))

@main def lab(): Unit =
  println("== Step 1 - ten calls to f(g()), each instrumented both ways ==")
  println(f"${"key"}%-9s${"present"}%8s${"naive probes"}%14s${"really ran"}%12s" +
          f"${"lifted probes"}%15s${"really ran"}%12s${"naive f false?"}%16s")
  val trials = keys.map { k =>
    val (np, nr) = once(k, naive)
    val (lp, lr) = once(k, lifted)
    val t = Trial(k, config.contains(k), np, nr, lp, lr)
    val falseF = t.naiveProbes.split(",").contains("f") && !t.naiveRan.split(",").contains("f")
    println(f"${t.key}%-9s${if t.present then "yes" else "no"}%8s$np%14s$nr%12s$lp%15s$lr%12s" +
            f"${if falseF then "YES" else "no"}%16s")
    (t, falseF)
  }

  println()
  println("== Step 2 - totals over the ten calls ==")
  val n = trials.size
  val naiveF = trials.count(_._1.naiveProbes.split(",").contains("f"))
  val liftedF = trials.count(_._1.liftedProbes.split(",").contains("f"))
  val actualF = trials.count(_._1.naiveRan.split(",").contains("f"))
  val naiveG = trials.count(_._1.naiveProbes.split(",").contains("g"))
  val actualG = trials.count(_._1.naiveRan.split(",").contains("g"))
  val naiveFalse = trials.count(_._2)
  val naiveOrderBad = trials.count(t => t._1.naiveProbes != t._1.naiveRan)
  val liftedOrderBad = trials.count(t => t._1.liftedProbes != t._1.liftedRan)
  println(f"${"measure"}%-34s${"naive"}%8s${"lifted"}%8s${"truth"}%8s")
  println(f"${"calls where f is recorded hit"}%-34s$naiveF%8d$liftedF%8d$actualF%8d")
  println(f"${"calls where g is recorded hit"}%-34s$naiveG%8d$naiveG%8d$actualG%8d")
  println(f"${"false hits recorded for f"}%-34s$naiveFalse%8d${0}%8d${0}%8d")
  println(f"${"probe order != real order"}%-34s$naiveOrderBad%8d$liftedOrderBad%8d${0}%8d")
  println(f"f over-report: ${naiveF - actualF}%d of $n%d calls = ${100.0 * (naiveF - actualF) / n}%.0f%%")

  println()
  println("== Step 3 - the statement-coverage report for ONE failing call ==")
  val bad = "user"
  val (np, nr) = once(bad, naive)
  val (lp, lr) = once(bad, lifted)
  val stmts = 2
  println(s"call: f(g(\"$bad\"))   (\"$bad\" is absent from the config, so g throws)")
  println(f"${"form"}%-8s${"probes"}%10s${"stmts hit"}%11s${"reported %"}%12s${"really ran"}%12s${"true %"}%8s")
  Seq(("naive", np, nr), ("lifted", lp, lr)).foreach { case (name, p, r) =>
    val hit = p.split(",").filter(_.nonEmpty).distinct.length
    val real = r.split(",").filter(_.nonEmpty).distinct.length
    println(f"$name%-8s$p%10s$hit%11d${100.0 * hit / stmts}%11.0f%%$r%12s${100.0 * real / stmts}%7.0f%%")
  }

  println()
  println("== Step 4 - the Scala Center's own numbers, recomputed ==")
  val total = 7828
  val passed = 7793
  val fixed = 95
  println(f"test cases with coverage enabled : $total%d")
  println(f"passed                           : $passed%d")
  println(f"still failing                    : ${total - passed}%d")
  println(f"pass rate                        : ${100.0 * passed / total}%.2f%%")
  println(f"breakages fixed during the work  : $fixed%d")
```

Run it with `python3 dojo/engine/run_lab.py 2026-12-04-2`:

```text
== Step 1 - ten calls to f(g()), each instrumented both ways ==
key       present  naive probes  really ran  lifted probes  really ran  naive f false?
host          yes           f,g         g,f            g,f         g,f              no
port          yes           f,g         g,f            g,f         g,f              no
user           no           f,g           g              g           g             YES
pass           no           f,g           g              g           g             YES
db            yes           f,g         g,f            g,f         g,f              no
tls           yes           f,g         g,f            g,f         g,f              no
pool          yes           f,g         g,f            g,f         g,f              no
retries        no           f,g           g              g           g             YES
timeout        no           f,g           g              g           g             YES
region        yes           f,g         g,f            g,f         g,f              no

== Step 2 - totals over the ten calls ==
measure                              naive  lifted   truth
calls where f is recorded hit           10       6       6
calls where g is recorded hit           10      10      10
false hits recorded for f                4       0       0
probe order != real order               10       0       0
f over-report: 4 of 10 calls = 40%

== Step 3 - the statement-coverage report for ONE failing call ==
call: f(g("user"))   ("user" is absent from the config, so g throws)
form        probes  stmts hit  reported %  really ran  true %
naive          f,g          2        100%           g     50%
lifted           g          1         50%           g     50%

== Step 4 - the Scala Center's own numbers, recomputed ==
test cases with coverage enabled : 7828
passed                           : 7793
still failing                    : 35
pass rate                        : 99.55%
breakages fixed during the work  : 95
```

### Reading the output

**Step 1 — the per-call table.** `present` says whether the key exists, so `no` means `g` throws. `naive probes` is the sequence the naive rewrite records, `really ran` the sequence the JVM actually executed in that same call, and the two `lifted` columns are the same pair for the order-preserving rewrite. `naive f false?` is `YES` when the naive rewrite recorded a hit for `f` on a call where `f` did not execute. Fewer `YES` is better, and a probe sequence equal to the real sequence is better.

| key | present | naive probes | really ran | lifted probes | really ran | naive f false? |
|---|---|---|---|---|---|---|
| host | yes | f,g | g,f | g,f | g,f | no |
| port | yes | f,g | g,f | g,f | g,f | no |
| user | no | f,g | g | g | g | YES |
| pass | no | f,g | g | g | g | YES |
| db | yes | f,g | g,f | g,f | g,f | no |
| tls | yes | f,g | g,f | g,f | g,f | no |
| pool | yes | f,g | g,f | g,f | g,f | no |
| retries | no | f,g | g | g | g | YES |
| timeout | no | f,g | g | g | g | YES |
| region | yes | f,g | g,f | g,f | g,f | no |

Trace one row. On `user`, the naive rewrite runs `probe("f")` first, appending `f`; then it evaluates the argument, which runs `probe("g")`, appending `g`, and calls `g("user")`, which appends `g` to `ran` and throws `NoSuchElementException`. `f` is never entered, so `ran` is `g` while `probes` is `f,g`. The lifted rewrite on the same key runs `probe("g")` then `g("user")`, which throws before `probe("f")` is reached: `probes` is `g`, `ran` is `g`, identical. Note the quiet failure in the `yes` rows too: `f,g` recorded against `g,f` executed, on every single one.

**Verdict:** the naive rewrite is wrong on all ten calls — loudly wrong on the four that throw, quietly wrong on the six that succeed. The lifted rewrite matches reality on all ten.

**Step 2 — the totals.** Each row compares what each rewrite would report against `truth`, the column computed from the real execution trace. For the first two rows, closer to `truth` is better; for the last two, lower is better and 0 is correct.

| measure | naive | lifted | truth |
|---|---|---|---|
| calls where f is recorded hit | 10 | 6 | 6 |
| calls where g is recorded hit | 10 | 10 | 10 |
| false hits recorded for f | 4 | 0 | 0 |
| probe order != real order | 10 | 0 | 0 |

The arithmetic: six keys are present, so `f` executes on 6 of 10 calls. The naive rewrite records `f` on 10, so 10 − 6 = 4 false hits, 4 ÷ 10 = 40% over-reporting — which is the `f over-report: 4 of 10 calls = 40%` line. The probes for `g` are correct in both rewrites (10 and 10 against a truth of 10), because `g` is the argument and the naive rewrite happens to place its probe immediately before it.

![Naive instrumentation records f on all 10 calls; f ran on 6](assets/2026-12-04-2-chart-1.png)

*Figure 3: the four Step 2 measures, naive against lifted, over the lab's ten calls to f(g()). Generated from the lab output.*

**Verdict:** the error is one-sided. Naive instrumentation never under-reports; it only ever claims coverage that did not happen, which is precisely the direction a coverage gate cannot tolerate. Lifting removes all four false hits and all ten order inversions.

**Step 3 — the report a tool would print.** Two statements are recorded for this call site. `stmts hit` counts distinct probes that fired, `reported %` is that over 2, `really ran` is the true execution trace and `true %` the honest number. Closer to `true %` is better.

| form | probes | stmts hit | reported % | really ran | true % |
|---|---|---|---|---|---|
| naive | f,g | 2 | 100% | g | 50% |
| lifted | g | 1 | 50% | g | 50% |

Traced with digits: naive fires 2 distinct probes, 2 ÷ 2 = 1.00 = 100%; the program executed 1 of the 2 statements, 1 ÷ 2 = 0.50 = 50%. The gap is 100 − 50 = 50 percentage points on a two-statement expression. Lifted fires 1 probe, 1 ÷ 2 = 50%, equal to the truth.

**Verdict:** on this call the naive rewrite turns a half-covered expression into a fully covered one. Scaled up, that is a green gate over code a test never reached.

**Step 4 — the Scala Center's figures.** `pass rate` is `passed ÷ total × 100`. Higher is better; `still failing` is the exclusion list that remains.

| figure | value |
|---|---|
| test cases with coverage enabled | 7,828 |
| passed | 7,793 |
| still failing | 35 |
| pass rate | 99.55% |
| breakages fixed during the work | 95 |

Traced: 7,828 − 7,793 = 35 still failing, and 7,793 ÷ 7,828 = 0.995529… × 100 = 99.55%, matching the post's own stated rate (Anatolii Kmetiuk, Scala Center, 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html).

**Verdict:** 99.55% is a pass rate on a suite that was never written to test coverage at all, and the remaining 35 are tracked on an exclusion list rather than hidden — which is the shape of an honest quality gate.

### Cause → consequence

1. **Cause.** Coverage is implemented as a compiler phase that rewrites the typed tree, and it runs early, so it edits high-level Scala and every later phase must then cope with what it inserted.
2. **Mechanism.** Inserting a probe is inserting an effect, and an effect has a position. Placed before an argument is evaluated, `probe("f")` fires on a path where `f` is never entered, and inverts the observable order even when nothing throws. Binding the argument to a `val` first — `probe("g"); val liftedG = g(); probe("f"); f(liftedG)` — restores the original sequence.
3. **Consequence.** Get it wrong and the coverage report is biased upward: in the lab, 4 of 10 calls carry a false hit for `f`, and a single failing call reports 100% where the truth is 50%. Get it right and both numbers are exact. Beyond this one expression, the interactions reach much further — the post singles out the capture calculus phases — which is why the only convincing test was the compiler's own suite: 7,793 of 7,828 cases passing with coverage on, 95 breakages fixed, now enforced on every pull request (Anatolii Kmetiuk, Scala Center, 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html).
4. **What it means in practice.** Two things for your work. First, as a product owner setting a coverage threshold: the number is produced by a program transformation, so "the build is instrumented" is a claim that deserves the same scepticism as any other measurement pipeline — ask which Scala version, which Scoverage version, and whether anything in the build runs between instrumentation and bytecode. Second, as the engineer who will design the gate: the Scala Center's method is the transferable part, and it is cheap. If you have a tool that rewrites code — a coverage plugin, a macro, a bytecode agent, an AST-level migration — do not test it with its own small suite. Run your existing test suite twice, with the rewrite on and off, assert that both compile and behave identically, park the failures on a shrinking exclusion list, and wire the whole thing into CI so it cannot regress. That is a differential test, it reuses tests you already paid for, and it is the only kind of check that catches feature *interactions* rather than features.

## Self-check
1. The naive rewrite `probe('f'); f({probe('g'); g()})` is wrong even on calls where nothing throws. What exactly goes wrong, and why does it not make any test fail? <details><summary>Answer</summary>It inverts the observable order. Scala evaluates arguments before entering the function, so the real execution order is `g` then `f`, but the probes fire in the order `f` then `g`. In the lab this happened on all ten calls (`probe order != real order` = 10 for naive, 0 for lifted). No test fails because the probes only append to a buffer that the program under test never reads — the damage is confined to the recorded history, which is exactly what makes it dangerous: the artefact that is wrong is the one nobody checks. It matters for anything that reads the order, such as branch and path reporting, and it is the same defect that becomes a false positive the moment the argument can throw.</details>
2. Why did running Scoverage's own dedicated test suite not catch these bugs, and what did the Scala Center run instead? <details><summary>Answer</summary>Because the coverage phase sits early in the pipeline, its output passes through every later phase, so its bugs live in the *interactions* — the post states that before the hardening work Scoverage "was tested by a dedicated suite of coverage tests. However, it failed to test it in interaction with other features" (Anatolii Kmetiuk, Scala Center, 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html). The replacement is a differential oracle over a suite that already exists: "The idea is, what compiles without coverage, should also compile with coverage, the runtime behavior should be the same, modulo coverage recording." Failing tests went on an exclusion list that shrank as root causes were fixed, reaching 7,793 of 7,828 cases passing — 99.55% — with 95 breakages fixed, and the coverage-enabled compiler tests now run on every pull request.</details>
3. The post proposes moving instrumentation later in the phase pipeline. What does that buy, what does it cost, and how would you decide? <details><summary>Answer</summary>It buys a smaller interaction surface: later in the pipeline more high-level constructs have already been desugared, so there are fewer shapes the coverage phase has to handle correctly and fewer downstream phases left to confuse — including the capture calculus phases the post names as the worst offenders. It costs fidelity of attribution: the further the tree has drifted from the source, the harder it is to say which source line and which statement a probe belongs to, and a coverage report that cannot point at a line is much less useful. The decision is a measurement, not an argument — run both placements against the same differential oracle (the full compiler suite with coverage on) and compare two things: how many tests land on the exclusion list, and whether the reported line attributions still match the source. The post treats it as open work: "One possible direction is moving instrumentation later in the phase pipeline, after more of the language's high-level constructs have been processed" (Anatolii Kmetiuk, Scala Center, 17 November 2026, https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html).</details>

## Sources
- [Scoverage Hardening in Scala 3: Results and Next Steps](https://www.scala-lang.org/blog/2026/11/17/scoverage-hardening-results.html) — Anatolii Kmetiuk, Scala Center, 17 November 2026 — the whole item: coverage as a post-typer compiler phase, its early position and interaction with the capture calculus phases, the `f(g())` example and both code forms, the lifting-to-a-val rule, the differential-testing idea and the exclusion list, the 7,793 of 7,828 / 99.55% figure, the 95 breakages fixed, the CI and nightly/release-tag arrangements, and the proposal to move instrumentation later; accessed 2026-12-04.
- [Compiler Phases — Scala 3 contributor documentation](https://nightly.scala-lang.org/docs/contributing/architecture/phases.html) — Scala 3 documentation — the phase groups and their order (`frontendPhases ::: picklerPhases ::: transformPhases ::: backendPhases`) and the one-line descriptions of parser, typer, posttyper, erasure and the backend used in the Primer and Figure 1; accessed 2026-12-04.
- [scala/scala3 PR #26895](https://github.com/scala/scala3/pull/26895) — the exploration of moving instrumentation later in the phase pipeline, linked from the post; the page could not be fetched from this environment, so it is cited only as the destination the post names, and nothing in this lesson claims anything about its contents; accessed 2026-12-04.
- [Scoverage: Test Coverage for the Scala Codebases](https://www.youtube.com/watch?v=GS1WHdvKMS0) — Anatolii Kmetiuk, Scala Days 2026 — the talk the post offers for background on the tooling; linked from the post and listed for follow-up, not quoted here; accessed 2026-12-04.

## Next on this track
Fresh lessons sit outside the ladder; next on Functional Programming in Scala (red book): **Purely functional parallelism: designing the Par data type** (rung 10 of 26, Intermediate).
