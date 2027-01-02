---
id: 2027-01-02-1
date: 2027-01-02
day: 72
slot: core
track: ddia
domain: ddia
rung: ddia-13
level: I
title: Rebalancing partitions and request routing
est_min: 20
files_to: 06-databases-and-distributed-data
status: sent
sent_at: 2027-01-02T06:53:42Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: Designing Data-Intensive Applications (Kleppmann, 1st ed.)
  url: https://dataintensive.net/
- title: Patterns of Distributed Systems (Unmesh Joshi, martinfowler.com)
  url: https://martinfowler.com/articles/patterns-of-distributed-systems/
---
# Rebalancing partitions and request routing

> Designing Data-Intensive Applications · Intermediate · ~20 min · rung 13 of 26 · needs: Partitioning key-value data and secondary indexes (ddia-12)

## Why this matters
The last rung decided *where a key lives*; this one decides what happens the day you add a node, and that is the day partitioning either costs you a rolling window of degraded latency or costs you a weekend.
The difference is one design decision made years earlier — whether the key is mapped to a node directly or through a layer of partitions — and it is worth 80 % of your data versus 20 %, which this lesson measures.
As a PO you will be asked "can we scale the cluster out before the campaign?"; the honest answer is a data-movement number and a statement about who presses the button, both of which are in this half of chapter 6.

## The idea

> Chapter map: Designing Data-Intensive Applications (Kleppmann, 1st ed., 2017), ch. 6 Partitioning, second half — "Rebalancing Partitions", "Strategies for Rebalancing" (hash mod N; fixed number of partitions; dynamic partitioning; partitioning proportionally to nodes), "Operations: Automatic or Manual Rebalancing", "Request Routing", "Parallel Query Execution". The book numbers no sections, so §6.8–§6.15 are this track's numbering, matched by section name. https://dataintensive.net/

### §6.8 "Rebalancing Partitions"
Throughput rises and you want more CPUs, the dataset grows and you want more disks, a machine dies and its work must land somewhere. Moving load between nodes is **rebalancing**, and Kleppmann sets three requirements for it whatever the scheme (DDIA ch. 6, "Rebalancing Partitions"): afterwards load is shared fairly; during it the database keeps serving reads and writes; and no more data moves than necessary, because every moved byte is disk and network spent while serving traffic. Each strategy below is judged against those three.

### §6.9 "Strategies for Rebalancing: How not to do it: hash mod N"
The obvious mapping is `node = hash(key) mod N`, with `N` the node count. It is wrong precisely because `N` is in the formula: change `N` and you change the answer for nearly every key.

```scala
import scala.util.hashing.MurmurHash3
def node(k: String, n: Int) = math.floorMod(MurmurHash3.stringHash(k), n)
for k <- Vector("user-000001", "user-000042", "user-031337") do
  val (before, after) = (node(k, 4), node(k, 5))
  val verdict = if before == after then "stays" else "MOVES"
  println(f"$k%-12s mod 4 -> node $before   mod 5 -> node $after   $verdict")
```

```text
user-000001  mod 4 -> node 2   mod 5 -> node 4   MOVES
user-000042  mod 4 -> node 3   mod 5 -> node 3   stays
user-031337  mod 4 -> node 2   mod 5 -> node 1   MOVES
```

Two of three keys changed owner from one line of config. The arithmetic is exact: 4 and 5 are coprime, so over twenty consecutive hash values the pair `(h mod 4, h mod 5)` takes all twenty combinations and only four agree — one key in five stays, four in five cross the network.

```mermaid
flowchart TD
    K["100,000 keys, cluster grows from 4 nodes to 5"] --> A["Scheme a: node = hash of key, modulo N"]
    K --> B["Scheme b: 256 fixed partitions, partition = hash of key, modulo 256"]
    A --> A1["N goes from 4 to 5, so every key is re-evaluated"]
    A1 --> A2["80,030 keys change node: four in five cross the network"]
    B --> B1["Key to partition never changes; only partition to node is rewritten"]
    B1 --> B2["The new node takes 51 whole partitions, about 13 from each of the four"]
    B2 --> B3["19,875 keys change node: one in five"]
```
*Figure 1: adding one node to a four-node cluster under both schemes, with the lab's measured key counts. Source: Kleppmann, DDIA ch. 6, "Strategies for Rebalancing"; numbers from `python3 dojo/engine/run_lab.py 2027-01-02-1`.*

### §6.10 "Fixed number of partitions"
The fix is indirection. Create **many more partitions than nodes** and fix that number once — 1,000 partitions over 10 nodes is 100 each. A joining node steals a few whole partitions from each existing node; a leaving node's are shared out again. **Only whole partitions move**, and the key-to-partition function never changes: only the owner of a partition is rewritten. Transfers take time, so the old assignment keeps serving reads and writes until the new one is ready (DDIA ch. 6, "Fixed number of partitions"). Riak, Elasticsearch, Couchbase and Voldemort work this way.

```scala
val P = 256
def part(k: String) = math.floorMod(MurmurHash3.stringHash(k), P)
val owner4 = Array.tabulate(P)(p => p / 64)
val owner5 = owner4.clone()
for p <- 0 until P if p % 5 == 0 do owner5(p) = 4
for k <- Vector("user-000001", "user-000002", "user-000042") do
  val p = part(k)
  println(f"$k%-12s partition $p%3d   node@4 = ${owner4(p)}   node@5 = ${owner5(p)}")
println(s"partitions node 4 took: ${(0 until P).count(_ % 5 == 0)} of $P")
```

```text
user-000001  partition 202   node@4 = 3   node@5 = 3
user-000002  partition  85   node@4 = 1   node@5 = 4
user-000042  partition 171   node@4 = 2   node@5 = 2
partitions node 4 took: 52 of 256
```

The partition column is frozen — `user-000002` stays in partition 85 for the life of the cluster. Only the owner column is rewritten, and only for the 52 partitions the new node claimed, so a fifth of the data moves instead of four fifths.

![Share of 100,000 keys that change node when the cluster grows by one, by scheme](assets/2027-01-02-1-chart-1.png)

*Figure 2: hash mod N gets worse as the cluster grows, fixed partitions get better. Generated from Step 4 of the lab output, `python3 dojo/engine/run_lab.py 2027-01-02-1`.*

The martinfowler.com pattern catalogue names this design **Fixed Partitions** and states the invariant plainly:

> "One of the most commonly used solution is to map data to logical partitions."
> "Even if cluster nodes are added or removed, the mapping of data to partitions doesn't change."
> — Unmesh Joshi, *Fixed Partitions*, Patterns of Distributed Systems, martinfowler.com, 23 November 2023, https://martinfowler.com/articles/patterns-of-distributed-systems/fixed-partitions.html

```mermaid
flowchart TD
    K2["Key user-000002"] --> H["hash of key, modulo 256"]
    H --> P85["Partition 85, fixed for the life of the cluster"]
    P85 --> M["Partition map, the only thing rebalancing edits"]
    M --> N4["With 4 nodes: partition 85 belongs to node 1"]
    M --> N5["With 5 nodes: partition 85 belongs to node 4"]
    N5 --> MV["Only the partitions that changed hands move any data"]
```
*Figure 3: the two-level mapping — key to partition is permanent, partition to node is editable. Adapted from Unmesh Joshi, "Fixed Partitions", https://martinfowler.com/articles/patterns-of-distributed-systems/fixed-partitions.html*

The cost is choosing the count up front. Too many and each partition carries management overhead; too few and rebalancing is coarse, because the partition is the unit that moves. Partitions also grow with the dataset, so the right number is a guess about a future you cannot see.

### §6.11 "Dynamic partitioning"
Key-range partitioning cannot use a fixed count sensibly — badly chosen boundaries would put everything in one partition and leave the rest empty. So range-partitioned databases create partitions **dynamically**: past a configured size (HBase's default is 10 GB, DDIA ch. 6, "Dynamic partitioning") a partition **splits** in two and one half goes to another node; below a threshold it **merges** with a neighbour. The count now adapts to the data volume — a small database keeps few partitions, a large one spreads over many nodes with each partition bounded.

The catch is the empty database: one partition means every write hits one node until the first split. HBase and MongoDB allow **pre-splitting**, an initial set of partitions on an empty database, which needs a rough idea of the key distribution. This is not limited to key ranges — MongoDB has done it for hash-partitioned collections since 2.4.

### §6.12 "Partitioning proportionally to nodes"
Two regimes so far: with a fixed count, partition *size* grows with the dataset; with dynamic partitioning, the *count* grows and size stays bounded. In both, the count is independent of the node count. The third option makes it **proportional to the nodes** — a fixed number of partitions *per node* (DDIA ch. 6, "Partitioning proportionally to nodes"). Partitions grow with the data while nodes are constant, and shrink again when nodes are added, so size stays roughly stable.

A joining node picks a fixed number of existing partitions at random, splits each in half and takes one half of each, lifting a fair share from everyone. Random boundaries require hash-based partitioning; this is **consistent hashing** in its original sense, used by Cassandra and Ketama. Randomness can split unfairly, and Cassandra 3.0 added an algorithm that avoids that.

### §6.13 "Operations: Automatic or Manual Rebalancing"
Rebalancing can be fully automatic, fully manual, or in between. The danger of automatic is specific: rebalancing is expensive — it reroutes requests and moves large amounts of data — so unthrottled it competes with your traffic. Combine it with automatic failure detection and a node that is merely slow (overloaded, long GC pause, saturated NIC) is declared dead; its partitions move off it; the move loads an already stressed cluster; other nodes slow down and are declared dead in turn. That **cascading failure** is why Kleppmann wants a human in the loop (DDIA ch. 6, "Operations: Automatic or Manual Rebalancing"): Couchbase, Riak and Voldemort propose an assignment and wait for an administrator to commit it. The slowness is the feature.

### §6.14 "Request Routing"
Once partitions can move, a client has a new problem: which IP and port for `user-000002`? This is **service discovery**, and DDIA gives three shapes (ch. 6, "Request Routing"). **One**: contact any node via a round-robin load balancer; if it owns the partition it answers, otherwise it forwards the request and passes the reply back. **Two**: a **routing tier** that holds no data and only forwards — a partition-aware load balancer. **Three**: a **partition-aware client** that connects straight to the owner.

```scala
val clientMap = Map(85 -> "node-1")
val zooKeeper = Map(85 -> "node-4")
println(s"client map says partition 85 is on ${clientMap(85)}")
println(s"ZooKeeper says partition 85 is now on ${zooKeeper(85)}")
println("node-1 forwards the read to node-4 and relays the reply")
println("the client reloads the map and goes direct next time")
```

```text
client map says partition 85 is on node-1
ZooKeeper says partition 85 is now on node-4
node-1 forwards the read to node-4 and relays the reply
the client reloads the map and goes direct next time
```

A stale map is survivable — the wrong node forwards — but only because something holds the truth. That is the hard part of all three shapes: how does the decider learn that a partition moved? Many systems delegate it to a coordination service such as **ZooKeeper**: nodes register themselves, ZooKeeper keeps the authoritative partition-to-node mapping, and routing tiers and clients subscribe and are notified on every change. HBase, SolrCloud and Kafka route through ZooKeeper; MongoDB uses config servers behind the `mongos` routing tier; Cassandra and Riak take shape one and **gossip** cluster state between nodes; Couchbase, which does not rebalance automatically, has a routing tier that learns the map from the nodes. The first address comes from DNS, which changes slowly enough to be fine.

```mermaid
flowchart TD
    C["Client read of key user-000002"] --> R1["1. Any node, round robin: Cassandra and Riak gossip the map between nodes"]
    C --> R2["2. Routing tier: MongoDB mongos or a partition aware load balancer"]
    C --> R3["3. Partition aware client: holds the map and connects to the owner"]
    R1 --> FWD["A node that does not own partition 85 forwards the request and relays the reply"]
    R2 --> ZK["ZooKeeper holds the authoritative partition to node map"]
    R3 --> ZK
    ZK --> SUB["Nodes register on start; routers and clients subscribe and are notified on change"]
```
*Figure 4: the three routing shapes and where the authoritative map lives. Source: Kleppmann, DDIA ch. 6, "Request Routing", https://dataintensive.net/*

### §6.15 "Parallel Query Execution"
Everything above routes a request touching one key, or a scatter/gather over all partitions for a document-partitioned secondary index. **Massively parallel processing (MPP)** relational databases do more: the optimiser breaks a query with joins, filtering, grouping and aggregation into **execution stages and partitions** that run in parallel on different nodes, and queries scanning large parts of the dataset benefit most (DDIA ch. 6, "Parallel Query Execution"). Kleppmann flags it as specialised and returns to it in ch. 10; register that "which node holds this key" and "how do I run this join across the cluster" are different problems.

**Beyond the book:** the same indirection is already in your stack. A Kafka topic's partition count is fixed at creation exactly like §6.10's, and a consumer-group rebalance reassigns whole partitions without moving a byte of log — which is why a Kafka rebalance is a *pause*, not a migration. Cassandra's **vnodes** are §6.12: many small token ranges per node, so a joining node lifts a slice from everybody.

## Lab
The lab answers one question: when a four-node cluster becomes five, how many of 100,000 keys actually change node under `hash mod N`, and how many under 256 fixed partitions — and do both match the theory?

### Step 1 — the model
100,000 keys named `user-000000` … `user-099999`, hashed with `scala.util.hashing.MurmurHash3.stringHash` and reduced with `math.floorMod` so negative hashes behave. Scheme (a) is `floorMod(hash, n)` — the node comes straight out of the key and the node count. Scheme (b) fixes 256 partitions, `floorMod(hash, 256)`, and keeps a separate partition-to-node map built by growing the cluster one node at a time: each new node takes `256 / n` partitions, always from whichever existing node currently holds the most, which is "steal evenly from the others" in its simplest form. The program traces three individual keys, prints the per-node key counts before and after, and then repeats the experiment for four growth steps so you can see the trend rather than one number.

```scala
// file: Lab.scala
// How many of 100,000 keys move when a cluster grows, under hash mod N and under 256 fixed partitions.

import scala.util.hashing.MurmurHash3

val KEYS  = 100000
val PARTS = 256

val keys: Vector[String] = (0 until KEYS).map(i => f"user-$i%06d").toVector
def hashOf(k: String): Int = MurmurHash3.stringHash(k)

// (a) hash mod N: the node is computed straight from the key and the node count.
def modNode(k: String, n: Int): Int = math.floorMod(hashOf(k), n)

// (b) fixed partitions: key -> partition is frozen for ever; only partition -> node changes.
def partitionOf(k: String): Int = math.floorMod(hashOf(k), PARTS)

/** Partition -> node map for n nodes, grown one node at a time; each new node takes
  * PARTS / n partitions, always from whichever existing node currently holds the most. */
def assignment(n: Int): Vector[Int] =
  var owner = Vector.fill(PARTS)(0)
  for m <- 1 until n do
    val target = PARTS / (m + 1)
    var taken = 0
    while taken < target do
      val counts = owner.groupBy(identity).view.mapValues(_.size).toMap
      val donor  = (0 until m).maxBy(i => counts.getOrElse(i, 0))
      owner = owner.updated(owner.indexWhere(_ == donor), m)
      taken += 1
  owner

def histogram(f: String => Int, n: Int): Vector[Int] =
  val c = Array.fill(n)(0)
  keys.foreach(k => c(f(k)) += 1)
  c.toVector

def pct(x: Int): Double = 100.0 * x / KEYS

@main def lab(): Unit =
  println(s"keys=$KEYS  fixed partitions=$PARTS  hash=MurmurHash3.stringHash")
  val a4 = assignment(4)
  val a5 = assignment(5)

  println("\nStep 2 - three keys traced, cluster 4 -> 5 nodes")
  println(f"${"key"}%-12s ${"hash"}%12s ${"mod4"}%5s ${"mod5"}%5s ${"part"}%5s ${"p@4"}%4s ${"p@5"}%4s  verdict")
  val mover = keys.find(k => a4(partitionOf(k)) != a5(partitionOf(k))).get
  for k <- Vector("user-000042", "user-031337", mover) do
    val h = hashOf(k)
    val p = partitionOf(k)
    val v = (if modNode(k, 4) != modNode(k, 5) then "mod N: MOVED" else "mod N: stays") +
            (if a4(p) != a5(p) then " | fixed: MOVED" else " | fixed: stays")
    println(f"$k%-12s $h%12d ${modNode(k, 4)}%5d ${modNode(k, 5)}%5d $p%5d ${a4(p)}%4d ${a5(p)}%4d  $v")

  println("\nStep 3 - keys per node, 4 nodes then 5 nodes")
  val m4 = histogram(modNode(_, 4), 4)
  val m5 = histogram(modNode(_, 5), 5)
  val f4 = histogram(k => a4(partitionOf(k)), 4)
  val f5 = histogram(k => a5(partitionOf(k)), 5)
  val parts4 = (0 until 4).map(i => a4.count(_ == i))
  val parts5 = (0 until 5).map(i => a5.count(_ == i))
  println(f"${"node"}%5s ${"modN@4"}%8s ${"modN@5"}%8s ${"parts@4"}%8s ${"keys@4"}%8s ${"parts@5"}%8s ${"keys@5"}%8s")
  for i <- 0 until 5 do
    val s = (x: Vector[Int]) => if i < x.size then f"${x(i)}%8d" else f"${"-"}%8s"
    val q = (x: IndexedSeq[Int]) => if i < x.size then f"${x(i)}%8d" else f"${"-"}%8s"
    println(f"$i%5s ${s(m4)} ${s(m5)} ${q(parts4)} ${s(f4)} ${q(parts5)} ${s(f5)}")

  println("\nStep 4 - keys that change node when the cluster grows by one")
  println(f"${"growth"}%8s ${"modN moved"}%11s ${"modN %"}%8s ${"fixed moved"}%12s ${"fixed %"}%8s ${"theory modN"}%12s ${"theory fixed"}%13s")
  val rows = for n <- Vector(4, 5, 6, 8) yield
    val an = assignment(n)
    val am = assignment(n + 1)
    val movedMod   = keys.count(k => modNode(k, n) != modNode(k, n + 1))
    val movedFixed = keys.count(k => an(partitionOf(k)) != am(partitionOf(k)))
    val stolen     = (0 until PARTS).count(p => an(p) != am(p))
    val theoryMod  = 100.0 * n / (n + 1)          // 1 - 1/(n+1) of the keys change node
    val theoryFix  = 100.0 * stolen / PARTS       // exactly the share of stolen partitions
    println(f"$n%3d -> ${n + 1}%-3d $movedMod%11d ${pct(movedMod)}%7.2f%% $movedFixed%12d ${pct(movedFixed)}%7.2f%% $theoryMod%11.2f%% $theoryFix%12.2f%%")
    (s"$n to ${n + 1}", pct(movedMod), pct(movedFixed))
  println(s"\npartitions the 5th node stole from the other four: ${(0 until PARTS).count(p => a4(p) != a5(p))} of $PARTS")
  println(s"partitions per node after the 5th joins: ${parts5.mkString(", ")}")
  println(s"chart rows: ${rows.map((g, a, b) => f"$g = $a%.2f / $b%.2f").mkString("; ")}")
```

### Step 2 — run it
`python3 dojo/engine/run_lab.py 2027-01-02-1`, or `scala Lab.scala` on your Mac. It takes a few seconds.

```text
keys=100000  fixed partitions=256  hash=MurmurHash3.stringHash

Step 2 - three keys traced, cluster 4 -> 5 nodes
key                  hash  mod4  mod5  part  p@4  p@5  verdict
user-000042    1903902123     3     3   171    3    3  mod N: stays | fixed: stays
user-031337     481926326     2     1   182    3    3  mod N: MOVED | fixed: stays
user-000001    1394839754     2     4   202    0    4  mod N: MOVED | fixed: MOVED

Step 3 - keys per node, 4 nodes then 5 nodes
 node   modN@4   modN@5  parts@4   keys@4  parts@5   keys@5
    0    25087    19963       64    24689       51    19669
    1    24740    20005       64    25172       51    20058
    2    25158    20203       64    25042       51    19991
    3    25015    19870       64    25097       52    20407
    4        -    19959        -        -       51    19875

Step 4 - keys that change node when the cluster grows by one
  growth  modN moved   modN %  fixed moved  fixed %  theory modN  theory fixed
  4 -> 5         80030   80.03%        19875   19.88%       80.00%        19.92%
  5 -> 6         83505   83.51%        16461   16.46%       83.33%        16.41%
  6 -> 7         85575   85.58%        13988   13.99%       85.71%        14.06%
  8 -> 9         88673   88.67%        10905   10.91%       88.89%        10.94%

partitions the 5th node stole from the other four: 51 of 256
partitions per node after the 5th joins: 51, 51, 51, 52, 51
chart rows: 4 to 5 = 80.03 / 19.88; 5 to 6 = 83.51 / 16.46; 6 to 7 = 85.58 / 13.99; 8 to 9 = 88.67 / 10.91
```

### Reading the output

**Step 2 — three keys traced.** `hash` is the raw 32-bit MurmurHash3 of the key. `mod4` and `mod5` are scheme (a): the node before and after. `part` is the key's partition under scheme (b), `p@4` and `p@5` the node that owns that partition before and after. Lower movement is better in every column.

| key | hash | mod4 | mod5 | part | p@4 | p@5 | mod N | fixed |
|---|---|---|---|---|---|---|---|---|
| user-000042 | 1,903,902,123 | 3 | 3 | 171 | 3 | 3 | stays | stays |
| user-031337 | 481,926,326 | 2 | 1 | 182 | 3 | 3 | MOVED | stays |
| user-000001 | 1,394,839,754 | 2 | 4 | 202 | 0 | 4 | MOVED | MOVED |

Trace `user-000001` digit by digit. Its hash is 1,394,839,754. Under scheme (a): 1,394,839,754 = 4 × 348,709,938 + **2**, so it sits on node 2; and 1,394,839,754 = 5 × 278,967,950 + **4**, so after the fifth node joins it sits on node 4 — a move, decided by arithmetic that has nothing to do with where the bytes are. Under scheme (b): 1,394,839,754 = 256 × 5,448,592 + **202**, so it is in partition 202 and will be in partition 202 for ever. It moved anyway, because partition 202 happened to be one of the 51 the new node claimed. The middle row is the interesting one: `user-031337` moved under mod N and stayed under fixed partitions, which is the 60 % of keys that the indirection saves.

**Verdict:** under mod N a key's location is recomputed from scratch; under fixed partitions a key moves only if its *partition* was reassigned, and most were not.

**Step 3 — load per node.** `modN@4` / `modN@5` are keys per node under scheme (a); `parts@4` / `parts@5` are partitions per node under scheme (b) and `keys@4` / `keys@5` the keys that follow them. Even columns are good — that is the first of the chapter's three requirements.

Both schemes spread evenly. Scheme (a) goes from ~25,000 per node to ~20,000 per node; scheme (b) goes from 64 partitions each (64 × 4 = 256) to 51, 51, 51, 52, 51 (= 256), carrying 19,669–20,407 keys. The spread under fixed partitions is a little wider (the 52-partition node carries 20,407 keys, 2.0 % above the 20,000 average) because partitions are a coarse unit — 256 of them over 5 nodes does not divide evenly. That is the price of the indirection and it is small.

**Verdict:** both schemes satisfy "load is shared fairly"; they differ only in what it costs to get there, so fairness is not the deciding criterion.

**Step 4 — the actual bill.** `modN %` and `fixed %` are the share of 100,000 keys that change node; lower is better. `theory modN` is n/(n+1), `theory fixed` is the share of the 256 partitions that changed owner.

| growth | mod N moved | mod N % | fixed moved | fixed % | theory mod N | theory fixed |
|---|---|---|---|---|---|---|
| 4 → 5 | 80,030 | 80.03 % | 19,875 | 19.88 % | 80.00 % | 19.92 % |
| 5 → 6 | 83,505 | 83.51 % | 16,461 | 16.46 % | 83.33 % | 16.41 % |
| 6 → 7 | 85,575 | 85.58 % | 13,988 | 13.99 % | 85.71 % | 14.06 % |
| 8 → 9 | 88,673 | 88.67 % | 10,905 | 10.91 % | 88.89 % | 10.94 % |

Check the 4 → 5 row by hand. Theory for mod N: a key keeps its node only when `h mod 4 = h mod 5`; since 4 and 5 are coprime, those two residues together cycle through all 4 × 5 = 20 combinations, and only the four where both equal 0, 1, 2 or 3 agree — 4/20 = 20 % stay, 80 % move. Measured: 80,030 / 100,000 = 80.03 %. Theory for fixed partitions: the new node took 51 of 256 partitions, 51/256 = 19.92 % of the key space. Measured: 19,875 / 100,000 = 19.88 %. Both land within 0.05 percentage points.

Note the directions. Mod N gets *worse* as the cluster grows — at 8 → 9 it shifts 88.67 % of the data to gain 11 % capacity — while fixed partitions get *better*, because the newcomer's share of a bigger cluster is smaller: 10.91 % moved at 8 → 9.

**Verdict:** the theory in §6.9 and §6.10 is not a hand-wave; 256 fixed partitions cut the data moved by a factor of four at 4 → 5 and a factor of eight at 8 → 9, and the gap widens with every node you add.

### Cause → consequence
1. **Cause:** `hash(key) mod N` puts the node count inside the mapping function.
2. **Mechanism:** changing `N` re-evaluates every key independently of where its bytes currently are; only the `1/(N+1)` of keys whose two residues coincide stay put.
3. **Consequence:** adding one node to four moves 80,030 of 100,000 keys — a full cluster-wide shuffle while you are still serving traffic, violating the chapter's third requirement that no more data moves than necessary.
4. **In practice:** put a fixed layer of partitions between key and node (Kafka topic partitions, Cassandra vnodes, Elasticsearch shards), size it once for the largest cluster you can imagine, and treat "add a node" as a partition-map edit with a throttled transfer — and keep a human on the commit button, because automatic rebalancing plus automatic failure detection is how a slow node becomes a dead cluster.

## Self-check
1. Your team proposes `node = hash(user_id) % nodeCount` for a new sharded store, arguing it needs no coordination service. What is the precise cost the day you go from 4 nodes to 5, and what is the minimal change that fixes it? <details><summary>Answer</summary>About 80 % of the keys change owner — 80,030 of 100,000 in the lab, against a theoretical n/(n+1) = 4/5 — because the node count is an input to the mapping, so every key is recomputed from scratch. The minimal change is indirection: hash to a fixed number of partitions chosen up front (256, 1,024 — many more than nodes), and keep a separate partition-to-node map that rebalancing edits. Key-to-partition is then permanent and only whole partitions move; the new node steals ~1/5 of the partitions, so ~20 % of keys move (19,875 measured). You now need somewhere authoritative to keep that map — ZooKeeper, config servers or gossip — which is the coordination your team was trying to avoid, and it is worth it.</details>
2. Name the three rebalancing strategies in ch. 6 and say which one decouples partition *size* from dataset size, and why that matters. <details><summary>Answer</summary>(1) A fixed number of partitions chosen up front (Riak, Elasticsearch, Couchbase, Voldemort): the count never changes, so partitions grow as the dataset grows. (2) Dynamic partitioning (HBase, RethinkDB, MongoDB): a partition splits when it exceeds a configured size — 10 GB by default in HBase — and merges when it shrinks, so the count tracks the data volume and size stays bounded; the trap is an empty database with one partition, fixed by pre-splitting. (3) Partitioning proportionally to nodes (Cassandra, Ketama): a fixed number of partitions per node, so a joining node splits a random sample of existing partitions and takes half of each — consistent hashing in the original sense, which requires hash-based boundaries. (2) and (3) both bound partition size; (3) does it by tying the count to the node count, which works because more data usually means more nodes.</details>
3. A Cassandra node is not dead, just suffering a long GC pause, and your cluster has fully automatic failure detection and fully automatic rebalancing. Walk through what happens, and say what the book recommends instead. <details><summary>Answer</summary>The failure detector declares the slow node dead. Rebalancing starts moving its partitions to other nodes, which is expensive — large data transfers plus request rerouting — and that load lands on a cluster that is already stressed. The extra network and disk I/O slows other nodes; they miss their own heartbeats and are declared dead; more rebalancing starts. That is a cascading failure, made worse by the fact that the original node was fine and its data did not need to move at all. DDIA ch. 6, "Operations: Automatic or Manual Rebalancing" recommends a human in the loop: the system proposes a partition assignment and an administrator commits it, as Couchbase, Riak and Voldemort do. It is slower, and the slowness is the safety margin.</details>

## Sources
- [Designing Data-Intensive Applications (Kleppmann, 1st ed.)](https://dataintensive.net/) — Martin Kleppmann, O'Reilly, 2017 — ch. 6 "Partitioning", second half: "Rebalancing Partitions" (the three requirements), "Strategies for Rebalancing" (hash mod N, fixed number of partitions, dynamic partitioning, partitioning proportionally to nodes), "Operations: Automatic or Manual Rebalancing" (the cascading-failure argument), "Request Routing" and "Parallel Query Execution" — the structure, terms, systems named and conclusions of this lesson; accessed 2027-01-02.
- [Fixed Partitions — Patterns of Distributed Systems](https://martinfowler.com/articles/patterns-of-distributed-systems/fixed-partitions.html) — Unmesh Joshi, martinfowler.com, 23 November 2023 — the quoted statement of the pattern's invariant (data maps to logical partitions; that mapping survives nodes joining and leaving) and the two-level mapping replicated as Figure 3; accessed 2027-01-02.
- [Catalog of Patterns of Distributed Systems](https://martinfowler.com/articles/patterns-of-distributed-systems/) — Unmesh Joshi, martinfowler.com — the catalogue the "Fixed Partitions" and "Key-Range Partitions" patterns belong to, confirming the vocabulary used here is the same one the pattern literature uses; accessed 2027-01-02.

## Next on this track
Next on Designing Data-Intensive Applications: **Transactions — what ACID really means, and read committed** (rung 14 of 26, Intermediate).
