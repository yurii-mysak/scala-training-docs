---
id: 2026-12-11-1
date: 2026-12-11
day: 56
slot: core
track: architecture
domain: architecture
rung: architecture-07
level: I
title: DDD basics I — ubiquitous language and bounded contexts
est_min: 25
files_to: 25-software-architecture
status: sent
sent_at: 2026-12-11T06:54:05Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: UbiquitousLanguage (Martin Fowler, bliki)
  url: https://martinfowler.com/bliki/UbiquitousLanguage.html
- title: BoundedContext (Martin Fowler, bliki)
  url: https://martinfowler.com/bliki/BoundedContext.html
- title: Domain-Driven Design Reference (Eric Evans)
  url: https://www.domainlanguage.com/ddd/reference/
---
# DDD basics I — ubiquitous language and bounded contexts

> Software architecture & design · Intermediate · ~25 min · rung 7 of 20 · needs: Composition over inheritance, and information hiding (architecture-05)

## Why this matters
You already own the scarcest input to domain-driven design: the words. The six rungs before this one were about one module — dependency direction, information hiding, ports and adapters; this is the first that is about several models living next to each other, and it is the one you will use in grooming rather than in code review.
The lab turns your car-wash vocabulary into data and finds that eight of the ten words the team says every day mean different things in different parts of the platform.
That is not sloppiness. It is the signal that tells you where the boundaries already are, and whether the team names on your org chart are standing in the right places.

## The idea

### One language, used everywhere

> "Ubiquitous Language is the term Eric Evans uses in Domain Driven Design for the practice of building up a common, rigorous language between developers and users."
> — Martin Fowler, *UbiquitousLanguage*, 31 October 2006, https://martinfowler.com/bliki/UbiquitousLanguage.html

**Common**: one vocabulary, not a business one plus a developer one. **Rigorous**: one meaning per term, because software cannot hold ambiguity the way a conversation can. **Building up**: a practice, not a glossary written once.

Ubiquitous means in all three places at once — the conversation at the site, the written artefact (ticket, spec, dashboard column header), and the code (type names, method names, event names, table columns). The moment the code says `Subscription` and the site manager says *plan*, every conversation pays a translation tax, and some of those translations are silently wrong.

Evans, quoted by Fowler, puts the obligation on both sides:

> "Domain experts should object to terms or structures that are awkward or inadequate to convey domain understanding; developers should watch for ambiguity or inconsistency that will trip up design."
> — Eric Evans, *Domain-Driven Design*, quoted in Martin Fowler, *UbiquitousLanguage*, 31 October 2006, https://martinfowler.com/bliki/UbiquitousLanguage.html

The language is therefore a test of the model: if the expert cannot say a true sentence about the business using only the type names in the code, the model is wrong, not the expert. And when the language changes, the code is renamed in the same commit — a rename that reaches the glossary but not the identifiers creates exactly the second vocabulary the practice exists to prevent.

```scala
case class Subscription(id: String, unitsLeft: Int)
def consumeUnit(s: Subscription): Subscription = s.copy(unitsLeft = s.unitsLeft - 1)
case class Plan(id: String, washesLeft: Int)
def redeem(p: Plan): Plan = p.copy(washesLeft = p.washesLeft - 1)
```

```text
Subscription(p-1,3)
Plan(p-1,3)
```

The two lines are `consumeUnit(Subscription("p-1", 4))` and `redeem(Plan("p-1", 4))`. Identical arithmetic — but only the second can be read aloud to the person who sells plans, which turns "can a member redeem a wash on a closed site?" into a question about the code rather than about a mapping between vocabularies.

```mermaid
flowchart TD
  E["domain expert: a member redeems a wash from a plan"] --> M["the model: Member, Plan, Redemption, Wash"]
  M --> C["the code: redeem(plan) and class Plan"]
  C --> T["tickets, dashboards and tests reuse the same words"]
  T --> E
  M -.->|"expert objects: nobody here says subscription"| R["rename model AND code in one commit"]
  R --> M
```

*Figure 1: the ubiquitous language as a loop — the model names the code, the code's names return to the conversation, and an objection from the expert forces a rename on both sides at once. Source: Fowler, UbiquitousLanguage, https://martinfowler.com/bliki/UbiquitousLanguage.html.*

### The boundary that makes a model consistent

A rigorous language stops scaling, because one organisation does not have one meaning per word. Fowler's answer is to stop trying:

> "So instead DDD divides up a large system into Bounded Contexts, each of which can have a unified model - essentially a way of structuring MultipleCanonicalModels."
> — Martin Fowler, *BoundedContext*, 15 January 2014, https://martinfowler.com/bliki/BoundedContext.html

A **bounded context** is an explicit boundary — Evans defines it as "A description of a boundary (typically a subsystem, or the work of a particular team) within which a particular model is defined and applicable" (Evans, *Domain-Driven Design Reference*, March 2015, "Bounded Context"). Inside it, one model and one language hold without exception; outside it, the same word may be a different model, and that is legal. Such a word is a **polyseme**:

> "Time and time again I see this confusion recur with polysemes like “Customer” and “Product”."
> — Martin Fowler, *BoundedContext*, 15 January 2014, https://martinfowler.com/bliki/BoundedContext.html

```mermaid
flowchart TD
  subgraph S["Sales Context"]
    SC["Customer, modelled for selling"]
    SP["Product, modelled for selling"]
  end
  subgraph U["Support Context"]
    UC["Customer, modelled for support"]
    UP["Product, modelled for support"]
    TK["Support Ticket, exists only here"]
  end
  SC <-->|"shared concept, two models"| UC
  SP <-->|"shared concept, two models"| UP
```

*Figure 2: two bounded contexts, one unrelated concept and two shared ones. Adapted from Martin Fowler, BoundedContext, https://martinfowler.com/bliki/BoundedContext.html (redrawn from the entry's text: a support ticket exists only in the support context, while Customer and Product are modelled separately on each side).*

Your platform has the same shape with different nouns. `Member` in Memberships & Billing is a person with a payment method and a renewal date; in Wash Operations it is a plate on an allow list at one site — the tunnel has never heard of a person:

```scala
object Billing:
  case class Member(id: String, planId: String, renewsOn: String, active: Boolean)
object WashOps:
  case class Member(plate: String, siteId: String, allowed: Boolean)
```

```text
Member(m-4471,p-1,2026-12-28,true)
Member(KA1234AB,site-7,true)
shared field names: Set()
```

The third line is `b.productElementNames.toSet.intersect(w.productElementNames.toSet)` over the two values above. Zero shared fields: these are not two views of one record that a shared base class could unify, they are two models that happen to share a word. Forcing them into one `Member` gives a class with `plate`, `renewsOn` and six nullable fields, where every rule must ask which half it may trust.

### The context map and its relationships

A **context map** names every model in play and the relationship between each pair of contexts that touch — not "they call each other", but who may change what and who pays for the mismatch. The standard vocabulary (Evans, *Domain-Driven Design Reference*, March 2015, the context-mapping pattern summaries):

- **Partnership** — two contexts succeed or fail together, so their teams plan and release together.
- **Shared kernel** — a deliberately tiny shared model and its code, changed only by agreement. Expensive; keep it to identifiers.
- **Customer–supplier** — downstream has a real voice in the upstream team's backlog and schema.
- **Conformist** — downstream takes the upstream model as it is. Evans: "Eliminate the complexity of translation between bounded contexts by slavishly adhering to the model of the upstream team." Free today; you inherit every upstream change.
- **Anticorruption layer** — downstream keeps its own model behind a translator: "create an isolating layer to provide your system with functionality of the upstream system" in its own terms. The usual choice toward a vendor you do not control.
- **Open host service with a published language** — upstream defines one documented protocol and a versioned interchange language for all comers, instead of a bespoke integration per consumer.

```mermaid
flowchart TD
  EQ["Site Equipment"] -->|"customer-supplier, upstream + shared kernel: SiteId, LaneId, Plate"| WO["Wash Operations"]
  WO <-->|"partnership"| BI["Memberships and Billing"]
  PSP["external payment processor"] -->|"their words, their versioning"| ACL["anticorruption layer"]
  ACL --> PAY["Payments"]
  PAY -->|"our Payment model only"| BI
  WO -->|"open host service, published language: WashCompleted v2"| REP["Reporting"]
  BI -->|"conformist"| REP
```

*Figure 3: a context map for the car-wash platform, one relationship label per edge. Source: drawn for this lesson from the patterns in Evans, Domain-Driven Design Reference, https://www.domainlanguage.com/ddd/reference/ (CC BY 4.0).*

The anticorruption layer earns its keep immediately: it is the only edge where someone else owns the vocabulary:

```scala
case class Payment(reference: String, member: String, cents: Int, captured: Boolean)
def fromProcessor(f: Map[String, String]): Payment =
  Payment(f("txn_id"), "m-" + f("payer_ref").drop(4),
          f("amount_minor").toInt, f("status_code") == "succeeded")
```

```text
txn_id, payer_ref, amount_minor, status_code
Payment(ch_8812,m-4471,2490,true)
```

The first line is the processor's field names; the second is what crosses into your code. `txn_id` and `payer_ref` stop at the translator, so a renamed vendor field changes one function instead of every billing rule.

### Contexts, teams and deployables

Evans' own definition says a bounded context is "typically a subsystem, or the work of a particular team", and Conway explained why that is not a coincidence:

> "[O]rganizations which design systems (in the broad sense used here) are constrained to produce designs which are copies of the communication structures of these organizations."
> — Melvin E. Conway, *How Do Committees Invent?*, Datamation, April 1968, quoted in Wikipedia, *Conway's law*, https://en.wikipedia.org/wiki/Conway%27s_law

A model stays consistent when one group of people argues about it daily, so contexts drift towards team boundaries whether you draw them or not. Deployment often follows — a context is a natural unit to release — but "one context, one microservice" is a separate decision, paid in network calls, versioning and operations. A modular monolith with five enforced boundaries keeps the option of splitting later, for an operational reason: scaling, blast radius, or a team that must release on its own cadence.

![terms owned versus terms borrowed, per bounded context](assets/2026-12-11-1-chart-1.png)

*Figure 4: per context, words it defines versus words it uses with a meaning someone else owns. Generated from the lab output (STEP 3, `python3 dojo/engine/run_lab.py 2026-12-11-1`).*

## Lab
**The question:** which of the car-wash team's ten everyday words are safe to use platform-wide, which ones silently change meaning at a boundary — and what does each boundary then cost in translation?

Copy the program into `Lab.scala` and run `scala Lab.scala` (Scala 3, standard library only). It is a pencil-and-paper exercise written as data so the counting is done for you.

### Step 1 — write down the ten words and the context that owns each
`glossary` holds ten `Term`s. Each has the word, the **owner** — the context whose definition wins — and a list of `Use`s: every context that says the word, with the meaning it has there. Step 1 prints only the owner's meaning, so you can read the ten canonical definitions as one block.

### Step 2 — find the polysemes
A word used in more than one context is a polyseme. The program prints, per word, how many contexts say it and which ones are not the owner, then expands the worst offender so you can see four different models behind one noun.

### Step 3 — count, per context, owned versus borrowed
For each context: the words it defines, and the words it uses that mean something else where they came from. Borrowed words are the ones that need translation at a boundary; these five pairs are the numbers in Figure 4.

### Step 4 — draw the context map as data
Six `Edge`s, each with the relationship pattern and one line of justification. Writing the map as a list rather than a drawing forces you to name the pattern on every edge — "they integrate" is not an allowed answer.

### Step 5 — run the anticorruption layer
A real-shaped payload from the payment processor goes in, your `Payment` goes out. The program prints the foreign fields, the field-by-field translation table, and the result, so you can count exactly how much of their vocabulary reaches your code.

### Step 6 — find where the code disagrees with the business
Six identifiers from the codebase against the word the team actually uses. Each gets a verdict and a reason.

```scala
// file: Lab.scala
case class Use(ctx: String, meaning: String)
case class Term(word: String, owner: String, uses: List[Use])
case class Edge(upstream: String, downstream: String, pattern: String, why: String)

val contexts = List("WashOps", "Billing", "Payments", "Equipment", "Reporting")

val glossary: List[Term] = List(
  Term("wash", "WashOps", List(
    Use("WashOps",   "one run of a package on one vehicle in one lane"),
    Use("Billing",   "one unit deducted from a plan's monthly allowance"),
    Use("Reporting", "a row in the daily volume fact table"))),
  Term("package", "WashOps", List(
    Use("WashOps", "the ordered steps the tunnel runs: pre-soak, foam, wax, dry"),
    Use("Billing", "a sellable bundle of washes at one price"))),
  Term("member", "Billing", List(
    Use("Billing",   "a person with an active plan and a payment method"),
    Use("WashOps",   "a plate on the allow list of this site"),
    Use("Reporting", "a distinct customer id in the cohort tables"))),
  Term("plan", "Billing", List(
    Use("Billing",   "a recurring subscription: allowance, price, renewal day"),
    Use("Equipment", "a maintenance plan for a tunnel"))),
  Term("redemption", "Billing", List(
    Use("Billing", "consuming one wash from a plan's allowance"))),
  Term("transaction", "Payments", List(
    Use("Payments",  "an authorisation and capture against a card"),
    Use("Billing",   "a ledger entry against a member's account"),
    Use("WashOps",   "a finished wash with a printed receipt"),
    Use("Reporting", "any monetised event, wash or top-up"))),
  Term("site", "Equipment", List(
    Use("Equipment", "a location with lanes, tunnels and controllers"),
    Use("Billing",   "the set of locations one plan is valid at"),
    Use("Reporting", "a dimension key"))),
  Term("lane", "Equipment", List(
    Use("Equipment", "one drive-through bay with its own controller"),
    Use("WashOps",   "the queue position a vehicle is assigned to"))),
  Term("tunnel", "Equipment", List(
    Use("Equipment", "the conveyor machine and its PLC"))),
  Term("upsell", "WashOps", List(
    Use("WashOps",   "an extra step offered at the kiosk after the package"),
    Use("Reporting", "the attach rate of extra steps per wash")))
)

val map: List[Edge] = List(
  Edge("Equipment", "WashOps",   "customer-supplier",
       "Equipment supplies lane and tunnel telemetry; WashOps gets a say in the schema"),
  Edge("WashOps",   "Billing",   "partnership",
       "no wash starts without an entitlement decision; the two ship together"),
  Edge("Equipment", "WashOps",   "shared kernel",
       "one tiny shared module: SiteId, LaneId, Plate - changed only by agreement"),
  Edge("Payments",  "Billing",   "anticorruption layer",
       "Billing keeps its own Payment model; a translator maps the processor's payload"),
  Edge("WashOps",   "Reporting", "open host service + published language",
       "WashOps publishes a versioned WashCompleted event schema"),
  Edge("Billing",   "Reporting", "conformist",
       "Reporting takes Billing's plan model as it is; no translation budget")
)

def pad(s: String, n: Int): String = s + " " * math.max(0, n - s.length)

case class Money(minor: Int, currency: String):
  override def toString = f"${minor / 100.0}%.2f $currency"

enum Outcome:
  case Captured, Authorised, Failed

case class Payment(reference: String, member: String, amount: Money, outcome: Outcome)

val payload: List[(String, String)] = List(
  "txn_id" -> "ch_8812", "payer_ref" -> "cus_4471", "amount_minor" -> "2490",
  "currency" -> "EUR", "status_code" -> "succeeded", "captured" -> "true",
  "processor_fee_minor" -> "61")

val payerToMember = Map("cus_4471" -> "m-4471")

def translate(p: Map[String, String]): Payment =
  val outcome =
    if p("status_code") == "succeeded" && p("captured") == "true" then Outcome.Captured
    else if p("status_code") == "succeeded" then Outcome.Authorised
    else Outcome.Failed
  Payment(p("txn_id"), payerToMember(p("payer_ref")),
          Money(p("amount_minor").toInt, p("currency")), outcome)

val mapping: List[(String, String)] = List(
  "txn_id"              -> "Payment.reference",
  "payer_ref"           -> "Payment.member (looked up)",
  "amount_minor"        -> "Payment.amount.minor",
  "currency"            -> "Payment.amount.currency",
  "status_code"         -> "Payment.outcome (folded)",
  "captured"            -> "Payment.outcome (folded)",
  "processor_fee_minor" -> "DROPPED - not our word")

case class Name(code: String, ctx: String, business: String, agrees: Boolean, note: String)

val codeNames: List[Name] = List(
  Name("Subscription", "Billing",   "plan",        false, "nobody at the site says subscription"),
  Name("Bundle",       "Billing",   "package",     false, "the kiosk screen says package"),
  Name("Bay",          "Equipment", "lane",        false, "the site drawings say lane"),
  Name("Transaction",  "WashOps",   "wash",        false, "transaction is Payments' word, not WashOps'"),
  Name("Redemption",   "Billing",   "redemption",  true,  "same word, same meaning"),
  Name("WashCompleted","WashOps",   "wash",        true,  "an event named after the domain word")
)

@main def lab(): Unit =
  println("STEP 1 - the ten everyday words and the context that owns each")
  println(pad("word", 12) + pad("owner", 10) + "meaning in the owning context")
  for t <- glossary do
    val own = t.uses.find(_.ctx == t.owner).get
    println(pad(t.word, 12) + pad(t.owner, 10) + own.meaning)

  println()
  println("STEP 2 - polysemes: the same word, a different model")
  println(pad("word", 12) + pad("owner", 10) + pad("ctxs", 5) + pad("polyseme", 9) + "other contexts")
  for t <- glossary do
    val others = t.uses.map(_.ctx).filter(_ != t.owner)
    println(pad(t.word, 12) + pad(t.owner, 10) + pad(t.uses.size.toString, 5) +
            pad(if others.nonEmpty then "yes" else "no", 9) + others.mkString(", "))
  val poly = glossary.count(t => t.uses.size > 1)
  println(s"polysemes: $poly of ${glossary.size}")
  println("worst offender - transaction, one word per context:")
  for u <- glossary.find(_.word == "transaction").get.uses do
    println("  " + pad(u.ctx, 10) + u.meaning)

  println()
  println("STEP 3 - per context: words owned vs words borrowed with another meaning")
  println(pad("context", 11) + pad("owned", 6) + pad("borrowed", 9) + "borrowed words")
  for c <- contexts do
    val owned = glossary.filter(_.owner == c).map(_.word)
    val borrowed = glossary.filter(t => t.owner != c && t.uses.exists(_.ctx == c)).map(_.word)
    println(pad(c, 11) + pad(owned.size.toString, 6) + pad(borrowed.size.toString, 9) +
            borrowed.mkString(", "))

  println()
  println("STEP 4 - the context map as data: one edge, one relationship pattern")
  for e <- map do
    println(pad(e.upstream + " -> " + e.downstream, 24) + pad(e.pattern, 40) + e.why)

  println()
  println("STEP 5 - the anticorruption layer: their words in, our words out")
  println("in  (processor payload, " + payload.size + " fields):")
  for (k, v) <- payload do println("  " + pad(k, 21) + v)
  println("translation table:")
  for (from, to) <- mapping do println("  " + pad(from, 21) + "-> " + to)
  val p = translate(payload.toMap)
  println("out (our model, 4 fields): " + p)
  println(s"fields in: ${payload.size}  fields out: 4  dropped: " +
          mapping.count(_._2.startsWith("DROPPED")))

  println()
  println("STEP 6 - where the code's names disagree with the business language")
  println(pad("code name", 15) + pad("context", 11) + pad("business", 12) + pad("agrees", 8) + "note")
  for n <- codeNames do
    println(pad(n.code, 15) + pad(n.ctx, 11) + pad(n.business, 12) +
            pad(if n.agrees then "yes" else "NO", 8) + n.note)
  val drift = codeNames.count(!_.agrees)
  println(s"renames the language owes the code: $drift of ${codeNames.size}")
```

### Reading the output

**Steps 1 and 2 — the glossary and the polysemes.** `ctxs` counts how many contexts say the word at all; `polyseme` is `yes` when at least one of them is not the owner. Fewer contexts per word is better: a word used in exactly one context needs no translation anywhere.

```text
STEP 1 - the ten everyday words and the context that owns each
word        owner     meaning in the owning context
wash        WashOps   one run of a package on one vehicle in one lane
package     WashOps   the ordered steps the tunnel runs: pre-soak, foam, wax, dry
member      Billing   a person with an active plan and a payment method
plan        Billing   a recurring subscription: allowance, price, renewal day
redemption  Billing   consuming one wash from a plan's allowance
transaction Payments  an authorisation and capture against a card
site        Equipment a location with lanes, tunnels and controllers
lane        Equipment one drive-through bay with its own controller
tunnel      Equipment the conveyor machine and its PLC
upsell      WashOps   an extra step offered at the kiosk after the package

STEP 2 - polysemes: the same word, a different model
word        owner     ctxs polyseme other contexts
wash        WashOps   3    yes      Billing, Reporting
package     WashOps   2    yes      Billing
member      Billing   3    yes      WashOps, Reporting
plan        Billing   2    yes      Equipment
redemption  Billing   1    no       
transaction Payments  4    yes      Billing, WashOps, Reporting
site        Equipment 3    yes      Billing, Reporting
lane        Equipment 2    yes      WashOps
tunnel      Equipment 1    no       
upsell      WashOps   2    yes      Reporting
polysemes: 8 of 10
worst offender - transaction, one word per context:
  Payments  an authorisation and capture against a card
  Billing   a ledger entry against a member's account
  WashOps   a finished wash with a printed receipt
  Reporting any monetised event, wash or top-up
```

| word | owner | contexts | polyseme |
|---|---|---|---|
| wash | WashOps | 3 | yes |
| package | WashOps | 2 | yes |
| member | Billing | 3 | yes |
| plan | Billing | 2 | yes |
| redemption | Billing | 1 | no |
| transaction | Payments | 4 | yes |
| site | Equipment | 3 | yes |
| lane | Equipment | 2 | yes |
| tunnel | Equipment | 1 | no |
| upsell | WashOps | 2 | yes |

Only `redemption` and `tunnel` carry one meaning each, so `polysemes: 8 of 10` is 10 − 2. `transaction` reaches 4 because every context monetises something: the card authorisation in Payments, the ledger entry in Billing, the receipt in WashOps, the fact row in Reporting. A query that joins "transactions" across those four stores returns a number with no meaning.

**Verdict:** the vocabulary is not one language, it is five. Trying to unify `transaction` would force four teams to agree on one record shape; drawing a boundary around each meaning costs four translations and no agreement.

**Steps 3 and 4 — the cost per context, and the pattern per edge.** `owned` is how many of the ten words this context defines; `borrowed` is how many it uses with a meaning someone else owns. High `owned` is good (the context is a real source of meaning); high `borrowed` is a warning (every borrowed word is a place a schema change can break you).

```text
STEP 3 - per context: words owned vs words borrowed with another meaning
context    owned borrowed borrowed words
WashOps    3     3        member, transaction, lane
Billing    3     4        wash, package, transaction, site
Payments   1     0        
Equipment  3     1        plan
Reporting  0     5        wash, member, transaction, site, upsell

STEP 4 - the context map as data: one edge, one relationship pattern
Equipment -> WashOps    customer-supplier                       Equipment supplies lane and tunnel telemetry; WashOps gets a say in the schema
WashOps -> Billing      partnership                             no wash starts without an entitlement decision; the two ship together
Equipment -> WashOps    shared kernel                           one tiny shared module: SiteId, LaneId, Plate - changed only by agreement
Payments -> Billing     anticorruption layer                    Billing keeps its own Payment model; a translator maps the processor's payload
WashOps -> Reporting    open host service + published language  WashOps publishes a versioned WashCompleted event schema
Billing -> Reporting    conformist                              Reporting takes Billing's plan model as it is; no translation budget
```

| context | owned | borrowed | reading |
|---|---|---|---|
| WashOps | 3 | 3 | balanced: defines the wash, borrows identity and money |
| Billing | 3 | 4 | the busiest translator on the map |
| Payments | 1 | 0 | one word, nothing borrowed — a clean, narrow context |
| Equipment | 3 | 1 | the physical world; almost self-contained |
| Reporting | 0 | 5 | defines nothing, borrows everything |

Trace Reporting: it appears as a non-owner `Use` on `wash`, `member`, `transaction`, `site` and `upsell` — 5 — and it is the owner of none, so 0 owned. Those are the two Reporting bars in Figure 4. Equipment is the mirror image: 3 owned, 1 borrowed (`plan`, in the maintenance sense). Payments shows what a well-cut context looks like: 1 owned, 0 borrowed, and it is the only context on the map reached through an anticorruption layer.

**Verdict:** Reporting owning zero words is exactly why the `WashOps -> Reporting` edge must be an open host service with a published language. If Reporting reads five contexts' internals directly, five teams can break the dashboards, and none of them will know they did.

**Steps 5 and 6 — translation cost and naming drift.** In Step 5, `fields in` is the processor's vocabulary, `fields out` your own; the gap is what the layer absorbed. In Step 6, `agrees` is `NO` wherever an identifier and the team's word denote the same thing under two names.

```text
STEP 5 - the anticorruption layer: their words in, our words out
in  (processor payload, 7 fields):
  txn_id               ch_8812
  payer_ref            cus_4471
  amount_minor         2490
  currency             EUR
  status_code          succeeded
  captured             true
  processor_fee_minor  61
translation table:
  txn_id               -> Payment.reference
  payer_ref            -> Payment.member (looked up)
  amount_minor         -> Payment.amount.minor
  currency             -> Payment.amount.currency
  status_code          -> Payment.outcome (folded)
  captured             -> Payment.outcome (folded)
  processor_fee_minor  -> DROPPED - not our word
out (our model, 4 fields): Payment(ch_8812,m-4471,24.90 EUR,Captured)
fields in: 7  fields out: 4  dropped: 1

STEP 6 - where the code's names disagree with the business language
code name      context    business    agrees  note
Subscription   Billing    plan        NO      nobody at the site says subscription
Bundle         Billing    package     NO      the kiosk screen says package
Bay            Equipment  lane        NO      the site drawings say lane
Transaction    WashOps    wash        NO      transaction is Payments' word, not WashOps'
Redemption     Billing    redemption  yes     same word, same meaning
WashCompleted  WashOps    wash        yes     an event named after the domain word
renames the language owes the code: 4 of 6
```

Seven foreign fields become four domain fields. The arithmetic: `amount_minor` 2490 and `currency` EUR become one `Money`, printed as 2490 / 100.00 = 24.90 EUR; `status_code` "succeeded" together with `captured` true fold into the single value `Captured` — two fields collapsed into one enum, which is why 7 − 1 dropped − 2 collapsed pairs = 4. `processor_fee_minor` is dropped because no one in your domain has ever said "processor fee" in a sentence about a wash.

Step 6 finds 4 disagreements in 6 identifiers. `Transaction` in WashOps is the expensive one: it is not a new name for an old word, it is a word that belongs to another context, so a reader has to know which package they are in before they can tell what the type means.

**Verdict:** the translator is small and the drift is cheap to fix — four renames, one of which (`Transaction` to `Wash`) also removes a cross-context collision. Renaming after a boundary is drawn is routine; renaming to *discover* the boundary is what makes it feel expensive.

### Cause → consequence

1. **Cause:** different groups of people — kiosk, finance, maintenance, analytics — need different things from the same nouns.
2. **Mechanism:** each group's model drifts until the word means what that group needs it to mean; 8 of the 10 words end up as polysemes, `transaction` in four flavours.
3. **Consequence:** a single platform-wide model needs an agreement between four teams per word and a class with fields only half the rules may trust; the alternative is a boundary per meaning plus an explicit translation on each edge.
4. **In practice:** when you groom a story that crosses an edge, name the relationship before estimating. "Conformist" means the estimate is small now and the risk is on the upstream team's next release; "anticorruption layer" means pay once for a translator and stop paying on every vendor change; "partnership" means two teams must release together, so it is one story, not two.

## Self-check
1. The analytics team asks for one platform-wide `Transaction` table so that "we finally have one number". Using the lab output, what do you tell them, and what do you offer instead? <details><summary>Answer</summary>`transaction` is a polyseme in four contexts (Payments: card authorisation and capture; Billing: ledger entry; WashOps: finished wash with a receipt; Reporting: any monetised event), so one table means four teams agreeing one record shape, and any number computed over it is an average of four different things. Offer instead: keep the four models, and make `WashOps -> Reporting` an open host service with a published language — a versioned `WashCompleted` event with a documented schema — so Reporting derives its own figure from an interface nobody can break by accident. Reporting owns 0 of the ten words and borrows 5, so an explicit published interface is the only thing standing between it and five upstream refactors.</details>
2. Your team integrates a new payment processor. Which context-map relationship do you pick, and what exactly do you build? <details><summary>Answer</summary>An anticorruption layer: the vendor owns its vocabulary and its release schedule, so you keep your own `Payment` model and build a translator at the edge. In the lab that translator takes 7 foreign fields and emits 4 domain fields — `txn_id` → `reference`, `payer_ref` → a looked-up member id, `amount_minor` + `currency` → one `Money`, `status_code` + `captured` → one `Outcome` — and drops `processor_fee_minor` because no domain rule uses it. The alternative, conformist, means adopting their model as-is: cheaper to write and it puts every future vendor change straight into your billing rules.</details>
3. A developer says the glossary now calls it a *plan*, but renaming `Subscription` across the codebase is a big diff with no user-visible change, so it can wait. What is wrong with that reasoning? <details><summary>Answer</summary>It creates a second vocabulary, which is the exact failure the ubiquitous language exists to prevent: from then on, every conversation, ticket and review carries a translation step, and the next ambiguity is discovered by a bug rather than by the expert objecting. Evans' point is that the language is also a test of the model — a term the experts reject is evidence the model is off — so leaving the old name in code preserves the rejected model in the one place that executes. The rename belongs in the same commit as the glossary change; the diff is mechanical, and it never gets smaller.</details>

## Sources
- [UbiquitousLanguage (Martin Fowler, bliki)](https://martinfowler.com/bliki/UbiquitousLanguage.html) — Martin Fowler, 31 October 2006 — the definition of ubiquitous language quoted in "One language, used everywhere", and the Evans passage on domain experts objecting to awkward terms (whole entry; accessed 2026-12-11).
- [BoundedContext (Martin Fowler, bliki)](https://martinfowler.com/bliki/BoundedContext.html) — Martin Fowler, 15 January 2014 — the quoted statement that DDD divides a system into bounded contexts, the polyseme passage about "Customer" and "Product", and the sales/support sketch replicated as Figure 2 (whole entry, including the context sketch; accessed 2026-12-11).
- [Domain-Driven Design Reference](https://www.domainlanguage.com/ddd/reference/) — Eric Evans, March 2015, CC BY 4.0 ([PDF](https://domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf)) — the definition of Bounded Context, the Context Map pattern, and the wording of the Conformist and Anticorruption Layer summaries used in "The context map and its relationships" (sections "Bounded Context", "Context Map" and the context-relationship pattern summaries; accessed 2026-12-11).
- [Conway's law](https://en.wikipedia.org/wiki/Conway%27s_law) — Wikipedia — the verbatim statement of Conway's law from Melvin E. Conway, *How Do Committees Invent?*, Datamation, April 1968, used in "Contexts, teams and deployables" (accessed 2026-12-11).

## Next on this track
Next on Software architecture & design: **DDD basics II — entities, value objects and aggregates** (rung 8 of 20, Intermediate).
