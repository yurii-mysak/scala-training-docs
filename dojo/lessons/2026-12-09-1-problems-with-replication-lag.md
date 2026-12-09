---
id: 2026-12-09-1
date: 2026-12-09
day: 54
slot: core
track: ddia
domain: ddia
rung: ddia-10
level: I
title: Problems with replication lag
est_min: 20
files_to: 06-databases-and-distributed-data
status: sent
sent_at: 2026-12-09T06:53:37Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Designing Data-Intensive Applications (Kleppmann, 1st ed.)
  url: https://dataintensive.net/
- title: Jepsen — Consistency Models
  url: https://jepsen.io/consistency
---
# Problems with replication lag

> Designing Data-Intensive Applications · Intermediate · ~20 min · rung 10 of 26 · needs: Leaders and followers — single-leader replication (ddia-09)

## Why this matters
Every time you put an Akka service in front of a Postgres primary plus read replicas, you buy read throughput with a window in which a client can see the past; the bug reports that come back ("I changed the plan and the page still shows the old one") are not flaky tests, they are this window. The three anomalies below are the vocabulary for arguing about it: instead of "the replica is slow", you say which of read-your-writes, monotonic reads or consistent prefix reads is being violated, and the fix follows from the name. As a product owner you will be asked "can we just read from the replica?" — the honest answer is a routing rule with a measurable cost, and this rung gives you the three rules, their price, and the point where only a transaction will do.

## The idea

> Chapter map: Designing Data-Intensive Applications (Kleppmann, 1st ed., 2017), ch. 5 Replication, second half — § Problems with Replication Lag, § Reading Your Own Writes, § Monotonic Reads, § Consistent Prefix Reads, § Solutions for Replication Lag. The book does not number its sections; §5.6–§5.10 below continue this track's own numbering, matched to your copy by name. https://dataintensive.net/

### §5.6 Problems with Replication Lag
Leader-based replication gives one **leader** that accepts all writes and several **followers** that apply its change stream and answer reads. Making every follower synchronous is impractical, so the usual configuration is asynchronous — the leader confirms a write without waiting for any follower — and that buys a **read-scaling architecture**: add followers, add read capacity, wherever reads vastly outnumber writes (Kleppmann, DDIA ch. 5, "Problems with Replication Lag").

The price is that a follower can answer with old data. The delay between a write committing on the leader and becoming visible on a follower is the **replication lag**. Stop writing and every replica catches up — **eventual consistency**, where "eventual" is deliberately vague: normally a fraction of a second, but seconds or minutes under load, with nothing bounding it. The chapter then names three things users notice when the lag is large.

```mermaid
sequenceDiagram
    participant U as User
    participant L as Leader
    participant F1 as Follower 1 — lag 200 ms
    participant F2 as Follower 2 — lag 3000 ms
    U->>L: t=1000 ms, write plan=unlimited
    L--)F1: change stream, applied at t=1200 ms
    L--)F2: change stream, applied at t=4000 ms
    U->>F2: t=1200 ms, reload the page
    F2-->>U: plan=basic — read-your-writes violated
    U->>F1: t=3400 ms, refresh wash history
    F1-->>U: washes=3
    U->>F2: t=3600 ms, refresh again
    F2-->>U: washes=1 — monotonic reads violated
```
*Figure 1: one write and three reads on one timeline — the first read misses the user's own write, the two refreshes shrink the history. Source: Kleppmann, DDIA ch. 5, "Problems with Replication Lag", https://dataintensive.net/, with this lesson's lab numbers.*

### §5.7 Reading Your Own Writes
Kleppmann's running example is a user who posts a **comment**. The write goes to the leader; the page reloads, the read lands on a follower that has not received it yet, and the comment is gone. The data looks lost, so the user posts it again (Kleppmann, DDIA ch. 5, "Reading Your Own Writes").

The fix is **read-after-write consistency**, also called **read-your-writes consistency**: a user always sees updates *they themselves* submitted, and nothing is promised about other users' writes. Jepsen states it formally (the formalisation there is credited to Viotti and Vukolić):

> "if a process performs a write w, and that same process performs a subsequent read r, then r must observe w's effects."
> — Jepsen, *Consistency Models — Read Your Writes*, accessed 2026-12-09, https://jepsen.io/consistency/models/read-your-writes

Jepsen classes it as **sticky available**: during a partition every node can keep serving, as long as each client keeps talking to the same server (paraphrased from that page, not a quotation).

Four implementation techniques (Kleppmann, DDIA ch. 5, "Reading Your Own Writes"):
1. **Read from the leader anything the user may have modified**: own profile from the leader, everyone else's from a follower.
2. **Track that user's last update time** when most things are editable, and serve their reads from the leader for about a minute afterwards; also stop routing reads to a follower more than a minute behind.
3. **Let the client remember the position of its most recent write** and serve that user only from a replica at least that current. The position may be a wall-clock timestamp or a **logical timestamp** — a monotonically increasing log position, needing no clock agreement.
4. **Route the user to the leader's datacenter** when replicas span datacenters.

Two complications are **cross-device**: a write made on the phone must be visible on the laptop, so the last-write position must be held centrally per user, not in one client; and datacenter routing must land every device of that user in the same datacenter — which home broadband and a mobile network will not arrange by themselves.

```scala
val log = Vector(200L -> "wash 1", 1000L -> "plan=unlimited")
def plans(t: Long, lag: Long) = log.filter(_._1 <= t - lag).map(_._2).filter(_.head == 'p')
def planAt(t: Long, lag: Long) = plans(t, lag).lastOption.getOrElse("plan=basic")
println(s"the leader committed plan=unlimited at t=1000 ms")
println(s"read at t=1200 ms, follower-1 (lag  200 ms) -> ${planAt(1200, 200)}")
println(s"read at t=1200 ms, follower-2 (lag 3000 ms) -> ${planAt(1200, 3000)}")
```

```text
the leader committed plan=unlimited at t=1000 ms
read at t=1200 ms, follower-1 (lag  200 ms) -> plan=unlimited
read at t=1200 ms, follower-2 (lag 3000 ms) -> plan=basic
```

The same read, at the same instant, is right on one follower and wrong on the other: read-your-writes is a property of the *route*, not of the database.

### §5.8 Monotonic Reads
The second anomaly is a user **seeing things move backward in time**. In the book, user 2345 runs the same query twice: the first read hits a low-lag follower and shows a comment, the second a laggier follower and the comment is gone — nothing was deleted, the second replica had simply not reached that point in the log (Kleppmann, DDIA ch. 5, "Monotonic Reads").

**Monotonic reads** is the guarantee that successive reads by one user never go backwards. Jepsen's formal statement, again credited there to Viotti and Vukolić:

> "if a process performs read r1, then r2, then r2 cannot observe a state prior to the writes which were reflected in r1" … "intuitively, reads cannot go backwards"
> — Jepsen, *Consistency Models — Monotonic Reads*, accessed 2026-12-09, https://jepsen.io/consistency/models/monotonic-reads

Jepsen classes monotonic reads as **totally available**: unlike read-your-writes it needs no stickiness, so every node can answer during a partition (paraphrased from that page). It is weaker than strong consistency, stronger than eventual: reads may be stale, but may not regress. The implementation is one routing rule — **each user always reads from the same replica**, picked by a hash of the user ID, with a rebalance if it fails.

```scala
val washes = Vector(200L, 1500L, 3000L)
def countAt(t: Long, lag: Long) = washes.count(_ <= t - lag)
val reads = Vector((3400L, "follower-1", 200L), (3600L, "follower-2", 3000L))
var prev = -1
for (t, name, lag) <- reads do
  val n = countAt(t, lag)
  val flag = if prev >= 0 && n < prev then "time went backwards" else "ok"
  println(f"read t=$t%4d ms on $name%-10s (lag $lag%4d ms) -> washes=$n  [$flag]")
  prev = n
```

```text
read t=3400 ms on follower-1 (lag  200 ms) -> washes=3  [ok]
read t=3600 ms on follower-2 (lag 3000 ms) -> washes=1  [time went backwards]
```

Two hundred milliseconds of wall-clock time later the history shrank from three entries to one: the user's clock ran forwards while the data ran back 2.6 seconds.

![Washes each replica returns over the timeline](assets/2026-12-09-1-chart-1.png)

*Figure 2: the wash history as each replica sees it; the vertical gap between curves is the staleness a read at that instant returns. Generated from the lab output, Step 3, `python3 dojo/engine/run_lab.py 2026-12-09-1`.*

### §5.9 Consistent Prefix Reads
The third anomaly breaks **causality**, and the book illustrates it with Mr. Poons and Mrs. Cake, who can see about ten seconds into the future. He asks how far ahead she can see; she answers "about ten seconds". An observer whose system delivers her answer before his question hears the reply first and concludes she is clairvoyant (Kleppmann, DDIA ch. 5, "Consistent Prefix Reads").

**Consistent prefix reads** is the guarantee that if writes happen in a certain order, anyone reading them sees them in that order. It is specific to **partitioned (sharded)** databases: an unpartitioned single-leader database applies writes in one order, so a follower always holds a prefix of that history; with many partitions each has its own leader and its own lag, and there is no global ordering. One solution is to put writes that are **causally related to each other in the same partition**, under one leader and one lag. That is not always efficient — a chat room and a user timeline want different partition keys — so the alternative is tracking causal dependencies explicitly, the "happens-before" machinery of ch. 5's conflict section and ch. 9.

### §5.10 Solutions for Replication Lag
The chapter closes with an instruction, not a technique: **think about how the application behaves if the replication lag grows to minutes**. If users would suffer, design for a stronger guarantee such as read-after-write; if it is genuinely fine, record that you decided so. **Pretending replication is synchronous when it is asynchronous is a recipe for problems** — code that is correct in testing, at a millisecond of lag, is wrong in production.

His last point is the hand-off: application developers should not have to worry about this, and providing a stronger guarantee so the application stays simple is what **transactions** are for (Kleppmann, DDIA ch. 5, "Solutions for Replication Lag"; ch. 7). Single-node transactions are old; moving to distributed databases, many systems abandoned them as too expensive and declared eventual consistency inevitable — a claim the book takes apart later.

Beyond the book: these guarantees sit in a lattice. Jepsen's map places read-your-writes, monotonic reads and monotonic writes under PRAM, below causal consistency, sequential and linearizable — so causal consistency gives you all three for free.

```mermaid
flowchart TD
    SS["Strict serializable"] --> LIN["Linearizable"]
    LIN --> SEQ["Sequential"]
    SEQ --> CAU["Causal"]
    CAU --> PRAM["PRAM"]
    CAU --> WFR["Writes follow reads"]
    PRAM --> RYW["Read your writes - sticky available"]
    PRAM --> MR["Monotonic reads - totally available"]
    PRAM --> MW["Monotonic writes"]
```
*Figure 3: where this lesson's three guarantees sit among the consistency models, and what each costs in availability. Adapted from Jepsen, Consistency Models, https://jepsen.io/consistency*

## Lab
Question the lab answers: with one leader and two followers lagging 200 ms and 3 s, which reads of a car-wash membership app go wrong, which guarantee does each one violate, and do the two cheap routing fixes actually remove them?

### Step 1 — model the replicas and replay the three scenarios
The model is deliberately literal: the leader holds an ordered log of writes with commit times, and a follower with lag L answering a read at time `t` returns the leader's state **as of `t - L`**. Everything else — plan, wash count, chat messages — is derived from that one rule. The program prints, for every read, the wall-clock time, the replica, the state time it resolved to, what it returned and which guarantee that breaks; then it re-runs the same reads with the two fixes.

```scala
// file: Lab.scala
// Replication lag on a car-wash membership app: one leader, two asynchronous followers.

type Ms = Long

enum Ev:
  case Wash(n: Int)
  case Plan(name: String)
  case Msg(partition: String, text: String)

case class Write(t: Ms, ev: Ev)

val leaderLog: Vector[Write] = Vector(
  Write(200,  Ev.Wash(1)),
  Write(1000, Ev.Plan("unlimited")),
  Write(1500, Ev.Wash(2)),
  Write(3000, Ev.Wash(3)),
  Write(5000, Ev.Msg("CHAT-A", "question: my card was declined")),
  Write(5100, Ev.Msg("CHAT-B", "answer: card re-authorised, try again"))
)

case class Replica(name: String, lagMs: Ms):
  def asOf(t: Ms): Ms = t - lagMs
  def visible(t: Ms): Vector[Write] = leaderLog.filter(_.t <= asOf(t))
  def plan(t: Ms): String =
    visible(t).collect { case Write(_, Ev.Plan(p)) => p }.lastOption.getOrElse("basic")
  def washes(t: Ms): Int = visible(t).count { case Write(_, Ev.Wash(_)) => true; case _ => false }
  def msgs(t: Ms, part: String): Vector[String] =
    visible(t).collect { case Write(_, Ev.Msg(p, s)) if p == part => s }

val leader = Replica("leader", 0)
val f1     = Replica("follower-1", 200)
val f2     = Replica("follower-2", 3000)
val followers = Vector(f1, f2)

def row(t: Ms, r: Replica, what: String, verdict: String): Unit =
  println(f"  read  t=$t%5d ms  ${r.name}%-10s lag=${r.lagMs}%4d  state as of t=${r.asOf(t)}%6d ms  $what%-28s $verdict")

@main def lab(): Unit =
  println("=== Step 1: three reads against asynchronous followers, round-robin routing ===")

  println("\n-- Scenario 1: the customer upgrades the plan at t=1000 ms, then reloads at t=1200 ms")
  val t1 = 1200L
  val r1 = followers(1)            // round-robin sent this reload to follower-2
  row(t1, r1, s"plan=${r1.plan(t1)}", if r1.plan(t1) == leader.plan(t1) then "ok" else "VIOLATES read-your-writes")

  println("\n-- Scenario 2: the customer refreshes the wash-history list twice")
  val reads2 = Vector(3400L -> followers(0), 3600L -> followers(1))
  var prev = -1
  for (t, r) <- reads2 do
    val w = r.washes(t)
    val v = if prev >= 0 && w < prev then "VIOLATES monotonic reads" else "ok"
    row(t, r, s"washes=$w", v)
    prev = w

  println("\n-- Scenario 3: a support chat, question in CHAT-A, answer in CHAT-B")
  val t3 = 5400L
  val pa = Replica("CHAT-A rep", 3000)
  val pb = Replica("CHAT-B rep", 200)
  val qs = pa.msgs(t3, "CHAT-A")
  val as = pb.msgs(t3, "CHAT-B")
  row(t3, pa, s"CHAT-A=${qs.size} msg", if qs.isEmpty then "question not yet visible" else "ok")
  row(t3, pb, s"CHAT-B=${as.size} msg", if as.nonEmpty && qs.isEmpty then "VIOLATES consistent prefix reads" else "ok")
  if as.nonEmpty && qs.isEmpty then println(s"         the reader sees only: \"${as.head}\"")

  println("\n=== Step 2: the two cheapest fixes, same reads replayed ===")

  val windowMs = 5000L
  val lastWriteAt = 1000L
  def routeAfterWrite(t: Ms): Replica =
    if t - lastWriteAt < windowMs then leader else followers(1)
  println(f"\n-- Fix 1: read from the leader for $windowMs ms after the customer's own write")
  val rf1 = routeAfterWrite(t1)
  println(f"  t=$t1 ms - lastWrite=$lastWriteAt ms = ${t1 - lastWriteAt} ms < $windowMs ms window -> route to ${rf1.name}")
  row(t1, rf1, s"plan=${rf1.plan(t1)}", if rf1.plan(t1) == leader.plan(t1) then "ok: read-your-writes held" else "still broken")

  val customerId = "cust-4815"
  val h = math.abs(customerId.hashCode)
  val sticky = followers(h % followers.size)
  println(f"\n-- Fix 2: sticky routing, hash($customerId) = $h, $h %% 2 = ${h % 2} -> ${sticky.name}")
  var prev2 = -1
  for (t, _) <- reads2 do
    val w = sticky.washes(t)
    val v = if prev2 >= 0 && w < prev2 then "VIOLATES monotonic reads" else "ok: never goes backwards"
    row(t, sticky, s"washes=$w", v)
    prev2 = w

  println("\n-- Fix 3 for scenario 3: no routing trick helps; the two messages must share a partition")
  val oneP = Replica("CHAT rep", 3000)
  val both = leaderLog.collect { case Write(ti, Ev.Msg(_, s)) => (ti, s) }.filter(_._1 <= oneP.asOf(8400))
  println(f"  one partition, lag=${oneP.lagMs} ms, read at t=8400 ms -> ${both.size} msg, in leader order:")
  for (ti, s) <- both do println(f"    t=$ti%5d ms  $s")

  println("\n=== Step 3: how many washes each replica shows over the timeline ===")
  println("     t(ms)  leader  follower-1  follower-2")
  for t <- 0L to 6000L by 500L do
    println(f"  $t%6d  ${leader.washes(t)}%6d  ${f1.washes(t)}%10d  ${f2.washes(t)}%10d")

  val before = Vector(1, 1, 1)
  val after  = Vector(0, 0, 1)
  println("\n=== Step 4: anomalies per scenario, before and after the fixes ===")
  for i <- 0 until 3 do
    println(f"  scenario ${i + 1}  before=${before(i)}  after=${after(i)}")
```

### Step 2 — run it
Run it with `python3 dojo/engine/run_lab.py 2026-12-09-1` (locally: `scala Lab.scala`). Real output:

```text
=== Step 1: three reads against asynchronous followers, round-robin routing ===

-- Scenario 1: the customer upgrades the plan at t=1000 ms, then reloads at t=1200 ms
  read  t= 1200 ms  follower-2 lag=3000  state as of t= -1800 ms  plan=basic                   VIOLATES read-your-writes

-- Scenario 2: the customer refreshes the wash-history list twice
  read  t= 3400 ms  follower-1 lag= 200  state as of t=  3200 ms  washes=3                     ok
  read  t= 3600 ms  follower-2 lag=3000  state as of t=   600 ms  washes=1                     VIOLATES monotonic reads

-- Scenario 3: a support chat, question in CHAT-A, answer in CHAT-B
  read  t= 5400 ms  CHAT-A rep lag=3000  state as of t=  2400 ms  CHAT-A=0 msg                 question not yet visible
  read  t= 5400 ms  CHAT-B rep lag= 200  state as of t=  5200 ms  CHAT-B=1 msg                 VIOLATES consistent prefix reads
         the reader sees only: "answer: card re-authorised, try again"

=== Step 2: the two cheapest fixes, same reads replayed ===

-- Fix 1: read from the leader for 5000 ms after the customer's own write
  t=1200 ms - lastWrite=1000 ms = 200 ms < 5000 ms window -> route to leader
  read  t= 1200 ms  leader     lag=   0  state as of t=  1200 ms  plan=unlimited               ok: read-your-writes held

-- Fix 2: sticky routing, hash(cust-4815) = 1548866274, 1548866274 % 2 = 0 -> follower-1
  read  t= 3400 ms  follower-1 lag= 200  state as of t=  3200 ms  washes=3                     ok: never goes backwards
  read  t= 3600 ms  follower-1 lag= 200  state as of t=  3400 ms  washes=3                     ok: never goes backwards

-- Fix 3 for scenario 3: no routing trick helps; the two messages must share a partition
  one partition, lag=3000 ms, read at t=8400 ms -> 2 msg, in leader order:
    t= 5000 ms  question: my card was declined
    t= 5100 ms  answer: card re-authorised, try again

=== Step 3: how many washes each replica shows over the timeline ===
     t(ms)  leader  follower-1  follower-2
       0       0           0           0
     500       1           1           0
    1000       1           1           0
    1500       2           1           0
    2000       2           2           0
    2500       2           2           0
    3000       3           2           0
    3500       3           3           1
    4000       3           3           1
    4500       3           3           2
    5000       3           3           2
    5500       3           3           2
    6000       3           3           3

=== Step 4: anomalies per scenario, before and after the fixes ===
  scenario 1  before=1  after=0
  scenario 2  before=1  after=0
  scenario 3  before=1  after=1
```

### Reading the output
Every read line has the same five fields. `t=…` is the wall-clock moment of the read. `lag=…` is how far that replica trails the leader, in milliseconds — **lower is better**, and the leader's lag is 0 by definition. `state as of t=…` is the only derived number that matters: `t - lag`, the instant of the leader's history the replica is actually showing you. Then the value returned, then the guarantee verdict. A negative `state as of` means the replica is showing a moment before the simulation started, i.e. an empty database.

| scenario | read at | replica | lag (ms) | state as of | returned | guarantee broken |
|---|---|---|---|---|---|---|
| 1 | 1200 ms | follower-2 | 3000 | −1800 ms | plan=basic | read-your-writes |
| 2 (first) | 3400 ms | follower-1 | 200 | 3200 ms | washes=3 | — |
| 2 (second) | 3600 ms | follower-2 | 3000 | 600 ms | washes=1 | monotonic reads |
| 3 | 5400 ms | CHAT-A rep | 3000 | 2400 ms | 0 messages | — |
| 3 | 5400 ms | CHAT-B rep | 200 | 5200 ms | 1 message (the answer) | consistent prefix reads |

The arithmetic, traced for scenario 1: the customer's upgrade commits on the leader at t = 1000 ms. The reload happens at t = 1200 ms and round-robin routing sends it to follower-2, whose lag is 3000 ms, so the state it serves is as of 1200 − 3000 = **−1800 ms**. Every write in the log has a commit time of 200 ms or later, and 200 > −1800, so *nothing* is visible: the plan falls back to its default `basic` and the wash count is 0. The customer sees the plan they just paid to leave.

Scenario 2 traces the same way: 3400 − 200 = 3200 ms, and the washes committed at 200, 1500 and 3000 ms are all ≤ 3200, so three washes. Then 3600 − 3000 = 600 ms, and only the wash at 200 ms is ≤ 600, so one wash. Wall-clock time advanced 200 ms; the data went back 2600 ms.

**Verdict (Step 1):** all three anomalies reproduce from a single rule — a replica answers with the leader's state as of `t − lag` — with no faults, no bugs and no lost writes. Asynchronous replication alone is enough to produce them.

Step 2 replays the same reads with the fixes. Fix 1 computes 1200 − 1000 = 200 ms elapsed since the customer's own write, which is inside the 5000 ms leader-read window, so the read is routed to the leader (`state as of t = 1200 ms`) and returns `plan=unlimited`. Fix 2 hashes the customer id: `hash(cust-4815) = 1548866274`, and 1548866274 mod 2 = 0, so **both** refreshes go to follower-1 and return `washes=3` then `washes=3` — still 200 ms stale, but never decreasing.

**Verdict (Step 2):** scenario 1 and scenario 2 are fixed by routing alone, at the cost of some read traffic moving back to the leader (fix 1) and of giving up free load balancing (fix 2). Scenario 3 is not fixed by routing, because the question and the answer live in different partitions with independent lags — the only cheap remedy is to put causally related messages in the same partition, as the last block shows: with one partition at lag 3000 ms, a read at t = 8400 ms returns both messages in the leader's order, question at 5000 ms before answer at 5100 ms.

**Verdict (Step 3 and 4):** the timeline table is the chart in Figure 2 — at t = 3500 ms the leader and follower-1 show 3 washes while follower-2 shows 1, and the three curves only converge at t = 6000 ms, 3000 ms after the last write. Anomaly counts go from 1/1/1 to 0/0/1.

### Cause → consequence
1. **Cause:** the leader acknowledges a write without waiting for followers, so each follower trails it by its own lag (200 ms and 3000 ms here).
2. **Mechanism:** a read is answered by whichever replica the load balancer picked, and that replica returns the leader's state as of `t − lag`; different reads by the same user can resolve to different, even decreasing, state times.
3. **Consequence:** three user-visible anomalies — your own write missing (read-your-writes), the list shrinking between refreshes (monotonic reads), and an answer arriving before its question across partitions (consistent prefix reads).
4. **What this means for your work:** in your services, decide per endpoint which guarantee it needs before you point it at a replica. Endpoints that read back something the caller just wrote go to the primary, or carry the caller's last write position (Postgres `pg_current_wal_lsn()` compared against the replica's replay LSN) so a stale replica is skipped. Endpoints a user polls repeatedly get sticky routing by user id. Anything where ordering across entities is visible — a chat, an audit trail, an event feed — gets a partition key that keeps causally related records together, because no routing trick can rebuild an order that was never there. And write the lag assumption in the ticket: code that is correct at 1 ms of lag and wrong at 3 s is code that passes every test you have.

## Self-check
1. A customer changes their plan on the mobile app and immediately opens the same account page on a laptop, which shows the old plan. Which guarantee is violated, and why does the "read from the leader for 60 seconds after your own write" trick not fix it by itself? <details><summary>Answer</summary>Read-after-write (read-your-writes) consistency. The trick depends on knowing that <em>this user</em> wrote recently, and that fact lives in whatever the client remembers — the phone's session, not the laptop's. Cross-device read-after-write needs the timestamp or log position of the user's most recent write to be kept centrally (keyed by user, not by session), and, if replicas sit in different datacenters, all of that user's devices must be routed to the same datacenter, which their networks will not do on their own (Kleppmann, DDIA ch. 5, "Reading Your Own Writes").</details>
2. Your wash-history endpoint is behind a round-robin load balancer over two followers with lags of 200 ms and 3 s. A customer refreshes at t = 3400 ms and again at t = 3600 ms. What exactly do they see, and what is the one-line fix? <details><summary>Answer</summary>3400 − 200 = 3200 ms of leader history, so three washes; then 3600 − 3000 = 600 ms of leader history, so one wash — the list shrinks, violating monotonic reads. The fix is to stop choosing a replica at random: route each user to the same replica, picked by a hash of the user id (with a rebalance when that replica fails). In the lab, hash("cust-4815") mod 2 = 0 pins the customer to follower-1 and both refreshes return washes=3.</details>
3. Why is consistent prefix reads a problem that only shows up once the data is partitioned, and what is the cheapest structural fix? <details><summary>Answer</summary>A single-leader, unpartitioned database applies all writes in one order, so any follower holds a prefix of that one history and can never show an effect without its cause. With many partitions each has its own leader and its own replication lag, and there is no global ordering of writes across them, so a late question and a prompt answer can be observed in the wrong order. The cheapest fix is to route causally related writes to the same partition so they share one leader and one lag; where that is not efficient, the dependencies must be tracked explicitly (Kleppmann, DDIA ch. 5, "Consistent Prefix Reads").</details>

## Sources
- [Designing Data-Intensive Applications (Kleppmann, 1st ed.)](https://dataintensive.net/) — ch. 5 "Replication", § "Problems with Replication Lag" → "Reading Your Own Writes", "Monotonic Reads", "Consistent Prefix Reads", "Solutions for Replication Lag": the three guarantees, the comment and Mr. Poons / Mrs. Cake examples, the four read-after-write techniques, the sticky-replica fix, and the hand-off to transactions in ch. 7 (accessed 2026-12-09).
- [Jepsen — Consistency Models: Read Your Writes](https://jepsen.io/consistency/models/read-your-writes) — the quoted formal definition of read-your-writes (credited there to Viotti and Vukolić) and its classification as sticky available (accessed 2026-12-09).
- [Jepsen — Consistency Models: Monotonic Reads](https://jepsen.io/consistency/models/monotonic-reads) — the quoted formal definition of monotonic reads, the phrase that reads cannot go backwards, and its classification as totally available; the model map at [jepsen.io/consistency](https://jepsen.io/consistency) is the source for Figure 3 (accessed 2026-12-09).

## Next on this track
Next on Designing Data-Intensive Applications: **Multi-leader and leaderless replication, quorums** (rung 11 of 26, Intermediate).
