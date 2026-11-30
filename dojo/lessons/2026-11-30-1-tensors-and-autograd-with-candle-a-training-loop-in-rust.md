---
id: 2026-11-30-1
date: 2026-11-30
day: 46
slot: core
track: ai-ml
domain: ai-ml
rung: ai-ml-14
level: B
title: 'Tensors and autograd with candle: a training loop in Rust'
est_min: 30
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-11-30T06:54:37Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Hugging Face candle — minimalist ML framework for Rust
  url: https://github.com/huggingface/candle
- title: candle-core API documentation (docs.rs)
  url: https://docs.rs/candle-core
- title: PyTorch Tutorials — Learn the Basics
  url: https://pytorch.org/tutorials/beginner/basics/intro.html
- title: StatQuest — Introduction to Coding Neural Networks with PyTorch
  url: https://statquest.org/video-index/
---
# Tensors and autograd with candle: a training loop in Rust

> AI / ML foundations · Beginner · ~30 min · rung 14 of 38 · needs: Backpropagation step by step (ai-ml-13)

## Why this matters
Every lab from here on needs a real tensor library, and in Rust that is Hugging Face's `candle`: the same four-step loop you hand-derived on rung 13, at industrial strength and on a GPU when you want one. Writing that loop yourself — forward, loss, backward, step — is what makes every model you read later legible, because you already know which line each framework call replaces. And `candle` keeps the mechanism visible in a way PyTorch does not: no hidden gradient accumulation, no implicit broadcasting, no silent dtype promotion, every operation a `Result` you have to handle.

## The idea
`candle` is Hugging Face's tensor library for Rust, published as a workspace of crates rather than one monolith.

> "Candle is a minimalist ML framework for Rust with a focus on performance (including GPU support) and ease of use."
> — Hugging Face, *candle README*, accessed 2026-11-30, https://github.com/huggingface/candle

The README's "Structure" section lists `candle-core` as "Core ops, devices, and `Tensor` struct definition" and `candle-nn` as "Tools to build real models", with `candle-transformers` and `candle-datasets` beside them (Hugging Face, *candle README*, "Structure", https://github.com/huggingface/candle). You need the first two: `cargo add candle-core candle-nn`, which resolves to 0.11.1.

### A tensor is a shape, a dtype and a device

Three properties define a tensor. **Shape** is the tuple of dimensions — `(2, 3)` is two rows of three. **Dtype** is the element type, `DType::F32` here, and `candle` never promotes it for you: adding an `F32` tensor to an `F64` one is an error, not a widening. **Device** says where the buffer lives; the `Device` enum in `candle-core` 0.11.1 has exactly three variants, documented in one line as "Cpu, Cuda, or Metal". Moving to a GPU is a one-line change — the README's own diff is `- let device = Device::Cpu;` / `+ let device = Device::new_cuda(0)?;` ("Get started", https://github.com/huggingface/candle) — and `Device::new_metal(0)?` is the Apple-silicon equivalent your Mac would use.

Broadcasting is **explicit**. PyTorch silently stretches a `(3,)` vector across a `(2, 3)` matrix; `candle` makes you say so with `broadcast_add` (and `broadcast_mul`, `broadcast_sub`, `broadcast_matmul`). The plain `add` requires matching shapes and returns `Err` otherwise — and *every* operation returns `candle_core::Result`, so shape and dtype mistakes surface as values you must handle, not as panics deep in a kernel.

```rust
// excerpt from the lab program, step 1
let a = Tensor::randn(0f32, 1f32, (2, 3), &dev)?;
let bias = Tensor::new(&[1f32, 2f32, 3f32], &dev)?;
let sum = a.broadcast_add(&bias)?;
println!("step1  a row0={:?}", a.get(0)?.to_vec1::<f32>()?);
println!("step1  broadcast_add row0={:?}", sum.get(0)?.to_vec1::<f32>()?);
println!("step1  a.add(&bias) is Err = {}", a.add(&bias).is_err());
```

```text
step1  a row0=[0.20602314, -1.4286498, -0.010649213]
step1  broadcast_add row0=[1.2060231, 0.5713502, 2.9893508]
step1  a.add(&bias) is Err = true
```

The three bias values landed on the three columns — `0.2060 + 1 = 1.2060`, `-1.4286 + 2 = 0.5714`, `-0.0106 + 3 = 2.9894` — and the same operation spelled `add` instead of `broadcast_add` came back as an `Err`. That is the whole philosophy in two lines: the stretch happens only where you asked for it.

### Autograd: a Var is a trainable tensor

A `Tensor` is just data. A **`Var`** — `pub struct Var(Tensor)` in `candle-core`'s `variable.rs` — is a tensor marked as trainable: it tracks the operations applied to it, and it is the only thing an optimiser will update. You build one with `Var::from_tensor(&t)?` and read it back with `var.as_tensor()`.

Calling `loss.backward()?` walks that graph backwards and hands you a **`GradStore`**, which is literally `GradStore(HashMap<TensorId, Tensor>)`, read with `grads.get(&var) -> Option<&Tensor>`. The important part is that it is a *fresh* map, returned by value: gradients do not accumulate into the parameters between iterations, so there is no `zero_grad` to forget. PyTorch's "Learn the Basics" tutorial has to spell out the step you do not need here:

> "Call optimizer.zero_grad() to reset the gradients of model parameters."
> — PyTorch, *Learn the Basics: Optimizing Model Parameters*, accessed 2026-11-30, https://docs.pytorch.org/tutorials/beginner/basics/optimization_tutorial.html

Rung 13's hand-computed case makes a good oracle. With `w = 2`, `b = 1`, input `x = 3` and target `10`, the loss is `L = (w·x + b − 10)²`, so `dL/dw = 2(w·x + b − 10)·x` and `dL/db = 2(w·x + b − 10)`.

```rust
// excerpt from the lab program, step 2
let w = Var::from_tensor(&Tensor::new(&[2f32], &dev)?)?;
let b = Var::from_tensor(&Tensor::new(&[1f32], &dev)?)?;
let x = Tensor::new(&[3f32], &dev)?;
let target = Tensor::new(&[10f32], &dev)?;
let pred = ((w.as_tensor() * &x)? + b.as_tensor())?;
let l = (&pred - &target)?.sqr()?.sum_all()?;
let grads = l.backward()?;
println!("step2  dL/dw={:?}", grads.get(&w).unwrap().to_vec1::<f32>()?);
```

```text
step2  pred=7 loss=9
step2  dL/dw=[-18.0] dL/db=[-6.0]
step2  dL/dx=[-12.0] (the input is in the graph too, but it is not a Var)
step2  second backward dL/dw=[-18.0] (fresh store, not accumulated)
```

`pred = 2·3 + 1 = 7`, the residual is `7 − 10 = −3`, so `L = 9`, `dL/dw = 2·(−3)·3 = −18` and `dL/db = 2·(−3) = −6` — the numbers you derived by hand. Two details: the `GradStore` also holds `dL/dx = −12` for the *input*, which is in the graph but is not a `Var`, so no optimiser touches it; and a second `backward()` returns `−18` again, not `−36` — no-accumulation made visible.

### Named parameters, and layers behind one trait

Real models have dozens of tensors, so `candle-nn` names them. A **`VarMap`** is the `HashMap<String, Var>` that owns them; a **`VarBuilder`** is a cursor into that map carrying a dtype and a device, and `vb.pp("fit")` ("push prefix") scopes the names below it. `candle_nn::linear(2, 1, vb.pp("fit"))?` therefore creates `fit.weight` of shape `(1, 2)` and `fit.bias` of shape `(1,)`, initialised for you. Layers implement the `Module` trait, whose single method is `forward(&self, xs: &Tensor) -> Result<Tensor>`; `seq()` chains them and `Activation::Relu` is itself a `Module`, so a 2-8-1 network is `seq().add(linear(2, 8, …)?).add(Activation::Relu).add(linear(8, 1, …)?)`.

There is no `DataLoader` here, so batching is yours: shuffle a `Vec<u32>` of row indices, wrap a slice in a `Tensor` (indices must be `DType::U32`), and `index_select(&idx, 0)`.

```rust
// excerpt from the lab program, step 3
let varmap = VarMap::new();
let vb = VarBuilder::from_varmap(&varmap, DType::F32, &dev);
let fit = linear(2, 1, vb.pp("fit"))?;
let idx = Tensor::from_slice(&order[0..batch], batch, &dev)?;
let xb = xs.index_select(&idx, 0)?;
println!("step3  VarMap parameters: {:?}", names);
println!("step3  batch idx dtype={:?} xb dims={:?}", idx.dtype(), xb.shape().dims());
```

```text
step3  VarMap parameters: ["fit.bias", "fit.weight"]
step3  batch idx dtype=U32 xb dims=[50, 2]
```

Those two names, produced by `vb.pp("fit")`, are the handles you later read the fitted coefficients from. The batch is 50 of 200 rows, gathered by a `U32` index tensor — the job `torch.utils.data.DataLoader` does in the tutorial.

### The step, and the pass that must not call backward

```mermaid
flowchart TD
  SH["shuffle row indices into a U32 Tensor"] --> SEL["index_select gathers batch X, y"]
  SEL --> FW["pred = model.forward on X"]
  FW --> LS["loss = candle_nn::loss::mse of pred, y"]
  LS --> BW["loss.backward returns a fresh GradStore"]
  BW --> OP["optimiser.step overwrites the Vars in the VarMap"]
  OP --> Q{"batches left?"}
  Q -- yes --> SEL
  Q -- no --> EV["eval pass: forward and mse only, no backward, no step"]
```

*Figure 1: one epoch of the lab's loop. Each batch runs forward, loss, backward, step; the `GradStore` is created and dropped inside the iteration, so nothing carries over. The evaluation pass on the right-hand branch reuses the same `forward` and the same `mse`, and simply never calls `backward`. Source: drawn from the lab program of this lesson and candle-nn 0.11.1's `optim::Optimizer`, https://github.com/huggingface/candle*

The optimiser is the last piece. `candle_nn::optim::SGD::new(varmap.all_vars(), 0.1)?` takes every `Var` in the map and a learning rate; its `step(&grads)` is four lines of source — for each var, `var.set(&var.sub(&(grad * lr)?)?)?` — which is the update rule from rung 07 with no magic in it. `AdamW` implements the same `Optimizer` trait with a `ParamsAdamW` config whose defaults in 0.11.1 are `lr: 0.001, beta1: 0.9, beta2: 0.999, eps: 1e-8, weight_decay: 0.01`. And `backward_step(&loss)` is a default method on the trait that does both halves: `let grads = loss.backward()?; self.step(&grads)`.

```mermaid
flowchart LR
  subgraph PT["PyTorch: three steps per batch"]
    direction TB
    P1["optimizer.zero_grad resets stale grads"] --> P2["loss.backward computes grads"]
    P2 --> P3["optimizer.step applies them"]
  end
  subgraph CA["candle: two steps per batch"]
    direction TB
    C1["loss.backward returns a new GradStore"] --> C2["optimiser.step consumes it"]
  end
  P1 -. "nothing to reset" .-> C1
```

*Figure 2: the optimisation loop of PyTorch's tutorial beside candle's. The tutorial's first step exists because `.grad` buffers persist on the parameters; candle returns a fresh `GradStore` by value instead, so that step has nothing to reset. Adapted from PyTorch Tutorials, "Learn the Basics: Optimizing Model Parameters", https://docs.pytorch.org/tutorials/beginner/basics/optimization_tutorial.html*

**The trade-off.** Explicitness costs keystrokes and buys you `Result`-time errors. In PyTorch a forgotten `zero_grad` quietly trains on summed gradients and the loss curve merely looks bad; an unintended broadcast silently produces a `(32, 32)` loss instead of a scalar. In `candle` the first bug cannot be written and the second is an `Err` at the call site. The price: `?` everywhere, manual shape fixes, no `DataLoader`, no `nn.Module` ecosystem, far fewer tutorials. So read the concepts in PyTorch's "Learn the Basics" — "Tensors", "Datasets & DataLoaders", "Build the Neural Network", "Automatic Differentiation with torch.autograd", "Optimizing Model Parameters", each mapping almost line for line onto the calls above — and run the code here.

## Lab
The lab answers one question: does `candle`'s autograd reproduce the gradients you computed by hand on rung 13, and does a loop you write yourself recover the coefficients of a known linear model and then solve a problem a linear model cannot?

### Step 1 — scaffold the project

```bash
cargo new candle_lab
cd candle_lab
cargo add candle-core candle-nn
```

That resolves to `candle-core 0.11.1` and `candle-nn 0.11.1`. The first `cargo build --release` takes a few minutes; later ones are seconds.

### Step 2 — the program

Put this in `src/main.rs`. It does four things in order: tensor properties and explicit broadcasting; the rung-13 gradient check; a linear regression on 200 synthetic points with hand-written mini-batches, SGD and an evaluation pass; and a 2-8-1 MLP on the four XOR points. The shuffler is a small LCG so the only dependencies are the two candle crates.

```rust
// file: main.rs
// deps: candle-core@0.11.1, candle-nn@0.11.1
use candle_core::{DType, Device, Tensor, Var};
use candle_nn::loss::mse;
use candle_nn::optim::{AdamW, Optimizer, ParamsAdamW, SGD};
use candle_nn::{linear, seq, Activation, Module, VarBuilder, VarMap};

/// A deterministic shuffler, so no extra crate is needed for batching.
struct Lcg(u64);
impl Lcg {
    fn next_u32(&mut self) -> u32 {
        self.0 = self
            .0
            .wrapping_mul(6364136223846793005)
            .wrapping_add(1442695040888963407);
        (self.0 >> 33) as u32
    }
    fn shuffle(&mut self, v: &mut [u32]) {
        for i in (1..v.len()).rev() {
            let j = (self.next_u32() as usize) % (i + 1);
            v.swap(i, j);
        }
    }
}

fn main() -> Result<(), candle_core::Error> {
    let dev = Device::Cpu;

    // ---- Step 1: a tensor is shape + dtype + device, and broadcasting is explicit.
    let a = Tensor::randn(0f32, 1f32, (2, 3), &dev)?;
    let bias = Tensor::new(&[1f32, 2f32, 3f32], &dev)?;
    let sum = a.broadcast_add(&bias)?;
    println!(
        "step1  a dims={:?} dtype={:?} cpu={}",
        a.shape().dims(),
        a.dtype(),
        a.device().is_cpu()
    );
    println!("step1  a row0={:?}", a.get(0)?.to_vec1::<f32>()?);
    println!("step1  bias dims={:?} {:?}", bias.shape().dims(), bias.to_vec1::<f32>()?);
    println!("step1  broadcast_add row0={:?}", sum.get(0)?.to_vec1::<f32>()?);
    println!("step1  a.add(&bias) is Err = {}", a.add(&bias).is_err());
    println!("step1  dev.set_seed(42) is Err = {}", dev.set_seed(42).is_err());

    // ---- Step 2: autograd. L = (w*3 + b - 10)^2 with w = 2, b = 1.
    let w = Var::from_tensor(&Tensor::new(&[2f32], &dev)?)?;
    let b = Var::from_tensor(&Tensor::new(&[1f32], &dev)?)?;
    let x = Tensor::new(&[3f32], &dev)?;
    let target = Tensor::new(&[10f32], &dev)?;
    let pred = ((w.as_tensor() * &x)? + b.as_tensor())?;
    let l = (&pred - &target)?.sqr()?.sum_all()?;
    let grads = l.backward()?;
    println!(
        "step2  pred={} loss={}",
        pred.to_vec1::<f32>()?[0],
        l.to_scalar::<f32>()?
    );
    println!(
        "step2  dL/dw={:?} dL/db={:?}",
        grads.get(&w).unwrap().to_vec1::<f32>()?,
        grads.get(&b).unwrap().to_vec1::<f32>()?
    );
    println!(
        "step2  dL/dx={:?} (the input is in the graph too, but it is not a Var)",
        grads.get(&x).unwrap().to_vec1::<f32>()?
    );
    let grads2 = l.backward()?;
    println!(
        "step2  second backward dL/dw={:?} (fresh store, not accumulated)",
        grads2.get(&w).unwrap().to_vec1::<f32>()?
    );

    // ---- Step 3: linear regression. y = 2*x0 - 3*x1 + 1 + noise.
    let n = 200usize;
    let xs = Tensor::randn(0f32, 1f32, (n, 2), &dev)?;
    let true_w = Tensor::new(&[[2f32], [-3f32]], &dev)?;
    let true_b = Tensor::new(&[1f32], &dev)?;
    let noise = Tensor::randn(0f32, 0.1f32, (n, 1), &dev)?;
    let ys = ((xs.matmul(&true_w)?.broadcast_add(&true_b)?) + noise)?;
    println!(
        "step3  xs dims={:?} ys dims={:?} ys[0..3]={:?}",
        xs.shape().dims(),
        ys.shape().dims(),
        ys.narrow(0, 0, 3)?.flatten_all()?.to_vec1::<f32>()?
    );

    let varmap = VarMap::new();
    let vb = VarBuilder::from_varmap(&varmap, DType::F32, &dev);
    let fit = linear(2, 1, vb.pp("fit"))?;
    {
        let data = varmap.data().lock().unwrap();
        let mut names: Vec<String> = data.keys().cloned().collect();
        names.sort();
        println!("step3  VarMap parameters: {:?}", names);
    }
    let mut sgd = SGD::new(varmap.all_vars(), 0.1)?;

    let batch = 50usize;
    let per_epoch = n / batch;
    let mut order: Vec<u32> = (0..n as u32).collect();
    let mut rng = Lcg(7);
    let mut step = 0usize;
    let mut chart_steps: Vec<usize> = Vec::new();
    let mut chart_batch: Vec<f32> = Vec::new();
    let mut chart_eval: Vec<f32> = Vec::new();
    println!("step3  step  batch_mse   eval_mse");
    for _epoch in 0..(200 / per_epoch) {
        rng.shuffle(&mut order);
        for k in 0..per_epoch {
            let idx = Tensor::from_slice(&order[k * batch..(k + 1) * batch], batch, &dev)?;
            let xb = xs.index_select(&idx, 0)?;
            let yb = ys.index_select(&idx, 0)?;
            if step == 0 {
                println!("step3  batch idx dtype={:?} xb dims={:?}", idx.dtype(), xb.shape().dims());
            }
            let pred = fit.forward(&xb)?;
            let bl = mse(&pred, &yb)?;
            sgd.backward_step(&bl)?;
            step += 1;
            if step == 1 || step % 10 == 0 {
                // evaluation pass: forward only, never backward
                let eval = mse(&fit.forward(&xs)?, &ys)?.to_scalar::<f32>()?;
                let bls = bl.to_scalar::<f32>()?;
                println!("step3  {:>4}  {:>9.6}  {:>9.6}", step, bls, eval);
                chart_steps.push(step);
                chart_batch.push(bls);
                chart_eval.push(eval);
            }
        }
    }
    {
        let data = varmap.data().lock().unwrap();
        let w_hat = data.get("fit.weight").unwrap().as_tensor().to_vec2::<f32>()?;
        let b_hat = data.get("fit.bias").unwrap().as_tensor().to_vec1::<f32>()?;
        println!(
            "step3  recovered w={:?} b={:?}  (true w=[2.0, -3.0] b=[1.0])",
            w_hat[0], b_hat
        );
    }
    println!("step3  chart steps={:?}", chart_steps);
    println!("step3  chart batch_mse={:?}", chart_batch);
    println!("step3  chart eval_mse={:?}", chart_eval);

    // ---- Step 4: a 2-8-1 MLP on XOR, hand-written loop.
    let xor_x = Tensor::new(&[[0f32, 0f32], [0f32, 1f32], [1f32, 0f32], [1f32, 1f32]], &dev)?;
    let xor_y = Tensor::new(&[[0f32], [1f32], [1f32], [0f32]], &dev)?;
    let vm2 = VarMap::new();
    let vb2 = VarBuilder::from_varmap(&vm2, DType::F32, &dev);
    let mlp = seq()
        .add(linear(2, 8, vb2.pp("h"))?)
        .add(Activation::Relu)
        .add(linear(8, 1, vb2.pp("out"))?);
    let mut adam = AdamW::new(
        vm2.all_vars(),
        ParamsAdamW {
            lr: 0.05,
            ..Default::default()
        },
    )?;
    println!("step4  step   mse");
    for s in 1..=1000 {
        let p = mlp.forward(&xor_x)?;
        let lo = mse(&p, &xor_y)?;
        adam.backward_step(&lo)?;
        if s == 1 || s % 200 == 0 {
            println!("step4  {:>4}  {:.3e}", s, lo.to_scalar::<f32>()?);
        }
    }
    let final_pred = mlp.forward(&xor_x)?.flatten_all()?.to_vec1::<f32>()?;
    let inputs = [[0, 0], [0, 1], [1, 0], [1, 1]];
    let wanted = [0f32, 1f32, 1f32, 0f32];
    for i in 0..4 {
        println!(
            "step4  x={:?} want={} pred={:.4}",
            inputs[i], wanted[i], final_pred[i]
        );
    }
    Ok(())
}
```

### Step 3 — run it

`cargo run --release`. This is the real output of that run. Note the `set_seed` line: candle's CPU backend refuses to be seeded, so your random draws — and therefore the exact loss values — will differ from mine; the converged coefficients will not.

```text
step1  a dims=[2, 3] dtype=F32 cpu=true
step1  a row0=[0.20602314, -1.4286498, -0.010649213]
step1  bias dims=[3] [1.0, 2.0, 3.0]
step1  broadcast_add row0=[1.2060231, 0.5713502, 2.9893508]
step1  a.add(&bias) is Err = true
step1  dev.set_seed(42) is Err = true
step2  pred=7 loss=9
step2  dL/dw=[-18.0] dL/db=[-6.0]
step2  dL/dx=[-12.0] (the input is in the graph too, but it is not a Var)
step2  second backward dL/dw=[-18.0] (fresh store, not accumulated)
step3  xs dims=[200, 2] ys dims=[200, 1] ys[0..3]=[-3.3547142, -1.8846465, -1.5171182]
step3  VarMap parameters: ["fit.bias", "fit.weight"]
step3  step  batch_mse   eval_mse
step3  batch idx dtype=U32 xb dims=[50, 2]
step3     1  32.623638  28.462616
step3    10   1.054491   0.880856
step3    20   0.029761   0.026243
step3    30   0.007209   0.009240
step3    40   0.009238   0.008933
step3    50   0.010118   0.008943
step3    60   0.010297   0.008934
step3    70   0.008060   0.008945
step3    80   0.009589   0.008933
step3    90   0.009249   0.008935
step3   100   0.009737   0.008931
step3   110   0.007443   0.008947
step3   120   0.008343   0.008930
step3   130   0.009946   0.008937
step3   140   0.006891   0.008931
step3   150   0.007466   0.008952
step3   160   0.008024   0.008931
step3   170   0.008967   0.008988
step3   180   0.011457   0.008937
step3   190   0.008080   0.008958
step3   200   0.007278   0.008930
step3  recovered w=[2.0008867, -3.005442] b=[0.9887683]  (true w=[2.0, -3.0] b=[1.0])
step3  chart steps=[1, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120, 130, 140, 150, 160, 170, 180, 190, 200]
step3  chart batch_mse=[32.62364, 1.0544909, 0.029761443, 0.007208538, 0.009237964, 0.010118021, 0.010296835, 0.0080604395, 0.009588616, 0.00924928, 0.009737159, 0.007443324, 0.00834308, 0.00994606, 0.0068908567, 0.0074656866, 0.008024282, 0.008967142, 0.01145719, 0.008079796, 0.0072781947]
step3  chart eval_mse=[28.462616, 0.88085586, 0.026242599, 0.0092396, 0.008933004, 0.008942968, 0.008933654, 0.008944713, 0.008933324, 0.008934975, 0.008930645, 0.008947446, 0.008930496, 0.008936511, 0.008931292, 0.0089518605, 0.008930759, 0.008988015, 0.008936612, 0.008957626, 0.008930268]
step4  step   mse
step4     1  3.791e0
step4   200  5.005e-6
step4   400  2.538e-6
step4   600  1.519e-6
step4   800  1.576e-6
step4  1000  1.144e-6
step4  x=[0, 0] want=0 pred=0.0012
step4  x=[0, 1] want=1 pred=0.9984
step4  x=[1, 0] want=1 pred=0.9995
step4  x=[1, 1] want=0 pred=0.0007
```

### Reading the output

Direction first: for every `mse` number in this output **lower is better**, and `0` is the floor. The columns are

| column | what it is | why it is there |
|---|---|---|
| `dims` | the tensor's shape as a slice | `[200, 2]` is 200 rows of 2 features |
| `dtype` | the element type | `F32` for data and parameters, `U32` for index tensors |
| `batch_mse` | mean squared error on the 50 rows of this batch | this is the scalar that was backpropagated |
| `eval_mse` | mean squared error on all 200 rows | forward only; the honest number, never backpropagated |
| `pred` | the model's output for one XOR input | should land on `want` |

**Step 1 — tensors and broadcasting.**

| line | reading |
|---|---|
| `a dims=[2, 3] dtype=F32 cpu=true` | shape, dtype and device, the three properties of a tensor |
| `a row0=[0.20602314, -1.4286498, -0.010649213]` | one row of the `(2, 3)` draw from `Tensor::randn` |
| `bias dims=[3] [1.0, 2.0, 3.0]` | a rank-1 tensor, not a `(1, 3)` matrix |
| `broadcast_add row0=[1.2060231, 0.5713502, 2.9893508]` | the `(3,)` vector was stretched over both rows |
| `a.add(&bias) is Err = true` | the same stretch without asking for it is an error, not a guess |
| `dev.set_seed(42) is Err = true` | the CPU backend cannot be seeded, so your numbers differ from mine |

The arithmetic: `0.20602314 + 1.0 = 1.20602314`, printed as `1.2060231` after `f32` rounding; `-1.4286498 + 2.0 = 0.5713502`; `-0.010649213 + 3.0 = 2.98935079`, printed `2.9893508`. Column `j` of the result took `bias[j]`, which is what "broadcast along axis 0" means.

**Verdict on step 1:** shape, dtype and device travel with the tensor, broadcasting happens only when the call name says so, and the one operation that could silently guess returns `Err` instead. The seed line is the price: `Device::Cpu` rejects `set_seed`, so the random draws in steps 1, 3 and 4 differ on every run — only the *structure* of the output is reproducible, and the converged values.

**Step 2 — autograd against hand-computed gradients.** `L = (w·x + b − t)²` with `w = 2`, `b = 1`, `x = 3`, `t = 10`.

| line | reading |
|---|---|
| `pred=7 loss=9` | forward pass and the squared residual |
| `dL/dw=[-18.0] dL/db=[-6.0]` | the two numbers rung 13 produced by hand |
| `dL/dx=[-12.0]` | the input also gets a gradient — it is in the graph — but it is not a `Var` |
| `second backward dL/dw=[-18.0]` | a second `backward()` returns `-18`, not `-36` |

Traced with digits: `pred = w·x + b = 2·3 + 1 = 7`. The residual is `r = pred − t = 7 − 10 = −3`, so `L = r² = (−3)² = 9`. Differentiating, `dL/dr = 2r = −6`; `dr/dw = x = 3`, so `dL/dw = −6 · 3 = −18`; `dr/db = 1`, so `dL/db = −6 · 1 = −6`; `dr/dx = w = 2`, so `dL/dx = −6 · 2 = −12`. All four match the printed line to the digit.

**Verdict on step 2:** candle's reverse-mode autograd reproduces the chain rule you applied by hand on rung 13, exactly, including the gradient with respect to the input. And because `backward()` returns a *new* `GradStore` each time rather than adding into a `.grad` field, the second call prints `-18.0` again — the structural reason there is no `zero_grad` in this lesson's loop.

**Step 3 — does the loop recover the coefficients?** The data was built as `y = 2·x0 − 3·x1 + 1 + ε` with `ε ~ N(0, 0.1²)`, so the best any model can do is the variance of `ε`, which is `0.1² = 0.01`.

| step | `batch_mse` | `eval_mse` |
|---|---|---|
| 1 | 32.623638 | 28.462616 |
| 10 | 1.054491 | 0.880856 |
| 20 | 0.029761 | 0.026243 |
| 30 | 0.007209 | 0.009240 |
| 100 | 0.009737 | 0.008931 |
| 200 | 0.007278 | 0.008930 |

![Batch and evaluation MSE over 200 SGD steps, log scale](assets/2026-11-30-1-chart-1.png)

*Figure 3: the two MSE columns of step 3, on a log y-axis because they span from 32.6 down to 0.0073 — three and a half orders of magnitude. The solid line is the 50-row batch loss that was backpropagated; it rattles around because each batch is a different 50 rows. The dashed line is the 200-row evaluation loss, which flattens onto the dotted noise floor and stays there. Generated from the lab output of step 3 (`cargo run --release`, the `chart steps` / `chart batch_mse` / `chart eval_mse` lines).*

By step 30 the evaluation loss is `0.00924`, and from step 40 onward it sits at `0.00893` and does not move: the model has extracted everything that is extractable and the remainder is the noise. The theoretical residual for a 3-parameter fit on 200 points is `σ²·(1 − p/n) = 0.01 · (1 − 3/200) = 0.00985`; the measured `0.00893` is about one standard deviation below that, and a 200-draw variance estimate has standard deviation `√(2σ⁴/n) = √(2·10⁻⁴/200) = 0.001`. The `batch_mse` column keeps bouncing between `0.0069` and `0.0115` for the same reason — 50 rows is a noisier estimate of the same quantity than 200 rows.

![True versus recovered coefficients](assets/2026-11-30-1-chart-2.png)

*Figure 4: the three numbers in the `VarMap` after 200 steps against the three used to generate the data. `fit.weight[0]` is off by 0.0009, `fit.weight[1]` by 0.0054, `fit.bias` by 0.0112. Generated from the lab output of step 3 (the `recovered w=… b=…` line).*

**Verdict on step 3:** a loop you wrote yourself — shuffle, `index_select`, `forward`, `mse`, `backward_step` — recovered `w = [2.0009, −3.0054]` and `b = 0.9888` against the true `[2, −3]` and `1`, with every coefficient inside 0.012, and the evaluation pass (forward and `mse`, no `backward`) confirmed that the loss stopped at the noise floor rather than at zero. The `VarMap` names `fit.bias` and `fit.weight` are what made those values readable afterwards.

**Step 4 — a problem a straight line cannot solve.** XOR is not linearly separable: no single `w·x + b` separates `{(0,1), (1,0)}` from `{(0,0), (1,1)}`.

| step | mse | | input | want | pred |
|---|---|---|---|---|---|
| 1 | 3.791e0 | | `[0, 0]` | 0 | 0.0012 |
| 200 | 5.005e-6 | | `[0, 1]` | 1 | 0.9984 |
| 600 | 1.519e-6 | | `[1, 0]` | 1 | 0.9995 |
| 1000 | 1.144e-6 | | `[1, 1]` | 0 | 0.0007 |

The loss fell from `3.791` to `1.144e-6`, a factor of about 3.3 million, and the four predictions are within 0.0016 of their targets. Check the final MSE against the predictions by hand: the residuals are `0.0012`, `−0.0016`, `−0.0005` and `0.0007`, so the mean square is `(0.0012² + 0.0016² + 0.0005² + 0.0007²)/4 = (1.44 + 2.56 + 0.25 + 0.49)·10⁻⁶/4 = 1.185e-6`, which agrees with the printed `1.144e-6` to the rounding of the four 4-decimal predictions.

**Verdict on step 4:** eight hidden units with a ReLU between two `linear` layers, composed by `seq()` and trained by the same five lines of loop, fit a function no linear model can represent. Nothing about the loop changed between step 3 and step 4 except the model and the optimiser — which is the point of writing the loop by hand once.

### Cause → consequence

1. **Cause.** `candle` makes the two things PyTorch hides explicit: gradients are returned rather than stored on parameters, and shape changes happen only at calls named `broadcast_*`.
2. **Mechanism.** `loss.backward()` builds a fresh `GradStore(HashMap<TensorId, Tensor>)` and hands it back; `Optimizer::step(&grads)` reads it and calls `var.set(...)` on each `Var` it finds there; `backward_step(&loss)` is just those two in sequence. Everything else — shuffling, batching with `index_select`, deciding when to evaluate — is ordinary Rust you write.
3. **Consequence.** The classic PyTorch bug of a forgotten `zero_grad` (training on summed gradients) is unrepresentable, an unintended broadcast is an `Err` at the call site rather than a wrong scalar, and the evaluation pass is safe by construction because nothing updates a `Var` unless an optimiser is asked to. The cost is that you write the loop, the batching and the shape fixes yourself, and `?` appears on nearly every line.
4. **In practice.** This is the same trade you already make between an Akka Stream graph and a hand-written loop: the framework is shorter until the day its implicit behaviour is the bug. For model work the right split is to read the concepts in PyTorch's "Learn the Basics" — its five pages map call for call onto what you just wrote — and to run the code in `candle` when the artefact has to be a small static binary with no Python runtime, which is exactly the goal the candle README states for the project. When you next read somebody's training script, you now know which of your five lines each framework call stands in for.

## Self-check
1. You write a candle training loop, forget that PyTorch needs `optimizer.zero_grad()`, and never call anything like it. Why does your loop still train correctly, and what is the candle equivalent of the bug that `zero_grad` prevents? <details><summary>Answer</summary>Because `loss.backward()` in candle *returns* the gradients instead of writing them into the parameters: its signature is `pub fn backward(&self) -> Result<GradStore>` and `GradStore` is `GradStore(HashMap<TensorId, Tensor>)`, a fresh map built on each call. Step 2 of the lab shows this directly — calling `backward()` twice on the same loss prints `dL/dw=[-18.0]` both times, not `-36`. The optimiser then reads from that map (`SGD::step` does `if let Some(grad) = grads.get(var)`), and the map is dropped at the end of the iteration, so there is nothing to reset. The analogous candle mistake is reusing a `GradStore` you captured earlier instead of the one from this iteration's `backward()`: you would then repeatedly apply stale gradients. Using `optimiser.backward_step(&loss)` makes that impossible, because it calls `backward()` and `step()` together.</details>
2. `candle` has `add` and `broadcast_add`. PyTorch has only `+`, which broadcasts. Give one concrete bug that the candle split catches and PyTorch does not, and one cost of the split. <details><summary>Answer</summary>The bug: in a loss computation, `pred` of shape `(50, 1)` minus `y` of shape `(50,)` broadcasts in PyTorch to `(50, 50)`, so you compute 2500 residuals instead of 50 and your MSE is wrong by a large factor while still being a perfectly valid scalar — nothing fails, the loss curve just looks odd. In candle the plain operation returns `Err`, which the lab shows as `step1  a.add(&bias) is Err = true` for a `(2, 3)` plus `(3,)` pair; you only get the stretch when you write `broadcast_add`, so the shape you intended is in the source. The cost: every intentional broadcast is more typing and you must know which axis is being stretched, and because every operation returns `Result` the code is full of `?` — more ceremony per line than the PyTorch equivalent, which is why the "Learn the Basics" tutorial stays the easier read even though the lab is in candle.</details>
3. The lab's evaluation line is `let eval = mse(&fit.forward(&xs)?, &ys)?.to_scalar::<f32>()?;`. Nothing marks it as evaluation — no `torch.no_grad()`, no `model.eval()`. Why is it nevertheless harmless, and what would make it harmful? <details><summary>Answer</summary>It is harmless because training in candle only happens through an optimiser: a `Var` changes value only when something calls `var.set(...)`, which is what `SGD::step` and `AdamW::step` do. A forward pass plus `mse` builds a graph and produces a scalar; because `backward()` is never called on that scalar and no `step` follows, no `Var` in the `VarMap` is touched. It becomes harmful in two ways. First, if you pass that evaluation loss to `backward_step` by mistake — then you have trained on your evaluation set. Second, in memory and time: the forward pass still records the graph needed for a backward pass it will never do, which for a 200-row linear model is free but for a large model is real cost, and that is exactly what `torch.no_grad()` avoids in PyTorch. The other thing missing here that a bigger model would need is a train/eval mode switch, because layers such as dropout and batch norm behave differently in the two modes; a plain `linear` plus `relu` network has no such layer, so there is nothing to switch.</details>

## Sources
- [Hugging Face candle — minimalist ML framework for Rust](https://github.com/huggingface/candle) — Hugging Face — README "Get started" (the `Tensor::randn` / `matmul` program and the `Device::Cpu` → `Device::new_cuda(0)?` diff), the "Structure" section quoted for the crate split (`candle-core`, `candle-nn`, `candle-transformers`, `candle-datasets`), the "Features" list (optimized CPU backend with MKL/Accelerate, CUDA with NCCL, WASM) and the project's stated goal of serverless inference without Python (accessed 2026-11-30).
- [candle-core API documentation (docs.rs)](https://docs.rs/candle-core) — Hugging Face — the API shapes used throughout: `Tensor`, `Var` (`Var::from_tensor`, `as_tensor`, `set`), the `Device` enum documented as "Cpu, Cuda, or Metal" with `new_cuda` / `new_metal`, and `backprop`'s `GradStore(HashMap<TensorId, Tensor>)` with `get` and `remove`; the matching `docs.rs/candle-nn` entries for `linear`, `seq`, `Activation`, `Module`, `loss::mse`, `VarMap`, `VarBuilder` and `optim`'s `Optimizer` trait, `SGD` and `AdamW`/`ParamsAdamW`. The docs.rs pages were unreachable from this run, so each item was verified against the published source of candle-core 0.11.1 and candle-nn 0.11.1 in the local cargo registry instead (accessed 2026-11-30).
- [PyTorch Tutorials — Learn the Basics](https://pytorch.org/tutorials/beginner/basics/intro.html) — PyTorch — conceptual reading only, since the lab is in candle: the pages "Tensors", "Datasets & DataLoaders", "Build the Neural Network", "Automatic Differentiation with torch.autograd" and "Optimizing Model Parameters". The last of these supplied the quoted `zero_grad` line and the three-step optimisation loop redrawn as Figure 2, at [its own URL](https://docs.pytorch.org/tutorials/beginner/basics/optimization_tutorial.html) (accessed 2026-11-30).
- [StatQuest — Introduction to Coding Neural Networks with PyTorch](https://statquest.org/video-index/) — Josh Starmer — video index entries "Introduction to Coding Neural Networks with PyTorch" and "Tensors for Neural Networks, Clearly Explained!!!", named as the spoken-pace alternative to the written tutorial (accessed 2026-11-30).

## Next on this track
Next on AI / ML foundations: **Activation functions and initialisation** (rung 15 of 38, Intermediate).
