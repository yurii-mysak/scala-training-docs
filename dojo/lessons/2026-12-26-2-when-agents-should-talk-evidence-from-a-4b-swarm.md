---
id: 2026-12-26-2
date: 2026-12-26
day: 65
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: 'When agents should talk: evidence from a 4B swarm'
est_min: 22
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-26T06:59:57Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
  - title: 'Swarms, Solos, Messageboards, and Artifactory: When does it help to let a swarm talk?'
    url: https://huggingface.co/blog/training-swarms-part-2
  - title: 'Swarms, Flocks, Gangs: How to build, train, and evaluate multi-agent systems'
    url: https://huggingface.co/blog/training-swarms
  - title: 'Recursive Collective Intelligence: Emergence on an Equal-Budget Ladder in Multi-Agent LLM Systems'
    url: https://huggingface.co/papers/2611.32606
  - title: 'SmolSwarm: learning to collaborate through self-distillation'
    url: https://huggingface.co/blog/smolswarm
---
# When agents should talk: evidence from a 4B swarm

> Fresh · AI / ML foundations · Intermediate · ~22 min · from today's feeds

## Why this matters
Ben Burtenshaw and Kashif Rasul published part 2 of their Hugging Face series on agent swarms on 2026-12-11, and it answers a question you will hit the moment you put more than one agent behind a product: at a fixed token budget, is it better to let agents talk, or to run them independently and take the majority answer? Their answer is conditional — talking pays when the agents hold *different* facts, and costs when they already hold the same ones.
That is the same question as today's core lesson on aggregates, one level up: an aggregate decides what state lives inside one consistency boundary and what is referenced from outside by id, and a swarm decides what evidence lives inside one agent's context and what crosses to the others. Shared state buys agreement and costs coordination in both cases; the swarm paper just puts numbers on the trade.

## Primer
A few terms the post assumes. An **LLM agent** here is one model instance with its own context window — its own prompt, its own retrieved documents, its own chain of reasoning — that emits one answer. Because sampling is stochastic, the same model asked the same question twice can answer differently, which is what makes running several copies interesting at all.

A **generation budget** is the total number of tokens you are willing to spend on one question. It is the unit of fairness in every comparison below: one agent thinking for 4,000 tokens and four agents thinking for 1,000 tokens each cost the same, so comparing them is meaningful; comparing one agent at 1,000 tokens with four at 1,000 each is not.

**Majority voting** (also called self-consistency) runs *n* independent agents and returns the answer most of them gave. **pass@n** is a weaker, more generous measure: it counts the question as solved if *any* of the *n* agents was right, which needs an oracle to pick the winner. Beating pass@n at equal budget is therefore a strong claim, and it is the bar the post uses.

A **message board** (or blackboard) is a shared text buffer every agent can write to and read from before committing to an answer. What agents are allowed to put on it matters: *facts only* ("the deadline is March 3") versus *debate* ("I think the answer is B because…").

Finally, **percentage points**. Going from 30% to 46.7% is a gain of 16.7 *percentage points*, not 16.7 percent. A **paired 95% interval** means the two methods were run on the same questions and the per-question differences were resampled; if the interval excludes zero, the gap is unlikely to be luck.

## The idea
The post frames the whole question as a two-dimensional sketch: accuracy on one axis, wall-clock latency on the other.

> "In this sketch, the team moves up by sharing useful clues and left by doing work in parallel."
> — Ben Burtenshaw and Kashif Rasul, *Swarms, Solos, Messageboards, and Artifactory: When does it help to let a swarm talk?*, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2

```mermaid
flowchart TD
  S["Serial solo: one agent, full budget, slowest"]
  P["Independent vote: four agents in parallel, faster"]
  T["Communicating team: parallel, plus a shared board"]
  U["Solo given every fact up front: accurate, still slow"]
  S -- "split the budget: move LEFT, faster" --> P
  P -- "share useful clues: move UP, more accurate" --> T
  S -- "share useful clues: move UP, more accurate" --> U
```
*Figure 1: the two moves a multi-agent system can make — parallelism buys latency, communication buys accuracy. Adapted from Burtenshaw & Rasul, "Swarms, Solos, Messageboards, and Artifactory", https://huggingface.co/blog/training-swarms-part-2*

### The mechanism: a board turns private evidence into common evidence
Take a question answerable only by someone holding three particular facts, and four agents each handed a different incomplete slice of the evidence. Independently, each answers from what it has. With a board, each agent first writes the facts it holds, re-reads the board, and only then answers. The union of four partial slices is usually complete.

```mermaid
flowchart TD
  Q["Question: needs facts 1, 2 and 4"] --> A1["Agent 1 holds 0,1,3,4,5"]
  Q --> A2["Agent 2 holds 0,2,3,4,5"]
  Q --> A3["Agent 3 holds 0,2,3,4,5"]
  Q --> A4["Agent 4 holds 0,1,2,4,5"]
  A1 --> B["Board: facts only, no opinions"]
  A2 --> B
  A3 --> B
  A4 --> B
  B --> R["Re-read: union is 0,1,2,3,4,5 — complete"]
  R --> V["Majority vote over four informed answers"]
```
*Figure 2: the facts-only message board. Each agent publishes evidence, then answers from the union. Source: mechanism drawn from the protocol described in Burtenshaw & Rasul, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2*

Why does voting fail here, when one agent in the group was right? Because a gap in the evidence is not random noise: two agents missing the *same* fact are pulled towards the *same* wrong answer, so the error correlates and the vote amplifies it.

```scala
// file: Lab.scala
@main def decoys(): Unit =
  val needed = Set(1, 2, 4)
  val held = Vector(Set(0,1,3,4,5), Set(0,2,3,4,5), Set(0,2,3,4,5), Set(0,1,2,4,5))
  def answer(facts: Set[Int]): String =
    val missing = needed.diff(facts)
    if missing.isEmpty then "RIGHT" else s"decoy-${missing.min}"
  val votes = held.map(answer)
  println(votes.mkString(" "))
  println("majority: " + votes.groupBy(identity).maxBy(_._2.size)._1)
  println("pooled:   " + answer(held.reduce(_ union _)))
```

```text
decoy-2 decoy-1 decoy-1 RIGHT
majority: decoy-1
pooled:   RIGHT
```

Agent 4 had everything it needed and said so, and was outvoted two-to-one by agents 2 and 3, which shared a gap and therefore shared a mistake. Pooling the evidence first makes the same four agents answer correctly. The post puts the point bluntly:

> "Several agents voting for the same decoy make a surprisingly easy opponent."
> — Ben Burtenshaw and Kashif Rasul, *Swarms, Solos, Messageboards, and Artifactory: When does it help to let a swarm talk?*, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2

### What agents send matters more than whether they talk
The post builds on He et al., *Recursive Collective Intelligence: Emergence on an Equal-Budget Ladder in Multi-Agent LLM Systems* (https://huggingface.co/papers/2611.32606), which compared communication protocols on a benchmark called HiddenBench with 9B models. The spread is the headline. An unstructured blackboard did worse than not talking at all — "Across those decisions, the ordinary blackboard, where agents send messages, scored **36.9%**" (Burtenshaw & Rasul, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2) — while a protocol in which agents forward only *facts* scored 95.9%, about 31 percentage points above independent pass@n, shared context plus forwarding reached 97.2%, and a single agent simply given all the information scored 94.2% (all four figures from Burtenshaw & Rasul, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2).

![HiddenBench accuracy by communication protocol](assets/2026-12-26-2-chart-2.png)

*Figure 3: the same four numbers as a bar chart — free-form messaging is far worse than forwarding facts, and forwarding facts roughly matches handing one agent everything. Adapted from Burtenshaw & Rasul, "Swarms, Solos, Messageboards, and Artifactory", https://huggingface.co/blog/training-swarms-part-2*

Read that chart twice. Fact forwarding at 95.9% barely beats the full-information single agent at 94.2%, which tells you what communication is *for*: reconstructing a complete context out of partial ones, not making the model smarter. Once the context is complete, there is nothing left to buy.

### The laptop experiment
The authors then reproduced the effect small: one 4-bit Qwen3-4B-Instruct-2507 model on 60 held-out HiddenBench questions, comparing a serial solo agent, an independent vote over four agents, and a communicating team of four with a board. With split evidence, "the visible board beat the vote by 10 questions at the larger cap", which is "a gain of 16.7 percentage points, with a paired 95% interval from +3.3 to +30.0" (Burtenshaw & Rasul, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2). With shared evidence — every agent already holding every fact — the team still won: "Yet the team solved 29 questions at either cap, 11 more than the independent vote", an 18.3-point gain with a paired 95% interval from +6.7 to +30.0 (same source).

The control is the part worth copying into your own evaluation habits. The authors ran the team again with the board hidden: agents still wrote to it, and paid the tokens, but could not read it.

> "Hiding the board reduced the score from 29 to 17."
> — Ben Burtenshaw and Kashif Rasul, *Swarms, Solos, Messageboards, and Artifactory: When does it help to let a swarm talk?*, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2

Seventeen is *below* the independent vote's eighteen. Writing to a board is not free — it consumes part of the fixed budget — so the gain measured earlier belongs to reading, not to the ritual of exchanging messages. A tiny simulation shows the shape of that cost: same luck for four agents, a higher per-agent failure rate because tokens went to the board instead of to reasoning.

```scala
// file: Lab.scala
@main def cost(): Unit =
  val luck = Vector(0.22, 0.07, 0.31, 0.26)
  def correct(slip: Double) = luck.count(_ >= slip)
  println(s"no board,  slip 0.20 -> ${correct(0.20)}/4 agents right")
  println(s"with board, slip 0.28 -> ${correct(0.28)}/4 agents right")
```

```text
no board,  slip 0.20 -> 3/4 agents right
with board, slip 0.28 -> 1/4 agents right
```

An eight-point rise in each agent's failure rate flips the majority from 3-of-4 to 1-of-4 on this draw. That is the bill the board has to cover out of the facts it delivers; if it delivers none, you are strictly worse off.

### Latency, and what the authors do not claim
Accuracy is not the only axis. On a preliminary Avalon-M1 run over AIME 2026, both a single agent with extended thinking and an organisation of agents reached 96.7%, but the organisation got there in about ten minutes against roughly 32 minutes for the serial solo, while an ordinary solo run finished in about five minutes with a lower score (Burtenshaw & Rasul, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2). As the post says:

> "Accuracy is only half the decision if you’re waiting for an answer."
> — Ben Burtenshaw and Kashif Rasul, *Swarms, Solos, Messageboards, and Artifactory: When does it help to let a swarm talk?*, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2

Four limitations the authors state. First, accuracy is bought with tokens: fact forwarding reached its score "while spending the equivalent of 6.2 independent attempts", against 8.6 for the ordinary board (Burtenshaw & Rasul, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2) — and the ordinary board still lost to the vote. Second, debate-style exchange is the failure mode, not communication as such. Third, the latency figures are not production measurements — "General Reasoning estimates latency by replaying the run, accounting for tokens and tool time" — so queueing and context-window overhead are not in the number. Fourth, training on team traces is a plan, not a result: "Next, we’d test whether training on successful team conversations improves coordination on new tasks" (Burtenshaw & Rasul, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2). The related Hugging Face post *SmolSwarm* (2026-12-17, https://huggingface.co/blog/smolswarm) calls that direction "a simple, open recipe for training agents to collaborate via a message board".

## Lab
**The question this lab answers:** at a fixed budget, when does pooling evidence on a board beat four agents voting independently — and is the gain from *writing* to the board or from *reading* it?

The simulation strips the question to its skeleton. Each of 60 questions needs 3 particular facts out of a pool of 6. Four agents answer. An agent that holds all three needed facts answers correctly unless it *slips*; an agent missing a fact is pulled to a decoy named after the lowest fact it is missing, so agents with the same gap give the same wrong answer. The budget is fixed, so the slip rate differs by strategy: a serial solo agent has four times the tokens (slip 0.05), each of four voters has a quarter (slip 0.20), and any agent that also has to write to a board pays for it (slip 0.28). The same random "luck" draw is reused across all four strategies, so differences come from the protocol, not the dice.

### Step 1 — the program

```scala
// file: Lab.scala
import scala.util.Random

/** One question: the facts an answer needs, and what each agent was handed. */
final case class Question(id: Int, needed: Set[Int], held: Vector[Set[Int]])

@main def lab(): Unit =
  val nQ = 60
  val nAgents = 4
  val pool = (0 until 6).toSet

  // Slip = a fully informed agent still reasons its way to a wrong answer.
  // Budget is fixed: one solo agent gets 4x the tokens, so it slips least;
  // four voters get a quarter each; writing a board costs tokens on top.
  val slipSolo = 0.05
  val slipVote = 0.20
  val slipBoard = 0.28

  val rng = Random(20261226)
  val luck = Vector.fill(nQ, nAgents)(rng.nextDouble())

  // --- build the two evidence regimes over the SAME questions -------------
  val qRng = Random(777)
  val neededs = Vector.fill(nQ)(qRng.shuffle(pool.toVector).take(3).toSet)

  def build(split: Boolean): Vector[Question] =
    val r = Random(778)
    (0 until nQ).toVector.map { q =>
      val needed = neededs(q)
      val held =
        if split then // each agent is handed 5 of the 6 facts: a different gap each
          Vector.fill(nAgents)(pool - r.shuffle(pool.toVector).head)
        else Vector.fill(nAgents)(pool)
      Question(q, needed, held)
    }

  // --- how one agent answers ---------------------------------------------
  // 1 = the right answer. 100 + lowest missing fact = the shared decoy that a
  // gap in the evidence pulls every agent with that gap towards.
  // 200 + id = an idiosyncratic slip by an agent that had all the facts.
  def answer(needed: Set[Int], facts: Set[Int], id: Int, u: Double, slip: Double): Int =
    val missing = needed.diff(facts)
    if missing.nonEmpty then 100 + missing.min
    else if u < slip then 200 + id
    else 1

  def majority(votes: Vector[Int]): Int =
    votes.groupBy(identity).view.mapValues(_.size).toVector
      .sortBy((v, n) => (-n, votes.indexOf(v))).head._1

  // --- the four strategies, all on the same questions and the same luck ----
  def solo(q: Question) = answer(q.needed, q.held(0), 0, luck(q.id)(0), slipSolo)

  def vote(q: Question) =
    majority((0 until nAgents).toVector.map(a =>
      answer(q.needed, q.held(a), a, luck(q.id)(a), slipVote)))

  def board(q: Question) =
    val pooled = q.held.reduce(_ union _)
    majority((0 until nAgents).toVector.map(a =>
      answer(q.needed, pooled, a, luck(q.id)(a), slipBoard)))

  def hidden(q: Question) = // writes to the board, cannot read it: pays, gains nothing
    majority((0 until nAgents).toVector.map(a =>
      answer(q.needed, q.held(a), a, luck(q.id)(a), slipBoard)))

  val strategies = Vector[(String, Question => Int)](
    "solo" -> solo, "vote" -> vote, "board" -> board, "hidden" -> hidden)

  for (label, split) <- Vector("SPLIT evidence" -> true, "SHARED evidence" -> false) do
    val qs = build(split)
    println(s"=== $label " + "=" * 40)
    println(f"${"q"}%2s ${"needed"}%-9s ${"agent facts"}%-29s " +
      strategies.map((n, _) => f"$n%-7s").mkString)
    for q <- qs.take(6) do
      val cells = strategies.map { (_, f) =>
        val a = f(q); f"${if a == 1 then "ok" else s"x$a"}%-7s"
      }
      println(f"${q.id}%2d ${q.needed.toVector.sorted.mkString(",")}%-9s " +
        f"${q.held.map(_.toVector.sorted.mkString("")).mkString("|")}%-29s " + cells.mkString)
    println(" ... 54 more questions ...")
    val solved = strategies.map((n, f) => n -> qs.count(q => f(q) == 1))
    for (n, k) <- solved do
      println(f"$n%-7s solved $k%2d/$nQ  = ${100.0 * k / nQ}%5.1f%%")
    val m = solved.toMap
    val b = m("board")
    val v = m("vote")
    println(f"board - vote = ${b - v}%+d questions = ${100.0 * (b - v) / nQ}%+.1f points")
    println()
```

### Step 2 — run it

```bash
scala Lab.scala
```

### Step 3 — the real output

```text
=== SPLIT evidence ========================================
 q needed    agent facts                   solo   vote   board  hidden 
 0 1,2,4     01345|02345|02345|01245       x102   x101   ok     x101   
 1 2,3,4     02345|02345|12345|01234       ok     ok     ok     ok     
 2 2,3,5     02345|01345|01345|01234       ok     x102   ok     x102   
 3 1,2,3     01235|01345|01235|02345       ok     ok     ok     ok     
 4 2,4,5     01235|02345|02345|01234       x104   ok     ok     ok     
 5 0,2,5     01235|01235|01235|01234       ok     ok     ok     ok     
 ... 54 more questions ...
solo    solved 28/60  =  46.7%
vote    solved 28/60  =  46.7%
board   solved 54/60  =  90.0%
hidden  solved 24/60  =  40.0%
board - vote = +26 questions = +43.3 points

=== SHARED evidence ========================================
 q needed    agent facts                   solo   vote   board  hidden 
 0 1,2,4     012345|012345|012345|012345   ok     ok     ok     ok     
 1 2,3,4     012345|012345|012345|012345   ok     ok     ok     ok     
 2 2,3,5     012345|012345|012345|012345   ok     ok     ok     ok     
 3 1,2,3     012345|012345|012345|012345   ok     ok     ok     ok     
 4 2,4,5     012345|012345|012345|012345   ok     ok     ok     ok     
 5 0,2,5     012345|012345|012345|012345   ok     ok     ok     ok     
 ... 54 more questions ...
solo    solved 60/60  = 100.0%
vote    solved 58/60  =  96.7%
board   solved 54/60  =  90.0%
hidden  solved 54/60  =  90.0%
board - vote = -4 questions = -6.7 points
```

![Questions solved by strategy under split and shared evidence](assets/2026-12-26-2-chart-1.png)

*Figure 4: the eight totals printed by `scala Lab.scala` above. The board's advantage exists only in the split-evidence regime. Generated from the lab output.*

### Reading the output
**Columns.** `q` is the question index. `needed` lists the three facts an answer requires. `agent facts` shows what each of the four agents was handed, one group of digits per agent, separated by `|`. The last four columns are the verdict of each strategy: `ok` means the strategy produced the right answer; `x1NN` means it produced the shared decoy caused by a missing fact `NN`; `x2NN` would mean an informed agent slipped. Higher `solved` counts are better.

| strategy | SPLIT solved | SHARED solved |
|---|---|---|
| serial solo (4× budget, own facts) | 28 / 60 | 60 / 60 |
| independent vote (4 agents) | 28 / 60 | 58 / 60 |
| visible board (write + read) | 54 / 60 | 54 / 60 |
| hidden board (write only) | 24 / 60 | 54 / 60 |

**Trace question 0 by hand.** It needs facts `{1, 2, 4}`. Agent 1 holds `{0,1,3,4,5}` and is missing `{2}`, so it answers decoy `100 + 2 = 102`. Agent 2 holds `{0,2,3,4,5}` and is missing `{1}` → decoy `101`. Agent 3 holds the same set → also `101`. Agent 4 holds `{0,1,2,4,5}`, misses nothing it needs, and its luck draw is above the slip threshold, so it answers `1`. The tally is `102 ×1, 101 ×2, 1 ×1`, so the majority is `101` — wrong, and the one correct agent is outvoted. The board pools `{0,1,3,4,5} ∪ {0,2,3,4,5} ∪ {0,2,3,4,5} ∪ {0,1,2,4,5} = {0,1,2,3,4,5}`, which covers `{1,2,4}`, so all four agents answer `1` and the board column reads `ok`.

**Verdict (SPLIT block):** the board solved 54 of 60 against 28 for the vote, `54 − 28 = +26` questions, `26 / 60 = +43.3` percentage points. The hidden board scored 24, *below* the 28 of the plain vote, because it paid the board's token cost (slip 0.28 instead of 0.20) and received nothing in return. The gain came from reading.

**Verdict (SHARED block):** with every agent already holding all six facts, the board solved 54 against the vote's 58 — `54 − 58 = −4` questions, `−6.7` points — and the serial solo agent, with four times the tokens concentrated in one place, solved all 60. Pooling identical evidence is pure overhead.

Note the direction and the size. The simulation exaggerates: it reports +43.3 points on split evidence where the real 4B experiment reported a gain of 16.7 percentage points with a paired 95% interval from +3.3 to +30.0 (Burtenshaw & Rasul, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2). The model here makes every missing fact fatal and every gap perfectly correlated; real agents sometimes recover. The sign, not the magnitude, is the transferable part — and the hidden-board control reproduces the paper's finding that writing without reading is worse than not talking.

One place the simulation and the real experiment disagree, and it is worth knowing why. Here the board *loses* under shared evidence (54 against 58); in the 4B experiment the team still won under shared evidence, solving 29 questions against the vote's 18 (Burtenshaw & Rasul, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2). The difference is what "shared evidence" means in each. In this simulation it means the agents' contexts are *identical*, so a board can carry no fact anyone lacks and only adds overhead. In the experiment the agents shared the evidence but not their reading of it, so a board can still pay off by surfacing something the others had but overlooked — which is the second half of what the authors claim for it:

> "Sharing can bring in a missing fact or bring an overlooked clue back into focus."
> — Ben Burtenshaw and Kashif Rasul, *Swarms, Solos, Messageboards, and Artifactory: When does it help to let a swarm talk?*, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2

So read the lab's shared-evidence column as the stricter case: identical *attention*, not merely identical access. A board earns its tokens whenever the agents differ in what they know **or** in what they have noticed; it is overhead only when they differ in neither.

### Cause → consequence
1. **Cause:** each agent's context holds only part of the evidence a question needs.
2. **Mechanism:** a missing fact is a *systematic* error, not noise — every agent with the same gap lands on the same wrong answer, so independent votes reinforce it instead of cancelling it.
3. **Consequence:** majority voting, whose entire value rests on errors being uncorrelated, stops working exactly when it is most needed, while pooling facts restores a complete context for everybody at once.
4. **In practice:** before you add a message bus between agents, ask whether their contexts actually differ. If they are all reading the same retrieval results, spend the budget on one longer-thinking agent (60/60 above) rather than on a board (54/60). If they are genuinely partitioned — different tools, different tenants, different documents — route *facts* between them, not opinions, and always run the hidden-board control so you can tell which half of the protocol is earning its tokens.

## Self-check
1. Four agents vote independently and three of them give the same wrong answer. What does this tell you about the source of their error, and why does it break majority voting? <details><summary>Answer</summary>Independent sampling noise would scatter three agents across three different wrong answers. Agreement on one wrong answer means a *shared* cause — typically the same missing fact or the same misleading document in all three contexts. Majority voting assumes errors are independent so they cancel; correlated errors are amplified instead, which is why the lab's question 0 goes to decoy 101 with two votes even though agent 4 had the right answer. The post's phrasing: "Several agents voting for the same decoy make a surprisingly easy opponent."</details>
2. The team scored 29 with a visible board and 17 with the board hidden, while the independent vote scored 18. Why is the hidden-board run the most informative number of the three? <details><summary>Answer</summary>It isolates the two halves of the protocol. Hidden-board agents pay exactly the same token cost for composing messages but gain none of the information, so the 29 → 17 drop (Burtenshaw & Rasul, 2026-12-11, https://huggingface.co/blog/training-swarms-part-2) attributes the whole gain to *reading* the board. It also shows that writing is not free: 17 is below the 18 of agents that never talked, so a board that delivers no useful fact leaves you worse off than silence.</details>
3. Your four retrieval agents all query the same vector index with the same query and get the same top-k chunks. Should you add a shared message board? <details><summary>Answer</summary>No. Their contexts are identical, so a board can add no fact that any of them is missing — the shared-evidence case. In the lab that regime gave the board 54/60 against 58/60 for the plain vote and 60/60 for one agent with the concentrated budget. Spend the tokens on a single longer-thinking agent, or on diversifying the retrieval (different queries, different tools, different sources) so that the agents hold different evidence and a board would have something to carry.</details>

## Sources
- [Swarms, Solos, Messageboards, and Artifactory: When does it help to let a swarm talk?](https://huggingface.co/blog/training-swarms-part-2) — Ben Burtenshaw and Kashif Rasul, Hugging Face, 2026-12-11 — the primary source: the split/shared evidence comparison, the 4B laptop experiment, the hidden-board control, the HiddenBench protocol figures and the latency discussion; accessed 2026-12-26.
- [Swarms, Flocks, Gangs: How to build, train, and evaluate multi-agent systems](https://huggingface.co/blog/training-swarms) — Ben Burtenshaw and Kashif Rasul, Hugging Face, 2026-11-26 — part 1 of the series, which sets up the vocabulary of swarms, solos and equal-budget comparison; accessed 2026-12-26.
- [Recursive Collective Intelligence: Emergence on an Equal-Budget Ladder in Multi-Agent LLM Systems](https://huggingface.co/papers/2611.32606) — He, Cai, Wu, Zheng, Jiang, Li, Ma, Fei-Fei, Guibas, Wetzstein, Choi and Hong, 2026-11-24 — the prior work behind HiddenBench and the debate / blackboard / shared-context / fact-forwarding protocols; accessed 2026-12-26.
- [SmolSwarm: learning to collaborate through self-distillation](https://huggingface.co/blog/smolswarm) — Loubna Ben Allal, Lewis Tunstall, Edward Beeching, Carlos Miguel Patiño, Amine Dirhoussi and Leandro von Werra, Hugging Face, 2026-12-17 — the training-on-team-traces direction the post names as future work; accessed 2026-12-26.

## Next on this track
Fresh lessons sit outside the ladder; next on AI / ML foundations: **Embeddings and representation learning** (rung 20 of 38, Intermediate).
