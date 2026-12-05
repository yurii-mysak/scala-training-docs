---
id: 2026-12-05-2
date: 2026-12-05
day: 51
slot: fresh
track: fresh
domain: networking
rung: null
level: I
title: 'Probing DNS in production: freshness, SLOs and burn rate'
est_min: 20
files_to: 10-networking
status: sent
sent_at: 2026-12-05T07:28:54Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources: []
---
# Probing DNS in production: freshness, SLOs and burn rate

> Fresh · Networking, modern · Intermediate · ~20 min · from today's feeds

## Why this matters
Today's item is a Cloudflare engineering post by Doug Aaser, published 23 November 2026, describing how Cloudflare tests its own DNS: not with unit tests on the publishing pipeline, but with a probe that runs continuously from every data centre against production, and whose results gate releases automatically.
That is your old job written down. You spent years as a QA lead deciding what an end-to-end test should assert and when a number is good enough to ship on; this post is the same decision taken at the scale of the Internet's name system, with two freshness thresholds and an error budget doing the gating instead of a person.
It also sits exactly where you are on the networking ladder: you have done TCP, TLS 1.3, HTTP/2 and HTTP/3, and DNS resolution is the step before any of them runs, so the resolution path and TTL behaviour you need for the next rung are the same mechanics this probe is measuring.

## Primer
Before a connection is opened, a name has to become an address, and four roles are involved.

The **stub resolver** is the thin client inside your operating system or library; it does not chase referrals itself, it asks one server and expects a final answer. That server is a **recursive resolver** — `1.1.1.1`, `8.8.8.8`, your ISP's box — which does the chasing: it asks a root server, which refers it to the TLD servers for `.com`, which refer it to the **authoritative nameservers** for the zone `example.com`, which hold the actual records and answer from their own data rather than from someone else's answer. RFC 8499 §6 ("DNS Servers and Clients") is the normative vocabulary for these terms: authoritative server, recursive resolver, stub resolver.

The asymmetry that matters today is **caching**. An authoritative server always answers from the zone it serves, so a change published there is visible immediately. A recursive resolver answers from its cache, and is entitled to keep serving the old answer until the record's **TTL** — the time-to-live field carried on every resource record (RFC 8499, "DNS Terminology", entry "TTL") — runs out. A 300-second TTL means any given resolver may be up to 300 seconds behind the authoritative data, legitimately.

That is also what "DNS propagation delay" really is. Nothing propagates: there is no push from the zone to the world's resolvers. The old answer simply expires, cache by cache, at times that depend on when each resolver last fetched it. So after a change there is a window in which the authoritative servers are correct, the resolvers are stale, and both are behaving exactly as specified. Any test of DNS correctness has to decide, up front, which of those two it is testing — and allow them different amounts of lateness.

## The idea

### A failure mode that unit tests cannot reach
The post opens on an incident: a release went out of the service that publishes DNS records to Cloudflare's edge, and "a scheduling bug let some record changes sit unpublished for hours". Records that should have been live were not; new hostnames resolved slowly and certificates could not be issued. The publishing service's unit tests passed throughout, because the bug was not in a function, it was in when the function ran.

> "DNS failures are hard to catch because they are slow, spread across the network, and partial in where they cause impact."
>
> — Doug Aaser, Cloudflare, *Probing DNS at Cloudflare*, 23 November 2026, https://blog.cloudflare.com/probing-dns-at-cloudflare/

Read those three adjectives as test-design constraints. *Slow*: the signal is a record that is late, so you cannot assert on a single request, you must assert on an age. *Spread across the network*: the thing under test is a fleet, so a probe from one place proves nothing about the others. *Partial*: only some records in some locations are affected, so a sampled check can be green while a customer is broken. Together they rule out the pipeline's own tests.

### The probe: one record, two thresholds
Cloudflare's answer was a DNS module inside Flamingo, "the end-to-end testing framework we were already using to run hundreds of millions of tests a day" against its edge, whose control plane and scheduler can aim tests at an environment, specific data centres, or a percentage of machines. The test itself is small: continuously update a TXT record with a timestamp, then from every data centre check how old that timestamp looks. The post describes a probe that "queries three authoritative nameserver IPs and 1.1.1.1 from every data center", "asserting freshness within 90s (authoritative) and 600s (resolver)."

Two thresholds, not one: the gap between them is the cache allowance. The same record age fails against an authoritative server and passes against a resolver:

```scala
val authLimit = 90
val resolverLimit = 600
def verdict(age: Int, limit: Int): String = if age <= limit then "pass" else "FAIL"
for age <- Seq(45, 120, 700) do
  val a = verdict(age, authLimit)
  val r = verdict(age, resolverLimit)
  println(s"record age ${age}s -> authoritative: $a, resolver: $r")
```

```text
record age 45s -> authoritative: pass, resolver: pass
record age 120s -> authoritative: FAIL, resolver: pass
record age 700s -> authoritative: FAIL, resolver: FAIL
```

At 120 seconds the publishing pipeline is late — an authoritative server has no excuse for serving two-minute-old data — but a resolver holding a cached answer under a five-minute TTL is behaving correctly, so only the strict assertion fires. At 700 seconds even the cache has no excuse left: the record is stale beyond any TTL the zone hands out, and a real user now gets a wrong answer. One threshold catches the cause early, the other catches user-visible impact. Collapsing them into one would either alert on legal caching or stay silent for a whole TTL while the pipeline is already broken.

```mermaid
flowchart TD
  P["publisher writes a TXT record holding the current timestamp"] --> A1["authoritative ns1"]
  P --> A2["authoritative ns2"]
  P --> A3["authoritative ns3"]
  A1 --> R["recursive resolver 1.1.1.1, may serve its cached answer until the TTL expires"]
  F["probe running in every data centre, every 60s"] --> A1
  F --> A2
  F --> A3
  F --> R
  F --> V["age = now minus the timestamp inside the answer"]
  V --> D["assert age <= 90s against authoritative, <= 600s against the resolver"]
```

*Figure 1: the probe measures one published record from four angles at once, and holds the cache to a looser deadline than the source of truth. Source: the DNS module described in Doug Aaser, "Probing DNS at Cloudflare", 23 November 2026, https://blog.cloudflare.com/probing-dns-at-cloudflare/*

### Why a DSL, and why Rust
The tests are not written in a general-purpose language. The post says "This is why we built Flamingo to use a custom domain-specific language (DSL)" with a three-step shape — setup, request, response — and the team aims for it to cover over 80% of all use cases. The argument is about where a failure points: when a test can only express "set this up, make this request, assert this about the response", a red test implicates the system under test, not the test code — which is what lets the result gate a release without a human triaging it first.

> "Flamingo is written in Rust, due to its consistent performance characteristics and strong type system."
>
> — Doug Aaser, Cloudflare, *Probing DNS at Cloudflare*, 23 November 2026, https://blog.cloudflare.com/probing-dns-at-cloudflare/

Adding DNS meant generalising the middle step: "request" became "action", dispatched through strongly typed enums and function lookup tables, so a module author writes only the action logic and inherits scheduling, reporting and rollout targeting. TCP, UDP and WebSocket modules already existed; DNS joined them.

### From probe results to a release decision
A passing probe is not the product; an automatic decision is, and the chain to it runs SLI → SLO → error budget → burn rate.

> "SLOs are a percentage of some metric that is used as a target. SLOs operate in terms of error budgets and burn rates."
>
> — Doug Aaser, Cloudflare, *Probing DNS at Cloudflare*, 23 November 2026, https://blog.cloudflare.com/probing-dns-at-cloudflare/

The indicator is the share of probes whose answer was fresh. Pick a target — say 99.9% — and the remaining 0.1% is the error budget: a spendable number of failed probes. Burn rate is the rate of spending:

> "Burn rate is how fast, relative to the SLO, the service consumes the error budget."
>
> — Google SRE Workbook, *Alerting on SLOs*, ch. 5, "Ways to Alert on Significant Events" → "4: Alert on Burn Rate", https://sre.google/workbook/alerting-on-slos/

A burn rate of 1 exhausts the budget exactly at the end of the SLO window; 10 exhausts it ten times faster. The arithmetic is one division, but it depends entirely on the window you measure over. With 12 data centres × 4 targets probing every 60 seconds, 48 probes land per minute:

```scala
val slo = 0.999
def burn(fails: Int, probes: Int): Double = (fails.toDouble / probes) / (1.0 - slo)
val perMin = 48
println(f"12 fails in  5 min: 12/${5 * perMin}%d probes -> burn ${burn(12, 5 * perMin)}%6.2f")
println(f"12 fails in 60 min: 12/${60 * perMin}%d probes -> burn ${burn(12, 60 * perMin)}%6.2f")
println(f"222 fails in 60 min: 222/${60 * perMin}%d -> burn ${burn(222, 60 * perMin)}%6.2f")
```

```text
12 fails in  5 min: 12/240 probes -> burn  50.00
12 fails in 60 min: 12/2880 probes -> burn   4.17
222 fails in 60 min: 222/2880 -> burn  77.08
```

The same twelve failures are a screaming 50× burn in a five-minute window and a shrug-worthy 4.17× in a sixty-minute one, because the long window dilutes them with 2,640 probes that had not happened yet when the incident started. It matches that severity only after a full hour of incident — 222 failures, 77×. The SRE Workbook states the cost of that dilution directly:

> "By increasing the window size, you spend a higher budget amount before triggering an alert."
>
> — Google SRE Workbook, *Alerting on SLOs*, ch. 5, "2: Increased Alert Window", https://sre.google/workbook/alerting-on-slos/

The reason for building the chain is what sits at the end of it: because probe results feed SLOs, "we can automatically halt the rollout of a new software version before it impacts the rest of the Internet." The gate is not a human reading a dashboard; it is the release system reading a burn rate.

```mermaid
flowchart TD
  S["probe results from every data centre, every 60s"] --> I["SLI: share of probes whose answer was fresh"]
  I --> O["SLO: a target percentage, held as an error budget"]
  O --> B["burn rate: how fast this window is spending the budget"]
  B --> G{"burn rate over the alert threshold?"}
  G -- "yes" --> H["halt the rollout and roll back"]
  G -- "no" --> C["promote the release to the next stage"]
```

*Figure 2: the release gate the probe feeds. Adapted from Doug Aaser, "Probing DNS at Cloudflare", 2026-11-23, https://blog.cloudflare.com/probing-dns-at-cloudflare/*

### The trade-off: a synthetic probe is not a customer
Everything above measures one TXT record that Cloudflare writes to itself and nobody but the probe looks up. That buys a known ground truth, a signal from every location every 60 seconds, and a reproducible failure — but the SLO is then defined over synthetic traffic, and a synthetic failure is a *proxy* for customer impact, not customer impact. The probe can be green while a customer's zone is broken in a way its record never exercises, red on a path nobody uses, and a release gate can now block a good deploy on a probe fault. The defence is the one you applied to flaky end-to-end suites — make the test narrow enough that a failure has one plausible cause, and make the decision depend on a rate over a window, never on a single red result.

## Lab
**The question:** when a DNS publishing pipeline stalls in one of twelve data centres for one hour, which freshness threshold notices first, how much of a 99.9% daily error budget does the stall spend, and how much more budget does a 60-minute alert window let you spend than a 5-minute one before it fires?

The program simulates one day of probing in the shape of the Flamingo DNS module: 12 data centres × 4 targets (3 authoritative nameserver IPs + the `1.1.1.1` resolver), one probe per target per minute, the 90s/600s thresholds, and a publishing stall in `dc-07` from minute 600 to minute 659. The randomness is a fixed-seed linear congruential generator, so the numbers below are reproducible exactly.

### Step 1 — the freshness ladder
Evaluate a set of record ages against both thresholds, to see the asymmetry before any simulation runs.

### Step 2 — a day of probes, per data centre
Count probes, authoritative failures, resolver failures and observed availability for each of the twelve data centres.

### Step 3 — inside the stalled data centre
Print the record age and both verdicts minute by minute as the stall develops, so you can see where the two thresholds part company.

### Step 4 — the error budget
Turn the 99.9% SLO into a number of failed probes and see how much of it the day spent.

### Step 5 — burn rate over two windows
Compute a 5-minute and a 60-minute sliding burn rate every minute, print them around the stall, and find the first minute each one crosses an alert threshold of 14.4 — a rate that, sustained for an hour, spends 2% of a 30-day budget (14.4 ÷ 720 hours = 0.02).

```scala
// file: Lab.scala
// A simulated day of DNS freshness probes, in the shape of Cloudflare's Flamingo DNS module:
// 12 data centres x 4 targets (3 authoritative nameserver IPs + the 1.1.1.1 resolver),
// one probe per target per minute, two freshness thresholds, then SLO budget and burn rate.
// Deterministic: a fixed-seed linear congruential generator, so a rerun gives these numbers.

final class Lcg(private var s: Long):
  def next(): Long =
    s = s * 6364136223846793005L + 1442695040888963407L
    (s >>> 11) & Long.MaxValue
  def upTo(n: Int): Int = (next() % n).toInt

val Minutes      = 1440
val Dcs          = (1 to 12).map(i => f"dc-$i%02d")
val Auth         = Seq("ns1", "ns2", "ns3")
val Targets      = Auth :+ "resolver"
val AuthLimit    = 90          // seconds: freshness assertion against an authoritative server
val ResolverLim  = 600         // seconds: freshness assertion against the 1.1.1.1 resolver
val Ttl          = 300         // seconds: record TTL, so a resolver answer can be this stale
val Slo          = 0.999
val StallDc      = "dc-07"
val StallFrom    = 600         // minute the publishing pipeline freezes in that one data centre
val StallTo      = 660         // exclusive

def limitFor(t: String): Int = if t == "resolver" then ResolverLim else AuthLimit

def ageOf(rng: Lcg, minute: Int, dc: String, target: String): Int =
  val stalled   = dc == StallDc && minute >= StallFrom && minute < StallTo
  val publish   = 12 + rng.upTo(25)                                  // normal publish lag
  val hiccup    = if rng.upTo(950) == 0 then 80 + rng.upTo(140) else 0
  val stallAge  = if stalled then (minute - StallFrom) * 60 else 0
  val cache     = if target == "resolver" then rng.upTo(Ttl + 1) else 0
  publish + hiccup + stallAge + cache

@main def lab(): Unit =
  // ---- run the day -------------------------------------------------------
  val rng = Lcg(20261205L)
  val failPerMinute = Array.fill(Minutes)(0)
  val probesPerDc   = scala.collection.mutable.LinkedHashMap[String, Int]().withDefaultValue(0)
  val authFailDc    = scala.collection.mutable.LinkedHashMap[String, Int]().withDefaultValue(0)
  val resFailDc     = scala.collection.mutable.LinkedHashMap[String, Int]().withDefaultValue(0)
  // record ages seen in the stalled data centre, for the trajectory table
  val stallTrace    = scala.collection.mutable.ArrayBuffer.empty[(Int, Int, Int, Int)]

  for minute <- 0 until Minutes; dc <- Dcs do
    var ns1Age = 0; var resAge = 0
    for target <- Targets do
      val age = ageOf(rng, minute, dc, target)
      val bad = age > limitFor(target)
      probesPerDc(dc) = probesPerDc(dc) + 1
      if bad then
        failPerMinute(minute) += 1
        if target == "resolver" then resFailDc(dc) = resFailDc(dc) + 1
        else authFailDc(dc) = authFailDc(dc) + 1
      if target == "ns1" then ns1Age = age
      if target == "resolver" then resAge = age
    if dc == StallDc && minute >= StallFrom - 1 && minute <= StallFrom + 11 then
      stallTrace += ((minute, ns1Age, resAge, 0))

  val totalProbes = Dcs.map(probesPerDc).sum
  val totalFails  = authFailDc.values.sum + resFailDc.values.sum
  val budget      = totalProbes * (1.0 - Slo)

  // ---- Step 1: the freshness ladder --------------------------------------
  println("== Step 1 - the freshness ladder: one age, two verdicts ==")
  println(f"${"record age (s)"}%16s${"vs 90s (auth)"}%16s${"vs 600s (resolver)"}%21s   what it means")
  val ladder = Seq(45, 95, 120, 300, 599, 700)
  for a <- ladder do
    val av = if a <= AuthLimit then "pass" else "FAIL"
    val rv = if a <= ResolverLim then "pass" else "FAIL"
    val note =
      if av == "pass" then "publish pipeline healthy"
      else if rv == "pass" then "publish is late, cache still legal"
      else "stale beyond the TTL: user-visible"
    println(f"$a%16d$av%16s$rv%21s   $note")

  // ---- Step 2: per-data-centre results -----------------------------------
  println()
  println("== Step 2 - a simulated day: 12 data centres x 4 targets x 1440 probes ==")
  println(f"${"dc"}%8s${"probes"}%9s${"auth fail"}%11s${"res fail"}%10s${"fails"}%7s${"availability"}%14s")
  for dc <- Dcs do
    val p = probesPerDc(dc); val a = authFailDc(dc); val r = resFailDc(dc)
    val f = a + r
    println(f"$dc%8s$p%9d$a%11d$r%10d$f%7d${100.0 * (p - f) / p}%13.3f%%")
  println(f"${"FLEET"}%8s$totalProbes%9d${authFailDc.values.sum}%11d${resFailDc.values.sum}%10d" +
          f"$totalFails%7d${100.0 * (totalProbes - totalFails) / totalProbes}%13.3f%%")

  // ---- Step 3: the stall, target by target -------------------------------
  println()
  println(s"== Step 3 - inside $StallDc: the record age climbs, the two thresholds trip apart ==")
  println(f"${"minute"}%8s${"ns1 age"}%9s${"vs 90"}%7s${"resolver age"}%14s${"vs 600"}%8s")
  for (m, nsA, rA, _) <- stallTrace do
    println(f"$m%8d$nsA%9d${if nsA <= AuthLimit then "pass" else "FAIL"}%7s$rA%14d" +
            f"${if rA <= ResolverLim then "pass" else "FAIL"}%8s")

  // ---- Step 4: error budget and burn rate --------------------------------
  println()
  println("== Step 4 - error budget for a 99.9% SLO over this day ==")
  println(f"${"probes in the day"}%34s : $totalProbes%d")
  println(f"${"SLO"}%34s : ${100.0 * Slo}%.1f%% of probes must pass")
  println(f"${"error budget (failed probes)"}%34s : $budget%.2f")
  println(f"${"failed probes observed"}%34s : $totalFails%d")
  println(f"${"budget consumed"}%34s : ${100.0 * totalFails / budget}%.1f%% of the day's budget")
  val outside = totalFails - authFailDc(StallDc) - resFailDc(StallDc)
  println(f"${s"failures outside $StallDc"}%34s : $outside%d")

  def burn(at: Int, window: Int): Double =
    val from = math.max(0, at - window + 1)
    val fails = (from to at).map(failPerMinute).sum
    val probes = (at - from + 1) * Dcs.size * Targets.size
    (fails.toDouble / probes) / (1.0 - Slo)

  println()
  println("== Step 5 - burn rate, 5-minute window against 60-minute window ==")
  println(f"${"minute"}%8s${"fails/min"}%11s${"burn 5m"}%10s${"burn 60m"}%10s")
  for m <- 580 to 740 by 10 do
    println(f"$m%8d${failPerMinute(m)}%11d${burn(m, 5)}%10.2f${burn(m, 60)}%10.2f")

  val alert = 14.4
  def firstCross(window: Int): Int = (0 until Minutes).find(m => burn(m, window) >= alert).getOrElse(-1)
  val c5 = firstCross(5)
  val c60 = firstCross(60)
  def spentSinceStall(upTo: Int): Int = (StallFrom to upTo).map(failPerMinute).sum
  println()
  println(f"alert threshold: burn rate >= $alert%.1f  (one hour at that rate spends " +
          f"${100.0 * alert / (30 * 24)}%.1f%% of a 30-day budget)")
  println(f"${"window"}%10s${"first crossing"}%16s${"minutes into stall"}%20s" +
          f"${"failed probes spent"}%21s${"% of day's budget"}%19s")
  for (name, c) <- Seq(("5 min", c5), ("60 min", c60)) do
    val spent = spentSinceStall(c)
    println(f"$name%10s$c%16d${c - StallFrom}%20d$spent%21d${100.0 * spent / budget}%18.1f%%")
  println()
  println(f"peak burn 5m : ${(0 until Minutes).map(burn(_, 5)).max}%.2f" +
          f"   peak burn 60m : ${(0 until Minutes).map(burn(_, 60)).max}%.2f")
```

Run it with `python3 dojo/engine/run_lab.py 2026-12-05-2`:

```text
== Step 1 - the freshness ladder: one age, two verdicts ==
  record age (s)   vs 90s (auth)   vs 600s (resolver)   what it means
              45            pass                 pass   publish pipeline healthy
              95            FAIL                 pass   publish is late, cache still legal
             120            FAIL                 pass   publish is late, cache still legal
             300            FAIL                 pass   publish is late, cache still legal
             599            FAIL                 pass   publish is late, cache still legal
             700            FAIL                 FAIL   stale beyond the TTL: user-visible

== Step 2 - a simulated day: 12 data centres x 4 targets x 1440 probes ==
      dc   probes  auth fail  res fail  fails  availability
   dc-01     5760          3         0      3       99.948%
   dc-02     5760          9         0      9       99.844%
   dc-03     5760          6         0      6       99.896%
   dc-04     5760          6         0      6       99.896%
   dc-05     5760          4         0      4       99.931%
   dc-06     5760          4         0      4       99.931%
   dc-07     5760        181        52    233       95.955%
   dc-08     5760          4         0      4       99.931%
   dc-09     5760          3         0      3       99.948%
   dc-10     5760          3         0      3       99.948%
   dc-11     5760          5         0      5       99.913%
   dc-12     5760          5         0      5       99.913%
   FLEET    69120        233        52    285       99.588%

== Step 3 - inside dc-07: the record age climbs, the two thresholds trip apart ==
  minute  ns1 age  vs 90  resolver age  vs 600
     599       18   pass           173    pass
     600       28   pass            51    pass
     601       95   FAIL           379    pass
     602      150   FAIL           406    pass
     603      206   FAIL           425    pass
     604      260   FAIL           312    pass
     605      333   FAIL           526    pass
     606      387   FAIL           417    pass
     607      456   FAIL           487    pass
     608      498   FAIL           743    FAIL
     609      560   FAIL           724    FAIL
     610      618   FAIL           756    FAIL
     611      678   FAIL           880    FAIL

== Step 4 - error budget for a 99.9% SLO over this day ==
                 probes in the day : 69120
                               SLO : 99.9% of probes must pass
      error budget (failed probes) : 69.12
            failed probes observed : 285
                   budget consumed : 412.3% of the day's budget
            failures outside dc-07 : 52

== Step 5 - burn rate, 5-minute window against 60-minute window ==
  minute  fails/min   burn 5m  burn 60m
     580          0      0.00      1.74
     590          0      0.00      1.74
     600          0      0.00      1.39
     610          4     75.00     11.81
     620          4     83.33     25.69
     630          4     83.33     38.54
     640          4     83.33     52.43
     650          5     91.67     67.01
     660          0     66.67     79.51
     670          0      0.00     68.75
     680          0      0.00     54.86
     690          0      0.00     40.97
     700          0      0.00     27.08
     710          0      0.00     12.50
     720          0      4.17      0.35
     730          0      0.00      0.69
     740          0      0.00      0.69

alert threshold: burn rate >= 14.4  (one hour at that rate spends 2.0% of a 30-day budget)
    window  first crossing  minutes into stall  failed probes spent  % of day's budget
     5 min             602                   2                    4               5.8%
    60 min             612                  12                   39              56.4%

peak burn 5m : 91.67   peak burn 60m : 79.51
```

### Reading the output

**Step 1 — the freshness ladder.** `record age (s)` is how old the timestamp inside the answer is. The next two columns are the verdicts under the two thresholds; `pass` is better, and the interesting rows are the ones where the two disagree.

| record age (s) | vs 90s (auth) | vs 600s (resolver) | what it means |
|---|---|---|---|
| 45 | pass | pass | publish pipeline healthy |
| 95 | FAIL | pass | publish is late, cache still legal |
| 120 | FAIL | pass | publish is late, cache still legal |
| 300 | FAIL | pass | publish is late, cache still legal |
| 599 | FAIL | pass | publish is late, cache still legal |
| 700 | FAIL | FAIL | stale beyond the TTL: user-visible |

Four of the six rows disagree. Between 91 and 600 seconds the authoritative assertion is red and the resolver assertion is green, and both are right: the publisher is late, and the cache is still inside its TTL.

**Verdict:** the 90s threshold is a test of the publishing pipeline; the 600s threshold is a test of what a user can actually observe. One number cannot be both.

**Step 2 — the day, per data centre.** `probes` is 4 targets × 1440 minutes = 5,760 per data centre. `auth fail` counts probes against an authoritative IP whose age exceeded 90s, `res fail` the same against the resolver at 600s, `fails` their sum, `availability` is `(probes − fails) ÷ probes`. Higher availability is better; the SLO line is 99.9%.

| dc | probes | auth fail | res fail | fails | availability |
|---|---|---|---|---|---|
| dc-01 | 5760 | 3 | 0 | 3 | 99.948% |
| dc-02 | 5760 | 9 | 0 | 9 | 99.844% |
| dc-03 | 5760 | 6 | 0 | 6 | 99.896% |
| dc-04 | 5760 | 6 | 0 | 6 | 99.896% |
| dc-05 | 5760 | 4 | 0 | 4 | 99.931% |
| dc-06 | 5760 | 4 | 0 | 4 | 99.931% |
| dc-07 | 5760 | 181 | 52 | 233 | 95.955% |
| dc-08 | 5760 | 4 | 0 | 4 | 99.931% |
| dc-09 | 5760 | 3 | 0 | 3 | 99.948% |
| dc-10 | 5760 | 3 | 0 | 3 | 99.948% |
| dc-11 | 5760 | 5 | 0 | 5 | 99.913% |
| dc-12 | 5760 | 5 | 0 | 5 | 99.913% |
| FLEET | 69120 | 233 | 52 | 285 | 99.588% |

Trace `dc-07`: 5,760 − 233 = 5,527 passing probes, 5,527 ÷ 5,760 = 0.95955 → 95.955%. Two details are worth noticing. Eleven data centres sit above the 99.9% line on their own — `dc-02`, the worst of them, is at 99.844% from nine scattered slow publishes — and **no** healthy data centre records a single resolver failure, because a normal publish lag plus a full TTL of cache age still lands under 600 seconds. The resolver threshold is quiet by construction, and that is what makes its 52 failures in `dc-07` meaningful.

![Failed probes per data centre, authoritative against resolver](assets/2026-12-05-2-chart-2.png)

*Figure 3: one stalled data centre holds 233 of the day's 285 failed probes, and is the only one where the looser resolver threshold ever trips. Generated from the Step 2 lab output.*

**Verdict:** a per-location breakdown is not a nicety. Fleet availability of 99.588% looks like a mild fleet-wide degradation; it is in fact one data centre at 95.955% and eleven that are fine. A probe that ran from a single vantage point would have had an 11-in-12 chance of seeing nothing at all.

**Step 3 — where the thresholds part company.** `ns1 age` is the age one authoritative probe measured that minute; `resolver age` is the age the `1.1.1.1` probe measured in the same minute. Lower is better. The resolver's number jumps around because every query may land on a cache entry of any age between 0 and the 300-second TTL.

| minute | ns1 age | vs 90 | resolver age | vs 600 |
|---|---|---|---|---|
| 599 | 18 | pass | 173 | pass |
| 600 | 28 | pass | 51 | pass |
| 601 | 95 | FAIL | 379 | pass |
| 602 | 150 | FAIL | 406 | pass |
| 605 | 333 | FAIL | 526 | pass |
| 607 | 456 | FAIL | 487 | pass |
| 608 | 498 | FAIL | 743 | FAIL |
| 611 | 678 | FAIL | 880 | FAIL |

The stall starts at minute 600, so at minute 601 the newest record the publisher managed to write is 60 seconds old plus its normal lag: 95 seconds, one second over the authoritative limit. The resolver at the same instant reports 379 seconds — 95 of staleness at the source plus 284 of cache age — and 379 ≤ 600, so it passes. It keeps passing until minute 608, when 498 seconds of source staleness plus 245 of cache age makes 743.

**Verdict:** the authoritative assertion fired seven minutes before the resolver assertion. That gap is not noise, it is the TTL: it is how long a stall can run before anybody outside Cloudflare could notice. Catching it in those seven minutes is the whole point of probing the authoritative servers separately.

**Step 4 — the error budget.** `error budget (failed probes)` is the number of probes that are allowed to fail under a 99.9% target; `budget consumed` is the day's failures as a percentage of it. Under 100% means the SLO held.

| figure | value |
|---|---|
| probes in the day | 69,120 |
| SLO | 99.9% of probes must pass |
| error budget (failed probes) | 69.12 |
| failed probes observed | 285 |
| budget consumed | 412.3% |
| failures outside dc-07 | 52 |

Traced with digits: 12 data centres × 4 targets × 1,440 minutes = 69,120 probes; 69,120 × (1 − 0.999) = 69.12 failed probes of budget; 285 ÷ 69.12 = 4.123 → 412.3%. The 52 failures from the other eleven data centres combined are 52 ÷ 69.12 = 75% of the budget — the day was always going to be tight — and the one-hour stall then spent it four times over.

**Verdict:** a single pipeline stall, in one location, for sixty minutes, missed a 99.9% daily SLO by a factor of four. That is the number that makes an automatic rollback defensible: it is not an opinion about severity, it is budget arithmetic.

**Step 5 — burn rate, short window against long.** `fails/min` is fleet-wide failures in that minute, `burn 5m` and `burn 60m` are the sliding burn rates. A burn rate of 1 spends the day's budget in exactly one day; 14.4 is the alert threshold chosen here. Lower is better; crossing the threshold sooner is better for detection and worse for noise.

| minute | fails/min | burn 5m | burn 60m |
|---|---|---|---|
| 580 | 0 | 0.00 | 1.74 |
| 600 | 0 | 0.00 | 1.39 |
| 610 | 4 | 75.00 | 11.81 |
| 620 | 4 | 83.33 | 25.69 |
| 640 | 4 | 83.33 | 52.43 |
| 650 | 5 | 91.67 | 67.01 |
| 660 | 0 | 66.67 | 79.51 |
| 680 | 0 | 0.00 | 54.86 |
| 710 | 0 | 0.00 | 12.50 |
| 740 | 0 | 0.00 | 0.69 |

Trace minute 620 with digits. The 5-minute window covers minutes 616–620, which had 4 failures each: 20 failures out of 5 × 48 = 240 probes, so the error rate is 20 ÷ 240 = 0.08333, and the burn rate is 0.08333 ÷ (1 − 0.999) = 0.08333 ÷ 0.001 = 83.33. The 60-minute window at the same minute covers 561–620, which contains only the 20 minutes of stall so far: 74 failures out of 60 × 48 = 2,880 probes, 74 ÷ 2,880 = 0.02569, ÷ 0.001 = 25.69. Same incident, same instant, two answers 3.2× apart. Note also what the long window does *after* the stall ends at minute 659: it keeps climbing to a peak of 79.51 at minute 660 and only falls below the threshold around minute 712, almost an hour after the problem stopped.

![Burn rate over the stall: the 5-minute window spikes immediately, the 60-minute window ramps](assets/2026-12-05-2-chart-1.png)

*Figure 4: the same stall seen through two windows; the dotted line is the 14.4 alert threshold. The short window crosses it at minute 602 and recovers immediately; the long window crosses at 612 and stays red until roughly minute 712. Generated from the Step 5 lab output.*

| window | first crossing | minutes into stall | failed probes spent | % of day's budget |
|---|---|---|---|---|
| 5 min | 602 | 2 | 4 | 5.8% |
| 60 min | 612 | 12 | 39 | 56.4% |

Traced: the 5-minute window crosses 14.4 at minute 602, by which point the stall had produced 4 failed probes (0 at minute 600, 1 at 601 — only `ns1` was over the line, its two siblings had slightly shorter publish lags — and 3 at 602), and 4 ÷ 69.12 = 5.8% of the day's budget. The 60-minute window crosses at minute 612, after 39 failed probes, 39 ÷ 69.12 = 56.4%. Ten minutes of extra detection time cost 35 failed probes, or just over half the day's budget.

**Verdict:** the 5-minute window detects the stall ten minutes earlier and spends a tenth of the budget doing it, which is exactly the relationship the SRE Workbook names — "By increasing the window size, you spend a higher budget amount before triggering an alert" (Google SRE Workbook, *Alerting on SLOs*, ch. 5, "2: Increased Alert Window", https://sre.google/workbook/alerting-on-slos/). The long window's compensation is on the other side of the ledger: the one-minute blip at minute 720 pushes the 5-minute burn to 4.17 and would be pure noise at a lower threshold, while the 60-minute window never registers it. Short windows detect; long windows confirm. Run both.

### Cause → consequence

1. **Cause.** A release of the record-publishing service changes *when* records reach the edge, not what they contain. Every unit test on the publishing code still passes, because the defect is in scheduling and only shows up as records that are correct but late, in some locations.
2. **Mechanism.** Lateness is only observable as an *age*, measured from outside, from every location, against production. The probe gives itself a ground truth by continuously rewriting one TXT record with the current timestamp, then asks the three authoritative IPs and the `1.1.1.1` resolver how old that timestamp looks. Two thresholds separate the two failure modes: 90 seconds says the publisher is late, 600 seconds says the lateness has outlived the TTL and is now user-visible. In the lab the first fired at minute 601 and the second at minute 608.
3. **Consequence.** Those pass/fail results are an SLI, the SLI gets an SLO, the SLO becomes a spendable error budget, and the rate of spending is the burn rate. One hour of stall in one of twelve data centres spent 412.3% of a 99.9% daily budget. A 5-minute window saw it at minute 602 having spent 5.8% of the budget; a 60-minute window saw it at minute 612 having spent 56.4%. With that number available in under a minute, the release system can decide by itself — the post's stated goal being that "we can automatically halt the rollout of a new software version before it impacts the rest of the Internet."
4. **What it means in practice.** Three things you can take to your own releases. First, for anything whose failure mode is *lateness* rather than *wrongness* — cache invalidation, config rollout, feature-flag propagation, a Kafka consumer falling behind, an Akka cluster's gossip convergence — the assertion is an age against a deadline, not an equality check, and it has to be made from the consumer's position, not the producer's. Second, pick two deadlines, not one: a tight one on the source of truth that tells you a pipeline is broken, and a loose one that matches what a user could actually observe, with the gap set by whatever caching sits between them. Third, as the person who signs off releases: a burn rate turns "is this bad enough to roll back?" into arithmetic a machine can do, but only if you run a short window and a long window together and write down what each is for — the short one to catch it, the long one to confirm it is real and to stop you rolling back on a one-minute blip.

## Self-check
1. Cloudflare's probe asserts freshness within 90 seconds against the authoritative nameservers and within 600 seconds against the `1.1.1.1` resolver. Why two numbers, and what would you lose by collapsing them into one? <details><summary>Answer</summary>Because the two targets have different legitimate amounts of lateness. An authoritative nameserver answers from the zone it serves, so anything beyond a normal publish lag is a broken pipeline. A recursive resolver answers from its cache and is entitled to serve the old record until its TTL expires (RFC 8499 §6, "DNS Servers and Clients"), so a few hundred seconds of staleness is correct behaviour, not a fault. The gap between 90s and 600s is that cache allowance. Collapse to the tight number alone and the probe alerts on legal caching; collapse to the loose number alone and you lose early detection — in the lab the authoritative threshold tripped at minute 601 and the resolver threshold only at minute 608, a seven-minute head start. The two thresholds also measure different things: 90s is "the publisher is broken", 600s is "a user can now see a wrong answer".</details>
2. In the lab, 12 failures in a 5-minute window give a burn rate of 50.00 while the same 12 failures in a 60-minute window give 4.17. Which window should page, and what is the cost of each choice? <details><summary>Answer</summary>Both, for different jobs. Burn rate is "how fast, relative to the SLO, the service consumes the error budget" (Google SRE Workbook, *Alerting on SLOs*, ch. 5, "4: Alert on Burn Rate", https://sre.google/workbook/alerting-on-slos/), and it is computed over a window, so the window choice changes the answer: 12 ÷ 240 ÷ 0.001 = 50.00 against 12 ÷ 2880 ÷ 0.001 = 4.17, because the long window dilutes a fresh incident with probes from before it started. The short window pages fast and cheap — in the lab it crossed a threshold of 14.4 at minute 602 having spent 4 failed probes, 5.8% of the day's budget — but it is noisy; the one-minute blip at minute 720 pushed it to 4.17 on its own. The long window is quiet and confirms a sustained problem, but you pay for the quiet: it crossed at minute 612 having spent 39 failed probes, 56.4% of the budget, which is the Workbook's point that "By increasing the window size, you spend a higher budget amount before triggering an alert." It also stays red long after the incident ends — here until roughly minute 712, nearly an hour past the stall.</details>
3. The team deliberately wrote Flamingo's tests in a small setup → request → response DSL rather than in Rust directly, even though the framework itself is Rust. What is the engineering argument, and what does it cost? <details><summary>Answer</summary>The argument is about where a red test points. With only three expressible steps, a failing test almost certainly means the system under test is broken, not that the test is wrong — which is what lets the result be wired straight into a release gate without a human triaging it first. The post states the choice as "This is why we built Flamingo to use a custom domain-specific language (DSL)", with the team aiming for it to cover over 80% of use cases. The framework itself is a different matter: "Flamingo is written in Rust, due to its consistent performance characteristics and strong type system" (Doug Aaser, Cloudflare, *Probing DNS at Cloudflare*, 23 November 2026, https://blog.cloudflare.com/probing-dns-at-cloudflare/), and adding DNS meant generalising the middle "request" step into an "action" dispatched through typed enums and function lookup tables, so a module author writes only the action logic and inherits scheduling, reporting and rollout targeting. The cost is the 20% the DSL does not cover: anything needing bespoke logic either does not get tested in Flamingo or forces the DSL to grow, and every feature added to it chips away at the debuggability guarantee that justified it.</details>

## Sources
- [Probing DNS at Cloudflare](https://blog.cloudflare.com/probing-dns-at-cloudflare/) — Doug Aaser, Cloudflare, 23 November 2026 — the whole item: the scheduling-bug incident that left record changes unpublished for hours, Flamingo as the existing end-to-end framework running hundreds of millions of tests a day, the setup → request → response DSL and the reason for it, the Rust implementation and the generalisation of "request" into a typed "action", the DNS probe itself (a continuously updated TXT record, three authoritative nameserver IPs plus `1.1.1.1`, from every data centre, 90s and 600s freshness assertions), and the SLI → SLO → error budget → burn rate chain that halts a rollout automatically; accessed 2026-12-05.
- [Alerting on SLOs — The Site Reliability Workbook, ch. 5](https://sre.google/workbook/alerting-on-slos/) — Google — the definition of burn rate used throughout ("how fast, relative to the SLO, the service consumes the error budget", section "4: Alert on Burn Rate") and the window-size trade-off quantified in the lab (section "2: Increased Alert Window"); accessed 2026-12-05.
- [RFC 8499: DNS Terminology](https://www.rfc-editor.org/rfc/rfc8499.html) — Hoffman, Sullivan, Fujiwara, IETF, January 2019 — the normative definitions behind the Primer: stub resolver, recursive resolver and authoritative server in §6 "DNS Servers and Clients", and the TTL entry; accessed 2026-12-05.

## Next on this track
Fresh lessons sit outside the ladder; next on Networking, modern: **HTTP/3 and QUIC: why UDP, 0-RTT, connection migration** (rung 7 of 16, Intermediate).
