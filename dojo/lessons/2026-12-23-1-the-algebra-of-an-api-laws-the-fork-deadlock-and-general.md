---
id: 2026-12-23-1
date: 2026-12-23
day: 62
slot: core
track: fp-scala
domain: fp-scala
rung: fp-scala-11
level: I
title: 'The algebra of an API: laws, the fork deadlock and general combinators'
est_min: 30
files_to: 02-functional-programming
status: sent
sent_at: 2026-12-23T06:53:47Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Functional Programming in Scala, 2nd ed. (Chiusano, Bjarnason, Pilquist)
  url: https://www.manning.com/books/functional-programming-in-scala-second-edition
- title: fpinscala companion repository
  url: https://github.com/fpinscala/fpinscala
---
# The algebra of an API: laws, the fork deadlock and general combinators

> Functional Programming in Scala (red book) · Intermediate · ~30 min · rung 11 of 26 · needs: Purely functional parallelism: designing the Par data type (fp-scala-10)

## Why this matters
You design APIs for a living, and the usual check on a design is that it compiles and the examples run. This chapter does something sharper: it writes the equations the API must satisfy, then tests them — and one equation, `fork(x) == x`, turns out to be false for the obvious implementation on *every* fixed-size thread pool, in a way no example-based test would have caught. The same move — specify with laws, then hunt for an implementation that keeps them — is what you are doing whenever you size a dispatcher, wrap a call in a retry, or let a library decide where your code runs.

## The idea

> Chapter map: Functional Programming in Scala, 2nd ed., ch. 7 — §7.3 The algebra of an API (§7.3.1 The law of mapping, §7.3.2 The law of forking, §7.3.3 Breaking the law: a subtle bug, §7.3.4 A fully non-blocking Par implementation using actors), §7.4 Refining combinators to their most general form, §7.5 Conclusion. In the first edition the same material is numbered §7.4 and §7.5.

The previous rung ended with a representation: a parallel computation is a *description* — a function from an executor to a future result.

```scala
type Par[A] = ExecutorService => java.util.concurrent.Future[A]
```

`unit(a)` lifts a value, `fork(p)` marks `p` for evaluation on another thread, `map2(pa, pb)(f)` combines two results, `run(es)(p)` is the only call that starts anything. So far that is a pile of signatures. §7.3 asks what *equations* must hold between them whatever the implementation: an API is an algebra — operations plus laws — and the laws are the specification.

### §7.3.1 The law of mapping

Start with something that looks too small to matter: mapping the identity function changes nothing.

```
map(y)(id) == y
```

The book reaches it by generalising a concrete expectation, `map(unit(1))(_ + 1) == unit(2)`, until the arbitrary parts fall away. Once it holds, a second law comes free: two maps fuse into one.

```
map(map(y)(g))(f) == map(y)(f compose g)
```

The book calls this **map fusion** and asks you to prove it (Exercise 7.7). It follows from parametricity: `map` is polymorphic in `A` and `B`, so it cannot inspect the values, only apply the function it was handed. A theorem that follows from a type alone is a **free theorem**, the term the book takes from Philip Wadler's "Theorems for free!" (FP in Scala, 2nd ed., §7.3.1).

```scala
// fragment from Lab.scala, part 1
val y = fork(unit(42))
println(s"1 map(y)(id) == y                        : ${run(es)(map(y)(identity)) == run(es)(y)}")
val g: Int => Int = _ + 1
val f: Int => Int = _ * 10
val left = run(es)(map(map(y)(g))(f))
val right = run(es)(map(y)(f compose g))
println(s"1 map(map(y)(g))(f)  with g=+1, f=*10    : $left")
println(s"1 map(y)(f compose g)                    : $right")
println(s"1 map fusion holds                       : ${left == right}")
```

```text
1 map(y)(id) == y                        : true
1 map(map(y)(g))(f)  with g=+1, f=*10    : 430
1 map(y)(f compose g)                    : 430
1 map fusion holds                       : true
```

Both sides give 430 — `(42 + 1) * 10` — but the left spawned two mapping steps and the right one. That is what fusion buys: a *rewrite rule*, permission to delete work without changing meaning.

### §7.3.2 The law of forking

The second law is just as innocent-looking.

```
fork(x) == x
```

Forking changes *where* a computation runs, never *what* it means: `fork(x)` may finish later, on another thread, but it computes the same value with the same termination behaviour as `x`. If that fails, `fork` is not a scheduling hint but a semantic operation, and adding or removing one stops being a safe refactoring.

### §7.3.3 Breaking the law: a subtle bug

Now test the law against the implementation from §7.2:

```scala
def fork[A](a: => Par[A]): Par[A] =
  es => es.submit(new Callable[A] { def call: A = a(es).get })
```

The submitted task calls `a(es)`, which may submit *another* task, then blocks on `.get` — holding a thread while it waits. On a pool of one thread, `fork(fork(unit(1)))` cannot finish: the outer task owns the only thread and waits for the inner task, which sits in the queue waiting for a thread that will never be released.

```mermaid
sequenceDiagram
  participant M as main thread
  participant Q as pool queue
  participant T as the one pool thread
  Note over M,T: blocking fork from 7.2, pool of one thread
  M->>Q: submit outer task
  Q->>T: run outer task
  T->>Q: submit inner task
  T-->>T: block on innerFuture.get
  Note over Q,T: inner task waits in the queue, and the only thread is held by the waiter
  Note over M,T: callback fork from 7.3.4, same pool of one thread
  M->>Q: submit outer task
  Q->>T: run outer task, which submits the inner task and returns the thread
  Q->>T: run inner task, which calls the callback with 1
  T-->>M: latch released, run returns 1
```

*Figure 1: the same nesting on one thread. The blocking fork parks a thread on `Future.get` while the task it waits for is queued; the callback fork never waits inside the pool. Source: FP in Scala, 2nd ed., §7.3.3 and §7.3.4.*

That is Exercise 7.9, and it generalises: nesting `fork` *d* deep needs *d* threads at once, since every level but the innermost is parked on the level below. A pool of *n* threads deadlocks at depth *n* + 1 — **any** fixed-size pool can be made to deadlock.

```scala
// fragment from Lab.scala, part 4
println(s"4 blocking  x = unit(1)                  : ${tryBlocking(1, 0)}")
println(s"4 blocking  fork(x)                      : ${tryBlocking(1, 1)}")
println(s"4 blocking  fork(fork(x))                : ${tryBlocking(1, 2)}")
println(s"4 callback  fork applied 64 times to x   : ${tryNonBlocking(1, 64)}")
```

```text
4 blocking  x = unit(1)                  : ok(1)
4 blocking  fork(x)                      : ok(1)
4 blocking  fork(fork(x))                : DEADLOCK
4 callback  fork applied 64 times to x   : ok(1)
```

`x` and `fork(x)` agree, so the law *looks* satisfied — until you nest once more. The bug is not hypothetical: a pool sized to the core count is the normal production setting.

![Deepest fork nesting that completes, by pool size](assets/2026-12-23-1-chart-1.png)

*Figure 2: deepest nesting that completes, by pool size. The blocking fork tops out at exactly the pool size; the callback version reached depth 64 everywhere. Generated from the lab output (`python3 dojo/engine/run_lab.py 2026-12-23-1`, parts 2 and 3).*

The book is explicit about the choice: document the restriction ("never nest `fork`") and push it onto every caller, or keep the law and change the implementation. Documenting a sharp edge is how libraries accumulate folklore (FP in Scala, 2nd ed., §7.3.3).

### §7.3.4 A fully non-blocking Par implementation using actors

The fix is to stop *asking* for a result and start *being told*: replace `java.util.concurrent.Future` with one that takes a callback, what the book calls a continuation.

```scala
type Fut[A] = (A => Unit) => Unit
type Par[A] = ExecutorService => Fut[A]
def unit[A](a: A): Par[A] = _ => cb => cb(a)
def fork[A](a: => Par[A]): Par[A] = es => cb => eval(es)(a(es)(cb))
```

`eval` submits and returns at once, so no pool thread parks on another pool thread's result. The only blocking left is `run`, which blocks the *calling* thread — your `main`, not a worker — on a `CountDownLatch` the callback releases.

```text
3    1      1  ok(1)
3    1      2  ok(1)
3    1     64  ok(1)
3 deepest nesting that completes         : 64, 64, 64, 64
```

Sixty-four levels of `fork` on one thread, where the blocking version died at two. The law now survives the test that killed the old implementation.

Callbacks have a price and `map2` is where you pay it: its two callbacks fire on two threads, in either order, possibly at the same instant, and it must keep the first result and apply `f` when the second arrives — without a lock and without blocking. The book's answer is a minimal **Actor**: a mailbox that handles one message at a time, on whatever thread submitted it, so the combining logic is single-threaded by construction though its callers are not. The lab uses one `AtomicReference` as a single-slot mailbox.

### §7.4 Refining combinators to their most general form

With the implementation honest again, §7.4 changes mode: instead of inventing combinators from use cases, it generalises one until the signature cannot be simplified further.

Start with `choice(cond: Par[Boolean])(t: Par[A], f: Par[A]): Par[A]` — run a condition in parallel, then pick a branch. Why `Boolean`? Generalise to a list: `choiceN(n: Par[Int])(choices: List[Par[A]])` (Exercise 7.11), and `choice` is `choiceN` over two elements. Why a list? Generalise to a `Map` (Exercise 7.12). Why a container at all — a `List` is a function from index to element, a `Map` from key to value — so pass a function (Exercise 7.13):

```
def chooser[A, B](pa: Par[A])(choices: A => Par[B]): Par[B]
```

That signature already has a name: `flatMap`. The chain `choice → choiceN → choiceMap → chooser` was four special cases of it. And `flatMap` factors once more: `map(pa)(f)` with `f: A => Par[B]` gives a `Par[Par[B]]`, so all that is missing is a flatten (Exercise 7.14):

```
def join[A](ppa: Par[Par[A]]): Par[A]
def flatMap[A, B](pa: Par[A])(f: A => Par[B]): Par[B] = join(map(pa)(f))
def join[A](ppa: Par[Par[A]]): Par[A] = flatMap(ppa)(identity)
```

```mermaid
flowchart TD
  C["choice: a Par of Boolean picks one of two"] --> CN["choiceN, Exercise 7.11: a Par of Int picks one of N"]
  CN --> CM["choiceMap, Exercise 7.12: a Par of K picks from a Map of K to Par"]
  CM --> CH["chooser, Exercise 7.13: a Par of A and a function from A to Par of B"]
  CH --> FM["flatMap: the same signature, the name it already had"]
  FM --> J["join, Exercise 7.14: a Par of Par of A flattened to a Par of A"]
  J -. "flatMap pa f equals join of map pa f, and join ppa equals flatMap ppa identity" .-> FM
```

*Figure 3: each arrow is one generalisation step from §7.4; every box is a special case of the one below it, and the last two are interdefinable. Adapted from FP in Scala, 2nd ed., §7.4, https://github.com/fpinscala/fpinscala.*

```scala
// fragment from Lab.scala, part 5
val k: Int => Par[Int] = n => fork(unit(n * n))
val viaJoin = run(es)(flatMapViaJoin(unit(9))(k))
val direct = run(es)(flatMap(unit(9))(k))
println(s"5 flatMap as join(map(p)(f)) on 9        : $viaJoin")
println(s"5 flatMap written directly on 9          : $direct")
println(s"5 choiceN(unit(2))(10, 20, 30)           : ${run(es)(choiceN(unit(2))(cs))}")
```

```text
5 flatMap as join(map(p)(f)) on 9        : 81
5 flatMap written directly on 9          : 81
5 the two agree                          : true
5 choiceN(unit(2))(10, 20, 30)           : 30
```

`flatMap` built from `join` and `map` returns the same 81 as the hand-written one, and `choiceN` is three lines on top of it.

### §7.5 Conclusion: algebraic design as a method

The closing point is a method, not a result. **Algebraic design** means writing the laws first, choosing a representation that satisfies them, and treating a broken law as an implementation bug rather than a caveat for the user. It paid twice here: the law of forking found a deadlock no test on a cached pool would surface, and the push to the most general signature turned four combinators into `flatMap` plus `join` — the shape the rest of the book reuses.

## Lab

**The question:** does the book's blocking `fork` really deadlock on *every* fixed-size pool, at exactly the depth the counting argument predicts — and does the callback-based `fork` from §7.3.4 survive the same test? Then: can `flatMap` be rebuilt out of `join` and `map` with no change in behaviour (Exercise 7.14)?

One Scala 3 script, standard library only. Save it as `Lab.scala` and run `scala Lab.scala`; it finishes in about nine seconds. Every run that might hang is given a 400 ms deadline and every executor is shut down with `shutdownNow()`, so the script always terminates.

### Step 1 — the two implementations

`Blocking` is the §7.2 representation (`ExecutorService => java.util.concurrent.Future[A]`) with the `fork` that waits. `NonBlocking` is the §7.3.4 representation (`ExecutorService => (A => Unit) => Unit`) with the `fork` that submits and returns. `nest(d)` applies `fork` `d` times to `unit(1)`, so `nest(0)` is `unit(1)` and `nest(2)` is `fork(fork(unit(1)))`.

### Step 2 — Exercise 7.9: sweep pool size against nesting depth

For each pool size in 1, 2, 4, 8 the script increases the depth until a run misses its deadline, printing every attempt.

### Step 3 — the same sweep with the callback fork, out to depth 64

### Step 4 — the law of forking on a one-thread pool

### Step 5 — Exercise 7.14: `join`, `flatMap` through `join`, and `choice`/`choiceN` on top

```scala
// file: Lab.scala
import java.util.concurrent.*
import java.util.concurrent.atomic.AtomicReference

/** Part A - the book's 7.2 representation: a function from an ExecutorService to a Future. */
object Blocking:
  type Par[A] = ExecutorService => Future[A]

  case class UnitFuture[A](get: A) extends Future[A]:
    def get(timeout: Long, units: TimeUnit): A = get
    def isDone: Boolean = true
    def isCancelled: Boolean = false
    def cancel(evenIfRunning: Boolean): Boolean = false

  def unit[A](a: A): Par[A] = _ => UnitFuture(a)

  /** The blocking fork: submit a task that WAITS for the inner computation to finish. */
  def fork[A](a: => Par[A]): Par[A] =
    es => es.submit(new Callable[A] { def call: A = a(es).get })

  def map2[A, B, C](pa: Par[A], pb: Par[B])(f: (A, B) => C): Par[C] =
    es =>
      val fa = pa(es)
      val fb = pb(es)
      UnitFuture(f(fa.get, fb.get))

  def run[A](es: ExecutorService)(p: Par[A]): Future[A] = p(es)

  /** fork applied `depth` times to unit(1); depth 0 is unit(1) itself. */
  def nest(depth: Int): Par[Int] =
    if depth <= 0 then unit(1) else fork(nest(depth - 1))

/** Part B - the 7.3.4 representation: the Future hands its result to a callback. */
object NonBlocking:
  type Fut[A] = (A => Unit) => Unit
  type Par[A] = ExecutorService => Fut[A]

  def unit[A](a: A): Par[A] = _ => cb => cb(a)

  /** Submit and return at once: no pool thread ever waits for another pool thread. */
  def eval(es: ExecutorService)(r: => Unit): Unit =
    es.submit(new Callable[Unit] { def call: Unit = r })
    ()

  def fork[A](a: => Par[A]): Par[A] =
    es => cb => eval(es)(a(es)(cb))

  def map[A, B](p: Par[A])(f: A => B): Par[B] =
    es => cb => p(es)(a => cb(f(a)))

  /** The book serialises the two callbacks with an Actor; one atomic slot is the same idea. */
  def map2[A, B, C](pa: Par[A], pb: Par[B])(f: (A, B) => C): Par[C] =
    es =>
      cb =>
        val slot = new AtomicReference[Any](null)
        pa(es) { a =>
          slot.getAndSet(a) match
            case null => ()
            case b    => cb(f(a, b.asInstanceOf[B]))
        }
        pb(es) { b =>
          slot.getAndSet(b) match
            case null => ()
            case a    => cb(f(a.asInstanceOf[A], b))
        }

  def flatMap[A, B](p: Par[A])(f: A => Par[B]): Par[B] =
    es => cb => p(es)(a => f(a)(es)(cb))

  /** Exercise 7.14: join. */
  def join[A](ppa: Par[Par[A]]): Par[A] =
    es => cb => ppa(es)(pa => eval(es)(pa(es)(cb)))

  def joinViaFlatMap[A](ppa: Par[Par[A]]): Par[A] = flatMap(ppa)(pa => pa)

  /** Exercise 7.14: flatMap through join and map. */
  def flatMapViaJoin[A, B](p: Par[A])(f: A => Par[B]): Par[B] = join(map(p)(f))

  /** Exercise 7.11 / 7.13: the specific combinators fall out of the general one. */
  def choice[A](cond: Par[Boolean])(t: Par[A], f: Par[A]): Par[A] =
    flatMapViaJoin(cond)(b => if b then t else f)

  def choiceN[A](n: Par[Int])(choices: List[Par[A]]): Par[A] =
    flatMapViaJoin(n)(i => choices(i))

  def nest(depth: Int): Par[Int] =
    if depth <= 0 then unit(1) else fork(nest(depth - 1))

  /** run blocks the CALLING thread - never a pool thread - until the callback fires. */
  def run[A](es: ExecutorService)(p: Par[A]): A =
    val ref = new AtomicReference[A]()
    val latch = new CountDownLatch(1)
    p(es) { a => ref.set(a); latch.countDown() }
    latch.await()
    ref.get

  /** Same with a deadline, so a wedged computation cannot hang the script. */
  def runFor[A](es: ExecutorService)(p: Par[A], ms: Long): Option[A] =
    val ref = new AtomicReference[A]()
    val latch = new CountDownLatch(1)
    p(es) { a => ref.set(a); latch.countDown() }
    if latch.await(ms, TimeUnit.MILLISECONDS) then Some(ref.get) else None

/** How long we wait before calling a run deadlocked. */
val TIMEOUT_MS = 400L

/** `depth` levels of the BLOCKING fork on a pool of `poolSize`: does it finish in time? */
def tryBlocking(poolSize: Int, depth: Int): String =
  val es = Executors.newFixedThreadPool(poolSize)
  try
    val f = Blocking.run(es)(Blocking.nest(depth))
    s"ok(${f.get(TIMEOUT_MS, TimeUnit.MILLISECONDS)})"
  catch case _: TimeoutException => "DEADLOCK"
  finally es.shutdownNow()

/** The same nesting with the CALLBACK fork. */
def tryNonBlocking(poolSize: Int, depth: Int): String =
  val es = Executors.newFixedThreadPool(poolSize)
  try
    NonBlocking.runFor(es)(NonBlocking.nest(depth), TIMEOUT_MS) match
      case Some(v) => s"ok($v)"
      case None    => "DEADLOCK"
  finally es.shutdownNow()

@main def lab(): Unit =
  import NonBlocking.{unit, fork, map, map2, run, join, joinViaFlatMap, flatMapViaJoin, flatMap,
                      choice, choiceN, Par}
  val es = Executors.newFixedThreadPool(4)

  println("== 1: the law of mapping, section 7.3.1 ==")
  val y = fork(unit(42))
  println(s"1 map(y)(id) == y                        : ${run(es)(map(y)(identity)) == run(es)(y)}")
  val g: Int => Int = _ + 1
  val f: Int => Int = _ * 10
  val left = run(es)(map(map(y)(g))(f))
  val right = run(es)(map(y)(f compose g))
  println(s"1 map(map(y)(g))(f)  with g=+1, f=*10    : $left")
  println(s"1 map(y)(f compose g)                    : $right")
  println(s"1 map fusion holds                       : ${left == right}")

  println()
  println("== 2: Exercise 7.9 - the blocking fork on a fixed-size pool ==")
  println("2 pool  depth  outcome")
  val pools = List(1, 2, 4, 8)
  val blockingLimit = for p <- pools yield
    var d = 1
    var deepest = 0
    var wedged = false
    while !wedged && d <= 12 do
      val r = tryBlocking(p, d)
      println(f"2 $p%4d $d%6d  $r")
      if r == "DEADLOCK" then wedged = true else { deepest = d; d += 1 }
    deepest
  println(s"2 pool sizes                             : ${pools.mkString(", ")}")
  println(s"2 deepest nesting that completes         : ${blockingLimit.mkString(", ")}")

  println()
  println("== 3: section 7.3.4 - the same nesting with the callback fork ==")
  println("3 pool  depth  outcome")
  val depths = List(1, 2, 4, 8, 16, 32, 64)
  val nbLimit = for p <- pools yield
    var deepest = 0
    for d <- depths do
      val r = tryNonBlocking(p, d)
      println(f"3 $p%4d $d%6d  $r")
      if r != "DEADLOCK" then deepest = math.max(deepest, d)
    deepest
  println(s"3 pool sizes                             : ${pools.mkString(", ")}")
  println(s"3 deepest nesting that completes         : ${nbLimit.mkString(", ")}")

  println()
  println("== 4: the law of forking, section 7.3.2, on a pool of one thread ==")
  println(s"4 blocking  x = unit(1)                  : ${tryBlocking(1, 0)}")
  println(s"4 blocking  fork(x)                      : ${tryBlocking(1, 1)}")
  println(s"4 blocking  fork(fork(x))                : ${tryBlocking(1, 2)}")
  println(s"4 callback  fork applied 64 times to x   : ${tryNonBlocking(1, 64)}")

  println()
  println("== 5: Exercise 7.14 - join, and flatMap through join, section 7.4 ==")
  val ppa: Par[Par[Int]] = unit(fork(unit(7)))
  println(s"5 join(unit(fork(unit(7))))              : ${run(es)(join(ppa))}")
  println(s"5 joinViaFlatMap on the same value       : ${run(es)(joinViaFlatMap(ppa))}")
  val k: Int => Par[Int] = n => fork(unit(n * n))
  val viaJoin = run(es)(flatMapViaJoin(unit(9))(k))
  val direct = run(es)(flatMap(unit(9))(k))
  println(s"5 flatMap as join(map(p)(f)) on 9        : $viaJoin")
  println(s"5 flatMap written directly on 9          : $direct")
  println(s"5 the two agree                          : ${viaJoin == direct}")
  val cs = List(unit(10), unit(20), unit(30))
  println(s"5 choiceN(unit(2))(10, 20, 30)           : ${run(es)(choiceN(unit(2))(cs))}")
  val ch = choice(unit(false))(unit("then-branch"), unit("else-branch"))
  println(s"5 choice(unit(false))(then, else)        : ${run(es)(ch)}")
  val sum = run(es)(map2(fork(unit(3)), fork(unit(4)))(_ + _))
  println(s"5 map2(fork(unit(3)), fork(unit(4)))(+)  : $sum")

  es.shutdownNow()
```

```text
== 1: the law of mapping, section 7.3.1 ==
1 map(y)(id) == y                        : true
1 map(map(y)(g))(f)  with g=+1, f=*10    : 430
1 map(y)(f compose g)                    : 430
1 map fusion holds                       : true

== 2: Exercise 7.9 - the blocking fork on a fixed-size pool ==
2 pool  depth  outcome
2    1      1  ok(1)
2    1      2  DEADLOCK
2    2      1  ok(1)
2    2      2  ok(1)
2    2      3  DEADLOCK
2    4      1  ok(1)
2    4      2  ok(1)
2    4      3  ok(1)
2    4      4  ok(1)
2    4      5  DEADLOCK
2    8      1  ok(1)
2    8      2  ok(1)
2    8      3  ok(1)
2    8      4  ok(1)
2    8      5  ok(1)
2    8      6  ok(1)
2    8      7  ok(1)
2    8      8  ok(1)
2    8      9  DEADLOCK
2 pool sizes                             : 1, 2, 4, 8
2 deepest nesting that completes         : 1, 2, 4, 8

== 3: section 7.3.4 - the same nesting with the callback fork ==
3 pool  depth  outcome
3    1      1  ok(1)
3    1      2  ok(1)
3    1      4  ok(1)
3    1      8  ok(1)
3    1     16  ok(1)
3    1     32  ok(1)
3    1     64  ok(1)
3    2      1  ok(1)
3    2      2  ok(1)
3    2      4  ok(1)
3    2      8  ok(1)
3    2     16  ok(1)
3    2     32  ok(1)
3    2     64  ok(1)
3    4      1  ok(1)
3    4      2  ok(1)
3    4      4  ok(1)
3    4      8  ok(1)
3    4     16  ok(1)
3    4     32  ok(1)
3    4     64  ok(1)
3    8      1  ok(1)
3    8      2  ok(1)
3    8      4  ok(1)
3    8      8  ok(1)
3    8     16  ok(1)
3    8     32  ok(1)
3    8     64  ok(1)
3 pool sizes                             : 1, 2, 4, 8
3 deepest nesting that completes         : 64, 64, 64, 64

== 4: the law of forking, section 7.3.2, on a pool of one thread ==
4 blocking  x = unit(1)                  : ok(1)
4 blocking  fork(x)                      : ok(1)
4 blocking  fork(fork(x))                : DEADLOCK
4 callback  fork applied 64 times to x   : ok(1)

== 5: Exercise 7.14 - join, and flatMap through join, section 7.4 ==
5 join(unit(fork(unit(7))))              : 7
5 joinViaFlatMap on the same value       : 7
5 flatMap as join(map(p)(f)) on 9        : 81
5 flatMap written directly on 9          : 81
5 the two agree                          : true
5 choiceN(unit(2))(10, 20, 30)           : 30
5 choice(unit(false))(then, else)        : else-branch
5 map2(fork(unit(3)), fork(unit(4)))(+)  : 7
```

### Reading the output

**Part 1 — the laws.** Four booleans and two numbers. `true` is the direction you want for every law line; a `false` would mean the implementation violates the equation. `map(y)(id) == y` compares two separate runs of the same description, so it also checks that `run` is deterministic.

The arithmetic on the fusion line: `y` is `fork(unit(42))`, `g = _ + 1`, `f = _ * 10`. Left side: `42 → g → 43 → f → 430`. Right side: `f compose g` applied once, `f(g(42)) = f(43) = 430`. Same value, one mapping step instead of two.

**Verdict:** both laws hold for the callback implementation, and the fusion law is a licence to rewrite `map(map(y)(g))(f)` into `map(y)(f compose g)` in any optimiser without asking what `f` and `g` do.

**Part 2 — Exercise 7.9.** Three columns: pool size, nesting depth, outcome. `ok(1)` means the run produced 1 inside the 400 ms deadline; `DEADLOCK` means it did not. The sweep stops at the first `DEADLOCK` for each pool size.

| pool size | deepest depth with `ok` | first depth that wedges |
|---|---|---|
| 1 | 1 | 2 |
| 2 | 2 | 3 |
| 4 | 4 | 5 |
| 8 | 8 | 9 |

Trace the pool of 4 at depth 5. `nest(5)` is `fork(fork(fork(fork(fork(unit(1))))))`. `run` submits task 1; task 1 takes a thread, submits task 2, parks on `get`. Task 2 takes the second thread, submits task 3, parks. Task 3 takes the third, task 4 the fourth — all four threads are now parked on a `get`. Task 5, the one that would actually return 1 without waiting, is queued behind four permanently parked threads. Four parked waiters plus one runnable task = 5 threads needed, 4 available.

**Verdict:** the deepest depth that completes equals the pool size exactly, for every pool size tested — the counting argument is right, and *any* fixed-size pool deadlocks at depth `n + 1`. The failure is silent: no exception, no log line, just a `Future` that never completes.

**Part 3 — the callback fork.** Same columns, same deadline, depths 1 through 64. Every cell is `ok(1)`, including pool size 1 at depth 64.

**Verdict:** depth and pool size are now independent, because no pool thread ever waits for another pool thread; each `fork` level costs one queued submission, not one parked thread.

**Part 4 — the law of forking side by side.** `x` and `fork(x)` both give `ok(1)` on a one-thread pool, so a test that checked only one level of forking would have passed and shipped. `fork(fork(x))` is where the law breaks.

**Verdict:** `fork(x) == x` is false for the §7.2 implementation and true for the §7.3.4 one. One line of evidence is enough to reject an implementation; no number of passing lines proves a law.

**Part 5 — Exercise 7.14.** `join(unit(fork(unit(7))))` unwraps the outer `Par` and runs the inner one: 7. `joinViaFlatMap` is `flatMap(ppa)(identity)` and gives the same 7. Then `flatMapViaJoin(unit(9))(n => fork(unit(n * n)))` returns `9 * 9 = 81`, and the hand-written `flatMap` returns 81 too, so `the two agree : true`. `choiceN(unit(2))(List(unit(10), unit(20), unit(30)))` picks index 2 and returns 30 — note it is index 2, not the value 2. `choice(unit(false))` takes the second branch, `else-branch`. The last line exercises the actor-free `map2`: `3 + 4 = 7`, with both operands forked onto the pool.

**Verdict:** `join` and `flatMap` are interdefinable, and `choice`/`choiceN` are three-line consequences of `flatMap`. The four combinators of §7.4 collapse into one primitive without any loss.

### Cause → consequence

1. **Cause:** `fork` was implemented as `es.submit(new Callable { def call = a(es).get })` — the submitted task blocks on the result of work it itself submitted.
2. **Mechanism:** each nesting level occupies one pool thread while parked on `Future.get`, so nesting *d* deep requires *d* threads alive simultaneously; a pool of *n* threads cannot supply them past *n*.
3. **Consequence:** `fork(fork(x))` never completes on a one-thread pool and `fork` nested nine deep never completes on an eight-thread pool — measured above — with no exception and no diagnostic. The law `fork(x) == x` is false, so adding a `fork` is no longer a safe refactoring.
4. **In practice:** this is the "blocking inside your own executor" bug, and it is the same bug whether it wears Scala's `Await.result` inside an `ExecutionContext` task, a `Future.get` inside a Java pool task, or a synchronous call inside an Akka actor backed by the default dispatcher. Two defences, both from this chapter: never block a pool thread on work scheduled onto the same pool (route blocking work to a dedicated, separate pool), and state the law you expect — `running this somewhere else does not change what it means` — so that violations become bugs to fix rather than caveats to document.

## Self-check
1. The blocking `fork` deadlocks at nesting depth `n + 1` on a pool of `n` threads. Why does `Executors.newCachedThreadPool()` hide the bug, and why is that worse than it sounds? <details><summary>Answer</summary>A cached pool creates a new thread whenever no idle thread is available and reuses idle ones, so there is no fixed ceiling: each parked level simply gets a fresh thread and the nesting completes. The bug is still there — it has only been given unbounded resources to hide behind. It is worse than it sounds for two reasons. First, your tests pass on a cached pool and the service deadlocks in production, where pools are sized to cores precisely so that thread count is bounded. Second, even on the cached pool the program is now spending one OS thread per *waiting* level, so the thing you forked to gain parallelism is consuming threads doing nothing, and the failure mode shifts from deadlock to thread exhaustion and memory pressure. The point of §7.3.3 is that the law, not the test run, is what tells you the implementation is wrong.</details>
2. In the non-blocking implementation, `run` still blocks — on a `CountDownLatch`. Why is that not the same bug? <details><summary>Answer</summary>Because of *which* thread blocks. In the broken `fork`, the thread that parks on `Future.get` is a pool thread, and it is waiting for work that needs a pool thread to proceed: the waiter is holding the resource the waited-for task needs. In `run`, the thread that waits on the latch is the caller's thread — typically `main` or a request thread — which is not a member of the `ExecutorService`, so nothing the computation needs is held by it. The pool threads themselves never wait: `fork` submits a continuation and returns immediately. The general rule the chapter is teaching: blocking is safe when the blocked thread holds no resource that the computation it waits for requires. That is also why `run` is deliberately the only blocking call left and why the lab's `runFor` variant can add a deadline without affecting the pool at all.</details>
3. `choice`, `choiceN`, `choiceMap` and `chooser` all turned out to be `flatMap`. What does that generalisation actually buy you, given the specific versions were easier to read at the call site? <details><summary>Answer</summary>Three things. (1) One implementation to get right: the tricky part — threading the executor and the callback through a dependent second step — is written once, and the four readable aliases become one-liners on top of it, which is exactly what the lab shows (`choiceN` is `flatMapViaJoin(n)(i => choices(i))`). (2) Laws and reuse: `flatMap` plus `unit` is the monad interface, so everything already proved or built for monads — `sequence`, `traverse`, for-comprehension syntax, the associativity law — applies to `Par` for free, and later chapters of the book abstract over exactly this shape. (3) It tells you something true about the API: `flatMap` can make the *structure* of the computation depend on a runtime value, which `map2` cannot. That is a genuinely stronger power with a cost — a `Par` built with `flatMap` cannot be fully inspected before it runs, so an optimiser cannot see the shape of the second half in advance. Keeping the readable aliases as thin wrappers over the general primitive gives you both the call-site clarity and the single implementation.</details>

## Sources
- [Functional Programming in Scala, 2nd ed. (Chiusano, Bjarnason, Pilquist)](https://www.manning.com/books/functional-programming-in-scala-second-edition) — Manning, 2023 — the lesson restates ch. 7, §7.3 "The algebra of an API" (§7.3.1 the law of mapping and the map-fusion free theorem of Exercise 7.7, §7.3.2 the law of forking, §7.3.3 "Breaking the law: A subtle bug" and Exercise 7.9, §7.3.4 the callback-based `Par` and the `Actor` that serialises `map2`'s two callbacks) and §7.4 "Refining combinators to their most general form" with Exercises 7.11–7.14; the section numbering was verified against the publisher's own chapter listing at [livebook.manning.com](https://livebook.manning.com/book/functional-programming-in-scala-second-edition/chapter-7), where the same material is §7.3/§7.4 (it is §7.4/§7.5 in the first edition) (accessed 2026-12-23).
- [fpinscala companion repository](https://github.com/fpinscala/fpinscala) — Paul Chiusano, Rúnar Bjarnason, Michael Pilquist — the companion code: the `parallelism` chapter package holds the exercise stubs and the worked answers, including `Par.scala` and the fully non-blocking `Nonblocking.scala` with the book's `Actor`; the repository layout (exercise stubs, answer key, complete answers per chapter package) is documented in its README, confirmed on the mirrored copy at [github.com/dotta/fpinscala](https://github.com/dotta/fpinscala/blob/master/README.md) because the canonical repository was not reachable from this run (accessed 2026-12-23).

## Next on this track
Next on Functional Programming in Scala (red book): **Property-based testing: designing Gen and Prop** (rung 12 of 26, Intermediate) — building the library that would have found today's broken law automatically.
