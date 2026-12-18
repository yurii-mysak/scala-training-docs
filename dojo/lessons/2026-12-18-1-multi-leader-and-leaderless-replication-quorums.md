---
id: 2026-12-18-1
date: 2026-12-18
day: 60
slot: core
track: ddia
domain: ddia
rung: ddia-11
level: I
title: Multi-leader and leaderless replication, quorums
est_min: 30
files_to: 06-databases-and-distributed-data
status: sent
sent_at: 2026-12-18T06:53:54Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Designing Data-Intensive Applications (Kleppmann, 1st ed.)
  url: https://dataintensive.net/
- title: Dynamo — Amazon's Highly Available Key-value Store (DeCandia et al., SOSP 2007)
  url: https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf
---
# Multi-leader and leaderless replication, quorums

> Designing Data-Intensive Applications · Intermediate · ~30 min · rung 11 of 26 · needs: Problems with replication lag (ddia-10)

## Why this matters
Cassandra, which you have run in production, is a direct descendant of the Dynamo design in the second half of this chapter: every `CONSISTENCY QUORUM` you typed was you picking a point on the `w + r > n` curve, and every "the API returned the old value" ticket was a point just off it.
The multi-leader half is the architecture you inherit the moment someone says "second datacentre" or "it has to work offline" — and the conflict resolution it forces on you is a product decision, not a database setting.
The part worth your time as a PO is where the guarantees stop: sloppy quorums, concurrent writes, partially failed writes and clock skew are the reasons "set it to QUORUM and we're consistent" is false, and this rung gives you the numbers to say so.

## The idea

> Chapter map: Designing Data-Intensive Applications (Kleppmann, 1st ed., 2017), ch. 5 Replication, the rest of the chapter — "Multi-Leader Replication", "Handling Write Conflicts", "Multi-Leader Replication Topologies", "Leaderless Replication", "Writing to the Database When a Node Is Down", "Limitations of Quorum Consistency", "Sloppy Quorums and Hinted Handoff", "Detecting Concurrent Writes". The book numbers no sections; §5.11–§5.17 continue this track's numbering, matched to your copy by name. https://dataintensive.net/

### §5.11 "Multi-Leader Replication"
**Multi-leader** replication (*master–master*, *active/active*) lets more than one node accept writes, each leader also a follower of the others. Three cases justify it (Kleppmann, DDIA ch. 5, "Multi-Leader Replication"). **Multi-datacentre**: one leader per datacentre, async between them — local write latency, and each survives an outage or a cut link; the price is concurrent modification of one record in two places, plus trouble with autoincrement keys, triggers and constraints. **Offline clients**: a calendar on phone, laptop and desktop, each device a leader accepting writes offline (CouchDB) — the same architecture at a lag of hours. **Collaborative editing**: in Google Docs, avoiding conflicts means locking, which is single-leader again, so fast collaboration means a one-keystroke unit of change and every multi-leader problem with it.

### §5.12 "Handling Write Conflicts"
The running example: a wiki page titled `A`; user 1 changes it to `B` at leader 1, user 2 to `C` at leader 2. Both succeed locally and the conflict surfaces later; detecting it synchronously would throw away multi-leader's only advantage (Kleppmann, DDIA ch. 5, "Handling Write Conflicts"). **Avoid conflicts**: route every write for a record to one leader — a user's edits always to their home datacentre. Recommended, and it breaks when an outage or a relocated user forces rerouting. **Converge**: multi-leader gives writes no order, so every replica must reach the same value by a rule — **last write wins** (highest write ID or timestamp; popular, prone to data loss), highest replica ID wins (same loss), **merge** the values (`B/C`), or **record the conflict** for application code, resolved **on write** (Bucardo) or **on read** (all versions kept for the next read — CouchDB), per row, not per transaction. And "conflict" is slippery: two bookings of one meeting room share no record yet break the invariant.

### §5.13 "Multi-Leader Replication Topologies"
A **replication topology** is the set of paths writes propagate along: **all-to-all**, **circular** (MySQL's default) or **star** (Kleppmann, DDIA ch. 5, "Multi-Leader Replication Topologies").

```mermaid
flowchart TD
    subgraph ATA["All-to-all: no single point of failure, messages can overtake"]
      A1["EU"] --- A2["US"]
      A2 --- A3["APAC"]
      A1 --- A3
    end
    subgraph CIR["Circular, MySQL default: one dead node stops the ring"]
      C1["EU"] --> C2["US"]
      C2 --> C3["APAC"]
      C3 --> C1
    end
    subgraph STR["Star: the root relays, and is the single point of failure"]
      S1["EU"] --> S0["root"]
      S0 --> S2["US"]
      S0 --> S3["APAC"]
    end
    ATA ~~~ CIR
    CIR ~~~ STR
```
*Figure 1: the three topologies. Source: Kleppmann, DDIA ch. 5, "Multi-Leader Replication Topologies", https://dataintensive.net/*

In circular and star topologies a write passes through nodes that did not originate it, so each write is tagged with the identifiers of the nodes it has visited and a node drops a write carrying its own tag — that stops infinite loops. All-to-all's own weakness is that messages overtake each other: an `INSERT` at leader 1 and a later `UPDATE` at leader 2 can reach leader 3 in the wrong order. Untrustworthy clocks rule out timestamps here; **version vectors** (§5.17) work.

### §5.14 "Leaderless Replication" and "Writing to the Database When a Node Is Down"
In **leaderless** replication — Dynamo and its descendants Riak, Cassandra, Voldemort — no node is privileged: the client sends every write to several replicas in parallel, or a **coordinator** does it on its behalf, enforcing no ordering (Kleppmann, DDIA ch. 5, "Leaderless Replication"). With n = 3 and one replica down there is **no failover**: two acknowledgements count as success, and the down replica comes back holding stale data. Two mechanisms catch it up (Kleppmann, DDIA ch. 5, "Writing to the Database When a Node Is Down"). **Read repair**: the client reads several replicas at once, sees an older version and writes the newer value back — good for frequently read values. **Anti-entropy**: a background process comparing replicas and copying what is missing, in no order and possibly after a long delay. Not every system has one, and without it a rarely read value sits on fewer replicas than you think, costing durability. Dynamo uses Merkle trees for it (DeCandia et al., *Dynamo*, "Replica synchronization").

```mermaid
flowchart TD
    W["Client writes cart = milk+eggs with w = 2"] --> CO["Coordinator sends it to all three replicas"]
    CO --> A0["R0 stores v2, acks"]
    CO --> A1["R1 stores v2, acks"]
    CO --> A2["R2 is down, no ack, keeps v1"]
    A0 --> OK["2 acks is at least w = 2, write reported OK"]
    A1 --> OK
    A2 --> BACK["R2 restarts, still holding v1, told nothing"]
    OK --> RD["Client reads cart with r = 2"]
    BACK --> RD
    RD --> S0["R2 replies v1 milk, stale"]
    RD --> S1["R0 replies v2 milk+eggs, fresh"]
    S0 --> WIN["Highest version wins, v2 returned to the client"]
    S1 --> WIN
    WIN --> RR["Read repair writes v2 back to R2"]
```
*Figure 2: a write two of three replicas accept, a quorum read that catches the third, and the read repair that fixes it. Source: Kleppmann, DDIA ch. 5, "Writing to the Database When a Node Is Down", https://dataintensive.net/*

The **quorum condition** follows: with n replicas, if every write is confirmed by w and every read queries r, then **w + r > n** forces the two sets to overlap, and the read takes the highest version it sees. All three are configurable; n = 5, w = 3, r = 3 tolerates two unavailable nodes.

### §5.15 "Limitations of Quorum Consistency"
Setting w + r ≤ n buys latency and availability and costs freshness. The staleness is combinatorial: the read misses the write when all r replicas come from the n − w that did not take it.

```scala
def c(n: Int, k: Int): Long =
  if k < 0 || k > n then 0L else (1 to k).foldLeft(1L)((a, i) => a * (n - k + i) / i)
def pStale(n: Int, w: Int, r: Int) = c(n - w, r).toDouble / c(n, r) * 100
for (n, w, r) <- Seq((3, 1, 2), (3, 2, 2), (5, 2, 3), (5, 3, 3)) do
  val overlap = if w + r > n then "overlap guaranteed" else "disjoint sets possible"
  println(f"n=$n w=$w r=$r -> C(${n - w},$r)/C($n,$r) = ${pStale(n, w, r)}%5.1f%% stale  $overlap")
```

```text
n=3 w=1 r=2 -> C(2,2)/C(3,2) =  33.3% stale  disjoint sets possible
n=3 w=2 r=2 -> C(1,2)/C(3,2) =   0.0% stale  overlap guaranteed
n=5 w=2 r=3 -> C(3,3)/C(5,3) =  10.0% stale  disjoint sets possible
n=5 w=3 r=3 -> C(2,3)/C(5,3) =   0.0% stale  overlap guaranteed
```

The moment w + r > n the numerator `C(n − w, r)` is zero — you cannot choose r replicas out of fewer than r. That is the whole quorum argument in one binomial coefficient.

![Stale-read rate for every (w, r) pair at n = 5](assets/2026-12-18-1-chart-1.png)

*Figure 3: measured stale-read percentage for all 25 (w, r) pairs at n = 5, 10,000 rounds each; the zero region is exactly where w + r > 5. Generated from Step 3 of the lab output, `python3 dojo/engine/run_lab.py 2026-12-18-1`.*

Even so, w + r > n does not guarantee a fresh read (Kleppmann, DDIA ch. 5, "Limitations of Quorum Consistency"):

- a **sloppy quorum** puts the w writes on different nodes than the r reads;
- **concurrent writes** have no "latest", and choosing by timestamp lets clock skew drop one;
- a **write concurrent with a read** may be on some replicas only;
- a **partially failed write** that reached fewer than w replicas and was not rolled back may or may not resurface (Step 5 of the lab);
- a node holding the new value may **fail and be restored from an old backup**, dropping the count below w unnoticed.

Dynamo-style stores are optimised for eventual consistency; stronger guarantees need transactions (ch. 7) or consensus (ch. 9). Monitoring is harder too — no write order to lag behind, and with read repair alone nothing bounds a value's age.

### §5.16 "Sloppy Quorums and Hinted Handoff"
A network interruption can cut a client off from many healthy nodes, leaving fewer than w or r reachable *from it*. Return errors, or accept the write onto whatever nodes are reachable, even though they are not among the n home nodes for that key? Saying yes gives a **sloppy quorum**: w and r responses are still required, but may come from outside the designated n, and **hinted handoff** delivers them to their home nodes once the interruption heals (Kleppmann, DDIA ch. 5, "Sloppy Quorums and Hinted Handoff"). In Dynamo the write carries a hint naming the replica it was meant for and sits in a separate local store until that replica recovers (DeCandia et al., *Dynamo*, "Handling Failures: Hinted Handoff").

```mermaid
flowchart TD
    K["key cart hashes onto the ring between nodes B and C"] --> P["Preference list for the key: C, D, E"]
    P --> C["C stores the write"]
    P --> E["E stores the write"]
    P --> D["D is unreachable from the coordinator"]
    D --> F["F, next healthy node on the ring, takes the copy"]
    F --> H["F keeps it in a separate local store, hinted as D's"]
    H --> R["D recovers; F delivers the hint to D and deletes its copy"]
```
*Figure 4: the write reaches w nodes, but one is not a home node for the key. Adapted from DeCandia et al., Dynamo, SOSP 2007, "Handling Failures: Hinted Handoff", https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf*

A sloppy quorum therefore raises **write availability** — any w reachable nodes will do — but is *not a quorum*: even with w + r > n the latest value may be parked outside n awaiting handoff. It assures durability, not recency. Off by default in Cassandra, on by default in Riak. Leaderless replication also spans datacentres: n counts replicas everywhere, every write goes to all of them, but the client waits only for a quorum **in its own datacentre** — Cassandra's `LOCAL_QUORUM`, mapped out in the lab.

### §5.17 "Detecting Concurrent Writes"
Several clients may write one key at once, so conflicts happen under strict quorums too — and during read repair and hinted handoff. Writes arrive at different nodes in different orders; if each node overwrote on arrival, node 1 would settle on `A` and node 3 on `B` forever (Kleppmann, DDIA ch. 5, "Detecting Concurrent Writes").

**Last write wins** forces an arbitrary order by timestamp and discards the rest. It converges at the cost of durability: several writes all reported successful, one survivor, the others silently gone — and skewed clocks can discard a write that was not even concurrent. The only safe use of LWW is a key written once and never mutated, which is why Cassandra recommends a UUID key per write.

The right vocabulary is **happens-before**: A happens before B if B knows about, depends on or builds upon A. For any two operations there are three cases — A before B, B before A, or **concurrent**, meaning neither knew about the other, whatever the physical time. Later overwrites earlier; concurrent is a conflict. The book's single-replica scheme keeps a version number per key: a client reads before writing, the read returns every non-overwritten value plus that number, and the write sends it back and merges what it saw, so a write without one is concurrent with everything. Unmerged values are kept as **siblings**. Across replicas you need a counter *per replica*, and that collection is a **version vector** (Riak's *causal context*):

```scala
type VV = Map[String, Int]
def ge(a: VV, b: VV) = b.forall((k, v) => a.getOrElse(k, 0) >= v)
def rel(a: VV, b: VV) =
  if ge(a, b) && ge(b, a) then "equal" else if ge(a, b) then "first is newer"
  else if ge(b, a) then "second is newer" else "CONCURRENT"
val cartA = Map("A" -> 2, "B" -> 1)
val cartB = Map("A" -> 1, "B" -> 2)
println(s"A=$cartA vs B=$cartB -> ${rel(cartA, cartB)}")
println(s"A vs its own successor -> ${rel(cartA, Map("A" -> 3, "B" -> 1))}")
```

```text
A=Map(A -> 2, B -> 1) vs B=Map(A -> 1, B -> 2) -> CONCURRENT
A vs its own successor -> second is newer
```

Neither vector dominates component-wise, so those carts are concurrent and both must be kept; the second dominates everywhere, so it is a plain overwrite. Merging siblings is a union — except that a union resurrects deleted items, so removals need a **tombstone**. Hand-written merges are error-prone, hence CRDTs (Riak's datatypes). Beyond the book: Dynamo calls the same structure a **vector clock** and truncates it when it grows too long (DeCandia et al., *Dynamo*, "Data Versioning").

## Lab
The lab answers one question: for a Dynamo-style cluster, does `w + r > n` actually eliminate stale reads, what does it cost in availability when replicas die, and which pairs map to the Cassandra consistency levels you already use?

### Step 1 — the model
Each replica is a `Map[String, Entry]` where `Entry` is `(version, value)`. A write with quorum `w` lands on `w` live replicas — the ones that acknowledged in time; the other `n − w` were down, slow, or the coordinator gave up on them. A read with quorum `r` asks `r` live replicas and returns the highest version it sees. Read repair writes the winner back to any asked replica that was behind; anti-entropy does the same across all replicas regardless of who read what. The RNG is seeded with `Random(42)`, so the numbers below reproduce exactly.

```scala
// file: Lab.scala
// Dynamo-style leaderless replication: quorum reads and writes over n replicas.

import scala.collection.mutable
import scala.util.Random

final case class Entry(version: Int, value: String)
final case class ReadResult(asked: Vector[Int], seen: Vector[(Int, Option[Entry])], winner: Option[Entry])

final class Cluster(val n: Int, rnd: Random):
  private val store = Array.fill(n)(mutable.Map.empty[String, Entry])
  private val up    = Array.fill(n)(true)
  private var clock = 0

  def kill(i: Int): Unit   = up(i) = false
  def revive(i: Int): Unit = up(i) = true
  def liveIds: Vector[Int] = (0 until n).filter(up).toVector

  def seed(key: String, e: Entry): Unit =
    (0 until n).foreach(i => store(i)(key) = e)
    clock = math.max(clock, e.version)

  /** Put a new version on exactly the replicas listed — used to stage a partially failed write. */
  def forceWrite(key: String, value: String, to: Vector[Int]): Entry =
    clock += 1
    val e = Entry(clock, value)
    to.foreach(i => store(i)(key) = e)
    e

  /** The coordinator sends the write to every replica, but only w acknowledge in time; the
    * other n - w are down, slow or dropped it. None = w acks are impossible, write rejected. */
  def write(key: String, value: String, w: Int): Option[Entry] =
    val live = liveIds
    if live.size < w then None else Some(forceWrite(key, value, rnd.shuffle(live).take(w)))

  def readFrom(key: String, asked: Vector[Int]): ReadResult =
    val seen = asked.map(i => i -> store(i).get(key))
    ReadResult(asked, seen, seen.flatMap(_._2).maxByOption(_.version))

  def read(key: String, r: Int): Option[ReadResult] =
    val live = liveIds
    if live.size < r then None else Some(readFrom(key, rnd.shuffle(live).take(r)))

  def readRepair(key: String, rr: ReadResult): Vector[Int] = rr.winner match
    case None => Vector.empty
    case Some(best) =>
      val behind = rr.seen.collect { case (i, e) if !e.exists(_.version >= best.version) => i }
      behind.foreach(i => store(i)(key) = best)
      behind

  def antiEntropy(key: String): Vector[Int] =
    (0 until n).flatMap(i => store(i).get(key)).maxByOption(_.version) match
      case None => Vector.empty
      case Some(b) =>
        val behind = (0 until n).filter(i => !store(i).get(key).exists(_.version >= b.version)).toVector
        behind.foreach(i => store(i)(key) = b)
        behind

  def snapshot(key: String): String =
    (0 until n).map { i =>
      val cell = store(i).get(key).map(e => s"v${e.version}:${e.value}").getOrElse("empty")
      f"${s"R$i=$cell${if up(i) then "" else " DOWN"}"}%-22s"
    }.mkString

def binom(n: Int, k: Int): Long =
  if k < 0 || k > n then 0L else (1 to k).foldLeft(1L)((acc, i) => acc * (n - k + i) / i)

def staleP(n: Int, w: Int, r: Int): Double = binom(n - w, r).toDouble / binom(n, r).toDouble

def clName(n: Int, k: Int): String =
  if k == 1 then "ONE" else if k == n then "ALL" else if k == n / 2 + 1 then "QUORUM" else s"$k-of-$n"

def ge(a: Map[String, Int], b: Map[String, Int]): Boolean = b.forall((k, v) => a.getOrElse(k, 0) >= v)

def relation(a: Map[String, Int], b: Map[String, Int]): String =
  if ge(a, b) && ge(b, a) then "equal"
  else if ge(a, b) then "a happened after b"
  else if ge(b, a) then "b happened after a"
  else "concurrent - neither happened before the other"

val rnd = Random(42)
val rounds = 10000

def sweep(n: Int): Vector[(Int, Int, Int, Double, Double)] =
  for w <- (1 to n).toVector; r <- (1 to n).toVector yield
    val c = Cluster(n, rnd)
    c.seed("k", Entry(1, "v1"))
    var stale = 0
    for i <- 1 to rounds do
      val written = c.write("k", s"val$i", w).get
      if !c.read("k", r).get.winner.exists(_.version >= written.version) then stale += 1
    (w, r, stale, stale.toDouble / rounds * 100.0, staleP(n, w, r) * 100.0)

@main def lab(): Unit =
  println("=== Step 1: a write with a replica down, then a quorum read and read repair (n = 3) ===")
  val c1 = Cluster(3, rnd)
  c1.seed("cart", Entry(1, "milk"))
  c1.seed("wishlist", Entry(1, "-"))
  println(s"  cart, settled on v1:      ${c1.snapshot("cart")}")
  c1.kill(2)
  println(s"  R2 goes down; live = ${c1.liveIds.map("R" + _).mkString("{", ",", "}")}")
  val wr = c1.write("cart", "milk+eggs", 2).get
  val ww = c1.write("wishlist", "bike", 2).get
  println(s"  write cart w=2 -> v${wr.version}:       ${c1.snapshot("cart")}")
  println(s"  write wishlist w=2 -> v${ww.version}:   ${c1.snapshot("wishlist")}")
  c1.revive(2)
  println("  R2 comes back carrying its old data; nothing told it what it missed")
  val rr = c1.readFrom("cart", Vector(2, 0))
  println(s"  read cart r=2, coordinator asks ${rr.asked.map("R" + _).mkString("{", ",", "}")}:")
  rr.seen.foreach((i, e) => println(s"      R$i -> ${e.map(x => s"v${x.version}:${x.value}").getOrElse("nothing")}"))
  println(s"  highest version wins -> v${rr.winner.get.version}:${rr.winner.get.value} (returned to the client)")
  val rep = c1.readRepair("cart", rr)
  println(s"  read repair writes v${rr.winner.get.version} back to ${rep.map("R" + _).mkString("{", ",", "}")}")
  println(s"  cart after read repair:   ${c1.snapshot("cart")}")
  println(s"  wishlist is still stale:  ${c1.snapshot("wishlist")}  (no client read it)")
  val ae = c1.antiEntropy("wishlist")
  println(s"  anti-entropy fixes ${ae.map("R" + _).mkString("{", ",", "}")}:    ${c1.snapshot("wishlist")}")

  println(f"\n=== Step 2: n = 3, $rounds%d write-then-read rounds for every (w, r), read repair off ===")
  println("    w   r  w+r>3  stale reads  measured %  predicted %  write CL   read CL")
  for (w, r, st, pct, pred) <- sweep(3) do
    println(f"    $w   $r  ${(w + r > 3).toString}%-5s  $st%11d  $pct%9.2f  $pred%11.2f  ${clName(3, w)}%-9s  ${clName(3, r)}")

  println(f"\n=== Step 3: n = 5, $rounds%d rounds for every (w, r) ===")
  val s5 = sweep(5)
  println("    w   r  w+r>5  stale reads  measured %  predicted %  write CL   read CL")
  for (w, r, st, pct, pred) <- s5 do
    println(f"    $w   $r  ${(w + r > 5).toString}%-5s  $st%11d  $pct%9.2f  $pred%11.2f  ${clName(5, w)}%-9s  ${clName(5, r)}")
  println("\n  measured stale-read % as a (w, r) matrix, n = 5:")
  println("           r=1     r=2     r=3     r=4     r=5")
  for w <- 1 to 5 do
    println(f"    w=$w" + (1 to 5).map(r => f"${s5.find(t => t._1 == w && t._2 == r).get._4}%8.2f").mkString)

  println("\n=== Step 4: availability - which consistency levels still answer with replicas down ===")
  for (n, dead) <- Vector((3, 1), (3, 2), (5, 1), (5, 2)) do
    val c = Cluster(n, rnd)
    c.seed("k", Entry(1, "v1"))
    (0 until dead).foreach(c.kill)
    println(f"  n=$n, $dead down, ${n - dead} live:")
    for k <- 1 to n do
      val wOk = c.write("k", "probe", k).isDefined
      val rOk = c.read("k", k).isDefined
      println(f"      ${clName(n, k)}%-9s (k=$k): write ${if wOk then "OK" else "UNAVAILABLE"}%-11s  read ${if rOk then "OK" else "UNAVAILABLE"}")

  println("\n=== Step 5: n = 3, w = r = 2 returning a stale value after a partially failed write ===")
  val c5 = Cluster(3, rnd)
  c5.seed("order", Entry(6, "total=100"))
  println(s"  settled state:              ${c5.snapshot("order")}")
  val ghost = c5.forceWrite("order", "total=250", Vector(0))
  println(s"  write v${ghost.version} total=250 reaches only R0: 1 ack of the 2 needed -> client told FAILED")
  println(s"  nothing is rolled back:     ${c5.snapshot("order")}")
  for set <- Vector(Vector(0, 1), Vector(1, 2), Vector(0, 2)) do
    val v = c5.readFrom("order", set).winner.get
    val verdict = if v.version == ghost.version then "the write the client was told had FAILED"
                  else "the old value - the same quorum, a different answer"
    println(f"      r=2 over ${set.map("R" + _).mkString("{", ",", "}")} -> ${s"v${v.version}:${v.value}"}%-14s $verdict")

  println("\n=== Step 6: concurrent writes - last-write-wins vs version vectors ===")
  val cartA = Map("A" -> 2, "B" -> 1)
  val cartB = Map("A" -> 1, "B" -> 2)
  println(s"  client A writes [milk,eggs]  with clock $cartA")
  println(s"  client B writes [milk,flour] with clock $cartB")
  println(s"  relation: ${relation(cartA, cartB)}")
  val merged = (cartA.keySet ++ cartB.keySet).map(k => k -> math.max(cartA.getOrElse(k, 0), cartB.getOrElse(k, 0))).toMap
  println(s"  last-write-wins picks one by timestamp and drops the other item")
  println(s"  version vectors keep both siblings, merged clock = $merged -> cart [milk,eggs,flour]")
```

### Step 2 — run it
`python3 dojo/engine/run_lab.py 2026-12-18-1` (locally: `scala Lab.scala`). Real output:

```text
=== Step 1: a write with a replica down, then a quorum read and read repair (n = 3) ===
  cart, settled on v1:      R0=v1:milk            R1=v1:milk            R2=v1:milk            
  R2 goes down; live = {R0,R1}
  write cart w=2 -> v2:       R0=v2:milk+eggs       R1=v2:milk+eggs       R2=v1:milk DOWN       
  write wishlist w=2 -> v3:   R0=v3:bike            R1=v3:bike            R2=v1:- DOWN          
  R2 comes back carrying its old data; nothing told it what it missed
  read cart r=2, coordinator asks {R2,R0}:
      R2 -> v1:milk
      R0 -> v2:milk+eggs
  highest version wins -> v2:milk+eggs (returned to the client)
  read repair writes v2 back to {R2}
  cart after read repair:   R0=v2:milk+eggs       R1=v2:milk+eggs       R2=v2:milk+eggs       
  wishlist is still stale:  R0=v3:bike            R1=v3:bike            R2=v1:-                 (no client read it)
  anti-entropy fixes {R2}:    R0=v3:bike            R1=v3:bike            R2=v3:bike            

=== Step 2: n = 3, 10000 write-then-read rounds for every (w, r), read repair off ===
    w   r  w+r>3  stale reads  measured %  predicted %  write CL   read CL
    1   1  false         6731      67.31        66.67  ONE        ONE
    1   2  false         3373      33.73        33.33  ONE        QUORUM
    1   3  true             0       0.00         0.00  ONE        ALL
    2   1  false         3320      33.20        33.33  QUORUM     ONE
    2   2  true             0       0.00         0.00  QUORUM     QUORUM
    2   3  true             0       0.00         0.00  QUORUM     ALL
    3   1  true             0       0.00         0.00  ALL        ONE
    3   2  true             0       0.00         0.00  ALL        QUORUM
    3   3  true             0       0.00         0.00  ALL        ALL

=== Step 3: n = 5, 10000 rounds for every (w, r) ===
    w   r  w+r>5  stale reads  measured %  predicted %  write CL   read CL
    1   1  false         8048      80.48        80.00  ONE        ONE
    1   2  false         5962      59.62        60.00  ONE        2-of-5
    1   3  false         3924      39.24        40.00  ONE        QUORUM
    1   4  false         2020      20.20        20.00  ONE        4-of-5
    1   5  true             0       0.00         0.00  ONE        ALL
    2   1  false         5994      59.94        60.00  2-of-5     ONE
    2   2  false         3005      30.05        30.00  2-of-5     2-of-5
    2   3  false          970       9.70        10.00  2-of-5     QUORUM
    2   4  true             0       0.00         0.00  2-of-5     4-of-5
    2   5  true             0       0.00         0.00  2-of-5     ALL
    3   1  false         3971      39.71        40.00  QUORUM     ONE
    3   2  false          974       9.74        10.00  QUORUM     2-of-5
    3   3  true             0       0.00         0.00  QUORUM     QUORUM
    3   4  true             0       0.00         0.00  QUORUM     4-of-5
    3   5  true             0       0.00         0.00  QUORUM     ALL
    4   1  false         1938      19.38        20.00  4-of-5     ONE
    4   2  true             0       0.00         0.00  4-of-5     2-of-5
    4   3  true             0       0.00         0.00  4-of-5     QUORUM
    4   4  true             0       0.00         0.00  4-of-5     4-of-5
    4   5  true             0       0.00         0.00  4-of-5     ALL
    5   1  true             0       0.00         0.00  ALL        ONE
    5   2  true             0       0.00         0.00  ALL        2-of-5
    5   3  true             0       0.00         0.00  ALL        QUORUM
    5   4  true             0       0.00         0.00  ALL        4-of-5
    5   5  true             0       0.00         0.00  ALL        ALL

  measured stale-read % as a (w, r) matrix, n = 5:
           r=1     r=2     r=3     r=4     r=5
    w=1   80.48   59.62   39.24   20.20    0.00
    w=2   59.94   30.05    9.70    0.00    0.00
    w=3   39.71    9.74    0.00    0.00    0.00
    w=4   19.38    0.00    0.00    0.00    0.00
    w=5    0.00    0.00    0.00    0.00    0.00

=== Step 4: availability - which consistency levels still answer with replicas down ===
  n=3, 1 down, 2 live:
      ONE       (k=1): write OK           read OK
      QUORUM    (k=2): write OK           read OK
      ALL       (k=3): write UNAVAILABLE  read UNAVAILABLE
  n=3, 2 down, 1 live:
      ONE       (k=1): write OK           read OK
      QUORUM    (k=2): write UNAVAILABLE  read UNAVAILABLE
      ALL       (k=3): write UNAVAILABLE  read UNAVAILABLE
  n=5, 1 down, 4 live:
      ONE       (k=1): write OK           read OK
      2-of-5    (k=2): write OK           read OK
      QUORUM    (k=3): write OK           read OK
      4-of-5    (k=4): write OK           read OK
      ALL       (k=5): write UNAVAILABLE  read UNAVAILABLE
  n=5, 2 down, 3 live:
      ONE       (k=1): write OK           read OK
      2-of-5    (k=2): write OK           read OK
      QUORUM    (k=3): write OK           read OK
      4-of-5    (k=4): write UNAVAILABLE  read UNAVAILABLE
      ALL       (k=5): write UNAVAILABLE  read UNAVAILABLE

=== Step 5: n = 3, w = r = 2 returning a stale value after a partially failed write ===
  settled state:              R0=v6:total=100       R1=v6:total=100       R2=v6:total=100       
  write v7 total=250 reaches only R0: 1 ack of the 2 needed -> client told FAILED
  nothing is rolled back:     R0=v7:total=250       R1=v6:total=100       R2=v6:total=100       
      r=2 over {R0,R1} -> v7:total=250   the write the client was told had FAILED
      r=2 over {R1,R2} -> v6:total=100   the old value - the same quorum, a different answer
      r=2 over {R0,R2} -> v7:total=250   the write the client was told had FAILED

=== Step 6: concurrent writes - last-write-wins vs version vectors ===
  client A writes [milk,eggs]  with clock Map(A -> 2, B -> 1)
  client B writes [milk,flour] with clock Map(A -> 1, B -> 2)
  relation: concurrent - neither happened before the other
  last-write-wins picks one by timestamp and drops the other item
  version vectors keep both siblings, merged clock = Map(A -> 2, B -> 2) -> cart [milk,eggs,flour]
```

### Reading the output
**Step 1** prints the whole cluster after each event. `R0=v2:milk+eggs` means replica 0 holds version 2 with value `milk+eggs`; `DOWN` marks an unreachable replica, and it keeps whatever it had. The point is the two lines after `R2 comes back`: the read asked `{R2, R0}`, got `v1` and `v2`, returned `v2` because higher version wins, and read repair then pushed `v2` onto R2. The `wishlist` key shows the limit of read repair — nobody read it, so R2 stayed on `v1:-` until `antiEntropy` swept it. Lower version on a replica is worse; after repair all three agree.

**Verdict (Step 1):** read repair only fixes what somebody reads; everything else is the anti-entropy process's job, and a store without one leaves rarely-read keys under-replicated.

**Steps 2 and 3** sweep every `(w, r)` pair. Columns: `w` and `r` are the quorum sizes; `w+r>n` is the book's condition; `stale reads` counts how many of the 10,000 rounds returned a version older than the one just written (**lower is better, 0 is the goal**); `measured %` is that count over 10,000; `predicted %` is the combinatorial `C(n − w, r) / C(n, r)`; the last two columns name the Cassandra consistency level each quorum size corresponds to at that replication factor.

| n | w | r | w + r > n | stale reads / 10,000 | measured % | predicted % | Cassandra (write / read) |
|---|---|---|---|---|---|---|---|
| 3 | 1 | 1 | no | 6731 | 67.31 | 66.67 | ONE / ONE |
| 3 | 1 | 2 | no | 3373 | 33.73 | 33.33 | ONE / QUORUM |
| 3 | 2 | 1 | no | 3320 | 33.20 | 33.33 | QUORUM / ONE |
| 3 | 2 | 2 | **yes** | **0** | **0.00** | 0.00 | QUORUM / QUORUM |
| 3 | 1 | 3 | **yes** | **0** | **0.00** | 0.00 | ONE / ALL |
| 3 | 3 | 1 | **yes** | **0** | **0.00** | 0.00 | ALL / ONE |
| 5 | 1 | 1 | no | 8048 | 80.48 | 80.00 | ONE / ONE |
| 5 | 2 | 2 | no | 3005 | 30.05 | 30.00 | 2-of-5 / 2-of-5 |
| 5 | 2 | 3 | no | 970 | 9.70 | 10.00 | 2-of-5 / QUORUM |
| 5 | 3 | 2 | no | 974 | 9.74 | 10.00 | QUORUM / 2-of-5 |
| 5 | 3 | 3 | **yes** | **0** | **0.00** | 0.00 | QUORUM / QUORUM |

The arithmetic, traced for n = 5, w = 2, r = 3. The write lands on 2 of the 5 replicas, leaving 3 that still hold the previous version. A read picks 3 replicas out of 5; it misses the write entirely only if all 3 come from those 3 stale replicas. The count of read sets that miss is C(3, 3) = 1, and the total number of read sets is C(5, 3) = (5 × 4 × 3) / (3 × 2 × 1) = 10. So P(stale) = 1 / 10 = 0.100 = 10.00 %, and the simulation measured 970 / 10,000 = 9.70 %. One row down, n = 5, w = 3, r = 3: now only 2 replicas are stale, and C(2, 3) = 0 — you cannot pick 3 replicas from 2 — so P(stale) = 0 / 10 = 0.00 %, and the measured count is exactly 0 out of 10,000.

**Verdict (Steps 2 and 3):** the condition is not a heuristic. Every single pair with `w + r > n` produced 0 stale reads out of 10,000; every pair with `w + r ≤ n` produced stale reads within 0.7 percentage points of the combinatorial prediction (the worst gap is n = 3, w = r = 1: 67.31 % measured against 66.67 % predicted). Figure 3 is this table as a heatmap: the zero region is exactly the upper-right triangle.

**Step 4** probes availability. Each line tries a write and a read at quorum size `k` with some replicas killed; `OK` means the quorum was assembled, `UNAVAILABLE` means fewer than `k` replicas were reachable so the request is rejected. **More `OK` is better for availability, but availability and recency trade against each other.**

| n | replicas down | live | ONE | QUORUM | ALL |
|---|---|---|---|---|---|
| 3 | 1 | 2 | OK | OK | UNAVAILABLE |
| 3 | 2 | 1 | OK | UNAVAILABLE | UNAVAILABLE |
| 5 | 1 | 4 | OK | OK | UNAVAILABLE (4-of-5 still OK) |
| 5 | 2 | 3 | OK | OK | UNAVAILABLE (4-of-5 also UNAVAILABLE) |

The level names in both tables are Cassandra's own, and its documentation defines them exactly:

> ONE — "Only a single replica must respond." QUORUM — "A majority (n/2 + 1) of the replicas must respond." LOCAL_QUORUM — "A majority of the replicas in the local datacenter (whichever datacenter the coordinator is in) must respond." ALL — "All of the replicas must respond."
> — Apache Cassandra, *Dynamo — Picking Consistency Levels* (`doc/source/architecture/dynamo.rst`), accessed 2026-12-18, https://apache.googlesource.com/cassandra/+/5fb6f95859f3b08e1037439ce1fe1475434af1dd/doc/source/architecture/dynamo.rst

The same page states the overlap rule as `W + R > RF`, RF being Cassandra's name for n. So at RF = 3 the lab's (w = 2, r = 2) row *is* `CONSISTENCY QUORUM` on both sides, (w = 1, r = 2) is write `ONE` / read `QUORUM`, and at RF = 5 the (w = 3, r = 3) row is `QUORUM` again. `LOCAL_QUORUM` is the same arithmetic with n counting only the replicas in the coordinator's datacentre — at RF = 3 per datacentre it is still 2 of 3, but the acknowledgements never cross the inter-datacentre link.

**Verdict (Step 4):** at RF = 3, `QUORUM` survives exactly one dead replica and `ALL` survives none — one node restart makes every `ALL` query fail. At RF = 5, `QUORUM` survives two. That is the whole argument for RF = 5 on the keyspaces you cannot afford to lose, and the reason `ALL` is a debugging tool rather than a production consistency level.

**Step 5** stages the partially failed write from the limitations list in §5.15. The cluster is settled on `v6:total=100`. A write of `total=250` reaches only R0; the coordinator needed 2 acks, got 1, and told the client the write **failed** — but nothing rolls R0 back. Then the same `w = r = 2` quorum returns different answers depending on which two replicas the coordinator happens to ask: `{R0,R1}` and `{R0,R2}` return `v7:total=250`, the value the client was told did not happen, while `{R1,R2}` returns `v6:total=100`.

**Verdict (Step 5):** with `w + r > n` satisfied and no sloppy quorum in sight, two successive QUORUM reads of the same key legitimately returned 250 and then 100. "QUORUM means consistent" is false; it means "the read set intersects the *successful* write set", and a write that was reported failed is not in that set while its data is still on disk.

**Step 6** is the concurrency vocabulary. Client A's version vector `{A:2, B:1}` and client B's `{A:1, B:2}` dominate each other on different components, so neither happens before the other: they are concurrent. LWW picks one by timestamp and the other item leaves the cart silently. Version vectors keep both siblings and the merged clock `{A:2, B:2}` records that the merged cart descends from both.

**Verdict (Step 6):** the data loss under LWW is not a bug in the implementation; it is the defined behaviour, and the only thing that prevents it is keeping causal information (version vectors) or never mutating a key twice.

### Cause → consequence
1. **Cause.** A leaderless write is acknowledged by `w` of `n` replicas, and the rest — down, slow, partitioned, or handed a write the coordinator later called failed — keep an older version. There is no log position and no leader to make them agree.
2. **Mechanism.** A read asks `r` replicas and returns the highest version it finds. Whether it finds the newest value depends purely on whether the read set intersects the set that actually took the write; that probability is `C(n − w, r) / C(n, r)`, which hits zero exactly when `w + r > n`.
3. **Consequence.** `w + r > n` eliminates the *ordinary* stale read — 0 out of 10,000 in every such pair above. It does not eliminate stale reads caused by sloppy quorums (the write went to nodes outside `n`), concurrent writes (there is no "latest"), partially failed writes (Step 5), or restoring a node from an old backup. Raising `w` and `r` also costs availability: `ALL` at RF = 3 dies on the first node restart.
4. **What this means for your work.** On Cassandra, pick `LOCAL_QUORUM` for both reads and writes as the default at RF = 3 per datacentre: it satisfies `w + r > n` inside the datacentre and does not wait on the cross-DC link. Use RF = 5 where you need to survive two nodes. Treat `ALL` as a repair/debug tool, never a product default. Where you genuinely need "the value I just wrote", a quorum is not enough — that is a lightweight transaction (Paxos, `IF NOT EXISTS`) or a different store, and it belongs in the ticket as a cost, not as a config flag. And never model money or counters on LWW cells: give each event its own key, as the chapter and Cassandra both recommend, and aggregate on read.

## Self-check
1. Your service runs Cassandra at RF = 3 in one datacentre. A teammate proposes writing at `ONE` and reading at `QUORUM` "because w + r = 1 + 2 = 3 and that's basically it". What does the lab say the stale-read rate is, and why? <details><summary>Answer</summary>Roughly a third of reads. The condition is <em>strictly greater than</em> n: 1 + 2 = 3 is not > 3, so the read set and the write set can be disjoint. Concretely, the write lands on 1 of 3 replicas, leaving 2 stale; a read picks 2 of 3, and it misses the write only if both come from those 2, which is C(2,2)/C(3,2) = 1/3 = 33.33 %. The lab measured 3373 stale reads out of 10,000, i.e. 33.73 %. Moving the write to QUORUM makes it 2 + 2 = 4 > 3 and the measured count drops to 0 out of 10,000.</details>
2. A write at `QUORUM` on an RF = 3 keyspace returns a failure to your application. A second later a `QUORUM` read of that same partition returns the value that write was carrying. Is this a Cassandra bug? <details><summary>Answer</summary>No — it is the partially failed write case (Kleppmann, DDIA ch. 5, "Limitations of Quorum Consistency"). The coordinator needed two acknowledgements, got one, and reported failure; the replica that did accept the write is not rolled back. A later quorum read that happens to include that replica sees the higher version and returns it, while a quorum read that excludes it returns the old value. Step 5 of the lab shows both answers from the same cluster: {R0,R1} → total=250, {R1,R2} → total=100. The practical consequence is that a failed write in a Dynamo-style store means "not guaranteed to have been applied", not "not applied", so retries must be idempotent.</details>
3. Two clients add different items to the same shopping cart at the same moment through different coordinators. Explain what last-write-wins does, what version vectors do, and why "at the same moment" is the wrong way to define concurrency here. <details><summary>Answer</summary>LWW attaches a timestamp to each write, keeps the one with the larger timestamp and discards the other, so one of the two items silently disappears even though both writes were reported successful — and clock skew between the two coordinators can make the discarded one be the later write. Version vectors instead give each replica its own counter: client A's write carries {A:2, B:1} and client B's carries {A:1, B:2}, neither dominates the other component-wise, so the database marks them concurrent, keeps both as siblings and returns both on the next read for the application (or a CRDT) to merge into [milk, eggs, flour]. "At the same moment" is wrong because concurrency here is defined by knowledge, not by clocks: two operations are concurrent when neither is aware of the other, so a write made an hour later by a client that never read the first one is still concurrent with it (Kleppmann, DDIA ch. 5, "Detecting Concurrent Writes").</details>

## Sources
- [Designing Data-Intensive Applications (Kleppmann, 1st ed.)](https://dataintensive.net/) — ch. 5 "Replication": § "Multi-Leader Replication" (the three use cases), § "Handling Write Conflicts" (the wiki title A/B/C example, conflict avoidance, LWW and merge strategies, on-write vs on-read resolution), § "Multi-Leader Replication Topologies" (all-to-all, circular, star and the causality problem), § "Leaderless Replication" → "Writing to the Database When a Node Is Down" (read repair, anti-entropy, the w + r > n condition), § "Limitations of Quorum Consistency" (the six edge cases and staleness monitoring), § "Sloppy Quorums and Hinted Handoff", § "Detecting Concurrent Writes" (happens-before, LWW data loss, siblings, version vectors) — the spine of this lesson (accessed 2026-12-18).
- [Dynamo — Amazon's Highly Available Key-value Store (DeCandia et al., SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) — "Data Versioning" (vector clocks and their truncation), "Handling Failures: Hinted Handoff" (the preference list and the hint stored in a separate local database, redrawn as Figure 4), "Replica synchronization" (Merkle trees for anti-entropy); cited by section name because the PDF could not be fetched from this environment (accessed 2026-12-18).
- [Apache Cassandra — architecture/dynamo.rst, "Picking Consistency Levels"](https://apache.googlesource.com/cassandra/+/5fb6f95859f3b08e1037439ce1fe1475434af1dd/doc/source/architecture/dynamo.rst) — the verbatim definitions of ONE, QUORUM, LOCAL_QUORUM and ALL quoted in §5.16, and Cassandra's own statement of the overlap rule as W + R > RF (accessed 2026-12-18).

## Next on this track
Next on Designing Data-Intensive Applications: **Partitioning key-value data and secondary indexes** (rung 12 of 26, Intermediate).
