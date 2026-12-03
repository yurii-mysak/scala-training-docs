---
id: 2026-12-03-1
date: 2026-12-03
day: 49
slot: core
track: ddia
domain: ddia
rung: ddia-09
level: I
title: Leaders and followers — single-leader replication
est_min: 25
files_to: 06-databases-and-distributed-data
status: sent
sent_at: 2026-12-03T06:54:00Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Designing Data-Intensive Applications (Kleppmann, 1st ed.)
  url: https://dataintensive.net/
- title: PostgreSQL documentation — Log-Shipping Standby Servers
  url: https://www.postgresql.org/docs/current/warm-standby.html
- title: Patterns of Distributed Systems (Unmesh Joshi, martinfowler.com)
  url: https://martinfowler.com/articles/patterns-of-distributed-systems/
---
# Leaders and followers — single-leader replication

> Designing Data-Intensive Applications · Intermediate · ~25 min · rung 9 of 26 · needs: Modes of dataflow — databases, services and messages (ddia-08)

## Why this matters
You have run Kafka, whose partitions are single-leader, and Cassandra, which is defined by how it departs from this scheme — so it pays to hold the baseline exactly rather than approximately.
Every failover you will ever be paged for is one of this chapter's four traps: acked writes discarded, two nodes that both believe they lead, a timeout tuned wrong, and a replication log whose format welds you to one storage-engine version.
It sits here because Part I was one machine: replication is the first reason a system becomes distributed, and the next five rungs are all repairs of problems this scheme creates.

## The idea

> Chapter map: Designing Data-Intensive Applications (Kleppmann, 1st ed., 2017), ch. 5 Replication, first half — § Leaders and Followers, § Synchronous Versus Asynchronous Replication, § Setting Up New Followers, § Handling Node Outages, § Implementation of Replication Logs. The book does not number its sections; §5.1–§5.5 below are this lesson's numbering, matched to your copy by name. https://dataintensive.net/

We replicate — the same data on several machines over a network — to keep it near users, survive failures and scale reads. The hard part is not the copying but the changes, and there are three algorithms for those: single-leader, multi-leader and leaderless (Kleppmann, DDIA ch. 5, "Replication"). This rung is the first, the default in relational databases.

### §5.1 Leaders and Followers
Each node holding a copy is a **replica**, and every write must reach every replica or they diverge. Leader-based replication (master–slave): one replica is the **leader** and clients send all writes to it; it writes the change to local storage, then sends it to every **follower** — read replica, hot standby — as a **replication log** or change stream; each follower applies the writes in the leader's order. Reads may go to any replica, writes only to the leader (Kleppmann, DDIA ch. 5, "Leaders and Followers"). It is built into PostgreSQL (since 9.0), MySQL, Oracle Data Guard, SQL Server AlwaysOn, MongoDB and RethinkDB — and not only databases: Kafka and RabbitMQ's highly available queues work this way.

```mermaid
flowchart TD
    C["client write"] --> L["leader: the only replica that accepts writes"]
    L --> LS["leader's local storage"]
    L -->|"replication log, applied in the leader's order"| F1["follower 1, read-only"]
    L -->|"replication log, applied in the leader's order"| F2["follower 2, read-only"]
    F1 --> R1["client read, possibly stale"]
    F2 --> R2["client read, possibly stale"]
```
*Figure 1: the single-leader mechanism — writes funnel through one node, reads fan out. Source: Kleppmann, DDIA ch. 5, "Leaders and Followers", https://dataintensive.net/.*

### §5.2 Synchronous Versus Asynchronous Replication
**Synchronous**: the leader waits for the follower's confirmation before reporting success. That follower then certainly holds an up-to-date copy, so the data survives the leader's death. The cost: if it does not answer — crashed, network fault, overloaded — the leader must block *all* writes until it returns, so making every follower synchronous is impractical. In practice "synchronous" means **semi-synchronous**: one follower synchronous, the rest asynchronous, another promoted into the role if that one goes slow — which guarantees an up-to-date copy on at least two nodes (Kleppmann, DDIA ch. 5, "Synchronous Versus Asynchronous Replication").

**Asynchronous** is the common configuration: the leader sends and does not wait, so it accepts writes however far behind the followers fall. But if it fails unrecoverably, every unreplicated write is lost though it was confirmed to the client — durability traded for availability. The Lab prices that trade:

```scala
val lost = leaderLog.size - applied                       // 1000 acked - 970 applied
for (policy, n) <- Vector("sync" -> 0, "semi-sync" -> 0, "async" -> lost) do
  println(f"  ack policy $policy%-10s acked=1000  lost if the leader dies now=$n")
```

```text
  ack policy sync       acked=1000  lost if the leader dies now=0
  ack policy semi-sync  acked=1000  lost if the leader dies now=0
  ack policy async      acked=1000  lost if the leader dies now=30
```

Same thousand acknowledgements, three meanings of "committed": asynchronously, thirty evaporate when the leader dies — the replication lag at the instant of the crash, which is the next rung's subject.

### §5.3 Setting Up New Followers
You add followers to raise the replica count or replace a dead node. Copying the data files is not enough: clients keep writing, so a plain copy captures different parts of the database at different points in time, and locking buys consistency at the cost of availability. The no-downtime procedure (Kleppmann, DDIA ch. 5, "Setting Up New Followers"):

1. Take a **consistent snapshot** of the leader, ideally without locking the whole database — most databases have it because backups need it.
2. Copy the snapshot to the new node.
3. The follower asks the leader for all changes since the snapshot, which requires the snapshot to carry an **exact position in the leader's replication log** — PostgreSQL's *log sequence number*, MySQL's *binlog coordinates*.
4. It replays that backlog, has **caught up**, and from then on applies changes as they arrive.

```mermaid
flowchart TD
    S["1. consistent snapshot of the leader"] --> P["2. snapshot carries its exact log position"]
    P --> C["3. copy the snapshot to the new node"]
    C --> R["4. new node asks for all changes after that position"]
    R --> B["5. replay the backlog, now caught up"]
    B --> ST["6. steady state: stream changes as they are produced"]
```
*Figure 2: the four-step procedure as PostgreSQL implements it — a base backup records its WAL start point, the standby streams forward from it. Adapted from PostgreSQL documentation, "Log-Shipping Standby Servers" → "Streaming Replication", https://www.postgresql.org/docs/current/warm-standby.html.*

### §5.4 Handling Node Outages
**Follower failure: catch-up recovery.** Easy. A follower keeps on local disk the log of changes it received, so after a crash or a network cut it knows its last processed transaction, reconnects, asks for everything it missed, applies it and is caught up (Kleppmann, DDIA ch. 5, "Follower failure: Catch-up recovery").

**Leader failure: failover.** Hard, and the source of the war stories. A follower is promoted, clients are reconfigured to write to it, the other followers switch to consume from it. Automatic failover has three steps: **detect** (no foolproof test exists, so a timeout — a node silent for, say, 30 seconds is assumed dead); **elect** (majority vote among survivors, or appointment by an elected controller — a consensus problem, ch. 9 — choosing the most up-to-date replica to minimise loss); **reconfigure** so clients write to the new leader and the old one, on return, becomes a follower (Kleppmann, DDIA ch. 5, "Leader failure: Failover"). Four things go wrong:

- **Discarded writes.** The new leader lacks the old leader's last asynchronous writes; when the old leader rejoins, the usual answer is to throw them away — violating the durability the clients were promised.
- **Other systems remember them.** The book's example is GitHub: an out-of-date MySQL follower was promoted, its autoincrement counter was behind, so it reassigned primary keys the old leader had already used. Those keys were also in a Redis store, and the mismatch disclosed private data to the wrong users.
- **Split brain.** Two nodes both believe they lead; if both accept writes and nothing resolves conflicts, data is lost or corrupted. Some systems shut a node down when a second leader appears — designed badly, that shuts down both.
- **The timeout.** Too long: a long outage before recovery starts. Too short: needless failovers, since a load spike or network glitch pushes response times past the limit — and failing over while the system struggles makes it worse.

No easy answers, which is why many operations teams fail over by hand.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F as Follower
    participant K as Cache
    C->>L: writes with ids 1..970
    L->>F: replicate 1..970
    L-->>C: ack
    C->>L: writes with ids 971..1000
    L-->>C: ack, async so not replicated yet
    C->>K: cache entries keyed on ids up to 1000
    Note over L: leader crashes, 30 writes exist only on its disk
    F->>F: promoted, highest id it knows is 970
    C->>F: five new writes
    F-->>C: issues ids 971..975 a second time
    Note over F,K: cached keys now resolve to different rows
    Note over L: old leader returns, still believes it leads
    C->>L: write accepted here too
    Note over L,F: split brain, two leaders, conflicting ids
```
*Figure 3: the failover incident as a timeline — async lag, promotion, discarded writes, key reuse, split brain. Source: Kleppmann, DDIA ch. 5, "Leader failure: Failover", https://dataintensive.net/.*

Key reuse is arithmetic, not a bug: the counter lives in the data, and the data was discarded.

```scala
val oldIds = leaderLog.map(_.id).toSet
for k <- 1 to 5 do
  val row = Row(nextId, f"row-$nextId%04d@newleader")
  val gone = leaderLog(nextId - 1).payload
  val clash = if oldIds.contains(nextId) then s"REUSED, was $gone" else "fresh"
  println(f"  write id=${row.id}%4d payload=${row.payload}%-22s $clash")
```

```text
  write id= 971 payload=row-0971@newleader     REUSED, was row-0971@leader
  write id= 972 payload=row-0972@newleader     REUSED, was row-0972@leader
```

Five writes produce five primary keys that identified different rows a minute earlier. Nothing errors; only a system that remembered those keys' old meaning — the cache — can tell that identity changed underneath it.

### §5.5 Implementation of Replication Logs
Four ways to build that change stream, each with a different coupling (Kleppmann, DDIA ch. 5, "Implementation of Replication Logs"):

- **Statement-based.** The leader ships every write statement; each follower parses and executes it as if a client had sent it. It breaks on nondeterminism: `NOW()` and `RAND()` differ per replica; autoincrement columns and any `UPDATE … WHERE` depending on existing data must run in exactly the same order, limiting concurrency; triggers and stored procedures may have different side effects. Workarounds (substitute a fixed value) have many edge cases. MySQL used it before 5.1; VoltDB still does, requiring deterministic transactions.
- **WAL shipping.** The storage engine already keeps an append-only log of every change: the segment files of a log-structured engine, or the write-ahead log a B-tree writes before touching the index so a crash can be repaired. Send those same bytes over the network and the follower builds an identical copy; PostgreSQL and Oracle do this. The flaw is its level of description — which bytes changed in which disk blocks — welding replication to the storage format: leader and follower cannot normally run different versions, so an upgrade means downtime, where a version-tolerant protocol lets you upgrade followers first and fail over with none.
- **Logical (row-based) log.** A log decoupled from the storage engine, at row granularity: for an insert, all the new column values; for a delete, enough to identify the row (the primary key, or all old values); for an update, that identification plus the new values; a commit record after one transaction's rows. This is MySQL's binlog in row-based mode. Decoupled, so leader and follower may run different versions or storage engines; parseable from outside, so it is the foundation of **change data capture** — feeding a warehouse, a search index or a cache from the database's own log (ch. 11).
- **Trigger-based.** For application-level control — replicate a subset, replicate into a different kind of database, resolve conflicts your own way — a trigger runs custom code per change into a side table an external process forwards. Databus (Oracle), Bucardo (PostgreSQL). More overhead and more bugs than the built-ins; you choose it for flexibility.

Beyond the book: Unmesh Joshi's *Patterns of Distributed Systems* names the same machinery — "Leader and Followers", "Write-Ahead Log", "High-Water Mark", the log index up to which entries are known replicated and so safe to show readers. That last is what this chapter leaves implicit: Kafka's high watermark is why a consumer never sees a record a failover could discard — in the Lab, those thirty writes.

## Lab
When an out-of-date follower is promoted, exactly which rows vanish, which primary keys get issued twice, and what does an external cache return afterwards? Sixty lines of Scala 3, standard library only, answer it with real ids.

### Step 1 — the model
The leader's log is 1,000 writes with autoincrement ids `1..1000`. The follower is asynchronous and has applied 970 of them. The cache is a `Map` from an opaque session key to a primary key, standing in for the Redis store in the book's GitHub incident; it was populated while the old leader was alive, so it knows ids up to 1000. The program kills the leader, promotes the follower, applies five writes, then resolves every cache entry and prints a timeline.

```scala
// file: Lab.scala

case class Row(id: Int, payload: String)

@main def lab(): Unit =
  // --- Step 1: the leader's log and the async follower -------------------------
  val leaderLog: Vector[Row] = (1 to 1000).map(i => Row(i, f"row-$i%04d@leader")).toVector
  val applied = 970
  val follower: Map[Int, String] = leaderLog.take(applied).map(r => r.id -> r.payload).toMap

  println("STEP 1  leader log and async follower state")
  println(f"  leader    writes=${leaderLog.size}  highest id=${leaderLog.last.id}")
  println(f"  follower  applied=$applied  highest id=${follower.keys.max}  lag=${leaderLog.size - applied}")
  val lost = leaderLog.size - applied
  for (policy, n) <- Vector("sync" -> 0, "semi-sync" -> 0, "async" -> lost) do
    println(f"  ack policy $policy%-10s acked=1000  lost if the leader dies now=$n")

  // --- Step 2: the external cache (the book's Redis) ---------------------------
  val cache: Vector[(String, Int)] = Vector(
    "session:9f12" -> 969, "session:a4c7" -> 970, "session:b8e1" -> 971,
    "session:c013" -> 973, "session:d5aa" -> 975, "session:e72f" -> 1000)
  println("STEP 2  external cache, a Map standing in for the book's Redis")
  for (k, id) <- cache do
    println(f"  $k%-14s id=$id%4d expected=${leaderLog(id - 1).payload}")

  // --- Step 3: leader crashes, out-of-date follower promoted -------------------
  println("STEP 3  leader crashes, out-of-date follower promoted")
  val discarded = leaderLog.drop(applied)
  println(f"  discarded writes ids ${discarded.head.id}..${discarded.last.id}  rows=${discarded.size}")
  var store = follower
  var nextId = store.keys.max + 1
  println(f"  new leader highest id=${store.keys.max}  next auto-increment id=$nextId")

  // --- Step 4: five new writes on the promoted leader --------------------------
  println("STEP 4  five new writes on the promoted leader")
  val oldIds = leaderLog.map(_.id).toSet
  for k <- 1 to 5 do
    val row = Row(nextId, f"row-$nextId%04d@newleader")
    val gone = leaderLog(nextId - 1).payload
    val clash = if oldIds.contains(nextId) then s"REUSED, was $gone" else "fresh"
    println(f"  write id=${row.id}%4d payload=${row.payload}%-22s $clash")
    store = store + (row.id -> row.payload)
    nextId += 1

  // --- Step 5: cache lookups against the promoted leader -----------------------
  println("STEP 5  cache lookups against the promoted leader")
  for (k, id) <- cache do
    val actual = store.getOrElse(id, "<no such row>")
    val expected = leaderLog(id - 1).payload
    val verdict =
      if actual == expected then "ok"
      else if actual == "<no such row>" then "DANGLING"
      else "WRONG ROW"
    println(f"  $k%-14s id=$id%4d expected=$expected%-18s actual=$actual%-21s $verdict")

  // --- Step 6: the timeline the chart plots ------------------------------------
  println("STEP 6  timeline, highest primary key id per node")
  val events = Vector("steady state", "leader crash detected", "follower promoted",
    "write id 971", "write id 972", "write id 973", "write id 974", "write id 975",
    "old leader rejoins: split brain")
  val newHi = Vector(970, 970, 970, 971, 972, 973, 974, 975, 975)
  println(f"  ${"step"}%-4s ${"event"}%-33s ${"old-leader"}%10s ${"new-leader"}%10s")
  for i <- events.indices do
    val old = if i >= 1 && i <= 7 then "down(1000)" else "1000"
    println(f"  $i%-4d ${events(i)}%-33s $old%10s ${newHi(i)}%10d")
```

### Step 2 — run it
From the repo root: `python3 dojo/engine/run_lab.py 2026-12-03-1` (on the Mac, `scala Lab.scala`). Real output:

```text
--- block 3 · scala · Lab.scala · OK
STEP 1  leader log and async follower state
  leader    writes=1000  highest id=1000
  follower  applied=970  highest id=970  lag=30
  ack policy sync       acked=1000  lost if the leader dies now=0
  ack policy semi-sync  acked=1000  lost if the leader dies now=0
  ack policy async      acked=1000  lost if the leader dies now=30
STEP 2  external cache, a Map standing in for the book's Redis
  session:9f12   id= 969 expected=row-0969@leader
  session:a4c7   id= 970 expected=row-0970@leader
  session:b8e1   id= 971 expected=row-0971@leader
  session:c013   id= 973 expected=row-0973@leader
  session:d5aa   id= 975 expected=row-0975@leader
  session:e72f   id=1000 expected=row-1000@leader
STEP 3  leader crashes, out-of-date follower promoted
  discarded writes ids 971..1000  rows=30
  new leader highest id=970  next auto-increment id=971
STEP 4  five new writes on the promoted leader
  write id= 971 payload=row-0971@newleader     REUSED, was row-0971@leader
  write id= 972 payload=row-0972@newleader     REUSED, was row-0972@leader
  write id= 973 payload=row-0973@newleader     REUSED, was row-0973@leader
  write id= 974 payload=row-0974@newleader     REUSED, was row-0974@leader
  write id= 975 payload=row-0975@newleader     REUSED, was row-0975@leader
STEP 5  cache lookups against the promoted leader
  session:9f12   id= 969 expected=row-0969@leader    actual=row-0969@leader       ok
  session:a4c7   id= 970 expected=row-0970@leader    actual=row-0970@leader       ok
  session:b8e1   id= 971 expected=row-0971@leader    actual=row-0971@newleader    WRONG ROW
  session:c013   id= 973 expected=row-0973@leader    actual=row-0973@newleader    WRONG ROW
  session:d5aa   id= 975 expected=row-0975@leader    actual=row-0975@newleader    WRONG ROW
  session:e72f   id=1000 expected=row-1000@leader    actual=<no such row>         DANGLING
STEP 6  timeline, highest primary key id per node
  step event                             old-leader new-leader
  0    steady state                            1000        970
  1    leader crash detected             down(1000)        970
  2    follower promoted                 down(1000)        970
  3    write id 971                      down(1000)        971
  4    write id 972                      down(1000)        972
  5    write id 973                      down(1000)        973
  6    write id 974                      down(1000)        974
  7    write id 975                      down(1000)        975
  8    old leader rejoins: split brain         1000        975
```

### Reading the output
**Steps 1 and 3 — what the lag costs.** `applied` is how many of the leader's writes the follower has stored, `lag` is `1000 − 970 = 30`, and the three `ack policy` lines price that lag under each replication mode: `lost if the leader dies now` is the number of writes the client was told had succeeded and that no surviving node holds. Lower is better; `0` for synchronous and semi-synchronous because at least one follower confirmed before the ack, `30` for asynchronous because the ack went out first. Step 3 names them: ids `971..1000`, 30 rows.

| mode | acked to clients | lost if the leader dies now |
|---|---|---|
| sync | 1000 | 0 |
| semi-sync | 1000 | 0 |
| async | 1000 | **30** |

**Verdict:** asynchronous replication does not weaken durability by a vague amount — it weakens it by exactly the current replication lag, which here is 30 confirmed writes.

**Step 4 — the counter goes backwards.** `id` is the primary key the promoted leader assigns, `payload` tags which leader wrote the row, and `REUSED, was …` names the row that key used to identify. Trace it: the follower's highest applied id is 970, so its autoincrement counter yields `970 + 1 = 971`; the old leader had already issued `971..1000`; `971 ≤ 1000`, so the first new key collides, and so do the next four, up to `975`. Five writes, five collisions — not five errors.

**Verdict:** key reuse after failover is arithmetic, not a bug. Any identifier derived from discarded data (autoincrement counters, `MAX(id)+1`, sequence caches) rewinds exactly as far as the failover rewound the data.

**Step 5 — where the damage surfaces.** `expected` is the row that cache entry was built against, `actual` is what the promoted leader returns for the same key, and `verdict` classifies the two mismatches. `ok` for ids `969` and `970`, which the follower had replicated. `WRONG ROW` for `971`, `973` and `975`: the key resolves, the read succeeds, and it returns somebody else's record — this is the GitHub failure mode, private data served to the wrong user. `DANGLING` for `1000`, which is beyond the reused range: the row is simply gone.

| cache key | id | expected | actual | verdict |
|---|---|---|---|---|
| session:9f12 | 969 | row-0969@leader | row-0969@leader | ok |
| session:a4c7 | 970 | row-0970@leader | row-0970@leader | ok |
| session:b8e1 | 971 | row-0971@leader | row-0971@newleader | **WRONG ROW** |
| session:c013 | 973 | row-0973@leader | row-0973@newleader | **WRONG ROW** |
| session:d5aa | 975 | row-0975@leader | row-0975@newleader | **WRONG ROW** |
| session:e72f | 1000 | row-1000@leader | `<no such row>` | **DANGLING** |

**Verdict:** a dangling key is an outage you will notice; a wrong row is a silent correctness and privacy incident, and only the 5 reused ids out of the 30 lost ones produce it.

**Step 6 — the timeline.** `old-leader` and `new-leader` are the highest primary key each node holds. The old leader sits at 1000 throughout, unreachable from step 1 to step 7, and at step 8 it is back — still at 1000, still convinced it leads, while the promoted node is at 975. Two nodes, two different ideas of what id comes next.

![Highest primary key id per node across the failover timeline](assets/2026-12-03-1-chart-1.png)

*Figure 4: the step-6 table plotted — the promoted node climbs 970 → 975 through the range the dead node had already used, and both nodes are live again at step 8. Generated from the lab output.*

**Verdict:** the gap between the two lines is the discarded data, and the overlap between 971 and 975 is the key reuse; at step 8 a split brain is two writers disagreeing about the next value of one counter.

### On paper — what clients saw, and what STONITH fixes
What clients saw, in order: 1,000 successful write acknowledgements; then an error window while the failure was detected and the election ran; then successful reads and writes again, with 30 of their acknowledged writes missing and no error anywhere saying so; then, for three of the six cache keys, a successful read returning another user's row; then, once the old leader was back and still accepting writes, two different answers to the same query depending on which node the client's connection landed on.

Fencing the old leader — STONITH, "shoot the other node in the head", where the new leader or an external arbiter forcibly powers off or isolates the former leader before accepting writes — **fixes** the last item only: a fenced node accepts no writes, so there is no split brain, no divergent counter and no node-dependent answer. It **does not fix** anything that happened before the fence: the 30 writes were already acknowledged and are still only on the old node's disk, so they are still lost; ids 971–975 are still reissued, because the counter is derived from data the new leader never received; and the cache still points at rows whose identity changed. Fencing bounds the damage at the moment of promotion; it cannot un-acknowledge a write. Only replication that is synchronous for at least one follower, or an exposure rule that refuses to acknowledge beyond a replicated high-water mark, prevents the loss itself.

### Cause → consequence
1. **Cause** — replication is asynchronous, so the leader acknowledges a write before any follower holds it, and at the moment of the crash 30 acknowledged writes exist on one disk only.
2. **Mechanism** — failover promotes the most up-to-date *surviving* replica, which is still 30 behind; the promoted node's autoincrement counter is derived from the data it has, so it restarts at 971 and reissues keys the old leader had already handed out.
3. **Consequence** — three classes of damage at once: 30 rows silently gone, 5 primary keys now identifying different rows, and every external store keyed on those ids (cache, search index, analytics, another service's foreign keys) now resolving to the wrong record — and, when the old leader returns unfenced, a split brain on top.
4. **In practice** — for any dataset where an id is handed to another system, do not let the identifier be derived from replicated state: use UUIDs, Snowflake-style ids or an allocator fenced by an epoch number, so a rewind cannot reissue a key. Keep at least one synchronous follower where the loss of an acknowledged write is unacceptable, fence the old leader before the new one accepts writes, and treat every external store keyed on database ids as something that must be invalidated by failover, not just the database itself.

## Self-check
1. Your service acknowledges a write and the leader dies two seconds later with an asynchronous follower 30 writes behind. What exactly is lost, and what would semi-synchronous replication have changed? <details><summary>Answer</summary>Every write the leader had acknowledged but not yet replicated — the current replication lag, 30 writes in the Lab (ids 971–1000) — is lost when the old leader's data is discarded, even though the client was told each one succeeded. Semi-synchronous replication makes one follower synchronous: the leader waits for that follower's confirmation before acknowledging, so an acknowledged write is on at least two nodes and the loss on failover is 0 (Kleppmann, DDIA ch. 5, "Synchronous Versus Asynchronous Replication"). The price is that a stall on that one follower blocks all writes until another follower is promoted into the synchronous role.</details>
2. A new follower is added to a busy leader that is never taken offline. Why is copying the data files not enough, and what single piece of metadata makes the procedure work? <details><summary>Answer</summary>Because clients keep writing while the copy runs, so a plain file copy captures different parts of the database at different points in time and is internally inconsistent. The procedure is: take a consistent snapshot without locking, copy it, then ask the leader for every change since the snapshot. The piece of metadata that makes it work is the snapshot's exact position in the leader's replication log — the log sequence number in PostgreSQL, binlog coordinates in MySQL — because the follower must replay from precisely that point: one record earlier duplicates, one later loses data (Kleppmann, DDIA ch. 5, "Setting Up New Followers"; PostgreSQL documentation, "Log-Shipping Standby Servers" → "Streaming Replication").</details>
3. You want zero-downtime version upgrades of your database cluster, and change data capture into a search index from the same stream. Which replication-log implementation do you need, and why do the other three fail you? <details><summary>Answer</summary>A logical (row-based) log. It records writes at row granularity — new column values for an insert, the identifying key for a delete, key plus new values for an update, and a commit record per transaction — so it is decoupled from the storage engine: leader and follower may run different versions or storage engines, which is what lets you upgrade followers first and fail over with no downtime, and it is parseable by external consumers, which is what change data capture needs. WAL shipping describes which bytes changed in which disk blocks, so it welds leader and follower to one storage format and one version. Statement-based replication breaks on nondeterminism (`NOW()`, `RAND()`, autoincrement, ordering) and is unparseable as a change feed. Trigger-based replication can do it but runs application code on every write, with much greater overhead and more ways to break (Kleppmann, DDIA ch. 5, "Implementation of Replication Logs").</details>

## Sources
- [Designing Data-Intensive Applications (Kleppmann, 1st ed.)](https://dataintensive.net/) — Kleppmann, 1st ed. (2017) — ch. 5 "Replication", first half: "Leaders and Followers", "Synchronous Versus Asynchronous Replication", "Setting Up New Followers", "Handling Node Outages" (incl. "Follower failure: Catch-up recovery" and "Leader failure: Failover"), "Implementation of Replication Logs" — the whole argument, terminology, the GitHub autoincrement/Redis incident and the four log implementations in `## The idea` restate these sections. The publisher page was not reachable from this run (outbound HTTPS refused, checked 2026-12-03), so the URL is unverified and the citations point at the book itself; accessed 2026-12-03.
- [PostgreSQL documentation — Log-Shipping Standby Servers](https://www.postgresql.org/docs/current/warm-standby.html) — PostgreSQL Global Development Group — sections "Streaming Replication" and "Failover" — the concrete shape of §5.3 (a base backup records its WAL start position and the standby streams forward from it, which is the log sequence number the book names) and the manual-vs-automatic failover stance. Cited by section name only: the page was not reachable from this run (checked 2026-12-03), so nothing is quoted from it rather than inventing a quote; accessed 2026-12-03.
- [Patterns of Distributed Systems (Unmesh Joshi, martinfowler.com)](https://martinfowler.com/articles/patterns-of-distributed-systems/) — Unmesh Joshi, martinfowler.com — patterns "Leader and Followers", "Write-Ahead Log", "High-Water Mark" — the "Beyond the book" paragraph in §5.5: the same machinery named as patterns, and the high-water-mark rule that keeps readers from seeing entries a failover could still discard. Cited by pattern name only: the page was not reachable from this run (checked 2026-12-03), so nothing is quoted; accessed 2026-12-03.

## Next on this track
Next on Designing Data-Intensive Applications: **Problems with replication lag** (rung 10 of 26, Intermediate) — what the 30-write gap in this Lab does to a client that reads its own writes.
