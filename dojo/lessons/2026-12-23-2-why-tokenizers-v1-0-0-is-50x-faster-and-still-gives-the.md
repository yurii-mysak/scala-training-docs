---
id: 2026-12-23-2
date: 2026-12-23
day: 62
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: Why tokenizers v1.0.0 is 50x faster and still gives the same ids
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-23T07:00:31Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources: []
---

# Why tokenizers v1.0.0 is 50x faster and still gives the same ids

> Fresh · AI / ML foundations · Intermediate · ~25 min · from today's feeds

## Why this matters
Your other lesson today is *FP in Scala* §7.4–7.5, where an API is an **algebra** — operations plus the laws they obey — and where a blocking `fork` quietly breaks the law `fork(x) == x` on a fixed-size pool.
On 16 December 2026 Hugging Face shipped `tokenizers` v1.0.0, which is the same idea seen from the other side: the law is "same text in, same token ids out", the machinery under it was ripped out and rebuilt — hand-written SIMD splitters instead of a regex engine, perfect hashing instead of a hash map, a precomputed fold table instead of the merge loop — and the law still held for 99.99% of encodes.
Tokenisation is also the one layer of an LLM stack you can understand completely today with no maths at all, and it is the layer that decides what your Ukrainian text costs.

## Primer
Five minutes of ground, because this item sits a rung above where you are. On the AI/ML ladder tokenisation is **ai-ml-23, "Tokenisation: how text becomes tokens"**, and it comes after **ai-ml-20 "Embeddings and representation learning"**, **ai-ml-21 "Attention from first principles"** and **ai-ml-22 "The Transformer, block by block"** — none of which you have done. Nothing below needs them: tokenisation runs *before* all three and is pure, deterministic string processing.

**A model never sees your characters.** A language model's first layer is a lookup table with one row per *token*; the input it accepts is a sequence of integers — **token ids** — each an index into that table. (That table is the embedding matrix, which is ai-ml-20's subject; today all you need is that an id is a row number.) Turning a string into that sequence of ids is **tokenisation**. No learning happens at run time: it is a program with a fixed data file.

**A vocabulary is a map from byte sequences to ids.** Modern tokenizers work on UTF-8 bytes, not characters, so the base alphabet is the 256 byte values and every possible input is representable — there is no "unknown character" hole. On top of those 256, the vocabulary holds tens of thousands of longer byte sequences: `" payment"` (with its leading space) might be id 11,195 and `"ment"` id 434.

**BPE builds that vocabulary by merging.** Byte-pair encoding starts from the 256 single bytes, counts every adjacent pair of symbols in a training corpus, adds the commonest pair as a new token, rewrites the corpus with it, and repeats — about 50,000 times for a GPT-2-sized vocabulary. The output is an *ordered list of merges*. Encoding replays that list: start from raw bytes, repeatedly apply the lowest-numbered merge that still applies, stop when none does. That replay is the **merge loop**, and it is the expensive part of encoding.

**Pre-tokenization cuts the text first.** Before BPE runs, the text is split into chunks — a word, a run of punctuation, a run of digits — and the merge loop runs inside each chunk separately, never across a chunk boundary. That stops merges from swallowing word boundaries (`"the cat"` as one token) and makes the work embarrassingly parallel. GPT-2-style rules attach a leading space to the following word, so `" payment"` is one pre-token and `"payment"` at the start of a line is a different one.

**Token count is money, latency and context.** APIs bill per token, attention cost grows with sequence length, and context windows are measured in tokens. Token count is also language-dependent: a byte-level vocabulary spends one byte per ASCII letter but two per Cyrillic letter, and its merges were learned mostly from English, so the same sentence in Ukrainian costs more tokens than in English. The lab measures exactly that, on a tokenizer you train yourself in under 200 lines of Scala.

## The idea

### The law is the product

> "With the v1.0.0 release, huggingface tokenizers got up to 50x faster than the previous stable release (0.23)."
> — Hugging Face, *tokenizers v1.0.0: Faster. Correct. Everywhere.*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release

The speedup is not the interesting claim. This is:

> "v1 gives exactly the same ids as 0.23 in 99.99% of encodes."
> — Hugging Face, *tokenizers v1.0.0*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release

In the vocabulary of today's other lesson, `tokenizers` publishes an algebra: `encode: String => Seq[Int]`, `decode`, and one law every caller depends on without writing it down — *for a given tokenizer file and a given input, the ids do not change*. Everything else is implementation: what holds the vocabulary, what cuts the text, whether the merge loop runs at all. Because the contract is a law and not a code path, all three could be replaced at once; had it been "whatever 0.23 happens to do", every quirk would have been part of the API and none of this would have shipped. That is `fork(x) == x` in other clothes: the law tells you which rewrites are allowed. The missing 0.01% is a decision rather than a leak — "The differences are concentrated in rare scripts only on BERT-style tokenizers" (Hugging Face, *tokenizers v1.0.0*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release).

### Pre-tokenization: a splitter instead of a regex engine

GPT-2-style pre-tokenization is specified as a regular expression, run over every byte of input.

> "However, the programs that run these patterns, called "regex engines", are slow."
> — Hugging Face, *tokenizers v1.0.0*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release

A regex engine is an interpreter: it walks a compiled pattern state by state, one character at a time, carrying backtracking bookkeeping, because it must work for *any* pattern handed to it. One fixed pattern needs no interpreter — only one question per byte ("letter, digit, space, or other?") and the positions where the answer changes. That is what SIMD hardware is for: one instruction classifies 16 or 32 bytes and yields a bitmask whose set bits are the boundaries.

> "We replaced the regex engine with custom-made, SIMD splitters for the main families of tokenizers regex:"
> — Hugging Face, *tokenizers v1.0.0*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release

Classification is itself a table lookup over Unicode's ~1.1 million codepoints, which the new code "compresses … into flat, cache-friendly lookup tables", shrinking the pre-tokenization code in the compiled binary "by a factor 13" (Hugging Face, *tokenizers v1.0.0*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release). Size matters here: a table that fits in L2 is a few cycles away, one that does not is a few hundred. The lab's splitter is the scalar version of the same idea — a byte-class state machine, no regex anywhere:

```scala
// fragment of Lab.scala, run as part of the lab below
println(preTokens("Pay 42 UAH, please.").map(t => s"[$t]").mkString(" "))
```

```text
[Pay] [ 42] [ UAH] [,] [ please] [.]
```

Note where the spaces went: a space begins a chunk and sticks to the word after it, while `,` and `.` stand alone. Every later stage works on these chunks independently, which is also why a batch parallelises across cores.

### Lookup: a perfect hash instead of a hash map

A general hash map is built for keys that arrive at run time: spare capacity, collision chains, and a byte-string comparison plus a possible cache miss per probe. A tokenizer's key set is frozen the moment the file loads.

> "A perfect hash function avoids this by being built for one fixed set of keys."
> — Hugging Face, *tokenizers v1.0.0*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release

Computed at load time from the keys themselves, it sends each of the N keys to a *distinct* slot: no chain, one slot, one comparison, and a table sized near N instead of 2N. Llama 3's 4 perfect hash tables hold 393,846 keys in 128.2 KiB of index in total, and the whole tokenizer keeps 9.8 MiB, down from 27.1 MiB in 0.23 (Hugging Face, *tokenizers v1.0.0*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release).

The lab measures that slack on its own 408-key vocabulary:

```scala
// fragment of Lab.scala
val keys = foldTable.keys.toVector
val size = Iterator.iterate(1)(_ * 2).find(_ >= keys.size * 2).get
val buckets = keys.groupBy(k => (k.hashCode & 0x7fffffff) % size).view.mapValues(_.size).toMap
val probes = buckets.values.map(n => n * (n + 1) / 2.0).sum / keys.size
println(s"hash probe cost: keys=${keys.size} buckets=$size " +
        s"non-empty=${buckets.size} worst-bucket=${buckets.values.max}")
println(f"  average key comparisons, generic table=$probes%.3f  perfect hash=1.000")
```

```text
hash probe cost: keys=408 buckets=1024 non-empty=341 worst-bucket=3
  average key comparisons, generic table=1.179  perfect hash=1.000
```

408 keys over 1024 buckets leave 683 empty and three keys in the worst one: 1.179 comparisons per successful lookup instead of 1.000 — an 18% tax on every pre-token, paid for flexibility a frozen vocabulary never uses.

### Folding: don't run the merge loop at all

The real prize is skipping the merge loop. The trick is to ask, once, which vocabulary tokens are fixed points of encoding:

> "When a tokenizer loads, we run the merge loop once on the text of every token of the vocabulary."
> — Hugging Face, *tokenizers v1.0.0*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release

> "If the token's text tokenizes to the token itself, the token is marked as "foldable"."
> — Hugging Face, *tokenizers v1.0.0*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release

If `" payment"` is foldable, a pre-token with exactly that text is answered by one hash lookup and zero merge steps: the loop would have produced that id anyway, so skipping it cannot change the output — the law is preserved by construction. For GPT-2, 49,912 of its 50,257 tokens are foldable (Hugging Face, *tokenizers v1.0.0*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release); the rest must still go the slow way, which is why foldability is tested per token instead of assumed. On English text 9 pre-tokens in 10 fold, and only 3% reach the merge loop (same post, same date).

```scala
// fragment of Lab.scala
for t <- List(" payment", " платіж", " zqx") do
  val (e, st, f) = encode(t)
  println(s"[$t] foldable=$f steps=$st ids=${e.mkString(",")}")
```

```text
[ payment] foldable=true steps=0 ids=289
[ платіж] foldable=true steps=0 ids=294
[ zqx] foldable=false steps=0 ids=32,122,113,120
```

Two hits answered in one lookup each; `" zqx"` misses, falls through to the merge loop and comes back as four raw byte ids because no learned merge applies. Zero steps on a miss is the cheapest failure; the expensive misses are the ones that *do* merge, like a capitalised word the vocabulary never saw.

```mermaid
flowchart TD
  T["input text as UTF-8 bytes"] --> S["pre-tokenization by SIMD splitter, no regex engine"]
  S --> P["pre-tokens, each handled independently"]
  P --> H{"is the pre-token's text in the fold table?"}
  H -->|"hit, 9 in 10 on English"| F["emit its id: one perfect-hash lookup, zero merge steps"]
  H -->|"miss, 3% reach here"| B["start from byte ids"]
  B --> M["apply the lowest-rank known pair, repeat until none applies"]
  M --> I["token ids"]
  F --> I
```
*Figure 1: the v1.0.0 encode pipeline. Source: Hugging Face, tokenizers v1.0.0, https://huggingface.co/blog/tokenizers-v1-release*

```mermaid
flowchart TD
  V["at load: every token's text in the vocabulary"] --> L["run the merge loop once on that text"]
  L --> Q{"did it tokenize to the token itself?"}
  Q -->|yes| FY["mark foldable, add its text to the fold table"]
  Q -->|no| FN["leave it out: it is only reachable by merging"]
  FY --> PH["build one perfect hash over the foldable texts"]
  FN --> PH
  PH --> R["GPT-2: 49,912 of 50,257 tokens foldable"]
```
*Figure 2: how the fold table is built, once, at load time. Adapted from Hugging Face, tokenizers v1.0.0, https://huggingface.co/blog/tokenizers-v1-release*

### What it cost

> "Some features of 0.23 were not ported (windowing and token byte offsets for example)."
> — Hugging Face, *tokenizers v1.0.0*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release

> "🤗 transformers still uses 0.23, because it relies on some of those missing features."
> — Hugging Face, *tokenizers v1.0.0*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release

Add to that "`1.0.0` does not expose a training API yet" (Hugging Face, *tokenizers v1.0.0*, 16 December 2026, https://huggingface.co/blog/tokenizers-v1-release): v1 encodes, it does not learn a vocabulary. So a Rust or direct-`tokenizers` pipeline gets the win now, threading included (a batch of documents went 11× faster than on one thread, same post, same date); a pipeline going through `transformers` gets nothing yet; anything needing token byte offsets — span highlighting, NER scoring, citation alignment — stays on 0.23. The post ships an "Appendix: reproducing the numbers": a benchmark claim you cannot rerun is a marketing claim.

## Lab

**The question this lab answers:** on a tokenizer you train yourself, how much of the encode work does a fold table actually remove — and is the answer the same for English and for Ukrainian?

Everything is Scala 3 with the standard library only. Save it as `Lab.scala` and run `scala Lab.scala`. It trains a byte-level BPE tokenizer on a small bilingual corpus, builds a fold table the way the release describes, then encodes one English and one Ukrainian sentence, printing each pre-token with its byte count, whether it folds, and how many merge steps it needed with and without the table.

### Step 1 — the four pieces

1. **A splitter** (`preTokens`): a byte-class state machine that starts a new chunk when the character class changes, and attaches a leading space to the following word.
2. **Training** (`train`): count adjacent pairs across the corpus, merge the commonest, repeat. Ties break on the lower symbol ids, so the run is deterministic.
3. **The merge loop** (`mergeLoop`): from raw bytes, repeatedly apply the lowest-rank pair that occurs, counting steps. One step rewrites *all* occurrences of that pair in the chunk.
4. **The fold table** (`buildFoldTable`): run `mergeLoop` once on every vocabulary token's own text; keep the token only if the result is exactly that one token.

### Step 2 — the program

```scala
// file: Lab.scala
// A miniature byte-level BPE tokenizer: hand-written pre-tokenization, merge
// training, a fold table, and the merge-step count with and without it.

import scala.collection.mutable

// ---------- 1. pre-tokenization: a hand-written splitter, no regex engine ----------
def cls(c: Char): Int = if c.isLetter then 0 else if c.isDigit then 1 else 2

def preTokens(s: String): List[String] =
  val out = mutable.ListBuffer.empty[String]
  val cur = new StringBuilder
  for c <- s do
    val body = cur.toString.dropWhile(_ == ' ')
    val same = body.nonEmpty && cls(c) == cls(body.last) && c != ' '
    val onlySpace = cur.nonEmpty && cur.forall(_ == ' ')
    if cur.nonEmpty && !same && !(onlySpace && c != ' ') then
      out += cur.toString
      cur.clear()
    cur += c
  if cur.nonEmpty then out += cur.toString
  out.toList

def bytesOf(s: String): Vector[Int] = s.getBytes("UTF-8").toVector.map(_ & 0xff)

// ---------- 2. the training corpus ----------
val corpusEn =
  """the payment service sends a payment to the ledger service and the ledger
     service stores the payment in the ledger. the payment service reads the
     payment from the request and the ledger service writes the payment to the
     response. a payment request to the payment service returns a payment
     response from the ledger service. the service sends the request and the
     service reads the response. payment, ledger, service, request, response."""

val corpusUk =
  """сервіс надсилає платіж до реєстру і реєстр зберігає платіж у реєстрі.
     сервіс читає платіж із запиту і сервіс записує платіж у відповідь.
     запит на платіж до сервісу повертає відповідь від реєстру. платіжний
     сервіс надсилає запит і платіжний сервіс читає відповідь від реєстру.
     платіж, реєстр, сервіс, запит, відповідь, платіжний сервіс."""

val corpus = (corpusEn + " " + corpusUk).replace("\n", " ")

// ---------- 3. BPE training ----------
val MERGES = 420

val vocabText = mutable.ArrayBuffer.from((0 until 256).map(b => Vector(b)))
val rank = mutable.HashMap.empty[(Int, Int), Int]
val newId = mutable.HashMap.empty[(Int, Int), Int]

def applyMerge(w: Vector[Int], pair: (Int, Int), id: Int): Vector[Int] =
  val out = Vector.newBuilder[Int]
  var i = 0
  while i < w.length do
    if i < w.length - 1 && w(i) == pair._1 && w(i + 1) == pair._2 then
      out += id
      i += 2
    else
      out += w(i)
      i += 1
  out.result()

def train(): Int =
  var words: Vector[(Vector[Int], Int)] =
    preTokens(corpus).map(t => t.replace("  ", " ")).groupBy(bytesOf).view
      .mapValues(_.size).toVector
  var k = 0
  var stop = false
  while k < MERGES && !stop do
    val counts = mutable.HashMap.empty[(Int, Int), Int]
    for (w, n) <- words do
      var i = 0
      while i < w.length - 1 do
        val key = (w(i), w(i + 1))
        counts(key) = counts.getOrElse(key, 0) + n
        i += 1
    if counts.isEmpty then stop = true
    else
      val best = counts.toSeq.sortBy { case (p, c) => (-c, p._1, p._2) }.head._1
      val id = vocabText.size
      vocabText += vocabText(best._1) ++ vocabText(best._2)
      rank(best) = k
      newId(best) = id
      words = words.map { case (w, n) => (applyMerge(w, best, id), n) }
      k += 1
  k

// ---------- 4. the merge loop ----------
def mergeLoop(bs: Vector[Int], trace: Boolean = false): (Vector[Int], Int) =
  var ids = bs
  var steps = 0
  var go = true
  if trace then println(s"  step 0  len=${ids.length}  ids=${ids.mkString(",")}")
  while go do
    var bestRank = Int.MaxValue
    var bestPair = (-1, -1)
    var i = 0
    while i < ids.length - 1 do
      val key = (ids(i), ids(i + 1))
      val r = rank.getOrElse(key, Int.MaxValue)
      if r < bestRank then
        bestRank = r
        bestPair = key
      i += 1
    if bestPair._1 < 0 then go = false
    else
      val before = ids.length
      ids = applyMerge(ids, bestPair, newId(bestPair))
      steps += 1
      if trace then
        println(s"  step $steps  merge ${bestPair._1}+${bestPair._2} -> ${newId(bestPair)}" +
                s"  rank=$bestRank  len=$before->${ids.length}  ids=${ids.mkString(",")}")
  (ids, steps)

// ---------- 5. the fold table ----------
def buildFoldTable(): Map[Vector[Int], Int] =
  (0 until vocabText.size).flatMap { id =>
    val (ids, _) = mergeLoop(vocabText(id))
    if ids == Vector(id) then Some(vocabText(id) -> id) else None
  }.toMap

var foldTable: Map[Vector[Int], Int] = Map.empty

def encode(t: String): (Vector[Int], Int, Boolean) =
  val bs = bytesOf(t)
  foldTable.get(bs) match
    case Some(id) => (Vector(id), 0, true)
    case None =>
      val (ids, st) = mergeLoop(bs)
      (ids, st, false)

def pad(s: String, n: Int): String = if s.length >= n then s else s + " " * (n - s.length)

case class Row(tok: String, bytes: Int, fold: Boolean, steps: Int, raw: Int, ids: Vector[Int])

def report(label: String, text: String): (Int, Int, Int, Int, Int) =
  println(s"=== $label ===")
  println(s"text: $text")
  val pts = preTokens(text)
  println(pad("pre-token", 14) + pad("bytes", 7) + pad("foldable", 10) +
          pad("steps", 7) + pad("no-fold", 9) + "ids")
  var ids = 0
  var folded = 0
  var stepsWith = 0
  var stepsWithout = 0
  for t <- pts do
    val (e, st, f) = encode(t)
    val (_, raw) = mergeLoop(bytesOf(t))
    ids += e.length
    if f then folded += 1
    stepsWith += st
    stepsWithout += raw
    println(pad("[" + t + "]", 14) + pad(bytesOf(t).length.toString, 7) +
            pad(if f then "yes" else "no", 10) + pad(st.toString, 7) +
            pad(raw.toString, 9) + e.mkString(","))
  val words = text.split(" ").length
  println(f"summary $label: pre-tokens=${pts.size} folded=$folded (${100.0 * folded / pts.size}%.1f%%) " +
          f"reached-merge-loop=${pts.size - folded} (${100.0 * (pts.size - folded) / pts.size}%.1f%%)")
  println(f"  ids=$ids words=$words tokens-per-word=${ids.toDouble / words}%.2f " +
          f"bytes=${bytesOf(text).length} chars=${text.length}")
  println(s"  merge steps with fold table=$stepsWith without fold table=$stepsWithout")
  println()
  (pts.size, folded, stepsWith, stepsWithout, ids)

def run(): Unit =
  val k = train()
  foldTable = buildFoldTable()
  println(s"trained merges=$k vocabulary=${vocabText.size} tokens")
  println(s"fold table: ${foldTable.size} of ${vocabText.size} vocabulary tokens are foldable " +
          f"(${100.0 * foldTable.size / vocabText.size}%.2f%%)")
  println()
  println("-- pre-tokenization demo")
  println(preTokens("Pay 42 UAH, please.").map(t => s"[$t]").mkString(" "))
  println("-- bytes per character")
  for w <- List(" payment", " платіж") do
    val b = bytesOf(w)
    println(s"[$w] chars=${w.length} bytes=${b.length} first4=${b.take(4).mkString(",")}")
  println("-- foldability of three pre-tokens")
  for t <- List(" payment", " платіж", " zqx") do
    val (e, st, f) = encode(t)
    println(s"[$t] foldable=$f steps=$st ids=${e.mkString(",")}")
  println("-- merge-loop trace for [ сервіс], fold table bypassed")
  mergeLoop(bytesOf(" сервіс"), trace = true)
  println()
  val en = report("english", "The payment service sends a payment to the ledger.")
  val uk = report("ukrainian", "Платіжний сервіс надсилає платіж до реєстру.")
  println(f"both sentences: pre-tokens=${en._1 + uk._1} folded=${en._2 + uk._2} " +
          f"(${100.0 * (en._2 + uk._2) / (en._1 + uk._1)}%.1f%%) ids=${en._5 + uk._5}")
  println(s"chart numbers: english no-fold=${en._4} with-fold=${en._3}")
  println(s"chart numbers: ukrainian no-fold=${uk._4} with-fold=${uk._3}")

  // ---------- 6. why a general hash map costs more than a perfect hash ----------
  val keys = foldTable.keys.toVector
  val size = Iterator.iterate(1)(_ * 2).find(_ >= keys.size * 2).get
  val buckets = keys.groupBy(k => (k.hashCode & 0x7fffffff) % size).view.mapValues(_.size).toMap
  val probes = buckets.values.map(n => n * (n + 1) / 2.0).sum / keys.size
  println()
  println(s"hash probe cost: keys=${keys.size} buckets=$size " +
          s"non-empty=${buckets.size} worst-bucket=${buckets.values.max}")
  println(f"  average key comparisons, generic table=$probes%.3f  perfect hash=1.000")

@main def lab(): Unit =
  val utf8 = java.io.PrintStream(new java.io.FileOutputStream(
    java.io.FileDescriptor.out), true, "UTF-8")
  Console.withOut(utf8)(run())
```

### Step 3 — run it

```bash
scala Lab.scala
```

```text
trained merges=152 vocabulary=408 tokens
fold table: 408 of 408 vocabulary tokens are foldable (100.00%)

-- pre-tokenization demo
[Pay] [ 42] [ UAH] [,] [ please] [.]
-- bytes per character
[ payment] chars=8 bytes=8 first4=32,112,97,121
[ платіж] chars=7 bytes=13 first4=32,208,191,208
-- foldability of three pre-tokens
[ payment] foldable=true steps=0 ids=289
[ платіж] foldable=true steps=0 ids=294
[ zqx] foldable=false steps=0 ids=32,122,113,120
-- merge-loop trace for [ сервіс], fold table bypassed
  step 0  len=13  ids=32,209,129,208,181,209,128,208,178,209,150,209,129
  step 1  merge 209+150 -> 256  rank=0  len=13->12  ids=32,209,129,208,181,209,128,208,178,256,209,129
  step 2  merge 209+129 -> 258  rank=2  len=12->10  ids=32,258,208,181,209,128,208,178,256,258
  step 3  merge 209+128 -> 260  rank=4  len=10->9  ids=32,258,208,181,260,208,178,256,258
  step 4  merge 208+181 -> 267  rank=11  len=9->8  ids=32,258,267,260,208,178,256,258
  step 5  merge 208+178 -> 270  rank=14  len=8->7  ids=32,258,267,260,270,256,258
  step 6  merge 267+260 -> 285  rank=29  len=7->6  ids=32,258,285,270,256,258
  step 7  merge 32+258 -> 295  rank=39  len=6->5  ids=295,285,270,256,258
  step 8  merge 256+258 -> 297  rank=41  len=5->4  ids=295,285,270,297
  step 9  merge 270+297 -> 298  rank=42  len=4->3  ids=295,285,298
  step 10  merge 285+298 -> 299  rank=43  len=3->2  ids=295,299
  step 11  merge 295+299 -> 300  rank=44  len=2->1  ids=300

=== english ===
text: The payment service sends a payment to the ledger.
pre-token     bytes  foldable  steps  no-fold  ids
[The]         3      no        1      1        84,265
[ payment]    8      yes       0      7        289
[ service]    8      yes       0      7        286
[ sends]      6      yes       0      5        372
[ a]          2      yes       0      1        302
[ payment]    8      yes       0      7        289
[ to]         3      yes       0      2        348
[ the]        4      yes       0      3        268
[ ledger]     7      yes       0      6        315
[.]           1      yes       0      0        46
summary english: pre-tokens=10 folded=9 (90.0%) reached-merge-loop=1 (10.0%)
  ids=11 words=9 tokens-per-word=1.22 bytes=50 chars=50
  merge steps with fold table=1 without fold table=39

=== ukrainian ===
text: Платіжний сервіс надсилає платіж до реєстру.
pre-token     bytes  foldable  steps  no-fold  ids
[Платіжний]   18     no        11     11       208,159,208,292,182,345,185
[ сервіс]     13     yes       0      11       300
[ надсилає]   17     yes       0      15       373
[ платіж]     13     yes       0      12       294
[ до]         5      yes       0      4        371
[ реєстру]    15     yes       0      13       351
[.]           1      yes       0      0        46
summary ukrainian: pre-tokens=7 folded=6 (85.7%) reached-merge-loop=1 (14.3%)
  ids=13 words=6 tokens-per-word=2.17 bytes=82 chars=44
  merge steps with fold table=11 without fold table=66

both sentences: pre-tokens=17 folded=15 (88.2%) ids=24
chart numbers: english no-fold=39 with-fold=1
chart numbers: ukrainian no-fold=66 with-fold=11

hash probe cost: keys=408 buckets=1024 non-empty=341 worst-bucket=3
  average key comparisons, generic table=1.179  perfect hash=1.000
```

### Reading the output

**The load-time block.** `trained merges=152` means the corpus ran out of repeated pairs after 152 merges, below the cap of 420 — every pre-token in it had collapsed to a single token, so there was nothing left to count. The vocabulary is 256 byte tokens + 152 merged tokens = **408**. All 408 are foldable, which is the honest outcome for a vocabulary built *only* by greedy merges: every token was produced by the merge loop, so the merge loop reproduces it. Real vocabularies are not that clean — GPT-2 has 345 non-foldable tokens out of 50,257 — which is exactly why the release *tests* foldability instead of assuming it.

**Verdict:** building the fold table costs one merge-loop run per vocabulary token, paid once at load; here that is 408 runs to make most encodes free.

**The merge-loop trace.** Each line is one iteration: the pair chosen, its merge rank (lower = learned earlier = applied first), and the symbol count before and after.

| step | pair merged | new id | rank | length |
|---|---|---|---|---|
| 0 | — | — | — | 13 |
| 1 | 209+150 | 256 | 0 | 13 → 12 |
| 2 | 209+129 | 258 | 2 | 12 → 10 |
| 3 | 209+128 | 260 | 4 | 10 → 9 |
| … | … | … | … | … |
| 11 | 295+299 | 300 | 44 | 2 → 1 |

Trace the arithmetic. `" сервіс"` is 13 UTF-8 bytes: one space (32) plus six Cyrillic letters at two bytes each. Eleven merges turn 13 symbols into 1. Why eleven and not twelve? Because step 2 dropped the length by **two** at once: the letter `с` is the byte pair `(209, 129)`, it occurs twice in `" сервіс"` (second character and last), and one merge step rewrites every occurrence — `12 → 10`. Every other step removed exactly one symbol: 13 − 1 (step 1) − 2 (step 2) − 1 × 9 = 1.

**Verdict:** the merge loop's cost scales with the *byte* length of the chunk, not its character length — which is where Cyrillic starts paying double.

**The English sentence.** Columns: `bytes` is the UTF-8 length of the pre-token; `foldable` says whether the fold table answered it; `steps` is the merge-loop iterations actually spent; `no-fold` is what the same pre-token would have cost with the table switched off; `ids` is the result. Lower `steps` is better; `foldable=yes` is the fast path.

| pre-token | bytes | foldable | steps | no-fold | ids |
|---|---|---|---|---|---|
| `[The]` | 3 | no | 1 | 1 | 84,265 |
| `[ payment]` | 8 | yes | 0 | 7 | 289 |
| `[ service]` | 8 | yes | 0 | 7 | 286 |
| `[ sends]` | 6 | yes | 0 | 5 | 372 |
| `[ a]` | 2 | yes | 0 | 1 | 302 |
| `[ payment]` | 8 | yes | 0 | 7 | 289 |
| `[ to]` | 3 | yes | 0 | 2 | 348 |
| `[ the]` | 4 | yes | 0 | 3 | 268 |
| `[ ledger]` | 7 | yes | 0 | 6 | 315 |
| `[.]` | 1 | yes | 0 | 0 | 46 |

9 of 10 pre-tokens fold (90.0%), which lands on the release's "9 pre-tokens in 10" for English. The one miss is `[The]`: the corpus is lower-case, so the capitalised form is not a vocabulary token; it merges `he` and stops at two ids, `84,265`. Without the table the sentence costs 1 + 7 + 7 + 5 + 1 + 7 + 2 + 3 + 6 + 0 = **39** merge steps; with it, **1**.

**Verdict:** for English the fold table removed 38 of 39 merge steps — 97% of the loop work — and changed no ids.

**The Ukrainian sentence.** Same tokenizer, same table.

| pre-token | bytes | foldable | steps | no-fold | ids |
|---|---|---|---|---|---|
| `[Платіжний]` | 18 | no | 11 | 11 | 208,159,208,292,182,345,185 |
| `[ сервіс]` | 13 | yes | 0 | 11 | 300 |
| `[ надсилає]` | 17 | yes | 0 | 15 | 373 |
| `[ платіж]` | 13 | yes | 0 | 12 | 294 |
| `[ до]` | 5 | yes | 0 | 4 | 371 |
| `[ реєстру]` | 15 | yes | 0 | 13 | 351 |
| `[.]` | 1 | yes | 0 | 0 | 46 |

6 of 7 fold (85.7%), but the one miss is expensive: `[Платіжний]` is 18 bytes, spends 11 merge steps and still ends as **7** ids. Compare the two summary lines: English is 11 ids for 9 words (1.22 tokens per word) from 50 bytes; Ukrainian is 13 ids for 6 words (2.17 tokens per word) from 82 bytes. That is 1.78× more tokens per word — and this corpus was half Ukrainian, which is far kinder than any production tokenizer.

**Verdict:** the fold table removed 55 of 66 merge steps in Ukrainian (83%) — a real win, but a smaller one than English's 97%, because a single unseen capitalised word costs more when every letter is two bytes.

![Merge steps with and without the fold table, English against Ukrainian](assets/2026-12-23-2-chart-1.png)

*Figure 3: the whole mechanism in four numbers — switching the fold table on takes the English sentence from 39 merge steps to 1 and the Ukrainian one from 66 to 11, with identical ids either way. Generated from the lab output above (`scala Lab.scala`), spec in `assets/2026-12-23-2-chart-1.json`.*

**The hash block.** 408 keys in a 1024-bucket table leave 683 buckets empty and pile three keys into the worst one, so a successful lookup costs 1.179 key comparisons on average against a perfect hash's 1.000. The figure is the chained-bucket expectation: for a bucket of n keys the comparisons needed are 1 + 2 + … + n = n(n+1)/2, summed over buckets and divided by 408.

**Verdict:** the generic table's 18% comparison tax and its 2.5× memory footprint are both pure overhead once the key set is frozen — which is what the release traded away for 128.2 KiB of perfect-hash index on Llama 3.

### Cause → consequence

1. **Cause.** The contract of a tokenizer is a law — same text in, same ids out — not a code path, and a tokenizer's vocabulary is frozen the moment it loads.
2. **Mechanism.** That makes three independent rewrites legal: cut the text with a hand-written SIMD splitter instead of a general regex engine; look the chunk up in a perfect hash built for exactly those keys instead of a general hash map; and, for every vocabulary token whose text re-encodes to itself, answer with that lookup alone and never enter the merge loop. Each one is verified against the law rather than against the old implementation — hence "exactly the same ids … in 99.99% of encodes", with the remainder documented.
3. **Consequence.** In miniature, in your own lab: 90% of English pre-tokens and 85.7% of Ukrainian ones were answered with one lookup, taking merge-loop work from 39 steps to 1 and from 66 to 11, with byte-identical output. At Hugging Face's scale the same three changes show up as up to 50× on encode, 9.8 MiB instead of 27.1 MiB resident, and 11× from threading a batch.
4. **What it means in practice.** Two things. First, when you specify a service — as a Product Owner or in a Scala API — write down the law, not the current behaviour; the law is what lets you replace the engine later without a migration project, and `fork(x) == x` from today's other lesson is the same lever. Second, concretely: before switching any pipeline to `tokenizers` v1, check whether you use token byte offsets or train vocabularies, because neither is there yet, and `transformers` itself is still on 0.23. And when you size a Ukrainian-language feature, budget roughly twice the tokens per word that your English estimates assume.

## Self-check
1. Why does the fold table have to be *computed* at load time by running the merge loop on every vocabulary token's own text, instead of simply treating every vocabulary token as foldable? <details><summary>Answer</summary>Because a vocabulary can contain tokens that the merge loop would never produce from their own text — added or special tokens, and tokens whose merge ranks mean the loop reaches a different, equally valid decomposition. For GPT-2, 49,912 of 50,257 tokens are foldable, so 345 are not. If you folded one of those, the pre-token would get an id the merge loop would not have produced, and the law "same text in, same ids out" would break — which is precisely what the release spent its effort preserving. In the lab all 408 tokens were foldable only because the vocabulary was built purely by greedy merges with nothing added afterwards.</details>
2. The lab's Ukrainian sentence costs 13 ids for 6 words while the English one costs 11 ids for 9 words. Name the two separate mechanisms behind that, and say which one a bigger merge budget would fix. <details><summary>Answer</summary>(a) Encoding: UTF-8 spends one byte per ASCII letter and two per Cyrillic letter, so a Ukrainian word enters the merge loop with roughly twice as many symbols — visible as `[ сервіс]` being 13 bytes for 6 characters. (b) Vocabulary: merges are learned by frequency, so whichever language dominates the corpus gets its whole words promoted to single tokens first; an unseen form like `[Платіжний]` falls back to 7 fragments. A bigger merge budget fixes (b) only — more merges can promote more Ukrainian word forms — while (a) is fixed by UTF-8 and only changes the starting length, not the final token count once a word folds.</details>
3. Which property of the `tokenizers` API made a wholesale rewrite shippable, and what would have made it unshippable? Answer in the language of today's other lesson. <details><summary>Answer</summary>The API is an algebra with a law: `encode` is specified by "for a given tokenizer and input, these ids", not by how the ids are produced. A law is implementation-independent, so any rewrite that preserves it is invisible to callers — which is why a regex engine could become a SIMD splitter, a hash map a perfect hash, and the merge loop a table lookup, all at once, and the release could then *measure* conformance (99.99% of encodes identical) and document the rest. It would have been unshippable if the contract had been the implementation's observable behaviour in full — every offset, every intermediate structure, every quirk — because then any change is a breaking change. That is the same failure as `fork(x) == x`: once callers depend on what the implementation does rather than what the law says, the implementation can no longer move.</details>

## Sources
- [tokenizers v1.0.0: Faster. Correct. Everywhere.](https://huggingface.co/blog/tokenizers-v1-release) — Simon Brandeis, Arthur Zucker, Luc Georges and Lysandre, Hugging Face, 16 December 2026 — the primary source: the 50× and "same ids in 99.99% of encodes" claims, the SIMD-splitter replacement for the regex engine and the 1.1M-codepoint lookup tables, the 13× smaller pre-tokenization binary, perfect hashing ("built for one fixed set of keys", 393,846 keys in 128.2 KiB of index, 9.8 MiB resident against 27.1 MiB in 0.23), token folding (the load-time merge-loop pass, "foldable", 49,912 of 50,257 GPT-2 tokens, 9 in 10 pre-tokens folding and 3% reaching the merge loop), the 11× threading figure, the unported features, "`1.0.0` does not expose a training API yet", that transformers still uses 0.23, the rare-script id differences on BERT-style tokenizers, and the "Appendix: reproducing the numbers"; accessed 2026-12-23.
- [huggingface/tokenizers](https://github.com/huggingface/tokenizers) — Hugging Face, Apache-2.0 — the implementation repository the release describes; the new splitter and lookup code lives in its `bitcannon/` directory, and it is where the appendix's benchmarks are reproduced from; accessed 2026-12-23.

## Next on this track
Fresh lessons sit outside the ladder; next on AI / ML foundations: **Transfer learning and data augmentation** (rung 19 of 38, Intermediate).
