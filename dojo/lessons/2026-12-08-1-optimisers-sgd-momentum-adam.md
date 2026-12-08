---
id: 2026-12-08-1
date: 2026-12-08
day: 53
slot: core
track: ai-ml
domain: ai-ml
rung: ai-ml-16
level: I
title: 'Optimisers: SGD, momentum, Adam'
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-08T06:53:46Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: 'CS231n notes — Neural Networks Part 3: Learning and Evaluation'
  url: https://cs231n.github.io/neural-networks-3/
- title: 'Kingma & Ba — Adam: A Method for Stochastic Optimization (2014)'
  url: https://arxiv.org/abs/1412.6980
- title: PyTorch documentation — torch.optim
  url: https://pytorch.org/docs/stable/optim.html
---
# Optimisers: SGD, momentum, Adam

> AI / ML foundations · Intermediate · ~25 min · rung 16 of 38 · needs: Gradient descent in many variables: fitting linear regression (ai-ml-07); Tensors and autograd with candle: a training loop in Rust (ai-ml-14)

## Why this matters
The optimiser is the line of your training loop you will change most often, and the one whose constants you are most likely to copy from someone else's config without knowing what they do. Every number in `AdamW(lr=3e-4, betas=(0.9, 0.95), eps=1e-8, weight_decay=0.1)` is a decision about how much of the past to remember and how far to trust the gradient in front of you. This rung turns those five numbers into mechanism, so that when a loss curve plateaus, oscillates or blows up in the first hundred steps, you can name the term responsible instead of trying another seed.

## The idea

### The shape that breaks plain gradient descent

Plain gradient descent is one line: `p ← p − lr · g`. The trouble is that the gradient points in the direction of steepest ascent **locally**, and real loss surfaces are long, narrow valleys. There the steepest direction is mostly *across* the valley — back towards the floor — and only slightly *along* it, towards the minimum. Most of each step is spent bouncing between the walls.

The standard test case is the **Rosenbrock function**, `f(x, y) = (1 − x)² + 100 (y − x²)²`, whose minimum is `f(1, 1) = 0` and whose floor is the parabola `y = x²`. The factor `100` makes the walls roughly a hundred times steeper than the floor is sloped. Differentiating gives

`∂f/∂x = −2(1 − x) − 400x(y − x²)` and `∂f/∂y = 200(y − x²)`,

so at the starting point `(−1.5, 2.0)` the gradient is `(−155, −50)`: the "`y` is 0.25 below the floor" term contributes 150 of that 155, and the "walk towards `x = 1`" term contributes 5. Descent fixes the vertical error first and travels along the valley almost as an afterthought.

### Momentum: carry a velocity, not just a step

Momentum replaces the single step with a running **velocity**: `v ← μ · v − lr · g`, then `p ← p + v`, with `μ` typically `0.9`. The "heavy ball" reading is that `−lr · g` is a force on a ball with friction `1 − μ`. Two consequences follow from the geometric series. Along a direction where the gradient keeps its sign, the velocity builds to `lr · |g| / (1 − μ)` — at `μ = 0.9`, **ten times** a plain SGD step. Across a direction where the gradient flips sign each step, consecutive contributions cancel inside `v`, so the zig-zag is damped rather than amplified.

```scala
// fragment from the lab program, demo A
val sgd = Sgd(1e-3)
val mom = Momentum(1e-3, 0.9)
var a = p0
var b = p0
for i <- 1 to 6 do
  a = sgd.step(a, grad(a))
  b = mom.step(b, grad(b))
  println(f"A step=$i  sgd.x=${a._1}%+9.5f  mom.x=${b._1}%+9.5f  " +
          f"mom.v_x=${mom.velocity._1}%+9.5f")
```

```text
A step=1  sgd.x= -1.34500  mom.x= -1.34500  mom.v_x= +0.15500
A step=2  sgd.x= -1.46995  mom.x= -1.33045  mom.v_x= +0.01455
A step=3  sgd.x= -1.37155  mom.x= -1.45996  mom.v_x= -0.12950
A step=4  sgd.x= -1.45044  mom.x= -1.48815  mom.v_x= -0.02819
A step=5  sgd.x= -1.38713  mom.x= -1.35984  mom.v_x= +0.12830
A step=6  sgd.x= -1.43735  mom.x= -1.31804  mom.v_x= +0.04180
```

`sgd.x` goes `−1.345`, `−1.470`, `−1.372`, `−1.450`: forward, back, forward, back, net progress near zero. That is the zig-zag. At step 2 both optimisers sit at the same point and see the same `g_x = +124.955`, so SGD moves `−0.124955`; momentum computes `v = 0.9 × 0.155 − 0.124955 = +0.014545` and keeps creeping forward, because the stored velocity outweighs the reversal.

**Nesterov momentum** is the one-line variant: evaluate the gradient at the *lookahead* point `p + μ · v` rather than at `p`. The ball sees the far wall before it hits it, so the correction arrives a step earlier and the overshoot shrinks (CS231n, "Neural Networks Part 3", §"Nesterov Momentum").

```mermaid
flowchart TD
  G["gradient g at the current point"] --> D{"what does the optimiser remember?"}
  D -->|"nothing"| S["SGD: step = -lr*g"]
  D -->|"a velocity v"| M["momentum: v = mu*v - lr*g, step = v"]
  D -->|"a mean square s"| R["RMSProp: s = rho*s + (1-rho)*g*g"]
  D -->|"both m and s"| A["Adam: m and s together"]
  S --> P["new parameters p"]
  M --> P
  R --> P
  A --> P
  P --> N["next gradient"]
```

*Figure 1: the same skeleton with different memory. SGD keeps nothing, so its step is proportional to the gradient; momentum keeps a velocity and accumulates along consistent directions; RMSProp keeps a mean square per coordinate and normalises; Adam keeps both. Source: the update rules implemented in this lesson's lab program.*

### Per-parameter step sizes: Adagrad, then RMSProp

Momentum fixes the *direction* problem. It does nothing about parameters whose gradients live on wildly different scales — in a real network, every layer compared with every other. **Adagrad** gives each coordinate its own step size by accumulating squared gradients: `s ← s + g²` elementwise, then `p ← p − lr · g / (√s + ε)`. A coordinate with large gradients accumulates a large `s` and gets a small step. Its flaw: `s` only grows, so the effective learning rate decays monotonically to zero and training stalls. **RMSProp** swaps the running sum for a running average that forgets, `s ← ρ · s + (1 − ρ) · g²` with `ρ` around `0.9`–`0.999`, so `s` tracks recent magnitude and the step size can rise again when the terrain changes (CS231n, "Neural Networks Part 3", §"Per-parameter adaptive learning rate methods").

The effect is not subtle: after dividing by `√s`, the step is roughly `lr` per coordinate *regardless of the gradient's size*.

```scala
// fragment from the lab program, demo B — p0 is (-1.5, 2.0)
val g0 = grad(p0)
val sB = Sgd(1e-3).step(p0, g0)
val aB = Adam(1e-2).step(p0, g0)
println(f"B grad      = (${g0._1}%+9.4f, ${g0._2}%+9.4f)")
println(f"B sgd  move = (${sB._1 - p0._1}%+9.6f, ${sB._2 - p0._2}%+9.6f)")
println(f"B adam move = (${aB._1 - p0._1}%+9.6f, ${aB._2 - p0._2}%+9.6f)")
```

```text
B grad      = (-155.0000,  -50.0000)
B sgd  move = (+0.155000, +0.050000)
B adam move = (+0.010000, +0.010000)
```

SGD's two components are in the ratio 155 : 50, the gradient's own ratio. Adam moves `+0.01` in **both** — exactly `lr`, in the direction of the sign of the gradient. On the first step the algebra is exact: `m̂ = g` and `√ŝ = |g|`, so the step is `−lr · sign(g)`. That is the most useful single fact about Adam: it is close to a sign-of-the-gradient method with a speed limit of `lr` per parameter per step. Hence its much smaller learning rates, and hence it neither stalls on flat ground nor explodes on a cliff.

### Adam: both memories, plus a correction for starting at zero

Adam keeps a first moment `m` (momentum) and a second moment `s` (RMSProp).

> "The method is straightforward to implement and is based on adaptive estimates of lower-order moments of the gradients."
> — Diederik P. Kingma & Jimmy Lei Ba, *Adam: A Method for Stochastic Optimization*, 2015, https://arxiv.org/abs/1412.6980

Per coordinate: (1) `m ← β₁ · m + (1 − β₁) · g`; (2) `s ← β₂ · s + (1 − β₂) · g²`; (3) `m̂ ← m / (1 − β₁ᵗ)` and `ŝ ← s / (1 − β₂ᵗ)`; (4) `p ← p − lr · m̂ / (√ŝ + ε)`. The paper notes that "the name Adam is derived from adaptive moment estimation".

Step 3 is the **bias correction**, needed because `m` and `s` start at zero: at `t = 1`, `m` is only `0.1 × g` and `s` only `0.001 × g²`. Dividing by `1 − β₁ᵗ` and `1 − β₂ᵗ` undoes exactly that shrinkage.

> "In algorithm 1 we therefore divide by this term to correct the initialization bias."
> — Diederik P. Kingma & Jimmy Lei Ba, *Adam: A Method for Stochastic Optimization*, 2015, https://arxiv.org/abs/1412.6980

The two biases do not cancel, and the direction of the error surprises people:

```scala
// fragment from the lab program, demo C — a constant gradient, so the truth is known
val ad = Adam(1e-2)
var q: P = (0.0, 0.0)
for i <- 1 to 3 do
  q = ad.step(q, (0.1, 0.0))
  val ((mx, _), (sx, _), t) = ad.state
  val corrected = -1e-2 * (mx / (1 - pow(0.9, t))) / (sqrt(sx / (1 - pow(0.999, t))) + 1e-8)
  val raw = -1e-2 * mx / (sqrt(sx) + 1e-8)
  println(f"C t=$t  m=$mx%.6f  m_hat=${mx / (1 - pow(0.9, t))}%.6f  s=$sx%.8f  " +
          f"s_hat=${sx / (1 - pow(0.999, t))}%.6f  step=$corrected%+.6f  " +
          f"step_if_uncorrected=$raw%+.6f  ratio=${raw / corrected}%.3f")
```

```text
C t=1  m=0.010000  m_hat=0.100000  s=0.00001000  s_hat=0.010000  step=-0.010000  step_if_uncorrected=-0.031623  ratio=3.162
C t=2  m=0.019000  m_hat=0.100000  s=0.00001999  s_hat=0.010000  step=-0.010000  step_if_uncorrected=-0.042496  ratio=4.250
C t=3  m=0.027100  m_hat=0.100000  s=0.00002997  s_hat=0.010000  step=-0.010000  step_if_uncorrected=-0.049502  ratio=4.950
```

With a constant gradient of `0.1` the corrected `m̂` is `0.100000` at every `t` — the correction is exact. The uncorrected step is **larger**, by 3.16× at `t = 1`, because the second moment is shrunk harder than the first: the ratio is `√(1 − β₂ᵗ) / (1 − β₁ᵗ)`, which is `√0.001 / 0.1 = 0.316`. Bias correction is therefore a built-in warmup, which is why Adam variants that drop it need an explicit warmup schedule to stay stable.

The paper's recommended constants are the ones nearly every framework ships as defaults:

> "Good default settings for the tested machine learning problems are α = 0.001, β1 = 0.9, β2 = 0.999" …
> — Diederik P. Kingma & Jimmy Lei Ba, *Adam: A Method for Stochastic Optimization*, 2015, https://arxiv.org/abs/1412.6980

The same caption gives `ε = 10⁻⁸`. `ε` is not a tuning knob; it stops a coordinate whose gradient has been zero from dividing by zero. `β₂ = 0.999` averages the second moment over roughly the last thousand steps — deliberately slow, since a jittery per-coordinate scale would make step sizes jitter too.

### AdamW: take the decay out of the adaptive path

Weight decay shrinks parameters towards zero each step. The classical route is to add `½ λ ‖p‖²` to the loss, which adds `λ · p` to the gradient — with plain SGD, identical to multiplying `p` by `(1 − lr·λ)` every step. With Adam it is **not**: that added `λ · p` flows through `m` and `s` and is divided by `√ŝ`, so parameters with large gradients get their decay divided down, and the ones you most wanted to regularise are decayed least.

> "L2 regularization and weight decay are not identical." […] "Adam generalizes substantially better with decoupled weight decay than with L2 regularization"
> — Ilya Loshchilov & Frank Hutter, *Decoupled Weight Decay Regularization*, arXiv:1711.05101 (2017), https://arxiv.org/abs/1711.05101

Their fix is "decoupling the weight decay from the optimization steps taken w.r.t. the loss function" (Loshchilov & Hutter, arXiv:1711.05101, abstract): leave the gradient alone and subtract `lr · wd · p` from the parameter directly, after the adaptive step. In code that is one extra term, and it is why PyTorch ships `Adam` and `AdamW` as separate entries in its algorithms table (PyTorch docs, `torch.optim`, "Algorithms").

```mermaid
flowchart TD
  G["gradient g at step t"] --> M1["m = b1*m + (1-b1)*g"]
  G --> V1["s = b2*s + (1-b2)*g*g"]
  M1 --> MH["m_hat = m / (1 - b1^t)"]
  V1 --> SH["s_hat = s / (1 - b2^t)"]
  MH --> U["update = lr_t * m_hat / (sqrt(s_hat) + eps)"]
  SH --> U
  U --> W["AdamW adds a second term: lr_t * wd * p"]
  W --> P["p = p - update - decay"]
```

*Figure 2: one Adam step, with AdamW's extra term. The decay branch never touches `m` or `s`; it is subtracted from the parameter after the adaptive update, which is the whole content of the word "decoupled". Source: Algorithm 1 of Kingma & Ba, https://arxiv.org/abs/1412.6980, with the decoupled term from Loshchilov & Hutter, https://arxiv.org/abs/1711.05101.*

### Schedules, and why the learning rate goes first

`lr` need not be constant. A **schedule** multiplies it by a step-dependent factor, and three shapes cover almost everything. **Step decay** cuts `lr` by a fixed factor at fixed milestones (`×0.1` every 30 epochs). **Cosine decay** glides from the base rate to zero along `0.5·(1 + cos(π·t/T))`, with no cliffs. **Warmup** does the opposite at the start, ramping `lr` from near zero to the base rate over the first few hundred steps, so the earliest updates — taken when the second-moment estimates rest on a handful of samples — stay small. The two are almost always composed, warmup then cosine (PyTorch docs, `torch.optim`, "How to adjust learning rate").

```scala
// fragment from the lab program, demo D
def cosineWarmup(total: Int, warmup: Int)(t: Int): Double =
  if t <= warmup then t.toDouble / warmup
  else 0.5 * (1 + cos(Pi * (t - warmup).toDouble / (total - warmup)))

val sch = cosineWarmup(steps, 100)   // steps = 2000
for t <- Seq(1, 50, 100, 600, 1050, 1500, 2000) do
  println(f"D t=$t%5d  mult=${sch(t)}%.4f  lr=${1e-2 * sch(t)}%.6f")
```

```text
D t=    1  mult=0.0100  lr=0.000100
D t=   50  mult=0.5000  lr=0.005000
D t=  100  mult=1.0000  lr=0.010000
D t=  600  mult=0.8386  lr=0.008386
D t= 1050  mult=0.5000  lr=0.005000
D t= 1500  mult=0.1614  lr=0.001614
D t= 2000  mult=0.0000  lr=0.000000
```

The multiplier climbs linearly to `1.0` at step 100, then falls as a cosine, passing exactly `0.5` at the midpoint of the decay phase (step 1050) and `0.0` at step 2000. Note that last row: a cosine schedule run to its end spends its final steps barely moving — useful once you have converged and want to stop bouncing, expensive when you have not.

**The trade-off.** Adaptive methods buy insensitivity: Adam at `lr = 1e-3` trains almost anything to *somewhere*, which is why AdamW with warmup and cosine decay is the standard Transformer pretraining recipe. You pay in memory — two extra tensors the size of the model — and in the implicit regularisation that plain SGD's noisy, curvature-proportional steps provide, which is why SGD with momentum is still competitive for convolutional vision models. The lab shows the rest of the bill: on a well-conditioned deterministic problem Adam's speed limit of `lr` per step makes it *slower* than momentum, and no schedule rescues a learning rate that was wrong to begin with.

## Lab
This lab answers one question: given a fixed budget of 2000 steps down a narrow valley, which of SGD, SGD-with-momentum and Adam actually arrives — and do AdamW's decoupled decay and a cosine schedule with warmup help or hurt?

### Step 1 — write the three update rules by hand

Each optimiser is a small class holding its own state, so you can read the update instead of trusting a library. Save this as `Lab.scala` and run it with `scala Lab.scala` (Scala 3.3, standard library only).

```scala
// file: Lab.scala
import scala.math.*

type P = (Double, Double)

/** Rosenbrock: f(x,y) = (1-x)^2 + 100(y-x^2)^2. Minimum 0 at (1,1). */
def f(p: P): Double =
  val (x, y) = p
  (1 - x) * (1 - x) + 100 * (y - x * x) * (y - x * x)

/** Analytic gradient of f. */
def grad(p: P): P =
  val (x, y) = p
  (-2 * (1 - x) - 400 * x * (y - x * x), 200 * (y - x * x))

def dist(p: P): Double = hypot(p._1 - 1.0, p._2 - 1.0)

trait Opt:
  def name: String
  def step(p: P, g: P): P

final class Sgd(lr: Double) extends Opt:
  val name = "SGD"
  def step(p: P, g: P): P = (p._1 - lr * g._1, p._2 - lr * g._2)

final class Momentum(lr: Double, mu: Double, sched: Int => Double = _ => 1.0) extends Opt:
  val name = s"momentum-$mu"
  private var v: P = (0.0, 0.0)
  private var t = 0
  def velocity: P = v
  def step(p: P, g: P): P =
    t += 1
    val a = lr * sched(t)
    v = (mu * v._1 - a * g._1, mu * v._2 - a * g._2)
    (p._1 + v._1, p._2 + v._2)

final class Adam(lr: Double, b1: Double = 0.9, b2: Double = 0.999,
                 eps: Double = 1e-8, wd: Double = 0.0,
                 sched: Int => Double = _ => 1.0) extends Opt:
  val name = if wd > 0 then s"AdamW-wd$wd" else "Adam"
  private var m: P = (0.0, 0.0)
  private var s: P = (0.0, 0.0)
  private var t = 0
  def state: (P, P, Int) = (m, s, t)
  def step(p: P, g: P): P =
    t += 1
    m = (b1 * m._1 + (1 - b1) * g._1, b1 * m._2 + (1 - b1) * g._2)
    s = (b2 * s._1 + (1 - b2) * g._1 * g._1, b2 * s._2 + (1 - b2) * g._2 * g._2)
    val mh = (m._1 / (1 - pow(b1, t)), m._2 / (1 - pow(b1, t)))
    val sh = (s._1 / (1 - pow(b2, t)), s._2 / (1 - pow(b2, t)))
    val a = lr * sched(t)
    // AdamW: the decay term is subtracted from the parameter, never mixed into m or v.
    (p._1 - a * mh._1 / (sqrt(sh._1) + eps) - a * wd * p._1,
     p._2 - a * mh._2 / (sqrt(sh._2) + eps) - a * wd * p._2)

/** Cosine decay with linear warmup, as a multiplier on the base learning rate. */
def cosineWarmup(total: Int, warmup: Int)(t: Int): Double =
  if t <= warmup then t.toDouble / warmup
  else 0.5 * (1 + cos(Pi * (t - warmup).toDouble / (total - warmup)))

/** Run `steps` updates from `p0`, printing a row every `every` steps. */
def run(o: Opt, p0: P, steps: Int, every: Int, tag: String): P =
  var p = p0
  def row(i: Int): Unit =
    println(f"$tag%-4s ${o.name}%-14s step=$i%5d x=${p._1}%+9.5f y=${p._2}%+9.5f " +
            f"f=${f(p)}%11.4e dist=${dist(p)}%11.4e")
  row(0)
  for i <- 1 to steps do
    p = o.step(p, grad(p))
    if i % every == 0 then row(i)
  p

/** Final distance after `steps`, or NaN if the iterate blew up. */
def finalDist(mk: () => Opt, p0: P, steps: Int): Double =
  val o = mk()
  var p = p0
  var i = 0
  var dead = false
  while i < steps && !dead do
    p = o.step(p, grad(p))
    if !p._1.isFinite || !p._2.isFinite then dead = true
    i += 1
  if dead then Double.NaN else dist(p)

@main def lab(): Unit =
  val p0: P = (-1.5, 2.0)
  val steps = 2000

  println("== A: heavy ball. SGD vs momentum, x coordinate, first 6 steps ==")
  val sgd = Sgd(1e-3)
  val mom = Momentum(1e-3, 0.9)
  var a = p0
  var b = p0
  for i <- 1 to 6 do
    a = sgd.step(a, grad(a))
    b = mom.step(b, grad(b))
    println(f"A step=$i  sgd.x=${a._1}%+9.5f  mom.x=${b._1}%+9.5f  " +
            f"mom.v_x=${mom.velocity._1}%+9.5f")

  println("== B: one step from (-1.5, 2.0). Raw gradient vs what each optimiser moves ==")
  val g0 = grad(p0)
  val sB = Sgd(1e-3).step(p0, g0)
  val aB = Adam(1e-2).step(p0, g0)
  println(f"B grad      = (${g0._1}%+9.4f, ${g0._2}%+9.4f)")
  println(f"B sgd  move = (${sB._1 - p0._1}%+9.6f, ${sB._2 - p0._2}%+9.6f)")
  println(f"B adam move = (${aB._1 - p0._1}%+9.6f, ${aB._2 - p0._2}%+9.6f)")

  println("== C: bias correction. Adam fed a constant gradient (0.1, 0.0) ==")
  val ad = Adam(1e-2)
  var q: P = (0.0, 0.0)
  for i <- 1 to 3 do
    q = ad.step(q, (0.1, 0.0))
    val ((mx, _), (sx, _), t) = ad.state
    val corrected = -1e-2 * (mx / (1 - pow(0.9, t))) / (sqrt(sx / (1 - pow(0.999, t))) + 1e-8)
    val raw = -1e-2 * mx / (sqrt(sx) + 1e-8)
    println(f"C t=$t  m=$mx%.6f  m_hat=${mx / (1 - pow(0.9, t))}%.6f  s=$sx%.8f  " +
            f"s_hat=${sx / (1 - pow(0.999, t))}%.6f  step=$corrected%+.6f  " +
            f"step_if_uncorrected=$raw%+.6f  ratio=${raw / corrected}%.3f")

  println("== D: cosine schedule, 2000 steps, 100 warmup. Multiplier on lr=0.01 ==")
  val sch = cosineWarmup(steps, 100)
  for t <- Seq(1, 50, 100, 600, 1050, 1500, 2000) do
    println(f"D t=$t%5d  mult=${sch(t)}%.4f  lr=${1e-2 * sch(t)}%.6f")

  println("== step2: 2000 steps from (-1.5, 2.0), distance to (1,1) every 500 ==")
  run(Sgd(1e-3), p0, steps, 500, "s2")
  run(Momentum(1e-3, 0.9), p0, steps, 500, "s2")
  run(Adam(1e-2), p0, steps, 500, "s2")

  println("== step3: the same three paths in the (x, y) plane, dense early then every 200 ==")
  val o1 = Sgd(1e-3); val o2 = Momentum(1e-3, 0.9); val o3 = Adam(1e-2)
  var p1 = p0; var p2 = p0; var p3 = p0
  def trio(i: Int): Unit =
    println(f"s3 step=$i%5d  sgd=(${p1._1}%+7.4f,${p1._2}%+7.4f)  " +
            f"mom=(${p2._1}%+7.4f,${p2._2}%+7.4f)  adam=(${p3._1}%+7.4f,${p3._2}%+7.4f)")
  val marks = Set(25, 50, 75, 100, 150, 200, 400, 600, 800, 1000, 1200, 1400, 1600, 1800, 2000)
  trio(0)
  for i <- 1 to steps do
    p1 = o1.step(p1, grad(p1)); p2 = o2.step(p2, grad(p2)); p3 = o3.step(p3, grad(p3))
    if marks(i) then trio(i)

  println("== step4: AdamW decoupled decay, then Adam under the cosine schedule ==")
  run(Adam(1e-2, wd = 0.01), p0, steps, 500, "s4")
  run(Adam(1e-2, sched = cosineWarmup(steps, 100)), p0, steps, 500, "s4")

  println("== step5: learning-rate sweep, 2000 steps, final distance to (1,1) ==")
  println("s5 Adam            lr      plain       cosine+warmup100")
  for lr <- Seq(1e-2, 3e-2, 5e-2, 1e-1) do
    val plain = finalDist(() => Adam(lr), p0, steps)
    val sched2 = finalDist(() => Adam(lr, sched = cosineWarmup(steps, 100)), p0, steps)
    println(f"s5 Adam        $lr%.3f  $plain%11.4e  $sched2%11.4e")
  println("s5 momentum 0.9    lr      plain       cosine+warmup100   cosine-no-warmup")
  for lr <- Seq(1e-3, 2e-3, 3e-3) do
    val plain = finalDist(() => Momentum(lr, 0.9), p0, steps)
    val sched2 = finalDist(() => Momentum(lr, 0.9, cosineWarmup(steps, 100)), p0, steps)
    val nowarm = finalDist(() => Momentum(lr, 0.9, t => 0.5 * (1 + cos(Pi * t / steps.toDouble))), p0, steps)
    println(f"s5 momentum    $lr%.3f  $plain%11.4e  $sched2%11.4e       $nowarm%11.4e")
```

### Step 2 — run it

```text
== A: heavy ball. SGD vs momentum, x coordinate, first 6 steps ==
A step=1  sgd.x= -1.34500  mom.x= -1.34500  mom.v_x= +0.15500
A step=2  sgd.x= -1.46995  mom.x= -1.33045  mom.v_x= +0.01455
A step=3  sgd.x= -1.37155  mom.x= -1.45996  mom.v_x= -0.12950
A step=4  sgd.x= -1.45044  mom.x= -1.48815  mom.v_x= -0.02819
A step=5  sgd.x= -1.38713  mom.x= -1.35984  mom.v_x= +0.12830
A step=6  sgd.x= -1.43735  mom.x= -1.31804  mom.v_x= +0.04180
== B: one step from (-1.5, 2.0). Raw gradient vs what each optimiser moves ==
B grad      = (-155.0000,  -50.0000)
B sgd  move = (+0.155000, +0.050000)
B adam move = (+0.010000, +0.010000)
== C: bias correction. Adam fed a constant gradient (0.1, 0.0) ==
C t=1  m=0.010000  m_hat=0.100000  s=0.00001000  s_hat=0.010000  step=-0.010000  step_if_uncorrected=-0.031623  ratio=3.162
C t=2  m=0.019000  m_hat=0.100000  s=0.00001999  s_hat=0.010000  step=-0.010000  step_if_uncorrected=-0.042496  ratio=4.250
C t=3  m=0.027100  m_hat=0.100000  s=0.00002997  s_hat=0.010000  step=-0.010000  step_if_uncorrected=-0.049502  ratio=4.950
== D: cosine schedule, 2000 steps, 100 warmup. Multiplier on lr=0.01 ==
D t=    1  mult=0.0100  lr=0.000100
D t=   50  mult=0.5000  lr=0.005000
D t=  100  mult=1.0000  lr=0.010000
D t=  600  mult=0.8386  lr=0.008386
D t= 1050  mult=0.5000  lr=0.005000
D t= 1500  mult=0.1614  lr=0.001614
D t= 2000  mult=0.0000  lr=0.000000
== step2: 2000 steps from (-1.5, 2.0), distance to (1,1) every 500 ==
s2   SGD            step=    0 x= -1.50000 y= +2.00000 f= 1.2500e+01 dist= 2.6926e+00
s2   SGD            step=  500 x= -1.11287 y= +1.24637 f= 4.4705e+00 dist= 2.1272e+00
s2   SGD            step= 1000 x= -0.66028 y= +0.44396 f= 2.7629e+00 dist= 1.7509e+00
s2   SGD            step= 1500 x= +0.19776 y= +0.03640 f= 6.4432e-01 dist= 1.2538e+00
s2   SGD            step= 2000 x= +0.55889 y= +0.31017 f= 1.9506e-01 dist= 8.1881e-01
s2   momentum-0.9   step=    0 x= -1.50000 y= +2.00000 f= 1.2500e+01 dist= 2.6926e+00
s2   momentum-0.9   step=  500 x= +0.93348 y= +0.87110 f= 4.4332e-03 dist= 1.4505e-01
s2   momentum-0.9   step= 1000 x= +0.99246 y= +0.98495 f= 5.6897e-05 dist= 1.6829e-02
s2   momentum-0.9   step= 1500 x= +0.99907 y= +0.99813 f= 8.7017e-07 dist= 2.0868e-03
s2   momentum-0.9   step= 2000 x= +0.99988 y= +0.99977 f= 1.3573e-08 dist= 2.6070e-04
s2   Adam           step=    0 x= -1.50000 y= +2.00000 f= 1.2500e+01 dist= 2.6926e+00
s2   Adam           step=  500 x= -1.05192 y= +1.11245 f= 4.2139e+00 dist= 2.0550e+00
s2   Adam           step= 1000 x= +0.06737 y= +0.00395 f= 8.6983e-01 dist= 1.3645e+00
s2   Adam           step= 1500 x= +0.72593 y= +0.52617 f= 7.5180e-02 dist= 5.4739e-01
s2   Adam           step= 2000 x= +0.91244 y= +0.83229 f= 7.6732e-03 dist= 1.8919e-01
== step3: the same three paths in the (x, y) plane, dense early then every 200 ==
s3 step=    0  sgd=(-1.5000,+2.0000)  mom=(-1.5000,+2.0000)  adam=(-1.5000,+2.0000)
s3 step=   25  sgd=(-1.4048,+1.9818)  mom=(-1.2683,+1.5693)  adam=(-1.4369,+2.0483)
s3 step=   50  sgd=(-1.3914,+1.9437)  mom=(-1.0642,+1.1405)  adam=(-1.4228,+2.0359)
s3 step=   75  sgd=(-1.3777,+1.9057)  mom=(-0.8583,+0.7403)  adam=(-1.4149,+2.0102)
s3 step=  100  sgd=(-1.3638,+1.8675)  mom=(-0.5865,+0.3510)  adam=(-1.4050,+1.9804)
s3 step=  150  sgd=(-1.3354,+1.7910)  mom=(+0.2971,+0.0839)  adam=(-1.3798,+1.9100)
s3 step=  200  sgd=(-1.3063,+1.7141)  mom=(+0.6303,+0.3954)  adam=(-1.3491,+1.8262)
s3 step=  400  sgd=(-1.1814,+1.4036)  mom=(+0.8921,+0.7954)  adam=(-1.1740,+1.3843)
s3 step=  600  sgd=(-1.0391,+1.0877)  mom=(+0.9578,+0.9173)  adam=(-0.9012,+0.8178)
s3 step=  800  sgd=(-0.8710,+0.7667)  mom=(+0.9824,+0.9650)  adam=(-0.4831,+0.2371)
s3 step= 1000  sgd=(-0.6603,+0.4440)  mom=(+0.9925,+0.9850)  adam=(+0.0674,+0.0040)
s3 step= 1200  sgd=(-0.3690,+0.1428)  mom=(+0.9967,+0.9935)  adam=(+0.4507,+0.2017)
s3 step= 1400  sgd=(+0.0312,+0.0005)  mom=(+0.9986,+0.9972)  adam=(+0.6570,+0.4307)
s3 step= 1600  sgd=(+0.3149,+0.0961)  mom=(+0.9994,+0.9988)  adam=(+0.7806,+0.6086)
s3 step= 1800  sgd=(+0.4644,+0.2130)  mom=(+0.9997,+0.9995)  adam=(+0.8600,+0.7392)
s3 step= 2000  sgd=(+0.5589,+0.3102)  mom=(+0.9999,+0.9998)  adam=(+0.9124,+0.8323)
== step4: AdamW decoupled decay, then Adam under the cosine schedule ==
s4   AdamW-wd0.01   step=    0 x= -1.50000 y= +2.00000 f= 1.2500e+01 dist= 2.6926e+00
s4   AdamW-wd0.01   step=  500 x= -1.00356 y= +1.01304 f= 4.0177e+00 dist= 2.0036e+00
s4   AdamW-wd0.01   step= 1000 x= +0.13885 y= +0.01834 f= 7.4167e-01 dist= 1.3058e+00
s4   AdamW-wd0.01   step= 1500 x= +0.72631 y= +0.52675 f= 7.4967e-02 dist= 5.4669e-01
s4   AdamW-wd0.01   step= 2000 x= +0.89500 y= +0.80074 f= 1.1033e-02 dist= 2.2523e-01
s4   Adam           step=    0 x= -1.50000 y= +2.00000 f= 1.2500e+01 dist= 2.6926e+00
s4   Adam           step=  500 x= -1.28628 y= +1.66057 f= 5.2307e+00 dist= 2.3798e+00
s4   Adam           step= 1000 x= -1.01615 y= +1.03828 f= 4.0681e+00 dist= 2.0165e+00
s4   Adam           step= 1500 x= -0.80095 y= +0.64671 f= 3.2461e+00 dist= 1.8353e+00
s4   Adam           step= 2000 x= -0.75194 y= +0.57047 f= 3.0719e+00 dist= 1.8038e+00
== step5: learning-rate sweep, 2000 steps, final distance to (1,1) ==
s5 Adam            lr      plain       cosine+warmup100
s5 Adam        0.010   1.8919e-01   1.8038e+00
s5 Adam        0.030   6.2411e-04   5.3789e-01
s5 Adam        0.050   2.9433e-06   1.4762e-01
s5 Adam        0.100   1.6553e-11   6.4341e-03
s5 momentum 0.9    lr      plain       cosine+warmup100   cosine-no-warmup
s5 momentum    0.001   2.6070e-04   1.8154e-02        1.7017e-02
s5 momentum    0.002   7.6282e-09   1.9025e-04        5.1574e-05
s5 momentum    0.003          NaN   1.1893e-06               NaN
```

### Reading the output

**Blocks A to D** are the four short demonstrations from "The idea", reproduced here so the whole program runs as one piece: the zig-zag and the velocity (A), the raw gradient against each optimiser's actual move (B), bias correction against its absence (C), and the schedule multiplier (D).

**Block `s2`** is the headline comparison. Each row is a checkpoint: `x` and `y` are the current parameters, `f` is the Rosenbrock value (lower is better, 0 at the minimum), and `dist` is the Euclidean distance to `(1, 1)` (lower is better). All three start at `dist = 2.6926e+00`.

| optimiser | step 500 | step 1000 | step 1500 | step 2000 |
|---|---|---|---|---|
| SGD, lr 1e-3 | 2.1272 | 1.7509 | 1.2538 | 8.1881e-01 |
| momentum 0.9, lr 1e-3 | 1.4505e-01 | 1.6829e-02 | 2.0868e-03 | 2.6070e-04 |
| Adam, lr 1e-2 | 2.0550 | 1.3645 | 5.4739e-01 | 1.8919e-01 |

Trace the first step to see why the gap opens. At `(−1.5, 2.0)`, `x² = 2.25`, so `y − x² = −0.25`. Then `∂f/∂y = 200 × (−0.25) = −50` and `∂f/∂x = −2(1 − (−1.5)) − 400(−1.5)(−0.25) = −5 − 150 = −155`, which is the `B grad` line. SGD moves `−0.001 × (−155, −50) = (+0.155, +0.050)`, so `x` becomes `−1.345` — the `A step=1` row. Momentum's first step is identical, because its velocity starts at zero. From step 2 on they diverge, and by step 500 momentum is already 14× closer than SGD.

![Distance to the minimum against step for SGD, momentum and Adam, log scale](assets/2026-12-08-1-chart-1.png)

*Figure 3: the `dist` column of block `s2`, on a log scale. Momentum falls as a straight line on a log axis — a constant factor per 500 steps — while SGD and Adam are still an order of magnitude away at the end of the budget. Generated from the lab output with `python3 dojo/engine/chart.py dojo/lessons/assets/2026-12-08-1-chart-1.json`.*

**Verdict:** over 2000 steps momentum ends at `2.6070e-04` against SGD's `8.1881e-01` — about 3100× closer for the same learning rate, the same gradient and one extra line of code. Adam at the prescribed `lr = 1e-2` lands in between at `1.8919e-01`.

**Block `s3`** runs the same three optimisers in lockstep and prints all three positions on one line, so you can compare paths rather than scores. Early steps are sampled densely (25, 50, 75, 100, 150, 200) because that is where they separate.

![The three optimisation paths plotted in the x-y plane](assets/2026-12-08-1-chart-2.png)

*Figure 4: the `s3` positions plotted as paths through the valley. All three trace the parabola `y = x²` — the valley floor — but momentum's samples are spread far apart while SGD's and Adam's bunch up near the start. Adapted from the optimiser-trajectory comparison in the CS231n notes, "Neural Networks Part 3", §"Parameter updates", https://cs231n.github.io/neural-networks-3/, using this lab's own numbers.*

Three things are visible. First, nobody takes a shortcut: every path drops onto the valley floor `y = x²` within the first few dozen steps and then crawls along it, which is exactly the pathology this rung is about. Second, Adam zig-zags too: in 100 steps of at most `0.01` per coordinate it could have travelled `1.0` in `x`, but it nets `0.095`, from `−1.5000` to `−1.4050`. The speed limit bounds the damage; it does not remove it. Third, momentum is at `(+0.2971, +0.0839)` by step 150, a point SGD has still not reached at step 1400 (`+0.0312`) and passes only by step 1600 (`+0.3149`).

**Verdict:** the advantage is speed along the floor, not a better route. Momentum covers the same ground roughly ten times faster — which is the `1/(1 − μ) = 10` amplification its velocity provides.

**Block `s4`** adds AdamW's decoupled decay (`wd = 0.01`) and then the cosine schedule with 100 warmup steps, both on top of Adam at `lr = 1e-2`.

| variant | step 1000 | step 2000 |
|---|---|---|
| Adam (from `s2`) | 1.3645 | 1.8919e-01 |
| AdamW, wd 0.01 | 1.3058 | 2.2523e-01 |
| Adam + cosine, 100 warmup | 2.0165 | 1.8038e+00 |

**Verdict:** both "improvements" make it worse here, and both for honest reasons. Weight decay pulls every parameter towards `0`, but this problem's optimum is `(1, 1)`, so the decay is a bias pulling away from the answer — it is regularisation, which only pays when there is noise and unseen data to generalise to, and there is neither in a two-parameter deterministic function. The cosine schedule is worse still: it spends the first 100 steps at a fraction of the learning rate and the last 500 at almost none, and when you have not arrived yet, the budget is the binding constraint, so throwing some of it away costs an order of magnitude.

**Block `s5`** is the sweep that makes the point stick: the same optimisers at different base learning rates, reporting only the final distance (`NaN` means the iterate overflowed to infinity — it diverged).

| optimiser | lr | constant | cosine + 100 warmup | cosine, no warmup |
|---|---|---|---|---|
| Adam | 0.01 | 1.8919e-01 | 1.8038e+00 | — |
| Adam | 0.03 | 6.2411e-04 | 5.3789e-01 | — |
| Adam | 0.05 | 2.9433e-06 | 1.4762e-01 | — |
| Adam | 0.10 | 1.6553e-11 | 6.4341e-03 | — |
| momentum 0.9 | 0.001 | 2.6070e-04 | 1.8154e-02 | 1.7017e-02 |
| momentum 0.9 | 0.002 | 7.6282e-09 | 1.9025e-04 | 5.1574e-05 |
| momentum 0.9 | 0.003 | **NaN** | **1.1893e-06** | **NaN** |

![Final distance against Adam's base learning rate, with and without the schedule](assets/2026-12-08-1-chart-3.png)

*Figure 5: the Adam rows of block `s5`. Raising the base learning rate from 0.01 to 0.05 improves the result by five orders of magnitude; the schedule shifts the whole curve the other way. Generated from the lab output with `python3 dojo/engine/chart.py dojo/lessons/assets/2026-12-08-1-chart-3.json`.*

**Verdict:** two findings, and the second is the one worth keeping. Moving Adam's learning rate from `0.01` to `0.1` changes the result from `1.8919e-01` to `1.6553e-11` — ten orders of magnitude, from a single constant, dwarfing every other choice in this lesson. And look at the last row: momentum at `lr = 0.003` **diverges** with a constant rate and also with a plain cosine decay, but converges to `1.1893e-06` with the cosine schedule *and* its 100-step warmup. The decay is not what saved it — cosine without warmup still blew up. Warmup is what let a learning rate that is otherwise unstable be used at all.

### Cause → consequence

1. **Cause.** In a narrow valley the gradient is dominated by the across-the-valley component (`150` of the `155` in `B grad`), so a step proportional to the gradient mostly moves sideways.
2. **Mechanism.** Momentum sums the along-the-valley components, which share a sign, and cancels the across-the-valley ones, which alternate — amplifying useful progress by up to `1/(1 − μ)`. Adam instead divides each coordinate by its own recent root-mean-square gradient, capping every step at about `lr` and making the two components equal in size.
3. **Consequence.** With the same `lr = 1e-3`, momentum ends 3100× closer than SGD; Adam at `lr = 1e-2` is capped at `0.01` per coordinate per step and therefore cannot beat it on a problem this clean, but it is also the only one of the three whose behaviour does not change when you rescale the loss.
4. **In practice.** Tune the learning rate first and by orders of magnitude — it moved the result ten orders here, far more than switching optimiser or adding a schedule. Add warmup when a rate you want to use diverges in the first hundred steps, which is the failure the `lr = 0.003` row shows exactly. Add cosine decay only when the run is long enough to converge, since its last stretch buys precision at the price of progress. And treat `weight_decay` as a regulariser to be judged on validation loss, never on training loss, because on the training objective alone it can only hurt.

## Self-check
1. Adam's very first update moves every parameter by almost exactly `lr`, regardless of how large or small its gradient is. Why — and what does that imply about choosing `lr` for Adam versus for SGD? <details><summary>Answer</summary>At `t = 1`, `m = (1 − β₁)·g` and `s = (1 − β₂)·g²`, so after bias correction `m̂ = g` and `ŝ = g²` exactly. The step is therefore `−lr · g / (|g| + ε) ≈ −lr · sign(g)`. The lab's `B adam move` line shows `(+0.010000, +0.010000)` for a gradient of `(−155, −50)`. The consequence: Adam's `lr` is a direct bound on how far a parameter can move per step, so it is chosen on the scale of the parameters themselves — hence the paper's own default of `α = 0.001` — while SGD's `lr` is multiplied by the gradient magnitude and so must be chosen on the scale of the loss surface. The two numbers are not comparable, and copying one into the other is the most common way to get an instantly diverging or completely frozen run.</details>
2. You switch from `Adam(weight_decay=0.01)` to `AdamW(weight_decay=0.01)` and nothing else. What changes in the arithmetic, and which parameters are affected most? <details><summary>Answer</summary>With `Adam`, the decay is implemented as an L2 term, so `0.01 · p` is added to the gradient and then flows through `m` and `s` and is divided by `√ŝ`. With `AdamW`, `lr · 0.01 · p` is subtracted from the parameter directly, after the adaptive step, never touching `m` or `s` (Figure 2). The parameters affected most are those with the largest gradient magnitudes: under the L2 form their decay is divided by a large `√ŝ` and so is strongly suppressed, while under AdamW every parameter is decayed by the same relative amount. That is the non-equivalence Loshchilov & Hutter report — "L2 regularization and weight decay are not identical", https://arxiv.org/abs/1711.05101.</details>
3. Your run diverges to `NaN` within the first 200 steps at the learning rate you want to use. Which of warmup, cosine decay or a lower learning rate addresses the cause, and what does the lab's evidence say? <details><summary>Answer</summary>Warmup. Block `s5` isolates it: momentum at `lr = 0.003` gives `NaN` with a constant rate and `NaN` with a plain cosine decay, but `1.1893e-06` with cosine *plus* 100 warmup steps. Cosine decay reduces the learning rate late, long after the blow-up has happened, so it cannot help; warmup reduces it exactly where the instability is. A lower learning rate is the other honest answer, and on this problem it is even better: `0.002` constant reaches `7.6282e-09` against the warmed-up `0.003`'s `1.1893e-06`. What warmup buys is the *option* of the higher rate, which on a real run is usually where the speed is. The mechanism is that early second-moment estimates are built from a handful of samples and are unreliable, so the normalised step `m̂/√ŝ` can be far larger than it should be; Adam's bias correction is a partial, automatic version of the same remedy (block `C`, where the uncorrected step is 3.16× too large at `t = 1`).</details>

## Sources
- [CS231n notes — Neural Networks Part 3: Learning and Evaluation](https://cs231n.github.io/neural-networks-3/) — Stanford CS231n course notes; §"Parameter updates" and its subsections "SGD and bells and whistles" (momentum, Nesterov momentum), "Annealing the learning rate" and "Per-parameter adaptive learning rate methods" (Adagrad, RMSProp, Adam) are the course-level framing this lesson follows, and the source of the optimiser-trajectory comparison replicated as Figure 4; accessed 2026-12-08.
- [Kingma & Ba — Adam: A Method for Stochastic Optimization (2014)](https://arxiv.org/abs/1412.6980) — the primary source for Adam; Algorithm 1 and §2 gave the update rule restated step by step, the bias-correction sentence, the origin of the name, and the recommended settings `α = 0.001`, `β₁ = 0.9`, `β₂ = 0.999`, `ε = 10⁻⁸`. The lab uses the paper's `β₁`, `β₂` and `ε` unchanged and raises `α` to `1e-2`, which suits a deterministic two-parameter problem. Quoted from the published PDF at https://arxiv.org/pdf/1412.6980v5.pdf; accessed 2026-12-08.
- [PyTorch documentation — torch.optim](https://pytorch.org/docs/stable/optim.html) — the "Algorithms" table (where `SGD`, `Adam` and `AdamW` appear as three separate entries) and the "How to adjust learning rate" section (the schedulers you chain for warmup-then-cosine) are the reference for how these are packaged in practice; accessed 2026-12-08.
- [Loshchilov & Hutter — Decoupled Weight Decay Regularization (arXiv:1711.05101)](https://arxiv.org/abs/1711.05101) — the primary source for AdamW; the abstract and introduction supplied the quoted statements that L2 regularisation and weight decay are not identical for adaptive methods and that decoupling improves Adam's generalisation. Quoted via the full-text HTML at https://ar5iv.labs.arxiv.org/html/1711.05101; accessed 2026-12-08.

## Next on this track
Next on AI / ML foundations: **Regularisation: weight decay, dropout, early stopping** (rung 17 of 38, Intermediate).
