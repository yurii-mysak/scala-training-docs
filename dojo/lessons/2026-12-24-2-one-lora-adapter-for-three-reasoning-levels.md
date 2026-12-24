---
id: 2026-12-24-2
date: 2026-12-24
day: 63
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: One LoRA adapter for three reasoning levels
est_min: 20
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-24T07:00:19Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
- title: 'The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic coding
    at every reasoning level'
  url: https://huggingface.co/blog/qwen4-harness-adapters
- title: Hugging Face blog index
  url: https://huggingface.co/blog
---
# One LoRA adapter for three reasoning levels

> Fresh · AI / ML foundations · Intermediate · ~20 min · from today's feeds

## Why this matters
Hugging Face published "The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic coding at every reasoning level" on 18 December 2026 (Younes B, with ben burtenshaw, Nathan Habib, Lysandre, Joel Niklaus and Lewis Tunstall), releasing `Qwen4-35B-A3B-pi-adapted`: one small set of trained weights that works at all three reasoning-effort settings of a coding agent instead of one adapter per setting.
The result you care about as a buyer of agent tokens: at `high` effort the adapter spends 21% fewer output tokens per solved attempt than the base model at `low`, while both land on the same 69.3% solve rate on SWE-bench Pro Hard (Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026) — same answers, smaller bill, and the honesty about what it cost is the interesting part.
It is also a working preview of your next rung on this track, **ai-ml-19 "Transfer learning and data augmentation"** (Intermediate): a frozen pretrained model, a tiny trainable delta, and a training signal shaped so the delta transfers across three operating conditions rather than overfitting to one.

## Primer
A neural network is a stack of weight matrices: a forward pass multiplies the input by matrix after matrix with a nonlinearity between them, and **training** nudges every number in them by gradient descent until the loss drops. **Fine-tuning** is the same, started from an already-trained model: for a 35-billion-parameter model, gradients and optimiser state for 35 billion numbers — expensive, and a whole new 35B model per task.

**LoRA** (low-rank adaptation) avoids that: freeze the original matrix `W` and add a trainable correction of the same shape, the product of two thin matrices, `W + B·A`, with `A` of shape `r × k`, `B` of `d × r`, and `r` far smaller than `d` or `k`. Only `A` and `B` get gradients — a few million numbers, not billions — and the result ships as a small file loaded beside the frozen base model: the "adapter" of the title, here `Qwen4-35B-A3B-pi-adapted` (Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026).

**RL from rollouts** is how it is trained: the agent runs a real task to completion in a sandbox, a verifier says solved or not, and that is the reward. **GRPO** (Group Relative Policy Optimisation) generates a *group* of attempts at the same task and uses the group's own mean as the baseline — an attempt above the mean gets a positive advantage and its tokens are pushed up in probability, one below is pushed down. No value network, no absolute scale, only "better than its siblings"; this adapter is trained that way, three groups per step (Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026).

Frozen base, tiny trainable delta, reward from rollouts: that is also your next rung here, **ai-ml-19, "Transfer learning and data augmentation"**, which this item previews.

## The idea

### What was released, and the claim
The post opens with its own summary of the goal:

> "Think like `high`, spend like `low`."
>
> — Hugging Face, *The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic coding at every reasoning level*, 18 December 2026, https://huggingface.co/blog/qwen4-harness-adapters

Three terms you need. A **harness** is everything wrapped around the model in an agent product — the system prompt, the tool schemas, the loop that feeds tool results back in; here it is the Pi coding agent. A **reasoning-effort level** (`low`, `high`, `xhigh`) is a setting of that harness that tells the model how much thinking to spend before acting. A **harness adapter** is a LoRA trained with RL inside one specific harness. Previously each effort level needed its own adapter; the claim here is one adapter for all three, with this headline number:

> "our Qwen4-35B-A3B harness adapter at `high` reasoning effort uses 21% fewer output tokens per solved attempt … than the base model at `low`."
>
> — Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026, https://huggingface.co/blog/qwen4-harness-adapters

Both sides of that comparison reach a 69.3% solve rate (avg@3) on SWE-bench Pro Hard (Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026).

### The training step: three groups, one update
The mechanism is a small change to a normal GRPO step:

> "During a GRPO step, the model runs the same task at `low`, `high` and `xhigh`."
>
> — Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026, https://huggingface.co/blog/qwen4-harness-adapters

Each effort level gets its own group of rollouts, advantages are computed *within* that group, and then:

> "As Figure 3 shows, we compare rollouts within each group and average the three losses for a single update."
>
> — Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026, https://huggingface.co/blog/qwen4-harness-adapters

Equal weights, so no effort level dominates the gradient. ("Figure 3" in that sentence is the post's own diagram, not this lesson's figures.)

```mermaid
flowchart TD
  T["one training task"] --> L["rollouts at low effort"]
  T --> H["rollouts at high effort"]
  T --> X["rollouts at xhigh effort"]
  L --> LR["reward: solved, minus length penalty capped at 8k"]
  H --> HR["reward: solved, minus length penalty capped at 16k"]
  X --> XR["reward: solved, minus length penalty capped at 32k"]
  LR --> LA["advantages computed inside the low group only"]
  HR --> HA["advantages computed inside the high group only"]
  XR --> XA["advantages computed inside the xhigh group only"]
  LA --> U["three losses averaged equally into one update"]
  HA --> U
  XA --> U
  U --> W["one LoRA adapter; base weights stay frozen"]
```

*Figure 1: one task, three effort groups, one gradient step on one adapter. Source: mechanism as described in Hugging Face, The finest Qwen4 harness adapters, 18 December 2026, https://huggingface.co/blog/qwen4-harness-adapters.*

### The length penalty is per-level, and that is the whole trick
A single brevity rule would be wrong here: 10,000 tokens is bloated at `low` and frugal at `xhigh`. So the penalty is scaled per level:

> "The length penalty grows linearly from the first token and reaches its cap at 8k, 16k and 32k tokens …"
>
> — Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026, https://huggingface.co/blog/qwen4-harness-adapters

Written out, `penalty = min(tokens / cap, 1)`:

```scala
def penalty(tokens: Int, cap: Int): Double = math.min(tokens.toDouble / cap, 1.0)
for t <- Seq(0, 4000, 8000, 16000, 24000, 32000, 40000) do
  val ps = Seq(8000, 16000, 32000).map(cap => penalty(t, cap))
  println(f"$t%6d   ${ps(0)}%7.4f  ${ps(1)}%9.4f  ${ps(2)}%10.4f")
```

```text
     0    0.0000     0.0000      0.0000
  4000    0.5000     0.2500      0.1250
  8000    1.0000     0.5000      0.2500
 16000    1.0000     1.0000      0.5000
 24000    1.0000     1.0000      0.7500
 32000    1.0000     1.0000      1.0000
 40000    1.0000     1.0000      1.0000
```

At 8,000 tokens a `low` rollout has already paid the full penalty while an `xhigh` rollout has paid a quarter of it — the same absolute length is judged against three different yardsticks. Past its cap the penalty is pinned at 1.0, so further tokens are free: brevity can never make a long success score below a short failure.

![Length penalty against rollout length for the three caps](assets/2026-12-24-2-chart-1.png)

*Figure 2: the penalty ramp at the three caps — linear from the first token, flat after the cap. Generated from the lab output (Step 1).*

### Why the advantage is group-relative
Inside a group, GRPO subtracts the group mean and divides by the group standard deviation. Take the four `low` rollouts from the lab, after the penalty has been applied to the solved/not-solved reward:

```scala
val rewards = Seq(0.9250, 0.7750, -0.3000, -0.3000)
val m = rewards.sum / rewards.size
val s = math.sqrt(rewards.map(r => (r - m) * (r - m)).sum / rewards.size)
for r <- rewards do println(f"reward ${r}%+.4f  advantage ${(r - m) / (s + 1e-8)}%+.4f")
```

```text
reward +0.9250  advantage +1.1257
reward +0.7750  advantage +0.8659
reward -0.3000  advantage -0.9958
reward -0.3000  advantage -0.9958
```

Two rollouts solved the task, and the shorter one (2,000 tokens, reward +0.9250) gets an advantage of +1.1257 against +0.8659 for the 6,000-token one. Both are pushed up; the short one is pushed harder. That is the entire learning signal for brevity — not a rule, a ranking. Because the normalisation is per group, an `xhigh` rollout with a *higher* raw reward (+0.9250) can get a *smaller* advantage (+0.7463) than a `low` rollout at +0.7750 → +0.8659: each level improves against its own peers only.

The post also tested variants of this: removing the standard-deviation normalisation (the Dr. GRPO correction), a smaller penalty at `xhigh`, and filtering out tasks the model always solves. "These runs gained a few points at `low` and `high` on SWE-bench Pro but cut output tokens by only 5–7%." (same post).

### What the evidence actually supports
The released checkpoint is step 140. Against the base model, in `low` / `high` / `xhigh` order, it scores −4.5 / +1.4 / +1.6 points on Terminal-Bench 2.1 and −1.0 / 0.0 / 0.0 on SWE-bench Pro Hard, a mean of −0.4 points across the six comparisons, with output tokens down 19% (Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026).

![Published change in avg@3 accuracy per effort level, step 140 versus the base model](assets/2026-12-24-2-chart-2.png)

*Figure 3: the six published accuracy comparisons for the released checkpoint. Adapted from Hugging Face, The finest Qwen4 harness adapters, 18 December 2026, https://huggingface.co/blog/qwen4-harness-adapters; values printed by the lab in Step 4.*

Read the error bars before the point estimates:

> "The 95% bootstrap interval for the difference in accuracy included zero in all six comparisons."
>
> — Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026, https://huggingface.co/blog/qwen4-harness-adapters

So the correct reading is "accuracy unchanged within measurement error, tokens down 19%", not "+1.6 points at `xhigh`". The post says the same of its worst number: "The largest drop was on Terminal-Bench 2.1 at low effort (−4.5 points, 95% interval from −10.7 to +1.9)." (same post). Two caveats follow: on Terminal-Bench both models looked up published solutions on a few tasks, and removing those changed results by less than one point; and the training curves were no help — "In our case, the training curves alone couldn't tell us whether the model was still solving the same tasks." (same post) — so every conclusion came from end-to-end benchmark runs.

### The price: accuracy and length are one dial
The checkpoint choice makes the trade-off concrete.

> "At step 120, the model used 28% fewer output tokens per solved attempt … but its average score fell by 12.8 points."
>
> — Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026, https://huggingface.co/blog/qwen4-harness-adapters

Nine more percentage points of token saving cost 12.4 points of average score, so step 140 shipped instead. And generally, "The runs that did best on accuracy saved the fewest tokens." (same post). At `xhigh` every run stayed within about 4 points of the base model, which is the level where the token cap is loosest and the pressure weakest.

```mermaid
flowchart TD
  P["more length pressure during training"] --> S["rollouts get shorter"]
  S --> C["cheaper: fewer output tokens per solved attempt"]
  S --> R["risk: the model stops before the task is solved"]
  C --> K1["step 120: tokens -28%"]
  R --> K1
  K1 --> D["average score -12.8 points: not released"]
  C --> K2["step 140: tokens -19%"]
  R --> K2
  K2 --> E["average score -0.4 points: released"]
```

*Figure 4: the same dial produces both the saving and the damage; the release decision is a point on it. Source: checkpoint figures from Hugging Face, The finest Qwen4 harness adapters, 18 December 2026, https://huggingface.co/blog/qwen4-harness-adapters.*

## Lab
**The question:** where do 21% and 19% come from, and what in the training step makes a short correct rollout beat a long correct one?

Scala 3, standard library only. The published figures are labelled as the post's; the synthetic rollouts, the penalty weight and the per-attempt token volume are my assumptions, written into the code so you can change them.

### Step 1 — the program

```scala
// file: Lab.scala

// The length penalty: grows linearly from the first token, flat once it reaches the cap.
def penalty(tokens: Int, cap: Int): Double = math.min(tokens.toDouble / cap, 1.0)

case class Rollout(tokens: Int, solved: Boolean)

def mean(xs: Seq[Double]): Double = xs.sum / xs.size
def std(xs: Seq[Double]): Double =
  val m = mean(xs)
  math.sqrt(mean(xs.map(x => (x - m) * (x - m))))

@main def lab(): Unit =
  val caps = Seq("low" -> 8000, "high" -> 16000, "xhigh" -> 32000)
  val lambda = 0.30 // ASSUMPTION (mine): the post gives the ramp and the caps, not the weight

  println("== Step 1: the length penalty, min(tokens/cap, 1), caps 8k / 16k / 32k ==")
  println("tokens    low(8k)  high(16k)  xhigh(32k)")
  for t <- Seq(0, 4000, 8000, 16000, 24000, 32000, 40000) do
    val ps = caps.map((_, cap) => penalty(t, cap))
    println(f"$t%6d   ${ps(0)}%7.4f  ${ps(1)}%9.4f  ${ps(2)}%10.4f")
  println(f"slope per 1k tokens: low ${1000.0 / 8000}%.4f  high ${1000.0 / 16000}%.4f  xhigh ${1000.0 / 32000}%.4f")

  println("\n== Step 2: one GRPO step = three groups, advantages inside each group ==")
  val groups = Map(
    "low"   -> Seq(Rollout(2000, true), Rollout(6000, true), Rollout(8000, false), Rollout(12000, false)),
    "high"  -> Seq(Rollout(5000, true), Rollout(9000, true), Rollout(16000, true), Rollout(20000, false)),
    "xhigh" -> Seq(Rollout(8000, true), Rollout(14000, true), Rollout(30000, true), Rollout(36000, false)))
  val advByEffort = scala.collection.mutable.LinkedHashMap.empty[String, Seq[Double]]
  val rewByEffort = scala.collection.mutable.LinkedHashMap.empty[String, Seq[Double]]
  for (effort, cap) <- caps do
    val rs = groups(effort)
    val rewards = rs.map(r => (if r.solved then 1.0 else 0.0) - lambda * penalty(r.tokens, cap))
    val m = mean(rewards)
    val s = std(rewards)
    val adv = rewards.map(r => (r - m) / (s + 1e-8))
    val advDr = rewards.map(r => r - m)
    advByEffort(effort) = adv
    rewByEffort(effort) = rewards
    println(f"-- $effort%-5s (cap ${cap}%5d)  group mean=${m}%+.4f  std=${s}%.4f")
    println("   tokens  solved  penalty   reward   advantage  Dr.GRPO adv")
    for (r, i) <- rs.zipWithIndex do
      println(f"   ${r.tokens}%6d  ${r.solved}%6s  ${penalty(r.tokens, cap)}%7.4f  ${rewards(i)}%+7.4f  ${adv(i)}%+10.4f  ${advDr(i)}%+11.4f")

  println("   cross-group: the SAME reward is worth different advantages in different groups")
  println(f"   low   rollout of  6000 tokens: reward ${rewByEffort("low")(1)}%+.4f -> advantage ${advByEffort("low")(1)}%+.4f")
  println(f"   xhigh rollout of  8000 tokens: reward ${rewByEffort("xhigh")(0)}%+.4f -> advantage ${advByEffort("xhigh")(0)}%+.4f")

  println("\n== Step 3: the three per-effort losses are averaged into one update ==")
  println("effort  logp stand-in = -tokens/10000   group loss = -mean(adv * logp)")
  val losses =
    for (effort, cap) <- caps yield
      val rs = groups(effort)
      val logp = rs.map(r => -r.tokens / 10000.0)
      val adv = advByEffort(effort)
      val loss = -mean(adv.zip(logp).map((a, l) => a * l))
      println(f"$effort%-6s  ${logp.map(x => f"$x%.2f").mkString(", ")}%-28s  ${loss}%+.5f")
      loss
  println(f"combined update = (${losses.map(l => f"$l%+.5f").mkString(" + ")}) / 3 = ${mean(losses)}%+.5f")

  println("\n== Step 4: released checkpoint, step 140: published change vs the base model ==")
  println("benchmark                low    high   xhigh")
  val tb = Seq(-4.5, 1.4, 1.6)
  val swe = Seq(-1.0, 0.0, 0.0)
  println(f"Terminal-Bench 2.1    ${tb(0)}%+6.1f ${tb(1)}%+6.1f ${tb(2)}%+7.1f")
  println(f"SWE-bench Pro Hard    ${swe(0)}%+6.1f ${swe(1)}%+6.1f ${swe(2)}%+7.1f")
  val all = tb ++ swe
  println(f"sum of the six changes = ${all.sum}%+.1f   mean = ${all.sum / 6}%+.4f -> ${all.sum / 6}%+.1f points")
  println("published output-token change: -19%; 95% bootstrap interval for accuracy included zero in all six")

  println("\n== Step 5: tokens per solved attempt, and the step-120 / step-140 trade-off ==")
  val solve = 0.693              // published: both reach 69.3% avg@3 on SWE-bench Pro Hard
  val baseLowPerAttempt = 100000.0  // ASSUMPTION (mine): a round number to make the ratio visible
  val adaptHighPerAttempt = baseLowPerAttempt * 0.79
  println(f"base  @low : ${baseLowPerAttempt}%9.0f out-tokens/attempt / ${solve}%.3f solved = ${baseLowPerAttempt / solve}%9.0f per solved attempt")
  println(f"adapt @high: ${adaptHighPerAttempt}%9.0f out-tokens/attempt / ${solve}%.3f solved = ${adaptHighPerAttempt / solve}%9.0f per solved attempt")
  println(f"ratio ${adaptHighPerAttempt / baseLowPerAttempt}%.4f -> ${(1 - adaptHighPerAttempt / baseLowPerAttempt) * 100}%.0f%% fewer output tokens per solved attempt")
  println("checkpoint   accuracy change   token change   tokens per 1 point of accuracy given up")
  for (name, acc, tok) <- Seq(("base", 0.0, 0.0), ("step 120", -12.8, -28.0), ("step 140", -0.4, -19.0)) do
    val perPoint = if acc == 0.0 then Double.NaN else tok / acc
    println(f"$name%-10s   ${acc}%+8.1f pts    ${tok}%+6.1f%%        ${if acc == 0.0 then "    n/a" else f"$perPoint%7.2f"}%s")
  println(f"step 120 vs step 140: ${28.0 - 19.0}%.0f%% more tokens saved for ${12.8 - 0.4}%.1f more points lost")
  println(f"the other variants cut tokens by only 5-7%%, i.e. ${19.0 / 7.0}%.1fx-${19.0 / 5.0}%.1fx less than the released run")
```

### Step 2 — run it

```bash
scala Lab.scala
```

```text
== Step 1: the length penalty, min(tokens/cap, 1), caps 8k / 16k / 32k ==
tokens    low(8k)  high(16k)  xhigh(32k)
     0    0.0000     0.0000      0.0000
  4000    0.5000     0.2500      0.1250
  8000    1.0000     0.5000      0.2500
 16000    1.0000     1.0000      0.5000
 24000    1.0000     1.0000      0.7500
 32000    1.0000     1.0000      1.0000
 40000    1.0000     1.0000      1.0000
slope per 1k tokens: low 0.1250  high 0.0625  xhigh 0.0313

== Step 2: one GRPO step = three groups, advantages inside each group ==
-- low   (cap  8000)  group mean=+0.2750  std=0.5774
   tokens  solved  penalty   reward   advantage  Dr.GRPO adv
     2000    true   0.2500  +0.9250     +1.1257      +0.6500
     6000    true   0.7500  +0.7750     +0.8659      +0.5000
     8000   false   1.0000  -0.3000     -0.9958      -0.5750
    12000   false   1.0000  -0.3000     -0.9958      -0.5750
-- high  (cap 16000)  group mean=+0.5344  std=0.4873
   tokens  solved  penalty   reward   advantage  Dr.GRPO adv
     5000    true   0.3125  +0.9063     +0.7631      +0.3719
     9000    true   0.5625  +0.8313     +0.6092      +0.2969
    16000    true   1.0000  +0.7000     +0.3398      +0.1656
    20000   false   1.0000  -0.3000     -1.7121      -0.8344
-- xhigh (cap 32000)  group mean=+0.5531  std=0.4983
   tokens  solved  penalty   reward   advantage  Dr.GRPO adv
     8000    true   0.2500  +0.9250     +0.7463      +0.3719
    14000    true   0.4375  +0.8688     +0.6334      +0.3156
    30000    true   0.9375  +0.7188     +0.3324      +0.1656
    36000   false   1.0000  -0.3000     -1.7121      -0.8531
   cross-group: the SAME reward is worth different advantages in different groups
   low   rollout of  6000 tokens: reward +0.7750 -> advantage +0.8659
   xhigh rollout of  8000 tokens: reward +0.9250 -> advantage +0.7463

== Step 3: the three per-effort losses are averaged into one update ==
effort  logp stand-in = -tokens/10000   group loss = -mean(adv * logp)
low     -0.20, -0.60, -0.80, -1.20    -0.31172
high    -0.50, -0.90, -1.60, -2.00    -0.48765
xhigh   -0.80, -1.40, -3.00, -3.60    -0.92065
combined update = (-0.31172 + -0.48765 + -0.92065) / 3 = -0.57334

== Step 4: released checkpoint, step 140: published change vs the base model ==
benchmark                low    high   xhigh
Terminal-Bench 2.1      -4.5   +1.4    +1.6
SWE-bench Pro Hard      -1.0   +0.0    +0.0
sum of the six changes = -2.5   mean = -0.4167 -> -0.4 points
published output-token change: -19%; 95% bootstrap interval for accuracy included zero in all six

== Step 5: tokens per solved attempt, and the step-120 / step-140 trade-off ==
base  @low :    100000 out-tokens/attempt / 0.693 solved =    144300 per solved attempt
adapt @high:     79000 out-tokens/attempt / 0.693 solved =    113997 per solved attempt
ratio 0.7900 -> 21% fewer output tokens per solved attempt
checkpoint   accuracy change   token change   tokens per 1 point of accuracy given up
base             +0.0 pts      +0.0%            n/a
step 120        -12.8 pts     -28.0%           2.19
step 140         -0.4 pts     -19.0%          47.50
step 120 vs step 140: 9% more tokens saved for 12.4 more points lost
the other variants cut tokens by only 5-7%, i.e. 2.7x-3.8x less than the released run
```

### Reading the output

**Step 1 — the penalty ramp.** Columns: the rollout's output-token count, then `min(tokens/cap, 1)` at the three caps. Lower is better for the model, because the penalty is subtracted from its reward. Traced at 4,000 tokens: 4000/8000 = 0.5000 at `low`, 4000/16000 = 0.2500 at `high`, 4000/32000 = 0.1250 at `xhigh`. The slopes are 1/8 = 0.1250, 1/16 = 0.0625 and 1/32 = 0.0313 of the penalty per 1,000 tokens.

| tokens | low (8k) | high (16k) | xhigh (32k) |
|---|---|---|---|
| 0 | 0.0000 | 0.0000 | 0.0000 |
| 4000 | 0.5000 | 0.2500 | 0.1250 |
| 8000 | 1.0000 | 0.5000 | 0.2500 |
| 16000 | 1.0000 | 1.0000 | 0.5000 |
| 32000 | 1.0000 | 1.0000 | 1.0000 |

**Verdict:** one formula, three yardsticks — a `low` rollout is punished four times as fast per token as an `xhigh` one, which is how a single adapter can be told "be brief" in three different senses at once.

**Step 2 — rewards and advantages inside each group.** `reward` = 1.0 if the task was solved, 0.0 if not, minus 0.30 × penalty (0.30 is **my** assumed weight; the post gives the ramp and the caps, not the weight). `advantage` is GRPO's `(reward − group mean) / group std`; positive means "push these tokens up". `Dr.GRPO adv` is the same without the division by the standard deviation.

| group | tokens | solved | penalty | reward | advantage |
|---|---|---|---|---|---|
| low | 2000 | true | 0.2500 | +0.9250 | +1.1257 |
| low | 6000 | true | 0.7500 | +0.7750 | +0.8659 |
| low | 8000 | false | 1.0000 | −0.3000 | −0.9958 |
| high | 16000 | true | 1.0000 | +0.7000 | +0.3398 |
| high | 20000 | false | 1.0000 | −0.3000 | −1.7121 |
| xhigh | 8000 | true | 0.2500 | +0.9250 | +0.7463 |

Traced for the `low` group: rewards are +0.9250, +0.7750, −0.3000, −0.3000; mean = 1.1000/4 = +0.2750; deviations +0.6500, +0.5000, −0.5750, −0.5750; squares 0.4225, 0.2500, 0.330625, 0.330625 summing to 1.33375, divided by 4 = 0.3334375, square root 0.5774; and (0.9250 − 0.2750)/0.5774 = +1.1257 against (0.7750 − 0.2750)/0.5774 = +0.8659 for the longer one. The cross-group lines show the other half: a reward of +0.9250 in the `xhigh` group is worth only +0.7463 of advantage, less than +0.8659 earned by a *lower* reward of +0.7750 in the `low` group.

**Verdict:** brevity is learned as a ranking inside a group, never as an absolute token target — which is precisely why one adapter can serve three effort levels without the `xhigh` budget leaking into `low` behaviour.

**Step 3 — three losses, one update.** The log-probabilities here are a stand-in (`−tokens/10000`), not real model outputs; they only carry the sign and the rough magnitude so you can see the averaging. The group loss is `−mean(advantage × logp)`; the update is the plain mean of the three. −0.31172, −0.48765 and −0.92065 average to (−0.31172 − 0.48765 − 0.92065)/3 = −1.72002/3 = −0.57334.

**Verdict:** equal weights mean the `xhigh` group, whose rollouts are three to four times longer, has exactly the same vote as `low` — the adapter cannot buy a good average by optimising only the cheap level.

**Step 4 — the published results.** Each cell is the change in avg@3 accuracy against the base model at the same effort level; positive is better. Sum = −4.5 + 1.4 + 1.6 − 1.0 + 0.0 + 0.0 = −2.5 points, over six comparisons = −0.4167 → −0.4 points.

| benchmark | low | high | xhigh |
|---|---|---|---|
| Terminal-Bench 2.1 | −4.5 | +1.4 | +1.6 |
| SWE-bench Pro Hard | −1.0 | +0.0 | +0.0 |

**Verdict:** a mean of −0.4 points with every 95% bootstrap interval covering zero is "no measurable accuracy change", and against it stands a 19% output-token cut that is not within noise — that asymmetry is the whole product.

**Step 5 — tokens per solved attempt.** Tokens per solved attempt = output tokens per attempt ÷ solve rate; lower is better. With the published 69.3% solve rate on both sides and my round 100,000 output tokens per base attempt: 100000/0.693 = 144,300 for the base model at `low`, and 79,000/0.693 = 113,997 for the adapter at `high`; 113997/144300 = 0.7900, i.e. 21% fewer — the post's headline reproduced. Because the solve rate is identical on both sides it cancels, so the 21% is a pure per-attempt token ratio.

| checkpoint | accuracy change | token change | tokens saved per point given up |
|---|---|---|---|
| base | +0.0 pts | +0.0% | n/a |
| step 120 | −12.8 pts | −28.0% | 2.19 |
| step 140 | −0.4 pts | −19.0% | 47.50 |

![Accuracy change against output-token change for the base model, step 120 and step 140](assets/2026-12-24-2-chart-3.png)

*Figure 5: the two checkpoints on the accuracy-versus-length frontier; step 140 buys most of the saving for almost none of the score. Generated from the lab output (Step 5).*

**Verdict:** step 140 returns 47.5 percentage points of token saving per point of accuracy given up, step 120 only 2.19 — the frontier bends sharply, and the last 9 points of saving cost 32× more score per point than the first 19 did.

### Cause → consequence
1. **Cause.** The reward subtracts a length penalty that ramps linearly to a cap set per effort level — 8k, 16k, 32k (Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026) — so within a group of rollouts at one effort level, solving the task sooner scores higher.
2. **Mechanism.** GRPO normalises rewards inside each group, so the short correct rollout gets the larger positive advantage (+1.1257 against +0.8659 in the lab's `low` group) and its tokens get the larger probability push; the three per-effort losses are then averaged equally, so the one adapter is pulled toward "short for this level" at all three levels at once.
3. **Consequence.** The released checkpoint emits 19% fewer output tokens overall and 21% fewer per solved attempt at `high` than the base at `low`, with accuracy moving −0.4 points on average and every 95% interval covering zero (Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026).
4. **What this means for your work.** Three things transfer directly. First, when you measure an agent, report **tokens per solved attempt**, not tokens per run — a model that fails cheaply looks great on the second metric. Second, treat brevity training as a dial with a knee: ask for the checkpoint table, not the best number, because the 28%-saving checkpoint lost 12.8 points. Third, when a release claims a point gain, check whether the confidence interval covers zero before you plan around it; here the authors say it did, in all six comparisons, and still shipped — correctly, because the claim they are making is about cost, not accuracy.

## Self-check
1. The penalty cap is 8k at `low` and 32k at `xhigh`. Why not one cap for all three levels? <details><summary>Answer</summary>Because the same absolute length means opposite things at the two settings: `xhigh` is supposed to think longer, so a single cap would either be so tight that it punishes `xhigh` for doing its job, or so loose that it never bites at `low`. With `penalty = min(tokens/cap, 1)` the slope is 1/8000 at `low` and 1/32000 at `xhigh` — four times gentler — so at 4,000 tokens the penalties are 0.5000 and 0.1250 (lab Step 1). Each level is pushed to be short *relative to its own budget*, which is what lets one adapter serve all three.</details>
2. Step 140 shows +1.6 points at `xhigh` on Terminal-Bench 2.1. How much weight should you put on that number? <details><summary>Answer</summary>Almost none as an accuracy claim. "The 95% bootstrap interval for the difference in accuracy included zero in all six comparisons." (Hugging Face, *The finest Qwen4 harness adapters*, 18 December 2026), so +1.6 is not distinguishable from no change; the mean across the six comparisons is −0.4 points (−2.5/6 = −0.4167). The defensible statement is "accuracy unchanged within error, output tokens down 19%". The token figure, not the accuracy figure, is the result.</details>
3. In the lab's `low` group, a rollout that solved the task in 6,000 tokens earns reward +0.7750 and advantage +0.8659, while an `xhigh` rollout with the higher reward +0.9250 earns only +0.7463. How can a lower reward produce a bigger push? <details><summary>Answer</summary>Because the advantage is group-relative: `(reward − group mean) / group std`, computed inside one effort level's group only. The `low` group's mean is +0.2750 with std 0.5774, so +0.7750 sits 0.5000/0.5774 = 0.8659 standard deviations above its own peers; the `xhigh` group's mean is +0.5531 with std 0.4983, so +0.9250 sits only 0.3719/0.4983 = 0.7463 above its peers. Absolute reward scale never enters the update — only rank within the group — which is why averaging the three group losses equally does not let one effort level's token budget contaminate another's.</details>

## Sources
- [The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic coding at every reasoning level](https://huggingface.co/blog/qwen4-harness-adapters) — Younes B, ben burtenshaw, Nathan Habib, Lysandre, Joel Niklaus, Lewis Tunstall (Hugging Face), 18 December 2026 — the primary and only substantive source: the "Think like `high`, spend like `low`" framing, the released `Qwen4-35B-A3B-pi-adapted` checkpoint, the multi-effort GRPO step, the per-level length-penalty caps (8k / 16k / 32k), the step-140 results (−4.5 / +1.4 / +1.6 and −1.0 / 0.0 / 0.0, −19% output tokens), the 21% tokens-per-solved-attempt headline at a shared 69.3% solve rate, the step-120 trade-off (−28% tokens, −12.8 points), the bootstrap intervals covering zero, the variant runs cutting tokens by only 5–7%, and the Terminal-Bench solution-lookup caveat (accessed 2026-12-24)
- [Hugging Face blog index](https://huggingface.co/blog) — the feed the item was found on today (accessed 2026-12-24)

**Related in your knowledge base:** IT Iaido lesson 2026-12-09-2 "Harness adapters: fitting a model to one agent loop" (still open on the Dojo, not yet filed) covers the harness-adapter idea this one extends.

## Next on this track
Fresh lessons sit outside the ladder; next on AI / ML foundations: **Transfer learning and data augmentation** (rung 19 of 38, Intermediate).
