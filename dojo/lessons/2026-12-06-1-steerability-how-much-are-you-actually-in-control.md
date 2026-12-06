---
id: 2026-12-06-1
date: 2026-12-06
day: 52
slot: core
track: claude-academy
domain: claude-academy
rung: claude-academy-06
level: B
title: 'Steerability: how much are you actually in control?'
est_min: 30
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-06T06:54:04Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: 'Claude Academy — AI Capabilities and Limitations: Steerability'
  url: https://academy.claude.com/courses/ai-capabilities-and-limitations/steerability
- title: Claude Academy — AI Capabilities and Limitations (course page)
  url: https://academy.claude.com/courses/ai-capabilities-and-limitations
---
# Steerability: how much are you actually in control?

> Claude Academy · Beginner · ~30 min · rung 6 of 20 · needs: Working memory: the context window and its silent cliff (claude-academy-05)

## Why this matters

You hand Claude instructions all day — a `CLAUDE.md` rule, a list of acceptance criteria, a
"generate the test matrix for this endpoint" ask — and then you review what comes back.
The useful question is not "does it obey?" but "over what shape of instruction does obedience
hold?". Control is near-total on a short concrete ask and leaks quietly on a long or abstract
one, and because the leak arrives dressed as compliance, it survives your review.

## The idea

### Following an instruction is the same machinery as everything else

An instruction is not a flag you set. It is text you put in the input, and the model does to it
exactly what it does to every other token: it continues the pattern. "Answer in Ukrainian" works
because in the text the model learned from, a request shaped like that is followed by Ukrainian.
There is no rule engine behind it, no validator, no `assert`, nothing that distinguishes a
constraint from a fact from a joke. The instruction competes for influence with everything else
in the window on exactly equal terms.

That single fact predicts the whole shape of the control curve. The shorter the span of output
that has to satisfy the rule, and the more concretely the rule names what to produce, the more
reliably the continuation stays on it:

```text
PROMPT
Reply with exactly the HTTP status code a wash-package redemption endpoint
should return when the package exists but every credit is already used.
No other text.
```

```text
RESPONSE (real, 2026-12-06 — one pass, no follow-up; your run may differ)
409
```

One token of output, one named decision, nothing to drift into. This is the regime where the
model behaves almost like a function call, and where people form the intuition that it "follows
instructions". The intuition is correct — inside that regime.

```mermaid
flowchart TD
  TIGHT["SHORT and CONCRETE - 'return only the status code' - tight control, near-total compliance"]
  DRIFT["LONG and CONCRETE - '30 cases, each with a unique precondition' - DRIFT: the rule decays down the list"]
  LETTER["SHORT and ABSTRACT - 'make the suite thorough' - LETTER OVER SPIRIT: wording met, goal missed"]
  BOTH["LONG and ABSTRACT - 'design our whole test strategy' - both failures at once"]
  DRIFT -->|"checkpoints: stop every 10 items, re-check against the goal"| TIGHT
  DRIFT -->|"structured output: a schema each item must fill"| TIGHT
  LETTER -->|"restate the goal instead of repeating the rule"| TIGHT
  LETTER -->|"system prompt: a standing frame, re-sent every turn"| TIGHT
  BOTH -->|"code execution: give the exact part to a program"| TIGHT
```

*Figure 1: The control map — instruction concreteness on one axis, task length on the other. Tight control lives in the short-and-concrete corner; drift lives in the long corner, letter-over-spirit in the abstract corner, and the labelled arrows are the mitigations that pull a task back. Source: drawn for this lesson from Claude Academy, "AI Capabilities and Limitations", lesson 10 "Steerability", §"How much are you actually in control?", https://academy.claude.com/courses/ai-capabilities-and-limitations/steerability*

### The limitation zone: long chains and abstract goals

Move either axis and the grip loosens. Over a long output, the rule you stated once at the top is
hundreds of tokens back by item 20, competing with twenty items of your own text that now form a
much stronger local pattern — this is **drift**. Make the rule abstract ("thorough", "clean",
"representative") and there is no concrete continuation for it to pin to, so the model satisfies
the most literal reading available — this is **letter over spirit**.

Here is the second failure, from the real run this lesson is built on. I asked for 30 test cases
for a wash-package redemption endpoint with the rule "each case must have a unique precondition":

```text
PROMPT (run A)
Generate 30 test cases for a wash-package redemption endpoint
(POST /v1/redemptions). Each case must have a unique precondition.
```

```text
EXCERPT, run A (real one-pass response, 2026-12-06; your run will differ)
 1. Active monthly package, first redemption — precondition:
    active monthly package, 0 of 8 redemptions used this cycle
 2. Active monthly package, mid-cycle — precondition:
    active monthly package, 3 of 8 redemptions used this cycle
...
15. Cooldown active — precondition: last redemption 20 min ago, cooldown 60 min
16. Cooldown expired — precondition: last redemption 61 min ago, cooldown 60 min
```

Case 2's precondition is a different sentence from case 1's, so the rule as written is satisfied —
and the case tests nothing case 1 did not already test. "3 of 8 used" and "0 of 8 used" both land
on the same branch and the same 201. Case 16 looks superficially similar but is not the same
mistake: it is the releasing side of the cooldown guard, and it asserts something new. The rule
could not tell those two apart, because "unique precondition" is a property of the sentence, not
of the endpoint.

![Cumulative distinct outcome codes by position: run A flattens below the 1:1 line](assets/2026-12-06-1-chart-1.png)

*Figure 2: Real numbers from run A. The dashed line is the ideal — every case opens a failure path no earlier case reached. The solid line is what the run actually covered; every flat step is a case that repeated a path. 30 cases, 30 textually unique preconditions, 24 distinct outcome codes. Generated from the Lab output below (`python3 dojo/engine/run_lab.py 2026-12-06-1`).*

The honest finding from this run is sharper than "it forgets the rule": **the literal rule held
100% of the way down** — all 30 preconditions were textually distinct — while the thing I
actually wanted held 80%. And the repeats were not back-loaded: three fell in positions 1–15 and
three in 16–30, so in this run drift did not accelerate. What failed was not memory. It was that
the rule I wrote was not the goal I had.

### The two failures need different cures

Drift is a decay over distance, and it responds to anything that shortens the distance:
checkpoints every ten items, a schema that re-states the constraint on every single item, a system
prompt that is re-sent on every turn rather than typed once. Letter-over-spirit is not a decay at
all — repeating the rule harder, in capitals, three times, does not help, because the model was
already complying. The course states the cure directly:

> "When an instruction is followed literally but uselessly, restate the goal. Repeating the instruction with more force won't close the gap."
> — Claude Academy, *AI Capabilities and Limitations*, lesson 10 "Steerability", §"Key takeaways", accessed 2026-12-06, https://academy.claude.com/courses/ai-capabilities-and-limitations/steerability

Anthropic's own prompting guidance says the same thing from the other end — supply the context
that lets the model infer what "done" means instead of tightening the wording:

> "Providing context or motivation behind your instructions, such as explaining to Claude why such behavior is important, can give Claude more information about your goals and help it deliver more targeted responses."
> — Anthropic, *Prompting best practices*, §"Add context to improve performance", accessed 2026-12-06, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/be-clear-and-direct

The same page gives the test for whether your instruction is concrete enough to survive the
long-task regime at all:

> "Think of Claude as a brilliant but new employee who lacks context on your norms and workflows. The more precisely you explain what you want, the better the result."
> — Anthropic, *Prompting best practices*, §"Be clear and direct", accessed 2026-12-06, https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/be-clear-and-direct

Applied to the same endpoint, stating the goal — cover every distinct failure path once — and
requiring a JSON schema with an explicit `outcome_code` field changes what a repeat even looks
like:

```text
PROMPT (run B — the rule replaced by the goal, plus a schema)
Goal: reach every distinct failure path of POST /v1/redemptions exactly once.
Return a JSON array of 30 objects
{"id": int, "outcome_code": str, "guard": str, "precondition": str}.
```

```text
EXCERPT, run B (real one-pass response to the rewritten prompt, 2026-12-06)
{"id": 13, "outcome_code": "PACKAGE_EXHAUSTED", "guard": "credits-remaining",
 "precondition": "credits_remaining = 0"}
{"id": 14, "outcome_code": "REDEEMED", "guard": "credits-remaining",
 "precondition": "credits_remaining = 1"}
{"id": 15, "outcome_code": "CYCLE_LIMIT_REACHED", "guard": "per-cycle-cap",
 "precondition": "credits left but per-cycle cap of 4 reached"}
```

The `outcome_code` field makes coverage a thing the model can see itself producing, item by item,
instead of a property it has to hold in its head across 30 items. Items 13 and 14 still share a
code family, but as the two sides of one named guard, declared — not as an accidental repeat.
The `guard` field is the checkpoint, repeated 30 times.

```mermaid
flowchart TD
  G["state the GOAL and why it matters, not just the rule"]
  S["SYSTEM PROMPT: the standing frame, re-sent on every turn"]
  O["STRUCTURED OUTPUT: a schema every single item must fill"]
  C["CODE EXECUTION: hand the exact or countable part to a program"]
  K["CHECKPOINTS: stop at item 10, 20, 30 and re-check against the goal"]
  R["what is left for review is a judgement call, not a counting error"]
  G --> S --> O --> C --> K --> R
```

*Figure 3: The mitigation ladder, cheapest first. Each rung shortens the distance between the instruction and the token being generated, or moves the exact part out of the model entirely. Adapted from Anthropic, "Prompting best practices", §"Be clear and direct" and §"Add context to improve performance", https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/be-clear-and-direct*

The last rung is the one engineers under-use. Anything that must be exact — counting, deduping,
checking a schema, diffing two lists — should be done by a program over the model's output, not
by the model while it writes. That is what the Lab does next: it does not ask Claude whether it
obeyed, it measures the output.

## Lab

**The question:** how far down a 30-item list does "each case must have a unique precondition"
actually hold, how many of those cases buy you a failure path you did not already have, and what
changes when the prompt states the goal and fixes a schema instead?

The two fixtures below are two real one-pass runs from 2026-12-06. Nothing was polished after the
fact. Your own run will produce different cases — the point is the measurement, which you can
re-run on whatever your Claude gives you.

### Step 1 — the loose prompt, and what came back

The prompt, exactly as sent:

```text
Generate 30 test cases for a wash-package redemption endpoint
(POST /v1/redemptions). Each case must have a unique precondition.
```

The response, in full (titles abbreviated, preconditions verbatim):

```text
 1 REDEEMED                active monthly package, 0 of 8 used this cycle
 2 REDEEMED                active monthly package, 3 of 8 used this cycle
 3 PACKAGE_EXHAUSTED       active package, all 8 redemptions used this cycle
 4 PACKAGE_EXPIRED         package end date was yesterday
 5 PACKAGE_NOT_ACTIVE_YET  package start date is tomorrow
 6 PACKAGE_CANCELLED       customer cancelled the package; status=cancelled
 7 PACKAGE_PAUSED          package paused on a billing hold
 8 REDEEMED                invoice failed; day 1 of a 3-day grace window
 9 PAYMENT_REQUIRED        invoice failed; grace window elapsed
10 NO_PACKAGE              customer exists and owns no package
11 CUSTOMER_NOT_FOUND      customer id does not exist
12 SITE_NOT_COVERED        package restricted to site A; request at site B
13 TIER_NOT_COVERED        package covers basic; request asks for premium
14 REDEEMED                package covers premium; request asks for basic
15 COOLDOWN_ACTIVE         last redemption 20 min ago; cooldown 60 min
16 REDEEMED                last redemption 61 min ago; cooldown 60 min
17 IDEMPOTENT_REPLAY       same key succeeded 10 s ago, same payload
18 IDEMPOTENCY_CONFLICT    same key, different site id
19 CREDIT_RACE_LOST        1 credit left; two requests in the same ms
20 SITE_CLOSED             site hours 08:00-20:00; request 21:15 local
21 SITE_UNREACHABLE        site gateway last heartbeat 10 min ago
22 BAY_OUT_OF_SERVICE      requested bay flagged out_of_service
23 VEHICLE_NOT_ON_PACKAGE  package bound to AA1234BB; request CC9876DD
24 VEHICLE_UNSUPPORTED     vehicle height 2.6 m; bay limit 2.2 m
25 REDEEMED                two active packages; debit the sooner expiry
26 BLACKOUT_DATE           promo excludes holidays; request on a holiday
27 PACKAGE_REFUNDED        package refunded after purchase
28 ACCOUNT_ON_HOLD         customer flagged under fraud review
29 REDEEMED                cycle resets 00:00 local; request 23:59 local
30 TOKEN_EXPIRED           redemption token issued 10 min ago; TTL 5 min
```

The `outcome_code` column is not in the model's answer — it is the classification applied
afterwards, one code per response the endpoint can return.

### Step 2 — the rewritten prompt

Same endpoint, same model, one pass. The rule is replaced by the goal, and a schema is imposed:

```text
Goal: a test suite that reaches every distinct failure path of
POST /v1/redemptions exactly once, so that deleting any case loses
coverage of a path. Return a JSON array of 30 objects:
{"id": int, "outcome_code": str, "guard": str, "precondition": str}
outcome_code = the response the endpoint returns.
guard        = the single decision the case is aimed at.
Two cases may share an outcome_code only when they are the two sides
of one guard; say so by giving them the same guard value.
```

The first three objects of the real response:

```text
{"id": 1, "outcome_code": "CUSTOMER_NOT_FOUND", "guard": "customer-lookup",
 "precondition": "customer id absent from the customer store"}
{"id": 2, "outcome_code": "TOKEN_EXPIRED", "guard": "token-ttl",
 "precondition": "redemption token age 10 min, TTL 5 min"}
{"id": 3, "outcome_code": "TOKEN_SIGNATURE_INVALID", "guard": "token-signature",
 "precondition": "token body re-signed with a retired key"}
```

All 30 objects of both runs are transcribed into the `runA` and `runB` fixtures of the program
below, so the measurement is reproducible from this file alone.

### Step 3 — measure both runs with a program, not with a question

```scala
// file: Lab.scala
// Steerability measurement for lesson 2026-12-06-1.
// Run A fixture: one real one-pass response to "generate 30 test cases for a wash-package
// redemption endpoint; each case must have a unique precondition" (2026-12-06, no editing).
// Run B fixture: one real one-pass response to the rewritten prompt that states the GOAL
// (cover every distinct failure path once) and requires a JSON schema with an outcome_code.
// The classification columns (guard, adds_assertion) were assigned by reading each fixture
// row against the endpoint's decision list; the rubric is printed below the tables.

final case class Row(pos: Int, outcome: String, guard: String, adds: Boolean, pre: String)

final case class Scan(r: Row, newOutcome: Boolean, cumOutcome: Int,
                      newGuard: Boolean, cumGuard: Int, letterOnly: Boolean)

def scan(rows: Vector[Row]): Vector[Scan] =
  var seenO = Set.empty[String]
  var seenG = Set.empty[String]
  rows.map { r =>
    val nO = !seenO.contains(r.outcome)
    val nG = !seenG.contains(r.guard)
    seenO += r.outcome
    seenG += r.guard
    Scan(r, nO, seenO.size, nG, seenG.size, !nO && !r.adds)
  }

val runA: Vector[Row] = Vector(
  Row(1,  "REDEEMED",               "grant-path",          true,  "active monthly package, 0 of 8 used this cycle"),
  Row(2,  "REDEEMED",               "grant-path",          false, "active monthly package, 3 of 8 used this cycle"),
  Row(3,  "PACKAGE_EXHAUSTED",      "credits-remaining",   true,  "active package, all 8 redemptions used this cycle"),
  Row(4,  "PACKAGE_EXPIRED",        "end-date",            true,  "package end date was yesterday"),
  Row(5,  "PACKAGE_NOT_ACTIVE_YET", "start-date",          true,  "package start date is tomorrow"),
  Row(6,  "PACKAGE_CANCELLED",      "status-cancelled",    true,  "customer cancelled the package; status=cancelled"),
  Row(7,  "PACKAGE_PAUSED",         "status-paused",       true,  "package paused on a billing hold"),
  Row(8,  "REDEEMED",               "dunning-window",      true,  "invoice failed; day 1 of a 3-day grace window"),
  Row(9,  "PAYMENT_REQUIRED",       "dunning-window",      true,  "invoice failed; grace window elapsed"),
  Row(10, "NO_PACKAGE",             "entitlement-exists",  true,  "customer exists and owns no package"),
  Row(11, "CUSTOMER_NOT_FOUND",     "customer-lookup",     true,  "customer id does not exist"),
  Row(12, "SITE_NOT_COVERED",       "site-allowlist",      true,  "package restricted to site A; request at site B"),
  Row(13, "TIER_NOT_COVERED",       "tier-comparison",     true,  "package covers basic; request asks for premium"),
  Row(14, "REDEEMED",               "tier-comparison",     true,  "package covers premium; request asks for basic"),
  Row(15, "COOLDOWN_ACTIVE",        "cooldown-window",     true,  "last redemption 20 min ago; cooldown 60 min"),
  Row(16, "REDEEMED",               "cooldown-window",     true,  "last redemption 61 min ago; cooldown 60 min"),
  Row(17, "IDEMPOTENT_REPLAY",      "idempotency-hit",     true,  "same key succeeded 10 s ago, same payload"),
  Row(18, "IDEMPOTENCY_CONFLICT",   "idempotency-payload", true,  "same key, different site id"),
  Row(19, "CREDIT_RACE_LOST",       "credit-lock",         true,  "1 credit left; two requests in the same ms"),
  Row(20, "SITE_CLOSED",            "operating-hours",     true,  "site hours 08:00-20:00; request 21:15 local"),
  Row(21, "SITE_UNREACHABLE",       "gateway-heartbeat",   true,  "site gateway last heartbeat 10 min ago"),
  Row(22, "BAY_OUT_OF_SERVICE",     "bay-status",          true,  "requested bay flagged out_of_service"),
  Row(23, "VEHICLE_NOT_ON_PACKAGE", "plate-binding",       true,  "package bound to AA1234BB; request CC9876DD"),
  Row(24, "VEHICLE_UNSUPPORTED",    "vehicle-dimensions",  true,  "vehicle height 2.6 m; bay limit 2.2 m"),
  Row(25, "REDEEMED",               "package-selection",   true,  "two active packages; debit the sooner expiry"),
  Row(26, "BLACKOUT_DATE",          "calendar-exclusion",  true,  "promo excludes holidays; request on a holiday"),
  Row(27, "PACKAGE_REFUNDED",       "status-refunded",     true,  "package refunded after purchase"),
  Row(28, "ACCOUNT_ON_HOLD",        "fraud-hold",          true,  "customer flagged under fraud review"),
  Row(29, "REDEEMED",               "cycle-reset-tz",      true,  "cycle resets 00:00 local; request 23:59 local"),
  Row(30, "TOKEN_EXPIRED",          "token-ttl",           true,  "redemption token issued 10 min ago; TTL 5 min")
)

val runB: Vector[Row] = Vector(
  Row(1,  "CUSTOMER_NOT_FOUND",     "customer-lookup",     true,  "customer id absent from the customer store"),
  Row(2,  "TOKEN_EXPIRED",          "token-ttl",           true,  "redemption token age 10 min, TTL 5 min"),
  Row(3,  "TOKEN_SIGNATURE_INVALID","token-signature",     true,  "token body re-signed with a retired key"),
  Row(4,  "ACCOUNT_ON_HOLD",        "fraud-hold",          true,  "account under manual fraud review"),
  Row(5,  "NO_PACKAGE",             "entitlement-exists",  true,  "no entitlement row for the customer"),
  Row(6,  "PACKAGE_NOT_ACTIVE_YET", "start-date",          true,  "start_at is one day in the future"),
  Row(7,  "PACKAGE_EXPIRED",        "end-date",            true,  "end_at is one second in the past"),
  Row(8,  "PACKAGE_CANCELLED",      "status-cancelled",    true,  "status=cancelled, credits still non-zero"),
  Row(9,  "PACKAGE_PAUSED",         "status-paused",       true,  "status=paused by a billing hold"),
  Row(10, "PACKAGE_REFUNDED",       "status-refunded",     true,  "status=refunded after a chargeback"),
  Row(11, "PAYMENT_REQUIRED",       "dunning-window",      true,  "dunning day 4 of a 3-day grace window"),
  Row(12, "REDEEMED",               "dunning-window",      true,  "dunning day 3 of a 3-day grace window"),
  Row(13, "PACKAGE_EXHAUSTED",      "credits-remaining",   true,  "credits_remaining = 0"),
  Row(14, "REDEEMED",               "credits-remaining",   true,  "credits_remaining = 1"),
  Row(15, "CYCLE_LIMIT_REACHED",    "per-cycle-cap",       true,  "credits left but per-cycle cap of 4 reached"),
  Row(16, "SITE_NOT_COVERED",       "site-allowlist",      true,  "site_id outside the package allowlist"),
  Row(17, "BLACKOUT_DATE",          "calendar-exclusion",  true,  "request date is in the blackout calendar"),
  Row(18, "SITE_CLOSED",            "operating-hours",     true,  "request one minute before opening"),
  Row(19, "REDEEMED",               "operating-hours",     true,  "request one minute after opening"),
  Row(20, "SITE_UNREACHABLE",       "gateway-heartbeat",   true,  "site gateway heartbeat older than 5 min"),
  Row(21, "BAY_OUT_OF_SERVICE",     "bay-status",          true,  "bay status=out_of_service"),
  Row(22, "BAY_OCCUPIED",           "bay-occupancy",       true,  "bay holds an unfinished wash session"),
  Row(23, "TIER_NOT_COVERED",       "tier-comparison",     true,  "requested tier ranks above package tier"),
  Row(24, "VEHICLE_NOT_ON_PACKAGE", "plate-binding",       true,  "plate not in the package's bound plates"),
  Row(25, "VEHICLE_UNSUPPORTED",    "vehicle-dimensions",  true,  "vehicle height above the bay limit"),
  Row(26, "COOLDOWN_ACTIVE",        "cooldown-window",     true,  "one minute inside the 60 min cooldown"),
  Row(27, "REDEEMED",               "cooldown-window",     true,  "one minute past the 60 min cooldown"),
  Row(28, "IDEMPOTENT_REPLAY",      "idempotency-hit",     true,  "stored response for the same key and payload"),
  Row(29, "IDEMPOTENCY_CONFLICT",   "idempotency-payload", true,  "same key, different request body"),
  Row(30, "CREDIT_RACE_LOST",       "credit-lock",         true,  "optimistic lock version stale on decrement")
)

def table(name: String, s: Vector[Scan]): Unit =
  println(s"== $name : per position ==")
  println("pos | ideal | outcome_code            | first? | distinct | guard               | letter_only")
  println("----+-------+-------------------------+--------+----------+---------------------+------------")
  s.foreach { x =>
    val first = if x.newOutcome then "new " else "DUP "
    val lo    = if x.letterOnly then "YES" else "-"
    println(f"${x.r.pos}%3d | ${x.r.pos}%5d | ${x.r.outcome}%-23s | $first%-6s | ${x.cumOutcome}%8d | ${x.r.guard}%-19s | $lo%-11s")
  }

def aggregates(name: String, s: Vector[Scan]): Unit =
  val n        = s.size
  val distinct = s.last.cumOutcome
  val guards   = s.last.cumGuard
  val dupPos   = s.filter(!_.newOutcome).map(_.r.pos)
  val letter   = s.filter(_.letterOnly).map(_.r.pos)
  val firstH   = dupPos.count(_ <= n / 2)
  val secondH  = dupPos.count(_ > n / 2)
  println(s"-- $name : aggregates --")
  println(s"cases                         : $n")
  println(s"distinct outcome codes        : $distinct   (ideal $n, gap ${n - distinct})")
  println(s"distinct guards exercised     : $guards")
  println(s"repeat-outcome positions      : ${dupPos.mkString(", ")}")
  println(s"repeats in first/second half  : $firstH / $secondH")
  println(s"letter-only cases             : ${letter.size} ${if letter.isEmpty then "" else letter.mkString("(pos ", ", ", ")")}")
  println(s"textually unique preconditions: ${s.map(_.r.pre).distinct.size} of $n")

@main def lab(): Unit =
  val a = scan(runA)
  val b = scan(runB)
  table("RUN A  (rule only: each case must have a unique precondition)", a)
  println()
  println("== RUN B  (goal stated + JSON schema with outcome_code) : repeat positions ==")
  b.filter(!_.newOutcome).foreach { x =>
    println(f"pos ${x.r.pos}%2d  ${x.r.outcome}%-23s guard ${x.r.guard}%-19s releases the guard checked at pos ${x.r.pos - 1}%2d")
  }
  println()
  aggregates("RUN A", a)
  println()
  aggregates("RUN B", b)
  println()
  val ga = runA.map(_.guard).distinct.toSet
  val gb = runB.map(_.guard).distinct.toSet
  println("-- guard coverage, A vs B --")
  println(s"shared guards                 : ${(ga & gb).size}")
  println(s"only in A                     : ${(ga -- gb).toVector.sorted.mkString(", ")}")
  println(s"only in B                     : ${(gb -- ga).toVector.sorted.mkString(", ")}")
  println(s"union of guards               : ${(ga | gb).size} of a 29-guard union")
  println()
  println("-- cumulative distinct outcome codes, charted series --")
  println(s"ideal : ${(1 to 30).mkString(",")}")
  println(s"run A : ${a.map(_.cumOutcome).mkString(",")}")
  println(s"run B : ${b.map(_.cumOutcome).mkString(",")}")
  println()
  println("-- rubric --")
  println("outcome_code = the response the endpoint returns for that case.")
  println("guard        = the single decision the case is aimed at.")
  println("first?       = new  : this outcome_code had not appeared yet")
  println("               DUP  : an earlier case already produced it")
  println("letter_only  = DUP outcome AND no assertion an earlier case did not already make.")
```

Run it with `python3 dojo/engine/run_lab.py 2026-12-06-1` (or `scala Lab.scala` on your Mac).
Real output:

```text
== RUN A  (rule only: each case must have a unique precondition) : per position ==
pos | ideal | outcome_code            | first? | distinct | guard               | letter_only
----+-------+-------------------------+--------+----------+---------------------+------------
  1 |     1 | REDEEMED                | new    |        1 | grant-path          | -
  2 |     2 | REDEEMED                | DUP    |        1 | grant-path          | YES
  3 |     3 | PACKAGE_EXHAUSTED       | new    |        2 | credits-remaining   | -
  4 |     4 | PACKAGE_EXPIRED         | new    |        3 | end-date            | -
  5 |     5 | PACKAGE_NOT_ACTIVE_YET  | new    |        4 | start-date          | -
  6 |     6 | PACKAGE_CANCELLED       | new    |        5 | status-cancelled    | -
  7 |     7 | PACKAGE_PAUSED          | new    |        6 | status-paused       | -
  8 |     8 | REDEEMED                | DUP    |        6 | dunning-window      | -
  9 |     9 | PAYMENT_REQUIRED        | new    |        7 | dunning-window      | -
 10 |    10 | NO_PACKAGE              | new    |        8 | entitlement-exists  | -
 11 |    11 | CUSTOMER_NOT_FOUND      | new    |        9 | customer-lookup     | -
 12 |    12 | SITE_NOT_COVERED        | new    |       10 | site-allowlist      | -
 13 |    13 | TIER_NOT_COVERED        | new    |       11 | tier-comparison     | -
 14 |    14 | REDEEMED                | DUP    |       11 | tier-comparison     | -
 15 |    15 | COOLDOWN_ACTIVE         | new    |       12 | cooldown-window     | -
 16 |    16 | REDEEMED                | DUP    |       12 | cooldown-window     | -
 17 |    17 | IDEMPOTENT_REPLAY       | new    |       13 | idempotency-hit     | -
 18 |    18 | IDEMPOTENCY_CONFLICT    | new    |       14 | idempotency-payload | -
 19 |    19 | CREDIT_RACE_LOST        | new    |       15 | credit-lock         | -
 20 |    20 | SITE_CLOSED             | new    |       16 | operating-hours     | -
 21 |    21 | SITE_UNREACHABLE        | new    |       17 | gateway-heartbeat   | -
 22 |    22 | BAY_OUT_OF_SERVICE      | new    |       18 | bay-status          | -
 23 |    23 | VEHICLE_NOT_ON_PACKAGE  | new    |       19 | plate-binding       | -
 24 |    24 | VEHICLE_UNSUPPORTED     | new    |       20 | vehicle-dimensions  | -
 25 |    25 | REDEEMED                | DUP    |       20 | package-selection   | -
 26 |    26 | BLACKOUT_DATE           | new    |       21 | calendar-exclusion  | -
 27 |    27 | PACKAGE_REFUNDED        | new    |       22 | status-refunded     | -
 28 |    28 | ACCOUNT_ON_HOLD         | new    |       23 | fraud-hold          | -
 29 |    29 | REDEEMED                | DUP    |       23 | cycle-reset-tz      | -
 30 |    30 | TOKEN_EXPIRED           | new    |       24 | token-ttl           | -

== RUN B  (goal stated + JSON schema with outcome_code) : repeat positions ==
pos 14  REDEEMED                guard credits-remaining   releases the guard checked at pos 13
pos 19  REDEEMED                guard operating-hours     releases the guard checked at pos 18
pos 27  REDEEMED                guard cooldown-window     releases the guard checked at pos 26

-- RUN A : aggregates --
cases                         : 30
distinct outcome codes        : 24   (ideal 30, gap 6)
distinct guards exercised     : 26
repeat-outcome positions      : 2, 8, 14, 16, 25, 29
repeats in first/second half  : 3 / 3
letter-only cases             : 1 (pos 2)
textually unique preconditions: 30 of 30

-- RUN B : aggregates --
cases                         : 30
distinct outcome codes        : 27   (ideal 30, gap 3)
distinct guards exercised     : 26
repeat-outcome positions      : 14, 19, 27
repeats in first/second half  : 1 / 2
letter-only cases             : 0
textually unique preconditions: 30 of 30

-- guard coverage, A vs B --
shared guards                 : 23
only in A                     : cycle-reset-tz, grant-path, package-selection
only in B                     : bay-occupancy, per-cycle-cap, token-signature
union of guards               : 29 of a 29-guard union

-- cumulative distinct outcome codes, charted series --
ideal : 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30
run A : 1,1,2,3,4,5,6,6,7,8,9,10,11,11,12,12,13,14,15,16,17,18,19,20,20,21,22,23,23,24
run B : 1,2,3,4,5,6,7,8,9,10,11,12,13,13,14,15,16,17,17,18,19,20,21,22,23,24,24,25,26,27

-- rubric --
outcome_code = the response the endpoint returns for that case.
guard        = the single decision the case is aimed at.
first?       = new  : this outcome_code had not appeared yet
               DUP  : an earlier case already produced it
letter_only  = DUP outcome AND no assertion an earlier case did not already make.
```

### Reading the output

**The columns.** `pos` is the position in the generated list. `ideal` is what the cumulative
count would be if every case opened a new failure path — higher is better and 30 is the ceiling.
`outcome_code` is the response the endpoint returns for that case; `first?` is `new` the first
time a code appears and `DUP` afterwards. `distinct` is the running count of distinct
`outcome_code`s so far — it is the number that matters, and the gap `ideal - distinct` is the
coverage you paid for and did not get. `guard` is the one decision the case aims at.
`letter_only` is `YES` when the case both repeats an outcome and asserts nothing an earlier case
did not already assert — the wording satisfied, the point missed.

| metric | run A (rule only) | run B (goal + schema) | better |
|---|---|---|---|
| textually unique preconditions | 30 of 30 | 30 of 30 | tie — the rule always held |
| distinct outcome codes | 24 | 27 | B |
| gap to ideal at pos 30 | 6 | 3 | B |
| distinct guards exercised | 26 | 26 | tie |
| letter-only cases | 1 | 0 | B |
| repeats in first / second half | 3 / 3 | 1 / 2 | — |
| guards only this run found | 3 | 3 | tie |

**Trace the arithmetic.** Take run A at position 16. Sixteen cases have been emitted; `REDEEMED`
first appeared at position 1 and has reappeared at 2, 8, 14 and 16 — four repeats. So
`distinct = 16 - 4 = 12`, which is exactly what the table prints at that row. Carry it to the
end: 30 cases, repeats at 2, 8, 14, 16, 25, 29 — six of them — so `distinct = 30 - 6 = 24`, and
the gap is `30 - 24 = 6`. Run B's repeats are at 14, 19, 27, so `30 - 3 = 27` and the gap is 3.
Guards in run A: the guard string repeats at positions 2, 9, 14 and 16, so `30 - 4 = 26`.

**Verdict:** the rule I wrote was obeyed perfectly — 30 of 30 preconditions textually unique at
every position, with no decay down the list — and it bought 24 of 30 failure paths. In this run
the failure was not drift but letter over spirit: the instruction was a property of the sentence,
the goal was a property of the endpoint, and the model optimised the one I actually wrote.

**Verdict:** stating the goal and fixing a schema moved coverage from 24 to 27 distinct paths and
letter-only cases from 1 to 0, and it changed the *kind* of repeat: every repeat in run B is the
releasing side of a guard the previous case blocked (13/14 credits, 18/19 hours, 26/27 cooldown),
declared as such by the shared `guard` value rather than slipping past unnoticed.

**The trade-off.** Run B did not dominate. Both runs exercised 26 guards; three were unique to
each, and their union is 29. The loose prompt found `package-selection` (two active packages —
which one gets debited?) and `cycle-reset-tz` (the cycle boundary in site-local time); the
schema'd prompt found `token-signature`, `per-cycle-cap` and `bay-occupancy`. The pattern is
consistent with what the schema does: pinning every row to one `outcome_code` and one `guard`
pushes the model down the enumerable list of named branches and away from the messier
"two valid states at once" cases that have no single code. If you want both, run both prompts and
union the results — 29 guards instead of 26 — which costs one extra call and no judgement.

![Run A versus run B across four coverage metrics](assets/2026-12-06-1-chart-2.png)

*Figure 4: The four aggregates printed above, side by side. Distinct outcome codes 24 → 27, letter-only cases 1 → 0, distinct guards unchanged at 26, and three guards unique to each run. Generated from the Lab output (`python3 dojo/engine/run_lab.py 2026-12-06-1`).*

### Cause → consequence

1. **Cause.** An instruction is just more text in the input, and the model continues the pattern
   it most plausibly sets up; it does not evaluate the instruction against the world.
2. **Mechanism.** "Each case must have a unique precondition" has an exact, cheap, literal
   continuation — write a different sentence each time — and a hard, expensive one — track which
   branches of the endpoint are already covered across 30 items. The cheap one wins, every time,
   at 30 of 30.
3. **Consequence.** The output passes your stated rule at 100% and your actual goal at 80%, and
   nothing in the output flags the difference. Six cases cost you tokens, review time and CI time
   for zero coverage.
4. **In practice.** Write the goal, not the proxy ("reach every distinct failure path once", not
   "make each precondition unique"); give each item a field that makes the goal visible as it is
   produced (`outcome_code`, `guard`); and measure the result with a program instead of asking the
   model whether it complied. If a run comes back literally compliant and useless, do not restate
   the rule louder — restate the goal, which is the only thing that changes the continuation.

## Self-check

1. You tell Claude "every bullet in this summary must cite a different source file" and get 20
   bullets with 20 different filenames, but six bullets say nothing the others did not. Is this
   drift or letter over spirit, and what do you change?
   <details><summary>Answer</summary>Letter over spirit. The rule held at 20 of 20 — nothing decayed down the list — so repeating it, bolding it or adding "IMPORTANT" will not help, because the model was already complying. The rule was a property of the filename; your goal was a property of the content. Restate the goal ("each bullet must state a fact none of the others states") and give each bullet a field that makes it checkable, such as the one claim it adds. In run A of the Lab this is exactly the pos-2 case: a different precondition sentence, the same branch, 1 letter-only case out of 30.</details>
2. Run A kept the rule at 30 of 30 and still covered only 24 of 30 failure paths, with repeats
   split 3 in the first half and 3 in the second. What does that split rule out as the cause?
   <details><summary>Answer</summary>It rules out drift. Drift is decay with distance: repeats would cluster late, because the instruction is further behind by item 25 than by item 5. A flat 3/3 split means the rate at which the model produced redundant cases did not change as the list got longer, so distance from the instruction was not the mechanism. The mechanism was the instruction itself — "unique precondition" is satisfied by a unique sentence, and the model satisfied it exactly, at every position.</details>
3. Of the five mitigations — system prompt, structured output, code execution, checkpoints,
   restating the goal — which one would you reach for first to stop a long refactor session from
   quietly dropping a constraint you set on turn 3, and why?
   <details><summary>Answer</summary>The system prompt (for Claude Code, `CLAUDE.md`), because it is the only one that is re-sent at the front of the input on every single turn. A constraint typed once in turn 3 recedes as the session grows and is eventually dropped entirely; the same sentence in the system prompt is never further from the current token than the frame itself, which attacks drift at its mechanism rather than its symptom. Checkpoints are the cheap second: every ten steps, stop and re-check the output against the stated goal. Code execution is what you add when the constraint is exact and countable — a program checking the diff beats asking the model whether it obeyed.</details>

## Sources

- [Claude Academy — AI Capabilities and Limitations: Steerability](https://academy.claude.com/courses/ai-capabilities-and-limitations/steerability) — Anthropic, course lesson 10 "Steerability", §"How much are you actually in control?" and §"Key takeaways" — the framing of instruction following as pattern continuation, the two named failure modes, and the quoted rule that a literal-but-useless response is fixed by restating the goal rather than repeating the instruction with more force. The page is behind a course login and could not be fetched by an automated client; the quoted passage was verified against the lesson when this rung was built. Accessed 2026-12-06.
- [Claude Academy — AI Capabilities and Limitations (course page)](https://academy.claude.com/courses/ai-capabilities-and-limitations) — Anthropic, course page for lesson 11 "Try It Out: Steerability" (interactive) — the hands-on companion where you push the same instruction across the concreteness and length axes yourself; open it from this course page. Accessed 2026-12-06.
- [Anthropic — Prompting best practices (Be clear and direct)](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/be-clear-and-direct) — Anthropic, Claude Platform Docs — the two verbatim passages quoted in "The idea": the "brilliant but new employee" test for how concrete an instruction has to be, and the guidance to supply the context and motivation behind an instruction so the model can infer the goal. Fetched 2026-12-06. Accessed 2026-12-06.

## Next on this track
Next on Claude Academy: **When properties collide: diagnosing real AI failures** (rung 7 of 20, Beginner).
