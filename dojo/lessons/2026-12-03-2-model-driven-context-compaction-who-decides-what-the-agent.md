---
id: 2026-12-03-2
date: 2026-12-03
day: 49
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: 'Model-driven context compaction: who decides what the agent forgets'
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-03T07:01:10Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources: []
---
# Model-driven context compaction: who decides what the agent forgets

> Fresh · AI / ML foundations · Intermediate · ~25 min · from today's feeds

## Why this matters

Devoto, Vem, Safavi, Kariyappa, Tseng, Furgale and Silveira Cabral published *Letting Models Manage Their Own Context: Where We Stand* (arXiv:2611.34147) in November 2026: they hand the model a context API and let it decide when and what to compact, instead of letting the harness do it when the window fills.
This is today's slot-1 lesson in another costume — a single-leader replication log, a snapshot taken at a log position, followers that lag, and the damage done by rewriting history — except the log is the agent's trajectory and the follower is the KV cache.
You run Claude Code all day; auto-compaction is exactly the harness-driven strategy this report measures against, so the trade-off it quantifies is one you are already paying.

## Primer

You know how a network learns: forward pass, loss, backprop, update. Transformer *inference* is a different machine, and this lesson lives inside it.

A **token** is a chunk of text; the **context window** is the maximum number of tokens the model may be shown in one call. Everything in an agent's conversation — system prompt, tool schemas, tool calls, tool outputs — lives inside it.

In **attention**, every token is projected per layer into a query, a key and a value. Token *i* scores its query against the keys of tokens 0…*i* (causal masking: it may not look forward) and takes the weighted sum of their values. Every earlier token's key and value are therefore needed again by every later token, so instead of recomputing them the model stores them: the **KV cache** holds keys and values for every token, layer and head.

Inference then has two phases. **Prefill** processes the whole input in one parallel pass and fills the KV cache for it; compute-bound, scaling with prompt length. **Decode** emits one token at a time against that cache; it is memory-bandwidth-bound and cheap per token. In a long agent loop, prefill is the bill.

**Prefix caching** follows: because token *i*'s key and value depend only on tokens 0…*i*, a cache built for one request stays valid for any request starting with the same tokens, so turn *n+1* of an agent loop prefills only its new tokens.

Keep the contrapositive; the rest of the lesson is built on it. Change a token at position *p*, and every cached entry from *p* onwards is wrong — the tokens after it attended to something that is no longer there. **Compaction** — replacing history with a summary to fit the window — is exactly such a change (Devoto et al., arXiv:2611.34147, §1; Fu et al., arXiv:2610.28577, abstract).

## The idea

### Who holds the decision

The report names the two designs and draws the line between them in one place:

> "In harness-driven context management, the default in today's harnesses, the harness triggers compaction when the context window fills. In model-driven context management, the model decides when and what to compact."
> — Devoto et al., *Letting Models Manage Their Own Context: Where We Stand*, arXiv:2611.34147, November 2026, https://arxiv.org/pdf/2611.34147

The difference is not cosmetic. Harness-driven compaction is a threshold rule the model never sees: it fires on token count, it summarises whatever is there, and the model's next turn opens on a history it did not choose. Model-driven compaction makes forgetting a tool call like any other — the model knows which of the forty files it opened still matter, and says so.

> "We gave models control over their own context in NOOA, NVIDIA's open source agent harness, and compared the two strategies on document research and machine learning engineering across context budgets from 8K to 512K tokens."
> — Devoto et al., *Letting Models Manage Their Own Context: Where We Stand*, arXiv:2611.34147, November 2026, https://arxiv.org/pdf/2611.34147

```mermaid
flowchart TD
  T["trajectory: an append-only log of events, tagged 1..n"]
  W{"context budget reached?"}
  T --> W
  W -- "no" --> A["append the next tool call and response; prefill only the new tokens"]
  A --> T
  W -- "yes, the harness decides" --> H["harness-driven: summarise the whole history"]
  W -- "yes, the model decides" --> M["model-driven: collapse a chosen range, keep a verbatim tail"]
  H --> HC["the prefix is rewritten at position 1: every cache entry after the system prompt dies"]
  M --> MC["the edit is in the middle: the prefix before it survives, the tail does not"]
  MC --> K["KV cache editing: re-attach the tail's keys and values at their new positions"]
  HC --> R["re-prefill the rebuilt context, and pay a summariser pass over the old one"]
  K --> R2["re-prefill the summary tokens only"]
```

*Figure 1: the two strategies and what each does to the cached prefix. Source: Devoto et al., arXiv:2611.34147, November 2026, https://arxiv.org/pdf/2611.34147.*

### What the context API gives the model

The API's main operation is `collapse`: replace a range of events with a summary, addressing the range by the tags the events already carry — `self.events.collapse("3", "17", summary_text=...)` in the report's harness. A collapsed event is archived, not destroyed: `self.events["9"]` still returns it, so the model can pull a detail back when it turns out to matter (Devoto et al., arXiv:2611.34147, §1). The report's harness is Python; we model it in Scala here, because the mechanism is a list edit, not a language feature.

```scala
// file: Collapse.scala
final case class Ev(tag: String, tokens: Int)
@main def demo(): Unit =
  val log = (1 to 19).map(i => Ev(i.toString, 100 + 77 * i % 900)).toVector
  val keep = log.take(2); val tail = log.drop(17)
  val gone = log.slice(2, 17)
  val after = keep ++ Vector(Ev("S:3-17", 180)) ++ tail
  println(s"before: ${log.size} events, ${log.map(_.tokens).sum} tokens")
  println(s"after:  ${after.size} events, ${after.map(_.tokens).sum} tokens")
  println(s"tags in context now:    ${after.map(_.tag).mkString(" ")}")
  println(s"collapsed and archived: ${gone.map(_.tag).mkString(" ")}")
  println(s"archive lookup of tag 9 still returns: ${log(8)}")
```

```text
before: 19 events, 9330 tokens
after:  5 events, 1860 tokens
tags in context now:    1 2 S:3-17 18 19
collapsed and archived: 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17
archive lookup of tag 9 still returns: Ev(9,793)
```

Nineteen events become five; the two newest events keep their original tags, so nothing downstream has to be renumbered; and tag `9` is still a live address into the archive. That last property is what a blanket summarisation throws away.

### Why editing a prefix is a cache-invalidation problem

Now the part you already know from replication, wearing new words. The KV cache is a materialised view over a prefix of the log. Collapsing a range is a history rewrite. A second paper from this morning's scan, arXiv:2610.28577 of October 2026, says what that costs:

> "Prior work uses context engineering to reduce cache size by trimming or summarizing history. However, modifying the trajectory prefix invalidates subsequent cached states and triggers costly re-prefilling of retained context."
> — Fu et al., *Cache Engineering for Agents*, arXiv:2610.28577, October 2026, https://arxiv.org/pdf/2610.28577

And it names the failure mode precisely — the sentence to steal for your next design review:

> "We formalize these cache operations and identify history dependence as a serving challenge: identical token sequences can yield different cache states under different cache operation sequences, making prefix matching insufficient for correct cache reuse."
> — Fu et al., *Cache Engineering for Agents*, arXiv:2610.28577, October 2026, https://arxiv.org/pdf/2610.28577

That is the replication bug in a cache coat: two replicas holding the same bytes are not interchangeable if they got there by different histories. Prefix matching — the industry's standard cache key, *do the first k tokens match?* — is a key that ignores history, and once you allow edits it stops being a correct key.

```scala
// file: Reuse.scala
@main def demo(): Unit =
  val tok = Vector(600, 90, 1035, 90, 1294, 90, 674, 90, 517, 90, 343, 90, 529)
  val total = tok.sum
  for p <- Seq(1, 6, 11) do
    val prefix = tok.take(p).sum        // still valid: nothing before the edit changed
    val suffix = tok.drop(p + 1).sum    // same text, invalidated because positions shifted
    println(f"edit at event $p%2d: valid prefix $prefix%5d, " +
            f"unchanged-but-invalid suffix $suffix%5d, of $total%5d total")
  println("prefix matching re-uses only what lies before the edit;")
  println("the tokens are mostly after it.")
```

```text
edit at event  1: valid prefix   600, unchanged-but-invalid suffix  4842, of  5532 total
edit at event  6: valid prefix  3199, unchanged-but-invalid suffix  1659, of  5532 total
edit at event 11: valid prefix  4913, unchanged-but-invalid suffix   529, of  5532 total
prefix matching re-uses only what lies before the edit;
the tokens are mostly after it.
```

Edit at event 1 — the harness rewriting all history — and 600 of 5532 cached tokens survive. Edit at event 11 and the prefix is nearly all valid, but there is almost nothing left to save. The middle case is the interesting one: a collapse at event 6 leaves 1659 tokens of *textually unchanged* suffix that prefix matching must throw away anyway.

### What the numbers say

Letting the model decide buys accuracy at small budgets:

> "GPT-6.1 Sol nearly triples its score at a 32K context budget on OfficeQA Pro v2 (21% → 56%; Section 4)."
> — Devoto et al., *Letting Models Manage Their Own Context: Where We Stand*, arXiv:2611.34147, November 2026, https://arxiv.org/pdf/2611.34147

And it buys the accuracy while reading *less*:

> "At a 32K budget, both strategies have the same maximum context size, yet the model-driven agent processes 41% fewer cumulative input tokens (36M vs. 62M) and scores slightly higher (43% vs. 41%)."
> — Devoto et al., *Letting Models Manage Their Own Context: Where We Stand*, arXiv:2611.34147, November 2026, https://arxiv.org/pdf/2611.34147

![Benchmark score at a 32K context budget, harness-driven versus model-driven, for GPT-6.1 Sol and Kimi K3](assets/2026-12-03-2-chart-1.png)

*Figure 2: the two reported 32K-budget comparisons, 21% versus 56% and 41% versus 43%. Source: Devoto et al., arXiv:2611.34147, November 2026, §4 and §6, https://arxiv.org/pdf/2611.34147.*

Same window, 41% fewer tokens read, a slightly better score: the saving is not a smaller window, it is fewer trips through the same window.

### The engine has to play along

The report's third contribution is on the serving side. A collapse edits a prefix, so the suffix after it is textually unchanged but, under prefix matching, uncacheable. Reuse it instead:

> "By also reusing the KV cache of that unchanged suffix, we cut prefill compute by up to 15% per request with no measurable change in accuracy (Section 7)."
> — Devoto et al., *Letting Models Manage Their Own Context: Where We Stand*, arXiv:2611.34147, November 2026, https://arxiv.org/pdf/2611.34147

```mermaid
flowchart TD
  B["cache before: system prompt, then events 3..19, keys and values at positions 0..N"]
  O["collapse from tag 3 to tag 17, replaced by one summary"]
  B --> O
  O --> S["summary tokens: no cache entry yet, must be prefilled"]
  O --> U["events 18 and 19: identical tokens, but their positions shift left"]
  O --> A["archive keyed by the original tags: events 3..17, fetchable on demand"]
  U --> X["naive prefix matching: discard them and re-prefill"]
  U --> Y["KV cache editing: keep their keys and values, re-index to the new positions"]
  S --> N["cache after: system prompt, summary, events 18..19"]
  Y --> N
  X --> N
```

*Figure 3: the suffix-reuse mechanism behind the 15% prefill saving. Adapted from Devoto et al., arXiv:2611.34147, November 2026, §7, https://arxiv.org/pdf/2611.34147.*

### The honest caveat

This is not a solved design. The same abstract says the behaviour is unstable across models:

> "Models differ widely, however, in how often they use the API, how aggressively they compact, and when they start compacting, and prompt changes shift that timing."
> — Devoto et al., *Letting Models Manage Their Own Context: Where We Stand*, arXiv:2611.34147, November 2026, https://arxiv.org/pdf/2611.34147

Which is why the report's conclusion is a research programme, not a recommendation to ship:

> "Together, these results point to a new co-design frontier: models trained to manage their own context, served by inference engines that support KV cache editing."
> — Devoto et al., *Letting Models Manage Their Own Context: Where We Stand*, arXiv:2611.34147, November 2026, https://arxiv.org/pdf/2611.34147

## Lab

The question this lab answers: **over one fixed agent trajectory, what does each compaction policy actually cost in prefill tokens, and how much of that cost is the cache invalidation rather than the summarisation?**

### Step 1 — build the trajectory

Eighteen agent turns, each appending two events: the assistant's tool call (90 tokens) and a tool response of 240–1440 tokens drawn from a generator seeded with `20261203`. The system prompt is 600 tokens and is never collapsed. The window budget is 8000 tokens — the smallest budget the report tested, and the one where the strategies diverge most. The program prints every turn's token cost and the running context size so you can see where the budget is first crossed.

### Step 2 — the cache-accounting rule

One rule, applied everywhere: a cache entry for position *i* is valid only if every token before *i* is unchanged. So after an edit whose first changed event is at position *p*, the tokens that must be prefilled are the new tokens *plus* everything from *p+1* to the end — unless the engine can re-attach the unchanged suffix's keys and values at their new positions, in which case only the new tokens are paid for. The program applies that rule to the turn-6 context for three edit positions.

### Step 3 — run four policies over that same trajectory

- **(a) no compaction** — append until the context exceeds 8000 tokens, then stop. The baseline that shows why compaction exists at all.
- **(b) harness-driven** — at 95% of budget the harness summarises the entire history: it pays a summariser pass that reads the whole context, then prefills the rebuilt prefix. Nothing of the old history stays addressable.
- **(c) model-driven, prefix matching only** — at 70% of budget the model collapses the oldest events, keeping a verbatim tail of about 40% of budget. No summariser pass (the model writes the summary in the turn it has already paid for), but the whole kept tail is re-prefilled.
- **(d) model-driven + KV suffix reuse** — identical to (c), except the engine re-attaches the tail's cached keys and values, so only the summary is prefilled.

Policies (c) and (d) also archive every collapsed event under its original tag, so the final column counts what the agent could still retrieve.

### Step 4 — run it

```scala
// file: Lab.scala
import scala.util.Random

val seed    = 20261203L
val budget  = 8000   // context window budget, in tokens (the paper's smallest setting)
val sysTok  = 600    // system prompt + tool schemas; never collapsed
val callTok = 90     // the assistant's own tool-call message, per turn
val steps   = 18     // agent turns

final case class Ev(tag: String, tokens: Int, kind: String)

@main def lab(): Unit =
  val rng = new Random(seed)
  val trajectory: Vector[Ev] = (1 to steps).toVector.flatMap { i =>
    val resp = 240 + rng.nextInt(1200)
    Vector(Ev(s"${2 * i - 1}", callTok, "tool_call"), Ev(s"${2 * i}", resp, "tool_response"))
  }
  println(s"=== Step 1 - the trajectory: $steps turns, ${trajectory.size} events, seed $seed ===")
  println(s"  system prompt (never collapsed): $sysTok tokens;  window budget: $budget tokens")
  println("  turn   call tag/tokens   response tag/tokens   turn tokens   context if nothing is dropped")
  var run = sysTok
  for i <- 1 to steps do
    val c = trajectory(2 * i - 2); val r = trajectory(2 * i - 1)
    run += c.tokens + r.tokens
    println(f"  $i%4d   ${c.tag}%4s /${c.tokens}%5d       ${r.tag}%4s /${r.tokens}%6d        " +
            f"${c.tokens + r.tokens}%6d        $run%22d")
  println(f"  whole trajectory verbatim: $run%d tokens = ${run.toDouble / budget}%.2f x the $budget-token budget")

  // ------------------------------------------------------------ Step 2
  // A cache entry for position i is valid only if every token before i is unchanged.
  println()
  println("=== Step 2 - the cache-accounting rule, on the turn-6 context ===")
  val ctx6 = sysTok +: trajectory.take(12).map(_.tokens)
  println(s"  events (tokens): ${ctx6.mkString(" ")}   total ${ctx6.sum}")
  def reprefill(firstEdited: Int, newTok: Int, reuseSuffix: Boolean): Int =
    val suffix = ctx6.drop(firstEdited + 1).sum   // same text, shifted positions
    newTok + (if reuseSuffix then 0 else suffix)
  println(f"  edit at position 1 (harness rewrites all history), summary 400:" +
          f" ${reprefill(1, 400, false)}%5d tokens re-prefilled")
  println(f"  collapse positions 1-6 (model keeps the tail),    summary 400:" +
          f" ${reprefill(6, 400, false)}%5d tokens re-prefilled")
  println(f"  same collapse, KV cache of the unchanged suffix re-used:      " +
          f" ${reprefill(6, 400, true)}%5d tokens re-prefilled")

  // ------------------------------------------------------------ Step 3
  def policy(mode: String): (Vector[Int], Vector[Long], Vector[String], Int) =
    var live: Vector[Ev] = Vector.empty
    var cum: Long = 0L
    var archived = Set.empty[String]
    val ctxOut = collection.mutable.ArrayBuffer[Int]()
    val cumOut = collection.mutable.ArrayBuffer[Long]()
    val noteOut = collection.mutable.ArrayBuffer[String]()
    var dead = false
    for i <- 1 to steps do
      var note = "-"
      if dead then { ctxOut += 0; cumOut += cum; noteOut += "-" }
      else
        val c = trajectory(2 * i - 2); val r = trajectory(2 * i - 1)
        var pay = c.tokens + r.tokens        // this turn's two new events are always prefilled
        live = live :+ c :+ r
        var ctx = sysTok + live.map(_.tokens).sum
        if mode == "none" then
          if ctx > budget then
            dead = true
            note = s"OVERFLOW: $ctx tokens needed, budget $budget - the run stops here"
        else if mode == "harness" then
          if ctx > (0.95 * budget).toInt then
            val read = ctx
            val hist = live.map(_.tokens).sum
            val summary = math.max(160, (hist * 0.10).toInt)
            pay += read                      // the summariser pass reads the whole context
            pay += summary                   // then the rebuilt prefix is prefilled from scratch
            live = Vector(Ev(s"S$i", summary, "summary"))
            ctx = sysTok + summary
            note = s"compact ALL: summariser read $read, history $hist -> summary $summary, " +
                   s"0 events still addressable"
        else
          if ctx > (0.70 * budget).toInt then
            val keepTarget = (0.40 * budget).toInt
            var tail = Vector.empty[Ev]
            var t = 0
            for e <- live.reverse do
              if t + e.tokens <= keepTarget then { tail = e +: tail; t += e.tokens }
            val collapsed = live.take(live.size - tail.size).filter(_.kind != "summary")
            val gone = live.take(live.size - tail.size).map(_.tokens).sum
            if gone > 0 then
              val summary = math.max(120, (gone * 0.12).toInt)
              val suffix = tail.map(_.tokens).sum
              archived ++= collapsed.map(_.tag)
              pay += summary
              if mode == "model" then pay += suffix   // prefix match only: suffix re-prefilled
              live = Ev(s"S$i", summary, "summary") +: tail
              ctx = sysTok + live.map(_.tokens).sum
              note = s"collapse ${collapsed.size} events ($gone tok) -> $summary; " +
                     s"tail $suffix kept verbatim; ${archived.size} archived by tag"
        cum += pay
        ctxOut += ctx; cumOut += cum; noteOut += note
    (ctxOut.toVector, cumOut.toVector, noteOut.toVector, archived.size)

  println()
  println("=== Step 3 - four policies over that same trajectory ===")
  val pa = policy("none"); val pb = policy("harness")
  val pc = policy("model"); val pd = policy("modelreuse")
  def cell(v: Int): String = if v == 0 then "    -" else f"$v%5d"
  println("  turn   ctx(a)  ctx(b)  ctx(c)  ctx(d)    cum(a)    cum(b)    cum(c)    cum(d)")
  for i <- 0 until steps do
    println(f"  ${i + 1}%4d  ${cell(pa._1(i))}%7s ${cell(pb._1(i))}%7s ${cell(pc._1(i))}%7s " +
            f"${cell(pd._1(i))}%7s  ${pa._2(i)}%8d  ${pb._2(i)}%8d  ${pc._2(i)}%8d  ${pd._2(i)}%8d")
  println()
  println("  what each policy did, and when")
  for (nm, p) <- List(("a", pa), ("b", pb), ("c", pc), ("d", pd)) do
    for i <- 0 until steps do
      if p._3(i) != "-" then println(s"  ($nm) turn ${i + 1}: ${p._3(i)}")

  println()
  println("=== Step 4 - totals ===")
  println("  policy                                      cum. prefill   vs (d)   events addressable")
  val base = pd._2.last
  for (nm, p) <- List(("(a) no compaction", pa), ("(b) harness-driven compaction", pb),
                      ("(c) model-driven collapse, prefix match", pc),
                      ("(d) model-driven collapse + KV suffix reuse", pd)) do
    println(f"  $nm%-43s ${p._2.last}%12d  ${p._2.last.toDouble / base}%6.2f x   ${p._4}%17d")
  println(f"  (d) vs (b): ${100.0 * (1 - base.toDouble / pb._2.last)}%.1f%% fewer cumulative prefill tokens")
  println(f"  (d) vs (c): ${100.0 * (1 - base.toDouble / pc._2.last)}%.1f%% saved by re-using the suffix KV cache")
```

Run it with `python3 dojo/engine/run_lab.py 2026-12-03-2` (or `scala Lab.scala` on your Mac). The real output:

```text
=== Step 1 - the trajectory: 18 turns, 36 events, seed 20261203 ===
  system prompt (never collapsed): 600 tokens;  window budget: 8000 tokens
  turn   call tag/tokens   response tag/tokens   turn tokens   context if nothing is dropped
     1      1 /   90          2 /  1035          1125                          1725
     2      3 /   90          4 /  1294          1384                          3109
     3      5 /   90          6 /   674           764                          3873
     4      7 /   90          8 /   517           607                          4480
     5      9 /   90         10 /   343           433                          4913
     6     11 /   90         12 /   529           619                          5532
     7     13 /   90         14 /   425           515                          6047
     8     15 /   90         16 /   766           856                          6903
     9     17 /   90         18 /   941          1031                          7934
    10     19 /   90         20 /   759           849                          8783
    11     21 /   90         22 /   255           345                          9128
    12     23 /   90         24 /  1346          1436                         10564
    13     25 /   90         26 /   293           383                         10947
    14     27 /   90         28 /   975          1065                         12012
    15     29 /   90         30 /   432           522                         12534
    16     31 /   90         32 /  1394          1484                         14018
    17     33 /   90         34 /  1029          1119                         15137
    18     35 /   90         36 /  1404          1494                         16631
  whole trajectory verbatim: 16631 tokens = 2.08 x the 8000-token budget

=== Step 2 - the cache-accounting rule, on the turn-6 context ===
  events (tokens): 600 90 1035 90 1294 90 674 90 517 90 343 90 529   total 5532
  edit at position 1 (harness rewrites all history), summary 400:  5242 tokens re-prefilled
  collapse positions 1-6 (model keeps the tail),    summary 400:  2059 tokens re-prefilled
  same collapse, KV cache of the unchanged suffix re-used:         400 tokens re-prefilled

=== Step 3 - four policies over that same trajectory ===
  turn   ctx(a)  ctx(b)  ctx(c)  ctx(d)    cum(a)    cum(b)    cum(c)    cum(d)
     1     1725    1725    1725    1725      1125      1125      1125      1125
     2     3109    3109    3109    3109      2509      2509      2509      2509
     3     3873    3873    3873    3873      3273      3273      3273      3273
     4     4480    4480    4480    4480      3880      3880      3880      3880
     5     4913    4913    4913    4913      4313      4313      4313      4313
     6     5532    5532    5532    5532      4932      4932      4932      4932
     7     6047    6047    3853    3853      5447      5447      8700      5582
     8     6903    6903    4709    4709      6303      6303      9556      6438
     9     7934    1333    3924    3924      7334     16001     13911      7682
    10     8783    2182    4773    4773      8183     16850     14760      8531
    11        -    2527    5118    5118      8183     17195     15105      8876
    12        -    3963    3801    3801      8183     18631     19742     10433
    13        -    4346    4184    4184      8183     19014     20125     10816
    14        -    5411    5249    5249      8183     20079     21190     11881
    15        -    5933    3934    3934      8183     20601     25046     12573
    16        -    7417    5418    5418      8183     22085     26530     14057
    17        -    1393    4062    4062      8183     32533     31111     15513
    18        -    2887    5556    5556      8183     34027     32605     17007

  what each policy did, and when
  (a) turn 10: OVERFLOW: 8783 tokens needed, budget 8000 - the run stops here
  (b) turn 9: compact ALL: summariser read 7934, history 7334 -> summary 733, 0 events still addressable
  (b) turn 17: compact ALL: summariser read 8536, history 7936 -> summary 793, 0 events still addressable
  (c) turn 7: collapse 2 events (1125 tok) -> 135; tail 3118 kept verbatim; 2 archived by tag
  (c) turn 9: collapse 7 events (1776 tok) -> 213; tail 3111 kept verbatim; 8 archived by tag
  (c) turn 12: collapse 4 events (1012 tok) -> 121; tail 3080 kept verbatim; 11 archived by tag
  (c) turn 15: collapse 7 events (1420 tok) -> 170; tail 3164 kept verbatim; 15 archived by tag
  (c) turn 17: collapse 8 events (2812 tok) -> 337; tail 3125 kept verbatim; 22 archived by tag
  (d) turn 7: collapse 2 events (1125 tok) -> 135; tail 3118 kept verbatim; 2 archived by tag
  (d) turn 9: collapse 7 events (1776 tok) -> 213; tail 3111 kept verbatim; 8 archived by tag
  (d) turn 12: collapse 4 events (1012 tok) -> 121; tail 3080 kept verbatim; 11 archived by tag
  (d) turn 15: collapse 7 events (1420 tok) -> 170; tail 3164 kept verbatim; 15 archived by tag
  (d) turn 17: collapse 8 events (2812 tok) -> 337; tail 3125 kept verbatim; 22 archived by tag

=== Step 4 - totals ===
  policy                                      cum. prefill   vs (d)   events addressable
  (a) no compaction                                   8183    0.48 x                   0
  (b) harness-driven compaction                      34027    2.00 x                   0
  (c) model-driven collapse, prefix match            32605    1.92 x                  22
  (d) model-driven collapse + KV suffix reuse        17007    1.00 x                  22
  (d) vs (b): 50.0% fewer cumulative prefill tokens
  (d) vs (c): 47.8% saved by re-using the suffix KV cache
```

![Cumulative prefill tokens over 18 turns for the four policies](assets/2026-12-03-2-chart-2.png)

*Figure 4: policy (d) ends at 17007 cumulative prefill tokens against (b)'s 34027. Generated from the Step 3 lab output.*

### Reading the output

**Step 1 columns.** `turn tokens` is what that turn appends (tool call + tool response); `context if nothing is dropped` is the running total including the 600-token system prompt. Smaller is better only in the sense that it postpones the problem: the whole trajectory is 16631 tokens, 2.08× the 8000-token budget, so *some* policy must run.

**Verdict:** the budget is first exceeded at turn 10 (8783 > 8000). Everything after that turn only exists because a policy made room for it.

**Step 2 columns.** Each line gives the tokens that must be re-prefilled after an edit, on the turn-6 context of 5532 tokens. Lower is better.

| edit | what it models | re-prefilled tokens |
|---|---|---|
| position 1, summary 400 | harness rewrites all history | 5242 |
| positions 1–6, summary 400 | model collapses the head, keeps the tail | 2059 |
| same, suffix KV reused | the report's §7 trick | 400 |

Trace the middle row with digits. The context is `600 90 1035 90 1294 90 674 90 517 90 343 90 529`. The first edited event is at index 6, so everything from index 7 on is unchanged text at shifted positions: 90 + 517 + 90 + 343 + 90 + 529 = 1659. Add the 400-token summary: 1659 + 400 = 2059. Re-attach that suffix's keys and values instead and the bill is the summary alone, 400 — a 5.1× cut on one compaction, and none of it comes from writing a better summary.

**Verdict:** at a mid-log collapse, 1659 of the 2059 re-prefilled tokens — 80.6% — are text the model has already read and the engine has already encoded. That 80.6% is pure cache-invalidation tax.

**Step 3 columns.** `ctx(x)` is the context size the policy carried into that turn (a dash means the run is over); `cum(x)` is cumulative prefill tokens, which is the bill. Lower `cum` is better, but only among policies that are still running.

| turn | ctx(a) | ctx(b) | ctx(c) | ctx(d) | cum(a) | cum(b) | cum(c) | cum(d) |
|---|---|---|---|---|---|---|---|---|
| 6 | 5532 | 5532 | 5532 | 5532 | 4932 | 4932 | 4932 | 4932 |
| 9 | 7934 | 1333 | 3924 | 3924 | 7334 | 16001 | 13911 | 7682 |
| 12 | — | 3963 | 3801 | 3801 | 8183 | 18631 | 19742 | 10433 |
| 18 | — | 2887 | 5556 | 5556 | 8183 | 34027 | 32605 | 17007 |

Turn 9 is the one to look at. Policy (b) crosses 95% of budget at 7934 tokens and compacts everything: it pays 1031 for the turn's new events, 7934 for the summariser pass that reads the whole context, and 733 for the rebuilt prefix — 1031 + 7934 + 733 = 9698, which takes `cum(b)` from 6303 to 16001. Policies (c) and (d) collapse the same turn but pay differently: (c) pays 1031 + 213 (summary) + 3111 (the re-prefilled verbatim tail) = 4355, (d) pays 1031 + 213 = 1244.

**Verdict:** one harness compaction at turn 9 costs more prefill than the nine turns that preceded it. The summariser pass is not free, and the harness fires it at the worst possible moment — when the context is at its largest.

**Step 4 columns.** `cum. prefill` is the eighteen-turn total; `events addressable` counts the original 36 events the agent could still fetch at the end.

| policy | cum. prefill | vs (d) | events addressable |
|---|---|---|---|
| (a) no compaction | 8183 | 0.48× | 0 |
| (b) harness-driven compaction | 34027 | 2.00× | 0 |
| (c) model-driven collapse, prefix match | 32605 | 1.92× | 22 |
| (d) model-driven collapse + KV suffix reuse | 17007 | 1.00× | 22 |

Policy (a) is cheapest and worthless: it is cheap because it stopped working at turn 10, having got only 9 of its 18 turns inside the budget. Read (b) against (d): 1 − 17007/34027 = 50.0% fewer cumulative prefill tokens, the same shape of result as the report's "41% fewer cumulative input tokens (36M vs. 62M)" at a 32K budget (Devoto et al., arXiv:2611.34147, §6). Read (c) against (d): 1 − 17007/32605 = 47.8%, and that whole slice is the suffix KV cache. Note the honest gap: this model charges the full tail on every collapse, so it overstates the engine-side win, which the report measures at "up to 15% per request" (Devoto et al., arXiv:2611.34147, §7).

**Verdict:** the policy that keeps the most information (22 events still addressable) is also the cheapest of the three that survive — but only when the serving engine re-uses the suffix cache. Without that, model-driven collapse costs about what the harness costs.

### Cause → consequence

1. **Cause.** A token's KV cache entry is a function of every token before it, so the cache is a materialised view over a prefix of an append-only log.
2. **Mechanism.** Compaction rewrites that prefix. Prefix matching, the standard cache key, cannot tell "same tokens, different history" apart — Fu et al. call this history dependence, "making prefix matching insufficient for correct cache reuse" (arXiv:2610.28577, abstract) — so every cached entry after the edit is discarded.
3. **Consequence.** The bill for a compaction is dominated not by the summary but by re-prefilling text nobody changed: 80.6% of the Step 2 collapse, 47.8% of the eighteen-turn total in Step 3. A harness that also runs a separate summariser pass over the full context pays that twice.
4. **What it means in practice.** When you watch Claude Code auto-compact, two separable things happen: a decision about what to forget, and an invalidation of everything cached after the rewrite. The report moves the first into the model and the second into the inference engine. Until your serving stack supports suffix reuse, the practical lever is the first one: compact earlier and in the middle rather than late and wholesale, because a collapse at 70% of budget re-prefills a 3111-token tail, while one at 95% re-prefills a 7934-token context plus a summariser pass over it.

## Self-check

1. Prefix caching makes turn *n+1* of an agent loop cheap. State the precise property of attention that makes it correct, and the precise edit that breaks it. <details><summary>Answer</summary>Causal masking: token *i*'s key and value vectors are computed from tokens 0…*i* only, never from anything after *i*. So any two requests sharing the first *k* tokens share the first *k* cache entries exactly. The edit that breaks it is any change at position *p* — insertion, deletion or substitution — because every token after *p* attended to the old content and shifts position; entries from *p* onward are invalid even when the surviving text is byte-identical. That is why Fu et al. call prefix matching "insufficient for correct cache reuse" (arXiv:2610.28577, abstract).</details>
2. The report records 36M input tokens for the model-driven agent against 62M for the harness-driven one at the same 32K maximum context size (Devoto et al., arXiv:2611.34147, §6). If the window is identical, where do the extra 26M tokens come from? <details><summary>Answer</summary>Not from a bigger context — from more passes over it. A harness-driven run fires compaction at a threshold, so each compaction reads the context when it is at its fullest, and the rebuilt prefix must then be prefilled from scratch; both costs recur every time the window refills. The Step 3 lab reproduces the shape: policy (b)'s turn-9 compaction alone costs 1031 + 7934 + 733 = 9698 prefill tokens, more than the first nine turns combined. Cumulative input tokens measure trips through the window, not the size of it.</details>
3. Your team wants to ship model-driven compaction into a production agent next sprint. Name the two things the report says are not ready, and what you would measure first. <details><summary>Answer</summary>First, behaviour is not stable: "Models differ widely, however, in how often they use the API, how aggressively they compact, and when they start compacting, and prompt changes shift that timing" (Devoto et al., arXiv:2611.34147, abstract) — so a prompt edit silently changes your cost and accuracy profile, and a model swap changes it more. Second, the serving side: the 15% prefill saving needs an inference engine that supports KV cache editing, which the report frames as future "co-design", not a feature you can switch on. Measure first: compaction frequency and trigger point per model, cumulative input tokens per completed task (not per request), and task score at your real context budget — that triple is what separates the 21% run from the 56% run.</details>

## Sources

- [Letting Models Manage Their Own Context: Where We Stand](https://arxiv.org/pdf/2611.34147) — Devoto, Vem, Safavi, Kariyappa, Tseng, Furgale, Silveira Cabral, arXiv:2611.34147, November 2026 — the primary source: the harness-driven vs model-driven definitions, the NOOA experiment setup (8K–512K budgets), the 21% → 56% and 43%/41% scores, the 36M vs 62M token counts, the `collapse` context API, the suffix KV-cache reuse and its "up to 15%" prefill saving, and the stability caveat (accessed 2026-12-03).
- [Cache Engineering for Agents](https://arxiv.org/pdf/2610.28577) — Fu, Wang, Min, Ren, Li, Liu, Mu, Zhang, Wang, arXiv:2610.28577, October 2026 — the contrast source: why modifying a trajectory prefix invalidates subsequent cached states, and the "history dependence" framing that makes prefix matching an incorrect cache key (accessed 2026-12-03).
- [AKV — code for *Cache Engineering for Agents*](https://github.com/thu-nics/AKV) — Tsinghua NICS group, October 2026 — the implementation accompanying the second paper, listed for the reader who wants the cache-operation formalism in code (accessed 2026-12-03).

## Next on this track
Fresh lessons sit outside the ladder; next on AI / ML foundations: **Activation functions and initialisation** (rung 15 of 38, Intermediate).
