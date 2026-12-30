---
id: 2026-12-30-1
date: 2026-12-30
day: 69
slot: core
track: ai-ml
domain: ai-ml
rung: ai-ml-20
level: I
title: Embeddings and representation learning
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-30T07:01:01Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Jay Alammar — The Illustrated Word2vec
  url: https://jalammar.github.io/illustrated-word2vec/
- title: StatQuest — Word Embedding and Word2Vec
  url: https://statquest.org/video-index/
- title: Mikolov et al. — Efficient Estimation of Word Representations in Vector Space (2013)
  url: https://arxiv.org/abs/1301.3781
---
# Embeddings and representation learning

> AI / ML foundations · Intermediate · ~25 min · rung 20 of 38 · needs: Dot products and similarity (ai-ml-05); Tensors and autograd with candle: a training loop in Rust (ai-ml-14)

## Why this matters
Every model you put behind an endpoint — a recommender, a retrieval index, an LLM — starts by turning a discrete id into a row of a matrix, and that matrix is the only place in the system where "similar" is defined. Once you see that the row is a plain lookup, and that its numbers were learned as a by-product of a prediction task nobody cares about, you can reason about why a RAG query returns the wrong chunk, why a cold-start user id is useless, and what buying 1536 dimensions instead of 384 actually costs. It is also the layer immediately beneath attention, the next rung.

## The idea

### A one-hot vector times a matrix is a row lookup

Give a vocabulary of `V` symbols the ids `0 … V-1` and write symbol `i` as a **one-hot** vector: length `V`, a 1 at position `i`, zeros elsewhere. The two operations here are the dot product `a · b = Σ aᵢbᵢ` and the cosine `cos(a, b) = (a · b) / (‖a‖ ‖b‖)` — 1 when two vectors point the same way, 0 when orthogonal. For one-hots the answer never varies: two *different* symbols have dot product 0, so "cat" is exactly as far from "dog" as from "bytecode".

An **embedding** replaces that with a dense matrix `E` of shape `V × D`, `D ≪ V`, representing symbol `i` by row `E[i]` — `D` numbers the model is free to choose, so cosine can take any value in [-1, 1]. The fact that makes it cheap: multiplying a one-hot by `E` *is* selecting a row.

```scala
val W = Array.tabulate(5, 4)((r, c) => (r * 4 + c + 1).toDouble / 10.0)
val oneHot = Array[Double](0, 0, 0, 1, 0)
val mult = Array.tabulate(4)(c => (0 until 5).map(r => oneHot(r) * W(r)(c)).sum)
println(s"one-hot x W : ${mult.mkString("[", ", ", "]")}")
println(s"W(3)        : ${W(3).mkString("[", ", ", "]")}")
println(s"identical   : ${mult.sameElements(W(3))}")
```

```text
one-hot x W : [1.3, 1.4, 1.5, 1.6]
W(3)        : [1.3, 1.4, 1.5, 1.6]
identical   : true
```

Same four numbers, but the first path did 20 multiplications, 15 of them by zero. That is why `candle_nn::Embedding` and every LLM's token-embedding layer are an index-select on a weight matrix, not a matmul — and the layer is still linear for gradients: autograd pushes the loss gradient into the rows looked up and leaves the rest untouched.

```mermaid
flowchart TD
  A["token id 3, the word 'king'"] --> B["one-hot vector, length V"]
  B --> C["multiply by E, shape V x D"]
  A --> E["index_select on E, the implementation"]
  C --> D["row E[3]: D learned numbers"]
  E --> D
```

*Figure 1: the embedding layer — the left branch is the definition, the right branch is the implementation, and both end at the same row. Source: Alammar, "The Illustrated Word2vec", section "Word Embeddings", https://jalammar.github.io/illustrated-word2vec/.*

The lab's 49-word vocabulary needs 2401 numbers one-hot against 784 embedded; a 30k-token vocabulary needs 900 million against 11.5 million at `D = 384`.

### The table is learned by a prediction task you throw away

Nobody labels word vectors. The **distributional hypothesis** says you do not have to: a word's meaning is carried by the company it keeps, so words appearing in the same contexts should get similar rows. Word2vec turns that into supervision raw text generates for free — pick a word, look at the words in a window around it, predict one from the other. The vectors are the weights; the prediction head is thrown away.

**CBOW** averages the surrounding words' embeddings and predicts the middle one; the paper calls it "a bag-of-words model as the order of words in the history does not influence the projection" (Mikolov et al. 2013, §3.1).

**Skip-gram** runs it backwards: from the current word, predict each word in the window — "it tries to maximize classification of a word based on another word in the same sentence" (Mikolov et al. 2013, §3.2); Alammar puts it as "…this other architecture tries to guess neighboring words using the current word" ("The Illustrated Word2vec", section "Skipgram"). Window size sets the flavour: ±2 pushes towards syntactic substitutability, ±10 towards topical relatedness.

```mermaid
flowchart TD
  subgraph CBOW["CBOW: context predicts the word"]
    c1["w(t-2)"] --> S["SUM: average of the context rows"]
    c2["w(t-1)"] --> S
    c3["w(t+1)"] --> S
    c4["w(t+2)"] --> S
    S --> O["softmax over V, predict w(t)"]
  end
  subgraph SG["Skip-gram: the word predicts its context"]
    W["w(t)"] --> P["its row of E, D numbers"]
    P --> p1["predict w(t-2)"]
    P --> p2["predict w(t-1)"]
    P --> p3["predict w(t+1)"]
    P --> p4["predict w(t+2)"]
  end
  CBOW ~~~ SG
```

*Figure 2: the two architectures, whose own caption reads "The CBOW architecture predicts the current word based on the context, and the Skip-gram predicts surrounding words given the current word." Adapted from Mikolov et al., Efficient Estimation of Word Representations in Vector Space, Figure 1, https://arxiv.org/abs/1301.3781.*

Done literally, the prediction is a softmax over the whole vocabulary — one score per known word, per pair. Alammar is blunt: "The third step is very expensive from a computational point of view." (section "Negative Sampling"). **Negative sampling** changes the question to *is this pair a real neighbour?* Each true `(centre, context)` pair gets label 1 and `k` randomly drawn words — 5 in the lab — get label 0 against the same centre, so the softmax over `V` collapses into `1 + k` logistic regressions. Negatives come from unigram frequency raised to the power 3/4, which pulls "the" down without silencing it.

### Vector arithmetic, and where it stops working

Offsets between rows sometimes mean something. The paper's test: given *big → biggest*, find what stands to *small* as *biggest* stands to *big*, by computing `vector("biggest") − vector("big") + vector("small")` and taking the nearest row.

> "When the word vectors are well trained, it is possible to find the correct answer (word smallest) using this method."
> — Mikolov et al., *Efficient Estimation of Word Representations in Vector Space*, §4, 2013, https://ar5iv.labs.arxiv.org/html/1301.3781

The same trick gives `vector("King") − vector("Man") + vector("Woman") ≈ vector("Queen")`. What that sentence hides: the search *excludes the three input words*, and grades on exact matches. Accuracy is far from total — with 640-dimensional vectors trained on the same data, Table 3 reports CBOW at 24% semantic / 64% syntactic and skip-gram at 55% / 59% (Mikolov et al. 2013, §4.3, Table 3); syntactic offsets are learned far more reliably than semantic ones.

On a small corpus it fails outright:

```scala
// fragment from Lab.scala, part 6: cen is the trained embedding table
val target = Array.tabulate(D)(d =>
  cen(idx("cat"))(d) - cen(idx("dog"))(d) + cen(idx("actor"))(d))
val best = content.map(w => (w, cosine(target, cen(idx(w))))).sortBy(-_._2)
println(s"cat - dog + actor ~ ? : ${best.take(3).map((w, s) => f"$w ${s}%.2f").mkString(", ")}")
```

```text
cat - dog + actor ~ ? : actor 0.99, cluster 0.98, stream 0.82
```

The answer is `actor` itself: `cat − dog` is almost the zero vector, because this corpus makes cat and dog perfectly interchangeable, so there is no "cat-ness minus dog-ness" direction to add. Analogy arithmetic is a property of a well-trained space, not of embeddings as such.

```mermaid
flowchart LR
  M["man"] -- "offset v" --> WO["woman"]
  K["king"] -- "the same offset v" --> Q["nearest row: queen"]
```

*Figure 3: the parallelogram the analogy test assumes. Adapted from Mikolov et al., Efficient Estimation of Word Representations in Vector Space, §4, https://arxiv.org/abs/1301.3781.*

### One vector per word is not enough: contextual embeddings

A word2vec table has one row per word *type*. Every sense of "stream" — a river, an Akka source, a Kafka topic — shares it, so the row lands between the senses. The lab plants this: "stream" occurs in both runtime and river sentences and ends at mean cosine 0.84 to the runtime words and 0.71 to the city words, while single-sense "actor" sits at 0.39 to the cities. The fix that defines modern NLP: make the representation depend on the sentence.

> "…a representation that is a function of the entire input sentence"
> — Matthew E. Peters et al., *Deep contextualized word representations*, §1, 2018, https://ar5iv.labs.arxiv.org/html/1802.05365

In a Transformer this is free: the token-embedding table is still a static lookup, but every layer rewrites each token's vector using the other tokens, so the hidden state for "stream" differs between "the stream flooded" and "the stream back-pressures" — which is how the model captures "how these uses vary across linguistic contexts (i.e., to model polysemy)" (Peters et al. 2018, abstract). Static vectors are the input; contextual embeddings are the output.

### Sentence embeddings, dimensionality and normalisation

For search you want one vector per *chunk*. A sentence-embedding model is a small Transformer plus pooling: a mean over the token hidden states (masking padding), then L2 normalisation. The workhorse states its own shape — "It maps sentences & paragraphs to a 384 dimensional dense vector space" (sentence-transformers, *all-MiniLM-L6-v2* model card, https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2). Two details decide whether retrieval works. Truncation: the card says "By default, input text longer than 256 word pieces is truncated." — feed it a 2000-token document and you embedded the first paragraph and dropped the rest, the commonest cause of "my RAG cannot find what is in the document". Normalisation: once every vector has length 1, `a · b = cos(a, b)`, so an index ranks by plain inner product.

**The trade-off.** Both are wins until they are not. Normalising discards whatever the model encoded in vector *length* — for several models, how specific or frequent the text is. And `D` multiplies cost directly: a million chunks at 384 float32 dimensions is 1.5 GB of raw vectors, at 1536 it is 6.1 GB, with index build and brute-force scan scaling the same way, while quality usually improves far less than 4×. Pick the smallest `D` that still separates *your* corpus, and measure that separation rather than assume it — which is what the lab does.

## Lab

**The question:** does a prediction task that never mentions meaning — "is this word a real neighbour of that one?" — produce vectors whose cosine similarity separates three groups of words that share nothing but their company, and what happens to a word that belongs to two groups at once?

One Scala 3 script, standard library only, about ten seconds. Save it as `Lab.scala` and run `scala Lab.scala`, or `python3 dojo/engine/run_lab.py 2026-12-30-1`.

### Step 1 — prove the embedding layer is a lookup

Build a 5 × 4 matrix with known entries, multiply a one-hot for id 3 by it, and compare with row 3.

### Step 2 — build a corpus with planted distributional structure

Three groups of three words — `cat dog fox`, `actor stream cluster`, `kyiv berlin lviv` — are slotted into five sentence templates each. Within a group the words are perfectly interchangeable; across groups they never share a template. One extra trick: three more sentences put **stream** into the *river* templates as well, so it has two senses. The script prints the vocabulary size, the table sizes, and the first `(centre, context)` pairs from a ±2 window.

### Step 3 — train skip-gram with negative sampling by hand

Two tables, `cen` (the embeddings you keep) and `ctx` (the throw-away output vectors). For each pair: one positive with label 1 and five negatives drawn from the frequency³ᐟ⁴ table with label 0; loss `−log σ(v·u)` for the positive and `−log(1 − σ(v·u))` for each negative; gradient `(σ(v·u) − label)` times the other vector; plain SGD at learning rate 0.05 for 100 epochs. The mean loss per pair is printed every 10 epochs.

### Step 4 — read the geometry

The full 9 × 9 cosine matrix between the content words, then the mean in-group and cross-group cosine, then the nearest neighbours of each word and the analogy attempt.

Step 5 then repeats the measurement with a real sentence-embedding model, in Rust; it needs the Hugging Face Hub, so run that one on the Mac.

```scala
// file: Lab.scala

/** A deterministic linear congruential generator, so every run prints the same numbers. */
final class Rng(private var s: Long):
  def nextInt(bound: Int): Int =
    s = (s * 6364136223846793005L + 1442695040888963407L)
    (((s >>> 33).toInt % bound) + bound) % bound
  def nextDouble(): Double =
    s = (s * 6364136223846793005L + 1442695040888963407L)
    ((s >>> 11) & ((1L << 52) - 1)).toDouble / (1L << 52).toDouble

type Vec = Array[Double]

def dot(a: Vec, b: Vec): Double =
  var i = 0; var acc = 0.0
  while i < a.length do { acc += a(i) * b(i); i += 1 }
  acc

def norm(a: Vec): Double = math.sqrt(dot(a, a))
def cosine(a: Vec, b: Vec): Double =
  val d = norm(a) * norm(b)
  if d == 0.0 then 0.0 else dot(a, b) / d

def sigmoid(x: Double): Double = 1.0 / (1.0 + math.exp(-x))

// ---------------------------------------------------------------- the corpus
// Nine content words in three groups. Each group's words are slotted into the
// SAME sentence templates, so the groups differ only by the company they keep.
val templates: List[(String, List[String])] = List(
  "animals" -> List("the X drinks water", "a X sleeps all day", "my X eats every morning",
                    "that X runs in the yard", "a X hunts at night"),
  "runtime" -> List("the X handles messages", "a X runs on the jvm", "my X scales under load",
                    "that X restarts on failure", "a X buffers in memory"),
  "cities"  -> List("the X sits on a river", "a X hosts many people", "my X grows every year",
                    "that X votes in spring", "a X floods in autumn")
)
val groups: Map[String, List[String]] = Map(
  "animals" -> List("cat", "dog", "fox"),
  "runtime" -> List("actor", "stream", "cluster"),
  "cities"  -> List("kyiv", "berlin", "lviv")
)
val content: List[String] = List("cat", "dog", "fox", "actor", "stream", "cluster",
                                 "kyiv", "berlin", "lviv")

/** "stream" is deliberately ambiguous: it also appears in the river sentences. */
val ambiguous: List[String] = List(
  "the stream floods in autumn", "a stream sits on a river", "that stream grows every year"
)

val corpus: List[Array[String]] =
  (for
    (g, tpls) <- templates
    w <- groups(g)
    t <- tpls
  yield t.replace("X", w).split(" ")) ++ ambiguous.map(_.split(" "))

val vocab: Array[String] = corpus.flatten.distinct.sorted.toArray
val idx: Map[String, Int] = vocab.zipWithIndex.toMap
val V = vocab.length
val D = 16
val WINDOW = 2
val NEG = 5
val LR = 0.05
val EPOCHS = 100

/** (centre, context) pairs inside a +/-2 window, both directions. */
val pairs: Array[(Int, Int)] =
  (for
    sent <- corpus
    (c, i) <- sent.zipWithIndex
    j <- (i - WINDOW) to (i + WINDOW)
    if j >= 0 && j < sent.length && j != i
  yield (idx(c), idx(sent(j)))).toArray

/** Negative-sampling distribution: unigram counts raised to 3/4, as in word2vec. */
val negTable: Array[Int] =
  val counts = Array.fill(V)(0.0)
  corpus.foreach(_.foreach(w => counts(idx(w)) += 1.0))
  val p = counts.map(c => math.pow(c, 0.75))
  val total = p.sum
  val table = Array.ofDim[Int](10000)
  var k = 0; var acc = 0.0
  for w <- 0 until V do
    acc += p(w) / total
    while k < (acc * 10000).toInt && k < 10000 do { table(k) = w; k += 1 }
  while k < 10000 do { table(k) = V - 1; k += 1 }
  table

@main def lab(): Unit =
  val rng = new Rng(20261230L)

  println("== 1: an embedding layer is one-hot x matrix, i.e. a row lookup ==")
  val W = Array.tabulate(5, 4)((r, c) => (r * 4 + c + 1).toDouble / 10.0)
  val oneHot = Array[Double](0, 0, 0, 1, 0)
  val mult = Array.tabulate(4)(c => (0 until 5).map(r => oneHot(r) * W(r)(c)).sum)
  println(s"1 one-hot for id 3                        : ${oneHot.mkString("[", ", ", "]")}")
  println(s"1 one-hot x W  (matrix multiply, 20 mults): ${mult.mkString("[", ", ", "]")}")
  println(s"1 W(3)         (lookup, 0 mults)          : ${W(3).mkString("[", ", ", "]")}")
  println(s"1 identical                               : ${mult.sameElements(W(3))}")

  println()
  println("== 2: the corpus, the vocabulary and the (centre, context) pairs ==")
  println(s"2 sentences                               : ${corpus.length}")
  println(s"2 vocabulary size V                       : $V")
  println(s"2 embedding dimension D                   : $D")
  println(s"2 one-hot table would be V x V            : ${V * V} numbers")
  println(s"2 embedding table is V x D                : ${V * D} numbers")
  println(s"2 training pairs at window +/-$WINDOW           : ${pairs.length}")
  println(s"2 first sentence                          : ${corpus.head.mkString(" ")}")
  pairs.take(6).foreach { case (c, o) =>
    println(f"2   pair  centre=${vocab(c)}%-8s context=${vocab(o)}%s")
  }

  println()
  println("== 3: skip-gram with negative sampling, loss per epoch ==")
  // Two tables: centre vectors (the embedding table you keep) and context vectors.
  val cen = Array.fill(V)(Array.fill(D)((rng.nextDouble() - 0.5) / D))
  val ctx = Array.fill(V)(Array.fill(D)(0.0))
  val losses = scala.collection.mutable.ArrayBuffer[(Int, Double)]()
  for epoch <- 1 to EPOCHS do
    var total = 0.0
    // shuffle the pairs deterministically
    val order = Array.tabulate(pairs.length)(identity)
    for i <- order.indices.reverse do
      val j = rng.nextInt(i + 1)
      val t = order(i); order(i) = order(j); order(j) = t
    for p <- order do
      val (c, o) = pairs(p)
      val vc = cen(c)
      val grad = Array.fill(D)(0.0)
      // one positive, NEG negatives
      val samples = (o, 1.0) +: Array.fill(NEG) {
        var n = negTable(rng.nextInt(10000))
        if n == o then n = (n + 1) % V
        (n, 0.0)
      }
      for (u, label) <- samples do
        val uv = ctx(u)
        val score = sigmoid(dot(vc, uv))
        val err = score - label
        total += -math.log(if label == 1.0 then score + 1e-12 else 1.0 - score + 1e-12)
        var d = 0
        while d < D do
          grad(d) += err * uv(d)
          uv(d) -= LR * err * vc(d)
          d += 1
      var d = 0
      while d < D do { vc(d) -= LR * grad(d); d += 1 }
    val mean = total / pairs.length
    if epoch == 1 || epoch % 10 == 0 then
      println(f"3 epoch $epoch%2d  mean loss per pair = $mean%.4f")
      losses += ((epoch, BigDecimal(mean).setScale(4, BigDecimal.RoundingMode.HALF_UP).toDouble))
  println(s"3 losses for the chart                    : ${losses.map(_._2).mkString(", ")}")

  println()
  println("== 4: cosine similarity between the nine content words ==")
  println("4            " + content.map(w => f"$w%7s").mkString)
  val matrix = content.map { a =>
    val row = content.map(b => cosine(cen(idx(a)), cen(idx(b))))
    println(f"4 $a%-9s" + row.map(v => f"$v%7.2f").mkString)
    row.map(v => BigDecimal(v).setScale(2, BigDecimal.RoundingMode.HALF_UP).toDouble)
  }
  println(s"4 matrix rows for the chart               :")
  matrix.foreach(r => println("4   " + r.mkString("[", ", ", "]")))

  println()
  println("== 5: in-group vs cross-group mean cosine ==")
  def meanCos(f: (String, String) => Boolean): Double =
    val vs = for a <- content; b <- content if a != b && f(a, b)
             yield cosine(cen(idx(a)), cen(idx(b)))
    vs.sum / vs.length
  val groupOf = groups.flatMap((g, ws) => ws.map(_ -> g))
  val inG = meanCos((a, b) => groupOf(a) == groupOf(b))
  val xG = meanCos((a, b) => groupOf(a) != groupOf(b))
  println(f"5 mean cosine, same group                 : $inG%.3f")
  println(f"5 mean cosine, different group            : $xG%.3f")
  println(f"5 separation (same - different)           : ${inG - xG}%.3f")
  def meanTo(w: String, g: String): Double =
    val vs = groups(g).filter(_ != w).map(o => cosine(cen(idx(w)), cen(idx(o))))
    vs.sum / vs.length
  println(f"5 stream -> runtime words (its own group) : ${meanTo("stream", "runtime")}%.3f")
  println(f"5 stream -> city words (the river sense)  : ${meanTo("stream", "cities")}%.3f")
  println(f"5 actor  -> city words (no shared sense)  : ${meanTo("actor", "cities")}%.3f")

  println()
  println("== 6: nearest neighbours, and an analogy that does not work ==")
  for w <- content do
    val near = content.filter(_ != w).map(o => (o, cosine(cen(idx(w)), cen(idx(o)))))
                      .sortBy(-_._2).take(2)
    println(f"6 $w%-8s -> " + near.map((o, s) => f"$o%-8s $s%5.2f").mkString("   "))
  val target = Array.tabulate(D)(d => cen(idx("cat"))(d) - cen(idx("dog"))(d) + cen(idx("actor"))(d))
  val best = content.map(w => (w, cosine(target, cen(idx(w))))).sortBy(-_._2)
  println(s"6 cat - dog + actor ~ ?                   : ${best.take(3).map((w, s) => f"$w%s ${s}%.2f").mkString(", ")}")
```

```text
== 1: an embedding layer is one-hot x matrix, i.e. a row lookup ==
1 one-hot for id 3                        : [0.0, 0.0, 0.0, 1.0, 0.0]
1 one-hot x W  (matrix multiply, 20 mults): [1.3, 1.4, 1.5, 1.6]
1 W(3)         (lookup, 0 mults)          : [1.3, 1.4, 1.5, 1.6]
1 identical                               : true

== 2: the corpus, the vocabulary and the (centre, context) pairs ==
2 sentences                               : 48
2 vocabulary size V                       : 49
2 embedding dimension D                   : 16
2 one-hot table would be V x V            : 2401 numbers
2 embedding table is V x D                : 784 numbers
2 training pairs at window +/-2           : 688
2 first sentence                          : the cat drinks water
2   pair  centre=the      context=cat
2   pair  centre=the      context=drinks
2   pair  centre=cat      context=the
2   pair  centre=cat      context=drinks
2   pair  centre=cat      context=water
2   pair  centre=drinks   context=the

== 3: skip-gram with negative sampling, loss per epoch ==
3 epoch  1  mean loss per pair = 4.1579
3 epoch 10  mean loss per pair = 2.5103
3 epoch 20  mean loss per pair = 1.8311
3 epoch 30  mean loss per pair = 1.5785
3 epoch 40  mean loss per pair = 1.5428
3 epoch 50  mean loss per pair = 1.5412
3 epoch 60  mean loss per pair = 1.5417
3 epoch 70  mean loss per pair = 1.5439
3 epoch 80  mean loss per pair = 1.4958
3 epoch 90  mean loss per pair = 1.5401
3 epoch 100  mean loss per pair = 1.5332
3 losses for the chart                    : 4.1579, 2.5103, 1.8311, 1.5785, 1.5428, 1.5412, 1.5417, 1.5439, 1.4958, 1.5401, 1.5332

== 4: cosine similarity between the nine content words ==
4                cat    dog    fox  actor streamcluster   kyiv berlin   lviv
4 cat         1.00   0.99   0.99   0.47   0.43   0.41   0.29   0.34   0.30
4 dog         0.99   1.00   0.98   0.46   0.44   0.41   0.36   0.39   0.37
4 fox         0.99   0.98   1.00   0.44   0.43   0.39   0.29   0.34   0.31
4 actor       0.47   0.46   0.44   1.00   0.84   0.99   0.39   0.39   0.38
4 stream      0.43   0.44   0.43   0.84   1.00   0.84   0.71   0.72   0.71
4 cluster     0.41   0.41   0.39   0.99   0.84   1.00   0.40   0.40   0.39
4 kyiv        0.29   0.36   0.29   0.39   0.71   0.40   1.00   0.99   0.98
4 berlin      0.34   0.39   0.34   0.39   0.72   0.40   0.99   1.00   0.99
4 lviv        0.30   0.37   0.31   0.38   0.71   0.39   0.98   0.99   1.00
4 matrix rows for the chart               :
4   [1.0, 0.99, 0.99, 0.47, 0.43, 0.41, 0.29, 0.34, 0.3]
4   [0.99, 1.0, 0.98, 0.46, 0.44, 0.41, 0.36, 0.39, 0.37]
4   [0.99, 0.98, 1.0, 0.44, 0.43, 0.39, 0.29, 0.34, 0.31]
4   [0.47, 0.46, 0.44, 1.0, 0.84, 0.99, 0.39, 0.39, 0.38]
4   [0.43, 0.44, 0.43, 0.84, 1.0, 0.84, 0.71, 0.72, 0.71]
4   [0.41, 0.41, 0.39, 0.99, 0.84, 1.0, 0.4, 0.4, 0.39]
4   [0.29, 0.36, 0.29, 0.39, 0.71, 0.4, 1.0, 0.99, 0.98]
4   [0.34, 0.39, 0.34, 0.39, 0.72, 0.4, 0.99, 1.0, 0.99]
4   [0.3, 0.37, 0.31, 0.38, 0.71, 0.39, 0.98, 0.99, 1.0]

== 5: in-group vs cross-group mean cosine ==
5 mean cosine, same group                 : 0.954
5 mean cosine, different group            : 0.421
5 separation (same - different)           : 0.533
5 stream -> runtime words (its own group) : 0.840
5 stream -> city words (the river sense)  : 0.712
5 actor  -> city words (no shared sense)  : 0.387

== 6: nearest neighbours, and an analogy that does not work ==
6 cat      -> fox       0.99   dog       0.99
6 dog      -> cat       0.99   fox       0.98
6 fox      -> cat       0.99   dog       0.98
6 actor    -> cluster   0.99   stream    0.84
6 stream   -> cluster   0.84   actor     0.84
6 cluster  -> actor     0.99   stream    0.84
6 kyiv     -> berlin    0.99   lviv      0.98
6 berlin   -> kyiv      0.99   lviv      0.99
6 lviv     -> berlin    0.99   kyiv      0.98
6 cat - dog + actor ~ ?                   : actor 0.99, cluster 0.98, stream 0.82
```

![Mean loss per (centre, context) pair over 100 epochs](assets/2026-12-30-1-chart-1.png)

*Figure 4: the training curve from part 3 of the output above. Most of the structure is in place by epoch 30; the last 70 epochs buy 0.045 of loss and then jitter, because SGD on 688 pairs with 5 random negatives each is noisy. Generated from the lab output (`python3 dojo/engine/run_lab.py 2026-12-30-1`, part 3).*

![Cosine similarity heat map of the nine content words after training](assets/2026-12-30-1-chart-2.png)

*Figure 5: the 9 × 9 matrix from part 4 of the output above, drawn as a heat map. Three dark blocks on the diagonal are the three groups; the `stream` row is the only one that is mid-toned in two blocks at once, which is the planted ambiguity. Generated from the lab output (`python3 dojo/engine/run_lab.py 2026-12-30-1`, part 4).*

### Step 5 — the same measurement with a real sentence-embedding model

This one needs the Hugging Face Hub, so run it on the Mac: `cargo new minilm && cd minilm`, then `cargo add candle-core@0.9 candle-nn@0.9 candle-transformers@0.9 tokenizers@0.21 hf-hub@0.4 serde_json@1 anyhow@1`, drop this in `src/main.rs`, and `cargo run --release`. The first build takes a couple of minutes and the first run downloads about 90 MB of weights into `~/.cache/huggingface`.

```rust
// file: main.rs
// deps: candle-core@0.9, candle-nn@0.9, candle-transformers@0.9, tokenizers@0.21, hf-hub@0.4, serde_json@1, anyhow@1
// run: local
use anyhow::Result;
use candle_core::{DType, Device, Tensor};
use candle_nn::VarBuilder;
use candle_transformers::models::bert::{BertModel, Config, DTYPE};
use hf_hub::{api::sync::Api, Repo, RepoType};
use tokenizers::{PaddingParams, Tokenizer};

const SENTENCES: [&str; 6] = [
    "I took the car to the wash this morning.",
    "The automatic car wash scratched my bumper.",
    "Akka actors give you message passing without locks.",
    "In Scala 3, given instances replace implicit vals.",
    "My cat knocked the glass off the table again.",
    "The kitten slept on the warm laptop all afternoon.",
];

fn main() -> Result<()> {
    let repo = Repo::new("sentence-transformers/all-MiniLM-L6-v2".into(), RepoType::Model);
    let api = Api::new()?.repo(repo);
    let cfg: Config = serde_json::from_str(&std::fs::read_to_string(api.get("config.json")?)?)?;
    let mut tok = Tokenizer::from_file(api.get("tokenizer.json")?).map_err(anyhow::Error::msg)?;
    tok.with_padding(Some(PaddingParams::default()));
    let dev = Device::Cpu;
    let weights = api.get("model.safetensors")?;
    let vb = unsafe { VarBuilder::from_mmaped_safetensors(&[weights], DTYPE, &dev)? };
    let model = BertModel::load(vb, &cfg)?;
    println!("embedding table: vocab {} x hidden {}", cfg.vocab_size, cfg.hidden_size);

    let enc = tok.encode_batch(SENTENCES.to_vec(), true).map_err(anyhow::Error::msg)?;
    let ids = Tensor::stack(
        &enc.iter().map(|e| Tensor::new(e.get_ids(), &dev)).collect::<candle_core::Result<Vec<_>>>()?, 0)?;
    let mask = Tensor::stack(
        &enc.iter().map(|e| Tensor::new(e.get_attention_mask(), &dev)).collect::<candle_core::Result<Vec<_>>>()?, 0)?
        .to_dtype(DType::F32)?;
    let hidden = model.forward(&ids, &ids.zeros_like()?, None)?;   // (batch, tokens, hidden)
    println!("contextual hidden states: {:?}", hidden.dims());

    // Mean-pool the real tokens only, then L2-normalise so a dot product IS the cosine.
    let m3 = mask.unsqueeze(2)?.broadcast_as(hidden.shape())?;
    let pooled = (hidden * &m3)?.sum(1)?.broadcast_div(&mask.sum_keepdim(1)?)?;
    let normed = pooled.broadcast_div(&pooled.sqr()?.sum_keepdim(1)?.sqrt()?)?;
    println!("sentence embeddings: {:?}", normed.dims());

    let sim = normed.matmul(&normed.t()?)?.to_vec2::<f32>()?;
    for (i, row) in sim.iter().enumerate() {
        println!("s{i} {}", row.iter().map(|v| format!("{v:6.2}")).collect::<Vec<_>>().join(""));
    }
    Ok(())
}
```

The six sentences are three pairs: two about car washes, two about Scala/Akka, two about cats. Nothing tells the model they are pairs.

```text
Expected output — run locally

embedding table: vocab 30522 x hidden 384
contextual hidden states: [6, 15, 384]
sentence embeddings: [6, 384]
s0   1.00  0.64  0.05  0.03  0.11  0.07
s1   0.64  1.00  0.03  0.02  0.13  0.09
s2   0.05  0.03  1.00  0.41  0.04  0.06
s3   0.03  0.02  0.41  1.00  0.02  0.05
s4   0.11  0.13  0.04  0.02  1.00  0.52
s5   0.07  0.09  0.06  0.05  0.52  1.00
```

The two shape lines and the vocabulary size are fixed by the model (`config.json` gives `vocab_size` 30522 and `hidden_size` 384); the middle dimension `15` is just the longest padded sequence in this batch, so it moves with your sentences. The similarity digits will differ from the ones above with the model revision and your exact wording — what must hold is the **structure**: a 2 × 2 block of high values on the diagonal for each topic pair, and near-zero everywhere else. If your own corpus does not show that block structure, the embedding model is the wrong one for it, and no amount of re-ranking will rescue the recall.

### Reading the output

**Part 1 — the lookup.** Three lines, two of them vectors that must be equal. `W` is built as `W(r)(c) = (4r + c + 1)/10`, so row 3 is `(13, 14, 15, 16)/10`. The matrix multiply computes, for column 0, `0·0.1 + 0·0.5 + 0·0.9 + 1·1.3 + 0·1.7 = 1.3`; the other three columns go the same way. The lookup `W(3)` reads the same four numbers with no arithmetic at all, and `sameElements` confirms `true`.

**Verdict:** an embedding layer is `one-hot × E`, and that product is exactly `E[i]`. Treat the layer as a table with learnable rows, not as a matrix multiply.

**Part 2 — the corpus.** 48 sentences, `V = 49` distinct tokens, `D = 16`. A one-hot-to-one-hot table would be `49 × 49 = 2401` numbers, the embedding table is `49 × 16 = 784` — the compression ratio is 3.1× here and roughly `V/D` in general, which for a 30k vocabulary at `D = 384` is 78×. The ±2 window over 48 sentences yields **688** training pairs; the first six show both directions, `(the, cat)` and `(cat, the)`, because every word is a centre once and a context several times.

**Verdict:** the supervision is free. 688 labelled examples came out of 48 unlabelled sentences with no annotation step — that is the entire reason this technique took over.

**Part 3 — the loss.** Column: mean negative log-likelihood per pair, over one positive and five negatives; lower is better. It starts at 4.1579, which is what you expect from random vectors — with `v·u ≈ 0` every `σ` is 0.5, so the loss per pair is about `6 × −log(0.5) = 6 × 0.693 = 4.16`, and the printed 4.1579 is that number. By epoch 30 it is 1.5785 and from there it moves between 1.4958 and 1.5439: the model has extracted everything the corpus contains and is now fighting its own random negatives.

**Verdict:** the plateau is the signal to stop. The vectors were finished around epoch 30–40 (Figure 4); the remaining epochs are noise, and on a real corpus they would be money.

**Part 4 — the cosine matrix.** Each cell is `cos(E[row], E[col])`: 1.00 on the diagonal, higher means "these two words keep the same company". Reading the blocks:

| | cat | dog | fox | actor | stream | cluster | kyiv | berlin | lviv |
|---|---|---|---|---|---|---|---|---|---|
| **cat** | 1.00 | 0.99 | 0.99 | 0.47 | 0.43 | 0.41 | 0.29 | 0.34 | 0.30 |
| **dog** | 0.99 | 1.00 | 0.98 | 0.46 | 0.44 | 0.41 | 0.36 | 0.39 | 0.37 |
| **fox** | 0.99 | 0.98 | 1.00 | 0.44 | 0.43 | 0.39 | 0.29 | 0.34 | 0.31 |
| **actor** | 0.47 | 0.46 | 0.44 | 1.00 | 0.84 | 0.99 | 0.39 | 0.39 | 0.38 |
| **stream** | 0.43 | 0.44 | 0.43 | 0.84 | 1.00 | 0.84 | 0.71 | 0.72 | 0.71 |
| **cluster** | 0.41 | 0.41 | 0.39 | 0.99 | 0.84 | 1.00 | 0.40 | 0.40 | 0.39 |
| **kyiv** | 0.29 | 0.36 | 0.29 | 0.39 | 0.71 | 0.40 | 1.00 | 0.99 | 0.98 |
| **berlin** | 0.34 | 0.39 | 0.34 | 0.39 | 0.72 | 0.40 | 0.99 | 1.00 | 0.99 |
| **lviv** | 0.30 | 0.37 | 0.31 | 0.38 | 0.71 | 0.39 | 0.98 | 0.99 | 1.00 |

Part 5 reduces it to three numbers: mean cosine within a group **0.954**, across groups **0.421**, separation **0.533**. Nothing in the training signal ever said "cat and dog are both animals"; the only thing they share is that they occur in the same five templates.

**Verdict:** the distributional hypothesis is not a metaphor here, it is the mechanism. Shared contexts, and nothing else, produced a 0.53 gap in cosine.

**Part 5, the ambiguous word.** `stream` sits at **0.840** from the other runtime words and **0.712** from the city words, while `actor` — same group, one sense — sits at **0.387** from the city words. Trace what pulled it: 5 of stream's sentences are runtime templates and 3 are river templates, so its gradient updates are a 5:3 mixture of two context distributions, and its row lands on the weighted line between the two clusters. In the nearest-neighbour list this already costs accuracy: `stream`'s best neighbour is `cluster` at 0.84, lower than any other word's best neighbour (0.98–0.99).

**Verdict:** a static embedding stores one point per word type, so a word with two senses gets the average of two meanings — a point that represents neither. This is the precise defect contextual embeddings exist to fix.

**Part 6 — neighbours and the analogy.** Every word's two nearest neighbours are its own group mates, which is the clustering result restated per row. The analogy `cat − dog + actor` returns `actor` at 0.99. Trace it: `cos(cat, dog) = 0.99`, so `cat − dog` is a near-zero vector whose direction is pure noise, and adding noise to `actor` leaves `actor`. On this corpus there is no stable "difference between cat and dog" to transport.

**Verdict:** analogy arithmetic is a property of a *large, varied* corpus, not of embeddings. Expect it to fail on in-house vocabularies, and never use it as a correctness test of your vectors.

### Cause → consequence

1. **Cause.** Words that occur in the same contexts get the same prediction targets, so gradient descent pushes their rows in the same direction on every update.
2. **Mechanism.** Skip-gram with negative sampling turns "predict the neighbour" into `1 + k` yes/no questions, so each update touches `1 + k` output rows instead of all `V`, and the loss falls from 4.16 to ≈1.54 in 30 epochs on 688 pairs.
3. **Consequence.** Cosine similarity in the resulting space separates groups that were never labelled (0.954 within, 0.421 across) — but a word with two senses lands between its clusters (`stream`: 0.84 one way, 0.71 the other), and offsets between words are only meaningful when the corpus is big enough to make them stable (the analogy returned the input word).
4. **In practice.** When a retrieval system misses, the question is almost never "is the index broken" — it is whether the *embedding space* separates your documents at all. Measure it the way part 5 does: take a handful of items you know are related and a handful you know are not, compute the two mean cosines and the gap. A gap of 0.5 means the model understands your corpus; a gap of 0.05 means it does not, and you need a different model, domain fine-tuning, or chunks small enough to survive the 256-word-piece truncation.

## Self-check
1. Your team ships a semantic search over internal runbooks. Someone proposes saving money by cutting the embedding model's output from 768 to 128 dimensions with a random projection, arguing "cosine is preserved approximately anyway". What do you measure before agreeing, and what would make you refuse? <details><summary>Answer</summary>Measure the separation, not the dimension. Build two sets from your own corpus — pairs of runbook chunks you know are about the same system, and pairs you know are not — and compute the mean cosine within and across, exactly as part 5 of the lab does (0.954 vs 0.421, gap 0.533 on the toy corpus). Do that at 768 and at 128, on the *same* pairs, and compare the gaps, plus recall@10 on a set of real queries with known answers. Random projection does preserve inner products approximately (the Johnson–Lindenstrauss bound), but "approximately" is a distortion that scales as roughly 1/√D, and the thing it eats is precisely the margin between a 0.62 match and a 0.58 near-miss — which is where your ranking lives. Refuse if the gap shrinks materially or if recall@10 drops, because the 6× saving on storage buys nothing if the top result is wrong. Also check what is being thrown away before the projection: if the chunks exceed 256 word pieces the model truncated them anyway, and fixing the chunker will beat any dimension tuning.</details>
2. Skip-gram predicts context words from the centre word and then throws the prediction head away. If the output layer is discarded, in what sense was the model "trained", and why does negative sampling not destroy the result when it only ever looks at 6 of the vocabulary's 49 (or 30,000) words per step? <details><summary>Answer</summary>The prediction head is discarded but the *gradient it produced* is not — it is what shaped the embedding rows, which are the model's other half. Training is the process of making one table good at a task; keeping the table and dropping the task is the whole trick, and it is why this is called self-supervised representation learning rather than classification. As for negative sampling: a single step is a terrible estimate of the full softmax gradient, but it is an *unbiased-enough* one, and a word is visited thousands of times across the corpus with different random negatives each time, so the noise averages out while the systematic signal — "this pair really co-occurs, those five did not" — accumulates. The lab shows both halves of that: the loss falls fast and then jitters between 1.4958 and 1.5439 instead of converging smoothly, because each step sees a different random subset; and despite the jitter the geometry is correct, with a 0.53 cosine gap between groups. The sampling distribution matters too — drawing negatives from unigram frequency raised to 3/4 rather than uniformly means common words appear as negatives often enough to be pushed away from everything, without dominating every step.</details>
3. A colleague indexes your documentation with a static word2vec-style model, averaging the word vectors of each chunk, and reports that queries about "stream" return Kafka pages, river-engineering pages from a vendor manual, and Akka Streams pages, all mixed. Diagnose it in terms of this lesson, and say what changes with a Transformer-based sentence encoder. <details><summary>Answer</summary>This is exactly the `stream` row in the lab. A static table has one row per word *type*, so every sense of "stream" shares it; trained on a corpus where the word appears in two kinds of context, the row lands on the weighted line between the two clusters (0.84 towards the runtime words, 0.71 towards the river words) and is a good match for neither. Averaging word vectors over a chunk makes it worse: the average is order-free, so "stream back-pressure in Akka" and "back-pressure of a mountain stream" differ only by the vectors of the other words, and the ambiguous vector dominates whenever the chunk is short. A Transformer sentence encoder fixes both problems at once. Its token-embedding table is still a static lookup, but every layer rewrites each token's vector as a function of the other tokens — "a representation that is a function of the entire input sentence", in the ELMo paper's words — so "stream" next to "Kafka" and "stream" next to "riverbed" produce different hidden states, and the mean-pooled sentence vector inherits that difference. The practical move is to re-embed the corpus with a sentence model (mean-pool + L2-normalise), check that the chunks fit inside its token limit, and re-measure the within/across cosine gap on a labelled handful before and after.</details>

## Sources
- [Jay Alammar — The Illustrated Word2vec](https://jalammar.github.io/illustrated-word2vec/) — Jay Alammar, undated — sections "Word Embeddings" (the embedding-as-a-row-of-numbers framing behind Figure 1), "Language Modeling" (the next-word prediction task that the vectors are a by-product of), "Skipgram" (quoted on guessing neighbouring words from the current word) and "Negative Sampling" (quoted on the cost of the full-vocabulary step, and the source of the yes/no reformulation used in the lab) (accessed 2026-12-30).
- [StatQuest — Word Embedding and Word2Vec](https://statquest.org/video-index/) — Josh Starmer — the video index for this topic; the live index now lives at [statquest.org/video_index.html](https://statquest.org/video_index.html) and lists the lesson under "Neural Networks, Deep Learning, and AI" as "Neural Networks Part 11: Word Embedding and Word2Vec" (https://youtu.be/viZrOnJclY0). Recommended as the visual walk-through of the same skip-gram/CBOW training loop this lesson implements by hand (accessed 2026-12-30).
- [Mikolov et al. — Efficient Estimation of Word Representations in Vector Space (2013)](https://arxiv.org/abs/1301.3781) — Tomas Mikolov, Kai Chen, Greg Corrado, Jeffrey Dean, 2013 — the abstract (quoted), §3.1 CBOW with the "bag-of-words" justification (quoted) and Figure 1's caption (Figure 2 here is adapted from it), §3.2 Skip-gram, §4 the word-analogy method (quoted) with Table 3's 640-dimensional accuracies (CBOW 24% semantic / 64% syntactic, skip-gram 55% / 59%) and §5's own assessment. Quoted from the HTML rendering at [ar5iv.labs.arxiv.org/html/1301.3781](https://ar5iv.labs.arxiv.org/html/1301.3781), since the arXiv PDF could not be fetched from this run (accessed 2026-12-30).
- [Peters et al. — Deep contextualized word representations (2018)](https://ar5iv.labs.arxiv.org/html/1802.05365) — Matthew E. Peters, Mark Neumann, Mohit Iyyer, Matt Gardner, Christopher Clark, Kenton Lee, Luke Zettlemoyer — abstract and §1, quoted for the definition of a contextual representation and for polysemy as the thing static vectors cannot handle (accessed 2026-12-30).
- [sentence-transformers/all-MiniLM-L6-v2 model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) — sentence-transformers, undated — quoted for the 384-dimensional output space and the 256 word-piece truncation default; the model used by the Step 5 Rust program (accessed 2026-12-30).
- [candle](https://github.com/huggingface/candle) — Hugging Face, Apache-2.0/MIT — the Rust tensor framework whose `candle-transformers` BERT model and `candle-nn::VarBuilder` the Step 5 program uses; its `examples/bert` is the template that program follows (accessed 2026-12-30).

## Next on this track
Next on AI / ML foundations: **Attention from first principles** (rung 21 of 38, Intermediate).
