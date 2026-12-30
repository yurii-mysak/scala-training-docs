---
id: 2026-12-30-2
date: 2026-12-30
day: 69
slot: fresh
track: fresh
domain: networking
rung: null
level: I
title: 'When the RPKI trust anchor broke: watching BGP fail open'
est_min: 25
files_to: 10-networking
status: sent
sent_at: 2026-12-30T07:01:05Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources: []
---
# When the RPKI trust anchor broke: watching BGP fail open

> Fresh · Networking, modern · Intermediate · ~25 min · from today's feeds

## Why this matters
On 18 November 2026 the RIPE NCC published a renewed RPKI trust anchor certificate before its own validity period had started, and for a quarter of an hour the root of the European routing-security hierarchy failed to validate — so every ROA under it vanished from the validators that feed real routers. Bryton Herdes (Cloudflare) and Ties de Kock (RIPE NCC) measured what BGP actually did, on the Cloudflare Blog of 18 December 2026 and on RIPE Labs the day before, and the answer is the cleanest fail-open/fail-closed case study you will read this year: thousands of routes that were being rejected became acceptable, while almost nothing was lost.
You have never done BGP here, so this lesson builds it from zero — but the shape is one you already own from DNSSEC: a chain of trust whose root breaks, plus a cache that decides whether the break is survivable.

## Primer
**BGP** (Border Gateway Protocol) is how the ~80,000 independent networks of the Internet tell each other which IP address blocks they can reach. Each such network is an **Autonomous System (AS)** with a number — AS13335 is Cloudflare, AS3333 is the RIPE NCC. An AS *announces* a prefix (`203.0.113.0/24`) to its neighbours; the neighbour records the path of AS numbers the announcement travelled and may pass it on. The AS at the far end of that path, the one that put the prefix into BGP in the first place, is the **route origin**. Nothing in classic BGP checks that the origin is entitled to the prefix: announce someone else's address space and traffic comes to you. That is a route hijack.

**RPKI** (Resource Public Key Infrastructure) is a PKI laid over IP address space instead of over domain names. Each Regional Internet Registry — RIPE NCC, ARIN, APNIC, LACNIC, AFRINIC — runs a **trust anchor (TA)**: a self-signed CA certificate carrying all the address space that registry holds. Underneath it, member CA certificates carry delegated slices, exactly the way a DNSSEC DS record delegates from parent zone to child.

A **ROA** (Route Origin Authorisation) is the leaf object: a signed statement that prefix *P*, at prefix lengths up to *maxLength*, may be originated by AS *N*. A **relying party (RP)**, also called a validator — Routinator, rpki-client, Fort — downloads the whole tree, checks every signature up to a TA whose key hash it already trusts, and emits a flat table of **VRPs** (Validated ROA Payloads: prefix, maxLength, ASN) which it feeds to routers over the RTR protocol.

**Route Origin Validation (ROV)** is what the router then does with each announcement. RFC 6811 §2 gives three outcomes: **NotFound** — "No VRP Covers the Route Prefix"; **Valid** — "At least one VRP Matches the Route Prefix"; **Invalid** — "At least one VRP Covers the Route Prefix, but no VRP Matches it". The state is an input to local policy, not a verdict: the router operator decides what to do with each.

## The idea

RPKI's chain is short and the TA sits at the very top of it, so a TA that does not validate is not a degraded signal — it is the deletion of a registry's entire ROA set.

```mermaid
flowchart TD
  TAL["TAL file shipped with the validator: a URL plus the TA public key hash"]
  TA["RIPE NCC trust anchor certificate, self-signed, covers all RIPE address space"]
  CA["Member CA certificates: one delegated slice of address space each"]
  ROA["ROAs: signed 'prefix, maxLength, origin ASN' statements"]
  RP["Relying party: fetch everything, verify every signature up to the TA"]
  VRP["VRP table: prefix, maxLength, ASN — flat, unsigned, cacheable"]
  RTR["RTR session to the router, RFC 8210"]
  BGP["Per-announcement ROV state, then local policy"]
  TAL --> TA --> CA --> ROA --> RP --> VRP --> RTR --> BGP
```
*Figure 1: the RPKI chain of trust and how it reaches a router. Adapted from Herdes and de Kock, "Observing BGP during an RPKI outage", 18 December 2026, https://blog.cloudflare.com/bgp-during-rpki-outage/*

### What went wrong on 18 November

The renewed RIPE NCC TA certificate was published 15 minutes early relative to its own `notBefore`:

> "The certificate was signed with a validity period starting at 14:25:43 UTC on November 18."
> — Bryton Herdes and Ties de Kock, *Observing BGP during an RPKI outage*, 18 December 2026, https://blog.cloudflare.com/bgp-during-rpki-outage/

> "This means that it was visible to relying parties for up to 15 minutes before it was valid."
> — Bryton Herdes and Ties de Kock, *Observing BGP during an RPKI outage*, 18 December 2026, https://blog.cloudflare.com/bgp-during-rpki-outage/

A relying party begins at the top — "A Relying Party starts its validation process by downloading the TA certificate for each trust anchor" (Herdes and de Kock, 18 December 2026) — so a TA that fails X.509 validity checks truncates everything below it. The RIPE Labs version of the write-up puts it flatly: when the TA fails, "everything under that trust anchor disappears from the validation result" (Herdes, *Observing BGP During the November RPKI Incident*, 17 December 2026, https://labs.ripe.net/author/next-hopself/observing-bgp-during-the-november-rpki-incident/).

RPKI already had cache-fallback rules for the objects *below* the TA — a manifest or CRL that cannot be fetched or does not validate falls back to the previously fetched copy — but not for the TA itself:

> "The TA certificate was the only object in RPKI for which no such behavior was defined."
> — Bryton Herdes and Ties de Kock, *Observing BGP during an RPKI outage*, 18 December 2026, https://blog.cloudflare.com/bgp-during-rpki-outage/

RFC 10097, "Tiebreaking Resource Public Key Infrastructure (RPKI) Trust Anchors" (November 2026), closes that gap by telling the RP to keep what it already had: at each step of TA retrieval, "If this step fails, use the locally cached copy of the TA referenced by the TAL previously retrieved" (RFC 10097 §2). The timing is unkind — the RFC was published on 18 November 2026, the day of the incident — and implementations were not level: Routinator "has the biggest market share and, at the time of the incident, had not yet implemented RFC 10097", whereas "The second most widely implemented, rpki-client, had been patched since version 9.1, released in June 2024" (Herdes and de Kock, 18 December 2026). This is the DNSSEC lesson again: a chain of trust is only as survivable as its cache policy at the root.

### The three states, and why the collapse is asymmetric

ROV's two tests are pure arithmetic on the prefix. "Covered" is a longest-prefix containment test: a VRP covers a route when the VRP's prefix length is less than or equal to the route's and the bits agree to the VRP's length (RFC 6811 §2).

```scala
// file: Lab.scala
@main def covered(): Unit =
  def ip(s: String): Int = s.split('.').map(_.toInt).foldLeft(0)((a, o) => (a << 8) | o)
  def mask(n: Int): Int = if n == 0 then 0 else -1 << (32 - n)
  def cov(roa: String, rl: Int, ann: String, al: Int): Boolean =
    rl <= al && (ip(ann) & mask(rl)) == (ip(roa) & mask(rl))
  println(cov("198.51.100.0", 22, "198.51.102.0", 24))
  println(cov("198.51.100.0", 23, "198.51.102.0", 24))
  println(cov("198.51.100.0", 22, "198.51.100.0", 22))
  println(cov("203.0.113.0", 24, "203.0.112.0", 24))
```

```text
true
false
true
false
```

A `/22` VRP covers `198.51.102.0/24` because `.102` falls inside `198.51.100.0 – 198.51.103.255`; the `/23` VRP does not, because it only spans `.100` and `.101`. Coverage is about address containment alone — the origin AS and the maxLength have not been looked at yet. IPv6 works identically on a 128-bit integer.

"Matched" adds the two checks that coverage skipped: the route's length must be no greater than the VRP's maxLength and the origin ASN must equal the VRP's ASN (RFC 6811 §2). Hold one VRP fixed and vary the announcement:

```scala
// file: Lab.scala
@main def states(): Unit =
  val (maxLength, vrpAsn) = (22, 64497)   // VRP: 198.51.100.0/22, maxLength 22, AS64497
  def state(len: Int, asn: Int, covered: Boolean): String =
    if !covered then "NotFound"
    else if len <= maxLength && asn == vrpAsn then "Valid"
    else "Invalid"
  println(state(22, 64497, covered = true))
  println(state(24, 64497, covered = true))
  println(state(22, 64511, covered = true))
  println(state(16, 64497, covered = false))
```

```text
Valid
Invalid
Invalid
NotFound
```

Rows 2 and 3 are both Invalid for quite different reasons — a deaggregated `/24` from the rightful holder, and a `/22` from a stranger — and only the third is a hijack. That conflation is exactly why over-tight maxLength values are a liability: RFC 9319 recommends that "Operators SHOULD use minimal ROAs whenever possible" and that "operators SHOULD avoid using the maxLength attribute in their ROAs" (RFC 9319 §5), because a sloppy maxLength makes your own legitimate deaggregations Invalid. The incident data shows how common that is:

> "Many of these prefixes are originated with the correct BGP origin AS, but an incorrect maxLength."
> — Bryton Herdes and Ties de Kock, *Observing BGP during an RPKI outage*, 18 December 2026, https://blog.cloudflare.com/bgp-during-rpki-outage/

Now the key move. When the TA disappears, the VRP table empties. An empty table cannot cover anything, so *every* announcement becomes NotFound — Valid and Invalid alike. Whether that is a non-event or an outage depends entirely on one policy line.

```mermaid
flowchart TD
  A["BGP announcement: prefix plus origin AS"] --> C{"Any VRP covers the prefix?"}
  C -- no --> NF["NotFound"]
  C -- yes --> M{"Does a covering VRP match on maxLength and origin ASN?"}
  M -- yes --> V["Valid"]
  M -- no --> I["Invalid"]
  NF --> P{"Local policy"}
  V --> P
  I --> P
  P -- "fail open" --> ACC["Accept Valid and NotFound into the RIB"]
  P -- "fail open" --> REJ["Reject Invalid"]
  P -- "fail closed" --> STR["Accept only Valid; NotFound is dropped too"]
```
*Figure 2: RFC 6811 §2 decides the state; local policy decides the route. Source: mechanism drawn from RFC 6811 §2 and the lessons in Herdes and de Kock, 18 December 2026, https://blog.cloudflare.com/bgp-during-rpki-outage/*

Fail open — accept Valid and NotFound, reject only Invalid — is the recommended deployment, and it is what most of the Internet runs:

> "If NotFound is the validation result for a prefix, the prefix should be accepted and not rejected."
> — Bryton Herdes and Ties de Kock, *Observing BGP during an RPKI outage*, 18 December 2026, https://blog.cloudflare.com/bgp-during-rpki-outage/

Under that policy a TA outage removes *protection*, not *reachability*: routes stop being filtered, but nothing is withdrawn. That is precisely the asymmetry RIPE's RIS route collectors recorded. In one direction, thousands of previously filtered routes reappeared:

> "We see thousands of additional Invalid prefixes suddenly become visible to RIS route collectors."
> — Bryton Herdes and Ties de Kock, *Observing BGP during an RPKI outage*, 18 December 2026, https://blog.cloudflare.com/bgp-during-rpki-outage/

In the other direction, from the minority of networks that drop NotFound, the loss was trivial:

> "At most, 85 Valid prefixes became invisible when they entered the NotFound state."
> — Bryton Herdes and Ties de Kock, *Observing BGP during an RPKI outage*, 18 December 2026, https://blog.cloudflare.com/bgp-during-rpki-outage/

![Validation states before and during the outage](assets/2026-12-30-2-chart-1.png)
*Figure 3: the collapse, reproduced at small scale. Generated from the lab output below (`python3 dojo/engine/run_lab.py 2026-12-30-2`), spec in `dojo/lessons/assets/2026-12-30-2-chart-1.json`.*

The third lesson is about blast radius. Some operators copy the ROV state into a BGP community and send it on to their eBGP neighbours, so a state flip rewrites an attribute and forces a fresh UPDATE to every peer — turning a local validator event into global churn. Herdes and de Kock recommend that networks "follow the guidance of RFC 10102 (BCP 250) and stop storing RPKI state in routes propagated to eBGP neighbors" (18 December 2026). The analogue in your own systems is familiar: do not put a locally derived, locally volatile verdict into the payload you broadcast.

## Lab

**The question: when the trust anchor stops validating and the VRP table empties, how many routes does a fail-open router gain, and how many does a fail-closed router lose?**

### Step 1 — the two tables

Four VRPs stand in for the RIPE NCC's ROA set; twelve announcements stand in for what a route collector sees. The mix is deliberate: legitimate originations, deaggregations past maxLength, wrong-origin announcements, and prefixes nobody has signed.

### Step 2 — implement RFC 6811 §2 and run both worlds

The program validates all twelve announcements against the full table, then against an empty table — the trust-anchor-outage case — printing the covering-VRP count (`cov`), the matching-VRP count (`mat`), the state and the reason for every row, then the accept/reject totals under both policies.

```scala
// file: Lab.scala
case class Vrp(prefix: String, len: Int, maxLength: Int, asn: Int):
  override def toString = s"$prefix/$len-$maxLength AS$asn"

case class Ann(prefix: String, len: Int, origin: Int):
  override def toString = s"$prefix/$len AS$origin"

@main def rov(): Unit =
  def ip(s: String): Int =
    s.split('.').map(_.toInt).foldLeft(0)((a, o) => (a << 8) | o)
  def mask(n: Int): Int = if n == 0 then 0 else -1 << (32 - n)

  // RFC 6811 §2: Covered = VRP len <= route len and the VRP-length prefix bits agree.
  def covers(v: Vrp, a: Ann): Boolean =
    v.len <= a.len && (ip(a.prefix) & mask(v.len)) == (ip(v.prefix) & mask(v.len))
  // RFC 6811 §2: Matched = Covered and route len <= maxLength and origin == VRP ASN.
  def matches(v: Vrp, a: Ann): Boolean =
    covers(v, a) && a.len <= v.maxLength && a.origin == v.asn

  def validate(a: Ann, vrps: List[Vrp]): (String, Int, Int) =
    val cov = vrps.filter(covers(_, a))
    val mat = cov.filter(matches(_, a))
    val st = if cov.isEmpty then "NotFound" else if mat.nonEmpty then "Valid" else "Invalid"
    (st, cov.size, mat.size)

  val vrps = List(
    Vrp("192.0.2.0",    24, 24, 64496),
    Vrp("198.51.100.0", 22, 22, 64497),
    Vrp("198.51.100.0", 23, 24, 64497),
    Vrp("203.0.113.0",  24, 24, 64498))

  val anns = List(
    Ann("192.0.2.0",      24, 64496),
    Ann("192.0.2.128",    25, 64496),
    Ann("192.0.2.0",      24, 64510),
    Ann("198.51.100.0",   22, 64497),
    Ann("198.51.100.0",   24, 64497),
    Ann("198.51.102.0",   24, 64497),
    Ann("198.51.103.0",   24, 64497),
    Ann("203.0.113.0",    24, 64498),
    Ann("203.0.113.0",    24, 64511),
    Ann("203.0.113.128",  25, 64498),
    Ann("100.64.0.0",     16, 64500),
    Ann("198.18.0.0",     16, 64501))

  def run(label: String, vrps: List[Vrp]): Map[String, Int] =
    println(s"\n== $label : ${vrps.size} VRPs in the validated-ROA payload table ==")
    println(f"${"announcement"}%-24s ${"cov"}%3s ${"mat"}%3s  ${"state"}%-8s  why")
    var counts = Map("Valid" -> 0, "Invalid" -> 0, "NotFound" -> 0)
    for a <- anns do
      val (st, cov, mat) = validate(a, vrps)
      val why =
        if cov == 0 then "no covering VRP"
        else if mat > 0 then "a covering VRP matches length and origin"
        else
          val c = vrps.filter(covers(_, a))
          val lenBad = c.forall(v => a.len > v.maxLength)
          val asnBad = c.forall(v => a.origin != v.asn)
          if lenBad && asnBad then "covered; length > maxLength and origin differs"
          else if lenBad then "covered; length > maxLength of every covering VRP"
          else "covered; origin AS differs from every covering VRP"
      println(f"$a%-24s $cov%3d $mat%3d  $st%-8s  $why")
      counts = counts.updated(st, counts(st) + 1)
    counts

  def policy(name: String, accept: Set[String], c: Map[String, Int]): Unit =
    val acc = accept.toList.map(c).sum
    val rej = c.values.sum - acc
    println(f"$name%-12s accepts ${accept.toList.sorted.mkString("+")}%-17s -> accepted $acc%2d  rejected $rej%2d")

  val normal = run("NORMAL: RIPE NCC trust anchor validates", vrps)
  val outage = run("OUTAGE: trust anchor certificate not yet valid", Nil)

  for (label, c) <- List("normal" -> normal, "outage" -> outage) do
    println(s"\n-- $label: Valid=${c("Valid")} Invalid=${c("Invalid")} NotFound=${c("NotFound")}")
    policy("fail-open", Set("Valid", "NotFound"), c)
    policy("fail-closed", Set("Valid"), c)

  val gained = outage.getOrElse("Valid", 0) + outage("NotFound") - (normal("Valid") + normal("NotFound"))
  println(f"\nfail-open delta  : accepted ${normal("Valid") + normal("NotFound")}%2d -> ${outage("Valid") + outage("NotFound")}%2d  (+$gained%d newly visible)")
  println(f"fail-closed delta: accepted ${normal("Valid")}%2d -> ${outage("Valid")}%2d  (-${normal("Valid")}%d withdrawn)")
```

### Step 3 — run it

`python3 dojo/engine/run_lab.py 2026-12-30-2`, or `scala Lab.scala` on your Mac. Real output:

```text
== NORMAL: RIPE NCC trust anchor validates : 4 VRPs in the validated-ROA payload table ==
announcement             cov mat  state     why
192.0.2.0/24 AS64496       1   1  Valid     a covering VRP matches length and origin
192.0.2.128/25 AS64496     1   0  Invalid   covered; length > maxLength of every covering VRP
192.0.2.0/24 AS64510       1   0  Invalid   covered; origin AS differs from every covering VRP
198.51.100.0/22 AS64497    1   1  Valid     a covering VRP matches length and origin
198.51.100.0/24 AS64497    2   1  Valid     a covering VRP matches length and origin
198.51.102.0/24 AS64497    1   0  Invalid   covered; length > maxLength of every covering VRP
198.51.103.0/24 AS64497    1   0  Invalid   covered; length > maxLength of every covering VRP
203.0.113.0/24 AS64498     1   1  Valid     a covering VRP matches length and origin
203.0.113.0/24 AS64511     1   0  Invalid   covered; origin AS differs from every covering VRP
203.0.113.128/25 AS64498   1   0  Invalid   covered; length > maxLength of every covering VRP
100.64.0.0/16 AS64500      0   0  NotFound  no covering VRP
198.18.0.0/16 AS64501      0   0  NotFound  no covering VRP

== OUTAGE: trust anchor certificate not yet valid : 0 VRPs in the validated-ROA payload table ==
announcement             cov mat  state     why
192.0.2.0/24 AS64496       0   0  NotFound  no covering VRP
192.0.2.128/25 AS64496     0   0  NotFound  no covering VRP
192.0.2.0/24 AS64510       0   0  NotFound  no covering VRP
198.51.100.0/22 AS64497    0   0  NotFound  no covering VRP
198.51.100.0/24 AS64497    0   0  NotFound  no covering VRP
198.51.102.0/24 AS64497    0   0  NotFound  no covering VRP
198.51.103.0/24 AS64497    0   0  NotFound  no covering VRP
203.0.113.0/24 AS64498     0   0  NotFound  no covering VRP
203.0.113.0/24 AS64511     0   0  NotFound  no covering VRP
203.0.113.128/25 AS64498   0   0  NotFound  no covering VRP
100.64.0.0/16 AS64500      0   0  NotFound  no covering VRP
198.18.0.0/16 AS64501      0   0  NotFound  no covering VRP

-- normal: Valid=4 Invalid=6 NotFound=2
fail-open    accepts NotFound+Valid    -> accepted  6  rejected  6
fail-closed  accepts Valid             -> accepted  4  rejected  8

-- outage: Valid=0 Invalid=0 NotFound=12
fail-open    accepts NotFound+Valid    -> accepted 12  rejected  0
fail-closed  accepts Valid             -> accepted  0  rejected 12

fail-open delta  : accepted  6 -> 12  (+6 newly visible)
fail-closed delta: accepted  4 ->  0  (-4 withdrawn)
```

### Reading the output

Columns: `cov` is how many VRPs cover the announced prefix (address containment only); `mat` is how many of those also match on maxLength and origin ASN; `state` is the RFC 6811 §2 result; `why` names the failing test. Higher `mat` is better — it means a signed authorisation backs the announcement. `cov > 0, mat = 0` is the dangerous cell: the holder has signed *something* for this space and this announcement contradicts it.

| announcement | cov | mat | state | reading |
|---|---|---|---|---|
| `192.0.2.0/24 AS64496` | 1 | 1 | Valid | exact ROA, right origin |
| `192.0.2.128/25 AS64496` | 1 | 0 | Invalid | right origin, deaggregated past maxLength 24 |
| `192.0.2.0/24 AS64510` | 1 | 0 | Invalid | hijack shape: covered, wrong origin |
| `198.51.100.0/24 AS64497` | 2 | 1 | Valid | two covering VRPs, one matches — one match is enough |
| `198.51.102.0/24 AS64497` | 1 | 0 | Invalid | only the `/22`-maxLength-22 VRP covers it |
| `100.64.0.0/16 AS64500` | 0 | 0 | NotFound | nobody signed this space |

Trace row 5, `198.51.102.0/24 AS64497`, by hand. VRP 2 is `198.51.100.0/22`: its length 22 ≤ 24, and `198.51.102.0 & 255.255.252.0` = `198.51.100.0` = `198.51.100.0 & 255.255.252.0`, so it covers. Match test: route length 24 > maxLength 22 → fail. VRP 3 is `198.51.100.0/23`: `198.51.102.0 & 255.255.254.0` = `198.51.102.0`, which is not `198.51.100.0`, so it does not even cover. So `cov = 1`, `mat = 0` → Invalid, for a prefix whose rightful holder announced it. Row 4, `198.51.100.0/24 AS64497`, is the contrast: VRP 2 covers but fails on length, VRP 3 covers (`198.51.100.0 & 255.255.254.0` = `198.51.100.0`) and allows length up to 24 with the right ASN → `cov = 2, mat = 1` → Valid. RFC 6811 §2 needs only "at least one VRP" to match.

**Verdict: four of the six Invalid rows are self-inflicted maxLength problems, not hijacks — which is why "Invalid" counts in the wild are dominated by misconfiguration, matching the post's observation that many newly-visible Invalid prefixes carried "the correct BGP origin AS, but an incorrect maxLength" (Herdes and de Kock, 18 December 2026).**

The second block is the outage. Both `cov` and `mat` are 0 everywhere, because an empty VRP table cannot cover anything. All 12 rows are NotFound; the Valid/Invalid distinction is simply gone.

![Accepted and rejected routes by policy, normal versus outage](assets/2026-12-30-2-chart-2.png)
*Figure 4: the same twelve announcements under both policies. Generated from the lab output above (`python3 dojo/engine/run_lab.py 2026-12-30-2`), spec in `dojo/lessons/assets/2026-12-30-2-chart-2.json`.*

Now the policy totals. Fail-open accepts Valid + NotFound: 4 + 2 = 6 before, 0 + 12 = 12 during — it gains 6 routes it had been filtering, and withdraws nothing. Fail-closed accepts only Valid: 4 before, 0 during — it withdraws its *entire* table.

**Verdict: fail-open converts a root-of-trust outage into a 15-minute loss of filtering; fail-closed converts the same outage into a total withdrawal. The lab's 6-gained-versus-0-lost is the same sign as the incident's "thousands" of Invalid prefixes becoming visible against "At most, 85 Valid prefixes" lost (Herdes and de Kock, 18 December 2026) — the real asymmetry is larger still, because fail-closed deployments are rare.**

### Cause → consequence

1. **Cause** — a renewed TA certificate was published 15 minutes before its `notBefore` time, so it failed X.509 validity checks at every relying party that fetched it in that window.
2. **Mechanism** — RPKI's failed-fetch fallback was defined for manifests and CRLs but never for the TA itself, and the RP walks the tree top-down, so a TA that does not validate deletes every ROA beneath it from the VRP table. In the lab this is `vrps = Nil`.
3. **Consequence** — every covered announcement moves Invalid → NotFound or Valid → NotFound. Fail-open routers stop rejecting (6 → 12 accepted here; "thousands" of Invalid prefixes visible on RIS). Fail-closed routers withdraw everything (4 → 0 here). Networks that encode ROV state into BGP communities re-advertise every flipped prefix, exporting local churn to the whole Internet.
4. **In practice** — three settings decide your blast radius, and all three are one-line policy decisions you make before the incident: accept NotFound (fail open); run a validator that caches the TA per RFC 10097 §2 (rpki-client ≥ 9.1 did, Routinator did not at the time); and keep derived validation state out of what you advertise to neighbours (RFC 10102 / BCP 250). The same three apply verbatim to any system of yours that derives a verdict from a remote signed source and then broadcasts it.

## Self-check
1. A router holds one VRP, `203.0.113.0/24` with maxLength 24, AS64498. AS64498 announces `203.0.113.0/25`. What is the ROV state, and is this a hijack? <details><summary>Answer</summary>Invalid. The VRP covers the announcement (24 ≤ 25 and the top 24 bits agree) but the route length 25 exceeds maxLength 24, so no VRP matches — RFC 6811 §2: "At least one VRP Covers the Route Prefix, but no VRP Matches it". It is not a hijack: the origin is the rightful holder, deaggregating past what its own ROA permits. This is why RFC 9319 §5 says "Operators SHOULD use minimal ROAs whenever possible" and warns against maxLength.</details>
2. During the 18 November outage, why did thousands of Invalid prefixes become *visible* while at most 85 Valid prefixes became *invisible*? <details><summary>Answer</summary>The empty VRP table turned both Valid and Invalid into NotFound. The great majority of ROV deployments fail open — they accept Valid and NotFound and reject only Invalid — so the Invalid→NotFound flip lifted a filter on thousands of prefixes, while the Valid→NotFound flip cost nothing. Only the minority that also reject NotFound lost routes, which is where the "At most, 85 Valid prefixes became invisible when they entered the NotFound state" figure comes from (Herdes and de Kock, 18 December 2026).</details>
3. Two networks both ran Routinator during the incident; one caused far more BGP UPDATE churn for its neighbours than the other. What is the likely difference, and which RFC addresses it? <details><summary>Answer</summary>The noisy one encoded the ROV state into a BGP community and advertised it to eBGP neighbours, so every prefix that flipped Valid/Invalid → NotFound produced a changed attribute and therefore a fresh UPDATE propagated outward. The quiet one kept the state internal. RFC 10102 (BCP 250) is the guidance to stop storing RPKI state in routes propagated to eBGP neighbours.</details>

## Sources
- [Observing BGP during an RPKI outage](https://blog.cloudflare.com/bgp-during-rpki-outage/) — Bryton Herdes (Cloudflare) and Ties de Kock (RIPE NCC), The Cloudflare Blog, 18 December 2026 — the incident timeline, the 15-minute early-publication window, the "thousands of additional Invalid prefixes" and "at most, 85 Valid prefixes" measurements from RIS route collectors, the Routinator/rpki-client implementation status, and the fail-open, RFC 10097 and RFC 10102 lessons; accessed 2026-12-30.
- [Observing BGP During the November RPKI Incident](https://labs.ripe.net/author/next-hopself/observing-bgp-during-the-november-rpki-incident/) — Bryton Herdes, RIPE Labs, 17 December 2026 — the same analysis published a day earlier; contributed the phrasing that when the TA fails "everything under that trust anchor disappears from the validation result"; accessed 2026-12-30.
- [RFC 6811: BGP Prefix Origin Validation](https://www.rfc-editor.org/rfc/rfc6811.html) — IETF, January 2013 — §2's definitions of Covered, Matched, NotFound, Valid and Invalid, implemented verbatim in the lab; accessed 2026-12-30.
- [RFC 9319: The Use of maxLength in the RPKI](https://www.rfc-editor.org/rfc/rfc9319.html) — IETF, October 2022 — §5's recommendation to use minimal ROAs and avoid maxLength, which explains why so many Invalid prefixes are misconfigurations rather than hijacks; accessed 2026-12-30.
- [RFC 10097: Tiebreaking Resource Public Key Infrastructure (RPKI) Trust Anchors](https://www.rfc-editor.org/rfc/rfc10097.html) — IETF, November 2026 — §2's requirement that a relying party fall back to its locally cached TA when retrieval or validation fails; accessed 2026-12-30.

## Next on this track
Fresh lessons sit outside the ladder; next on Networking, modern: **Load balancing L4 vs L7, health checks, connection draining** (rung 9 of 16, Intermediate).
