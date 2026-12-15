---
id: 2026-12-15-2
date: 2026-12-15
day: 57
slot: fresh
track: fresh
domain: architecture
rung: null
level: I
title: 'Splitting inference out of the app: what Netflix paid for the boundary'
est_min: 25
files_to: 25-software-architecture
status: sent
sent_at: 2026-12-15T07:00:34Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources: []
---
# Splitting inference out of the app: what Netflix paid for the boundary

> Fresh · Software architecture & design · Intermediate · ~25 min · from today's feeds

## Why this matters
On 11 December 2026 Netflix published how it moved model inference out of its workflow applications into a separate service, and — rarely for an engineering blog — it published the bill as well as the win.
You make this call constantly in a different costume: extract the component into its own service, or keep it in the process; this post is one of the few public accounts that measures both sides of the same workload.
It sits one step above where you are on the architecture ladder because it is coupling, dependency direction and ports-and-adapters all cashed out at once, in production, with latency numbers attached.

## Primer
Five things to have straight before the argument starts.

**In-process inference** means the model runs inside the application's own operating-system process: the same heap, the same thread pool, the same deployment. In Netflix's case a JVM workflow application called a native C++ model runtime through **JNI** (the Java Native Interface — the JVM's mechanism for calling compiled native code from Java or Scala). **Remote inference** means the model runs in a different process on a different machine, reached over the network, so a request crosses a serialization boundary and a network round trip to get to it.

**A control plane** is the system that decides what runs where: it deploys versions, scales clusters up and down, routes traffic, and rolls back when a deployment goes wrong. It is distinct from the **data plane**, the path a user request actually travels. One deployable component has one control plane; two deployable components have two, and something has to coordinate them.

**p50 and p99** are percentiles of a latency distribution. p50 (the median) is the latency half of requests beat; p99 is the latency 99% of requests beat, so it describes the worst 1%. They move for different reasons. p50 is dominated by the work itself — how long the computation takes when a thread is free. p99 is dominated by **waiting**: the requests that arrive when every thread is busy. Adding a fixed cost (a network hop) shifts both by the same few milliseconds. Adding contention barely touches p50 until the system is busy, then sends p99 up by hundreds of milliseconds.

**Head-of-line queueing inside a service** is what produces that tail. A service with *c* threads and first-come-first-served admission makes request number *c+1* wait for whichever thread frees first. Once arrivals outpace the threads, every later request waits behind the whole backlog in front of it — the delay is not caused by the request's own work but by the queue it was born into. This is the term that will dominate everything else in this lesson.

## The idea
Netflix's inference used to live inside the workflow application. Two forces broke that arrangement: the model runtimes they needed had no Java implementation at all, and — the architectural point — the model and the workflow were fighting over the same CPU and the same heap. That second force is a **coupling** problem, where coupling means how much one part of a system must change, deploy or scale when another part does. Here the coupling was at its worst kind: shared resources. The authors state the consequence plainly.

> "To scale inference, we have to scale the whole application."
> — Rajat Shah, Fan Yang and Daneo Zhang, *Inference in Netflix's Model Serving: From Classical ML to LLMs*, 11 December 2026, https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?gi=f83ba935fa8a

Read that as a statement about **cohesion** — the degree to which the things inside one boundary change for the same reason and at the same rate. Workflow logic and a GPU-hungry model do not. Their release cadences differ, their failure modes differ, and above all their scaling curves differ: you add workflow capacity because request volume grew, you add inference capacity because a bigger model shipped. One process forces one answer to two questions.

### The split is a port, and the protocol is the port's contract

What Netflix moved to is a dedicated inference service behind the **Open Inference Protocol** (the KServe V2 protocol) carried over gRPC, with pluggable engines behind it: Triton for deep neural networks, vLLM or Triton's Python backend for large language models. In the vocabulary of **ports and adapters** (also called hexagonal architecture), the protocol is the *port* — an interface the application depends on, expressed in the application's own terms — and Triton and vLLM are *adapters*, interchangeable implementations plugged in behind it. The application depends on the port; it does not depend on any engine. That is the **dependency direction** rule in action: the arrow points from the volatile, replaceable thing (an engine, a model runtime that may not exist in a year) toward the stable thing (a request/response contract), never the other way.

The choice of a *standard* port rather than a hand-rolled one is the part worth stealing. Their previous API was bespoke:

> "The API was our own and not a standard protocol."
> — Rajat Shah, Fan Yang and Daneo Zhang, *Inference in Netflix's Model Serving: From Classical ML to LLMs*, 11 December 2026, https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?gi=f83ba935fa8a

and the cost of that landed on every caller:

> "Callers also need our client library to build requests, because no off-the-shelf client speaks this API."
> — Rajat Shah, Fan Yang and Daneo Zhang, *Inference in Netflix's Model Serving: From Classical ML to LLMs*, 11 December 2026, https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?gi=f83ba935fa8a

A bespoke port is still a port, but it only has adapters you wrote. A standard port inherits every adapter the ecosystem has already written — clients, servers, load generators, observability. The custom API also forced payloads to be re-serialized on each request; the standard protocol removes that step. JNI-based inference is now being deprecated so that, in their words:

> "Every model uses the single inference API."
> — Rajat Shah, Fan Yang and Daneo Zhang, *Inference in Netflix's Model Serving: From Classical ML to LLMs*, 11 December 2026, https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?gi=f83ba935fa8a

```mermaid
flowchart TD
  subgraph Before["Before: inference inside the workflow process"]
    direction TB
    A1["Workflow app, JVM"] <--> A2["Model via JNI: same heap, same threads"]
  end
  Before ==> After
  subgraph After["After: inference behind a standard port"]
    direction TB
    B1["Workflow app, JVM"] <-->|"gRPC, Open Inference Protocol"| B2["Inference service"]
    B2 --> B3["Adapter: Triton, for DNNs"]
    B2 --> B4["Adapter: vLLM, for LLMs"]
  end
  After ==> CP["One control plane deploys both clusters and rolls both back"]
```
*Figure 1: the move from in-process inference to a separate service behind one protocol with swappable engines. Source: drawn from the architecture described in Shah, Yang and Zhang, "Inference in Netflix's Model Serving: From Classical ML to LLMs", Netflix Technology Blog, 11 December 2026, https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?gi=f83ba935fa8a*

### The first part of the bill: a second system

Two deployables need coordinated release, because a workflow version and a model version are only correct together:

> "The control plane deploys the workflow and inference clusters together and rolls both back if either fails."
> — Rajat Shah, Fan Yang and Daneo Zhang, *Inference in Netflix's Model Serving: From Classical ML to LLMs*, 11 December 2026, https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?gi=f83ba935fa8a

That joint deploy is not a bonus feature; it is the repair for a coupling you did not remove, only relocated. The application and the model still change together — you simply moved the coupling from "same process" to "same deployment unit in a control plane". The authors are honest about the price:

> "On the flip side, the split also created a second system with its own control plane and API."
> — Rajat Shah, Fan Yang and Daneo Zhang, *Inference in Netflix's Model Serving: From Classical ML to LLMs*, 11 December 2026, https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?gi=f83ba935fa8a

What it bought is scale on one axis instead of two: as of 2026 the platform supports hundreds of model types and versions and handles about 1 million requests per second (Shah, Yang and Zhang, Netflix Technology Blog, 11 December 2026).

### The second part of the bill: latency, and where it actually goes

Here is the measurement that makes the post worth reading. On one CPU-based recommendation workload the legacy co-located JNI setup served 89 of 120 offered requests per second, at a p99 near 7.9 seconds and about 1.7% errors; after tuning, remote inference improved p50 from 681 ms to 609 ms and p99 from 3,464 ms to 2,345 ms (Shah, Yang and Zhang, Netflix Technology Blog, 11 December 2026). And yet:

> "It still trailed co-located inference by about 16% at p50 and 18% at p99."
> — Rajat Shah, Fan Yang and Daneo Zhang, *Inference in Netflix's Model Serving: From Classical ML to LLMs*, 11 December 2026, https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?gi=f83ba935fa8a

Those two percentages let you reconstruct the baseline the remote path was compared against:

```scala
val remP50 = 609.0            // ms, remote after tuning
val remP99 = 2345.0           // ms, remote after tuning
val coP50  = remP50 / 1.16    // remote trailed co-located by about 16% at p50
val coP99  = remP99 / 1.18    // and by about 18% at p99
val hop    = 2.0              // ms the network hop added at p50
println(f"implied co-located p50 $coP50%.0f ms, p99 $coP99%.0f ms")
println(f"p50 gap ${remP50 - coP50}%.0f ms, of which the hop is $hop%.0f ms")
println(f"the hop explains ${100 * hop / (remP50 - coP50)}%.1f%% of the p50 gap")
```

```text
implied co-located p50 525 ms, p99 1987 ms
p50 gap 84 ms, of which the hop is 2 ms
the hop explains 2.4% of the p50 gap
```

The gap to explain is about 84 ms at the median, and the network accounts for roughly one fortieth of it. That matches what the authors found directly:

> "The network hop was not where remote inference lost time."
> — Rajat Shah, Fan Yang and Daneo Zhang, *Inference in Netflix's Model Serving: From Classical ML to LLMs*, 11 December 2026, https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?gi=f83ba935fa8a

> "At p50, it added about 2 ms out of 681."
> — Rajat Shah, Fan Yang and Daneo Zhang, *Inference in Netflix's Model Serving: From Classical ML to LLMs*, 11 December 2026, https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?gi=f83ba935fa8a

![Netflix's reported p50 and p99 before and after tuning, with the implied co-located baseline](assets/2026-12-15-2-chart-2.png)

*Figure 2: the reported latency numbers, plus the co-located baseline implied by the ~16% and ~18% gaps. Adapted from Shah, Yang and Zhang, "Inference in Netflix's Model Serving", Netflix Technology Blog, 2026-12-11, https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?gi=f83ba935fa8a*

So where did the 84 ms go? Into queueing and thread contention inside the inference cluster — the head-of-line waiting defined in the Primer. The reason queueing wins this argument is structural: a network hop is a *constant*, while queue delay grows without bound as utilisation approaches 1. The classic single-queue approximation is enough to see it:

```scala
val service = 20.0          // ms of real work per request
val hop     = 2.0           // ms, one fixed network round trip
def queue(rho: Double): Double = service * rho / (1 - rho)
for rho <- Seq(0.50, 0.80, 0.90, 0.95, 0.98) do
  val q = queue(rho)
  val share = 100 * hop / (q + service + hop)
  println(f"rho $rho%.2f  queue ${q}%6.1f ms  hop $hop%.1f ms  = $share%4.1f%% of total")
```

```text
rho 0.50  queue   20.0 ms  hop 2.0 ms  =  4.8% of total
rho 0.80  queue   80.0 ms  hop 2.0 ms  =  2.0% of total
rho 0.90  queue  180.0 ms  hop 2.0 ms  =  1.0% of total
rho 0.95  queue  380.0 ms  hop 2.0 ms  =  0.5% of total
rho 0.98  queue  980.0 ms  hop 2.0 ms  =  0.2% of total
```

The hop is a flat 2 ms at every utilisation; the queue term goes from 20 ms to 980 ms over the same range, and the hop's share of total latency falls from 4.8% to 0.2%. Arguing about the network hop when a tier is at 95% utilisation is arguing about the wrong 0.5%.

```mermaid
flowchart TD
  A["Request arrives"] --> B["Wait for a workflow thread: queueing"]
  B --> C["Workflow work, 12 ms: service"]
  C --> D["Network hop, 2 ms: fixed"]
  D --> E["Wait for an inference thread: queueing"]
  E --> F["Inference work, 8 ms: service"]
  F --> G["Response"]
  B -.-> X["Tail latency: unbounded as utilisation nears 1"]
  E -.-> X
```
*Figure 3: the request path after the split, with the three kinds of time it spends. Source: the decomposition measured by the lab below.*

### When not to split

The authors keep co-located inference for latency-critical or very lightweight models, and make remote the default everywhere else. That is the right shape of rule: a boundary is worth its bill when the two sides scale differently, fail differently or ship differently, and is not worth it when the component is small enough that its own queue is never the problem. The lab measures exactly where that line falls.

## Lab
**The question this lab answers:** when you move inference out of the workflow process, how much of the extra latency is the network hop and how much is queueing — and at what offered load does keeping inference in-process stop working at all?

Run it with `python3 dojo/engine/run_lab.py 2026-12-15-2`, or save the program and run `scala Lab.scala`.

### Step 1 — build the two topologies and state their ceilings
Every request needs 12 ms of workflow CPU and 8 ms of inference CPU. Three topologies share one Poisson arrival stream (seed 20261215, 60 seconds per load level):

- **co-located** — one pool of 8 threads, each request holding a thread for the whole 12 + 8 = 20 ms;
- **remote, 8 inf** — a workflow pool of 8 threads holding a thread for 12 ms, a fixed 2 ms network hop, and a separate inference pool of 8 threads holding a thread for 8 ms;
- **remote, 4 inf** — the same, with the inference tier deliberately sized half as wide, because sizing the second tier is now your job.

The ceiling of a pool is threads divided by service time: 8 / 0.020 s = 400 req/s co-located, 8 / 0.012 s = 667 req/s for the workflow tier, and 8 / 0.008 s = 1000 or 4 / 0.008 s = 500 req/s for the two inference tiers.

### Step 2 — trace eight individual requests under load
Aggregates hide mechanism, so the program prints, for eight requests from the middle of a 450 req/s run, the time each one waited for a workflow thread, the time it waited for an inference thread, the network hop it paid, and its end-to-end latency.

### Step 3 — sweep the offered load
The same simulation runs at 100, 200, 300, 350, 400, 450 and 490 req/s and reports, per topology: offered and served throughput, the error rate (requests slower than a 2000 ms client timeout), p50, p99, and the mean latency split into queueing, service and network.

```scala
// file: Lab.scala
import scala.util.Random

final case class Stage(threads: Int, serviceMs: Double)
final case class Topology(label: String, wf: Stage, net: Double, inf: Option[Stage])
final case class Result(p50: Double, p99: Double, offered: Double, served: Double,
                        errPct: Double, queueMs: Double, svcMs: Double, netMs: Double)

val WINDOW_S   = 60.0    // seconds of traffic per load level
val TIMEOUT_MS = 2000.0  // a slower request counts as a client timeout
val SEED       = 20261215L

/** One FCFS stage with `threads` servers and a fixed service time.
  * Each request takes the thread that frees up first. */
def runStage(arrivals: Array[Double], st: Stage): (Array[Double], Array[Double]) =
  val free = Array.fill(st.threads)(0.0)
  val wait = new Array[Double](arrivals.length)
  val dep  = new Array[Double](arrivals.length)
  var i = 0
  while i < arrivals.length do
    var k = 1
    var best = 0
    while k < free.length do
      if free(k) < free(best) then best = k
      k += 1
    val start = math.max(arrivals(i), free(best))
    wait(i)    = start - arrivals(i)
    dep(i)     = start + st.serviceMs
    free(best) = dep(i)
    i += 1
  (wait, dep)

def poissonArrivals(ratePerS: Double): Array[Double] =
  val rng = Random(SEED)
  val perMs = ratePerS / 1000.0
  val out = scala.collection.mutable.ArrayBuffer[Double]()
  var t = 0.0
  while t < WINDOW_S * 1000.0 do
    t += -math.log(1.0 - rng.nextDouble()) / perMs
    if t < WINDOW_S * 1000.0 then out += t
  out.toArray

def pct(sorted: Array[Double], p: Double): Double =
  val i = math.max(0, math.min(sorted.length - 1, (p * sorted.length).toInt - 1))
  if sorted.isEmpty then 0.0 else sorted(i)

type Row = (Int, Double, Double, Double, Double, Double)

def simulate(top: Topology, arrivals: Array[Double]): (Result, Array[Row]) =
  val n = arrivals.length
  val (qW, depW) = runStage(arrivals, top.wf)
  val qI = new Array[Double](n)
  var svcI = 0.0
  var end = depW
  for st <- top.inf do
    val arr2 = Array.tabulate(n)(i => depW(i) + top.net)
    val (q2, dep2) = runStage(arr2, st)
    Array.copy(q2, 0, qI, 0, n)
    svcI = st.serviceMs
    end = dep2
  val totals = Array.tabulate(n)(i => end(i) - arrivals(i))
  val sorted = totals.sorted
  val ok = totals.count(_ <= TIMEOUT_MS)
  val r = Result(pct(sorted, 0.50), pct(sorted, 0.99), n / WINDOW_S, ok / WINDOW_S,
                 100.0 * (n - ok) / n, (qW.sum + qI.sum) / n,
                 top.wf.serviceMs + svcI, top.net)
  val from = math.max(0, math.min(n - 8, n / 2))
  val trace = Array.tabulate(math.min(8, n)): j =>
    val i = from + j
    (i + 1, arrivals(i), qW(i), qI(i), top.net, totals(i))
  (r, trace)

@main def lab(): Unit =
  val WF = 12.0        // ms of workflow CPU per request
  val INF = 8.0        // ms of model inference per request
  val T = 8            // workflow threads
  val colo = Topology("co-located", Stage(T, WF + INF), 0.0, None)
  val rem8 = Topology("remote, 8 inf", Stage(T, WF), 2.0, Some(Stage(8, INF)))
  val rem4 = Topology("remote, 4 inf", Stage(T, WF), 2.0, Some(Stage(4, INF)))
  val tops = Seq(colo, rem8, rem4)

  println("=== Step 1: the model ===")
  println(f"workflow $WF%.0f ms + inference $INF%.0f ms per request, network hop 2 ms")
  println(f"co-located:    $T%d threads x ${WF + INF}%.0f ms"
        + f" -> ${1000.0 * T / (WF + INF)}%.0f req/s")
  println(f"remote, 8 inf: workflow ${1000.0 * T / WF}%.0f/s,"
        + f" inference ${1000.0 * 8 / INF}%.0f/s")
  println(f"remote, 4 inf: workflow ${1000.0 * T / WF}%.0f/s,"
        + f" inference ${1000.0 * 4 / INF}%.0f/s")
  println(f"window ${WINDOW_S}%.0f s, timeout ${TIMEOUT_MS}%.0f ms, seed $SEED")

  println()
  println("=== Step 2: eight requests from the middle of a 450 req/s run ===")
  val arrT = poissonArrivals(450.0)
  for top <- tops do
    println(f"-- ${top.label}")
    println("     req  arrival_ms    q_wf   q_inf    net   total_ms")
    val (_, trace) = simulate(top, arrT)
    for (id, a, qw, qi, net, tot) <- trace do
      println(f"  $id%6d  $a%10.1f  $qw%6.1f  $qi%6.1f  $net%5.1f  $tot%10.1f")

  println()
  println("=== Step 3: load sweep ===")
  println("load  topology       offered  served   err%     p50"
        + "      p99   queue   svc   net  net%p50")
  for l <- Seq(100.0, 200.0, 300.0, 350.0, 400.0, 450.0, 490.0) do
    val arr = poissonArrivals(l)
    for top <- tops do
      val (r, _) = simulate(top, arr)
      val share = if r.p50 > 0 then 100.0 * r.netMs / r.p50 else 0.0
      println(f"$l%4.0f  ${top.label}%-13s  ${r.offered}%7.1f ${r.served}%7.1f"
            + f" ${r.errPct}%6.2f ${r.p50}%7.1f ${r.p99}%8.1f ${r.queueMs}%7.1f"
            + f" ${r.svcMs}%5.1f ${r.netMs}%5.1f ${share}%8.2f")
```

### Reading the output

#### Step 1 output

```text
=== Step 1: the model ===
workflow 12 ms + inference 8 ms per request, network hop 2 ms
co-located:    8 threads x 20 ms -> 400 req/s
remote, 8 inf: workflow 667/s, inference 1000/s
remote, 4 inf: workflow 667/s, inference 500/s
window 60 s, timeout 2000 ms, seed 20261215
```

Each line is a capacity ceiling in requests per second; higher is better, and a topology's real ceiling is the *lowest* of its tiers. Co-located is capped at 400 req/s because one thread is held for the sum of both kinds of work. Splitting raises the ceiling to 667 req/s (the workflow tier) when the inference tier is wide, and to 500 req/s when it is narrow.

**Verdict:** the split does not add capacity by magic — it adds capacity because a thread is no longer held for 20 ms when it only has 12 ms of its own work to do. It also hands you a second number to get right.

#### Step 2 output

```text
=== Step 2: eight requests from the middle of a 450 req/s run ===
-- co-located
     req  arrival_ms    q_wf   q_inf    net   total_ms
   13594     30083.5  3903.0     0.0    0.0      3923.0
   13595     30084.5  3904.0     0.0    0.0      3924.0
   13596     30090.4  3900.8     0.0    0.0      3920.8
   13597     30092.0  3904.1     0.0    0.0      3924.1
   13598     30092.1  3906.0     0.0    0.0      3926.0
   13599     30093.2  3907.1     0.0    0.0      3927.1
   13600     30093.2  3908.2     0.0    0.0      3928.2
   13601     30101.0  3902.7     0.0    0.0      3922.7
-- remote, 8 inf
     req  arrival_ms    q_wf   q_inf    net   total_ms
   13594     30083.5     0.0     0.0    2.0        22.0
   13595     30084.5     0.0     0.0    2.0        22.0
   13596     30090.4     0.0     0.0    2.0        22.0
   13597     30092.0     0.0     0.0    2.0        22.0
   13598     30092.1     0.0     0.0    2.0        22.0
   13599     30093.2     0.0     0.0    2.0        22.0
   13600     30093.2     0.0     0.0    2.0        22.0
   13601     30101.0     0.0     0.0    2.0        22.0
-- remote, 4 inf
     req  arrival_ms    q_wf   q_inf    net   total_ms
   13594     30083.5     0.0     2.6    2.0        24.6
   13595     30084.5     0.0     3.8    2.0        25.8
   13596     30090.4     0.0     0.0    2.0        22.0
   13597     30092.0     0.0     0.0    2.0        22.0
   13598     30092.1     0.0     2.0    2.0        24.0
   13599     30093.2     0.0     3.2    2.0        25.2
   13600     30093.2     0.0     5.1    2.0        27.1
   13601     30101.0     0.0     0.0    2.0        22.0
```

| column | meaning | better |
| --- | --- | --- |
| `arrival_ms` | when the request arrived, measured from the start of the run | — |
| `q_wf` | ms spent waiting for a workflow thread (head-of-line queueing) | lower |
| `q_inf` | ms spent waiting for an inference thread (head-of-line queueing) | lower |
| `net` | ms of network round trip, fixed by construction | lower |
| `total_ms` | end-to-end latency of that request | lower |

Trace request 13600 with digits. Co-located: it arrived at 30093.2 ms, waited `q_wf` = 3908.2 ms for a thread, then did 20.0 ms of work, so 3908.2 + 20.0 = 3928.2 ms — and 3908.2 / 3928.2 = 99.5% of its life was queueing. The same request under *remote, 4 inf*: 0.0 ms waiting for a workflow thread, 12.0 ms of workflow work, 2.0 ms of network, 5.1 ms waiting for an inference thread, 8.0 ms of inference — 0.0 + 12.0 + 2.0 + 5.1 + 8.0 = 27.1 ms. The hop is 2.0 ms of that 27.1 ms, or 7.4%; the inference queue is 5.1 ms, already 2.5 times larger.

**Verdict:** at 450 req/s the co-located topology is not slow, it is *saturated* — the request spends 99.5% of its latency in a queue it never entered a single line of model code to join. The remote topologies pay the hop on every request and are still an order of magnitude faster, because the thread accounting is better.

#### Step 3 output

```text
=== Step 3: load sweep ===
load  topology       offered  served   err%     p50      p99   queue   svc   net  net%p50
 100  co-located       100.5   100.5   0.00    20.0     20.0     0.0  20.0   0.0     0.00
 100  remote, 8 inf    100.5   100.5   0.00    22.0     22.0     0.0  20.0   2.0     9.09
 100  remote, 4 inf    100.5   100.5   0.00    22.0     22.0     0.0  20.0   2.0     9.09
 200  co-located       201.3   201.3   0.00    20.0     25.3     0.2  20.0   0.0     0.00
 200  remote, 8 inf    201.3   201.3   0.00    22.0     22.0     0.0  20.0   2.0     9.09
 200  remote, 4 inf    201.3   201.3   0.00    22.0     26.0     0.2  20.0   2.0     9.09
 300  co-located       301.7   301.7   0.00    20.0     37.0     1.9  20.0   0.0     0.00
 300  remote, 8 inf    301.7   301.7   0.00    22.0     24.2     0.1  20.0   2.0     9.09
 300  remote, 4 inf    301.7   301.7   0.00    22.0     29.5     0.8  20.0   2.0     9.09
 350  co-located       352.4   352.4   0.00    22.8     56.2     6.4  20.0   0.0     0.00
 350  remote, 8 inf    352.4   352.4   0.00    22.0     25.8     0.1  20.0   2.0     9.09
 350  remote, 4 inf    352.4   352.4   0.00    22.0     33.5     1.5  20.0   2.0     9.09
 400  co-located       403.1   403.1   0.00   208.5    567.2   218.4  20.0   0.0     0.00
 400  remote, 8 inf    403.1   403.1   0.00    22.0     27.3     0.3  20.0   2.0     9.09
 400  remote, 4 inf    403.1   403.1   0.00    23.1     42.0     3.1  20.0   2.0     8.64
 450  co-located       453.1   109.3  75.87  3923.3   7980.1  3965.1  20.0   0.0     0.00
 450  remote, 8 inf    453.1   453.1   0.00    22.0     29.6     0.6  20.0   2.0     9.09
 450  remote, 4 inf    453.1   453.1   0.00    27.0     59.7     7.9  20.0   2.0     7.40
 490  co-located       492.6    71.9  85.40  6904.2  13800.8  6974.4  20.0   0.0     0.00
 490  remote, 8 inf    492.6   492.6   0.00    22.0     32.1     1.1  20.0   2.0     9.09
 490  remote, 4 inf    492.6   492.6   0.00    60.8    148.2    44.6  20.0   2.0     3.29
```

| column | meaning | better |
| --- | --- | --- |
| `offered` / `served` | requests per second arriving / finishing inside the 2000 ms timeout | served close to offered |
| `err%` | share of requests that missed the timeout | lower |
| `p50` / `p99` | median and 99th-percentile end-to-end latency, ms | lower |
| `queue` | mean ms per request spent waiting for a thread, both tiers | lower |
| `svc` | mean ms of actual work, fixed at 20 ms by construction | — |
| `net` | mean ms of network hop | lower |
| `net%p50` | the hop as a percentage of p50 — the number this lesson is about | — |

At 100 req/s the split costs exactly what the hop costs: co-located p50 is 20.0 ms, remote p50 is 22.0 ms, a 10% tax, all of it network (`net%p50` = 9.09). That is the same direction and roughly the same size as Netflix's "about 16% at p50" (Shah, Yang and Zhang, Netflix Technology Blog, 11 December 2026). At 450 req/s the picture inverts: co-located serves 109.3 of 453.1 offered req/s with 75.87% errors and a p99 of 7980.1 ms, which is the same shape as Netflix's legacy setup serving 89 of 120 offered req/s at a p99 near 7.9 s (Shah, Yang and Zhang, Netflix Technology Blog, 11 December 2026).

![p99 latency against offered load for the three topologies](assets/2026-12-15-2-chart-1.png)

*Figure 4: p99 latency against offered load, log scale. Generated from the Step 3 output of this lab.*

**Verdict:** the co-located ceiling is a cliff, not a slope. Between 350 and 450 req/s its p99 goes from 56.2 ms to 7980.1 ms — a factor of 142 — while the wide remote topology moves from 25.8 ms to 29.6 ms.

Now read the `queue` and `net` columns of *remote, 4 inf* down the page: 0.0, 0.2, 0.8, 1.5, 3.1, 7.9, 44.6 ms of queueing against a flat 2.0 ms of network.

![mean queueing versus the fixed network hop, remote with four inference threads](assets/2026-12-15-2-chart-3.png)

*Figure 5: for the narrow remote topology, queueing grows 220-fold across the sweep while the network hop stays at 2.0 ms. Generated from the Step 3 output of this lab.*

**Verdict:** the network hop never changes and never matters; the second tier's own queue is the entire variable. The whole difference between *remote, 8 inf* (p50 22.0 ms at 490 req/s) and *remote, 4 inf* (p50 60.8 ms) is how wide you sized the inference pool — a number that did not exist before you drew the boundary.

### Why it happens

1. **Cause** — inference and workflow logic have different scaling curves, but one process gives them one thread pool and one heap, so a thread is held for the sum of both kinds of work.
2. **Mechanism** — holding a thread for 20 ms instead of 12 ms lowers the pool's ceiling from 667 to 400 req/s; past that ceiling arrivals outrun departures and head-of-line queueing grows linearly with the backlog, which is why the co-located p99 reaches 7980.1 ms at 450 req/s in the Step 3 output.
3. **Consequence** — splitting the model out raises the ceiling and removes the contention, but creates a second tier with its own queue, its own sizing decision and its own control plane; the request also pays a constant network hop, which at 2.0 ms is 9.09% of latency at 100 req/s and 3.29% at 490 req/s, and is never the thing that hurts.
4. **In practice** — when you argue about extracting a component, argue about thread-holding time and tier sizing, not about the network. Measure the latency gap, decompose it into queueing, service and network, and expect the hop to be a rounding error. Then budget honestly for the second control plane: joint deploy, joint rollback, two sets of dashboards. And keep the co-located path for the few callers whose work is so small that their own queue can never be the problem — that is exactly the exception Netflix kept.

## Self-check
1. Remote inference trailed co-located by about 16% at p50, and the network hop added about 2 ms out of 681 ms. Where did the rest of the gap go, and why does that term behave differently from the hop? <details><summary>Answer</summary>Into queueing and thread contention inside the inference cluster. A network hop is a constant: it adds the same 2 ms at every utilisation. Queue delay is not — it grows without bound as utilisation approaches 1, which is why the lab's narrow remote tier goes from 0.0 ms of mean queueing at 100 req/s to 44.6 ms at 490 req/s while its hop stays at exactly 2.0 ms. Netflix put it directly: "The network hop was not where remote inference lost time."</details>
2. Why is choosing the Open Inference Protocol instead of a bespoke API an architectural decision rather than a serialization detail? <details><summary>Answer</summary>Because it makes the interface a port with swappable adapters. The workflow application depends only on a request/response contract, so Triton, vLLM or Triton's Python backend can be plugged in or replaced behind it without the caller changing — dependency direction pointing from the volatile engine toward the stable contract. A standard port also inherits the ecosystem's existing clients: Netflix's own API required callers to use their client library, "because no off-the-shelf client speaks this API", and forced payloads to be re-serialized on every request.</details>
3. The lab's co-located topology is faster than both remote topologies at 100 req/s and unusable at 450 req/s. What single quantity explains both facts, and what does it tell you about when to split? <details><summary>Answer</summary>Thread-holding time. Co-located holds a thread for 12 + 8 = 20 ms, so its pool ceiling is 8 / 0.020 = 400 req/s; below that it wins because it pays no network hop (20.0 ms versus 22.0 ms at p50), and above it the backlog grows and p99 reaches 7980.1 ms at 450 req/s with 75.87% of requests missing the timeout. Split when the two kinds of work need different amounts of capacity — which is the same as saying their thread-holding times and their scaling curves differ. Keep them together when the extra work is small enough that it never moves the ceiling, which is why Netflix kept co-located inference for latency-critical and very lightweight models.</details>

## Sources
- [Inference in Netflix's Model Serving: From Classical ML to LLMs](https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?gi=f83ba935fa8a) — Rajat Shah, Fan Yang and Daneo Zhang, Netflix Technology Blog, 2026-12-11 — the primary source: the JNI-to-remote migration, the Open Inference Protocol and its pluggable engines, the unified control plane, the ~1 million requests per second figure, and every latency number quoted here (89 of 120 req/s at p99 ~7.9 s; p50 681 to 609 ms; p99 3,464 to 2,345 ms; the ~16%/~18% remaining gap; the 2 ms hop); accessed 2026-12-15.

## Next on this track
Fresh lessons sit outside the ladder; next on Software architecture & design: **DDD basics II — entities, value objects and aggregates** (rung 8 of 20, Intermediate).
