---
id: 2026-12-25-2
date: 2026-12-25
day: 64
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: Choosing synthetic pretraining data by where the model is weakest
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-25T07:06:23Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
- title: Building Robust and Domain-Adapted Tabular Foundation Models
  url: https://huggingface.co/blog/ibm-research/rad-tfm
- title: Robust Tabular Foundation Models (arXiv:2512.03307)
  url: https://arxiv.org/abs/2512.03307
- title: Hugging Face blog index
  url: https://huggingface.co/blog
---
# Choosing synthetic pretraining data by where the model is weakest

> Fresh · AI / ML foundations · Intermediate · ~25 min · from today's feeds

## Why this matters
Today's core lesson took a pretrained network, kept its body and trained a new head, then used augmentation to tell the model which changes to an input leave the label alone. This item from IBM Research is those same two moves pushed to the research frontier: keep the weights and the architecture, and instead design the *whole* synthetic training distribution, aiming it at the places where the model is already losing to a plain gradient-boosted tree. It is the clearest recent demonstration that for a foundation model "more data" and "better data" are different levers, and that the second one is much cheaper.

## Primer
A tabular foundation model (TFM) predicts a column of a table it was never trained on. You hand it a dataset: some rows carry the target, the rest do not; one forward pass reads the labelled rows as context and predicts the rest. A *task* here is not a row — it is an entire dataset, and nothing is fitted per dataset. Prediction is in-context, the way a prompt is.

```mermaid
flowchart TD
  A["One task = one whole table"] --> B["Labelled rows: features and target"]
  A --> C["Query rows: features only"]
  B --> D["Frozen TFM reads both in one forward pass"]
  C --> D
  D --> E["Predicted targets for the query rows"]
```
*Figure 1: in-context prediction over a table — the unit of training is a dataset, not a row. Source: lesson diagram of the TFM setup described in IBM Research, "Building Robust and Domain-Adapted Tabular Foundation Models", 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm*

Because one training example is a whole dataset, pretraining needs millions of them, and the public supply is nowhere near that. TFMs are therefore pretrained on synthetic tables drawn from **structural causal models** (SCMs): a small random graph in which each node is computed from its parents by a randomly chosen function plus noise — say `x3 = tanh(1.7*x1 - 0.4*x2) + e` — after which one node becomes the target and some columns are hidden or deleted. A *generator configuration* is one setting of those random choices.

**ROC-AUC** is the probability a randomly chosen positive row scores above a randomly chosen negative one: 0.5 is chance, 1.0 perfect, higher better. **Log-loss** is the mean negative log probability given to the true label: lower better, and it punishes confident mistakes. **Win rate against baseline X** is the fraction of benchmark datasets on which the model beats X, so 50% is level.

Two core rungs carry this: **ai-ml-19, transfer learning and data augmentation** (today's core lesson) — pretrained weights can be trained further, and augmentation is how you tell a model which variations matter; and **ai-ml-17, regularisation** — extra features are not free where there is no signal to use them on.

## The idea

### The training distribution is the knob, not the data volume
A TFM's pretraining corpus is not scraped, it is *generated*. That makes it unusual among foundation models: the people training it control the data distribution exactly, by choosing how the random generators are configured. IBM Research's RAD-TFM takes that control seriously and treats the distribution over generators as something to optimise rather than something to fix once and scale up.

> "building more capable, reliable, and specialized foundation models not simply by training on more data"
> — IBM Research, *Building Robust and Domain-Adapted Tabular Foundation Models*, 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm

The search signal is the **optimality gap**: for a given generator configuration, how far the TFM falls short of the best conventional algorithm — XGBoost, CatBoost, a random forest — fitted on that same data. A configuration with a large gap is a region of problem space where a decades-old tree ensemble still wins, which is exactly the region where more training will pay.

```mermaid
flowchart TD
  P["Pretrained TFM, weights unchanged"] --> S["Adversary searches generator configurations"]
  R["Reference distribution built from real datasets"] --> S
  S --> W["Configurations with the largest optimality gap"]
  W --> G["Sample fresh synthetic datasets"]
  G --> T["Continue training the same weights"]
  T --> S
  T --> O["Same architecture, same inference procedure"]
```
*Figure 2: the RAD-TFM loop — search for weak generator settings, train on fresh data from them, search again. Source: drawn from the mechanism described in IBM Research, "Building Robust and Domain-Adapted Tabular Foundation Models", 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm*

### An adversary with a leash
The search is adversarial: one side moves probability mass toward generator settings the model handles badly, the other side trains on what it is given.

> "The adversary can shift a distribution over synthetic generators toward configurations with larger optimality gaps"
> — IBM Research, *Building Robust and Domain-Adapted Tabular Foundation Models*, 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm

Left alone, that adversary would drift into pathological corners nobody cares about. Distributionally robust optimisation supplies the leash: the shifted distribution is constrained to stay close to a reference distribution built from real-world datasets, using meta-features to describe them, Bayesian optimisation to fit generator settings to those descriptions, and optimal transport to measure "close". The predecessor paper describes the same construction as "a model-agnostic adversarial training framework" (Peroni, Le and Sheinin, *Robust Tabular Foundation Models*, 2025-12-02, https://arxiv.org/abs/2512.03307) — nothing in it depends on the TFM's internals.

### What a weak configuration looks like
One weakness the method surfaces is **value-dependent missingness**: a cell is missing *because* of what its value would have been. A model that fills missing numbers with the column mean destroys exactly the information that made them missing.

```scala
// file: Vdm.scala
@main def vdm(): Unit =
  val xs = (1 to 10).map(_ / 10.0)
  val y = xs.map(x => if x > 0.5 then 1 else 0)
  val seen = xs.map(_ <= 0.5)
  val mu = xs.zip(seen).filter(_._2).map(_._1).sum / seen.count(identity)
  val imp = xs.zip(seen).map((x, s) => if s then x else mu)
  println(f"imputed mean of the seen values = $mu%.2f")
  println(f"class 0 mean after imputation = ${imp.zip(y).filter(_._2 == 0).map(_._1).sum / 5}%.2f")
  println(f"class 1 mean after imputation = ${imp.zip(y).filter(_._2 == 1).map(_._1).sum / 5}%.2f")
```

```text
imputed mean of the seen values = 0.30
class 0 mean after imputation = 0.30
class 1 mean after imputation = 0.30
```

Every high value went missing, so the mean of what remains is 0.30, and after imputation both classes sit on 0.30. A feature that separated the classes perfectly now separates nothing — and a tree that routes missing values down their own branch loses nothing at all, which is why the gap against XGBoost opens up here.

The repair is to stop throwing the missingness away and feed it in as its own feature.

```scala
// file: Ind.scala
@main def ind(): Unit =
  val xs = (1 to 10).map(_ / 10.0)
  val y = xs.map(x => if x > 0.5 then 1 else 0)
  val miss = xs.map(_ > 0.5)
  val c0 = miss.zip(y).filter(_._2 == 0).count(_._1) / 5.0
  val c1 = miss.zip(y).filter(_._2 == 1).count(_._1) / 5.0
  println(f"indicator mean, class 0 = $c0%.2f")
  println(f"indicator mean, class 1 = $c1%.2f")
  println(f"separation the indicator gives = ${c1 - c0}%.2f")
```

```text
indicator mean, class 0 = 0.00
indicator mean, class 1 = 1.00
separation the indicator gives = 1.00
```

The indicator alone carries the whole signal: 1.00 apart between the classes where the imputed value was 0.00 apart. In RAD-TFM nobody hand-codes that fix — the model learns it because the adversary keeps serving tasks that punish ignoring it.

### Continued training, not a new model
The crucial engineering property is that the loop touches only the weights.

> "No changes to the underlying TFM architecture or inference procedure are required."
> — IBM Research, *Building Robust and Domain-Adapted Tabular Foundation Models*, 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm

That is the same shape as the core lesson's fine-tuning story — pretrained body, continued gradient steps — with the twist that the training *data* is generated to order rather than collected. Augmentation told a vision model which transformations to ignore; here the whole training distribution is designed to tell the model which problem structures it must stop ignoring.

### What it buys
On TabPFN V2 the authors report up to 10.8 percentage points higher mean normalised ROC-AUC than the strongest baseline across six benchmarks, using fewer than 100,000 synthetic datasets, under 0.1% of the original pretraining corpus (IBM Research, 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm).

> "We outperform leading predictive models by up to 10.8 percentage points in normalized AUC"
> — IBM Research, *Building Robust and Domain-Adapted Tabular Foundation Models*, 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm

On TabICL V2 across 177 datasets, normalised AUC moves from 0.837 to 0.868, against 0.850 for compute-matched conventional fine-tuning; on TabPertNet across 70 datasets the trained model beats at least one stronger conventional algorithm on 18 datasets versus 1 under conventional fine-tuning (IBM Research, 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm). The predecessor paper reports up to 6% mean normalised AUC improvement on TabPFN V2 with fewer than 100k additional synthetic datasets (Peroni, Le and Sheinin, 2025-12-02, https://arxiv.org/abs/2512.03307).

![Kumo win rate against TabPFN-3.5 before and after RAD-TFM training](assets/2026-12-25-2-chart-2.png)

*Figure 3: the reported effect on a frontier model, on exactly the weakness the lab below reproduces. Adapted from IBM Research, "Building Robust and Domain-Adapted Tabular Foundation Models", 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm*

The sharpest number is on Kumo, an NVIDIA frontier model: its win rate against TabPFN-3.5 on value-dependent-missingness tasks went from 12% to 92% and its log-loss gap from +0.022 to −0.016, with no overall regression on a 206-dataset benchmark, averaged over two training runs; on 40 real datasets with missingness injected at 77% the log-loss win rate rose from 30% to 60%, KDDCup09 churn AUC from 0.703 to 0.720, and sepsis prediction on PhysioNet 2019 also improved (IBM Research, 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm).

> "increase a frontier model's win rate from 12% to 92% on previously challenging prediction tasks"
> — IBM Research, *Building Robust and Domain-Adapted Tabular Foundation Models*, 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm

### Where it stops
The method can only reweight what the generator family can express. If a structure is absent from the generators, no amount of searching conjures it:

> "reweighting non-temporal generators cannot compensate for missing temporal structure"
> — IBM Research, *Building Robust and Domain-Adapted Tabular Foundation Models*, 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm

Adding temporal mechanisms to the generators helped only partly. Gains on the 16 datasets with naturally occurring missing data were modest on average, though a few tasks improved considerably. And the optimality gap is not computed exactly — it is estimated as a lower bound from whatever baselines you ran, so the adversary is steering by an approximation. This is a company blog post tied to a NeurIPS 2026 paper, and the figures are the authors' own.

## Lab

**The question:** can you locate the one generator setting where a fixed in-context model trails a per-dataset baseline, and does repairing that setting leave the other settings alone?

### Step 1 — the generator family
Five configurations, each a different way of corrupting the same underlying problem. The label depends only on a hidden feature `x1` (1 when `x1 > 0.5`), a second feature `x2` is pure noise, and three knobs vary: label noise, the fraction of `x1` values that go missing, and whether missingness depends on the value — `vdm-*` configurations hide `x1` only when it is above 0.5, which is the weakness RAD-TFM found in real TFMs.

### Step 2 — the two learners
The **model** stands in for the TFM: a nearest-centroid predictor over the labelled rows, fitted nowhere, with a fixed feature recipe (mean-impute `x1`, use `x2` as is). The **baseline** stands in for XGBoost: a decision stump refitted on every dataset, searching thresholds on both features *and* a separate branch for missing values, which is how gradient-boosted trees actually handle them.

### Step 3 — run it
Round 1 measures the gap everywhere. The adversary is just `argmax`. Round 2 is "continued training": the model gets one cheap capability the weak configuration motivates — a missingness indicator feature — and every configuration is re-measured on identical data, because the seed is reset per configuration.

```scala
// file: Lab.scala
// A miniature of the RAD-TFM loop: measure the optimality gap for every generator
// configuration, let an adversary pick the worst one, repair the model, re-measure.

final class Lcg(private var s: Long):
  def nextDouble(): Double =
    s = s * 6364136223846793005L + 1442695040888963407L
    (s >>> 11).toDouble / 9007199254740992.0

case class GenCfg(name: String, noise: Double, pMissing: Double, valueDependent: Boolean)
case class Row(x1: Double, x2: Double, missing: Boolean, y: Int)
case class Stump(feat: Int, t: Double, flip: Boolean, mLabel: Int)

val configs = Vector(
  GenCfg("clean",   0.05, 0.0, false),
  GenCfg("noisy",   0.25, 0.0, false),
  GenCfg("mcar-40", 0.05, 0.4, false),
  GenCfg("vdm-40",  0.05, 0.4, true),
  GenCfg("vdm-60",  0.05, 0.6, true)
)

def makeDataset(cfg: GenCfg, n: Int, rng: Lcg): Vector[Row] =
  Vector.fill(n) {
    val x1 = rng.nextDouble()
    val x2 = rng.nextDouble()
    val truth = if x1 > 0.5 then 1 else 0
    val y = if rng.nextDouble() < cfg.noise then 1 - truth else truth
    val pm =
      if !cfg.valueDependent then cfg.pMissing
      else if x1 > 0.5 then math.min(1.0, 2 * cfg.pMissing) else 0.0
    Row(x1, x2, rng.nextDouble() < pm, y)
  }

def observedMean(rows: Vector[Row]): Double =
  val obs = rows.filterNot(_.missing).map(_.x1)
  if obs.isEmpty then 0.5 else obs.sum / obs.size

def features(r: Row, mu: Double, indicator: Boolean): Vector[Double] =
  val x1 = if r.missing then mu else r.x1
  val base = Vector(x1, r.x2)
  if indicator then base :+ (if r.missing then 1.0 else 0.0) else base

def centroid(rows: Vector[Row], mu: Double, ind: Boolean): Vector[Double] =
  if rows.isEmpty then Vector.empty
  else rows.map(features(_, mu, ind)).transpose.map(c => c.sum / c.size)

def dist2(a: Vector[Double], b: Vector[Double]): Double =
  a.zip(b).map((x, y) => (x - y) * (x - y)).sum

def modelAccuracy(support: Vector[Row], query: Vector[Row], ind: Boolean): Double =
  val mu = observedMean(support)
  val c0 = centroid(support.filter(_.y == 0), mu, ind)
  val c1 = centroid(support.filter(_.y == 1), mu, ind)
  if c0.isEmpty || c1.isEmpty then 0.5
  else
    val hits = query.count { r =>
      val f = features(r, mu, ind)
      val p = if dist2(f, c1) < dist2(f, c0) then 1 else 0
      p == r.y
    }
    hits.toDouble / query.size

def predictStump(r: Row, s: Stump): Int =
  if s.feat == 1 && r.missing then s.mLabel
  else
    val v = if s.feat == 1 then r.x1 else r.x2
    val p = if v > s.t then 1 else 0
    if s.flip then 1 - p else p

def fitStump(support: Vector[Row]): Stump =
  val cands =
    for
      f <- Vector(1, 2)
      t <- (1 to 19).map(_ / 20.0).toVector
      flip <- Vector(false, true)
      m <- Vector(0, 1)
    yield Stump(f, t, flip, m)
  cands.maxBy(s => support.count(r => predictStump(r, s) == r.y))

def stumpAccuracy(support: Vector[Row], query: Vector[Row]): Double =
  val s = fitStump(support)
  query.count(r => predictStump(r, s) == r.y).toDouble / query.size

val nTasks = 20
val nSupport = 60
val nQuery = 60

def evaluate(cfg: GenCfg, ind: Boolean): (Double, Double) =
  val rng = Lcg(20261225L)
  var m = 0.0
  var b = 0.0
  for _ <- 1 to nTasks do
    val (sup, qry) = makeDataset(cfg, nSupport + nQuery, rng).splitAt(nSupport)
    m += modelAccuracy(sup, qry, ind)
    b += stumpAccuracy(sup, qry)
  (m / nTasks, b / nTasks)

@main def lab(): Unit =
  println(s"generator family: ${configs.size} configurations, $nTasks tasks each, "
    + s"$nSupport labelled rows + $nQuery query rows per task\n")

  println("ROUND 1 -- pretrained model: mean imputation, no missingness indicator")
  println(f"${"config"}%-9s ${"miss%"}%6s ${"model"}%7s ${"stump"}%7s ${"gap"}%7s")
  val before = configs.map(c => c -> evaluate(c, false))
  for (c, (m, b)) <- before do
    val missRate = if c.valueDependent then math.min(1.0, 2 * c.pMissing) / 2 else c.pMissing
    println(f"${c.name}%-9s ${missRate * 100}%5.0f%% $m%7.3f $b%7.3f ${b - m}%7.3f")

  val gapsBefore = before.map((c, mb) => c.name -> (mb._2 - mb._1)).toMap
  val worst = gapsBefore.maxBy(_._2)
  println(f"\nadversary picks: ${worst._1} (largest optimality gap ${worst._2}%.3f)")

  val probe = makeDataset(configs.find(_.name == worst._1).get, nSupport, Lcg(20261225L))
  val mu = observedMean(probe)
  val neg = probe.filter(_.y == 0)
  val pos = probe.filter(_.y == 1)
  val ind0 = neg.count(_.missing).toDouble / neg.size
  val ind1 = pos.count(_.missing).toDouble / pos.size
  println(f"probe task on ${worst._1}: observed mean of x1 = $mu%.3f")
  println(f"  centroid x1 (imputed): class 0 = ${centroid(neg, mu, false).head}%.3f, "
    + f"class 1 = ${centroid(pos, mu, false).head}%.3f")
  println(f"  missing-rate:          class 0 = $ind0%.3f, class 1 = $ind1%.3f")

  println("\nROUND 2 -- after continued training on that configuration: + missingness indicator")
  println(f"${"config"}%-9s ${"model"}%7s ${"stump"}%7s ${"gap"}%7s ${"gap b4"}%8s ${"change"}%8s")
  val after = configs.map(c => c -> evaluate(c, true))
  for (c, (m, b)) <- after do
    val g = b - m
    val g0 = gapsBefore(c.name)
    println(f"${c.name}%-9s $m%7.3f $b%7.3f $g%7.3f $g0%8.3f ${g - g0}%+8.3f")

  val worstAfter = after.map((c, mb) => c.name -> (mb._2 - mb._1)).toMap.maxBy(_._2)
  println(f"\nlargest remaining gap: ${worstAfter._1} (${worstAfter._2}%.3f)")
```

Run it with `scala Lab.scala`. Real output:

```text
generator family: 5 configurations, 20 tasks each, 60 labelled rows + 60 query rows per task

ROUND 1 -- pretrained model: mean imputation, no missingness indicator
config     miss%   model   stump     gap
clean         0%   0.922   0.953   0.032
noisy         0%   0.728   0.725  -0.003
mcar-40      40%   0.718   0.753   0.036
vdm-40       40%   0.603   0.953   0.350
vdm-60       50%   0.504   0.947   0.442

adversary picks: vdm-60 (largest optimality gap 0.442)
probe task on vdm-60: observed mean of x1 = 0.265
  centroid x1 (imputed): class 0 = 0.259, class 1 = 0.270
  missing-rate:          class 0 = 0.000, class 1 = 0.971

ROUND 2 -- after continued training on that configuration: + missingness indicator
config      model   stump     gap   gap b4   change
clean       0.922   0.953   0.032    0.032   +0.000
noisy       0.728   0.725  -0.003   -0.003   +0.000
mcar-40     0.682   0.753   0.072    0.036   +0.036
vdm-40      0.863   0.953   0.090    0.350   -0.260
vdm-60      0.957   0.947  -0.010    0.442   -0.452

largest remaining gap: vdm-40 (0.090)
```

### Reading the output

**Round 1 — where is the model weak?** Columns: `miss%` is the average fraction of `x1` values hidden; `model` and `stump` are mean accuracy on the 60 query rows over 20 tasks (higher is better); `gap` is `stump − model`, the optimality gap (lower is better for the model, and a positive gap means the old algorithm wins).

| config | miss% | model | stump | gap |
|---|---|---|---|---|
| clean | 0% | 0.922 | 0.953 | 0.032 |
| noisy | 0% | 0.728 | 0.725 | −0.003 |
| mcar-40 | 40% | 0.718 | 0.753 | 0.036 |
| vdm-40 | 40% | 0.603 | 0.953 | 0.350 |
| vdm-60 | 50% | 0.504 | 0.947 | 0.442 |

Label noise hurts both learners equally — `noisy` costs the model 0.922 − 0.728 = 0.194 accuracy but the gap stays at −0.003, so noise is *not* a weakness of the model, it is a property of the problem. Missing data at random costs accuracy too (0.922 → 0.718) and barely moves the gap: 0.036 against 0.032. Only value-dependence opens a chasm: on `vdm-60` the stump still scores 0.947 while the model falls to 0.504, a coin flip. The printed gap 0.442 is computed before rounding; the displayed columns give 0.947 − 0.504 = 0.443.

The probe lines say why. With 60% of the above-0.5 values hidden, the surviving `x1` values average 0.265, so every missing cell is filled with 0.265. The class-0 centroid lands at 0.259 and the class-1 centroid at 0.270 — 0.011 apart on the only informative feature, against a noise feature `x2` whose centroids differ by chance alone. Meanwhile the missingness the model discarded is nearly a perfect label: 0.000 of class-0 rows are missing against 0.971 of class-1 rows.

**Verdict:** the gap, not raw accuracy, is the right search signal — it ignores difficulty the model cannot do anything about and points straight at `vdm-60`, the one configuration where information exists and the model is throwing it away.

**Round 2 — what does the repair cost elsewhere?**

| config | gap before | gap after | change |
|---|---|---|---|
| clean | 0.032 | 0.032 | +0.000 |
| noisy | −0.003 | −0.003 | +0.000 |
| mcar-40 | 0.036 | 0.072 | +0.036 |
| vdm-40 | 0.350 | 0.090 | −0.260 |
| vdm-60 | 0.442 | −0.010 | −0.452 |

The targeted configuration collapses: model accuracy 0.504 → 0.957, gap 0.442 → −0.010, so the model now edges past the per-dataset baseline. `vdm-40`, never targeted, improves almost as much (0.350 → 0.090) because it shares the structure. `clean` and `noisy` are bit-for-bit unchanged — with no missing cells the indicator is a constant-zero column that shifts both centroids identically and cancels in the distance. `mcar-40` gets *worse*, 0.036 → 0.072: there the indicator is roughly 0.4 for both classes, pure sampling noise added to the distance computation, costing 0.718 − 0.682 = 0.036 accuracy. That is the regularisation trade-off in miniature, and it is why the real system constrains the adversary to stay near a reference distribution of real datasets instead of chasing the worst corner it can find.

**Verdict:** targeted continued training moved the targeted weakness by 0.452 and the related one by 0.260, at a cost of 0.036 on one unrelated configuration — a good trade, but not a free one.

### Cause → consequence
1. **Cause:** a TFM's pretraining data is generated, so its weaknesses are a property of the generator distribution rather than of a fixed corpus.
2. **Mechanism:** scoring each generator configuration by the optimality gap against a strong per-dataset baseline turns "where is the model weak" into a search problem, and distributionally robust optimisation keeps that search anchored to configurations resembling real data.
3. **Consequence:** continuing training on fresh samples from the high-gap configurations fixes the weakness without touching the architecture, the inference path, or the original pretraining corpus — under 0.1% of it sufficed for the reported 10.8-point gain on TabPFN V2 (IBM Research, 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm).
4. **In practice:** when you own a model's training data generator, the cheapest improvement is usually not more samples but a measurement of where a dumber method still beats you, followed by samples aimed there — and you must measure the collateral cost on the configurations you did not target, as `mcar-40` shows.

![Optimality gap per generator configuration before and after the repair](assets/2026-12-25-2-chart-1.png)

*Figure 4: the lab's optimality gaps, round 1 against round 2. The targeted `vdm-60` falls from 0.442 to −0.010 while `mcar-40` rises from 0.036 to 0.072. Generated from the lab output above.*

## Self-check
1. Why is the optimality gap a better search signal for the adversary than the model's raw accuracy? <details><summary>Answer</summary>Raw accuracy mixes two things: difficulty the model cannot remove (label noise) and information the model is failing to use. In the lab the `noisy` configuration drops model accuracy to 0.728, the largest loss outside the value-dependent settings, yet its gap is −0.003 because the stump does no better. The gap subtracts off the irreducible difficulty by measuring against a strong per-dataset baseline, so it only flags configurations where a better model is possible.</details>
2. What stops the adversary from driving the training distribution into useless corners of generator space? <details><summary>Answer</summary>Distributionally robust optimisation constrains the shifted distribution to stay close to a reference distribution built from real-world datasets, with meta-features describing those datasets, Bayesian optimisation fitting generator settings to them and optimal transport measuring the distance (IBM Research, 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm). The lab's `mcar-40` row shows the risk concretely: optimising for one corner cost 0.036 accuracy on an untargeted configuration.</details>
3. The authors say "reweighting non-temporal generators cannot compensate for missing temporal structure". What general limit does that state, and how would you test for it before trying this method? <details><summary>Answer</summary>The method can only reweight structures the generator family can already express; it cannot invent a mechanism that no configuration produces. Adding temporal mechanisms to the generators helped only partly (IBM Research, 2026-12-15, https://huggingface.co/blog/ibm-research/rad-tfm). Before applying it, check that the structure you care about is reachable: sample from the generator family and verify that at least some configurations exhibit it — if none do, extend the family first, because no amount of searching will find what is not there.</details>

## Sources
- [Building Robust and Domain-Adapted Tabular Foundation Models](https://huggingface.co/blog/ibm-research/rad-tfm) — Matthew Peroni, Vadim Sheinin, Daby Sow and Nicholas Fuller, IBM Research, 2026-12-15 — the mechanism (adversarial search over synthetic generators, DRO anchoring, alternating continued training) and every reported number: TabPFN V2 10.8 points, TabICL V2 0.837 → 0.868, TabPertNet 18 vs 1 datasets, Kumo 12% → 92%, and the stated limits; accessed 2026-12-25.
- [Robust Tabular Foundation Models (arXiv:2512.03307)](https://arxiv.org/abs/2512.03307) — Matthew Peroni, Franck Le, Vadim Sheinin, 2025-12-02 — the predecessor paper: the "model-agnostic adversarial training framework" framing and the up-to-6% normalised AUC result on TabPFN V2; accessed 2026-12-25.
- [Hugging Face blog](https://huggingface.co/blog) — the feed this item surfaced on today; accessed 2026-12-25.

## Next on this track
Fresh lessons sit outside the ladder; next on AI / ML foundations: **Embeddings and representation learning** (rung 20 of 38, Intermediate).
