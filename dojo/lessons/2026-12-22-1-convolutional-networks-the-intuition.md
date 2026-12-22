---
id: 2026-12-22-1
date: 2026-12-22
day: 61
slot: core
track: ai-ml
domain: ai-ml
rung: ai-ml-18
level: I
title: 'Convolutional networks: the intuition'
est_min: 30
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-22T06:53:53Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Stanford CS231n — Deep Learning for Computer Vision
  url: https://cs231n.stanford.edu/
- title: 'CS231n notes — Convolutional Neural Networks: Architectures, Convolution / Pooling Layers'
  url: https://cs231n.github.io/convolutional-networks/
- title: Kaggle Learn — Computer Vision
  url: https://www.kaggle.com/learn/computer-vision
---
# Convolutional networks: the intuition

> AI / ML foundations · Intermediate · ~30 min · rung 18 of 38 · needs: Tensors and autograd with candle: a training loop in Rust (ai-ml-14)

## Why this matters
A 224×224 colour image is 150,528 numbers, and wiring that into a single dense hidden layer of 1,000 units costs 150,528,000 weights before the network has learned anything at all. Worse, a dense layer does not know that pixel (12, 40) sits next to pixel (12, 41) — you could shuffle the input vector with a fixed permutation and it would train identically. Convolution is the architectural fix: it buys back both the parameter budget and the spatial structure, and every vision model you will ever deploy, from a defect classifier to the vision tower of a multimodal LLM, is built on the three operations in this lesson.

## The idea

### A dense layer cannot afford an image, and does not understand one

Start with the cost:

```scala
// fragment from Lab.scala, demo 3
val pixels = 224 * 224 * 3
println(f"3 inputs                              = $pixels%12d")
println(f"3 weights into 1000 hidden units      = ${pixels.toLong * 1000}%12d")
```

```text
3 inputs                              =       150528
3 weights into 1000 hidden units      =    150528000
```

150 million weights for *one* layer — and that is the smaller problem. A dense layer treats its input as an unordered bag of numbers, so it must learn separately, at every location, that a vertical edge is a vertical edge.

### Convolution: one small filter, dragged across the image

A convolutional layer replaces "every input to every output" with "a small window to one output, everywhere". Take a **kernel** (or filter) — a 3×3 grid of 9 learnable weights — lay it over the top-left 3×3 patch, multiply elementwise, sum the 9 products, add a bias, and write that one number into the output grid. Slide the window by the **stride** and repeat. The output grid is the **feature map**.

```mermaid
flowchart TD
  K["kernel: 3 x 3 learnable weights, the SAME 9 numbers at every position"] --> B
  A["input patch at position r, c: rows r..r+2, cols c..c+2"] --> B["multiply elementwise, 9 products"]
  B --> C["sum the 9 products, add the bias"]
  C --> D["write one number into the feature map at r, c"]
  D --> E["slide the window by the stride S, repeat"]
  E --> A
  F["output width = (W - F + 2P)/S + 1 = (5 - 3 + 0)/1 + 1 = 3"] --> D
```

*Figure 1: one output cell of a convolutional layer. The window moves; the nine weights do not. Source: CS231n notes, §"Convolutional Layer", https://cs231n.github.io/convolutional-networks/.*

Three hyperparameters set the output's spatial size: the kernel size `F`, the **stride** `S` (how far the window jumps), and the **zero-padding** `P` (rings of zeros added round the border). For an input of width `W` the output width is `(W − F + 2P)/S + 1`, and that division must come out whole (CS231n notes, §"Convolutional Layer" — Spatial arrangement). `P = (F − 1)/2` with `S = 1` makes the output exactly as wide as the input, which is why "3×3, padding 1" is everywhere.

```scala
// fragment from Lab.scala, demo 1 — (W - F + 2P)/S + 1 over a table of settings
val cases = Seq((5, 3, 1, 0), (8, 3, 1, 0), (32, 3, 1, 1), (10, 3, 2, 0), (227, 11, 4, 0))
for (w, f, s, p) <- cases do
  val num = w - f + 2 * p
  val res = outSize(w, f, s, p).map(_.toString).getOrElse(s"invalid (${num.toDouble / s + 1})")
  println(f"1 $w%4d $f%3d $s%3d $p%3d $num%11d   $res")
```

```text
1    5   3   1   0           2   3
1    8   3   1   0           5   6
1   32   3   1   1          31   32
1   10   3   2   0           7   invalid (4.5)
1  227  11   4   0         216   55
```

Row 3 is the size-preserving default. Row 4 is the 3 a.m. error: `W = 10, F = 3, S = 2` gives 4.5, so the window does not fit. CS231n calls that invalid; candle will not stop you — it floors the division and hands back a 4×4 map. Row 5 is AlexNet's first layer — 227×227 in, 11×11 filter, stride 4, 55×55 out (CS231n notes, §"Convolutional Layer" — Real-world example).

![CS231n's own sliding-filter example](assets/2026-12-22-1-fig-4.jpeg)

*Figure 2: the same mechanism in one dimension. A width-5 input zero-padded to 7, filter weights [1, 0, −1], bias 0; stride 1 (left) gives 5 outputs, stride 2 (right) gives 3. Source: Stanford CS231n course notes (Andrej Karpathy), https://cs231n.github.io/convolutional-networks/ (MIT licence of github.com/cs231n/cs231n.github.io).*

### Local connectivity and weight sharing: where the parameters go

Two separate ideas do the saving. The first is **local connectivity**:

> "When dealing with high-dimensional inputs such as images, as we saw above it is impractical to connect neurons to all neurons in the previous volume. Instead, we will connect each neuron to only a local region of the input volume. The spatial extent of this connectivity is a hyperparameter called the **receptive field** of the neuron (equivalently this is the filter size)."
> — Andrej Karpathy / Stanford CS231n, *CS231n Convolutional Neural Networks for Visual Recognition — Convolutional Networks*, §"Convolutional Layer", https://cs231n.github.io/convolutional-networks/

The second is **parameter sharing** — the assumption that a feature worth computing in one place is worth computing everywhere:

> "It turns out that we can dramatically reduce the number of parameters by making one reasonable assumption: That if one feature is useful to compute at some spatial position (x,y), then it should also be useful to compute at a different position (x2,y2)."
> — Andrej Karpathy / Stanford CS231n, *CS231n Convolutional Neural Networks for Visual Recognition — Convolutional Networks*, §"Parameter Sharing", https://cs231n.github.io/convolutional-networks/

Without sharing, AlexNet's first layer would carry 290,400 neurons × 364 weights = 105,705,600 parameters; with sharing, 34,944 (CS231n notes, §"Parameter Sharing"). The lab measures the split on a smaller layer:

```scala
// fragment from Lab.scala, demo 2 — one 3x3 layer over 32x32x3, 16 outputs per position
val outCells = 16 * 32 * 32
val conv = 16 * (3 * 3 * 3) + 16
val local = outCells * (3 * 3 * 3) + outCells
val dense = (3 * 32 * 32) * outCells + outCells
println(f"2 conv 3->16, 3x3, shared weights     = $conv%12d")
println(f"2 locally connected, no sharing       = $local%12d")
println(f"2 fully connected 3072 -> 16384       = $dense%12d")
```

```text
2 conv 3->16, 3x3, shared weights     =          448
2 locally connected, no sharing       =       458752
2 fully connected 3072 -> 16384       =     50348032
```

![Parameter counts for three wirings of the same layer](assets/2026-12-22-1-chart-3.png)

*Figure 3: the same layer wired three ways. Local connectivity alone cuts 50,348,032 to 458,752; sharing the weights across positions cuts that to 448. Generated from the lab output (`python3 dojo/engine/run_lab.py 2026-12-22-1`, demo 2).*

### Channels in, feature maps out, ReLU in between

Images have depth: an RGB input is 3 channels. A filter is always full-depth — a 3×3 filter on a 3-channel input is a 3×3×3 block of 27 weights — so the channel dimension vanishes in the dot product. Out comes one feature map per filter: 16 filters turn `(1, 3, 32, 32)` into `(1, 16, 32, 32)`. Channels grow as space shrinks — fewer positions, more known about each.

After every convolution comes a non-linearity, almost always ReLU (`max(0, x)`): stacking linear maps only yields another linear map. ReLU is one-sided, and the lab shows what that costs:

```rust
// fragment from main.rs, steps 3-4 — the same kernel on an image and its mirror
let feat = img.conv2d(&kernel, 0, 1, 1, 1)?;        // padding, stride, dilation, groups
println!("step 4 sum before ReLU = {:?}", feat.sum_all()?.to_scalar::<f32>()?);
println!("step 4 sum after  ReLU = {:?}", feat.relu()?.sum_all()?.to_scalar::<f32>()?);
```

```text
step 3 size: (W - F + 2P)/S + 1 = (8 - 3 + 0)/1 + 1 = 6
out row 0:   0.0   0.0  -3.0  -3.0   0.0   0.0
step 4 sum before ReLU = -36.0
step 4 sum after  ReLU = 0.0
```

A kernel with columns 1, 0, −1 asks "is it brighter on the left than on the right?". On a dark-left/bright-right edge the answer is −3 all along the edge, and ReLU erases every bit of it. Not a bug: a filter is a *signed* detector and ReLU keeps one polarity, which is why a layer learns 16 or 64 filters rather than one.

### Pooling, receptive fields, and the shape of a ConvNet

**Max pooling** takes each small window (usually 2×2 at stride 2) of each feature map independently and keeps only the largest value:

> "The Pooling Layer operates independently on every depth slice of the input and resizes it spatially, using the MAX operation. The most common form is a pooling layer with filters of size 2x2 applied with a stride of 2 downsamples every depth slice in the input by 2 along both width and height, discarding 75% of the activations."
> — Andrej Karpathy / Stanford CS231n, *CS231n Convolutional Neural Networks for Visual Recognition — Convolutional Networks*, §"Pooling Layer", https://cs231n.github.io/convolutional-networks/

Pooling has no parameters. What it buys is **receptive field growth**: after a 2×2 pool, one cell of the next 3×3 convolution covers twice as much of the image in each direction. The lab tracks it:

```text
4 layer              kernel stride  receptive field  jump  map size
4 conv 3x3 pad 1           3      1                3     1        32
4 maxpool 2x2              2      2                4     2        16
4 conv 3x3 pad 1           3      1                8     2        16
4 maxpool 2x2              2      2               10     4         8
4 conv 3x3 pad 1           3      1               18     4         8
4 maxpool 2x2              2      2               22     8         4
```

That table is the hierarchy. Layer 1 sees 3×3 and can only learn edges; layer 2 sees 8×8 and can combine them into corners and textures; layer 3 sees 22×22 and can hold a wheel or an eye. Nobody designs that; it falls out of stacking.

```mermaid
flowchart TD
  I["image: 1 x 3 x 32 x 32"] --> C1["conv 3 to 16, 3x3, pad 1, then ReLU"]
  C1 --> A1["1 x 16 x 32 x 32"]
  A1 --> P1["max pool 2x2, stride 2"]
  P1 --> A2["1 x 16 x 16 x 16"]
  A2 --> C2["conv 16 to 32, 3x3, pad 1, then ReLU"]
  C2 --> A3["1 x 32 x 16 x 16"]
  A3 --> P2["max pool 2x2, stride 2"]
  P2 --> A4["1 x 32 x 8 x 8"]
  A4 --> FL["flatten: 1 x 2048"]
  FL --> DH["dense 2048 to 10"]
  DH --> O["class scores: 1 x 10"]
```

*Figure 4: the classic shape, with the tensor at every stage. Space halves at each pool while channels double — a net 2× shrink per block. Source: the layer pattern `INPUT -> [[CONV -> RELU]*N -> POOL?]*M -> [FC -> RELU]*K -> FC` in the CS231n notes, §"Layer Patterns", https://cs231n.github.io/convolutional-networks/.*

**The trade-off.** Pooling is lossy by construction: it discards 75% of the activations and with them the exact location of what it found. For classification that is a feature — small shifts stop mattering. For segmentation or detection it is damage you undo later by upsampling. The modern alternative: drop pooling and downsample with a stride-2 convolution — same reduction, but learned. And once networks grew deep enough that gradients stopped reaching the early layers, ResNet added **skip connections** — each block computes `output = F(input) + input`, giving the gradient an unobstructed path backwards (CS231n notes, §"Case Studies", on He et al.'s ILSVRC 2015 winner).

## Lab

**The question:** does a hand-written 3×3 kernel actually find an edge, what exactly does ReLU do to it, and is a convolutional layer really ~112,000× cheaper than the dense layer it replaces?

Two programs: a stdlib-only Scala 3 script for the arithmetic, and a Rust/candle program for the tensors. The first `cargo` build pulls candle and takes about two minutes.

### Step 1 — the arithmetic (Scala)

Save as `Lab.scala`, run with `scala Lab.scala`. It prints the output-size formula over a table of settings, the three parameter counts, the cost of a dense layer on a real image, and the receptive field through four conv/pool blocks.

```scala
// file: Lab.scala

/** Output width of a conv/pool layer: (W - F + 2P)/S + 1, or None when it does not divide. */
def outSize(w: Int, f: Int, s: Int, p: Int): Option[Int] =
  val num = w - f + 2 * p
  if num < 0 || num % s != 0 then None else Some(num / s + 1)

@main def lab(): Unit =
  println("== 1: output size (W - F + 2P)/S + 1 ==")
  println("1    W   F   S   P   numerator   output")
  val cases = Seq((5, 3, 1, 0), (5, 3, 1, 1), (8, 3, 1, 0), (8, 3, 1, 1),
                  (32, 3, 1, 1), (32, 2, 2, 0), (10, 3, 2, 0), (227, 11, 4, 0))
  for (w, f, s, p) <- cases do
    val num = w - f + 2 * p
    val res = outSize(w, f, s, p).map(_.toString).getOrElse(s"invalid (${num.toDouble / s + 1})")
    println(f"1 $w%4d $f%3d $s%3d $p%3d $num%11d   $res")

  println()
  println("== 2: parameters for one 3x3 layer over a 32x32x3 input, 16 outputs ==")
  val outCells = 16 * 32 * 32
  val conv = 16 * (3 * 3 * 3) + 16
  val local = outCells * (3 * 3 * 3) + outCells
  val dense = (3 * 32 * 32) * outCells + outCells
  println(f"2 conv 3->16, 3x3, shared weights     = $conv%12d")
  println(f"2 locally connected, no sharing       = $local%12d")
  println(f"2 fully connected 3072 -> 16384       = $dense%12d")
  println(f"2 local / conv  (weight sharing)      = ${local / conv}%12d x")
  println(f"2 dense / local (local connectivity)  = ${dense.toDouble / local}%12.1f x")
  println(f"2 dense / conv  (both together)       = ${dense / conv}%12d x")

  println()
  println("== 3: a 224x224 colour image into one dense hidden layer of 1000 units ==")
  val pixels = 224 * 224 * 3
  println(f"3 inputs                              = $pixels%12d")
  println(f"3 weights into 1000 hidden units      = ${pixels.toLong * 1000}%12d")

  println()
  println("== 4: receptive field through [conv 3x3 -> maxpool 2x2] x 4 ==")
  println("4 layer              kernel stride  receptive field  jump  map size")
  var rf = 1
  var jump = 1
  var size = 32
  println(f"4 input${" " * 14}${"-"}%6s ${"-"}%6s $rf%16d $jump%5d $size%9d")
  val stack = Seq(("conv 3x3 pad 1", 3, 1), ("maxpool 2x2", 2, 2), ("conv 3x3 pad 1", 3, 1),
                  ("maxpool 2x2", 2, 2), ("conv 3x3 pad 1", 3, 1), ("maxpool 2x2", 2, 2),
                  ("conv 3x3 pad 1", 3, 1), ("maxpool 2x2", 2, 2))
  for (name, k, s) <- stack do
    rf = rf + (k - 1) * jump
    jump = jump * s
    size = if name.startsWith("conv") then size else size / 2
    println(f"4 $name%-19s $k%6d $s%6d $rf%16d $jump%5d $size%9d")
  println(f"4 one cell of the last map now sees $rf%d x $rf%d pixels of a 32 x 32 image")
```

```text
== 1: output size (W - F + 2P)/S + 1 ==
1    W   F   S   P   numerator   output
1    5   3   1   0           2   3
1    5   3   1   1           4   5
1    8   3   1   0           5   6
1    8   3   1   1           7   8
1   32   3   1   1          31   32
1   32   2   2   0          30   16
1   10   3   2   0           7   invalid (4.5)
1  227  11   4   0         216   55

== 2: parameters for one 3x3 layer over a 32x32x3 input, 16 outputs ==
2 conv 3->16, 3x3, shared weights     =          448
2 locally connected, no sharing       =       458752
2 fully connected 3072 -> 16384       =     50348032
2 local / conv  (weight sharing)      =         1024 x
2 dense / local (local connectivity)  =        109.8 x
2 dense / conv  (both together)       =       112384 x

== 3: a 224x224 colour image into one dense hidden layer of 1000 units ==
3 inputs                              =       150528
3 weights into 1000 hidden units      =    150528000

== 4: receptive field through [conv 3x3 -> maxpool 2x2] x 4 ==
4 layer              kernel stride  receptive field  jump  map size
4 input                   -      -                1     1        32
4 conv 3x3 pad 1           3      1                3     1        32
4 maxpool 2x2              2      2                4     2        16
4 conv 3x3 pad 1           3      1                8     2        16
4 maxpool 2x2              2      2               10     4         8
4 conv 3x3 pad 1           3      1               18     4         8
4 maxpool 2x2              2      2               22     8         4
4 conv 3x3 pad 1           3      1               38     8         4
4 maxpool 2x2              2      2               46    16         2
4 one cell of the last map now sees 46 x 46 pixels of a 32 x 32 image
```

### Step 2 — the tensors (Rust + candle)

`cargo new convlab && cd convlab && cargo add candle-core candle-nn`, put this in `src/main.rs`, run `cargo run`. It builds an 8×8 image whose left half is dark and right half bright, convolves it with the hand-made vertical-edge kernel, applies ReLU and max pooling, then creates a real `candle_nn::conv2d` layer and counts its parameters.

```rust
// file: main.rs
// deps: candle-core@0.11, candle-nn@0.11
use candle_core::{DType, Device, Tensor};
use candle_nn::{conv2d, Conv2dConfig, Module, VarBuilder, VarMap};

/// Print a (1, 1, H, W) tensor as a grid of numbers.
fn grid(tag: &str, t: &Tensor) -> candle_core::Result<()> {
    let rows: Vec<Vec<f32>> = t.squeeze(0)?.squeeze(0)?.to_vec2()?;
    for (i, row) in rows.iter().enumerate() {
        let cells: Vec<String> = row.iter().map(|v| format!("{v:5.1}")).collect();
        println!("{tag} row {i}: {}", cells.join(" "));
    }
    Ok(())
}

/// An 8x8 one-channel image: `dark_left = true` puts 0.0 on the left half, 1.0 on the right.
fn half_image(dark_left: bool, dev: &Device) -> candle_core::Result<Tensor> {
    let mut px: Vec<f32> = Vec::with_capacity(64);
    for _r in 0..8 {
        for c in 0..8 {
            let bright = if dark_left { c >= 4 } else { c < 4 };
            px.push(if bright { 1.0 } else { 0.0 });
        }
    }
    Tensor::from_vec(px, (1usize, 1, 8, 8), dev)
}

fn main() -> candle_core::Result<()> {
    let dev = Device::Cpu;

    // --- Step 1: the image -----------------------------------------------------------
    let img = half_image(true, &dev)?;
    println!("== Step 1: input image, shape {:?}, dark left / bright right ==", img.dims());
    grid("img", &img)?;

    // --- Step 2: the hand-made vertical-edge kernel, columns 1, 0, -1 -----------------
    let k: Vec<f32> = vec![1.0, 0.0, -1.0, 1.0, 0.0, -1.0, 1.0, 0.0, -1.0];
    let kernel = Tensor::from_vec(k, (1usize, 1, 3, 3), &dev)?;
    println!("== Step 2: kernel, shape {:?} ==", kernel.dims());
    grid("ker", &kernel)?;

    // --- Step 3: convolve, padding 0, stride 1 ---------------------------------------
    // Tensor::conv2d(kernel, padding, stride, dilation, groups)
    let feat = img.conv2d(&kernel, 0, 1, 1, 1)?;
    println!("== Step 3: feature map, shape {:?} ==", feat.dims());
    println!("step 3 size: (W - F + 2P)/S + 1 = (8 - 3 + 0)/1 + 1 = {}", (8 - 3) / 1 + 1);
    grid("out", &feat)?;
    let same = img.conv2d(&kernel, 1, 1, 1, 1)?;
    println!("step 3 with padding 1: (8 - 3 + 2)/1 + 1 = 8, shape {:?}", same.dims());

    // --- Step 4: ReLU is one-sided ---------------------------------------------------
    let relu = feat.relu()?;
    println!("== Step 4: ReLU of the feature map, shape {:?} ==", relu.dims());
    println!("step 4 sum before ReLU = {:?}", feat.sum_all()?.to_scalar::<f32>()?);
    println!("step 4 sum after  ReLU = {:?}", relu.sum_all()?.to_scalar::<f32>()?);
    let mirror = half_image(false, &dev)?;
    let feat2 = mirror.conv2d(&kernel, 0, 1, 1, 1)?;
    let relu2 = feat2.relu()?;
    println!("== Step 4b: same kernel on the mirrored image (bright left / dark right) ==");
    grid("mir", &feat2)?;
    grid("rl2", &relu2)?;

    // --- Step 5: 2x2 max pooling at stride 2 -----------------------------------------
    let pooled = relu2.max_pool2d(2)?;
    println!("== Step 5: 2x2 max pool, stride 2, shape {:?} ==", pooled.dims());
    println!("step 5 size: (W - F)/S + 1 = (6 - 2)/2 + 1 = {}", (6 - 2) / 2 + 1);
    grid("pol", &pooled)?;

    // --- Step 6: a learned conv layer and its parameter count -------------------------
    let varmap = VarMap::new();
    let vb = VarBuilder::from_varmap(&varmap, DType::F32, &dev);
    let cfg = Conv2dConfig { padding: 1, ..Default::default() };
    let layer = conv2d(3, 16, 3, cfg, vb.pp("conv1"))?;
    let batch = Tensor::zeros((1usize, 3, 32, 32), DType::F32, &dev)?;
    let y = layer.forward(&batch)?;
    println!("== Step 6: candle_nn::conv2d(3, 16, 3, padding 1) ==");
    println!("step 6 input  shape {:?}", batch.dims());
    println!("step 6 output shape {:?}", y.dims());
    let mut sizes: Vec<(Vec<usize>, usize)> =
        varmap.all_vars().iter().map(|v| (v.dims().to_vec(), v.elem_count())).collect();
    sizes.sort_by(|a, b| b.1.cmp(&a.1));
    let mut total = 0usize;
    for (dims, n) in sizes.iter() {
        println!("step 6 var dims {dims:?} -> {n} params");
        total += n;
    }
    println!("step 6 conv parameters  = {total} (expected 3*3*3*16 + 16 = {})", 3 * 3 * 3 * 16 + 16);
    let cells = 16usize * 32 * 32;
    println!("step 6 locally connected = {} (no weight sharing)", cells * 27 + cells);
    println!("step 6 fully connected   = {} (3072 -> 16384)", 3072 * cells + cells);
    Ok(())
}
```

```text
== Step 1: input image, shape [1, 1, 8, 8], dark left / bright right ==
img row 0:   0.0   0.0   0.0   0.0   1.0   1.0   1.0   1.0
img row 1:   0.0   0.0   0.0   0.0   1.0   1.0   1.0   1.0
img row 2:   0.0   0.0   0.0   0.0   1.0   1.0   1.0   1.0
img row 3:   0.0   0.0   0.0   0.0   1.0   1.0   1.0   1.0
img row 4:   0.0   0.0   0.0   0.0   1.0   1.0   1.0   1.0
img row 5:   0.0   0.0   0.0   0.0   1.0   1.0   1.0   1.0
img row 6:   0.0   0.0   0.0   0.0   1.0   1.0   1.0   1.0
img row 7:   0.0   0.0   0.0   0.0   1.0   1.0   1.0   1.0
== Step 2: kernel, shape [1, 1, 3, 3] ==
ker row 0:   1.0   0.0  -1.0
ker row 1:   1.0   0.0  -1.0
ker row 2:   1.0   0.0  -1.0
== Step 3: feature map, shape [1, 1, 6, 6] ==
step 3 size: (W - F + 2P)/S + 1 = (8 - 3 + 0)/1 + 1 = 6
out row 0:   0.0   0.0  -3.0  -3.0   0.0   0.0
out row 1:   0.0   0.0  -3.0  -3.0   0.0   0.0
out row 2:   0.0   0.0  -3.0  -3.0   0.0   0.0
out row 3:   0.0   0.0  -3.0  -3.0   0.0   0.0
out row 4:   0.0   0.0  -3.0  -3.0   0.0   0.0
out row 5:   0.0   0.0  -3.0  -3.0   0.0   0.0
step 3 with padding 1: (8 - 3 + 2)/1 + 1 = 8, shape [1, 1, 8, 8]
== Step 4: ReLU of the feature map, shape [1, 1, 6, 6] ==
step 4 sum before ReLU = -36.0
step 4 sum after  ReLU = 0.0
== Step 4b: same kernel on the mirrored image (bright left / dark right) ==
mir row 0:   0.0   0.0   3.0   3.0   0.0   0.0
mir row 1:   0.0   0.0   3.0   3.0   0.0   0.0
mir row 2:   0.0   0.0   3.0   3.0   0.0   0.0
mir row 3:   0.0   0.0   3.0   3.0   0.0   0.0
mir row 4:   0.0   0.0   3.0   3.0   0.0   0.0
mir row 5:   0.0   0.0   3.0   3.0   0.0   0.0
rl2 row 0:   0.0   0.0   3.0   3.0   0.0   0.0
rl2 row 1:   0.0   0.0   3.0   3.0   0.0   0.0
rl2 row 2:   0.0   0.0   3.0   3.0   0.0   0.0
rl2 row 3:   0.0   0.0   3.0   3.0   0.0   0.0
rl2 row 4:   0.0   0.0   3.0   3.0   0.0   0.0
rl2 row 5:   0.0   0.0   3.0   3.0   0.0   0.0
== Step 5: 2x2 max pool, stride 2, shape [1, 1, 3, 3] ==
step 5 size: (W - F)/S + 1 = (6 - 2)/2 + 1 = 3
pol row 0:   0.0   3.0   0.0
pol row 1:   0.0   3.0   0.0
pol row 2:   0.0   3.0   0.0
== Step 6: candle_nn::conv2d(3, 16, 3, padding 1) ==
step 6 input  shape [1, 3, 32, 32]
step 6 output shape [1, 16, 32, 32]
step 6 var dims [16, 3, 3, 3] -> 432 params
step 6 var dims [16] -> 16 params
step 6 conv parameters  = 448 (expected 3*3*3*16 + 16 = 448)
step 6 locally connected = 458752 (no weight sharing)
step 6 fully connected   = 50348032 (3072 -> 16384)
```

### Reading the output

**The grids.** Every `row i:` line is one row of a tensor. `img` is the input (0.0 = dark, 1.0 = bright), `ker` the kernel, `out` the raw feature map, `mir`/`rl2` the mirrored image's feature map before and after ReLU, `pol` the pooled map. In a feature map a *large positive* number means "this filter's pattern is strongly present here"; a large negative number means its opposite is present; zero means neither.

| tensor | shape | why that shape |
|---|---|---|
| `img` | 1 × 1 × 8 × 8 | batch 1, 1 channel, 8 × 8 pixels |
| `ker` | 1 × 1 × 3 × 3 | 1 filter, matching the input's 1 channel, 3 × 3 window |
| `out` | 1 × 1 × 6 × 6 | (8 − 3 + 0)/1 + 1 = 6 |
| `out` with padding 1 | 1 × 1 × 8 × 8 | (8 − 3 + 2)/1 + 1 = 8 — size preserved |
| `pol` | 1 × 1 × 3 × 3 | (6 − 2)/2 + 1 = 3 |

**Tracing one cell.** Take `out` at row 0, column 2. The window is rows 0–2, columns 2–4 of `img`, which is `[[0,0,1],[0,0,1],[0,0,1]]`. Multiply by the kernel `[[1,0,−1],[1,0,−1],[1,0,−1]]` and sum: `(0·1 + 0·0 + 1·(−1)) × 3 rows = −1 × 3 = −3`. That matches `out row 0: 0.0 0.0 -3.0 -3.0 0.0 0.0`. Columns 0, 1, 4 and 5 are 0 because their windows are uniformly dark or uniformly bright, and `1 + 0 − 1 = 0` on any constant patch — the filter responds to *change*, not to brightness.

**Verdict:** the kernel found the edge and nothing else. Two adjacent columns light up because a 3-wide window overlaps the boundary at two consecutive positions.

**ReLU.** `sum before ReLU = -36.0` is 12 cells × −3; `sum after ReLU = 0.0`. The detector fired perfectly and ReLU threw the entire response away, because this edge goes dark→bright and the filter is tuned to bright→dark. Feed it the mirrored image and the same kernel returns +3 (`mir`), which survives ReLU intact (`rl2`).

**Verdict:** one filter plus ReLU is a half-wave detector. You need the opposite filter too — which is exactly why layers learn 16 or 64 of them instead of 1.

**Pooling.** `rl2` is 6 × 6 with 3.0 in columns 2 and 3. Pooling with a 2 × 2 window at stride 2 takes three windows per row: columns 0–1 → max 0, columns 2–3 → max(3,3,3,3) = 3, columns 4–5 → max 0. Hence `pol row 0: 0.0 3.0 0.0`.

**Verdict:** the signal survived at full strength, the map shrank from 36 cells to 9, and the edge's position collapsed from "columns 2 and 3 of 6" to "column 1 of 3". Strength kept, precision spent.

**Parameters.** `step 6` builds `candle_nn::conv2d(3, 16, 3, Conv2dConfig { padding: 1, ..Default::default() }, vb)` and feeds it a `(1, 3, 32, 32)` batch. The output is `[1, 16, 32, 32]`: 16 channels because 16 filters, still 32 × 32 because padding 1 preserves it. Summing `elem_count()` over `varmap.all_vars()` gives the two tensors the layer owns: the weight `[16, 3, 3, 3]` = 16 × 3 × 3 × 3 = 432, and the bias `[16]` = 16. Total 448. The dense layer that maps the same 3 × 32 × 32 = 3,072 inputs to the same 16 × 32 × 32 = 16,384 outputs needs 3,072 × 16,384 = 50,331,648 weights plus 16,384 biases = 50,348,032.

**Verdict:** 50,348,032 ÷ 448 = 112,384× fewer parameters, and the middle row of the table (458,752, local but unshared) says 110× of that came from looking only at a local window and the remaining 1,024× from reusing the same window everywhere.

### Cause → consequence

1. **Cause:** a dense layer connects every input to every output, so its parameter count is the product of two large numbers (3,072 × 16,384 = 50,348,032 above; 150,528 × 1,000 = 150,528,000 for a real photo).
2. **Mechanism:** convolution connects each output only to an `F × F × C` window and reuses one set of weights at every position, so the count becomes `K × F × F × C + K` — independent of the image size.
3. **Consequence:** 448 parameters instead of 50,348,032, and translation equivariance for free: a filter trained on an edge in the top-left detects the same edge in the bottom-right, with no extra data.
4. **In practice:** when you size a vision model, the spatial dimensions drive *activation memory and FLOPs* while the channel counts drive *parameters*. Doubling the input resolution quadruples the compute but leaves the weight file the same size — which is why "the model is only 20 MB" tells you almost nothing about whether it will fit your latency budget, and why the first thing to measure on a slow vision service is input resolution, not parameter count.

## Self-check
1. A layer takes a `(1, 3, 64, 64)` input and applies 32 filters of size 5×5 with stride 2 and padding 2. What is the output shape, and how many learnable parameters does the layer have? <details><summary>Answer</summary>Spatial size: (64 − 5 + 2·2)/2 + 1 = 63/2 + 1, and 63 is not divisible by 2, so the window does not fit evenly — CS231n calls this setting **invalid**. candle will not refuse it: it floors the division and returns `(1, 32, 32, 32)`. No padding rescues it either — with an even input and an odd kernel, `W − F + 2P` stays odd for every `P`, so stride 2 needs an even kernel (F = 4, F = 6) or stride 1. With 5×5, stride 1, padding 2 the output is `(1, 32, 64, 64)`, and the parameter count is 32 × (5 × 5 × 3) + 32 = 2,400 + 32 = **2,432** — note it does not depend on 64 at all.</details>
2. You replace every `[conv 3×3 → ReLU → maxpool 2×2]` block with `[conv 3×3 stride 2 → ReLU]`. What stays the same, what changes, and what do you give up? <details><summary>Answer</summary>The spatial downsampling is the same (half the width and height per block) and so is the growth of the receptive field. What changes: the downsampling is now *learned* rather than a fixed max, and the layer costs the same parameters as before (the stride does not change `K × F × F × C + K`) but does ~4× less work than a stride-1 conv of the same shape. What you give up: max pooling's small amount of built-in invariance to shifts, and its guarantee of passing the strongest activation through untouched — a strided conv can average a strong response away. You also lose nothing in parameters, which is why modern architectures mostly made this swap.</details>
3. The lab's vertical-edge kernel produced −3 on a dark→bright edge and ReLU zeroed it. Why is adding a second filter the right fix rather than removing the ReLU? <details><summary>Answer</summary>Removing the ReLU would make the layer linear, and a stack of linear layers collapses into a single linear map — the depth would buy nothing. The ReLU is what makes the hierarchy possible. A filter is a signed template, so its negation is a genuinely different detector; learning both (which a 16- or 64-filter layer does automatically, since the filters are initialised randomly and trained independently) gives you both polarities while keeping the non-linearity. This is also why the first layer of a trained ConvNet, visualised, shows edge detectors in pairs of opposite contrast.</details>

## Sources
- [Stanford CS231n — Deep Learning for Computer Vision](https://cs231n.stanford.edu/) — Stanford University — the course this rung follows; Lecture 5 "Convolutional Neural Networks" is the lecture that introduces convolution, stride, padding and pooling in the order used here (accessed 2026-12-22).
- [CS231n notes — Convolutional Neural Networks: Architectures, Convolution / Pooling Layers](https://cs231n.github.io/convolutional-networks/) — Andrej Karpathy / Stanford CS231n — the primary source for every quoted passage and for the output-size formula, the AlexNet 227×227 → 55×55 and 105,705,600-parameter figures, the pooling definition, the `INPUT -> [[CONV -> RELU]*N -> POOL?]*M -> [FC -> RELU]*K -> FC` layer pattern and the ResNet skip-connection note; Figure 2 is its own `assets/cnn/stride.jpeg`, reused under the MIT licence of github.com/cs231n/cs231n.github.io (accessed 2026-12-22).
- [Kaggle Learn — Computer Vision](https://www.kaggle.com/learn/computer-vision) — Ryan Holbrook / Kaggle — the hands-on companion: Lesson 2 "Convolution and ReLU" (why the non-linearity follows every convolution), Lesson 3 "Maximum Pooling" (pooling as condensing the feature map), Lesson 4 "The Sliding Window" (stride and padding as the two knobs on the window). Its exercises are in Python/Keras; the lab here does the same work in Rust with candle (accessed 2026-12-22).
- [candle](https://github.com/huggingface/candle) — Hugging Face — the Rust tensor library used in the lab; `Tensor::conv2d(kernel, padding, stride, dilation, groups)`, `Tensor::max_pool2d`, `candle_nn::conv2d` and `VarMap::all_vars` are its API, version 0.11.1 (accessed 2026-12-22).

## Next on this track
Next on AI / ML foundations: **Transfer learning and data augmentation** (rung 19 of 38, Intermediate) — taking a ConvNet somebody else trained on millions of images and bending it to your few thousand.
