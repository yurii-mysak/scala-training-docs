---
id: 2026-12-06-2
date: 2026-12-06
day: 52
slot: fresh
track: fresh
domain: architecture
rung: null
level: I
title: 'Data contracts: giving a dataset an interface agents can trust'
est_min: 25
files_to: 25-software-architecture
status: sent
sent_at: 2026-12-06T07:00:31Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
  - title: 'Data Contracts — Simon Harrer and Arif Wider, martinfowler.com, 18 November 2026'
    url: https://martinfowler.com/articles/data-contracts.html
  - title: 'Open Data Contract Standard (ODCS) — bitol-io on GitHub, Apache-2.0'
    url: https://github.com/bitol-io/open-data-contract-standard
  - title: 'Thoughtworks Technology Radar — Open Data Contract Standard (ODCS), vol. 35'
    url: https://www.thoughtworks.com/radar/languages-and-frameworks/open-data-contract-standard-odcs
---
# Data contracts: giving a dataset an interface agents can trust

> Fresh · Software architecture & design · Intermediate · ~25 min · from today's feeds

## Why this matters
Today's item is "Data Contracts" by Simon Harrer and Arif Wider, published on martinfowler.com on 18 November 2026: a long article arguing that a dataset should ship a machine-readable, checkable description of its schema, quality, ownership and terms, the way a REST service ships an OpenAPI document.
You already design service interfaces this way; what you have never done is give a *table* one, and that gap is the thing that makes every downstream pipeline and every analytics agent a guesser.
Slot 1 today ended on structured outputs as a way to keep a model controllable by narrowing what it may produce; a data contract is the same move pointed at the input side — constrain the interface so the agent has nothing left to guess.
Two caveats to hold while reading: Harrer co-founded and runs Entropy Data, which sells a data marketplace built on exactly these contracts, and the authors state that "The authors used AI assistance during the writing of this article" (Harrer and Wider, *Data Contracts*, 18 November 2026, https://martinfowler.com/articles/data-contracts.html), so treat the forecasts as advocacy and the mechanics as the useful part.

## Primer
You have two architecture rungs behind you that carry straight into this. The first is **coupling and cohesion**: two components are coupled when a change in one forces a change in the other, and the cure is to put a narrow, stable interface between them so that the things that change together stay on one side of it. The second is **dependency direction**: a dependency is an arrow, and architecture is largely the business of choosing which way the arrows point and making sure they do not point back.

A **dataset interface** is that same narrow, stable thing for data. Today most tables have no interface at all: the consumer reads the physical columns, so every column name, type and quirk is part of the contract whether the provider meant it or not. An interface splits that in two — a promised part the consumer may rely on, and an unpromised part the provider may change freely.

A **schema** is the promised shape: the columns, their types, which one is the key, what each one means. **Versioning** is how the schema is allowed to change without breaking readers, and **SemVer** (semantic versioning, `MAJOR.MINOR.PATCH`) is the usual convention for saying so: bump MAJOR when a change can break an existing consumer, MINOR when you only add, PATCH for fixes that change nothing a consumer sees.

An **SLA**, a service level agreement, is the part of the interface that is not about shape but about behaviour over time: a measurable promise such as "this table is never more than 24 hours behind reality", with a number attached so that keeping or missing it is a fact, not an opinion.

Why does a consumer need guarantees at all? Because without them he must either read the data defensively — re-checking everything, every run — or trust it and be wrong silently. Guarantees move that cost to the one party who can actually control it: the provider.

## The idea

### What a data contract is
The article's one-line definition is the whole claim:

> "Data contracts are a way to describe the contents and guarantees of datasets."
>
> — Simon Harrer and Arif Wider, *Data Contracts*, 18 November 2026, https://martinfowler.com/articles/data-contracts.html

Six properties are stressed: the contract is **machine-readable**, **verifiable**, **versioned**, **provider-driven** (the team that owns the data writes it), **consumer-oriented** (it describes what a reader needs, not how the pipeline works), and the **source of truth** for the dataset's metadata — the catalogue copies from it, not the other way round. Verifiable is the one that separates this from a wiki page:

> "Its promises are concrete enough to be checked against the actual data."
>
> — Simon Harrer and Arif Wider, *Data Contracts*, 18 November 2026, https://martinfowler.com/articles/data-contracts.html

### What is inside one
The usual carrier is a YAML file following the **Open Data Contract Standard** (ODCS), whose repository describes itself in one sentence — "This standard describes a structure for a data contract" — and is published under Apache-2.0 at version 3.2.0 (bitol-io, *Open Data Contract Standard*, https://github.com/bitol-io/open-data-contract-standard). The article walks its sections in this order: **Fundamentals** (standard version, id, name, a contract version in SemVer, a status of draft, active, deprecated or retired) · **Schema** · **Quality rules** · **Team and support** · **Description** · **SLA properties** · **Servers** (Snowflake, Kafka, S3 — locations, never credentials) · **Roles** (which access role, not which people hold it) · **AI context** (instructions, constraints and verified question-and-query pairs aimed at agents) · **Price** (an optional internal charge) · **Extensibility** (custom properties and links out to an OpenAPI spec or an ontology IRI).

![The Open Data Contract Standard's own map of a contract's sections](assets/2026-12-06-2-fig-1.png)

*Figure 1: the sections the standard defines, and who reads them — producers and tools above, governance and consuming applications below. Source: Bitol (a Linux Foundation project), Open Data Contract Standard, [https://github.com/bitol-io/open-data-contract-standard](https://github.com/bitol-io/open-data-contract-standard) (Apache-2.0; the Bitol and LF AI & Data logos are the projects' marks).*

A quality rule is not prose. It is a metric, a threshold and a comparison — in the article's insurance example, fewer than 1% of `customer_name` values may be empty:

```yaml
quality:
  - rule: invalidValues
    property: customer_name
    mustBeLessThan: 0.01
```

That shape is what makes the promise checkable, and it has a property worth noticing before you write one:

```scala
val rows = 20
val empties = 1
val rate = empties.toDouble / rows
println(f"invalidValues(customer_name) = $empties/$rows = $rate%.4f")
println(f"rule mustBeLessThan 0.0100 -> ${if rate < 0.01 then "pass" else "FAIL"}")
println(f"smallest non-zero rate this table can report = ${1.0 / rows}%.4f")
```

```text
invalidValues(customer_name) = 1/20 = 0.0500
rule mustBeLessThan 0.0100 -> FAIL
smallest non-zero rate this table can report = 0.0500
```

A rate threshold has a granularity floor set by the row count: on 20 rows the only rates available are 0, 5%, 10%, so "below 1%" really means "zero defects". The rule is honest at 100,000 rows and a trap at twenty — which is why the article's other rule in the same contract is a minimum row count.

### Versioned, and what counts as breaking
The contract version is SemVer, so the question "may I ship this change?" becomes arithmetic over two schemas:

```scala
val v1 = Vector("customer_id", "customer_name", "last_updated_at")
val v2 = v1.filterNot(_ == "customer_name") :+ "loyalty_tier"
val removed = v1.toSet -- v2.toSet
val added = v2.toSet -- v1.toSet
println(s"removed: ${removed.mkString(",")}")
println(s"added:   ${added.mkString(",")}")
println(s"1.0.0 -> ${if removed.nonEmpty then "2.0.0 (major, breaking)" else "1.1.0 (minor)"}")
```

```text
removed: customer_name
added:   loyalty_tier
1.0.0 -> 2.0.0 (major, breaking)
```

Dropping a column removes a promise, so it is a major bump; adding one only adds a promise. The Data Contract CLI automates exactly this comparison with `datacontract breaking`, which is the step that turns "we think this is safe" into a build failure.

### Where it lives and how it is enforced
The contract sits in a Git repository beside the pipeline code, named after the dataset, the technology and the major version — `customers_pii_snowflake_v1.odcs.yaml` — with environments expressed as extra server entries rather than extra files. From there it is pushed through a pipeline of checks.

```mermaid
flowchart TD
  A["provider writes customers_snowflake_v1.odcs.yaml beside the pipeline code"] --> B["datacontract lint — is this a valid ODCS document?"]
  B --> C["datacontract breaking — compare the schema with the previous version"]
  C --> D["datacontract ci — run the quality rules against dev and staging data"]
  D --> E["datacontract test --server prod — nightly, against production"]
  E --> F["datacontract publish — push the contract to the marketplace"]
  F --> G["consumer or agent finds the dataset and requests an access agreement"]
  G --> H["provider approves; the consumer reads under the contract's terms"]
```

*Figure 2: the contract's life, from a file in Git to an approved reader. Source: the workflow and commands described in Simon Harrer and Arif Wider, "Data Contracts", 18 November 2026, https://martinfowler.com/articles/data-contracts.html*

The nightly production run is what produces a trust signal a stranger can read — the article's example is a dataset showing that freshness was met on 29 of the last 30 days (Harrer and Wider, *Data Contracts*, 18 November 2026, https://martinfowler.com/articles/data-contracts.html). Access itself is a bilateral **access agreement** approved by the provider; the authors note that the standard for those, OAAS, is still only an RFC, so this part is unfinished.

### Why agents raise the stakes
A human who meets a column called `premium_amount` holding `149900` asks someone. An agent does not.

> "Data contracts break that loop by giving agents the explicit metadata they would otherwise have to guess."
>
> — Simon Harrer and Arif Wider, *Data Contracts*, 18 November 2026, https://martinfowler.com/articles/data-contracts.html

```mermaid
sequenceDiagram
  participant Ag as agent
  participant T as policies table
  participant C as data contract
  Ag->>T: SELECT premium_amount FROM policies
  T-->>Ag: 149900
  Note over Ag: with no contract the unit is a guess — reports 149900 EUR
  Ag->>C: read schema, description and AI context
  C-->>Ag: premium_amount is in cents, divide by 100
  Ag->>T: SELECT premium_amount / 100 FROM policies
  T-->>Ag: 1499.00
```

*Figure 3: the same query twice — the contract's AI-context field is what turns a plausible wrong answer into a right one. Source: the premiums-in-cents example in Simon Harrer and Arif Wider, "Data Contracts", 18 November 2026, https://martinfowler.com/articles/data-contracts.html*

This is why the prose fields stop being decoration: a vague description used to cost a reader ten minutes, and now it produces a wrong number at machine speed. The same leverage runs the other way, which is the honest counterweight — an outdated contract is acted on by an agent exactly as confidently as a correct one.

### The trade-off
The costs are named plainly:

> "Writing a data contract is the easy part; living with it is where teams succeed or fail."
>
> — Simon Harrer and Arif Wider, *Data Contracts*, 18 November 2026, https://martinfowler.com/articles/data-contracts.html

> "That's why you should not introduce data contracts for all the data in your company."
>
> — Simon Harrer and Arif Wider, *Data Contracts*, 18 November 2026, https://martinfowler.com/articles/data-contracts.html

Write them for interfaces between teams, start where the pain already is, and expect a culture argument: contracts move the burden of breakage onto providers who are measured on features, and they expose datasets that turn out to have no owner at all. On evidence, be clear-eyed. The standard has traction — the article reports that ODCS "has over 1000 stars" on GitHub, the Thoughtworks Technology Radar places it in Adopt ("We're placing ODCS in Adopt as a sensible default for teams building data products", Thoughtworks Technology Radar vol. 35, 4 November 2026, https://www.thoughtworks.com/radar/languages-and-frameworks/open-data-contract-standard-odcs), and the Data Contract CLI has "over 1 million downloads per month" with a Trial rating dated November 2025 (Harrer and Wider, *Data Contracts*, 18 November 2026, https://martinfowler.com/articles/data-contracts.html). But the article runs no controlled study: its evidence is worked examples and practitioner experience, and its claim that contracts will become for data what OpenAPI became for REST is a forecast, not a finding.

## Lab
**The question:** on a real table, what does a contract actually catch — and which consumer breaks when the provider adds one harmless column?

### Step 1 — the setup
Twenty `customers` rows are embedded in the source with the contract's three rules beside them: the empty-name rate must be below 1%, the row count must exceed a minimum, and every row's `last_updated_at` must be within 24 hours of the check time. The article's rule is `mustBeGreaterThan: 100000`; I keep its shape and scale the threshold down by 6,250× to **16 rows**, so that a readable dataset can still exercise it. The clock is pinned to `2026-12-06T09:00:00Z` so the output is reproducible.

### Step 2 — evaluate every rule, then show the guilty rows
Each rule is reduced to a measured value, a threshold and a comparison, printed as a table. Aggregates alone would tell you *that* something is wrong, so the program then prints one line per offending row with the clause it violates.

### Step 3 — add `loyalty_tier` and run three consumers over the same table
The provider appends one column. Three consumers read the same rows: A projects two columns explicitly, B takes `SELECT *` into a fixed three-field tuple, C takes `SELECT *` and reads by column name. The program counts how many of the 20 rows each one parses before and after, and classifies the schema change the way `datacontract breaking` would.

The whole program:

```scala
// file: Lab.scala
import java.time.{Duration, Instant}

// ---------------------------------------------------------------- the data
// The `customers` table as the provider ships it today, schema version 1.0.0.
val headerV1 = Vector("customer_id", "customer_name", "last_updated_at")
val rowsV1: Vector[Vector[String]] = Vector(
  Vector("c01", "Olena Kravets",    "2026-12-06T08:40:00Z"),
  Vector("c02", "Marko Danylenko",  "2026-12-06T07:15:00Z"),
  Vector("c03", "Iryna Bondar",     "2026-12-06T06:00:00Z"),
  Vector("c04", "Petro Shevchuk",   "2026-12-06T03:30:00Z"),
  Vector("c05", "Anna Lysenko",     "2026-12-06T00:00:00Z"),
  Vector("c06", "Dmytro Kovalenko", "2026-12-05T22:30:00Z"),
  Vector("c07", "Sofia Marchenko",  "2026-12-05T20:00:00Z"),
  Vector("c08", "Taras Hnatiuk",    "2026-12-05T18:45:00Z"),
  Vector("c09", "Nadiia Tkachenko", "2026-12-05T16:00:00Z"),
  Vector("c10", "Yurii Melnyk",     "2026-12-05T14:30:00Z"),
  Vector("c11", "Oksana Pavlenko",  "2026-12-05T13:00:00Z"),
  Vector("c12", "",                 "2026-12-05T11:30:00Z"),
  Vector("c13", "Bohdan Zhuk",      "2026-12-05T10:15:00Z"),
  Vector("c14", "Kateryna Sydor",   "2026-12-05T09:30:00Z"),
  Vector("c15", "Andrii Romanenko", "2026-12-05T08:00:00Z"),
  Vector("c16", "Liudmyla Savchuk", "2026-12-05T15:00:00Z"),
  Vector("c17", "Serhii Boiko",     "2026-12-04T22:00:00Z"),
  Vector("c18", "Maryna Didenko",   "2026-12-06T02:00:00Z"),
  Vector("c19", "Vitalii Ostapchuk","2026-12-05T21:00:00Z"),
  Vector("c20", "Halyna Prokopenko","2026-12-03T07:30:00Z")
)

// ------------------------------------------------------------ the contract
// customers_snowflake_v1.odcs.yaml, transcribed into code.
val maxEmptyNameRate = 0.01   // quality: mustBeLessThan 0.01 on invalidValues(customer_name)
val minRowCount      = 16     // quality: mustBeGreaterThan 100000, scaled down by 6250
val maxAgeHours      = 24.0   // sla: latency 24 h on customers.last_updated_at
val checkedAt        = Instant.parse("2026-12-06T09:00:00Z")

def col(header: Vector[String], row: Vector[String], name: String): Option[String] =
  val i = header.indexOf(name)
  if i >= 0 && i < row.length then Some(row(i)) else None

def ageHours(ts: String): Double =
  Duration.between(Instant.parse(ts), checkedAt).toMinutes.toDouble / 60.0

case class RuleResult(name: String, measured: String, threshold: String, pass: Boolean)

@main def lab(): Unit =
  // ---------------------------------------------------------- Step 2: rules
  val names   = rowsV1.map(r => col(headerV1, r, "customer_name").getOrElse(""))
  val empties = names.count(_.trim.isEmpty)
  val rate    = empties.toDouble / rowsV1.length
  val ages    = rowsV1.map(r => ageHours(col(headerV1, r, "last_updated_at").get))
  val worst   = ages.max

  val results = Vector(
    RuleResult("quality.invalidValues(name)", f"$rate%.4f",
               f"< $maxEmptyNameRate%.4f", rate < maxEmptyNameRate),
    RuleResult("quality.rowCount", f"${rowsV1.length}%d",
               f"> $minRowCount%d", rowsV1.length > minRowCount),
    RuleResult("sla.latency(last_updated_at) h", f"$worst%.1f",
               f"<= $maxAgeHours%.1f", worst <= maxAgeHours)
  )

  println("=== contract: customers_snowflake_v1.odcs.yaml, version 1.0.0 ===")
  println(f"${"rule"}%-34s ${"measured"}%10s ${"threshold"}%12s   verdict")
  results.foreach(r =>
    println(f"${r.name}%-34s ${r.measured}%10s ${r.threshold}%12s   ${if r.pass then "pass" else "FAIL"}")
  )
  println(f"contract verdict: ${if results.forall(_.pass) then "PASS" else "FAIL"}%s " +
          f"(${results.count(_.pass)}%d of ${results.length}%d rules met)")

  println()
  println("=== rows that break a rule ===")
  println(f"${"row"}%-5s ${"customer_name"}%-18s ${"last_updated_at"}%-22s ${"age_h"}%7s   broken rule")
  rowsV1.zip(ages).foreach { (r, age) =>
    val name = col(headerV1, r, "customer_name").getOrElse("")
    val ts   = col(headerV1, r, "last_updated_at").get
    val bad  = Vector(
      if name.trim.isEmpty then Some("quality.invalidValues(name)") else None,
      if age > maxAgeHours then Some("sla.latency") else None
    ).flatten
    if bad.nonEmpty then
      val shown = if name.isEmpty then "<empty>" else name
      println(f"${r(0)}%-5s $shown%-18s $ts%-22s $age%7.1f   ${bad.mkString(" + ")}")
  }

  println()
  println("=== per-row age, for the chart ===")
  println(rowsV1.map(_(0)).mkString(","))
  println(ages.map(a => f"$a%.1f").mkString(","))

  // ------------------------------------------- Step 3: the provider adds a column
  val headerV2 = headerV1 :+ "loyalty_tier"
  val tiers    = Vector("gold", "silver", "bronze")
  val rowsV2   = rowsV1.zipWithIndex.map((r, i) => r :+ tiers(i % 3))

  // three consumers of the same table
  def explicitProjection(h: Vector[String], r: Vector[String]): Either[String, String] =
    for
      id   <- col(h, r, "customer_id").toRight("missing customer_id")
      name <- col(h, r, "customer_name").toRight("missing customer_name")
    yield s"$id/$name"

  def starPositional(h: Vector[String], r: Vector[String]): Either[String, String] =
    r match
      case Vector(id, name, ts) => Right(s"$id/$name/$ts")
      case other                => Left(s"expected 3 columns, got ${other.length}")

  def starByName(h: Vector[String], r: Vector[String]): Either[String, String] =
    col(h, r, "customer_id").map(id => s"$id (+${h.length - 1} attrs)").toRight("no customer_id")

  val consumers = Vector(
    ("A: SELECT customer_id, customer_name", explicitProjection),
    ("B: SELECT * -> 3-field tuple",         starPositional),
    ("C: SELECT * -> read by name",          starByName)
  )

  println()
  println("=== Step 3: provider adds loyalty_tier (schema 1.0.0 -> 2.0.0?) ===")
  println(s"header v1: ${headerV1.mkString(", ")}")
  println(s"header v2: ${headerV2.mkString(", ")}")
  println()
  println(f"${"consumer"}%-38s ${"ok v1"}%6s ${"ok v2"}%6s   first error on v2")
  consumers.foreach { (label, f) =>
    val ok1 = rowsV1.count(r => f(headerV1, r).isRight)
    val ok2 = rowsV2.count(r => f(headerV2, r).isRight)
    val err = rowsV2.map(r => f(headerV2, r)).collectFirst { case Left(e) => e }.getOrElse("-")
    println(f"$label%-38s $ok1%6d $ok2%6d   $err")
  }

  val removed = headerV1.toSet -- headerV2.toSet
  val added   = headerV2.toSet -- headerV1.toSet
  println()
  println(s"columns removed: ${if removed.isEmpty then "none" else removed.mkString(",")}")
  println(s"columns added:   ${if added.isEmpty then "none" else added.mkString(",")}")
  println(s"datacontract breaking: ${if removed.nonEmpty then "BREAKING (major)" else "additive (minor)"}")
```

Run it with `python3 dojo/engine/run_lab.py 2026-12-06-2` (or `scala Lab.scala` locally). Real output:

```text
=== contract: customers_snowflake_v1.odcs.yaml, version 1.0.0 ===
rule                                 measured    threshold   verdict
quality.invalidValues(name)            0.0500     < 0.0100   FAIL
quality.rowCount                           20         > 16   pass
sla.latency(last_updated_at) h           73.5      <= 24.0   FAIL
contract verdict: FAIL (1 of 3 rules met)

=== rows that break a rule ===
row   customer_name      last_updated_at          age_h   broken rule
c12   <empty>            2026-12-05T11:30:00Z      21.5   quality.invalidValues(name)
c15   Andrii Romanenko   2026-12-05T08:00:00Z      25.0   sla.latency
c17   Serhii Boiko       2026-12-04T22:00:00Z      35.0   sla.latency
c20   Halyna Prokopenko  2026-12-03T07:30:00Z      73.5   sla.latency

=== per-row age, for the chart ===
c01,c02,c03,c04,c05,c06,c07,c08,c09,c10,c11,c12,c13,c14,c15,c16,c17,c18,c19,c20
0.3,1.8,3.0,5.5,9.0,10.5,13.0,14.3,17.0,18.5,20.0,21.5,22.8,23.5,25.0,18.0,35.0,7.0,12.0,73.5

=== Step 3: provider adds loyalty_tier (schema 1.0.0 -> 2.0.0?) ===
header v1: customer_id, customer_name, last_updated_at
header v2: customer_id, customer_name, last_updated_at, loyalty_tier

consumer                                ok v1  ok v2   first error on v2
A: SELECT customer_id, customer_name       20     20   -
B: SELECT * -> 3-field tuple               20      0   expected 3 columns, got 4
C: SELECT * -> read by name                20     20   -

columns removed: none
columns added:   loyalty_tier
datacontract breaking: additive (minor)
```

### Reading the output

**Block 1 — the rule table.** `rule` is the contract clause; `measured` is what this run of the data actually produced; `threshold` is the promise as written in the contract; `verdict` is the comparison. For the two quality rules, lower-is-better on the empty-name rate and higher-is-better on the row count; for the SLA, lower-is-better on age.

| rule | measured | threshold | verdict |
|---|---|---|---|
| quality.invalidValues(name) | 0.0500 | < 0.0100 | FAIL |
| quality.rowCount | 20 | > 16 | pass |
| sla.latency(last_updated_at) h | 73.5 | <= 24.0 | FAIL |

Trace the first one with digits: one row (`c12`) has an empty `customer_name`, the table has 20 rows, so the measured rate is 1 ÷ 20 = 0.0500. The threshold is 0.0100. 0.0500 is not less than 0.0100, so the rule fails — and note that with 20 rows no non-zero rate could ever have passed, because the smallest step this table can express is 1/20 = 0.0500. The SLA number is a maximum, not a mean: `c20` was last updated at `2026-12-03T07:30:00Z`, the check ran at `2026-12-06T09:00:00Z`, and the gap is 3 days and 1.5 hours = 72 + 1.5 = 73.5 hours, against a 24.0-hour promise.

**Verdict:** the contract fails 2 of its 3 rules, and it fails them on *this data today* — nothing about the pipeline's code changed. A schema check alone would have reported everything green.

**Block 2 — the guilty rows.** `age_h` is each row's distance from the check time in hours; `broken rule` names the clause it violates. Four of twenty rows are implicated, and they are not the same four for both rules: `c12` is fresh (21.5 h) but nameless, while `c15`, `c17` and `c20` are named but stale. Reporting only the aggregate would have hidden that the two failures have different causes and probably different owners.

![Per-row freshness against the 24-hour SLA](assets/2026-12-06-2-chart-1.png)

*Figure 4: every row's age against the contract's 24-hour latency promise; three bars cross the line, and one of them by a factor of three. Generated from the lab output above with `python3 dojo/engine/chart.py dojo/lessons/assets/2026-12-06-2-chart-1.json`.*

**Verdict:** the SLA breach is not a uniform lag — it is a small tail (c15, c17, c20) pulling the maximum to 73.5 h while the median row sits near 15 h. A freshness promise written as a maximum fails on the tail; one written as an average would have passed and lied.

**Block 3 — three consumers, one new column.** `ok v1` and `ok v2` are the number of rows each consumer parsed successfully, out of 20, before and after the provider appended `loyalty_tier`. Higher is better; 20 means nothing broke.

| consumer | ok v1 | ok v2 | first error on v2 |
|---|---|---|---|
| A: SELECT customer_id, customer_name | 20 | 20 | — |
| B: SELECT * → 3-field tuple | 20 | 0 | expected 3 columns, got 4 |
| C: SELECT * → read by name | 20 | 20 | — |

![Rows parsed by each consumer before and after the column was added](assets/2026-12-06-2-chart-2.png)

*Figure 5: the additive change costs consumer B all 20 rows and the other two nothing. Generated from the lab output above with `python3 dojo/engine/chart.py dojo/lessons/assets/2026-12-06-2-chart-2.json`.*

**Verdict:** `datacontract breaking` is right that appending a column is additive — no promise was withdrawn, so `1.0.0 → 1.1.0`. Consumer B still goes from 20 to 0, because it relied on something the contract never promised: the *arity* of `SELECT *`. The contract did not break; B's assumption did, and the contract is what lets you say which.

### Cause → consequence

1. **Cause.** A consumer reads a dataset with no stated interface, so every observable property of the table — column count, column order, the absence of empty names, how fresh the newest row happens to be — becomes an implicit promise.
2. **Mechanism.** The provider changes something he never promised (appends `loyalty_tier`) or fails at something he never promised in writing (lets three rows go 25–73.5 hours stale). Nothing in his build turns red, because there is no written promise to test against.
3. **Consequence.** Breakage surfaces downstream, at read time: consumer B parses 0 of 20 rows, and the stale rows are consumed as current by whoever did not think to check. The team that discovers it is not the team that can fix it.
4. **In practice.** Write the contract for the dataset your team hands to another team, put `lint`, `breaking` and `ci` in that pipeline, and state the two promises a consumer actually leans on: the named columns he may project, and the freshness maximum he may assume. Everything you do not write down, he will assume anyway — and an agent will assume it faster, and far more confidently, than you can correct him.

## Self-check
1. The contract's rule is `invalidValues(customer_name) mustBeLessThan 0.01`, and the lab's table of 20 rows measured 0.0500. Why would adding this rule to a 20-row table be a design error even if the data were perfect today? <details><summary>Answer</summary>A rate threshold can only be expressed at the granularity the row count allows. With 20 rows the possible rates are 0, 0.05, 0.10, …, so "below 1%" collapses into "exactly zero bad rows": the rule is stricter than it reads, and the first single defect produces a 5% measurement and a hard failure. The article's own example pairs the rate rule with a `mustBeGreaterThan` row-count rule for exactly this reason — the rate only means what it says above a certain volume.</details>
2. Appending `loyalty_tier` was classified `additive (minor)` by the breaking-change check, yet consumer B parsed 0 of 20 rows afterwards. Is the classification wrong? <details><summary>Answer</summary>No. The classification is about promises, not about outcomes. No column was removed, no type changed, so nothing the contract promised was withdrawn and `1.0.0 → 1.1.0` is correct. Consumer B broke because it depended on the arity of `SELECT *`, which the contract never promised. That is the point of having the contract: it converts "who broke it?" from an argument into a lookup — the provider kept the interface, the consumer read outside it.</details>
3. The article says agents treat every value as truth and cannot ask the owner. What does that imply about the *prose* fields of a contract — description, usage, limitations — compared with the era when only humans read them? <details><summary>Answer</summary>They stop being documentation and become executable input. A human who reads a vague description asks a colleague or notices that a number looks odd; an agent reads it literally, acts at machine speed, and produces a confidently wrong result — the premiums-in-cents example turns into a 100× error. The corollary is symmetric and uncomfortable: an outdated or sloppy contract is now a defect with the same reach as bad data, because the agent trusts it exactly as much as a correct one.</details>

## Sources
- [Data Contracts](https://martinfowler.com/articles/data-contracts.html) — Simon Harrer and Arif Wider, martinfowler.com, 18 November 2026 — the subject of the lesson: the definition and six properties, the ODCS section walk-through, the insurance worked example (empty-name rate, row count, 24-hour freshness, pricing), the `datacontract` command pipeline, the agent argument and the cost section; note the authors' AI-assistance statement and Harrer's role at Entropy Data, a vendor in this space (accessed 2026-12-06).
- [Open Data Contract Standard (ODCS)](https://github.com/bitol-io/open-data-contract-standard) — Bitol, a Linux Foundation project, Apache-2.0 — the standard itself: its one-sentence self-description, version 3.2.0, and the sections diagram reproduced as Figure 1 (accessed 2026-12-06).
- [Thoughtworks Technology Radar — Open Data Contract Standard (ODCS)](https://www.thoughtworks.com/radar/languages-and-frameworks/open-data-contract-standard-odcs) — Thoughtworks, vol. 35, 4 November 2026 — independent confirmation of the Adopt rating the article cites (accessed 2026-12-06).

## Next on this track
Fresh lessons sit outside the ladder; next on Software architecture & design: **DDD basics I — ubiquitous language and bounded contexts** (rung 7 of 20, Intermediate).
