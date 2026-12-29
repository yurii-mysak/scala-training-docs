---
id: 2026-12-29-2
date: 2026-12-29
day: 68
slot: fresh
track: fresh
domain: fp-scala
rung: null
level: I
title: Where a real ScalaCheck diverges from the book's Gen
est_min: 20
files_to: 02-functional-programming
status: sent
sent_at: 2026-12-29T07:08:10Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
- title: "Let's build ourselves a small ScalaCheck — Lars Hupel, Typelevel blog, 17 October 2016"
  url: https://typelevel.org/blog/minicheck.html
- title: ScalaCheck User Guide
  url: https://github.com/typelevel/scalacheck/blob/main/doc/UserGuide.md
---
# Where a real ScalaCheck diverges from the book's Gen

> Fresh · Functional Programming in Scala (red book) · Intermediate · ~20 min · from today's feeds

## Why this matters
Your other lesson today designs `Gen` and `Prop` on paper, the way the red book does; this one is about the three decisions a shipping library makes instead, and what each one costs you at 3 a.m. when CI prints a counterexample you cannot reproduce.
Nothing substantive landed in the fp-scala feeds inside the 90-day freshness window — the recent items were release changelogs with no mechanism in them (Scala 3.10.1 of 11 Nov 2026, Scala 3.3.9 LTS of 28 Oct 2026, Akka 26.11 of 20 Nov 2026) — so per the `selection_protocol` in `dojo/feeds.yaml` the job fell back to a timeless classic from the same feeds: Lars Hupel's "Let's build ourselves a small ScalaCheck" on the Typelevel blog, 17 October 2016.
You led QA for years, so the question underneath all of this is one you have already paid for: when a random test fails, is the failure a bug report or a rumour?

## Primer
This item sits one level above where you are on the red-book ladder, so here is the ground it stands on.

A **property-based test** does not assert on one example. It states a law — "the midpoint of `lo` and `hi` lies between them" — and a library generates hundreds of inputs trying to break it. Two pieces make that work. A **generator**, written `Gen[A]`, knows how to produce random values of type `A`. A **property**, written `Prop`, takes generated inputs, evaluates the law, and reports either "passed" or "falsified, and here is the input that broke it".

The red book (Chiusano, Bjarnason & Pilquist, *Functional Programming in Scala*, 2nd ed., ch. 8 §8.2.3) represents a generator as `Gen[A] = State[RNG, A]`, which unfolds to a plain function `RNG => (A, RNG)`: a pseudo-random number generator is a **value** holding a seed, and drawing a number returns both the number and the *next* generator. Nothing mutates. That is rung **fp-scala-09** ("Purely functional state") feeding rung **fp-scala-12**, which is your other lesson today.

Two things this lesson only previews. **Shrinking** (or minimisation) is the step where a library, having found a 40-element list that breaks your law, hunts for the smallest list that still breaks it. **Sized generation** is giving the generator a budget so it starts with small inputs and grows. Both get their full treatment in the next rung, **fp-scala-13**, "Property-based testing: minimisation, sized generators and the laws of generators". Here they appear only where the design decisions touch them.

## The idea

Hupel's post builds a miniature ScalaCheck and, unusually, writes down each design decision as an explicit assumption before coding it. That makes it the cleanest available diff against the book's design. Three decisions matter.

### Decision 1: a mutable RNG, not a threaded seed

The book's generator is a function `RNG => (A, RNG)`. The post's is `def generate(size: Int, rnd: Random): T` — a size, a mutable `scala.util.Random`, and a value out. The post does not sneak this in; it states it:

> "we're assuming that mutable state is a given"
>
> — Lars Hupel, *Let's build ourselves a small ScalaCheck*, 17 October 2016, https://typelevel.org/blog/minicheck.html

The practical difference is what you can write down. In the pure design the seed is an ordinary `Long` sitting in a `case class`, so the same seed twice gives the same value twice:

```scala
// pure: the seed is a value you can print and hand back later
val seed = 63476835223554L
val (a, _) = pInt.run(54, RNG(seed))
val (b, _) = pInt.run(54, RNG(seed))
println(s"a=$a b=$b same=${a == b}")
```

```text
a=1046747814 b=1046747814 same=true
```

The call is referentially transparent: `pInt.run(54, RNG(seed))` denotes a value, not an event, so you can evaluate it in a REPL a week later and get the same input back. Now the mutable version, same generator, same process:

```scala
// mutable: the state lives inside the Random, not in the call
val rnd = new Random(42)
val x = mInt.generate(54, rnd)
val y = mInt.generate(54, rnd)
println(s"x=$x y=$y same=${x == y}")
```

```text
x=843712809 y=63392091 same=false
```

Two identical expressions, two different answers. The generator is still *deterministic given the whole run* — `new Random(42)` always produces the same sequence — but its position in that sequence is not something you can print, store in a CI artefact, and feed back. Your handle on a failure is "seed 42, case number 1040", and that is a handle on an execution, not on an input.

The post is blunt about the type-level price of this choice:

> "This prevents you from shoving `Gen` into functions which expect lawful monads."
>
> — Lars Hupel, *Let's build ourselves a small ScalaCheck*, 17 October 2016, https://typelevel.org/blog/minicheck.html

`map` and `flatMap` are still provided, so `for` comprehensions over generators work exactly as the book shows. What is withheld is a `Monad` instance, because the laws (left identity, right identity, associativity) are stated as equalities between expressions, and an expression that returns a different value each time cannot satisfy an equality. The same mutability leaks into filtering: `withFilter` is implemented by drawing again until the predicate holds, and the post warns

> "If you look closely at the implementation of `withFilter`, you can see that there is potential for an infinite loop."
>
> — Lars Hupel, *Let's build ourselves a small ScalaCheck*, 17 October 2016, https://typelevel.org/blog/minicheck.html

A generator filtered to `_ > 1000` when the size parameter caps values at 100 never terminates. ScalaCheck's production answer is a retry budget; the mini version has none.

### Decision 2: an explicit size parameter

The book's `Gen[A]` has no size argument; sizing arrives later as a separate `SGen`. The post puts `size` in the signature from the first line, because a generator that only ever produces small values finds only small bugs, and a recursive generator with no budget diverges:

> "The explicit size parameter can be used to alleviate that, especially for writing recursive generators:"
>
> — Lars Hupel, *Let's build ourselves a small ScalaCheck*, 17 October 2016, https://typelevel.org/blog/minicheck.html

Same seed, three sizes, using a generator that draws two bounds and sorts them:

```scala
// size, not the seed, sets the magnitude of what comes out
for sz <- List(10, 54, 100) do
  val ((lo, hi), _) = pPair.run(sz, RNG(seed))
  println(f"size=$sz%3d lo=$lo%11d hi=$hi%11d mid=${midpoint(lo, hi)}%12d")
```

```text
size= 10 lo=  193842187 hi=  208267770 mid=   201054978
size= 54 lo= 1046747814 hi= 1124645964 mid= -1061786759
size=100 lo= 1938421880 hi= 2082677712 mid=  -136933852
```

The same seed produces the same *shape* of draw at every size; only the magnitude changes, and the bug — `(lo + hi) / 2` overflowing `Int` — appears only once the magnitude is large enough. The driver sweeps sizes 0 to 100 so that small cases come first and large cases still get run.

### Decision 3: the type-class layer, and `Prop` as a generator

Between a predicate you wrote and the driver that runs it, the post inserts two type classes the book never builds. `Arbitrary[A]` is the default generator for a type:

> "This is just a type class which contains a generator, nothing more."
>
> — Lars Hupel, *Let's build ourselves a small ScalaCheck*, 17 October 2016, https://typelevel.org/blog/minicheck.html

`Testable` is the dual: it turns something you wrote — a `Boolean`, or a function `A => Boolean` given an `Arbitrary[A]` — into a `Prop`. That pair is why `forAll { (n: Int) => ... }` compiles without you naming a generator.

```mermaid
flowchart TD
  F["your predicate: (Int, Int) => Boolean"] -->|"Testable"| P["Prop"]
  A["Arbitrary[A] holds one Gen[A]"] -->|"supplies inputs"| P
  P --> D["driver: run at size = 0 .. 100"]
  D --> R["Result: success, or a counterexample"]
```
*Figure 1: the layering the post builds — `Arbitrary` supplies the generator, `Testable` lifts your predicate into a `Prop`, the driver sweeps sizes and collects a `Result`. Adapted from Lars Hupel, "Let's build ourselves a small ScalaCheck", 17 October 2016, https://typelevel.org/blog/minicheck.html*

And once `Prop` is `def run(size: Int, rnd: Random): Result`, it has exactly the shape of a generator of results:

> "you will notice that our `Prop` trait is indeed isomorphic to `Gen[Result]`."
>
> — Lars Hupel, *Let's build ourselves a small ScalaCheck*, 17 October 2016, https://typelevel.org/blog/minicheck.html

That is not a curiosity; it means every combinator you built for generators (`map`, `flatMap`, `for`) is already a combinator for properties. Running a property is generating a result:

```scala
// a Prop is just a Gen that yields a Result
val prop: PGen[String] =
  pPair.map((lo, hi) => if inRange(lo, hi) then "Passed" else s"Falsified($lo,$hi)")
for s <- List(10, 54) do println(s"size=$s -> ${prop.run(s, RNG(seed))._1}")
```

```text
size=10 -> Passed
size=54 -> Falsified(1046747814,1124645964)
```

One `map` over the generator turned it into the whole property runner — no new type, no new machinery. The post draws the same comparison with Haskell's QuickCheck, which it calls out as initially off-putting: "In QuickCheck, the encoding seems strange at first." (Hupel, *Let's build ourselves a small ScalaCheck*, 17 October 2016, https://typelevel.org/blog/minicheck.html).

```mermaid
flowchart TD
  S["pure: seed s0, a Long you can print"] --> S1["case 1 -> value, s1"]
  S1 --> S2["case 2 -> value, s2"]
  S2 --> HP["handle = the failing case's own seed"]
  M["mutable: new Random(42), state hidden"] --> M1["case 1 consumes draws"]
  M1 --> M2["case 2 consumes draws"]
  M2 --> HM["handle = starting seed plus case index"]
```
*Figure 2: the two handles a failure gives you. A value-seed handle names an input; a position handle names a place in an execution, which anything else drawing from the same source can move. Source: drawn from the two `Gen` signatures compared in this lesson.*

## Lab

**The question:** both designs are deterministic from a fixed seed, so does it actually matter which one you pick? The lab records a failing counterexample under each design, then lets a sibling generator take `k` extra draws from the shared source — exactly what happens when a colleague adds a property to the same suite — and asks whether the recorded handle still reproduces the recorded input.

### Step 1 — the unit under test and the two generators

The function under test is the classic binary-search midpoint, `(lo + hi) / 2`, and the law is `lo <= midpoint(lo, hi) <= hi`. The generator draws two non-negative `Int`s capped at `Int.MaxValue * size / 100` and sorts them, so the bug is reachable only at large sizes. Design A is the book's `PGen` (seed in, value and next seed out); design B is the post's `MGen` (size and a mutable `Random` in, value out). Save this as `Lab.scala` and run `scala Lab.scala`.

```scala
// file: Lab.scala
import scala.util.Random

// -- unit under test: the classic binary-search midpoint --------------------
def midpoint(lo: Int, hi: Int): Int = (lo + hi) / 2
def inRange(lo: Int, hi: Int): Boolean =
  val m = midpoint(lo, hi)
  lo <= m && m <= hi

// size 1..100 scales the range the generator draws from
def capFor(size: Int): Int = (Int.MaxValue.toDouble * size / 100.0).toInt
def scale(n: Int, cap: Int): Int = (n.toLong * cap / Int.MaxValue).toInt

// -- design A: the book's pure Gen - seed in, (value, next seed) out --------
final case class RNG(seed: Long):
  def nextNonNeg: (Int, RNG) =
    val s = (seed * 0x5DEECE66DL + 0xBL) & 0xFFFFFFFFFFFFL
    ((s >>> 16).toInt & Int.MaxValue, RNG(s))

final case class PGen[A](run: (Int, RNG) => (A, RNG)):
  def flatMap[B](f: A => PGen[B]): PGen[B] =
    PGen { (sz, r) => val (a, r2) = run(sz, r); f(a).run(sz, r2) }
  def map[B](f: A => B): PGen[B] = flatMap(a => PGen((_, r) => (f(a), r)))

val pInt: PGen[Int] = PGen { (sz, r) =>
  val (n, r2) = r.nextNonNeg
  (scale(n, capFor(sz)), r2)
}
val pPair: PGen[(Int, Int)] =
  for a <- pInt; b <- pInt yield (math.min(a, b), math.max(a, b))

// -- design B: the post's Gen - (size, mutable Random) in, value out --------
trait MGen[A]:
  def generate(size: Int, rnd: Random): A

val mInt: MGen[Int] = (size, rnd) => scale(rnd.nextInt(Int.MaxValue), capFor(size))
val mPair: MGen[(Int, Int)] = (size, rnd) =>
  val a = mInt.generate(size, rnd)
  val b = mInt.generate(size, rnd)
  (math.min(a, b), math.max(a, b))

// -- the shared test driver: 20 cases at every size from 1 to 100 -----------
final case class Case(idx: Int, size: Int, seed: Long, lo: Int, hi: Int, ok: Boolean)
val PER_SIZE = 20

def pureRun(start: Long, skew: Int): List[Case] =
  var r = RNG(start)
  for _ <- 0 until skew do r = r.nextNonNeg._2
  val out = scala.collection.mutable.ListBuffer[Case]()
  var idx = 0
  for sz <- 1 to 100; _ <- 0 until PER_SIZE do
    val here = r
    val ((lo, hi), r2) = pPair.run(sz, here)
    r = r2
    out += Case(idx, sz, here.seed, lo, hi, inRange(lo, hi))
    idx += 1
  out.toList

def mutRun(start: Long, skew: Int): List[Case] =
  val rnd = new Random(start)
  for _ <- 0 until skew do rnd.nextInt()
  val out = scala.collection.mutable.ListBuffer[Case]()
  var idx = 0
  for sz <- 1 to 100; _ <- 0 until PER_SIZE do
    val (lo, hi) = mPair.generate(sz, rnd)
    out += Case(idx, sz, -1L, lo, hi, inRange(lo, hi))
    idx += 1
  out.toList

def show(c: Case): String =
  f"idx=${c.idx}%4d size=${c.size}%3d seed=${c.seed}%15d " +
    f"lo=${c.lo}%11d hi=${c.hi}%11d mid=${midpoint(c.lo, c.hi)}%12d ok=${c.ok}"

@main def lab(): Unit =
  val SEED = 42L

  println("== Step 2: pure Gen, seed 42, first five cases ==")
  pureRun(SEED, 0).take(5).foreach(c => println(show(c)))
  val pFail = pureRun(SEED, 0).find(!_.ok).get
  println("first falsifying case:")
  println(show(pFail))

  println()
  println("== Step 3: replay the pure case from its recorded seed alone ==")
  val (rlo, rhi) = pPair.run(pFail.size, RNG(pFail.seed))._1
  val hit = rlo == pFail.lo && rhi == pFail.hi
  println(f"replay(size=${pFail.size}, seed=${pFail.seed}) -> " +
    f"lo=$rlo%11d hi=$rhi%11d match=$hit")

  println()
  println("== Step 4: mutable Gen, Random(42), first five cases ==")
  mutRun(SEED, 0).take(5).foreach(c => println(show(c)))
  val mFail = mutRun(SEED, 0).find(!_.ok).get
  println("first falsifying case:")
  println(show(mFail))

  println()
  println("== Step 5: a sibling generator draws k times from the same source ==")
  println("  k | pure 1st bad idx  replay(seed) hi  hit |" +
    " mut 1st bad idx  replay(seed,idx) hi  hit")
  var pHits = 0
  var mHits = 0
  val ks = 0 to 5
  for k <- ks do
    val p = pPair.run(pFail.size, RNG(pFail.seed))._1
    val pOk = p == (pFail.lo, pFail.hi)
    val pFirst = pureRun(SEED, k).find(!_.ok).get.idx
    val mc = mutRun(SEED, k)(mFail.idx)
    val mFirst = mutRun(SEED, k).find(!_.ok).get.idx
    val mOk = (mc.lo, mc.hi) == (mFail.lo, mFail.hi)
    if pOk then pHits += 1
    if mOk then mHits += 1
    println(f"  $k%d | $pFirst%15d  ${p._2}%15d  ${if pOk then "yes" else "NO "} |" +
      f" $mFirst%14d  ${mc.hi}%18d  ${if mOk then "yes" else "NO "}")
  println()
  println(f"recorded counterexample reproduced: pure $pHits/${ks.size}, mutable $mHits/${ks.size}")

  println()
  println("== Step 6: falsifying cases per size band (pure run, k=0) ==")
  val byBand = pureRun(SEED, 0).groupBy(c => ((c.size - 1) / 10) * 10 + 1).toList.sortBy(_._1)
  for (band, cs) <- byBand do
    println(f"  sizes $band%3d-${band + 9}%3d  cases=${cs.size}%4d  falsified=${cs.count(!_.ok)}%3d")
```

### Step 2 to Step 4 — find a failure under each design, then replay the pure one

```text
== Step 2: pure Gen, seed 42, first five cases ==
idx=   0 size=  1 seed=             42 lo=     161594 hi=    8660039 mid=     4410816 ok=true
idx=   1 size=  1 seed=197491923327988 lo=    1317276 hi=   18071777 mid=     9694526 ok=true
idx=   2 size=  1 seed=149370390209998 lo=    2128945 hi=   17700012 mid=     9914478 ok=true
idx=   3 size=  1 seed=154689748186168 lo=    9838511 hi=   10159144 mid=     9998827 ok=true
idx=   4 size=  1 seed=205215161057714 lo=   18374877 hi=   20525824 mid=    19450350 ok=true
first falsifying case:
idx=1068 size= 54 seed= 63476835223554 lo= 1046747814 hi= 1124645964 mid= -1061786759 ok=false

== Step 3: replay the pure case from its recorded seed alone ==
replay(size=54, seed=63476835223554) -> lo= 1046747814 hi= 1124645964 match=true

== Step 4: mutable Gen, Random(42), first five cases ==
idx=   0 size=  1 seed=             -1 lo=    1173927 hi=   15624310 mid=     8399118 ok=true
idx=   1 size=  1 seed=             -1 lo=    1029488 hi=   14672112 mid=     7850800 ok=true
idx=   2 size=  1 seed=             -1 lo=    6629699 hi=   20230874 mid=    13430286 ok=true
idx=   3 size=  1 seed=             -1 lo=    5950214 hi=   15197968 mid=    10574091 ok=true
idx=   4 size=  1 seed=             -1 lo=    1961180 hi=   14292554 mid=     8126867 ok=true
first falsifying case:
idx=1040 size= 53 seed=             -1 lo= 1069636426 hi= 1137609518 mid= -1043860676 ok=false
```

### Step 5 and Step 6 — perturb the shared source, then look at where the bug lives

```text
== Step 5: a sibling generator draws k times from the same source ==
  k | pure 1st bad idx  replay(seed) hi  hit | mut 1st bad idx  replay(seed,idx) hi  hit
  0 |            1068       1124645964  yes |           1040          1137609518  yes
  1 |            1079       1124645964  yes |           1082          1069636426  NO 
  2 |            1067       1124645964  yes |           1039           671010111  NO 
  3 |            1078       1124645964  yes |           1081           848693492  NO 
  4 |            1066       1124645964  yes |           1038          1041666848  NO 
  5 |            1077       1124645964  yes |           1080          1041666848  NO 

recorded counterexample reproduced: pure 6/6, mutable 1/6

== Step 6: falsifying cases per size band (pure run, k=0) ==
  sizes   1- 10  cases= 200  falsified=  0
  sizes  11- 20  cases= 200  falsified=  0
  sizes  21- 30  cases= 200  falsified=  0
  sizes  31- 40  cases= 200  falsified=  0
  sizes  41- 50  cases= 200  falsified=  0
  sizes  51- 60  cases= 200  falsified=  5
  sizes  61- 70  cases= 200  falsified= 22
  sizes  71- 80  cases= 200  falsified= 44
  sizes  81- 90  cases= 200  falsified= 53
  sizes  91-100  cases= 200  falsified= 82
```

### Reading the output

**Steps 2 to 4.** `idx` is the case number within the run (0-based, 20 cases per size, 2000 in total); `size` is the size parameter handed to the generator; `seed` is the RNG state *before* that case drew — a real `Long` for the pure design, and `-1` for the mutable one because there is nothing observable to print; `lo`/`hi` are the generated bounds; `mid` is `(lo + hi) / 2`; `ok` is the law. A `seed` you can print is better than one you cannot, and a failure found earlier is cheaper than one found later.

| design | first falsifying case | size | lo | hi | mid | handle you can record |
|---|---|---|---|---|---|---|
| pure `PGen` | idx 1068 | 54 | 1,046,747,814 | 1,124,645,964 | −1,061,786,759 | seed 63476835223554 |
| mutable `MGen` | idx 1040 | 53 | 1,069,636,426 | 1,137,609,518 | −1,043,860,676 | (seed 42, idx 1040) |

Trace the pure failure by hand: 1,046,747,814 + 1,124,645,964 = 2,171,393,778, which is larger than `Int.MaxValue` = 2,147,483,647, so the 32-bit sum wraps to 2,171,393,778 − 4,294,967,296 = −2,123,573,518, and dividing by two gives −1,061,786,759 — exactly the `mid` printed. A midpoint of −1.06 billion is not between 1.04 billion and 1.12 billion, so the law is falsified. Step 3 then feeds the recorded seed back on its own, with no run around it, and gets `lo` and `hi` back character for character: `match=true`.

**Verdict:** both designs find the same class of bug at roughly the same cost (case 1068 versus case 1040 out of 2000), and only the pure one hands you a handle — one `Long` — that regenerates the offending input in isolation.

**Step 5.** `k` is how many extra draws a sibling generator takes from the shared source before the run starts. `pure 1st bad idx` and `mut 1st bad idx` show where each run's own first failure lands — both move, as they must, because the stream shifted. The two `hit` columns are the ones that matter: did replaying the *recorded* handle reproduce the *recorded* input? For the pure design the handle is the failing case's seed, so the answer is `yes` at every `k`; for the mutable design the handle is "seed 42, case 1040", and from `k = 1` onwards case 1040 is a different input — at `k = 2` it is `hi = 671,010,111` instead of 1,137,609,518, a value that does not even break the law.

![replayed counterexample against k, flat for the pure design and jumping for the mutable one](assets/2026-12-29-2-chart-1.png)

*Figure 3: the two replay handles under perturbation. The pure line sits flat on the recorded value 1,124,645,964 for every k; the mutable line leaves it as soon as k = 1 and reaches 671,010,111 at k = 2. Generated from the Step 5 output above.*

**Verdict:** 6/6 versus 1/6. Reproducibility here is not a property of randomness but of what the library lets you name — a value, or a position.

**Step 6.** Each band holds ten sizes × 20 cases = 200 cases, and `falsified` counts how many broke the law. Zero below size 51 is not luck: at size 50 the cap is `(2147483647 × 50) / 100` = 1,073,741,823, so the largest possible `lo + hi` is 2,147,483,646 — one short of `Int.MaxValue` = 2,147,483,647 — and the overflow is arithmetically impossible. Above that the window opens, and by the 91–100 band 82 of 200 cases fail.

![falsifying cases per size band, zero below size 51 and rising to 82 of 200 at 91-100](assets/2026-12-29-2-chart-2.png)

*Figure 4: the bug is invisible to any generator whose size budget stays at or below 50. Generated from the Step 6 output above.*

**Verdict:** the explicit size parameter is not ergonomics; a fixed-small generator would have reported 2000 passes on a function that overflows.

### Cause → consequence

1. **Cause:** the post assumes mutable state, so a generator is `(size, Random) => A` and its position in the random stream is hidden inside the `Random` object.
2. **Mechanism:** the only failure handle the library can emit is positional — a starting seed plus a case index — and any other code drawing from the same source shifts every position after it.
3. **Consequence:** replaying the handle reproduced the recorded counterexample in 1 of 6 perturbation levels in Step 5, against 6 of 6 for the value-seed handle.
4. **In practice:** when you add a property to an existing suite, or a `suchThat` filter starts retrying a different number of times, previously recorded counterexamples in that suite stop meaning anything. Keep the counterexample itself in the regression test — as a plain example-based assertion with the literal inputs, `midpoint(1046747814, 1124645964)` — rather than trusting a seed to bring it back; and when you choose a property-testing library for a large shared suite, read its `Gen` signature first, because whether the seed is a parameter or a hidden object decides whether your CI failures are reports or rumours.

## Self-check
1. The post offers `map` and `flatMap` on `Gen` but no `Monad` instance. What exactly breaks, and why does that not stop `for` comprehensions from working? <details><summary>Answer</summary>The monad laws are equalities between expressions — for example `Gen.unit(a).flatMap(f)` must equal `f(a)`. With a mutable `Random` inside, evaluating the two sides consumes different draws and yields different values, so the equality cannot hold; the post's own words are that this "prevents you from shoving `Gen` into functions which expect lawful monads". `for` comprehensions, by contrast, are pure syntax: the compiler desugars them into `map`/`flatMap`/`withFilter` calls and never checks a law. So the notation works and only the abstraction — passing `Gen` to code generic over lawful monads — is lost.</details>
2. Both designs are deterministic from a fixed seed, yet the lab shows 6/6 reproduction for one and 1/6 for the other. What is the actual difference? <details><summary>Answer</summary>Determinism of the whole run is not the same as addressability of one case. The pure design's per-case state is a `Long` value you can print and feed back on its own, so `pPair.run(54, RNG(63476835223554L))` regenerates `lo = 1046747814, hi = 1124645964` with no run around it. The mutable design can only identify a case by its index in an execution, and the lab's `k` extra draws — standing in for a sibling property or a filter retry — move every index after them, so "case 1040 of seed 42" denotes a different input at `k = 1`.</details>
3. The lab found zero falsifying cases below size 51 and 82 of 200 in the 91–100 band. What does that say about a suite that uses only small generated inputs, and which part of the design fixes it? <details><summary>Answer</summary>A suite capped at small inputs would have reported 2000 passes on a function that overflows — the bug needs `lo + hi` to exceed `Int.MaxValue`, and at size 50 the maximum possible sum is 2,147,483,646, one below it. The fix is the post's explicit `size` parameter in `Gen.generate(size, rnd)`, swept by the driver from 0 to 100, which lets a single generator produce both tiny and near-maximal values without rewriting it. Shrinking is the other half of the story — finding the *smallest* input that still fails — and that is the next rung's subject.</details>

## Sources
- [Let's build ourselves a small ScalaCheck](https://typelevel.org/blog/minicheck.html) — Lars Hupel, Typelevel blog, 17 October 2016. The primary source: the five design assumptions (random rather than exhaustive generation, mutable state, synchronous properties only, an explicit size parameter, `Prop` returning a `Result`), the `Arbitrary` and `Testable` type classes, the missing `Monad` instance, the `withFilter` infinite-loop warning, and the `Prop ≅ Gen[Result]` isomorphism; all five quoted passages come from this page; accessed 2026-12-29.
- [ScalaCheck User Guide](https://github.com/typelevel/scalacheck/blob/main/doc/UserGuide.md) — Typelevel. Checked for how the shipping library parameterises a run (`Test.Parameters`, `minSuccessfulTests`, size bounds) and confirmed it documents no seed option, which is why the lab constructs the replay handles by hand rather than quoting an API; accessed 2026-12-29.
- *Functional Programming in Scala*, 2nd ed. (Chiusano, Bjarnason & Pilquist) — ch. 8 "Property-based testing", §8.2.3, for the pure design this lesson contrasts against: `Gen[A] = State[RNG, A]`, i.e. `RNG => (A, RNG)`, with the seed threaded explicitly; and ch. 6 "Purely functional state" for the linear-congruential `RNG` reproduced in the lab.

## Next on this track
Fresh lessons sit outside the ladder; next on Functional Programming in Scala (red book): **Property-based testing: minimisation, sized generators and the laws of generators** (rung 13 of 26, Intermediate).
