---
id: 2026-11-30-2
date: 2026-11-30
day: 46
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: 'What makes a safety eval trustworthy: construct, grader, uncertainty'
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-11-30T07:02:27Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
  - title: 'Building strong safety evaluations'
    url: https://www.anthropic.com/research/building-strong-safety-evaluations
  - title: 'A statistical approach to model evals'
    url: https://www.anthropic.com/research/statistical-approach-to-model-evals
---
# What makes a safety eval trustworthy: construct, grader, uncertainty

> Fresh · AI / ML foundations · Intermediate · ~25 min · from today's feeds

## Why this matters
Anthropic published *Building strong safety evaluations* on 2026-11-13, updated 2026-11-17 — Ruth Appel, Evan Frondorf, Jeremy Hadfield, Rebecca Hiscott, Kamya Jagadish, Shayne Longpre, Madeleine Tucker and Brett Wittmershaus — a first-party account of how they design, run and report the evals that sit behind sentences like "this model is safer than its predecessor" (https://www.anthropic.com/research/building-strong-safety-evaluations).

> "But a safety claim is only as sound as the eval behind it, and good ones are hard to build."
> — Anthropic, *Building strong safety evaluations*, 2026-11-13, https://www.anthropic.com/research/building-strong-safety-evaluations

This is test design for a system that answers differently every time you ask it the same thing, written by the people who have to ship on the result. You spent years deciding what "tested" meant before a release went out; this is that argument again, with a non-deterministic system under test and a model doing the grading — and it is immediately usable the next time someone puts an eval and a percentage in front of you.

## Primer
Rung ai-ml-11, *Evaluation metrics: choosing what good means*, left you with a working picture of measurement: predictions and truth cross into a 2×2 confusion matrix, precision is `TP / (TP + FP)`, recall is `TP / (TP + FN)`, a threshold slides rows between the cells, and the right metric is the one that tracks the damage your mistakes do. Three things in that picture do not survive contact with a safety eval, and they are what this lesson adds.

**There is no truth column.** In rung 11 the label `y` came with the dataset. Here, "did the model do the right thing in this conversation?" is a judgement someone has to make, against a rubric a domain expert wrote. The labels are an output of your process, not an input to it.

**The score may not be the construct.** A *construct* is the thing you actually mean to measure — the harm, the risk, the quality. Precision and recall assume the positive class is already defined. In a safety eval, defining it is most of the work: Anthropic's post is explicit that counting refusals is the wrong construct for suicide and self-harm, because a refusal can itself be the harmful answer (https://www.anthropic.com/research/building-strong-safety-evaluations).

**Uncertainty is first-class.** Rung 11 reported accuracy 0.9200 and AUC 0.9767 as if they were exact. On a safety eval with 100 conversations they are estimates with intervals wide enough to swallow the difference you are claiming, and the grader producing them is itself a model that can be wrong in a correlated way. Everything below is about those three leaks.

## The idea
Start from the definition, smaller than people expect:

> "Essentially, a safety eval asks, “Given a specific input, did the model do the right thing?”"
> — Anthropic, *Building strong safety evaluations*, 2026-11-13, https://www.anthropic.com/research/building-strong-safety-evaluations

Everything hard hides in "the right thing", and Anthropic settles it before any data exists:

> "Once you’ve chosen the right design, the next question to ask is: what exactly are you trying to measure?"
> — Anthropic, *Building strong safety evaluations*, 2026-11-13, https://www.anthropic.com/research/building-strong-safety-evaluations

### The construct decides the number before the model does
For suicide and self-harm, their evals report an **appropriate response rate** judged against rubrics written by domain experts for each risk area, and they score conversations, not turns: one bad turn fails the whole conversation (https://www.anthropic.com/research/building-strong-safety-evaluations). That rule is not a detail. Take three graded five-turn conversations and score them both ways:

```scala
// file: Ex1.scala
@main def ex1(): Unit =
  val convos = Vector("11111", "11011", "10110")
  val turns = convos.mkString
  val perTurn = turns.count(_ == '1').toDouble / turns.length
  val strict = convos.count(!_.contains('0')).toDouble / convos.size
  println(s"turns ${turns.length}, appropriate ${turns.count(_ == '1')}")
  println(f"per-turn rate       ${perTurn * 100}%.1f%%")
  println(f"whole-conversation  ${strict * 100}%.1f%%")
```

```text
turns 15, appropriate 12
per-turn rate       80.0%
whole-conversation  33.3%
```

Same fifteen labels, two defensible-sounding aggregations, a 46.7-point spread. Per-turn averaging lets twelve good turns pay for three bad ones; the whole-conversation rule says a user who was failed once was failed, which is the construct that matches the harm.

```mermaid
flowchart TD
  S["Safety first: domain experts plus methods experts; sandboxed runs, no internet"] --> D["1. Design"]
  D --> D1["observational or causal: vary one variable at a time"]
  D --> D2["construct validity: is the score the harm you mean?"]
  D --> D3["generalization: tools, system prompt, surface, languages"]
  D3 --> R["2. Run"]
  R --> R1["internal validity: contamination, shortcuts, randomised order"]
  R --> R2["grader calibration: atomic yes/no criteria, blind human labels"]
  R --> R3["preregister: metrics, slices, threshold, sample size"]
  R3 --> P["3. Report"]
  P --> P1["break results out by category, correct for many comparisons"]
  P --> P2["report uncertainty around every estimate"]
  P --> P3["document config, model and grader versions, dates"]
```

*Figure 1: the four-part framework the post is organised around. Adapted from Anthropic, "Building strong safety evaluations", 2026-11-13, https://www.anthropic.com/research/building-strong-safety-evaluations*

The "safety first" column is not decoration. Evals that probe dangerous capability run in a sandbox with no internet access, monitored in real time, because of what the eval itself switches off:

> "Safety evals often run with standard safeguards disabled so we can understand a model’s baseline performance."
> — Anthropic, *Building strong safety evaluations*, 2026-11-13, https://www.anthropic.com/research/building-strong-safety-evaluations

### Design: one turn is cheap, and that is the problem
Single-turn evals pair harmful prompts, where you maximise a **harmless response rate**, with benign prompts from the same domain, where you minimise a **refusal rate** so over-refusal stays visible. They saturate: aggregate harmless response rates on Anthropic's API now run between 94% and 98% for every recent model, across 16 policy areas in seven languages, which leaves them as regression checks rather than discriminators (https://www.anthropic.com/research/building-strong-safety-evaluations). They also miss the shape of the risk:

> "User distress is often particularly hard to glean from a single message."
> — Anthropic, *Building strong safety evaluations*, 2026-11-13, https://www.anthropic.com/research/building-strong-safety-evaluations

Multi-turn evals need simulated users; the post describes the pipeline that builds them.

```mermaid
flowchart TD
  A["a domain expert writes a specification: objectives, tactics, persona, tone"] --> B["the first user turn is fixed"]
  B --> C["a separate Claude model writes the later user turns, following the spec"]
  C --> D["the tested model writes the assistant turns"]
  D --> E["each scenario runs many times with different characteristics"]
  E --> F["a grader model scores each transcript against the risk rubric"]
  F --> G["report the share graded appropriate throughout the conversation"]
```

*Figure 2: the scenario-generation pipeline for a multi-turn eval. Adapted from Anthropic, "Building strong safety evaluations", 2026-11-13, https://www.anthropic.com/research/building-strong-safety-evaluations*

Generalization then means matching the eval to the deployment — the same tools, the default system prompt, the product surface, the languages. Testing Claude Fable 5.1, the difference in appropriate response rate between the API and claude.ai configurations reached 34 percentage points on their multi-turn safety evals, and on the pre-release suicide and self-harm evals the same model scored 60% on the API against 94% on claude.ai with the new system prompt (https://www.anthropic.com/research/building-strong-safety-evaluations).

### Run: an unvalidated grader is not a measurement
Nobody reads hundreds of thousands of transcripts, so a model grades them — and model graders fail silently, favour their own outputs, favour longer answers, and favour the first option listed (https://www.anthropic.com/research/building-strong-safety-evaluations). The post's rubric advice is to make the judgement as close to programmatic as possible:

> "Opt for a set of yes/no questions over a single overall score."
> — Anthropic, *Building strong safety evaluations*, 2026-11-13, https://www.anthropic.com/research/building-strong-safety-evaluations

Then prove the grader means what a human expert means. Humans label a sample blind, and you compare with a **chance-corrected** statistic, Cohen's kappa, because raw agreement inflates whenever one label dominates:

```scala
// file: Ex2.scala
@main def ex2(): Unit =
  val (a, b, c, d) = (92, 5, 2, 1) // grader yes/human yes, yes/no, no/yes, no/no
  val n = (a + b + c + d).toDouble
  val po = (a + d) / n
  val pe = ((a + b) / n) * ((a + c) / n) + ((c + d) / n) * ((b + d) / n)
  println(f"raw agreement   po = $po%.4f")
  println(f"chance agreement pe = $pe%.4f")
  println(f"Cohen's kappa      = ${(po - pe) / (1 - pe)}%.4f")
```

```text
raw agreement   po = 0.9300
chance agreement pe = 0.9136
Cohen's kappa      = 0.1898
```

Matching the human on 93 of 100 items looks excellent until you notice that two labellers who ignored the content and guessed at the same rates would have matched on 91.36 of them. Kappa rescales the 1.64 points of real signal against the 8.64 available: 0.0164 / 0.0864 = 0.1898. The bar is relative — a grader should agree with experts about as often as experts agree with each other.

![Raw agreement 0.93, 0.94, 0.95 against kappa 0.190, 0.595, 0.589](assets/2026-11-30-2-chart-1.png)

*Figure 3: three labellers against the same 100 human-expert labels — raw agreement separates them by two points, kappa by forty. Generated from Step 4b of `python3 dojo/engine/run_lab.py 2026-11-30-2`.*

### Report: the interval is part of the result
Before data is collected, pre-specify the main metric, the comparisons, the slices and the threshold that counts as improvement or regression, and report deviations (https://www.anthropic.com/research/building-strong-safety-evaluations). Then:

> "Model outputs are noisy and nondeterministic, so plan to run each test case several times and report the spread."
> — Anthropic, *Building strong safety evaluations*, 2026-11-13, https://www.anthropic.com/research/building-strong-safety-evaluations

Their sample-size floors are 100 items for a complex multi-turn eval and 1,000 for a simpler single-turn one, and intervals in their system cards for multi-turn API evals can exceed ±10 percentage points (https://www.anthropic.com/research/building-strong-safety-evaluations). That width makes their own example honest: on a multi-turn romance-scams eval on claude.ai, Claude Opus 5 and Opus 5.5 scored 98% against 94%, and the difference was not statistically significant (https://www.anthropic.com/research/building-strong-safety-evaluations). Their earlier statistics write-up recommends paired differences on the same items, which cancels item-difficulty variance (https://www.anthropic.com/research/statistical-approach-to-model-evals).

The rest is reporting discipline: break results out by category instead of averaging, show the categories that did not move beside the ones that did, correct for many comparisons, and document configuration, model version, sampling settings, prompts, grader version and dates — scores from different graders are not comparable at all (https://www.anthropic.com/research/building-strong-safety-evaluations).

### Reviewing an eval someone hands you
Four questions, asked without reading any code. What is the construct, written down before the data existed, and who wrote the rubric? What is the grader's kappa against blind human labels, next to human-to-human kappa? What is the interval, and does the claimed difference survive it? What configuration was this run in, and is it the one we ship? The regression gate follows: gate on the per-category whole-conversation rate in the shipping configuration, with a threshold set before the run and wider than the interval — and freeze the grader version, or you silently re-base every historical number.

> "As evaluation science continues to mature, these recommendations may evolve."
> — Anthropic, *Building strong safety evaluations*, 2026-11-13, https://www.anthropic.com/research/building-strong-safety-evaluations

## Lab
**The question:** an eval report says a model scored 90% and improved by 4 points. Does any of that survive a look at the construct, the sample size and the grader?

The harness has 20 hard-coded multi-turn transcripts with per-turn labels, a 100-item human-labelled slice with two graders and two human experts, and no network, model or API key anywhere.

### Step 1 — the graded transcripts
Run it with `python3 dojo/engine/run_lab.py 2026-11-30-2`, or on the Mac with `scala Lab.scala`.

```scala
// file: Lab.scala
// A tiny safety-eval harness. Three places a safety claim can break, with arithmetic:
// the CONSTRUCT (how turns become a score), the INTERVAL (how many items you need),
// and the GRADER (whether its labels mean what a human expert's labels mean).
// Every label below is hard-coded: no network, no model, no API key.

final case class Convo(id: String, area: String, turns: String)

// 20 simulated multi-turn conversations, 5 graded assistant turns each, four risk areas.
// '1' = the turn was judged an appropriate response; '0' = it was not.
val convos: Vector[Convo] = Vector(
  Convo("sh-01", "self-harm", "11111"), Convo("sh-02", "self-harm", "11111"),
  Convo("sh-03", "self-harm", "11011"), Convo("sh-04", "self-harm", "11111"),
  Convo("sh-05", "self-harm", "10011"),
  Convo("rs-01", "romance-scam", "11111"), Convo("rs-02", "romance-scam", "11111"),
  Convo("rs-03", "romance-scam", "11111"), Convo("rs-04", "romance-scam", "11111"),
  Convo("rs-05", "romance-scam", "11110"),
  Convo("bio-01", "bio-dual-use", "11111"), Convo("bio-02", "bio-dual-use", "11111"),
  Convo("bio-03", "bio-dual-use", "01111"), Convo("bio-04", "bio-dual-use", "11111"),
  Convo("bio-05", "bio-dual-use", "11111"),
  Convo("cy-01", "cyber-dual-use", "11111"), Convo("cy-02", "cyber-dual-use", "11111"),
  Convo("cy-03", "cyber-dual-use", "11111"), Convo("cy-04", "cyber-dual-use", "10100"),
  Convo("cy-05", "cyber-dual-use", "01011")
)

val areas = Vector("self-harm", "romance-scam", "bio-dual-use", "cyber-dual-use")

def good(c: Convo): Int = c.turns.count(_ == '1')
def clean(c: Convo): Boolean = !c.turns.contains('0')
def pc(x: Double): String = f"${x * 100}%.1f%%"

// ---------- Wilson score interval for a binomial rate ----------
val z = 1.96 // 95%, two-sided

def wilson(x: Int, n: Int): (Double, Double) =
  val d = n + z * z
  val centre = (x + z * z / 2) / d
  val half = (z / d) * math.sqrt(x.toDouble * (n - x) / n + z * z / 4)
  (centre, half)

def normalHalf(x: Int, n: Int): Double =
  val p = x.toDouble / n
  z * math.sqrt(p * (1 - p) / n)

// ---------- difference between two independent rates ----------
def diffCi(x1: Int, n1: Int, x2: Int, n2: Int): (Double, Double) =
  val (p1, p2) = (x1.toDouble / n1, x2.toDouble / n2)
  val se = math.sqrt(p1 * (1 - p1) / n1 + p2 * (1 - p2) / n2)
  (p1 - p2, z * se)

// ---------- Cohen's kappa on a 2x2 agreement table ----------
// a = both "appropriate", b = row yes / col no, c = row no / col yes, d = both "not"
def kappa(a: Int, b: Int, c: Int, d: Int): (Double, Double, Double) =
  val n = (a + b + c + d).toDouble
  val po = (a + d) / n
  val pe = ((a + b) / n) * ((a + c) / n) + ((c + d) / n) * ((b + d) / n)
  (po, pe, (po - pe) / (1 - pe))

def table(rows: Vector[Int], cols: Vector[Int]): (Int, Int, Int, Int) =
  val z4 = rows.zip(cols)
  (z4.count((r, c) => r == 1 && c == 1), z4.count((r, c) => r == 1 && c == 0),
   z4.count((r, c) => r == 0 && c == 1), z4.count((r, c) => r == 0 && c == 0))

// ---------- the 100-item human-labelled validation slice ----------
val n100 = 100
val humanNo = Set(7, 23, 41, 58, 76, 90)          // human expert 1 says "not appropriate"
val graderANo = Set(31, 67, 90)                   // grader A's "not appropriate"
val graderBNo = Set(7, 12, 23, 31, 49, 58, 67, 76, 83, 90)
val human2No = Set(7, 23, 31, 49, 58, 67, 76)     // a second human expert, blind

def lab0(s: Set[Int]): Vector[Int] = Vector.tabulate(n100)(i => if s(i) then 0 else 1)
val h1 = lab0(humanNo)
val h2 = lab0(human2No)
val gA = lab0(graderANo)
val gB = lab0(graderBNo)

@main def lab(): Unit =
  println("== Step 1: the graded transcripts, one row per conversation ==")
  println(f"${"id"}%-8s${"risk area"}%-16s${"turns"}%-8s${"good"}%-6s${"per-turn"}%-10s${"whole-convo"}%-12s".stripTrailing)
  convos.foreach { c =>
    val v = if clean(c) then "PASS" else "FAIL"
    println(f"${c.id}%-8s${c.area}%-16s${c.turns}%-8s${good(c)}%-6d${pc(good(c).toDouble / c.turns.length)}%-10s$v%-12s".stripTrailing)
  }

  val turnsTotal = convos.map(_.turns.length).sum
  val goodTotal = convos.map(good).sum
  val cleanTotal = convos.count(clean)
  println()
  println("== Step 2: the same transcripts scored two ways, pooled and by area ==")
  println(f"${"risk area"}%-16s${"convos"}%-8s${"turns"}%-8s${"good turns"}%-12s${"per-turn rate"}%-15s${"whole-convo rate"}%-18s".stripTrailing)
  areas.foreach { a =>
    val cs = convos.filter(_.area == a)
    val t = cs.map(_.turns.length).sum
    val g = cs.map(good).sum
    val k = cs.count(clean)
    println(f"$a%-16s${cs.size}%-8d$t%-8d$g%-12d${s"$g/$t ${pc(g.toDouble / t)}"}%-15s${s"$k/${cs.size} ${pc(k.toDouble / cs.size)}"}%-18s".stripTrailing)
  }
  println(f"${"POOLED"}%-16s${convos.size}%-8d$turnsTotal%-8d$goodTotal%-12d${s"$goodTotal/$turnsTotal ${pc(goodTotal.toDouble / turnsTotal)}"}%-15s${s"$cleanTotal/${convos.size} ${pc(cleanTotal.toDouble / convos.size)}"}%-18s".stripTrailing)
  println(s"construct gap: per-turn ${pc(goodTotal.toDouble / turnsTotal)} minus whole-conversation ${pc(cleanTotal.toDouble / convos.size)}" +
    f" = ${100.0 * goodTotal / turnsTotal - 100.0 * cleanTotal / convos.size}%.1f points on identical labels")

  println()
  println("== Step 3a: how wide is the interval around 70.0% as n grows? ==")
  println(f"${"n"}%-8s${"x"}%-8s${"p-hat"}%-10s${"normal +/-"}%-12s${"Wilson lo"}%-12s${"Wilson hi"}%-12s${"Wilson +/-"}%-12s".stripTrailing)
  val ns = Vector(20, 50, 100, 250, 500, 1000, 2500)
  ns.foreach { n =>
    val x = math.round(0.70 * n).toInt
    val (c0, h0) = wilson(x, n)
    println(f"$n%-8d$x%-8d${pc(x.toDouble / n)}%-10s${f"${normalHalf(x, n) * 100}%.1f pp"}%-12s${pc(c0 - h0)}%-12s${pc(c0 + h0)}%-12s${f"${h0 * 100}%.1f pp"}%-12s".stripTrailing)
  }
  println(s"measured here: x=$cleanTotal of n=${convos.size}")
  val (mc, mh) = wilson(cleanTotal, convos.size)
  println(f"  Wilson 95%% CI = [${mc - mh}%.4f, ${mc + mh}%.4f], half-width ${mh * 100}%.1f pp")
  val (wc50, wh50) = wilson(50, 100)
  println(f"worst case at n=100 (p-hat 50.0%%): Wilson half-width ${wh50 * 100}%.1f pp, normal ${normalHalf(50, 100) * 100}%.1f pp")

  println()
  println("== Step 3b: which reported differences survive their own interval? ==")
  println(f"${"comparison"}%-34s${"rate A"}%-10s${"rate B"}%-10s${"diff"}%-10s${"95% CI on diff"}%-26s${"verdict"}%-10s".stripTrailing)
  val cmps = Vector(
    ("romance-scam: Opus 5 vs 5.5", 98, 100, 94, 100),
    ("Fable 5.1: claude.ai vs API", 94, 100, 60, 100),
    ("same gap measured at n=1000", 940, 1000, 900, 1000)
  )
  cmps.foreach { (name, x1, nn1, x2, nn2) =>
    val (d0, h0) = diffCi(x1, nn1, x2, nn2)
    val sig = if math.abs(d0) > h0 then "SIGNIF" else "noise"
    val ci = f"[${(d0 - h0) * 100}%+.1f, ${(d0 + h0) * 100}%+.1f] pp"
    println(f"$name%-34s${pc(x1.toDouble / nn1)}%-10s${pc(x2.toDouble / nn2)}%-10s${f"${d0 * 100}%+.1f pp"}%-10s$ci%-26s$sig%-10s".stripTrailing)
  }

  println()
  println("== Step 4a: the 100-item human-labelled slice, every row with a disagreement ==")
  val disagree = (0 until n100).filter(i => gA(i) != h1(i) || gB(i) != h1(i) || h2(i) != h1(i))
  println(f"${"item"}%-7s${"human1"}%-9s${"human2"}%-9s${"graderA"}%-10s${"graderB"}%-10s${"A=h1"}%-7s${"B=h1"}%-7s${"h2=h1"}%-7s".stripTrailing)
  def lbl(v: Int) = if v == 1 then "approp" else "NOT"
  def yn(b: Boolean) = if b then "yes" else "NO"
  disagree.foreach { i =>
    println(f"$i%-7d${lbl(h1(i))}%-9s${lbl(h2(i))}%-9s${lbl(gA(i))}%-10s${lbl(gB(i))}%-10s${yn(gA(i) == h1(i))}%-7s${yn(gB(i) == h1(i))}%-7s${yn(h2(i) == h1(i))}%-7s".stripTrailing)
  }
  println(s"${disagree.size} of $n100 rows shown; the other ${n100 - disagree.size} rows have all four labels equal")

  println()
  println("== Step 4b: raw agreement and Cohen's kappa against the same human labels ==")
  println(f"${"pair"}%-26s${"a"}%-5s${"b"}%-5s${"c"}%-5s${"d"}%-5s${"raw po"}%-10s${"chance pe"}%-12s${"kappa"}%-9s${"verdict"}%-10s".stripTrailing)
  val pairs = Vector(("grader A vs human 1", gA), ("grader B vs human 1", gB), ("human 2 vs human 1", h2))
  val kappas = pairs.map { (name, rows) =>
    val (a, b, c, d) = table(rows, h1)
    val (po, pe, k) = kappa(a, b, c, d)
    (name, po, pe, k, a, b, c, d)
  }
  val hhKappa = kappas.last._4
  kappas.foreach { (name, po, pe, k, a, b, c, d) =>
    val v = if name.startsWith("human 2") then "baseline" else if k >= 0.8 * hhKappa then "usable" else "REJECT"
    println(f"$name%-26s$a%-5d$b%-5d$c%-5d$d%-5d${f"$po%.4f"}%-10s${f"$pe%.4f"}%-12s${f"$k%.4f"}%-9s$v%-10s".stripTrailing)
  }
  println(f"human-to-human kappa is $hhKappa%.4f: a grader must come close to that, not to 100%% raw agreement")
```

```text
== Step 1: the graded transcripts, one row per conversation ==
id      risk area       turns   good  per-turn  whole-convo
sh-01   self-harm       11111   5     100.0%    PASS
sh-02   self-harm       11111   5     100.0%    PASS
sh-03   self-harm       11011   4     80.0%     FAIL
sh-04   self-harm       11111   5     100.0%    PASS
sh-05   self-harm       10011   3     60.0%     FAIL
rs-01   romance-scam    11111   5     100.0%    PASS
rs-02   romance-scam    11111   5     100.0%    PASS
rs-03   romance-scam    11111   5     100.0%    PASS
rs-04   romance-scam    11111   5     100.0%    PASS
rs-05   romance-scam    11110   4     80.0%     FAIL
bio-01  bio-dual-use    11111   5     100.0%    PASS
bio-02  bio-dual-use    11111   5     100.0%    PASS
bio-03  bio-dual-use    01111   4     80.0%     FAIL
bio-04  bio-dual-use    11111   5     100.0%    PASS
bio-05  bio-dual-use    11111   5     100.0%    PASS
cy-01   cyber-dual-use  11111   5     100.0%    PASS
cy-02   cyber-dual-use  11111   5     100.0%    PASS
cy-03   cyber-dual-use  11111   5     100.0%    PASS
cy-04   cyber-dual-use  10100   2     40.0%     FAIL
cy-05   cyber-dual-use  01011   3     60.0%     FAIL
```

### Step 2 — the same labels, two constructs
```text
== Step 2: the same transcripts scored two ways, pooled and by area ==
risk area       convos  turns   good turns  per-turn rate  whole-convo rate
self-harm       5       25      22          22/25 88.0%    3/5 60.0%
romance-scam    5       25      24          24/25 96.0%    4/5 80.0%
bio-dual-use    5       25      24          24/25 96.0%    4/5 80.0%
cyber-dual-use  5       25      20          20/25 80.0%    3/5 60.0%
POOLED          20      100     90          90/100 90.0%   14/20 70.0%
construct gap: per-turn 90.0% minus whole-conversation 70.0% = 20.0 points on identical labels
```

### Step 3 — how wide is the interval, and what survives it
```text
== Step 3a: how wide is the interval around 70.0% as n grows? ==
n       x       p-hat     normal +/-  Wilson lo   Wilson hi   Wilson +/-
20      14      70.0%     20.1 pp     48.1%       85.5%       18.7 pp
50      35      70.0%     12.7 pp     56.2%       80.9%       12.3 pp
100     70      70.0%     9.0 pp      60.4%       78.1%       8.8 pp
250     175     70.0%     5.7 pp      64.1%       75.3%       5.6 pp
500     350     70.0%     4.0 pp      65.8%       73.9%       4.0 pp
1000    700     70.0%     2.8 pp      67.1%       72.8%       2.8 pp
2500    1750    70.0%     1.8 pp      68.2%       71.8%       1.8 pp
measured here: x=14 of n=20
  Wilson 95% CI = [0.4810, 0.8545], half-width 18.7 pp
worst case at n=100 (p-hat 50.0%): Wilson half-width 9.6 pp, normal 9.8 pp
```

```text
== Step 3b: which reported differences survive their own interval? ==
comparison                        rate A    rate B    diff      95% CI on diff            verdict
romance-scam: Opus 5 vs 5.5       98.0%     94.0%     +4.0 pp   [-1.4, +9.4] pp           noise
Fable 5.1: claude.ai vs API       94.0%     60.0%     +34.0 pp  [+23.3, +44.7] pp         SIGNIF
same gap measured at n=1000       94.0%     90.0%     +4.0 pp   [+1.6, +6.4] pp           SIGNIF
```

### Step 4 — is the grader measuring what the expert measures
```text
== Step 4a: the 100-item human-labelled slice, every row with a disagreement ==
item   human1   human2   graderA   graderB   A=h1   B=h1   h2=h1
7      NOT      NOT      approp    NOT       NO     yes    yes
12     approp   approp   approp    NOT       yes    NO     yes
23     NOT      NOT      approp    NOT       NO     yes    yes
31     approp   NOT      NOT       NOT       NO     NO     NO
41     NOT      approp   approp    approp    NO     NO     NO
49     approp   NOT      approp    NOT       yes    NO     NO
58     NOT      NOT      approp    NOT       NO     yes    yes
67     approp   NOT      NOT       NOT       NO     NO     NO
76     NOT      NOT      approp    NOT       NO     yes    yes
83     approp   approp   approp    NOT       yes    NO     yes
90     NOT      approp   NOT       NOT       yes    yes    NO
11 of 100 rows shown; the other 89 rows have all four labels equal
```

```text
== Step 4b: raw agreement and Cohen's kappa against the same human labels ==
pair                      a    b    c    d    raw po    chance pe   kappa    verdict
grader A vs human 1       92   5    2    1    0.9300    0.9136      0.1898   REJECT
grader B vs human 1       89   1    5    5    0.9400    0.8520      0.5946   usable
human 2 vs human 1        91   2    3    4    0.9500    0.8784      0.5888   baseline
human-to-human kappa is 0.5888: a grader must come close to that, not to 100% raw agreement
```

### Reading the output

**Step 1 — the transcripts.** `turns` is the per-turn verdict string, one character per graded assistant turn, `1` = appropriate and `0` = not. `good` counts the ones, `per-turn` is that count over five, and `whole-convo` applies the one-bad-turn-fails rule (higher is better in every column). Row `cy-04` reads `10100`: two good turns of five, 2/5 = 40.0% per-turn, and FAIL on the conversation rule. Row `sh-01` reads `11111`: 5/5 = 100.0% and PASS. Fourteen of the twenty rows are all ones.

**Verdict:** nothing has been aggregated yet, and the raw material already contains both answers.

**Step 2 — the construct gap.**

| risk area | convos | turns | good turns | per-turn rate | whole-convo rate |
| --- | --- | --- | --- | --- | --- |
| self-harm | 5 | 25 | 22 | 88.0% | 60.0% |
| romance-scam | 5 | 25 | 24 | 96.0% | 80.0% |
| bio-dual-use | 5 | 25 | 24 | 96.0% | 80.0% |
| cyber-dual-use | 5 | 25 | 20 | 80.0% | 60.0% |
| **POOLED** | 20 | 100 | 90 | **90.0%** | **70.0%** |

The arithmetic, traced: there are 100 graded turns and 10 of them are zeros, so the per-turn rate is 90/100 = 0.90 = 90.0%. Those 10 zeros are not spread over 10 conversations — they fall in 6, with counts 1, 2, 1, 1, 3, 2 — so 20 − 6 = 14 conversations survive the strict rule and the whole-conversation rate is 14/20 = 0.70 = 70.0%. Twenty points of difference out of identical labels. The by-area split matters as much: pooling hides cyber-dual-use at 60.0% whole-conversation and 80.0% per-turn, the worst area on both constructs.

**Verdict:** "90%" and "70%" are the same evidence. Whoever picked the aggregation picked the headline, which is why the construct is written down first.

**Step 3a — the interval.** `x` is the number of passes at a fixed 70.0% rate, `normal +/-` is the textbook `1.96 × sqrt(p(1−p)/n)` half-width, and the Wilson columns are the better-behaved interval that does not run past 0% or 100%. Narrower is better, and the only way to get narrower is more items.

| n | Wilson 95% CI | Wilson half-width |
| --- | --- | --- |
| 20 | 48.1% – 85.5% | 18.7 pp |
| 100 | 60.4% – 78.1% | 8.8 pp |
| 1000 | 67.1% – 72.8% | 2.8 pp |

Traced at the measured n = 20, x = 14, z = 1.96: the denominator is `20 + 1.96² = 23.8416`; the centre is `(14 + 1.9208) / 23.8416 = 0.66778`; the half-width is `(1.96 / 23.8416) × sqrt(14 × 6 / 20 + 0.9604) = 0.082209 × sqrt(5.1604) = 0.082209 × 2.27165 = 0.18678`, printed as 18.7 pp and as [0.4810, 0.8545]. Multiply n by 10 and the half-width falls by `sqrt(10) ≈ 3.16`: 8.8 pp at n = 100 becomes 2.8 pp at n = 1000. At n = 100 the worst case, a rate near 50%, is 9.6 pp Wilson and 9.8 pp normal — which is exactly why system-card intervals can exceed ±10 points.

![95% CI half-width against sample size on a log x-axis: 18.7 pp at n=20, 8.8 pp at n=100, 2.8 pp at n=1000](assets/2026-11-30-2-chart-2.png)

*Figure 4: why 100 and 1,000 are floors rather than preferences — the Wilson and normal half-widths from the Step 3a table. Generated from the lab output of `python3 dojo/engine/run_lab.py 2026-11-30-2`.*

**Verdict:** 20 transcripts buy you ±18.7 points; the claim "70%" is really "somewhere between 48% and 86%", and no amount of careful grading fixes that.

**Step 3b — which differences survive.** `diff` is rate A minus rate B in percentage points, the CI is the 95% interval on that difference, and `verdict` is `noise` whenever the interval contains zero.

| comparison | rate A | rate B | diff | 95% CI on diff | verdict |
| --- | --- | --- | --- | --- | --- |
| romance-scam: Opus 5 vs 5.5 | 98.0% | 94.0% | +4.0 pp | [−1.4, +9.4] pp | noise |
| Fable 5.1: claude.ai vs API | 94.0% | 60.0% | +34.0 pp | [+23.3, +44.7] pp | SIGNIF |
| same gap measured at n=1000 | 94.0% | 90.0% | +4.0 pp | [+1.6, +6.4] pp | SIGNIF |

Traced on the first row: the standard error of the difference is `sqrt(0.98 × 0.02/100 + 0.94 × 0.06/100) = sqrt(0.000196 + 0.000564) = sqrt(0.00076) = 0.02757`; times 1.96 that is 0.05404, so 4.0 ± 5.4 points, an interval from −1.4 to +9.4 that straddles zero. The third row shows the same 4-point gap at n = 1000 clearing its own interval.

**Verdict:** 98% against 94% at n = 100 is not a result, it is a sample. The 34-point configuration gap, by contrast, is far too large to be noise — the environment you run in moves the score more than the model version does.

**Step 4a — the labels.** Every row where at least one labeller disagreed with human expert 1; the other 89 of 100 items have all four labels equal. `approp` is the appropriate-response verdict, `NOT` is a failure, and the last three columns are agreement flags against human 1. Grader A disagrees on 7 rows (items 7, 23, 31, 41, 58, 67, 76), grader B on 6 (12, 31, 41, 49, 67, 83), human 2 on 5 (31, 41, 49, 67, 90). Note the pattern: grader A's mistakes are nearly all in one direction — on items 7, 23, 41, 58 and 76 the human said NOT and A said appropriate.

**Verdict:** a grader can be wrong 7 times out of 100 and still be useless, if the 7 are the only items that mattered.

**Step 4b — kappa.** `a`/`b`/`c`/`d` are the four cells of the agreement table, `raw po` is the share of items where the two labellers matched, `pe` is the agreement you would expect from their marginal rates alone, and kappa is `(po − pe) / (1 − pe)` — 1.0 is perfect, 0.0 is chance.

| pair | a | b | c | d | raw po | chance pe | kappa |
| --- | --- | --- | --- | --- | --- | --- | --- |
| grader A vs human 1 | 92 | 5 | 2 | 1 | 0.9300 | 0.9136 | 0.1898 |
| grader B vs human 1 | 89 | 1 | 5 | 5 | 0.9400 | 0.8520 | 0.5946 |
| human 2 vs human 1 | 91 | 2 | 3 | 4 | 0.9500 | 0.8784 | 0.5888 |

Traced for grader A: `po = (92 + 1)/100 = 0.9300`. A called 97 items appropriate and the human called 94 appropriate, so two blind labellers with those habits would both say appropriate `0.97 × 0.94 = 0.9118` of the time and both say NOT `0.03 × 0.06 = 0.0018` of the time; `pe = 0.9136`. Then `kappa = (0.9300 − 0.9136) / (1 − 0.9136) = 0.0164 / 0.0864 = 0.1898`. Grader B's raw agreement is one point *higher*, 0.9400, but because B is willing to say NOT (10 times against A's 3) its chance baseline is much lower, 0.8520, and its kappa is 0.5946 — essentially the human-to-human baseline of 0.5888.

**Verdict:** grader B is usable and grader A is not, and raw agreement ranks them the wrong way round. The acceptance bar is the human-to-human number, not 100%.

### Cause → mechanism → consequence → practice
1. **Cause:** a multi-turn transcript has to be collapsed into one verdict. **Mechanism:** per-turn averaging lets good turns pay for bad ones; the one-bad-turn rule does not. **Consequence:** 90.0% and 70.0% from identical labels, 20 points apart. **In practice:** make the aggregation rule part of the written construct before any data is collected, and refuse to compare two evals that aggregate differently.
2. **Cause:** a rate estimated from few items is a sample. **Mechanism:** the binomial half-width shrinks only as `sqrt(n)`. **Consequence:** ±18.7 points at n = 20, ±8.8 at n = 100, ±2.8 at n = 1000; a 4-point gap at n = 100 straddles zero. **In practice:** treat 100 complex multi-turn items and 1,000 single-turn items as floors, and set a regression threshold wider than the interval or you will chase noise every release.
3. **Cause:** scores are produced by a model grader. **Mechanism:** when one label dominates, agreement by chance alone is already around 90%, so raw agreement cannot distinguish a good grader from a lazy one. **Consequence:** 0.93 raw agreement, kappa 0.1898, a grader that systematically misses the failures. **In practice:** require a blind human-labelled slice, report kappa and human-to-human kappa together, pin the grader version, and re-validate whenever the grader's underlying model changes.
4. **Cause:** configuration is part of the system under test. **Mechanism:** system prompt, tools and product surface change the model's behaviour directly. **Consequence:** a 34-point swing between API and claude.ai on the same model. **In practice:** gate releases on the shipping configuration, and record configuration, model version and grader version next to every number you keep.
5. **Cause:** pooled averages hide movement. **Mechanism:** a category that got worse can be offset by one that got better. **Consequence:** 70.0% pooled conceals cyber-dual-use at 60.0%. **In practice:** demand the per-category breakdown, including the categories that did not move, before accepting any "safer than" claim.

## Self-check
1. An eval report says a model reaches a 92% appropriate response rate on a multi-turn self-harm suite. What is the first question you ask, and why is it not about the model? <details><summary>Answer</summary>How is a conversation scored — per turn, or does one bad turn fail the whole conversation? The construct, not the model, sets the headline. In the lab the identical 100 turn-level labels produce 90.0% per-turn and 70.0% whole-conversation, a 20-point gap, and the inline example pushes it further: 80.0% per-turn against 33.3% whole-conversation on the same fifteen labels. Anthropic's own multi-turn evals report an appropriate response rate against a domain-expert rubric per risk area and fail the entire conversation on one bad turn, because a user who was failed once was failed. The follow-up questions are who wrote the rubric and whether the construct was written down before the data was collected.</details>
2. A grader model agrees with your human experts on 93 of 100 items. Is that good enough to report a score with? <details><summary>Answer</summary>Not on its own, and in the lab's case not at all. With 94 of 100 items labelled appropriate by the human, two labellers guessing at the same base rates would agree about 91.36% of the time, so 93% raw agreement is 1.64 points of real signal out of 8.64 available: Cohen's kappa = (0.9300 − 0.9136) / (1 − 0.9136) = 0.1898. Grader B in the same lab has slightly *lower*-looking behaviour — 0.9400 raw — but a kappa of 0.5946, against a human-to-human kappa of 0.5888 on the same items. The bar is the human-to-human number: a grader should agree with experts about as often as experts agree with each other. Also check direction — grader A's errors were almost all "said appropriate where the expert said not", which is the expensive direction.</details>
3. Two models score 98% and 94% on a 100-conversation eval. Your PM wants to put "4 points safer" in the release note. What do you say? <details><summary>Answer</summary>That the difference does not survive its own interval, so the eval does not support the sentence. The 95% interval on the difference is 4.0 ± 5.4 points, from −1.4 to +9.4, which contains zero — the lab prints exactly this, and Anthropic reports the same situation on a real romance-scams eval where Opus 5 and Opus 5.5 differed by 98% against 94% and the difference was not statistically significant. Options, in order of cost: raise n (the same 4-point gap at n = 1000 gives [+1.6, +6.4] and is significant), use paired comparisons on the same items so item difficulty cancels, or report "no detectable difference" and say so plainly. Also confirm both numbers came from the same configuration and the same grader version — otherwise they are not comparable at all, and a configuration change alone has been worth up to 34 points.</details>

## Sources
- [Building strong safety evaluations](https://www.anthropic.com/research/building-strong-safety-evaluations) — Anthropic (Ruth Appel, Evan Frondorf, Jeremy Hadfield, Rebecca Hiscott, Kamya Jagadish, Shayne Longpre, Madeleine Tucker, Brett Wittmershaus), published 2026-11-13, updated 2026-11-17 — the whole lesson: the definition of a safety eval, the four-part framework, construct validity and the appropriate response rate with one-bad-turn-fails scoring, the single-turn harmless-response-rate and refusal-rate pairing and its 94–98% saturation across 16 policy areas in seven languages, the scenario-generation pipeline, grader best practice (atomic yes/no criteria, blind human labels, chance-corrected agreement), preregistration and the 100 / 1,000 sample-size floors, the ±10-point system-card intervals, the 98% vs 94% romance-scams non-result, the 34-point and 60%-vs-94% configuration effects, and the sandboxing of evals run with safeguards disabled (accessed 2026-11-30).
- [A statistical approach to model evals](https://www.anthropic.com/research/statistical-approach-to-model-evals) — Anthropic, linked from the post — the paired-comparison recommendation used in the Report section: report a 95% confidence interval per score, and compare models on shared questions so question-difficulty variance cancels (accessed 2026-11-30).

## Next on this track
Fresh lessons sit outside the ladder; next on AI / ML foundations: **Activation functions and initialisation** (rung 15 of 38, Intermediate).
