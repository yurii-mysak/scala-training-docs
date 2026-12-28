---
id: 2026-12-28-1
date: 2026-12-28
day: 67
slot: core
track: ddia
domain: ddia
rung: ddia-12
level: I
title: Partitioning key-value data and secondary indexes
est_min: 25
files_to: 06-databases-and-distributed-data
status: sent
sent_at: 2026-12-28T06:53:46Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Designing Data-Intensive Applications (Kleppmann, 1st ed.)
  url: https://dataintensive.net/
- title: Amazon DynamoDB Developer Guide — Global secondary indexes
  url: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html
---
# Partitioning key-value data and secondary indexes

> Designing Data-Intensive Applications · Intermediate · ~25 min · rung 12 of 26 · needs: Multi-leader and leaderless replication, quorums (ddia-11)

## Why this matters
Every Cassandra table you ever created committed you to a partition key, and that single decision fixed for good which queries are a one-partition read and which are a cluster-wide fan-out.
Chapter 5 made your data redundant; chapter 6 makes it big, and the failure mode changes from "a stale read" to "one node is on fire while fifteen idle".
As a PO this is the chapter that lets you answer "can we just add an index on customer_id?" with a number instead of a shrug — the answer is a tail-latency budget and a consistency promise, not a DDL statement.

## The idea

> Chapter map: Designing Data-Intensive Applications (Kleppmann, 1st ed., 2017), ch. 6 Partitioning, first half — "Partitioning and Replication", "Partitioning of Key-Value Data", "Partitioning by Key Range", "Partitioning by Hash of Key", "Skewed Workloads and Relieving Hot Spots", "Partitioning and Secondary Indexes", "Partitioning Secondary Indexes by Document", "Partitioning Secondary Indexes by Term". The book numbers no sections, so §6.1–§6.7 below are this track's numbering, matched by section name. https://dataintensive.net/

### §6.1 "Partitioning and Replication"
A **partition** is a named subset of the data such that **every record belongs to exactly one partition** — a *shard* in MongoDB, Elasticsearch and SolrCloud, a *region* in HBase, a *tablet* in Bigtable, a *vnode* in Cassandra and Riak, a *vBucket* in Couchbase (Kleppmann, DDIA ch. 6, opening). The reason to do it is **scalability**: a large dataset over many disks, a query load over many CPUs. Partitioning is orthogonal to replication and always combined with it — each partition is stored on several nodes, and one node is leader for some of its partitions and follower for others. Chapter 5 applies unchanged *inside* one partition, so this chapter ignores replication.

### §6.2 "Partitioning of Key-Value Data"
The goal is to **spread data and query load evenly across nodes**. Uneven is **skewed**, and a partition taking a disproportionate share is a **hot spot**: ten nodes, all the traffic on one, and your bottleneck is that one node. Random assignment spreads perfectly but leaves a reader no idea where to look, so the rule must be even *and* addressable. The book gives two.

### §6.3 "Partitioning by Key Range"
Assign each partition a **contiguous range of keys**, the way a paper encyclopaedia gives volume 1 to *A–B* and volume 12 to *T–Z*: the key tells you the partition, so a request goes straight to the right node. Ranges are **not evenly spaced** — far more words start with *T* than with *X* — so boundaries fit the data, chosen by an administrator or automatically. Within a partition keys are kept **sorted**, which makes range scans cheap. This is Bigtable, HBase, RethinkDB and MongoDB before 2.4.

The price is hot spots. The book's example is sensor data keyed by timestamp: ranges become one partition per day, so every write of today goes to today's partition while the rest sit idle. The fix is to put the sensor name first in the key, so each sensor's day is its own range: writes spread over sensors, and one sensor's interval is still a single-partition scan.

```scala
import scala.util.hashing.MurmurHash3
val P = 4
val stamps = (0 to 5).map(h => f"2026-12-28T$h%02d:00")
def byRange(k: String): Int = k.take(10) match
  case d if d < "2026-12-27" => 0
  case "2026-12-27"          => 1
  case "2026-12-28"          => 2
  case _                     => 3
def byHash(k: String): Int = math.floorMod(MurmurHash3.stringHash(k), P)
stamps.foreach(k => println(f"$k   key range -> P${byRange(k)}   hash -> P${byHash(k)}"))
```

```text
2026-12-28T00:00   key range -> P2   hash -> P0
2026-12-28T01:00   key range -> P2   hash -> P1
2026-12-28T02:00   key range -> P2   hash -> P2
2026-12-28T03:00   key range -> P2   hash -> P2
2026-12-28T04:00   key range -> P2   hash -> P1
2026-12-28T05:00   key range -> P2   hash -> P3
```

Six consecutive hours of writes all land on `P2`, and at midnight that hot spot moves on rather than disappearing. The hash column scatters the same keys over all four partitions — and destroys the adjacency that made the scan cheap.

### §6.4 "Partitioning by Hash of Key"
Because of that skew, many systems partition by the **hash of the key**. The hash must be uniform, not cryptographic: Cassandra and MongoDB use MD5, Voldemort uses Fowler–Noll–Vo (Kleppmann, DDIA ch. 6, "Partitioning by Hash of Key"). A language's built-in hash is a trap — Java's `Object.hashCode` may give the same key a different value in another process. Each partition then owns a range of *hash* values, with boundaries evenly spaced or pseudorandom (**consistent hashing**, the next rung's subject).

```mermaid
flowchart TD
    W["Write for key 2026-12-28T09:14"] --> R{"Partitioning scheme"}
    R -->|"key range"| KR["Boundaries are value ranges: P2 owns all of 2026-12-28"]
    R -->|"hash of key"| HH["hash of key, taken modulo the partition count"]
    KR --> KRP["Every write of today lands on P2, while P0, P1 and P3 idle"]
    KR --> KRS["Scan 08:00 to 10:00 reads one partition, sequentially"]
    HH --> HHP["Writes spread evenly over P0 to P3"]
    HH --> HHS["Scan 08:00 to 10:00 must ask all four partitions"]
```
*Figure 1: one write under both schemes, and what each costs the reader. Source: Kleppmann, DDIA ch. 6, "Partitioning by Key Range" and "Partitioning by Hash of Key", https://dataintensive.net/*

What you lose is the range query: MongoDB in hash-sharding mode sends every range query to all partitions, and Riak, Couchbase and Voldemort do not support ranges on the primary key at all. Cassandra's compromise is the **compound primary key**: only the first column is hashed to pick the partition, the rest act as a concatenated index sorting rows *within* it. `(user_id, update_timestamp)` scatters users over the cluster while keeping one user's updates contiguous — a one-to-many relation in one sequential scan.

![Load profile of the 16 partitions under three candidate keys](assets/2026-12-28-1-chart-1.png)

*Figure 2: the week's transactions per partition, sorted busiest to quietest. Generated from Part 2 of the lab output, `python3 dojo/engine/run_lab.py 2026-12-28-1`.*

### §6.5 "Skewed Workloads and Relieving Hot Spots"
Hashing removes skew caused by the shape of the key space, not skew caused by the shape of the traffic. If every read and write carries one key — a celebrity's user id, the chain's flagship site — hashing sends them all to the same partition, and that partition is your capacity. Most systems cannot compensate automatically, so the application does (Kleppmann, DDIA ch. 6, "Skewed Workloads and Relieving Hot Spots"): **add a random two-digit number to the hot key** and its writes split over a hundred keys.

```scala
import scala.util.hashing.MurmurHash3
val P = 16
val hot = "site_112"
def part(k: String): Int = math.floorMod(MurmurHash3.stringHash(k), P)
println(s"no suffix:    partition P${part(hot)} takes every row of $hot")
val spread = (0 until 8).map(i => part(s"$hot#$i")).toSet.toVector.sorted
println(s"suffix #0..#7: partitions ${spread.map("P" + _).mkString(",")}")
println(s"a read of $hot must now ask ${spread.size} partitions instead of 1")
```

```text
no suffix:    partition P12 takes every row of site_112
suffix #0..#7: partitions P0,P3,P7,P8,P9,P11,P14,P15
a read of site_112 must now ask 8 partitions instead of 1
```

Eight suffixes turned one write target into eight, and a one-partition read into an eight-partition fan-in the application must merge itself. The split is paid for on the read side, plus bookkeeping to track which keys are split — so apply it only to the handful of keys that are actually hot.

### §6.6 "Partitioning and Secondary Indexes" → "Partitioning Secondary Indexes by Document"
A **secondary index** does not identify a record; it finds all records with a particular value, and it does not map neatly onto partitions. The book's example is a site selling used cars: each listing has a document id as its partition key, plus secondary indexes on `colour` and `make`.

The first option is a **document-partitioned index**, a **local index**: each partition indexes only its own documents. Writing is easy — one partition, the index entry in the same write. Reading is not: no partition knows about another's red cars, so `colour = red` goes to **every** partition and the results are combined. This **scatter/gather** is what MongoDB, Riak, Cassandra, Elasticsearch, SolrCloud and VoltDB do, and it invites **tail latency amplification** — the query is as slow as its slowest sub-query.

```mermaid
flowchart TD
    subgraph DOC["Document-partitioned, local: the index lives with the cars"]
      Q1["Read colour = red"] --> D0["Partition 0 index: red to 191, black to 450"]
      Q1 --> D1["Partition 1 index: red to 768, silver to 901"]
      D0 --> DG["Gather 191 and 768, after waiting for the slower partition"]
      D1 --> DG
    end
    subgraph TERM["Term-partitioned, global: the index is partitioned by the colour"]
      W["Write car 768, colour red"] --> TB["Base partition 1 stores the car"]
      W --> T0["Index partition for terms a to r: red to 191 and 768"]
      Q2["Read colour = red"] --> T0
      T0 --> TG["One index partition answers the whole query"]
    end
    DOC ~~~ TERM
```
*Figure 3: the two ways to partition a secondary index on car colour: local pays on every read, global on every write. Source: Kleppmann, DDIA ch. 6, "Partitioning Secondary Indexes by Document" and "…by Term", https://dataintensive.net/*

![Latency percentiles for a customer lookup, local versus global index](assets/2026-12-28-1-chart-2.png)

*Figure 4: 20,000 customer-history lookups; asking 16 partitions turns a 1 % tail into a 15 % tail. Generated from Part 5 of the lab output, `python3 dojo/engine/run_lab.py 2026-12-28-1`.*

### §6.7 "Partitioning Secondary Indexes by Term"
The second option is a **global index** covering all partitions — and because a global index on one node would be a bottleneck, it is partitioned itself, differently from the primary key. By the **term** (colours `a` to `r` on one index partition, `s` to `z` on another) and range scans over terms work; by the hash of the term and the load is more even. Hence **term-partitioned index**, the word borrowed from full-text search.

```scala
val colours = Vector("red", "silver", "black", "white", "blue", "yellow")
def termPartition(t: String): Int = if t.head <= 'r' then 0 else 1
colours.foreach(t => println(f"colour $t%-7s -> index partition ${termPartition(t)}"))
println("read 'colour = red': ask index partition 0 only")
println("write a silver car:  base partition by id, plus index partition 1")
```

```text
colour red     -> index partition 0
colour silver  -> index partition 1
colour black   -> index partition 0
colour white   -> index partition 1
colour blue    -> index partition 0
colour yellow  -> index partition 1
read 'colour = red': ask index partition 0 only
write a silver car:  base partition by id, plus index partition 1
```

Reads get cheaper and more predictable: one index partition instead of all. Writes get slower, because one document write can touch several index partitions — a car has a colour *and* a make, and those terms may live on different nodes. A synchronous index would need a distributed transaction across them, which is why **global secondary indexes are updated asynchronously in practice** (Kleppmann, DDIA ch. 6, "Partitioning Secondary Indexes by Term"); DynamoDB is the example the book names.

> "An index that has the same partition key as the base table, but a different sort key. A local secondary index is "local" in the sense that every partition of a local secondary index is scoped to a base table partition that has the same partition key value."
> — Amazon Web Services, *Improving data access with secondary indexes in DynamoDB*, DynamoDB Developer Guide, accessed 2026-12-28, https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html

> "When you put or delete items in a table, the global secondary indexes on that table are updated in an eventually consistent fashion. Changes to the table data are propagated to the global secondary indexes within a fraction of a second, under normal conditions. However, in some unlikely failure scenarios, longer propagation delays might occur."
> — Amazon Web Services, *Using Global Secondary Indexes in DynamoDB*, DynamoDB Developer Guide, accessed 2026-12-28, https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html

DynamoDB's **local secondary index** is therefore a document-partitioned index, its **global secondary index** a term-partitioned one. Carry this into design reviews: a read of a global index may not reflect a write you just made.

```mermaid
flowchart TD
    T["Base table of car-wash transactions, partition key site_id, sort key txn_ts"] --> L["Local secondary index: same site_id, sort key amount"]
    T --> G["Global secondary index: partition key customer_id, sort key txn_ts"]
    L --> LN["Stays inside the site_id partition, so a strongly consistent read is possible"]
    G --> GN["Own partition space, updated asynchronously, eventually consistent"]
    G --> GP["Only the projected attributes are readable, with no fetch back to the base table"]
```
*Figure 5: the two index styles as DynamoDB ships them. Adapted from Amazon DynamoDB Developer Guide, "Improving data access with secondary indexes in DynamoDB", https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html*

## Lab
The lab answers one question: for a car-wash chain of 300 sites where five flagship sites do about ten times a normal site's volume, which partition key spreads a week of transactions evenly over 16 partitions, and what does each candidate key cost the three queries the business actually runs?

### Step 1 — the model
A week of synthetic transactions: 300 sites, 7 days, a normal site around 55 transactions a day and a flagship site around 550, each row carrying a transaction id, a site, a day, a customer and an amount. Three candidate partition keys go in: `site_id`, the compound `(site_id, day)`, and `hash(transaction_id)`. Partition number is `MurmurHash3.stringHash(key)` reduced modulo 16 with `floorMod`, so the mapping is stable across runs; `Random(7)` seeds the data, so every number below reproduces exactly. Part 4 then takes three real queries and, for each key, counts both the partitions the matching rows actually live on and the partitions a router *must* ask — which is 16 whenever the query does not bind every field of the partition key. Part 5 simulates the customer-history lookup under a local and a global secondary index, drawing a per-partition latency of 4–8 ms with a 1 % chance of a 60–120 ms stall.

```scala
// file: Lab.scala
// Choosing a partition key for a car-wash transactions table: 300 sites, 16 partitions, one week.

import scala.collection.mutable
import scala.util.Random
import scala.util.hashing.MurmurHash3

final case class Txn(id: String, site: String, day: Int, customer: String, cents: Int)

val P = 16
val rnd = Random(7)

def part(key: String): Int = math.floorMod(MurmurHash3.stringHash(key), P)

/** 300 sites, 7 days; five flagship sites do about ten times the volume of a normal site. */
val sites = (0 until 300).map(i => f"site_$i%03d").toVector
val flagship = Set("site_004", "site_061", "site_112", "site_203", "site_288")

val txns: Vector[Txn] =
  val buf = mutable.ArrayBuffer.empty[Txn]
  var seq = 0
  for site <- sites; day <- 0 until 7 do
    val base = if flagship(site) then 550 else 55
    val n = base - base / 10 + rnd.nextInt(base / 5 + 1)
    for _ <- 0 until n do
      seq += 1
      buf += Txn(f"txn_$seq%07d", site, day, f"cust_${rnd.nextInt(40000)}%05d", 800 + rnd.nextInt(3000))
  buf.toVector

final case class Key(name: String, fields: Set[String], of: Txn => String)

val keys = Vector(
  Key("site_id", Set("site"), t => t.site),
  Key("(site_id, day)", Set("site", "day"), t => s"${t.site}|${t.day}"),
  Key("hash(transaction_id)", Set("id"), t => t.id)
)

def counts(k: Key): Array[Int] =
  val c = Array.fill(P)(0)
  txns.foreach(t => c(part(k.of(t))) += 1)
  c

def pct(xs: Array[Double], q: Double): Double =
  val s = xs.sorted
  s(math.min(s.size - 1, math.max(0, math.round(q * (s.size - 1)).toInt)))

def latency(r: Random): Double =
  if r.nextDouble() < 0.01 then 60.0 + r.nextDouble() * 60.0 else 4.0 + r.nextDouble() * 4.0

@main def lab(): Unit =
  println(s"=== Part 1: the data ===")
  println(f"  sites: ${sites.size}  flagship sites: ${flagship.size}  days: 7  partitions: $P")
  println(f"  transactions generated: ${txns.size}%,d")
  val perSite = txns.groupBy(_.site).view.mapValues(_.size).toMap
  val normal = perSite.filterNot((s, _) => flagship(s)).values
  println(f"  a normal site's week: ${normal.min}%d..${normal.max}%d rows, mean ${normal.sum.toDouble / normal.size}%.1f")
  flagship.toVector.sorted.foreach(s => println(f"  flagship $s: ${perSite(s)}%,d rows for the week"))
  println(f"  distinct customers seen: ${txns.map(_.customer).distinct.size}%,d")

  println(s"\n=== Part 2: rows per partition under each candidate key ===")
  println("  key                   " + (0 until P).map(i => f"P$i%02d").map(s => f"$s%6s").mkString(" "))
  val tbl = keys.map(k => k -> counts(k))
  for (k, c) <- tbl do
    println(f"  ${k.name}%-21s " + c.map(x => f"$x%6d").mkString(" "))
  println("  flagship sites land on: " +
    flagship.toVector.sorted.map(s => f"$s -> P${part(s)}%02d").mkString(", "))
  println()
  println("  key                    max       mean     max/mean   empty  busiest partition")
  for (k, c) <- tbl do
    val mean = c.sum.toDouble / P
    val ratio = c.max / mean
    println(f"  ${k.name}%-21s ${c.max}%6d  ${mean}%9.1f  ${ratio}%9.2f  ${c.count(_ == 0)}%6d  P${c.indexOf(c.max)}%02d")

  println(s"\n=== Part 3: relieving the hottest key with a random suffix ===")
  val hottest = "site_112"
  val hotRows = txns.count(_.site == hottest)
  println(f"  $hottest alone: $hotRows%,d rows -> one key -> partition P${part(hottest)}%02d")
  for suffixes <- Vector(1, 4, 8, 16) do
    val r2 = Random(11)
    val c = Array.fill(P)(0)
    for _ <- 0 until hotRows do c(part(s"$hottest#${r2.nextInt(suffixes)}")) += 1
    val used = c.count(_ > 0)
    println(f"  suffix 0..${suffixes - 1}%-2d -> $used%2d of $P partitions used, busiest holds ${c.max}%,d rows," +
      f" a read of this site now fans in over $used%2d partition(s)")

  println(s"\n=== Part 4: which queries hit one partition under each key ===")
  val qSite = "site_112"
  val qDay = 3
  val qCust = txns.groupBy(_.customer).toVector.maxBy(_._2.size)._1
  val qTxn = txns(txns.size / 2).id
  val queries = Vector(
    (s"daily report for $qSite, day $qDay", Set("site", "day"), (t: Txn) => t.site == qSite && t.day == qDay),
    (s"history of customer $qCust", Set("customer"), (t: Txn) => t.customer == qCust),
    (s"one transaction $qTxn", Set("id"), (t: Txn) => t.id == qTxn)
  )
  for (qName, bound, pred) <- queries do
    val rows = txns.filter(pred)
    println(f"  $qName%-40s (${rows.size}%,d rows)")
    for k <- keys do
      val holding = rows.map(t => part(k.of(t))).distinct.size
      val asked = if k.fields.subsetOf(bound) then 1 else P
      val how = if asked == 1 then "routed to 1 partition" else s"scatter/gather over all $P"
      println(f"      key ${k.name}%-21s rows live on $holding%2d partition(s), router must ask $asked%2d  -> $how")

  println(s"\n=== Part 5: customer lookup - local (document) vs global (term) secondary index ===")
  val trials = 20000
  val r3 = Random(23)
  val local = Array.fill(trials)(0.0)
  val global = Array.fill(trials)(0.0)
  for i <- 0 until trials do
    local(i) = (0 until P).map(_ => latency(r3)).max
    global(i) = latency(r3)
  println(f"  $trials%,d customer-history lookups, per-partition latency 4-8 ms with a 1%% chance of 60-120 ms")
  println("  index style                     p50     p90     p95     p99     max   over 50 ms   partitions read")
  for (name, xs, reads) <- Vector(("local, scatter/gather", local, P), ("global, single partition", global, 1)) do
    val over = xs.count(_ > 50.0) * 100.0 / trials
    println(f"  $name%-28s ${pct(xs, 0.50)}%6.1f  ${pct(xs, 0.90)}%6.1f  ${pct(xs, 0.95)}%6.1f  " +
      f"${pct(xs, 0.99)}%6.1f  ${xs.max}%6.1f  ${over}%9.2f%%  ${reads}%14d")
  val writesLocal = 1
  val writesGlobal = 2
  println(f"  write cost per transaction: local index $writesLocal partition (same one, atomic)," +
    f" global index $writesGlobal partitions (base + index, asynchronous)")
```

### Step 2 — run it
`python3 dojo/engine/run_lab.py 2026-12-28-1` (locally: `scala Lab.scala`). Real output:

```text
=== Part 1: the data ===
  sites: 300  flagship sites: 5  days: 7  partitions: 16
  transactions generated: 133,827
  a normal site's week: 369..411 rows, mean 389.0
  flagship site_004: 4,000 rows for the week
  flagship site_061: 3,761 rows for the week
  flagship site_112: 3,701 rows for the week
  flagship site_203: 3,806 rows for the week
  flagship site_288: 3,810 rows for the week
  distinct customers seen: 38,580

=== Part 2: rows per partition under each candidate key ===
  key                      P00    P01    P02    P03    P04    P05    P06    P07    P08    P09    P10    P11    P12    P13    P14    P15
  site_id                 5489   4596   3464   7016   8502   8949  13682   6631  12363   5010  10154   6684  11821   7797   9792  11877
  (site_id, day)          8407   9248   7266   7733   8094   8208   8383   7082   8804   8837   8749   9148   7405   9149   8083   9231
  hash(transaction_id)    8285   8554   8241   8366   8245   8315   8408   8308   8524   8380   8258   8321   8467   8434   8373   8348
  flagship sites land on: site_004 -> P06, site_061 -> P15, site_112 -> P12, site_203 -> P04, site_288 -> P08

  key                    max       mean     max/mean   empty  busiest partition
  site_id                13682     8364.2       1.64       0  P06
  (site_id, day)          9248     8364.2       1.11       0  P01
  hash(transaction_id)    8554     8364.2       1.02       0  P01

=== Part 3: relieving the hottest key with a random suffix ===
  site_112 alone: 3,701 rows -> one key -> partition P12
  suffix 0..0  ->  1 of 16 partitions used, busiest holds 3,701 rows, a read of this site now fans in over  1 partition(s)
  suffix 0..3  ->  4 of 16 partitions used, busiest holds 942 rows, a read of this site now fans in over  4 partition(s)
  suffix 0..7  ->  8 of 16 partitions used, busiest holds 495 rows, a read of this site now fans in over  8 partition(s)
  suffix 0..15 -> 13 of 16 partitions used, busiest holds 715 rows, a read of this site now fans in over 13 partition(s)

=== Part 4: which queries hit one partition under each key ===
  daily report for site_112, day 3         (505 rows)
      key site_id               rows live on  1 partition(s), router must ask  1  -> routed to 1 partition
      key (site_id, day)        rows live on  1 partition(s), router must ask  1  -> routed to 1 partition
      key hash(transaction_id)  rows live on 16 partition(s), router must ask 16  -> scatter/gather over all 16
  history of customer cust_13806           (13 rows)
      key site_id               rows live on  9 partition(s), router must ask 16  -> scatter/gather over all 16
      key (site_id, day)        rows live on  8 partition(s), router must ask 16  -> scatter/gather over all 16
      key hash(transaction_id)  rows live on  6 partition(s), router must ask 16  -> scatter/gather over all 16
  one transaction txn_0066914              (1 rows)
      key site_id               rows live on  1 partition(s), router must ask 16  -> scatter/gather over all 16
      key (site_id, day)        rows live on  1 partition(s), router must ask 16  -> scatter/gather over all 16
      key hash(transaction_id)  rows live on  1 partition(s), router must ask  1  -> routed to 1 partition

=== Part 5: customer lookup - local (document) vs global (term) secondary index ===
  20,000 customer-history lookups, per-partition latency 4-8 ms with a 1% chance of 60-120 ms
  index style                     p50     p90     p95     p99     max   over 50 ms   partitions read
  local, scatter/gather           7.9    82.9   101.6   116.2   120.0      15.36%              16
  global, single partition        6.0     7.6     7.8    61.3   119.0       1.01%               1
  write cost per transaction: local index 1 partition (same one, atomic), global index 2 partitions (base + index, asynchronous)
```

### Reading the output
**Part 2** is the skew measurement. Each row is one candidate partition key; the sixteen columns are how many of the 133,827 transactions that key sends to each partition. `max` is the busiest partition's row count, `mean` is the perfectly even share, and `max/mean` is the headline: **1.00 is perfect, higher is worse**, because the busiest partition is the one that saturates first. `empty` counts partitions that get nothing — wasted hardware.

| key | max | mean | max/mean | empty | busiest |
|---|---|---|---|---|---|
| `site_id` | 13,682 | 8,364.2 | **1.64** | 0 | P06 |
| `(site_id, day)` | 9,248 | 8,364.2 | **1.11** | 0 | P01 |
| `hash(transaction_id)` | 8,554 | 8,364.2 | **1.02** | 0 | P01 |

Trace the arithmetic for `site_id`: 133,827 rows over 16 partitions is a mean of 133,827 / 16 = 8,364.2, and P06 holds 13,682, so 13,682 / 8,364.2 = 1.636 — P06 carries 64 % more than its share. The cause is visible in the line below the table: `site_004 -> P06`, and a flagship site is 4,000 rows where a normal site is 389. The compound key `(site_id, day)` splits each site into seven keys, which scatters those 4,000 rows over up to seven partitions, and max/mean drops to 9,248 / 8,364.2 = 1.106. Hashing the unique transaction id is as even as a hash gets: 8,554 / 8,364.2 = 1.023. Figure 2 is this table drawn as three sorted load curves.

**Verdict (Part 2):** with 300 sites the site-level skew mostly averages out — 1.64, not 10 — because each partition holds about 19 sites and at most one flagship. The compound key removes most of what is left; hashing the transaction id removes all of it, and takes every useful query with it (Part 4).

**Part 3** splits the hottest key. Columns: the suffix range, how many of the 16 partitions that site's rows now occupy, the busiest one's row count (**lower is better for writes**), and the resulting read fan-in (**lower is better for reads**). Eight suffixes cut the busiest partition from 3,701 to 495 rows — a factor of 7.5, not 8, because the eight suffixed keys hash unevenly. Sixteen suffixes is worse than eight on the hot-partition metric (715 rows) even though it spreads over 13 partitions: with 16 keys landing in 16 slots by hash, collisions are certain, and two colliding suffixes make one partition heavy again.

**Verdict (Part 3):** suffixing is a sharp tool for one or two hot keys, not a partitioning strategy — more suffixes stop helping quickly, and every suffix added is a partition every read of that key must now visit.

**Part 4** is the routing table. For each query and key it prints two numbers: `rows live on` is how many partitions actually hold matching rows, and `router must ask` is how many the coordinator has to query — 1 when the query binds every field of the partition key, 16 otherwise. **The second number is the one that costs you**, since asking 16 partitions is 16 requests even if 15 come back empty.

| query | `site_id` | `(site_id, day)` | `hash(transaction_id)` |
|---|---|---|---|
| site's daily report (505 rows) | **1 partition** | **1 partition** | all 16 |
| customer history (13 rows) | all 16 | all 16 | all 16 |
| one transaction by id | all 16 | all 16 | **1 partition** |

Look at the customer-history row carefully: under `site_id` the 13 rows really do live on only 9 partitions, but the router has no way to know which 9, because `customer` is not part of the key — so it asks all 16 anyway. That gap between "where the rows are" and "where you must look" is exactly the gap a secondary index fills.

**Verdict (Part 4):** `(site_id, day)` is the key to ship. It keeps the daily report a single-partition read, it halves the skew of plain `site_id`, and it loses nothing that `site_id` had — a transaction-by-id lookup already needed its own index under both. Hashing the transaction id wins only the query nobody runs often.

**Part 5** prices the customer-history query, the one no partition key can route. Columns are latency percentiles over 20,000 lookups and the share of lookups over a 50 ms budget; **lower is better everywhere**. The local (document-partitioned) index asks all 16 partitions and takes the slowest answer; the global (term-partitioned) index asks one. At the median they are nearly the same (7.9 ms against 6.0 ms) because a stall is rare. The tail is not: a single partition stalls 1 % of the time, so 16 of them avoid stalling only 0.99^16 = 0.851 of the time, and 1 − 0.851 = 0.149, which is the 15.36 % of lookups the local index spends over 50 ms against the global index's 1.01 %.

**Verdict (Part 5):** the customer-history lookup needs a **global, term-partitioned index on `customer_id`** — a DynamoDB GSI, or a separate Cassandra table keyed by `(customer_id, txn_ts)` that your writer maintains. The consistency it gets is **eventual**: the index is updated asynchronously after the base write, so a receipt a customer just paid for may be missing from "my history" for a moment, and the UI must tolerate that.

### Cause → consequence
1. **Cause:** five flagship sites do ten times a normal site's volume, and `site_id` sends each site's whole week to one partition.
2. **Mechanism:** the hash lands `site_004` on P06, which then carries 13,682 rows against a mean of 8,364.2 — max/mean 1.64, while the quietest partition holds 3,464.
3. **Consequence:** P06's node hits its write ceiling at 61 % of the cluster's nominal capacity, and adding nodes does not help until that one key is split.
4. **In practice:** ship `(site_id, day)`, which keeps the daily report a one-partition read and cuts the ratio to 1.11; add a suffix only on the day a single site outgrows a partition; and put customer history behind a global index, accepting that its reads are eventually consistent.

## Self-check
1. Your events table is partitioned by key range on `event_ts`, and the write load is perfectly even across the 24 hours of a day. Why is it still a hot spot, and what changes if you prefix the key with `device_id`? <details><summary>Answer</summary>Key ranges are contiguous *values*, so a partition owns an interval of time — today's. Every write has a timestamp of roughly now, so all of them land on the single partition that owns the current interval, regardless of how evenly they are spread within the day; the other partitions hold history and take no writes. Prefixing with `device_id` makes the range `(device_id, event_ts)`, so writes scatter over the devices while one device's time interval is still a contiguous, single-partition scan. That is the same compromise as Cassandra's compound primary key.</details>
2. A query for `colour = red` on a document-partitioned (local) index returns in 8 ms at the median but 102 ms at p95, while the partitions themselves answer in 4–8 ms. Where did the 102 ms come from, and would a term-partitioned index fix it? <details><summary>Answer</summary>Scatter/gather: the query is sent to all 16 partitions and finishes only when the slowest one answers, so it inherits the worst tail of 16 independent samples. With a 1 % chance of a 60–120 ms stall per partition, the chance that *none* of 16 stalls is 0.99^16 = 0.851, so about 15 % of queries land in the stall region — which is why p95 sits at 101.6 ms in Part 5 of the lab. A term-partitioned (global) index reads one partition, so its p95 is 7.8 ms; the cost moves to the write path, which must now update an index partition that is not the one holding the document, asynchronously.</details>
3. You add a DynamoDB global secondary index with partition key `customer_id` to a transactions table. A customer pays, the app writes the item, then immediately queries the GSI for "my receipts" and the new receipt is missing. Is this a bug? <details><summary>Answer</summary>No — it is the documented behaviour. A GSI is a term-partitioned index in its own partition space, and AWS states that "the global secondary indexes on that table are updated in an eventually consistent fashion. Changes to the table data are propagated to the global secondary indexes within a fraction of a second, under normal conditions. However, in some unlikely failure scenarios, longer propagation delays might occur." The fix is in the application: read the item back by its base-table key for the just-written case, or render the receipt optimistically from what you wrote, and treat the GSI as the list view. A local secondary index would not have this problem, but it cannot be keyed on `customer_id` — an LSI must keep the base table's partition key.</details>

## Sources
- [Designing Data-Intensive Applications (Kleppmann, 1st ed.)](https://dataintensive.net/) — Martin Kleppmann, O'Reilly, 2017 — ch. 6 Partitioning: "Partitioning and Replication", "Partitioning of Key-Value Data", "Partitioning by Key Range", "Partitioning by Hash of Key", "Skewed Workloads and Relieving Hot Spots", "Partitioning and Secondary Indexes", "Partitioning Secondary Indexes by Document", "Partitioning Secondary Indexes by Term" — the whole argument of this lesson: the terminology, the encyclopaedia and sensor-timestamp examples, the car-listings index example, the hash-function notes (MD5, Fowler–Noll–Vo, the `Object.hashCode` warning) and the random-suffix technique (accessed 2026-12-28).
- [Improving data access with secondary indexes in DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html) — Amazon Web Services, DynamoDB Developer Guide — the quoted definitions of local and global secondary index, and the basis for Figure 5 (accessed 2026-12-28).
- [Using Global Secondary Indexes in DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) — Amazon Web Services, DynamoDB Developer Guide — the quoted statement that GSI updates are eventually consistent, and the attribute-projection rules (`KEYS_ONLY`, `INCLUDE`, `ALL`) behind Figure 5's note that a GSI query cannot fetch unprojected attributes from the base table. The HTML page was not reachable from this run; the quote was taken verbatim from the Markdown rendering of the same page at https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.md (accessed 2026-12-28).
- Related in your knowledge base: `06-databases-and-distributed-data/Partitioning_Rebalancing.md`, `06-databases-and-distributed-data/partition_strategies.md`, `06-databases-and-distributed-data/cassandra_partition_clustering.md`, `06-databases-and-distributed-data/dynamodb_refresher.md`.

## Next on this track
Next on Designing Data-Intensive Applications: **Rebalancing partitions and request routing** (rung 13 of 26, Intermediate).
