---
id: 2026-12-11-2
date: 2026-12-11
day: 56
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: 'What is actually in 20 trillion tokens: reading a pretraining data mix'
est_min: 22
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-11T07:00:36Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources: []
---
# What is actually in 20 trillion tokens: reading a pretraining data mix

> Fresh · AI / ML foundations · Intermediate · ~22 min · from today's feeds

## Why this matters
Yesterday NVIDIA published the data behind the Nemotron 3 family, so for once the mix a frontier-scale model ate is a list you can read instead of a rumour.
You already reason about data lineage for production systems; a pretraining mix is the same problem — provenance, dedup, filters, and who guarantees what — at a scale where one web corpus is 45% of the diet.
Reading a mix is the cheapest way to understand why a model behaves as it does, and it is a skill you need before any of the rungs about fine-tuning, evaluation or alignment make sense.

## Primer
You have trained a small network by hand: forward pass, loss, backpropagation, then an optimiser (SGD, momentum, Adam) that nudges the weights. A large language model is trained the same way, only the data and the number of stages change. Three things to fix before the lesson.

**A token** is the unit the model reads and predicts. Text is chopped by a tokeniser into sub-word pieces — `latency` might become `lat` + `ency` — and each piece gets an integer id. Roughly one token per 0.75 English words. "20 trillion tokens" is therefore a count of training *steps' worth of material*, not of documents.

**Three training stages**, run in order, each with its own data:

1. **Pretraining** — the model is shown raw text and asked, at every position, to predict the next token. The loss is cross-entropy on that prediction; backpropagation and Adam do the rest. This is where the 20 trillion tokens go. No human writes an answer here: the text *is* the answer.
2. **Supervised fine-tuning (SFT)** — the model is then shown pairs: a prompt and a good answer. Same next-token loss, but only on the answer part. This is what turns a text continuer into something that replies.
3. **Reinforcement learning (RL)** — the model produces an answer, a *checker* scores it (unit tests pass, the number matches, the JSON validates), and the optimiser pushes probability toward the answers that score well. No reference answer is needed, only a way to check.

**A data mix** is the recipe for stage 1: which corpora, in what proportion, sampled how many times. Pretraining is not "all the text" — it is a weighted blend, and the weights are a design decision.

This lesson previews the rungs on *pretraining corpora*, *supervised fine-tuning* and *RL with verifiable rewards*. It does not assume any of them; everything is defined here.

## The idea
A data mix is a bill of materials. Today's source is the first time a model family near the frontier published most of its bill, so it is worth reading like one.

> "Nemotron 3 Nano and 3 Super trained on about 25 trillion tokens and 3 Ultra on about 20 trillion."
> — Will Jennings et al. (NVIDIA), *The Open Data Behind Nemotron Models*, 10 December 2026, https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models

Those totals are the denominator. Everything else in a mix is a share of them.

```mermaid
flowchart TD
  A["Raw web, code, math, STEM, legal text"] --> B["Pretraining: predict the next token (20T tokens)"]
  B --> C["Base model: continues text, does not answer"]
  C --> D["SFT: prompt + answer pairs written by teacher models"]
  D --> E["Instruct model: answers, follows format"]
  E --> F["RL: auto-checkable tasks (unit tests, known answers, schema checks)"]
  F --> G["Released model + released prompts and environments"]
```
*Figure 1: the three training stages and the data each one consumes. Source: built from the stage descriptions in NVIDIA, "The Open Data Behind Nemotron Models", https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models*

### Reading a mix: one corpus, half the diet

The single most useful number in the post is the share of one named corpus:

> "Nemotron-CC, English web text filtered from Common Crawl, which makes up 9.1 trillion tokens of 3 Ultra's mix"
> — Will Jennings et al. (NVIDIA), *The Open Data Behind Nemotron Models*, 10 December 2026, https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models

Common Crawl is a public, repeated crawl of the open web; Nemotron-CC is what is left of the English part of it after filtering. Put the two published numbers together:

```scala
val ultraT = 20.0            // 3 Ultra, trillions of tokens
val ccT    = 9.1             // Nemotron-CC inside that mix
val restT  = ultraT - ccT
println(f"released web corpus: $ccT%.1f T = ${100 * ccT / ultraT}%.1f%% of the mix")
println(f"everything else:     $restT%.1f T = ${100 * restT / ultraT}%.1f%% of the mix")
println(f"same corpus in the 25 T Nano/Super mix: ${100 * ccT / 25.0}%.1f%%")
```

```text
released web corpus: 9.1 T = 45.5% of the mix
everything else:     10.9 T = 54.5% of the mix
same corpus in the 25 T Nano/Super mix: 36.4%
```

Filtered English web text is 45.5% of what the largest model saw; the other 54.5% is everything else — curated GitHub code and synthetic code, maths, STEM, scientific coding, legal text, and rephrased or translated web pages. The same corpus is a smaller slice of a bigger mix, which is the first habit of reading a mix: a share only means something against its denominator.

![Nemotron 3 Ultra mix: Nemotron-CC is 9.1T of 20.0T](assets/2026-12-11-2-chart-1.png)

*Figure 2: the 20.0 T mix split into the one released web corpus and everything else. Generated from Step 1 of the lab output.*

### Where synthetic data enters, and what cleans it

Stage 2 and stage 3 data is mostly not scraped, it is generated. Prompts come from curated sources; the answers are written by open "teacher" models and then filtered and verified. For stage 3 there is no reference answer at all, only a checker, so what gets published is the task:

> "so the released data is the set of prompts and environments."
> — Will Jennings et al. (NVIDIA), *The Open Data Behind Nemotron Models*, 10 December 2026, https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models

> "The seven public blends for 3 Ultra alone hold about 338,000 prompts,"
> — Will Jennings et al. (NVIDIA), *The Open Data Behind Nemotron Models*, 10 December 2026, https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models

Generated text needs its own quality gate, and the post names three kinds: structural checks that drop malformed examples and repetitive reasoning; automated verification with compilers, numerical checks and language identification; and a content screen:

> "Targeted filters flag and remove outputs that align with specific political entities or promote nationalistic narratives."
> — Will Jennings et al. (NVIDIA), *The Open Data Behind Nemotron Models*, 10 December 2026, https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models

That last one is a product decision encoded as a filter — exactly the kind of line a data contract should make explicit, and exactly the kind of line that is invisible unless the mix is published.

### The web half: a chain of cheap filters

The web corpus itself is built by a chain, each stage cheap and lossy. The paper behind it describes the recipe:

> "Furthermore, our full 6.3T token dataset matches DCLM on MMLU, but contains four times more unique real tokens than DCLM."
> — Su et al., *Nemotron-CC: Transforming Common Crawl into a Refined Long-Horizon Pretraining Dataset*, 3 December 2024, https://arxiv.org/abs/2412.02595

The paper credits that result to "classifier ensembling, synthetic data rephrasing, and reduced reliance on heuristic filters" (Su et al., arXiv:2412.02595, abstract). Two of those three are about *keeping* data, not throwing it away: an ensemble of quality classifiers keeps a document if any member votes for it, and rephrasing turns a low-quality page into usable text instead of deleting it.

```mermaid
flowchart TD
  A["Common Crawl WARC pages"] --> B["Text extraction and language ID"]
  B --> C["Deduplication: exact, then fuzzy"]
  C --> D["Quality classifier ensemble (keep if any member votes yes)"]
  D --> E["High-quality bucket"]
  D --> F["Low-quality bucket"]
  F --> G["Synthetic rephrasing into usable text"]
  E --> H["Final corpus: 9.1T tokens in the 3 Ultra mix"]
  G --> H
```
*Figure 3: the shape of the web-corpus pipeline. Adapted from Su et al., "Nemotron-CC: Transforming Common Crawl into a Refined Long-Horizon Pretraining Dataset", https://arxiv.org/abs/2412.02595*

"Unique real tokens" matters because web text repeats itself. A mix can quote a token count that is much larger than the amount of distinct text behind it:

```scala
val pages = Vector("quorum latency", "quorum latency", "gradient variance",
                   "schema compiler", "schema compiler", "schema compiler")
val total  = pages.map(_.split(" ").length).sum
val unique = pages.distinct.map(_.split(" ").length).sum
println(s"documents: ${pages.size}, unique: ${pages.distinct.size}")
println(s"tokens seen: $total, unique tokens: $unique")
println(f"repetition factor: ${total.toDouble / unique}%.2f x")
```

```text
documents: 6, unique: 3
tokens seen: 12, unique tokens: 6
repetition factor: 2.00 x
```

Six documents carrying three distinct texts are twelve tokens of training signal over six tokens of information. That is why dedup is a headline number in corpus papers and why "trained on N tokens" and "contains N tokens of information" are different claims.

### What "open data" guarantees, and what it does not

The openness here is real and measurable — the post cites an external index and an external review:

> "Nemotron 3 Nano, 3 Super, 3 Ultra and 3.5 Super VL each score 83 out of 100 on the Artificial Analysis Openness Index"
> — Will Jennings et al. (NVIDIA), *The Open Data Behind Nemotron Models*, 10 December 2026, https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models

> "72 Hugging Face datasets used in training are publicly available."
> — Will Jennings et al. (NVIDIA), *The Open Data Behind Nemotron Models*, 10 December 2026, https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models

And the limits are stated by the publisher itself, which is the part to read twice:

> "The datasets we release represent a subset of the data used to train Nemotron models."
> — Will Jennings et al. (NVIDIA), *The Open Data Behind Nemotron Models*, 10 December 2026, https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models

Three more limits follow from the post's own text. For images, only annotations and pointers to source images are released, not the images. The synthetic data is generated by third-party open models — DeepSeek, GLM, gpt-oss, Kimi, Mistral, phi-4, Qwen and earlier Nemotron models — whose own training data is not fully disclosed, so provenance stops one level up even though "No Nemotron model starts from the weights of these generating models." (same post). And Nemotron 3.5 Bolt E4B builds on Google's Gemma, which carries its own terms. The post names no single licence for the data; each dataset card carries its own creation and licence information, so "open" is a per-dataset question, not a family-wide one. Nothing in the post discusses copyright clearance or legal review of the crawled text.

So: an open mix tells you the proportions, the filters and the generators. It does not tell you the provenance of the text at the bottom, and it is not a licence.

## Lab
**The question this lab answers:** of the ~20 T tokens behind Nemotron 3 Ultra, how much is the one released web corpus — and if you built such a corpus yourself, how much raw web text would you have to crawl to get it?

Run it with `python3 dojo/engine/run_lab.py 2026-12-11-2`, or save the program and run `scala Lab.scala`.

### Step 1 — turn the published numbers into shares
The two published totals (20 T for 3 Ultra, 25 T for 3 Nano / 3 Super) and the one published component (9.1 T of Nemotron-CC) are enough to print the mix as percentages.

### Step 2 — run a miniature filter chain over a sample corpus
Thirty-nine small documents stand in for a crawl: technical pages, ordinary prose, spam, four non-English pages, six near-duplicates, three boilerplate stubs, three repetition loops, three thin pages. Five stages run in the order the sources describe — language ID, structural checks, exact dedup, a two-member quality-classifier ensemble, and the political/nationalistic screen. The program prints the decision of every stage for every document.

### Step 3 — convert the yield back into tokens
If the chain keeps a fraction *y* of what goes in, a corpus of 9.1 T kept tokens costs 9.1 / *y* raw tokens.

```scala
// file: Lab.scala
// Reading a pretraining data mix: (1) published token shares, (2) a miniature
// filter / dedup chain over a 39-document sample corpus, (3) the raw web text
// you must crawl to end up with a 9.1T-token corpus. Scala 3.3, stdlib only.

case class Doc(id: String, text: String)

def words(s: String): Vector[String] =
  s.toLowerCase.split("[^a-z0-9']+").filter(_.nonEmpty).toVector

def norm(s: String): String = words(s).mkString(" ")

// Stage 1: language ID — mostly-ASCII letters plus English function words.
def isEnglish(d: Doc): Boolean =
  val letters = d.text.count(_.isLetter).toDouble
  val ascii   = d.text.count(c => c.isLetter && c < 128).toDouble
  val stop    = words(d.text).count(Set("the", "and", "of", "to", "is", "that"))
  letters > 0 && ascii / letters > 0.95 && stop >= 2

// Stage 2: structural checks — long enough, and not a repetition loop.
def structural(d: Doc): Boolean =
  val w = words(d.text)
  val trigrams = w.sliding(3).map(_.mkString(" ")).toVector
  val worstRepeat = if trigrams.isEmpty then 0 else trigrams.groupBy(identity).values.map(_.size).max
  w.size >= 20 && worstRepeat <= 2

// Stage 4: two cheap quality scorers; the ensemble keeps a doc if EITHER votes yes.
val techCues = Set("latency", "throughput", "schema", "compiler", "proof", "theorem",
                   "gradient", "kernel", "variance", "protocol", "replica", "quorum")
def clfTechnical(d: Doc): Boolean = words(d.text).count(techCues) >= 2
def clfProse(d: Doc): Boolean =
  val w = words(d.text)
  val sentences = math.max(1, d.text.count(c => c == '.' || c == '?' || c == '!'))
  val avgLen = w.size.toDouble / sentences
  w.distinct.size.toDouble / math.max(1, w.size) > 0.62 && avgLen >= 9.0

// Stage 5: targeted filter — the post's political / nationalistic screen.
val screened = Set("glorious", "motherland", "party-approved", "supreme")
def politicalOk(d: Doc): Boolean = words(d.text).count(screened) == 0

val base: Vector[Doc] = Vector(
  Doc("d01", "The quorum size of a replica set decides how much latency a write must pay. " +
    "If the quorum is three of five, the slowest of three replicas sets the throughput ceiling."),
  Doc("d02", "A compiler lowers the schema of a query into a plan, and the plan decides the " +
    "latency of every row that follows. Reading the plan is reading the cost."),
  Doc("d03", "The gradient of the loss points uphill, so the optimiser steps against it. " +
    "Momentum keeps part of the previous step and damps the variance of the estimate."),
  Doc("d04", "Our kernel fuses the two matmuls, which cuts memory traffic and raises throughput " +
    "on long sequences. The proof of the speedup is in the profile, not in the theorem."),
  Doc("d05", "Buy cheap shoes now!! Best shoes!! Click here!! Shoes shoes shoes!!"),
  Doc("d06", "Der Satz von der Erhaltung der Energie gilt auch fuer Maschinen, und die " +
    "Waerme ist dabei eine Form der Arbeit, die man messen kann."),
  Doc("d07", "The glorious motherland leads the world in every field, and the party-approved " +
    "narrative is the only one a loyal citizen of the supreme nation should ever repeat."),
  Doc("d08", "A protocol is a contract about bytes on the wire. When the schema of a message " +
    "changes, every replica that parses it is part of the blast radius of that change."),
  Doc("d09", "Short note."),
  Doc("d10", "The variance of a sample mean falls with the number of samples, so a larger batch " +
    "gives a quieter gradient. The theorem behind that is the central limit theorem."),
  Doc("d11", "Recipe: mix flour, water and salt, rest the dough for an hour, and bake it hot. " +
    "The crust is better when the oven is hotter than you think is reasonable."),
  Doc("d12", "Tail latency is set by the slowest path through the system, and the slowest path " +
    "is usually a queue nobody owns. Find the queue and the throughput follows."),
  Doc("d13", "The proof proceeds by induction on the length of the trace, and the theorem then " +
    "gives a bound on the quorum intersection of any two overlapping reads."),
  Doc("d14", "I went to the lake with my brother and we swam until the sun went down and then " +
    "we ate the sandwiches that our mother had made for us that morning."),
  Doc("d15", "A schema registry stores the schema of every topic, and a compiler check at build " +
    "time refuses a producer whose schema is not compatible with the consumer's."),
  Doc("d16", "the the the the the the the the the the the the the the the the the the the the"),
  Doc("d17", "Thread pools trade latency for throughput: a deeper queue keeps the cores busy " +
    "but pushes the tail out. The protocol timeout has to be larger than that tail."),
  Doc("d18", "Weather today: sunny and mild, with a light wind from the west in the afternoon " +
    "and a chance of rain late in the evening near the coast."),
  Doc("d19", "The kernel of the operator is the set of inputs it sends to zero, and the variance " +
    "of the projection is what the gradient of the loss actually sees."),
  Doc("d20", "Our replica placement spreads a quorum across three zones, so one zone failing " +
    "leaves a quorum alive and the protocol keeps making progress with higher latency.")
)

// Nineteen more documents: six near-exact duplicates (web text is repetitive), four
// non-English pages, three boilerplate stubs, three repetition loops, three thin pages
// that are English and well-formed but carry almost no information.
val extra: Vector[Doc] =
  val dups = Vector("d01", "d02", "d03", "d08", "d12", "d15").zipWithIndex.map { (id, i) =>
    val src = base.find(_.id == id).get
    Doc(f"x${i + 1}%02d", src.text.toUpperCase.replace(".", " ."))
  }
  val foreign = Vector(
    Doc("x07", "La latencia de la cola se decide por el camino mas lento del sistema y la cola " +
      "que nadie controla es casi siempre la culpable del problema."),
    Doc("x08", "Le quorum d'un ensemble de replicas determine la latence que chaque ecriture " +
      "doit payer et le replica le plus lent fixe le plafond du debit."),
    Doc("x09", "Il compilatore traduce lo schema di una query in un piano e il piano decide " +
      "la latenza di ogni riga che segue da quella scelta iniziale."),
    Doc("x10", "Kompilator tlumaczy schemat zapytania na plan wykonania a plan decyduje o " +
      "opoznieniu kazdego wiersza ktory z niego wynika w tym systemie.")
  )
  val stubs = Vector(
    Doc("x11", "Home | About | Contact | Privacy | Terms"),
    Doc("x12", "404 Not Found. The page you requested is gone."),
    Doc("x13", "Copyright 2026. All rights reserved worldwide.")
  )
  val loops = Vector(
    Doc("x14", ("buy now and save money today . " * 6).trim),
    Doc("x15", ("the answer is forty two because the answer is forty two . " * 4).trim),
    Doc("x16", ("step one think step one think step one think step one think . " * 3).trim)
  )
  val thin = Vector(
    Doc("x17", "Best deals of the day. Great deals and more deals. The new deals arrive " +
      "daily. Cheap deals to grab now. The top deals for you."),
    Doc("x18", "Yes and no. Maybe so. I agree with that. The same is true for me. " +
      "Good point to make. Thanks a lot and bump the thread."),
    Doc("x19", "Q: Is it good? A: Yes it is. Q: Is it cheap? A: Very cheap. " +
      "Q: Should I buy? A: Buy it now. Q: Why? A: Because.")
  )
  dups ++ foreign ++ stubs ++ loops ++ thin

val corpus: Vector[Doc] = base ++ extra

@main def lab(): Unit =
  println("=== Step 1: the published mix of Nemotron 3 Ultra (HF post, 2026-12-10) ===")
  val ultraT = 20.0
  val nanoSuperT = 25.0
  val ccT = 9.1
  val restT = ultraT - ccT
  println(f"${"component"}%-52s ${"tokens"}%8s  ${"share"}%s")
  val mix = Vector(
    ("Nemotron-CC: English web, released", ccT),
    ("rest of the mix: code, math, STEM, legal, synthetic", restT))
  for ((name, t) <- mix) do
    println(f"$name%-52s $t%6.1f T  ${100.0 * t / ultraT}%5.1f%% of Ultra")
  println(f"${"TOTAL (3 Ultra)"}%-52s $ultraT%6.1f T  100.0%% of Ultra")
  println(f"same 9.1T corpus against the 3 Nano / 3 Super mix:      $ccT%6.1f T  " +
    f"${100.0 * ccT / nanoSuperT}%5.1f%% of $nanoSuperT%.0f T")

  println()
  println("=== Step 2: a filter chain over " + corpus.size + " sample documents ===")
  println(f"${"doc"}%-5s ${"lang"}%5s ${"struct"}%7s ${"dedup"}%6s ${"clfA"}%5s ${"clfB"}%5s ${"pol"}%4s ${"verdict"}%8s")
  var seen = Set.empty[String]
  var langKept, structKept, dedupKept, clfKept, polKept = 0
  var clfAOnly = 0
  for d <- corpus do
    val lang = isEnglish(d)
    if lang then langKept += 1
    val struct = lang && structural(d)
    if struct then structKept += 1
    val fresh = struct && !seen.contains(norm(d.text))
    if struct then seen += norm(d.text)
    if fresh then dedupKept += 1
    val a = fresh && clfTechnical(d)
    val b = fresh && clfProse(d)
    val keepClf = a || b
    if keepClf then clfKept += 1
    if a then clfAOnly += 1
    val keep = keepClf && politicalOk(d)
    if keep then polKept += 1
    def m(b: Boolean, gate: Boolean) = if !gate then "-" else if b then "pass" else "DROP"
    println(f"${d.id}%-5s ${m(lang, true)}%5s ${m(struct, lang)}%7s ${m(fresh, struct)}%6s " +
      f"${m(a, fresh)}%5s ${m(b, fresh)}%5s ${m(politicalOk(d), keepClf)}%4s ${if keep then "KEEP" else "drop"}%8s")

  println()
  println(f"${"stage"}%-30s ${"in"}%4s ${"kept"}%5s ${"dropped"}%8s ${"yield"}%7s ${"cum"}%7s")
  val stages = Vector(
    ("1 language ID (English)", corpus.size, langKept),
    ("2 structural checks", langKept, structKept),
    ("3 exact dedup", structKept, dedupKept),
    ("4 classifier ensemble (A or B)", dedupKept, clfKept),
    ("5 political / nationalistic", clfKept, polKept))
  for (name, in, kept) <- stages do
    println(f"$name%-30s $in%4d $kept%5d ${in - kept}%8d " +
      f"${100.0 * kept / in}%6.1f%% ${100.0 * kept / corpus.size}%6.1f%%")
  println(f"classifier A alone would keep $clfAOnly%d of $dedupKept%d; the ensemble keeps $clfKept%d")

  println()
  println("=== Step 3: how much raw web text does a 9.1T corpus cost? ===")
  val yieldFrac = polKept.toDouble / corpus.size
  println(f"end-to-end yield of this chain: $polKept%d / ${corpus.size}%d = ${100 * yieldFrac}%.1f%%")
  println(f"raw tokens needed for $ccT%.1f T kept tokens: ${ccT / yieldFrac}%.1f T")
  println(f"share of the 20 T Ultra mix that is NOT the released web corpus: $restT%.1f T")
```

```text
=== Step 1: the published mix of Nemotron 3 Ultra (HF post, 2026-12-10) ===
component                                              tokens  share
Nemotron-CC: English web, released                      9.1 T   45.5% of Ultra
rest of the mix: code, math, STEM, legal, synthetic    10.9 T   54.5% of Ultra
TOTAL (3 Ultra)                                        20.0 T  100.0% of Ultra
same 9.1T corpus against the 3 Nano / 3 Super mix:         9.1 T   36.4% of 25 T

=== Step 2: a filter chain over 39 sample documents ===
doc    lang  struct  dedup  clfA  clfB  pol  verdict
d01    pass    pass   pass  pass  pass pass     KEEP
d02    pass    pass   pass  pass  pass pass     KEEP
d03    pass    pass   pass  pass  pass pass     KEEP
d04    pass    pass   pass  pass  pass pass     KEEP
d05    DROP       -      -     -     -    -     drop
d06    DROP       -      -     -     -    -     drop
d07    pass    pass   pass  DROP  pass DROP     drop
d08    pass    pass   pass  pass  pass pass     KEEP
d09    DROP       -      -     -     -    -     drop
d10    pass    pass   pass  pass  pass pass     KEEP
d11    pass    pass   pass  DROP  pass pass     KEEP
d12    pass    pass   pass  pass  pass pass     KEEP
d13    pass    pass   pass  pass  pass pass     KEEP
d14    pass    pass   pass  DROP  pass pass     KEEP
d15    pass    pass   pass  pass  pass pass     KEEP
d16    pass    DROP      -     -     -    -     drop
d17    pass    pass   pass  pass  pass pass     KEEP
d18    pass    pass   pass  DROP  pass pass     KEEP
d19    pass    pass   pass  pass  pass pass     KEEP
d20    pass    pass   pass  pass  pass pass     KEEP
x01    pass    pass   DROP     -     -    -     drop
x02    pass    pass   DROP     -     -    -     drop
x03    pass    pass   DROP     -     -    -     drop
x04    pass    pass   DROP     -     -    -     drop
x05    pass    pass   DROP     -     -    -     drop
x06    pass    pass   DROP     -     -    -     drop
x07    DROP       -      -     -     -    -     drop
x08    DROP       -      -     -     -    -     drop
x09    DROP       -      -     -     -    -     drop
x10    DROP       -      -     -     -    -     drop
x11    DROP       -      -     -     -    -     drop
x12    pass    DROP      -     -     -    -     drop
x13    DROP       -      -     -     -    -     drop
x14    pass    DROP      -     -     -    -     drop
x15    pass    DROP      -     -     -    -     drop
x16    DROP       -      -     -     -    -     drop
x17    pass    pass   pass  DROP  DROP    -     drop
x18    pass    pass   pass  DROP  DROP    -     drop
x19    pass    pass   pass  DROP  DROP    -     drop

stage                            in  kept  dropped   yield     cum
1 language ID (English)          39    29       10   74.4%   74.4%
2 structural checks              29    25        4   86.2%   64.1%
3 exact dedup                    25    19        6   76.0%   48.7%
4 classifier ensemble (A or B)   19    16        3   84.2%   41.0%
5 political / nationalistic      16    15        1   93.8%   38.5%
classifier A alone would keep 12 of 19; the ensemble keeps 16

=== Step 3: how much raw web text does a 9.1T corpus cost? ===
end-to-end yield of this chain: 15 / 39 = 38.5%
raw tokens needed for 9.1 T kept tokens: 23.7 T
share of the 20 T Ultra mix that is NOT the released web corpus: 10.9 T
```

![Documents remaining after each filter stage](assets/2026-12-11-2-chart-2.png)

*Figure 4: the filter chain's yield per stage, 39 documents in, 15 out. Generated from Step 2 of the lab output.*

### Reading the output

**Step 1 table.** Three columns: the component, its size in trillions of tokens, and its share of the 20 T denominator. Bigger is not better here — the number to notice is how concentrated the mix is in one source.

| component | tokens | share of 3 Ultra |
|---|---|---|
| Nemotron-CC: English web, released | 9.1 T | 45.5% |
| rest of the mix: code, math, STEM, legal, synthetic | 10.9 T | 54.5% |
| TOTAL (3 Ultra) | 20.0 T | 100.0% |
| same corpus against the 25 T Nano / Super mix | 9.1 T | 36.4% |

The arithmetic, with digits: 9.1 / 20.0 = 0.455, so 45.5%; the remainder is 20.0 − 9.1 = 10.9, and 10.9 / 20.0 = 0.545, so 54.5%. Against the larger mix the same 9.1 T is 9.1 / 25.0 = 0.364, so 36.4% — the corpus did not change, the denominator did.

**Verdict:** one named, released web corpus is just under half of the largest model's diet, and the same corpus is a third of the smaller models' diet; a share is only readable next to its total.

**Step 2, per-document trace.** Each row is one document; each column is one stage. `pass` means the stage kept it, `DROP` means that stage rejected it, `-` means the document was already gone and the stage never ran. The last column is the end-to-end verdict. More `pass` is not better — a chain that keeps everything is not filtering.

Worth reading row by row: `d07` passes language, structure and dedup, fails the technical classifier, passes the prose classifier, and is then removed by the political screen — the only document in the corpus that dies at stage 5. `x01`–`x06` are upper-cased copies of earlier documents; they survive language and structure and die at dedup, because normalisation lower-cases and collapses whitespace before hashing. `x17`–`x19` are English, long enough and unique, and are rejected by *both* classifiers: thin pages are what the quality stage is for.

**Verdict:** each stage has a distinct failure mode, and a document's fate is usually decided by exactly one of them; that is what makes a chain debuggable.

**Step 2, stage table.** `in` is what reached the stage, `kept` what survived it, `yield` is kept/in for that stage, `cum` is kept/39 overall. Higher yield means a gentler stage.

| stage | in | kept | yield | cum |
|---|---|---|---|---|
| 1 language ID (English) | 39 | 29 | 74.4% | 74.4% |
| 2 structural checks | 29 | 25 | 86.2% | 64.1% |
| 3 exact dedup | 25 | 19 | 76.0% | 48.7% |
| 4 classifier ensemble (A or B) | 19 | 16 | 84.2% | 41.0% |
| 5 political / nationalistic | 16 | 15 | 93.8% | 38.5% |

Tracing stage 3 with digits: 25 documents reach dedup, 6 of them normalise to a string already seen, so 25 − 6 = 19 survive; 19 / 25 = 0.760, so a 76.0% stage yield, and 19 / 39 = 0.487, so 48.7% cumulative. Note the ensemble line: classifier A alone would keep 12 of 19, the ensemble keeps 16 — the second member rescues four well-written non-technical pages that the technical classifier would have thrown away. That is the "classifier ensembling" effect the Nemotron-CC paper credits (Su et al., arXiv:2412.02595, abstract).

**Verdict:** the cumulative yield is 38.5%, and no single stage is the bottleneck — the loss is the product of five modest stages, 0.744 × 0.862 × 0.760 × 0.842 × 0.938 ≈ 0.385.

**Step 3.** With a 38.5% end-to-end yield, 9.1 T kept tokens cost 9.1 / 0.385 = 23.7 T raw tokens. The real chain's yield is lower and the real crawl far larger, but the shape is right: the crawl is always several times the corpus.

**Verdict:** "9.1 trillion tokens of web text" is the output of a pipeline, not a thing that existed before the pipeline ran.

### Cause → consequence

1. **Cause:** a model's behaviour is set by the distribution it was trained on, and that distribution is a weighted mix, not "the internet".
2. **Mechanism:** one filtered English web corpus supplies 9.1 T of 3 Ultra's 20 T tokens (45.5%), and that corpus is itself the survivor of a lossy chain — language ID, dedup, a classifier ensemble, a content screen — whose cumulative yield in the lab's miniature version is 38.5%.
3. **Consequence:** every quirk of those filters is baked into the model. A classifier that under-rates non-technical prose makes the model worse at prose; a screen that removes a class of content removes the model's fluency in it.
4. **In practice:** when you evaluate a model for a product, ask for the mix before you ask for the benchmark. Shares tell you where it is strong, the filter list tells you what it will be bad at, and the limits — a released subset, teacher models with undisclosed data, no stated copyright review — tell you what you still cannot verify and must therefore test yourself.

## Self-check
1. The post says 3 Ultra trained on about 20 trillion tokens and that Nemotron-CC supplies 9.1 trillion of that mix. What share is that, and why is the same corpus a different share for 3 Nano and 3 Super? <details><summary>Answer</summary>9.1 / 20.0 = 45.5%. 3 Nano and 3 Super trained on about 25 trillion tokens, so the same 9.1 T is 9.1 / 25.0 = 36.4% there. The corpus is fixed; the denominator — the total mix — changes, so the share changes with it.</details>
2. Pretraining, SFT and RL each consume a different kind of data. What is released for each, and why can RL not release "the answers"? <details><summary>Answer</summary>Pretraining releases corpora of raw text (web, code, maths, STEM, legal, plus synthetic rephrasings). SFT releases prompt/answer pairs, where answers were written by open teacher models and then filtered and verified. RL tasks are scored by an automatic checker — unit tests, a known numeric answer, a schema check — so there is no single reference answer to publish; the post says the released data is the set of prompts and environments.</details>
3. Nemotron scores 83 out of 100 on the Artificial Analysis Openness Index and 72 of its training datasets are public. Name two things that score still does not let you verify. <details><summary>Answer</summary>Any two of: the released datasets are explicitly a subset of the training data, so the rest is unseen; the synthetic portions were generated by third-party open models (DeepSeek, GLM, gpt-oss, Kimi, Mistral, phi-4, Qwen and earlier Nemotron models) whose own training data is not fully disclosed; for images only annotations and pointers to source images are released, not the images; the post names no single licence — each dataset card carries its own — and it does not discuss copyright clearance or legal review.</details>

## Sources
- [The Open Data Behind Nemotron Models](https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models) — Will Jennings, Michael Boone, Timo Roman, Reka Kovacs, Jane Polak Scowcroft, Vikranth Jeyakumar, Apoorv Chaudhary (NVIDIA), 10 December 2026 — the primary source: token totals (25 T / 20 T), the 9.1 T Nemotron-CC share, the three training stages and what is released for each, the synthetic-data quality controls including the political/nationalistic filter, the 83/100 openness score, the 72 public datasets, the ~338,000 RL prompts, and the stated limits (released subset, image annotations only, third-party generator models, Gemma-based Bolt E4B); accessed 2026-12-11.
- [Nemotron-CC: Transforming Common Crawl into a Refined Long-Horizon Pretraining Dataset](https://arxiv.org/abs/2412.02595) — Dan Su, Kezhi Kong, Ying Lin, Joseph Jennings, Brandon Norick, Markus Kliegl, Mostofa Patwary, Mohammad Shoeybi, Bryan Catanzaro (NVIDIA), 3 December 2024 — the mechanism behind the web half of the mix: classifier ensembling, synthetic rephrasing of low-quality pages, reduced reliance on heuristic filters, and the unique-real-tokens comparison that motivates deduplication; the shape of Figure 3 is adapted from it; accessed 2026-12-11.
