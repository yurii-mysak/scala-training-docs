---
id: 2026-12-27-2
date: 2026-12-27
day: 66
slot: fresh
track: fresh
domain: architecture
rung: null
level: I
title: 'Targeted builds: how Cloudflare proves a smaller rebuild is safe'
est_min: 25
files_to: 25-software-architecture
status: sent
sent_at: 2026-12-27T07:00:00Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
  - title: 'How we halved DNS build delay and cut memory use by 85%'
    url: https://blog.cloudflare.com/dns-targeted-zone-builds/
  - title: 'Cloudflare Engineers Optimize DNS Build Services for Twice the Speed and 85 Percent Lower RAM Usage'
    url: https://www.tomshardware.com/networking/cloudflare-engineers-optimize-dns-build-services-for-twice-the-speed-and-85-percent-lower-ram-usage-finer-grained-processes-only-do-work-and-data-movement-thats-needed
  - title: 'Cloudflare Reduces DNS Build Delay and Memory Use with Targeted Zone Builds'
    url: https://www.infoq.com/news/2026/12/cloudflare-targeted-dns-builds/
---
# Targeted builds: how Cloudflare proves a smaller rebuild is safe

> Fresh · Software architecture & design · Intermediate · ~25 min · from today's feeds

## Why this matters
Today's core lesson walked the *resolver* side of DNS — resolution path, DoH/DoT, DNSSEC, TTL games; this is the *authoritative* side of the same wire, the part where a provider has to get a record you just edited out to several hundred edge locations before the TTL you are relying on even starts ticking.
Alex Fattouche's Cloudflare post of 2026-11-02 is the best public write-up this year of a pattern you keep hitting in Akka services — an event says *something changed*, and you must decide how much to recompute — and it is unusual in showing the proof obligation, not just the optimisation (today's search widened past the usual 30-day window to the 90-day one for this domain, since the post is 55 days old).
The engineering interest is not "they made it incremental"; it is that they wrote down a byte-for-byte equivalence rule, built three independent oracles to check it, and chose to keep doing redundant work rather than risk losing a change.

## Primer
Four prerequisites, enough to follow the rest.

A **DNS zone** is one administrative slice of the domain name tree — `example.com` and everything under it that the same operator answers for. A **zone file** is the list of resource records in that zone: a name, a type (`A`, `AAAA`, `CNAME`, `TXT`, `NS`), a TTL, and a value. Cloudflare's large customers have zones with tens of millions of such records.

**Publishing to the edge** means copying the answers an authoritative server needs into every data centre that will serve queries. Cloudflare does this through **Quicksilver**, its distributed key-value store: the build process turns zone data into key-value pairs and writes them, and the edge reads them. A **cache key** here is just the identity of one such stored item — the string under which a value lives. Two builds are interchangeable only if, for every key they own, they store the same bytes; a key written with a stale value is a wrong DNS answer served from a correct-looking system.

**Kafka** carries the change events. A Kafka topic is split into **partitions**, and each partition is an ordered log of messages addressed by **offset** (0, 1, 2 …). A consumer records progress by committing one offset per partition, and that commit means *everything before this point is done* — there is no per-message acknowledgement. So if you commit offset 7 while message 4 is still being processed and the process then restarts, message 4 is simply gone: nothing will replay it. That single constraint is why the Zone Builder's completion bookkeeping, below, is more interesting than it first looks.

## The idea
Cloudflare's Zone Builder turns "a customer changed something" into "the edge serves the new answer". Until this change, every zone-setting event made it rebuild the whole zone. The post opens with the result of fixing that:

> "Zone setting changes no longer rebuild zones with tens of millions of records."
> — Alex Fattouche, *How we halved DNS build delay and cut memory use by 85%*, 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/

Pressure came from both directions. Event volume rose to about 700 record changes per second, up from 250 in 2022, plus roughly 100 other events per second (Fattouche, 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/) — and the cost of each event grew with the size of the zone it landed in. A full build read the zone, its settings and every DNS record, converted them to Quicksilver keys, diffed them against the stored keys and wrote the differences. Clever, but it holds the whole zone in memory to do it, and the largest zones no longer fit.

### The path a change takes

```mermaid
flowchart TD
  A["DNS Records API / dashboard"] --> B[("zone database")]
  S["another service changes a zone setting"] --> B
  B --> K["Kafka topics"]
  K --> AG["DNS Kafka Aggregator"]
  AG --> SC["unified scheduler"]
  SC --> P["targeted build planner"]
  P --> ZB["Zone Builder"]
  ZB --> QS[("Quicksilver KV store")]
  QS --> E["edge answers queries"]
  ZB -. "re-reads fresh state before executing" .-> B
```
*Figure 1: how a record change reaches the edge. Source: drawn from the pipeline described in Alex Fattouche, "How we halved DNS build delay and cut memory use by 85%", 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/*

The **DNS Kafka Aggregator** merges events from several topics before the builder sees them. Note what the build then does: it combines records *with* zone settings and applies DNS serving rules, so its output is a computed view, not a copy of database rows. That is why "just write the row that changed" is not available as an answer.

### The planner, and why it is deliberately pessimistic
The new design puts a **targeted build planner** in front of the builder. It picks the smallest build it can prove is safe, from five types: *resources only* (specific DNS names — the path ordinary `A`, `AAAA`, `TXT`, `CNAME` edits take); *resources and metadata* (those names plus a shared metadata key, used for nameserver and wildcard changes); *apex and metadata* (the zone apex plus metadata, which Universal SSL can use); *purge* (unpublish a zone); and *full zone*. The asymmetry of that choice is the whole design:

> "Choosing too much work wastes capacity. Choosing too little can leave stale or incorrect DNS data at the edge."
> — Alex Fattouche, *How we halved DNS build delay and cut memory use by 85%*, 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/

Record events name the records that changed, so they are easy. Zone events are not: they come from many products and often do not say *why* the zone changed. Timestamp-only updates, missing details and unknown event kinds all get a full build. The rule is one sentence long:

> "The planner never turns uncertainty into less work."
> — Alex Fattouche, *How we halved DNS build delay and cut memory use by 85%*, 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/

In code that is a total match where the catch-all arm is the expensive one, not the cheap one:

```scala
enum Zev:
  case RecordsChanged(names: List[String])
  case SettingTouched(reason: Option[String])
def planOne(e: Zev): String = e match
  case Zev.RecordsChanged(ns)                    => s"resources-only(${ns.mkString(",")})"
  case Zev.SettingTouched(Some("nameservers"))   => "resources+metadata"
  case Zev.SettingTouched(Some("universal_ssl")) => "apex+metadata"
  case Zev.SettingTouched(_)                     => "full-zone"
println(planOne(Zev.RecordsChanged(List("www", "api"))))
println(planOne(Zev.SettingTouched(Some("nameservers"))))
println(planOne(Zev.SettingTouched(Some("rate_limit_v3"))))
println(planOne(Zev.SettingTouched(None)))
```

```text
resources-only(www,api)
resources+metadata
full-zone
full-zone
```

The third line is the one that matters: `rate_limit_v3` is a setting the planner has never heard of, so it costs a full rebuild. A new product can ship without anyone editing the planner, and the worst outcome is a performance regression, not a wrong answer at the edge.

```mermaid
flowchart TD
  E["event arrives"] --> Q1{"does the event name the changed records?"}
  Q1 -- yes --> Q2{"can it also move a shared metadata key?"}
  Q1 -- no --> Q3{"is the reason known and bounded?"}
  Q2 -- no --> R1["resources only"]
  Q2 -- yes --> R2["resources and metadata"]
  Q3 -- "universal SSL" --> R3["apex and metadata"]
  Q3 -- "zone deleted" --> R4["purge"]
  Q3 -- "unknown / timestamp only" --> R5["full zone"]
  R5 --> Q4{"is the zone over the full-build ceiling?"}
  Q4 -- yes --> R6["hold: rebuild names by hand"]
```
*Figure 2: the planner's decision, with the escalation guard at the bottom. Source: drawn from the five build types and the record-count threshold described in Alex Fattouche, "How we halved DNS build delay and cut memory use by 85%", 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/*

A **unified scheduler** decides when builds run and merges queued work for the same zone. Before a build executes, the builder re-reads fresh publication state, current settings and same-name zone IDs from database replicas; that fresh state can upgrade, downgrade, skip or reconstruct the plan. The plan is a proposal, not a commitment.

### The correctness rule, and the three oracles
Everything above is only admissible because of one invariant:

> "The rule is simple: every key a targeted build writes must be byte-for-byte identical to what a full build would write."
> — Alex Fattouche, *How we halved DNS build delay and cut memory use by 85%*, 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/

Three oracles check it. **Equivalence tests** run a full and a targeted build from the same database state, pin time-dependent values, and compare every owned key. **Shadow full builds** ran a full build beside each targeted build during rollout — expensive, retired once the third check was trusted. The **Mirror Zone Builder** consumes the production Kafka stream and reads production data but writes to a separate Quicksilver environment serving no traffic; a comparer checks a 20% sample of zones for missing, extra or different keys. It found a 0.31% diff rate across 234,313 matched zones, most of them timing artefacts, so the real signal became *new kinds* of difference that persist after both pipelines catch up (Fattouche, 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/).

### Soft committing: choosing repeated work over lost work
If the Zone Builder advanced the committed offset past unfinished work and then restarted, that work would be lost. **Soft committing** lets a build finish out of order and be marked complete in memory, advancing the committed offset only once every earlier message has finished:

```scala
var done = Set.empty[Long]
var committed = -1L
def finish(o: Long): Unit =
  done += o
  while done.contains(committed + 1) do
    committed += 1
    done -= committed
for o <- List(2L, 3L, 0L, 1L) do
  finish(o)
  println(s"finished=$o committed=$committed pending=${done.toList.sorted}")
```

```text
finished=2 committed=-1 pending=List(2)
finished=3 committed=-1 pending=List(2, 3)
finished=0 committed=0 pending=List(2, 3)
finished=1 committed=3 pending=List()
```

Offsets 2 and 3 finished first and bought nothing — the commit stayed at −1 because offset 0 was still open — then the commit jumped from 0 straight to 3 when the gap closed. The price: a restart loses the in-memory completions and replays from the first uncommitted message.

> "We deliberately choose repeated work over losing a change."
> — Alex Fattouche, *How we halved DNS build delay and cut memory use by 85%*, 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/

They take that trade because the alternative, blocking in offset order, lets one slow build hold back unrelated customers on the same partition.

### What it bought, and what it cost
Full builds fell about 40%, from 11.88% of builds to 7.04% — and the two metadata types used to be counted as full. Over 24 hours, 92.95% of builds avoided a full-zone rebuild: 86.81% resources only, 2.54% resources and metadata, 2.30% apex and metadata, 1.30% purge. Peak memory fell 85%, 79 GiB → 12 GiB, and average working-set memory fell 86%, 49 GiB → 7 GiB; median build delay roughly halved, ~7.7 s → ~3.3 s, and the largest p99 spike fell from 14.6 minutes to 1.21 minutes, a 12-fold reduction (all figures: Fattouche, 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/).

![Cloudflare's build mix: 86.81 per cent resources only, 7.04 per cent full zone, 2.54 resources and metadata, 2.30 apex and metadata, 1.30 purge](assets/2026-12-27-2-chart-2.png)

*Figure 3: the published build mix over 24 hours. Adapted from Alex Fattouche, "How we halved DNS build delay and cut memory use by 85%", 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/*

The costs are named honestly. Above a record-count threshold the Zone Builder never escalates to a full build at all: full builds on the largest zones could not finish and would block their Kafka partition while retrying, so engineers rebuild individual names by hand for those rare cases. Replay after a restart repeats work. Mirror mismatches are expected, because the two pipelines do not build at the same instant. Full builds stay for first publication and for changes that can affect records anywhere in a zone. Database lag is handled by a buffer in the Aggregator plus a final replica check that rejects stale reads — and once that check existed, the buffer was shortened. InfoQ (Mark Silvester, 2026-12-14, https://www.infoq.com/news/2026/12/cloudflare-targeted-dns-builds/) adds a caveat: these latency figures stop at the Quicksilver write, before global distribution.

## Lab
**Question: over a realistic stream of DNS events, how much work does a planner that must prove safety actually save — and what happens on the zone that is too big to ever rebuild?**

This runs offline on Scala 3, standard library only; no DNS, Kafka or database needed.

### Step 1 — model events, builds and the cost of each
The event type carries what the producer knew. The build type carries what the planner decided. `touched` is the cost model: a full build is O(zone records) because it compares every key; a targeted build is O(changed names).

### Step 2 — plan a 14-event stream over three zones of very different sizes
`small.example` has 2,000 records, `mid.example` 200,000, `huge.example` 20,000,000. The ceiling above which the planner refuses to escalate is set at 5,000,000 records.

### Step 3 — assert the byte-for-byte rule and watch the fallback fire
`flat.example` has a serving rule — the apex `A` key is *derived* from the `A` record of `origin`. So a change to `origin` silently changes a key the planner did not list. The equivalence check compares `stored ++ targeted-writes` against the keys a full build would produce, and any mismatch forces a full build.

```scala
// file: Lab.scala
// A targeted-build planner: choose the smallest build you can prove is safe.

case class Zone(name: String, records: Int, apexFlattensTo: Option[String] = None)

enum Event:
  case RecordChange(zone: Zone, names: List[String])
  case NameserverChange(zone: Zone)
  case WildcardChange(zone: Zone, name: String)
  case UniversalSsl(zone: Zone)
  case ZoneDeleted(zone: Zone)
  case SettingTouched(zone: Zone, reason: Option[String])
  case FirstPublication(zone: Zone)
  case TimestampOnly(zone: Zone)

  def zoneOf: Zone = this match
    case RecordChange(z, _)     => z
    case NameserverChange(z)    => z
    case WildcardChange(z, _)   => z
    case UniversalSsl(z)        => z
    case ZoneDeleted(z)         => z
    case SettingTouched(z, _)   => z
    case FirstPublication(z)    => z
    case TimestampOnly(z)       => z

  def label: String = this match
    case RecordChange(_, ns)    => s"record-change(${ns.mkString(" ")})"
    case NameserverChange(_)    => "nameserver-change"
    case WildcardChange(_, n)   => s"wildcard-change($n)"
    case UniversalSsl(_)        => "universal-ssl-on"
    case ZoneDeleted(_)         => "zone-deleted"
    case SettingTouched(_, r)   => s"setting-touched(${r.getOrElse("?")})"
    case FirstPublication(_)    => "first-publication"
    case TimestampOnly(_)       => "timestamp-only"

enum Build:
  case ResourcesOnly(names: List[String])
  case ResourcesAndMetadata(names: List[String])
  case ApexAndMetadata
  case Purge
  case FullZone
  case HeldForOperator

  def kind: String = this match
    case ResourcesOnly(_)        => "resources-only"
    case ResourcesAndMetadata(_) => "resources+metadata"
    case ApexAndMetadata         => "apex+metadata"
    case Purge                   => "purge"
    case FullZone                => "full-zone"
    case HeldForOperator         => "held-for-operator"

// ---- cost model: how many Quicksilver keys the build must compare and write ----
def touched(z: Zone, b: Build): Long = b match
  case Build.ResourcesOnly(ns)        => ns.size.toLong          // O(changed names)
  case Build.ResourcesAndMetadata(ns) => ns.size.toLong + 1      // + one shared metadata key
  case Build.ApexAndMetadata          => 2L                      // apex + metadata
  case Build.Purge                    => 1L                      // one publication key removed
  case Build.FullZone                 => z.records.toLong        // O(zone records)
  case Build.HeldForOperator          => 0L                      // no build ran at all

// ---- the planner ----
val fullBuildCeiling = 5_000_000

def escalate(z: Zone, why: String): (Build, String) =
  if z.records > fullBuildCeiling then
    (Build.HeldForOperator, s"$why; over ceiling")
  else (Build.FullZone, why)

def plan(e: Event): (Build, String) = e match
  case Event.RecordChange(_, ns)  => (Build.ResourcesOnly(ns), "event names the records")
  case Event.NameserverChange(_)  => (Build.ResourcesAndMetadata(List("@", "ns")), "names + shared metadata")
  case Event.WildcardChange(_, n) => (Build.ResourcesAndMetadata(List(n)), "wildcard moves metadata")
  case Event.UniversalSsl(_)      => (Build.ApexAndMetadata, "apex is the only risk")
  case Event.ZoneDeleted(_)       => (Build.Purge, "stop publishing the zone")
  case Event.SettingTouched(z, Some("nameservers")) =>
    (Build.ResourcesAndMetadata(List("@", "ns")), "known reason, bounded blast radius")
  case Event.SettingTouched(z, Some("universal_ssl")) =>
    (Build.ApexAndMetadata, "known reason, bounded blast radius")
  case Event.SettingTouched(z, Some(r)) => escalate(z, s"reason '$r' not in the table")
  case Event.SettingTouched(z, None)    => escalate(z, "zone event, no reason")
  case Event.FirstPublication(z)        => escalate(z, "nothing published yet")
  case Event.TimestampOnly(z)           => escalate(z, "timestamp only, no detail")

// ---- byte-for-byte equivalence: does the targeted write land where a full build would? ----
case class Rr(name: String, kind: String, value: String)

def keysOf(z: Zone, rrs: List[Rr]): Map[String, String] =
  val base = rrs.map(r => s"zone/${z.name}/${r.name}/${r.kind}" -> r.value).toMap
  z.apexFlattensTo match
    case Some(t) =>
      val v = rrs.find(r => r.name == t && r.kind == "A").map(_.value).getOrElse("")
      base + (s"zone/${z.name}/@/A" -> v)     // serving rule: apex is derived from the target
    case None => base

def ownedBy(z: Zone, names: List[String])(k: String): Boolean =
  names.exists(n => k.startsWith(s"zone/${z.name}/$n/"))

def equivalent(z: Zone, stored: Map[String, String], after: Map[String, String],
               names: List[String]): (Boolean, List[String]) =
  val written = stored ++ after.filter((k, _) => ownedBy(z, names)(k))
  val diffs = (written.keySet ++ after.keySet).toList.sorted
    .filter(k => written.get(k) != after.get(k))
  (diffs.isEmpty, diffs)

@main def lab(): Unit =
  val small = Zone("small.example", 2_000)
  val mid   = Zone("mid.example", 200_000)
  val huge  = Zone("huge.example", 20_000_000)

  val stream = List(
    Event.RecordChange(small, List("www", "api")),
    Event.RecordChange(mid, List("www")),
    Event.RecordChange(huge, List("edge-01", "edge-02")),
    Event.NameserverChange(small),
    Event.WildcardChange(mid, "*"),
    Event.RecordChange(huge, List("mail")),
    Event.UniversalSsl(mid),
    Event.SettingTouched(small, None),
    Event.SettingTouched(huge, None),
    Event.TimestampOnly(mid),
    Event.FirstPublication(small),
    Event.RecordChange(huge, List("cdn")),
    Event.ZoneDeleted(mid),
    Event.WildcardChange(huge, "*")
  )

  println("== Step 1: plan every event ==")
  println(f"${"#"}%-3s${"zone"}%-15s${"event"}%-31s${"build"}%-20s${"touched"}%9s  why")
  var planned = 0L
  var alwaysFull = 0L
  val perZone = scala.collection.mutable.Map[String, (Long, Long)]().withDefaultValue((0L, 0L))
  val mix = scala.collection.mutable.Map[String, Int]().withDefaultValue(0)
  for (e, i) <- stream.zipWithIndex do
    val z = e.zoneOf
    val (b, why) = plan(e)
    val t = touched(z, b)
    planned += t
    alwaysFull += z.records.toLong
    val (pf, pp) = perZone(z.name)
    perZone(z.name) = (pf + z.records.toLong, pp + t)
    mix(b.kind) += 1
    println(f"${i + 1}%-3d${z.name}%-15s${e.label}%-31s${b.kind}%-20s$t%9d  $why")

  println()
  println("== Step 2: cost of the stream ==")
  println(f"always-full records touched : $alwaysFull%,d")
  println(f"planned records touched     : $planned%,d")
  println(f"ratio                       : ${alwaysFull.toDouble / planned}%.2fx less work")
  println()
  println(f"${"zone"}%-15s${"records"}%12s${"always-full"}%14s${"planned"}%12s${"ratio"}%12s")
  for z <- List(small, mid, huge) do
    val (f, p) = perZone(z.name)
    val r = if p == 0 then Double.PositiveInfinity else f.toDouble / p
    println(f"${z.name}%-15s${z.records}%,12d$f%,14d$p%,12d$r%12.1f")
  println()
  println("build mix over " + stream.size + " events:")
  for (k, n) <- mix.toList.sortBy(-_._2) do
    println(f"  $k%-20s $n%2d  ${100.0 * n / stream.size}%5.2f%%")

  println()
  println("== Step 3: the byte-for-byte check, and the fallback it forces ==")
  val flat = Zone("flat.example", 3_000, apexFlattensTo = Some("origin"))
  val before = List(Rr("origin", "A", "203.0.113.10"), Rr("www", "A", "203.0.113.20"))
  val stored = keysOf(flat, before)
  for changed <- List("www", "origin") do
    val after = keysOf(flat, before.map(r =>
      if r.name == changed then r.copy(value = "198.51.100.7") else r))
    val (ok, diffs) = equivalent(flat, stored, after, List(changed))
    val chosen = if ok then "resources-only" else "FALLBACK -> full-zone"
    println(f"change $changed%-8s targeted keys match a full build: $ok%-5s  -> $chosen")
    if !ok then diffs.foreach(k =>
      println(f"    stale key $k%-28s targeted=${stored.getOrElse(k, "-")} full=${after(k)}"))
  println()
  println("stored keys at the edge:")
  stored.toList.sorted.foreach((k, v) => println(f"  $k%-28s $v"))
```

Run it with `python3 dojo/engine/run_lab.py 2026-12-27-2`:

```text
== Step 1: plan every event ==
#  zone           event                          build                 touched  why
1  small.example  record-change(www api)         resources-only              2  event names the records
2  mid.example    record-change(www)             resources-only              1  event names the records
3  huge.example   record-change(edge-01 edge-02) resources-only              2  event names the records
4  small.example  nameserver-change              resources+metadata          3  names + shared metadata
5  mid.example    wildcard-change(*)             resources+metadata          2  wildcard moves metadata
6  huge.example   record-change(mail)            resources-only              1  event names the records
7  mid.example    universal-ssl-on               apex+metadata               2  apex is the only risk
8  small.example  setting-touched(?)             full-zone                2000  zone event, no reason
9  huge.example   setting-touched(?)             held-for-operator           0  zone event, no reason; over ceiling
10 mid.example    timestamp-only                 full-zone              200000  timestamp only, no detail
11 small.example  first-publication              full-zone                2000  nothing published yet
12 huge.example   record-change(cdn)             resources-only              1  event names the records
13 mid.example    zone-deleted                   purge                       1  stop publishing the zone
14 huge.example   wildcard-change(*)             resources+metadata          2  wildcard moves metadata

== Step 2: cost of the stream ==
always-full records touched : 101,008,000
planned records touched     : 204,017
ratio                       : 495.10x less work

zone                records   always-full     planned       ratio
small.example         2,000         8,000       4,005         2.0
mid.example         200,000     1,000,000     200,006         5.0
huge.example     20,000,000   100,000,000           6  16666666.7

build mix over 14 events:
  resources-only        5  35.71%
  full-zone             3  21.43%
  resources+metadata    3  21.43%
  held-for-operator     1   7.14%
  apex+metadata         1   7.14%
  purge                 1   7.14%

== Step 3: the byte-for-byte check, and the fallback it forces ==
change www      targeted keys match a full build: true   -> resources-only
change origin   targeted keys match a full build: false  -> FALLBACK -> full-zone
    stale key zone/flat.example/@/A        targeted=203.0.113.10 full=198.51.100.7

stored keys at the edge:
  zone/flat.example/@/A        203.0.113.10
  zone/flat.example/origin/A   203.0.113.10
  zone/flat.example/www/A      203.0.113.20
```

![Records touched per zone, always-full versus planned, log scale](assets/2026-12-27-2-chart-1.png)

*Figure 4: the per-zone totals from the Step 2 table above, on a log axis because the zone sizes span four orders of magnitude. Source: this lesson's lab output, rendered with `python3 dojo/engine/chart.py dojo/lessons/assets/2026-12-27-2-chart-1.json`.*

### Reading the output

**Step 1 table — one row per event.** `zone` is which zone the event landed in; `event` is what the producer told us; `build` is what the planner chose; `touched` is how many Quicksilver keys that build compares and writes (lower is better); `why` is the justification the planner can defend.

| # | zone | event | build | touched |
|---|------|-------|-------|--------:|
| 1 | small.example | record-change(www api) | resources-only | 2 |
| 2 | mid.example | record-change(www) | resources-only | 1 |
| 3 | huge.example | record-change(edge-01 edge-02) | resources-only | 2 |
| 4 | small.example | nameserver-change | resources+metadata | 3 |
| 5 | mid.example | wildcard-change(*) | resources+metadata | 2 |
| 6 | huge.example | record-change(mail) | resources-only | 1 |
| 7 | mid.example | universal-ssl-on | apex+metadata | 2 |
| 8 | small.example | setting-touched(?) | full-zone | 2000 |
| 9 | huge.example | setting-touched(?) | held-for-operator | 0 |
| 10 | mid.example | timestamp-only | full-zone | 200000 |
| 11 | small.example | first-publication | full-zone | 2000 |
| 12 | huge.example | record-change(cdn) | resources-only | 1 |
| 13 | mid.example | zone-deleted | purge | 1 |
| 14 | huge.example | wildcard-change(*) | resources+metadata | 2 |

Rows 8, 10 and 11 are the uncertainty tax: a zone event with no reason, a timestamp-only update and a first publication each cost the whole zone. Row 9 is the same uncertainty on a 20,000,000-record zone, and there the planner refuses — `held-for-operator`, 0 keys touched, no build at all.

**Verdict:** three of fourteen events carry 99.0% of the planned cost (2,000 + 200,000 + 2,000 = 204,000 of 204,017 keys). Nothing in this design makes a full build cheaper; it only makes full builds rarer.

**Step 2 totals — the ratio.** Tracing the arithmetic for `mid.example`: five events land there (rows 2, 5, 7, 10, 13), so always-full costs 5 × 200,000 = 1,000,000 keys. The planner spends 1 + 2 + 2 + 200,000 + 1 = 200,006 keys, a ratio of 1,000,000 ÷ 200,006 = 5.0. For `huge.example`, also five events (rows 3, 6, 9, 12, 14): always-full would cost 5 × 20,000,000 = 100,000,000, the planner spends 2 + 1 + 0 + 1 + 2 = 6, and 100,000,000 ÷ 6 = 16,666,666.7. Across the whole stream, 101,008,000 ÷ 204,017 = 495.10.

**Verdict:** the saving is not uniform — it is 2.0× on the small zone and five million times larger on the big one, because the cost that disappears is proportional to zone size while the cost that remains is proportional to names changed. That matches the shape of Cloudflare's own result: the headline was memory and tail latency on huge zones, not median throughput.

**Step 3 — the safety check.** `change www` passes: the targeted write lands exactly the keys a full build would land, so `resources-only` is admissible. `change origin` fails, and the output names the offending key: `zone/flat.example/@/A` would still hold `203.0.113.10` while a full build writes `198.51.100.7`. One key, one wrong DNS answer, served confidently.

**Verdict:** the planner's job is not to guess small; it is to *prove* small. When the proof fails the only correct move is the expensive one — which is why the cheap arm must be the one that carries a precondition, and the expensive arm the default.

### Cause → mechanism → consequence → practice
1. **Cause.** Events describe *that* something changed far better than they describe *what* it affects — a zone event may come from any of a dozen products and may carry no reason at all.
2. **Mechanism.** So the work unit is computed from an *upper bound* on the blast radius, and the planner can only shrink that bound when the event plus freshly-read state entails a bound it can prove. Everything else falls through to the catch-all, which is the full rebuild.
3. **Consequence.** Cost stops scaling with the size of the object and starts scaling with the size of the change — except for a residue of uncertain events, which still pay full price, and a tail of objects so large that the full price is unpayable and a human has to step in.
4. **In practice.** This is the shape of every cache-invalidation and projection-rebuild decision in your own Akka services. When a domain event arrives and you must decide whether to invalidate one entry, a prefix, or the whole region — or whether to replay one aggregate or rebuild the whole read model — write the decision as a total match whose default arm is the expensive one, make the cheap arms carry an explicit precondition, and add an equivalence test that rebuilds both ways from the same snapshot and diffs the outputs. The Mirror Zone Builder idea transfers directly and cheaply: run a second instance of the projection off the same event stream, write it to a parallel store nobody reads, and diff a sample. And copy the escalation ceiling: for aggregates above some size, a "rebuild everything" path that cannot finish is worse than no path at all, because a stuck consumer on a shared partition takes unrelated tenants down with it.

## Self-check
1. A new Cloudflare product starts emitting a zone event the planner has never seen, carrying no reason field. What build does the zone get, and why is that the right default rather than a bug? <details><summary>Answer</summary>A full zone build — the catch-all arm. Cloudflare's rule is that "The planner never turns uncertainty into less work" (Fattouche, 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/): an unknown event could in principle affect any record in the zone, so the only bound the planner can prove is "everything". The consequence of being wrong in the cheap direction is stale or incorrect DNS at the edge; the consequence of being wrong in the expensive direction is wasted capacity. One is a correctness failure and one is a cost. The exception is a zone above the record-count threshold, where the full build cannot finish and the event is held for manual handling instead.</details>
2. The Zone Builder finishes Kafka offsets in the order 2, 3, 0, 1. Under soft committing, what is the committed offset after each of the four completions, and what is lost if the process dies right after offset 3 finishes? <details><summary>Answer</summary>−1, −1, 0, 3 — exactly the lab's Step-2 fragment output. The commit can only advance over a contiguous completed prefix, because a Kafka commit asserts that everything before that offset is done. If the process dies after offset 3 finishes, the committed offset is still −1, so offsets 0–3 all replay: the completions of 2 and 3 lived only in memory. Cloudflare accept that explicitly — "We deliberately choose repeated work over losing a change" (Fattouche, 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/) — because the alternative, processing strictly in offset order, lets one slow build block unrelated customers sharing the partition.</details>
3. Why can a targeted build be unsafe even when the event correctly and completely names every record that changed in the database? <details><summary>Answer</summary>Because the build output is a computed view, not a copy of rows: the Zone Builder combines records with zone settings and applies DNS serving rules, so one changed record can determine the value of a key under a different name. The lab shows the smallest version — `flat.example` derives its apex `A` key from the `A` record of `origin`, so a targeted build of `origin` alone leaves `zone/flat.example/@/A` holding the old address while a full build would write the new one. That is why the invariant is about *keys written*, not records read: "every key a targeted build writes must be byte-for-byte identical to what a full build would write" (Fattouche, 2026-11-02, https://blog.cloudflare.com/dns-targeted-zone-builds/), and why the equivalence test compares every owned key rather than trusting the plan.</details>

## Sources
- [How we halved DNS build delay and cut memory use by 85%](https://blog.cloudflare.com/dns-targeted-zone-builds/) — Alex Fattouche, Cloudflare Blog, 2026-11-02. Primary source for the whole lesson: the five build types, the planner's conservatism rule, soft committing, the three correctness oracles (equivalence tests, shadow full builds, Mirror Zone Builder), and every number quoted — 11.88% → 7.04% full builds, 92.95% of builds avoiding a full rebuild, 79 GiB → 12 GiB peak memory, 49 GiB → 7 GiB average, ~7.7 s → ~3.3 s median delay, 14.6 min → 1.21 min p99 spike, 0.31% diff rate over 234,313 zones. Accessed 2026-12-27.
- [Cloudflare Engineers Optimize DNS Build Services for Twice the Speed and 85 Percent Lower RAM Usage](https://www.tomshardware.com/networking/cloudflare-engineers-optimize-dns-build-services-for-twice-the-speed-and-85-percent-lower-ram-usage-finer-grained-processes-only-do-work-and-data-movement-thats-needed) — Tom's Hardware. Independent write-up confirming that the headline claims (halved build delay, 85% lower memory) come from finer-grained builds that move only the data that needs moving; used only to confirm the item's reach beyond Cloudflare's own channel. Accessed 2026-12-27.
- [Cloudflare Reduces DNS Build Delay and Memory Use with Targeted Zone Builds](https://www.infoq.com/news/2026/12/cloudflare-targeted-dns-builds/) — Mark Silvester, InfoQ, 2026-12-14. Contributed the caveat used at the end of "The idea": the published latency figures stop at the Quicksilver write, before global distribution, so they measure the build pipeline rather than end-to-end propagation. Accessed 2026-12-27.

## Next on this track
Fresh lessons sit outside the ladder; next on Software architecture & design: **Documenting architecture I — the C4 model** (rung 9 of 20, Intermediate).
