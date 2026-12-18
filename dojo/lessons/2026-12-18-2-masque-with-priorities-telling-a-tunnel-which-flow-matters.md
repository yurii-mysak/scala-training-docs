---
id: 2026-12-18-2
date: 2026-12-18
day: 60
slot: fresh
track: fresh
domain: networking
rung: null
level: A
title: 'MASQUE with priorities: telling a tunnel which flow matters'
est_min: 25
files_to: 10-networking
status: sent
sent_at: 2026-12-18T07:05:26Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources: []
---
# MASQUE with priorities: telling a tunnel which flow matters

> Fresh · Networking, modern · Advanced · ~25 min · from today's feeds

## Why this matters
Yesterday APNIC published Daniel Petri's write-up of an ANRW 2026 paper (Petri, Holzinger, Kempf, Gallenmüller and Carle, Technical University of Munich) on a MASQUE relay that schedules the flows inside a tunnel because the client told it which ones matter.
It is the moment a VPN-shaped tunnel stops being a dumb pipe: the carried protocol is untouched, yet each tunnelled flow gets a priority and a reliability setting negotiated with the relay.
Twenty-five minutes is worth it because the mechanism — a cheap hint from the party that knows intent, consumed by the party that owns the bottleneck — is the same move you make in an Akka Stream fan-in, and the failure modes transfer.

## Primer
QUIC is a transport that runs over UDP and multiplexes many independent byte streams inside one encrypted connection. A **QUIC stream** is "a lightweight, ordered byte-stream abstraction" (RFC 9000 §2): what you write arrives in order, so endpoints "MUST be able to deliver stream data to an application as an ordered byte stream" (RFC 9000 §2.2). That ordering guarantee is what creates **head-of-line blocking** — a single lost packet forces the receiver to hold every later byte until the retransmission fills the gap. QUIC's contribution is to confine that stall: "QUIC does not provide any means of ensuring ordering between bytes on different streams" (RFC 9000 §2), so stream B is delivered while stream A is still waiting for its missing packet.

A **QUIC datagram** is the opposite bargain, defined by the DATAGRAM frame extension. Datagram frames "are not retransmitted upon loss detection" (RFC 9221 §5.2) and "do not provide any explicit flow control signaling" (RFC 9221 §5.3), but they still "employ the QUIC connection's congestion controller" (RFC 9221 §5.4). No ordering, no retransmission, no head-of-line blocking — a lost datagram is simply gone, which is right for carrying someone else's UDP.

A **CONNECT-UDP proxy** is a tunnel assembled from those parts. The client opens an HTTP request in which the `:method` pseudo-header is `CONNECT` and the `:protocol` pseudo-header is `connect-udp` (RFC 9298 §3.4), naming the destination through a URI template that "MUST contain the two variables `target_host` and `target_port`" (RFC 9298 §2). Once the proxy answers 2xx, "UDP packets are encoded using HTTP Datagrams with the Context ID field set to zero" (RFC 9298 §5), carrying "the unmodified payload of a UDP packet". One HTTP request has become one UDP flow's tunnel.

## The idea

**MASQUE** is the IETF's umbrella for proxying traffic inside HTTP/3: CONNECT-UDP (RFC 9298) for UDP flows, CONNECT-IP for IP packets, HTTP Datagrams and the Capsule Protocol (RFC 9297) underneath both. Petri's starting point: it is normally used as a VPN and nothing more:

> "it allows us to transparently send User Datagram Protocol (UDP), IP, and even Ethernet frames over HTTP/3."
> — Daniel Petri, *Prioritizing MASQUE flows with client-relay cooperation*, 17 December 2026, https://blog.apnic.net/2026/12/17/prioritizing-masque-flows-with-client-relay-cooperation/

Because the outer connection is QUIC, everything QUIC can do — congestion control, loss recovery, scheduling — becomes available to traffic that knows nothing about QUIC: a tunnelled UDP flow can get retransmission it never asked for, or a priority its own protocol lacks.

```mermaid
flowchart TD
  C["Client app: nine UDP flows in three priority classes"] --> P["Priority field per flow: u=0, u=3, u=6 plus the incremental flag"]
  P --> R["CONNECT-UDP requests 1..9, one HTTP/3 request stream each"]
  R --> OUT["One outer QUIC connection, client to relay"]
  OUT --> REL["MASQUE relay: EPS scheduler decides which flow gets the next bytes"]
  REL --> SEL{"Per-flow carriage chosen by the client"}
  SEL -- "unreliable" --> DG["QUIC DATAGRAM frames: no retransmission"]
  SEL -- "reliable" --> ST["QUIC streams: ordered, retransmitted"]
  DG --> SRV["Target servers, reached over the relay-server link"]
  ST --> SRV
```
*Figure 1: how the client's intent reaches the relay, and the two ways the relay can carry each flow. Source: mechanism drawn from Petri, 17 December 2026, https://blog.apnic.net/2026/12/17/prioritizing-masque-flows-with-client-relay-cooperation/*

### Signalling intent: urgency and incremental

The signalling channel already exists in HTTP:

> "We convey cross-layer scheduling intent using the Extensible Prioritization Scheme (EPS) for HTTP."
> — Daniel Petri, *Prioritizing MASQUE flows with client-relay cooperation*, 17 December 2026, https://blog.apnic.net/2026/12/17/prioritizing-masque-flows-with-client-relay-cooperation/

The **Extensible Prioritization Scheme (EPS)** is RFC 9218: a `priority` header field, an HTTP structured-fields dictionary with two parameters. **Urgency** (`u`) is an integer "between 0 and 7 inclusive, in descending order of priority", default 3 (RFC 9218 §4.1) — 0 is the most urgent. **Incremental** (`i`) is a boolean that "indicates if an HTTP response can be processed incrementally", default "`false` (`0`)" (RFC 9218 §4.2); a true boolean is written as the bare key, so `i` means true and absence false. Parsing it is three lines:

```scala
// file: Lab.scala
@main def prio(): Unit =
  def parse(h: String): (Int, Boolean) =
    val ps = h.split(",").map(_.trim).filter(_.nonEmpty)
    val u = ps.collectFirst { case s"u=$v" => v.toInt }.getOrElse(3)
    (u, ps.contains("i") || ps.contains("i=?1"))
  for h <- List("", "u=0", "u=2, i", "i", "u=7") do
    val (u, inc) = parse(h)
    val q = "\"" + h + "\""
    println(f"priority: $q%-10s -> urgency=$u%d  incremental=$inc")
```

```text
priority: ""         -> urgency=3  incremental=false
priority: "u=0"      -> urgency=0  incremental=false
priority: "u=2, i"   -> urgency=2  incremental=true
priority: "i"        -> urgency=3  incremental=true
priority: "u=7"      -> urgency=7  incremental=false
```

An empty field is not an error: it means `u=3, i=false` (RFC 9218 §4.1, §4.2), so every flow has a priority whether anyone set one or not. And `i` alone changes how same-urgency flows are served without touching urgency.

What the relay does with them is RFC 9218 §10, "Server Scheduling": across urgency levels, lower value first; within one level, the flag decides. "Incremental responses of the same urgency SHOULD be served by sharing bandwidth among them" (RFC 9218 §10), whereas non-incremental ones are served "in ascending order of the stream ID" (RFC 9218 §10) — one at a time, in request order. Two equal-urgency flows show the whole difference:

```scala
// file: Lab.scala
@main def twoflows(): Unit =
  val bytes = 1048576.0                  // 1 MiB per flow
  val perMs = 6250.0                     // 50 Mbps = 6250 bytes per millisecond
  def finish(incremental: Boolean): (Double, Double) =
    if incremental then
      val both = 2.0 * bytes / perMs     // same urgency, bandwidth shared
      (both, both)
    else (bytes / perMs, 2.0 * bytes / perMs)
  for inc <- List(false, true) do
    val (a, b) = finish(inc)
    println(f"incremental=$inc%-5s  A done at $a%7.1f ms   B done at $b%7.1f ms")
```

```text
incremental=false  A done at   167.8 ms   B done at   335.5 ms
incremental=true   A done at   335.5 ms   B done at   335.5 ms
```

Both rows do the same total work — 2 MiB at 6,250 bytes per millisecond is 335.5 ms — but the flag decides who waits. Non-incremental finishes A in half the time; incremental finishes both together. Neither is better in the abstract: it depends on whether a half-delivered flow is worth anything.

### Choosing reliability per flow

The second half of the contract is carriage. HTTP Datagrams are "a convention for conveying bidirectional and potentially unreliable datagrams inside an HTTP connection" (RFC 9297 §2), riding in HTTP/3 inside QUIC DATAGRAM frames tagged with a Quarter Stream ID (RFC 9297 §2.1). Alongside them the **Capsule Protocol** is the reliable channel on the same request, which "allows endpoints to reliably communicate request-related information end-to-end" (RFC 9297 §3), formatted as "a sequence of type-length-value tuples" whose first field is the capsule type, a variable-length integer (RFC 9297 §3.2). That type field is the hook:

> "We repurpose the Capsule Protocol header value so that a client can selectively control whether a flow is reliably sent,"
> — Daniel Petri, *Prioritizing MASQUE flows with client-relay cooperation*, 17 December 2026, https://blog.apnic.net/2026/12/17/prioritizing-masque-flows-with-client-relay-cooperation/

Reliability becomes a per-flow choice of the client, not a property of the tunnel: as datagrams a flow keeps UDP's semantics end to end; as capsules on a QUIC stream it gets retransmission and ordering across the constrained hop, at the price of head-of-line blocking inside that flow.

### What was measured, and what was not

The testbed is small and asymmetric:

> "CONNECT-UDP requests are used to establish nine parallel end-to-end HTTP/3 connections within a shared outer one."
> — Daniel Petri, *Prioritizing MASQUE flows with client-relay cooperation*, 17 December 2026, https://blog.apnic.net/2026/12/17/prioritizing-masque-flows-with-client-relay-cooperation/

> "The client-relay path is artificially constrained to 50Mbps and 5ms round-trip time"
> — Daniel Petri, *Prioritizing MASQUE flows with client-relay cooperation*, 17 December 2026, https://blog.apnic.net/2026/12/17/prioritizing-masque-flows-with-client-relay-cooperation/

```mermaid
flowchart TD
  CL["Client: nine CONNECT-UDP flows, three priority groups of three"]
  CL -- "50 Mbps, 5 ms RTT: the bottleneck" --> RL["MASQUE relay running noq, with EPS scheduling added"]
  RL -- "10 Gbps, 10 ms RTT" --> SV["Origin server, nine end-to-end HTTP/3 connections"]
  SV --> F["Each flow fetches a 1 MB file"]
```
*Figure 2: the paper's testbed, redrawn. Adapted from Petri, Prioritizing MASQUE flows with client-relay cooperation, https://blog.apnic.net/2026/12/17/prioritizing-masque-flows-with-client-relay-cooperation/*

Those nine flows form low, medium and high priority groups of three, each fetching a 1 MB file; the relay-server link is 10 Gbps at 10 ms RTT, and EPS scheduling was added to the noq QUIC implementation (Petri, 17 December 2026). The result is qualitative:

> "When the client asks the relay to reliably schedule flows, end-to-end completion times reflect each flow's priority."
> — Daniel Petri, *Prioritizing MASQUE flows with client-relay cooperation*, 17 December 2026, https://blog.apnic.net/2026/12/17/prioritizing-masque-flows-with-client-relay-cooperation/

Read it narrowly: the post reports the direction of the effect and publishes **no completion-time numbers**. Every number below comes from a simulator written here, not from the paper.

### Trade-offs, failure modes, and when not to do this

The trade-off the post names: reliable delivery needs the incremental flag, because without it same-urgency flows are served one at a time (RFC 9218 §10) and a stalled leader blocks its peers. With it, reliable mode approximates the forwarding behaviour of the unreliable case — `i` buys back the fairness strict ordering removes. The post says little about overhead, so the relay's CPU and latency cost is an open question.

Three failure modes. EPS is a *hint*: RFC 9218 §10 is written with SHOULD, so a relay may ignore it — and one that honours it trusts the client's self-declared urgency, which with many tenants invites everything to be marked `u=0`. Priority only acts at a bottleneck, and the client cannot see where the bottleneck is. Low-urgency flows are starved by construction: a long `u=0` transfer indefinitely delays `u=6`.

Use this when one party knows intent and the other owns the queue: a relay in front of a constrained uplink carrying heterogeneous flows — interactive traffic, telemetry, bulk sync. Not when flows are homogeneous (priority between equals is noise), when the bottleneck is not the hop you control, or when the carried protocol has its own scheduler you would be fighting from outside. The post closes in the same spirit: a proof-of-concept relay on a public Mini PC, used from an Apple laptop as a VPN alternative, restricted to post-quantum hybrid key exchanges against "harvest now, decrypt later" capture (Petri, 17 December 2026).

## Lab

**The question: what do `urgency` and `incremental` actually do to per-flow completion times, on the paper's own flow mix and bottleneck?**

The post publishes no completion-time figures, so this lab does not reproduce its measurements. It reproduces the *scheme*: a simulator of the RFC 9218 scheduling rules over the paper's setup — nine 1 MiB flows in three urgency groups, a 50 Mbps client-relay link at 5 ms RTT. Every number below is my arithmetic, labelled as such.

### Step 1 — the model, and what it leaves out

Four constants carry the model. 50 Mbps is 50,000,000 / 8 / 1,000 = **6,250 bytes per millisecond**; each flow needs 1 MiB = **1,048,576 bytes**; the client-relay RTT is **5 ms**, added once to every completion as the request's round trip; and the simulation advances in **1 ms rounds**, so completion times are reported at millisecond granularity. Left out on purpose: congestion-control ramp-up, loss, the 10 Gbps relay-server hop (not the bottleneck), and per-packet overhead. What remains is the scheduler, which is what the lesson is about.

### Step 2 — one scheduler, three policies

The three policies differ in exactly one function: which flows are eligible for the next byte, and in what order.

```scala
// file: Lab.scala
// A simulation of EPS (RFC 9218) scheduling on a MASQUE relay's bottleneck link.
// Nine 1 MiB flows, three urgency groups, 50 Mbps / 5 ms RTT. My model, not the paper's data.

@main def lab(): Unit =
  val n          = 9
  val flowBytes  = 1048576.0            // 1 MiB per flow, as in the paper's setup
  val bytesPerMs = 6250.0               // 50 Mbps = 50_000_000 / 8 / 1000 bytes per ms
  val rttMs      = 5.0                  // client-relay round-trip time
  val urgency    = Vector(0, 0, 0, 3, 3, 3, 6, 6, 6)   // 0 = highest (RFC 9218 section 4.1)

  // One round of service: hand `budget` bytes to `group`, equal shares, surplus re-split.
  def serve(group: Seq[Int], budget: Double, left: Array[Double]): Double =
    var b = budget
    var needy = group.filter(i => left(i) > 0.0)
    while b > 1e-9 && needy.nonEmpty do
      val share = b / needy.size
      var used = 0.0
      for i <- needy do
        val give = math.min(share, left(i))
        left(i) -= give
        used += give
      b -= used
      needy = needy.filter(i => left(i) > 0.0)
    b

  // Who may be served, in what order: the only thing the three policies disagree about.
  def groups(policy: String, active: Seq[Int]): Seq[Seq[Int]] = policy match
    case "fair"   => Seq(active)                                      // one group: all share
    case "strict" => active.sortBy(i => (urgency(i), i)).map(Seq(_))   // one flow at a time
    case _        => active.groupBy(urgency).toSeq.sortBy(_._1).map(_._2.sorted)

  def run(policy: String, trace: Set[Int]): Vector[Double] =
    val left = Array.fill(n)(flowBytes)
    val done = Array.fill(n)(0.0)
    var round = 0
    while left.exists(_ > 0.0) do
      round += 1
      var budget = bytesPerMs
      for g <- groups(policy, (0 until n).filter(i => left(i) > 0.0)) if budget > 1e-9 do
        budget = serve(g, budget, left)
      for i <- 0 until n if left(i) <= 0.0 && done(i) == 0.0 do done(i) = rttMs + round
      if trace(round) then
        val kib = (0 until n).map(i => f"${(flowBytes - left(i)) / 1024.0}%7.0f").mkString(" ")
        println(f"  round $round%5d ms  delivered KiB per flow: $kib")
    println(f"  all nine flows drained after $round%d rounds of 1 ms")
    done.toVector

  val policies = List(
    ("fair",   "(a) no priorities: all nine share the link"),
    ("strict", "(b) urgency only, incremental=false"),
    ("shared", "(c) urgency with incremental=true"))
  val trace = Set(1, 250, 504, 1007, 1510)
  val results = policies.map { (p, label) =>
    println(label)
    val d = run(p, trace)
    println()
    (p, d)
  }

  println("flow  urgency |  fair-share  |  urgency i=0  |  urgency i=1   (completion, ms)")
  for i <- 0 until n do
    val row = results.map(_._2(i))
    println(f"  f${i + 1}%d       ${urgency(i)}%d    | ${row(0)}%9.1f    | ${row(1)}%11.1f   | ${row(2)}%11.1f")
  for (p, d) <- results do
    val hi = (0 to 2).map(d).sum / 3.0
    val lo = (6 to 8).map(d).sum / 3.0
    println(f"$p%-7s mean completion: high urgency $hi%8.1f ms   low urgency $lo%8.1f ms")
```

### Step 3 — run it

```text
$ python3 dojo/engine/run_lab.py 2026-12-18-2
(a) no priorities: all nine share the link
  round     1 ms  delivered KiB per flow:       1       1       1       1       1       1       1       1       1
  round   250 ms  delivered KiB per flow:     170     170     170     170     170     170     170     170     170
  round   504 ms  delivered KiB per flow:     342     342     342     342     342     342     342     342     342
  round  1007 ms  delivered KiB per flow:     683     683     683     683     683     683     683     683     683
  round  1510 ms  delivered KiB per flow:    1024    1024    1024    1024    1024    1024    1024    1024    1024
  all nine flows drained after 1510 rounds of 1 ms

(b) urgency only, incremental=false
  round     1 ms  delivered KiB per flow:       6       0       0       0       0       0       0       0       0
  round   250 ms  delivered KiB per flow:    1024     502       0       0       0       0       0       0       0
  round   504 ms  delivered KiB per flow:    1024    1024    1024       4       0       0       0       0       0
  round  1007 ms  delivered KiB per flow:    1024    1024    1024    1024    1024    1024       2       0       0
  round  1510 ms  delivered KiB per flow:    1024    1024    1024    1024    1024    1024    1024    1024    1024
  all nine flows drained after 1510 rounds of 1 ms

(c) urgency with incremental=true
  round     1 ms  delivered KiB per flow:       2       2       2       0       0       0       0       0       0
  round   250 ms  delivered KiB per flow:     509     509     509       0       0       0       0       0       0
  round   504 ms  delivered KiB per flow:    1024    1024    1024       1       1       1       0       0       0
  round  1007 ms  delivered KiB per flow:    1024    1024    1024    1024    1024    1024       1       1       1
  round  1510 ms  delivered KiB per flow:    1024    1024    1024    1024    1024    1024    1024    1024    1024
  all nine flows drained after 1510 rounds of 1 ms

flow  urgency |  fair-share  |  urgency i=0  |  urgency i=1   (completion, ms)
  f1       0    |    1515.0    |       173.0   |       509.0
  f2       0    |    1515.0    |       341.0   |       509.0
  f3       0    |    1515.0    |       509.0   |       509.0
  f4       3    |    1515.0    |       677.0   |      1012.0
  f5       3    |    1515.0    |       844.0   |      1012.0
  f6       3    |    1515.0    |      1012.0   |      1012.0
  f7       6    |    1515.0    |      1180.0   |      1515.0
  f8       6    |    1515.0    |      1348.0   |      1515.0
  f9       6    |    1515.0    |      1515.0   |      1515.0
fair    mean completion: high urgency   1515.0 ms   low urgency   1515.0 ms
strict  mean completion: high urgency    341.0 ms   low urgency   1347.7 ms
shared  mean completion: high urgency    509.0 ms   low urgency   1515.0 ms
```

### Reading the output

The trace lines are progress snapshots: at the named millisecond, how many KiB of each flow's 1,024 KiB have been delivered. Flows are listed left to right, f1 to f9; f1–f3 carry `u=0`, f4–f6 `u=3`, f7–f9 `u=6`. More KiB earlier is better for that flow, and the whole point is that the three policies move KiB between flows without changing the total.

| round | (a) fair share | (b) urgency, i=0 | (c) urgency, i=1 |
|---|---|---|---|
| 1 ms | 1 KiB on every flow | 6 KiB on f1 only | 2 KiB on f1–f3 |
| 250 ms | 170 KiB each | f1 done, f2 at 502 | f1–f3 at 509 each |
| 504 ms | 342 KiB each | f1–f3 done, f4 starting | f1–f3 done, f4–f6 starting |
| 1007 ms | 683 KiB each | f1–f6 done, f7 starting | f1–f6 done, f7–f9 starting |
| 1510 ms | all nine done | all nine done | all nine done |

Note the last row: every policy drains all nine flows after the same 1,510 rounds. Nothing about priority creates bandwidth.

**Verdict on the trace: the schedulers redistribute waiting, they do not reduce it — total transfer time is identical in all three, and the only question is who waits.**

The completion table is the result. Each cell is a flow's finish time in milliseconds, lower is better, and the 5 ms RTT is included in every cell. Trace one: under policy (b), f1 is the only flow served, so it needs 1,048,576 / 6,250 = 167.77 ms of link time; the round in which it finishes is round 168, and 168 + 5 = **173.0 ms**, which is the cell printed. Under (c), f1 shares with f2 and f3, so the group needs 3 × 1,048,576 / 6,250 = 503.3 ms, finishing in round 504, and 504 + 5 = **509.0 ms** for all three at once. Under (a), all nine share: 9 × 1,048,576 / 6,250 = 1,509.95 ms, round 1,510, plus 5 = **1,515.0 ms** for everybody.

![Per-flow completion times under three scheduling policies](assets/2026-12-18-2-chart-1.png)

*Figure 3: per-flow completion times from the three policies, in milliseconds. Source: generated from the lab output above (`python3 dojo/engine/run_lab.py 2026-12-18-2`); my simulation of the RFC 9218 scheme, not the paper's measurements.*

The chart shows what the sentence "completion times reflect each flow's priority" looks like as a shape. In (a) the bars are a flat wall at 1,515 ms. In (b) they form a staircase: every flow gets its own slot, and even within a priority group f1 beats f3 by 336 ms. In (c) they form three terraces: the group boundaries are preserved, the differences inside a group disappear, and the cost is that the first flow now finishes at 509 ms instead of 173 ms.

**Verdict on the completion table: urgency buys the high-priority group a 3× improvement (1,515 ms → 509 ms mean, policy (a) to (c)), and `incremental` chooses whether that gain is concentrated on one flow inside the group or spread evenly across all three.**

### Cause → consequence

1. **Cause.** The client knows which of its nine tunnelled flows it actually cares about; the relay owns the 50 Mbps queue where the waiting happens. The knowledge and the queue sit in different places.
2. **Mechanism.** EPS moves two bytes of knowledge across that gap: `u` picks a strict order between urgency levels, `i` picks sharing or sequencing within one level (RFC 9218 §4.1, §4.2, §10). The relay's scheduler reads them when deciding which flow gets the next bytes out of the bottleneck.
3. **Consequence.** Mean completion for the high-urgency group falls from 1,515 ms to 509 ms in my simulation, with no change in total transfer time (1,510 rounds in every policy) — the delay is moved onto the low-urgency flows, which finish no later than they would have under fair share only because they were already last.
4. **What it means in practice.** When you tunnel heterogeneous traffic through one constrained hop, scheduling is not a performance feature you add later: it is the only way the hop can tell a control message from a bulk sync. Spend your effort on honest urgency classes, pick `i` by asking whether a half-delivered flow has value, and remember that at a link with headroom the whole signal is a no-op.

## Self-check
1. A client marks two CONNECT-UDP flows `priority: u=2` and sends no `i` parameter, then wonders why the second flow sees nothing for 170 ms. What is happening, and which one-character change fixes it? <details><summary>Answer</summary>The incremental parameter defaults to `false` (RFC 9218 §4.2), and non-incremental responses of the same urgency are served in ascending stream-ID order, i.e. one after another (RFC 9218 §10). Flow 2 is queued behind flow 1 by design. Adding the bare key `i` to the priority field makes both incremental, and "Incremental responses of the same urgency SHOULD be served by sharing bandwidth among them" (RFC 9218 §10) — in the lab that turns 167.8 ms / 335.5 ms into 335.5 ms / 335.5 ms.</details>
2. Why can a MASQUE relay give a tunnelled UDP flow retransmission, and what does the client have to give up to get it? <details><summary>Answer</summary>Because the tunnel is HTTP/3 over QUIC, so each CONNECT-UDP request has both an unreliable carriage (HTTP Datagrams in QUIC DATAGRAM frames, which "are not retransmitted upon loss detection", RFC 9221 §5.2) and a reliable one (the Capsule Protocol on the request stream, RFC 9297 §3). Petri's change repurposes the capsule type so the client picks per flow. The price is the QUIC stream's ordering guarantee: lost bytes are retransmitted and later bytes wait for them, so head-of-line blocking reappears inside that flow — and if the flow is non-incremental it also blocks its same-urgency peers.</details>
3. Your relay sits in front of a 10 Gbps uplink that never runs above 20% utilisation. You add EPS priorities to your tunnelled flows. What improves? <details><summary>Answer</summary>Nothing measurable. Scheduling only decides who goes first when there is a queue; with headroom there is no queue to reorder, so urgency and incremental are inert. In the paper's testbed the effect appears precisely because the client-relay path "is artificially constrained to 50Mbps and 5ms round-trip time" (Petri, 17 December 2026), while the 10 Gbps relay-server link is not where the waiting happens. Priorities are worth adding before the bottleneck moves, not instead of capacity.</details>

## Sources
- [Prioritizing MASQUE flows with client-relay cooperation](https://blog.apnic.net/2026/12/17/prioritizing-masque-flows-with-client-relay-cooperation/) — Daniel Petri, APNIC Blog, 17 December 2026 — the lesson's subject: the claim that MASQUE can extend QUIC features to tunnelled flows, the use of EPS for cross-layer scheduling intent, the repurposed Capsule Protocol header value for per-flow reliability, the nine-flow testbed and its qualitative result; accessed 2026-12-18.
- [RFC 9218: Extensible Prioritization Scheme for HTTP](https://www.rfc-editor.org/rfc/rfc9218) — IETF, 2022 — §4.1 urgency (0–7, descending, default 3), §4.2 incremental (boolean, default false), §10 "Server Scheduling" (sharing bandwidth for incremental, ascending stream ID for non-incremental); the rules the lab simulates; accessed 2026-12-18.
- [RFC 9298: Proxying UDP in HTTP](https://www.rfc-editor.org/rfc/rfc9298.html) — IETF, 2022 — §2 URI template variables, §3.4 the `CONNECT` method and `connect-udp` protocol pseudo-headers, §5 UDP payloads in HTTP Datagrams with Context ID zero; the definition of a CONNECT-UDP proxy in the Primer; accessed 2026-12-18.
- [RFC 9297: HTTP Datagrams and the Capsule Protocol](https://www.rfc-editor.org/rfc/rfc9297.html) — IETF, 2022 — §2 and §2.1 HTTP Datagrams in QUIC DATAGRAM frames, §3 and §3.2 the Capsule Protocol as reliable type-length-value tuples on the request stream; the mechanism Petri repurposes; accessed 2026-12-18.
- [RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000.html) — IETF, 2021 — §2 streams as an ordered byte-stream abstraction with no ordering between streams, §2.2 ordered delivery to the application; the head-of-line blocking explanation in the Primer; accessed 2026-12-18.
- [RFC 9221: An Unreliable Datagram Extension to QUIC](https://www.rfc-editor.org/rfc/rfc9221.html) — IETF, 2022 — §5.2 no retransmission on loss, §5.3 no explicit flow control, §5.4 use of the connection's congestion controller; the datagram side of the reliability choice; accessed 2026-12-18.

Related in your knowledge base: `10-networking/Networking-NAT-DMZ-VPN.md` (tunnelling and VPN basics), `10-networking/what-really-happens-in-a-tcp-handshake-and-teardown.md` (the handshake QUIC replaces).

## Next on this track
Fresh lessons sit outside the ladder; next on Networking, modern: **Modern DNS: resolution path, DoH/DoT, DNSSEC, TTL games** (rung 8 of 16, Intermediate).
