---
id: 2026-12-25-1
date: 2026-12-25
day: 64
slot: core
track: ai-ml
domain: ai-ml
rung: ai-ml-19
level: I
title: Transfer learning and data augmentation
est_min: 30
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-25T06:53:56Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Albumentations documentation
  url: https://albumentations.ai/docs/
- title: Kaggle Learn — Computer Vision
  url: https://www.kaggle.com/learn/computer-vision
- title: CS231n notes — Transfer Learning
  url: https://cs231n.github.io/transfer-learning/
---
# Transfer learning and data augmentation

> AI / ML foundations · Intermediate · ~30 min · rung 19 of 38 · needs: Regularisation: weight decay, dropout, early stopping (ai-ml-17); Convolutional networks: the intuition (ai-ml-18)

## Why this matters
You will almost never be handed enough labelled images to train a vision model from scratch, and you will almost never need to: somebody already spent a GPU-month learning edges, textures and object parts on ImageNet, and those features transfer. The two moves in this lesson — reuse a pretrained convolutional base, then manufacture extra training examples out of the data you do have — are what turn a two-thousand-image dataset into a model worth shipping. Both are cheap and standard, and both have a sharp edge: freeze the wrong layers and you throw the pretraining away; augment the wrong way and you spend the whole training budget teaching the model something false.

## The idea

### Almost nobody trains from scratch

Stanford's CS231n notes open the transfer-learning section by saying that in practice "very few people train an entire Convolutional Network from scratch", because "it is relatively rare to have a dataset of sufficient size" (CS231n, "Transfer Learning"). You split the network in two instead. The **convolutional base** is the stack of convolution, ReLU and pooling layers that turns pixels into a feature vector; the **head** is the fully connected layers on top that turn that vector into class scores. The base generalises; the head is specific to the thousand ImageNet classes you do not care about. So you discard the head, bolt on a new one sized for your classes, and "treat the rest of the ConvNet as a fixed feature extractor for the new dataset" (CS231n, "Transfer Learning"). Those fixed feature vectors have a name: **CNN codes**.

```mermaid
flowchart TD
  I["your image, 224 x 224 x 3"] --> B
  subgraph B["FROZEN pretrained base: weights never updated"]
    direction TD
    C1["conv + ReLU + pool blocks, trained on ImageNet"] --> C2["feature vector, the CNN codes"]
  end
  B --> H
  subgraph H["NEW head: the only trainable weights"]
    direction TD
    D1["linear layer, your N classes"] --> D2["softmax"]
  end
  H --> O["class scores for your task"]
  G["gradients from your loss"] -.->|"stop here"| H
```

*Figure 1: the split. The gradient reaches the new head and no further; the base's weights are the same bytes before and after training. Source: the "ConvNet as fixed feature extractor" recipe in the CS231n notes, https://cs231n.github.io/transfer-learning/.*

Freezing is not a flag on a layer; it is which parameters you hand the optimiser. One SGD step from the lab recomputes the head and passes the base through untouched:

```scala
// fragment from Lab.scala — one SGD step; the head moves, the base is passed through
val out = runBase(im, W, m.ks)
val z = out.feat.zip(m.w).map((a, b) => a * b).sum + m.b
val dz = sigmoid(z) - y
val wNew = m.w.zip(out.feat).map((wi, fi) => wi - lrHead * dz * fi)
val bNew = m.b - lrHead * dz
if lrBase <= 0.0 then Model(wNew, bNew, m.ks)
```

```text
2 base checksum before training = -4482940508510254413
5 base checksum after head-only training = -4482940508510254413
5 identical to the checksum in step 2   = true
```

The checksum is an FNV hash over every kernel weight. After twelve epochs it is the same 64-bit number: "frozen" here means byte-for-byte unchanged. Run that check whenever you believe you froze something.

### Fine-tuning, and why the pretrained layers get a smaller learning rate

The second option is to let the gradient through: "fine-tune the weights of the pretrained network by continuing the backpropagation" (CS231n, "Transfer Learning"). Usually only the top of the base, since early layers hold generic edge and colour-blob detectors while later ones hold ImageNet-specific parts. Whatever you unfreeze moves slowly: "It's common to use a smaller learning rate for ConvNet weights that are being fine-tuned" (CS231n, "Transfer Learning") — those weights are already good, and a randomly initialised head emits large, noisy gradients for the first few hundred steps that would wreck them.

Two things decide which option you pick: how much new data you have, and how similar it is to the original (CS231n, "Transfer Learning", §"When and how to fine-tune?").

![The CS231n four-quadrant guidance on when to fine-tune](assets/2026-12-25-1-chart-1.png)

*Figure 2: small + similar — linear classifier on the top-layer CNN codes, no fine-tuning (it would overfit). Large + similar — fine-tune the whole network. Small + very different — linear classifier on an earlier layer's activations, not the top. Large + very different — from scratch is viable, but initialising from pretrained weights and fine-tuning is often still better. Adapted from CS231n, Transfer Learning, https://cs231n.github.io/transfer-learning/.*

### The base comes with an input contract

Pretrained weights were fitted to a specific preprocessing, and that preprocessing is part of the artefact: a given input size, and a given per-channel mean and standard deviation. Albumentations puts it in the standard ordering, "Common pattern: Resize → Crop → Augment → Normalize → Tensor" (Albumentations docs, "Image Classification"). Wrong size and the feature vector changes shape; wrong scale and the head's weights are calibrated against numbers that no longer arrive:

```scala
// fragment from Lab.scala — the same trained head, three input scales
for (label, f) <- Seq(("0..1   (as trained)", 1.0), ("0..255 (forgot to divide)", 255.0),
                      ("0..1/255 (divided twice)", 1.0 / 255.0)) do
  val (acc, loss) = evaluate(mB, holdSet.map((im, y) => (im.map(_ * f), y)))
  println(f"6 held out, pixel scale $label%-26s acc = $acc%5.3f  mean loss = $loss%8.3f")
```

```text
6 features from an 8x8 input = 36
6 features from a  6x6 input = 16 -> the 36-weight head cannot be applied
6 held out, pixel scale 0..1   (as trained)        acc = 0.917  mean loss =    0.184
6 held out, pixel scale 0..255 (forgot to divide)  acc = 0.917  mean loss =    0.062
6 held out, pixel scale 0..1/255 (divided twice)   acc = 0.500  mean loss =    0.688
6 the head's bias alone decides when the features vanish: b = -0.09444
```

An 8 × 8 input yields 36 features, a 6 × 6 input yields 16, and a head holding 36 weights has nothing to multiply. The scale rows are subtler: ×255 leaves accuracy at 0.917 and even lowers the loss — right for an accidental reason — while ÷255 shrinks every feature to nothing, so the score collapses to the bias `b = -0.09444` and accuracy falls to chance.

### Augmentation: encoding the invariances you believe in

Augmentation applies label-preserving transformations to training images so the model sees variation the dataset never captured — "The model sees the same parrot under dozens of lighting conditions, orientations, and quality levels" (Albumentations docs, "What Is Image Augmentation?"). Every transform is a statement: *this change must not change the answer*. A flip says left-right mirroring is irrelevant; a brightness jitter says exposure is irrelevant.

```mermaid
flowchart LR
  P["one training photo, label = cat"] --> C["Compose: the pipeline, sampled fresh every epoch"]
  C --> A1["horizontal flip"]
  C --> A2["random crop and resize"]
  C --> A3["small rotation"]
  C --> A4["brightness and contrast jitter"]
  C --> A5["blur"]
  C --> A6["cutout, erase a patch"]
  A1 --> L["label = cat, unchanged"]
  A2 --> L
  A3 --> L
  A4 --> L
  A5 --> L
  A6 --> L
```

*Figure 3: six variants, one label — the pipeline multiplies the dataset without anyone labelling anything new. Source: the transform catalogue and Compose design in the Albumentations documentation, https://albumentations.ai/docs/.*

The statement can be false, and then you are training on wrong labels. The documentation is explicit about the classic case:

> "For directional classes (digits, arrows, text orientation), flips and large rotations may invalidate the label."
> — Albumentations, *What Is Image Augmentation? A Practical Guide*, https://albumentations.ai/docs/1-introduction/what-are-image-augmentations/

Mirror text and it is no longer that text; mirror a left shoe and it is a right shoe. The lab has two transforms that differ by one index expression — one safe, one fatal:

```scala
// fragment from Lab.scala — two geometric transforms on an 8 x 8 image
def hflip(p: Double): Aug = (rng, im) =>
  if rng.uniform() >= p then im
  else Vector.tabulate(W * W)(i => im((i / W) * W + (W - 1 - i % W)))

def transpose(p: Double): Aug = (rng, im) =>
  if rng.uniform() >= p then im
  else Vector.tabulate(W * W)(i => im((i % W) * W + i / W))
```

```text
3 every variant above is still a vertical bar -> label 0 is preserved
3 original  transp 1  transp 2  transp 3
3 ..##....  ........  ........  ........
3 ..##....  ........  ........  ........
3 ..##....  ########  ########  ########
3 ..##....  ########  ########  ########
3 ..##....  ........  ........  ........
3 ..##....  ........  ........  ........
3 ..##....  ........  ........  ........
3 ..##....  ........  ........  ........
3 transpose turns the vertical bar into a horizontal one -> label 0 is now a lie
```

The task is vertical bar versus horizontal bar. Flipping a vertical bar leaves a vertical bar, so the label survives. Transposing turns it into a horizontal one while the pipeline keeps saying "class 0" — that one swapped index takes the model from 0.917 to 0.417 held-out accuracy below.

### Pipelines, and what a transform has to touch

Albumentations is the library the dou.ua roadmap points at, and its design is worth copying even outside Python: "A pipeline, defined using albumentations.Compose, chains multiple transforms together", and "When the pipeline is called, it applies the contained transforms sequentially to the input data" (Albumentations docs, "Pipelines"). Each transform carries its own probability `p`; when the draw fails "that specific transform is skipped, and the pipeline moves to the next one". The lab's pipeline is the same object, typed `List[Aug]` and run with `foldLeft`.

Transforms come in two families, and the difference bites the moment your labels are not just a class id:

> "Pixel transforms usually leave masks, bounding boxes, and keypoints unchanged because they do not move pixels through space."
> — Albumentations, *Transforms: The Building Blocks of Augmentation*, https://albumentations.ai/docs/2-core-concepts/transforms/

> "Spatial transforms must update every supported spatial target so all annotations still match the transformed image."
> — Albumentations, *Transforms: The Building Blocks of Augmentation*, https://albumentations.ai/docs/2-core-concepts/transforms/

Brightness, contrast, blur and noise are pixel-level: mask and boxes untouched. Flip, crop, rotate and scale are spatial: rotate the image seven degrees and not the segmentation mask, and every pixel of supervision is wrong. So you hand the mask to the same call — "Pass both the image and the mask to the `Compose` object using the respective keyword arguments `image` and `mask`" (Albumentations docs, "Semantic Segmentation") — and detection does the same with boxes.

### Train time only, and the optional extra at test time

Random augmentation belongs to the training pipeline and nowhere else — "Training pipeline: Random augmentations for variety" against "Validation pipeline: Deterministic preprocessing only" (Albumentations docs, "Image Classification"). Randomising validation makes the metric noisy and non-comparable between runs; the deterministic resize-and-normalise still happens on both sides, because that is the base's input contract. The sanctioned exception is **test-time augmentation**: run the trained model over several fixed views of one input and average the predictions. "You pay with extra forward passes and, if the copies are chosen well, get a more accurate prediction" (Albumentations docs, "Test-Time Augmentation"). Four views, four times the inference bill — a product decision, not a modelling one.

## Lab

**The question:** with a frozen feature extractor and a tiny training set, how much held-out accuracy does a label-preserving augmentation pipeline buy, how much does a label-breaking one destroy, and is the frozen base really unchanged?

One Scala 3 script, standard library only. Save it as `Lab.scala` and run `scala Lab.scala` — about ten seconds. It builds an 8 × 8 two-class dataset, a hand-made frozen convolutional base, a trainable logistic head, and trains the head four ways on exactly the same twelve images.

### Step 1 — a dataset small enough to be unfair

Class 0 is a vertical bar two pixels wide at column `p`; class 1 is a horizontal bar two pixels tall at row `p`. Training sees only `p = 1` and `p = 2`; the held-out set spans `p = 1 … 6` and three brightnesses. That gap is the whole experiment.

### Step 2 — the frozen base

Four fixed 3 × 3 edge kernels (bright-left, bright-right, bright-top, bright-bottom), each followed by ReLU and 2 × 2 max pooling at stride 2: 8 × 8 → 6 × 6 → 3 × 3 per kernel, so 4 × 9 = 36 features. These are stand-ins for the millions of pretrained weights in a real base; the point is that nothing trains them.

### Step 3 — the pipelines as composed transforms

`safe = List(hflip(0.5), shift(1), brightness(0.7, 1.3))`, folded over the image in order. `transpose(0.5)` is the label-breaking one.

### Steps 4–6 — four conditions, then the contract

A: no augmentation. B: the safe pipeline. C: the safe pipeline plus the transpose. D: B, but also fine-tuning the base kernels at one tenth of the head's learning rate. Then the input-size and scale checks.

```scala
// file: Lab.scala

/** Transfer learning and data augmentation in miniature: a frozen hand-made convolutional
  * base, a trainable logistic head, and three augmentation pipelines on one tiny dataset.
  * Scala 3, standard library only. Every number below is deterministic (fixed seeds).
  */

type Img = Vector[Double]
type Aug = (Rng, Img) => Img

val W = 8 // the base's expected input: 8 x 8 pixels, values in 0.0 .. 1.0

/** A deterministic 64-bit LCG, so the lesson's numbers reproduce exactly everywhere. */
class Rng(private var s: Long):
  def nextLong(): Long =
    s = s * 6364136223846793005L + 1442695040888963407L
    s
  def uniform(): Double = ((nextLong() >>> 11) & 0x1fffffffffffffL).toDouble / 9007199254740992.0
  def between(lo: Double, hi: Double): Double = lo + (hi - lo) * uniform()
  def upTo(n: Int): Int = math.min((uniform() * n).toInt, n - 1)

// ---------------------------------------------------------------------------------------
// 1. The dataset: class 0 = a vertical bar (2 px wide), class 1 = a horizontal bar (2 px tall)
// ---------------------------------------------------------------------------------------

def bar(cls: Int, p: Int, bright: Double): Img =
  Vector.tabulate(W * W) { i =>
    val (r, c) = (i / W, i % W)
    val on = if cls == 0 then c == p || c == p + 1 else r == p || r == p + 1
    if on then bright else 0.0
  }

/** Train: two positions, three brightnesses. Held out: six positions, three brightnesses. */
val trainSet: Vector[(Img, Int)] =
  (for cls <- Vector(0, 1); p <- Vector(1, 2); b <- Vector(0.8, 0.9, 1.0) yield (bar(cls, p, b), cls))
val holdSet: Vector[(Img, Int)] =
  (for cls <- Vector(0, 1); p <- 1 to 6; b <- Vector(0.5, 0.75, 1.0) yield (bar(cls, p, b), cls)).toVector

def glyphs(im: Img, w: Int): Vector[String] =
  Vector.tabulate(w)(r => (0 until w).map(c => im(r * w + c) match
    case v if v > 0.6 => '#'
    case v if v > 0.25 => '+'
    case _ => '.'
  ).mkString)

def showRow(tag: String, names: Seq[String], ims: Seq[Img]): Unit =
  println(s"$tag " + names.map(n => f"$n%-9s").mkString(" "))
  val gs = ims.map(im => glyphs(im, W))
  for r <- 0 until W do println(s"$tag " + gs.map(g => f"${g(r)}%-9s").mkString(" "))

// ---------------------------------------------------------------------------------------
// 2. The frozen base: four fixed 3x3 edge kernels -> ReLU -> 2x2 max pool -> 36 features
// ---------------------------------------------------------------------------------------

val baseKernels0: Vector[Vector[Double]] = Vector(
  Vector(1.0, 0.0, -1.0, 1.0, 0.0, -1.0, 1.0, 0.0, -1.0), // vertical edge, bright left
  Vector(-1.0, 0.0, 1.0, -1.0, 0.0, 1.0, -1.0, 0.0, 1.0), // vertical edge, bright right
  Vector(1.0, 1.0, 1.0, 0.0, 0.0, 0.0, -1.0, -1.0, -1.0), // horizontal edge, bright top
  Vector(-1.0, -1.0, -1.0, 0.0, 0.0, 0.0, 1.0, 1.0, 1.0)  // horizontal edge, bright bottom
)
val kernelNames = Vector("vert+", "vert-", "horiz+", "horiz-")

/** conv (valid, stride 1) -> ReLU; returns the o x o map and the pre-ReLU map. */
def convRelu(im: Img, w: Int, k: Vector[Double]): (Array[Double], Array[Double], Int) =
  val o = w - 2
  val pre = Array.fill(o * o)(0.0)
  for r <- 0 until o; c <- 0 until o do
    var s = 0.0
    for u <- 0 until 3; v <- 0 until 3 do s += k(u * 3 + v) * im((r + u) * w + (c + v))
    pre(r * o + c) = s
  (pre.map(v => math.max(0.0, v)), pre, o)

/** 2x2 max pool, stride 2; also returns the argmax index inside the o x o map per cell. */
def maxPool2(m: Array[Double], o: Int): (Array[Double], Array[Int], Int) =
  val p = o / 2
  val out = Array.fill(p * p)(0.0)
  val arg = Array.fill(p * p)(0)
  for pr <- 0 until p; pc <- 0 until p do
    var best = Double.NegativeInfinity
    var bi = 0
    for dr <- 0 until 2; dc <- 0 until 2 do
      val i = (pr * 2 + dr) * o + (pc * 2 + dc)
      if m(i) > best then { best = m(i); bi = i }
    out(pr * p + pc) = best
    arg(pr * p + pc) = bi
  (out, arg, p)

case class BaseOut(feat: Vector[Double], pre: Vector[Array[Double]], arg: Vector[Array[Int]], o: Int, p: Int)

def runBase(im: Img, w: Int, ks: Vector[Vector[Double]]): BaseOut =
  val parts = ks.map { k =>
    val (act, pre, o) = convRelu(im, w, k)
    val (pooled, arg, p) = maxPool2(act, o)
    (pooled, pre, arg, o, p)
  }
  BaseOut(parts.flatMap(_._1).toVector, parts.map(_._2), parts.map(_._3), parts.head._4, parts.head._5)

def featuresOf(im: Img, w: Int, ks: Vector[Vector[Double]]): Vector[Double] = runBase(im, w, ks).feat

def checksum(ks: Vector[Vector[Double]]): Long =
  ks.flatten.foldLeft(1469598103934665603L)((h, v) => (h ^ java.lang.Double.doubleToLongBits(v)) * 1099511628211L)

// ---------------------------------------------------------------------------------------
// 3. The augmentation transforms, each a Rng => Img => Img, composed as a List
// ---------------------------------------------------------------------------------------

def hflip(p: Double): Aug = (rng, im) =>
  if rng.uniform() >= p then im
  else Vector.tabulate(W * W)(i => im((i / W) * W + (W - 1 - i % W)))

def shift(maxPx: Int): Aug = (rng, im) =>
  val dr = rng.upTo(2 * maxPx + 1) - maxPx
  val dc = rng.upTo(2 * maxPx + 1) - maxPx
  Vector.tabulate(W * W) { i =>
    val (r, c) = (i / W - dr, i % W - dc)
    if r < 0 || r >= W || c < 0 || c >= W then 0.0 else im(r * W + c)
  }

def brightness(lo: Double, hi: Double): Aug = (rng, im) =>
  val f = rng.between(lo, hi)
  im.map(v => math.min(1.0, math.max(0.0, v * f)))

/** Label-BREAKING for this task: transposing turns a vertical bar into a horizontal one. */
def transpose(p: Double): Aug = (rng, im) =>
  if rng.uniform() >= p then im
  else Vector.tabulate(W * W)(i => im((i % W) * W + i / W))

def compose(pipeline: List[Aug]): (Rng, Img) => Img =
  (rng, im) => pipeline.foldLeft(im)((acc, t) => t(rng, acc))

// ---------------------------------------------------------------------------------------
// 4. The trainable head: logistic regression over the 36 base features
// ---------------------------------------------------------------------------------------

def sigmoid(z: Double): Double = 1.0 / (1.0 + math.exp(-z))

case class Model(w: Vector[Double], b: Double, ks: Vector[Vector[Double]])

def predict(m: Model, im: Img): Double =
  val f = featuresOf(im, W, m.ks)
  sigmoid(f.zip(m.w).map((a, b) => a * b).sum + m.b)

def evaluate(m: Model, set: Vector[(Img, Int)]): (Double, Double) =
  var right = 0
  var loss = 0.0
  for (im, y) <- set do
    val p = math.min(1.0 - 1e-12, math.max(1e-12, predict(m, im)))
    if (if p >= 0.5 then 1 else 0) == y then right += 1
    loss += -(y * math.log(p) + (1 - y) * math.log(1 - p))
  (right.toDouble / set.size, loss / set.size)

/** One SGD step. `lrBase` > 0 fine-tunes the convolutional kernels as well. */
def step(m: Model, im: Img, y: Int, lrHead: Double, lrBase: Double): Model =
  val out = runBase(im, W, m.ks)
  val z = out.feat.zip(m.w).map((a, b) => a * b).sum + m.b
  val dz = sigmoid(z) - y
  val wNew = m.w.zip(out.feat).map((wi, fi) => wi - lrHead * dz * fi)
  val bNew = m.b - lrHead * dz
  if lrBase <= 0.0 then Model(wNew, bNew, m.ks)
  else
    val o = out.o
    val ksNew = m.ks.zipWithIndex.map { (k, ki) =>
      val grad = Array.fill(9)(0.0)
      val cells = out.p * out.p
      for j <- 0 until cells do
        val dFeat = dz * m.w(ki * cells + j)
        val idx = out.arg(ki)(j)
        if out.pre(ki)(idx) > 0.0 then
          val (r, c) = (idx / o, idx % o)
          for u <- 0 until 3; v <- 0 until 3 do grad(u * 3 + v) += dFeat * im((r + u) * W + (c + v))
      k.zipWithIndex.map((kv, i) => kv - lrBase * grad(i))
    }
    Model(wNew, bNew, ksNew)

case class Row(epoch: Int, trainAcc: Double, trainLoss: Double, holdAcc: Double, holdLoss: Double)

def train(pipeline: List[Aug], epochs: Int, lrHead: Double, lrBase: Double, seed: Long): (Model, Vector[Row]) =
  val rng = Rng(seed)
  val aug = compose(pipeline)
  var m = Model(Vector.fill(36)(0.0), 0.0, baseKernels0)
  val rows = scala.collection.mutable.ArrayBuffer[Row]()
  for e <- 1 to epochs do
    for (im, y) <- trainSet do m = step(m, aug(rng, im), y, lrHead, lrBase)
    val (ta, tl) = evaluate(m, trainSet)
    val (ha, hl) = evaluate(m, holdSet)
    rows += Row(e, ta, tl, ha, hl)
  (m, rows.toVector)

// ---------------------------------------------------------------------------------------

@main def lab(): Unit =
  val EPOCHS = 12
  val LR = 0.05

  println("== Step 1: the dataset ==")
  println(s"1 train images = ${trainSet.size}  (positions 1-2, brightness 0.8/0.9/1.0)")
  println(s"1 held-out     = ${holdSet.size}  (positions 1-6, brightness 0.5/0.75/1.0)")
  showRow("1", Seq("v p=1", "v p=2", "h p=1", "h p=5"),
    Seq(bar(0, 1, 1.0), bar(0, 2, 1.0), bar(1, 1, 1.0), bar(1, 5, 1.0)))
  println("1 class 0 = vertical bar, class 1 = horizontal bar")

  println()
  println("== Step 2: the frozen base ==")
  val f0 = featuresOf(bar(0, 1, 1.0), W, baseKernels0)
  val f1 = featuresOf(bar(1, 1, 1.0), W, baseKernels0)
  println(s"2 feature vector length = ${f0.size}  (4 kernels x 3 x 3 pooled cells)")
  for ki <- 0 until 4 do
    val a = f0.slice(ki * 9, ki * 9 + 9).sum
    val b = f1.slice(ki * 9, ki * 9 + 9).sum
    println(f"2 kernel ${kernelNames(ki)}%-7s sum on vertical bar = $a%5.1f   on horizontal bar = $b%5.1f")
  println(f"2 base checksum before training = ${checksum(baseKernels0)}%d")

  println()
  println("== Step 3: the augmentation pipelines as composed transforms ==")
  val demo = bar(0, 2, 1.0)
  val pre = Rng(7L)
  val safe = List(hflip(0.5), shift(1), brightness(0.7, 1.3))
  val variants = (1 to 6).map(_ => compose(safe)(pre, demo))
  showRow("3", Seq("original") ++ (1 to 6).map("aug " + _), Seq(demo) ++ variants)
  println("3 brightest pixel: " + (Seq(demo) ++ variants).map(im => f"${im.max}%.2f").mkString("     "))
  println("3 every variant above is still a vertical bar -> label 0 is preserved")
  val broken = (1 to 3).map(_ => compose(List(transpose(1.0)))(pre, demo))
  showRow("3", Seq("original") ++ (1 to 3).map("transp " + _), Seq(demo) ++ broken)
  println("3 transpose turns the vertical bar into a horizontal one -> label 0 is now a lie")

  println()
  println("== Step 4: head-only training, three conditions, same data, same seed ==")
  val (mA, rA) = train(Nil, EPOCHS, LR, 0.0, 42L)
  val (mB, rB) = train(safe, EPOCHS, LR, 0.0, 42L)
  val (mC, rC) = train(safe :+ transpose(0.5), EPOCHS, LR, 0.0, 42L)
  println("4 ep |  A no aug        |  B safe aug      |  C label-breaking")
  println("4 ep | train hold  loss | train hold  loss | train hold  loss")
  for i <- 0 until EPOCHS do
    val (a, b, c) = (rA(i), rB(i), rC(i))
    println(f"4 ${a.epoch}%2d | ${a.trainAcc}%5.3f ${a.holdAcc}%5.3f ${a.holdLoss}%5.3f" +
      f" | ${b.trainAcc}%5.3f ${b.holdAcc}%5.3f ${b.holdLoss}%5.3f" +
      f" | ${c.trainAcc}%5.3f ${c.holdAcc}%5.3f ${c.holdLoss}%5.3f")

  println()
  println("== Step 4b: held-out accuracy by bar position (6 images per position) ==")
  println("4b condition        p=1   p=2   p=3   p=4   p=5   p=6")
  for (name, m) <- Seq(("A no aug", mA), ("B safe aug", mB), ("C broken aug", mC)) do
    val cells = (1 to 6).map { p =>
      val sub = holdSet.filter((im, _) => (1 to 6).contains(p) && Vector(0.5, 0.75, 1.0).exists(b =>
        im == bar(0, p, b) || im == bar(1, p, b)))
      f"${evaluate(m, sub)._1}%5.3f"
    }
    println(f"4b $name%-14s " + cells.mkString(" "))

  println()
  println("== Step 5: frozen really means frozen; fine-tuning uses a smaller learning rate ==")
  println(f"5 base checksum after head-only training = ${checksum(mB.ks)}%d")
  println(s"5 identical to the checksum in step 2   = ${checksum(mB.ks) == checksum(baseKernels0)}")
  val (mD, rD) = train(safe, EPOCHS, LR, LR / 10.0, 42L)
  val delta = math.sqrt(mD.ks.flatten.zip(baseKernels0.flatten).map((a, b) => (a - b) * (a - b)).sum)
  val (mE, rE) = train(safe, EPOCHS, LR, LR, 42L)
  val deltaE = math.sqrt(mE.ks.flatten.zip(baseKernels0.flatten).map((a, b) => (a - b) * (a - b)).sum)
  println(f"5 fine-tune lr_base = lr_head/10: kernel change = $delta%6.4f, hold acc = ${rD.last.holdAcc}%5.3f")
  println(f"5 fine-tune lr_base = lr_head   : kernel change = $deltaE%6.4f, hold acc = ${rE.last.holdAcc}%5.3f")

  println()
  println("== Step 6: the base's expected input size and scale are part of its contract ==")
  val small = Vector.tabulate(6 * 6)(i => if i % 6 == 2 || i % 6 == 3 then 1.0 else 0.0)
  val n6 = featuresOf(small, 6, baseKernels0).size
  println(s"6 features from an 8x8 input = ${featuresOf(bar(0, 1, 1.0), 8, baseKernels0).size}")
  println(s"6 features from a  6x6 input = $n6 -> the 36-weight head cannot be applied")
  for (label, f) <- Seq(("0..1   (as trained)", 1.0), ("0..255 (forgot to divide)", 255.0),
                        ("0..1/255 (divided twice)", 1.0 / 255.0)) do
    val (acc, loss) = evaluate(mB, holdSet.map((im, y) => (im.map(_ * f), y)))
    println(f"6 held out, pixel scale $label%-26s acc = $acc%5.3f  mean loss = $loss%8.3f")
  println(f"6 the head's bias alone decides when the features vanish: b = ${mB.b}%+8.5f")

  println()
  println("== Final comparison (epoch 12) ==")
  println("F condition                         train acc  hold acc  hold loss")
  val finals = Seq(("A head only, no augmentation", rA.last), ("B head only, safe augmentation", rB.last),
    ("C head only, label-breaking aug", rC.last), ("D fine-tune base at lr/10", rD.last))
  for (name, r) <- finals do
    println(f"F $name%-33s ${r.trainAcc}%6.3f   ${r.holdAcc}%7.3f   ${r.holdLoss}%8.3f")
```

```text
== Step 1: the dataset ==
1 train images = 12  (positions 1-2, brightness 0.8/0.9/1.0)
1 held-out     = 36  (positions 1-6, brightness 0.5/0.75/1.0)
1 v p=1     v p=2     h p=1     h p=5
1 .##.....  ..##....  ........  ........
1 .##.....  ..##....  ########  ........
1 .##.....  ..##....  ########  ........
1 .##.....  ..##....  ........  ........
1 .##.....  ..##....  ........  ........
1 .##.....  ..##....  ........  ########
1 .##.....  ..##....  ........  ########
1 .##.....  ..##....  ........  ........
1 class 0 = vertical bar, class 1 = horizontal bar

== Step 2: the frozen base ==
2 feature vector length = 36  (4 kernels x 3 x 3 pooled cells)
2 kernel vert+   sum on vertical bar =  18.0   on horizontal bar =   0.0
2 kernel vert-   sum on vertical bar =   9.0   on horizontal bar =   0.0
2 kernel horiz+  sum on vertical bar =   0.0   on horizontal bar =  18.0
2 kernel horiz-  sum on vertical bar =   0.0   on horizontal bar =   9.0
2 base checksum before training = -4482940508510254413

== Step 3: the augmentation pipelines as composed transforms ==
3 original  aug 1     aug 2     aug 3     aug 4     aug 5     aug 6
3 ..##....  ........  ....##..  ........  ...##...  .##.....  ..##....
3 ..##....  .....##.  ....##..  ..##....  ...##...  .##.....  ..##....
3 ..##....  .....##.  ....##..  ..##....  ...##...  .##.....  ..##....
3 ..##....  .....##.  ....##..  ..##....  ...##...  .##.....  ..##....
3 ..##....  .....##.  ....##..  ..##....  ...##...  .##.....  ..##....
3 ..##....  .....##.  ....##..  ..##....  ...##...  .##.....  ..##....
3 ..##....  .....##.  ....##..  ..##....  ...##...  .##.....  ..##....
3 ..##....  .....##.  ........  ..##....  ...##...  ........  ..##....
3 brightest pixel: 1.00     0.86     0.89     1.00     0.74     1.00     0.83
3 every variant above is still a vertical bar -> label 0 is preserved
3 original  transp 1  transp 2  transp 3
3 ..##....  ........  ........  ........
3 ..##....  ........  ........  ........
3 ..##....  ########  ########  ########
3 ..##....  ########  ########  ########
3 ..##....  ........  ........  ........
3 ..##....  ........  ........  ........
3 ..##....  ........  ........  ........
3 ..##....  ........  ........  ........
3 transpose turns the vertical bar into a horizontal one -> label 0 is now a lie
```

```text
== Step 4: head-only training, three conditions, same data, same seed ==
4 ep |  A no aug        |  B safe aug      |  C label-breaking
4 ep | train hold  loss | train hold  loss | train hold  loss
4  1 | 1.000 0.750 0.407 | 1.000 0.917 0.306 | 0.500 0.500 1.103
4  2 | 1.000 0.750 0.386 | 1.000 0.917 0.269 | 0.500 0.500 0.849
4  3 | 1.000 0.750 0.378 | 1.000 0.917 0.241 | 0.500 0.500 1.179
4  4 | 1.000 0.750 0.373 | 1.000 0.917 0.225 | 0.500 0.556 0.765
4  5 | 1.000 0.750 0.369 | 1.000 0.917 0.205 | 0.500 0.583 1.111
4  6 | 1.000 0.750 0.367 | 1.000 0.917 0.200 | 0.500 0.417 1.482
4  7 | 1.000 0.750 0.365 | 1.000 0.917 0.196 | 0.500 0.500 0.986
4  8 | 1.000 0.750 0.363 | 1.000 0.917 0.191 | 0.500 0.500 0.995
4  9 | 1.000 0.750 0.362 | 1.000 0.917 0.184 | 0.500 0.500 0.893
4 10 | 1.000 0.750 0.361 | 1.000 0.917 0.184 | 0.500 0.500 0.938
4 11 | 1.000 0.750 0.360 | 1.000 0.917 0.183 | 0.500 0.444 1.212
4 12 | 1.000 0.750 0.360 | 1.000 0.917 0.184 | 0.500 0.417 1.611

== Step 4b: held-out accuracy by bar position (6 images per position) ==
4b condition        p=1   p=2   p=3   p=4   p=5   p=6
4b A no aug       1.000 1.000 1.000 0.500 0.500 0.500
4b B safe aug     1.000 1.000 1.000 1.000 1.000 0.500
4b C broken aug   0.500 0.500 0.000 0.500 0.500 0.500
```

![Held-out accuracy by bar position for the three conditions](assets/2026-12-25-1-chart-3.png)

*Figure 4: where the accuracy actually goes. Training only ever saw p = 1 and p = 2; A collapses to chance from p = 4 outwards, B holds to p = 5, C is at or below chance everywhere. Generated from the lab output, step 4b (`python3 dojo/engine/run_lab.py 2026-12-25-1`).*

![Held-out log-loss per epoch for the three conditions](assets/2026-12-25-1-chart-2.png)

*Figure 5: the same three runs by loss. B separates from A at epoch 1 and keeps improving; C does not converge at all — it oscillates because consecutive epochs disagree about the label. Generated from the lab output, step 4 (`python3 dojo/engine/run_lab.py 2026-12-25-1`).*

```text
== Step 5: frozen really means frozen; fine-tuning uses a smaller learning rate ==
5 base checksum after head-only training = -4482940508510254413
5 identical to the checksum in step 2   = true
5 fine-tune lr_base = lr_head/10: kernel change = 0.0206, hold acc = 0.917
5 fine-tune lr_base = lr_head   : kernel change = 0.1977, hold acc = 0.917

== Step 6: the base's expected input size and scale are part of its contract ==
6 features from an 8x8 input = 36
6 features from a  6x6 input = 16 -> the 36-weight head cannot be applied
6 held out, pixel scale 0..1   (as trained)        acc = 0.917  mean loss =    0.184
6 held out, pixel scale 0..255 (forgot to divide)  acc = 0.917  mean loss =    0.062
6 held out, pixel scale 0..1/255 (divided twice)   acc = 0.500  mean loss =    0.688
6 the head's bias alone decides when the features vanish: b = -0.09444

== Final comparison (epoch 12) ==
F condition                         train acc  hold acc  hold loss
F A head only, no augmentation       1.000     0.750      0.360
F B head only, safe augmentation     1.000     0.917      0.184
F C head only, label-breaking aug    0.500     0.417      1.611
F D fine-tune base at lr/10          1.000     0.917      0.185
```

### Reading the output

**The columns.** In the step 4 table, `train` is accuracy on the twelve clean training images, `hold` is accuracy on the thirty-six held-out images, `loss` is mean held-out log-loss. Higher accuracy is better; lower loss is better. Chance is 0.500, because the held-out set has eighteen images of each class. The step 4b table breaks held-out accuracy down by bar position, six images per cell.

| condition | train acc | hold acc | hold loss | what it tells you |
|---|---|---|---|---|
| A  no augmentation | 1.000 | 0.750 | 0.360 | the head memorised two positions |
| B  safe augmentation | 1.000 | 0.917 | 0.184 | +0.167 accuracy, half the loss |
| C  label-breaking augmentation | 0.500 | 0.417 | 1.611 | worse than guessing |
| D  fine-tune base at lr/10 | 1.000 | 0.917 | 0.185 | no gain here, and now you can break the base |

**Tracing the gap.** A scores 0.750 = 27 of 36. Step 4b says where: 1.000 at p = 1, 2 and 3, then 0.500 at p = 4, 5 and 6 — that is 6 + 6 + 6 + 3 + 3 + 3 = 27. The mechanism is mechanical. The head owns one weight per (kernel, pooled cell) pair, 36 in all. A bar at p = 1 or p = 2 lights up pooled cells near column 0, so training only ever pushes those weights away from zero. A bar at p = 5 lights a pooled cell whose weight is still exactly 0, the score falls back to the bias `b = -0.09444`, the sigmoid returns 0.4764, and the model predicts class 0 for every image at that position — right for the eighteen vertical bars, wrong for the eighteen horizontal ones, hence exactly 0.500.

**Verdict:** the frozen base generalised fine; the *head* overfitted to two positions, and no amount of pretraining fixes a head that has never seen a bar anywhere else.

**What the safe pipeline bought.** B scores 0.917 = 33 of 36, and step 4b shows the three failures all sit at p = 6. The shift transform moves bars by ±1 px, so training now covers p = 0 … 3; the horizontal flip maps a vertical bar at column p to column 6 − p, covering p = 4 and p = 5 as well. Nothing in the pipeline reaches p = 6, and the accuracy there stays at 0.500. Note the asymmetry: the flip only helps class 0, because mirroring a horizontal bar left-to-right leaves it exactly where it was.

**Verdict:** augmentation buys you precisely the invariances you encoded, no more. +0.167 accuracy and a loss halved from 0.360 to 0.184, with the one position no transform could reach still broken.

**What the broken pipeline cost.** C trains at 0.500 — chance on its own training set, which is the loudest alarm in the table. Half the time the transpose turns a vertical bar into a horizontal one while the label still says class 0, so the same features carry both labels and the gradient pulls the weights in opposite directions on alternating epochs. Held-out loss wanders between 0.765 and 1.611 and ends at its worst. Step 4b even shows 0.000 at p = 3: the model is confidently inverted there.

**Verdict:** a label-breaking transform is not a weak augmentation, it is label noise you injected on purpose. Train accuracy stuck at chance is the symptom to look for.

**Freezing and fine-tuning.** The base checksum is `-4482940508510254413` before training and `-4482940508510254413` after B, and the program prints `true` for the comparison. With fine-tuning on, the kernels move: at `lr_base = lr_head/10` the L2 change is 0.0206, at `lr_base = lr_head` it is 0.1977 — 9.6× further for the same twelve images and twelve epochs. Held-out accuracy is 0.917 in both cases, so here the extra movement bought nothing and only risked damaging a base that was already right for the task.

**Verdict:** freezing is verifiable, and should be verified. When you do unfreeze, the smaller learning rate is what keeps the fine-tuning a nudge rather than a rewrite.

### Cause → consequence

1. **Cause:** the training set covers a narrow slice of the variation present at inference time — here two bar positions out of six, in the real world one camera angle, one lighting rig, one lens.
2. **Mechanism:** the frozen base still produces good features everywhere, but the trainable head only receives gradient for the feature coordinates that actually fire during training. Coordinates never exercised keep their initial weights, so at inference the score defaults to the bias.
3. **Consequence:** 1.000 train accuracy and 0.750 held-out accuracy — a model that looks finished and fails on a third of the real inputs. Adding label-preserving transforms that exercise the missing coordinates lifts it to 0.917; adding one label-breaking transform drops it to 0.417, below guessing.
4. **In practice:** pick augmentations by listing the invariances your deployment genuinely has, and write them down. "Our cameras are mounted either way round" justifies a horizontal flip; "our cameras are always upright" forbids large rotations. Then watch *training* accuracy: a training metric that will not rise is the signature of a pipeline fighting its own labels, and it is far easier to spot there than in a validation curve. Keep the random transforms strictly on the training side, keep the deterministic resize-and-normalise on both, and treat test-time augmentation as a latency purchase you make deliberately.

## Self-check
1. You have 800 labelled images of three manufacturing defect types, photographed under your own factory lighting on a 12-megapixel camera. Which transfer-learning recipe does the CS231n guidance point at, and what are the two preprocessing details you must get right before any of it works? <details><summary>Answer</summary>800 images is a small dataset, and defect close-ups are reasonably similar to natural ImageNet photographs — the small-and-similar quadrant. The recipe is: keep the pretrained convolutional base frozen, extract the CNN codes from the top of the base, and train a linear classifier (a new head) on them; do not fine-tune, because fine-tuning a large network on 800 images will overfit (CS231n, "Transfer Learning", §"When and how to fine-tune?"). If the defects turn out to look nothing like ImageNet content, the same quadrant table sends you to activations from an *earlier* layer instead of the top. The two preprocessing details are the base's expected input size (resize/crop your 12-megapixel photos to whatever the weights were trained on, typically 224 × 224) and its expected normalisation (scale to 0..1 and subtract the per-channel mean and divide by the std the weights were fitted with). The lab shows both failure modes: a wrong input size changes the feature-vector length from 36 to 16 so the head cannot be applied at all, and a wrong scale (÷255 twice) shrinks the features to nothing, leaving the bias `b = -0.09444` to decide every prediction and accuracy at 0.500.</details>
2. A colleague's training run shows training accuracy stuck near chance while the loss jumps around from epoch to epoch. The model, the learning rate and the data were all fine last week; the only change is a new augmentation pipeline. What is your first hypothesis, and how would you test it in five minutes? <details><summary>Answer</summary>A transform in the new pipeline is label-breaking: it changes the image into something whose correct label is different, while the pipeline keeps the original label. The model is being asked to map the same features to two different answers, so the gradients cancel and training accuracy cannot rise above chance — exactly condition C in the lab (train 0.500, held-out loss oscillating between 0.765 and 1.611). The five-minute test: turn the pipeline off entirely and run one epoch — if training accuracy recovers, the pipeline is the cause — then bisect it, re-enabling transforms one at a time. In parallel, dump twenty augmented samples to disk with their labels and look at them; label-breaking transforms are obvious to a human eye and invisible in a loss curve. The usual suspects are flips and large rotations on directional content: "For directional classes (digits, arrows, text orientation), flips and large rotations may invalidate the label" (Albumentations, *What Is Image Augmentation?*).</details>
3. You are training a segmentation model and your pipeline is `[RandomBrightnessContrast, HorizontalFlip, GaussianBlur, ShiftScaleRotate]`. Which of these have to be applied to the mask as well, and what happens if your code applies them only to the image? <details><summary>Answer</summary>`HorizontalFlip` and `ShiftScaleRotate` are spatial (geometric) transforms: they move pixels through space, so the mask must be transformed identically — "Spatial transforms must update every supported spatial target so all annotations still match the transformed image" (Albumentations, *Transforms*). `RandomBrightnessContrast` and `GaussianBlur` are pixel-level: they change values, not geometry, and "Pixel transforms usually leave masks, bounding boxes, and keypoints unchanged because they do not move pixels through space". If the two spatial transforms are applied only to the image, every training pixel is supervised against a mask that no longer lines up — the model is told the defect is on the left when the image now shows it on the right. Training loss will fall anyway (the model learns the best blurry compromise it can) while validation IoU stalls far below what the architecture can do. The fix in Albumentations is to pass both targets to the same call: "Pass both the image and the mask to the `Compose` object using the respective keyword arguments `image` and `mask`". The same applies to bounding boxes and keypoints for detection.</details>

## Sources
- [CS231n notes — Transfer Learning](https://cs231n.github.io/transfer-learning/) — Stanford CS231n, Deep Learning for Computer Vision — the primary source for this lesson: the "very few people train an entire Convolutional Network from scratch" framing, the fixed-feature-extractor and fine-tuning recipes, the CNN-codes vocabulary, the smaller-learning-rate rule, and §"When and how to fine-tune?", whose four dataset-size × similarity cases are replicated in Figure 2 (accessed 2026-12-25).
- [Albumentations documentation](https://albumentations.ai/docs/) — Albumentations — the reference design for augmentation pipelines and the source of every quoted passage on augmentation: the introduction ["What Is Image Augmentation?"](https://albumentations.ai/docs/1-introduction/what-are-image-augmentations/) on why augmentation helps and when flips invalidate a label, ["Pipelines"](https://albumentations.ai/docs/2-core-concepts/pipelines/) on `Compose` and per-transform probability, ["Transforms"](https://albumentations.ai/docs/2-core-concepts/transforms/) on pixel-level versus spatial-level, ["Semantic Segmentation"](https://albumentations.ai/docs/3-basic-usage/semantic-segmentation/) on passing image and mask to the same call, ["Image Classification"](https://albumentations.ai/docs/3-basic-usage/image-classification/) on the train-versus-validation pipeline split and the Resize → Crop → Augment → Normalize → Tensor ordering, and ["Test-Time Augmentation"](https://albumentations.ai/docs/4-advanced-guides/test-time-augmentation/) on what TTA costs (accessed 2026-12-25).
- [Kaggle Learn — Computer Vision](https://www.kaggle.com/learn/computer-vision) — Ryan Holbrook / Kaggle — the hands-on companion the roadmap pairs with this rung: Lesson 1 "The Convolutional Classifier" builds the pretrained-base-plus-new-head split, Lesson 6 "Data Augmentation" wires a transform pipeline into a training loop. Its lesson bodies are rendered client-side and did not load for the fetcher on 2026-12-25, so no claim in this lesson rests on them; its exercises are in Python/Keras, and the lab here does the equivalent work in Scala (accessed 2026-12-25).

## Next on this track
Next on AI / ML foundations: **Embeddings and representation learning** (rung 20 of 38, Intermediate) — what those frozen CNN codes actually are, and how a model learns a vector space where distance means similarity.
