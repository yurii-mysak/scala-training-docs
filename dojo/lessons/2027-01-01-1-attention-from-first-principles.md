---
id: 2027-01-01-1
date: 2027-01-01
day: 71
slot: core
track: ai-ml
domain: ai-ml
rung: ai-ml-21
level: I
title: Attention from first principles
est_min: 30
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2027-01-01T06:53:40Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: 3Blue1Brown — Neural Networks
  url: https://www.3blue1brown.com/topics/neural-networks
- title: Vaswani et al. — Attention Is All You Need (2017)
  url: https://arxiv.org/abs/1706.03762
- title: StatQuest — Attention for Neural Networks
  url: https://statquest.org/video-index/
---
# Attention from first principles

> AI / ML foundations · Intermediate · ~30 min · rung 21 of 38 · needs: Embeddings and representation learning (ai-ml-20)

## Why this matters
Most of the FLOPs and nearly all of the awkward operational constraints of an LLM — the context-window ceiling, cost that grows faster than linearly in prompt length, a KV cache that dominates inference memory — fall out of the shape of the one operation on this page, so you cannot reason about any of them from the outside.
Attention is also the last piece of maths in the stack that still fits in forty lines of ordinary code you can run and assert against, which is the only honest way to stop treating it as a black box.
Rung 22 assembles the Transformer out of this block; this rung makes sure no part of that assembly is mysterious.

## The idea

### Meaning is in the company a token keeps

An **embedding** is a lookup table: a matrix `E` of shape `V × D`, `V` the vocabulary size and `D` the width, so token id `i` becomes the `D` numbers in row `E[i]`. One row per token *type*: "bank" gets the same numbers in "the bank of the river" and in "the bank refused the loan". A language model needs one representation per *occurrence*.

The pre-2017 answer was recurrence: read left to right carrying a hidden state `h_t = f(h_{t-1}, x_t)` of fixed width. Everything known about the first five hundred tokens must survive in that one vector by token 501 — the **fixed-size bottleneck** — over 500 sequential steps that erode the signal and forbid parallelism. Attention removes it: every position reads every other *directly*, in one step, with a learned, content-dependent weight on each.

### Queries, keys and values are three projections of the same vectors

A key-value store with a soft lookup: each token emits three vectors from its own embedding `x_i` via three **learned** matrices (what gradient descent updates):

- **query** `q_i = x_i W_q` — what it is looking for;
- **key** `k_i = x_i W_k` — what it offers as a match;
- **value** `v_i = x_i W_v` — what it contributes when matched.

> "The input consists of queries and keys of dimension d_k, and values of dimension d_v."
>
> — Vaswani et al., *Attention Is All You Need*, 2017-06-12, https://arxiv.org/abs/1706.03762

When all three come from the same sequence, this is **self-attention**. The projections make it learnable: without them a token's query would just be its own embedding, and the model could never learn that a verb's query should match a subject's key whose embedding is nowhere near it.

Match strength is the **dot product** `q · k = Σ qₜkₜ`: large and positive when the vectors point the same way, zero when orthogonal, negative when opposed.

```mermaid
flowchart TD
  Q4["query q4 of token 4, 'down'"]
  Q4 -- "0.4408" --> T1["key k1, value v1"]
  Q4 -- "0.1217" --> T2["key k2, value v2"]
  Q4 -- "0.2211" --> T3["key k3, value v3"]
  Q4 -- "0.2164" --> T4["key k4, value v4"]
  T1 --> S["out4 = 0.4408 v1 + 0.1217 v2 + 0.2211 v3 + 0.2164 v4"]
  T2 --> S
  T3 --> S
  T4 --> S
```

*Figure 1: one query against four keys; kᵢ and vᵢ belong to token i of "the cat sat down". The weights are softmax(q4 · kᵢ / √d_k), summing to 1.0000. Source: the lab output, step 4.*

### The whole operation is one line of linear algebra

Stack the per-token vectors as rows: `Q`, `K`, `V` are `n × d_k` matrices for `n` tokens. Then

`Attention(Q, K, V) = softmax(Q Kᵀ / √d_k) · V`   (Vaswani et al. 2017, §3.2.1, equation 1)

reads left to right as four steps. `Q Kᵀ` is `n × n`: entry `(i, j)` is `qᵢ · kⱼ`, the raw score of query `i` against key `j`. Dividing by `√d_k` rescales it (next section). **Softmax** makes each row a probability distribution — `softmax(s)ⱼ = exp(sⱼ) / Σₘ exp(sₘ)`, entries in (0, 1) summing to 1. Multiplying by `V` gives `n × d_k` again: row `i` is the weighted average of the value rows.

```mermaid
flowchart TD
  X["X: 4 x 8 token embeddings"] --> Q["Q = X Wq, 4 x 4"]
  X --> K["K = X Wk, 4 x 4"]
  X --> V["V = X Wv, 4 x 4"]
  Q --> S["scores = Q Kt, 4 x 4"]
  K --> S
  S --> SC["divide every entry by sqrt of d_k"]
  SC --> M["causal mask: upper triangle set to minus infinity"]
  M --> A["row-wise softmax: 4 x 4 weights, each row sums to 1"]
  A --> O["out = A V, 4 x 4"]
  V --> O
```

*Figure 2: the matrix form, with the lab's shapes. The n × n score matrix is the only object that grows with the square of the sequence length. Source: the lab, and Vaswani et al. 2017, §3.2.1, https://arxiv.org/abs/1706.03762.*

### Why divide by √d_k

If the components of `q` and `k` are independent with mean 0 and variance 1, `q · k` is a sum of `d_k` such products: mean 0, variance `d_k`, standard deviation `√d_k`. Raw scores grow with the width of the key space, and softmax is scale-sensitive — multiply every score by 8 and the distribution collapses onto its largest entry.


> "the dot products grow large in magnitude, pushing the softmax function into regions where it has extremely small gradients"
>
> — Vaswani et al., *Attention Is All You Need*, 2017-06-12, https://arxiv.org/abs/1706.03762

That is a training failure, not an ugly distribution: a softmax output of 0.9999 has a derivative near zero, so no gradient reaches `W_q` and `W_k`. Dividing by `√d_k` restores a unit scale whatever `d_k` is. The collapse, with `d_k = 64` so `√d_k = 8`:

```scala
// what the same four scores look like before and after dividing by sqrt(64) = 8
val s = Vector(1.0, 0.5, 0.2, -0.3)
println("scaled   : " + fmt(softmaxRow(s)))
println("unscaled : " + fmt(softmaxRow(s.map(_ * 8.0))))
```

```text
scaled   :  0.4295  0.2605  0.1930  0.1170
unscaled :  0.9804  0.0180  0.0016  0.0000
```

Scaled, the query mixes four tokens; unscaled it is a hard `argmax` with no usable gradient. Step 6 measures this across `d_k`:

![Largest attention weight with and without the 1/sqrt(d_k) scaling](assets/2027-01-01-1-chart-2.png)

*Figure 3: mean largest attention weight over 8 keys, 200 draws per point. Unscaled it climbs 0.5325 → 0.9515 as d_k goes 4 → 256; scaled it stays near 0.36. From the lab output, step 6.*

### The causal mask: no looking ahead

A language model predicts token `t+1` from tokens `1…t`, at every position at once. Nothing in `softmax(Q Kᵀ / √d_k) · V` stops position 2 reading position 7 — and if it does, the objective is trivial: the answer is in the input. The fix is applied to the scores:

> "We implement this inside of scaled dot-product attention by masking out (setting to −∞) all values in the input of the softmax which correspond to illegal connections."
>
> — Vaswani et al., *Attention Is All You Need*, 2017-06-12, §3.2.3, https://arxiv.org/abs/1706.03762

`exp(−∞) = 0`, so a masked key contributes nothing to the numerator or the normaliser: the row stays a valid distribution over the keys that remain. Zeroing the weight *after* the softmax is not equivalent — the row would no longer sum to 1.

```scala
// fragment from the lab, step 3: the scaled score row of token 3, "sat"
val row = Vector(-1.4068, 1.3238, 0.2451, 1.0652)
val msk = row.zipWithIndex.map((x, j) => if j > 2 then Double.NegativeInfinity else x)
println("no mask : " + fmt(softmaxRow(row)))
println("causal  : " + fmt(softmaxRow(msk)))
```

```text
no mask :  0.0299  0.4593  0.1562  0.3546
causal  :  0.0464  0.7116  0.2420  0.0000
```

Masking does not just delete the 0.3546 token 3 gave token 4: the survivors are renormalised upward, 0.4593 → 0.7116 and 0.1562 → 0.2420, because the denominator shrank. The full matrix is lower-triangular:

![Heatmap of the 4x4 causal attention weight matrix](assets/2027-01-01-1-chart-1.png)

*Figure 4: the lab's weight matrix. Row i is a distribution over keys 1…i; row 1 can look nowhere but at itself, so its weight is exactly 1.0000. Generated from the lab output, step 4.*

### The output is a weighted average of values, nothing more

The rest is arithmetic by hand: row `i` of the output is `Σⱼ Aᵢⱼ vⱼ`.

```scala
// fragment from the lab, step 5: row 3 of A times V, by hand
val w = Vector(0.4408, 0.1217, 0.2211, 0.2164)
val V = Vector(
  Vector( 0.3230, -0.3818,  1.0419, -0.5258),
  Vector(-0.9840,  0.9365,  0.2071,  0.2309),
  Vector( 1.9011,  0.3293,  0.3572,  0.1372),
  Vector(-2.2374, -0.0096, -1.4701,  1.0917))
val out3 = Vector.tabulate(4)(c => w.indices.map(i => w(i) * V(i)(c)).sum)
println("out(3)  : " + fmt(out3))
```

```text
out(3)  : -0.0412  0.0164  0.2453  0.0629
```

That is exactly the fourth row the lab's matrix multiply prints: `A · V` is four weighted averages, nothing more exotic. Being a convex combination of value rows, an output can never leave their convex hull — attention *mixes* information; the creating is done by the feed-forward layers rung 22 puts around it.

```mermaid
flowchart TD
  QQ["Q"] --> MM["MatMul"]
  KK["K"] --> MM
  MM --> SS["Scale"]
  SS --> MK["Mask (opt.)"]
  MK --> SM["SoftMax"]
  SM --> M2["MatMul"]
  VV["V"] --> M2
  M2 --> OUT["attention output"]
```

*Figure 5: the same operations as the paper draws them. Adapted from Vaswani et al., Attention Is All You Need, Figure 2 (left), https://arxiv.org/abs/1706.03762.*

### Two consequences you will meet again

**It costs n².** The score matrix has `n²` entries, each costing `d_k` multiply-adds: `O(n² · d)` time, `O(n²)` memory per head (Vaswani et al. 2017, §4, Table 1). Four tokens means 16 scores; 8192 means 67 million per head per layer — which is why a context window is a capacity decision, not a flag. Rungs 25–26 return to it.

**It is blind to order.** Permute the input rows and every score permutes the same way, so the outputs come back permuted too: `q₂ · k₇` does not know 2 precedes 7. Step 7 reverses the tokens and recovers the output rows reversed, to 1.11e-16. The causal mask is the only thing here that knows about position, and all it knows is "before"; rung 22 adds positional encodings.

## Lab

**The question:** does scaled dot-product attention with a causal mask really produce, for each token, a probability distribution over itself and the tokens before it — and what does the same code do when the mask is removed and the sentence is reversed?

One Scala 3 script, standard library only, runs in a couple of seconds. Save it as `Lab.scala` and run `scala Lab.scala`, or run `python3 dojo/engine/run_lab.py 2027-01-01-1`.

### Step 1 — embeddings and the three projections

Four tokens — `the cat sat down` — get random 8-dimensional embeddings from a seeded `scala.util.Random`, and three 8 × 4 projection matrices produce `Q`, `K`, `V`. The random weights are divided by `√d_model` (the Xavier-style initialisation every framework uses) so that the entries of `Q` and `K` start near unit variance, which is the assumption behind the `√d_k` scaling.

### Step 2 — raw scores and the scaling

`Q Kᵀ` gives the 4 × 4 score matrix; dividing by `√4 = 2` gives the scaled one. Both are printed so you can see the factor of two.

### Step 3 — the causal mask

Every entry above the diagonal is replaced by `Double.NegativeInfinity`.

### Step 4 — row-wise softmax, with assertions

Each row is exponentiated and normalised. Two assertions state the contract: every row sums to 1, and row 0 attends only to itself.

### Step 5 — the output

`A · V`, plus a check that row 0 of the output equals row 0 of `V` exactly, since its only weight is 1.

### Step 6 — why the 1/√d_k is there

For `d_k` in 4, 16, 64, 256: draw a query and eight keys from a standard normal 200 times and average the largest softmax weight, with and without the scaling.

### Step 7 — attention alone is order-blind

Drop the mask, reverse the four token rows, re-run the whole thing and compare with the reversed output of the original order.

```scala
// file: Lab.scala

import scala.util.Random

type Mat = Vector[Vector[Double]]

/** Plain textbook matrix product: (n x m) * (m x p) -> (n x p). */
def matMul(a: Mat, b: Mat): Mat =
  val bt = transpose(b)
  a.map(row => bt.map(col => row.lazyZip(col).map(_ * _).sum))

def transpose(a: Mat): Mat =
  Vector.tabulate(a.head.length, a.length)((c, r) => a(r)(c))

/** exp-normalise one row; -Infinity entries become exactly 0. */
def softmaxRow(r: Vector[Double]): Vector[Double] =
  val m = r.max
  val e = r.map(x => if x == Double.NegativeInfinity then 0.0 else math.exp(x - m))
  val s = e.sum
  e.map(_ / s)

def randMat(rows: Int, cols: Int, rng: Random, scale: Double = 1.0): Mat =
  Vector.fill(rows, cols)(rng.nextGaussian() * scale)

def fmt(v: Vector[Double]): String = v.map(x => "%7.4f".format(x)).mkString(" ")

def show(name: String, m: Mat): Unit =
  println(s"$name  (${m.length}x${m.head.length})")
  m.zipWithIndex.foreach: (row, i) =>
    println("  row %d : %s".format(i, row.map(x =>
      if x == Double.NegativeInfinity then "     -inf" else "%9.4f".format(x)).mkString(" ")))

@main def lab(): Unit =
  val tokens = Vector("the", "cat", "sat", "down")
  val n = tokens.length
  val dModel = 8
  val dK = 4

  // ---- Step 1: embeddings and the three projections -------------------------
  val rng = Random(42)
  val init = 1.0 / math.sqrt(dModel)   // Xavier-style: keeps Q, K entries near unit variance
  val X  = randMat(n, dModel, rng)
  val Wq = randMat(dModel, dK, rng, init)
  val Wk = randMat(dModel, dK, rng, init)
  val Wv = randMat(dModel, dK, rng, init)
  println(s"tokens      : ${tokens.mkString(", ")}")
  println(s"X  : ${n}x$dModel   Wq/Wk/Wv : ${dModel}x$dK")
  println()

  val Q = matMul(X, Wq)
  val K = matMul(X, Wk)
  val V = matMul(X, Wv)
  show("Q = X.Wq", Q)
  show("K = X.Wk", K)
  show("V = X.Wv", V)
  println()

  // ---- Step 2: scores, scaling ----------------------------------------------
  val raw    = matMul(Q, transpose(K))
  val scaled = raw.map(_.map(_ / math.sqrt(dK)))
  show("Q.K^T  (raw scores)", raw)
  show("Q.K^T / sqrt(d_k)", scaled)
  println()

  // ---- Step 3: the causal mask ----------------------------------------------
  val masked = Vector.tabulate(n, n): (i, j) =>
    if j > i then Double.NegativeInfinity else scaled(i)(j)
  show("masked scores", masked)
  println()

  // ---- Step 4: row-wise softmax ---------------------------------------------
  val A = masked.map(softmaxRow)
  println("attention weights A = softmax(masked), per row")
  A.zipWithIndex.foreach: (row, i) =>
    println("  %-4s attends: %s   sum = %.6f".format(
      tokens(i), row.map(x => "%6.4f".format(x)).mkString(" "), row.sum))
  assert(A.forall(r => math.abs(r.sum - 1.0) < 1e-12), "every row must sum to 1")
  assert(A(0)(0) == 1.0 && A(0).tail.forall(_ == 0.0), "row 0 may attend only to itself")
  println("  assertions: rows sum to 1 = true ; row 0 attends only to itself = true")
  println()

  // ---- Step 5: the output ----------------------------------------------------
  val out = matMul(A, V)
  show("out = A.V", out)
  println("  out(0) == V(0) : " +
    out(0).lazyZip(V(0)).forall((a, b) => math.abs(a - b) < 1e-12))
  println()

  // ---- Step 6: why the 1/sqrt(d_k) ------------------------------------------
  println("d_k  mean|q.k|  max softmax prob: unscaled  scaled by 1/sqrt(d_k)   (200 draws)")
  for d <- Vector(4, 16, 64, 256) do
    val r2 = Random(7)
    val trials = 200
    var mag, pu, ps = 0.0
    for _ <- 1 to trials do
      val q  = Vector.fill(d)(r2.nextGaussian())
      val ks = Vector.fill(8, d)(r2.nextGaussian())
      val dots = ks.map(k => q.lazyZip(k).map(_ * _).sum)
      mag += dots.map(math.abs).sum / dots.length
      pu  += softmaxRow(dots).max
      ps  += softmaxRow(dots.map(_ / math.sqrt(d))).max
    println("%3d  %10.3f  %26.4f  %21.4f".format(
      d, mag / trials, pu / trials, ps / trials))
  println()

  // ---- Step 7: attention alone is order-blind --------------------------------
  def attend(x: Mat, causal: Boolean): Mat =
    val q = matMul(x, Wq); val k = matMul(x, Wk); val v = matMul(x, Wv)
    val s = matMul(q, transpose(k)).map(_.map(_ / math.sqrt(dK)))
    val m = Vector.tabulate(x.length, x.length)((i, j) =>
      if causal && j > i then Double.NegativeInfinity else s(i)(j))
    matMul(m.map(softmaxRow), v)

  val plain    = attend(X, causal = false)
  val reversed = attend(X.reverse, causal = false)
  println("no mask: out for the original order vs the reversed order")
  show("out(X)", plain)
  show("out(reverse(X))", reversed)
  val diff = plain.reverse.lazyZip(reversed)
    .map((a, b) => a.lazyZip(b).map((x, y) => math.abs(x - y)).max).max
  println("  max |reverse(out(X)) - out(reverse(X))| = %.2e".format(diff))
  assert(diff < 1e-12, "unmasked attention must be permutation-equivariant")
```


Running it prints:

```text
tokens      : the, cat, sat, down
X  : 4x8   Wq/Wk/Wv : 8x4

Q = X.Wq  (4x4)
  row 0 :   -2.1465    0.7632    1.0092   -2.0389
  row 1 :    0.5939   -0.6637    0.1488   -0.7807
  row 2 :    2.4895    0.3714    0.1737   -0.2344
  row 3 :   -1.2728   -0.2390   -0.1783    0.9136
K = X.Wk  (4x4)
  row 0 :   -1.1716   -0.5641   -0.1342   -1.4338
  row 1 :    0.9363   -0.2238    0.9269   -1.0181
  row 2 :    0.1332   -0.0548   -0.3717   -1.0391
  row 3 :    0.7384    0.7443    0.1919    0.0758
V = X.Wv  (4x4)
  row 0 :    0.3230   -0.3818    1.0419   -0.5258
  row 1 :   -0.9840    0.9365    0.2071    0.2309
  row 2 :    1.9011    0.3293    0.3572    0.1372
  row 3 :   -2.2374   -0.0096   -1.4701    1.0917

Q.K^T  (raw scores)  (4x4)
  row 0 :    4.8723    0.8305    1.4157   -0.9779
  row 1 :    0.7779    1.6373    0.8714   -0.0861
  row 2 :   -2.8136    2.6475    0.4902    2.1303
  row 3 :    0.3400   -2.2337   -1.0396   -1.0827
Q.K^T / sqrt(d_k)  (4x4)
  row 0 :    2.4361    0.4152    0.7079   -0.4889
  row 1 :    0.3890    0.8186    0.4357   -0.0430
  row 2 :   -1.4068    1.3238    0.2451    1.0652
  row 3 :    0.1700   -1.1169   -0.5198   -0.5413

masked scores  (4x4)
  row 0 :    2.4361      -inf      -inf      -inf
  row 1 :    0.3890    0.8186      -inf      -inf
  row 2 :   -1.4068    1.3238    0.2451      -inf
  row 3 :    0.1700   -1.1169   -0.5198   -0.5413

attention weights A = softmax(masked), per row
  the  attends: 1.0000 0.0000 0.0000 0.0000   sum = 1.000000
  cat  attends: 0.3942 0.6058 0.0000 0.0000   sum = 1.000000
  sat  attends: 0.0464 0.7116 0.2420 0.0000   sum = 1.000000
  down attends: 0.4408 0.1217 0.2211 0.2164   sum = 1.000000
  assertions: rows sum to 1 = true ; row 0 attends only to itself = true

out = A.V  (4x4)
  row 0 :    0.3230   -0.3818    1.0419   -0.5258
  row 1 :   -0.4688    0.4168    0.5362   -0.0674
  row 2 :   -0.2252    0.7284    0.2821    0.1731
  row 3 :   -0.0412    0.0164    0.2453    0.0629
  out(0) == V(0) : true

d_k  mean|q.k|  max softmax prob: unscaled  scaled by 1/sqrt(d_k)   (200 draws)
  4       1.539                      0.5325                 0.3491
 16       3.275                      0.7633                 0.3633
 64       6.345                      0.8945                 0.3591
256      13.002                      0.9515                 0.3751

no mask: out for the original order vs the reversed order
out(X)  (4x4)
  row 0 :    0.3007   -0.1465    0.7728   -0.3023
  row 1 :   -0.1535    0.3298    0.1842    0.1610
  row 2 :   -0.9388    0.4667   -0.3393    0.4989
  row 3 :   -0.0412    0.0164    0.2453    0.0629
out(reverse(X))  (4x4)
  row 0 :   -0.0412    0.0164    0.2453    0.0629
  row 1 :   -0.9388    0.4667   -0.3393    0.4989
  row 2 :   -0.1535    0.3298    0.1842    0.1610
  row 3 :    0.3007   -0.1465    0.7728   -0.3023
  max |reverse(out(X)) - out(reverse(X))| = 1.11e-16
```

### Reading the output

**Steps 1–2 — the score matrix.** `Q`, `K` and `V` are 4 × 4: one row per token, four numbers per row, because the 8-dimensional embeddings were projected down to `d_k = 4`. `Q.K^T` entry `(i, j)` is `qᵢ · kⱼ`, a similarity in arbitrary units — bigger means "token i's query matches token j's key better". The scaled matrix is the same numbers divided by `√4 = 2`: `4.8723 → 2.4361`, `-2.8136 → -1.4068`, and so on down the grid.

**Verdict:** scaling is a pure rescale of every score by the same constant, not a reweighting — it changes how *peaked* the softmax that follows will be, and nothing else.

**Steps 3–4 — the weights.** Each printed row is a probability distribution over the keys, and `sum` is its total; 1.000000 on every row is the contract being met.

| query | → the | → cat | → sat | → down | sum |
|---|---|---|---|---|---|
| **the** | 1.0000 | 0.0000 | 0.0000 | 0.0000 | 1.000000 |
| **cat** | 0.3942 | 0.6058 | 0.0000 | 0.0000 | 1.000000 |
| **sat** | 0.0464 | 0.7116 | 0.2420 | 0.0000 | 1.000000 |
| **down** | 0.4408 | 0.1217 | 0.2211 | 0.2164 | 1.000000 |

Trace row 1 (`cat`) with digits. Its masked scaled scores are `0.3890`, `0.8186`, `-inf`, `-inf`. Softmax subtracts the row maximum first for numerical safety, so the exponentials are `exp(0.3890 - 0.8186) = exp(-0.4296) = 0.6508` and `exp(0) = 1.0000`; the two masked entries give `exp(-inf) = 0`. The normaliser is `0.6508 + 1.0000 = 1.6508`, so the weights are `0.6508 / 1.6508 = 0.3942` and `1.0000 / 1.6508 = 0.6058` — exactly the printed row. Row 0 is the degenerate case: one live score, `exp(0)/1 = 1`, which is why the assertion `row 0 attends only to itself` can use exact equality.

**Verdict:** the mask plus softmax gives a genuine per-row distribution over the visible past. Lower-triangular is not a convention bolted on afterwards; it is what `exp(-∞) = 0` produces for free.

**Step 5 — the output.** Row `i` of `out` is `Σⱼ Aᵢⱼ · V[j]`, so it lives in the same 4-dimensional value space as `V` and is a convex combination of its rows. Column 0 of row 1: `0.3942 × 0.3230 + 0.6058 × (-0.9840) = 0.1273 - 0.5961 = -0.4688`, the printed value. And `out(0) == V(0) : true` — with a single weight of 1, the first token's "context-aware" representation is just its own value vector, which is the honest answer when there is no context.

**Verdict:** attention mixes, it does not invent. No output row can fall outside the convex hull of the value rows, so every bit of new information in a Transformer block comes from the projections and the feed-forward layer around the attention, not from attention itself.

**Step 6 — the scaling, measured.** Columns: `d_k`; the mean absolute dot product between a random query and a random key; the largest of the eight softmax weights without scaling; the same with the `1/√d_k` division. Lower is better for the last two columns in the sense that "closer to the uniform 1/8 = 0.125" means the layer is still mixing, and a value near 1.0 means it has become an `argmax`.

| d_k | mean abs(q.k) | max weight, unscaled | max weight, scaled |
|---|---|---|---|
| 4 | 1.539 | 0.5325 | 0.3491 |
| 16 | 3.275 | 0.7633 | 0.3633 |
| 64 | 6.345 | 0.8945 | 0.3591 |
| 256 | 13.002 | 0.9515 | 0.3751 |

Column two is theory made visible: for unit-variance components `q · k` has standard deviation `√d_k`, and the mean absolute value of a zero-mean normal is `σ√(2/π) = 0.7979 σ`, so at `d_k = 256` the prediction is `16 × 0.7979 = 12.77` against the measured 13.002. The third column is what that does downstream: 0.5325 → 0.9515 as `d_k` goes 4 → 256. The fourth stays between 0.3491 and 0.3751 across a 64× change in width.

**Verdict:** the `√d_k` is not cosmetic. Without it, widening the head silently turns a soft average into a hard lookup with vanishing gradients; with it, the softmax's sharpness is the model's choice, learned through the magnitudes of `W_q` and `W_k`, not an accident of `d_k`.

**Step 7 — order-blindness.** Two 4 × 4 output matrices. Read them against each other: row 0 of `out(reverse(X))` is `-0.0412 0.0164 0.2453 0.0629`, which is row 3 of `out(X)`; row 1 matches row 2, and so on. The final number, `max |reverse(out(X)) - out(reverse(X))| = 1.11e-16`, is one unit in the last place of a double — the two results are the same computation in a different order of summation.

**Verdict:** unmasked self-attention is *permutation-equivariant*: permute the inputs and you permute the outputs, nothing else. "The cat sat down" and "Down sat cat the" give each token the identical representation, so attention on its own cannot model word order at all.

### Cause → consequence

1. **Cause.** Attention scores a query against every key with a dot product, and the dot product of two `d_k`-dimensional unit-variance vectors has standard deviation `√d_k` and no notion of which position either vector came from.
2. **Mechanism.** Dividing by `√d_k` holds the softmax in its responsive region (largest weight 0.349–0.375 across `d_k` 4 → 256 instead of 0.53 → 0.95); setting future scores to `−∞` before the softmax removes them from the distribution rather than from the result, keeping every row at 1.000000; multiplying the resulting `n × n` weight matrix by `V` produces one weighted average of values per position.
3. **Consequence.** Each token gets a context-dependent representation in one step instead of `n` recurrent steps, but the layer costs `n²` scores and `O(n² · d)` work, and it is blind to order to within floating-point noise (1.11e-16).
4. **In practice.** Two things you will act on. First, the quadratic term is why a context window is a capacity decision, not a flag: doubling the prompt quadruples the attention work and the score memory per head per layer, which is the real budget line behind "why did the long-context tier cost so much" — and why every production trick you will meet (KV caching, sliding windows, grouped-query attention) is an attack on that `n²` or on the cache it implies. Second, when you debug a model that treats a reordered prompt as equivalent, or a retrieval-augmented prompt whose chunk order does not matter, remember that positional information is *added*, not intrinsic: it lives in the positional encodings and the causal mask, both of which are separate, fallible components sitting outside the equation on this page.

## Self-check
1. Your team is considering doubling an internal model's context window from 4k to 8k tokens and someone estimates the cost increase at "about 2×, it's twice the tokens". Using only what this lesson derives, what do you tell them, and which number would you ask to see before agreeing? <details><summary>Answer</summary>The token-by-token parts of the model — the embedding lookup, the projections to Q, K, V, the feed-forward layers — are indeed linear in `n`, so those do double. Attention is not: the score matrix `Q Kᵀ` has `n²` entries, each costing `d_k` multiply-adds, so it is `O(n² · d)` time and `O(n²)` memory per head per layer (Vaswani et al. 2017, §4, Table 1). Going 4096 → 8192 takes the score matrix from 16.8 million entries to 67.1 million — 4×, per head, per layer. Whether the *total* cost doubles or more depends on which term dominates at your width and depth: at small `n` and large `d_model` the linear terms dominate and "2×" is nearly right; as `n` approaches `d_model` the quadratic term takes over. So the number to ask for is not a ratio but a measurement: profile time and peak memory at 4k and at 6k on the real model and extrapolate the fitted quadratic, and separately measure the KV cache, which grows linearly in `n` but is usually the first thing to hit the memory ceiling in serving. Also ask what the window is *for*: if the answer is retrieval context, better chunking and reranking is often cheaper than the window.</details>
2. A colleague implements causal masking by computing the full softmax over all positions and then zeroing the weights for future tokens. Sequences still train, loss still falls, but evaluation on long prompts is subtly worse than the reference implementation. What is wrong, and what would the lab's output look like under his version? <details><summary>Answer</summary>He has changed the denominator. Masking before the softmax makes the future scores `−∞`, so `exp(−∞) = 0` contributes nothing to either the numerator or the normaliser, and the remaining weights are renormalised over the visible positions — the row sums to 1. Zeroing after the softmax leaves the normaliser computed over *all* `n` positions, so the surviving weights are each too small and the row sums to less than 1 by exactly the mass that was deleted. In the lab that shows up immediately: token 3's unmasked row is `0.0299 0.4593 0.1562 0.3546`; the correct causal row is `0.0464 0.7116 0.2420 0.0000`, while post-hoc zeroing gives `0.0299 0.4593 0.1562 0.0000`, which sums to 0.6454, and the `assert(math.abs(r.sum - 1.0) < 1e-12)` in step 4 fails. The effect on the model is a position-dependent attenuation of the attention output: early positions, which mask away most of the row, have their outputs scaled down hardest, and the size of the error depends on how much probability mass the model *wanted* to put on the future — which is exactly what varies with sequence length. That is why it looks fine on short training sequences and degrades on long prompts.</details>
3. You freeze a trained attention layer, feed it the four tokens of the lab with the causal mask in place, and then feed it the same four tokens in reverse order, still masked. Do you get the reversed outputs, as step 7 shows for the unmasked case? Explain in terms of what carries positional information here. <details><summary>Answer</summary>No. Step 7 deliberately drops the mask, because permutation-equivariance is a property of the *unmasked* operation: permuting rows of `X` permutes rows and columns of `Q Kᵀ` identically, so the softmax and the multiply by `V` carry the permutation straight through, which the lab confirms at 1.11e-16. The causal mask breaks that symmetry, because it is applied to fixed index positions — entry `(i, j)` is killed whenever `j > i`, regardless of which token now sits at `j`. Reverse the tokens and "down" becomes position 1 and may attend only to itself, while "the" lands at position 4 and may attend to everything; the weights are a different lower-triangular matrix over the same set of scores, not a permutation of the old one. The lesson underneath: the only positional information in scaled dot-product attention is whatever is injected from outside it. The mask injects one bit of it — "before or not" — and that is enough for a language model to be causal but not enough for it to distinguish "the cat sat" from "sat the cat" among the visible tokens, which is why rung 22 adds positional encodings to the embeddings before the projections.</details>

## Sources
- [Vaswani et al. — Attention Is All You Need (2017)](https://arxiv.org/abs/1706.03762) — Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, Illia Polosukhin, submitted 2017-06-12 — the primary source for everything derived here: §3.2.1 "Scaled Dot-Product Attention" for the definition of q/k/v dimensions (quoted), equation 1 and the reason for the `1/√d_k` factor (quoted); §3.2.3 for the `−∞` masking of illegal connections (quoted); §4 Table 1 for the `O(n² · d)` per-layer complexity; Figure 2 (left), replicated as Figure 5 here because the paper's figures are not openly licensed. Quotations taken from the HTML rendering at [arxiv.org/html/1706.03762v7](https://arxiv.org/html/1706.03762v7) (accessed 2027-01-01).
- [3Blue1Brown — Neural Networks](https://www.3blue1brown.com/topics/neural-networks) — Grant Sanderson — ch. 6 "Attention in transformers, step-by-step" is the visual companion to this lesson: it animates the query/key dot-product grid as a table of scores, the column-wise softmax that normalises it, and the masking step that blanks the future, in the same order as the idea section above. Recommended as a second pass over the same mechanism before rung 22 (accessed 2027-01-01).
- [StatQuest — video index](https://statquest.org/video-index/) — Josh Starmer — the index entry "Attention for Neural Networks, Clearly Explained!!!" walks the query/key/value arithmetic one number at a time on a two-word example, which is the slowest and most arithmetic-first explanation of the same equation; useful if the matrix notation is the part that sticks (accessed 2027-01-01).

Related in your knowledge base: `24-ai-ml-foundations/` collects the filed lessons of this track.

## Next on this track
Next on AI / ML foundations: **The Transformer, block by block** (rung 22 of 38, Intermediate).
