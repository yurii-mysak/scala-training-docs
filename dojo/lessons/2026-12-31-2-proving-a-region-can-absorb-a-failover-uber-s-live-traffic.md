---
id: 2026-12-31-2
date: 2026-12-31
day: 70
slot: fresh
track: fresh
domain: architecture
rung: null
level: I
title: 'Proving a region can absorb a failover: Uber''s live-traffic load tests'
est_min: 25
files_to: 25-software-architecture
status: sent
sent_at: 2026-12-31T07:05:41Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
- title: How Uber Validates Failover Resilience In Production
  url: https://www.uber.com/us/en/blog/validating-production-failovers/
- title: Uber Automates Production Failover Testing to Strengthen Service Resilience
  url: https://www.infoq.com/news/2026/12/uber-failover-testing/
---
# Proving a region can absorb a failover: Uber's live-traffic load tests

> Fresh · Software architecture & design · Intermediate · ~25 min · from today's feeds

## Why this matters

On 3 December 2026 three Uber engineers — Johan Mena, Tony He and Jingyu Cai — published "How
Uber Validates Failover Resilience In Production", the design of a system that pushes **live**
user traffic onto fewer instances of a real service to find out, before an incident, whether the
surviving region could actually carry the load; Craig Risi's InfoQ write-up on 28 December 2026
is what put it in front of you. Your architecture ladder so far has been about drawing
boundaries; this is about *measuring* one of them — the boundary between the capacity a service
is believed to have and the capacity it has. Read it because it is the cheapest available answer
to the question every disaster-recovery plan assumes and almost nobody tests.

## Primer

Vocabulary first; this item sits a rung above where you are on this track.

**Active-active regions.** Uber runs the same service in more than one data-centre region, each
taking a share of live traffic. A *failover* moves one region's share onto the others. If a fleet
of 48 instances is split evenly over two regions, losing one leaves 24 to serve all the traffic:
per-instance load doubles. Whether that is survivable is usually answered by a spreadsheet — a
belief, not a measurement.

**Headroom and autoscaler buffers.** *Headroom* is the gap between current utilisation and the
point where the service degrades. An autoscaler keeps a *buffer* of spare instances for
spikes, paid for in compute every hour, so its size is a cost decision — and a guess.

**The service mesh.** Requests between Uber's services go through a mesh load balancer (theirs is
Muttley) that decides which instance gets which request. Because routing is already centralised
there, you can change how traffic is spread across a fleet without touching the service — what
makes a live-traffic load test possible (Mena, He and Cai, 2026-12-03,
https://www.uber.com/us/en/blog/validating-production-failovers/).

**Closed-loop control.** A *setpoint* (here, a target CPU percentage) is what you want, the
*measured value* what you have, the *error* their difference; a controller reads it and emits an
adjustment, over and over. A PID controller builds that adjustment from three terms:
**P**roportional to the current error, **I**ntegral of past errors (it removes a steady offset P
alone would leave), and **D**erivative of the error's change (it damps the approach so the loop
does not overshoot). The gains `kp`, `ki`, `kd` decide how fast and how stable the loop is.

## The idea

### The mitigation became an outage of its own

The paper opens with the incident that motivated the work: a database cluster critical for
Delivery orders failed in one region, and Uber did what the runbook says — moved the traffic.

> "The mitigation became an outage of its own."
> — Johan Mena, Tony He and Jingyu Cai, *How Uber Validates Failover Resilience In Production*, 2026-12-03, https://www.uber.com/us/en/blog/validating-production-failovers/

That sentence is the problem statement. A failover plan has a hidden premise — *the surviving
region can take the load* — and it is normally tested at the worst possible moment. Staging
cannot test it: synthetic traffic, synthetic data sizes, a different cache hit rate. So Uber
built **Muttloader**, which runs the experiment in production, on real requests, on a Tuesday.

### A load test is a traffic shift, not a traffic generator

The trick is that no load is generated. The service's own live traffic is squeezed onto a smaller
set of healthy instances, so each one sees the per-instance load it *would* see after a region
loss.

> "At the core of Muttloader is a traffic shifter driven by a PID (proportional-integral-derivative) controller."
> — Johan Mena, Tony He and Jingyu Cai, *How Uber Validates Failover Resilience In Production*, 2026-12-03, https://www.uber.com/us/en/blog/validating-production-failovers/

> "The system accepts two primary inputs: a service and a load target (typically a CPU utilization percentage)."
> — Johan Mena, Tony He and Jingyu Cai, *How Uber Validates Failover Resilience In Production*, 2026-12-03, https://www.uber.com/us/en/blog/validating-production-failovers/

Two inputs. That is the entire operator interface: *which service*, and *how hot*. Each iteration
of the control loop computes the gap between the measured load and the target and emits a traffic
adjustment percentage; once the target is reached the loop keeps making small adjustments to hold
it for a set duration while incoming traffic rises and falls on its own, the shift going through
Muttley, Uber's mesh load balancer (same source).

```mermaid
flowchart TD
  A["operator input: a service and a load target (CPU %)"] --> B
  B["Eligibility Validator: capacity and traffic stability"] -->|"not eligible"| X["no test runs"]
  B -->|"eligible"| C["traffic shifter: Muttley routes live traffic onto fewer instances"]
  C --> D["measure CPU on the serving instances"]
  D --> E["PID controller: error = target - measured"]
  E -->|"traffic adjustment %"| C
  D --> F["health monitor: hundreds of signals"]
  F -->|"a signal breaches"| G["stop the test, restore traffic"]
  F -->|"all clear"| H["hold the target load for the set duration"]
  H --> C
```

*Figure 1: the Muttloader control loop — eligibility gate, shift, measure, adjust, and a health
monitor with authority to stop. Source: Johan Mena, Tony He and Jingyu Cai, "How Uber Validates
Failover Resilience In Production", 2026-12-03,
https://www.uber.com/us/en/blog/validating-production-failovers/.*

Why does concentrating traffic tell you anything? Because CPU does not rise linearly with
per-instance load — contention, GC and lock waits bend the curve upwards:

```scala
def cpu(rpsPerInstance: Double): Double =            // one service's measured curve
  6.0 + 1.00 * rpsPerInstance + 0.0040 * rpsPerInstance * rpsPerInstance
val total = 1200.0
for n <- List(40, 30, 24, 20) do
  val r = total / n
  println(f"instances=$n%3d  rps/inst=$r%5.1f  cpu=${cpu(r)}%5.1f%%")
```

```text
instances= 40  rps/inst= 30.0  cpu= 39.6%
instances= 30  rps/inst= 40.0  cpu= 52.4%
instances= 24  rps/inst= 50.0  cpu= 66.0%
instances= 20  rps/inst= 60.0  cpu= 80.4%
```

Halving the fleet from 40 to 20 doubles per-instance throughput but takes CPU from 39.6% to
80.4% — more than double, and the extra is the quadratic term. On a steeper service that gap is
what turns a "40% utilised, plenty of room" dashboard into a saturated region.

### The controller is the boring part

One PID step is three multiplications. Iterations 6→8 of the lab's `trip-pricing` ramp, with its
real error values, reproducing the lab's `adj_pp` column exactly:

```scala
val (kp, ki, kd) = (0.35, 0.02, 0.30)
val errs = List(9.418, 6.548, 3.400)   // the CPU gap at iterations 6, 7, 8
var integral = 0.0
var prev = errs.head
for e <- errs.tail do
  if math.abs(e) <= 8.0 then integral += e      // anti-windup: integrate only near target
  val p = kp * e
  val i = ki * integral
  val d = kd * (e - prev)
  prev = e
  println(f"err=$e%6.3f  P=$p%5.2f  I=$i%5.2f  D=$d%6.2f  adjust=${-(p + i + d)}%6.2f pp")
```

```text
err= 6.548  P= 2.29  I= 0.13  D= -0.86  adjust= -1.56 pp
err= 3.400  P= 1.19  I= 0.20  D= -0.94  adjust= -0.44 pp
```

The negative `D` is the loop braking: the error is shrinking fast, so the derivative term cancels
part of the proportional push and the serving set stops shrinking before CPU overshoots the
target. That is the whole of the clever-looking component.

![Measured CPU per iteration for three services converging on the 75% load target](assets/2026-12-31-2-chart-1.png)

*Figure 2: the three ramps from the lab — `driver-location` barely has to shift, the other two
climb from the high thirties, and all three settle into a band around the target where the loop
holds against fluctuating live traffic. Generated from the lab output ("cpu% series per
iteration"). Source: the lab in this lesson.*

### The design work is in the guardrails

Today's core lesson splits AI work into automation, augmentation and agency. Muttloader is
**automation** in the strict sense: a human sets the target and the stopping rules, a controller
executes a mechanical shift, and nothing exercises judgement. Which is exactly why the
interesting engineering is not in the controller but in the two components that decide whether it
is allowed to run and when it must stop.

The first is the **Eligibility Validator** — "the safety component that determines whether a load
test with live traffic" may run, in Uber's words, the sentence continuing past what the fetch
returned (Mena, He and Cai, *How Uber Validates Failover Resilience In Production*, 2026-12-03,
https://www.uber.com/us/en/blog/validating-production-failovers/). It runs just before a test and
checks that the service has the capacity to be squeezed and that its incoming traffic is stable
enough for the measurement to mean anything (same source). A handful of predicates, standing
between a routine test and a self-inflicted incident:

```scala
case class Candidate(name: String, drift: Double, stateful: Boolean, cpu: Double)
val target = 75.0
def verdict(c: Candidate): String =
  if c.stateful then "NO  - stateful: a traffic shift does not reproduce the load"
  else if c.drift > 5.0 then f"NO  - traffic drift ${c.drift}%.1f%% exceeds the 5.0%% limit"
  else if c.cpu >= target then "NO  - already at the target load"
  else "YES - capacity and traffic stable"
val cs = List(Candidate("checkout", 3.4, false, 39.6),
  Candidate("payments-ledger", 1.4, true, 31.0), Candidate("promo-banner", 9.2, false, 22.0))
for c <- cs do println(f"${c.name}%-16s ${verdict(c)}")
```

```text
checkout         YES - capacity and traffic stable
payments-ledger  NO  - stateful: a traffic shift does not reproduce the load
promo-banner     NO  - traffic drift 9.2% exceeds the 5.0% limit
```

Three candidates, one test. The two rejections cost nothing and prevent the two ways this
mechanism hurts you: measuring a service whose traffic is already swinging, and shifting traffic
where shifting does not reproduce the load.

The second guardrail is the **health monitor**, split into subcomponents, each watching its own
class of signal (same source):

> "Muttloader continuously watches hundreds of signals to determine if a test should be stopped."
> — Johan Mena, Tony He and Jingyu Cai, *How Uber Validates Failover Resilience In Production*, 2026-12-03, https://www.uber.com/us/en/blog/validating-production-failovers/

```mermaid
flowchart TD
  U["live user traffic"] --> M["Muttley: the service-mesh load balancer"]
  M -->|"concentrated share"| P["serving instances"]
  M -->|"share reduced to zero"| I["drained instances"]
  ML["Muttloader: traffic shifter and PID controller"] -->|"traffic adjustment %"| M
  EV["Eligibility Validator"] -->|"go / no-go, before the test"| ML
  P -->|"CPU, latency and error-rate signals"| HM["health monitor subcomponents"]
  HM -->|"stop the test"| ML
  ML -->|"measured capacity per service"| AS["autoscaler: smaller buffers"]
```

*Figure 3: Muttloader's parts and where they sit relative to the mesh — the controller only ever
writes traffic shares, and two independent components can veto it. Adapted from Johan Mena, Tony
He and Jingyu Cai, "How Uber Validates Failover Resilience In Production", 2026-12-03,
https://www.uber.com/us/en/blog/validating-production-failovers/.*

### What it bought them, and where it stops

The numbers Uber reports: the system "now runs 2,000 load tests per month on close to 500 unique
services." (Mena, He and Cai, *How Uber Validates Failover Resilience In Production*, 2026-12-03,
https://www.uber.com/us/en/blog/validating-production-failovers/), and in late 2025, ahead of the
holiday peak, it found "39 critical services that would have been unable to handle predicted
failover load" (same source, same date and URL). Because the results also feed autoscaling, Uber
can run smaller autoscaler buffers, which it reports as "tens of millions of dollars in compute
savings." (same source, same date and URL). Note the direction: the test exists to catch
under-provisioning and paid for itself by catching *over*-provisioning.

The honest limit is in the paper. The method assumes any instance can serve any request:

> "Stateful systems like our storage layers break this assumption …"
> — Johan Mena, Tony He and Jingyu Cai, *How Uber Validates Failover Resilience In Production*, 2026-12-03, https://www.uber.com/us/en/blog/validating-production-failovers/

> "… directly validating stateful systems remains an open challenge."
> — Johan Mena, Tony He and Jingyu Cai, *How Uber Validates Failover Resilience In Production*, 2026-12-03, https://www.uber.com/us/en/blog/validating-production-failovers/

Which is the sting: the incident that started the story was a *database* failover, and the system
built in response validates the stateless services around the database, not the database.

## Lab

The question: **for a service whose live traffic has been squeezed onto a shrinking set of
instances, how many instances does it take to hold 75% CPU — and is that fewer than the number
that would survive losing a region?**

### Step 1 — the model

`Service` carries a fleet size, its total offered load in requests per second, and three
coefficients of a measured CPU curve `base + a·r + b·r²` where `r` is requests per second per
instance. `p99At` turns CPU into a tail latency, `20 / (1 − cpu/100)` milliseconds — the standard
queueing shape, where latency blows up as utilisation approaches 1. These are a model, not
Uber's numbers; the point is the loop and the verdict, both of which behave the same way on real
telemetry.

### Step 2 — the Eligibility Validator

Before any test: reject a stateful service, reject one whose recent traffic drifted more than 5%,
reject one already at the target. `payments-ledger` is the stateful one and never gets tested.

### Step 3 — the PID loop

`share` is the percentage of the fleet receiving traffic; the mesh rounds it to whole instances.
Each iteration measures CPU, computes `err = 75 − cpu`, and the controller returns `P + I + D`;
the loop applies `−(P + I + D)` as a percentage-point adjustment to `share`. Two safety clamps
are the lab's stand-in for Muttloader's guardrails: at most 15 points of shift per iteration while
far from the target and 3 points near it, and never below 20% of the fleet. The health monitor
stops the test if p99 passes 250 ms. Once `|err| < 1.5` the loop enters its **hold** phase, where
offered traffic wobbles by up to ±4% per iteration and the controller has to track it.

### Step 4 — the failover projection

Independently of the test, compute what half the fleet would see: `rps / (fleet / 2)` per
instance, the CPU that implies, and the resulting p99. Then compare the instance count the test
says is needed with the count a region loss would leave.

### Step 5 — run it

```scala
// file: Lab.scala

// ---------------------------------------------------------------- the service
// CPU rises super-linearly with per-instance load: contention, GC, lock waits.
case class Service(name: String, fleet: Int, rps: Double, base: Double,
                   a: Double, b: Double, stateful: Boolean, drift: Double):
  def cpuAt(r: Double): Double = math.min(100.0, base + a * r + b * r * r)
  def p99At(cpu: Double): Double = 20.0 / (1.0 - math.min(cpu, 99.0) / 100.0)
  def half: Int = fleet / 2

// ------------------------------------------------------------- the controller
class Pid(kp: Double, ki: Double, kd: Double):
  private var integral = 0.0
  private var prev = 0.0
  private var first = true
  var p = 0.0
  var i = 0.0
  var d = 0.0
  def step(err: Double): Double =
    if math.abs(err) <= 8.0 then integral += err      // anti-windup: integrate near target
    p = kp * err
    i = ki * integral
    d = if first then 0.0 else kd * (err - prev)
    prev = err
    first = false
    p + i + d

val Target      = 75.0   // the load target the operator sets: CPU percent
val P99Ceiling  = 250.0  // one of the health monitor's signals, in milliseconds
val CoarseStep  = 15.0   // safety clamp while far from the target: fleet percentage points
val FineStep    = 3.0    // safety clamp near the target
val MinShare    = 20.0   // safety clamp: never route onto fewer than 20% of the fleet
val DriftLimit  = 5.0    // the Eligibility Validator's traffic-stability threshold

// ---------------------------------------------------- the Eligibility Validator
def eligible(s: Service): (Boolean, String) =
  if s.stateful then (false, "stateful: shifting traffic does not reproduce the load")
  else if s.drift > DriftLimit then (false, f"traffic drift ${s.drift}%.1f%% > $DriftLimit%.1f%%")
  else if s.cpuAt(s.rps / s.fleet) >= Target then (false, "already at or above the target load")
  else (true, "capacity and traffic stable")

// ------------------------------------------------------------------- the test
def runTest(s: Service): (Int, Vector[Double]) =
  val pid = new Pid(0.35, 0.02, 0.30)
  val wobble = Vector(1.00, 1.03, 0.98, 1.04, 1.01, 0.97, 1.02, 1.00)
  var share = 100.0
  var cpus = Vector.empty[Double]
  var holdServing = Vector.empty[Int]
  var held = 0
  var hold = false
  var it = 0
  var stopped = false
  println(s"=== ${s.name}: ramp to $Target% CPU, then hold ===")
  println("   it  phase  serving  rps/inst   cpu%     err       P       I       D   adj_pp  p99ms")
  while it < 24 && held < 6 && !stopped do
    val serving = math.max(1, math.round(s.fleet * share / 100.0).toInt)
    val rps = s.rps * (if hold then wobble(held % wobble.length) else 1.0)
    val perInst = rps / serving
    val cpu = s.cpuAt(perInst)
    val p99 = s.p99At(cpu)
    val err = Target - cpu
    val out = pid.step(err)
    val wanted = -out
    val cap = if math.abs(err) > 12.0 then CoarseStep else FineStep
    val adj = math.max(-cap, math.min(cap, wanted))
    val phase = if hold then "hold" else "ramp"
    println(f"  $it%3d  $phase%5s  $serving%7d  $perInst%8.1f  $cpu%5.1f  $err%6.1f  " +
            f"${pid.p}%6.2f  ${pid.i}%6.2f  ${pid.d}%6.2f  $adj%7.2f  $p99%5.0f")
    cpus = cpus :+ cpu
    if hold then holdServing = holdServing :+ serving
    if p99 > P99Ceiling then
      println(f"       health monitor: p99 $p99%.0f ms > $P99Ceiling%.0f ms -> STOP, traffic restored")
      stopped = true
    else
      if math.abs(err) < 1.5 then hold = true
      if hold then held += 1
      share = math.max(MinShare, math.min(100.0, share + adj))
    it += 1
  val needed = if holdServing.isEmpty then s.fleet else
    holdServing.sorted.apply(holdServing.size / 2)
  println(f"  -> target load held on a median of $needed%d of ${s.fleet}%d instances" +
          f" (${100.0 * needed / s.fleet}%.0f%% of the fleet)")
  println()
  (needed, cpus)

// ------------------------------------------------- the failover projection
def project(s: Service): (Double, Double) =
  val r = s.rps / s.half
  val cpu = s.cpuAt(r)
  (cpu, s.p99At(cpu))

@main def lab(): Unit =
  val services = List(
    Service("trip-pricing",    48, 1440.0, 5.0, 0.90, 0.0035, false, 2.1),
    Service("checkout",        40, 1200.0, 6.0, 1.00, 0.0040, false, 3.4),
    Service("driver-location", 90, 3600.0, 8.0, 1.20, 0.0060, false, 1.8),
    Service("payments-ledger", 24,  480.0, 7.0, 1.10, 0.0050, true,  1.4)
  )

  println("=== Step 1: the Eligibility Validator, run just before each test ===")
  println("  service          fleet     rps  rps/inst  cpu%  drift  stateful  eligible  reason")
  for s <- services do
    val r = s.rps / s.fleet
    val (ok, why) = eligible(s)
    println(f"  ${s.name}%-15s  ${s.fleet}%5d  ${s.rps}%6.0f  $r%8.1f  ${s.cpuAt(r)}%4.1f  " +
            f"${s.drift}%4.1f%%  ${if s.stateful then "yes" else "no"}%8s  " +
            f"${if ok then "YES" else "NO"}%8s  $why")
  println()

  val tested = services.filter(s => eligible(s)._1)
  val results = tested.map(s => s -> runTest(s))

  println("=== Step 3: the failover projection: one region is gone, half the fleet serves ===")
  println("  service          fleet  half  rps/inst  cpu%  p99ms  health")
  for s <- tested do
    val (cpu, p99) = project(s)
    val health = if p99 > P99Ceiling then "STOP" else "ok"
    println(f"  ${s.name}%-15s  ${s.fleet}%5d  ${s.half}%4d  ${s.rps / s.half}%8.1f  " +
            f"$cpu%4.1f  $p99%5.0f  $health")
  println()

  println("=== Step 4: can the region absorb the failover? ===")
  println("  service          needs  has  cpu@half  verdict")
  for (s, (needed, _)) <- results do
    val (cpu, _) = project(s)
    val verdict =
      if needed < s.half then "PASS - headroom left"
      else if cpu <= 85.0 then "MARGINAL - over the target, under saturation"
      else "FAIL - saturates, requests queue"
    println(f"  ${s.name}%-15s  $needed%5d  ${s.half}%3d  $cpu%8.1f  $verdict")
  println()
  println("  cpu% series per iteration (for the chart):")
  for (s, (_, cpus)) <- results do
    println(f"    ${s.name}%-15s  " + cpus.map(c => f"$c%.1f").mkString(" "))
```

Run it with `python3 dojo/engine/run_lab.py 2026-12-31-2` (or `scala Lab.scala` on your Mac). The
real output:

```text
=== Step 1: the Eligibility Validator, run just before each test ===
  service          fleet     rps  rps/inst  cpu%  drift  stateful  eligible  reason
  trip-pricing        48    1440      30.0  35.2   2.1%        no       YES  capacity and traffic stable
  checkout            40    1200      30.0  39.6   3.4%        no       YES  capacity and traffic stable
  driver-location     90    3600      40.0  65.6   1.8%        no       YES  capacity and traffic stable
  payments-ledger     24     480      20.0  31.0   1.4%       yes        NO  stateful: shifting traffic does not reproduce the load

=== trip-pricing: ramp to 75.0% CPU, then hold ===
   it  phase  serving  rps/inst   cpu%     err       P       I       D   adj_pp  p99ms
    0   ramp       48      30.0   35.2    39.9   13.95    0.00    0.00   -13.95     31
    1   ramp       41      35.1   40.9    34.1   11.93    0.00   -1.73   -10.19     34
    2   ramp       36      40.0   46.6    28.4    9.94    0.00   -1.70    -8.24     37
    3   ramp       32      45.0   52.6    22.4    7.84    0.00   -1.80    -6.05     42
    4   ramp       30      48.0   56.3    18.7    6.56    0.00   -1.10    -5.45     46
    5   ramp       27      53.3   63.0    12.0    4.22    0.00   -2.01    -2.21     54
    6   ramp       26      55.4   65.6     9.4    3.30    0.00   -0.79    -2.51     58
    7   ramp       25      57.6   68.5     6.5    2.29    0.13   -0.86    -1.56     63
    8   ramp       24      60.0   71.6     3.4    1.19    0.20   -0.94    -0.44     70
    9   ramp       24      60.0   71.6     3.4    1.19    0.27    0.00    -1.46     70
   10   ramp       23      62.6   75.1    -0.1   -0.02    0.27   -1.04     0.80     80
   11   hold       23      64.5   77.6    -2.6   -0.91    0.21   -0.76     1.45     89
   12   hold       24      58.8   70.0     5.0    1.74    0.31    2.27    -3.00     67
   13   hold       23      65.1   78.4    -3.4   -1.20    0.24   -2.53     3.00     93
   14   hold       24      60.6   72.4     2.6    0.91    0.30    1.81    -3.00     72
   15   hold       23      60.7   72.6     2.4    0.85    0.35   -0.05    -1.15     73
  -> target load held on a median of 23 of 48 instances (48% of the fleet)

=== checkout: ramp to 75.0% CPU, then hold ===
   it  phase  serving  rps/inst   cpu%     err       P       I       D   adj_pp  p99ms
    0   ramp       40      30.0   39.6    35.4   12.39    0.00    0.00   -12.39     33
    1   ramp       35      34.3   45.0    30.0   10.50    0.00   -1.62    -8.89     36
    2   ramp       31      38.7   50.7    24.3    8.50    0.00   -1.71    -6.79     41
    3   ramp       29      41.4   54.2    20.8    7.27    0.00   -1.06    -6.21     44
    4   ramp       26      46.2   60.7    14.3    5.01    0.00   -1.93    -3.08     51
    5   ramp       25      48.0   63.2    11.8    4.12    0.00   -0.76    -3.00     54
    6   ramp       24      50.0   66.0     9.0    3.15    0.00   -0.84    -2.31     59
    7   ramp       23      52.2   69.1     5.9    2.08    0.12   -0.92    -1.28     65
    8   ramp       22      54.5   72.4     2.6    0.89    0.17   -1.02    -0.05     73
    9   ramp       22      54.5   72.4     2.6    0.89    0.22    0.00    -1.11     73
   10   ramp       22      54.5   72.4     2.6    0.89    0.27    0.00    -1.17     73
   11   ramp       21      57.1   76.2    -1.2   -0.42    0.25   -1.13     1.30     84
   12   hold       22      56.2   74.8     0.2    0.07    0.25    0.42    -0.74     79
   13   hold       22      53.5   70.9     4.1    1.44    0.33    1.18    -2.95     69
   14   hold       21      59.4   79.6    -4.6   -1.59    0.24   -2.60     3.00     98
   15   hold       22      55.1   73.2     1.8    0.62    0.28    1.90    -2.79     75
   16   hold       21      55.4   73.7     1.3    0.45    0.30   -0.15    -0.61     76
  -> target load held on a median of 22 of 40 instances (55% of the fleet)

=== driver-location: ramp to 75.0% CPU, then hold ===
   it  phase  serving  rps/inst   cpu%     err       P       I       D   adj_pp  p99ms
    0   ramp       90      40.0   65.6     9.4    3.29    0.00    0.00    -3.00     58
    1   ramp       87      41.4   67.9     7.1    2.47    0.14   -0.70    -1.92     62
    2   ramp       86      41.9   68.7     6.3    2.19    0.27   -0.25    -2.21     64
    3   ramp       84      42.9   70.4     4.6    1.59    0.36   -0.51    -1.44     68
    4   ramp       82      43.9   72.2     2.8    0.96    0.41   -0.54    -0.84     72
    5   ramp       82      43.9   72.2     2.8    0.96    0.47    0.00    -1.43     72
    6   ramp       80      45.0   74.2     0.8    0.30    0.48   -0.57    -0.21     77
    7   hold       80      46.4   76.5    -1.5   -0.53    0.45   -0.71     0.78     85
    8   hold       81      43.6   71.6     3.4    1.17    0.52    1.46    -3.00     71
    9   hold       78      48.0   79.4    -4.4   -1.55    0.43   -2.33     3.00     97
   10   hold       81      44.9   74.0     1.0    0.37    0.45    1.64    -2.46     77
   11   hold       79      44.2   72.8     2.2    0.78    0.50    0.36    -1.64     73
  -> target load held on a median of 80 of 90 instances (89% of the fleet)

=== Step 3: the failover projection: one region is gone, half the fleet serves ===
  service          fleet  half  rps/inst  cpu%  p99ms  health
  trip-pricing        48    24      60.0  71.6     70  ok
  checkout            40    20      60.0  80.4    102  ok
  driver-location     90    45      80.0  100.0   2000  STOP

=== Step 4: can the region absorb the failover? ===
  service          needs  has  cpu@half  verdict
  trip-pricing        23   24      71.6  PASS - headroom left
  checkout            22   20      80.4  MARGINAL - over the target, under saturation
  driver-location     80   45     100.0  FAIL - saturates, requests queue

  cpu% series per iteration (for the chart):
    trip-pricing     35.2 40.9 46.6 52.6 56.3 63.0 65.6 68.5 71.6 71.6 75.1 77.6 70.0 78.4 72.4 72.6
    checkout         39.6 45.0 50.7 54.2 60.7 63.2 66.0 69.1 72.4 72.4 72.4 76.2 74.8 70.9 79.6 73.2 73.7
    driver-location  65.6 67.9 68.7 70.4 72.2 72.2 74.2 76.5 71.6 79.4 74.0 72.8
```

### Reading the output

**The columns.** `serving` is how many instances currently receive traffic — the controller's only
actuator, lower means hotter. `rps/inst` is the offered load each of those instances carries.
`cpu%` is the measurement the loop closes on; `err = 75 − cpu%`, so a positive error means *not
hot enough yet* and the loop will shrink the serving set further. `P`, `I` and `D` are the three
contributions to the controller's output, in CPU-points-turned-into-percentage-points; `adj_pp`
is `−(P + I + D)` after the safety clamp, applied to the *next* iteration's share. `p99ms` is the
health monitor's tail-latency signal — lower is better, and 250 ms stops the test. In the summary,
`needs` is the instance count that actually held the target and `has` is what a region loss
leaves: `needs < has` is the only comfortable result.

Tracing `trip-pricing` iteration 8, digits shown:

| quantity | arithmetic | value |
|---|---|---|
| rps/inst | 1440 ÷ 24 | 60.0 |
| cpu% | 5.0 + 0.90 × 60.0 + 0.0035 × 60.0² = 5.0 + 54.0 + 12.6 | 71.6 |
| err | 75.0 − 71.6 | 3.4 |
| P | 0.35 × 3.4 | 1.19 |
| I | 0.02 × (6.548 + 3.4) = 0.02 × 9.948 | 0.199 |
| D | 0.30 × (3.4 − 6.548) = 0.30 × (−3.148) | −0.944 |
| adj_pp | −(1.19 + 0.199 − 0.944) | −0.44 |

The integral holds only 9.948 because of the anti-windup rule: errors above 8 points are not
accumulated, so the ramp is driven by P and braked by D, and I only starts to matter near the
target. And notice what −0.44 percentage points buys: 48 × 0.0044 = 0.21 of an instance, so
iteration 9 still serves 24. One more sub-instance nudge later, the share crosses the rounding
boundary and iteration 10 serves 23, where CPU reaches 75.1 and the hold phase begins.

**Verdict:** the loop converged from 35.2% to 75.1% CPU in eleven iterations without overshooting
into the health monitor's stop condition, which is what a correctly damped controller looks like.

The hold phase is the part worth staring at. Offered traffic moves by a few percent per iteration
and the controller is always one measurement behind it, so CPU oscillates in a band around the
target instead of sitting on it; `trip-pricing` swings between 70.0 and 78.4. The median serving
count over the hold iterations is the answer the test reports.

**Verdict:** the loop holds a band, not a point. That is why Uber's results are read as "this
service held the target load for the duration", not "this service runs at exactly 75%".

The projection and the decision, side by side:

| service | fleet | needs (test) | has (region loss) | rps/inst at half | cpu% at half | p99 ms at half | verdict |
|---|---|---|---|---|---|---|---|
| trip-pricing | 48 | 23 | 24 | 60.0 | 71.6 | 70 | PASS — headroom left |
| checkout | 40 | 22 | 20 | 60.0 | 80.4 | 102 | MARGINAL — over the target, under saturation |
| driver-location | 90 | 80 | 45 | 80.0 | 100.0 | 2000 | FAIL — saturates, requests queue |

![CPU at half the fleet for three services, against the 75% load target](assets/2026-12-31-2-chart-2.png)

*Figure 4: what the failover projection says — one service under the target, one over it, one
pinned at 100% CPU. Generated from the lab's Step 3 table. Source: the lab in this lesson.*

**Verdict:** three services, three different answers, and none of them is visible on a normal
dashboard where all three sit between 35% and 66% CPU. `driver-location` is the dangerous one: it
is the *most* utilised service in normal operation, it has the least room to be squeezed, and at
half the fleet it saturates and its p99 goes to 2000 ms — the health monitor would stop a test
that tried to take it there, which is itself the finding.

### Cause → consequence

1. **Cause** — capacity plans are linear (`twice the load, twice the CPU`) while real services
   have a super-linear CPU curve, and nobody measures the curve above today's operating point.
2. **Mechanism** — concentrating live traffic onto fewer instances walks the service up its own
   curve in production, with the service's real request mix, data sizes and cache behaviour, and
   a controller holds it there long enough to be believed.
3. **Consequence** — the test produces a number nobody had: the instance count needed to carry
   the failover load. Compared with what a region loss leaves, it sorts services into pass,
   marginal and fail — Uber's own run of this found "39 critical services that would have been
   unable to handle predicted failover load" (Mena, He and Cai, *How Uber Validates Failover
   Resilience In Production*, 2026-12-03,
   https://www.uber.com/us/en/blog/validating-production-failovers/).
4. **In practice** — when you are asked to approve a DR story, ask what measured the surviving
   region's capacity. If the answer is a spreadsheet, the cheapest counter-proposal is this one:
   shift live traffic onto half the instances of one stateless service, behind an eligibility
   gate and a monitor that can stop it, and read the CPU. And hold the limit in mind — the method
   does not reach the stateful tier, which is usually where the original incident started.

## Self-check

1. Muttloader generates no synthetic load at all. What does it do instead, and why does that make
   the result more trustworthy than a staging load test?
   <details><summary>Answer</summary>It shifts the service's own live traffic onto fewer healthy
   instances through the mesh load balancer, so each serving instance carries the per-instance
   load it would see after a region loss: "At the core of Muttloader is a traffic shifter driven
   by a PID (proportional-integral-derivative) controller." (Mena, He and Cai, 2026-12-03,
   https://www.uber.com/us/en/blog/validating-production-failovers/). The requests are real, so
   the request mix, payload sizes, data distribution and cache hit rates are real — the things a
   synthetic generator has to guess and usually gets wrong in the optimistic direction.</details>
2. In the lab, `driver-location` is the most utilised service at rest (65.6% CPU) and the one the
   controller barely moved — it held the target on 80 of 90 instances. Why is that combination the
   warning sign, and what did the projection say?
   <details><summary>Answer</summary>Holding the target on 80 of 90 instances means the service
   has about 11% of its fleet in headroom — it cannot be squeezed because it is already near its
   target load. A region loss removes 50%, not 11%: at 45 instances each one carries 80.0 rps,
   CPU pins at 100.0% and modelled p99 reaches 2000 ms, so the verdict is FAIL. The general rule:
   the gap between what the test could squeeze and what a failover would remove *is* the risk, and
   a high resting utilisation shrinks the first number while leaving the second untouched.</details>
3. The incident that motivated this work was a database failover, yet Muttloader cannot validate
   databases. What exactly is the assumption that breaks, and what follows for how you read Uber's
   results?
   <details><summary>Answer</summary>The method assumes any instance can serve any request, so
   traffic can be redistributed freely: "Stateful systems like our storage layers break this
   assumption …" and "… directly validating stateful systems remains an open challenge." (Mena, He
   and Cai, 2026-12-03, https://www.uber.com/us/en/blog/validating-production-failovers/). A
   storage instance owns a shard or a replica, so routing its requests elsewhere changes
   correctness, not just load. So the 2,000 tests a month and the 39 services found cover the
   stateless tier; the premise that the surviving region's *data* layer can absorb the write and
   read volume is still untested by this system.</details>

## Sources

- [How Uber Validates Failover Resilience In Production](https://www.uber.com/us/en/blog/validating-production-failovers/) — Johan Mena, Tony He and Jingyu Cai (Uber Engineering), 3 December 2026 — the primary source: the motivating Delivery-database incident, the traffic-shifter-plus-PID design, the two operator inputs, the Eligibility Validator and health monitor, the Muttley mesh shift, the 2,000 tests per month on close to 500 services, the 39 critical services found before the 2025 holiday peak, the compute savings from smaller autoscaler buffers, and the stated limit on stateful systems; every quoted passage in this lesson comes from it; accessed 2026-12-31.
- [Uber Automates Production Failover Testing to Strengthen Service Resilience](https://www.infoq.com/news/2026/12/uber-failover-testing/) — Craig Risi, InfoQ, 28 December 2026 — the news item that surfaced the Uber post; its text could not be reproduced verbatim by the fetcher, so nothing here is quoted from it and every claim above is taken from the Uber post directly; accessed 2026-12-31.

Related in your knowledge base: `25-software-architecture/high-availability-is-not-resilience-the-tls-upgrade-that.md` and `19-observability-and-oncall/slos-and-error-budgets.md`.

## Next on this track
Fresh lessons sit outside the ladder; next on Software architecture & design: **Documenting architecture I — the C4 model** (rung 9 of 20, Intermediate).
