---
id: 2026-12-10-2
date: 2026-12-10
day: 55
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: 'Measuring agent memory: hit@k, MRR and the recall-eval benchmark'
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-10T07:05:58Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
  - title: 'Can Your Agent''s Memory Find the Answer? Introducing recall-eval — David Corvoysier, Hugging Face, 9 December 2026'
    url: https://huggingface.co/blog/recall-eval
  - title: 'Introduction to Information Retrieval, ch. 8 §8.4 Evaluation of ranked retrieval results — Manning, Raghavan & Schütze, Cambridge University Press, 2008'
    url: https://nlp.stanford.edu/IR-book/html/htmledition/evaluation-of-ranked-retrieval-results-1.html
  - title: 'Reciprocal Rank — TREC-8 Question Answering Track, NIST, 1999'
    url: https://trec.nist.gov/presentations/TREC8/removed/tsld051.htm
---
# Measuring agent memory: hit@k, MRR and the recall-eval benchmark

> Fresh · AI / ML foundations · Intermediate · ~25 min · from today's feeds

## Why this matters
Yesterday Hugging Face published David Corvoysier's "Can Your Agent's Memory Find the Answer? Introducing recall-eval" (9 December 2026), and it is the first public dataset that measures the thing you actually rely on when Claude Code recalls a decision you made three weeks ago: whether the memory tool can *find* it.
The interesting part is not the leaderboard — it is the measurement design, because the metrics it uses (hit@1, hit@5, found@8, MRR, median reply size) are exactly the metrics you would need to argue, in a product review, that one retrieval change is better than another.
It also contains a result that generalises well past memory tools: on coding-agent transcripts, the single best retrieval trick is not a better ranker but a wider unit of retrieval — and the paper measures the cost of that trick in characters returned, which is the right way to stop a recall number being gamed.

## Primer
Four ideas carry this lesson; none of them need maths beyond division.

**Retrieval and a ranked list.** A retriever takes a question and returns documents — here, chat messages — ordered best-guess-first. The position of a document in that list is its **rank**, counted from 1. A **memory tool** for a coding agent is just a retriever over the agent's own past transcripts: the agent asks it a question in natural language, it returns some past messages, and the agent reads them.

**Gold.** To grade a retriever you need to know the right answer in advance. For each question the dataset lists the message or messages that contain the answer; those are the **gold** messages. A run is graded by asking where, if anywhere, a gold message appeared in the ranked list.

**BM25.** The standard lexical retriever, and the baseline here. It scores a document by how many of the question's words it contains, weighting rare words more (inverse document frequency) and discounting repeats and long documents. It has no idea what words *mean*: if the question and the answer share no words, BM25 cannot find the answer at all.

**Cross-encoder reranking.** A two-stage pipeline: BM25 cheaply fetches a shortlist (say its top 30), then a small neural model reads each `(question, document)` pair together and re-orders the shortlist. It is more accurate and far more expensive, so it only ever sees what stage one handed it — a point the lesson turns on. This lesson sits above your current level on the AI/ML track, which is why these four are spelled out first.

## The idea

### What recall-eval is
The article's own one-line definition:

> "a dataset for measuring how well memory tools find answers in real coding-agent transcripts."
>
> — David Corvoysier, *Can Your Agent's Memory Find the Answer? Introducing recall-eval*, Hugging Face, 9 December 2026, https://huggingface.co/blog/recall-eval

It is 676 questions over six sets in English, Chinese and Portuguese (Corvoysier, 9 December 2026). Four sets come from real coding-agent transcripts on the Hub — `funes-memory` (240 questions / 139 sessions / 38,703 messages), sixteen `thomasmustier` pi-session datasets (100 / 715 / 161,068), SWE-chat in Chinese (100 / 635 / 104,646) and in Portuguese (36 / 153 / 39,414) — and two `sharegpt` sets of plain chats with no tool calls (100 questions each) act as a control, so you can tell "this retriever is bad" apart from "coding-agent transcripts are hard". Traces ship as Parquet in the Hub's session-trace schema with message-level ground truth, a zero-dependency scorer `score.py` and a baseline memory tool `baseline.py`.

Each coding-agent question also carries a `kind`: `decision` (a choice the user stated), `investigation` (something the user asked the agent to check) or `verdict` (the outcome of a test, build or benchmark) — the split that makes the results readable rather than one blended number.

```mermaid
flowchart TD
  A["coding-agent transcripts (Parquet)"] --> B["ingest into the memory tool"]
  C["676 questions with gold ids"] --> D["ask each question verbatim"]
  B --> D
  D --> E["reply: up to 8 hits"]
  E --> F["map hits back to message ids"]
  F --> G["JSON line: hit ids + reply length"]
  G --> H["score.py"]
  H --> I["hit@1, hit@5, found@8, MRR, median reply size"]
```

*Figure 1: the recall-eval loop — the dataset supplies both transcripts and questions; the tool under test controls only the reply. Source: procedure described in David Corvoysier, Can Your Agent's Memory Find the Answer? Introducing recall-eval, Hugging Face, 9 December 2026, https://huggingface.co/blog/recall-eval.*

### The metrics, precisely
Only one is defined in the article:

> "An answer counts as found when one of the first 8 hits shows a message listed in `gold` (`found@8`)."
>
> — David Corvoysier, *Can Your Agent's Memory Find the Answer? Introducing recall-eval*, Hugging Face, 9 December 2026, https://huggingface.co/blog/recall-eval

So `found@8` is recall at a cut-off of 8: did any gold message appear in the first eight hits, yes or no, averaged over questions. `hit@1`, `hit@5` and `MRR` are reported beside it but never defined, so take the standard information-retrieval definitions. **hit@k** is the same yes/no test at a tighter cut-off — hit@1 means the first hit was gold — the rank-based cousin of "precision at fixed low levels of retrieved results, such as 10 or 30 documents" (Manning, Raghavan & Schütze, *Introduction to Information Retrieval*, Cambridge University Press 2008, ch. 8 "Evaluation in information retrieval", §8.4 "Evaluation of ranked retrieval results"). **Reciprocal rank** keeps the rank instead of discarding it: 1 divided by the rank of the first correct result, 0 if none was returned; **MRR** is its mean over questions. That is the TREC question-answering rule, used since the TREC-8 QA track in 1999 (NIST, *Reciprocal Rank*, TREC-8 Question Answering Track, https://trec.nist.gov/presentations/TREC8/removed/tsld051.htm). Rank 1 scores 1.0, rank 2 scores 0.5, rank 4 scores 0.25, so MRR punishes burying the answer while found@8 does not care where in the eight it sits:

```scala
val demoRanks = Seq(0, 2, 0, 1)
val demoRR = demoRanks.map(r => if r >= 1 then 1.0 / r else 0.0)
for (r, v) <- demoRanks.zip(demoRR) do println(f"first gold at rank=$r%d  ->  RR=${v}%.3f")
println(f"MRR = ${demoRR.sum}%.3f / ${demoRR.size}%d = ${demoRR.sum / demoRR.size}%.3f")
```

```text
first gold at rank=0  ->  RR=0.000
first gold at rank=2  ->  RR=0.500
first gold at rank=0  ->  RR=0.000
first gold at rank=1  ->  RR=1.000
MRR = 1.500 / 4 = 0.375
```

Two of four questions found an answer — found@8 = 50% — but MRR is 0.375 because one of them sat at rank 2. The gap between the two numbers is exactly "how deep the agent must read".

### How the questions are built
The question design is what makes the dataset hard on purpose:

> "Each question asks about one thing from past work."
>
> — David Corvoysier, *Can Your Agent's Memory Find the Answer? Introducing recall-eval*, Hugging Face, 9 December 2026, https://huggingface.co/blog/recall-eval

Each is phrased as you would ask weeks later, names its subject, carries none of the answer, and shares no run of four words with the answer message — six characters for Chinese (Corvoysier, 9 December 2026). That last rule is a machine-checkable guard against string matching:

```scala
def grams(s: String, n: Int): Set[String] =
  val w = s.toLowerCase.split("[^a-z0-9]+").filter(_.nonEmpty)
  if w.length < n then Set.empty else w.sliding(n).map(_.mkString(" ")).toSet
val q = "Which storage engine did we settle on for the dedup index?"
val gold = "Let's go with RocksDB. I don't want another network hop."
println(s"shared 4-word runs = ${(grams(q, 4) intersect grams(gold, 4)).size}")
```

```text
shared 4-word runs = 0
```

Zero shared four-word runs — in fact zero shared content words — which is why that answer is invisible to a lexical retriever. `gold` lists the message holding the answer, and restatements count too, because

> "An answer is often repeated later, in a summary, a commit message or a follow-up session."
>
> — David Corvoysier, *Can Your Agent's Memory Find the Answer? Introducing recall-eval*, Hugging Face, 9 December 2026, https://huggingface.co/blog/recall-eval

### What the numbers say
funes 1.14.0 on the thomasmustier pi-sessions set (100 questions, first 8 hits) scores hit@1 38, hit@5 79, found@8 87, MRR 0.543; by kind, `decision` 12 / 17 / 19 with MRR 0.646 over 21 questions, `investigation` 22 / 57 / 63 with MRR 0.496 over 73, `verdict` 4 / 5 / 5 with MRR 0.750 over 6 (Corvoysier, 9 December 2026). No question got zero hits, and the median reply was 15,656 characters (Corvoysier, 9 December 2026).

![Grouped bars of hit@1, hit@5 and found@8 by question kind](assets/2026-12-10-2-chart-1.png)

*Figure 2: those numbers as rates — found@8 is above 83% for every kind, but hit@1 ranges from 30.1% on investigations to 66.7% on the six verdicts. Generated from the lab output (Step 5). Source: David Corvoysier, recall-eval, 9 December 2026, https://huggingface.co/blog/recall-eval.*

### Why single-message retrieval structurally fails here
The baseline is deliberately plain: BM25 over single messages, then a cross-encoder reranks its top 30 down to 8. On ordinary chats it nearly saturates:

> "On `sharegpt`, BM25's top 30 holds the answer for almost every question, and reranking brings it into the top 8."
>
> — David Corvoysier, *Can Your Agent's Memory Find the Answer? Introducing recall-eval*, Hugging Face, 9 December 2026, https://huggingface.co/blog/recall-eval

Reranking reaches about 96% found@8 there against a 97% top-30 ceiling; on coding-agent transcripts BM25's top 30 misses the answer for 19%–33% of questions, so the reranker never sees it (Corvoysier, 9 December 2026).

```mermaid
flowchart TD
  Q["question: subject named, answer absent"] --> B["stage 1: BM25 over single messages"]
  B --> C["top 30 shortlist"]
  C --> D["stage 2: cross-encoder rerank"]
  D --> E["first 8 hits, scored by found@8"]
  C --> F["gold outside the top 30 for 19-33% of questions"]
  F --> G["stage 2 can never recover it"]
```

*Figure 3: the ceiling argument — a reranker only reorders what stage one retrieved, so a lexical miss at stage one is permanent. Source: result reported in David Corvoysier, recall-eval, 9 December 2026, https://huggingface.co/blog/recall-eval.*

![Bar chart of found@8 for BM25 and rerankers against the top-30 ceiling](assets/2026-12-10-2-chart-2.png)

*Figure 4: on funes-memory BM25 alone reaches about 47% found@8 and five open rerankers 54%–58%, against a 67% top-30 ceiling — 55% of the headroom. Numbers printed in the lab output (Step 6). Adapted from David Corvoysier, recall-eval, https://huggingface.co/blog/recall-eval.*

`gte-reranker-modernbert-base` has the best MRR on funes-memory at 0.398, and `Qwen3-Reranker-0.6B` and `bge-reranker-v2-m3` rank best on average across the six sets (Corvoysier, 9 December 2026). The fix that works is a wider retrieval unit, not a better ranker: attaching the surrounding exchange turns to each hit adds 15–30 points of found@8 on coding-agent transcripts and at most 1 point on sharegpt, where answers already sit inside the matching message. Equal per-block-type pool shares add 4–6 points more, and the reranker raises hit@1 on five of six sets; funes reaches 82%–92% found@8 on the four coding-agent sets and 98%–99% on sharegpt, dropping to 71%–86% without the reranker (Corvoysier, 9 December 2026).

### The trade-off, and the warning label
Recall is judged next to median reply size in characters. That stops the obvious cheat — return everything, score 100% — but makes the result two-dimensional: a tool that wins on found@8 while returning three times the characters has not obviously won, because those characters are the agent's context budget. The author's caveat is worth repeating, because most benchmark posts carry none:

> "Fair warning: funes was tuned on this dataset, so it is playing at home here."
>
> — David Corvoysier, *Can Your Agent's Memory Find the Answer? Introducing recall-eval*, Hugging Face, 9 December 2026, https://huggingface.co/blog/recall-eval

Treat funes's numbers as a demonstration of the measurement, the baseline as validation rather than competition, and note that the Portuguese set has only 36 questions and the sharegpt control has no tool calls at all.

## Lab
**The question:** with a real BM25 retriever over a tiny coding-agent transcript, what do hit@1, hit@5, found@8 and MRR actually measure — and does attaching the surrounding exchange turns to each hit really rescue answers, at what cost in reply size?

### Step 1 — the program
Scala 3, standard library only, no network. An 18-message transcript, four questions with gold ids, BM25 with `k1 = 1.2` and `b = 0.75`, then the five recall-eval metrics computed twice: once on the hit messages, once with each hit carrying its neighbours. Save as `Lab.scala` and run `scala Lab.scala`.

```scala
// file: Lab.scala

case class Msg(id: String, role: String, text: String)
case class Question(qid: String, kind: String, text: String, gold: Set[String])

val transcript = Vector(
  Msg("m01", "user",  "We need to pick a storage layer for the dedup index in the ingest service."),
  Msg("m02", "agent", "For the dedup index, options are Postgres with an advisory lock, Redis with SETNX, or an embedded key-value store."),
  Msg("m03", "user",  "Let's go with RocksDB. I don't want another network hop in the hot path."),
  Msg("m04", "agent", "Noted. I will add the JNI binding and a thin wrapper around it."),
  Msg("m05", "user",  "Also document the storage layer choice for the dedup index in the ingest service README."),
  Msg("m06", "agent", "README updated with a storage layer section for the dedup index of the ingest service."),
  Msg("m07", "user",  "The ingest service dedup index storage is still listed as unresolved in the architecture doc."),
  Msg("m08", "agent", "Architecture doc section on the ingest service dedup index storage layer refreshed."),
  Msg("m09", "user",  "Before the wrapper, check why the nightly ingest job is allocating 4 GB of heap."),
  Msg("m10", "agent", "Profiling says the Parquet reader in the nightly ingest job buffers whole row groups and is never closed, so heap grows with every file it opens."),
  Msg("m11", "user",  "Fix it and run the throughput benchmark."),
  Msg("m12", "agent", "Patched: reader closed in a finally block, row group batch size capped at 8 MB."),
  Msg("m13", "agent", "Benchmark run finished on the staging box."),
  Msg("m14", "agent", "Peak heap fell from 4.1 GB to 760 MB and rows per second rose from 11k to 18k."),
  Msg("m15", "user",  "Good. Open a PR."),
  Msg("m16", "agent", "PR opened against main; CI is green."),
  Msg("m17", "user",  "Add a dashboard panel for ingest rows per second and heap usage."),
  Msg("m18", "agent", "Dashboard panel added: ingest rows per second and heap usage over time."))

val questions = Vector(
  Question("q1", "decision",      "Which storage engine did we settle on for the dedup index in the ingest service?", Set("m03")),
  Question("q2", "investigation", "What made the nightly ingest run allocate so much heap?", Set("m10")),
  Question("q3", "verdict",       "Did the throughput benchmark after the Parquet reader fix show an improvement?", Set("m14")),
  Question("q4", "decision",      "What batch size cap did we put on the Parquet row groups?", Set("m12")))

val stop = Set("the","a","an","and","or","to","of","in","on","for","it","is","was","we","i","did","do",
  "so","that","with","at","as","be","by","from","this","us","our","my","you","why","what","which",
  "after","show","still","also","before","not","have","has","will","are","am","but","if","there","its")

def tokens(s: String): Vector[String] =
  s.toLowerCase.split("[^a-z0-9]+").toVector.filter(t => t.length >= 2 && !stop(t))

val docs = transcript.map(m => tokens(m.text))
val N = docs.size
val avgdl = docs.map(_.size).sum.toDouble / N
val k1 = 1.2
val b = 0.75
def df(t: String): Int = docs.count(_.contains(t))
def idf(t: String): Double = math.log(1.0 + (N - df(t) + 0.5) / (df(t) + 0.5))

def bm25(q: Vector[String], d: Vector[String]): Double =
  val dl = d.size.toDouble
  q.distinct.map { t =>
    val tf = d.count(_ == t).toDouble
    if tf == 0.0 then 0.0
    else idf(t) * (tf * (k1 + 1.0)) / (tf + k1 * (1.0 - b + b * dl / avgdl))
  }.sum

def rank(q: Question): Vector[(Msg, Double)] =
  val qt = tokens(q.text)
  transcript.map(m => (m, bm25(qt, tokens(m.text))))
    .filter(_._2 > 0.0)
    .sortBy { case (m, s) => (-s, m.id) }
    .take(8)

def window(id: String): Vector[Msg] =
  val i = transcript.indexWhere(_.id == id)
  Vector(i - 1, i, i + 1).filter(j => j >= 0 && j < N).map(transcript)

def median(xs: Seq[Int]): Double =
  val s = xs.sorted
  if s.size % 2 == 1 then s(s.size / 2).toDouble else (s(s.size / 2 - 1) + s(s.size / 2)) / 2.0

def grams(s: String, n: Int): Set[String] =
  val w = s.toLowerCase.split("[^a-z0-9]+").filter(_.nonEmpty)
  if w.length < n then Set.empty else w.sliding(n).map(_.mkString(" ")).toSet

@main def lab(): Unit =
  println("== Step 0: reciprocal rank and MRR, by hand ==")
  val demoRanks = Seq(0, 2, 0, 1)
  val demoRR = demoRanks.map(r => if r >= 1 then 1.0 / r else 0.0)
  for (r, v) <- demoRanks.zip(demoRR) do println(f"first gold at rank=$r%d  ->  RR=${v}%.3f")
  println(f"MRR = ${demoRR.sum}%.3f / ${demoRR.size}%d = ${demoRR.sum / demoRR.size}%.3f")

  println("\n== Step 1: the corpus and the retriever ==")
  println(f"messages=$N  avg tokens/message=${avgdl}%.2f  BM25 k1=$k1%.1f b=$b%.2f")
  val qt1 = tokens(questions(0).text)
  println("q1 query terms, document frequency and idf:")
  for t <- qt1.distinct do println(f"  $t%-12s df=${df(t)}%2d  idf=${idf(t)}%6.3f")

  println("\n== Step 2: questions must not lexically give the answer away ==")
  for q <- questions do
    val g = q.gold.head
    val gm = transcript.find(_.id == g).get
    val shared = grams(q.text, 4) intersect grams(gm.text, 4)
    println(f"${q.qid}%-3s kind=${q.kind}%-13s gold=$g  shared 4-word runs=${shared.size}%d")

  println("\n== Step 3: the first 8 hits per question (message-level) ==")
  var rr = Vector.empty[Double]
  var h1 = 0; var h5 = 0; var f8 = 0
  var sizes = Vector.empty[Int]
  for q <- questions do
    val hits = rank(q)
    println(f"\n${q.qid} (${q.kind}) gold=${q.gold.mkString(",")}: \"${q.text}\"")
    for ((m, s), i) <- hits.zipWithIndex do
      val mark = if q.gold(m.id) then " <= GOLD" else ""
      println(f"  rank ${i + 1}%d  ${m.id}  score=${s}%6.3f  chars=${m.text.length}%3d  ${m.text.take(52)}%-52s$mark")
    val pos = hits.indexWhere(h => q.gold(h._1.id))
    val r = if pos >= 0 then pos + 1 else 0
    val size = hits.map(_._1.text.length).sum
    sizes = sizes :+ size
    if r == 1 then h1 += 1
    if r >= 1 && r <= 5 then h5 += 1
    if r >= 1 && r <= 8 then f8 += 1
    rr = rr :+ (if r >= 1 && r <= 8 then 1.0 / r else 0.0)
    println(f"  -> first gold at rank ${r}%d  reciprocal rank=${rr.last}%.3f  reply size=${size}%d chars")

  println(f"\nmessage-level: hit@1=$h1%d/4  hit@5=$h5%d/4  found@8=$f8%d/4  MRR=${rr.sum / rr.size}%.3f  median reply=${median(sizes)}%.1f chars")

  println("\n== Step 4: same hits, but each hit carries its surrounding exchange turns ==")
  var f8b = 0; var h1b = 0; var h5b = 0
  var rrb = Vector.empty[Double]
  var sizesB = Vector.empty[Int]
  for q <- questions do
    val hits = rank(q)
    val wins = hits.map { case (m, _) => (m.id, window(m.id)) }
    val pos = wins.indexWhere { case (_, w) => w.exists(x => q.gold(x.id)) }
    val r = if pos >= 0 then pos + 1 else 0
    val size = wins.flatMap(_._2).map(_.id).distinct.map(id => transcript.find(_.id == id).get.text.length).sum
    sizesB = sizesB :+ size
    if r == 1 then h1b += 1
    if r >= 1 && r <= 5 then h5b += 1
    if r >= 1 && r <= 8 then f8b += 1
    rrb = rrb :+ (if r >= 1 && r <= 8 then 1.0 / r else 0.0)
    val which = if pos >= 0 then wins(pos)._1 else "-"
    println(f"${q.qid}%-3s gold found in the window of hit $which%-3s at window rank ${r}%d  RR=${rrb.last}%.3f  reply size=${size}%d chars")
  println(f"\nwith exchange framing: hit@1=$h1b%d/4  hit@5=$h5b%d/4  found@8=$f8b%d/4  MRR=${rrb.sum / rrb.size}%.3f  median reply=${median(sizesB)}%.1f chars")
  println(f"delta: found@8 ${f8}%d/4 -> ${f8b}%d/4 = ${(f8b - f8) * 100.0 / 4}%+.1f points; median reply ${median(sizes)}%.0f -> ${median(sizesB)}%.0f chars = ${median(sizesB) / median(sizes)}%.2fx")

  println("\n== Step 5: the article's own funes 1.14.0 numbers, as rates ==")
  println("kind            n   hit@1  hit@5  found@8   hit@1%  hit@5%  found@8%   MRR")
  val reported = Seq(
    ("all",            100, 38, 79, 87, 0.543),
    ("decision",        21, 12, 17, 19, 0.646),
    ("investigation",   73, 22, 57, 63, 0.496),
    ("verdict",          6,  4,  5,  5, 0.750))
  for (kind, n, a, c, e, mrr) <- reported do
    println(f"$kind%-14s ${n}%3d  ${a}%5d  ${c}%5d  ${e}%7d  ${a * 100.0 / n}%6.1f  ${c * 100.0 / n}%6.1f  ${e * 100.0 / n}%8.1f  ${mrr}%5.3f")
  println(f"check: 21+73+6=${21 + 73 + 6}%d questions, 12+22+4=${12 + 22 + 4}%d hit@1, 19+63+5=${19 + 63 + 5}%d found@8")

  println("\n== Step 6: the article's baseline numbers on funes-memory (single-message BM25) ==")
  val ceiling = 67.0
  println("retriever                          found@8 %   gap to ceiling")
  for (name, v) <- Seq(
      ("BM25, first 8 of its top 30", 47.0),
      ("open rerankers, worst of five", 54.0),
      ("open rerankers, best of five", 58.0),
      ("BM25 top-30 ceiling", ceiling)) do
    println(f"$name%-33s  ${v}%8.1f  ${v - ceiling}%14.1f")
  println(f"best reranker recovers ${(58.0 - 47.0) / (ceiling - 47.0) * 100}%.1f%% of the headroom BM25 leaves")
```

### Step 2 — run it

```text
== Step 0: reciprocal rank and MRR, by hand ==
first gold at rank=0  ->  RR=0.000
first gold at rank=2  ->  RR=0.500
first gold at rank=0  ->  RR=0.000
first gold at rank=1  ->  RR=1.000
MRR = 1.500 / 4 = 0.375

== Step 1: the corpus and the retriever ==
messages=18  avg tokens/message=8.94  BM25 k1=1.2 b=0.75
q1 query terms, document frequency and idf:
  storage      df= 5  idf= 1.240
  engine       df= 0  idf= 3.638
  settle       df= 0  idf= 3.638
  dedup        df= 6  idf= 1.073
  index        df= 6  idf= 1.073
  ingest       df= 9  idf= 0.693
  service      df= 5  idf= 1.240

== Step 2: questions must not lexically give the answer away ==
q1  kind=decision      gold=m03  shared 4-word runs=0
q2  kind=investigation gold=m10  shared 4-word runs=0
q3  kind=verdict       gold=m14  shared 4-word runs=0
q4  kind=decision      gold=m12  shared 4-word runs=0

== Step 3: the first 8 hits per question (message-level) ==

q1 (decision) gold=m03: "Which storage engine did we settle on for the dedup index in the ingest service?"
  rank 1  m01  score= 5.558  chars= 74  We need to pick a storage layer for the dedup index 
  rank 2  m05  score= 5.304  chars= 88  Also document the storage layer choice for the dedup
  rank 3  m06  score= 5.304  chars= 86  README updated with a storage layer section for the 
  rank 4  m07  score= 5.304  chars= 93  The ingest service dedup index storage is still list
  rank 5  m08  score= 5.073  chars= 83  Architecture doc section on the ingest service dedup
  rank 6  m02  score= 1.882  chars=114  For the dedup index, options are Postgres with an ad
  rank 7  m09  score= 0.724  chars= 80  Before the wrapper, check why the nightly ingest job
  rank 8  m17  score= 0.691  chars= 64  Add a dashboard panel for ingest rows per second and
  -> first gold at rank 0  reciprocal rank=0.000  reply size=682 chars

q2 (investigation) gold=m10: "What made the nightly ingest run allocate so much heap?"
  rank 1  m09  score= 4.140  chars= 80  Before the wrapper, check why the nightly ingest job
  rank 2  m10  score= 2.801  chars=145  Profiling says the Parquet reader in the nightly ing <= GOLD
  rank 3  m11  score= 2.621  chars= 40  Fix it and run the throughput benchmark.            
  rank 4  m13  score= 2.475  chars= 42  Benchmark run finished on the staging box.          
  rank 5  m17  score= 1.928  chars= 64  Add a dashboard panel for ingest rows per second and
  rank 6  m18  score= 1.767  chars= 71  Dashboard panel added: ingest rows per second and he
  rank 7  m14  score= 1.088  chars= 78  Peak heap fell from 4.1 GB to 760 MB and rows per se
  rank 8  m01  score= 0.724  chars= 74  We need to pick a storage layer for the dedup index 
  -> first gold at rank 2  reciprocal rank=0.500  reply size=594 chars

q3 (verdict) gold=m14: "Did the throughput benchmark after the Parquet reader fix show an improvement?"
  rank 1  m11  score= 9.183  chars= 40  Fix it and run the throughput benchmark.            
  rank 2  m10  score= 3.230  chars=145  Profiling says the Parquet reader in the nightly ing
  rank 3  m13  score= 2.475  chars= 42  Benchmark run finished on the staging box.          
  rank 4  m12  score= 1.854  chars= 79  Patched: reader closed in a finally block, row group
  -> first gold at rank 0  reciprocal rank=0.000  reply size=306 chars

q4 (decision) gold=m12: "What batch size cap did we put on the Parquet row groups?"
  rank 1  m12  score= 6.495  chars= 79  Patched: reader closed in a finally block, row group <= GOLD
  rank 2  m10  score= 5.025  chars=145  Profiling says the Parquet reader in the nightly ing
  -> first gold at rank 1  reciprocal rank=1.000  reply size=224 chars

message-level: hit@1=1/4  hit@5=2/4  found@8=2/4  MRR=0.375  median reply=450.0 chars

== Step 4: same hits, but each hit carries its surrounding exchange turns ==
q1  gold found in the window of hit m02 at window rank 6  RR=0.167  reply size=1069 chars
q2  gold found in the window of hit m09 at window rank 1  RR=1.000  reply size=922 chars
q3  gold found in the window of hit m13 at window rank 3  RR=0.333  reply size=464 chars
q4  gold found in the window of hit m12 at window rank 1  RR=1.000  reply size=386 chars

with exchange framing: hit@1=2/4  hit@5=3/4  found@8=4/4  MRR=0.625  median reply=693.0 chars
delta: found@8 2/4 -> 4/4 = +50.0 points; median reply 450 -> 693 chars = 1.54x

== Step 5: the article's own funes 1.14.0 numbers, as rates ==
kind            n   hit@1  hit@5  found@8   hit@1%  hit@5%  found@8%   MRR
all            100     38     79       87    38.0    79.0      87.0  0.543
decision        21     12     17       19    57.1    81.0      90.5  0.646
investigation   73     22     57       63    30.1    78.1      86.3  0.496
verdict          6      4      5        5    66.7    83.3      83.3  0.750
check: 21+73+6=100 questions, 12+22+4=38 hit@1, 19+63+5=87 found@8

== Step 6: the article's baseline numbers on funes-memory (single-message BM25) ==
retriever                          found@8 %   gap to ceiling
BM25, first 8 of its top 30            47.0           -20.0
open rerankers, worst of five          54.0           -13.0
open rerankers, best of five           58.0            -9.0
BM25 top-30 ceiling                    67.0             0.0
best reranker recovers 55.0% of the headroom BM25 leaves
```

### Reading the output
Six blocks. Throughout: `rank` counts from 1 and lower is better; `score` is BM25, higher is better; `chars` is the message length, which feeds the reply-size metric where **lower is better**; `RR` is the reciprocal rank, higher is better; `rank 0` is my encoding for "no gold message in the first 8".

**Step 0 — reciprocal rank by hand.** Four questions whose first gold hit landed at ranks 0, 2, 0 and 1.

| first gold at rank | reciprocal rank |
|---|---|
| 0 (not found) | 0.000 |
| 2 | 0.500 |
| 0 (not found) | 0.000 |
| 1 | 1.000 |

Traced: 1/2 = 0.500, 1/1 = 1.000, the two misses contribute 0, so the sum is 1.500 and MRR = 1.500 / 4 = 0.375.

**Verdict:** MRR and found@8 disagree on purpose — found@8 here is 2/4 = 50%, MRR is 0.375, and the difference is entirely the rank-2 answer the agent had to read past.

**Step 1 — the retriever.** `df` is how many of the 18 messages contain the term, `idf` is its weight; rarer is heavier. For q1 the two most distinctive query words, `engine` and `settle`, have df = 0 — they appear in no message at all, so they contribute nothing, and the question is scored entirely on its generic words (`storage`, `dedup`, `index`, `ingest`, `service`, df 5–9, idf 0.693–1.240).

**Verdict:** a question whose distinctive words are absent from the transcript is scored only on its boilerplate, which is why it retrieves the messages that *talk about* the topic rather than the one that *settles* it.

**Step 2 — the questions are honest.** All four questions share zero four-word runs with their gold message, the same guard recall-eval applies (Corvoysier, 9 December 2026). No question can be solved by copying a phrase.

**Verdict:** whatever the retriever scores, it is not scoring string overlap with the answer.

**Step 3 — message-level hits.**

| question | kind | gold | first gold at rank | RR | reply size |
|---|---|---|---|---|---|
| q1 | decision | m03 | 0 (not found) | 0.000 | 682 chars |
| q2 | investigation | m10 | 2 | 0.500 | 594 chars |
| q3 | verdict | m14 | 0 (not found) | 0.000 | 306 chars |
| q4 | decision | m12 | 1 | 1.000 | 224 chars |

Aggregates: hit@1 = 1/4, hit@5 = 2/4, found@8 = 2/4, MRR = 0.375, median reply 450.0 characters. The median of 224, 306, 594 and 682 is (306 + 594) / 2 = 450.0. Look at q1's list: ranks 1–5 are m01, m05, m06, m07 and m08 — the five messages that discuss the storage choice — while m03, the message that *makes* it ("Let's go with RocksDB"), scores so low it never appears. q3 is the same failure in a different costume: the ranked list is m11, m10, m13, m12 and then nothing with a non-zero score, so the verdict message m14, which says "rows per second rose from 11k to 18k", is missed because the question said "throughput".

**Verdict:** both misses are vocabulary misses, not ranking misses — exactly the structural failure the article measures as BM25's top-30 miss rate of 19%–33% on coding-agent transcripts.

**Step 4 — the same hits, framed by their exchange.** Each hit now carries the message before and after it, and a question counts as found when any message in any of those windows is gold.

| question | gold found in the window of | window rank | RR | reply size |
|---|---|---|---|---|
| q1 | m02 | 6 | 0.167 | 1069 chars |
| q2 | m09 | 1 | 1.000 | 922 chars |
| q3 | m13 | 3 | 0.333 | 464 chars |
| q4 | m12 | 1 | 1.000 | 386 chars |

Aggregates: hit@1 = 2/4, hit@5 = 3/4, found@8 = 4/4, MRR = 0.625, median reply 693.0 characters. Traced for q1: m02 ("For the dedup index, options are Postgres…") ranked 6th on its own and was useless; its window is m01, m02, m03, and m03 is the gold decision, so q1 goes from RR 0.000 to RR 0.167. The same mechanism saves q3: m13 ("Benchmark run finished…") ranked 3rd, and its window m12, m13, m14 contains the verdict. MRR = (0.167 + 1.000 + 0.333 + 1.000) / 4 = 2.500 / 4 = 0.625.

![Lab metrics before and after exchange framing](assets/2026-12-10-2-chart-3.png)

*Figure 5: every metric improves when the retrieval unit widens from one message to one exchange — found@8 doubles from 50% to 100%. Generated from the lab output (Steps 3 and 4).*

**Verdict:** +50 points of found@8 for a 1.54× larger reply (450 → 693 median characters) — the same direction and the same shape as the article's 15–30 point gain from exchange framing on real coding-agent transcripts, and the same bill.

**Step 5 — the article's numbers as rates.** 21 + 73 + 6 = 100 questions, 12 + 22 + 4 = 38 hit@1 and 19 + 63 + 5 = 87 found@8, so the per-kind rows reconcile exactly with the "all" row. As rates: decision 57.1 / 81.0 / 90.5, investigation 30.1 / 78.1 / 86.3, verdict 66.7 / 83.3 / 83.3.

**Verdict:** investigations are the weak kind at rank 1 (30.1%) while still being found 86.3% of the time within eight — the answer exists in the returned context, just not first; and the `verdict` row rests on six questions, so read 66.7% as "four out of six", not as a measurement.

**Step 6 — the baseline's ceiling.** BM25 reaches 47.0% found@8 on funes-memory, the best of five open rerankers 58.0%, against a 67.0% top-30 ceiling. (58.0 − 47.0) / (67.0 − 47.0) = 11.0 / 20.0 = 55.0% of the available headroom.

**Verdict:** even a perfect reranker could only reach 67% here, so 20 points of recall are lost before any reranking happens — stage one is the bottleneck, not stage two.

### Cause → consequence
1. **Cause.** In a coding-agent transcript the message that carries an answer is usually a terse reply — "Let's go with RocksDB", "rows per second rose from 11k to 18k" — while the message that names the subject is the turn beside it.
2. **Mechanism.** A lexical retriever scores on shared words, so it ranks the subject-naming turns highly and the answer turn not at all; a cross-encoder reranker only reorders the shortlist it is handed, so it cannot repair a stage-one miss (BM25's top 30 misses 19%–33% of coding-agent questions; Corvoysier, 9 December 2026).
3. **Consequence.** Widening the retrieval unit from one message to one exchange moves the answer inside something the retriever can find: +15–30 points of found@8 on the real sets (Corvoysier, 9 December 2026), +50 points in this lab, at the price of a larger reply — 1.54× here.
4. **What this means for your work.** When you judge an agent-memory change, report two numbers, not one: recall at the cut-off your agent actually reads (found@8 if it reads eight hits) *and* the median characters returned, because any recall gain can be bought with context budget. Use MRR as the second-order check on whether the answer is first or merely present, split your evaluation questions by kind the way recall-eval does — decisions, investigations, verdicts behave differently — and never trust a benchmark number produced by the team that tuned on it without an independent run.

## Self-check
1. A memory tool reports found@8 = 0.87 and MRR = 0.40 on the same 100 questions. What does the gap tell you, and what would you change if your agent only ever reads the top 2 hits? <details><summary>Answer</summary>found@8 = 0.87 says a gold message was somewhere in the first eight hits for 87 of 100 questions; MRR = 0.40 says the first gold hit sits around rank 2.5 on average (1/0.40 = 2.5 for the questions that found anything, less for the rest since misses contribute 0). So the answers are present but buried. An agent reading only the top 2 hits is scored by hit@2, not found@8, and would miss far more than 13% — the fix is reranking, which the article reports raises hit@1 on five of six sets (Corvoysier, 9 December 2026), rather than more recall depth.</details>
2. On sharegpt chats, BM25's top 30 holds the answer for almost every question; on coding-agent transcripts it misses for 19%–33%. Why does adding a better cross-encoder reranker fail to close that gap? <details><summary>Answer</summary>Because the reranker is stage two and only reorders stage one's shortlist. If the gold message is not in BM25's top 30, no amount of reranking can bring it into the top 8 — recall is capped by the first stage. The lab's Step 6 arithmetic shows the shape: on funes-memory BM25 gives 47.0% found@8 and the best open reranker 58.0% against a 67.0% ceiling, so 20 points were already gone before reranking began. The fix that works is changing what stage one retrieves — exchange framing, worth 15–30 points of found@8 on coding-agent transcripts (Corvoysier, 9 December 2026).</details>
3. Why does recall-eval report a median reply size in characters next to recall, and why does it matter that funes was tuned on this dataset? <details><summary>Answer</summary>Reply size stops the trivial cheat: a tool that returns the whole transcript would score 100% found@8 while being useless, because the returned characters consume the agent's context budget. Reporting both makes recall a trade-off rather than a score to maximise — in the lab, exchange framing bought +50 points of found@8 for a 1.54× larger median reply. The tuning caveat is the author's own: "Fair warning: funes was tuned on this dataset, so it is playing at home here." (Corvoysier, 9 December 2026), which means funes's 82%–92% found@8 demonstrates what the benchmark can measure, not that funes is the best memory tool.</details>

## Sources
- [Can Your Agent's Memory Find the Answer? Introducing recall-eval](https://huggingface.co/blog/recall-eval) — David Corvoysier (`dacorvo`), Hugging Face, 9 December 2026 — the primary source: the dataset's purpose and composition (676 questions, six sets, set sizes), the session-trace Parquet schema, `score.py` and `baseline.py`, the `decision` / `investigation` / `verdict` kinds, the question-construction rules, the definition of `found@8`, every funes 1.14.0 and baseline number used here, the ablations (exchange framing, reranker, pool shares) and the author's own tuning caveat (accessed 2026-12-10)
- [Introduction to Information Retrieval — ch. 8 "Evaluation in information retrieval", §8.4 "Evaluation of ranked retrieval results"](https://nlp.stanford.edu/IR-book/html/htmledition/evaluation-of-ranked-retrieval-results-1.html) — Christopher D. Manning, Prabhakar Raghavan and Hinrich Schütze, Cambridge University Press, 2008 — the standard treatment of rank-based evaluation and of precision at a fixed low cut-off, used to define hit@k, which the article reports but does not define (accessed 2026-12-10)
- [Reciprocal Rank — TREC-8 Question Answering Track](https://trec.nist.gov/presentations/TREC8/removed/tsld051.htm) — NIST, 1999 — the original scoring rule behind MRR: a question scores the inverse of the rank of the first correct response, zero if none, averaged over questions; used to define MRR, which the article reports but does not define (accessed 2026-12-10)

**Related in your knowledge base:** `24-ai-ml-foundations` holds the earlier AI/ML lessons this one sits beside.

## Next on this track
Fresh lessons sit outside the ladder; next on AI / ML foundations: **Regularisation: weight decay, dropout, early stopping** (rung 17 of 38, Intermediate).
