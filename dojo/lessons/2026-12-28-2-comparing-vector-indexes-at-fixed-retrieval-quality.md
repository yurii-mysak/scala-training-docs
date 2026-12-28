---
id: 2026-12-28-2
date: 2026-12-28
day: 67
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: Comparing vector indexes at fixed retrieval quality
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-28T07:00:59Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources: []
---
# Comparing vector indexes at fixed retrieval quality

> Fresh · AI / ML foundations · Intermediate · ~25 min · from today's feeds

## Why this matters
Every RAG system you will ever own has a vector index in it, and the knob that decides its cost — how many partitions to probe, how deep to search the graph — is almost always tuned against recall, because that is what the benchmarks report.
A paper submitted to arXiv three weeks ago (Marko Sladojević and Marko Arsenović, Faculty of Technical Sciences, University of Novi Sad, 8 Dec 2026, arXiv:2612.14076) argues that recall is the wrong bar, pre-registers a replacement, and then shows its own system failing half its own tests — which is the part worth your 25 minutes.
It also pairs exactly with today's other lesson: an approximate-nearest-neighbour index is a secondary index over embedding vectors, and probing several partitions is scatter/gather with the same tail-latency bill.

## Primer
Five minutes of ground before the paper, bridging from what you already do to what it assumes. This is the territory of rung **ai-ml-20, "Embeddings and representation learning"**, which you have not reached yet; what follows is only the part the paper needs.

An **embedding** is a fixed-length array of floats — typically 384 to 1024 of them — produced by a model from a piece of text or code, arranged so that things that mean similar things land close together. "Close" is usually **cosine similarity**: normalise both vectors to unit length and take their dot product, so the score runs from −1 to 1 and 1 means identical direction. A corpus of a million documents is then a million points in, say, 768-dimensional space.

**Vector search** is: given a query embedding, return the `k` corpus vectors with the highest similarity. Done honestly — score every vector, sort, take the top `k` — that is **exact search**, and it is O(n) dot products per query. At a million vectors times 768 dimensions that is roughly 768 million multiply-adds for one query on one core, which is why nobody serves it that way.

An **approximate nearest-neighbour (ANN) index** trades a guarantee for speed. Two families dominate. **IVF** (inverted file) clusters the corpus into lists with k-means and, at query time, probes only the `nprobe` lists whose centroid is nearest the query — so you score 2% of the corpus instead of 100%. **HNSW** builds a navigable small-world graph and greedily walks it from an entry point. Both have a knob (`nprobe`, `efSearch`) that trades accuracy for latency, and both can miss true neighbours.

How much they miss is traditionally measured by **recall@k**: of the `k` ids exact search would have returned, what share did the index return? Recall 0.9 at k=10 means nine of the ten right ids came back.

The ranking metrics an application actually cares about are different. **MRR@10** (mean reciprocal rank) scores a query by 1/rank of its first relevant document, 0 if none is in the top 10. **nDCG@10** (normalised discounted cumulative gain) sums the relevance of each returned document discounted by log of its rank, divided by the best achievable sum. Both ask "how good is the ranking the user sees?", not "which ids came back". The whole paper lives in that gap.

## The idea
The standard way to compare two ANN libraries is to pick a recall target, tune each library until it hits that target, and report whose latency is lowest. The paper's objection is that this is wrong twice over — the target measures ids rather than answers, and it is picked after the results are in:

> "ANN-Benchmarks and Big-ANN [33] select operating points at a recall target and do not pre-register them."
> — Marko Sladojević and Marko Arsenović, *Evaluating Vector Search at Fixed Retrieval Quality: A Cross-Architecture CPU Benchmark of ANN Libraries*, 8 Dec 2026, https://arxiv.org/abs/2612.14076

Their replacement: give every system its fastest configuration that still keeps a fixed fraction `f` of the retrieval quality exact search achieves — 99% of exact search's MRR@10 or nDCG@10 (abstract, arXiv:2612.14076) — and compare latency there.

> "The main fraction is f = 0.99; the main study also reports 0.98 and 0.995 (Appendix D)."
> — Marko Sladojević and Marko Arsenović, *Evaluating Vector Search at Fixed Retrieval Quality: A Cross-Architecture CPU Benchmark of ANN Libraries*, 8 Dec 2026, https://arxiv.org/abs/2612.14076

### Why recall@k and retained quality are different numbers
Recall counts identities; quality counts the score of what the user got. When the corpus is dense, the vector ranked 11th scores almost exactly as well as the one ranked 3rd, so losing an id costs almost nothing:

```scala
val exact  = Vector(("a", 0.91), ("b", 0.90), ("c", 0.89))
val approx = Vector(("a", 0.91), ("d", 0.895), ("e", 0.89))
val hits = approx.map(_._1).count(exact.map(_._1).contains)
println(f"recall@3 = ${hits / 3.0}%.2f   (1 of 3 exact ids returned)")
println(f"f        = ${approx.map(_._2).sum / exact.map(_._2).sum}%.4f   (score kept)")
```

```text
recall@3 = 0.33   (1 of 3 exact ids returned)
f        = 0.9981   (score kept)
```

Two of three "correct" documents are missing, so recall says this index is broken; the documents that replaced them score 0.895 and 0.89 against 0.90 and 0.89, so the ranking the user reads is 99.8% as good. Recall also errs the other way: an index can return the right ids in the wrong order and keep a perfect recall while losing real nDCG.

### The protocol: choose on dev, freeze, then run held-out
The second half of the method is a discipline, not a metric. The operating point is tuned on one set of queries and then nailed down before the measured set is touched:

> "That configuration is chosen on dev queries and frozen before any held-out query runs."
> — Marko Sladojević and Marko Arsenović, *Evaluating Vector Search at Fixed Retrieval Quality: A Cross-Architecture CPU Benchmark of ANN Libraries*, 8 Dec 2026, https://arxiv.org/abs/2612.14076

```mermaid
flowchart TD
  C["corpus embeddings"] --> IX["build index (IVF lists / HNSW graph)"]
  IX --> SW["sweep the knob on DEV queries"]
  EX["exact search on DEV queries"] --> Q["quality bar: f = 0.99 of exact MRR@10 / nDCG@10"]
  SW --> Q
  Q --> FR["freeze the fastest config that clears the bar"]
  FR --> HO["run HELD-OUT queries once"]
  HO --> V1["verdict 1: is it faster?"]
  HO --> V2["verdict 2: is quality still non-inferior?"]
```
*Figure 1: the fixed-quality protocol — the knob is tuned against a quality bar on dev queries, frozen, and only then measured on held-out queries, which yields two independent verdicts. Source: drawn from the protocol described in Sladojević and Arsenović, 8 Dec 2026, https://arxiv.org/abs/2612.14076*

Freezing is what makes the second verdict meaningful, and it is also what lets a paper lose:

```scala
val dev     = Vector(1 -> 0.941, 2 -> 0.970, 4 -> 0.993, 8 -> 0.998)
val held    = Vector(1 -> 0.932, 2 -> 0.961, 4 -> 0.987, 8 -> 0.997)
val frozen  = dev.find(_._2 >= 0.99).map(_._1).get
val onHeld  = held.toMap.apply(frozen)
println(s"chosen on dev queries, then frozen: nprobe=$frozen")
println(f"same point on held-out queries    : f=$onHeld%.3f " +
        (if onHeld >= 0.99 then "-> non-inferior" else "-> FAILS the 0.99 bound"))
println(s"post-hoc best on held-out         : nprobe=${held.find(_._2 >= 0.99).map(_._1).get}")
```

```text
chosen on dev queries, then frozen: nprobe=4
same point on held-out queries    : f=0.987 -> FAILS the 0.99 bound
post-hoc best on held-out         : nprobe=8
```

The configuration that cleared 0.99 on dev lands at 0.987 on held-out and fails. Without the freeze you would have quietly reported `nprobe=8` and claimed the bound was met — which is precisely the step the paper says existing benchmarks skip.

### The system under test: a cascade in compressed space
`sweet-ANN`, the authors' system, is a binary cascade taken from their open-source `sweet-search` engine: each vector becomes a 512-bit **sign code** (one bit per dimension, the sign of the coordinate), candidates come from HNSW over those codes or an exact Hamming scan, survivors pass an int8 screen, and only the finalists are rescored in float16.

```mermaid
flowchart TD
  Q["query vector"] --> B["stage 1 — 512-bit sign codes, HNSW or exact Hamming scan: widest, cheapest per candidate"]
  B --> S["stage 2 — int8 screen: cheap approximate scores, most candidates dropped here"]
  S --> R["stage 3 — float16 rescoring of the finalists: narrow, precise, sets the final ranking"]
  R --> O["top-k returned"]
```
*Figure 2: the sweet-ANN cascade — candidates are generated in a compressed space and rescored in a more precise one. Adapted from Sladojević and Arsenović, "Evaluating Vector Search at Fixed Retrieval Quality", https://arxiv.org/html/2612.14076*

### What the benchmark found, and what it did not
The pre-registered replication at 0.5M–1M vectors with f = 0.99 beat the dev-fastest library in all six latency tests:

> "The ratios range from 1.45 to 2.83, with a geometric mean of 2.25 over the six tests."
> — Marko Sladojević and Marko Arsenović, *Evaluating Vector Search at Fixed Retrieval Quality: A Cross-Architecture CPU Benchmark of ANN Libraries*, 8 Dec 2026, https://arxiv.org/abs/2612.14076

With the index preloaded rather than left to the page cache the ratios were 1.41–2.75× (post hoc), and preloading costs about 5.4% extra query time (arXiv:2612.14076, 8 Dec 2026). But "faster **and** non-inferior" held together in only three of the six tests, all on MS MARCO; on CQADupStack non-inferiority failed. The comparison covered six libraries and 16 index families — FAISS, USearch, hnswlib, ScaNN, DiskANN and Intel SVS — across Intel Xeon 6975P-C, AMD EPYC 9R45 and AWS Graviton4, with CodeSearchNet, AdvTest, FiQA, Quora, CQADupStack and a 1M MS MARCO sample (arXiv:2612.14076, 8 Dec 2026).

The costs are stated plainly: at 1M vectors on Intel the process used 3.8 GiB, more than 15 of the 16 library points (1.1–4.1 GiB), and the single-threaded build took 5.6 hours; on the small code sets of 7k–22k vectors the dev-fastest library — usually FAISS binary flat — won 23 of 33 cells (arXiv:2612.14076, 8 Dec 2026). Scope is single-query, single-core latency only, nothing above 1M vectors, nothing about batched or multi-threaded search.

The sharpest number is an exploratory one: on the code sets, 9 of 22 distinct cascade operating points had recall@10 between 0.78 and 0.9 yet still kept 99% of exact retrieval quality (arXiv:2612.14076, 8 Dec 2026). Nine configurations a recall-based benchmark would have discarded were, for the user's ranking, fine. The lab below reproduces that effect from scratch.

Read the whole thing with the declaration in view:

> "M.S. wrote sweet-ANN, one of the tested systems (Section 1);"
> — Marko Sladojević and Marko Arsenović, *Evaluating Vector Search at Fixed Retrieval Quality: A Cross-Architecture CPU Benchmark of ANN Libraries*, 8 Dec 2026, https://arxiv.org/abs/2612.14076

The author of one contestant ran the contest. Pre-registration, the dev/held-out split and the published failures are the mitigation, and they are good ones — but the transferable asset here is the protocol, not the 2.25× figure. Take the method; re-measure the speed on your own corpus.

### Where this meets today's other lesson
An ANN index is a secondary index over embedding vectors: the primary key is the document id, and you are asking to be found by a value instead. Partitioning a vector store across nodes gives you the document-partitioned (local) index of DDIA ch. 6 — each shard indexes only its own vectors — so every query must fan out to every shard and merge, the scatter/gather read whose latency is set by the slowest responder, not the average one. The same shape appears inside a single index: `nprobe` IVF lists, or several HNSW entry points, are partitions probed in parallel, and the cost of raising the knob is the cost of widening a fan-out. A term-partitioned (global) index has no clean analogue here — there is no vocabulary to partition by — which is why vector search is stuck with fan-out.

## Lab
**Question: at which operating points does recall@10 condemn an index that has actually kept the quality its users see — and what does believing recall cost you in work per query?**

Everything is Scala 3, standard library only: 4,000 synthetic "embedding" vectors, an IVF-style index built with hand-written k-means, exact search as ground truth, and a sweep over `nprobe`.

### Step 1 — build a corpus with cluster structure and partition it
4,000 unit vectors in 24 dimensions drawn around 32 random centres (σ = 0.70, so clusters overlap, as real embeddings do), then 12 iterations of k-means to produce 32 IVF lists. A deterministic linear-congruential generator keeps every number reproducible.

### Step 2 — exact top-10 for one query, as ground truth
Score all 4,000 vectors, sort, take 10. The print also shows ranks 11–14, the near-ties waiting immediately behind the cut.

### Step 3 — sweep nprobe for that one query
Probe the `nprobe` lists whose centroid is nearest the query, score only their members, take the top 10. Print candidates scored, hits, recall@10, the summed score, and `f` — the share of the exact top-10's total score that survived.

### Step 3b — see the substitution that recall punishes
Print the exact and approximate top-10 side by side, name the ids that were missed and the ones that replaced them.

### Step 4 — repeat over 40 queries
Mean recall@10, mean `f`, worst-query `f`, and the share of queries clearing 0.99.

### Step 5 — count the cells recall would reject
400 (nprobe, query) cells; count those with recall@10 in [0.78, 0.90] that still kept f ≥ 0.99 — the paper's exploratory finding, reproduced.

### Step 6 — price the choice of metric
Compare the cheapest operating point that clears f ≥ 0.99 with the cheapest that clears recall@10 ≥ 0.99.

```scala
// file: Lab.scala
// Recall@10 and the share of retrieval quality you keep are two different numbers.

final class Lcg(private var s: Long):
  def nextDouble(): Double =
    s = s * 6364136223846793005L + 1442695040888963407L
    (s >>> 11).toDouble / (1L << 53).toDouble
  def gauss(): Double =
    val u1 = math.max(nextDouble(), 1e-12)
    val u2 = nextDouble()
    math.sqrt(-2.0 * math.log(u1)) * math.cos(2.0 * math.Pi * u2)

type Vec = Vector[Double]

def norm(v: Vec): Vec =
  val n = math.sqrt(v.map(x => x * x).sum)
  v.map(_ / n)

def dot(a: Vec, b: Vec): Double =
  var s = 0.0
  var i = 0
  while i < a.length do
    s += a(i) * b(i)
    i += 1
  s

@main def lab(): Unit =
  val dim = 24
  val n = 4000
  val parts = 32
  val sigma = 0.70
  val k = 10
  val rng = new Lcg(20261228L)

  val centers = Vector.fill(parts)(norm(Vector.fill(dim)(rng.gauss())))
  val corpus = Vector.tabulate(n) { i =>
    val c = centers(i % parts)
    norm(Vector.tabulate(dim)(j => c(j) + sigma * rng.gauss()))
  }

  var cents = Vector.tabulate(parts)(i => corpus(i))
  var assign = Vector.fill(n)(0)
  for _ <- 1 to 12 do
    assign = corpus.map(v => cents.indices.maxBy(kk => dot(v, cents(kk))))
    cents = cents.indices.toVector.map { kk =>
      val mem = corpus.indices.filter(assign(_) == kk)
      if mem.isEmpty then cents(kk)
      else norm(Vector.tabulate(dim)(j => mem.map(i => corpus(i)(j)).sum / mem.size))
    }
  val lists = cents.indices.toVector.map(kk => corpus.indices.filter(assign(_) == kk).toVector)

  println("== Step 1: the index ==")
  println(s"vectors=$n  dim=$dim  partitions=$parts  k=$k")
  println("list sizes: " + lists.map(_.size).mkString(" "))
  println()

  val nq = 40
  val queries = Vector.tabulate(nq)(q =>
    norm(Vector.tabulate(dim)(j => corpus((q * 59) % n)(j) + 0.55 * rng.gauss())))

  def exactTop(q: Vec): Vector[(Int, Double)] =
    corpus.indices.toVector.map(i => (i, dot(q, corpus(i)))).sortBy(-_._2).take(k)

  def approxTop(q: Vec, nprobe: Int): (Vector[(Int, Double)], Int) =
    val order = cents.indices.toVector.sortBy(kk => -dot(q, cents(kk))).take(nprobe)
    val cand = order.flatMap(lists)
    (cand.map(i => (i, dot(q, corpus(i)))).sortBy(-_._2).take(k), cand.size)

  println("== Step 2: query #1, exact top-10 (the ground truth) ==")
  val q1 = queries(0)
  val ex1 = exactTop(q1)
  println(f"${"rank"}%5s${"id"}%6s${"score"}%9s${"list"}%6s")
  for ((id, s), r) <- ex1.zipWithIndex do
    println(f"${r + 1}%5d$id%6d$s%9.4f${assign(id)}%6d")
  println(f"sum of exact top-10 scores = ${ex1.map(_._2).sum}%.4f")
  val tail1 = corpus.indices.toVector.map(i => dot(q1, corpus(i))).sorted.reverse.slice(10, 14)
  println("ranks 11..14 (the near-ties waiting behind): " + tail1.map(s => f"$s%.4f").mkString(" "))
  println()

  val probes = Vector(1, 2, 3, 4, 6, 8, 12, 16, 24, 32)
  println("== Step 3: query #1 per operating point ==")
  println(f"${"nprobe"}%7s${"cand"}%6s${"hits"}%6s${"recall@10"}%11s${"sumScore"}%10s${"f"}%8s")
  val exSum1 = ex1.map(_._2).sum
  val exIds1 = ex1.map(_._1).toSet
  for p <- probes do
    val (res, cand) = approxTop(q1, p)
    val hits = res.map(_._1).count(exIds1.contains)
    println(f"$p%7d$cand%6d$hits%6d${hits / 10.0}%11.3f${res.map(_._2).sum}%10.4f${res.map(_._2).sum / exSum1}%8.4f")
  println()

  println("== Step 3b: nprobe=12 for query #1, side by side with the truth ==")
  val (res12, _) = approxTop(q1, 12)
  println(f"${"rank"}%5s${"exact id"}%9s${"score"}%9s   ${"returned id"}%12s${"score"}%9s   note")
  for r <- 0 until k do
    val (eid, es) = ex1(r)
    val (aid, as) = res12(r)
    val note = if eid == aid then "same" else if exIds1.contains(aid) then "exact hit, moved" else "SUBSTITUTE"
    println(f"${r + 1}%5d$eid%9d$es%9.4f   $aid%12d$as%9.4f   $note")
  val missed = ex1.map(_._1).filterNot(res12.map(_._1).toSet.contains)
  val extra = res12.map(_._1).filterNot(exIds1.contains)
  println("missed exact ids   : " + missed.map(i => f"$i (${dot(q1, corpus(i))}%.4f, list ${assign(i)})").mkString(", "))
  println("substituted instead: " + extra.map(i => f"$i (${dot(q1, corpus(i))}%.4f, list ${assign(i)})").mkString(", "))
  println(f"score lost = ${missed.map(i => dot(q1, corpus(i))).sum - extra.map(i => dot(q1, corpus(i))).sum}%.4f" +
          f"  of ${exSum1}%.4f  ->  f = ${res12.map(_._2).sum / exSum1}%.4f, recall@10 = ${res12.map(_._1).count(exIds1.contains) / 10.0}%.2f")
  println()

  println(s"== Step 4: averaged over $nq queries ==")
  println(f"${"nprobe"}%7s${"cand"}%7s${"recall@10"}%11s${"f(mean)"}%10s${"f(min)"}%9s${"f>=0.99"}%9s")
  val exAll = queries.map(exactTop)
  val cells = scala.collection.mutable.ArrayBuffer[(Int, Int, Double, Double)]()
  val rows = probes.map { p =>
    val per = queries.indices.toVector.map { qi =>
      val ex = exAll(qi)
      val (res, cand) = approxTop(queries(qi), p)
      val ids = ex.map(_._1).toSet
      val rec = res.map(_._1).count(ids.contains).toDouble / k
      val f = res.map(_._2).sum / ex.map(_._2).sum
      cells += ((p, qi, rec, f))
      (rec, f, cand)
    }
    val rec = per.map(_._1).sum / nq
    val fm = per.map(_._2).sum / nq
    val fmin = per.map(_._2).min
    val share = per.count(_._2 >= 0.99).toDouble / nq
    val cand = per.map(_._3).sum.toDouble / nq
    println(f"$p%7d$cand%7.1f$rec%11.3f$fm%10.4f$fmin%9.4f${share * 100}%8.1f%%")
    (p, cand, rec, fm, fmin, share)
  }
  println()

  println("== Step 5: cells where recall@10 condemns a point that kept the quality ==")
  val band = cells.filter((_, _, r, f) => r >= 0.78 && r <= 0.9 && f >= 0.99)
  val total = cells.size
  println(f"(nprobe, query) cells measured            : $total")
  println(f"cells with recall@10 in [0.78, 0.90]      : ${cells.count((_, _, r, _) => r >= 0.78 && r <= 0.9)}")
  println(f"...of those, cells that still kept f>=0.99: ${band.size}")
  println("first ten such cells:")
  for (p, qi, r, f) <- band.take(10) do
    println(f"  nprobe=$p%-3d query #${qi + 1}%-3d recall@10=$r%.2f  f=$f%.4f")
  println()

  println("== Step 6: what the choice of metric costs ==")
  val cf = rows.find(_._4 >= 0.99)
  val cr = rows.find(_._3 >= 0.99)
  for (p, cand, rec, fm, _, _) <- cf do
    println(f"cheapest point with f>=0.99      : nprobe=$p%2d  $cand%6.1f vectors scored (${100.0 * cand / n}%.1f%% of corpus)  recall@10=$rec%.3f")
  for (p, cand, rec, fm, _, _) <- cr do
    println(f"cheapest point with recall>=0.99 : nprobe=$p%2d  $cand%6.1f vectors scored (${100.0 * cand / n}%.1f%% of corpus)  f=$fm%.4f")
  for ((_, c1, _, _, _, _) <- cf; (_, c2, _, _, _, _) <- cr)
    println(f"tuning on recall instead of quality scores ${c2 / c1}%.2fx more vectors per query")
```

Run it with `python3 dojo/engine/run_lab.py 2026-12-28-2`:

```text
== Step 1: the index ==
vectors=4000  dim=24  partitions=32  k=10
list sizes: 109 117 133 131 149 133 119 103 126 130 122 130 122 122 126 118 117 129 114 110 140 112 126 134 127 125 139 136 120 132 129 120

== Step 2: query #1, exact top-10 (the ground truth) ==
 rank    id    score  list
    1  2672   0.7923    11
    2  1254   0.6405    14
    3  2545   0.6365    17
    4   656   0.6332    14
    5  1295   0.6004    22
    6   338   0.5988    21
    7  1936   0.5855    30
    8  1488   0.5763    21
    9  1131   0.5528    11
   10  2947   0.5525     6
sum of exact top-10 scores = 6.1688
ranks 11..14 (the near-ties waiting behind): 0.5397 0.5365 0.5315 0.5281

== Step 3: query #1 per operating point ==
 nprobe  cand  hits  recall@10  sumScore       f
      1   109     0      0.000    4.7404  0.7685
      2   221     2      0.200    5.2241  0.8469
      3   347     4      0.400    5.5480  0.8994
      4   476     5      0.500    5.6869  0.9219
      6   724     7      0.700    5.8141  0.9425
      8   976     9      0.900    6.1049  0.9896
     12  1469     9      0.900    6.1081  0.9902
     16  1984     9      0.900    6.1081  0.9902
     24  3014    10      1.000    6.1688  1.0000
     32  4000    10      1.000    6.1688  1.0000

== Step 3b: nprobe=12 for query #1, side by side with the truth ==
 rank exact id    score    returned id    score   note
    1     2672   0.7923           2672   0.7923   same
    2     1254   0.6405           1254   0.6405   same
    3     2545   0.6365           2545   0.6365   same
    4      656   0.6332            656   0.6332   same
    5     1295   0.6004            338   0.5988   exact hit, moved
    6      338   0.5988           1936   0.5855   exact hit, moved
    7     1936   0.5855           1488   0.5763   exact hit, moved
    8     1488   0.5763           1131   0.5528   exact hit, moved
    9     1131   0.5528           2947   0.5525   exact hit, moved
   10     2947   0.5525           1680   0.5397   SUBSTITUTE
missed exact ids   : 1295 (0.6004, list 22)
substituted instead: 1680 (0.5397, list 5)
score lost = 0.0607  of 6.1688  ->  f = 0.9902, recall@10 = 0.90

== Step 4: averaged over 40 queries ==
 nprobe   cand  recall@10   f(mean)   f(min)  f>=0.99
      1  124.9      0.242    0.8582   0.7600     0.0%
      2  248.3      0.408    0.9180   0.8266     0.0%
      3  375.9      0.515    0.9433   0.8479     2.5%
      4  498.0      0.618    0.9598   0.8671    10.0%
      6  744.5      0.735    0.9743   0.9014    25.0%
      8  994.3      0.815    0.9849   0.9453    45.0%
     12 1492.1      0.910    0.9947   0.9795    75.0%
     16 1993.1      0.947    0.9972   0.9879    87.5%
     24 2996.7      0.995    0.9997   0.9899    97.5%
     32 4000.0      1.000    1.0000   1.0000   100.0%

== Step 5: cells where recall@10 condemns a point that kept the quality ==
(nprobe, query) cells measured            : 400
cells with recall@10 in [0.78, 0.90]      : 84
...of those, cells that still kept f>=0.99: 44
first ten such cells:
  nprobe=4   query #12  recall@10=0.80  f=0.9952
  nprobe=4   query #30  recall@10=0.80  f=0.9913
  nprobe=6   query #2   recall@10=0.90  f=0.9945
  nprobe=6   query #5   recall@10=0.90  f=0.9981
  nprobe=6   query #7   recall@10=0.90  f=0.9917
  nprobe=6   query #12  recall@10=0.90  f=0.9968
  nprobe=6   query #15  recall@10=0.90  f=0.9999
  nprobe=6   query #29  recall@10=0.90  f=0.9998
  nprobe=6   query #30  recall@10=0.90  f=0.9955
  nprobe=8   query #2   recall@10=0.90  f=0.9945

== Step 6: what the choice of metric costs ==
cheapest point with f>=0.99      : nprobe=12  1492.1 vectors scored (37.3% of corpus)  recall@10=0.910
cheapest point with recall>=0.99 : nprobe=24  2996.7 vectors scored (74.9% of corpus)  f=0.9997
tuning on recall instead of quality scores 2.01x more vectors per query
```

![recall@10 and the retained quality fraction f against nprobe, with the 0.99 bound marked](assets/2026-12-28-2-chart-1.png)

*Figure 3: the two metrics plotted against the same knob. At nprobe=12 recall@10 is 0.910 while mean f is 0.9947 — a recall-based bar of 0.99 rejects a point that kept 99.5% of the quality. Generated from the Step 4 output above.*

### Reading the output

**Step 2 — the ground truth and the near-ties.** `score` is cosine similarity (higher is better, 1.0 = identical direction); `list` is the IVF partition the vector was assigned to. The exact top-10 for query #1 spans six different partitions (11, 14, 17, 22, 10, 21, 30, 6), which is why a small `nprobe` cannot possibly return all of them. The scores immediately behind the cut — 0.5397, 0.5365, 0.5315, 0.5281 — sit within 2.3% of the 10th-placed 0.5525.

**Verdict: the corpus is dense near the top, so a missed neighbour is replaced by something nearly as good. That is the whole mechanism.**

**Step 3 and 3b — one query, one operating point traced.** Columns: `cand` = vectors actually scored, `hits` = how many of the exact top-10 ids came back, `recall@10` = hits/10, `sumScore` = total similarity of what was returned, `f` = sumScore ÷ the exact top-10's 6.1688. Higher is better everywhere.

| nprobe | cand | hits | recall@10 | sumScore | f |
|---:|---:|---:|---:|---:|---:|
| 1 | 109 | 0 | 0.000 | 4.7404 | 0.7685 |
| 4 | 476 | 5 | 0.500 | 5.6869 | 0.9219 |
| 8 | 976 | 9 | 0.900 | 6.1049 | 0.9896 |
| 12 | 1469 | 9 | 0.900 | 6.1081 | 0.9902 |
| 24 | 3014 | 10 | 1.000 | 6.1688 | 1.0000 |

Trace the `nprobe = 12` row. Nine of the ten exact ids came back, so recall@10 = 9 ÷ 10 = 0.900. The one that did not is id 1295, score 0.6004, which lives in list 22 — not among the 12 centroids nearest this query. In its place the index returned id 1680, score 0.5397, from list 5. The arithmetic of the loss: 0.6004 − 0.5397 = 0.0607 of score given up out of the exact total 6.1688, so the returned total is 6.1688 − 0.0607 = 6.1081, and f = 6.1081 ÷ 6.1688 = 0.99016. One tenth of the ids lost; one hundredth of the quality lost.

**Verdict: recall@10 = 0.900 and f = 0.9902 describe the same result, and they disagree about whether it is acceptable at a 0.99 bar.**

**Step 4 — the same split across 40 queries.** `f(min)` is the worst single query, the number that decides non-inferiority rather than the mean.

| nprobe | cand | recall@10 | f (mean) | f (min) | queries with f ≥ 0.99 |
|---:|---:|---:|---:|---:|---:|
| 4 | 498.0 | 0.618 | 0.9598 | 0.8671 | 10.0% |
| 8 | 994.3 | 0.815 | 0.9849 | 0.9453 | 45.0% |
| 12 | 1492.1 | 0.910 | 0.9947 | 0.9795 | 75.0% |
| 16 | 1993.1 | 0.947 | 0.9972 | 0.9879 | 87.5% |
| 24 | 2996.7 | 0.995 | 0.9997 | 0.9899 | 97.5% |

At nprobe = 8 the index loses 18.5% of the exact ids (recall 0.815) and 1.5% of the quality (f 0.9849). The gap between `f(mean)` 0.9947 and `f(min)` 0.9795 at nprobe = 12 is the reason the paper tests non-inferiority on held-out queries instead of quoting an average: a mean that clears the bar can hide queries that do not.

**Verdict: across the sweep, recall@10 moves roughly ten times as far as f does, so the two metrics choose different operating points.**

**Step 5 — the paper's finding, reproduced.** Of 400 (nprobe, query) cells, 84 had recall@10 in [0.78, 0.90]; 44 of those 84 — 52% — still kept f ≥ 0.99. The paper reports 9 of 22 distinct cascade operating points in the same recall band keeping 99% of exact retrieval quality (arXiv:2612.14076, 8 Dec 2026); the effect reproduces on synthetic data because it is a property of dense embedding spaces, not of their cascade.

**Verdict: "recall@10 below 0.9" is not evidence of a bad index. It is evidence of near-ties.**

![vectors scored per query at each nprobe, from 125 at nprobe=1 to 4000 at nprobe=32](assets/2026-12-28-2-chart-2.png)

*Figure 4: the cost side of the same sweep. The cheapest point clearing f ≥ 0.99 scores 1,492 vectors per query; the cheapest clearing recall@10 ≥ 0.99 scores 2,997. Generated from the Step 4 and Step 6 output above.*

**Step 6 — what the metric costs.** Tuning to f ≥ 0.99 picks nprobe = 12: 1,492 vectors scored per query, 37.3% of the corpus. Tuning to recall@10 ≥ 0.99 picks nprobe = 24: 2,997 vectors, 74.9% of the corpus. 2996.7 ÷ 1492.1 = 2.01.

**Verdict: on this corpus, choosing the operating point by recall rather than by retained quality doubles the work per query for a ranking the user cannot tell apart.**

### Cause → consequence
1. **Cause.** Embedding spaces are dense: around any query, many vectors sit within a hair's breadth of each other in similarity (Step 2: ranks 11–14 within 2.3% of rank 10).
2. **Mechanism.** An approximate index that skips a partition misses specific ids, but fills their slots from that near-tie pool, so the identity loss is large and the score loss is small (Step 3b: id 1295 at 0.6004 replaced by id 1680 at 0.5397, −0.0607 out of 6.1688).
3. **Consequence.** Recall@10 and retained quality diverge by an order of magnitude (Step 4: at nprobe = 8, 18.5% of ids lost, 1.5% of quality lost), and a 0.99 bar on the wrong one rejects operating points that are fine (Step 5: 44 of 84 cells).
4. **In practice.** When you tune the ANN knob in a retrieval service, define the bar as a fraction of what exact search scores on the ranking metric your application already reports — then pick the point on a dev query set, freeze it, and verify once on held-out traffic. On this corpus that is worth 2× in vectors scored per query; in a sharded store, where every query fans out to every shard, it is 2× on the slowest shard's work, which is what your p99 is made of.

## Self-check
1. An index returns ten documents for a query; nine of them are in exact search's top 10 but the order is shuffled. What does recall@10 say, and why can nDCG@10 disagree? <details><summary>Answer</summary>Recall@10 = 0.9 — it counts ids, and order is invisible to it. nDCG@10 discounts each document's relevance by the log of its rank, so moving a highly relevant document from rank 1 to rank 7 costs real gain even though no id was lost. Recall can be too generous (wrong order, perfect ids) as well as too harsh (near-tie substitutions), which is the paper's "misjudges in both directions".</details>
2. Why does the protocol insist the operating point is chosen on dev queries and frozen before the held-out run, rather than reporting the best configuration found on the full query set? <details><summary>Answer</summary>Because a configuration selected after seeing the measured queries is fitted to them: the reported quality is the maximum over many knob settings, which is biased upward, and the comparison becomes "whose sweep got luckier". Freezing turns the held-out run into a real test that the paper can fail — and it did: the frozen points were faster and non-inferior together in only three of six tests, with non-inferiority failing on CQADupStack (arXiv:2612.14076, 8 Dec 2026). The lab's dev/held-out snippet shows the same mechanism: nprobe = 4 cleared 0.99 on dev and landed at 0.987 on held-out.</details>
3. The paper's first author wrote one of the six compared systems. Which specific claim does that put most at risk, and what in the method limits the damage? <details><summary>Answer</summary>The latency ratios (1.45–2.83×, geometric mean 2.25) are most at risk, because the opposing libraries' configurations, build parameters and compilation flags were all chosen by the same party that tuned the winner, and the hardware grid was theirs. Pre-registration of the replication, the dev/held-out freeze, published negative results (non-inferiority failing on CQADupStack, 23 of 33 small-set cells lost to FAISS binary flat) and the explicit conflict-of-interest declaration limit the damage. The reusable part is the fixed-quality protocol, which you can apply to your own corpus without trusting anyone's speed numbers.</details>

## Sources
- [Evaluating Vector Search at Fixed Retrieval Quality: A Cross-Architecture CPU Benchmark of ANN Libraries](https://arxiv.org/abs/2612.14076) — Marko Sladojević and Marko Arsenović, Faculty of Technical Sciences, University of Novi Sad, submitted 8 Dec 2026 (cs.IR, cs.DB, cs.PF). The abstract page supplied the title, authors, subjects, date, the 99%-of-exact-MRR@10/nDCG@10 definition of the quality bar, and all five quoted passages; accessed 2026-12-28.
- [Full text (HTML)](https://arxiv.org/html/2612.14076) — same authors, 8 Dec 2026. Source of the cascade structure replicated in Figure 2 (512-bit sign codes, HNSW or exact Hamming scan, int8 screen, float16 rescoring), the replication ratios, the memory and build-time figures, the small-corpus results and the stated scope limits; accessed 2026-12-28.
- Martin Kleppmann, *Designing Data-Intensive Applications*, ch. 6 "Partitioning" — the document-partitioned (local) versus term-partitioned (global) secondary-index distinction and the scatter/gather read pattern used in the closing section of "The idea".
