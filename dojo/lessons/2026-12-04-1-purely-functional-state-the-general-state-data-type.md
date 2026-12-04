---
id: 2026-12-04-1
date: 2026-12-04
day: 50
slot: core
track: fp-scala
domain: fp-scala
rung: fp-scala-09
level: B
title: 'Purely functional state: the general State data type'
est_min: 25
files_to: 02-functional-programming
status: sent
sent_at: 2026-12-04T06:53:51Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Functional Programming in Scala, 2nd ed. (Chiusano, Bjarnason, Pilquist)
  url: https://www.manning.com/books/functional-programming-in-scala-second-edition
- title: fpinscala companion repository
  url: https://github.com/fpinscala/fpinscala
---
# Purely functional state: the general State data type

> Functional Programming in Scala (red book) · Beginner · ~25 min · rung 9 of 26 · needs: Purely functional state: a pure random number generator (fp-scala-08)

## Why this matters
You have written the thing this rung builds a hundred times: an actor that folds a message into its state, an event-sourced aggregate whose `apply(event)` returns a new aggregate, a reducer in a test harness. `State[S, A]` is the name for that shape — `S => (A, S)` — and once it has `map`, `flatMap` and `sequence`, the threading of state from step to step stops being code you write and starts being code you reuse.
The payoff is that a for-comprehension over `State` reads top-to-bottom like imperative code while remaining one pure function you can run twice, replay from any starting state and test without a mock.
It also closes the loop on the RNG of the previous rung: that was not a special trick for randomness, it was this type with `S` pinned to `RNG`. Ch. 11 will give the shape its real name.

## The idea

> Chapter map: Functional Programming in Scala, 2nd ed., ch. 6 — §6.5 A general state action data type, §6.6 Purely functional imperative programming, including Exercise 6.11, the candy machine.

### §6.5 A general state action data type

Start from where ch. 6 has arrived. A pure random number generator mutates nothing: `RNG` is a trait with one method, `def nextInt: (Int, RNG)`, handing back the number *and* the generator for the next call. The book's `Simple(seed: Long)` computes `newSeed = (seed * 0x5DEECE66D + 0xB) & 0xFFFFFFFFFFFF`, takes its top 32 bits as the `Int` and returns `Simple(newSeed)` as the next state (FP in Scala, 2nd ed., ch. 6, §6.2). Everything built on it has the shape `RNG => (A, RNG)`, which §6.4 named `type Rand[+A]` and equipped with `unit`, `map`, `map2`, `flatMap` and `sequence`, so no caller threads a generator by hand.

§6.5 opens by noticing something about those combinators: not one of them does anything random. They pass a value along and a state along, nothing more. The companion repository makes the same remark next to `sequence`:

> "It's interesting that we never actually need to talk about the `RNG` value in `sequence`. This is a strong hint that we could make this function polymorphic in that type."
> — fpinscala companion repository, *State.scala*, second-edition branch, accessed 2026-12-04, https://raw.githubusercontent.com/fpinscala/fpinscala/second-edition/src/main/scala/fpinscala/answers/state/State.scala

So replace `RNG` with a type parameter and you have the chapter's general type. A **state action** (the book also says state transition) takes a starting state and returns a value and a next state.

```scala
opaque type State[S, +A] = S => (A, S)
case class State[S, +A](run: S => (A, S))
type Rand[A] = State[RNG, A]
```

The first line is the 2nd edition's declaration: an opaque type, so `State[S, A]` *is* the function at runtime, no wrapper allocated, and `run` is an extension method. The first edition used the case class on the second line, the same thing with a box around it; the lab uses that, since it compiles as a plain script. Either way `Rand[A]` becomes an alias for `State[RNG, A]`, and §6.1 to §6.4 turn out to have been one instance of a general pattern.

Exercise 6.10 is to port `unit`, `map`, `map2`, `flatMap` and `sequence` to `State`. Only `flatMap` touches the state at all:

```scala
def flatMap[B](f: A => State[S, B]): State[S, B] =
  State: s =>
    val (a, s1) = run(s)
    f(a).run(s1)
def map[B](f: A => B): State[S, B] = flatMap(a => State.unit(f(a)))
def map2[B, C](sb: State[S, B])(f: (A, B) => C): State[S, C] =
  for
    a <- this
    b <- sb
  yield f(a, b)
```

`flatMap` runs this action on the incoming state, gets `(a, s1)`, lets `f` choose the *next* action from the value `a`, and runs that one on `s1`. `unit(a)` is `s => (a, s)`: a value, state untouched. `map` is `flatMap` plus `unit`; `sequence(actions)` is a `foldRight` with `map2(acc)(_ :: _)`, collapsing a `List[State[S, A]]` into one `State[S, List[A]]` that runs the actions in order; `traverse(as)(f)` is the same fold without the intermediate list.

```scala
type Rand[A] = State[RNG, A]
val int: Rand[Int] = State(_.nextInt)
val nonNeg: Rand[Int] = int.map(i => if i < 0 then -(i + 1) else i)
val double: Rand[Double] = nonNeg.map(_ / (Int.MaxValue.toDouble + 1))
val three = State.sequence(List(int, int, int))
println(int.map2(double)((_, _)).run(Simple(42))._1)
println(three.run(Simple(42))._1)
```

```text
(16159453,0.5967354848980904)
List(16159453, -1281479697, -340305902)
```

Those are the numbers the hand-threaded version produces from `Simple(42)`; Step 1 of the lab compares them and prints `true` for the values and the final generator alike. `map2` ran `int` on the seed and handed the *returned* generator to `double`; the code never names a generator.

```mermaid
flowchart TD
  S0["start state s0"] --> A1["action a: run(s0) gives (a, s1)"]
  A1 --> F["flatMap: f(a) picks the next action"]
  F --> A2["action b: run(s1) gives (b, s2)"]
  A2 --> OUT["the combined action returns (f(a, b), s2)"]
  OUT -.->|"run it again from s0: same result, s0 unchanged"| S0
```

*Figure 1: what `flatMap` does — the one place the state is threaded, since `map`, `map2`, `sequence`, `traverse` and `modify` are all written in terms of it. Source: Chiusano, Bjarnason & Pilquist, Functional Programming in Scala, 2nd ed., ch. 6 §6.5.*

```mermaid
flowchart TD
  T["State[S, A] = S => (A, S)"] --> P["primitives: unit(a), flatMap(f), get, set"]
  P --> D1["map(f) = flatMap(a => unit(f(a)))"]
  P --> D2["map2(sb)(f) = for a <- this; b <- sb yield f(a, b)"]
  P --> D3["modify(f) = for s <- get; _ <- set(f(s)) yield ()"]
  D2 --> D4["sequence(actions) = foldRight(unit(Nil))(_.map2(_)(_ :: _))"]
  D4 --> D5["traverse(as)(f) = foldRight over as, same fold"]
  D3 --> D6["simulateMachine = traverse(inputs)(modify) then get"]
```

*Figure 2: the whole API, and the four primitives everything else derives from. Adapted from the fpinscala companion repository, State.scala, second-edition branch, https://raw.githubusercontent.com/fpinscala/fpinscala/second-edition/src/main/scala/fpinscala/answers/state/State.scala (MIT).*

### §6.6 Purely functional imperative programming

An imperative program is a sequence of statements, each of which may modify the program's state. That is what a `State` action is, says §6.6: the action is the statement and `flatMap` is the semicolon. Functional programming does not forbid imperative programming; it insists only that the state be an ordinary value, passed in and returned.

Writing them needs two more primitives — read the state, replace the state — and their combination:

```scala
def get[S]: State[S, S] = State(s => (s, s))
def set[S](s: S): State[S, Unit] = State(_ => ((), s))
def modify[S](f: S => S): State[S, Unit] =
  for
    s <- get[S]
    _ <- set(f(s))
  yield ()
```

With those three, a block of statements is a for-comprehension:

```scala
val bump: State[Int, Int] =
  for
    _ <- State.modify[Int](_ + 10)
    n <- State.get[Int]
    _ <- State.modify[Int](_ * 2)
  yield n
println(bump.run(1))
```

```text
(11,22)
```

`get` copies the state into the value and leaves it alone; `set(s)` ignores the state it is given, produces `()` and installs `s`; `modify(f)` reads, applies and writes. Reading `bump` top to bottom you see assignments — add 10, read it, double it — and `(11, 22)` says the value is the 11 read in the middle, the final state 22. The `<-` arrows are `flatMap` calls, so the block is one pure `Int => (Int, Int)`: run it twice from 1 and you get `(11, 22)` twice, as Step 2 of the lab shows.

Exercise 6.11 is the chapter's finale: a candy machine with two states, locked and unlocked, two counts, candies and coins, and two inputs, a coin and a turn of the knob. The rules are four lines of English (FP in Scala, 2nd ed., ch. 6, Exercise 6.11): a coin into a locked machine with candy left unlocks it; a turn on an unlocked machine dispenses a candy and locks it; a turn on a locked machine or a coin into an unlocked one does nothing; a machine out of candy ignores every input.

```mermaid
flowchart TD
  L["Locked, candies c, coins k"]
  U["Unlocked, candies c, coins k"]
  I["No change: update returns the same Machine"]
  L -->|"Coin, and c > 0: coins become k + 1"| U
  U -->|"Turn: candies become c - 1"| L
  L -->|"Turn"| I
  U -->|"Coin"| I
  L -->|"any input once c = 0"| I
  U -->|"any input once c = 0"| I
```

*Figure 3: the candy machine of Exercise 6.11; the value on every arrow is `Machine(locked, candies, coins)`, and the four arrows into the no-change box are the inputs whose transition hands the machine straight back. Source: FP in Scala, 2nd ed., ch. 6, Exercise 6.11.*

Written out, the rules are one pattern match from `(Input, Machine)` to `Machine`, out-of-candy case first so it wins:

```scala
val update: Input => Machine => Machine = i => s =>
  (i, s) match
    case (_, Machine(_, 0, _))                     => s
    case (Input.Coin, Machine(false, _, _))        => s
    case (Input.Turn, Machine(true, _, _))         => s
    case (Input.Coin, Machine(true, candy, coin))  => Machine(false, candy, coin + 1)
    case (Input.Turn, Machine(false, candy, coin)) => Machine(true, candy - 1, coin)
```

and the simulation is three lines over it:

```scala
def simulateMachine(inputs: List[Input]): State[Machine, (Int, Int)] =
  for
    _ <- State.traverse(inputs)(i => State.modify(update(i)))
    s <- State.get[Machine]
  yield (s.coins, s.candies)
println(simulateMachine(List.fill(4)(List(Input.Coin, Input.Turn)).flatten)
  .run(Machine(locked = true, candies = 5, coins = 10)))
```

```text
((14,1),Machine(true,1,14))
```

`update(i)` is a plain `Machine => Machine` with no monadic machinery in it; `State.modify` lifts it into an action, `traverse` strings the eight together, and the trailing `get` reads the final machine so the comprehension can yield the pair. The result `(14, 1)` is the book's own check: four coins on top of ten, four of five candies out.

![Coins and candies after each of the eight inputs](assets/2026-12-04-1-chart-1.png)

*Figure 4: the two counters after every input of the lab's Step 4 — coins move only on an accepted Coin, candies only on an accepted Turn, and the returned pair is the last point of each line. Generated from the lab output.*

**Beyond the book: what this costs.** `State` is single-threaded by construction — one state value down one chain — so it buys nothing for concurrency: the second action needs the first one's output state. It has no error channel; a failure must be encoded in `A`, an `Either` say. And `flatMap` nests, so a `traverse` over a very long list can grow the stack unless the implementation is trampolined, which is why `cats.data.State` is an alias for `StateT[Eval, S, A]`. The standard library has no `State`: hand-write it, fifteen lines, or take it from cats.

**Preview.** `unit` and `flatMap`, with `map`, `map2`, `sequence` and `traverse` derived from them, is the same set you implemented for `Option`, `List` and `Rand`. Ch. 11 names that pattern **monad** and writes the derived combinators once, for all of them.

## Lab

Does the general `State` type really reproduce the RNG work of the previous rung, and does the book's candy machine, built from `modify`, `traverse` and `get`, return the answer the book predicts?

The program defines `State` as a case class (the 1st-edition shape, so it compiles as a plain Scala 3 script with no dependencies), solves Exercise 6.10 on it, pins `S = RNG` to re-derive `Rand`, then solves Exercise 6.11 and prints the machine after every single input so you can watch the state move.

### Step 1 — Rand is State with S = RNG (§6.5)

`int`, `double`, `map2` and `sequence` on `State[RNG, A]`, compared against three draws threaded by hand.

### Step 2 — get, set, modify and a for-comprehension (§6.6)

The three primitives on a plain `Int` state, then a four-statement for-comprehension run twice from the same start.

### Step 3 — the update rules of Exercise 6.11

One row per rule, showing which inputs are ignored and why.

### Step 4 — the book's check

Four Coin/Turn pairs on `Machine(locked = true, candies = 5, coins = 10)`, with the state printed after each of the eight inputs, then `simulateMachine` compared against the expected `(14, 1)`.

### Step 5 — ignored inputs and the empty machine

A sequence with wasted turns, and a machine that is out of candy.

### Step 6 — the action is a value

Running the same action twice, checking `traverse` against `sequence(map(...))`, and running 20 Coin/Turn pairs on a 5-candy machine.

```scala
// file: Lab.scala

// ---------- 6.5 The general state action data type ----------
// The 2nd edition declares `opaque type State[S, +A] = S => (A, S)`; a case class is the
// 1st edition's shape and keeps this script dependency-free.
case class State[S, A](run: S => (A, S)):
  def flatMap[B](f: A => State[S, B]): State[S, B] =
    State: s =>
      val (a, s1) = run(s)
      f(a).run(s1)

  def map[B](f: A => B): State[S, B] = flatMap(a => State.unit(f(a)))

  def map2[B, C](sb: State[S, B])(f: (A, B) => C): State[S, C] =
    for
      a <- this
      b <- sb
    yield f(a, b)

object State:
  def unit[S, A](a: A): State[S, A] = State(s => (a, s))

  def sequence[S, A](actions: List[State[S, A]]): State[S, List[A]] =
    actions.foldRight(unit[S, List[A]](Nil))((f, acc) => f.map2(acc)(_ :: _))

  def traverse[S, A, B](as: List[A])(f: A => State[S, B]): State[S, List[B]] =
    as.foldRight(unit[S, List[B]](Nil))((a, acc) => f(a).map2(acc)(_ :: _))

  // 6.6: the three primitives that make a for-comprehension look imperative.
  def get[S]: State[S, S] = State(s => (s, s))
  def set[S](s: S): State[S, Unit] = State(_ => ((), s))
  def modify[S](f: S => S): State[S, Unit] =
    for
      s <- get[S]
      _ <- set(f(s))
    yield ()

// ---------- the RNG of the previous rung, now a *special case* of State ----------
trait RNG:
  def nextInt: (Int, RNG)

case class Simple(seed: Long) extends RNG:
  def nextInt: (Int, RNG) =
    val newSeed = (seed * 0x5DEECE66DL + 0xBL) & 0xFFFFFFFFFFFFL
    ((newSeed >>> 16).toInt, Simple(newSeed))

type Rand[A] = State[RNG, A]
val int: Rand[Int] = State(_.nextInt)
val nonNegativeInt: Rand[Int] = int.map(i => if i < 0 then -(i + 1) else i)
val double: Rand[Double] = nonNegativeInt.map(_ / (Int.MaxValue.toDouble + 1))
val intDouble: Rand[(Int, Double)] = int.map2(double)((_, _))

// the same three draws threaded by hand, for comparison
def threeByHand(r0: RNG): (List[Int], RNG) =
  val (a, r1) = r0.nextInt
  val (b, r2) = r1.nextInt
  val (c, r3) = r2.nextInt
  (List(a, b, c), r3)

// ---------- Exercise 6.11: the candy machine ----------
enum Input:
  case Coin, Turn

case class Machine(locked: Boolean, candies: Int, coins: Int)

val update: Input => Machine => Machine = i =>
  s =>
    (i, s) match
      case (_, Machine(_, 0, _))                     => s
      case (Input.Coin, Machine(false, _, _))        => s
      case (Input.Turn, Machine(true, _, _))         => s
      case (Input.Coin, Machine(true, candy, coin))  => Machine(false, candy, coin + 1)
      case (Input.Turn, Machine(false, candy, coin)) => Machine(true, candy - 1, coin)

def simulateMachine(inputs: List[Input]): State[Machine, (Int, Int)] =
  for
    _ <- State.traverse(inputs)(i => State.modify(update(i)))
    s <- State.get[Machine]
  yield (s.coins, s.candies)

def brief(m: Machine): String =
  s"${if m.locked then "locked  " else "unlocked"} candies=${m.candies} coins=${m.coins}"

def note(i: Input, before: Machine, after: Machine): String =
  if after == before then "ignored"
  else if i == Input.Coin then "coin taken, unlocks"
  else "candy out, locks"

@main def lab(): Unit =
  val coin = Input.Coin
  val turn = Input.Turn

  println("== Step 1: Rand[A] is just State[RNG, A] (6.5) ==")
  println(s"  int.run(Simple(42))             = ${int.run(Simple(42))}")
  println(s"  double.run(Simple(42))._1       = ${double.run(Simple(42))._1}")
  println(s"  intDouble.run(Simple(42))._1    = ${intDouble.run(Simple(42))._1}")
  val seqThree = State.sequence(List(int, int, int))
  println(s"  sequence(List(int,int,int))._1  = ${seqThree.run(Simple(42))._1}")
  println(s"  threeByHand(Simple(42))._1      = ${threeByHand(Simple(42))._1}")
  println(s"  same numbers?                   = ${seqThree.run(Simple(42))._1 == threeByHand(Simple(42))._1}")
  println(s"  same final state?               = ${seqThree.run(Simple(42))._2 == threeByHand(Simple(42))._2}")

  println()
  println("== Step 2: get, set and modify on a plain Int state (6.6) ==")
  println(s"  get[Int].run(7)                 = ${State.get[Int].run(7)}")
  println(s"  set(99).run(7)                  = ${State.set(99).run(7)}")
  println(s"  modify[Int](_ + 1).run(7)       = ${State.modify[Int](_ + 1).run(7)}")
  val bump: State[Int, Int] =
    for
      _ <- State.modify[Int](_ + 10)
      n <- State.get[Int]
      _ <- State.modify[Int](_ * 2)
    yield n
  println(s"  bump.run(1)                     = ${bump.run(1)}")
  println(s"  bump.run(1) again               = ${bump.run(1)}")

  println()
  println("== Step 3: the five update rules of Exercise 6.11, one row each ==")
  println("  input  before                        after                         outcome")
  val cases = List(
    (coin, Machine(true, 5, 10)),
    (turn, Machine(false, 5, 11)),
    (turn, Machine(true, 5, 10)),
    (coin, Machine(false, 5, 11)),
    (coin, Machine(true, 0, 10)),
    (turn, Machine(false, 0, 10))
  )
  for (i, before) <- cases do
    val after = update(i)(before)
    println(f"  $i%-5s  ${brief(before)}%-29s  ${brief(after)}%-29s ${note(i, before, after)}")

  println()
  println("== Step 4: the book's check - four Coin/Turn pairs on Machine(true, 5, 10) ==")
  val inputs = List(coin, turn, coin, turn, coin, turn, coin, turn)
  val start = Machine(locked = true, candies = 5, coins = 10)
  println("  step  input  locked?   candies  coins  outcome")
  println(f"  ${0}%4d  ${"-"}%-5s  ${if start.locked then "locked" else "unlocked"}%-8s ${start.candies}%7d ${start.coins}%6d  start")
  var cur = start
  for (i, k) <- inputs.zipWithIndex do
    val after = update(i)(cur)
    val lock = if after.locked then "locked" else "unlocked"
    println(f"  ${k + 1}%4d  $i%-5s  $lock%-8s ${after.candies}%7d ${after.coins}%6d  ${note(i, cur, after)}")
    cur = after
  val ((coinsOut, candiesOut), endState) = simulateMachine(inputs).run(start)
  println(s"  simulateMachine(inputs).run(start) = ((coins, candies) = ($coinsOut, $candiesOut), $endState)")
  println(s"  the book's expected answer (14, 1)?   = ${(coinsOut, candiesOut) == (14, 1)}")
  println(s"  per-input states agree with traverse? = ${cur == endState}")

  println()
  println("== Step 5: ignored inputs and the empty machine ==")
  val wasted = List(turn, turn, coin, coin, turn)
  val (r5, s5) = simulateMachine(wasted).run(Machine(true, 1, 0))
  println(s"  $wasted on Machine(true, 1, 0)")
  println(s"    (coins, candies) = $r5, final state = $s5")
  val (r6, s6) = simulateMachine(List(coin, turn, coin, turn)).run(Machine(true, 0, 5))
  println(s"  List(Coin, Turn, Coin, Turn) on an empty Machine(true, 0, 5)")
  println(s"    (coins, candies) = $r6, final state = $s6")

  println()
  println("== Step 6: the action is a value, and the shapes compose ==")
  val action = simulateMachine(inputs)
  println(s"  nothing has run yet; the action is a ${action.getClass.getSimpleName} holding a function")
  println(s"  run it twice from the same start:  ${action.run(start)._1} and ${action.run(start)._1}")
  println(s"  start is untouched afterwards:     $start")
  val viaSequence = State.sequence(inputs.map(i => State.modify(update(i))))
  println(s"  traverse == sequence(map(...))?    ${viaSequence.run(start)._2 == endState}")
  val longRun = simulateMachine(List.fill(20)(List(coin, turn)).flatten).run(start)
  println(s"  20 Coin/Turn pairs on the same start: ${longRun._1}, ${longRun._2}")
```

Run it with `python3 dojo/engine/run_lab.py 2026-12-04-1`, or save it and run `scala Lab.scala`. The real output:

```text
== Step 1: Rand[A] is just State[RNG, A] (6.5) ==
  int.run(Simple(42))             = (16159453,Simple(1059025964525))
  double.run(Simple(42))._1       = 0.007524831686168909
  intDouble.run(Simple(42))._1    = (16159453,0.5967354848980904)
  sequence(List(int,int,int))._1  = List(16159453, -1281479697, -340305902)
  threeByHand(Simple(42))._1      = List(16159453, -1281479697, -340305902)
  same numbers?                   = true
  same final state?               = true

== Step 2: get, set and modify on a plain Int state (6.6) ==
  get[Int].run(7)                 = (7,7)
  set(99).run(7)                  = ((),99)
  modify[Int](_ + 1).run(7)       = ((),8)
  bump.run(1)                     = (11,22)
  bump.run(1) again               = (11,22)

== Step 3: the five update rules of Exercise 6.11, one row each ==
  input  before                        after                         outcome
  Coin   locked   candies=5 coins=10    unlocked candies=5 coins=11   coin taken, unlocks
  Turn   unlocked candies=5 coins=11    locked   candies=4 coins=11   candy out, locks
  Turn   locked   candies=5 coins=10    locked   candies=5 coins=10   ignored
  Coin   unlocked candies=5 coins=11    unlocked candies=5 coins=11   ignored
  Coin   locked   candies=0 coins=10    locked   candies=0 coins=10   ignored
  Turn   unlocked candies=0 coins=10    unlocked candies=0 coins=10   ignored

== Step 4: the book's check - four Coin/Turn pairs on Machine(true, 5, 10) ==
  step  input  locked?   candies  coins  outcome
     0  -      locked         5     10  start
     1  Coin   unlocked       5     11  coin taken, unlocks
     2  Turn   locked         4     11  candy out, locks
     3  Coin   unlocked       4     12  coin taken, unlocks
     4  Turn   locked         3     12  candy out, locks
     5  Coin   unlocked       3     13  coin taken, unlocks
     6  Turn   locked         2     13  candy out, locks
     7  Coin   unlocked       2     14  coin taken, unlocks
     8  Turn   locked         1     14  candy out, locks
  simulateMachine(inputs).run(start) = ((coins, candies) = (14, 1), Machine(true,1,14))
  the book's expected answer (14, 1)?   = true
  per-input states agree with traverse? = true

== Step 5: ignored inputs and the empty machine ==
  List(Turn, Turn, Coin, Coin, Turn) on Machine(true, 1, 0)
    (coins, candies) = (1,0), final state = Machine(true,0,1)
  List(Coin, Turn, Coin, Turn) on an empty Machine(true, 0, 5)
    (coins, candies) = (5,0), final state = Machine(true,0,5)

== Step 6: the action is a value, and the shapes compose ==
  nothing has run yet; the action is a State holding a function
  run it twice from the same start:  (14,1) and (14,1)
  start is untouched afterwards:     Machine(true,5,10)
  traverse == sequence(map(...))?    true
  20 Coin/Turn pairs on the same start: (15,0), Machine(true,0,15)
```

### Reading the output

**Step 1 — `Rand` really is `State[RNG, A]`.** The three columns to watch are the value, the state and the two `true`s. `int.run(Simple(42))` returned the pair `(16159453, Simple(1059025964525))`: the draw and the generator for the next draw. Trace the arithmetic: 42 × 0x5DEECE66D = 42 × 25 214 903 917 = 1 059 025 964 514, plus 0xB = 11 gives 1 059 025 964 525, which is below 2⁴⁸ so the mask changes nothing; shifting it right 16 bits is dividing by 65 536, giving 16 159 453. `sequence(List(int, int, int))` produced `List(16159453, -1281479697, -340305902)` — identical to `threeByHand`, which wrote out three `val (x, r) = ...` lines by hand — and the final generators compared equal too.

**Verdict:** the generalisation is a refactoring, not a new semantics. Pinning `S = RNG` gives back ch. 6's earlier work bit for bit, with the state no longer named anywhere in user code.

**Step 2 — the three primitives.** Each line prints `(value, state)`, so you can see which half each primitive touches.

| call | result | what it did |
|---|---|---|
| `get[Int].run(7)` | `(7,7)` | copies the state into the value, state unchanged |
| `set(99).run(7)` | `((),99)` | throws the incoming state away, value is `()` |
| `modify[Int](_ + 1).run(7)` | `((),8)` | `get`, then `set(f(s))`, value is `()` |
| `bump.run(1)` | `(11,22)` | +10 → 11, read 11 into `n`, ×2 → 22, yield `n` |

The for-comprehension is four statements: 1 + 10 = 11, `n` binds the 11, 11 × 2 = 22, and the yielded value is `n` = 11, so the pair is `(11, 22)` — value 11, final state 22. Running it a second time from 1 printed `(11,22)` again.

**Verdict:** the arrows look like assignments but are `flatMap` calls, and the block is one pure `Int => (Int, Int)`. Imperative shape, no mutation.

**Step 3 — the rules, one per row.** Columns: the input, the machine before, the machine after, and the outcome. Rows 1 and 2 are the only ones that change anything: a Coin into a locked machine with candy takes the coin (`coins=10` → `coins=11`) and unlocks; a Turn on an unlocked machine drops a candy (`candies=5` → `candies=4`) and locks. Rows 3 and 4 are the wrong input for the current state, and rows 5 and 6 are the sold-out machine — all four print the before state unchanged, because the pattern match returns `s` itself.

**Verdict:** the out-of-candy case has to come first in the match. Move it below the `(Coin, locked)` case and an empty machine would happily keep taking coins.

**Step 4 — the book's check, step by step.** Columns: input number, the input, whether the machine is locked *after* it, and the two counters. Coins rise only on odd steps (the accepted Coins), candies fall only on even ones (the accepted Turns), and the machine alternates unlocked/locked all the way down. Arithmetic: four accepted Coins on top of 10 gives 10 + 4 = 14 coins; four accepted Turns out of 5 candies gives 5 − 4 = 1 candy. `simulateMachine` returned `((coins, candies) = (14, 1), Machine(true,1,14))` and the comparison against the book's expected `(14, 1)` printed `true`; the hand-stepped `cur` equalled `traverse`'s final state, so the row-by-row table and the combinator agree.

**Verdict:** `traverse(inputs)(modify(update(_)))` followed by `get` is the whole simulation, and it reproduces the book's answer exactly. Note the result is `(coins, candies)` in that order — the exercise's signature is `State[Machine, (Int, Int)]`, which documents nothing about which `Int` is which.

**Step 5 — the ignored inputs.** `List(Turn, Turn, Coin, Coin, Turn)` on `Machine(true, 1, 0)` ended at `Machine(true,0,1)` and returned `(1, 0)`: the first two Turns hit a locked machine and did nothing, the first Coin unlocked and was taken (coins 0 → 1), the second Coin arrived at an already-unlocked machine and was ignored, and the final Turn dispensed the single candy. Five inputs, two of which mattered. The empty machine took four inputs and returned `(5, 0)` with its state untouched.

**Verdict:** "ignored" means the action is still run — a `modify` happens for every input — it just maps the state to itself. Cost is one function call, not a branch the caller has to write.

**Step 6 — the action is a value.** `simulateMachine(inputs)` printed its class before anything ran: a `State` holding a function, not a result. Running it twice from `start` gave `(14,1)` both times, and `start` printed as `Machine(true,5,10)` afterwards — the simulation cannot have mutated it, because there is nothing to mutate. `traverse` and `sequence(inputs.map(...))` produced the same final state. Twenty Coin/Turn pairs on a five-candy machine returned `(15, 0)`: five accepted coins (10 + 5 = 15), five candies out, and the remaining thirty inputs ignored.

**Verdict:** a `State[S, A]` is a *description* of a state machine run. Building it is free; `run` is the only thing that computes, and it computes a value, never an effect.

The chain, in four steps:

1. **Cause.** Every combinator of the RNG chapter — `unit`, `map`, `map2`, `flatMap`, `sequence` — only moves a value and passes a state along; none of them inspects the `RNG`.
2. **Mechanism.** Replacing `RNG` with a type parameter gives `State[S, A] = S => (A, S)`. `flatMap` is the only implementation that touches the state, and `get`, `set` and `modify` give you read and write statements, so a for-comprehension over `State` is a block of imperative statements compiled into one pure function.
3. **Consequence.** The candy machine of Exercise 6.11 is three lines of simulation over a five-case `update: Machine => Machine`, it returns the book's `(14, 1)` from `Machine(true, 5, 10)`, it is deterministic on re-run, and the per-input trace falls out of the same `update` function the combinator uses.
4. **In practice.** When you model a protocol, a workflow or an aggregate, write the transition as a plain `S => S` or `(Input, S) => S` and keep the plumbing — fold, replay, trace, test — in a `State`-shaped wrapper around it. That is what an Akka `Behavior` or an event-sourced `applyEvent` already is; naming it buys you `traverse` over a list of commands and a test that is a value comparison rather than a mock. Reach for `cats.data.State` when the input list is long enough to care about stack depth, and do not expect `State` to help with concurrency or errors: it is one state, one thread, no failure channel.

## Self-check
1. `Rand[A]` was `RNG => (A, RNG)` and `State[S, A]` is `S => (A, S)`. What did the chapter actually gain by generalising, given that the implementations of `map`, `map2` and `sequence` are character-for-character the same? <details><summary>Answer</summary>Three things. First, reuse: `Rand[A] = State[RNG, A]` means those combinators are written once and work for any state type — a machine, a parser position, a counter — instead of being re-derived per domain. Second, it exposes what the combinators really are: since none of them mentions `RNG`, the randomness was never part of the abstraction, only the threading was. Third, it makes `get`, `set` and `modify` expressible at all; they have no meaning for `Rand` specifically but are the whole of §6.6 for a general `S`. The lab's Step 1 shows the cost of the generalisation is nil: `State[RNG, A]` reproduces the hand-threaded draws `List(16159453, -1281479697, -340305902)` and the same final generator.</details>
2. In `simulateMachine`, why is there a `s <- State.get` at the end, and what would `State.traverse(inputs)(i => State.modify(update(i)))` return on its own? <details><summary>Answer</summary>`modify` has type `State[Machine, Unit]`: it changes the state and yields `()`. So `traverse` over eight inputs returns `State[Machine, List[Unit]]` — the right final state, but a value of `List((), (), …)`, which is useless. The exercise asks for the coins and candies left, which live in the state, not in any action's value, so you need one more action that reads the state into the value: that is exactly `get`. The for-comprehension then yields `(s.coins, s.candies)`. Any extra `modify` after the `get` would change the state again without changing the already-read `s`, which is a classic ordering bug.</details>
3. The first case of `update` is `case (_, Machine(_, 0, _)) => s`. What breaks if you move it to the bottom of the match, and would the compiler warn you? <details><summary>Answer</summary>An out-of-candy machine would stop ignoring inputs. With the sold-out case last, `(Coin, Machine(true, 0, 10))` would match `case (Input.Coin, Machine(true, candy, coin))` first and return `Machine(false, 0, 11)`: the machine takes the coin and unlocks with nothing to give, and a following Turn would match `(Turn, unlocked)` and produce `candies - 1 = -1`. The compiler would not help — all five cases still typecheck and the match is still exhaustive; patterns are tried in source order, so this is a silent logic bug. The lab's Step 3 rows 5 and 6 are the regression test: both print the before state unchanged.</details>

## Sources
- [Functional Programming in Scala, 2nd ed. (Chiusano, Bjarnason, Pilquist)](https://www.manning.com/books/functional-programming-in-scala-second-edition) — ch. 6 "Purely functional state": §6.5 "A general state action data type" supplied the generalisation from `Rand[A] = RNG => (A, RNG)` to `State[S, +A] = S => (A, S)`, the opaque-type declaration of the 2nd edition and Exercise 6.10 (`unit`, `map`, `map2`, `flatMap`, `sequence`); §6.6 "Purely functional imperative programming" supplied the statement-and-semicolon reading of for-comprehensions, `get`, `set` and `modify`, and Exercise 6.11's candy-machine rules and its expected answer `(14, 1)` from `Machine(true, 5, 10)`; §6.2 supplied the `Simple` linear congruential generator restated in the lab; accessed 2026-12-04.
- [fpinscala companion repository](https://github.com/fpinscala/fpinscala) — the `second-edition` branch file [`src/main/scala/fpinscala/answers/state/State.scala`](https://raw.githubusercontent.com/fpinscala/fpinscala/second-edition/src/main/scala/fpinscala/answers/state/State.scala) supplied the exact shape of `State`'s `flatMap`, `map`, `map2`, `unit`, `sequence`, `traverse`, `get`, `set` and `modify`, and of `Input`, `Machine`, `update` and `simulateMachine`, all of which the lab reproduces on a case class instead of the opaque type; it also supplied the quoted comment on `sequence` never needing to mention `RNG`; MIT licence, Copyright (c) 2012 Manning Publications, Co.; accessed 2026-12-04.

## Next on this track
Next on Functional Programming in Scala (red book): **Purely functional parallelism: designing the Par data type** (rung 10 of 26, Intermediate).
