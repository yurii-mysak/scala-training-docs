---
id: 2026-12-09-2
date: 2026-12-09
day: 54
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: 'Harness adapters: fitting a model to one agent loop'
est_min: 20
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-09T07:00:57Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
  - title: 'Harness Adapters for All, Now! — ben burtenshaw, Younes Belkada, Nathan Habib, Lysandre (Hugging Face), 7 December 2026'
    url: https://huggingface.co/blog/harness-adapters-for-all
  - title: 'Hugging Face Introduces Harness Adapters to Specialize Open Models for Agent Runtimes — Daniel Dominguez, InfoQ, 1 December 2026'
    url: https://www.infoq.com/news/2026/12/huggingface-harness-adapters/
---
# Harness adapters: fitting a model to one agent loop

> Fresh · AI / ML foundations · Intermediate · ~20 min · from today's feeds

## Why this matters
Hugging Face published "Harness Adapters for All, Now!" on 7 December 2026 (ben burtenshaw, Younes Belkada, Nathan Habib and Lysandre), and it describes a cheap, reproducible recipe: train a small adapter on an open-weight model *inside one specific agent harness*, and that model gets better at that harness — more tasks solved, and the same tasks solved with far fewer output tokens and tool calls.
You run coding agents every day, so the interesting part is not the benchmark bragging: it is that the gain shows up as *solve rate* when the time budget is tight and as *token efficiency* when it is generous, which is exactly the trade-off you pay for in your monthly bill.
It is also the first item in this course where LoRA, RL post-training and GRPO all appear in one picture, with the training cost given as about $10 for LFM3-1.7B on two H200s (Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026) — worth twenty minutes to see the mechanism end to end rather than as three separate buzzwords.

## Primer
Three ideas carry this lesson, and you have the ground for all of them from the gradient-descent, backpropagation and optimiser rungs (SGD, momentum, Adam) plus the earlier lesson on RL post-training with a verifier.

**Low-rank adapters (LoRA).** Fine-tuning normally updates every weight matrix W in the network. A low-rank adapter leaves W frozen and adds a trainable correction: W + B·A, where A is r×k and B is d×r with r much smaller than d and k. The product B·A has the same shape as W, so nothing in the forward pass changes shape, but only A and B get gradients — a few million parameters instead of billions. That is why training is cheap and why the result ships as a small file you load next to the base model. (The post does not state the rank it used, so do not assume one.)

**RL post-training and GRPO.** Instead of a labelled target, the model generates whole attempts, a verifier scores each attempt, and a policy-gradient step raises the probability of the tokens that appeared in the better-scoring attempts. GRPO (Group Relative Policy Optimisation) scores a *group* of attempts at the same task and uses the group's own spread as the baseline: an attempt above the group mean is pushed up, one below is pushed down. The consequence matters later — if every attempt in a group gets the same score (all fail, or all succeed identically), the advantage is zero for all of them and the group produces no gradient at all. That is a "zero-advantage" group, and it is wasted compute.

**A harness.** The harness is everything wrapped around the model in an agent product: the system prompt, the tool definitions and schemas, and the loop that feeds tool results back in. Two harnesses can call the same model and get very different behaviour. A harness adapter is the first two ideas aimed at the third:

> "small LoRA adapters trained with reinforcement learning inside a specific agent harness"
>
> — Daniel Dominguez, InfoQ, *Hugging Face Introduces Harness Adapters to Specialize Open Models for Agent Runtimes*, 1 December 2026, https://www.infoq.com/news/2026/12/huggingface-harness-adapters/

## The idea

### What a harness adapter is
The post's own definition:

> "Harness adapters are small sets of weights that you add to a language model to help it use a particular harness."
>
> — Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026, https://huggingface.co/blog/harness-adapters-for-all

The base model is frozen, the adapter is LoRA weights on top of it, and the harness loop is untouched. Nothing about tool-calling in general is being taught: the training signal only ever comes from one harness's prompts, tools and loop. The post is explicit about the consequence for evaluation:

> "Each harness gives the model a different tool loop, so we evaluate every adapter inside the harness it trained in."
>
> — Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026, https://huggingface.co/blog/harness-adapters-for-all

Serving is deliberately boring: "At inference, you can load the adapter alongside the base model and use the harness it trained in." (Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026, https://huggingface.co/blog/harness-adapters-for-all), or you merge the LoRA into the base weights and ship one model. The motivation is ecosystem-shaped: "The community is training harness adapters to make open-weight models work better in the tools people already use." (same post).

### The training loop
The loop is a normal agent run with two taps in it. The harness executes the task as it always does:

> "During training, the harness runs a task in a sandbox and makes its normal model calls."
>
> — Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026, https://huggingface.co/blog/harness-adapters-for-all

One tap sits between harness and model: "A proxy records the tokens the model generates, and a verifier checks whether the result meets the task requirements" (Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026, https://huggingface.co/blog/harness-adapters-for-all). The other is the trainer: "TRL’s AsyncGRPOTrainer updates only the LoRA." (same post, Figure 1 caption). The task pools are UltraTerminal (~5k tasks in Harbor format) and UltraCyber (~6.5k defensive-security tasks), and the Inkling-2-Mini ablations ran at temperature 1.0, learning rate 1e-5, with a 65,536-token cap on the length penalty (Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026).

```mermaid
flowchart TD
  H["agent harness: prompt, tools, loop"] --> T["task runs in a sandbox"]
  T --> C["harness makes its normal model calls"]
  C --> P["proxy records the generated tokens"]
  P --> M["frozen base model + LoRA adapter"]
  M --> T
  T --> V["verifier grades the finished result"]
  V --> R["reward: success, minus a tool-call term"]
  R --> G["TRL AsyncGRPOTrainer, group-relative advantage"]
  G --> L["LoRA weights updated (base stays frozen)"]
  L --> M
```

*Figure 1: the harness adapter training loop — the harness and the base model are unchanged; only the LoRA moves. Source: mechanism as described in Hugging Face, Harness Adapters for All, Now!, 7 December 2026, https://huggingface.co/blog/harness-adapters-for-all.*

### The reward pays for brevity, but only a little
Success alone would make a model that flails for fifty tool calls look as good as one that solves the task in six. So the reward has a brevity term:

> "The reward gives successful attempts a higher score when they use fewer tool calls."
>
> — Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026, https://huggingface.co/blog/harness-adapters-for-all

The post gives that term as `0.1 · clip(1 − n_calls/30, 0, 1)` (Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026). Compute it:

```scala
for n <- Seq(0, 5, 10, 20, 30, 40) do
  val raw = 1.0 - n / 30.0
  val t = 0.1 * clip(raw, 0.0, 1.0)
  val marginal = t - 0.1 * clip(1.0 - (n + 1) / 30.0, 0.0, 1.0)
  println(f"n=$n%3d  1-n/30=${raw}%+7.4f  term=${t}%6.4f  per-call=${marginal}%7.5f")
```

```text
n=  0  1-n/30=+1.0000  term=0.1000  per-call=0.00333
n= 10  1-n/30=+0.6667  term=0.0667  per-call=0.00333
n= 20  1-n/30=+0.3333  term=0.0333  per-call=0.00333
n= 30  1-n/30=+0.0000  term=0.0000  per-call=0.00000
n= 40  1-n/30=-0.3333  term=0.0000  per-call=0.00000
```

The whole term is worth 0.1 against a success reward of 1.0, and each avoided call buys a flat 0.0033 — until 30 calls, where the clip pins it to zero. Brevity is a tie-breaker between successes, never a reason to give up on a task.

![Reward contribution of the tool-call term against the number of tool calls](assets/2026-12-09-2-chart-1.png)

*Figure 2: the brevity term is linear from 0.1 down to 0 and then flat — past 30 tool calls the reward stops caring. Generated from the lab output (Step 1).*

### Two different gains, depending on the time budget
This is the part worth remembering. Under a one-hour limit per attempt, the gain is a solve-rate gain:

> "on Terminal-Bench 2.1, the Inkling 2 Mini Pi adapter solved 70.8% of the 89 tasks in at least one of three attempts"
>
> — Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026, https://huggingface.co/blog/harness-adapters-for-all

— "compared with 56.2% for the base model." (same post), both at high reasoning effort, 89 tasks, three attempts. On 89 tasks that difference is concrete:

```scala
val n = 89
val adapter = 0.708 * n
val base = 0.562 * n
println(f"adapter 70.8%% x $n = ${adapter}%.3f -> ${adapter.round}%d tasks")
println(f"base    56.2%% x $n = ${base}%.3f -> ${base.round}%d tasks")
println(f"gain ${adapter - base}%.2f tasks = ${adapter.round - base.round}%d more solved")
```

```text
adapter 70.8% x 89 = 63.012 -> 63 tasks
base    56.2% x 89 = 50.018 -> 50 tasks
gain 12.99 tasks = 13 more solved
```

Thirteen tasks, by my arithmetic on the post's two percentages. Now give both four hours:

> "With a four-hour limit, the base model caught up to a similar pass rate, but the adapter still solved the same tasks using 38% fewer output tokens and 22% fewer tool calls."
>
> — Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026, https://huggingface.co/blog/harness-adapters-for-all

So the adapter did not teach the base model anything it could not eventually do; it made it get there with less wandering. Tight budget: that shows up as more tasks finished. Generous budget: as a smaller bill. The pattern repeats: the Hermes adapter solved 42 of 50 hard SWE-bench Pro tasks in two hours against the base model's 36, with 37% fewer output tokens on the 18 tasks both solved every time, and on Terminal-Bench 2.1 both averaged a 60.9% pass rate while the adapter used 40% fewer output tokens on commonly solved tasks (Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026). Four Qwen4-35B-A3B adapters at xhigh effort, an experimental preview, cut median output tokens by 35–59% on commonly solved tasks (Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026).

```mermaid
flowchart TD
  A["same adapter, same harness"] --> B["tight budget: 1 hour per attempt"]
  A --> C["generous budget: 4 hours per attempt"]
  B --> D["fewer wasted steps fit inside the limit"]
  C --> E["base model eventually finishes too"]
  D --> F["gain appears as solve rate: 70.8% vs 56.2%"]
  E --> G["gain appears as cost: 38% fewer tokens, 22% fewer calls"]
```

*Figure 3: one mechanism, two shapes of benefit — which one you see depends on how much time each attempt is given. Source: results reported in Hugging Face, Harness Adapters for All, Now!, 7 December 2026, https://huggingface.co/blog/harness-adapters-for-all.*

![Base model versus harness adapter pass rates on five reported settings](assets/2026-12-09-2-chart-2.png)

*Figure 4: the post's own published pass rates, redrawn as a grouped bar chart — every bar is a figure published in the post (56.2/70.8, 41/59, 5/48, 41.1/48.0, 7.6/10.3), printed by the lab in Step 5. Adapted from Hugging Face, Harness Adapters for All, Now!, 7 December 2026, https://huggingface.co/blog/harness-adapters-for-all.*

### Making the training itself cheap
Two details explain the "about $10 for LFM3-1.7B on Hugging Face Jobs, using two H200s" training cost (Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026). Only the LoRA is updated, so the optimiser state is tiny; and task filtering cut the share of zero-advantage GRPO groups on unfiltered coding tasks from 53.4% to 23.2% (Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026).

```scala
for (name, wasted) <- Seq(("unfiltered", 53.4), ("filtered", 23.2)) do
  val usable = 100.0 - wasted
  val needed = 1000.0 / (usable / 100.0)
  println(f"$name%-10s wasted=${wasted}%5.1f usable=${usable}%5.1f need ${needed}%7.1f/1000")
```

```text
unfiltered wasted= 53.4 usable= 46.6 need  2145.9/1000
filtered   wasted= 23.2 usable= 76.8 need  1302.1/1000
```

My arithmetic on those two published percentages: the usable fraction rises from 46.6% to 76.8%, so 1,302 rollout groups replace 2,146 for the same 1,000 gradient-producing groups — a 1.65× saving on rollouts, where almost all the money goes.

### What it does not do
The honest list, all from the post. An adapter trained at one thinking budget does not generalise down:

> "We also learned that an `xhigh` adapter does not transfer down to lower thinking modes."
>
> — Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026, https://huggingface.co/blog/harness-adapters-for-all

Concretely, the xhigh adapter run at lower effort is 10.6 points below the base model at high effort on Terminal-Bench 2.1 and 17.6 points below it at low effort on SWE-bench Pro (Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026). The Qwen4 xhigh adapters are experimental previews with wide uncertainty, the cwe-bench gain of 7.6% → 10.3% is within noise at p = 0.12, a hard-task canary overfit by step 24, and on the Terminal-Bench 4.1 CPU subset "Coverage was too sparse for a reliable estimate of lift." (Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026, https://huggingface.co/blog/harness-adapters-for-all). And the one that bites: fewer output tokens is not a faster wall clock under a fixed time budget — tokens are cost, not latency.

## Lab
**The question:** the post trades reward for brevity and reports percentages — what are those percentages actually worth, in tasks, in dollars, and in training rollouts?

### Step 1 — the program
Pure arithmetic on the post's published numbers, Scala 3, standard library only. Save as `Lab.scala` and run it with `scala Lab.scala`.

```scala
// file: Lab.scala

def clip(x: Double, lo: Double, hi: Double): Double = math.max(lo, math.min(hi, x))

@main def lab(): Unit =
  println("== Step 1: the reward's tool-call term, 0.1 * clip(1 - n/30, 0, 1) ==")
  for n <- Seq(0, 5, 10, 20, 30, 40) do
    val raw = 1.0 - n / 30.0
    val t = 0.1 * clip(raw, 0.0, 1.0)
    val marginal = t - 0.1 * clip(1.0 - (n + 1) / 30.0, 0.0, 1.0)
    println(f"n=$n%3d  1-n/30=${raw}%+7.4f  term=${t}%6.4f  per-call=${marginal}%7.5f")
  println(f"term at n=0 is ${0.1}%.4f = ${10.0}%.1f%% of a 1.0 success reward; slope ${0.1 / 30}%.5f/call")

  println("\n== Step 2: 38% fewer output tokens on MY assumed agent bill ==")
  val tokPerTask = 120000.0   // ASSUMPTION (mine): output tokens per agent task
  val pricePerM = 3.00        // ASSUMPTION (mine): USD per 1M output tokens
  val callsPerTask = 30.0     // ASSUMPTION (mine): tool calls per agent task
  val tokenCut = 0.38         // from the post: 38% fewer output tokens
  val callCut = 0.22          // from the post: 22% fewer tool calls
  println(f"assumptions: ${tokPerTask}%.0f out-tokens/task, $$${pricePerM}%.2f per 1M, ${callsPerTask}%.0f calls/task")
  println("tasks/mo  base Mtok  adapter Mtok   base $  adapter $   saved $  base calls  adapter calls")
  for tasks <- Seq(100, 500, 2000) do
    val baseTok = tasks * tokPerTask
    val adpTok = baseTok * (1 - tokenCut)
    val baseUsd = baseTok / 1e6 * pricePerM
    val adpUsd = adpTok / 1e6 * pricePerM
    val baseCalls = tasks * callsPerTask
    val adpCalls = baseCalls * (1 - callCut)
    println(f"$tasks%8d  ${baseTok / 1e6}%9.1f  ${adpTok / 1e6}%12.1f  ${baseUsd}%7.2f  ${adpUsd}%9.2f  ${baseUsd - adpUsd}%8.2f  ${baseCalls}%10.0f  ${adpCalls}%13.1f")

  println("\n== Step 3: solve-rate arithmetic, Terminal-Bench 2.1, 89 tasks, 3 attempts ==")
  val n = 89
  val adapter = 0.708 * n
  val base = 0.562 * n
  println(f"adapter 70.8%% x $n = ${adapter}%.3f -> ${adapter.round}%d tasks")
  println(f"base    56.2%% x $n = ${base}%.3f -> ${base.round}%d tasks")
  println(f"gain ${adapter - base}%.2f tasks = ${adapter.round - base.round}%d more solved")
  println(f"relative ${0.708 / 0.562}%.3fx the base solve rate")
  println("budget   solve-rate gain   token gain")
  println(f"1 hour   ${(0.708 - 0.562) * 100}%+6.1f points    not reported")
  println(f"4 hours  ${0.0}%+6.1f points    ${tokenCut * 100}%.0f%% fewer output tokens, ${callCut * 100}%.0f%% fewer tool calls")
  println(f"SWE-bench Pro (Hermes, 2h, 50 tasks): 42 vs 36 solved = ${42 * 100.0 / 50}%.1f%% vs ${36 * 100.0 / 50}%.1f%%")

  println("\n== Step 4: GRPO groups wasted on zero advantage, before and after filtering ==")
  for (name, wasted) <- Seq(("unfiltered", 53.4), ("filtered", 23.2)) do
    val usable = 100.0 - wasted
    val needed = 1000.0 / (usable / 100.0)
    println(f"$name%-10s wasted=${wasted}%5.1f usable=${usable}%5.1f need ${needed}%7.1f/1000")
  println(f"usable fraction 46.6%% -> 76.8%% = ${76.8 / 46.6}%.2fx more gradient-producing groups")

  println("\n== Step 5: the post's published pass rates, base vs adapter (the figure's numbers) ==")
  println("benchmark and setting                               base %  adapter %  points")
  val rows = Seq(
    ("TB 2.1, Inkling 2 Mini + Pi, high, 1h", 56.2, 70.8),
    ("TB 2.1, Oh My Pi, xhigh, 32k budget", 41.0, 59.0),
    ("SWE-bench Pro, Oh My Pi, xhigh, 32k budget", 5.0, 48.0),
    ("Patch-Eval, Qwen4 + UltraCyber", 41.1, 48.0),
    ("cwe-bench, Qwen4 + UltraCyber (p = 0.12)", 7.6, 10.3))
  for (name, b, a) <- rows do
    println(f"$name%-50s  ${b}%6.1f  ${a}%9.1f  ${a - b}%+6.1f")
```

### Step 2 — run it and read every line

```text
== Step 1: the reward's tool-call term, 0.1 * clip(1 - n/30, 0, 1) ==
n=  0  1-n/30=+1.0000  term=0.1000  per-call=0.00333
n=  5  1-n/30=+0.8333  term=0.0833  per-call=0.00333
n= 10  1-n/30=+0.6667  term=0.0667  per-call=0.00333
n= 20  1-n/30=+0.3333  term=0.0333  per-call=0.00333
n= 30  1-n/30=+0.0000  term=0.0000  per-call=0.00000
n= 40  1-n/30=-0.3333  term=0.0000  per-call=0.00000
term at n=0 is 0.1000 = 10.0% of a 1.0 success reward; slope 0.00333/call

== Step 2: 38% fewer output tokens on MY assumed agent bill ==
assumptions: 120000 out-tokens/task, $3.00 per 1M, 30 calls/task
tasks/mo  base Mtok  adapter Mtok   base $  adapter $   saved $  base calls  adapter calls
     100       12.0           7.4    36.00      22.32     13.68        3000         2340.0
     500       60.0          37.2   180.00     111.60     68.40       15000        11700.0
    2000      240.0         148.8   720.00     446.40    273.60       60000        46800.0

== Step 3: solve-rate arithmetic, Terminal-Bench 2.1, 89 tasks, 3 attempts ==
adapter 70.8% x 89 = 63.012 -> 63 tasks
base    56.2% x 89 = 50.018 -> 50 tasks
gain 12.99 tasks = 13 more solved
relative 1.260x the base solve rate
budget   solve-rate gain   token gain
1 hour    +14.6 points    not reported
4 hours    +0.0 points    38% fewer output tokens, 22% fewer tool calls
SWE-bench Pro (Hermes, 2h, 50 tasks): 42 vs 36 solved = 84.0% vs 72.0%

== Step 4: GRPO groups wasted on zero advantage, before and after filtering ==
unfiltered wasted= 53.4 usable= 46.6 need  2145.9/1000
filtered   wasted= 23.2 usable= 76.8 need  1302.1/1000
usable fraction 46.6% -> 76.8% = 1.65x more gradient-producing groups

== Step 5: the post's published pass rates, base vs adapter (the figure's numbers) ==
benchmark and setting                               base %  adapter %  points
TB 2.1, Inkling 2 Mini + Pi, high, 1h                 56.2       70.8   +14.6
TB 2.1, Oh My Pi, xhigh, 32k budget                   41.0       59.0   +18.0
SWE-bench Pro, Oh My Pi, xhigh, 32k budget             5.0       48.0   +43.0
Patch-Eval, Qwen4 + UltraCyber                        41.1       48.0    +6.9
cwe-bench, Qwen4 + UltraCyber (p = 0.12)               7.6       10.3    +2.7
```

### Reading the output
Five blocks, each answering one question. Throughout: percentages taken from the post are labelled as the post's; every absolute number (tasks, dollars, rollouts) is my arithmetic on those percentages, with the assumptions written into the program.

**Step 1 — the brevity term.** `term` is what a successful attempt adds to its reward for being short; `per-call` is what one extra tool call costs. Higher `term` is better for the model, so lower `n` is better.

| n (tool calls) | 1 − n/30 | term | cost of one more call |
|---|---|---|---|
| 0 | +1.0000 | 0.1000 | 0.00333 |
| 5 | +0.8333 | 0.0833 | 0.00333 |
| 10 | +0.6667 | 0.0667 | 0.00333 |
| 20 | +0.3333 | 0.0333 | 0.00333 |
| 30 | +0.0000 | 0.0000 | 0.00000 |
| 40 | −0.3333 | 0.0000 | 0.00000 |

Traced for n = 20: 1 − 20/30 = 1 − 0.6667 = 0.3333; clip leaves it alone because it sits inside [0, 1]; 0.1 × 0.3333 = 0.03333. The per-call cost is the slope 0.1/30 = 0.00333, flat until the clip bites at n = 30.

**Verdict:** brevity is worth at most 10% of a success, and nothing at all past 30 tool calls — the reward can never make the model prefer a short failure to a long success, which is exactly why the measured effect is "same tasks, fewer tokens" rather than "gave up sooner".

**Step 2 — what the token saving is worth.** The 38% and 22% are the post's figures for the four-hour Terminal-Bench 2.1 comparison; the volume (tasks per month), the 120,000 output tokens per task, the $3.00 per million tokens and the 30 tool calls per task are **my assumptions**, stated in the code so you can change them.

| tasks/month | base Mtok | adapter Mtok | base $ | adapter $ | saved $ | base calls | adapter calls |
|---|---|---|---|---|---|---|---|
| 100 | 12.0 | 7.4 | 36.00 | 22.32 | 13.68 | 3000 | 2340.0 |
| 500 | 60.0 | 37.2 | 180.00 | 111.60 | 68.40 | 15000 | 11700.0 |
| 2000 | 240.0 | 148.8 | 720.00 | 446.40 | 273.60 | 60000 | 46800.0 |

Traced for 500 tasks: 500 × 120,000 = 60,000,000 output tokens = 60.0M; 60.0 × (1 − 0.38) = 37.2M; 60.0 × $3.00 = $180.00 against 37.2 × $3.00 = $111.60, a saving of $68.40 a month; tool calls 500 × 30 = 15,000 against 15,000 × 0.78 = 11,700.

**Verdict:** a 38% token cut is a 38% line-item cut, nothing more exotic — worth $68 a month at my assumed 500-task volume and worth 3,300 fewer tool calls, which is the part that also reduces blast radius in a sandbox.

**Step 3 — the solve-rate gain.** `points` is the difference in percentage points; more solved tasks is better.

| model | post's rate | × 89 tasks | tasks solved |
|---|---|---|---|
| Inkling 2 Mini + Pi adapter | 70.8% | 63.012 | 63 |
| base Inkling 2 Mini | 56.2% | 50.018 | 50 |

Traced: 0.708 × 89 = 63.012, 0.562 × 89 = 50.018, difference 12.994 → 13 tasks, and 0.708 / 0.562 = 1.260, so the adapter solves 1.26× as many tasks as the base model inside the one-hour limit. At four hours that gap collapses to roughly zero points and the benefit moves into the token column instead (the post's 38% and 22%). The same shape on SWE-bench Pro with the Hermes adapter: 42 of 50 against 36 of 50 is 84.0% against 72.0%.

**Verdict:** the one-hour and four-hour rows are the same adapter measured twice — read a harness-adapter claim by asking first what the time budget was, because that single setting decides whether the gain is reported as accuracy or as cost.

**Step 4 — why the training is cheap.** `wasted` is the share of GRPO groups whose attempts all score the same and therefore produce no gradient; lower is better. `need x/1000` is how many rollout groups you must run to get 1,000 that actually train.

| setting | wasted/100 | usable/100 | rollout groups per 1,000 usable |
|---|---|---|---|
| unfiltered | 53.4 | 46.6 | 2145.9 |
| filtered | 23.2 | 76.8 | 1302.1 |

Traced: 100 − 53.4 = 46.6 usable, so 1000 / 0.466 = 2145.9 groups; after filtering 100 − 23.2 = 76.8, so 1000 / 0.768 = 1302.1; the ratio 76.8 / 46.6 = 1.648 ≈ 1.65×.

**Verdict:** filtering tasks by difficulty is not housekeeping, it is a 1.65× multiplier on the useful work per GPU-hour — the kind of change that turns a training run into something that costs about $10.

**Step 5 — the figure's numbers.** Each row is a pair of pass rates published in the post, with the points gained; this is the data behind Figure 4, printed so you can check the chart against the text.

| benchmark and setting | base % | adapter % | points |
|---|---|---|---|
| TB 2.1, Inkling 2 Mini + Pi, high, 1h | 56.2 | 70.8 | +14.6 |
| TB 2.1, Oh My Pi, xhigh, 32k budget | 41.0 | 59.0 | +18.0 |
| SWE-bench Pro, Oh My Pi, xhigh, 32k budget | 5.0 | 48.0 | +43.0 |
| Patch-Eval, Qwen4 + UltraCyber | 41.1 | 48.0 | +6.9 |
| cwe-bench, Qwen4 + UltraCyber (p = 0.12) | 7.6 | 10.3 | +2.7 |

**Verdict:** the biggest jump, 5% → 48% on SWE-bench Pro under a 32k token budget, is also the most budget-dependent one — a model that wanders simply cannot finish inside 32k tokens, so the brevity training converts almost directly into solved tasks there, while the cwe-bench row (+2.7 points, p = 0.12) is the post's own example of a number you should not lean on.

### Cause → consequence
1. **Cause.** The RL reward scores a successful attempt higher when it used fewer tool calls — `0.1 · clip(1 − n/30, 0, 1)` — so among attempts that solve the task, the short ones get the larger advantage (the post's reward term).
2. **Mechanism.** GRPO pushes the probability mass of the policy toward the tokens of the above-average attempts in each group, and only the LoRA receives that update, so the frozen base model keeps its abilities while the adapter learns this harness's shortest successful paths.
3. **Consequence.** The same tasks get solved with fewer generated tokens and fewer tool calls — 38% and 22% at a four-hour budget on Terminal-Bench 2.1 — and when the budget is too small to absorb the wandering, that efficiency shows up instead as a higher solve rate, 70.8% against 56.2% at one hour (both the post's figures).
4. **What this means for your work.** When you compare an agent setup, fix the time and token budget first and report both axes: pass rate *and* tokens per solved task. A change that looks like "no improvement" at a generous budget may be a 38% cost cut, and a change that looks like a big accuracy win may only be brevity meeting a tight limit. And if you ever fine-tune a model for your own harness, train it at the exact thinking effort you will run it at — the post measured an xhigh adapter losing 10.6 points on Terminal-Bench 2.1 when run at high effort.

## Self-check
1. An adapter trained in harness A gives a big lift there. What does the post's evaluation practice imply about running it in harness B, and why? <details><summary>Answer</summary>The post evaluates "every adapter inside the harness it trained in" because "Each harness gives the model a different tool loop" (Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026). The adapter learned one harness's prompts, tool schemas and loop shape, so a lift in A is not evidence of a lift in B; the post reports no cross-harness transfer, and it does report that an xhigh adapter does not even transfer down to lower thinking modes of the same model.</details>
2. At a one-hour limit the adapter beats the base model 70.8% to 56.2% on Terminal-Bench 2.1; at four hours the pass rates are similar. Has the adapter stopped helping? <details><summary>Answer</summary>No — the benefit changed axis. At four hours the base model catches up on pass rate, but the adapter solves the same tasks with 38% fewer output tokens and 22% fewer tool calls (Hugging Face, *Harness Adapters for All, Now!*, 7 December 2026). The adapter removes wasted steps; under a tight budget that buys completed tasks, under a generous one it buys a smaller bill. Note it does not promise lower wall-clock time.</details>
3. Of 100 GRPO groups on unfiltered coding tasks, 53.4 have zero advantage; filtering drops that to 23.2. How many rollout groups must you run for 1,000 that produce gradient, before and after? <details><summary>Answer</summary>Usable fraction is 46.6% before and 76.8% after (100 minus the post's wasted percentages). 1000 / 0.466 = 2,145.9 groups before, 1000 / 0.768 = 1,302.1 after — a 1.65× reduction in rollouts for the same amount of learning signal. A zero-advantage group is one where every attempt scores the same, so the group-relative advantage is zero for all of them and the gradient contribution vanishes.</details>

## Sources
- [Harness Adapters for All, Now!](https://huggingface.co/blog/harness-adapters-for-all) — ben burtenshaw, Younes Belkada, Nathan Habib, Lysandre (Hugging Face), 7 December 2026 — the primary source: the definition of a harness adapter, the training loop (sandboxed harness run, proxy, verifier, TRL AsyncGRPOTrainer updating only the LoRA), the reward's tool-call term, the UltraTerminal and UltraCyber task pools, every benchmark number used here, the task-filtering percentages, the ~$10 training cost and all the stated limitations (accessed 2026-12-09)
- [Hugging Face Introduces Harness Adapters to Specialize Open Models for Agent Runtimes](https://www.infoq.com/news/2026/12/huggingface-harness-adapters/) — Daniel Dominguez, InfoQ, 1 December 2026 — independent corroboration of what a harness adapter is (a small LoRA trained with RL inside a specific agent harness); its article covers an earlier Pi-harness write-up, so none of its benchmark figures are used here (accessed 2026-12-09)

**Related in your knowledge base:** the AI/ML foundations section (`24-ai-ml-foundations`) holds the gradient-descent, backpropagation and optimiser lessons this one builds on, and the earlier RL post-training lesson.

## Next on this track
Fresh lessons sit outside the ladder; next on AI / ML foundations: **Regularisation: weight decay, dropout, early stopping** (rung 17 of 38, Intermediate).
