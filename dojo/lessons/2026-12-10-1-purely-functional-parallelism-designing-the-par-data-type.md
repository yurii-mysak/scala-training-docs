---
id: 2026-12-10-1
date: 2026-12-10
day: 55
slot: core
track: fp-scala
domain: fp-scala
rung: fp-scala-10
level: I
title: 'Purely functional parallelism: designing the Par data type'
est_min: 25
files_to: 02-functional-programming
status: sent
sent_at: 2026-12-10T06:53:43Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Functional Programming in Scala, 2nd ed. (Chiusano, Bjarnason, Pilquist)
  url: https://www.manning.com/books/functional-programming-in-scala-second-edition
- title: fpinscala companion repository
  url: https://github.com/fpinscala/fpinscala
- title: 'Java SE API: ExecutorService'
  url: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html
---
# Purely functional parallelism: designing the Par data type

> Functional Programming in Scala (red book) · Intermediate · ~25 min · rung 10 of 26 · needs: Purely functional state: the general State data type (fp-scala-09)

## Why this matters
You have written plenty of parallel code on the JVM — an Akka actor tree, `Future.sequence` over a pool, a `parallelStream` — always on top of a library somebody else designed. Chapter 7 does the opposite of a tutorial: it refuses to pick a library and derives one instead, starting from a single use case and asking what functions that use case forces into existence. The transferable part is the method — sketch the signatures first, choose the representation last — and the result is a value that *describes* parallel work instead of work already in flight, which is exactly where `Par` and the `scala.concurrent.Future` you use every day part company.

## The idea

> Chapter map: Functional Programming in Scala, 2nd ed. (Chiusano, Bjarnason, Pilquist), ch. 7 "Purely functional parallelism" — §7.1 "Choosing data types and functions", §7.1.1 "A data type for parallel computations", §7.1.2 "Combining parallel computations", §7.1.3 "Explicit forking", §7.2 "Picking a representation", §7.3 "Refining the API". https://www.manning.com/books/functional-programming-in-scala-second-edition

### §7.1 Choosing data types and functions
The chapter is about method as much as about concurrency. It takes one use case, writes the smallest API that use case needs, and lets the gaps in that API dictate the next function; the data type itself stays abstract almost to the end. Two words are kept apart throughout: **parallelism** is running independent work at the same time to go faster, **concurrency** is interleaving work that must coordinate. Chapter 7 is about the first, and keeps threads out of the API as long as it can (FP in Scala, 2nd ed., ch. 7, §7.1).

### §7.1.1 A data type for parallel computations
The use case is summing an `IndexedSeq[Int]`. A fold is inherently sequential — each addition needs the previous accumulator — so the chapter rewrites it **divide and conquer**: `splitAt` the sequence, sum each half, add the two results.

```scala
def sum(as: IndexedSeq[Int]): Int =
  if as.size <= 1 then as.headOption.getOrElse(0)
  else
    val (l, r) = as.splitAt(as.size / 2)
    sum(l) + sum(r)
```

The two recursive calls are now independent, which is the opening the chapter wanted. To talk about running them at once it invents a container, `Par[A]`, with two functions: `unit(a: => A): Par[A]`, which takes an unevaluated `A` and gives a parallel computation of it, and `get(a: Par[A]): A`, which extracts the result. `sum` becomes `val l = unit(sum(left)); val r = unit(sum(right)); get(l) + get(r)`.

That version is then rejected, and the argument is the point of the section. If `unit` starts work immediately and `get` waits for it, `get(l) + get(r)` waits out the first half before the second is allowed to proceed — sequential again. And `unit` has to *do* something observable before `get` is ever called, so it carries a side effect and the substitution model breaks. The conclusion is a constraint on the API — **do not call `get`** — rather than a cleverer `unit`.

### §7.1.2 Combining parallel computations
If `get` may not be called in the middle of a computation, combining two `Par`s must itself return a `Par`. That function is `map2`:

`def map2[A, B, C](a: Par[A], b: Par[B])(f: (A, B) => C): Par[C]`

It is all `sum` needs: the recursion returns `Par[Int]` at every level and every internal node is one `map2`.

```scala
def sum(as: IndexedSeq[Int]): Par[Int] =
  if as.size <= 1 then unit(as.headOption.getOrElse(0))
  else
    val (l, r) = as.splitAt(as.size / 2)
    map2(fork(sum(l)), fork(sum(r)))(_ + _)

println(run(es)(sum((1 to 8).toIndexedSeq)).get)
println(run(es)(sum(IndexedSeq())).get)
```

```text
36
0
```

`1+2+…+8 = 36` falls out of a tree of `map2` nodes and the empty sequence folds to the `unit(0)` base case (the `fork` calls are the §7.1.3 refinement, shown here already so the example really runs in parallel).

The chapter then asks whether `map2` should be **strict**. Strict, building `sum(1 to 8)` walks the whole tree eagerly and the `unit` leaves get no parallelism — which is right, since adding two numbers is not worth a thread. Lazy in both arguments, every leaf spawns work, including the trivial ones. Neither default is satisfactory, and that pushes the design to §7.1.3.

```mermaid
flowchart TD
    R["root — map2(fork(L), fork(R)) = 36"]
    R --> L["L — map2(fork(LL), fork(LR)) = 10"]
    R --> Rn["R — map2(fork(RL), fork(RR)) = 26"]
    L --> LL["LL — map2(unit(1), unit(2)) = 3"]
    L --> LR["LR — map2(unit(3), unit(4)) = 7"]
    Rn --> RL["RL — map2(unit(5), unit(6)) = 11"]
    Rn --> RR["RR — map2(unit(7), unit(8)) = 15"]
    Legend["legend — nothing in this tree runs until run(es) is applied to the root"]
```
*Figure 1: the fork-join tree for the parallel sum of `IndexedSeq(1 to 8)` — strict `unit` leaves, one `map2` per internal node. Adapted from Functional Programming in Scala, 2nd ed., ch. 7, §7.1.2, https://www.manning.com/books/functional-programming-in-scala-second-edition; node values are the ones the Lab prints.*

### §7.1.3 Explicit forking
The fix is to make forking its own decision in the API:

`def fork[A](a: => Par[A]): Par[A]`

`fork` takes a `Par` by name and returns one that should be run in a separate logical thread. Three things fall out. `map2` can stay **strict**, because the caller now marks the parallel boundary by hand. `unit` can stay strict too, since it no longer has to start anything. And the lazy variant stops being primitive: `def lazyUnit[A](a: => A): Par[A] = fork(unit(a))` — the first sign that `fork` is the more fundamental function.

When does `fork` do its work? Either it starts a thread immediately, which means every `Par`-producing function has to be handed the thread pool or reach for a global one, or it defers until the result is demanded, leaving `fork` a plain pure function and the pool needed only at the edge. The chapter takes the second, and renames the extractor from `get` to `run` — the only function allowed to know about threads at all.

```scala
val described = lazyUnit { println("  [body ran]"); 41 + 1 }
println("Par built; nothing above printed, so nothing ran")
println(s"run #1 -> ${run(es)(described).get}")
println(s"run #2 -> ${run(es)(described).get}")
```

```text
Par built; nothing above printed, so nothing ran
  [body ran]
run #1 -> 42
  [body ran]
run #2 -> 42
```

Constructing the `Par` printed nothing, so nothing ran; each `run` executes it afresh, which is why the trace appears twice. The value is a recipe and `run` is the only cook.

### §7.2 Picking a representation
Only now, with `unit`, `map2`, `fork`, `lazyUnit` and `run` written down, does the chapter choose what a `Par[A]` is. `run` needs a thread pool, and in Java that is `java.util.concurrent.ExecutorService`:

> "An `Executor` that provides methods to manage termination and methods that can produce a `Future` for tracking progress of one or more asynchronous tasks."
> — Oracle, *Interface ExecutorService (Java SE 8 API)*, accessed 2026-12-10, https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ExecutorService.html

Its `submit` is exactly the primitive `fork` needs:

> "Submits a value-returning task for execution and returns a Future representing the pending results of the task."
> — Oracle, *Interface ExecutorService (Java SE 8 API)*, accessed 2026-12-10, https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ExecutorService.html

So `run` would be `def run[A](es: ExecutorService)(a: Par[A]): A`. But if `run` takes the pool as an argument, a `Par[A]` is precisely something that produces a result when given a pool — a function:

`type Par[A] = ExecutorService => Future[A]`

`run` is then just `a(es)`. Returning `Future[A]` rather than `A` is deliberate: the caller decides when to block on `get` and keeps the ability to cancel. `unit(a)` returns a hand-written `UnitFuture` that is always done, ignores cancellation and uses no thread; `fork(p)` is `es => es.submit(new Callable[A] { def call = p(es).get })`.

```scala
println(run(es)(unit(7)).getClass.getSimpleName)
println(run(es)(lazyUnit(7)).getClass.getSimpleName)
println(run(es)(map2(unit(3), unit(4))(_ * _)).get)
```

```text
UnitFuture
FutureTask
12
```

`unit` hands back the hand-written `UnitFuture` with no pool involvement; `lazyUnit` goes through `submit` and comes back as the JDK's `FutureTask`. Explicit forking, visible in the class name.

```mermaid
flowchart TD
    P["a value of type Par[A] — the function ExecutorService => Future[A]"]
    P --> RUN["run(es)(p) — apply the function to a pool"]
    RUN --> U["unit branch — UnitFuture, already complete, no thread"]
    RUN --> F["fork branch — es.submit(Callable) returns FutureTask"]
    U --> G["Future[A] — the caller chooses when to call get"]
    F --> G
    G --> B["get blocks the calling thread until the result is there"]
```
*Figure 2: only the `fork` branch touches the pool. Source: FP in Scala, 2nd ed., ch. 7, §7.2, with method names from https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ExecutorService.html*

### §7.3 Refining the API
Most of this section is exercises. The `map2` above evaluates `f` in the calling thread and does not honour the contract of `Future.get(timeout, unit)`, because it waits on each side separately; Exercise 7.3 fixes that with a custom `Future` that measures the first wait and gives the remainder to the second. Exercise 7.4 is `def asyncF[A, B](f: A => B): A => Par[B]`, one line — `a => lazyUnit(f(a))`. Exercise 7.5 is `def sequence[A](ps: List[Par[A]]): Par[List[A]]`, a `foldRight` over `map2` in which no part mentions threads. Together they give `parMap`, wrapped in one `fork` so it does not block its caller:

```scala
val toLength: String => Par[Int] = asyncF((s: String) => s.length)
val ps = List("alpha", "beta", "gamma").map(toLength)
println(run(es)(sequence(ps)).get)
println(run(es)(parMap(List(1, 2, 3))(_ * 10)).get)
```

```text
List(5, 4, 5)
List(10, 20, 30)
```

`sequence` turns three independent `Par[Int]`s into one `Par[List[Int]]` in input order, and `parMap` is `fork(sequence(as.map(asyncF(f))))`. Exercise 7.6, `parFilter`, is the same trick plus a flatten. The section closes on `map2` having to pick an order in which to wait on its two sides; the chapter's companion wiki puts the design point this way:

> "it is explicit about where tasks are forked, but not when tasks are joined"
> — fpinscala contributors, *Chapter 7: Purely functional parallelism (wiki)*, accessed 2026-12-10, https://github.com/fpinscala/fpinscala/wiki/Chapter-7:-Purely-functional-parallelism

### Beyond the book: a description versus a running computation
A `scala.concurrent.Future` is submitted to its `ExecutionContext` at construction: the body is already running and the value is memoised.

```scala
val f = scala.concurrent.Future { println("  [Future body ran]"); 41 + 1 }
Thread.sleep(200)
println("the body above printed before anyone asked for the value")
```

```text
  [Future body ran]
the body above printed before anyone asked for the value
```

Nobody asked for the value, yet the body ran, so `Future { … }` is not referentially transparent — substituting the expression for the name changes when and how often the effect happens. `Par` keeps the two apart: building one is pure, so it can be stored, duplicated and combined by substitution, and `run(es)(p)` is the single impure call that turns the description into threads. The same description on a different pool gives different parallelism, which is what the Lab measures.

## Lab
The question: does the API derived above really run work in parallel, and what decides how much parallelism you get — the description, or the `ExecutorService` you hand to `run`?

### Step 1 — build the library in the chapter's order, then exercise it
Everything is standard library plus `java.util.concurrent`. Save it and run `scala Lab.scala` (or `python3 dojo/engine/run_lab.py 2026-12-10-1`). The program traces each `map2` node with the thread that combined it, then does Exercises 7.4 and 7.5, then runs one unchanged description on five different executors.

```scala
// file: Lab.scala
// FP in Scala ch. 7: build Par from the use case up, then Exercise 7.4 (asyncF) and 7.5 (sequence).

import java.util.concurrent.{Callable, ExecutorService, Executors, Future, TimeUnit}

type Par[A] = ExecutorService => Future[A]

case class UnitFuture[A](get: A) extends Future[A]:
  def isDone = true
  def get(timeout: Long, units: TimeUnit) = get
  def isCancelled = false
  def cancel(mayInterruptIfRunning: Boolean): Boolean = false

def unit[A](a: A): Par[A] = _ => UnitFuture(a)

def fork[A](p: => Par[A]): Par[A] =
  es => es.submit(new Callable[A] { def call = p(es).get })

def lazyUnit[A](a: => A): Par[A] = fork(unit(a))

def map2[A, B, C](pa: Par[A], pb: Par[B])(f: (A, B) => C): Par[C] =
  es =>
    val fa = pa(es)
    val fb = pb(es)
    UnitFuture(f(fa.get, fb.get))

def map[A, B](pa: Par[A])(f: A => B): Par[B] = map2(pa, unit(()))((a, _) => f(a))

def run[A](es: ExecutorService)(p: Par[A]): Future[A] = p(es)

// Exercise 7.4
def asyncF[A, B](f: A => B): A => Par[B] = a => lazyUnit(f(a))

// Exercise 7.5
def sequence[A](ps: List[Par[A]]): Par[List[A]] =
  ps.foldRight(unit(List.empty[A]))((p, acc) => map2(p, acc)(_ :: _))

def parMap[A, B](as: List[A])(f: A => B): Par[List[B]] =
  fork {
    val fbs: List[Par[B]] = as.map(asyncF(f))
    sequence(fbs)
  }

def shortName(t: Thread): String = t.getName.replace("pool-", "p").replace("thread-", "t")

@main def lab(): Unit =
  val cached = Executors.newCachedThreadPool()

  println("=== Step 2: the fork-join sum of IndexedSeq(1 to 8), traced node by node ===")
  def sum(as: IndexedSeq[Int], path: String): Par[Int] =
    if as.size <= 1 then unit(as.headOption.getOrElse(0))
    else
      val (l, r) = as.splitAt(as.size / 2)
      map2(fork(sum(l, path + "L")), fork(sum(r, path + "R"))) { (a, b) =>
        println(f"  node $path%-4s ($a%2d + $b%2d = ${a + b}%2d) combined on ${shortName(Thread.currentThread)}%-6s")
        a + b
      }
  val description = sum((1 to 8).toIndexedSeq, "root")
  println("  description built: 0 nodes have run, 0 threads used")
  val total = run(cached)(description).get
  println(s"  run(es)(description).get = $total")

  println()
  println("=== Step 3: Exercise 7.4 asyncF + Exercise 7.5 sequence => parMap, on a cached pool ===")
  val t0 = System.nanoTime()
  def ms = (System.nanoTime() - t0) / 1000000
  def slowSquare(n: Int): Int =
    val begin = ms
    Thread.sleep(200)
    println(f"  f($n%2d) ran on ${shortName(Thread.currentThread)}%-6s start=+$begin%4d ms end=+$ms%4d ms -> ${n * n}%3d")
    n * n
  val eight = (1 to 8).toList
  val parSquares = parMap(eight)(slowSquare)
  println(f"  parMap description built at +$ms%4d ms: nothing has run yet")
  val squares = run(cached)(parSquares).get
  println(f"  result at +$ms%4d ms: $squares")

  println()
  println("=== Step 4: 16 tasks of 200 ms each, one description, five executors ===")
  val sixteen = (1 to 16).toList
  def quiet(n: Int): Int = { Thread.sleep(200); n * n }
  def wall(body: => Any): Long =
    val s = System.nanoTime()
    body
    (System.nanoTime() - s) / 1000000
  def report(label: String, t: Long, note: String): Unit =
    println(f"  $label%-32s $t%5d ms   $note")
  val seq16 = wall(sixteen.map(quiet))
  report("sequential List.map", seq16, "workers=1, no pool at all")
  val byExecutor = scala.collection.mutable.ArrayBuffer[(String, Long)](("sequential map", seq16))
  for size <- List(2, 4, 8) do
    val es = Executors.newFixedThreadPool(size)
    val t = wall(run(es)(parMap(sixteen)(quiet)).get)
    es.shutdown()
    report(s"parMap on newFixedThreadPool($size)", t, s"workers=${size - 1}, 1 thread holds the outer fork")
    byExecutor += ((s"fixed($size)", t))
  val tc = wall(run(cached)(parMap(sixteen)(quiet)).get)
  report("parMap on newCachedThreadPool()", tc, "workers=16, 1 thread holds the outer fork")
  byExecutor += (("cached", tc))

  println()
  println("=== Step 5: how wall-clock time grows with n (200 ms per element) ===")
  println("     n   sequential   parMap(cached)")
  val scaling = List(1, 2, 4, 8, 16).map { n =>
    val xs = (1 to n).toList
    val s = wall(xs.map(quiet))
    val p = wall(run(cached)(parMap(xs)(quiet)).get)
    println(f"  $n%4d   $s%8d ms   $p%10d ms")
    (n, s, p)
  }

  println()
  println("=== Step 6: a Par is a description; scala.concurrent.Future is already running ===")
  val described = lazyUnit { println("    [Par body ran]"); 41 + 1 }
  println("  Par built; no output above it, so no body has run")
  println(s"  run #1 -> ${run(cached)(described).get}")
  println(s"  run #2 -> ${run(cached)(described).get}")
  import scala.concurrent.ExecutionContext.Implicits.global
  val started = scala.concurrent.Future { println("    [Future body ran]"); 41 + 1 }
  Thread.sleep(300)
  println("  Future built; its body printed on its own, before anyone asked for the value")
  println(s"  await -> ${scala.concurrent.Await.result(started, scala.concurrent.duration.Duration(2, "s"))}")

  cached.shutdown()
  println()
  println(s"CSV step4: ${byExecutor.map((k, v) => s"$k=$v").mkString(",")}")
  println(s"CSV step5: ${scaling.map((n, s, p) => s"$n:$s/$p").mkString(",")}")
```

### Step 2 — the traced fork-join sum

```text
=== Step 2: the fork-join sum of IndexedSeq(1 to 8), traced node by node ===
  description built: 0 nodes have run, 0 threads used
  node rootLL ( 1 +  2 =  3) combined on p1-t4 
  node rootLR ( 3 +  4 =  7) combined on p1-t7 
  node rootRR ( 7 +  8 = 15) combined on p1-t5 
  node rootRL ( 5 +  6 = 11) combined on p1-t3 
  node rootL ( 3 +  7 = 10) combined on p1-t1 
  node rootR (11 + 15 = 26) combined on p1-t2 
  node root (10 + 26 = 36) combined on main  
  run(es)(description).get = 36
```

**Verdict:** the seven `map2` nodes of Figure 1 are combined on seven different threads and the root on `main`; the eight leaves never appear because `unit` is strict and uses no thread.

### Step 3 — Exercise 7.4 and 7.5 at work

```text
=== Step 3: Exercise 7.4 asyncF + Exercise 7.5 sequence => parMap, on a cached pool ===
  parMap description built at +   0 ms: nothing has run yet
  f( 4) ran on p1-t3  start=+   1 ms end=+ 202 ms ->  16
  f( 7) ran on p1-t11 start=+   1 ms end=+ 202 ms ->  49
  f( 8) ran on p1-t6  start=+   2 ms end=+ 202 ms ->  64
  f( 6) ran on p1-t12 start=+   1 ms end=+ 202 ms ->  36
  f( 5) ran on p1-t7  start=+   1 ms end=+ 203 ms ->  25
  f( 1) ran on p1-t2  start=+   1 ms end=+ 203 ms ->   1
  f( 3) ran on p1-t5  start=+   1 ms end=+ 203 ms ->   9
  f( 2) ran on p1-t1  start=+   1 ms end=+ 202 ms ->   4
  result at + 204 ms: List(1, 4, 9, 16, 25, 36, 49, 64)
```

**Verdict:** eight 200 ms calls all start within 2 ms of each other, on eight distinct pool threads, and the whole `parMap` returns at +204 ms, so `asyncF` + `sequence` really do fan out.

### Step 4 — one description, five executors

```text
=== Step 4: 16 tasks of 200 ms each, one description, five executors ===
  sequential List.map               3203 ms   workers=1, no pool at all
  parMap on newFixedThreadPool(2)   3206 ms   workers=1, 1 thread holds the outer fork
  parMap on newFixedThreadPool(4)   1204 ms   workers=3, 1 thread holds the outer fork
  parMap on newFixedThreadPool(8)    602 ms   workers=7, 1 thread holds the outer fork
  parMap on newCachedThreadPool()    201 ms   workers=16, 1 thread holds the outer fork
```

**Verdict:** the description never changed; only the `ExecutorService` did, and the wall-clock time moved by a factor of about 16 — 3206 ms on a pool of two, 201 ms on a cached pool.

![Wall-clock time for the same parMap description under five executors](assets/2026-12-10-1-chart-1.png)

*Figure 3: the same `parMap(1 to 16)(200 ms of work)` description under five executors — parallelism is a property of the pool you pass to `run`, not of the `Par`. Generated from the Step 4 lab output, `python3 dojo/engine/run_lab.py 2026-12-10-1`.*

### Step 5 — how the cost grows with n

```text
=== Step 5: how wall-clock time grows with n (200 ms per element) ===
     n   sequential   parMap(cached)
     1        200 ms          200 ms
     2        400 ms          200 ms
     4        800 ms          200 ms
     8       1601 ms          200 ms
    16       3203 ms          200 ms
```

**Verdict:** sequential time is linear in `n` while `parMap` on a cached pool stays flat at one task's latency, because the pool creates as many threads as there are tasks.

![Sequential map grows linearly while parMap on a cached pool stays flat](assets/2026-12-10-1-chart-2.png)

*Figure 4: wall-clock time against the number of 200 ms elements, sequential `List.map` versus `parMap` on `newCachedThreadPool()`. Generated from the Step 5 lab output, `python3 dojo/engine/run_lab.py 2026-12-10-1`.*

### Step 6 — description versus running computation

```text
=== Step 6: a Par is a description; scala.concurrent.Future is already running ===
  Par built; no output above it, so no body has run
    [Par body ran]
  run #1 -> 42
    [Par body ran]
  run #2 -> 42
    [Future body ran]
  Future built; its body printed on its own, before anyone asked for the value
  await -> 42
```

**Verdict:** the `Par` body ran twice, once per `run`, and only when asked; the `Future` body ran once, immediately, with nobody asking.

### Reading the output

The numbers below are one real run of this program in a 16-core container. Wall-clock figures move by a few milliseconds between runs and the thread names in Steps 2 and 3 differ every time, so expect your own run to land near these values rather than on them; the shape — which pool is fast, which is not — is what repeats.

Step 4, the five executors, lowest is best:

| executor | wall clock | threads doing the 16 tasks | tasks per thread |
|---|---|---|---|
| sequential `List.map` | 3203 ms | 1 | 16 |
| `newFixedThreadPool(2)` | 3206 ms | 1 | 16 |
| `newFixedThreadPool(4)` | 1204 ms | 3 | 6 |
| `newFixedThreadPool(8)` | 602 ms | 7 | 3 |
| `newCachedThreadPool()` | 201 ms | 16 | 1 |

The arithmetic for `newFixedThreadPool(4)`: `parMap` is `fork(sequence(...))`, so one pool thread is occupied for the whole run holding the outer `fork` and blocking in `get`. That leaves `4 − 1 = 3` threads for the 16 element tasks, so the tasks run in `ceil(16 / 3) = 6` waves of 200 ms, predicting `6 × 200 = 1200 ms` — and the measured value is 1204 ms. The same arithmetic for a pool of 8: `8 − 1 = 7` workers, `ceil(16 / 7) = 3` waves, `3 × 200 = 600 ms` predicted against 602 ms measured. A pool of 2 leaves one worker, `16 × 200 = 3200 ms`, indistinguishable from doing it sequentially.

**Verdict:** the model "`size − 1` workers, `ceil(16 / workers)` waves of 200 ms" predicts every fixed-pool row to within a few milliseconds, which is strong evidence that the thread held by the outer `fork` is real and costs you one worker.

Step 5, growth with `n`:

| n | sequential | parMap(cached) | speed-up |
|---|---|---|---|
| 1 | 200 ms | 200 ms | 1.0x |
| 2 | 400 ms | 200 ms | 2.0x |
| 4 | 800 ms | 200 ms | 4.0x |
| 8 | 1601 ms | 200 ms | 8.0x |
| 16 | 3203 ms | 200 ms | 16.0x |

**Verdict:** at `n = 16` the same description is 16.0× faster purely because the cached pool can create 16 threads; at `n = 1` the two are identical, so `fork` is not free but it is cheap compared with 200 ms of work.

Cause → consequence:

1. **Cause:** `fork` is implemented as `es.submit(...)`, and the submitted `Callable` calls `p(es).get`, which *blocks* the pool thread it is running on until its children finish.
2. **Mechanism:** `parMap` wraps `sequence` in one outer `fork`, so on a fixed pool one thread sits blocked for the entire run and only `size − 1` threads are left to execute elements.
3. **Consequence:** measured time follows `ceil(16 / (size − 1)) × 200 ms`; a cached pool, which creates a thread per task, collapses it to one task's latency, while a pool of 2 performs exactly like sequential code.
4. **In practice:** a `Par` that looks parallel can be entirely serial — or, at pool size 1, can deadlock outright, which is the next rung's subject. When you hand an Akka dispatcher or a `ThreadPoolExecutor` to code that blocks inside its tasks, count the threads the blocking consumes, not the tasks you submitted.

## Self-check
1. Why does the chapter reject the first `sum` written with `unit` and `get`, even though it returns the right answer? <details><summary>Answer</summary>Because `get` forces the result where it is called. With `get(l) + get(r)` the first half is waited for before the second is even allowed to proceed, so the computation is sequential again; and for that to be false, `unit` would have to start work as a side effect, which breaks referential transparency — substituting `unit(sum(l))` for `l` would change the program's behaviour. The fix is a constraint on the API, "do not call `get` in the middle of a computation", which forces `map2` into existence (FP in Scala, 2nd ed., ch. 7, §7.1.1).</details>
2. `unit` is strict and `lazyUnit` is derived from `fork`. Why is that the right way round rather than making `unit` lazy? <details><summary>Answer</summary>Because `unit` with a strict argument needs no thread and no thread pool: it just wraps a value in an already-completed `UnitFuture`. Making it lazy would mean every `unit` has to decide whether to fork, which is the decision the API wants the *caller* to make explicitly. With explicit `fork`, `map2` can stay strict, the leaves of a fork-join tree cost nothing, and `lazyUnit[A](a: => A) = fork(unit(a))` is a one-line derived combinator — evidence that `fork` is the primitive (FP in Scala, 2nd ed., ch. 7, §7.1.3).</details>
3. You have a `Par[List[Int]]` built with `parMap` over 16 elements, each taking 200 ms. You run it on `Executors.newFixedThreadPool(2)` and it takes about 3.2 seconds, the same as a sequential `map`. What happened, and what would you change? <details><summary>Answer</summary>`parMap` is `fork(sequence(...))`, so one of the two pool threads is permanently occupied by the outer `fork`, blocking in `Future.get` until every element is done. Only one thread is left to run the 16 element tasks, giving `16 × 200 = 3200 ms`. Either give the pool more threads than the blocking depth of the description (a cached pool runs it in about 200 ms, as Step 4 of the Lab shows), or stop blocking inside tasks. Shrinking the pool to one thread does not make it slower — it deadlocks, which is where the next rung starts.</details>

## Sources
- [Functional Programming in Scala, 2nd ed. (Chiusano, Bjarnason, Pilquist)](https://www.manning.com/books/functional-programming-in-scala-second-edition) — Manning; ch. 7 "Purely functional parallelism", §7.1 "Choosing data types and functions" (§7.1.1–7.1.3), §7.2 "Picking a representation", §7.3 "Refining the API": the divide-and-conquer sum, the `unit`/`get` dead end, `map2`, explicit `fork`, the `ExecutorService => Future[A]` representation and Exercises 7.3–7.6, restated above (the reader's own copy; accessed 2026-12-10).
- [fpinscala companion repository](https://github.com/fpinscala/fpinscala) — Chiusano, Bjarnason, Pilquist and contributors; the official companion code for the book, whose parallelism chapter holds `Par.scala` with the same `unit`/`fork`/`map2`/`sequence` shapes used in the Lab (accessed 2026-12-10).
- [Chapter 7: Purely functional parallelism — fpinscala wiki](https://github.com/fpinscala/fpinscala/wiki/Chapter-7:-Purely-functional-parallelism) — fpinscala contributors; the chapter notes quoted in §7.3 on the library being explicit about where tasks are forked but not when they are joined (accessed 2026-12-10).
- [Interface ExecutorService (Java SE 8 API)](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ExecutorService.html) — Oracle; the two verbatim quotes in §7.2, on what an `ExecutorService` is and on `submit` returning a `Future` for a pending result — the primitive the chosen representation is built on. This is the page this run could fetch; the front matter links Oracle's Java SE 21 page for the same interface (accessed 2026-12-10).
- [Interface ExecutorService (Java SE 21 API)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html) — Oracle; the current-JDK reference for `submit` and `invokeAll`, listed for the reader to check against the JDK he actually runs (accessed 2026-12-10).
- Related in your knowledge base: `02-functional-programming/Purely-Functional-Concurrency.md`, §4 "Functional Parallelism à la FP-in-Scala", which this lesson is filed next to.

## Next on this track
Next on Functional Programming in Scala (red book): **The algebra of an API: laws, the fork deadlock and general combinators** (rung 11 of 26, Intermediate).
