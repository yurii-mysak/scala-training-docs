---
id: 2026-12-08-2
date: 2026-12-08
day: 53
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: 'AdamW or Muon: does the optimiser you pretrain with lock you in?'
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-08T07:06:29Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
  - title: 'The Ephemeral Cost of Switching Optimizers Across LLM Training Stages — Xinyu Zhao, Davis Wertheimer, Ashutosh Sharma, Rameswar Panda, Paul Pu Liang (MIT, MIT-IBM Watson AI Lab), October 2026'
    url: https://arxiv.org/abs/2610.22650
  - title: 'The Ephemeral Cost of Switching Optimizers Across LLM Training Stages (PDF)'
    url: https://arxiv.org/pdf/2610.22650
  - title: 'Muon: An optimizer for hidden layers in neural networks — Keller Jordan et al., 8 December 2024'
    url: https://kellerjordan.github.io/posts/muon/
---
# AdamW or Muon: does the optimiser you pretrain with lock you in?

> Fresh · AI / ML foundations · Intermediate · ~25 min · from today's feeds

## Why this matters
Today's core lesson walked the optimiser ladder up to AdamW, which has been the default for training large models for years. Muon is a genuinely different update rule — it rescales a layer's whole weight matrix instead of each coordinate separately — and it went from a blog post dated 8 December 2024 (two years ago today) to being used for real pretraining runs in that time. The item in the feeds is a paper from MIT and the MIT-IBM Watson AI Lab, "The Ephemeral Cost of Switching Optimizers Across LLM Training Stages" (arXiv:2610.22650, October 2026), which asks the operational question you would ask: if a base model was pretrained with one optimiser, are you stuck with it for fine-tuning? Their answer is no, and the way they prove it — decomposing a grid of results into main effects and an interaction term — is a technique you can reuse on any A×B experiment you run at work.

## Primer
Four ideas from today's core lesson, restated so this one stands alone.

**Gradient descent.** Training adjusts a parameter vector θ to reduce a loss: compute the gradient g — the direction in which the loss rises fastest — and step the other way, θ ← θ − lr·g, where lr (the learning rate) is the step size.

**Momentum.** Raw gradients are noisy, so you smooth them with an exponential moving average: m ← β·m + (1−β)·g, and step along m instead of g. β near 0.9 means "average roughly the last ten gradients".

**Adam and AdamW.** Adam keeps two moving averages: m of the gradient and v of the gradient *squared*, then steps by −lr·m̂/√v̂ (the hats are bias corrections for starting both averages at zero). Dividing by √v̂ rescales every coordinate separately, so a coordinate with large gradients and one with tiny gradients get the same step size. AdamW is Adam plus *decoupled* weight decay: it additionally pulls θ toward zero by −lr·wd·θ, applied to the parameter rather than mixed into the gradient.

**Training stages.** A modern model is built in stages: *pretraining* on a huge general corpus, optionally *continued pretraining* on more or newer data, *SFT* (supervised fine-tuning) on curated instruction/answer pairs, and *RL* (reinforcement learning, often with verifiable rewards — RLVR — where correct answers score a reward). Each stage is a separate optimisation run, so each stage can, in principle, use a different optimiser. "Chinchilla" is the compute-optimal token budget for a model size; "1× Chinchilla" means trained for exactly that budget.

Finally: a linear layer's weights are a **matrix**, and every matrix can be written as a set of directions, each with a *singular value* σ saying how much the matrix stretches along it. That is what Muon exploits.

## The idea

### AdamW throws away the gradient's magnitude
Start with what AdamW does on a single step, because Muon is best understood as its opposite. At step t = 1 the bias corrections make the arithmetic trivial: m̂ = g and v̂ = g², so the update is −lr·(g/|g| + wd·θ) — the *sign* of the gradient, times the learning rate, plus the decay pull. Here is that computed on a 2×3 weight matrix whose gradient magnitudes span 600×:

```scala
val mhat = ((1 - b1) * gij) / (1 - b1)
val vhat = ((1 - b2) * gij * gij) / (1 - b2)
val ratio = mhat / (math.sqrt(vhat) + eps)
val upd = -lr * (ratio + wd * tij)
println(f"($i,$j)  ${tij}%9.4f  ${gij}%10.4f  ${ratio}%7.4f  ${upd}%8.5f")
```

```text
(0,0)     0.5000      1.2000   1.0000  -0.01050
(1,1)     0.4000      0.0020   1.0000  -0.01040
gradient magnitudes span 600x  (max 1.2000, min 0.0020)
```

A gradient of 1.2 and a gradient of 0.002 produce updates of 0.01050 and 0.01040 — the difference comes entirely from the weight decay term, not the gradient. That is Adam's great strength (no coordinate is starved or blown up) and its blind spot: it treats the matrix as 6 unrelated numbers and never looks at their joint geometry.

### Muon looks at the matrix
Muon's name says what it does:

> "Muon (MomentUm Orthogonalized by Newton-Schulz) optimizes 2D […] parameters by taking the updates generated by SGD-momentum..."
>
> — Keller Jordan, Yuchen Jin, Vlado Boza, Jiacheng You, Franz Cesista, Laker Newhouse, Jeremy Bernstein, *Muon: An optimizer for hidden layers in neural networks*, 8 December 2024, https://kellerjordan.github.io/posts/muon/

and then reshapes that momentum matrix:

> "the NS iteration effectively replaces SGD-momentum's update matrix with the nearest semi-orthogonal matrix to it."
>
> — Keller Jordan et al., *Muon: An optimizer for hidden layers in neural networks*, 8 December 2024, https://kellerjordan.github.io/posts/muon/

Semi-orthogonal means all singular values equal 1: the update stretches every direction by the same amount. A raw gradient matrix is usually dominated by one or two directions, so plain momentum spends almost the whole step moving along them; orthogonalising spreads the step evenly. The Newton–Schulz (NS) iteration is how you get there without an SVD: normalise the matrix by its Frobenius norm, then apply X ← aX + bX(XᵀX) + cX(XᵀX)² five times, with the coefficients published on that page, (a, b, c) = (3.4445, −4.7750, 2.0315), `eps=1e-7`, Nesterov-style momentum by default (Jordan et al., *Muon*, 8 December 2024). Muon is not for every tensor: "AdamW should be used for the embedding and final classifier head layers in order to attain the best performance" (Jordan et al., *Muon*, 8 December 2024, https://kellerjordan.github.io/posts/muon/), and scalars and vectors keep AdamW too.

```mermaid
flowchart TD
  G["gradient G of a weight matrix"] --> M["momentum buffer: m = mu*m + G"]
  M --> A["AdamW path: divide each coordinate by sqrt of its squared-gradient average"]
  M --> N["Muon path: divide by the Frobenius norm of the matrix"]
  N --> NS["5 Newton-Schulz steps, coefficients 3.4445, -4.7750, 2.0315"]
  NS --> O["semi-orthogonal update O: every singular value near 1"]
  A --> U1["step = -lr * sign-like per-coordinate update"]
  O --> U2["step = -lr * O, every direction moved equally"]
```

*Figure 1: the two update rules diverge after the momentum buffer — AdamW rescales coordinate by coordinate, Muon rescales the matrix as a whole. Source: mechanism as described in Keller Jordan et al., Muon, 8 December 2024, https://kellerjordan.github.io/posts/muon/.*

Run the NS iteration by hand on that same gradient and you can watch orthogonalisation happen:

```scala
var x = sc(g, 1.0 / (fro(g) + 1e-7))
for k <- 1 to 5 do
  x = nsStep(x)
  val (a1, a2) = svals(x)
  println(f"NS iteration $k    sigma1=${a1}%.4f  sigma2=${a2}%.6f  ratio=${a1 / a2}%.1f")
```

```text
after /||G||_F    sigma1=1.0000  sigma2=0.003462  ratio=288.9
NS iteration 1    sigma1=0.7010  sigma2=0.011923  ratio=58.8
NS iteration 3    sigma1=0.7207  sigma2=0.141103  ratio=5.1
NS iteration 5    sigma1=1.1718  sigma2=0.696443  ratio=1.7
```

The gradient's weak direction starts 289× smaller than its dominant one and ends 1.7× smaller — the update now moves the layer in a direction the raw gradient had almost ignored.

![Singular values of the update across five Newton-Schulz iterations, log scale](assets/2026-12-08-2-chart-1.png)

*Figure 2: the two singular values of the update matrix as the Newton–Schulz iteration runs. Generated from the lab output (log scale; the weak direction climbs from 0.0035 to 0.696 while the dominant one stays near 1).*

The post records "where Muon improved the training speed by 35%." (Jordan et al., *Muon*, 8 December 2024, https://kellerjordan.github.io/posts/muon/) on the NanoGPT speedrun that made it famous, and the paper studied below pretrains 1.2B models with it and fine-tunes open-weight models up to 14B (Zhao et al., arXiv:2610.22650, October 2026). The open question is what happens *after* pretraining.

### The question the paper asks
If a base model was pretrained with AdamW and you fine-tune it with Muon, does it carry a penalty for the switch? The two rules shape weights differently, so the worry is reasonable.

> "Recent work suggests that switching optimizers between pretraining and subsequent training stages incurs a performance cost"
>
> — Xinyu Zhao, Davis Wertheimer, Ashutosh Sharma, Rameswar Panda, Paul Pu Liang, *The Ephemeral Cost of Switching Optimizers Across LLM Training Stages*, October 2026 (arXiv:2610.22650), https://arxiv.org/abs/2610.22650

Their setup is the expensive kind: 1.2B-parameter Llama-3 models pretrained from scratch, plus open-weight models up to 14B, across all four stages.

> "We study the mismatch between AdamW and Muon optimizers by pretraining 1.2B Llama-3 models from scratch"
>
> — Zhao, Wertheimer, Sharma, Panda, Liang, *The Ephemeral Cost of Switching Optimizers Across LLM Training Stages*, October 2026 (arXiv:2610.22650), https://arxiv.org/abs/2610.22650

To get *degrees* of mismatch rather than a binary, they build hybrids — they "construct mixed AdamW-Muon optimizers by independently selecting a Muon update at each step with probability p" (Zhao et al., *The Ephemeral Cost of Switching Optimizers Across LLM Training Stages*, October 2026, https://arxiv.org/abs/2610.22650), so p = 0 is pure AdamW, p = 1 pure Muon, and everything between is a dial.

```mermaid
flowchart TD
  P["pretraining: optimiser chosen with mixing probability p"] --> C["continued pretraining"]
  C --> S["SFT: optimiser chosen independently"]
  S --> R["RL with verifiable rewards"]
  R --> E["benchmark average per combination"]
  E --> D["decompose: pretrain effect + SFT effect + interaction"]
```

*Figure 3: the stage pipeline, and the decomposition applied to the resulting grid of scores. Source: method described in Zhao et al., arXiv:2610.22650, October 2026, https://arxiv.org/abs/2610.22650.*

### What they found
The headline is a negative result, stated twice in the paper:

> "Surprisingly, we find little evidence of a meaningful optimizer mismatch penalty"
>
> — Zhao, Wertheimer, Sharma, Panda, Liang, *The Ephemeral Cost of Switching Optimizers Across LLM Training Stages*, October 2026 (arXiv:2610.22650), https://arxiv.org/abs/2610.22650

For 1.2B models trained to 1× Chinchilla, the paper's Table 1 reports SFT benchmark averages of 15.8 for AdamW-pretrain with AdamW-SFT, 17.2 for AdamW-pretrain with Muon-SFT and 18.8 for Muon-pretrain with Muon-SFT (Zhao et al., arXiv:2610.22650, October 2026, Table 1). The mismatched AdamW→Muon combination *beats* the matched AdamW→AdamW one by 1.4 points: if mismatch carried a real cost, that ordering could not happen.

![SFT benchmark averages for each pretrain and SFT optimiser combination](assets/2026-12-08-2-chart-2.png)

*Figure 4: three of these four cells are the paper's published numbers (15.8, 17.2, 18.8); the fourth, 17.4, is the value implied by a zero interaction term and is derived in the lab below. Adapted from Zhao et al., The Ephemeral Cost of Switching Optimizers Across LLM Training Stages, arXiv:2610.22650, October 2026, https://arxiv.org/abs/2610.22650.*

The argument is not that the numbers look close. It is a decomposition: split each cell into a grand mean, a *pretrain* effect (the row), an *SFT* effect (the column) and an *interaction* residual — the part that depends on the combination. In their SFT grids the matched-diagonal interaction residuals are about −0.2 and +0.2, other diagonal cells range from −0.6 to +0.3, and the SFT main effect ranges from −0.9 to +0.7 (Zhao et al., arXiv:2610.22650, October 2026). You can compute the residual for a 2×2 grid in one line:

```scala
val aA = 15.8; val aM = 17.2; val mM = 18.8
for mA <- Seq(16.6, 17.4, 18.2) do
  val e = (aA - aM - mA + mM) / 4.0
  println(f"  if Muon/AdamW = ${mA}%.1f  ->  interaction = ${e}%+.2f")
```

```text
  if Muon/AdamW = 16.6  ->  interaction = +0.20
  if Muon/AdamW = 17.4  ->  interaction = +0.00
  if Muon/AdamW = 18.2  ->  interaction = -0.20
```

The interaction is small — a fifth of a benchmark point — while the main effects are three to four times larger. Beyond SFT: on open-weight models Muon gives a higher benchmark average in five of six settings, with Qwen's differences small relative to seed variation, and on math RLVR, AdamW and Muon are comparable on MATH-500 and OlympiadBench with differences within seed-to-seed variation (Zhao et al., arXiv:2610.22650, October 2026). The practical conclusion the authors draw is the sentence to remember: "post-training optimizer selection can be made largely independently of the pretraining optimizer" (Zhao et al., *The Ephemeral Cost of Switching Optimizers Across LLM Training Stages*, October 2026, https://arxiv.org/abs/2610.22650). One caveat they keep: matching optimisers reduces forgetting of the pretraining distribution, it just does not raise benchmark scores.

## Lab
**The question:** what does orthogonalising an update actually change, and is the paper's "no mismatch penalty" claim arithmetically forced by its own published numbers?

### Step 1 — the program
No ML framework: an AdamW step, a Muon step and the paper's decomposition, all by hand on `Vector[Double]`. Save as `Lab.scala` and run it with `scala Lab.scala`.

```scala
// file: Lab.scala
type Mat = Vector[Vector[Double]]

def mul(a: Mat, b: Mat): Mat =
  val bt = b.transpose
  a.map(r => bt.map(c => r.zip(c).map((x, y) => x * y).sum))
def tr(a: Mat): Mat = a.transpose
def sc(a: Mat, s: Double): Mat = a.map(_.map(_ * s))
def addM(a: Mat, b: Mat): Mat = a.zip(b).map((r1, r2) => r1.zip(r2).map(_ + _))
def fro(a: Mat): Double = math.sqrt(a.flatten.map(x => x * x).sum)

/** singular values of a 2xN matrix: eigenvalues of the 2x2 matrix G*G^T, square-rooted */
def svals(a: Mat): (Double, Double) =
  val m = mul(a, tr(a))
  val (p, q, r) = (m(0)(0), m(0)(1), m(1)(1))
  val d = math.sqrt(math.max(0.0, (p - r) * (p - r) + 4 * q * q))
  (math.sqrt(math.max(0.0, (p + r + d) / 2)), math.sqrt(math.max(0.0, (p + r - d) / 2)))

/** one Newton-Schulz iteration with the coefficients published in the Muon post */
def nsStep(x: Mat): Mat =
  val (a, b, c) = (3.4445, -4.7750, 2.0315)
  val aa = mul(x, tr(x))
  val bb = addM(sc(aa, b), sc(mul(aa, aa), c))
  addM(sc(x, a), mul(bb, x))

@main def lab(): Unit =
  val theta: Mat = Vector(Vector(0.50, -0.20, 0.30), Vector(0.10, 0.40, -0.60))
  val g: Mat = Vector(Vector(1.200, -0.300, 0.900), Vector(0.004, 0.002, -0.003))
  val lr = 0.01; val b1 = 0.9; val b2 = 0.95; val eps = 1e-8; val wd = 0.1

  println("== Step 1: one AdamW step (t = 1), coordinate by coordinate ==")
  println(" coord     theta        grad       mhat    sqrt(vhat)    ratio    update")
  for i <- 0 to 1; j <- 0 to 2 do
    val gij = g(i)(j); val tij = theta(i)(j)
    val mhat = ((1 - b1) * gij) / (1 - b1)
    val vhat = ((1 - b2) * gij * gij) / (1 - b2)
    val ratio = mhat / (math.sqrt(vhat) + eps)
    val upd = -lr * (ratio + wd * tij)
    println(f"($i,$j)  ${tij}%9.4f  ${gij}%10.4f  ${mhat}%9.4f  ${math.sqrt(vhat)}%11.6f  ${ratio}%7.4f  ${upd}%8.5f")
  val gmax = g.flatten.map(math.abs).max; val gmin = g.flatten.map(math.abs).min
  println(f"gradient magnitudes span ${gmax / gmin}%.0fx  (max ${gmax}%.4f, min ${gmin}%.4f)")

  println("\n== Step 2: one Muon step on the same gradient ==")
  val (s1, s2) = svals(g)
  println(f"raw gradient      sigma1=${s1}%.4f  sigma2=${s2}%.6f  ratio=${s1 / s2}%.1f")
  var x = sc(g, 1.0 / (fro(g) + 1e-7))
  val (n1, n2) = svals(x)
  println(f"after /||G||_F    sigma1=${n1}%.4f  sigma2=${n2}%.6f  ratio=${n1 / n2}%.1f")
  for k <- 1 to 5 do
    x = nsStep(x)
    val (a1, a2) = svals(x)
    println(f"NS iteration $k    sigma1=${a1}%.4f  sigma2=${a2}%.6f  ratio=${a1 / a2}%.1f")
  val (o1, o2) = svals(x)
  println(f"orthogonalised O: sigma ratio ${o1 / o2}%.2f (1.00 = perfectly semi-orthogonal)")
  println(f"per-coordinate Muon update at lr=${lr}%.2f:")
  for i <- 0 to 1 do
    println("  " + x(i).map(v => f"${-lr * v}%+8.5f").mkString(" "))

  println("\n== Step 3: a mixed AdamW-Muon optimiser, Muon with probability p ==")
  for p <- Seq(0.0, 0.25, 0.5, 0.75, 1.0) do
    val rng = new scala.util.Random(42)
    val picks = (1 to 2000).map(_ => if rng.nextDouble() < p then 'M' else 'A')
    val frac = picks.count(_ == 'M').toDouble / picks.size
    println(f"p=${p}%.2f  realised Muon fraction ${frac}%.3f  first 20 steps: ${picks.take(20).mkString}")

  println("\n== Step 4: decomposing the pretrain x SFT grid (paper Table 1, 1.2B at 1x Chinchilla) ==")
  val aA = 15.8; val aM = 17.2; val mM = 18.8
  println(f"published cells: AdamW/AdamW=${aA}%.1f  AdamW/Muon=${aM}%.1f  Muon/Muon=${mM}%.1f  Muon/AdamW=?")
  println("interaction e = (AdamW/AdamW - AdamW/Muon - Muon/AdamW + Muon/Muon) / 4")
  println(f"zero interaction implies Muon/AdamW = ${aA - aM + mM}%.1f")
  for mA <- Seq(16.6, 17.4, 18.2) do
    val e = (aA - aM - mA + mM) / 4.0
    println(f"  if Muon/AdamW = ${mA}%.1f  ->  interaction = ${e}%+.2f")
  val mA = 17.4
  val grid = Vector(Vector(aA, aM), Vector(mA, mM))
  val gm = grid.flatten.sum / 4.0
  val rowEff = grid.map(r => r.sum / 2.0 - gm)
  val colEff = grid.transpose.map(c => c.sum / 2.0 - gm)
  println(f"\ngrid with Muon/AdamW = ${mA}%.1f (the value zero interaction implies):")
  println(f"grand mean                ${gm}%.2f")
  println(f"pretrain effect   AdamW ${rowEff(0)}%+.2f   Muon ${rowEff(1)}%+.2f")
  println(f"SFT effect        AdamW ${colEff(0)}%+.2f   Muon ${colEff(1)}%+.2f")
  println(" cell           score  =  mean + pretrain +  SFT  + interaction")
  val names = Vector(Vector("AdamW/AdamW", "AdamW/Muon "), Vector("Muon/AdamW ", "Muon/Muon  "))
  for i <- 0 to 1; j <- 0 to 1 do
    val e = grid(i)(j) - gm - rowEff(i) - colEff(j)
    println(f" ${names(i)(j)}    ${grid(i)(j)}%6.2f  = ${gm}%6.2f  ${rowEff(i)}%+7.2f  ${colEff(j)}%+6.2f  ${e}%+9.2f")
  val paperInter = 0.2
  println(f"|pretrain effect| ${math.abs(rowEff(1))}%.2f and |SFT effect| ${math.abs(colEff(1))}%.2f  vs  the paper's matched-diagonal |interaction| ${paperInter}%.2f")
  println(f"main effects are ${math.abs(rowEff(1)) / paperInter}%.1fx and ${math.abs(colEff(1)) / paperInter}%.1fx the interaction")
```

### Step 2 — run it and read every line

```text
== Step 1: one AdamW step (t = 1), coordinate by coordinate ==
 coord     theta        grad       mhat    sqrt(vhat)    ratio    update
(0,0)     0.5000      1.2000     1.2000     1.200000   1.0000  -0.01050
(0,1)    -0.2000     -0.3000    -0.3000     0.300000  -1.0000   0.01020
(0,2)     0.3000      0.9000     0.9000     0.900000   1.0000  -0.01030
(1,0)     0.1000      0.0040     0.0040     0.004000   1.0000  -0.01010
(1,1)     0.4000      0.0020     0.0020     0.002000   1.0000  -0.01040
(1,2)    -0.6000     -0.0030    -0.0030     0.003000  -1.0000   0.01060
gradient magnitudes span 600x  (max 1.2000, min 0.0020)

== Step 2: one Muon step on the same gradient ==
raw gradient      sigma1=1.5297  sigma2=0.005295  ratio=288.9
after /||G||_F    sigma1=1.0000  sigma2=0.003462  ratio=288.9
NS iteration 1    sigma1=0.7010  sigma2=0.011923  ratio=58.8
NS iteration 2    sigma1=1.1136  sigma2=0.041061  ratio=27.1
NS iteration 3    sigma1=0.7207  sigma2=0.141103  ratio=5.1
NS iteration 4    sigma1=1.0900  sigma2=0.472729  ratio=2.3
NS iteration 5    sigma1=1.1718  sigma2=0.696443  ratio=1.7
orthogonalised O: sigma ratio 1.68 (1.00 = perfectly semi-orthogonal)
per-coordinate Muon update at lr=0.01:
  -0.00546 +0.00137 -0.00410
  -0.00715 -0.00485 +0.00791

== Step 3: a mixed AdamW-Muon optimiser, Muon with probability p ==
p=0.00  realised Muon fraction 0.000  first 20 steps: AAAAAAAAAAAAAAAAAAAA
p=0.25  realised Muon fraction 0.228  first 20 steps: AAAAAAAAAAAAAAMAMAMA
p=0.50  realised Muon fraction 0.492  first 20 steps: AAMMAAMMMAAMAMMAMAMA
p=0.75  realised Muon fraction 0.755  first 20 steps: MMMMMAMMMAAMMMMMMAMM
p=1.00  realised Muon fraction 1.000  first 20 steps: MMMMMMMMMMMMMMMMMMMM

== Step 4: decomposing the pretrain x SFT grid (paper Table 1, 1.2B at 1x Chinchilla) ==
published cells: AdamW/AdamW=15.8  AdamW/Muon=17.2  Muon/Muon=18.8  Muon/AdamW=?
interaction e = (AdamW/AdamW - AdamW/Muon - Muon/AdamW + Muon/Muon) / 4
zero interaction implies Muon/AdamW = 17.4
  if Muon/AdamW = 16.6  ->  interaction = +0.20
  if Muon/AdamW = 17.4  ->  interaction = +0.00
  if Muon/AdamW = 18.2  ->  interaction = -0.20

grid with Muon/AdamW = 17.4 (the value zero interaction implies):
grand mean                17.30
pretrain effect   AdamW -0.80   Muon +0.80
SFT effect        AdamW -0.70   Muon +0.70
 cell           score  =  mean + pretrain +  SFT  + interaction
 AdamW/AdamW     15.80  =  17.30    -0.80   -0.70      +0.00
 AdamW/Muon      17.20  =  17.30    -0.80   +0.70      +0.00
 Muon/AdamW      17.40  =  17.30    +0.80   -0.70      -0.00
 Muon/Muon       18.80  =  17.30    +0.80   +0.70      +0.00
|pretrain effect| 0.80 and |SFT effect| 0.70  vs  the paper's matched-diagonal |interaction| 0.20
main effects are 4.0x and 3.5x the interaction
```

### Reading the output

**Block 1 — the AdamW step.** Columns: `theta` is the current weight, `grad` its gradient, `mhat` the bias-corrected first moment, `sqrt(vhat)` the bias-corrected second moment's square root, `ratio` = mhat/√v̂ (this is the per-coordinate direction AdamW takes, and it is bounded), `update` the actual change applied. What to watch: if `update` barely moves while `grad` varies by orders of magnitude, the optimiser is ignoring gradient size.

| coord | grad | ratio | update |
|---|---|---|---|
| (0,0) | 1.2000 | 1.0000 | −0.01050 |
| (1,1) | 0.0020 | 1.0000 | −0.01040 |
| (1,2) | −0.0030 | −1.0000 | +0.01060 |

Trace (1,1): m̂ = 0.1·0.0020 / 0.1 = 0.0020; √v̂ = √(0.05·0.0020² / 0.05) = 0.002000; ratio = 0.0020 / 0.002000 = 1.0000; update = −0.01·(1.0000 + 0.1·0.4000) = −0.01·1.0400 = −0.01040. The gradient's *size* has vanished from the answer; only its sign and the weight decay survive.

**Verdict:** at t = 1 AdamW is sign descent with a decay pull. Across coordinates whose gradients differ by 600×, the steps differ by 5%.

**Block 2 — the Muon step.** `sigma1` and `sigma2` are the update matrix's singular values; `ratio` is σ₁/σ₂, and a ratio near 1.0 means the update treats all directions equally. Dividing by ‖G‖_F changes the scale (σ₁: 1.5297 → 1.0000) but not the ratio (288.9 both times) — normalisation alone orthogonalises nothing. The five NS iterations do: σ₂ climbs 0.003462 → 0.011923 → 0.041061 → 0.141103 → 0.472729 → 0.696443, roughly ×3.4 per step at first, which is exactly the leading coefficient a = 3.4445 acting on a small singular value (3.4445 × 0.003462 = 0.011925, against the printed 0.011923 — the cubic and quintic terms are negligible while σ is tiny). The oscillation in σ₁ (1.0 → 0.70 → 1.11 → 0.72 → 1.09 → 1.17) is the quintic polynomial overshooting around its fixed point, which is why the final ratio is 1.68 and not 1.00.

**Verdict:** orthogonalisation is not cosmetic. The weak direction's share of the step grows by a factor of 0.696443/0.003462 ≈ 201, so Muon moves the layer somewhere AdamW's update barely went.

**Block 3 — the mixing dial.** Each line is one value of p; `realised Muon fraction` is how many of 2000 steps actually took a Muon update, and the 20-character string shows the first steps as A (AdamW) or M (Muon). At p = 0.25 the realised fraction is 0.228, at p = 0.5 it is 0.492 — sampling noise of a couple of percent over 2000 draws. The point is that p interpolates continuously, so "mismatch" becomes a number instead of a yes/no.

**Verdict:** the paper's method of mixing optimisers by sampling per step is a three-line change to a training loop, which is why they could sweep mismatch degrees rather than just test the two corners.

**Block 4 — the decomposition.** Columns: `score` is the SFT benchmark average, `mean` the grand mean of the grid, `pretrain` the row effect, `SFT` the column effect, `interaction` the residual that depends on the *combination*. The interaction is the only term that can represent a mismatch penalty; a small one means the stages are separable. Trace the grand mean: (15.80 + 17.20 + 17.40 + 18.80)/4 = 69.20/4 = 17.30. Pretrain effect for Muon: (17.40 + 18.80)/2 − 17.30 = 18.10 − 17.30 = +0.80. SFT effect for Muon: (17.20 + 18.80)/2 − 17.30 = 18.00 − 17.30 = +0.70. Residual for AdamW/AdamW: 15.80 − 17.30 − (−0.80) − (−0.70) = 15.80 − 15.80 = 0.00.

Three of these cells are the paper's (15.8, 17.2, 18.8); the fourth is not among the numbers quoted here, so the lab does not invent it — it inverts the question. The residual of a 2×2 grid is e = (15.8 − 17.2 − x + 18.8)/4 = (17.4 − x)/4, so the paper's own reported matched-diagonal residuals of about ±0.2 pin the missing cell to 16.6 ≤ x ≤ 18.2, and x = 17.4 is the zero-interaction value.

**Verdict:** under the paper's reported residual size, the pretrain and SFT main effects (0.80 and 0.70 points) are 4.0× and 3.5× the mismatch term (0.20). Which optimiser you use at each stage matters; whether the two agree does not.

![Absolute size of each term in the decomposition](assets/2026-12-08-2-chart-3.png)

*Figure 5: the two main effects against the interaction residual the paper reports for its matched-diagonal SFT cells. Generated from the lab output of Step 4.*

### Cause → consequence
1. **Cause:** AdamW normalises each coordinate by its own gradient history, while Muon normalises the whole matrix to be semi-orthogonal (Figure 1).
2. **Mechanism:** the two rules therefore distribute a step differently across a layer's singular directions — the lab shows the weak direction's weight rising ~201× under orthogonalisation.
3. **Consequence:** a model's weights really are shaped by the optimiser that trained them, so a mismatch penalty was a reasonable hypothesis; the paper tested it as an interaction term and found it small — "we find little evidence of a meaningful optimizer mismatch penalty" (Zhao et al., arXiv:2610.22650, October 2026).
4. **In practice:** when you pick a fine-tuning or RL recipe for someone else's base model, choose the optimiser on its own merits and on your own eval, not on what the base model was pretrained with — and keep an eye on forgetting of the original distribution, which is the one thing matching does help, per the paper's own caveat.

## Self-check
1. Why do a gradient of 1.2 and a gradient of 0.002 produce almost the same AdamW update on the first step, and what does that say about how AdamW sees a weight matrix? <details><summary>Answer</summary>At t = 1 the bias corrections cancel the (1−β) factors exactly: m̂ = g and v̂ = g², so m̂/√v̂ = g/|g| = ±1 whatever the magnitude. The step is −lr·(±1 + wd·θ): in the lab, −0.01050 for g = 1.2 and −0.01040 for g = 0.0020, differing only through the weight decay term. AdamW therefore treats the matrix as independent coordinates and uses only the sign of each — it never sees the matrix's joint geometry, which is exactly the information Muon's orthogonalisation acts on.</details>
2. The paper publishes three cells of the 1.2B SFT grid — 15.8, 17.2 and 18.8 — but not Muon-pretrain with AdamW-SFT. What range must that missing cell lie in for the paper's reported interaction magnitude to hold, and how do you get there? <details><summary>Answer</summary>For a 2×2 grid the interaction residual is e = (y₁₁ − y₁₂ − y₂₁ + y₂₂)/4 = (15.8 − 17.2 − x + 18.8)/4 = (17.4 − x)/4. The paper's matched-diagonal residuals in SFT are about −0.2 and +0.2, so |e| ≤ 0.2 gives |17.4 − x| ≤ 0.8, i.e. 16.6 ≤ x ≤ 18.2, with x = 17.4 the zero-interaction value. Any value in that band leaves the main effects (0.80 for pretrain, 0.70 for SFT) three to four times larger than the interaction.</details>
3. You are handed a 14B base model pretrained with AdamW and asked to fine-tune it. What does this paper license you to do, and what does it explicitly not promise? <details><summary>Answer</summary>It licenses you to choose the SFT or RL optimiser independently of the pretraining one — "post-training optimizer selection can be made largely independently of the pretraining optimizer" — and on open-weight models Muon gave the higher benchmark average in five of six settings, with Qwen's differences small against seed variation and math RLVR comparable between the two. It does not promise that Muon wins (several gaps are within seed noise, so you still need your own eval), and it does not say matching is pointless: matching optimisers reduced forgetting of the pretraining distribution, it just did not raise benchmark scores.</details>

## Sources
- [The Ephemeral Cost of Switching Optimizers Across LLM Training Stages](https://arxiv.org/abs/2610.22650) — Xinyu Zhao, Davis Wertheimer, Ashutosh Sharma, Rameswar Panda, Paul Pu Liang (MIT and MIT-IBM Watson AI Lab), October 2026 (arXiv:2610.22650) — the abstract and author list; the claim that there is little evidence of a mismatch penalty; accessed 2026-12-08.
- [The Ephemeral Cost of Switching Optimizers Across LLM Training Stages (PDF)](https://arxiv.org/pdf/2610.22650) — same authors, October 2026 — the method (mixed AdamW-Muon optimisers selected per step with probability p), the Table 1 numbers 15.8 / 17.2 / 18.8, the interaction and main-effect ranges, the open-weight and RLVR results, and the practitioner conclusion; accessed 2026-12-08.
- [Muon: An optimizer for hidden layers in neural networks](https://kellerjordan.github.io/posts/muon/) — Keller Jordan, Yuchen Jin, Vlado Boza, Jiacheng You, Franz Cesista, Laker Newhouse, Jeremy Bernstein, 8 December 2024 — Muon's definition, the Newton–Schulz orthogonalisation and its coefficients (3.4445, −4.7750, 2.0315), the five iterations and `eps=1e-7`, the 35% training-speed figure, and the rule that AdamW handles embeddings and the classifier head; accessed 2026-12-08.

## Next on this track
Fresh lessons sit outside the ladder; next on AI / ML foundations: **Regularisation: weight decay, dropout, early stopping** (rung 17 of 38, Intermediate).
