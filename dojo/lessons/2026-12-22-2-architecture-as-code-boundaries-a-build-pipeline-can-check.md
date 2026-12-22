---
id: 2026-12-22-2
date: 2026-12-22
day: 61
slot: fresh
track: fresh
domain: architecture
rung: null
level: I
title: 'Architecture as code: boundaries a build pipeline can check'
est_min: 25
files_to: 25-software-architecture
status: sent
sent_at: 2026-12-22T07:36:08Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources: []
---

# Architecture as code: boundaries a build pipeline can check

> Fresh · Software architecture & design · Intermediate · ~25 min · from today's feeds

## Why this matters
You now own boundaries from two sides: as a Product Owner you decide which team may talk to which system, and as a heavy Claude Code user you review pull requests written by an agent that has never seen your architecture diagram. Both jobs fail the same way — the agreed shape of the system lives in a picture that nothing can execute, so nothing notices when the code stops matching it. On 11 December 2026 InfoQ published Akshar Prabhu Desai's *Architecture as Code for the Agentic AI Era: Lessons from FINOS CALM* (reviewed by Rafał Gancarz), which argues that an architecture should be a versioned JSON document a CI job can reject, and shows the mechanism end to end.

## Primer
Five minutes of ground before the main body, so nothing below rests on a term you have not been given here.

**What an architecture description is for.** An architecture description answers questions the source code answers badly: which components exist, who owns each one, who is allowed to call whom, and what rules those calls must obey. It is normally drawn — boxes for services, arrows for calls — and the drawing is approved once, then filed in a wiki. The drawing's job is coordination: a reviewer, a new joiner or an auditor reads it instead of reading forty repositories.

**What a bounded-context boundary is.** Your last passed rung on this ladder, *DDD basics I — ubiquitous language and bounded contexts* (architecture-07), introduced the bounded context: a region of the system inside which one model and one vocabulary hold without qualification. `Payment` inside the payments context means an authorised money movement with its own invariants; `Payment` inside the ledger context means a posted accounting entry. The **boundary** is the line those two meanings must not cross silently: a call that leaves one context and enters another is a translation, and it is also where ownership, trust and compliance change hands. That is why cross-boundary calls carry obligations (encryption, authentication, contracts) that calls inside a context do not.

**What drift is.** Drift is the gap that opens between the description and the running system. Nobody drifts on purpose: a team adds a cache, a service starts calling a second database, an agent wires a new client in to make a test pass. Each change lands in source code or infrastructure templates; none of them lands in the drawing, because the drawing has no place to land in and no process that fails when it is wrong.

**What JSON Schema is and what validation means.** JSON Schema is a standard for writing a *schema* — itself a JSON document — that says what a valid JSON document looks like: which properties are required, what type each one has, which values are allowed, and which combinations are forbidden. **Validation** is the mechanical act of running a validator (a program) over a pair — your document and the schema — which answers *valid* or *invalid*, and on *invalid* names the exact JSON path and the keyword that failed. The current dialect is Draft 2020-12. The point for this lesson: validation is a total, deterministic function over data. A picture is not data, so no such function exists for it.

The two rungs ahead on this ladder — *DDD basics II — entities, value objects and aggregates* (architecture-08) and *Documenting architecture I — the C4 model* (architecture-09) — are what this lesson sits above; nothing below needs them.

## The idea

### A drawing is an artefact nobody can execute

The article's complaint is not that architects draw badly. It is that a drawing has no lifecycle:

> "The diagram starts rotting the day after approval."
> — Akshar Prabhu Desai, *Architecture as Code for the Agentic AI Era: Lessons from FINOS CALM*, InfoQ, 11 December 2026, https://infoq.com/articles/architecture-as-code-finos-calm

Rot alone would be survivable — documentation ages everywhere. The structural problem is the one the author states next: "a build pipeline cannot validate a picture." A test suite can fail, a linter can fail, a type checker can fail. A PNG in Confluence has no failure mode, so the only thing standing between your system and a boundary violation is a human who happens to remember the drawing.

### CALM: the architecture as data

FINOS CALM (Common Architecture Language Model) is the worked example. In the article's words, "CALM defines software architecture as structured JSON documents validated by JSON Schema" — Draft 2020-12 — kept in Git next to the application code, with Spectral lint rules on top. A model has five kinds of element: **nodes**, **relationships**, **flows**, **controls**, and **metadata / ADRs**.

That is not marketing: it is literally the shape of the published meta-schema. The root object of `core.json` in the CALM schema repository declares exactly those properties:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://calm.finos.org/release/1.4/meta/core.json",
  "title": "Common Architecture Language Model (CALM) Vocab",
  "type": "object",
  "properties": {
    "nodes": { "type": "array", "items": { "$ref": "#/defs/node" } },
    "relationships": { "type": "array", "items": { "$ref": "#/defs/relationship" } },
    "metadata": { "$ref": "#/defs/metadata" },
    "controls": { "$ref": "control.json#/defs/controls" },
    "flows": { "type": "array", "items": { "$ref": "flow.json#/defs/flow" } },
    "adrs": { "type": "array", "items": { "type": "string" } }
  }
}
```

A node is required to carry `unique-id`, `node-type`, `name` and `description`; a relationship is required to carry `unique-id` and a `relationship-type` that is exactly one of `interacts`, `connects`, `deployed-in`, `composed-of` or `options` (finos/calm-schema, `schema/core.json`, release 1.4). Those `required` and `oneOf` keywords are the whole trick: they are the parts of the drawing a machine can now refuse.

```mermaid
flowchart TD
  D["architecture document (JSON)"] --> N["nodes[]"]
  D --> R["relationships[]"]
  D --> C["controls"]
  D --> X["flows[], metadata, adrs[]"]
  N --> NR["required: unique-id, node-type, name, description"]
  R --> RR["required: unique-id, relationship-type"]
  R --> RT["relationship-type is one of: interacts, connects, deployed-in, composed-of, options"]
  C --> CD["each control: description + requirements[]"]
  CD --> CR["each requirement: requirement-url, plus config or config-url"]
```
*Figure 1: the shape of a CALM document, read off the published meta-schema. Adapted from FINOS CALM Schema, `schema/core.json` and `schema/control.json` (Apache-2.0), https://raw.githubusercontent.com/finos/calm-schema/main/schema/core.json*

### Controls: policy that is itself a schema

The element that makes this more than a drawing-in-JSON is **controls**. A control requirement is published as its own JSON Schema; an architecture then attaches a control *configuration* that is validated against that requirement. The published `control.json` makes the contract explicit — every control needs a `description` and a `requirements` array, and every requirement needs a `requirement-url` plus either an inline `config` or a `config-url`:

```json
"control-detail": {
  "type": "object",
  "properties": {
    "requirement-url": { "type": "string" },
    "config-url": { "type": "string" },
    "config": { "type": "object" }
  },
  "required": ["requirement-url"],
  "oneOf": [{ "required": ["config-url"] }, { "required": ["config"] }]
}
```

The article's compliant example attaches exactly that to a payment database connection:

```json
"controls": {
    "tls-encryption": {
      "description": "Enforce TLS 1.3 with mutual authentication for payment database connections",
      "requirements": [
        { "requirement-url": "../controls/tls-requirement.json",
          "config": { "min-tls-version": "1.3", "mutual-tls": true } }
      ]
    }
}
```

Once policy is a value in a document, "TLS 1.3 or better" stops being a sentence in a standards page and becomes a comparison. Written out, it is four lines:

```scala
def ver(s: String): (Int, Int) =
  val p = s.split('.').map(_.toInt)
  (p(0), p.lift(1).getOrElse(0))

def meets(actual: String, min: String): Boolean =
  Ordering[(Int, Int)].gteq(ver(actual), ver(min))

for v <- List("1.2", "1.3", "1.4") do
  println(s"min-tls-version $v -> ${meets(v, "1.3")}")
```

```text
min-tls-version 1.2 -> false
min-tls-version 1.3 -> true
min-tls-version 1.4 -> true
```

`1.2` is rejected and `1.3` accepted by comparing `(1,2)` against `(1,3)` as a tuple, not by string equality — so a future `1.4` passes without anyone editing the rule. This is the shape every control check takes: a value from the document, a value from the policy, one total function.

### Three layers, so the rule and the instance are separate files

CALM separates three things that teams usually tangle. The **core meta-schema** (`core.json`, `control.json`, …) defines the vocabulary and is published by FINOS. A central **`.pattern.json`** encodes one organisation's rules — "every cross-boundary connection carries a `tls-encryption` control" — and is owned by whoever owns policy. A per-team **`.architecture.json`** describes one system and is owned by that team. Your team's file is validated against the organisation's pattern, which is validated against the core schema.

Because the boundary itself is now a property of data, deciding whether a relationship crosses one is a predicate, not a judgement call:

```scala
val context = Map("payments-api" -> "payments",
  "payments-db" -> "platform-data", "payments-cache" -> "payments")

def crosses(s: String, d: String): Boolean = context(s) != context(d)

println(s"payments-api -> payments-db   crosses: ${crosses("payments-api", "payments-db")}")
println(s"payments-api -> payments-cache crosses: ${crosses("payments-api", "payments-cache")}")
```

```text
payments-api -> payments-db   crosses: true
payments-api -> payments-cache crosses: false
```

The same call shape gets different obligations depending only on where the two endpoints sit. A cache call inside the payments context is unremarkable; the database call leaves the context and must therefore be governed. No reviewer had to notice that.

And the first obligation is simply presence — the cheapest and most common failure:

```scala
val controls = Map("tls-encryption" ->
  Map("min-tls-version" -> "1.2", "mutual-tls" -> "true"))

println(s"tls-encryption present: ${controls.contains("tls-encryption")}")
println(s"audit-logging present:  ${controls.contains("audit-logging")}")
```

```text
tls-encryption present: true
audit-logging present:  false
```

Two distinct failure modes fall out of that pair, and they are exactly the two the article demonstrates: a required `controls` block that is missing altogether, and a control that is present but configured below the policy (TLS settings weaker than required). The second is the dangerous one — on a diagram both links look identical.

### The gate

The CLI turns the layers into one command. The article's own table describes `calm validate` as the step that "Validates that an Architecture obeys both the core CALM schema and the organization's Pattern", alongside the Spectral lint rules. Running it by hand is a habit; running it on every pull request is a control. The author is blunt about the cost of that step:

> "A minimal GitHub Actions gate takes less than fifteen lines of YAML:"
> — Akshar Prabhu Desai, *Architecture as Code for the Agentic AI Era: Lessons from FINOS CALM*, InfoQ, 11 December 2026, https://infoq.com/articles/architecture-as-code-finos-calm

The workflow in the article triggers `on: pull_request`, checks the repository out, sets up Node 24, and runs the CALM CLI through `npx` with the pattern file, the architecture file and pretty-printed output. Diagrams are then **generated from** the JSON model rather than maintained beside it, so the picture cannot disagree with the thing that was checked.

```mermaid
flowchart TD
  A["payments.architecture.json (owned by the team)"] --> V["calm validate"]
  P["payments.pattern.json (owned by the organisation)"] --> V
  M["CALM meta-schema: core.json, control.json"] --> V
  Q["tls-requirement.json (the control requirement schema)"] --> V
  V --> S["Spectral lint rules"]
  S --> G{"every rule passes?"}
  G -->|yes| OK["PR gate green; diagram regenerated from the JSON"]
  G -->|no| NO["PR gate red; names the relationship and the rule that failed"]
```
*Figure 2: the mechanism — three layers of JSON meet in one command, and the command is wired to the pull request. Source: drawn from the workflow described in Akshar Prabhu Desai, InfoQ, 11 December 2026, https://infoq.com/articles/architecture-as-code-finos-calm*

### Why agents sharpen this

An agent writing code sees the files it opened. The article's argument is that this is precisely the blind spot: "Unaware of broader system boundaries, agents optimize locally", duplicating services or introducing connections nobody approved. A machine-readable model is a compact map an agent can read *before* it writes, so a boundary violation is caught locally instead of surfacing as a large pull request you have to argue with.

### The sharp edges

The author does not oversell it:

> "CALM is still a relatively new specification and has a few sharp edges worth noting:"
> — Akshar Prabhu Desai, *Architecture as Code for the Agentic AI Era: Lessons from FINOS CALM*, InfoQ, 11 December 2026, https://infoq.com/articles/architecture-as-code-finos-calm

The four he names: authoring the schemas up front is real work and leans on advanced JSON Schema keywords, so the learning curve is steep; automated detection of drift between code and model is still maturing; the ecosystem is young, with experimental packages and cross-repository reference conventions still being tightened; and for a prototype with a handful of services the ceremony is not worth it. Read that as a sizing rule, not a disclaimer: this pays where boundaries are owned by different teams and someone will eventually ask you to prove a control was enforced.

## Lab

**The question this lab answers:** given one payments architecture that looks perfectly reasonable as a drawing, how many of its connections does a machine-checkable pattern reject, and for which reason each?

Everything is Scala 3 with the standard library only — no JSON library, so the document is modelled as case classes and `Map`s, which is all a validator needs. Save the program as `Lab.scala` and run it with `scala Lab.scala`.

### Step 1 — the system, as the drawing shows it

Six components in five bounded contexts, five connections:

| connection | from (context) | to (context) | what the drawing shows |
|---|---|---|---|
| `rel-web-to-payments` | web-client (channel) | payments-api (payments) | HTTPS from the browser |
| `rel-pay-to-db` | payments-api (payments) | payments-db (platform-data) | the payments database, run by the data platform team |
| `rel-pay-to-ledger` | payments-api (payments) | ledger-api (ledger) | posting entries to the ledger |
| `rel-pay-to-fraud` | payments-api (payments) | fraud-api (fraud) | scoring a payment for fraud |
| `rel-pay-to-cache` | payments-api (payments) | payments-cache (payments) | an internal cache |

Four of the five leave the payments context. The organisation's pattern says: **every connection that crosses a bounded-context boundary must carry a `tls-encryption` control, pointing at `../controls/tls-requirement.json`, configured with `min-tls-version` ≥ 1.3 and `mutual-tls: true`.** Connections inside one context are exempt.

### Step 2 — the architecture, the pattern and the validator in one program

```scala
// file: Lab.scala
// A CALM-shaped architecture, a pattern of organisational rules, and a validator.

case class Ctl(requirementUrl: String, config: Map[String, String])
case class Rel(id: String, src: String, dst: String, controls: Map[String, Ctl])
case class Arch(name: String, context: Map[String, String], rels: List[Rel])
case class Check(rel: String, rule: String, ok: Boolean, detail: String)

// ---- the organisation's pattern (the rules a .pattern.json would encode) ----
val ReqUrl = "../controls/tls-requirement.json"
val MinTls = "1.3"

def ver(s: String): (Int, Int) =
  val p = s.split('.').map(_.toInt)
  (p(0), p.lift(1).getOrElse(0))

def meets(actual: String, min: String): Boolean =
  Ordering[(Int, Int)].gteq(ver(actual), ver(min))

def crosses(a: Arch, r: Rel): Boolean = a.context(r.src) != a.context(r.dst)

def checksFor(a: Arch, r: Rel): List[Check] =
  r.controls.get("tls-encryption") match
    case None =>
      List(Check(r.id, "control-present", false, "no tls-encryption control block"))
    case Some(c) =>
      val tls = c.config.getOrElse("min-tls-version", "none")
      val mtl = c.config.getOrElse("mutual-tls", "none")
      List(
        Check(r.id, "control-present", true, "tls-encryption present"),
        Check(r.id, "requirement-url", c.requirementUrl == ReqUrl, c.requirementUrl),
        Check(r.id, "min-tls-version", tls != "none" && meets(tls, MinTls), s"$tls vs >= $MinTls"),
        Check(r.id, "mutual-tls", mtl == "true", s"mutual-tls=$mtl")
      )

def category(c: Check): String = c.rule match
  case "control-present" => "missing-control"
  case "min-tls-version" => "weak-tls-version"
  case "mutual-tls"      => "mutual-tls-off"
  case _                 => "wrong-requirement-url"

def pad(s: String, n: Int): String = if s.length >= n then s else s + " " * (n - s.length)

def report(a: Arch): (Int, Int, Int, Map[String, Int]) =
  println(s"=== calm validate ${a.name} ===")
  println(pad("relationship", 24) + pad("boundary", 24) + pad("cross", 6) +
          pad("ctl", 5) + pad("tls", 6) + pad("mtls", 6) + "result")
  var checks = List.empty[Check]
  var cross = 0
  for r <- a.rels do
    val b = s"${a.context(r.src)}>${a.context(r.dst)}"
    if !crosses(a, r) then
      println(pad(r.id, 24) + pad(b, 24) + pad("no", 6) + pad("-", 5) +
              pad("-", 6) + pad("-", 6) + "SKIP in-context")
    else
      cross += 1
      val cs = checksFor(a, r)
      checks = checks ++ cs
      val c = r.controls.get("tls-encryption")
      val tls = c.flatMap(_.config.get("min-tls-version")).getOrElse("-")
      val mtl = c.flatMap(_.config.get("mutual-tls")).getOrElse("-")
      val bad = cs.filterNot(_.ok)
      val res = if bad.isEmpty then "PASS" else "FAIL " + bad.map(category).mkString(",")
      println(pad(r.id, 24) + pad(b, 24) + pad("yes", 6) +
              pad(if c.isDefined then "yes" else "no", 5) +
              pad(tls, 6) + pad(mtl, 6) + res)
  println("-- checks run, rule by rule")
  for c <- checks do
    println("  " + pad(c.rel, 24) + pad(c.rule, 18) +
            (if c.ok then "ok   " else "FAIL ") + c.detail)
  val viol = checks.filterNot(_.ok)
  val byCat = viol.groupBy(category).view.mapValues(_.size).toMap
  println(s"summary ${a.name}: relationships=${a.rels.size} cross-boundary=$cross " +
          s"checks=${checks.size} violations=${viol.size}")
  val cats = List("missing-control", "weak-tls-version", "mutual-tls-off")
  println("  violations by category: " + cats.map(k => s"$k=${byCat.getOrElse(k, 0)}").mkString(" "))
  println()
  (cross, checks.size, viol.size, byCat)

val ctxV1 = Map(
  "web-client" -> "channel", "payments-api" -> "payments",
  "payments-cache" -> "payments", "payments-db" -> "platform-data",
  "ledger-api" -> "ledger", "fraud-api" -> "fraud")

val strongTls = Ctl(ReqUrl, Map("min-tls-version" -> "1.3", "mutual-tls" -> "true"))

val v1 = Arch("v1-drawn-from-the-diagram", ctxV1, List(
  Rel("rel-web-to-payments", "web-client", "payments-api",
      Map("tls-encryption" -> strongTls)),
  Rel("rel-pay-to-db", "payments-api", "payments-db",
      Map("tls-encryption" -> Ctl(ReqUrl,
        Map("min-tls-version" -> "1.2", "mutual-tls" -> "true")))),
  Rel("rel-pay-to-ledger", "payments-api", "ledger-api", Map.empty),
  Rel("rel-pay-to-fraud", "payments-api", "fraud-api",
      Map("tls-encryption" -> Ctl(ReqUrl,
        Map("min-tls-version" -> "1.3", "mutual-tls" -> "false")))),
  Rel("rel-pay-to-cache", "payments-api", "payments-cache", Map.empty)))

val v2 = v1.copy(
  name = "v2-after-fixing-the-model",
  rels = v1.rels.map {
    case r if r.id == "rel-pay-to-cache" => r
    case r => r.copy(controls = Map("tls-encryption" -> strongTls))
  })

@main def lab(): Unit =
  val a = report(v1)
  val b = report(v2)
  println(s"gate verdict: ${v1.name} -> ${if a._3 == 0 then "exit 0" else s"exit 1 (${a._3} violations)"}")
  println(s"gate verdict: ${v2.name} -> ${if b._3 == 0 then "exit 0" else s"exit 1 (${b._3} violations)"}")
  println(s"chart numbers: v1 cross=${a._1} checks=${a._2} violations=${a._3}")
  println(s"chart numbers: v2 cross=${b._1} checks=${b._2} violations=${b._3}")
```

### Step 3 — run it

```bash
scala Lab.scala
```

```text
=== calm validate v1-drawn-from-the-diagram ===
relationship            boundary                cross ctl  tls   mtls  result
rel-web-to-payments     channel>payments        yes   yes  1.3   true  PASS
rel-pay-to-db           payments>platform-data  yes   yes  1.2   true  FAIL weak-tls-version
rel-pay-to-ledger       payments>ledger         yes   no   -     -     FAIL missing-control
rel-pay-to-fraud        payments>fraud          yes   yes  1.3   false FAIL mutual-tls-off
rel-pay-to-cache        payments>payments       no    -    -     -     SKIP in-context
-- checks run, rule by rule
  rel-web-to-payments     control-present   ok   tls-encryption present
  rel-web-to-payments     requirement-url   ok   ../controls/tls-requirement.json
  rel-web-to-payments     min-tls-version   ok   1.3 vs >= 1.3
  rel-web-to-payments     mutual-tls        ok   mutual-tls=true
  rel-pay-to-db           control-present   ok   tls-encryption present
  rel-pay-to-db           requirement-url   ok   ../controls/tls-requirement.json
  rel-pay-to-db           min-tls-version   FAIL 1.2 vs >= 1.3
  rel-pay-to-db           mutual-tls        ok   mutual-tls=true
  rel-pay-to-ledger       control-present   FAIL no tls-encryption control block
  rel-pay-to-fraud        control-present   ok   tls-encryption present
  rel-pay-to-fraud        requirement-url   ok   ../controls/tls-requirement.json
  rel-pay-to-fraud        min-tls-version   ok   1.3 vs >= 1.3
  rel-pay-to-fraud        mutual-tls        FAIL mutual-tls=false
summary v1-drawn-from-the-diagram: relationships=5 cross-boundary=4 checks=13 violations=3
  violations by category: missing-control=1 weak-tls-version=1 mutual-tls-off=1

=== calm validate v2-after-fixing-the-model ===
relationship            boundary                cross ctl  tls   mtls  result
rel-web-to-payments     channel>payments        yes   yes  1.3   true  PASS
rel-pay-to-db           payments>platform-data  yes   yes  1.3   true  PASS
rel-pay-to-ledger       payments>ledger         yes   yes  1.3   true  PASS
rel-pay-to-fraud        payments>fraud          yes   yes  1.3   true  PASS
rel-pay-to-cache        payments>payments       no    -    -     -     SKIP in-context
-- checks run, rule by rule
  rel-web-to-payments     control-present   ok   tls-encryption present
  rel-web-to-payments     requirement-url   ok   ../controls/tls-requirement.json
  rel-web-to-payments     min-tls-version   ok   1.3 vs >= 1.3
  rel-web-to-payments     mutual-tls        ok   mutual-tls=true
  rel-pay-to-db           control-present   ok   tls-encryption present
  rel-pay-to-db           requirement-url   ok   ../controls/tls-requirement.json
  rel-pay-to-db           min-tls-version   ok   1.3 vs >= 1.3
  rel-pay-to-db           mutual-tls        ok   mutual-tls=true
  rel-pay-to-ledger       control-present   ok   tls-encryption present
  rel-pay-to-ledger       requirement-url   ok   ../controls/tls-requirement.json
  rel-pay-to-ledger       min-tls-version   ok   1.3 vs >= 1.3
  rel-pay-to-ledger       mutual-tls        ok   mutual-tls=true
  rel-pay-to-fraud        control-present   ok   tls-encryption present
  rel-pay-to-fraud        requirement-url   ok   ../controls/tls-requirement.json
  rel-pay-to-fraud        min-tls-version   ok   1.3 vs >= 1.3
  rel-pay-to-fraud        mutual-tls        ok   mutual-tls=true
summary v2-after-fixing-the-model: relationships=5 cross-boundary=4 checks=16 violations=0
  violations by category: missing-control=0 weak-tls-version=0 mutual-tls-off=0

gate verdict: v1-drawn-from-the-diagram -> exit 1 (3 violations)
gate verdict: v2-after-fixing-the-model -> exit 0
chart numbers: v1 cross=4 checks=13 violations=3
chart numbers: v2 cross=4 checks=16 violations=0
```

### Reading the output

The first table has one row per connection. `boundary` is `source context>destination context`; `cross` says whether the pattern applies at all; `ctl` says whether a `tls-encryption` control block exists; `tls` and `mtls` are the two values read out of that control's `config`; `result` is the verdict. Fewer `FAIL`s is better, and `SKIP` is not a pass — it means the rule did not apply.

| relationship | boundary | cross | ctl | tls | mtls | result |
|---|---|---|---|---|---|---|
| `rel-web-to-payments` | channel>payments | yes | yes | 1.3 | true | PASS |
| `rel-pay-to-db` | payments>platform-data | yes | yes | 1.2 | true | FAIL weak-tls-version |
| `rel-pay-to-ledger` | payments>ledger | yes | no | – | – | FAIL missing-control |
| `rel-pay-to-fraud` | payments>fraud | yes | yes | 1.3 | false | FAIL mutual-tls-off |
| `rel-pay-to-cache` | payments>payments | no | – | – | – | SKIP in-context |

Trace one row by hand. For `rel-pay-to-db` the context map gives `payments-api -> "payments"` and `payments-db -> "platform-data"`; `"payments" != "platform-data"` is `true`, so the rule applies. The control block exists, so four checks run. `requirement-url` is `../controls/tls-requirement.json`, which equals the pattern's value → ok. `min-tls-version` is `"1.2"`, parsed to the tuple `(1, 2)`; the policy minimum `"1.3"` parses to `(1, 3)`; `(1,2) >= (1,3)` is `false` because `1 == 1` and `2 < 3` → **FAIL**. `mutual-tls` is `"true"` → ok. One of four checks failed, so the row reads `FAIL weak-tls-version`.

Now the arithmetic of the totals for `v1`: `rel-web-to-payments` runs 4 checks, `rel-pay-to-db` 4, `rel-pay-to-ledger` 1 (the missing control block short-circuits the other three — there is nothing to read them from), `rel-pay-to-fraud` 4. That is 4 + 4 + 1 + 4 = **13 checks**, of which 3 failed, one in each category. `rel-pay-to-cache` contributes 0 checks because it never crosses a boundary.

**Verdict for v1:** the drawing shows four identical-looking arrows leaving the payments context; the pattern shows that three of them violate the organisation's rule, and names which rule each one broke. Exit code 1, pull request blocked.

In `v2` every cross-boundary connection carries the compliant control, so the previously short-circuited relationship now runs its full four checks: 4 × 4 = **16 checks**, 0 failures, exit code 0.

**Verdict for v2:** the same four crossings, three more checks actually executed, and nothing left for a reviewer to spot by eye.

![Checks run and violations found, v1 against v2](assets/2026-12-22-2-chart-1.png)

*Figure 3: the gate's whole value in three numbers — the crossings do not change, the number of checks rises from 13 to 16 once no control block is missing, and violations fall from 3 to 0. Generated from the lab output above (`scala Lab.scala`), spec in `assets/2026-12-22-2-chart-1.json`.*

### Cause → consequence

1. **Cause.** The architecture lives as data (`nodes`, `relationships`, `controls`), and the organisation's rule lives as data beside it (`tls-encryption`, `requirement-url`, `min-tls-version`, `mutual-tls`).
2. **Mechanism.** Because both are data, "does this connection cross a boundary, and does it carry the required control at the required strength?" is a total function over the document — `crosses`, then four comparisons — which a program runs in milliseconds for every connection, every time.
3. **Consequence.** The two failure modes separate and both become visible: a *missing* control (`rel-pay-to-ledger`) and a *present but under-configured* control (`rel-pay-to-db`, TLS 1.2; `rel-pay-to-fraud`, no mutual TLS). On a diagram all four arrows are the same arrow.
4. **What it means in practice.** For one Scala service of yours, the smallest useful version is: one `.architecture.json` listing the service's nodes and its outbound relationships, one organisational `.pattern.json` holding the two or three rules you would otherwise argue about in review, and one CI step that fails the pull request. Point Claude Code at those files before it writes, and the boundary it must respect is something it can read rather than guess — which is the agentic half of the article's argument. Do not do it for a three-service prototype; the author's own sizing advice is that the ceremony does not pay there.

## Self-check
1. Your pattern requires a `tls-encryption` control on every cross-boundary connection, and a reviewer argues that the payments service's call to its own cache should be exempt. Does the validator agree, and on what evidence? <details><summary>Answer</summary>Yes, and not as an exception: `payments-api` and `payments-cache` are both mapped to the `payments` context, so `crosses` returns `false` and the rule never applies. In the lab output the row reads `SKIP in-context` and contributes 0 of the 13 checks. The exemption is a consequence of the data, not a note in a wiki — if someone later moves the cache into a `platform-data` context, the same relationship starts being checked with no rule change.</details>
2. Why does the v1 run report 13 checks and the v2 run 16, when both architectures have exactly 4 cross-boundary connections? <details><summary>Answer</summary>Because a missing control block short-circuits. In v1 `rel-pay-to-ledger` has no `tls-encryption` control, so only the `control-present` check can run (1 check) and the three checks that read its configuration have nothing to read: 4 + 4 + 1 + 4 = 13. In v2 every crossing has the control, so all four relationships run all four checks: 4 × 4 = 16. A rising check count is a good sign — it means the validator got far enough to inspect the configuration.</details>
3. The article says a build pipeline cannot validate a picture. Concretely, which property of JSON Schema validation makes the CALM version checkable, and what does CALM add on top of plain JSON Schema to catch a *policy* breach rather than a *shape* breach? <details><summary>Answer</summary>Validation is a total, deterministic function over data: given a document and a schema, a validator answers valid/invalid and names the failing JSON path and keyword — so it can be wired to an exit code. Plain JSON Schema catches shape breaches (a relationship missing `unique-id`, a `relationship-type` that is not one of `interacts`/`connects`/`deployed-in`/`composed-of`/`options`). CALM adds controls: a control requirement is itself a JSON Schema, and the architecture attaches a `config` validated against it, so "TLS below 1.3" becomes a shape breach of the control configuration. The layering does the rest — the team's `.architecture.json` is checked against the organisation's `.pattern.json`, which is checked against the core meta-schema.</details>

## Sources
- [Architecture as Code for the Agentic AI Era: Lessons from FINOS CALM](https://infoq.com/articles/architecture-as-code-finos-calm) — Akshar Prabhu Desai, InfoQ, 11 December 2026, reviewed by Rafał Gancarz — the primary source: the "diagram starts rotting" argument, the five CALM element kinds, the three-layer split, the two example validation failures (missing `controls` block; TLS weaker than policy), the GitHub Actions pull-request gate, the agent argument, and the four sharp edges; accessed 2026-12-22.
- [FINOS CALM meta-schema, `schema/core.json`](https://raw.githubusercontent.com/finos/calm-schema/main/schema/core.json) — FINOS, release 1.4, Apache-2.0 — the real root object quoted in "CALM: the architecture as data": the `nodes` / `relationships` / `flows` / `controls` / `metadata` / `adrs` properties, the required fields of a node and a relationship, and the `oneOf` over relationship types; accessed 2026-12-22.
- [FINOS CALM meta-schema, `schema/control.json`](https://raw.githubusercontent.com/finos/calm-schema/main/schema/control.json) — FINOS, release 1.4, Apache-2.0 — the `control-detail` definition quoted above: `requirement-url` required, `config` or `config-url` via `oneOf`, and the `description` + `requirements` contract every control must satisfy; accessed 2026-12-22.
- [FINOS CALM Schema repository README](https://raw.githubusercontent.com/finos/calm-schema/main/README.md) — FINOS, Apache-2.0 — confirms CALM is "a JSON Schema vocabulary for describing software architecture as data" and the roles of nodes, relationships, flows, controls, interfaces and metadata; accessed 2026-12-22.
- [FINOS Architecture as Code repository README](https://raw.githubusercontent.com/finos/architecture-as-code/main/README.md) — FINOS, Apache-2.0 — where the CLI, CALM Hub and the VS Code extension live, and that the meta-schema is published separately as `@finos/calm-schema`; accessed 2026-12-22.
- [FINOS CALM Schema LICENSE](https://raw.githubusercontent.com/finos/calm-schema/main/LICENSE) — FINOS — checked before quoting the schema files: Apache License 2.0, which covers the schema JSON reproduced here; accessed 2026-12-22.
