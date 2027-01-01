---
id: 2027-01-01-2
date: 2027-01-01
day: 71
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: 'What 2026 did to attention: GQA, MLA and the KV cache'
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2027-01-01T07:00:53Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
- title: 'The State of LLMs 2026: What Changed, What Worked, and What''s Next'
  url: https://magazine.sebastianraschka.com/p/the-state-of-llms-2026
- title: 'DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model'
  url: https://arxiv.org/abs/2405.04434
- title: Attention Is All You Need
  url: https://arxiv.org/abs/1706.03762
---
# What 2026 did to attention: GQA, MLA and the KV cache

> Fresh · AI / ML foundations · Intermediate · ~25 min · from today's feeds

## Why this matters
Yesterday Sebastian Raschka published "The State of LLMs 2026: What Changed, What Worked, and What's Next" on his Ahead of AI magazine (31 December 2026), a survey of 110 models shipped during the year and of the architecture choices they converged on.
The headline for an engineer is not a benchmark: it is that almost every model now modifies the attention block itself — 65.5% use grouped-query attention, a growing minority use multi-head latent attention — and both changes exist for one reason, the key/value cache that inference must hold in accelerator memory.
It is worth 25 minutes today because it turns the attention maths into a capacity number you can compute: a single spreadsheet line decides whether a 1M-token context fits on one 80 GB card or needs eleven.

## Primer
**Attention** works like this. Each token's vector is multiplied by three learned matrices to produce three new vectors: a **query** `q` (what this token is looking for), a **key** `k` (what it offers as a match target) and a **value** `v` (what it contributes if matched). For token *i*, the model takes the dot product `qᵢ · kⱼ` against the key of every token *j* it may see, divides each by `√d_k` (`d_k` is the width of a key vector; the division stops the scores growing with width), softmaxes the row into weights summing to 1, and returns the weighted average of the matching `v` vectors. A **causal mask** sets the scores for positions after *i* to −∞ before the softmax, so `exp(−∞) = 0` and a token never reads its own future. This is scaled dot-product attention, equation 1 of Vaswani et al., "Attention Is All You Need", 2017, §3.2.1, https://arxiv.org/abs/1706.03762.

A **head** is one independent copy of that machinery with its own `W_q`, `W_k`, `W_v` matrices and a narrow width `d_head` (commonly 128). A layer runs many heads in parallel — 32 is typical — and concatenates their outputs. **Multi-head attention** (MHA) means every query head has its own private key and value projections.

Two facts about **generation** drive the rest of the lesson. A model emits one token at a time, re-attending over the whole sequence each step; and a token's `k` and `v` never change once computed, since they depend only on that token and the weights. So implementations compute each `k` and `v` once and keep them: that store is the **KV cache**. Queries are not cached. The cache is memory, and it grows by one `k` and one `v` per cached head per layer with every token.

## The idea

### The cache, not the score matrix, is what runs out

Scaled dot-product attention costs `O(n²)` arithmetic in the sequence length `n`, and that is the number everyone quotes. During generation it is not the number that bites. At step `n` the model holds one query and `n` keys, so it does `n` dot products per head per layer — the quadratic total is spread one linear slice at a time, and those slices are dense matrix work the hardware likes. What it does not like is the cache sitting behind them.

```mermaid
flowchart TD
  T["Next token arrives at layer L"] --> P["Project it to q, k, v for each head"]
  P --> AP["Append this token's k and v to this layer's cache"]
  AP --> C["Cache holds k and v per cached head for every token so far"]
  C --> S["Score: this one q against every cached k"]
  S --> SM["Divide by sqrt of d_head, causal mask, softmax"]
  SM --> O["Output: weighted sum of the cached v vectors"]
  O --> N["Emit token, repeat: cache is one entry longer"]
  N --> T
```
*Figure 1: the decode loop. The only thing that grows is the store in the middle. Source: mechanism drawn from Vaswani et al., "Attention Is All You Need", 2017, §3.2, https://arxiv.org/abs/1706.03762.*

Count the bytes. Per token, per layer, MHA stores `2 × n_kv_heads × d_head` numbers — the 2 is for `k` and `v` — at 2 bytes each in bf16:

```scala
// file: Lab.scala
@main def perLayer(): Unit =
  val dHead = 128
  val b = 2                                  // bf16: 2 bytes per number
  def kvHeads(h: Int) = 2 * h * dHead * b    // K and V for h cached heads
  def latent(dc: Int, rope: Int) = (dc + rope) * b
  println("MHA, 32 KV heads : " + kvHeads(32))
  println("GQA,  4 KV heads : " + kvHeads(4))
  println("GQA,  2 KV heads : " + kvHeads(2))
  println("MLA, d_c 512 + 64: " + latent(512, 64))
```

```text
MHA, 32 KV heads : 16384
GQA,  4 KV heads : 2048
GQA,  2 KV heads : 1024
MLA, d_c 512 + 64: 1152
```

16,384 bytes per token per layer for plain MHA. Multiply by 48 layers and you are paying 768 KiB for every single token in the window, before any weights are loaded.

### GQA: share the keys and values across query heads

Grouped-query attention keeps all 32 query heads but gives them fewer key/value projections to point at. Raschka's definition:

> "GQA is different from standard MHA in that it uses fewer keys and values per query head (by sharing them)"
> — Sebastian Raschka, *The State of LLMs 2026: What Changed, What Worked, and What's Next*, 2026-12-31, https://magazine.sebastianraschka.com/p/the-state-of-llms-2026

Each group of query heads reads one shared `k`/`v` pair, so only the shared pairs are cached. The sharing ratio is the whole saving: 32 query heads over 2 KV heads is 16 query heads per group and a cache one sixteenth the size. Raschka gives that exact configuration as a current example — "Muse Glimmer 1.5 has 32 query heads but only 2 KV heads per layer" (Raschka, 2026-12-31).

```mermaid
flowchart LR
  subgraph A["MHA: 4 query heads, 4 cached k/v pairs"]
    direction LR
    QA1["Q1"] --> KA1["k1 v1"]
    QA2["Q2"] --> KA2["k2 v2"]
    QA3["Q3"] --> KA3["k3 v3"]
    QA4["Q4"] --> KA4["k4 v4"]
  end
  subgraph B["GQA: 4 query heads, 2 cached k/v pairs"]
    direction LR
    QB1["Q1"] --> KB1["k1 v1"]
    QB2["Q2"] --> KB1
    QB3["Q3"] --> KB2["k2 v2"]
    QB4["Q4"] --> KB2
  end
  subgraph C["MLA: 4 query heads, 1 cached latent vector"]
    direction LR
    QC1["Q1"] --> L["c"]
    QC2["Q2"] --> L
    QC3["Q3"] --> L
    QC4["Q4"] --> L
  end
  A --> B --> C
```
*Figure 2: what each variant keeps per token per layer, drawn at four heads. Adapted from Raschka, The State of LLMs 2026, §2.1–§2.2, https://magazine.sebastianraschka.com/p/the-state-of-llms-2026*

This is now the default, not an optimisation:

> "As you can see at the bottom of Figure 9, 72 of the 110 LLMs (65.5%) I looked at this year use GQA."
> — Sebastian Raschka, *The State of LLMs 2026: What Changed, What Worked, and What's Next*, 2026-12-31, https://magazine.sebastianraschka.com/p/the-state-of-llms-2026

### MLA: compress the keys and values instead of dropping them

Multi-head latent attention takes a different route. Rather than cutting the number of KV heads, it projects each token down to one low-dimensional **latent vector** `c` (dimension `d_c`, typically 512), caches only that, and reconstructs the per-head `k` and `v` from it on the fly with an up-projection matrix. A small extra slice (64 dimensions, carrying the rotary position information that cannot survive the compression) is cached alongside. The idea and the name come from the DeepSeek-V2 paper:

> "DeepSeek-V2 adopts innovative architectures including Multi-head Latent Attention (MLA) and DeepSeekMoE." … "MLA guarantees efficient inference through significantly compressing the Key-Value (KV) cache into a latent vector"
> — DeepSeek-AI, *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model*, submitted 2024-05-07, https://arxiv.org/abs/2405.04434

The same abstract reports the effect as a cache that "reduces the KV cache by 93.3%" (DeepSeek-AI, 2024-05-07, https://arxiv.org/abs/2405.04434), and Raschka notes the paper's headline figure as "using as little as 4% of its KV cache (at large MoE scale)" (Raschka, 2026-12-31).

The structural difference from GQA matters more than the headline percentage. A GQA cache is proportional to the head count; an MLA cache is a fixed `d_c + 64` whatever the head count is:

```scala
// file: Lab.scala
@main def scaling(): Unit =
  def gqa(q: Int) = 2 * (q / 8) * 128 * 2    // 8 query heads share one KV head
  val mla = (512 + 64) * 2                   // one latent vector plus RoPE key
  for q <- List(16, 32, 64, 128) do
    println(s"$q query heads: GQA ${gqa(q)} B/layer, MLA $mla B/layer")
```

```text
16 query heads: GQA 1024 B/layer, MLA 1152 B/layer
32 query heads: GQA 2048 B/layer, MLA 1152 B/layer
64 query heads: GQA 4096 B/layer, MLA 1152 B/layer
128 query heads: GQA 8192 B/layer, MLA 1152 B/layer
```

At 16 query heads MLA is slightly *worse* than 8:1 GQA; by 128 heads it is seven times better. That is why MLA appears in wide mixture-of-experts models and GQA in everything else, and it is also why MLA tends to be combined with further tricks — "Right now, only 14 out of 34 LLMs that use MLA also used sparse attention, as shown below" (Raschka, 2026-12-31).

### Why 2026 made this the binding constraint

None of this would be urgent at 8K tokens. It became urgent because the context tier moved: Raschka reports that "more than half of the models published in the second half of 2026 now support more than 1-million token contexts" (Raschka, 2026-12-31, §2.7). Cache size is linear in context, so a 1M window multiplies whatever your per-token figure is by a million.

![KV cache in GB against context length for MHA, GQA and MLA](assets/2027-01-01-2-chart-1.png)
*Figure 3: the same 48-layer, 32-query-head model under four attention variants. Generated from the lab output below (`python3 dojo/engine/run_lab.py 2027-01-01-2`), spec in `dojo/lessons/assets/2027-01-01-2-chart-1.json`.*

Watch how the two costs diverge as tokens arrive — the cache adds a fixed amount per token, while the arithmetic per step keeps climbing:

```scala
// file: Lab.scala
@main def growth(): Unit =
  val perLayer = 1024L                       // GQA, 2 KV heads, bf16
  var cache = 0L
  var dots = 0L
  for step <- 1 to 5 do
    cache += perLayer
    dots += step * 32                        // 32 query heads x step keys
    println(s"token $step: cache $cache B/layer, dot products so far $dots")
```

```text
token 1: cache 1024 B/layer, dot products so far 32
token 2: cache 2048 B/layer, dot products so far 96
token 3: cache 3072 B/layer, dot products so far 192
token 4: cache 4096 B/layer, dot products so far 320
token 5: cache 5120 B/layer, dot products so far 480
```

The cache column is an arithmetic progression; the dot-product column is quadratic. Arithmetic is cheap and parallel, memory is neither — which is why the architecture changes of 2026 attacked the linear term.

![KiB cached per token at 32 and at 128 query heads](assets/2027-01-01-2-chart-2.png)
*Figure 4: GQA's saving is a ratio on a growing base; MLA's is an absolute ceiling. Generated from the lab output below (`python3 dojo/engine/run_lab.py 2027-01-01-2`), spec in `dojo/lessons/assets/2027-01-01-2-chart-2.json`.*

There is a third escape route, and it is the fastest-moving one: drop the growing cache entirely for some layers by replacing attention with a recurrent block that carries a fixed-size state.

> "As shown at the bottom of Figure 15, recurrent hybrids more than doubled to 40.0% in the second half of the year."
> — Sebastian Raschka, *The State of LLMs 2026: What Changed, What Worked, and What's Next*, 2026-12-31, https://magazine.sebastianraschka.com/p/the-state-of-llms-2026

## Lab

**The question: for one fixed model shape, how many bytes of KV cache does each attention variant cost at 4K, 128K and 1M tokens — and can the arithmetic reproduce the ~12.88 GB figure a published model reports at 128K?**

### Step 1 — fix a model shape and state what gets cached

One mainstream 2026 mid-size shape: 32 query heads, `d_head` 128, 48 layers, bf16 (2 bytes per number). Four variants differ only in what a layer keeps per token: MHA caches `k` and `v` for 32 heads; GQA for 4 or 2; MLA caches a 512-dimensional latent plus a 64-dimensional rotary key.

### Step 2 — bytes per layer, per token, then scaled to a context

`elemsPerLayer` is the count of numbers kept; multiplying by 2 bytes gives `B/layer`; multiplying by 48 layers gives the per-token cost; multiplying by the context length gives the total. Everything else in the table is that one chain.

### Step 3 — repeat on a 128-query-head backbone

The same three ideas on a wide mixture-of-experts shape (128 query heads, 60 layers) to show which saving scales with head count and which does not.

### Step 4 — trace the sharing ratio, and check against a published number

Print the division that produces the 16× saving, then compute the cache of a 48-layer, 4-KV-head, 128-dim model at 131,072 tokens and compare it with the 12.88 GB the article reports.

### Step 5 — show what one decode step actually adds

For the 2-KV-head configuration, print the resident cache and the per-step dot-product count at 1, 2, 4, 1024, 131,072 and 1,048,576 tokens, so the linear term and the quadratic one can be compared side by side.

```scala
// file: Lab.scala
enum Kind:
  case MHA, GQA, MLA

case class Cfg(label: String, kind: Kind, qHeads: Int, kvHeads: Int,
               dHead: Int, layers: Int, dc: Int, dRope: Int, elemBytes: Int):
  /** Numbers kept per token, per layer: k and v for every cached head,
    * or one latent vector plus the decoupled rotary key for MLA. */
  def elemsPerLayer: Int = kind match
    case Kind.MLA => dc + dRope
    case _        => 2 * kvHeads * dHead
  def bytesPerLayer: Long = elemsPerLayer.toLong * elemBytes
  def bytesPerToken: Long = bytesPerLayer * layers
  def at(ctx: Long): Long = bytesPerToken * ctx

@main def kvcache(): Unit =
  def gb(b: Long): Double = b / 1.0e9
  def kib(b: Long): Double = b / 1024.0

  val ctxs = List(4096L, 32768L, 131072L, 1048576L)

  def table(title: String, cfgs: List[Cfg]): Unit =
    println(s"\n== $title ==")
    val base = cfgs.head.bytesPerToken.toDouble
    println(f"${"configuration"}%-22s ${"elem/layer"}%10s ${"B/layer"}%8s ${"KiB/token"}%9s ${"vs MHA"}%8s" +
            f"  ${"GB @4K"}%8s ${"GB @32K"}%8s ${"GB @128K"}%9s ${"GB @1M"}%9s")
    for c <- cfgs do
      val row = ctxs.map(n => gb(c.at(n)))
      println(f"${c.label}%-22s ${c.elemsPerLayer}%10d ${c.bytesPerLayer}%8d ${kib(c.bytesPerToken)}%9.1f " +
              f"${base / c.bytesPerToken}%7.2fx  ${row(0)}%8.2f ${row(1)}%8.2f ${row(2)}%9.2f ${row(3)}%9.2f")

  // ---- Steps 1-2: one mainstream 2026 mid-size shape, four attention variants ----
  val mid = List(
    Cfg("MHA    32 KV heads",  Kind.MHA, 32, 32, 128, 48, 0, 0, 2),
    Cfg("GQA     4 KV heads",  Kind.GQA, 32,  4, 128, 48, 0, 0, 2),
    Cfg("GQA     2 KV heads",  Kind.GQA, 32,  2, 128, 48, 0, 0, 2),
    Cfg("MLA   d_c 512 + 64",  Kind.MLA, 32,  0, 128, 48, 512, 64, 2))
  table("A: 32 query heads, d_head 128, 48 layers, bf16 (2 bytes)", mid)

  // ---- Step 3: the same three ideas on a 128-query-head backbone ----
  val big = List(
    Cfg("MHA   128 KV heads",  Kind.MHA, 128, 128, 128, 60, 0, 0, 2),
    Cfg("GQA    16 KV heads",  Kind.GQA, 128,  16, 128, 60, 0, 0, 2),
    Cfg("MLA   d_c 512 + 64",  Kind.MLA, 128,   0, 128, 60, 512, 64, 2))
  table("B: 128 query heads, d_head 128, 60 layers, bf16 (2 bytes)", big)

  // ---- Step 4: trace the sharing ratio and check a published figure ----
  println("\n== Step 4: arithmetic trace ==")
  val mha = mid(0); val gqa2 = mid(2); val mla = mid(3)
  println(s"MHA  per layer: 2 * ${mha.kvHeads} heads * ${mha.dHead} dims * ${mha.elemBytes} B = ${mha.bytesPerLayer} B")
  println(s"GQA2 per layer: 2 * ${gqa2.kvHeads} heads * ${gqa2.dHead} dims * ${gqa2.elemBytes} B = ${gqa2.bytesPerLayer} B")
  println(s"ratio         : ${mha.bytesPerLayer} / ${gqa2.bytesPerLayer} = ${mha.bytesPerLayer / gqa2.bytesPerLayer}x")
  println(s"query heads per KV head: ${gqa2.qHeads} / ${gqa2.kvHeads} = ${gqa2.qHeads / gqa2.kvHeads}")
  println(s"MLA  per layer: (${mla.dc} + ${mla.dRope}) * ${mla.elemBytes} B = ${mla.bytesPerLayer} B" +
          f"  -> ${mha.bytesPerLayer.toDouble / mla.bytesPerLayer}%.2fx vs MHA")

  val q3 = Cfg("published GQA shape", Kind.GQA, 32, 4, 128, 48, 0, 0, 2)
  println(f"\n48 layers, 4 KV heads, d_head 128, bf16, 131072 tokens = ${q3.at(131072)}%d B = ${gb(q3.at(131072))}%.2f GB")
  val implied = 2.77e9 / (131072.0 * q3.bytesPerLayer)
  println(f"2.77 GB at the same per-layer shape implies $implied%.2f KV-cached layers, not 48")

  // ---- Step 5: what one decode step adds ----
  println("\n== Step 5: cache growth per decode step (GQA, 2 KV heads, 48 layers) ==")
  println(f"${"tokens"}%9s ${"cache MB"}%10s ${"k+v vectors added"}%18s ${"dot products this step"}%23s")
  for n <- List(1L, 2L, 4L, 1024L, 131072L, 1048576L) do
    println(f"$n%9d ${gqa2.at(n) / 1.0e6}%10.3f ${gqa2.kvHeads * 2}%18d ${n * gqa2.qHeads}%23d")
```

### Step 6 — run it

`python3 dojo/engine/run_lab.py 2027-01-01-2`, or `scala Lab.scala` on your Mac. Real output:

```text
== A: 32 query heads, d_head 128, 48 layers, bf16 (2 bytes) ==
configuration          elem/layer  B/layer KiB/token   vs MHA    GB @4K  GB @32K  GB @128K    GB @1M
MHA    32 KV heads           8192    16384     768.0    1.00x      3.22    25.77    103.08    824.63
GQA     4 KV heads           1024     2048      96.0    8.00x      0.40     3.22     12.88    103.08
GQA     2 KV heads            512     1024      48.0   16.00x      0.20     1.61      6.44     51.54
MLA   d_c 512 + 64            576     1152      54.0   14.22x      0.23     1.81      7.25     57.98

== B: 128 query heads, d_head 128, 60 layers, bf16 (2 bytes) ==
configuration          elem/layer  B/layer KiB/token   vs MHA    GB @4K  GB @32K  GB @128K    GB @1M
MHA   128 KV heads          32768    65536    3840.0    1.00x     16.11   128.85    515.40   4123.17
GQA    16 KV heads           4096     8192     480.0    8.00x      2.01    16.11     64.42    515.40
MLA   d_c 512 + 64            576     1152      67.5   56.89x      0.28     2.26      9.06     72.48

== Step 4: arithmetic trace ==
MHA  per layer: 2 * 32 heads * 128 dims * 2 B = 16384 B
GQA2 per layer: 2 * 2 heads * 128 dims * 2 B = 1024 B
ratio         : 16384 / 1024 = 16x
query heads per KV head: 32 / 2 = 16
MLA  per layer: (512 + 64) * 2 B = 1152 B  -> 14.22x vs MHA

48 layers, 4 KV heads, d_head 128, bf16, 131072 tokens = 12884901888 B = 12.88 GB
2.77 GB at the same per-layer shape implies 10.32 KV-cached layers, not 48

== Step 5: cache growth per decode step (GQA, 2 KV heads, 48 layers) ==
   tokens   cache MB  k+v vectors added  dot products this step
        1      0.049                  4                      32
        2      0.098                  4                      64
        4      0.197                  4                     128
     1024     50.332                  4                   32768
   131072   6442.451                  4                 4194304
  1048576  51539.608                  4                33554432
```

### Reading the output

Columns of tables A and B: `elem/layer` is how many numbers one layer keeps for one token; `B/layer` is that times 2 bytes (bf16); `KiB/token` is `B/layer × layers`, the per-token cost of the whole stack; `vs MHA` is the saving factor against row 1; the four `GB` columns are that per-token cost times the context length, in decimal GB. **Lower is better in every column except `vs MHA`, where higher is better.**

| configuration (table A) | B/layer | KiB/token | vs MHA | GB @128K | GB @1M |
|---|---|---|---|---|---|
| MHA, 32 KV heads | 16384 | 768.0 | 1.00× | 103.08 | 824.63 |
| GQA, 4 KV heads | 2048 | 96.0 | 8.00× | 12.88 | 103.08 |
| GQA, 2 KV heads | 1024 | 48.0 | 16.00× | 6.44 | 51.54 |
| MLA, d_c 512 + 64 | 1152 | 54.0 | 14.22× | 7.25 | 57.98 |

Trace the 16× with digits. MHA caches `k` and `v` for each of 32 heads of width 128: `2 × 32 × 128 = 8192` numbers, at 2 bytes = `16384` bytes per layer per token. GQA with 2 KV heads caches `2 × 2 × 128 = 512` numbers = `1024` bytes. `16384 / 1024 = 16`, which is exactly `32 query heads / 2 KV heads` — the cache shrinks by the sharing ratio and by nothing else. Across 48 layers: `16384 × 48 = 786,432` bytes = 768 KiB per token for MHA against `1024 × 48 = 49,152` bytes = 48 KiB for GQA. At 1,048,576 tokens that is `786,432 × 1,048,576 = 824,633,720,832` bytes ≈ 824.63 GB against 51.54 GB.

**Verdict: at a 1M-token context the attention variant alone decides whether the cache for one sequence needs eleven 80 GB accelerators (MHA) or fits with room to spare on one (16:1 GQA). MLA at 32 heads lands between the two GQA rows — at this width it is not a win over aggressive GQA.**

Table B changes only the head count (32 → 128) and the depth (48 → 60). GQA keeps its 8.00× ratio but its absolute cost rises to 480 KiB per token, because 8:1 sharing of 128 heads still leaves 16 KV heads. MLA moves from 54.0 to 67.5 KiB per token, and the entire increase is the extra 12 layers — `1152 × 60 = 69,120` bytes = 67.5 KiB — because `d_c + d_rope = 576` does not know how many heads there are. Its advantage over MHA therefore grows from 14.22× to 56.89×.

**Verdict: GQA buys a ratio on a base that grows with width; MLA buys an absolute ceiling. That is the structural reason MLA shows up in wide mixture-of-experts models and GQA in everything else.**

Step 4's check against a published figure lands exactly: 48 layers, 4 KV heads, `d_head` 128, bf16, 131,072 tokens gives 12,884,901,888 bytes = **12.88 GB**, the same number Raschka reports for the older of the two models he compares at 128K tokens — "only about a fifth as much for its KV cache (2.77 vs. 12.88 GB)" (Raschka, 2026-12-31, §2.7, Figure 25). The 2.77 GB side does **not** fall out of these assumptions: at the same per-layer shape it would need 10.32 KV-cached layers rather than 48. So the newer model is not just reducing its sharing ratio further. Three assumptions could account for the gap and the lab cannot distinguish them from the outside: a smaller `d_head` or KV-head count, an 8-bit cache dtype (which would halve the figure at a stroke), or — most likely given the article's own §2.3 finding that recurrent hybrids reached 40.0% of second-half models (Raschka, 2026-12-31) — that only about a fifth of its layers keep a growing KV cache at all, the rest using a fixed-size recurrent state. I am reporting the gap rather than tuning `d_head` until the number matches.

**Verdict: first-principles arithmetic reproduces the reported 12.88 GB exactly and brackets the 2.77 GB figure to within one architectural assumption — which is the right level of confidence to have about any vendor cache number you have not measured yourself.**

Step 5's table shows the shape of the growth: `k+v vectors added` is a constant 4 per layer per step (two vectors for each of two KV heads), while `dot products this step` is `tokens × 32 query heads` and therefore climbs linearly, making the total quadratic. At 1,048,576 tokens one step costs 33,554,432 dot products per layer and the cache stands at 51,539.608 MB.

**Verdict: the arithmetic per step is large but parallel and bounded; the cache is the part that is allocated, resident, and per-request — which is why it, not the FLOPs, sets how many concurrent sequences a box can serve.**

### Cause → mechanism → consequence → practice

1. **Cause** — a token's `k` and `v` are fixed once computed, and every later token must attend to them, so inference caches them rather than recomputing; context windows passed 1M tokens for the majority of second-half-2026 releases (Raschka, 2026-12-31, §2.7).
2. **Mechanism** — cache bytes = `2 × n_kv_heads × d_head × dtype_bytes × n_layers × n_tokens`. Every factor is fixed by the architecture except the last, which the user controls. MHA at 32 heads makes that product 768 KiB per token.
3. **Consequence** — at 1M tokens the cache for a *single* sequence reaches 824.63 GB under MHA, 103.08 GB at 8:1 GQA and 51.54 GB at 16:1. GQA cuts it by the sharing ratio; MLA replaces the head-dependent term with a constant `d_c + 64`; recurrent hybrid layers remove the per-token term for the layers they replace.
4. **In practice** — when you size inference capacity, compute cache per token first and weights second: weights are paid once per replica, cache is paid per concurrent request and grows all session long. Concurrency ≈ (accelerator memory − weights) ÷ (cache per token × expected context). When you choose a model to self-host, `num_key_value_heads`, `num_attention_heads`, `head_dim` and `num_hidden_layers` in its config are the four numbers that decide your serving economics, and a model advertising a 1M context with 32 KV heads is advertising a window it cannot actually fill on your hardware. When you set a product-side context limit, that cap is a memory budget, not a quality knob — halving the allowed context doubles concurrency exactly.

## Self-check
1. A 40-layer model has 64 query heads, 8 KV heads and `d_head` 128, and serves bf16. How many bytes of KV cache does one token cost across the whole model, and what would plain MHA have cost? <details><summary>Answer</summary>GQA: `2 × 8 heads × 128 dims × 2 bytes = 4096` bytes per layer; `4096 × 40 = 163,840` bytes = 160 KiB per token. MHA would cache all 64 heads: `2 × 64 × 128 × 2 = 32,768` bytes per layer, `× 40 = 1,310,720` bytes = 1.25 MiB per token. The ratio is `64 / 8 = 8×`, the sharing ratio and nothing else. At a 200,000-token context that is 32.8 GB against 262 GB.</details>
2. Two models have the same `d_head`, the same number of layers and the same context limit. One uses 8:1 GQA, the other MLA with `d_c = 512` plus a 64-dimensional rotary key. Under what condition is GQA the cheaper cache, and why does the answer change as the model gets wider? <details><summary>Answer</summary>GQA caches `2 × (q/8) × d_head` numbers per layer, which grows with the query-head count `q`; MLA caches a constant `512 + 64 = 576`. With `d_head = 128`, GQA costs 1024 numbers at 16 heads, 2048 at 32, 4096 at 64 and 8192 at 128, so GQA is cheaper only below roughly 18 query heads and is beaten from 32 heads upward. MLA's cost is independent of head count by construction — the latent vector is shared by every head and the per-head keys and values are reconstructed from it — so the wider the model, the larger MLA's margin. Measured over the lesson's shapes, MLA's advantage over MHA goes from 14.22× at 32 heads to 56.89× at 128.</details>
3. You halve a service's maximum context from 1M to 500K tokens on a model using 16:1 GQA with the lesson's 48-layer, 128-dim shape. What exactly does that buy, and what does it not? <details><summary>Answer</summary>It halves the worst-case cache per sequence from 51.54 GB to 25.77 GB, so for a fixed amount of free accelerator memory it exactly doubles the number of concurrent sequences you can hold — the relation is linear, because cache bytes = per-token bytes × tokens. It does not halve the attention arithmetic: that is quadratic in context, so the compute for a full-length sequence drops by roughly 4×, not 2×. And it changes nothing about weight memory, which is paid once per replica regardless of context.</details>

## Sources
- [The State of LLMs 2026: What Changed, What Worked, and What's Next](https://magazine.sebastianraschka.com/p/the-state-of-llms-2026) — Sebastian Raschka, Ahead of AI, 2026-12-31 — §2.1's definition of GQA and the 72-of-110 (65.5%) adoption figure, the Muse Glimmer 1.5 32-query/2-KV-head example, §2.2 on MLA and the 14-of-34 MLA-plus-sparse-attention count, §2.3's 40.0% recurrent-hybrid share, and §2.7's 1M-token context finding and the 2.77 vs. 12.88 GB KV-cache comparison the lab reproduces; accessed 2027-01-01.
- [DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model](https://arxiv.org/abs/2405.04434) — DeepSeek-AI, submitted 2024-05-07 — the primary source for multi-head latent attention: the abstract's statement that MLA compresses the KV cache into a latent vector and its 93.3% cache-reduction figure; accessed 2027-01-01.
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) — Vaswani et al., 2017, §3.2 — scaled dot-product attention and multi-head attention, restated in the Primer as the definition of queries, keys, values and heads that the cache arithmetic rests on; accessed 2027-01-01.

## Next on this track
Fresh lessons sit outside the ladder; next on AI / ML foundations: **The Transformer, block by block** (rung 22 of 38, Intermediate).
