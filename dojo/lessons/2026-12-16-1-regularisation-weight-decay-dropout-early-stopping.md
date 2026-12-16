---
id: 2026-12-16-1
date: 2026-12-16
day: 58
slot: core
track: ai-ml
domain: ai-ml
rung: ai-ml-17
level: I
title: 'Regularisation: weight decay, dropout, early stopping'
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-16T06:53:51Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Kaggle Learn — Intro to Deep Learning
  url: https://www.kaggle.com/learn/intro-to-deep-learning
- title: 'Srivastava et al. — Dropout: A Simple Way to Prevent Neural Networks from Overfitting (JMLR 2014)'
  url: https://jmlr.org/papers/v15/srivastava14a.html
- title: CS231n notes — Neural Networks Part 2
  url: https://cs231n.github.io/neural-networks-2/
---
# Regularisation: weight decay, dropout, early stopping

> AI / ML foundations · Intermediate · ~25 min · rung 17 of 38 · needs: Validation, overfitting and data leakage (ai-ml-03); Tensors and autograd with candle: a training loop in Rust (ai-ml-14)

## Why this matters
A 67k-parameter network fitted to 300 points can drive its training loss below the information-theoretic floor of the data, which means it has stopped learning the signal and started memorising individual mislabelled rows. Regularisation is the set of knobs that stop it, and all three in this lesson are one line of code each — which is exactly why they get copied in without anyone knowing what they cost. By the end you will be able to look at a train-and-validation loss curve and say which knob to turn, and in which direction.

## The idea

### Capacity, memorisation, and the floor that proves it

Training minimises the loss on the data you have; generalisation is about the data you do not have, and nothing in the training objective asks for it. A network with more parameters than training points can therefore lower its training loss by memorising the quirks of each row, including rows whose labels are wrong.

This lesson's lab makes that measurable. It builds 300 training points from two interleaved half-moons and deliberately flips 20% of the labels (62 of 300 in the actual run), with a clean 300-point validation set. If a model learned the true moon boundary perfectly and never memorised a single flipped point, its average cross-entropy on that training set would still be the entropy of the noise:

`H = −(0.7933 · ln 0.7933 + 0.2067 · ln 0.2067) = 0.1837 + 0.3259 = 0.5095`

So 0.5095 is the **floor an honest model cannot go below**. The unregularised run in the lab reaches a training loss of 0.3629 — far underneath it — while its validation loss rises from 0.3175 to 0.4276. Every bit of that gap below 0.5095 is memorised noise, bought at the price of validation loss. Underfitting is the mirror image: both losses high and still falling together, meaning the model has not yet used the capacity it has.

```mermaid
flowchart TD
  X["mini-batch x, labels y"] --> F["forward pass, train = true: linear, relu, dropout mask, ... , linear"]
  F --> L["data loss: cross-entropy on this batch"]
  L --> G["backward pass: gradients"]
  G --> O["AdamW step on each weight"]
  O --> WD["decoupled decay: w = w * (1 - lr * weight_decay)"]
  WD --> W["updated weights"]
  W --> F
  W --> V["every 10 epochs: forward with train = false over the validation set"]
  V --> E{"val_loss better than best so far?"}
  E -->|"yes"| S["save best.safetensors, reset bad = 0"]
  E -->|"no"| P["bad = bad + 1; stop when bad reaches patience"]
```

*Figure 1: where each of the three regularisers acts. Weight decay is a multiplication applied to the weights after the optimiser step; dropout is a mask inside the forward pass that exists only when `train = true`; early stopping is a controller outside the loop that reads validation loss and decides when to quit. Source: the training loop implemented in this lesson's lab (`main.rs`, functions `run` and `Mlp::forward_t`).*

### L2 penalty and weight decay

The classical form adds a penalty on the size of the weights to the objective: for every weight `w`, add `½ λ w²`, whose derivative is simply `λ w`. The CS231n notes give the standard reading:

> "The L2 regularization has the intuitive interpretation of heavily penalizing peaky weight vectors and preferring diffuse weight vectors. [...] Lastly, notice that during gradient descent parameter update, using the L2 regularization ultimately means that every weight is decayed linearly: `W += -lambda * W` towards zero."
> — Andrej Karpathy / Stanford CS231n, *CS231n Convolutional Neural Networks for Visual Recognition — Neural Networks Part 2*, §Regularization, https://cs231n.github.io/neural-networks-2/

Modern optimisers implement the decay directly rather than through the gradient. candle's `AdamW` does exactly one multiplication per step — in `candle-nn 0.8.4`, `optim.rs` computes `let next_theta = (theta.as_tensor() * (1f64 - lr_lambda))?;` with `lr_lambda = lr * weight_decay`, then subtracts the adaptive step. So the decay you get is `(1 − lr·λ)` per step, compounded:

```scala
// fragment from Lab.scala, demo 3 — the exact factor candle's AdamW applies
val lr = 3e-3
for wd <- Seq(1e-4, 1e-2, 1e-1, 1.0) do
  val perStep = 1.0 - lr * wd
  val total = pow(perStep, 3000)
  println(f"3 $wd%12.0e ${perStep}%17.9f ${total}%17.6f ${0.5 * total}%11.6f")
```

```text
3 weight_decay   per-step factor   over 3000 steps   w: 0.5 ->
3        1e-04       0.999999700          0.999100    0.499550
3        1e-02       0.999970000          0.913930    0.456965
3        1e-01       0.999700000          0.406515    0.203257
3        1e+00       0.997000000          0.000122    0.000061
```

That is the most useful thing to know about this hyperparameter: at `lr = 3e-3`, a `weight_decay` of `1e-4` shrinks an untouched weight by **0.09% over the entire 3000-step run** — the default you copied is doing nothing. At `1e-1` the same weight loses 59% of its magnitude; at `1.0` it is annihilated. The strength is not a safety setting to leave alone; it is a dial whose useful range depends on your learning rate and step count, tuned on validation loss.

### Dropout

Dropout attacks a different failure: a network that leans on one highly specific unit to recognise one memorised example.

> "The key idea is to randomly drop units (along with their connections) from the neural network during training."
> — Nitish Srivastava, Geoffrey Hinton, Alex Krizhevsky, Ilya Sutskever, Ruslan Salakhutdinov, *Dropout: A Simple Way to Prevent Neural Networks from Overfitting*, Journal of Machine Learning Research 15(56):1929–1958, 2014, https://jmlr.org/papers/v15/srivastava14a.html

Each training step therefore trains a different thinned sub-network, all sharing one set of weights; at test time the paper runs the single unthinned network with scaled-down weights to approximate averaging that ensemble (Srivastava et al. 2014, §"Model Description"). Because every unit may vanish, none can be relied on alone.

The implementation detail that trips people up is *where* the rescaling happens. CS231n is blunt about it:

> "Since test-time performance is so critical, it is always preferable to use **inverted dropout**, which performs the scaling at train time, leaving the forward pass at test time untouched."
> — Andrej Karpathy / Stanford CS231n, *CS231n Convolutional Neural Networks for Visual Recognition — Neural Networks Part 2*, §Regularization, https://cs231n.github.io/neural-networks-2/

Inverted dropout keeps a unit with probability `1 − p`, divides the survivors by `1 − p`, and does nothing at all at evaluation. candle implements precisely that (`candle-nn 0.8.4`, `ops.rs`): `let scale = 1.0 / (1.0 - drop_p as f64);` and a mask built from `rand.ge(&drop_p)`. Two warnings. First, candle's `Dropout::new(p)` takes `p` as the probability of **dropping**, while CS231n's code uses `p` as the probability of **keeping** — the same symbol, the opposite meaning. Second, the mask is applied only when the `train` flag passed to `forward_t(x, train)` is `true`; forget to pass `false` at evaluation and your metrics become a lottery.

```scala
// fragment from Lab.scala, demo 1 — inverted dropout, p_drop = 0.5
def dropoutTrain(h: Vector[Double], p: Double, r: Random): Vector[Double] =
  h.map(v => if r.nextDouble() >= p then v / (1.0 - p) else 0.0)

val h = Vector(0.40, 1.10, 0.00, 2.30, 0.70, 1.90, 0.20, 3.00)
for draw <- 1 to 3 do
  val out = dropoutTrain(h, 0.5, r)
  println(s"1 draw $draw out = ${out.mkString(" ")}  kept=${out.count(_ != 0.0)}/8")
```

```text
1 activations      =  0.40  1.10  0.00  2.30  0.70  1.90  0.20  3.00
1 draw 1 out       =  0.80  2.20  0.00  4.60  1.40  0.00  0.00  6.00  kept=5/8
1 draw 2 out       =  0.00  2.20  0.00  4.60  1.40  0.00  0.00  0.00  kept=3/8
2 eval  (train=false) =  0.400  1.100  0.000  2.300  0.700  1.900  0.200  3.000
2 mean of train=true  =  0.399  1.096  0.000  2.310  0.700  1.897  0.200  3.012
```

A surviving activation is *doubled*, not left alone: 3.00 becomes 6.00. That is the `1/(1 − 0.5)` factor, and it is what makes the train-time mean (`3.012` over 100 000 draws) match the evaluation-time value (`3.000`) instead of halving it. The mask is unbiased in expectation; it is very far from constant on any single draw.

```mermaid
flowchart TD
  A["full network: 256 units per hidden layer, one shared set of weights"] --> B["step 1: this half of the units is masked out"]
  A --> C["step 2: a different half is masked out"]
  A --> D["step 3: a different half again"]
  B --> E["each step trains a thinned sub-network, updating the shared weights"]
  C --> E
  D --> E
  E --> F["evaluation, train = false: no mask, every unit active"]
  F --> G["one network stands in for the average over the thinned ones"]
```

*Figure 2: dropout as sampling sub-networks during training and averaging them at test time. Adapted from Srivastava et al., "Dropout: A Simple Way to Prevent Neural Networks from Overfitting", JMLR 2014, Figure 1 and §"Model Description", https://jmlr.org/papers/v15/srivastava14a.html.*

### Early stopping, and reading the curve

Early stopping is the cheapest regulariser: stop at the epoch where validation loss was lowest. Because that loss is noisy you need **patience** — consecutive checks allowed to be worse before you give up — and you must keep the best weights on disk, because by the time patience runs out the live weights are already past the point you wanted (Kaggle Learn, "Intro to Deep Learning", Lesson 4 "Overfitting and Underfitting").

```scala
// fragment from Lab.scala, demo 4 — fed the real val_loss of lab run C
if v < best then
  best = v
  bestEpoch = epoch
  bad = 0
else bad += 1
val action = if bad == 0 then "save best.safetensors" else s"keep going (bad=$bad)"
println(f"4 epoch=$epoch%3d val_loss=$v%.4f best=$best%.4f@$bestEpoch%-3d $action")
if bad == 3 then
  println(f"4 STOP at epoch $epoch; restore the checkpoint from epoch $bestEpoch")
```

```text
4 epoch= 40 val_loss=0.3184 best=0.3184@40  save best.safetensors
4 epoch= 50 val_loss=0.3348 best=0.3184@40  keep going (bad=1)
4 epoch= 60 val_loss=0.3175 best=0.3175@60  save best.safetensors
4 epoch= 70 val_loss=0.3581 best=0.3175@60  keep going (bad=1)
4 epoch= 80 val_loss=0.3313 best=0.3175@60  keep going (bad=2)
4 epoch= 90 val_loss=0.3596 best=0.3175@60  keep going (bad=3)
4 STOP at epoch 90; restore the checkpoint from epoch 60 (val_loss 0.3175)
```

Note what the counter does at epoch 60: a *new* best resets `bad` to 0, so patience counts consecutive failures, not total ones. Note also the 30 epochs between the best checkpoint and the stop — without the saved file you would ship the weights from epoch 90, which are measurably worse.

Four curve shapes cover the diagnosis. Both losses high and falling: underfitting — train longer or add capacity. Train falling, validation flat then rising: overfitting. Train near the noise floor, validation far above it: a data problem, not a capacity problem. Validation *below* train: usually not a bug — it happens whenever the training set is noisier than the validation set, as here.

Finally, the regulariser that beats all of these: more data. Dropout and decay fight over a fixed training set; another 3000 clean points would move the floor itself. Where real data is unavailable, augmentation manufactures it with label-preserving transformations — the bridge to the next rungs.

## Lab

**The question:** on a deliberately overfittable problem, does adding dropout and weight decay actually lower the best validation loss, where should training have stopped, and what does leaving `train = true` during validation do to the numbers you decide on?

Two programs: a stdlib-only Scala 3 script for the arithmetic, and a Rust/candle program for the training runs. Expect about two minutes for the first `cargo` build.

### Step 1 — the arithmetic by hand (Scala)

Save as `Lab.scala`, run with `scala Lab.scala`. It prints a dropout mask, checks that the rescale is unbiased, computes the decay factor candle applies, and replays the early-stopping rule on the real validation losses of run C below.

```scala
// file: Lab.scala
import scala.util.Random
import scala.math.pow

/** Inverted dropout, exactly as candle implements it: keep with probability 1-p, divide by 1-p. */
def dropoutTrain(h: Vector[Double], p: Double, r: Random): Vector[Double] =
  h.map(v => if r.nextDouble() >= p then v / (1.0 - p) else 0.0)

@main def lab(): Unit =
  val h = Vector(0.40, 1.10, 0.00, 2.30, 0.70, 1.90, 0.20, 3.00)
  val p = 0.5
  val r = Random(7)

  println("== 1: one training-time dropout mask, p_drop = 0.5 ==")
  println(s"1 activations      = ${h.map(v => f"$v%5.2f").mkString(" ")}")
  for draw <- 1 to 3 do
    val out = dropoutTrain(h, p, r)
    val kept = out.count(_ != 0.0)
    println(s"1 draw $draw out       = ${out.map(v => f"$v%5.2f").mkString(" ")}  kept=$kept/8")

  println("== 2: the mask is unbiased: mean over 100000 draws vs the eval-time value ==")
  val trials = 100000
  val sums = Array.fill(h.length)(0.0)
  for _ <- 1 to trials do
    val out = dropoutTrain(h, p, r)
    for i <- h.indices do sums(i) += out(i)
  val means = h.indices.map(i => sums(i) / trials)
  println(s"2 eval  (train=false) = ${h.map(v => f"$v%6.3f").mkString(" ")}")
  println(s"2 mean of train=true  = ${means.map(v => f"$v%6.3f").mkString(" ")}")
  println(f"2 largest deviation   = ${h.indices.map(i => (means(i) - h(i)).abs).max}%.4f")
  println(f"2 without the 1/(1-p) rescale the mean would be ${h(7) * (1 - p)}%.3f for unit 7 (${h(7)}%.2f)")

  println("== 3: decoupled weight decay: how much it shrinks a weight in 3000 steps ==")
  val lr = 3e-3
  println(f"3 ${"weight_decay"}%12s ${"per-step factor"}%17s ${"over 3000 steps"}%17s ${"w: 0.5 ->"}%11s")
  for wd <- Seq(1e-4, 1e-2, 1e-1, 1.0) do
    val perStep = 1.0 - lr * wd
    val total = pow(perStep, 3000)
    println(f"3 $wd%12.0e ${perStep}%17.9f ${total}%17.6f ${0.5 * total}%11.6f")

  println("== 4: early stopping on the real val_loss of run C, patience 3, checked every 10 ==")
  val valLoss = Vector(0.3898, 0.4220, 0.3271, 0.3184, 0.3348, 0.3175, 0.3581, 0.3313, 0.3596)
  var best = Double.MaxValue
  var bestEpoch = 0
  var bad = 0
  var stopped = 0
  for (v, i) <- valLoss.zipWithIndex if stopped == 0 do
    val epoch = (i + 1) * 10
    if v < best then
      best = v
      bestEpoch = epoch
      bad = 0
    else bad += 1
    val action = if bad == 0 then "save best.safetensors" else s"keep going (bad=$bad)"
    println(f"4 epoch=$epoch%3d val_loss=$v%.4f best=$best%.4f@$bestEpoch%-3d $action")
    if bad == 3 then
      stopped = epoch
      println(f"4 STOP at epoch $epoch; restore the checkpoint from epoch $bestEpoch (val_loss $best%.4f)")
  println(s"4 epochs actually run: $stopped of 300; epochs thrown away: ${stopped - bestEpoch}")
```

```text
== 1: one training-time dropout mask, p_drop = 0.5 ==
1 activations      =  0.40  1.10  0.00  2.30  0.70  1.90  0.20  3.00
1 draw 1 out       =  0.80  2.20  0.00  4.60  1.40  0.00  0.00  6.00  kept=5/8
1 draw 2 out       =  0.00  2.20  0.00  4.60  1.40  0.00  0.00  0.00  kept=3/8
1 draw 3 out       =  0.80  0.00  0.00  4.60  0.00  0.00  0.40  0.00  kept=3/8
== 2: the mask is unbiased: mean over 100000 draws vs the eval-time value ==
2 eval  (train=false) =  0.400  1.100  0.000  2.300  0.700  1.900  0.200  3.000
2 mean of train=true  =  0.399  1.096  0.000  2.310  0.700  1.897  0.200  3.012
2 largest deviation   = 0.0115
2 without the 1/(1-p) rescale the mean would be 1.500 for unit 7 (3.00)
== 3: decoupled weight decay: how much it shrinks a weight in 3000 steps ==
3 weight_decay   per-step factor   over 3000 steps   w: 0.5 ->
3        1e-04       0.999999700          0.999100    0.499550
3        1e-02       0.999970000          0.913930    0.456965
3        1e-01       0.999700000          0.406515    0.203257
3        1e+00       0.997000000          0.000122    0.000061
== 4: early stopping on the real val_loss of run C, patience 3, checked every 10 ==
4 epoch= 10 val_loss=0.3898 best=0.3898@10  save best.safetensors
4 epoch= 20 val_loss=0.4220 best=0.3898@10  keep going (bad=1)
4 epoch= 30 val_loss=0.3271 best=0.3271@30  save best.safetensors
4 epoch= 40 val_loss=0.3184 best=0.3184@40  save best.safetensors
4 epoch= 50 val_loss=0.3348 best=0.3184@40  keep going (bad=1)
4 epoch= 60 val_loss=0.3175 best=0.3175@60  save best.safetensors
4 epoch= 70 val_loss=0.3581 best=0.3175@60  keep going (bad=1)
4 epoch= 80 val_loss=0.3313 best=0.3175@60  keep going (bad=2)
4 epoch= 90 val_loss=0.3596 best=0.3175@60  keep going (bad=3)
4 STOP at epoch 90; restore the checkpoint from epoch 60 (val_loss 0.3175)
4 epochs actually run: 90 of 300; epochs thrown away: 30
```

### Step 2 — the training program (Rust, candle)

`cargo new reg && cd reg && cargo add candle-core@0.8 candle-nn@0.8 rand@0.8`, then put this in `src/main.rs` and `cargo run --release`. Five runs share one dataset and one seeded initialisation: **A** unregularised, **B** dropout 0.5 plus `weight_decay` 1e-4, **C** early stopping with patience 3, **D** the deliberate bug (`train = true` while validating), **E** a sweep over `weight_decay`.

```rust
// file: main.rs
// deps: candle-core@0.8, candle-nn@0.8, rand@0.8
use candle_core::{DType, Device, ModuleT, Result, Tensor};
use candle_nn::{loss, AdamW, Dropout, Linear, Module, Optimizer, ParamsAdamW, VarBuilder, VarMap};
use rand::rngs::StdRng;
use rand::seq::SliceRandom;
use rand::{Rng, SeedableRng};

const WIDTH: usize = 256;
const NOISE: f64 = 0.20;

/// One standard-normal sample (Box-Muller), so the data noise is reproducible from a seed.
fn gauss(rng: &mut StdRng) -> f64 {
    let u1: f64 = rng.gen_range(1e-12..1.0);
    let u2: f64 = rng.gen_range(0.0..1.0);
    (-2.0 * u1.ln()).sqrt() * (2.0 * std::f64::consts::PI * u2).cos()
}

/// Two interleaved half-moons. `flip` is the fraction of labels corrupted on purpose.
fn moons(n: usize, noise: f64, flip: f64, rng: &mut StdRng) -> (Vec<f32>, Vec<u32>, usize) {
    let (mut xs, mut ys, mut flipped) = (Vec::new(), Vec::new(), 0usize);
    for i in 0..n {
        let c = (i % 2) as u32;
        let t = std::f64::consts::PI * rng.gen_range(0.0..1.0);
        let (mut x, mut y) = if c == 0 {
            (t.cos(), t.sin())
        } else {
            (1.0 - t.cos(), 0.5 - t.sin())
        };
        x += noise * gauss(rng);
        y += noise * gauss(rng);
        xs.push(x as f32);
        xs.push(y as f32);
        let mut label = c;
        if rng.gen_range(0.0..1.0) < flip {
            label = 1 - label;
            flipped += 1;
        }
        ys.push(label);
    }
    (xs, ys, flipped)
}

struct Mlp {
    l1: Linear,
    l2: Linear,
    l3: Linear,
    drop: Dropout,
}

impl Mlp {
    fn new(vb: VarBuilder, p: f32) -> Result<Self> {
        Ok(Self {
            l1: candle_nn::linear(2, WIDTH, vb.pp("l1"))?,
            l2: candle_nn::linear(WIDTH, WIDTH, vb.pp("l2"))?,
            l3: candle_nn::linear(WIDTH, 2, vb.pp("l3"))?,
            drop: Dropout::new(p),
        })
    }

    /// `train = true` applies the dropout mask; `train = false` is the identity (evaluation).
    fn forward_t(&self, x: &Tensor, train: bool) -> Result<Tensor> {
        let h = self.drop.forward_t(&self.l1.forward(x)?.relu()?, train)?;
        let h = self.drop.forward_t(&self.l2.forward(&h)?.relu()?, train)?;
        self.l3.forward(&h)
    }
}

/// Overwrite candle's own init with uniform(-1/sqrt(fan_in), +1/sqrt(fan_in)) from a seeded rng,
/// so every variant below starts from exactly the same weights on every machine.
fn seed_weights(vm: &mut VarMap, dev: &Device, seed: u64) -> Result<()> {
    let mut r = StdRng::seed_from_u64(seed);
    for (name, out, inp) in [("l1", WIDTH, 2), ("l2", WIDTH, WIDTH), ("l3", 2, WIDTH)] {
        let b = (1.0 / inp as f64).sqrt();
        let w: Vec<f32> = (0..out * inp).map(|_| r.gen_range(-b..b) as f32).collect();
        vm.set_one(format!("{name}.weight"), Tensor::from_vec(w, (out, inp), dev)?)?;
        vm.set_one(format!("{name}.bias"), Tensor::zeros(out, DType::F32, dev)?)?;
    }
    Ok(())
}

fn metrics(m: &Mlp, x: &Tensor, y: &Tensor, train: bool) -> Result<(f32, f32)> {
    let logits = m.forward_t(x, train)?;
    let l = loss::cross_entropy(&logits, y)?.to_scalar::<f32>()?;
    let pred = logits.argmax(1)?;
    let hits = pred.eq(y)?.to_dtype(DType::F32)?.sum_all()?.to_scalar::<f32>()?;
    Ok((l, hits / y.dims1()? as f32))
}

/// Sum of squares of every parameter in the VarMap — the quantity weight decay shrinks.
fn sum_w2(vm: &VarMap) -> Result<f32> {
    let mut s = 0f32;
    for v in vm.all_vars() {
        s += v.sqr()?.sum_all()?.to_scalar::<f32>()?;
    }
    Ok(s)
}

struct Cfg<'a> {
    tag: &'a str,
    p: f32,
    wd: f64,
    val_train_flag: bool,
    patience: Option<usize>,
    quiet: bool,
}

/// What one training run ends up with: best validation loss, when it happened, and the state
/// of the last check (train loss, validation loss, sum of squared weights).
struct Out {
    best: f32,
    best_epoch: usize,
    train_loss: f32,
    val_loss: f32,
    w2: f32,
}

fn run(cfg: &Cfg, d: &Device, xt: &Tensor, yt: &Tensor, xv: &Tensor, yv: &Tensor) -> Result<Out> {
    let mut vm = VarMap::new();
    let m = Mlp::new(VarBuilder::from_varmap(&vm, DType::F32, d), cfg.p)?;
    seed_weights(&mut vm, d, 7)?;
    let params = ParamsAdamW { lr: 3e-3, weight_decay: cfg.wd, ..Default::default() };
    let mut opt = AdamW::new(vm.all_vars(), params)?;
    if !cfg.quiet {
        println!(
            "{} dropout_p={:.2} weight_decay={:.0e} patience={:?} train_flag_in_validation={}",
            cfg.tag, cfg.p, cfg.wd, cfg.patience, cfg.val_train_flag
        );
        println!(
            "{} {:>5} {:>10} {:>10} {:>9} {:>9} {:>9} {:>4}",
            cfg.tag, "epoch", "train_loss", "val_loss", "train_acc", "val_acc", "sum_w2", "bad"
        );
    }
    let (mut best, mut bad, mut best_epoch) = (f32::INFINITY, 0usize, 0usize);
    let (mut last_tl, mut last_vl, mut last_w2) = (f32::NAN, f32::NAN, f32::NAN);
    let mut order: Vec<u32> = (0..300).collect();
    let mut br = StdRng::seed_from_u64(11);
    for epoch in 1..=300 {
        order.shuffle(&mut br);
        for batch in order.chunks(32) {
            let ids = Tensor::from_slice(batch, batch.len(), d)?;
            let logits = m.forward_t(&xt.index_select(&ids, 0)?, true)?;
            let yb = yt.index_select(&ids, 0)?;
            opt.backward_step(&loss::cross_entropy(&logits, &yb)?)?;
        }
        if epoch % 10 != 0 {
            continue;
        }
        let (tl, ta) = metrics(&m, xt, yt, false)?;
        let (vl, va) = metrics(&m, xv, yv, cfg.val_train_flag)?;
        if vl < best {
            best = vl;
            best_epoch = epoch;
            bad = 0;
            if cfg.patience.is_some() {
                vm.save("best.safetensors")?;
            }
        } else {
            bad += 1;
        }
        (last_tl, last_vl, last_w2) = (tl, vl, sum_w2(&vm)?);
        if !cfg.quiet {
            println!(
                "{} {:5} {:10.4} {:10.4} {:9.3} {:9.3} {:9.1} {:4}",
                cfg.tag, epoch, tl, vl, ta, va, last_w2, bad
            );
        }
        if cfg.patience == Some(bad) {
            println!(
                "{} STOP at epoch {}: val_loss worse on {} consecutive checks; best {:.4} \
                 from epoch {} is saved in best.safetensors",
                cfg.tag, epoch, bad, best, best_epoch
            );
            break;
        }
    }
    if !cfg.quiet {
        println!("{} best val_loss {:.4} at epoch {}", cfg.tag, best, best_epoch);
    }
    Ok(Out { best, best_epoch, train_loss: last_tl, val_loss: last_vl, w2: last_w2 })
}

fn main() -> Result<()> {
    let d = Device::Cpu;
    let mut rng = StdRng::seed_from_u64(42);
    let (xtr, ytr, flipped) = moons(300, NOISE, 0.20, &mut rng);
    let (xva, yva, _) = moons(300, NOISE, 0.00, &mut rng);
    let xt = Tensor::from_vec(xtr, (300, 2), &d)?;
    let yt = Tensor::from_vec(ytr, 300, &d)?;
    let xv = Tensor::from_vec(xva, (300, 2), &d)?;
    let yv = Tensor::from_vec(yva, 300, &d)?;
    println!("data: 300 train ({flipped} labels flipped), 300 clean validation, gaussian noise {NOISE}");
    println!("model: 2 -> 256 -> 256 -> 2, AdamW lr 3e-3, batch 32, 300 epochs = 3000 steps");

    println!("== A: no dropout, no weight decay ==");
    run(&Cfg { tag: "A", p: 0.0, wd: 0.0, val_train_flag: false, patience: None, quiet: false },
        &d, &xt, &yt, &xv, &yv)?;
    println!("== B: dropout 0.5 and weight decay 1e-4 ==");
    run(&Cfg { tag: "B", p: 0.5, wd: 1e-4, val_train_flag: false, patience: None, quiet: false },
        &d, &xt, &yt, &xv, &yv)?;
    println!("== C: no dropout, early stopping with patience 3 ==");
    run(&Cfg { tag: "C", p: 0.0, wd: 0.0, val_train_flag: false, patience: Some(3), quiet: false },
        &d, &xt, &yt, &xv, &yv)?;
    println!("== D: the bug — train = true during validation ==");
    run(&Cfg { tag: "D", p: 0.5, wd: 1e-4, val_train_flag: true, patience: None, quiet: false },
        &d, &xt, &yt, &xv, &yv)?;

    println!("== E: weight-decay sweep, no dropout, 300 epochs each ==");
    println!("E {:>12} {:>10} {:>10} {:>11} {:>9}", "weight_decay", "train_loss", "val_loss",
             "best_val", "sum_w2");
    for wd in [0.0, 1e-4, 1e-2, 1e-1, 1.0] {
        let o = run(&Cfg { tag: "E", p: 0.0, wd, val_train_flag: false, patience: None,
                           quiet: true }, &d, &xt, &yt, &xv, &yv)?;
        println!("E {:12.0e} {:10.4} {:10.4} {:7.4}@{:3} {:9.1}", wd, o.train_loss, o.val_loss,
                 o.best, o.best_epoch, o.w2);
    }
    Ok(())
}
```

Runs A, C and E are deterministic: the data, the initialisation and the batch order are all seeded, and at `p = 0.0` the dropout mask is all ones. Runs B and D will differ a little from the numbers below, because candle 0.8's CPU dropout draws its masks from a generator that cannot be seeded.

### Step 3 — run A, the unregularised baseline

```text
data: 300 train (62 labels flipped), 300 clean validation, gaussian noise 0.2
model: 2 -> 256 -> 256 -> 2, AdamW lr 3e-3, batch 32, 300 epochs = 3000 steps
== A: no dropout, no weight decay ==
A dropout_p=0.00 weight_decay=0e0 patience=None train_flag_in_validation=false
A epoch train_loss   val_loss train_acc   val_acc    sum_w2  bad
A    10     0.5531     0.3898     0.730     0.853     197.0    0
A    20     0.5378     0.4220     0.753     0.860     225.8    1
A    30     0.5108     0.3271     0.780     0.930     259.7    0
A    40     0.4974     0.3184     0.777     0.900     299.6    0
A    60     0.4858     0.3175     0.780     0.903     385.8    0
A   100     0.4627     0.3357     0.793     0.910     549.0    4
A   150     0.4388     0.3608     0.797     0.893     848.6    9
A   200     0.4119     0.3657     0.810     0.883    1222.3   14
A   250     0.3923     0.4266     0.820     0.860    1582.8   19
A   300     0.3629     0.4276     0.830     0.867    1949.1   24
A best val_loss 0.3175 at epoch 60
```

### Step 4 — run B, with dropout and weight decay; run C, with early stopping

```text
== B: dropout 0.5 and weight decay 1e-4 ==
B dropout_p=0.50 weight_decay=1e-4 patience=None train_flag_in_validation=false
B epoch train_loss   val_loss train_acc   val_acc    sum_w2  bad
B    10     0.5626     0.4310     0.720     0.807     210.3    0
B    40     0.5316     0.3502     0.760     0.940     297.9    0
B    80     0.5058     0.3173     0.777     0.930     439.1    0
B   100     0.4960     0.3094     0.773     0.917     524.1    0
B   150     0.4796     0.3214     0.780     0.927     705.8    5
B   200     0.4716     0.3403     0.780     0.927     895.2   10
B   240     0.4621     0.3058     0.790     0.923    1050.1    0
B   300     0.4563     0.3486     0.790     0.907    1287.9    6
B best val_loss 0.3058 at epoch 240
== C: no dropout, early stopping with patience 3 ==
C dropout_p=0.00 weight_decay=0e0 patience=Some(3) train_flag_in_validation=false
C epoch train_loss   val_loss train_acc   val_acc    sum_w2  bad
C    10     0.5531     0.3898     0.730     0.853     197.0    0
C    20     0.5378     0.4220     0.753     0.860     225.8    1
C    30     0.5108     0.3271     0.780     0.930     259.7    0
C    40     0.4974     0.3184     0.777     0.900     299.6    0
C    50     0.4879     0.3348     0.777     0.903     342.8    1
C    60     0.4858     0.3175     0.780     0.903     385.8    0
C    70     0.4856     0.3581     0.783     0.910     426.0    1
C    80     0.4705     0.3313     0.783     0.910     465.0    2
C    90     0.4679     0.3596     0.790     0.910     503.9    3
C STOP at epoch 90: val_loss worse on 3 consecutive checks; best 0.3175 from epoch 60 is saved in best.safetensors
C best val_loss 0.3175 at epoch 60
```

### Step 5 — run D, the deliberate bug, and run E, the weight-decay sweep

```text
== D: the bug — train = true during validation ==
D dropout_p=0.50 weight_decay=1e-4 patience=None train_flag_in_validation=true
D epoch train_loss   val_loss train_acc   val_acc    sum_w2  bad
D   150     0.4824     0.3199     0.780     0.913     677.8    0
D   160     0.4788     0.3456     0.780     0.907     714.0    1
D   170     0.4796     0.3328     0.777     0.907     748.7    2
D   190     0.4760     0.3718     0.783     0.910     824.0    4
D   210     0.4725     0.3929     0.787     0.877     906.4    6
D   260     0.4626     0.3232     0.780     0.933    1112.8   11
D   270     0.4583     0.3114     0.780     0.910    1164.0    0
D   290     0.4599     0.3725     0.790     0.900    1252.1    2
D   300     0.4535     0.3343     0.790     0.907    1301.1    3
D best val_loss 0.3114 at epoch 270
== E: weight-decay sweep, no dropout, 300 epochs each ==
E weight_decay train_loss   val_loss    best_val    sum_w2
E          0e0     0.3629     0.4276  0.3175@ 60    1949.1
E         1e-4     0.3536     0.4755  0.3169@ 40    2050.8
E         1e-2     0.3771     0.4110  0.3156@ 40    1787.1
E         1e-1     0.4029     0.3507  0.3111@ 40     931.8
E          1e0     0.5097     0.3058  0.3054@270     154.1
```

### Reading the output

**The columns.** `train_loss` and `val_loss` are mean cross-entropy, always measured with `train = false` (except in run D); **lower is better**, and the floor for `train_loss` on this noisy training set is 0.5095. `train_acc` and `val_acc` are fractions correct, **higher is better**; `train_acc` cannot honestly exceed ~0.79 because 20.67% of the labels are wrong. `sum_w2` is the sum of squares of all 67 074 parameters — the quantity weight decay shrinks; it has no "good" direction by itself, but a run whose `sum_w2` keeps climbing is a run whose decision boundary is getting sharper. `bad` is the early-stopping counter: consecutive checks without a new best.

**Block A** (full run shown in the chart below; the paste above samples it).

| epoch | train_loss | val_loss | train_acc | val_acc | sum_w2 |
|---|---|---|---|---|---|
| 60 | 0.4858 | **0.3175** | 0.780 | 0.903 | 385.8 |
| 150 | 0.4388 | 0.3608 | 0.797 | 0.893 | 848.6 |
| 300 | 0.3629 | 0.4276 | 0.830 | 0.867 | 1949.1 |

Trace the memorisation with digits. The lowest training loss a model can reach *without* memorising noise is the entropy of a 20.67% flip rate: `−(0.7933 × ln 0.7933 + 0.2067 × ln 0.2067) = 0.7933 × 0.2315 + 0.2067 × 1.5767 = 0.1837 + 0.3259 = 0.5095`. Run A is at 0.4858 by epoch 60 and 0.3629 by epoch 300, i.e. 0.1466 *below* the floor. Train accuracy 0.830 against a maximum honest 0.7933 says the same thing in another unit: it is now getting roughly `(0.830 − 0.793) × 300 ≈ 11` of the 62 flipped points "right" by memorising them. Validation paid for it: 0.3175 → 0.4276 in loss, 0.903 → 0.867 in accuracy.

![Train and validation loss per epoch for the unregularised run, with the early-stopping point marked](assets/2026-12-16-1-chart-1.png)

*Figure 3: panel (a), the unregularised run A. Training loss crosses the label-noise floor at about epoch 30 and keeps going; validation loss bottoms out at 0.3175 at epoch 60 and climbs from there. Generated from the block A output with `python3 dojo/engine/chart.py dojo/lessons/assets/2026-12-16-1-chart-1.json`.*

**Verdict:** the classic overfitting signature, and the floor turns it from a judgement call into arithmetic — below 0.5095 the training loss is being bought with memorised noise.

**Block B** is the same model with `Dropout::new(0.5)` and `weight_decay: 1e-4`.

| | run A | run B |
|---|---|---|
| best val_loss | 0.3175 @ epoch 60 | **0.3058** @ epoch 240 |
| train_loss @ 300 | 0.3629 (0.1466 below the floor) | 0.4563 (0.0532 below) |
| val_loss @ 300 | 0.4276 | 0.3486 |
| val_acc @ 300 | 0.867 | 0.907 |
| sum_w2 @ 300 | 1949.1 | 1287.9 |

![Train and validation loss per epoch with dropout and weight decay](assets/2026-12-16-1-chart-2.png)

*Figure 4: panel (b), run B. The two curves stay far closer together, the validation minimum is lower (0.3058 against 0.3175), and the final validation loss is 0.3486 instead of 0.4276. Generated from the block B output with `python3 dojo/engine/chart.py dojo/lessons/assets/2026-12-16-1-chart-2.json`.*

**Verdict:** dropout works, and the credit is almost entirely dropout's. Demo 3 of the Scala script shows `weight_decay = 1e-4` at `lr = 3e-3` multiplies a weight by 0.999100 over the whole run — 0.09%. The `sum_w2` difference (1287.9 against 1949.1) is a consequence of smaller, more spread-out activations under masking, not of decay. Note too that B's validation loss sits *below* its training loss all run: not a bug, just a clean validation set compared against a 20%-corrupted training set.

**Block C** is run A plus the early-stopping controller, and it is deterministic, so its rows match A's exactly. `bad` climbs 1, 2, 3 at epochs 70, 80, 90 and the run stops; the weights that produced `val_loss = 0.3175` at epoch 60 are in `best.safetensors`.

**Verdict:** early stopping bought the same validation loss as the best point of the 300-epoch run for 90 epochs of compute — 30% of the budget — and the saved checkpoint is what makes that true. Without it you would ship epoch 90's weights at 0.3596, which is 13% worse than the number you stopped on.

**Block D** sets `train = true` in the validation forward pass, so every measurement masks half the units at random.

| epochs 100–300 | run B (`train = false`) | run D (`train = true`) |
|---|---|---|
| range of val_loss | 0.3058 – 0.3629 (0.0571) | 0.3114 – 0.3929 (0.0815) |
| mean jump between consecutive checks | 0.0182 | 0.0220 |

Two effects, both visible. The spread is 43% wider, because each check evaluates a different random sub-network rather than the model you are about to ship. And the level is biased *upward*: cross-entropy is convex, so the average loss of the masked networks is at least the loss of the averaged network (Jensen's inequality) — D's best is 0.3114 where B's is 0.3058, on an otherwise identical configuration. Look at D at epochs 270 and 290: 0.3114 then 0.3725, a 0.06 swing from 20 epochs of training that moved `train_loss` by 0.0016.

**Verdict:** a validation number measured with dropout on is both noisier and pessimistic. With patience 3 it will stop you at a random epoch and save a random checkpoint — the bug is silent, because nothing crashes and the numbers look plausible.

**Block E** sweeps `weight_decay` with dropout off.

![Train and validation loss at epoch 300 against weight-decay strength](assets/2026-12-16-1-chart-3.png)

*Figure 5: validation loss falls monotonically (0.4276 → 0.3058) as weight decay rises from 0 to 1.0, while training loss rises (0.3629 → 0.5097) towards the 0.5095 noise floor. Adapted from the regularisation-strength picture in the CS231n notes, "Neural Networks Part 2", §Regularization, https://cs231n.github.io/neural-networks-2/, drawn from this lab's own numbers.*

**Verdict:** the strength is the hyperparameter, not the presence of the term. `1e-4` is indistinguishable from zero (0.4755 against 0.4276 — within this problem's run-to-run noise, and `sum_w2` actually *higher* at 2050.8 than at 1949.1). At `1e-1` the weights are cut to 931.8 and validation loss drops to 0.3507; at `1.0`, `sum_w2` collapses to 154.1, training loss lands at 0.5097 — within 0.0002 of the noise floor, the mark of a model that has fitted the signal and nothing else — and validation loss is the best of the sweep, 0.3058.

### Cause → consequence

1. **Cause.** The network has 67 074 parameters and 300 training points, 62 of them mislabelled, so the cheapest way to lower training loss after epoch ~30 is to carve out the mislabelled points individually.
2. **Mechanism.** Carving them out requires large, peaky weights: `sum_w2` rises from 197.0 to 1949.1 across run A. Dropout makes that unprofitable by deleting half the units at random on every step, so no single unit can hold a memorised example; weight decay makes it directly expensive by multiplying every weight by `(1 − lr·λ)` each step; early stopping refuses to pay for it at all by quitting at the validation minimum.
3. **Consequence.** With dropout 0.5 the best validation loss improves from 0.3175 to 0.3058 and the final validation loss from 0.4276 to 0.3486; with `weight_decay = 1.0` the training loss is pinned at the noise floor and validation loss reaches 0.3058; with early stopping the same 0.3175 costs 90 epochs instead of 300.
4. **In practice.** Compute your noise floor when you can — it converts "is this overfitting?" into a comparison. Always wire early stopping with a saved checkpoint first, because it is free and it bounds the damage of every other mistake. Then treat `weight_decay` as a dial to sweep over orders of magnitude rather than a flag to set, since `1e-4` at a small learning rate is arithmetically equivalent to leaving it off. And put the `train` flag under test: run one batch through the model twice in eval mode and assert the two losses are identical — that single assertion catches the whole class of bug that run D represents.

## Self-check
1. Your training loss on a dataset where you know 10% of the labels are wrong has fallen to 0.18, and validation loss is rising. Why is 0.18 by itself proof of memorisation, and what is the number you compare it against? <details><summary>Answer</summary>Compare it against the entropy of the label noise: a model that has learned the true boundary perfectly and memorised nothing still gets the 10% wrong labels wrong, so its expected training cross-entropy is `−(0.9·ln 0.9 + 0.1·ln 0.1) = 0.9×0.10536 + 0.1×2.30259 = 0.0948 + 0.2303 = 0.3251`. A training loss of 0.18 is below that floor, which is only reachable by assigning high confidence to individual mislabelled points — i.e. by memorising them. In the lab the same calculation with a 20.67% flip rate gives 0.5095, and run A ends at 0.3629, 0.1466 underneath it (block A).</details>
2. You add `Dropout::new(0.5)` to a candle model and validation loss gets worse and noticeably noisier, while training loss barely moves. Name two distinct bugs that produce exactly this, and the one-line check for each. <details><summary>Answer</summary>First, the `train` flag is `true` during evaluation: `forward_t(x, true)` masks half the units in the validation pass, which is block D of the lab — the spread between consecutive checks widens from 0.0182 to 0.0220 and the whole curve is biased upward by Jensen's inequality, because cross-entropy is convex and you are averaging the losses of thinned networks instead of evaluating the averaged one. Check: run the same batch through the model twice in eval mode and assert the losses are bit-identical. Second, the meaning of `p` is inverted: candle's `Dropout::new(p)` takes the probability of **dropping**, while the CS231n code uses `p` as the probability of **keeping**, so `Dropout::new(0.9)` ported from a notebook that kept 90% actually drops 90% and destroys the signal. Check: print the fraction of non-zero activations after the layer in training mode; it should be about `1 − p`.</details>
3. You inherit a config with `AdamW(lr=1e-4, weight_decay=1e-4)` and a 2000-step fine-tune. How much regularisation is that, and how would you decide what to change? <details><summary>Answer</summary>Essentially none. candle's AdamW applies `w ← w·(1 − lr·λ)` per step, so the per-step factor is `1 − 1e-4 × 1e-4 = 1 − 1e-8`, and over 2000 steps `(1 − 1e-8)^2000 ≈ 0.99998` — a 0.002% shrink. (The lab's `lr = 3e-3`, `λ = 1e-4` case is already as good as nothing at 0.999100 over 3000 steps, demo 3.) Decide by sweeping orders of magnitude — 0, 1e-2, 1e-1, 1 — and reading validation loss, as block E does: validation loss falls monotonically 0.4276 → 0.3058 across that sweep while `sum_w2` falls 1949.1 → 154.1. One caution: the useful value scales with `lr` and with the number of steps, so a decay tuned for one schedule is not transferable to another, which is why it is swept rather than copied.</details>

## Sources
- [Kaggle Learn — Intro to Deep Learning](https://www.kaggle.com/learn/intro-to-deep-learning) — Lesson 4 "Overfitting and Underfitting" supplied the train/validation learning-curve framing and the early-stopping-with-patience recipe (monitor validation loss, allow a few bad epochs, restore the best weights); Lesson 5 "Dropout and Batch Normalization" frames dropout and normalisation as the two standard layer-level regularisers; accessed 2026-12-16.
- [Srivastava et al. — Dropout: A Simple Way to Prevent Neural Networks from Overfitting (JMLR 2014)](https://jmlr.org/papers/v15/srivastava14a.html) — the primary source for dropout; the abstract supplied the quoted statement of the key idea, and §"Model Description" with Figure 1 supplied the thinned-sub-network picture replicated as Figure 2 and the train-time masking / test-time averaging argument. Nitish Srivastava, Geoffrey Hinton, Alex Krizhevsky, Ilya Sutskever and Ruslan Salakhutdinov, JMLR 15(56):1929–1958, 2014; accessed 2026-12-16.
- [CS231n notes — Neural Networks Part 2](https://cs231n.github.io/neural-networks-2/) — Stanford CS231n course notes by Andrej Karpathy; §"Regularization" supplied both quoted passages (the "peaky versus diffuse weight vectors" reading of L2 with the `W += -lambda * W` update, and the case for inverted dropout scaling at train time), the `p`-as-keep-probability convention that candle inverts, and the regularisation-strength picture adapted as Figure 5; accessed 2026-12-16.
- candle source, read locally at `candle-nn 0.8.4`: `src/optim.rs` (`let next_theta = (theta.as_tensor() * (1f64 - lr_lambda))?;`, the decoupled decay used in Figure 1 and demo 3) and `src/ops.rs` (`let scale = 1.0 / (1.0 - drop_p as f64);` with the mask `rand.ge(&drop_p)`, i.e. inverted dropout with `p` meaning *drop*); the crate is published at https://crates.io/crates/candle-nn; accessed 2026-12-16.

## Next on this track
Next on AI / ML foundations: **Convolutional networks: the intuition** (rung 18 of 38, Intermediate).
