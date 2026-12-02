---
id: 2026-12-02-2
date: 2026-12-02
day: 48
slot: fresh
track: fresh
domain: architecture
rung: null
level: I
title: 'Control plane off the hot path: how D1 scales to millions of databases'
est_min: 25
files_to: 25-software-architecture
status: sent
sent_at: 2026-12-02T07:11:38Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
- title: 'Under the hood, off the hot path: how D1 scales to millions of databases'
  url: https://blog.cloudflare.com/d1-control-plane
- title: Cloudflare Scales D1 Control Plane to Millions of Databases
  url: https://www.infoq.com/news/2026/11/cloudflare-d1-control-plane/
---
# Control plane off the hot path: how D1 scales to millions of databases

> Fresh · Software architecture & design · Intermediate · ~25 min · from today's feeds

## Why this matters

Cloudflare engineers David Laban and Lambros Petrou published *Under the hood, off the hot path: how D1 scales to millions of databases* on 2026-10-13 — slightly outside this course's usual 30-day freshness window but well inside the 90-day one; it surfaced today because InfoQ wrote it up on 2026-11-08.
It is a rare, concrete account of an architecture you will keep meeting: not one big database serving many tenants, but one small database *per* tenant, millions of them, where the hard problem is no longer query performance but the bookkeeping around the queries.
Every pattern in it — a metadata read that must never touch a central region, a per-entity heartbeat instead of a distributed transaction, a pre-aggregated counter instead of a hot row — maps directly onto things you already build with Akka cluster sharding and Postgres, and onto decisions you will be asked to approve as a Product Owner.

## Primer

This item sits above your current rung in architecture, so here are the four ideas it assumes, bridged from what you already know.

**Data plane and control plane.** Borrowed from networking. The *data plane* is the work the system exists to do — forwarding a packet, running a query — and it runs per request, at full volume. The *control plane* is the work that decides how the data plane behaves: creating and deleting resources, publishing routing tables, accounting, quota enforcement. The post draws the line explicitly for D1: "Data plane: any database query related request; should be as fast as possible and always at the edge." and "Control plane: any HTTP API operation or internal flows that run in response to a non-query user request" (Laban and Petrou, Cloudflare, 2026-10-13).

**Hot path.** The code a request must traverse before it can be answered. A component is "on the hot path" when every request depends on it; it then owns your latency floor and your availability. A component is "off the hot path" when it can be slow, lagging or briefly down without a query failing.

**Serverless / edge database.** The database runs in whichever of the provider's data centres is nearest the caller, you never provision an instance, and it is billed per use. D1 is Cloudflare's SQL version of that: one SQLite database per tenant, created by an API call.

**An actor-like single-instance object with its own storage.** Each D1 database is backed by a *Durable Object*: a globally unique, addressable object of which exactly one live instance exists at a time, pinned to one location, holding its own persistent storage, processing its messages one at a time. That is almost exactly an Akka cluster-sharded entity with persistence — unique entity id, single active instance, mailbox serialising access, private journal — except that the "cluster" is Cloudflare's whole edge and the entity's private store is a real SQLite file. Hold that analogy; the rest of the lesson leans on it.

## The idea

### One rule: nothing central on the query path

The post opens on the assumption it abandons — "Traditional database architecture assumes you have one or two big database clusters per application" — and the question that replaces it, "how do you scale the control plane for millions of databases" (Laban and Petrou, Cloudflare, 2026-10-13). D1's answer is one architectural rule:

> "The key principle for query endpoints is to avoid talking to Postgres or any other centralized single-region component."
> — David Laban and Lambros Petrou, *Under the hood, off the hot path: how D1 scales to millions of databases*, Cloudflare, 2026-10-13, https://blog.cloudflare.com/d1-control-plane

The resulting query path has three hops. An Edge API Worker authenticates, authorises, rate-limits, validates and resolves the database — "The Edge API Worker first tries to load the mapping from a D1 UUID to the database metadata from Workers KV." Then a router: "The Eyeball Worker is our proxy for all requests that need to be handled by the underlying D1 Durable Objects (DO)." Then the database itself — "The D1 Durable Object executes the SQL query and returns the result through Eyeball Worker to the Edge API Worker," — and the answer leaves the way it came (Laban and Petrou, Cloudflare, 2026-10-13). Postgres appears nowhere.

```mermaid
flowchart TD
  C["client: a SQL query over HTTP"]
  E["Edge API Worker: authenticate, authorize, rate-limit, validate"]
  K["Workers KV: D1 UUID to database metadata"]
  Y["Eyeball Worker: proxy to the owning Durable Object"]
  D["D1 Durable Object: one SQLite database, executes the SQL"]
  C --> E
  E --> K
  K -- "metadata, replicated to every edge" --> E
  E --> Y
  Y --> D
  D -- "result" --> Y
  Y -- "result" --> E
  E -- "response" --> C
  subgraph CP["control plane, deliberately off this path"]
    P["Postgres: transactional metadata"]
    Q["internal queue: usage deltas"]
    H["ClickHouse: analytics and billing truth"]
    S["scheduled jobs"]
  end
  D -. "usage, aggregated per edge server" .-> Q
  Q -. "batched writes" .-> P
  P -. "periodic snapshot" .-> H
  S -. "runs every second" .-> P
  D -. "heartbeat, every 30s plus jitter" .-> P
```

*Figure 1: the three-hop query path; dotted lines are control-plane components, off it. Source: Laban and Petrou, Cloudflare, 2026-10-13, https://blog.cloudflare.com/d1-control-plane.*

Generalised: "Avoid centralized single-region components in any hot path for data plane operations (in our case all query requests)." (Laban and Petrou, Cloudflare, 2026-10-13).

### Three stores, three jobs

That rule is affordable because metadata lives in three places, each for one job:

> "Postgres for transactional metadata, ClickHouse for analytics, and Workers KV for globally replicated routing data."
> — David Laban and Lambros Petrou, *Under the hood, off the hot path: how D1 scales to millions of databases*, Cloudflare, 2026-10-13, https://blog.cloudflare.com/d1-control-plane

Postgres holds one row per database, with the mapping to the initialized Durable Object ID. ClickHouse receives "a process that periodically snapshots the storage usage information from Postgres into a ClickHouse cluster", and those events bill the customer: "These ClickHouse events are also the source of truth for storage usage billing purposes." Workers KV is the edge copy — "Workers KV acts as our caching layer at the edge for read-heavy metadata and can be read by all the D1 Workers." (Laban and Petrou, Cloudflare, 2026-10-13). InfoQ corrected that word "caching":

> "Workers KV is a durable datastore, not just a cache."
> — Renato Losio, *Cloudflare Scales D1 Control Plane to Millions of Databases*, InfoQ, 2026-11-08, https://www.infoq.com/news/2026/11/cloudflare-d1-control-plane/

That is the trick. A cache implies a miss and a fallback to the origin; a durable replicated store can be read *exclusively*, which deletes Postgres from the hot path instead of shielding it. The control plane still reads Postgres, through a cache: "Edge API queries our Postgres read replicas over Hyperdrive with caching enabled (with cache TTL of a few seconds)." and "Cached reads via Hyperdrive by default have a 60s expiration" (Laban and Petrou, Cloudflare, 2026-10-13).

```mermaid
flowchart TD
  U["non-query request: create, delete, list a database"]
  A["control plane"]
  P["Postgres: one row per database, with its initialized Durable Object ID"]
  KV["Workers KV: globally replicated routing data, durable, read by all D1 Workers"]
  CH["ClickHouse: analytics, source of truth for storage-usage billing"]
  HY["Hyperdrive: cached reads of the Postgres read replicas"]
  EW["Edge API Worker, at the edge"]
  U --> A
  A -- "transactional write" --> P
  A -. "best-effort write" .-> KV
  P -. "periodic snapshot" .-> CH
  P --> HY
  HY -- "cache TTL of a few seconds" --> EW
  KV -- "the only lookup a query needs" --> EW
```

*Figure 2: the three stores and their staleness budgets. Adapted from Laban and Petrou, Cloudflare, 2026-10-13, https://blog.cloudflare.com/d1-control-plane*

### Self-correction instead of distributed transactions

Creating a database touches Postgres, a Durable Object and Workers KV; no transaction spans the three. Two takeaways say what replaces one: "Design all processes with failure and idempotency in mind." and "Failures will happen, so the system needs to self-correct where possible and continue making progress." (Laban and Petrou, Cloudflare, 2026-10-13). Concretely: "The steps above are wrapped in a retry loop (steps 5-7 in the diagram)." and "The final step of the creation flow to update Workers KV is "best-effort" and can fail without causing problems." Convergence comes from the objects themselves — "Each D1 Durable Object periodically heartbeats the control plane to get the latest database state", with "The periodic heartbeats also act as a cleanup for orphaned objects." (Laban and Petrou, Cloudflare, 2026-10-13).

```mermaid
flowchart TD
  S["create database request"]
  I["insert the database row in Postgres"]
  O["initialize the Durable Object, store its ID on the row"]
  R{"retry loop around steps 5-7"}
  KV["update Workers KV: best-effort, may fail"]
  H["every 30s plus per-database jitter: the DO heartbeats the control plane"]
  L["the DO receives the latest database state"]
  X["no row for me in Postgres: orphan, clean myself up"]
  S --> I
  I --> O
  O --> R
  R -- "any step failed" --> I
  R -- "all steps succeeded" --> KV
  O --> H
  H --> L
  L -- "row missing" --> X
```

*Figure 3: the create flow converges by retry; heartbeats re-read state and collect orphans. Source: Laban and Petrou, Cloudflare, 2026-10-13, https://blog.cloudflare.com/d1-control-plane.*

A heartbeat from every database is itself a load problem; the fix is one line: "The interval is 30 seconds with a per-database jitter on top." (Laban and Petrou, Cloudflare, 2026-10-13). Jitter turns a synchronised stampede into a flat rate:

```scala
val rng = new scala.util.Random(20261202L)
val offsets = Array.fill(10000)(rng.nextInt(30))  // per-database jitter, 0..29 s
val buckets = Array.fill(30)(0)
offsets.foreach(o => buckets(o) += 1)
println(s"no jitter: second 0 gets 10000 heartbeats, the other 29 seconds get 0")
println(s"jitter:    busiest second ${buckets.max}, quietest ${buckets.min}, mean 333")
println(f"peak / mean: no jitter 30.00x, with jitter ${buckets.max / 333.333}%.2fx")
```

```text
no jitter: second 0 gets 10000 heartbeats, the other 29 seconds get 0
jitter:    busiest second 366, quietest 296, mean 333
peak / mean: no jitter 30.00x, with jitter 1.10x
```

Same 10,000 heartbeats; only the landing differs. Without jitter the control plane must be sized for 30× its average load; with it, 1.10×.

### Accounting without a hot row

Limits are per account — a "5 GB per-account storage limit on the Free plan and 1 TB on Workers Paid" (Laban and Petrou, Cloudflare, 2026-10-13), with Durable Objects blocking writes that exceed it — so usage must be totalled there. The naive version updates one running-total row per change; the post rejects it: "In practice, this would end up with a lot of write lock contention on a single row for large accounts." What runs instead is "The usage is aggregated locally per edge server and then published into the internal queue system.", after which "The queue consumer writes the latest reported size for each database into a Postgres table." The reason is stated plainly:

> "This avoids write contention on any particular row, because we aggregate the changes before writing them."
> — David Laban and Lambros Petrou, *Under the hood, off the hot path: how D1 scales to millions of databases*, Cloudflare, 2026-10-13, https://blog.cloudflare.com/d1-control-plane

The read has the symmetric trap: summing every row is correct and gets slower forever — "The cost of this query scales linearly with the number of databases on each account." — so the total is pre-aggregated, at a price: "It's worth noting that the total is eventually consistent." (Laban and Petrou, Cloudflare, 2026-10-13).

```scala
val sizes = Vector(812L, 4109L, 377L, 2560L, 915L)  // five databases on one account
val preAggregated = sizes.sum                       // one row, updated on every write
println(s"scan:           total=${sizes.sum} bytes, rows read=${sizes.length}")
println(s"pre-aggregated: total=$preAggregated bytes, rows read=1")
for n <- List(10, 100, 1000, 10000) do
  println(f"N=$n%5d  scan reads $n%5d rows   pre-aggregated reads 1 row")
```

```text
scan:           total=8773 bytes, rows read=5
pre-aggregated: total=8773 bytes, rows read=1
N=   10  scan reads    10 rows   pre-aggregated reads 1 row
N=  100  scan reads   100 rows   pre-aggregated reads 1 row
N= 1000  scan reads  1000 rows   pre-aggregated reads 1 row
N=10000  scan reads 10000 rows   pre-aggregated reads 1 row
```

Both answers are 8773 bytes: correctness is not traded, the shape of the cost is — the scan's work is the fleet size, the pre-aggregated read's is one, forever.

![Rows read by one account-total query, scan versus pre-aggregated, N from 10 to 10000](assets/2026-12-02-2-chart-1.png)

*Figure 4: the same numbers on log axes — a diagonal against a flat line at 1. Generated from the Step 3 lab output.*

### At D1's scale

The post reports "15x growth in the number of live non-deleted databases over the past one year" and "65x growth over the past 2 years", with "18x growth in the number of daily active databases over the past year" (Laban and Petrou, Cloudflare, 2026-10-13). Those multipliers are why the design is phrased as rules, not tunings. The sentence to keep: "The D1 architecture is designed around separating control plane concerns from hot-path query execution." (Laban and Petrou, Cloudflare, 2026-10-13).

## Lab

The question this lab answers: **for a fleet of per-tenant databases, how much load does the control plane actually take on — in peak heartbeats per second, in writes that contend on one row, and in rows read per account total — when you choose the naive option versus D1's?**

### Step 1 — heartbeats, with and without jitter

10,000 databases, each heartbeating every 30 seconds. Without jitter every database uses the same phase, so all 10,000 land in the same tick. With a per-database jitter drawn once from 0..29 seconds, the same traffic spreads across the window. The program prints the first ten one-second buckets for both, then the peak and the mean.

### Step 2 — usage accounting, hot row versus queue

50,000 size-delta events over 60 simulated seconds, from 2,000 daily-active databases belonging to 5 accounts, each database pinned to one of 200 edge servers (one live instance, one location — the Durable Object model). Path A writes every delta straight into the account's single total row; two writes to the same row in the same second are counted as contending. Path B aggregates per edge server per 10-second flush window, publishes one message per aggregate into a queue, and a consumer writes the latest reported size for each database into Postgres.

### Step 3 — reading one account's total

For N = 10, 100, 1000 and 10000 databases, the program sums every row (a scan) and also keeps a running total maintained on write, printing rows read for each and the byte total both produce, so you can see that the cheaper read is not a less correct one.

The random generator is seeded with `20261202` and every loop order is fixed, so these numbers reproduce exactly.

### Step 4 — run it

```scala
// file: Lab.scala
import scala.util.Random
import scala.collection.mutable

// ------------------------------------------------------------------ parameters
val seed      = 20261202L
val nDbs      = 10000   // live databases, each backed by its own Durable Object
val interval  = 30      // heartbeat interval, seconds (D1 uses 30s + per-db jitter)
val nActive   = 2000    // daily-active databases that actually write in this minute
val nAccounts = 5
val nEdges    = 200     // edge servers; a database's DO lives on exactly one of them
val nEvents   = 50000   // size-delta events over the window
val windowS   = 60      // simulated wall clock, seconds
val flushS    = 10      // per-edge local aggregation window, seconds

final case class Ev(db: Int, acct: Int, edge: Int, sec: Int, delta: Int)

@main def lab(): Unit =
  // ---------------------------------------------------------------- Step 1
  println(s"=== Step 1 - $nDbs databases heartbeating every ${interval}s, seed $seed ===")
  val rng1 = new Random(seed)
  val offs = Array.fill(nDbs)(rng1.nextInt(interval))
  val jit = Array.fill(interval)(0)
  offs.foreach(o => jit(o) += 1)
  val noJit = Array.fill(interval)(0)
  noJit(0) = nDbs
  val mean = nDbs.toDouble / interval
  println("  second   no-jitter/s   jitter/s   jitter/mean")
  for s <- 0 until 10 do
    println(f"  $s%6d   ${noJit(s)}%11d   ${jit(s)}%8d   ${jit(s) / mean}%11.2f")
  println(f"  (seconds 10..${interval - 1} continue the same way)")
  println(f"  mean = $nDbs / $interval = $mean%.1f heartbeats/s")
  println(f"  no-jitter peak = ${noJit.max}%5d/s at second ${noJit.indexOf(noJit.max)}%2d" +
          f"  = ${noJit.max / mean}%7.1f x mean")
  println(f"  jitter    peak = ${jit.max}%5d/s at second ${jit.indexOf(jit.max)}%2d" +
          f"  = ${jit.max / mean}%7.1f x mean   (quietest second ${jit.min}%d/s)")

  // ---------------------------------------------------------------- Step 2
  println()
  println(s"=== Step 2 - $nEvents size deltas from $nActive active databases on $nEdges edges ===")
  val rng2 = new Random(seed)
  val evs = Array.fill(nEvents) {
    val db = rng2.nextInt(nActive)
    Ev(db, db % nAccounts, db % nEdges, rng2.nextInt(windowS), 1 + rng2.nextInt(4096))
  }
  val perAcctSec = mutable.HashMap.empty[(Int, Int), Int]
  for e <- evs do perAcctSec((e.acct, e.sec)) = perAcctSec.getOrElse((e.acct, e.sec), 0) + 1
  println("  --- path A: every delta written straight to the account's single total row ---")
  println("  account   writes to that one row   busiest second   contending writes")
  var confTotal = 0
  for a <- 0 until nAccounts do
    val writes = evs.count(_.acct == a)
    val perSec = (0 until windowS).map(s => perAcctSec.getOrElse((a, s), 0))
    val conf = perSec.map(c => math.max(0, c - 1)).sum
    confTotal += conf
    println(f"  $a%7d   ${writes}%21d   ${perSec.max}%14d   ${conf}%17d")
  println(f"  path A total: ${evs.length}%d writes on $nAccounts%d rows, " +
          f"$confTotal%d of them contend with another write in the same second")
  println()
  println("  --- path B: aggregate per edge server, publish to a queue, consumer writes PG ---")
  println("  window    deltas   edge-local aggregates published to the queue")
  var qT = 0
  for w <- 0 until windowS / flushS do
    val slice = evs.filter(_.sec / flushS == w)
    val q = slice.map(e => (e.edge, e.db)).distinct.length
    qT += q
    println(f"  ${w * flushS}%2d-${w * flushS + flushS - 1}%2ds  ${slice.length}%8d   ${q}%10d")
  val pgWrites = evs.map(_.db).distinct.length
  println(f"  path B total: ${evs.length}%d deltas -> $qT%d queue messages -> " +
          f"$pgWrites%d postgres writes (latest size per database), 0 on any account row")
  println(f"  postgres writes: ${evs.length}%d (A) vs $pgWrites%d (B) = " +
          f"${evs.length.toDouble / pgWrites}%.1f x fewer, and contention drops $confTotal%d -> 0")

  // ---------------------------------------------------------------- Step 3
  println()
  println("=== Step 3 - reading one account's total storage: scan vs pre-aggregated row ===")
  val rng3 = new Random(seed)
  val allSizes = Array.fill(10000)(1L + rng3.nextInt(5_000_000))
  println("  N databases   scan: rows read   pre-aggregated: rows read   total bytes (equal)")
  for n <- List(10, 100, 1000, 10000) do
    val sizes = allSizes.take(n)
    var scanned = 0L
    var scanRows = 0
    for s <- sizes do { scanned += s; scanRows += 1 }
    var kept = 0L
    for s <- sizes do kept += s // maintained on write; the read touches one row
    println(f"  $n%11d   ${scanRows}%15d   ${1}%25d   ${scanned}%14d" +
            (if scanned == kept then "" else "  MISMATCH"))
```

Run it with `python3 dojo/engine/run_lab.py 2026-12-02-2` (or `scala Lab.scala` on your Mac). The real output:

```text
=== Step 1 - 10000 databases heartbeating every 30s, seed 20261202 ===
  second   no-jitter/s   jitter/s   jitter/mean
       0         10000        357          1.07
       1             0        338          1.01
       2             0        336          1.01
       3             0        309          0.93
       4             0        317          0.95
       5             0        338          1.01
       6             0        322          0.97
       7             0        359          1.08
       8             0        348          1.04
       9             0        346          1.04
  (seconds 10..29 continue the same way)
  mean = 10000 / 30 = 333.3 heartbeats/s
  no-jitter peak = 10000/s at second  0  =    30.0 x mean
  jitter    peak =   366/s at second 10  =     1.1 x mean   (quietest second 296/s)

=== Step 2 - 50000 size deltas from 2000 active databases on 200 edges ===
  --- path A: every delta written straight to the account's single total row ---
  account   writes to that one row   busiest second   contending writes
        0                   10080              206               10020
        1                   10079              196               10019
        2                    9885              195                9825
        3                   10019              200                9959
        4                    9937              197                9877
  path A total: 50000 writes on 5 rows, 49700 of them contend with another write in the same second

  --- path B: aggregate per edge server, publish to a queue, consumer writes PG ---
  window    deltas   edge-local aggregates published to the queue
   0- 9s      8341         1965
  10-19s      8186         1971
  20-29s      8438         1973
  30-39s      8430         1965
  40-49s      8308         1966
  50-59s      8297         1966
  path B total: 50000 deltas -> 11806 queue messages -> 2000 postgres writes (latest size per database), 0 on any account row
  postgres writes: 50000 (A) vs 2000 (B) = 25.0 x fewer, and contention drops 49700 -> 0

=== Step 3 - reading one account's total storage: scan vs pre-aggregated row ===
  N databases   scan: rows read   pre-aggregated: rows read   total bytes (equal)
           10                10                           1         27278962
          100               100                           1        245367939
         1000              1000                           1       2532917042
        10000             10000                           1      24823757955
```

### Reading the output

**Step 1 columns.** `no-jitter/s` and `jitter/s` are how many of the 10,000 databases heartbeat in that one-second bucket; `jitter/mean` is that bucket divided by the flat rate the control plane would see if the load were perfectly even. Lower peak is better, and a `jitter/mean` close to 1.00 is the target — it means the second-by-second load is the average load.

| metric | no jitter | 30 s jitter |
|---|---|---|
| mean heartbeats/s | 333.3 | 333.3 |
| busiest second | 10000/s (second 0) | 366/s (second 10) |
| quietest second | 0/s | 296/s |
| peak ÷ mean | 30.0× | 1.1× |

The arithmetic: 10 000 ÷ 30 = 333.3 heartbeats per second on average. Without jitter every database shares one phase, so one bucket holds all of them: 10 000 ÷ 333.3 = 30.0× the mean, and the other 29 seconds are idle. With a jitter drawn once per database from 0..29, the busiest bucket holds 366, and 366 ÷ 333.333 = 1.10× the mean. You must provision for the peak, so the no-jitter design needs 30× the hardware to carry identical work.

**Verdict:** one line of jitter removes a 30× over-provisioning factor; this is why the post specifies "The interval is 30 seconds with a per-database jitter on top." rather than just an interval (Laban and Petrou, Cloudflare, 2026-10-13, https://blog.cloudflare.com/d1-control-plane).

**Step 2 columns.** `writes to that one row` is how many UPDATEs path A sends to a single account row in 60 seconds; `busiest second` is the worst one-second burst against that row; `contending writes` counts the writes that found another write already in that same second on that same row — the ones that would queue behind a row lock. Lower is better in all three. On path B, `deltas` is raw events, `edge-local aggregates` is what survives aggregation at the edge server, and the final line gives the writes that reach Postgres.

| | path A: hot account row | path B: aggregate → queue → consumer |
|---|---|---|
| writes reaching Postgres | 50000 | 2000 |
| writes on an account row | 50000 | 0 |
| contending writes | 49700 | 0 |
| queue messages | — | 11806 |

Trace account 0 by hand. It received 10080 deltas spread over 60 seconds, and every one of those 60 seconds held at least one delta, so the writes that were *not* the first in their second number 10080 − 60 = 10020 — exactly the `contending writes` column. Repeat for all five accounts: 50000 − (5 × 60) = 50000 − 300 = 49700, the total on the summary line. Path B's first window is the mirror image: 8341 deltas from 2000 active databases collapse to 1965 edge-local aggregates, because a database that was touched four times in that window is published once; the six windows give 1965 + 1971 + 1973 + 1965 + 1966 + 1966 = 11806 queue messages, and the consumer writing only the latest reported size per database lands 2000 rows in Postgres — 50000 ÷ 2000 = 25.0× fewer writes than path A, with the hot-row count at zero rather than 49700.

**Verdict:** aggregating before writing does not merely reduce write volume by 25×; it changes the *shape* of the load from "many writers, one row" to "many writers, many rows", which is the difference between a lock-bound system and a throughput-bound one — the post's own reason, "This avoids write contention on any particular row, because we aggregate the changes before writing them." (Laban and Petrou, Cloudflare, 2026-10-13, https://blog.cloudflare.com/d1-control-plane).

**Step 3 columns.** `scan: rows read` is what `SELECT SUM(size) FROM databases WHERE account = ?` must touch; `pre-aggregated: rows read` is what a maintained per-account total costs; `total bytes` is the answer each produces. Fewer rows read is better; the two totals must agree, and they do at every N.

| N databases | scan: rows read | pre-aggregated: rows read | total bytes |
|---|---|---|---|
| 10 | 10 | 1 | 27278962 |
| 100 | 100 | 1 | 245367939 |
| 1000 | 1000 | 1 | 2532917042 |
| 10000 | 10000 | 1 | 24823757955 |

At N = 10000 the scan reads 10000 rows against the pre-aggregated 1, a ratio of 10000 ÷ 1 = 10000×, and the byte total is 24823757955 either way. The growth is exactly the post's wording, "The cost of this query scales linearly with the number of databases on each account." (Laban and Petrou, Cloudflare, 2026-10-13).

**Verdict:** the pre-aggregated total is 10000× cheaper at the largest N tested and identical in value; the only thing given up is freshness, which the post states outright — "It's worth noting that the total is eventually consistent." (Laban and Petrou, Cloudflare, 2026-10-13, https://blog.cloudflare.com/d1-control-plane).

### Cause → mechanism → consequence → practice

1. **Cause** — a per-tenant architecture multiplies *bookkeeping*, not query load. Each tenant's queries stay small and local, but each tenant adds a row of metadata, a heartbeat, a usage stream and a line in somebody's quota. The number of these scales with tenants, and D1's tenant count grew "15x growth in the number of live non-deleted databases over the past one year" and "65x growth over the past 2 years" (Laban and Petrou, Cloudflare, 2026-10-13).
2. **Mechanism** — bookkeeping that is done synchronously, centrally or on a shared mutable record converts tenant count into either latency or lock contention. Step 1 shows the synchronous version (all 10,000 heartbeats in one tick, 30× the mean), Step 2 the shared-record version (49700 of 50000 writes contending on five rows), Step 3 the central-read version (10000 rows read for one number).
3. **Consequence** — each has a fix that costs only freshness: phase-spread the periodic work with jitter, aggregate before writing so writers stop meeting on one row, and maintain the aggregate on write so reads are O(1). Peak load falls 30×, Postgres writes 25× with contention to zero, and the account total becomes a single row read that is eventually consistent.
4. **In practice** — this is directly your Akka world. A cluster-sharded entity per tenant is a Durable Object: unique id, one live instance, its own persistent state, and a passivation/heartbeat timer. If you schedule that timer with a fixed interval you have built the Step 1 stampede, and the fix is `interval + Random.nextInt(interval)` seeded per entity id. If each entity writes its usage straight into a per-tenant or per-account counter row, you have built an accidental global lock, and the fix is to aggregate per node and drain through a queue, writing per-entity rows and maintaining the account total separately. And whenever a product requirement says "show the customer their total across all their resources", ask immediately whether that number is computed per read or maintained per write — at 10 resources nobody notices, at 10000 the read is 10000 rows and the answer the pre-aggregated row gives is just as correct, only seconds behind.

## Self-check

1. D1 keeps the routing metadata in Workers KV and reads it on every query, while Postgres holds the authoritative row. Why does calling Workers KV "a cache" understate what it is doing, and what would break if it really were only a cache? <details><summary>Answer</summary>Because a cache implies a fallback to the origin on a miss, and that fallback would put Postgres — a centralized, single-region component — back on the hot path for some fraction of queries, which is precisely the thing the architecture forbids: "The key principle for query endpoints is to avoid talking to Postgres or any other centralized single-region component." (Laban and Petrou, Cloudflare, 2026-10-13, https://blog.cloudflare.com/d1-control-plane). Workers KV is globally replicated and durable, so a read there is an authoritative-enough answer rather than an optimisation, which is the point InfoQ highlighted: "Workers KV is a durable datastore, not just a cache." (Losio, InfoQ, 2026-11-08, https://www.infoq.com/news/2026/11/cloudflare-d1-control-plane/). If it were only a cache, a cold or evicted entry would turn a local query into a cross-region round trip, and a Postgres incident would become a query-availability incident instead of a control-plane one.</details>
2. The creation flow writes Postgres, initializes a Durable Object, and updates Workers KV, with no transaction spanning the three. The lesson says the last step is best-effort. What makes it safe to let that write fail, and what mechanism actually repairs the resulting inconsistency? <details><summary>Answer</summary>It is safe because the Workers KV entry is derived data — the authoritative record is the Postgres row holding the mapping to the initialized Durable Object ID — so a missing or stale KV entry costs a slower or failed lookup, not a lost database: "The final step of the creation flow to update Workers KV is "best-effort" and can fail without causing problems." (Laban and Petrou, Cloudflare, 2026-10-13, https://blog.cloudflare.com/d1-control-plane). Repair comes from two places: the earlier steps are inside a retry loop, "The steps above are wrapped in a retry loop (steps 5-7 in the diagram)."; and every object re-reads its own truth on a timer — "Each D1 Durable Object periodically heartbeats the control plane to get the latest database state" — which also collects objects whose row no longer exists, since "The periodic heartbeats also act as a cleanup for orphaned objects." (same source). The design principle behind both is stated as a takeaway: "Failures will happen, so the system needs to self-correct where possible and continue making progress."</details>
3. Your team keeps a per-account `total_bytes` column updated by every tenant actor on every write, and a dashboard query that sums all of a customer's resources on page load. Using the lab's numbers, state the two distinct failure modes and the two fixes, and say what each fix costs. <details><summary>Answer</summary>Failure mode one is write contention: every tenant actor updating one shared row means the writes queue on a row lock. The lab's path A shows 50000 writes against 5 rows with 49700 of them landing in a second that already had a write (10080 − 60 = 10020 for account 0 alone), which is the situation the post describes as "In practice, this would end up with a lot of write lock contention on a single row for large accounts." (Laban and Petrou, Cloudflare, 2026-10-13, https://blog.cloudflare.com/d1-control-plane). The fix is to aggregate per node and drain through a queue, writing per-resource rows: path B turns the same 50000 deltas into 11806 queue messages and 2000 Postgres writes with zero on any account row. Failure mode two is the read: summing on page load costs one row per resource, 10000 rows at N = 10000 against 1 for a maintained total. The fix is to maintain the aggregate on write. Both fixes cost exactly one thing — freshness. The total becomes eventually consistent, so any limit enforced on it is enforced on a number that may be seconds old, which is why D1 pairs it with a hard block at the object: Durable Objects refuse writes that would exceed the account limit (5 GB on the Free plan, 1 TB on Workers Paid).</details>

## Sources

- [Under the hood, off the hot path: how D1 scales to millions of databases](https://blog.cloudflare.com/d1-control-plane) — David Laban and Lambros Petrou, Cloudflare, 2026-10-13 — the primary source for everything in this lesson: the data-plane/control-plane definitions, the "avoid centralized single-region components" principle, the Edge API Worker → Workers KV → Eyeball Worker → Durable Object query path, the Postgres / ClickHouse / Workers KV split and the Hyperdrive cache TTLs, the 30-second heartbeat with per-database jitter and its orphan cleanup, the retry loop and best-effort KV write in the creation flow, the per-edge usage aggregation through the internal queue, the eventually-consistent pre-aggregated account total and the linear cost of the alternative, the 5 GB / 1 TB account limits, and the 15x / 65x / 18x growth figures; all quoted passages except one come from this page; accessed 2026-12-02.
- [Cloudflare Scales D1 Control Plane to Millions of Databases](https://www.infoq.com/news/2026/11/cloudflare-d1-control-plane/) — Renato Losio, InfoQ, 2026-11-08 — the write-up that surfaced the Cloudflare post for today's fresh slot, and the source of the quoted clarification, attributed there to Laban and Petrou, that Workers KV is a durable datastore rather than only a cache; accessed 2026-12-02.

## Next on this track
Fresh lessons sit outside the ladder; next on Software architecture & design: **DDD basics I — ubiquitous language and bounded contexts** (rung 7 of 20, Intermediate).
