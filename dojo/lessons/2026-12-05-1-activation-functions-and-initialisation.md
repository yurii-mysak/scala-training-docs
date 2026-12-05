---
id: 2026-12-05-1
date: 2026-12-05
day: 51
slot: core
track: ai-ml
domain: ai-ml
rung: ai-ml-15
level: I
title: Activation functions and initialisation
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-05T06:54:13Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: 'CS231n notes — Neural Networks Part 1: Setting up the Architecture'
  url: https://cs231n.github.io/neural-networks-1/
- title: 'CS231n notes — Neural Networks Part 2: Setting up the Data and the Loss'
  url: https://cs231n.github.io/neural-networks-2/
- title: He et al. — Delving Deep into Rectifiers (2015)
  url: https://arxiv.org/abs/1502.01852
---
# Activation functions and initialisation

> AI / ML foundations · Intermediate · ~25 min · rung 15 of 38 · needs: Tensors and autograd with candle: a training loop in Rust (ai-ml-14)

## Why this matters
You have a working training loop now, so the next failure you meet will not be a bug — it will be a net that trains to nowhere while every line of code is correct. Two settings decide that before the first gradient step: which non-linearity each layer applies, and how big the initial weights are. Get them wrong and a ten-layer net either hands the first layer a gradient of 1e-18 or blows its activations up to 2.6e10, both with a clean compile and a plausible-looking loss. This rung is the arithmetic behind those two numbers, and the normalisation layers that made deep nets stop being fragile.

## The idea
A deep network is a product. The forward pass multiplies the signal by a weight matrix and squashes it, layer after layer; backpropagation sends the gradient back the same way, multiplying by `W_l` transposed and by `f'(z_l)` at each step. Ten layers, ten factors: at a typical factor of 0.16 the gradient reaching layer 1 is `0.16^10 ≈ 1e-8` of what left the loss; at 11 it is `11^10 ≈ 2.6e10`. No optimiser fixes a number already multiplied away — hence this rung before optimisers.

### Saturation: where the derivative goes to zero

The sigmoid `σ(x) = 1/(1+e^-x)` squashes everything into the range 0 to 1, so its slope must flatten at both ends. CS231n is blunt about the consequence:

> "*Sigmoids saturate and kill gradients*. A very undesirable property of the sigmoid neuron is that when the neuron's activation saturates at either tail of 0 or 1, the gradient at these regions is almost zero."
> — Stanford CS231n, *Neural Networks Part 1*, "Commonly used activation functions", accessed 2026-12-05, https://cs231n.github.io/neural-networks-1/

![The sigmoid non-linearity squashes real numbers into the range 0 to 1, and both tails are flat](assets/2026-12-05-1-fig-1.jpeg)

*Figure 1: the sigmoid curve from the CS231n notes; the flat tails are the vanishing gradient. Source: Stanford CS231n, Andrej Karpathy, [https://cs231n.github.io/neural-networks-1/](https://cs231n.github.io/neural-networks-1/) (MIT).*

Step 1 of the lab measures those slopes with candle's autograd on the grid x = −6 … 6.

```rust
// excerpt from the lab program, step 1
let x = Var::from_tensor(&Tensor::new(grid.as_slice(), &dev)?)?;
let y = act(name, x.as_tensor())?;
let g = y.sum_all()?.backward()?;
println!("step1  {:<7} f'(x)  {}", name, fmt(&g.get(&x).unwrap().to_vec1::<f32>()?));
```

```text
step1  x                  -6.000 -5.000 -4.000 -3.000 -2.000 -1.000  0.000  1.000  2.000  3.000  4.000  5.000  6.000
step1  sigmoid f'(x)    0.002  0.007  0.018  0.045  0.105  0.197  0.250  0.197  0.105  0.045  0.018  0.007  0.002
step1  tanh    f'(x)    0.000  0.000  0.001  0.010  0.071  0.420  1.000  0.420  0.071  0.010  0.001  0.000  0.000
step1  relu    f'(x)    0.000  0.000  0.000  0.000  0.000  0.000  1.000  1.000  1.000  1.000  1.000  1.000  1.000
```

The sigmoid's *best* case is 0.25, at x = 0: even a perfectly centred sigmoid net loses three quarters of its gradient per layer, `0.25^10 = 1e-6` over ten. `tanh` is a rescaled sigmoid (`tanh(x) = 2σ(2x) − 1`), zero-centred with slope 1 at the origin — CS231n: "the *tanh non-linearity is always preferred to the sigmoid nonlinearity*" — but it saturates just as hard: 0.001 at x = ±4.

![Derivative curves for sigmoid, tanh, ReLU and GELU over x from minus six to six](assets/2026-12-05-1-chart-1.png)

*Figure 2: the four derivatives, from the step 1 output above. ReLU's is a step — 1 where the unit is active, 0 where it is not. GELU's dips negative near x = −1 (−0.083) because it is non-monotone. Generated with `python3 dojo/engine/chart.py dojo/lessons/assets/2026-12-05-1-chart-1.json`.*

ReLU, `max(0, x)`, fixes the positive half: its derivative is 1 however large the input, so nothing is shrunk in either direction. The price is the other half, where the derivative is exactly 0 — a unit pushed there by one large update stops learning for good: "as much as 40% of your network can be "dead" … if the learning rate is set too high" (CS231n, *Neural Networks Part 1*, "Commonly used activation functions"). **Leaky ReLU** gives the negative side a slope of about 0.01 so a dead unit can recover; **PReLU** learns that slope (He et al., 2015, §2.1). **GELU**, `x·Φ(x)` with Φ the Gaussian CDF (Hendrycks & Gimpel, 2016, arXiv:1606.08415), is the smooth version, and the Transformer default:

> `activation_function: str = "gelu_new"`
> — Hugging Face, *transformers/models/gpt2/configuration_gpt2.py*, accessed 2026-12-05, https://raw.githubusercontent.com/huggingface/transformers/main/src/transformers/models/gpt2/configuration_gpt2.py

### Symmetry: why zero initialisation is not a neutral choice

```rust
// excerpt from the lab program, step 2: every weight set to the same constant c
let w1 = Var::from_tensor(&Tensor::full(c, (3, 4), &dev)?)?;
let h = x.matmul(w1.as_tensor())?.tanh()?;
let loss = (&h.matmul(w2.as_tensor())? - &Tensor::new(&[[1f32]], &dev)?)?.sqr()?.sum_all()?;
let gw1 = loss.backward()?.get(&w1).unwrap().to_vec2::<f32>()?;
```

```text
step2  all weights = 0.00  hidden = [0.0, 0.0, 0.0, 0.0]  dL/dW1 row 0 = [0.0, 0.0, 0.0, 0.0]  all units equal = true
step2  all weights = 0.10  hidden = [0.5370496, 0.5370496, 0.5370496, 0.5370496]  dL/dW1 row 0 = [-0.11174335, -0.11174335, -0.11174335, -0.11174335]  all units equal = true
```

With all weights zero the first layer's gradient is zero too, so nothing moves. With all weights 0.1 the gradients are non-zero but *identical across the four hidden units*, which therefore stay identical forever: a 256-unit layer computing one feature. CS231n: "there is no source of asymmetry between neurons if their weights are initialized to be the same" (*Neural Networks Part 2*, "Weight Initialization").

### Scale: one line of variance algebra

For `z = Σᵢ wᵢxᵢ` over `n` independent, zero-mean inputs, `Var(z) = n · Var(w) · Var(x)`. CS231n derives that and concludes:

> "From this derivation we can see that if we want \\(s\\) to have the same variance as all of its inputs \\(x\\), then during initialization we should make sure that the variance of every weight \\(w\\) is \\(1/n\\)."
> — Stanford CS231n, *Neural Networks Part 2*, "Calibrating the variances with 1/sqrt(n)", accessed 2026-12-05, https://cs231n.github.io/neural-networks-2/

So the per-layer **gain** is `sqrt(n · Var(w)) = sqrt(n) · sd(w)`: for a 256-wide layer, `sd(w) = 0.01` gives 0.16 and `sd(w) = 1.0` gives 16 — the two numbers from the opening paragraph. Gain 1 forward wants `Var(w) = 1/n_in`, gain 1 backward wants `1/n_out`. **Xavier/Glorot** splits the difference with `Var(w) = 2/(n_in + n_out)` (Glorot & Bengio, 2010, §4.2 "Normalized initialization") — for 256 → 256, `sd = 1/16 = 0.0625`. **He/Kaiming** corrects for ReLU zeroing half the units and halving the variance: `½ · n · Var(w) = 1`, so `Var(w) = 2/n_in` (He et al., 2015, §2.2) and `sd = sqrt(2/256) = 0.0884`. CS231n reaches the same `2.0/n` and calls it the recommendation "in the specific case of neural networks with ReLU neurons" (*Neural Networks Part 2*, "Weight Initialization").

```mermaid
flowchart TD
  X["batch x, sd 1.0"] --> MM["z = x · W, gain = sqrt(fan_in) · sd(W)"]
  MM --> F["h = f(z)"]
  F --> G{"gain over the layer"}
  G -- "< 1 (sd 0.01)" --> C["activations collapse: 0.16^10 = 1e-8"]
  G -- "> 1 (sd 1.00)" --> S["tanh saturates / ReLU explodes to 1e10"]
  G -- "≈ 1 (Xavier, He)" --> K["sd stays O(1) for all 10 layers"]
  C --> B["backward multiplies the same factors: grad sd 1.4e-18"]
  S --> B2["backward overflows or oscillates"]
  K --> B3["grad sd 5e-5 at every layer: trainable"]
```

*Figure 3: one number — the per-layer gain, `sqrt(fan_in) · sd(W)` times the activation's own compression — decides which branch a ten-layer net takes; the labels are measured values. Source: the variance argument of CS231n, Neural Networks Part 2, "Calibrating the variances with 1/sqrt(n)", https://cs231n.github.io/neural-networks-2/, measured in steps 3–5 below.*

```rust
// excerpt from the lab program, step 4: same 10 base matrices, scaled three ways
let w = (b * scale)?;          // scale = 0.01, 1.0, or He = sqrt(2/256)
let z = h.matmul(&w)?;
h = z.relu()?;
out.push(sd(&h)?);             // sd = sqrt(mean(h^2) - mean(h)^2)
```

```text
step4  relu  gain init=0.01            L1     0.093  L2     0.111  L3     0.109  L4     0.110  L5     0.112  …
step4  relu  gain init=1.00            L1     9.290  L2    11.115  L3    10.866  L4    11.025  L5    11.159  …
step4  relu  gain init=he              L1     0.821  L2     0.982  L3     0.960  L4     0.975  L5     0.986  …
```

The measured gains are the formula: `0.01 × sqrt(256/2) = 0.113`, `1.0 × sqrt(256/2) = 11.3`, `sqrt(2/256) × sqrt(256/2) = 1.0`. The `sqrt(256/2)` rather than `sqrt(256)` is ReLU's halving — the whole difference between Xavier and He.

### Normalisation: the engineering fix

Both schemes set only the *initial* scale, and weights drift as training proceeds; normalisation layers enforce the scale at every step instead. **Batch normalisation** (Ioffe & Szegedy, 2015, arXiv:1502.03167) standardises each feature over the batch, between the linear layer and the non-linearity, with a learned scale and shift so the layer can undo it, and uses running averages at inference. CS231n's verdict:

> "In practice networks that use Batch Normalization are significantly more robust to bad initialization."
> — Stanford CS231n, *Neural Networks Part 2*, "Batch Normalization", accessed 2026-12-05, https://cs231n.github.io/neural-networks-2/

**Layer normalisation** (Ba, Kiros & Hinton, 2016, arXiv:1607.06450) standardises across the features of *one* example instead, so nothing couples the examples in a batch: batch size 1 is fine, so are variable-length sequences, and train and inference run the same maths. Hence the Transformer's choice — GPT-2's config carries `layer_norm_epsilon: float = 1e-5` and no batch norm at all (Hugging Face, *configuration_gpt2.py*, https://raw.githubusercontent.com/huggingface/transformers/main/src/transformers/models/gpt2/configuration_gpt2.py).

```mermaid
flowchart TD
  T["activation matrix: 512 examples × 256 features"] --> BN["BatchNorm: mean and variance down a COLUMN"]
  T --> LN["LayerNorm: mean and variance across a ROW"]
  BN --> BND["one statistic per feature, shared by the batch"]
  LN --> LND["one statistic per example, independent of the batch"]
  BND --> BNU["train uses batch stats, inference uses running averages"]
  LND --> LNU["same maths at train and inference, works at batch size 1"]
  BNU --> V["both make the init scale almost irrelevant: step 6 gives sd 0.628 per layer for init 0.01 and 1.00 alike"]
  LNU --> V
```

*Figure 4: the only real difference is which axis the statistics are taken over, and that is what makes layer normalisation usable for sequence models. Source: Ioffe & Szegedy, https://arxiv.org/abs/1502.03167, and Ba, Kiros & Hinton, https://arxiv.org/abs/1607.06450; measured in step 6 below.*

### Diagnosis: print three numbers per layer

When a net will not train, instrument both passes before touching hyper-parameters: per-layer activation sd (or a histogram), the fraction of saturated or dead units (`|h| > 0.99` for tanh, `h == 0` for ReLU), and per-layer gradient sd. Healthy looks flat across depth. The lab's sick tanh stack shows layer-1 gradients of 1.4e-18 against 5.4e-5 with Xavier — a factor of 4e13.

## Lab
**The question:** for a 10-layer, 256-wide MLP, which activation and initial weight scale keep the signal alive from layer 1 to layer 10 — and what exactly goes wrong with the other choices?

### Step 1 — scaffold

```bash
cargo new init_lab
cd init_lab
cargo add candle-core candle-nn
```

That resolves to `candle-core 0.11.1` and `candle-nn 0.11.1`. The first `cargo build --release` takes a couple of minutes.

### Step 2 — the program

Put this in `src/main.rs`. It uses one fixed batch of 512 inputs and ten fixed standard-normal 256×256 base matrices, then *scales* those same matrices for each experiment, so every comparison differs only in the init scale. The Gaussian source is a small hand-rolled LCG plus Box-Muller, so the numbers below are reproducible on your machine.

```rust
// file: main.rs
// deps: candle-core@0.11.1, candle-nn@0.11.1
use candle_core::{DType, Device, Result, Tensor, Var, D};

/// A deterministic Gaussian source, so this program prints the same numbers on every run.
struct Rng(u64);
impl Rng {
    fn next_u32(&mut self) -> u32 {
        self.0 = self
            .0
            .wrapping_mul(6364136223846793005)
            .wrapping_add(1442695040888963407);
        (self.0 >> 33) as u32
    }
    fn unit(&mut self) -> f32 {
        (self.next_u32() as f32 + 1.0) / 2147483650.0
    }
    /// Box-Muller: one standard normal sample.
    fn normal(&mut self) -> f32 {
        let (u1, u2) = (self.unit(), self.unit());
        (-2.0 * u1.ln()).sqrt() * (std::f32::consts::TAU * u2).cos()
    }
    fn randn(&mut self, rows: usize, cols: usize, dev: &Device) -> Result<Tensor> {
        let v: Vec<f32> = (0..rows * cols).map(|_| self.normal()).collect();
        Tensor::from_vec(v, (rows, cols), dev)
    }
}

/// Population standard deviation: sqrt(mean(x^2) - mean(x)^2).
fn sd(t: &Tensor) -> Result<f32> {
    let m = t.mean_all()?.to_scalar::<f32>()?;
    let m2 = t.sqr()?.mean_all()?.to_scalar::<f32>()?;
    Ok((m2 - m * m).max(0.0).sqrt())
}

/// Fraction of elements with |x| > bound (saturated units).
fn frac_above(t: &Tensor, bound: f64) -> Result<f32> {
    t.abs()?.gt(bound)?.to_dtype(DType::F32)?.mean_all()?.to_scalar::<f32>()
}

/// Fraction of elements that are exactly zero (dead ReLU outputs).
fn frac_zero(t: &Tensor) -> Result<f32> {
    t.eq(0f64)?.to_dtype(DType::F32)?.mean_all()?.to_scalar::<f32>()
}

/// (x - mean) / sqrt(var + eps) over the feature axis: layer normalisation without the affine part.
fn layer_norm(x: &Tensor) -> Result<Tensor> {
    let m = x.mean_keepdim(D::Minus1)?;
    let c = x.broadcast_sub(&m)?;
    let v = c.sqr()?.mean_keepdim(D::Minus1)?;
    c.broadcast_div(&(v + 1e-5)?.sqrt()?)
}

fn act(name: &str, x: &Tensor) -> Result<Tensor> {
    match name {
        "sigmoid" => candle_nn::ops::sigmoid(x),
        "tanh" => x.tanh(),
        "relu" => x.relu(),
        "gelu" => x.gelu(),
        _ => unreachable!(),
    }
}

/// Push the batch through `base.len()` layers whose weights are `scale * base[l]`,
/// and report the activation standard deviation after every layer.
fn forward_stack(
    x: &Tensor,
    base: &[Tensor],
    name: &str,
    scale: f64,
    norm: bool,
) -> Result<Vec<f32>> {
    let mut h = x.clone();
    let mut out = Vec::new();
    for b in base {
        let w = (b * scale)?;
        let mut z = h.matmul(&w)?;
        if norm {
            z = layer_norm(&z)?;
        }
        h = act(name, &z)?;
        out.push(sd(&h)?);
    }
    Ok(out)
}

/// Layer-to-layer gain: sd of layer l divided by sd of layer l-1 (layer 0 = the input batch).
fn gains(v: &[f32], input_sd: f32) -> Vec<f32> {
    let mut prev = input_sd;
    v.iter()
        .map(|s| {
            let g = s / prev;
            prev = *s;
            g
        })
        .collect()
}

fn gain_row(label: &str, v: &[f32]) -> String {
    let cells: Vec<String> = v
        .iter()
        .enumerate()
        .map(|(i, s)| format!("L{:<2}{:>9.3}", i + 1, s))
        .collect();
    format!("{label}  {}", cells.join("  "))
}

fn row(label: &str, v: &[f32]) -> String {
    let cells: Vec<String> = v
        .iter()
        .enumerate()
        .map(|(i, s)| format!("L{:<2}{:>10.3e}", i + 1, s))
        .collect();
    format!("{label}  {}", cells.join("  "))
}

fn main() -> Result<()> {
    let dev = Device::Cpu;
    let mut rng = Rng(20261205);
    let (width, depth, batch) = (256usize, 10usize, 512usize);

    // ---- Step 1: the four activations and their derivatives, straight from autograd ----
    let grid: Vec<f32> = (-6..=6).map(|i| i as f32).collect();
    let fmt = |v: &[f32]| v.iter().map(|x| format!("{:>7.3}", x)).collect::<Vec<_>>().join("");
    println!("step1  x                 {}", fmt(&grid));
    for name in ["sigmoid", "tanh", "relu", "gelu"] {
        let x = Var::from_tensor(&Tensor::new(grid.as_slice(), &dev)?)?;
        let y = act(name, x.as_tensor())?;
        let g = y.sum_all()?.backward()?;
        println!("step1  {:<7} f(x)   {}", name, fmt(&y.to_vec1::<f32>()?));
        println!("step1  {:<7} f'(x)  {}", name, fmt(&g.get(&x).unwrap().to_vec1::<f32>()?));
    }

    // ---- Step 2: why identical weights cannot learn ----
    for c in [0.0f32, 0.1f32] {
        let x = Tensor::new(&[[1f32, 2f32, 3f32]], &dev)?; // one row, three features
        let w1 = Var::from_tensor(&Tensor::full(c, (3, 4), &dev)?)?; // four identical units
        let w2 = Var::from_tensor(&Tensor::full(c, (4, 1), &dev)?)?;
        let h = x.matmul(w1.as_tensor())?.tanh()?;
        let pred = h.matmul(w2.as_tensor())?;
        let loss = (&pred - &Tensor::new(&[[1f32]], &dev)?)?.sqr()?.sum_all()?;
        let g = loss.backward()?;
        let gw1 = g.get(&w1).unwrap().to_vec2::<f32>()?;
        println!(
            "step2  all weights = {:.2}  hidden = {:?}  dL/dW1 row 0 = {:?}  all units equal = {}",
            c,
            h.to_vec2::<f32>()?[0],
            gw1[0],
            gw1[0].windows(2).all(|p| (p[0] - p[1]).abs() < 1e-9)
        );
    }

    // ---- The shared setup: one batch, ten standard-normal weight matrices ----
    let x = rng.randn(batch, width, &dev)?;
    let base: Vec<Tensor> = (0..depth).map(|_| rng.randn(width, width, &dev).unwrap()).collect();
    let xavier = (2.0f64 / (width + width) as f64).sqrt();
    let he = (2.0f64 / width as f64).sqrt();
    println!("setup  batch {:?}  input sd = {:.4}  base matrix sd = {:.4}", x.shape().dims(), sd(&x)?, sd(&base[0])?);
    println!("setup  xavier = sqrt(2/(256+256)) = {:.6}   he = sqrt(2/256) = {:.6}", xavier, he);

    // ---- Step 3: tanh at three initialisation scales ----
    let x_sd = sd(&x)?;
    for (tag, s) in [("0.01  ", 0.01f64), ("1.00  ", 1.0), ("xavier", xavier)] {
        let v = forward_stack(&x, &base, "tanh", s, false)?;
        println!("{}", row(&format!("step3  tanh  init={} (sd {:.4})", tag, s), &v));
        println!("{}", gain_row(&format!("step3  tanh  gain init={}        ", tag), &gains(&v, x_sd)));
    }
    for (tag, s) in [("1.00  ", 1.0f64), ("xavier", xavier)] {
        let h = x.matmul(&(&base[0] * s)?)?.tanh()?;
        println!("step3  tanh  init={}  layer 1: |h| > 0.99 for {:>5.1}% of units", tag, 100.0 * frac_above(&h, 0.99)?);
    }

    // ---- Step 4: ReLU at three initialisation scales ----
    for (tag, s) in [("0.01  ", 0.01f64), ("1.00  ", 1.0), ("he    ", he)] {
        let v = forward_stack(&x, &base, "relu", s, false)?;
        println!("{}", row(&format!("step4  relu  init={} (sd {:.4})", tag, s), &v));
        println!("{}", gain_row(&format!("step4  relu  gain init={}        ", tag), &gains(&v, x_sd)));
    }
    {
        let h = x.matmul(&(&base[0] * he)?)?.relu()?;
        println!("step4  relu  init=he      layer 1: exactly 0 for {:>5.1}% of units", 100.0 * frac_zero(&h)?);
    }

    // ---- Step 5: the backward pass through the same tanh stacks ----
    for (tag, s) in [("0.01  ", 0.01f64), ("xavier", xavier)] {
        let ws: Vec<Var> = base.iter().map(|b| Var::from_tensor(&(b * s).unwrap()).unwrap()).collect();
        let mut h = x.clone();
        for w in &ws {
            h = h.matmul(w.as_tensor())?.tanh()?;
        }
        let loss = h.sqr()?.mean_all()?;
        let g = loss.backward()?;
        let mut sds = Vec::new();
        for w in &ws {
            sds.push(sd(g.get(w).unwrap())?);
        }
        println!("{}", row(&format!("step5  grad  init={} (sd {:.4})", tag, s), &sds));
    }

    // ---- Step 6: layer normalisation rescues both bad initialisations ----
    for (tag, s) in [("0.01  ", 0.01f64), ("1.00  ", 1.0)] {
        let v = forward_stack(&x, &base, "tanh", s, true)?;
        println!("{}", row(&format!("step6  tanh+LN init={} (sd {:.4})", tag, s), &v));
    }
    Ok(())
}
```

### Step 3 — run it

```bash
cargo run --release
```

```text
step1  x                  -6.000 -5.000 -4.000 -3.000 -2.000 -1.000  0.000  1.000  2.000  3.000  4.000  5.000  6.000
step1  sigmoid f(x)     0.002  0.007  0.018  0.047  0.119  0.269  0.500  0.731  0.881  0.953  0.982  0.993  0.998
step1  sigmoid f'(x)    0.002  0.007  0.018  0.045  0.105  0.197  0.250  0.197  0.105  0.045  0.018  0.007  0.002
step1  tanh    f(x)    -1.000 -1.000 -0.999 -0.995 -0.964 -0.762  0.000  0.762  0.964  0.995  0.999  1.000  1.000
step1  tanh    f'(x)    0.000  0.000  0.001  0.010  0.071  0.420  1.000  0.420  0.071  0.010  0.001  0.000  0.000
step1  relu    f(x)     0.000  0.000  0.000  0.000  0.000  0.000  0.000  1.000  2.000  3.000  4.000  5.000  6.000
step1  relu    f'(x)    0.000  0.000  0.000  0.000  0.000  0.000  1.000  1.000  1.000  1.000  1.000  1.000  1.000
step1  gelu    f(x)    -0.000 -0.000 -0.000 -0.004 -0.045 -0.159  0.000  0.841  1.955  2.996  4.000  5.000  6.000
step1  gelu    f'(x)    0.000 -0.000 -0.000 -0.012 -0.086 -0.083  0.500  1.083  1.086  1.012  1.000  1.000  1.000
step2  all weights = 0.00  hidden = [0.0, 0.0, 0.0, 0.0]  dL/dW1 row 0 = [0.0, 0.0, 0.0, 0.0]  all units equal = true
step2  all weights = 0.10  hidden = [0.5370496, 0.5370496, 0.5370496, 0.5370496]  dL/dW1 row 0 = [-0.11174335, -0.11174335, -0.11174335, -0.11174335]  all units equal = true
setup  batch [512, 256]  input sd = 0.9964  base matrix sd = 0.9961
setup  xavier = sqrt(2/(256+256)) = 0.062500   he = sqrt(2/256) = 0.088388
step3  tanh  init=0.01   (sd 0.0100)  L1   1.547e-1  L2   2.483e-2  L3   3.962e-3  L4   6.400e-4  L5   1.030e-4  L6   1.653e-5  L7   2.630e-6  L8   4.212e-7  L9   6.782e-8  L10  1.083e-8
step3  tanh  gain init=0.01            L1     0.155  L2     0.160  L3     0.160  L4     0.162  L5     0.161  L6     0.160  L7     0.159  L8     0.160  L9     0.161  L10    0.160
step3  tanh  init=1.00   (sd 1.0000)  L1   9.746e-1  L2   9.744e-1  L3   9.742e-1  L4   9.744e-1  L5   9.745e-1  L6   9.743e-1  L7   9.743e-1  L8   9.738e-1  L9   9.741e-1  L10  9.739e-1
step3  tanh  gain init=1.00            L1     0.978  L2     1.000  L3     1.000  L4     1.000  L5     1.000  L6     1.000  L7     1.000  L8     0.999  L9     1.000  L10    1.000
step3  tanh  init=xavier (sd 0.0625)  L1   6.248e-1  L2   4.853e-1  L3   4.064e-1  L4   3.591e-1  L5   3.242e-1  L6   2.971e-1  L7   2.734e-1  L8   2.560e-1  L9   2.425e-1  L10  2.299e-1
step3  tanh  gain init=xavier          L1     0.627  L2     0.777  L3     0.837  L4     0.883  L5     0.903  L6     0.916  L7     0.920  L8     0.936  L9     0.948  L10    0.948
step3  tanh  init=1.00    layer 1: |h| > 0.99 for  86.7% of units
step3  tanh  init=xavier  layer 1: |h| > 0.99 for   0.8% of units
step4  relu  init=0.01   (sd 0.0100)  L1   9.256e-2  L2   1.029e-2  L3   1.118e-3  L4   1.233e-4  L5   1.375e-5  L6   1.557e-6  L7   1.638e-7  L8   1.832e-8  L9   2.112e-9  L10 2.557e-10
step4  relu  gain init=0.01            L1     0.093  L2     0.111  L3     0.109  L4     0.110  L5     0.112  L6     0.113  L7     0.105  L8     0.112  L9     0.115  L10    0.121
step4  relu  init=1.00   (sd 1.0000)  L1    9.256e0  L2    1.029e2  L3    1.118e3  L4    1.233e4  L5    1.375e5  L6    1.557e6  L7    1.638e7  L8    1.832e8  L9    2.112e9  L10  2.557e10
step4  relu  gain init=1.00            L1     9.290  L2    11.115  L3    10.866  L4    11.025  L5    11.159  L6    11.322  L7    10.518  L8    11.184  L9    11.529  L10   12.107
step4  relu  init=he     (sd 0.0884)  L1   8.181e-1  L2   8.038e-1  L3   7.720e-1  L4   7.523e-1  L5   7.420e-1  L6   7.425e-1  L7   6.903e-1  L8   6.824e-1  L9   6.954e-1  L10  7.442e-1
step4  relu  gain init=he              L1     0.821  L2     0.982  L3     0.960  L4     0.975  L5     0.986  L6     1.001  L7     0.930  L8     0.989  L9     1.019  L10    1.070
step4  relu  init=he      layer 1: exactly 0 for  49.9% of units
step5  grad  init=0.01   (sd 0.0100)  L1  1.399e-18  L2  1.686e-18  L3  1.930e-18  L4  2.018e-18  L5  2.050e-18  L6  1.993e-18  L7  1.948e-18  L8  1.821e-18  L9  1.590e-18  L10 1.178e-18
step5  grad  init=xavier (sd 0.0625)  L1   5.372e-5  L2   6.455e-5  L3   7.767e-5  L4   8.644e-5  L5   9.435e-5  L6   9.786e-5  L7   1.022e-4  L8   1.018e-4  L9   9.411e-5  L10  7.358e-5
step6  tanh+LN init=0.01   (sd 0.0100)  L1   6.287e-1  L2   6.284e-1  L3   6.282e-1  L4   6.288e-1  L5   6.275e-1  L6   6.284e-1  L7   6.281e-1  L8   6.278e-1  L9   6.279e-1  L10  6.278e-1
step6  tanh+LN init=1.00   (sd 1.0000)  L1   6.287e-1  L2   6.286e-1  L3   6.283e-1  L4   6.290e-1  L5   6.276e-1  L6   6.286e-1  L7   6.283e-1  L8   6.280e-1  L9   6.281e-1  L10  6.280e-1
```

### Reading the output

Every `L1 … L10` number is the **standard deviation of the activations of that layer**, over all 512 × 256 values, and every `gain` number is that sd divided by the previous layer's. The direction that is good is *flat*: an sd that stays near 1 and a gain that stays near 1.0 mean the signal is neither dying nor exploding.

**Step 3 — tanh.**

| init sd | L1 | L5 | L10 | gain | what it is |
|---|---|---|---|---|---|
| 0.01 | 1.55e-1 | 1.03e-4 | 1.08e-8 | 0.160 | collapse |
| 1.00 | 9.75e-1 | 9.75e-1 | 9.74e-1 | 1.000 | saturation, 86.7% of units at \|h\| > 0.99 |
| 0.0625 (Xavier) | 6.25e-1 | 3.24e-1 | 2.30e-1 | 0.63 → 0.95 | usable signal, 0.8% saturated |

The arithmetic for the first row: a 256-input layer with weight sd 0.01 produces pre-activations with sd `sqrt(256) × 0.01 × 0.9964 = 0.159`; tanh is almost linear that close to zero, so the activation sd is 0.1547, and the measured gain is `0.1547 / 0.9964 = 0.155`. Repeat ten times: `0.16^10 ≈ 1.1e-8`, which is the L10 column, 1.083e-8. The second row is the opposite failure, and the flat 1.000 gain is misleading: the sd is constant only because almost every unit is pinned at ±1, where the derivative is 0.000 (step 1). **Verdict: init sd 0.01 and 1.00 both destroy a 10-layer tanh net — one by collapse, one by saturation; Xavier (1/16) is the only setting that leaves a spread of values to learn from.**

**Step 4 — ReLU.** Same ten base matrices, so the rows are directly comparable.

| init sd | L1 | L10 | gain | layer-1 zeros |
|---|---|---|---|---|
| 0.01 | 9.26e-2 | 2.56e-10 | 0.11 | — |
| 1.00 | 9.26e0 | 2.56e10 | 11.1 | — |
| 0.0884 (He) | 8.18e-1 | 7.44e-1 | ~0.98 | 49.9% |

ReLU zeroes half of its inputs, so the per-layer gain is `sqrt(fan_in / 2) × sd(W) = 11.31 × sd(W)`: 0.113 at sd 0.01, 11.3 at sd 1.00 and `11.31 × 0.0884 = 1.00` at He — matching 0.11, 11.1 and 0.98 in the output. Twenty orders of magnitude separate the two bad runs at layer 10, from 2.56e-10 to 2.56e10, and the 49.9% zeros in the He column is not a bug: it is the half of the units ReLU is *supposed* to switch off on any given batch (a *dead* unit is one that is off for every batch). **Verdict: for ReLU the correct scale is He's `sqrt(2/fan_in)`; Xavier's `1/16` would give a gain of 0.71 per layer and lose 97% of the signal over ten layers.**

![Per-layer gain for ReLU at three initialisation scales, log scale](assets/2026-12-05-1-chart-3.png)

*Figure 5: the step 4 gain rows. The dotted line at 1.0 is "variance preserved"; He sits on it, and the other two are off by roughly a factor of 10 per layer in each direction. Generated from the lab output with `python3 dojo/engine/chart.py dojo/lessons/assets/2026-12-05-1-chart-3.json`.*

**Step 5 — the backward pass.** The same tanh stacks, now with `loss = mean(h²)` and `backward()`, printing the sd of each weight matrix's gradient. With init 0.01 every layer gets a gradient of ~1.4e-18; with Xavier, ~5e-5 to 1e-4, and flat across depth. **Verdict: the forward collapse is also the backward collapse — a gap of nearly 4e13 in gradient magnitude that no learning rate fixes, because raising the rate that far would destroy the layers that are fine.**

![Activation standard deviation per layer for tanh at three initialisation scales, log scale](assets/2026-12-05-1-chart-2.png)

*Figure 6: the step 3 activation sds. The straight line on a log axis is the signature of a geometric per-layer factor — the one quantity initialisation controls. Generated from the lab output with `python3 dojo/engine/chart.py dojo/lessons/assets/2026-12-05-1-chart-2.json`.*

**Step 6 — layer normalisation.** With `(x − mean)/sqrt(var + 1e-5)` applied over the feature axis after every matmul, init sd 0.01 and init sd 1.00 produce *identical* per-layer sds of 0.628 — the sd of `tanh` applied to a standardised input. **Verdict: normalisation removes the cliff; the net that was hopeless at init 0.01 now propagates exactly as well as the well-initialised one.**

### Cause → consequence

1. **Cause:** each layer multiplies the signal by a gain of `sqrt(fan_in) · sd(W)`, times whatever the activation does to it.
2. **Mechanism:** a network of depth L applies that gain L times, so the end-to-end factor is `gain^L` — geometric, in both the forward and the backward direction.
3. **Consequence:** at gain 0.16 a 10-layer net delivers 1e-8 of its signal and 1e-18-scale gradients; at gain 11 it delivers 1e10 and overflows; only gain ≈ 1 (Xavier for tanh, He for ReLU) trains.
4. **In practice:** when a deep model will not learn, print per-layer activation sd, saturated/dead fraction and gradient sd *before* touching the learning rate — and if those three are not flat, fix the init or add normalisation, because the optimiser cannot.

## Self-check
1. A 512-wide ReLU layer is initialised with `sd(W) = 0.02`. What is its per-layer gain, and what does the activation sd look like after 8 such layers? <details><summary>Answer</summary>The gain is `sqrt(fan_in / 2) · sd(W) = sqrt(256) × 0.02 = 0.32`. Over 8 layers that is `0.32^8 ≈ 1.1e-4`, so the signal is gone — and so are the gradients. He would ask for `sqrt(2/512) = 0.0625`, three times larger.</details>
2. Your tanh net has a flat per-layer activation sd of 0.99 at every depth. Why is that not good news? <details><summary>Answer</summary>Because tanh only reaches ±1 when it is saturated. A flat sd near 1 means most units sit in the tails, where the derivative measured in step 1 is 0.000–0.001, so the backward pass dies even though the forward statistics look stable. Check the saturated fraction (`|h| > 0.99`), not just the sd: 86.7% in the lab's init-1.00 run against 0.8% with Xavier.</details>
3. Why do Transformers use layer normalisation rather than batch normalisation? <details><summary>Answer</summary>Batch normalisation computes its mean and variance per feature *across the batch*, so every example's output depends on the others in the batch, it needs running averages to behave differently at inference, and it degrades with small or variable-length batches. Layer normalisation normalises across the features of a single example: no coupling between examples, same maths at train and inference, works at batch size 1 and with sequences of different lengths (Ba, Kiros & Hinton, 2016).</details>

## Sources
- [CS231n notes — Neural Networks Part 1: Setting up the Architecture](https://cs231n.github.io/neural-networks-1/) — Stanford CS231n (Andrej Karpathy); section "Commonly used activation functions" supplied the quoted passages on sigmoid saturation, the tanh preference and the 40% dead-ReLU figure, and Figure 1's sigmoid plot (repo [cs231n/cs231n.github.io](https://github.com/cs231n/cs231n.github.io), MIT licence); accessed 2026-12-05.
- [CS231n notes — Neural Networks Part 2: Setting up the Data and the Loss](https://cs231n.github.io/neural-networks-2/) — Stanford CS231n; sections "Weight Initialization" and "Batch Normalization" supplied the symmetry argument against all-zero init, the `Var(w) = 1/n` derivation quoted above, the `2.0/n` recommendation for ReLU and the batch-norm robustness claim; accessed 2026-12-05.
- [He et al. — Delving Deep into Rectifiers (2015)](https://arxiv.org/abs/1502.01852) — §2.2 is the source of the `Var(w) = 2/n_in` condition for rectifier networks used throughout this lesson, §2.1 of PReLU; cited by locator: arxiv.org is outside this environment's network allowlist, so the paper text was not re-fetched today and is not quoted.
- [Glorot & Bengio — Understanding the difficulty of training deep feedforward neural networks (2010)](https://proceedings.mlr.press/v9/glorot10a.html) — §4.2 "Normalized initialization" is the origin of `Var(w) = 2/(n_in + n_out)`, the 1/16 used in the lab; cited by locator, not fetched today.
- [Ioffe & Szegedy — Batch Normalization (2015)](https://arxiv.org/abs/1502.03167) — the batch-normalisation layer described in "Normalisation: the engineering fix"; cited by locator, not fetched today.
- [Ba, Kiros & Hinton — Layer Normalization (2016)](https://arxiv.org/abs/1607.06450) — the per-example normalisation used by Transformers and by step 6 of the lab; cited by locator, not fetched today.
- [Hendrycks & Gimpel — Gaussian Error Linear Units (2016)](https://arxiv.org/abs/1606.08415) — the definition `x·Φ(x)` of GELU whose derivative step 1 prints; cited by locator, not fetched today.
- [Hugging Face transformers — configuration_gpt2.py](https://raw.githubusercontent.com/huggingface/transformers/main/src/transformers/models/gpt2/configuration_gpt2.py) — the quoted `activation_function: str = "gelu_new"` and `layer_norm_epsilon: float = 1e-5` defaults, evidence that a shipping Transformer uses GELU plus layer norm; accessed 2026-12-05.
- [candle-core / candle-nn 0.11.1](https://github.com/huggingface/candle) — the tensor and autograd API the lab is written against (`Var`, `backward`, `mean_keepdim`, `broadcast_div`); accessed 2026-12-05.

## Next on this track
Next on AI / ML foundations: **Optimisers: SGD, momentum, Adam** (rung 16 of 38, Intermediate).
