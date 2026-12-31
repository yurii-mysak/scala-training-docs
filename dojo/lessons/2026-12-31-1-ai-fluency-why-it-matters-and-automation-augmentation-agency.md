---
id: 2026-12-31-1
date: 2026-12-31
day: 70
slot: core
track: claude-academy
domain: claude-academy
rung: claude-academy-08
level: B
title: 'AI Fluency: why it matters, and automation, augmentation, agency'
est_min: 20
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-31T06:53:42Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: 'Claude Academy — AI Fluency: Introduction to AI Fluency'
  url: https://academy.claude.com/courses/ai-fluency-framework-foundations/introduction-to-ai-fluency
- title: 'Claude Academy — AI Fluency: Why do we need AI Fluency?'
  url: https://academy.claude.com/courses/ai-fluency-framework-foundations/why-do-we-need-ai-fluency
- title: 'Anthropic — AI Fluency: Framework and Foundations (course page)'
  url: https://academy.claude.com/courses/ai-fluency-framework-foundations
---
# AI Fluency: why it matters, and automation, augmentation, agency

> Claude Academy · Beginner · ~20 min · rung 8 of 20 · needs: When properties collide: diagnosing real AI failures (claude-academy-07)

## Why this matters

You ran all three of these modes last week and named none of them: a scalafmt-and-warnings
pass, a two-hour argument about the car-wash subscription spec, and a scheduled agent that
worked while you slept. The previous rung was about what the machine is; this one is about which
of the three relationships you are in, because the mode you pick decides where your time goes,
what you must check, and what has to be configured before anything runs without you.

## The idea

The course that starts here is not about the technology. It is about the collaboration, and it
states its own scope in one line on the course page:

> "Learn to collaborate with AI effectively, efficiently, ethically, and safely using the 4D framework."
> — Anthropic, *AI Fluency: Framework and Foundations* (course page), accessed 2026-12-31, https://academy.claude.com/courses/ai-fluency-framework-foundations

The verb is *collaborate*, and the four adverbs are the definition of fluency, not decoration.
Each one fails differently in your work. **Effectively**: the output does the job — the migration
applies, the spec answers the question the franchise owner will ask. **Efficiently**: getting it
cost less than doing it yourself, counted in your attention, not in tokens; a session that
produced a good answer after ninety minutes of steering you could have spent writing it is a
fluency failure even though the answer is right. **Ethically**: the car-wash platform holds
customer plate numbers and payment history, and what you paste into a context window, what you
let a tool read, and whose work you present as yours are all decisions you make, not the model.
**Safely**: the blast radius when it is wrong — a review comment is cheap, a pushed commit is
not, a schema migration run against production is a different category again.

### Three ways of engaging, not three products

The first lesson's organising distinction is between three modes of interaction. The course page
puts it among its objectives:

> "Distinguish Automation, Augmentation, and Agency as three ways of engaging with AI."
> — Anthropic, *AI Fluency: Framework and Foundations* (course page), accessed 2026-12-31, https://academy.claude.com/courses/ai-fluency-framework-foundations

Same model, same API, same Claude Code binary: the difference is entirely in how you set up the
relationship (Claude Academy, "AI Fluency: Framework and Foundations", lesson 1 "Introduction to
AI Fluency", §"Key takeaways"). Across the three, your role shrinks from naming every step to
naming the goal and the fence around it.

```mermaid
flowchart TD
  subgraph A["AUTOMATION - the AI executes a task you specified"]
    A1["you: specify every step, the files, the constraints"]
    A2["AI: executes - no judgement was asked for"]
    A3["your example: scalafmt and the 17 unused warnings"]
    A1 --> A2 --> A3
  end
  subgraph B["AUGMENTATION - thinking and execution partners"]
    B1["you: bring the problem, push back, change your mind"]
    B2["AI: proposes, objects, drafts - the work is joint"]
    B3["your example: co-writing the subscription spec"]
    B1 --> B2 --> B3
  end
  subgraph C["AGENCY - the AI acts independently on your behalf"]
    C1["you: set the goal, the knowledge, the tools, the limits"]
    C2["AI: plans and acts alone inside them"]
    C3["your example: the nightly PR triage agent"]
    C1 --> C2 --> C3
  end
  A --> B --> C
```

*Figure 1: The three modes as a single gradient — the human's contribution moves from "specifies every step" at the top to "sets goals and guardrails" at the bottom, while the AI's span of independent action grows. Drawn for this lesson from Claude Academy, "AI Fluency: Framework and Foundations", lesson 1 "Introduction to AI Fluency", §"Key takeaways", https://academy.claude.com/courses/ai-fluency-framework-foundations/introduction-to-ai-fluency*

**Automation** is the AI executing a specific task on your instructions. You already know what
the result should look like; what you are buying is the typing and the tedium. The whole of your
judgement went in before the prompt and comes back out at review time:

```text
PROMPT (illustrative - automation: every step named)
In carwash-pos/, run scalafmt with the repo .scalafmt.conf, then clear the
17 -Wunused warnings the compiler reports. Do not change behaviour, do not
touch a public signature. Print a diff summary when you are done.
```

```text
RESPONSE SHAPE (illustrative)
scalafmt: 34 files reformatted.
-Wunused: 17 -> 0. 11 unused imports removed, 4 unused private vals
deleted, 2 unused pattern binders renamed to _.
No public signature changed. Diff: 41 files, +86 -131.
```

Nothing in that exchange asked the model what it thought, and nothing should have: the
correctness criterion is "does the diff match what I said", which you can check in two minutes.
Automation is the cheapest mode and the one people under-use, because it feels unambitious.

**Augmentation** is the mode where you and the AI work as thinking and execution partners — the
output of the exchange is not only an artifact, it is a change in what *you* understand
(Claude Academy, "AI Fluency: Framework and Foundations", lesson 2 "Why do we need AI Fluency?").
The course describes the mode in exactly those terms:

> "You and AI collaborate as creative thinking and task execution partners"
> — Anthropic, *AI Fluency: Framework and Foundations*, lesson 2 "Why do we need AI Fluency?", accessed 2026-12-31, https://academy.claude.com/courses/ai-fluency-framework-foundations/why-do-we-need-ai-fluency

Here you deliberately do not specify the steps, because specifying them would throw away the
thing you came for:

```text
PROMPT (illustrative - augmentation: the problem, not the steps)
Here is the draft subscription spec for the car-wash platform. Before you
improve anything: name the three assumptions in it that hurt most if they
are wrong, say which one a Kyiv franchise owner objects to first, and
argue against the spec. Then stop.
```

```text
RESPONSE SHAPE (illustrative)
1. Unlimited washes assumes bay capacity is never the binding constraint.
2. Billing on the signup date assumes churn is uncorrelated with payday.
3. One price per city assumes franchise cost structures are comparable.
The owner objects to (1) first: on a Saturday, subscribers crowd out
walk-ins who pay more per wash and the bay is the scarce resource.
```

The value is not the paragraph; it is that your next draft of the spec has a capacity clause in
it. Augmentation is where a QA Lead's instincts pay: the prompt asks for the case against, which
is the move from the previous rung that stops your own steering from producing agreement.

**Agency** is the AI working independently on your behalf, inside a setup you built. You are not
in the loop while it runs, so everything you would normally supply turn by turn has to be
supplied in advance: the goal, the knowledge it must respect, the tools it may use, and the
limits it may not cross.

```text
STANDING SETUP, written once (illustrative)
goal      : every new PR gets a first-pass review within 12 hours
knowledge : CLAUDE.md - Scala 3 only, no new dependency without an ADR
skills    : review-checklist, adr-template
tools     : MCP server over the POS database (read-only), gh
limits    : comment only - never push, never close, stop after 20 PRs
```

```text
WHAT YOU READ THE NEXT MORNING (illustrative action trail)
03:10 gh pr list -> 6 open, 3 new since 15:00
03:11 PR #412 read 9 files, ran review-checklist -> 2 comments posted
03:14 PR #413 adds circe-yaml -> flagged: no ADR, comment posted
03:18 PR #414 schema change -> queried pos_db read-only, 1 comment posted
03:19 stop: 3 PRs reviewed, 0 pushes, 0 closes
```

Every line of that trail is a decision you did not make at the time, and each one is traceable to
something you did configure: the ADR rule came from `CLAUDE.md`, the read-only query from the
tool you exposed, the absence of a push from the limit. Agency is not the model becoming more
capable; it is you moving your judgement from the prompt into the configuration.

### Picking the column

The three are not a maturity ladder with agency at the top. The right mode is the cheapest one
that fits the task, and the common mistakes run in both directions: steering a mechanical
refactor turn by turn, or handing a design decision to a scheduled agent that has no way to know
what the franchise owner wants.

```mermaid
flowchart TD
  Q1{"Do you already know the steps and the shape of the result?"}
  Q1 -- yes --> AUT["AUTOMATION: name the steps, check the diff"]
  Q1 -- no --> Q2{"Does your own understanding have to change by the end?"}
  Q2 -- yes --> AUG["AUGMENTATION: stay in the loop, ask for the case against"]
  Q2 -- no --> Q3{"Will this run again, without you, many times?"}
  Q3 -- no --> AUG
  Q3 -- yes --> AGY["AGENCY: encode goal, knowledge, tools, limits - then read the trail"]
```

*Figure 2: A decision path from a task to its cheapest fitting mode. The third question is the one that justifies the setup cost of agency: a thing done once is not worth configuring. Drawn for this lesson from the three-mode distinction in Claude Academy, "AI Fluency: Framework and Foundations", lesson 1 "Introduction to AI Fluency", https://academy.claude.com/courses/ai-fluency-framework-foundations/introduction-to-ai-fluency*

These three modes are the course's spine: the four competencies that follow — Delegation,
Description, Discernment, Diligence — are each taught across all three, so a habit that works in
augmentation has a different shape in agency. The course runs to thirteen lessons, from this
introduction to a conclusion, and the next one is the 4D framework itself
(Anthropic, *AI Fluency: Framework and Foundations*, course page, lesson list,
https://academy.claude.com/courses/ai-fluency-framework-foundations).

## Lab

**The question:** across ten recent AI interactions, how many were really in the mode you thought
they were, where did your attention actually go, and what would it cost to move two of them one
column to the right?

The ten rows below are a worked fixture in your world — the shape of a fortnight for someone
running Claude Code over a Scala/Lua monorepo, drafting car-wash specs, building an MCP server
over the POS database, and leaving two scheduled agents running. They are not a log kept for you:
replace them with your own ten and re-run. The point of writing them down with numbers is
that "which mode was that?" stops being a matter of opinion.

### Step 1 — write each interaction as eight fields

Per interaction: the mode you believe you used, how fully you specified the steps (`spec`, 0–5),
how much standing setup it leaned on (`setup`, 0–5: `CLAUDE.md`, skills, MCP tools, tests,
limits), your messages, the AI's actions, the minutes of your attention it consumed, and how many
of those minutes were verification. The program then re-derives the mode from the numbers alone —
standing setup carrying it with almost no messages is agency, you naming the steps is automation,
everything else is a joint working session — and flags any row where your label and your numbers
disagree.

### Step 2 — aggregate per mode

Means for `spec` and `setup` across each column, plus where the minutes went, how many minutes of
yours each AI action cost, and what share of your time was verification. This is the gradient of
Figure 1 in numbers.

### Step 3 — price one move to the right

For two interactions, the program reads the target column's own rows to say what that column
demands — how much setup, how many messages — and projects what your attention would cost there
at the target mode's observed minutes-per-action rate.

```scala
// file: Lab.scala
// Interaction-mode inventory for lesson 2026-12-31-1.
// Ten recent AI interactions, each written up as: the mode you actually used, how fully
// you specified the steps (spec, 0-5), how much standing setup the interaction leans on
// (setup, 0-5: CLAUDE.md, skills, MCP tools, tests, limits), your messages, the AI's
// actions (replies, edits, tool calls), minutes of your attention, and how many of those
// minutes went on checking the result.
// The program prints one line per interaction, tests each declared mode against the mode
// its own numbers imply, and aggregates per mode.
// This is a worked fixture in your world, not a log kept for you: replace the rows with
// your own sessions and re-run.

enum Mode:
  case Automation, Augmentation, Agency

import Mode.*

final case class Act(id: String, what: String, mode: Mode, spec: Int, setup: Int,
                     msgs: Int, acts: Int, min: Int, chk: Int)

val Log = Vector(
  Act("lint-fix",     "scalafmt + compiler-warning cleanup, car-wash repo", Automation, 5, 1,  1,  6,   4,  2),
  Act("release-note", "release notes written from a tagged diff",           Automation, 5, 2,  2,  5,  12,  5),
  Act("sql-migration","Flyway migration for the loyalty tables",            Automation, 3, 2,  3,  9,  25, 12),
  Act("spec-carwash", "co-writing the subscription spec, car-wash",       Augmentation, 2, 2, 23, 31, 150, 20),
  Act("offline-sync", "arguing through the POS offline-sync design",      Augmentation, 1, 1, 14, 17,  75, 10),
  Act("grad-descent", "working through gradient descent by hand",         Augmentation, 2, 0, 18, 21,  60,  8),
  Act("mcp-server",   "building the MCP server over the POS database",    Augmentation, 3, 2, 31, 86, 210, 45),
  Act("fpl-agent",    "FPL agent picking the gameweek transfer",                Agency, 1, 4,  1, 23,  10,  6),
  Act("dojo-daily",   "the IT Iaido daily job writing both lessons",            Agency, 0, 5,  1, 64,  15, 12),
  Act("pr-triage",    "nightly PR triage agent, skills + MCP tools",            Agency, 1, 4,  1, 38,   9,  7)
)

// The mode an interaction IS, read off its own numbers rather than off your intent:
// standing setup carrying it with almost no messages = agency; you naming the steps =
// automation; anything else is a joint working session, i.e. augmentation.
def implied(a: Act): Mode =
  if a.setup >= 4 && a.msgs <= 2 then Agency
  else if a.spec >= 4 then Automation
  else Augmentation

def oneRight(m: Mode): Mode = m match
  case Automation   => Augmentation
  case Augmentation => Agency
  case Agency       => Agency

@main def lab(): Unit =
  val total = Log.map(_.min).sum

  println("== Step 1: ten interactions, one line each ==")
  println("id            | mode used    | spec setup | msgs acts |  min min/act check% | mode its numbers imply")
  println("--------------+--------------+------------+-----------+---------------------+-----------------------")
  Log.foreach { a =>
    val perAct = a.min.toDouble / a.acts
    val checkPct = 100.0 * a.chk / a.min
    val fit = if implied(a) == a.mode then s"${implied(a)} (fits)" else s"${implied(a)} <- MISMATCH"
    println(f"${a.id}%-13s | ${a.mode}%-12s | ${a.spec}%4d ${a.setup}%5d | ${a.msgs}%4d ${a.acts}%4d | ${a.min}%4d ${perAct}%6.2f ${checkPct}%6.1f | $fit")
  }
  println()
  println(s"interactions whose declared mode fits its own numbers : " +
    Log.count(a => implied(a) == a.mode) + s" of ${Log.size}")
  println(s"your attention across all ten                        : $total min")

  println()
  println("== Step 2: per mode ==")
  println("mode         |  n | spec(mean) | setup(mean) | msgs | acts | minutes | share | min/act | check%")
  println("-------------+----+------------+-------------+------+------+---------+-------+---------+-------")
  Mode.values.foreach { m =>
    val g = Log.filter(_.mode == m)
    val mins = g.map(_.min).sum
    val acts = g.map(_.acts).sum
    val msgs = g.map(_.msgs).sum
    val chk  = g.map(_.chk).sum
    println(f"$m%-12s | ${g.size}%2d | ${g.map(_.spec).sum.toDouble / g.size}%10.2f | " +
      f"${g.map(_.setup).sum.toDouble / g.size}%11.2f | $msgs%4d | $acts%4d | $mins%7d | " +
      f"${100.0 * mins / total}%4.1f%% | ${mins.toDouble / acts}%7.2f | ${100.0 * chk / mins}%5.1f%%")
  }

  println()
  println("== Step 3: what moving one column to the right would take ==")
  println("the target column's own rows set the bar; projected minutes = your acts x the target mode's min/act")
  println("id            | now          | one right    | setup: now -> target | msgs: now -> target | your min: now -> projected")
  println("--------------+--------------+--------------+----------------------+---------------------+---------------------------")
  Vector("release-note", "mcp-server").foreach { id =>
    val a = Log.find(_.id == id).get
    val t = oneRight(a.mode)
    val g = Log.filter(_.mode == t)
    val tSetup = g.map(_.setup).sum.toDouble / g.size
    val tMsgs = g.map(_.msgs).sum.toDouble / g.size
    val rate = g.map(_.min).sum.toDouble / g.map(_.acts).sum
    println(f"${a.id}%-13s | ${a.mode}%-12s | $t%-12s | ${a.setup}%9d -> ${tSetup}%6.2f | ${a.msgs}%8d -> ${tMsgs}%6.2f | ${a.min}%10d -> ${a.acts * rate}%8.1f")
  }

  println()
  println("-- charted series (Figure 3): per-mode means --")
  println(s"categories                : ${Mode.values.map(_.toString.toLowerCase).mkString(", ")}")
  Vector(
    ("steps you specified (0-5)",  (g: Vector[Act]) => g.map(_.spec).sum.toDouble / g.size),
    ("standing setup (0-5)",       (g: Vector[Act]) => g.map(_.setup).sum.toDouble / g.size),
    ("your minutes per AI action", (g: Vector[Act]) => g.map(_.min).sum.toDouble / g.map(_.acts).sum)
  ).foreach { (name, f) =>
    println(f"$name%-26s: ${Mode.values.map(m => f"${f(Log.filter(_.mode == m))}%.2f").mkString(", ")}")
  }

  println()
  println("-- charted series (Figure 4): minutes of your attention per interaction --")
  val ranked = Log.sortBy(-_.min)
  println(s"labels  : ${ranked.map(_.id).mkString(" | ")}")
  println(s"minutes : ${ranked.map(_.min).mkString(", ")}")
  println()
  val augMin = Log.filter(_.mode == Augmentation).map(_.min).sum
  val agyActs = Log.filter(_.mode == Agency).map(_.acts).sum
  println(f"augmentation : ${Log.count(_.mode == Augmentation)} of 10 interactions, $augMin%d of $total%d minutes (${100.0 * augMin / total}%.1f%%)")
  println(f"agency       : ${Log.count(_.mode == Agency)} of 10 interactions, $agyActs%d of ${Log.map(_.acts).sum}%d AI actions for ${Log.filter(_.mode == Agency).map(_.min).sum}%d minutes of yours")
```

Run it with `python3 dojo/engine/run_lab.py 2026-12-31-1` (or `scala Lab.scala` on your Mac).
Real output:

```text
== Step 1: ten interactions, one line each ==
id            | mode used    | spec setup | msgs acts |  min min/act check% | mode its numbers imply
--------------+--------------+------------+-----------+---------------------+-----------------------
lint-fix      | Automation   |    5     1 |    1    6 |    4   0.67   50.0 | Automation (fits)
release-note  | Automation   |    5     2 |    2    5 |   12   2.40   41.7 | Automation (fits)
sql-migration | Automation   |    3     2 |    3    9 |   25   2.78   48.0 | Augmentation <- MISMATCH
spec-carwash  | Augmentation |    2     2 |   23   31 |  150   4.84   13.3 | Augmentation (fits)
offline-sync  | Augmentation |    1     1 |   14   17 |   75   4.41   13.3 | Augmentation (fits)
grad-descent  | Augmentation |    2     0 |   18   21 |   60   2.86   13.3 | Augmentation (fits)
mcp-server    | Augmentation |    3     2 |   31   86 |  210   2.44   21.4 | Augmentation (fits)
fpl-agent     | Agency       |    1     4 |    1   23 |   10   0.43   60.0 | Agency (fits)
dojo-daily    | Agency       |    0     5 |    1   64 |   15   0.23   80.0 | Agency (fits)
pr-triage     | Agency       |    1     4 |    1   38 |    9   0.24   77.8 | Agency (fits)

interactions whose declared mode fits its own numbers : 9 of 10
your attention across all ten                        : 570 min

== Step 2: per mode ==
mode         |  n | spec(mean) | setup(mean) | msgs | acts | minutes | share | min/act | check%
-------------+----+------------+-------------+------+------+---------+-------+---------+-------
Automation   |  3 |       4.33 |        1.67 |    6 |   20 |      41 |  7.2% |    2.05 |  46.3%
Augmentation |  4 |       2.00 |        1.25 |   86 |  155 |     495 | 86.8% |    3.19 |  16.8%
Agency       |  3 |       0.67 |        4.33 |    3 |  125 |      34 |  6.0% |    0.27 |  73.5%

== Step 3: what moving one column to the right would take ==
the target column's own rows set the bar; projected minutes = your acts x the target mode's min/act
id            | now          | one right    | setup: now -> target | msgs: now -> target | your min: now -> projected
--------------+--------------+--------------+----------------------+---------------------+---------------------------
release-note  | Automation   | Augmentation |         2 ->   1.25 |        2 ->  21.50 |         12 ->     16.0
mcp-server    | Augmentation | Agency       |         2 ->   4.33 |       31 ->   1.00 |        210 ->     23.4

-- charted series (Figure 3): per-mode means --
categories                : automation, augmentation, agency
steps you specified (0-5) : 4.33, 2.00, 0.67
standing setup (0-5)      : 1.67, 1.25, 4.33
your minutes per AI action: 2.05, 3.19, 0.27

-- charted series (Figure 4): minutes of your attention per interaction --
labels  : mcp-server | spec-carwash | offline-sync | grad-descent | sql-migration | dojo-daily | release-note | fpl-agent | pr-triage | lint-fix
minutes : 210, 150, 75, 60, 25, 15, 12, 10, 9, 4

augmentation : 4 of 10 interactions, 495 of 570 minutes (86.8%)
agency       : 3 of 10 interactions, 125 of 300 AI actions for 34 minutes of yours
```

### Reading the output

**The Step 1 columns.** `spec` is how much of the *how* you supplied: 5 means you named the files
and the steps, 0 means you named only the goal. `setup` is how much standing configuration the
interaction could lean on without you: 0 is a bare chat, 5 is a job with its own instructions,
skills, tools and limits. `min/act` is minutes of your attention per AI action — lower means more
of the work happened without you, and it is the honest measure of leverage, because a long
session with many actions can still eat your whole afternoon. `check%` is the share of those
minutes spent verifying rather than directing; neither direction is automatically better, but a
high figure in agency mode is correct and a high figure in augmentation mode means you are
reviewing when you should be thinking. The last column is the diagnosis: the mode the row's own
numbers imply.

| finding | number | what it means |
|---|---|---|
| declared mode fits its numbers | 9 of 10 | the labels are mostly honest — one is not |
| the mismatch | `sql-migration`: called automation, behaves like augmentation | `spec` 3, three messages: you negotiated it, you did not specify it |
| your attention, all ten | 570 min | the budget the rest of the table divides |
| augmentation's share | 495 min of 570 = 86.8% | four interactions hold seven eighths of your time |
| agency's share | 34 min for 125 AI actions | 3 interactions, 0.27 min of yours per AI action |
| automation's `check%` | 46.3% | nearly half of a cheap mode's cost is review |
| agency's `check%` | 73.5% | when you are not in the loop, your remaining job is reading the trail |

**Trace the arithmetic.** Augmentation's minutes are `150 + 75 + 60 + 210 = 495`, and
`495 / 570 = 0.868`, printed as `86.8%`. Its actions are `31 + 17 + 21 + 86 = 155`, so
`495 / 155 = 3.19` minutes of yours per AI action. Agency's are `10 + 15 + 9 = 34` minutes over
`23 + 64 + 38 = 125` actions, so `34 / 125 = 0.272`, printed as `0.27` — about twelve times less
of your attention per unit of AI work. The `spec` means come from the same rows:
`(5 + 5 + 3) / 3 = 4.33` for automation, `(2 + 1 + 2 + 3) / 4 = 2.00` for augmentation,
`(1 + 0 + 1) / 3 = 0.67` for agency.

![Mean specified steps and standing setup per mode](assets/2026-12-31-1-chart-1.png)

*Figure 3: The Step 2 means. The blue bars fall 4.33 → 2.00 → 0.67: the further right the mode, the less of the "how" you supply. The orange bars show where that work went instead — standing setup, 4.33 out of 5 in agency. The dip to 1.25 in augmentation is the finding worth keeping: augmentation is the one mode that buys nothing from configuration, because you are present instead. Generated from the Lab output (`python3 dojo/engine/run_lab.py 2026-12-31-1`).*

**Verdict:** the gradient is real and it is measurable in your own log — specified steps fall by a
factor of six from automation to agency while standing setup rises by a factor of two and a half.
The two are substitutes: every step you stop specifying at the prompt has to reappear in the
configuration, or it does not happen at all.

![Minutes of attention per interaction, ranked](assets/2026-12-31-1-chart-2.png)

*Figure 4: The minutes column of Step 1, ranked. The four augmentation sessions (`mcp-server`, `spec-carwash`, `offline-sync`, `grad-descent`) are the top four bars and hold 495 of 570 minutes; the three agency jobs sit near the bottom at 15, 10 and 9 minutes despite producing 125 of the 300 AI actions in the inventory. Generated from the Lab output (`python3 dojo/engine/run_lab.py 2026-12-31-1`).*

**Verdict:** your attention is spent almost entirely in one of the three columns. That is not
wrong — augmentation is where the thinking happens, and the subscription spec deserved 150
minutes — but it means any improvement in the other two columns is rounding error, and any task
sitting in augmentation that did not need you is the most expensive mistake available.

**The two moves to the right, from Step 3.** `release-note` is in automation, and it belongs
there: you know exactly what release notes look like, and the mode fits. Moved one column right
to augmentation it would, at this inventory's rate, cost `5 × 3.19 = 16.0` minutes instead of 12
and demand roughly 21.5 messages instead of 2 — more of your time for an artifact whose shape was
never in question. **Verdict: leave it; moving right here buys nothing.** `mcp-server` is the
opposite. It is correctly augmentation *today* — you were designing the thing, and the design had
to change in your head. But the row costs 210 minutes, by far the largest in the table, and 86 AI
actions. Moved to agency at the agency rate it projects to `86 × 0.272 = 23.4` minutes of yours,
and the bar for that move is written in the agency rows themselves: `setup` 4.33 against the 2 it
has now. **Verdict: not the design, but the repeatable part — the tool-definition-plus-test loop —
moves right as soon as you can write the limits down (read-only database role, a schema the tools
must satisfy, a test that must pass before anything is committed).**

**The mismatch is the cheapest finding.** `sql-migration` was filed as automation and ran as
augmentation: `spec` 3, three messages, 48% of its minutes in verification. The cost of the
mislabel is a mis-sized review — you reviewed it like a diff you had dictated, when in fact you
had co-written it and never saw the whole of it. **Verdict: when a row needs more than one or two
messages to land, it was never automation, and it earns an augmentation-sized read.**

### Cause → consequence

1. **Cause.** The three modes differ in where your judgement sits: in the prompt (automation), in
   the exchange (augmentation), or in the configuration written before the run (agency).
2. **Mechanism.** Judgement does not evaporate when you stop supplying it turn by turn. It has to
   be relocated — into the instruction file, the skill, the tool's permissions, the stop
   condition — or it is simply absent while the thing runs.
3. **Consequence.** A mode chosen by habit rather than by fit produces one of two bills: your
   attention spent on work that needed no judgement (the 495-minute column), or unsupervised
   action with no encoded limits (an agent with a writable token and no stop condition).
4. **In practice.** Before you open a session, answer Figure 2's three questions in ten seconds:
   do I know the steps; does my own understanding have to change; will this run again without me.
   The answer names the column. Then look at your own `check%`: verification is the right job in
   agency and the wrong one in augmentation, and if a session's minutes went mostly on reviewing,
   it belonged one column to the left.

## Self-check

1. You ask Claude Code to add a `limit` parameter to six MCP tool handlers, naming every file and the default value, and you review the diff. Which mode is that, and what would it take to move it one column to the right — and should you? <details><summary>Answer</summary>Automation: you specified the steps and the shape of the result, and the only judgement left is whether the diff matches the instruction. One column right is augmentation, which would mean not naming the files and instead asking which handlers are unbounded and why that matters — worth it only if you are unsure the six are the right six. In the Lab inventory the analogous row is `release-note`: moving it right projects to 16.0 minutes against 12 now, and about 21.5 messages against 2, for an artifact whose shape was never in doubt. Moving right is only worth paying for when your own understanding has to change.</details>
2. Define agency in terms of what you configure rather than what the model does, and name the four things that must be set up before a scheduled agent runs. <details><summary>Answer</summary>Agency is the AI working independently on your behalf, shaped by the knowledge and behaviour you set up in advance — the model is the same one you chat with; what differs is that your judgement has been moved out of the conversation and into the configuration. Four things must exist before it runs unattended: the goal (what counts as done — "every new PR gets a first-pass review within 12 hours"), the knowledge it must respect (`CLAUDE.md` rules, skills, project conventions), the tools it may use and with what permissions (a read-only MCP connection, `gh`), and the limits it may not cross (comment only, never push, stop after 20 PRs). Anything you leave out is not delegated — it is just missing.</details>
3. A 90-minute Claude Code session ends with a working feature, but 70 of the 90 minutes were spent reading and correcting output. By the four adverbs, which one failed, and what does the `check%` column say about the mode? <details><summary>Answer</summary>Efficiency failed: the result is effective (the feature works), nothing unsafe or unethical happened, but the attention it cost was close to doing it yourself. `check%` of 78% in a session you were steering turn by turn is the augmentation signature inverted — in the Lab the augmentation rows sit at 13–21% verification while the agency rows sit at 60–80%, because reading the trail is the whole job once you are out of the loop. A high verification share in an interactive session means the task's shape was actually known, so it belonged one column to the left as automation: specify the steps up front and review one diff, rather than correcting the same misunderstanding across thirty turns.</details>

## Sources

- [Anthropic — AI Fluency: Framework and Foundations (course page)](https://academy.claude.com/courses/ai-fluency-framework-foundations) — the course summary and objectives, quoted verbatim twice in "The idea" (the four adverbs of fluency; the three modes as "three ways of engaging with AI"), and the confirmed list of the course's thirteen lessons, which places the 4D framework next. The course pages sit behind the Claude Academy login, so this page's text was read for this lesson via its public mirror at https://github.com/ai-native-engineer/anthropic-mirror/blob/main/academy.claude.com/courses/ai-fluency-framework-foundations.md; accessed 2026-12-31.
- [Claude Academy — AI Fluency: Introduction to AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations/introduction-to-ai-fluency) — lesson 1 (text plus a 4-minute video), §"Key takeaways": that the course is about human-AI collaboration rather than the technology, and the three-mode distinction that Figures 1 and 2 draw out; cited inline (accessed 2026-12-31).
- [Claude Academy — AI Fluency: Why do we need AI Fluency?](https://academy.claude.com/courses/ai-fluency-framework-foundations/why-do-we-need-ai-fluency) — lesson 2 (mostly video, with a short text summary): the definition of augmentation as collaborating "as creative thinking and task execution partners", quoted verbatim; the quote is the one carried, verified, in this track's curriculum file, since the lesson page itself requires a login (accessed 2026-12-31).

## Next on this track
Next on Claude Academy: **The 4D framework: Delegation, Description, Discernment, Diligence** (rung 9 of 20, Beginner).
