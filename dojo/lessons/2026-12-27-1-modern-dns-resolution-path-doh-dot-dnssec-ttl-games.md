---
id: 2026-12-27-1
date: 2026-12-27
day: 66
slot: core
track: networking
domain: networking
rung: networking-08
level: I
title: 'Modern DNS: resolution path, DoH/DoT, DNSSEC, TTL games'
est_min: 25
files_to: 10-networking
status: sent
sent_at: 2026-12-27T06:53:52Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: DNS over TLS vs. DNS over HTTPS (Cloudflare Learning Center)
  url: https://www.cloudflare.com/learning/dns/dns-over-tls/
- title: How does DNSSEC work? (Cloudflare Learning Center)
  url: https://www.cloudflare.com/learning/dns/dnssec/how-dnssec-works/
- title: Julia Evans' blog
  url: https://jvns.ca/
---
# Modern DNS: resolution path, DoH/DoT, DNSSEC, TTL games

> Networking, modern · Intermediate · ~25 min · rung 8 of 16 · needs: UDP and when to choose it (networking-04); TLS 1.3 handshake and certificates in practice (networking-05)

## Why this matters
DNS is the first round trip of nearly every request your services make, and it is the one hop you do not control end to end: four independent caches sit between your JVM and the zone file, each with its own clock.
That is why a failover you executed correctly still sends traffic to the dead IP for minutes, why a colleague sees the new address and you do not, and why "it works on my machine" is so often a cache with a different remaining TTL.
Rungs 4 and 5 gave you UDP and TLS; this rung spends them on the protocol that decides where every connection goes before TCP or TLS gets a chance.

## The idea

### One name, four caches, three delegations

When a Scala service resolves `api.example.com`, the answer may come from any of four places and only the last is authoritative. First the **JVM's own address cache** (`java.net.InetAddress` keeps a process-local map). On a miss the JVM asks the **OS stub resolver** — `getaddrinfo`, configured by `/etc/resolv.conf` — which is no resolver at all but a thin client forwarding the question to a **recursive resolver** (`1.1.1.1`, or whatever your DHCP lease handed you). That resolver does the work of RFC 1034 §4.3.2: it starts at a **root server**, which does not know `api.example.com` and returns a *referral*, the NS records for `.com`; a `.com` server refers it to `example.com`'s nameservers; only that last server returns the A record. Three questions, two referrals, one answer — each record carrying the TTL field of RFC 1035 §4.1.3.

```mermaid
flowchart TD
  APP["Scala service resolves api.example.com"] --> JVM
  JVM["JVM address cache - networkaddress.cache.ttl, 30s by default"] -->|"miss"| STUB
  STUB["OS stub resolver - getaddrinfo, /etc/resolv.conf"] -->|"UDP or TCP 53, or DoT 853, or DoH 443"| RR
  RR["recursive resolver 1.1.1.1 - one cache entry per record"] -->|"hit: A 203.0.113.10, ttl left 263s"| STUB
  RR -->|"miss: who serves .com?"| ROOT
  ROOT["root servers - referral: NS for com, ttl 518400s"] --> TLD
  TLD["com servers - referral: NS for example.com, ttl 172800s"] --> AUTH
  AUTH["example.com authoritative - A api.example.com 203.0.113.10, ttl 300s"] --> RR
```

*Figure 1: the resolution path for one name, with the TTL carried by each cached answer. The three transports on the stub-to-resolver hop are interchangeable; everything below it is the same work either way. Source: RFC 1034 §4.3.2 and RFC 1035 §4.1.3, drawn for this lesson.*

Every arrow back up that picture is cached, with the TTL the answering server chose — days for the `.com` referral, whatever you set for your A record. Which is why *propagation* is the wrong word: nothing is pushed anywhere.

> "So a DNS update doesn't fully take effect until all cached versions of that record have expired."
>
> — Julia Evans, *DNS "propagation" is actually caches expiring*, 6 December 2021, https://jvns.ca/blog/2021/12/06/dns-doesn-t-propagate/

A cache entry is three fields and one rule — the whole mechanism in eleven lines of Scala:

```scala
final class Resolver(val ttl: Int):
  private var value = "203.0.113.10"
  private var expiresAt = Int.MinValue
  var upstream = 0
  def remaining(now: Int): Int = math.max(0, expiresAt - now)
  def query(now: Int, authoritative: String): String =
    if now >= expiresAt then
      upstream += 1
      value = authoritative
      expiresAt = now + ttl
    value
```

```text
  t=   0s  ttl left before=   0s  MISS -> authoritative  ttl left after= 300s
  t=   1s  ttl left before= 299s  HIT  -> from cache     ttl left after= 299s
  t=  37s  ttl left before= 263s  HIT  -> from cache     ttl left after= 263s
  t= 299s  ttl left before=   1s  HIT  -> from cache     ttl left after=   1s
  t= 300s  ttl left before=   0s  MISS -> authoritative  ttl left after= 300s
```

The TTL a resolver reports counts *down*: it is the remaining life of that one copy, not the record's configured value. Two `dig` runs seconds apart against the same resolver show 300 then 263; a different resolver shows 300 again because it fetched at a different instant. Two caches, two clocks.

### What a TTL actually buys and costs

Long TTLs mean fewer upstream queries, fewer cold-cache round trips in front of user requests, and survival if your authoritative servers go down. Short TTLs mean a change — failover, migration, weighted shift — takes effect sooner. The lab measures both sides: the cost is bounded (3600/TTL queries an hour per resolver), the freshness linear (mean staleness ≈ TTL/2, worst case a full TTL). Hence the operational shape: a comfortable TTL (300–3600 s) day to day, dropped to 30–60 s at least one old-TTL-length *before* a planned move. Lowering it at cutover does nothing — resolvers still hold the old record, with the old TTL, until it expires.

Failures are cached too. A resolver that gets NXDOMAIN caches *the absence* of the name, for the minimum of the zone's SOA TTL and its MINIMUM field (RFC 2308 §5) — not for the TTL of the record you just created. A name someone looked up before you created it therefore stays missing for a number most teams have never read: a typical SOA MINIMUM of 3600 means an hour.

### DoT and DoH: a private hop, not a trustworthy answer

Classic DNS is plaintext UDP on port 53, readable and rewritable by every device between your laptop and the resolver. Two standards encrypt that hop. **DoT** (RFC 7858) wraps the ordinary DNS wire format in TLS on its own port, 853 (RFC 7858 §3.1). **DoH** (RFC 8484) puts the same DNS message in an HTTP request to a `/dns-query` endpoint (RFC 8484 §4.1) on 443, alongside all other web traffic.

> "DoT only uses port 853, while DoH uses port 443, which is the port that all other HTTPS traffic uses as well."
>
> — Cloudflare, *DNS over TLS vs. DNS over HTTPS | Secure DNS*, https://www.cloudflare.com/learning/dns/dns-over-tls/

That is the operational distinction: DoT is identifiable, so a corporate network can block or manage it; DoH is indistinguishable from any other HTTPS flow — the point for a browser on hostile Wi-Fi, the problem for a network team that wants its own split-horizon DNS used. Both stop at the resolver, which still sees every name you look up and still reaches the authoritative servers over plaintext 53. And TLS says nothing about whether the answer is true: encrypting a liar's phone line does not make him honest.

### DNSSEC: signatures on the data, not on the pipe

DNSSEC (RFC 4033–4035) solves the other half: origin authentication and integrity of DNS *data*, with no confidentiality at all. Each zone signs its record sets; the signature travels as an **RRSIG** record, the public key as a **DNSKEY**. What makes this a chain rather than a pile of self-signed claims lives in the parent zone:

> "Every time a resolver is referred to a child zone, the parent zone also provides a DS record."
>
> — Cloudflare, *How DNSSEC Works*, https://www.cloudflare.com/learning/dns/dnssec/how-dnssec-works/

The **DS** (Delegation Signer) record is a hash of the child's key-signing key, published and signed by the parent. The resolver walks down: it trusts the root's key because that key ships with it as a trust anchor, the root's DS for `com` because the root signed it, `com`'s DNSKEY because it matches that DS, and so on to the RRSIG over the A record you asked for.

```mermaid
flowchart TD
  TA["trust anchor: root KSK, shipped with the resolver"] --> RDS
  RDS["root zone: DS for com, signed by the root"] -->|"hash must match"| CK
  CK["com zone: DNSKEY set, KSK and ZSK"] --> CDS
  CDS["com zone: DS for example.com, signed by com"] -->|"hash must match"| EK
  EK["example.com zone: DNSKEY set, KSK and ZSK"] --> SIG
  SIG["RRSIG over A api.example.com, made with the ZSK"] -->|"verifies"| OK
  OK["answer returned with the AD flag set"]
  SIG -.->|"any link missing, expired or mismatched"| BAD["SERVFAIL - the client gets no answer at all"]
```

*Figure 2: the DNSSEC chain of trust for one A record, and the single failure mode a client sees. Adapted from Cloudflare, How DNSSEC Works, https://www.cloudflare.com/learning/dns/dnssec/how-dnssec-works/.*

Success is invisible: a validated answer differs from an unvalidated one only by the AD (Authenticated Data) flag in the header. Failure is uninformative — a resolver that cannot verify the signatures treats the data as Bogus and returns SERVFAIL (RFC 4035 §5.5), which your client reports as "unknown host". An expired RRSIG (signatures carry absolute dates, so a zone that stops re-signing goes dark) looks exactly like a dead nameserver. The discriminator is `+cd`, checking disabled: if `dig +cd name` answers and `dig name` SERVFAILs, the problem is validation, not reachability.

### The cache the JVM keeps for itself

The layer closest to your code is the least visible. The JVM caches resolved addresses in-process under a policy that is *not* the record's TTL. From `$JAVA_HOME/conf/security/java.security` on JDK 21:

```text
# any negative value: caching forever
# any positive value: the number of seconds to cache an address for
# zero: do not cache
#
# default value is forever (FOREVER). For security reasons, this
# caching is made forever when a security manager is set. When a security
# manager is not set, the default behavior in this implementation
# is to cache for 30 seconds.
#
#networkaddress.cache.ttl=-1
```

So a modern server JVM holds a successful lookup for 30 seconds regardless of a 5-second record TTL, and anything that sets this property to a negative value holds it until the process restarts. (The same file sets `networkaddress.cache.negative.ttl=10`: failures are remembered for 10 seconds, which is why a service started during a DNS blip stays broken briefly after DNS recovers.) The effect stacks on the resolver's TTL — Step 4 of the lab, on a 60-second record:

```scala
for j <- Vector(0, 30, 60, -1) do
  val s = staleness(60, j, 60, 12)
  val label = if j < 0 then "-1 (forever)" else j.toString
  val mean = if s.mean < 0 then "never" else f"${s.mean}%.1f"
  val worst = if s.worst < 0 then "never" else s.worst.toString
  println(f"  $label%24s   $mean%16s   $worst%17s   ${s.never}%19d")
```

```text
  networkaddress.cache.ttl   meanStaleness(s)   worstStaleness(s)   stillStaleAtHorizon
                         0               33.0                  70                     0
                        30               42.0                  96                     0
                        60               58.0                 118                     0
              -1 (forever)              never               never                   720
```

A 60-second JVM cache on a 60-second record nearly doubles worst-case staleness, 70 s to 118 s; "forever" means the service never follows the failover until someone restarts it. Set `networkaddress.cache.ttl` explicitly in any JVM service that depends on DNS failover rather than inheriting whatever the platform gives you.

## Lab
**The question:** for one A record behind one recursive resolver, what does each choice of TTL cost you in upstream queries per hour, and what does it buy you in how fast a failover reaches 600 long-running services?

Nothing here touches the network: it is a simulator, so the numbers are exact and repeatable rather than whatever your ISP's resolver happened to do. Copy the program into `Lab.scala` and run `scala Lab.scala` (Scala 3.3, standard library only), or run `python3 dojo/engine/run_lab.py 2026-12-27-1` from the repo root. About five minutes, including Step 5 on your own machine.

The model: one recursive resolver holding a single cache entry for `api.example.com`; 600 services, each looking that name up every 8–16 seconds on its own stagger (so nothing lines up artificially); an authoritative server whose answer flips from `203.0.113.10` to `198.51.100.7` at the failover instant.

### Step 1 — one cache entry, watched second by second
Query the same resolver at t = 0, 1, 5, 37, 299, 300, 301 and 600 with a 300-second TTL, printing the remaining TTL before and after each query and whether it cost an upstream query. This is `dig` twice in a row, without the network.

### Step 2 — one hour of load, six TTLs
600 services for 3600 simulated seconds, for TTL ∈ {30, 60, 300, 900, 3600, 86400}. Per row: client lookups, queries forwarded upstream, answers served from cache, cache share.

### Step 3 — failover
Flip the authoritative answer and measure, per service, how many seconds it keeps handing out the old IP. Because the answer depends on *when* in the TTL period the failover lands, each TTL is run at 12 failover instants spread across one whole TTL period, over 60 services: 720 measurements per row.

### Step 4 — the JVM's own cache on top
The same failover on a 60-second record, with `networkaddress.cache.ttl` set to 0, 30, 60 and −1 (forever).

### Step 5 — the same questions against the real internet (run locally)
`dig`, on your Mac, against a resolver that is actually recursing.

```scala
// file: Lab.scala

// ---------- 1. a recursive resolver holding one cache entry for api.example.com ----------
final class Resolver(val ttl: Int):
  private var value = "203.0.113.10"
  private var expiresAt = Int.MinValue
  var upstream = 0        // queries forwarded to the authoritative server
  var served = 0          // answers handed back to clients
  var fromCache = 0       // of those, the ones that cost no upstream query
  def remaining(now: Int): Int = math.max(0, expiresAt - now)
  def query(now: Int, authoritative: String): String =
    served += 1
    if now >= expiresAt then
      upstream += 1
      value = authoritative
      expiresAt = now + ttl
    else fromCache += 1
    value

// ---------- 2. a fleet of long-running JVM services behind that one resolver ----------
/** Service i looks up api.example.com every period(i) seconds, starting at phase(i). */
def period(i: Int): Int = 8 + (i * 7) % 9          // 8..16 s, staggered, no lockstep
def phase(i: Int): Int = (i * 13) % period(i)
def due(i: Int, t: Int): Boolean = t >= phase(i) && (t - phase(i)) % period(i) == 0

final case class Load(recordTtl: Int, lookups: Int, upstream: Int, jvmHits: Int):
  def cacheSharePct: Double = 100.0 * (lookups - upstream) / lookups

def hourOfLoad(recordTtl: Int, jvmTtl: Int, clients: Int): Load =
  val r = Resolver(recordTtl)
  val jvmExp = Array.fill(clients)(Int.MinValue)
  var jvmHits = 0
  var lookups = 0
  for t <- 0 until 3600; i <- 0 until clients if due(i, t) do
    lookups += 1
    if jvmExp(i) > t then jvmHits += 1
    else
      r.query(t, "203.0.113.10")
      jvmExp(i) = if jvmTtl < 0 then Int.MaxValue else t + jvmTtl
  Load(recordTtl, lookups, r.upstream, jvmHits)

// ---------- 3. failover: how long each service keeps using the old IP ----------
val OldIp = "203.0.113.10"
val NewIp = "198.51.100.7"

/** Per-service staleness in seconds for a failover `offset` seconds after warm-up. */
def stalenessAt(recordTtl: Int, jvmTtl: Int, clients: Int, offset: Int): Vector[Int] =
  val r = Resolver(recordTtl)
  val jvmValue = Array.fill(clients)("")
  val jvmExp = Array.fill(clients)(Int.MinValue)
  val firstNew = Array.fill(clients)(-1)
  val failoverAt = 3600 + offset
  val jvmEff = if jvmTtl < 0 then recordTtl else jvmTtl
  val horizon = failoverAt + recordTtl + jvmEff + 20
  for t <- 0 to horizon do
    val authoritative = if t >= failoverAt then NewIp else OldIp
    for i <- 0 until clients if due(i, t) do
      val v =
        if jvmExp(i) > t then jvmValue(i)
        else
          val got = r.query(t, authoritative)
          jvmValue(i) = got
          jvmExp(i) = if jvmTtl < 0 then Int.MaxValue else t + jvmTtl
          got
      if t >= failoverAt && firstNew(i) < 0 && v == NewIp then firstNew(i) = t
  firstNew.toVector.map(f => if f < 0 then -1 else f - failoverAt)

final case class Stale(recordTtl: Int, mean: Double, worst: Int, never: Int, instants: Int)

/** Averaged over `n` failover instants spread evenly across one whole TTL period. */
def staleness(recordTtl: Int, jvmTtl: Int, clients: Int, n: Int): Stale =
  val step = math.max(1, recordTtl / n)
  val all = (0 until n).toVector.flatMap(k => stalenessAt(recordTtl, jvmTtl, clients, k * step))
  val seen = all.filter(_ >= 0)
  Stale(recordTtl, if seen.isEmpty then -1 else seen.sum.toDouble / seen.size,
        if seen.isEmpty then -1 else seen.max, all.count(_ < 0), n)

@main def lab(): Unit =
  val clients = 600
  val ttls = Vector(30, 60, 300, 900, 3600, 86400)

  println("=== Step 1 - one cache entry, watched second by second (record TTL 300) ===")
  val r = Resolver(300)
  for t <- Vector(0, 1, 5, 37, 299, 300, 301, 600) do
    val before = r.remaining(t)
    val up = r.upstream
    r.query(t, OldIp)
    val how = if r.upstream > up then "MISS -> authoritative" else "HIT  -> from cache   "
    println(f"  t=$t%4ds  ttl left before=$before%4ds  $how  ttl left after=${r.remaining(t)}%4ds")
  println(f"  8 client queries cost ${r.upstream} upstream queries")

  println()
  println(s"=== Step 2 - $clients services, one lookup each every 8-16s, for one hour ===")
  val loads = ttls.map(t => hourOfLoad(t, 0, clients))
  println("  recordTtl   clientLookups/h   upstreamQ/h   servedFromCache/h   cacheShare%")
  for l <- loads do
    val cached = l.lookups - l.upstream
    println(f"  ${l.recordTtl}%9d   ${l.lookups}%15d   ${l.upstream}%11d   $cached%17d   ${l.cacheSharePct}%10.3f")

  println()
  println("=== Step 3 - failover: seconds a service keeps using the old IP (JVM cache off) ===")
  val tr = stalenessAt(300, 0, 16, 150)
  println("  trace: recordTtl=300, failover 150s into the TTL period, first 16 services")
  println("    per-service staleness (s): " + tr.mkString(" "))
  val stales = ttls.map(t => staleness(t, 0, 60, 12))
  println("  recordTtl   failoverInstants   meanStaleness(s)   worstStaleness(s)")
  for s <- stales do
    println(f"  ${s.recordTtl}%9d   ${s.instants}%16d   ${s.mean}%16.1f   ${s.worst}%17d")

  println()
  println("=== Step 4 - the JVM's own address cache on top (record TTL 60) ===")
  println("  networkaddress.cache.ttl   meanStaleness(s)   worstStaleness(s)   stillStaleAtHorizon")
  for j <- Vector(0, 30, 60, -1) do
    val s = staleness(60, j, 60, 12)
    val label = if j < 0 then "-1 (forever)" else j.toString
    val mean = if s.mean < 0 then "never" else f"${s.mean}%.1f"
    val worst = if s.worst < 0 then "never" else s.worst.toString
    println(f"  $label%24s   $mean%16s   $worst%17s   ${s.never}%19d")
```

```text
=== Step 1 - one cache entry, watched second by second (record TTL 300) ===
  t=   0s  ttl left before=   0s  MISS -> authoritative  ttl left after= 300s
  t=   1s  ttl left before= 299s  HIT  -> from cache     ttl left after= 299s
  t=   5s  ttl left before= 295s  HIT  -> from cache     ttl left after= 295s
  t=  37s  ttl left before= 263s  HIT  -> from cache     ttl left after= 263s
  t= 299s  ttl left before=   1s  HIT  -> from cache     ttl left after=   1s
  t= 300s  ttl left before=   0s  MISS -> authoritative  ttl left after= 300s
  t= 301s  ttl left before= 299s  HIT  -> from cache     ttl left after= 299s
  t= 600s  ttl left before=   0s  MISS -> authoritative  ttl left after= 300s
  8 client queries cost 3 upstream queries

=== Step 2 - 600 services, one lookup each every 8-16s, for one hour ===
  recordTtl   clientLookups/h   upstreamQ/h   servedFromCache/h   cacheShare%
         30            189123           120              189003       99.937
         60            189123            60              189063       99.968
        300            189123            12              189111       99.994
        900            189123             4              189119       99.998
       3600            189123             1              189122       99.999
      86400            189123             1              189122       99.999

=== Step 3 - failover: seconds a service keeps using the old IP (JVM cache off) ===
  trace: recordTtl=300, failover 150s into the TTL period, first 16 services
    per-service staleness (s): 154 163 163 161 154 155 164 157 154 159 160 163 157 154 160 155
  recordTtl   failoverInstants   meanStaleness(s)   worstStaleness(s)
         30                 12               22.3                  41
         60                 12               33.0                  70
        300                 12              142.5                 290
        900                 12              418.9                 838
       3600                 12             1655.4                3315
      86400                 12            43206.7               82815

=== Step 4 - the JVM's own address cache on top (record TTL 60) ===
  networkaddress.cache.ttl   meanStaleness(s)   worstStaleness(s)   stillStaleAtHorizon
                         0               33.0                  70                     0
                        30               42.0                  96                     0
                        60               58.0                 118                     0
              -1 (forever)              never               never                   720
```

### Reading the output

**Step 1 — the TTL is a countdown on one copy.** `ttl left before` is what a `dig` at that second would print; `MISS` means the entry had expired and the resolver had to go upstream. Eight client queries cost three upstream queries, at t = 0, 300 and 600 — exactly one per TTL period, no matter how many clients ask in between. Lower `ttl left` is not better or worse; it is just how much of that copy's life is left.

**Verdict:** the number in a `dig` answer is the remaining life of one cache entry, which is why two machines querying different resolvers report different TTLs for the same record and neither is wrong.

**Step 2 — load.** `clientLookups/h` is the demand (constant, 189,123 lookups an hour from 600 services), `upstreamQ/h` is what the authoritative server actually sees, `cacheShare%` is the fraction of demand the cache absorbed. For the authoritative server, lower `upstreamQ/h` is better; for freshness, higher is better.

| recordTtl (s) | clientLookups/h | upstreamQ/h | servedFromCache/h | cacheShare % |
|---:|---:|---:|---:|---:|
| 30 | 189,123 | 120 | 189,003 | 99.937 |
| 60 | 189,123 | 60 | 189,063 | 99.968 |
| 300 | 189,123 | 12 | 189,111 | 99.994 |
| 900 | 189,123 | 4 | 189,119 | 99.998 |
| 3600 | 189,123 | 1 | 189,122 | 99.999 |
| 86400 | 189,123 | 1 | 189,122 | 99.999 |

The arithmetic for the first row: one hour is 3600 s, the entry lives 30 s, so the resolver refetches 3600 / 30 = 120 times, and 189,123 − 120 = 189,003 lookups are served from cache, i.e. 189,003 / 189,123 = 0.99937 = 99.937%. The last two rows are both 1 because a single entry fetched at t = 0 outlives the measured hour either way.

![Upstream queries per hour against record TTL, log-log](assets/2026-12-27-1-chart-1.png)

*Figure 3: the demand on the resolver is flat; the load on the authoritative server is 3600/TTL per hour. Dropping from TTL 3600 to TTL 30 multiplies authoritative queries by 120 and still only moves cache share from 99.999% to 99.937%. Source: Step 2 of this lab.*

**Verdict:** past about 300 seconds, extra TTL buys almost nothing — the cache share is already 99.99% — while below 60 seconds the upstream query rate rises linearly and the cache stops protecting your nameservers during a traffic spike. The *cost* side of a short TTL is real but bounded; it is the freshness side that should decide the number.

**Step 3 — failover.** `meanStaleness` is how long an average service keeps using the dead IP, averaged over 720 measurements (12 failover instants × 60 services); `worstStaleness` is the unluckiest of those 720. Lower is better, and both scale with the TTL.

| recordTtl (s) | failover instants | meanStaleness (s) | worstStaleness (s) |
|---:|---:|---:|---:|
| 30 | 12 | 22.3 | 41 |
| 60 | 12 | 33.0 | 70 |
| 300 | 12 | 142.5 | 290 |
| 900 | 12 | 418.9 | 838 |
| 3600 | 12 | 1655.4 | 3315 |
| 86400 | 12 | 43206.7 | 82815 |

Trace one case with digits. The per-service trace line for TTL 300 with the failover landing 150 s into the period reads `154 163 163 161 154 155 164 157 …`: the resolver's entry was fetched at t = 3450 and expires at 3750, the failover hit at 3600, so the resolver cannot possibly see the new IP for 3750 − 3600 = 150 s; each service then waits a further 4–14 s for its own next lookup, giving 154–164. Averaged over the whole period, the first term is uniform on [0, 300] with mean 150 and the second adds the mean half-period of the 8–16 s stagger, which lands the row at 142.5 s.

![Mean and worst-case staleness against record TTL, log-log](assets/2026-12-27-1-chart-2.png)

*Figure 4: staleness is TTL/2 on average and a full TTL at worst, plus the client's own polling interval. A 24-hour TTL means a mean of 43,206.7 s — twelve hours on the dead IP. Source: Step 3 of this lab.*

**Verdict:** DNS failover time is not a property of your automation, it is TTL/2 on average and TTL at worst, decided *before* the incident by the number sitting in the zone. If the recovery objective is a minute, the TTL has to have been 30–60 s since well before the outage — and no change made during the incident can shorten the entries already cached.

**Step 4 — the JVM layer.** `stillStaleAtHorizon` counts measurements where the service never saw the new IP at all within the simulated window. Lower is better everywhere.

| networkaddress.cache.ttl | meanStaleness (s) | worstStaleness (s) | stillStaleAtHorizon |
|---:|---:|---:|---:|
| 0 | 33.0 | 70 | 0 |
| 30 | 42.0 | 96 | 0 |
| 60 | 58.0 | 118 | 0 |
| −1 (forever) | never | never | 720 |

With a 60-second record and the JVM cache off, worst case is 70 s. Setting the JVM cache to the same 60 s gives 118 s — 60 s of record TTL plus up to 60 s of in-process cache that started at an unrelated instant, minus the overlap. All 720 measurements at `-1` never converge.

**Verdict:** the record TTL is an upper bound on the *resolver's* staleness only. Effective staleness is roughly record TTL + JVM cache TTL, and with the legacy "forever" setting it is unbounded — which is exactly the failure where one long-running Akka service keeps hammering a decommissioned IP while a freshly restarted pod of the same service works fine.

### Step 5 — the same questions against the real internet (run locally)
These need working DNS, so run them on your Mac (`brew install bind` gives you `dig`). Each block below is the *shape* of the answer, not a captured transcript.

```bash
# 1. walk the delegation chain yourself: root -> .com -> wikipedia.org
dig +trace www.wikipedia.org
```

Expected output — run locally: four groups. The first is the root hints answering with 13 NS records for `.`; the second is a root server returning the NS set for `org` (a referral, not an answer); the third is an `org` server returning the NS set for `wikipedia.org`; the last is a Wikimedia nameserver returning the A record with its TTL. Count the round trips: that is what your resolver did once, and then cached.

```bash
# 2. watch a cache entry count down inside one resolver
dig +noall +answer www.wikipedia.org @1.1.1.1 ; sleep 20
dig +noall +answer www.wikipedia.org @1.1.1.1
```

Expected output — run locally: two answer lines for the same record, the second with a TTL about 20 lower than the first (unless it expired in between and reset to the full value). Repeat against `@8.8.8.8` and you will get a different number from the same zone — two caches, two clocks, no propagation.

```bash
# 3. DNSSEC: a signed answer, a broken chain, and the override
dig +dnssec cloudflare.com @1.1.1.1 | grep -E 'flags|RRSIG'
dig dnssec-failed.org @1.1.1.1
dig +cd dnssec-failed.org @1.1.1.1
```

Expected output — run locally: the first shows `flags: qr rd ra ad` — the `ad` bit is the resolver telling you it validated — plus one or more RRSIG records alongside the A records. The second returns `status: SERVFAIL` and no answer section: the chain is deliberately broken on that test domain, and a validating resolver refuses rather than guesses. The third, with checking disabled, returns the A record normally — proof that the record exists and the failure was validation, not reachability.

```bash
# 4. DoH by hand: a DNS query as an ordinary HTTPS request
curl -s -H 'accept: application/dns-json' \
  'https://cloudflare-dns.com/dns-query?name=example.com&type=AAAA'
```

Expected output — run locally: a JSON object with `"Status":0`, an `"AD"` field, and an `Answer` array whose entries carry `name`, `type`, `TTL` and `data`. Note what is on the wire: TLS to port 443, indistinguishable from any other HTTPS request — and note what you had to trust: Cloudflare's answer, because nothing in that response is signed by `example.com` unless you check the `AD` flag that Cloudflare set for you.

### Cause to consequence

1. **Cause.** Every hop on the resolution path caches each answer for the TTL the answering server chose, and nothing can invalidate a cache entry from outside.
2. **Mechanism.** A change at the authoritative server is therefore invisible to a resolver until its copy expires; Step 3 measures that as a mean of TTL/2 and a worst case of a full TTL, and Step 4 shows the JVM's own 30-second default stacking on top.
3. **Consequence.** The time to recover from a DNS-based failover is fixed by a number you set days earlier, not by how fast you react; and the price of making that number small is a linear rise in authoritative queries (3600/TTL per hour per resolver, Step 2) that buys almost no extra cache misses in practice.
4. **In practice.** Keep day-to-day TTLs at 300–3600 s; lower them to 30–60 s at least one full old-TTL before any planned move, and leave them low until after it. Set `networkaddress.cache.ttl` explicitly in every long-running JVM service — 30 s or less if it must follow failovers — and check the zone's SOA MINIMUM before you trust an NXDOMAIN you are trying to fix. For failover you actually control, do not use DNS at all: use a load balancer or anycast address whose IP never changes, and keep DNS for finding it.

## Self-check
1. You drop the TTL on `api.example.com` from 3600 to 60 and immediately point the record at the standby IP. Your monitoring still shows traffic on the old IP 40 minutes later. What happened, and what should you have done? <details><summary>Answer</summary>Resolvers that fetched the record before your change hold a copy with the <em>old</em> 3600-second TTL, and nothing you do afterwards can shorten it — the new TTL only applies to copies fetched after expiry. Worst case you wait a full hour (Step 3: worst-case staleness is one full TTL). The fix is ordering: lower the TTL to 60 first, wait at least one old TTL (3600 s) so every cached copy has been replaced by a short-TTL copy, and only then change the address. Any long-running JVM client adds its own <code>networkaddress.cache.ttl</code> on top of that.</details>
2. Your laptop is on DoH to a public resolver. An attacker controls the café Wi-Fi. Which of these can they still do: read which hostnames you look up, return a wrong IP for your bank, or block your DNS entirely? <details><summary>Answer</summary>They cannot read the names (the query is inside TLS to port 443) and they cannot forge an answer into that TLS session. They can block or degrade traffic, though DoH is hard to block selectively because it is indistinguishable from other HTTPS on 443 — "DoT only uses port 853, while DoH uses port 443, which is the port that all other HTTPS traffic uses as well" (Cloudflare). What DoH does <em>not</em> do is make the answer trustworthy: the resolver itself still sees every name and still could lie, and the resolver-to-authoritative hops are usually plaintext port 53. Authenticating the data is DNSSEC's job, not the transport's.</details>
3. A service reports "unknown host" for a domain that resolves fine from your phone. `dig name @1.1.1.1` returns SERVFAIL, `dig +cd name @1.1.1.1` returns an A record. What is broken, and which record would you look at first? <details><summary>Answer</summary>DNSSEC validation. `+cd` is "checking disabled": it tells the resolver to skip validation, so the fact that it returns an answer proves the data exists and the nameservers are reachable — the resolver was refusing it, not failing to reach it (RFC 4035 §5.5: data that fails validation is Bogus and the resolver returns SERVFAIL). Look first at the RRSIG records on the answer — expired signatures are the most common cause, because they carry absolute dates and a zone that stops re-signing goes dark — and then at the DS record in the parent zone, which is what breaks after a key rollover that was not published upstream.</details>

## Sources
- [DNS over TLS vs. DNS over HTTPS (Cloudflare Learning Center)](https://www.cloudflare.com/learning/dns/dns-over-tls/) — the quoted sentence distinguishing DoT (port 853) from DoH (port 443), and the framing of what encrypted transport does and does not cover; accessed 2026-12-27.
- [How does DNSSEC work? (Cloudflare Learning Center)](https://www.cloudflare.com/learning/dns/dnssec/how-dnssec-works/) — the quoted sentence on the parent zone supplying a DS record with every referral, and the KSK/ZSK/RRSIG roles behind Figure 2; accessed 2026-12-27.
- [Julia Evans' blog](https://jvns.ca/) — the DNS section; specifically the post ["DNS 'propagation' is actually caches expiring" (6 December 2021)](https://jvns.ca/blog/2021/12/06/dns-doesn-t-propagate/), quoted on why an update takes effect only once cached copies expire, and ["How to use dig" (2021)](https://jvns.ca/blog/2021/12/04/how-to-use-dig/) for the `dig` invocations in Step 5; accessed 2026-12-27.
- [RFC 1034 — Domain names: concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034.html) — §4.3.2, the resolver algorithm that walks root → TLD → authoritative via referrals; accessed 2026-12-27.
- [RFC 1035 — Domain names: implementation and specification](https://www.rfc-editor.org/rfc/rfc1035.html) — §4.1.3, the resource record format that carries the TTL field; accessed 2026-12-27.
- [RFC 2308 — Negative caching of DNS queries (DNS NCACHE)](https://www.rfc-editor.org/rfc/rfc2308.html) — §5, negative answers cached for the minimum of the SOA TTL and SOA MINIMUM; accessed 2026-12-27.
- [RFC 7858 — Specification for DNS over Transport Layer Security (TLS)](https://www.rfc-editor.org/rfc/rfc7858.html) — §3.1, DoT session initiation on port 853; accessed 2026-12-27.
- [RFC 8484 — DNS Queries over HTTPS (DoH)](https://www.rfc-editor.org/rfc/rfc8484.html) — §4.1, the DNS message carried in an HTTPS request to a `/dns-query` endpoint; accessed 2026-12-27.
- [RFC 4035 — Protocol modifications for the DNS security extensions](https://www.rfc-editor.org/rfc/rfc4035.html) — §5.5, data that fails validation is Bogus and the resolver answers SERVFAIL; with RFC 4033 (definitions) and RFC 4034 (DS, DNSKEY, RRSIG records) behind Figure 2; accessed 2026-12-27.
- `$JAVA_HOME/conf/security/java.security`, OpenJDK 21 (local file, quoted verbatim) — the documented default for `networkaddress.cache.ttl` (forever with a security manager, 30 s without) and `networkaddress.cache.negative.ttl=10`; read 2026-12-27.

**Related in your knowledge base:** `10-networking/Networking-DNS-DHCP.md` — the earlier note on DNS and DHCP basics; this lesson stands on its own and supersedes it on TTLs, DoT/DoH and DNSSEC.

## Next on this track
Next on Networking, modern: **Load balancing L4 vs L7, health checks, connection draining** (rung 9 of 16, Intermediate).
