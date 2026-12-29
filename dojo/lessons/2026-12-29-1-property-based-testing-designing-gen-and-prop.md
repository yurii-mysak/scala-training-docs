---
id: 2026-12-29-1
date: 2026-12-29
day: 68
slot: core
track: fp-scala
domain: fp-scala
rung: fp-scala-12
level: I
title: 'Property-based testing: designing Gen and Prop'
est_min: 25
files_to: 02-functional-programming
status: sent
sent_at: 2026-12-29T06:53:39Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Functional Programming in Scala, 2nd ed. (Chiusano, Bjarnason, Pilquist)
  url: https://www.manning.com/books/functional-programming-in-scala-second-edition
- title: fpinscala companion repository
  url: https://github.com/fpinscala/fpinscala
- title: ScalaCheck
  url: https://scalacheck.org/
---
# Property-based testing: designing Gen and Prop

> Functional Programming in Scala (red book) · Intermediate · ~25 min · rung 12 of 26 · needs: The algebra of an API: laws, the fork deadlock and general combinators (fp-scala-11); Purely functional state: the general State data type (fp-scala-09)

## Why this matters
You spent years deciding what a test should assert; this chapter decides what a *test framework* should be. It is the same algebraic-design move as the last rung — write down what a property and a generator mean, then let the meaning pick the representation — and the answer reuses a type you already built: a generator turns out to be `State[RNG, A]` from chapter 6. Knowing the three types inside a property-based tester is what lets you read a surprising failure instead of re-running it with a different seed.

## The idea

> Chapter map: Functional Programming in Scala, 2nd ed., ch. 8 — §8.1 A brief tour of property-based testing, §8.2 Choosing data types and functions (§8.2.1 Initial snippets of an API, §8.2.2 The meaning and API of properties, §8.2.3 The meaning and API of generators, §8.2.4 Generators that depend on generated values, §8.2.5 Refining the Prop data type).

### §8.1 A brief tour of property-based testing

An example-based test names one input and one expected output. A **property** names a *law* that must hold for every input of some shape, and hands the job of inventing inputs to a generator. The book opens with ScalaCheck:

```
val intList = Gen.listOf(Gen.choose(0, 100))
val prop =
  forAll(intList)(ns => ns.reverse.reverse == ns) &&
  forAll(intList)(ns => ns.headOption == ns.reverse.lastOption)
```

`forAll` builds a universally quantified claim from a generator and a predicate; `&&` composes two claims; running it draws cases until one fails or the budget runs out. ScalaCheck's own guide describes the same machine:

> "ScalaCheck is a tool for testing Scala and Java programs, based on property specifications and automatic test data generation. The basic idea is that you define a property that specifies the behaviour of a method or some unit of code, and ScalaCheck checks that the property holds. All test data are generated automatically in a random fashion, so you don't have to worry about any missed cases."
> — Rickard Nilsson and the Typelevel ScalaCheck maintainers, *ScalaCheck User Guide*, "What is ScalaCheck?", undated, https://github.com/typelevel/scalacheck/blob/main/doc/UserGuide.md

The book's two exercises make you write specifications before any code. **Exercise 8.1** asks for the properties of `sum: List[Int] => Int`: the sum is unchanged by reversal; the sum of a list of `n` copies of `c` is `n * c`; the sum of the empty list is `0`; the sum of two lists concatenated is the sum of the sums. **Exercise 8.2** does the same for `maximum: List[Int] => Int`: the maximum is an element of the list, no element exceeds it, order does not matter, and a one-element list is its own maximum. None of these mention a particular list.

```scala
// fragment from Lab.scala, part 6 - Exercise 8.2, maximum
val nonEmpty = listOfN(choose(1, 8), choose(-50, 50))
val maxProps = List(
  "max is in the list  " -> forAll(nonEmpty)(xs => xs.contains(xs.max)),
  "max >= every element" -> forAll(nonEmpty)(xs => xs.forall(_ <= xs.max)),
  "max ignores order   " -> forAll(nonEmpty)(xs => xs.max == xs.reverse.max),
  "singleton is its max" -> forAll(choose(-50, 50))(i => List(i).max == i)
)
maxProps.foreach { case (name, p) => println(s"6 $name : ${p.run(N, seed)}") }
```

```text
6 max is in the list   : Passed
6 max >= every element : Passed
6 max ignores order    : Passed
6 singleton is its max : Passed
```

Four properties, 400 generated inputs, no example written by hand. `Passed` means only "no counterexample in 100 draws" — evidence, not proof, which is why the result type must carry *how many* cases passed.

A single property is also not a specification. The lab runs all four `sum` properties against one correct implementation and three plausible wrong ones, counting the cases each survived before finding a counterexample.

![Passing cases before each property falsified each sum implementation](assets/2026-12-29-1-chart-1.png)

*Figure 1: cases that passed before that property falsified that implementation; 100 means it never did. `sumsDistinct` (de-duplicates before adding) walks past reversal entirely and falls to the identical-values property in 2 cases. Generated from the lab output (`python3 dojo/engine/run_lab.py 2026-12-29-1`, part 4).*

### §8.2.1 Initial snippets of an API

Now design the library instead of using one, starting from the shapes the tour implies:

```
def listOf[A](a: Gen[A]): Gen[List[A]]
def forAll[A](a: Gen[A])(f: A => Boolean): Prop
extension (self: Prop) def &&(that: Prop): Prop
```

Two observations fall out. `listOf` says nothing about size, so either the library picks sizes or the caller does — the book parks this and returns with `listOfN` and, later, sized generators. And `Prop` must support `&&`, so two of them must combine; a bare `Boolean` would lose which one failed.

### §8.2.2 The meaning and API of properties

A `Prop` is something that can be *checked*. Checking needs test cases, test cases need randomness, and the answer must separate "nothing went wrong" from "here is what went wrong". So a property is a function from a test-case budget and a seed to a result:

```
opaque type Prop = (TestCases, RNG) => Result
```

`&&` is then: run the left one; if it passed, run the right one; otherwise return the left failure.

```mermaid
flowchart TD
  S["RNG seed, e.g. Simple(42)"] --> G["Gen[A], which is State[RNG, A]"]
  G --> L["an endless LazyList of A, each draw returning the next RNG"]
  L --> T["take n test cases, paired with their index i"]
  T --> P["the predicate f: A => Boolean"]
  P -->|"all n cases true"| OK["Result.Passed"]
  P -->|"first false, or an exception"| NO["Result.Falsified(failure, successes = i)"]
```

*Figure 2: the whole machine. One seed and one generator give a reproducible stream of cases; the first case the predicate rejects becomes the failure message, and its index the success count. Source: FP in Scala, 2nd ed., §8.2.2 and §8.2.5.*

### §8.2.3 The meaning and API of generators

What is a `Gen[A]`? ScalaCheck's guide phrases the intuition as a function:

> "A generator can be seen simply as a function that takes some generation parameters, and (maybe) returns a generated value. That is, the type `Gen[T]` may be thought of as a function of type `Gen.Params => Option[T]`."
> — Rickard Nilsson and the Typelevel ScalaCheck maintainers, *ScalaCheck User Guide*, "Generators", undated, https://github.com/typelevel/scalacheck/blob/main/doc/UserGuide.md

The book notices that the parameter it actually needs is a random state that must be *threaded*: each draw consumes the seed and returns the next. That is chapter 6's `State[S, A] = S => (A, S)`, so the representation is not invented but recognised:

```
opaque type Gen[+A] = State[RNG, A]
```

Every combinator is then a one-liner, which is the point of the chapter: **Exercise 8.4** `choose(start, stopExclusive)` maps a non-negative `Int` into the range; **Exercise 8.5** gives `unit`, `boolean` and `listOfN`, the last one being `State.sequence(List.fill(n)(g))`.

```scala
// fragment from Lab.scala, part 1 - Exercise 8.5
val seed = RNG.Simple(42L)
println(s"1 choose(1, 7) five times                 : ${listOfN(5, choose(1, 7)).run(seed)._1}")
println(s"1 boolean five times                      : ${listOfN(5, Gen.boolean).run(seed)._1}")
println(s"1 unit(7) five times                      : ${listOfN(5, Gen.unit(7)).run(seed)._1}")
println(s"1 same seed, same values again            : ${listOfN(5, choose(1, 7)).run(seed)._1}")
```

```text
1 choose(1, 7) five times                 : List(2, 3, 2, 4, 5)
1 boolean five times                      : List(false, false, true, true, true)
1 unit(7) five times                      : List(7, 7, 7, 7, 7)
1 same seed, same values again            : List(2, 3, 2, 4, 5)
```

The five values from `choose(1, 7)` differ because `listOfN` threads the state through, and repeat exactly on the same seed because nothing mutates — a failing run is replayable from its seed alone. `unit(7)` leaves the seed untouched, hence the same value five times.

```mermaid
flowchart TD
  ST["State[S, A] = S => (A, S), chapter 6"] --> GEN["Gen[+A] = State[RNG, A]"]
  GEN --> PRIM["primitives: unit, boolean, choose, double"]
  GEN --> COMB["combinators inherited from State: map, map2, flatMap"]
  COMB --> LN["listOfN(n: Int, g) = State.sequence(List.fill(n)(g))"]
  COMB --> LD["listOfN(size: Gen[Int], g) = size.flatMap(n => listOfN(n, g))"]
  COMB --> PR["** : Gen[A] and Gen[B] combined with map2 into Gen[(A, B)]"]
```

*Figure 3: the type structure the chapter arrives at — `Gen` adds no machinery of its own, it borrows `State`'s. Adapted from the companion repository's `src/main/scala/fpinscala/answers/testing/Gen.scala`, https://github.com/fpinscala/fpinscala (MIT licence).*

### §8.2.4 Generators that depend on generated values

Some generators cannot be assembled from independent pieces. "A list whose length is itself random" needs the length *first*, because the first value chooses the second generator. `map2` cannot express that: it takes two fixed generators. `flatMap` can — the same shape already seen with `Option`, `State` and `Par`:

```
def listOfN(size: Gen[Int], g: Gen[A]): Gen[List[A]] = size.flatMap(n => listOfN(n, g))
```

```scala
// fragment from Lab.scala, part 2 - 8.2.4
val dependent = choose(10, 20).flatMap(n => choose(2 * n, 500).map(m => (n, m)))
val pairs4 = listOfN(4, dependent).run(seed)._1
println(s"2 dependent pairs (n, m), m from 2n up    : $pairs4")
println(s"2 every pair satisfies m >= 2 * n         : ${pairs4.forall((n, m) => m >= 2 * n)}")
```

```text
2 dependent pairs (n, m), m from 2n up    : List((13,340), (11,405), (18,486), (12,484))
2 every pair satisfies m >= 2 * n         : true
```

The lower bound of the second `choose` is computed from the first draw — `13 → 26`, `11 → 22` — which only `flatMap` allows, and every pair respects the invariant. The same operation gives `union` (pick between two generators by a generated `Boolean`) and `weighted` (pick by a generated `Double`), which are Exercises 8.7 and 8.8.

### §8.2.5 Refining the Prop data type

The last step fixes the result type. A failing run must say *what* failed and *how much* had already succeeded, so a thousand passes then a failure reads differently from an immediate failure:

```
enum Result:
  case Passed
  case Falsified(failure: FailedCase, successes: SuccessCount)
```

`forAll` builds an infinite `LazyList` of cases from the generator and the seed, zips it with the indices, takes `n`, maps each case to `Passed` or `Falsified(a.toString, i)`, catches exceptions into a failure message, and returns the first falsification or `Passed`. The index is the success count, free of charge.

```scala
// fragment from Lab.scala, part 3 - 8.2.5, the raw Result
// impls(1) is "dropsFirst" -> (xs => xs.drop(1).sum)
// propsFor(sum).head is the reversal property of Exercise 8.1
val rawFail = propsFor(impls(1)._2).head._2.run(N, seed)
println(s"3 reversal on dropsFirst, raw Result      : $rawFail")
```

```text
3 reversal on dropsFirst, raw Result      : Falsified(List(6, -9, 9, 8, 8),0)
```

The value carries both halves of the report: the counterexample `List(6, -9, 9, 8, 8)` (dropping the first element gives 16, dropping the last gives 14) and `0`, the very first case tried. Note what it does *not* contain: a *smaller* counterexample. Shrinking is §8.3, the next rung.

## Lab

**The question:** if you build the chapter's library yourself — `Gen` as `State[RNG, A]`, `Prop` as `(TestCases, RNG) => Result` — does the Exercise 8.1 specification for `sum` actually catch wrong implementations, and does any single property catch all of them?

One Scala 3 script, standard library only. Save it as `Lab.scala` and run `scala Lab.scala`; it takes about six seconds.

### Step 1 — rebuild `RNG` and `State` from chapter 6

`RNG.Simple` is the book's linear congruential generator; `State[S, A]` wraps `S => (A, S)` with `map`, `flatMap` and `map2`, and `State.sequence` turns a list of actions into an action producing a list.

### Step 2 — `Gen` on top of `State` (Exercises 8.4 and 8.5)

`unit`, `boolean`, `choose` and both `listOfN` overloads. Part 1 of the output draws from each with a fixed seed, twice, to show reproducibility.

### Step 3 — a generator that depends on a generated value (§8.2.4)

`listOfN(choose(0, 6), choose(-10, 10))` draws a size, then that many elements; part 2 prints ten draws with their sizes, then four dependent `(n, m)` pairs with `m >= 2 * n`.

### Step 4 — `Prop`, `Result` and `forAll` (§8.2.2, §8.2.5)

### Step 5 — Exercise 8.1 as four `Prop`s, run against four implementations of `sum`

`correct` is `xs.sum`; `dropsFirst` is `xs.drop(1).sum`; `sumsDistinct` is `xs.distinct.sum`; `emptyIsOne` returns `1` for the empty list and `xs.sum` otherwise. Each of the four properties is run against each implementation with the same seed and a budget of 100 cases.

### Step 6 — Exercise 8.2, the same treatment for `maximum`

```scala
// file: Lab.scala

/** ---- Chapter 6 again: the RNG and the State action it threads. ---- */
trait RNG:
  def nextInt: (Int, RNG)

object RNG:
  case class Simple(seed: Long) extends RNG:
    def nextInt: (Int, RNG) =
      val newSeed = (seed * 0x5DEECE66DL + 0xBL) & 0xFFFFFFFFFFFFL
      val next = Simple(newSeed)
      ((newSeed >>> 16).toInt, next)

  def nonNegativeInt(rng: RNG): (Int, RNG) =
    val (i, r) = rng.nextInt
    (if i < 0 then -(i + 1) else i, r)

  def boolean(rng: RNG): (Boolean, RNG) =
    val (i, r) = rng.nextInt
    (i % 2 == 0, r)

/** State[S, A] = S => (A, S): a transition that also produces a value. */
final case class State[S, +A](run: S => (A, S)):
  def map[B](f: A => B): State[S, B] =
    State { s => val (a, s1) = run(s); (f(a), s1) }
  def flatMap[B](f: A => State[S, B]): State[S, B] =
    State { s => val (a, s1) = run(s); f(a).run(s1) }
  def map2[B, C](that: State[S, B])(f: (A, B) => C): State[S, C] =
    flatMap(a => that.map(b => f(a, b)))

object State:
  def unit[S, A](a: => A): State[S, A] = State(s => (a, s))
  def sequence[S, A](xs: List[State[S, A]]): State[S, List[A]] =
    xs.foldRight(unit[S, List[A]](Nil))((sa, acc) => sa.map2(acc)(_ :: _))

/** ---- 8.2.3: a generator IS a state action over the RNG. ---- */
type Gen[+A] = State[RNG, A]

object Gen:
  /** Exercise 8.5 */
  def unit[A](a: => A): Gen[A] = State.unit(a)
  val boolean: Gen[Boolean] = State(RNG.boolean)
  def listOfN[A](n: Int, g: Gen[A]): Gen[List[A]] = State.sequence(List.fill(n)(g))

  /** Exercise 8.4 */
  def choose(start: Int, stopExclusive: Int): Gen[Int] =
    State(RNG.nonNegativeInt).map(n => start + n % (stopExclusive - start))

  /** 8.2.4: the size itself comes from a generator, so flatMap is needed. */
  def listOfN[A](size: Gen[Int], g: Gen[A]): Gen[List[A]] =
    size.flatMap(n => listOfN(n, g))

/** ---- 8.2.2 / 8.2.5: what a Prop means. ---- */
enum Result:
  case Passed
  case Falsified(failure: String, successes: Int)

  def isFalsified: Boolean = this match
    case Passed          => false
    case Falsified(_, _) => true

final case class Prop(run: (Int, RNG) => Result):
  def &&(that: Prop): Prop = Prop { (n, rng) =>
    run(n, rng) match
      case Result.Passed => that.run(n, rng)
      case f             => f
  }

object Prop:
  def randomLazyList[A](g: Gen[A])(rng: RNG): LazyList[A] =
    LazyList.unfold(rng)(r => Some(g.run(r)))

  def forAll[A](g: Gen[A])(f: A => Boolean): Prop = Prop { (n, rng) =>
    randomLazyList(g)(rng)
      .zip(LazyList.from(0))
      .take(n)
      .map { case (a, i) =>
        try if f(a) then Result.Passed else Result.Falsified(a.toString, i)
        catch case e: Exception => Result.Falsified(s"$a threw ${e.getClass.getSimpleName}", i)
      }
      .find(_.isFalsified)
      .getOrElse(Result.Passed)
  }

import Gen.*
import Prop.forAll

/** Four implementations of sum: List[Int] => Int, one right and three wrong. */
val impls: List[(String, List[Int] => Int)] = List(
  "correct      " -> (xs => xs.sum),
  "dropsFirst   " -> (xs => xs.drop(1).sum),
  "sumsDistinct " -> (xs => xs.distinct.sum),
  "emptyIsOne   " -> (xs => if xs.isEmpty then 1 else xs.sum)
)

/** Exercise 8.1: the specification for sum, written before any implementation. */
def propsFor(sum: List[Int] => Int): List[(String, Prop)] =
  val ints = choose(-10, 10)
  val pairs = choose(0, 12).map2(choose(-20, 20))((n, c) => (n, c))
  val twoLists = listOfN(choose(0, 6), ints).map2(listOfN(choose(0, 6), ints))((a, b) => (a, b))
  List(
    "reversal " -> forAll(listOfN(choose(0, 8), ints))(xs => sum(xs) == sum(xs.reverse)),
    "identical" -> forAll(pairs)((n, c) => sum(List.fill(n)(c)) == n * c),
    "empty    " -> forAll(Gen.unit(List.empty[Int]))(xs => sum(xs) == 0),
    "additive " -> forAll(twoLists)((a, b) => sum(a ++ b) == sum(a) + sum(b))
  )

@main def lab(): Unit =
  val seed = RNG.Simple(42L)
  val N = 100

  println("== 1: Exercise 8.5 - Gen built on State[RNG, A] ==")
  println(s"1 choose(1, 7) five times                 : ${listOfN(5, choose(1, 7)).run(seed)._1}")
  println(s"1 boolean five times                      : ${listOfN(5, Gen.boolean).run(seed)._1}")
  println(s"1 unit(7) five times                      : ${listOfN(5, Gen.unit(7)).run(seed)._1}")
  println(s"1 listOfN(3, choose(0, 100))              : ${listOfN(3, choose(0, 100)).run(seed)._1}")
  println(s"1 same seed, same values again            : ${listOfN(5, choose(1, 7)).run(seed)._1}")

  println()
  println("== 2: 8.2.4 - a generator whose size is itself generated (flatMap) ==")
  val sized = listOfN(choose(0, 6), choose(-10, 10))
  val tenDraws = listOfN(10, sized).run(seed)._1
  tenDraws.zipWithIndex.foreach { case (xs, i) =>
    println(f"2 draw $i%2d  size ${xs.size}%d  $xs")
  }
  val dependent = choose(10, 20).flatMap(n => choose(2 * n, 500).map(m => (n, m)))
  val pairs4 = listOfN(4, dependent).run(seed)._1
  println(s"2 dependent pairs (n, m), m from 2n up    : $pairs4")
  println(s"2 every pair satisfies m >= 2 * n         : ${pairs4.forall((n, m) => m >= 2 * n)}")

  println()
  println("== 3: Exercise 8.1 - the spec run against the correct sum ==")
  propsFor(impls.head._2).foreach { case (name, p) =>
    println(s"3 ${name} : ${p.run(N, seed)}")
  }
  val rawFail = propsFor(impls(1)._2).head._2.run(N, seed)
  println(s"3 reversal on dropsFirst, raw Result      : $rawFail")

  println()
  println("== 4: the same four properties against four implementations ==")
  println("4 implementation   reversal   identical  empty      additive")
  val matrix = impls.map { case (iname, sum) =>
    val row = propsFor(sum).map { case (_, p) =>
      p.run(N, seed) match
        case Result.Passed              => N
        case Result.Falsified(_, succ)  => succ
    }
    val cells = row.map(v => if v == N then "survived " else f"fals@$v%-4d").mkString("  ")
    println(s"4 $iname  $cells")
    row
  }
  println(s"4 matrix of successes before falsification: ${matrix.map(_.mkString(",")).mkString(" | ")}")

  println()
  println("== 5: 8.2.5 - the failure message a falsified Prop carries ==")
  impls.tail.foreach { case (iname, sum) =>
    val firstFail = propsFor(sum).collectFirst {
      case (pname, p) if p.run(N, seed).isFalsified => (pname, p.run(N, seed))
    }
    firstFail match
      case Some((pname, Result.Falsified(msg, succ))) =>
        println(s"5 $iname $pname falsified after $succ passing cases, counterexample: $msg")
      case _ => println(s"5 $iname no property falsified")
  }

  println()
  println("== 6: Exercise 8.2 - properties for maximum ==")
  val nonEmpty = listOfN(choose(1, 8), choose(-50, 50))
  val maxProps = List(
    "max is in the list  " -> forAll(nonEmpty)(xs => xs.contains(xs.max)),
    "max >= every element" -> forAll(nonEmpty)(xs => xs.forall(_ <= xs.max)),
    "max ignores order   " -> forAll(nonEmpty)(xs => xs.max == xs.reverse.max),
    "singleton is its max" -> forAll(choose(-50, 50))(i => List(i).max == i)
  )
  maxProps.foreach { case (name, p) => println(s"6 $name : ${p.run(N, seed)}") }
```

```text
== 1: Exercise 8.5 - Gen built on State[RNG, A] ==
1 choose(1, 7) five times                 : List(2, 3, 2, 4, 5)
1 boolean five times                      : List(false, false, true, true, true)
1 unit(7) five times                      : List(7, 7, 7, 7, 7)
1 listOfN(3, choose(0, 100))              : List(53, 96, 1)
1 same seed, same values again            : List(2, 3, 2, 4, 5)

== 2: 8.2.4 - a generator whose size is itself generated (flatMap) ==
2 draw  0  size 1  List(6)
2 draw  1  size 1  List(9)
2 draw  2  size 4  List(8, 2, -10, 8)
2 draw  3  size 2  List(3, 2)
2 draw  4  size 0  List()
2 draw  5  size 2  List(-9, -9)
2 draw  6  size 3  List(2, 7, 0)
2 draw  7  size 5  List(6, -3, 2, 8, -6)
2 draw  8  size 2  List(1, 9)
2 draw  9  size 5  List(6, -8, -4, -8, -7)
2 dependent pairs (n, m), m from 2n up    : List((13,340), (11,405), (18,486), (12,484))
2 every pair satisfies m >= 2 * n         : true

== 3: Exercise 8.1 - the spec run against the correct sum ==
3 reversal  : Passed
3 identical : Passed
3 empty     : Passed
3 additive  : Passed
3 reversal on dropsFirst, raw Result      : Falsified(List(6, -9, 9, 8, 8),0)

== 4: the same four properties against four implementations ==
4 implementation   reversal   identical  empty      additive
4 correct        survived   survived   survived   survived 
4 dropsFirst     fals@0     fals@0     survived   fals@0   
4 sumsDistinct   survived   fals@2     survived   fals@1   
4 emptyIsOne     survived   fals@6     fals@0     fals@2   
4 matrix of successes before falsification: 100,100,100,100 | 0,0,100,0 | 100,2,100,1 | 100,6,0,2

== 5: 8.2.5 - the failure message a falsified Prop carries ==
5 dropsFirst    reversal  falsified after 0 passing cases, counterexample: List(6, -9, 9, 8, 8)
5 sumsDistinct  identical falsified after 2 passing cases, counterexample: (10,-2)
5 emptyIsOne    identical falsified after 6 passing cases, counterexample: (0,-10)

== 6: Exercise 8.2 - properties for maximum ==
6 max is in the list   : Passed
6 max >= every element : Passed
6 max ignores order    : Passed
6 singleton is its max : Passed
```

### Reading the output

**Part 1 — the generators.** Five lines, each a list of five draws from one generator with seed `Simple(42)`. What to look for: values inside the stated range, values that differ from one another (the state is being threaded), and the first and last lines being identical (the run is reproducible).

| line | generator | result |
|---|---|---|
| 1 | `choose(1, 7)` ×5 | `List(2, 3, 2, 4, 5)` |
| 2 | `boolean` ×5 | `List(false, false, true, true, true)` |
| 3 | `unit(7)` ×5 | `List(7, 7, 7, 7, 7)` |
| 4 | `choose(0, 100)` ×3 | `List(53, 96, 1)` |
| 5 | `choose(1, 7)` ×5 again | `List(2, 3, 2, 4, 5)` |

Trace the first draw. `Simple(42).nextInt` computes `newSeed = (42 * 0x5DEECE66D + 0xB) & 0xFFFFFFFFFFFF`, then `n = (newSeed >>> 16).toInt`. `nonNegativeInt` maps that to a non-negative integer, and `choose(1, 7)` does `1 + n % 6`, which landed on `2`. The next draw starts from the returned `Simple(newSeed)`, which is why the second value is `3` and not `2` again.

**Verdict:** `Gen` needed no machinery of its own — `unit`, `boolean`, `choose` and `listOfN` are `State` operations with new names, and purity buys replay-from-seed for free.

**Part 2 — size-dependent generation.** Ten draws from `listOfN(choose(0, 6), choose(-10, 10))`: the sizes are `1, 1, 4, 2, 0, 2, 3, 5, 2, 5`, so the generator really is drawing a fresh length each time, including the empty list at draw 4. Then four pairs from `choose(10, 20).flatMap(n => choose(2 * n, 500).map(m => (n, m)))`: `(13,340)`, `(11,405)`, `(18,486)`, `(12,484)`. Check the invariant on the first: `2 * 13 = 26 ≤ 340`. ✓

**Verdict:** the second generator's *range* is computed from the first generator's *value*. `map2` could not have done this; `flatMap` is what dependency costs.

**Part 3 — the spec against the correct implementation, and one raw `Result`.** All four properties return `Passed`, i.e. no counterexample in 100 cases each. The last line shows the other constructor in full: `Falsified(List(6, -9, 9, 8, 8),0)` — the counterexample and the success count, in one value. `dropsFirst(List(6, -9, 9, 8, 8))` drops the 6 and adds `-9 + 9 + 8 + 8 = 16`; the reversed list is `List(8, 8, 9, -9, 6)`, dropping the 8 leaves `8 + 9 - 9 + 6 = 14`. 16 ≠ 14, at case index 0.

**Verdict:** `Result` is the whole report. There is no logging, no exception, no test-runner state — a failed property is a value you can pass around and pattern-match on.

**Part 4 — the four-by-four matrix.** Columns are the Exercise 8.1 properties; `fals@k` means "falsified after k passing cases" (lower is a sharper property) and `survived` means it found nothing in 100 cases.

| implementation | reversal | identical | empty | additive |
|---|---|---|---|---|
| `correct` | survived | survived | survived | survived |
| `dropsFirst` | fals@0 | fals@0 | survived | fals@0 |
| `sumsDistinct` | survived | fals@2 | survived | fals@1 |
| `emptyIsOne` | survived | fals@6 | fals@0 | fals@2 |

Read the `sumsDistinct` row carefully: `xs.distinct.sum` is genuinely invariant under reversal — the set of distinct elements does not depend on order — so the reversal property can never catch it, no matter how many cases you run. The identical-values property catches it at case 2, where `n = 10, c = -2` gives `List.fill(10)(-2).distinct.sum = -2` against the expected `10 * -2 = -20`. Symmetrically, the empty-list property is the only one that fires immediately on `emptyIsOne`, while reversal is blind to it because both `xs` and `xs.reverse` are empty together.

**Verdict:** no single property is a specification. Three of the four properties have at least one bug they structurally cannot see; together they catch all three. This is the property-based analogue of coverage, and it argues for writing the *algebraic* properties (identity, symmetry, decomposition, boundary) rather than one favourite invariant.

**Part 5 — the failure messages.** The first property to fire for each wrong implementation, with its counterexample: `dropsFirst` → reversal, 0 passes, `List(6, -9, 9, 8, 8)`; `sumsDistinct` → identical, 2 passes, `(10,-2)`; `emptyIsOne` → identical, 6 passes, `(0,-10)`. That last one is the empty case reached through the identical-values property: `n = 0` means `List.fill(0)(-10) = Nil`, expected `0 * -10 = 0`, got `1`.

**Verdict:** the success count is diagnostic on its own. `fals@0` says the bug is everywhere; `fals@6` says it needs a specific shape, and the shape is in the counterexample.

**Part 6 — Exercise 8.2.** All four `maximum` properties pass against the standard library's `max`, including the singleton case. Nothing surprising, which is the point: a correct implementation produces four `Passed` lines and no examples had to be written.

**Verdict:** the library built in Steps 1–4 is enough to specify and check a second function with no new machinery.

### Cause → consequence

1. **Cause:** a generator must thread a random seed through every draw, and that is exactly the signature `S => (A, S)` of chapter 6's `State`.
2. **Mechanism:** defining `Gen[+A] = State[RNG, A]` inherits `map`, `map2`, `flatMap` and `sequence` for nothing, so `unit`, `boolean`, `choose` and `listOfN` are one line each, and a generator that depends on a generated value is just `flatMap`.
3. **Consequence:** the whole checker is three types — `Gen`, `Prop` and `Result` — and a failed run is a plain value carrying the counterexample and the number of cases that passed before it, reproducible from the seed alone (part 1 shows the same five draws twice).
4. **In practice:** when you specify a service — an idempotent handler, a serialiser, a retry policy, a partition assignment — write the algebraic laws rather than one invariant, because a property can be structurally blind to a whole class of bugs (`sumsDistinct` survived 100 reversal cases). And when a property-based run fails in CI, read the success count before the counterexample: a failure at case 0 is a broken contract, a failure at case 847 is an edge case, and they get different triage.

## Self-check
1. The lab's `sumsDistinct` implementation survived 100 cases of the reversal property but was falsified at case 2 by the identical-values property. What does that tell you about choosing properties, and how would you pick them for a function you are specifying today? <details><summary>Answer</summary>It tells you that a property partitions the input space by what it is *sensitive to*, and a bug that lives outside that partition is invisible however many cases you run. `xs.distinct.sum` commutes with `reverse` because `distinct` only depends on the set of elements, so `sum(xs) == sum(xs.reverse)` is an identity for the buggy implementation too — it is not a weak test, it is the wrong test for that bug. The practical method the chapter implies: enumerate the *algebraic* relationships the function must satisfy rather than one favourite invariant — behaviour under a structural transformation of the input (reversal, permutation), behaviour on a family with a closed form (n copies of c sum to n*c), behaviour at the boundary (the empty list), and behaviour under decomposition (sum of a concatenation equals the sum of the sums). Each one is sensitive to a different kind of mistake; the lab's matrix is the evidence that you need several. A useful cross-check from your QA years: if you cannot name a wrong implementation that a property would catch, the property is probably not pulling its weight.</details>
2. `Gen[A]` is defined as `State[RNG, A]`, a pure function `RNG => (A, RNG)`. What does that purity actually buy the test library, concretely? <details><summary>Answer</summary>Three concrete things. (1) Reproducibility: the entire stream of test cases is a function of the starting seed, so a failing CI run can be replayed exactly by re-running with the same seed — part 1 of the lab prints the same `List(2, 3, 2, 4, 5)` twice from `Simple(42)` for that reason. There is no hidden mutable generator to get out of step between runs or between threads. (2) Composition for free: because the representation is `State`, `map`, `map2`, `flatMap` and `sequence` already exist and already obey their laws, so `listOfN` is `State.sequence(List.fill(n)(g))` and a size-dependent list is `size.flatMap(n => listOfN(n, g))`. A mutable generator would need each of these written and tested by hand. (3) Safe sharing: a `Gen` is a value with no state, so the same generator can be used in two properties, or in two threads, without interference — the seed, not the generator, carries the position in the random stream. The cost is that you must thread the `RNG` explicitly, which is precisely what `State` was built in chapter 6 to hide.</details>
3. `forAll` returns `Passed` when no counterexample is found in `n` cases. Why does the `Falsified` case carry a success count, and what would be lost if `Result` were just `Option[String]`? <details><summary>Answer</summary>The success count is the only quantitative information a property-based run produces, and it is diagnostic in two directions. A failure at case 0 means the property is violated by nearly any input — a broken contract, usually a typo or an inverted condition — whereas a failure at case 847 means the bug needs a rare shape, so the counterexample itself is the interesting artefact and you should expect the input to be large or odd. The lab shows both: `dropsFirst` fails at case 0 on three properties, `emptyIsOne` needs 6 cases to hit `n = 0`. With `Option[String]` you would lose that signal entirely, and you would also lose the ability to report "+ OK, passed 100 tests" with a number the reader can judge — `Passed` after 10 cases and `Passed` after 10,000 are very different claims, which is why §8.2.5 makes the test-case budget an explicit parameter of `Prop` rather than a constant. Carrying the count also makes `&&` and `||` meaningful: combining properties has to decide what to report when one side fails after many successes and the other fails immediately.</details>

## Sources
- [Functional Programming in Scala, 2nd ed. (Chiusano, Bjarnason, Pilquist)](https://www.manning.com/books/functional-programming-in-scala-second-edition) — Manning, 2023 — the lesson restates ch. 8 "Property-based testing", §8.1 "A brief tour of property-based testing" (the ScalaCheck tour, Exercise 8.1 for `sum` and Exercise 8.2 for `maximum`) and §8.2 "Choosing data types and functions": §8.2.1 initial API snippets, §8.2.2 `Prop` as a function of a test-case budget and an `RNG`, §8.2.3 `Gen[+A]` as `State[RNG, A]` with Exercises 8.4 and 8.5, §8.2.4 generators that depend on generated values, §8.2.5 the `Result` enum with `Passed` and `Falsified(failure, successes)` (accessed 2026-12-29).
- [fpinscala companion repository](https://github.com/fpinscala/fpinscala) — Paul Chiusano, Rúnar Bjarnason, Michael Pilquist, MIT licence — the `second-edition` branch file `src/main/scala/fpinscala/answers/testing/Gen.scala` supplied the exact shapes the chapter arrives at (`opaque type Prop`, the `Result` enum, `randomLazyList`, `forAll`, `opaque type Gen[+A] = State[RNG, A]`, `choose`, `listOfN` and its `Gen[Int]`-sized overload), and `src/main/scala/fpinscala/answers/state/State.scala` supplied the `RNG.Simple` constants reused in the lab; Figure 3 is adapted from the first of these (accessed 2026-12-29).
- [ScalaCheck](https://scalacheck.org/) — Rickard Nilsson and the Typelevel maintainers — the project whose `forAll` model §8.1 tours. The home page itself was not reachable from this run's network, so both quoted passages are copied verbatim from the project's own User Guide in the source repository, [github.com/typelevel/scalacheck/blob/main/doc/UserGuide.md](https://github.com/typelevel/scalacheck/blob/main/doc/UserGuide.md), sections "What is ScalaCheck?" and "Generators" (accessed 2026-12-29).

## Next on this track
Next on Functional Programming in Scala (red book): **Property-based testing: minimisation, sized generators and the laws of generators** (rung 13 of 26, Intermediate) — shrinking that five-element counterexample down to the smallest list that still fails.
