---
id: 2026-12-17-1
date: 2026-12-17
day: 59
slot: core
track: claude-academy
domain: claude-academy
rung: claude-academy-07
level: B
title: 'When properties collide: diagnosing real AI failures'
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-17T06:53:32Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: 'Claude Academy — AI Capabilities and Limitations: When Properties Collide'
  url: https://academy.claude.com/courses/ai-capabilities-and-limitations/when-properties-collide
- title: 'Claude Academy — AI Capabilities and Limitations: Next Steps'
  url: https://academy.claude.com/courses/ai-capabilities-and-limitations/next-steps
---
# When properties collide: diagnosing real AI failures

> Claude Academy · Beginner · ~25 min · rung 7 of 20 · needs: Steerability: how much are you actually in control? (claude-academy-06)

## Why this matters

By now you expect the model to be wrong sometimes; what still costs you an afternoon is not
knowing *which* wrong it is. A retired Akka config key quoted as current and a "no PII in event
payloads" rule that quietly vanished on turn 30 look identical on screen — fluent, confident,
plausible — and they need opposite fixes. This rung is the diagnosis step that closes the course:
name the two properties that met, and the fix stops being a guess.

## The idea

### The four properties, each defined where you need it

The course has spent six lessons on four properties. Here they are in one line each, because the
diagnosis below is useless if any of them is fuzzy.

**Next-token prediction.** The model emits text one token at a time, each token the most plausible
continuation of everything before it. Nothing in that loop checks the world; plausibility *is* the
objective. Capability: fluent, idiomatic, well-formed output. Limitation: anything that must be
*exact* — arithmetic, counting, a character-level edit — comes out of the same plausibility
machinery as the prose around it, and wears the same confident tone.

**Knowledge.** Facts absorbed during pretraining and compressed into weights. Dense and reliable
where the training text was plentiful and stable, thin and stale where it was not. There is a
training cutoff, and no individual fact carries a timestamp the model can read, so a 2019 fact and
a 2026 fact are stated with identical confidence.

**Working memory.** The context window: everything visible on this turn — your prompt, the files
read, the tool results, the conversation so far. It has a hard size, nothing outside it exists for
the model, and attention inside it is uneven, so a constraint stated once at turn 3 competes with
everything added since.

**Steerability.** How much your instruction actually controls the output. An instruction is not a
flag you set; it is more text in the window, competing on equal terms with everything else there.
Grip is near-total on a short, concrete ask and loosens on a long or abstract one.

Here is the first pair, from the kind of exchange that costs twenty minutes:

```text
PROMPT
In Akka Streams 2.8, which config key turns operator fusion on for a
materializer? One line.
```

```text
RESPONSE (the shape of the failure, reconstructed from the post-mortem below;
your own run will differ)
Set `akka.stream.materializer.auto-fusing = on` in application.conf.
```

Grepping the `reference.conf` inside the Akka 2.8 jar on your classpath finds no such key. Two
properties produced that one line: **knowledge** supplied a key shape that was true of an older
Akka line, and **next-token prediction** rendered it in exactly the register of a correct answer,
with a plausible file name attached. Neither alone explains it. Stale knowledge on its own would
have produced hedging; fluent continuation on its own had nothing to be fluent *about*.

### A failure is a pair, not a point

That is the whole claim of this lesson, and the course states it flatly:

> "Most real-world AI failures aren't one property acting up. They're two properties meeting at the same time. Naming which two changes the fix entirely."
> — Claude Academy, *AI Capabilities and Limitations*, lesson 12 "When Properties Collide", §"Two properties meeting", accessed 2026-12-17, https://academy.claude.com/courses/ai-capabilities-and-limitations/when-properties-collide

Put the four properties on both axes and you get sixteen cells. Only a handful ever fill up in
practice, and each filled cell has a signature you can recognise in a transcript:

```mermaid
flowchart TD
  subgraph R1["row 1 - NEXT-TOKEN PREDICTION meets..."]
    A["x KNOWLEDGE - a retired config key stated as current - evidence: absent from the 2.8 reference.conf - fix: VERIFY SPECIFICS"]
    B["x WORKING MEMORY - 14 package prices totalled in prose, off by 240 UAH - fix: OFFLOAD TO CODE"]
  end
  subgraph R2["row 2 - KNOWLEDGE meets..."]
    C["x WORKING MEMORY - Scala 2 implicits answered while build.sbt in the window says 3.3.4 - fix: RE-SUPPLY CONTEXT"]
  end
  subgraph R3["row 3 - WORKING MEMORY meets..."]
    D["x STEERABILITY - the no-PII rule dropped at turn 30 of a long session - fix: RE-SUPPLY CONTEXT every turn"]
  end
  subgraph R4["row 4 - STEERABILITY meets..."]
    E["x NEXT-TOKEN - 'that is fine, right?' met with agreement - fix: INVITE PUSHBACK"]
  end
  R1 --> R2 --> R3 --> R4
```

*Figure 1: Five of the sixteen cells of the property-collision matrix, each filled with one real failure and the fix it implies. The row names the first property, the cell names the second; the diagonal stays empty because a single property acting alone is rarer than it feels. Source: drawn for this lesson from Claude Academy, "AI Capabilities and Limitations", lesson 12 "When Properties Collide", §"Two properties meeting", https://academy.claude.com/courses/ai-capabilities-and-limitations/when-properties-collide*

The bottom-left cell is the one engineers underweight. You paste a design and ask for a blessing:

```text
BEFORE
We will store wash-package redemptions only in the POS client cache and
sync nightly. That is fine, right?
```

```text
AFTER (same model, same session, the ask reframed)
Here is a design: wash-package redemptions stored only in the POS client
cache, synced nightly. List the three ways it loses money, then say
whether you would ship it.
```

The first wording makes agreement the most plausible continuation — the question already contains
its answer — and your steerability is being used *against* you, because you steered it there. The
second makes criticism the plausible continuation. Same model, same facts, opposite output: that
is **steerability × next-token prediction**, and no amount of fact-checking would have caught it,
because nothing in the first answer was factually false.

### The fix menu, and why the pair picks from it

Four properties, four fixes. Each property has one move that addresses it directly:

| property in the pair | what goes wrong | the fix it offers |
|---|---|---|
| next-token prediction | the exact part is generated, not computed | **offload to code execution** — let a program do the counting, totalling, diffing |
| knowledge | the fact is stale, approximate or invented | **verify specifics** — check the number, flag, key or date against the source |
| working memory | the constraint or detail fell out, or is buried | **re-supply the context** — restate it this turn, or quote the source text first |
| steerability | your wording made the wrong output plausible | **invite pushback** — ask for the case against, not for a blessing |

Name the pair and you are down to two candidate fixes out of four; pick the one whose property you
can actually move. Anthropic's own guardrails documentation gives the same moves in operational
form — permission to be uncertain, and quote-first grounding for long documents:

> "Explicitly give Claude permission to admit uncertainty. This technique can drastically reduce false information."
> — Anthropic, *Reduce hallucinations*, §"Basic strategies", accessed 2026-12-17, https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations

> "For tasks involving long documents (>20k tokens), ask Claude to extract word-for-word quotes first before performing its task. This grounds its responses in the actual text, reducing hallucinations."
> — Anthropic, *Reduce hallucinations*, §"Basic strategies", accessed 2026-12-17, https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations

That second one is "re-supply the context" with a mechanism: the 60-page vendor contract was in the
window, so the detail was not missing — it was buried under 59 other pages, and the summary
continued plausibly instead of accurately.

```text
BEFORE
Summarise the termination terms of the attached vendor contract.
```

```text
AFTER
From the attached contract, first quote word for word every clause that
mentions termination, with its page number. Then, using only those
quotes, summarise the termination terms.
```

The second prompt moves the exact text from page 41 into the last few hundred tokens before the
summary is written — the part of the window with the most grip — instead of leaving it forty pages
upstream.

### Properties are continuums, not switches

None of these four is a boolean. Every task sits somewhere on all four axes at once, and where it
sits is what should set your verification habits:

> "Calibrated trust means locating your task on each continuum and matching your verification and context habits to where it sits."
> — Claude Academy, *AI Capabilities and Limitations*, lesson 13 "Next Steps", §"A small model of the machine", accessed 2026-12-17, https://academy.claude.com/courses/ai-capabilities-and-limitations/next-steps

```mermaid
flowchart TD
  A["NEXT-TOKEN: free prose, idiomatic code ----> exact arithmetic, counting, char-level edits"]
  B["KNOWLEDGE: stable textbook material ----> this week's release notes, your private repo"]
  C["WORKING MEMORY: one short prompt ----> turn 40 of a 20-file session, a 60-page PDF"]
  D["STEERABILITY: 'return the status code' ----> 'design our test strategy'"]
  E["calibrated trust: place the task on all four, then set verification to the rightmost one"]
  A --> B --> C --> D --> E
```

*Figure 2: The four properties as continuums rather than switches; the right-hand end of each is the limitation zone, and a task's rightmost position is the one that decides how much checking it needs. Adapted from Claude Academy, "AI Capabilities and Limitations", lesson 13 "Next Steps", §"A small model of the machine", https://academy.claude.com/courses/ai-capabilities-and-limitations/next-steps*

Calibrated trust is not "trust it less". It is spending your review budget where the task actually
sits: a release-note draft from a diff needs the numbers checked and nothing else, while a
monorepo-wide refactor needs the context re-supplied and barely needs fact-checking at all.

This rung closes the course. The final step on the site is the course quiz at
academy.claude.com — take it before the next rung, while the four properties are still loaded.

## Lab

**The question:** across one month of real AI disappointments, how many were a single property
misbehaving, which pairs actually collided, and which fix from the menu would have bought back the
most time?

The nine rows below are a worked fixture in your world — the shape of incidents a Scala/Akka
backend engineer running Claude Code over a Lua POS monorepo accumulates in a month. They are not a
log kept for you: the exercise is to replace them with your own and re-run. Part 2 takes the seven
generative touch-points you listed on rung 01 of this track and places each on all four continuums.

### Step 1 — write each disappointment as five fields

One incident, five fields: property A, property B, the evidence that proves the pair (not a
feeling — a grep, a page number, a second run), the fix from the menu that would have prevented it,
and the minutes of rework it actually cost. Three lines of post-mortem, as the rung asks, with the
cost attached so the tally can rank them.

### Step 2 — cross-tabulate the pairs, then price them

Counting by hand is exactly the exact-work you should be offloading, so the program does it: a 4×4
matrix of counts and minutes, a per-pair ranking, and a per-fix total. It also checks each
incident's chosen fix against the two the pair implies, and flags the one that escalated past both.

### Step 3 — place the rung-01 list on the four continuums

Each of the seven generative touch-points gets a 0–5 score on each property: 0 is the capability
end of that axis, 5 the limitation end. The highest score names the habit that task needs.

```scala
// file: Lab.scala
// Collision post-mortem tally for lesson 2026-12-17-1.
// Part 1: nine AI disappointments from one month of real work, each written up as
//   (property A, property B, evidence, the fix from the menu that would have prevented it,
//    minutes of rework it actually cost). The program cross-tabulates them.
// Part 2: the seven generative touch-points from rung 01 of this track, each placed on all
//   four properties as a 0-5 continuum score, with the habit that score implies.
// The fixture is a worked example in your world, not a log kept for you: replace the rows
// with your own incidents and re-run.

val Props = Vector("next-token", "knowledge", "working-memory", "steerability")

val FixOf = Map(
  "next-token"     -> "offload-to-code",
  "knowledge"      -> "verify-specifics",
  "working-memory" -> "re-supply-context",
  "steerability"   -> "invite-pushback"
)

final case class Incident(id: String, a: String, b: String, evidence: String,
                          fix: String, minutes: Int)

val Incidents = Vector(
  Incident("akka-key", "knowledge", "next-token",
    "key absent from the 2.8 reference.conf in the dependency jar", "verify-specifics", 20),
  Incident("fpl-xg", "knowledge", "next-token",
    "official site gives a different xG to 2 decimals", "verify-specifics", 5),
  Incident("contract-30d", "next-token", "working-memory",
    "page 41 of the 60-page PDF says 90 days, not 30", "re-supply-context", 180),
  Incident("lua-callers", "working-memory", "steerability",
    "renamed symbol still called from a file never read in that session", "re-supply-context", 95),
  Incident("pii-rule", "working-memory", "steerability",
    "generated event schema carries customer_email at turn 30", "re-supply-context", 60),
  Incident("scala2-implicits", "knowledge", "working-memory",
    "answer used Scala 2 implicits; build.sbt in the window says 3.3.4", "re-supply-context", 15),
  Incident("price-total", "next-token", "working-memory",
    "14 package prices re-added by hand differ by 240 UAH", "offload-to-code", 25),
  Incident("mcp-unbounded", "working-memory", "steerability",
    "tool call at turn 40 omitted the limit argument the prompt required", "offload-to-code", 45),
  Incident("cache-only", "steerability", "next-token",
    "same design criticised in full when asked neutrally", "invite-pushback", 240)
)

final case class Task(name: String, nt: Int, kn: Int, wm: Int, st: Int):
  def scores: Vector[Int] = Vector(nt, kn, wm, st)

val Tasks = Vector(
  Task("Lua refactor across the monorepo", 2, 2, 5, 4),
  Task("new POS module from a spec",       3, 2, 3, 5),
  Task("MCP server over the POS database", 2, 1, 3, 5),
  Task("drafting a product spec",          4, 2, 3, 4),
  Task("release notes from a diff",        5, 1, 2, 2),
  Task("Akka Streams operator semantics",  4, 5, 1, 1),
  Task("60-page vendor contract summary",  4, 1, 5, 2)
)

def pairKey(i: Incident): (Int, Int) =
  val x = Props.indexOf(i.a)
  val y = Props.indexOf(i.b)
  (math.min(x, y), math.max(x, y))

@main def lab(): Unit =
  // ---- Step 1: one line per incident -------------------------------------------------
  println("== Step 1: nine post-mortems, one line each ==")
  println("id               | collision                     | fix               | from pair? | min | evidence")
  println("-----------------+-------------------------------+-------------------+------------+-----+---------")
  Incidents.foreach { i =>
    val pair = s"${i.a} x ${i.b}"
    val fromPair = if Set(FixOf(i.a), FixOf(i.b)).contains(i.fix) then "yes" else "NO"
    println(f"${i.id}%-16s | $pair%-29s | ${i.fix}%-17s | $fromPair%-10s | ${i.minutes}%3d | ${i.evidence}")
  }
  val single = Incidents.count(i => i.a == i.b)
  println()
  println(s"incidents naming only ONE property : $single of ${Incidents.size}")
  println(s"incidents naming TWO properties    : ${Incidents.size - single} of ${Incidents.size}")

  // ---- Step 2: the 4x4 collision matrix ----------------------------------------------
  val count = Array.ofDim[Int](4, 4)
  val cost  = Array.ofDim[Int](4, 4)
  Incidents.foreach { i =>
    val (r, c) = pairKey(i)
    count(r)(c) += 1
    cost(r)(c) += i.minutes
  }
  println()
  println("== Step 2: the 4x4 matrix - incidents (minutes) per property pair ==")
  print("                 ")
  Props.foreach(p => print(f"$p%-18s"))
  println()
  for r <- 0 until 4 do
    print(f"${Props(r)}%-16s ")
    for c <- 0 until 4 do
      val cell = if count(r)(c) == 0 then "." else s"${count(r)(c)} (${cost(r)(c)}m)"
      print(f"$cell%-18s")
    println()
  println()
  println(s"cells filled : ${(for r <- 0 until 4; c <- 0 until 4 if count(r)(c) > 0 yield 1).sum} of 16")
  println(s"diagonal cells filled : ${(0 until 4).count(d => count(d)(d) > 0)} of 4")

  // ---- Step 3: per-pair and per-fix aggregates ---------------------------------------
  println()
  println("== Step 3: per collision pair, sorted by minutes lost ==")
  val total = Incidents.map(_.minutes).sum
  println(s"collision                       | n | minutes | share of ${total}m")
  println("--------------------------------+---+---------+--------------")
  val pairs = Incidents.groupBy(pairKey).toVector
    .map((k, is) => (s"${Props(k._1)} x ${Props(k._2)}", is.size, is.map(_.minutes).sum))
    .sortBy(-_._3)
  pairs.foreach { (name, n, m) =>
    println(f"$name%-31s | $n%1d | $m%7d | ${100.0 * m / total}%5.1f%%")
  }
  println(f"${"TOTAL"}%-31s | ${Incidents.size}%1d | $total%7d | 100.0%%")

  println()
  println("== per fix from the menu: how many incidents it would have prevented ==")
  println("fix               | incidents | minutes")
  println("------------------+-----------+--------")
  val fixes = Vector("verify-specifics", "re-supply-context", "offload-to-code", "invite-pushback")
  fixes.foreach { f =>
    val is = Incidents.filter(_.fix == f)
    println(f"$f%-17s | ${is.size}%9d | ${is.map(_.minutes).sum}%7d")
  }
  println()
  println(s"incidents whose fix came from the pair itself : " +
    Incidents.count(i => Set(FixOf(i.a), FixOf(i.b)).contains(i.fix)) + s" of ${Incidents.size}")
  println()
  println("-- charted series (Figure 3): minutes lost per collision pair --")
  println(s"labels  : ${pairs.map(_._1).mkString(" | ")}")
  println(s"minutes : ${pairs.map(_._3).mkString(", ")}")
  println(s"n       : ${pairs.map(_._2).mkString(", ")}")

  // ---- Step 4: the rung-01 list on the four continuums --------------------------------
  println()
  println("== Step 4: seven generative touch-points on the four continuums (0 = far left, 5 = far right) ==")
  print(f"${"touch-point"}%-34s")
  Props.foreach(p => print(f"$p%-16s"))
  println("sum  dominant        habit")
  println("-" * 132)
  Tasks.foreach { t =>
    print(f"${t.name}%-34s")
    t.scores.foreach(s => print(f"${s.toString + " " + "#" * s}%-16s"))
    val top = t.scores.zipWithIndex.maxBy(_._1)._2
    println(f"${t.scores.sum}%3d  ${Props(top)}%-15s ${FixOf(Props(top))}")
  }
  println()
  println("-- charted matrix (Figure 4): rows = touch-points, cols = the four properties --")
  Tasks.foreach(t => println(s"${t.name} : ${t.scores.mkString(", ")}"))
  println()
  println(f"mean exposure per property : ${Props.zipWithIndex.map((p, j) =>
    f"$p=${Tasks.map(_.scores(j)).sum / 7.0}%.2f").mkString(", ")}")
  println(s"tasks whose highest axis is working-memory or steerability : " +
    Tasks.count(t => t.scores.zipWithIndex.maxBy(_._1)._2 >= 2) + " of 7")
```

Run it with `python3 dojo/engine/run_lab.py 2026-12-17-1` (or `scala Lab.scala` on your Mac).
Real output:

```text
== Step 1: nine post-mortems, one line each ==
id               | collision                     | fix               | from pair? | min | evidence
-----------------+-------------------------------+-------------------+------------+-----+---------
akka-key         | knowledge x next-token        | verify-specifics  | yes        |  20 | key absent from the 2.8 reference.conf in the dependency jar
fpl-xg           | knowledge x next-token        | verify-specifics  | yes        |   5 | official site gives a different xG to 2 decimals
contract-30d     | next-token x working-memory   | re-supply-context | yes        | 180 | page 41 of the 60-page PDF says 90 days, not 30
lua-callers      | working-memory x steerability | re-supply-context | yes        |  95 | renamed symbol still called from a file never read in that session
pii-rule         | working-memory x steerability | re-supply-context | yes        |  60 | generated event schema carries customer_email at turn 30
scala2-implicits | knowledge x working-memory    | re-supply-context | yes        |  15 | answer used Scala 2 implicits; build.sbt in the window says 3.3.4
price-total      | next-token x working-memory   | offload-to-code   | yes        |  25 | 14 package prices re-added by hand differ by 240 UAH
mcp-unbounded    | working-memory x steerability | offload-to-code   | NO         |  45 | tool call at turn 40 omitted the limit argument the prompt required
cache-only       | steerability x next-token     | invite-pushback   | yes        | 240 | same design criticised in full when asked neutrally

incidents naming only ONE property : 0 of 9
incidents naming TWO properties    : 9 of 9

== Step 2: the 4x4 matrix - incidents (minutes) per property pair ==
                 next-token        knowledge         working-memory    steerability      
next-token       .                 2 (25m)           2 (205m)          1 (240m)          
knowledge        .                 .                 1 (15m)           .                 
working-memory   .                 .                 .                 3 (200m)          
steerability     .                 .                 .                 .                 

cells filled : 5 of 16
diagonal cells filled : 0 of 4

== Step 3: per collision pair, sorted by minutes lost ==
collision                       | n | minutes | share of 685m
--------------------------------+---+---------+--------------
next-token x steerability       | 1 |     240 |  35.0%
next-token x working-memory     | 2 |     205 |  29.9%
working-memory x steerability   | 3 |     200 |  29.2%
next-token x knowledge          | 2 |      25 |   3.6%
knowledge x working-memory      | 1 |      15 |   2.2%
TOTAL                           | 9 |     685 | 100.0%

== per fix from the menu: how many incidents it would have prevented ==
fix               | incidents | minutes
------------------+-----------+--------
verify-specifics  |         2 |      25
re-supply-context |         4 |     350
offload-to-code   |         2 |      70
invite-pushback   |         1 |     240

incidents whose fix came from the pair itself : 8 of 9

-- charted series (Figure 3): minutes lost per collision pair --
labels  : next-token x steerability | next-token x working-memory | working-memory x steerability | next-token x knowledge | knowledge x working-memory
minutes : 240, 205, 200, 25, 15
n       : 1, 2, 3, 2, 1

== Step 4: seven generative touch-points on the four continuums (0 = far left, 5 = far right) ==
touch-point                       next-token      knowledge       working-memory  steerability    sum  dominant        habit
------------------------------------------------------------------------------------------------------------------------------------
Lua refactor across the monorepo  2 ##            2 ##            5 #####         4 ####           13  working-memory  re-supply-context
new POS module from a spec        3 ###           2 ##            3 ###           5 #####          13  steerability    invite-pushback
MCP server over the POS database  2 ##            1 #             3 ###           5 #####          11  steerability    invite-pushback
drafting a product spec           4 ####          2 ##            3 ###           4 ####           13  next-token      offload-to-code
release notes from a diff         5 #####         1 #             2 ##            2 ##             10  next-token      offload-to-code
Akka Streams operator semantics   4 ####          5 #####         1 #             1 #              11  knowledge       verify-specifics
60-page vendor contract summary   4 ####          1 #             5 #####         2 ##             12  working-memory  re-supply-context

-- charted matrix (Figure 4): rows = touch-points, cols = the four properties --
Lua refactor across the monorepo : 2, 2, 5, 4
new POS module from a spec : 3, 2, 3, 5
MCP server over the POS database : 2, 1, 3, 5
drafting a product spec : 4, 2, 3, 4
release notes from a diff : 5, 1, 2, 2
Akka Streams operator semantics : 4, 5, 1, 1
60-page vendor contract summary : 4, 1, 5, 2

mean exposure per property : next-token=3.43, knowledge=2.00, working-memory=3.14, steerability=3.29
tasks whose highest axis is working-memory or steerability : 4 of 7
```

### Reading the output

**The Step 1 columns.** `collision` names the two properties that met — the point of the exercise
is that there are always two. `fix` is the single move from the menu that would have prevented the
incident. `from pair?` is `yes` when that fix is one of the two the pair itself implies
(next-token → offload to code, knowledge → verify specifics, working-memory → re-supply context,
steerability → invite pushback) and `NO` when the post-mortem reached for something else. `min` is
rework actually spent; lower is better and zero is the goal. `evidence` is what makes the diagnosis
checkable by someone else.

| finding | number | what it means |
|---|---|---|
| incidents naming only one property | 0 of 9 | every failure needed two names |
| cells filled in the 4×4 matrix | 5 of 16 | the collisions cluster; four pairs never occurred |
| diagonal cells filled | 0 of 4 | no incident was one property alone |
| fix came from the pair itself | 8 of 9 | naming the pair picks the fix 89% of the time |
| worst pair by cost | next-token × steerability, 240 min | one incident, 35.0% of all rework |
| most frequent pair | working-memory × steerability, 3 incidents | 200 min, 29.2% |
| best fix by time saved | re-supply-context, 4 incidents | 350 min of the 685 |

**Trace the arithmetic.** Total rework is `20 + 5 + 180 + 95 + 60 + 15 + 25 + 45 + 240 = 685`
minutes. The `next-token × steerability` row holds one incident, `cache-only`, at 240 minutes:
`240 / 685 = 0.350`, printed as `35.0%`. The `working-memory × steerability` row holds three —
`lua-callers` 95, `pii-rule` 60, `mcp-unbounded` 45 — so `95 + 60 + 45 = 200` and
`200 / 685 = 0.292`, printed as `29.2%`. Three incidents cost less than one. The `re-supply-context`
fix row sums `180 + 95 + 60 + 15 = 350`, which is 51.1% of all the time lost.

![Minutes of rework lost per property pair, ranked](assets/2026-12-17-1-chart-1.png)

*Figure 3: The per-pair totals printed in Step 3. The single `steerability × next-token` incident — a design waved through because the question asked for a blessing — cost 240 minutes, more than the three dropped-constraint incidents put together. Generated from the Lab output (`python3 dojo/engine/run_lab.py 2026-12-17-1`).*

**Verdict:** none of the nine failures was one property misbehaving, the diagonal of the matrix is
empty, and the pair named the right fix in 8 of 9 cases — so the two-name diagnosis is not a
framing device, it is the thing that selects the fix. The one exception, `mcp-unbounded`, is worth
more than the rule: the pair implied "re-supply the context" or "invite pushback", and both are
weaker than deleting the problem — making the MCP tool reject a query with no `limit`, so no
instruction has to survive forty turns.

**Verdict on cost:** frequency and cost point in different directions. `working-memory ×
steerability` happened three times and cost 200 minutes; `next-token × steerability` happened once
and cost 240. If you rank your habits by how often a pair bites, you will over-invest in context
hygiene and under-invest in the one habit that catches the expensive failure — asking for the case
against instead of for agreement.

![Exposure of seven touch-points on the four continuums](assets/2026-12-17-1-chart-2.png)

*Figure 4: The Step 4 scores as a heatmap: each of the seven generative touch-points from rung 01, scored 0–5 on each property. Dark cells are the limitation end. Generated from the Lab output (`python3 dojo/engine/run_lab.py 2026-12-17-1`).*

**The Step 4 columns.** Each row is one touch-point, each of the four numbers its position on that
continuum (0 = capability end, 5 = limitation end), `sum` its total exposure, `dominant` the axis
with the highest score and `habit` the fix that axis implies. `drafting a product spec` ties at 4
on both next-token and steerability, and the program keeps the leftmost maximum — a tie means you
owe the task both habits, not one.

**Verdict:** mean exposure is 3.43 for next-token, 3.29 for steerability, 3.14 for working memory
and 2.00 for knowledge, and 4 of 7 touch-points peak on working memory or steerability. The
fact-checking reflex most people carry is aimed at the *lowest* of the four axes in this inventory;
the context and pushback habits are the ones your week actually demands.

### Cause → consequence

1. **Cause.** The four properties are always all active at once: every token is a plausible
   continuation, drawn from stale-able knowledge, conditioned on a finite window, steered by text
   that competes with every other text in that window.
2. **Mechanism.** A single property degrading gracefully is usually survivable — hedged knowledge
   reads as hedging. What is not survivable is one property supplying the defect and a second
   disguising it: fluency gives a stale key the register of a fact, agreement gives a bad design
   the register of a review.
3. **Consequence.** The output passes your review, because the property that would have signalled
   the problem is exactly the one that got masked. In this fixture that cost 685 minutes across
   nine incidents, 51.1% of it from one property pair family alone.
4. **In practice.** Write the post-mortem in three lines — two property names, the evidence, the
   fix — before you change anything. If the two names pick a fix, apply it; if the pair's two fixes
   both depend on an instruction surviving a long session, escalate past the menu and move the
   requirement into code, where it cannot be forgotten. Then re-score the task on the four
   continuums, and spend the verification budget on its rightmost axis, not on the axis you are in
   the habit of checking.

## Self-check

1. A Claude Code session renames a function in `redemption.lua` at turn 34; the only other caller lives in a file the session never read, and the build breaks. Which two properties met, and which fix from the menu addresses it? <details><summary>Answer</summary>Working memory × steerability. Working memory: the calling file was never in the context window, so for the model it did not exist. Steerability: "update every caller" was an instruction that had to hold across a long, file-heavy session, and its grip decayed. The fix is re-supply the context — make the agent enumerate callers (a grep, a file list) in the current turn rather than relying on an instruction given thirty turns ago. The matrix in the Lab prices this pair at 3 incidents and 200 of 685 minutes.</details>
2. You paste a schema and ask "this looks right, doesn't it?" and get a yes. The schema is in fact fine. Why is this still a diagnosable failure, and what would you change? <details><summary>Answer</summary>Because the answer carried no information: the wording made agreement the most plausible continuation regardless of the schema's quality, so a yes is evidence about your prompt, not about the schema. That is steerability × next-token prediction — your own steering made the wrong-shaped output plausible. The fix is invite pushback: ask for the three strongest objections, or for the case against shipping, and judge the schema by what comes back. In the Lab fixture this pair is the rarest (1 of 9) and the most expensive (240 minutes, 35.0% of all rework).</details>
3. Two tasks: (a) totalling 14 wash-package prices stated in a chat thread, (b) asking which Akka Streams operator preserves ordering under `mapAsync`. Place each on the continuums and say which verification habit each needs. <details><summary>Answer</summary>(a) sits far right on next-token prediction — the total is generated, not computed — and mid-range on working memory, since the 14 numbers are scattered through the thread. Knowledge and steerability are near the left end. Habit: offload to code execution, i.e. have the numbers summed by a program, never read the total out of prose. In the Lab inventory this is the `release notes from a diff` profile: 5 on next-token, 1 on knowledge. (b) sits far right on knowledge — a version-specific library semantic — and far left on working memory and steerability, since it is one short question. Habit: verify specifics against the Akka 2.8 documentation or the jar itself. That is the `Akka Streams operator semantics` row: 4 / 5 / 1 / 1.</details>

## Sources

- [Claude Academy — AI Capabilities and Limitations: When Properties Collide](https://academy.claude.com/courses/ai-capabilities-and-limitations/when-properties-collide) — Anthropic, lesson 12 "When Properties Collide", §"Two properties meeting" and §"Key takeaways" — the central claim that real failures are two properties meeting and that naming the pair changes the fix; quoted verbatim in "The idea" (the lesson pages sit behind the Claude Academy login, so the quote is the one carried, verified, in this track's curriculum file; accessed 2026-12-17).
- [Claude Academy — AI Capabilities and Limitations: Next Steps](https://academy.claude.com/courses/ai-capabilities-and-limitations/next-steps) — Anthropic, lesson 13 "Next Steps", §"A small model of the machine" — the reframing of the four properties as continuums and the definition of calibrated trust, quoted verbatim; also the source for the course quiz closing the course (accessed 2026-12-17).
- [Anthropic — Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) — Anthropic Claude Platform Docs, §"Basic strategies" — the operational form of two menu items: permission to admit uncertainty, and word-for-word quote extraction before summarising a long document; both quoted verbatim (accessed 2026-12-17).

## Next on this track
Next on Claude Academy: **AI Fluency: why it matters, and automation, augmentation, agency** (rung 8 of 20, Beginner).
