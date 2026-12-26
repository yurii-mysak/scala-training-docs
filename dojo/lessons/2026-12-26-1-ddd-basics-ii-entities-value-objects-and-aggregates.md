---
id: 2026-12-26-1
date: 2026-12-26
day: 65
slot: core
track: architecture
domain: architecture
rung: architecture-08
level: I
title: DDD basics II — entities, value objects and aggregates
est_min: 25
files_to: 25-software-architecture
status: sent
sent_at: 2026-12-26T06:53:28Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: DDD_Aggregate (Martin Fowler, bliki)
  url: https://martinfowler.com/bliki/DDD_Aggregate.html
- title: ValueObject (Martin Fowler, bliki)
  url: https://martinfowler.com/bliki/ValueObject.html
- title: Effective Aggregate Design (Vaughn Vernon)
  url: https://www.dddcommunity.org/library/vernon_2011/
---
# DDD basics II — entities, value objects and aggregates

> Software architecture & design · Intermediate · ~25 min · rung 8 of 20 · needs: DDD basics I — ubiquitous language and bounded contexts (architecture-07)

## Why this matters
Rung 7 gave you the words and the boundaries around them; this rung turns the words into types and then asks the one question that decides how your writes behave: what has to be true at the same instant, inside one transaction?
That answer is the aggregate boundary, and it is simultaneously a modelling decision you argue in grooming and a database decision you pay for in locks, rows loaded and retry storms.
Choose it too big and six unrelated writers a day queue on one row; choose it right and the same command touches one row and emits an event for everything else.

## The idea

### Entity or value object: the first question about every noun

Two kinds of object come out of a modelling conversation. An **entity** is something the business tracks as *the same thing* over time even though everything about it changes: membership `m-4471` is still that membership after the owner swaps cars, upgrades the plan and replaces the card. It carries an identity you mint once and never reuse, and two entities are equal when their ids match, not their fields. A **value object** has no identity at all; it is nothing but its contents.

> "Objects that are equal due to the value of their properties" … "value objects should be immutable"
>
> — Martin Fowler, *ValueObject*, 14 November 2016, https://martinfowler.com/bliki/ValueObject.html

A number plate is a value object: `KA1234AB` *is* `KA1234AB`, and swapping one instance for another holding the same characters changes nothing anywhere. `Money`, `PlanId`, `BillingPeriod` are the same kind of thing, and in Scala 3 each is literally a `case class` — structural `equals` and `hashCode`, `copy` instead of mutation. Immutability is not a style preference here: a mutable value object aliases, so two memberships sharing one `Plate` instance start editing each other.

```scala
final case class Plate private (value: String)  // value object: equal by contents
final class Ref(val id: String)                 // entity: equal only to itself
val a = Plate.parse("ka 1234 ab")
val b = Plate.parse("KA1234AB")
val sameRef = new Ref("m-4471") == new Ref("m-4471")
println(s"  a == b                    = ${a == b}")
println(s"  new Ref(\"m-4471\") == new Ref(\"m-4471\") = $sameRef")
```

```text
  a == b                    = true
  new Ref("m-4471") == new Ref("m-4471") = false
```

Two plates typed differently by two operators normalise to the same value and compare equal, so a lookup by plate needs no "same plate?" helper. Two freshly built entities with the same id compare *unequal* — the correct default, because entity equality is a deliberate decision about identity, made by comparing ids, never fields.

### Make illegal states unrepresentable

The second job of a value type is to stop bad data once, at the edge, instead of re-checking it in every rule. Give the case class a private constructor and a smart constructor returning `Either[DomainError, T]`; from then on the type is the proof. `redeemWash(plate: Plate, …)` cannot be called with `"??"`, because the caller had to go through `Plate.parse` to get the argument. With `plate: String`, every call site becomes a place where an unvalidated string enters and the validation spreads until the copies disagree.

```scala
println(s"  Plate.parse(\"??\")         = ${Plate.parse("??")}")
println(s"  Money.ofCents(3990)       = ${Money.ofCents(3990)}")
println(s"  Money.ofCents(-1)         = ${Money.ofCents(-1)}")
println(s"  PlanId.parse(\"gold\")      = ${PlanId.parse("gold")}")
```

```text
  Plate.parse("??")         = Left(InvalidPlate(??))
  Money.ofCents(3990)       = Right(EUR 39.90)
  Money.ofCents(-1)         = Left(NegativeMoney(-1))
  PlanId.parse("gold")      = Left(UnknownPlan(gold))
```

Each rejection is a named domain error, not an exception or a `null`, so it can be shown to an operator or counted in a dashboard. Negative money is unconstructible, so no downstream rule has to ask whether a price might be below zero.

### The aggregate: a cluster with exactly one door

> "A DDD aggregate is a cluster of domain objects that can be treated as a single unit."
>
> — Martin Fowler, *DDD_Aggregate*, 23 April 2013, https://martinfowler.com/bliki/DDD_Aggregate.html

The cluster has a single designated entity through which everything outside must go:

> "An aggregate will have one of its component objects be the aggregate root. Any references from outside the aggregate should only go to the aggregate root."
>
> — Martin Fowler, *DDD_Aggregate*, 23 April 2013, https://martinfowler.com/bliki/DDD_Aggregate.html

```mermaid
flowchart TD
  subgraph ORD["Order aggregate"]
    R["Order (aggregate root)"]
    L1["LineItem"]
    L2["LineItem"]
    R --> L1
    R --> L2
  end
  OUT["anything outside: service, repository, UI"] --> R
  OUT -.->|"forbidden: no reference straight to a LineItem"| L1
  R -->|"customerId"| CU["Customer (a different aggregate)"]
  L1 -->|"productId"| PR["Product (a different aggregate)"]
```

*Figure 1: Fowler's order-and-line-items example drawn out — the root is the only legal entry point, other aggregates are reached by id. Adapted from Martin Fowler, DDD_Aggregate, https://martinfowler.com/bliki/DDD_Aggregate.html (the entry has no diagram; this is its text as a drawing).*

And the boundary is a transaction boundary:

> "Transactions should not cross aggregate boundaries."
>
> — Martin Fowler, *DDD_Aggregate*, 23 April 2013, https://martinfowler.com/bliki/DDD_Aggregate.html

So an aggregate is three things at once: a graph of objects, a **consistency boundary** (every invariant inside it holds before and after each transaction), and the **unit of loading and saving** — a repository hands you a whole aggregate or nothing.

### The Membership aggregate

```mermaid
flowchart TD
  REPO["MembershipRepository: loads and saves the whole aggregate"] --> ROOT
  subgraph AGG["Membership aggregate = the consistency boundary"]
    ROOT["Membership (aggregate root): id, lastIncludedWashOn"]
    ROOT --> PID["PlanId (value object)"]
    ROOT --> PL["Plate (value object), 0..n"]
    ROOT --> BP["BillingPeriod (value object)"]
    PL --- INV["invariants, true after every transaction: plates within the plan limit; one included wash per calendar day; no backdated redemption"]
  end
  subgraph OUT["outside the boundary - a separate transaction"]
    BUS["event publisher"] -.->|"eventually consistent"| WT["WashTransaction (its own aggregate root)"]
  end
  ROOT -->|"domain event: WashRedeemed"| BUS
  WT -.->|"membershipId only, never an object reference"| ROOT
```

*Figure 2: the car-wash Membership aggregate — value objects and invariants inside the boundary, WashTransaction outside holding only a membershipId. Source: drawn from Fowler, DDD_Aggregate, https://martinfowler.com/bliki/DDD_Aggregate.html and Vernon, Effective Aggregate Design I–II, https://www.dddcommunity.org/library/vernon_2011/.*

Because the boundary is where the invariants live, the root is the only place that may say yes. The factory refuses to build an invalid aggregate at all, and every accepted command returns the new state *with the events it caused*.

```scala
val bad = Membership.open("m-4471", basic, Vector(p1, p2, p3), period)
println(s"  open(basic, 3 plates)  -> ${bad.left.toOption.get}")
val (m0, opened) =
  Membership.open("m-4471", family, Vector(p1, p2), period).toOption.get
println(s"  open(family, 2 plates) -> accepted")
println(s"  events : ${opened.mkString(", ")}")
```

```text
  open(basic, 3 plates)  -> TooManyPlatesForPlan(basic,1,3)
  open(family, 2 plates) -> accepted
  events : MembershipOpened(m-4471,family,2,2026-12-01..2026-12-31)
```

A `basic` plan allows one plate, so opening a membership with three never produces a `Membership` value — there is no half-built object for a later rule to find. The accepted call returns `(state, events)`, the shape every command on the root uses.

### How big should it be?

The boundary's size is the whole design, and Vernon's first rule is to let the business, not the object graph, decide:

> "When trying to discover the aggregates in a bounded context, we must understand the model's true invariants."
>
> — Vaughn Vernon, *Effective Aggregate Design, Part I: Modeling a Single Aggregate*, 2011, https://dddcommunity.org/wp-content/uploads/files/pdf_articles/Vernon_2011_1.pdf

A *true* invariant must hold at the end of every single transaction. "A membership may not have more plates than its plan allows" is one; "the monthly revenue report matches the ledger" is not, because it may lag. Everything that is not a true invariant is an excuse to grow the aggregate, and the rule for that is blunt:

> "Rather, limit the aggregate to just the root entity and a minimal number of attributes and/or value-typed properties."
>
> — Vaughn Vernon, *Effective Aggregate Design, Part I: Modeling a Single Aggregate*, 2011, https://dddcommunity.org/wp-content/uploads/files/pdf_articles/Vernon_2011_1.pdf

Part II adds the rule that keeps small aggregates working together:

> "Prefer references to external aggregates only by their globally unique identity, not by holding a direct object reference"
>
> — Vaughn Vernon, *Effective Aggregate Design, Part II: Making Aggregates Work Together*, 2011, https://www.dddcommunity.org/wp-content/uploads/files/pdf_articles/Vernon_2011_2.pdf

His justification is a sentence of Evans' that most readers skim past — "Any rule that spans AGGREGATES will not be expected to be up-to-date at all times" (Evans, *Domain-Driven Design*, 2003, ch. 6 "The Life Cycle of a Domain Object", the Aggregate pattern, p. 128, quoted in Vernon, *Effective Aggregate Design, Part II*, 2011). Rules inside a boundary are transactional; rules across boundaries are eventually consistent, by permission.

![rows loaded and root writes per day under three aggregate designs, log scale](assets/2026-12-26-1-chart-1.png)

*Figure 3: the price of a fat boundary — the wash history inside Membership makes every redemption load 421 rows and funnel six writes a day through one root row. Generated from the lab output (STEP 5, `python3 dojo/engine/run_lab.py 2026-12-26-1`).*

### Domain events and repositories

If one transaction may change only one aggregate, something else must carry the change outward: a **domain event**, a named past-tense fact — `WashRedeemed`, `PlanChanged` — emitted by the root when it accepts a command. The handler saves the aggregate and publishes its events in the same transaction; other aggregates subscribe and catch up on their own time. A **repository** is the matching storage interface: one per aggregate, loading and saving the whole aggregate by root id and nothing smaller, which is what makes "one aggregate per transaction" enforceable rather than aspirational.

```mermaid
sequenceDiagram
  participant CH as Command handler
  participant RP as MembershipRepository
  participant MB as Membership root
  participant EV as Event publisher
  participant WT as WashTransaction aggregate
  CH->>RP: load m-4471
  RP-->>CH: the whole aggregate, 1 row
  CH->>MB: redeemWash KA1234AB on 2026-12-07
  MB-->>CH: Right next state plus WashRedeemed
  CH->>RP: save next state
  Note over CH,RP: one transaction, one aggregate
  CH->>EV: publish WashRedeemed
  EV-->>WT: record the wash, eventually
```

*Figure 4: the command path — load whole, decide inside the root, save one aggregate, publish the event the other aggregate catches up on. Source: drawn from Vernon, Effective Aggregate Design Part II, https://www.dddcommunity.org/wp-content/uploads/files/pdf_articles/Vernon_2011_2.pdf.*

## Lab
**The question:** can a `Membership` aggregate enforce both of its invariants from inside its own boundary — and what does the boundary's size cost per command?

Copy the program into `Lab.scala` and run `scala Lab.scala` (Scala 3.3, standard library only), or `python3 dojo/engine/run_lab.py 2026-12-26-1` from the repo root. Roughly five minutes.

### Step 1 — value objects
`Plate`, `Money`, `PlanId` and `BillingPeriod` are case classes with private constructors and smart constructors returning `Either[DomainError, T]`. The step prints two differently typed plates comparing equal, three rejections, and two entities with the same id comparing unequal.

### Step 2 — open the aggregate
`Membership.open` checks invariant 1 *before* a `Membership` exists, so there is no invalid aggregate to repair. It prints the refusal for `basic` with three plates, then the accepted `family` membership with its opening event and monthly price.

### Step 3 — eight commands, one transaction each
Four plate/redeem/plan commands succeed and four are refused. Every row prints the command, the verdict, the state *after* it, and either the events produced or the named error. Nothing outside the root decides anything.

### Step 4 — what the boundary caught
A count per error type, so you can see each invariant fire exactly once.

### Step 5 — aggregate size
Three candidate boundaries, costed against the same history (420 lifetime washes, 31 this period, 6 washes a day): rows a repository must load and save per `redeemWash`, and writes that must serialise on the root row per day. These six numbers are Figure 3.

### Step 6 — the WashTransaction decision
The program prints the two-sentence justification, with the live value of the one field that makes the decision.

```scala
// file: Lab.scala
import java.time.LocalDate

// ---------- 1. every refusal has a name ----------
enum DomainError:
  case InvalidPlate(raw: String)
  case UnknownPlan(raw: String)
  case NegativeMoney(cents: Long)
  case TooManyPlatesForPlan(plan: String, limit: Int, asked: Int)
  case DowngradeWouldStrandPlates(plan: String, limit: Int, registered: Int)
  case WashAlreadyRedeemedOn(day: LocalDate)
  case BackdatedWash(asked: LocalDate, lastRedeemed: LocalDate)
  case PlateNotOnMembership(plate: String)
  case OutsideBillingPeriod(day: LocalDate)

import DomainError.*

// ---------- 2. value objects: immutable, equal by value, validated once ----------
final case class Plate private (value: String)
object Plate:
  def parse(raw: String): Either[DomainError, Plate] =
    val t = raw.trim.toUpperCase.filter(_.isLetterOrDigit)
    if t.length >= 6 && t.length <= 8 && t.exists(_.isDigit) && t.exists(_.isLetter)
    then Right(Plate(t)) else Left(InvalidPlate(raw))

final case class Money private (cents: Long):
  def +(o: Money): Money = Money(cents + o.cents)
  override def toString: String = f"EUR ${cents / 100.0}%.2f"
object Money:
  def ofCents(c: Long): Either[DomainError, Money] =
    if c >= 0 then Right(Money(c)) else Left(NegativeMoney(c))

final case class PlanId private (code: String)
object PlanId:
  private val catalogue: Map[String, (Int, Long)] =
    Map("basic" -> (1, 1990L), "family" -> (3, 3990L), "fleet" -> (10, 11990L))
  def parse(raw: String): Either[DomainError, PlanId] =
    val c = raw.trim.toLowerCase
    if catalogue.contains(c) then Right(PlanId(c)) else Left(UnknownPlan(raw))
  def maxPlates(p: PlanId): Int = catalogue(p.code)._1
  def monthlyPrice(p: PlanId): Money = Money.ofCents(catalogue(p.code)._2).toOption.get

final case class BillingPeriod private (startsOn: LocalDate, endsOn: LocalDate):
  def covers(d: LocalDate): Boolean = !d.isBefore(startsOn) && !d.isAfter(endsOn)
  override def toString: String = s"$startsOn..$endsOn"
object BillingPeriod:
  def monthFrom(d: LocalDate): BillingPeriod = BillingPeriod(d, d.plusMonths(1).minusDays(1))

// ---------- 3. domain events: what the aggregate tells the world ----------
enum Event:
  case MembershipOpened(id: String, plan: String, plates: Int, period: String)
  case PlateRegistered(id: String, plate: String)
  case WashRedeemed(id: String, plate: String, on: LocalDate)
  case PlanChanged(id: String, from: String, to: String, effective: LocalDate)

import Event.*

type Decision = Either[DomainError, (Membership, List[Event])]

// ---------- 4. the aggregate root ----------
final case class Membership private (
    id: String,
    planId: PlanId,
    plates: Vector[Plate],
    period: BillingPeriod,
    lastIncludedWashOn: Option[LocalDate]
):
  def platesAllowed: Int = PlanId.maxPlates(planId)

  def registerPlate(p: Plate): Decision =
    if plates.contains(p) then Right((this, Nil))
    else if plates.size + 1 > platesAllowed then
      Left(TooManyPlatesForPlan(planId.code, platesAllowed, plates.size + 1))
    else Right((copy(plates = plates :+ p), List(PlateRegistered(id, p.value))))

  def redeemWash(plate: Plate, at: LocalDate): Decision =
    if !plates.contains(plate) then Left(PlateNotOnMembership(plate.value))
    else if !period.covers(at) then Left(OutsideBillingPeriod(at))
    else lastIncludedWashOn match
      case Some(d) if d == at       => Left(WashAlreadyRedeemedOn(at))
      case Some(d) if d.isAfter(at) => Left(BackdatedWash(at, d))
      case _ => Right((copy(lastIncludedWashOn = Some(at)),
                       List(WashRedeemed(id, plate.value, at))))

  def changePlan(next: PlanId): Decision =
    if next == planId then Right((this, Nil))
    else if plates.size > PlanId.maxPlates(next) then
      Left(DowngradeWouldStrandPlates(next.code, PlanId.maxPlates(next), plates.size))
    else Right((copy(planId = next),
                List(PlanChanged(id, planId.code, next.code, period.endsOn.plusDays(1)))))

  def state: String =
    s"plan=${planId.code}($platesAllowed) plates=${plates.size}" +
      s" lastWash=${lastIncludedWashOn.map(_.toString).getOrElse("none      ")}"

object Membership:
  def open(id: String, plan: PlanId, plates: Vector[Plate], period: BillingPeriod): Decision =
    val distinct = plates.distinct
    if distinct.size > PlanId.maxPlates(plan) then
      Left(TooManyPlatesForPlan(plan.code, PlanId.maxPlates(plan), distinct.size))
    else
      val m = Membership(id, plan, distinct, period, None)
      Right((m, List(MembershipOpened(id, plan.code, distinct.size, period.toString))))

// ---------- 5. commands, one aggregate per transaction ----------
enum Command:
  case Register(raw: String)
  case Redeem(raw: String, on: String)
  case Change(raw: String)

import Command.*

@main def lab(): Unit =
  val line = "-" * 86

  println("STEP 1 - value objects: equal by value, validated once at the edge")
  val a = Plate.parse("ka 1234 ab")
  val b = Plate.parse("KA1234AB")
  println(s"  Plate.parse(\"ka 1234 ab\") = $a")
  println(s"  Plate.parse(\"KA1234AB\")   = $b")
  println(s"  a == b                    = ${a == b}")
  println(s"  Plate.parse(\"??\")         = ${Plate.parse("??")}")
  println(s"  Money.ofCents(3990)       = ${Money.ofCents(3990)}")
  println(s"  Money.ofCents(-1)         = ${Money.ofCents(-1)}")
  println(s"  PlanId.parse(\"gold\")      = ${PlanId.parse("gold")}")
  final class Ref(val id: String)
  val sameRef = new Ref("m-4471") == new Ref("m-4471")
  println(s"  new Ref(\"m-4471\") == new Ref(\"m-4471\") = $sameRef")
  println(line)

  println("STEP 2 - open the aggregate (invariant 1 is checked before it exists)")
  val family = PlanId.parse("family").toOption.get
  val basic  = PlanId.parse("basic").toOption.get
  val fleet  = PlanId.parse("fleet").toOption.get
  val p1 = Plate.parse("KA1234AB").toOption.get
  val p2 = Plate.parse("KA5678CD").toOption.get
  val p3 = Plate.parse("AA9090XX").toOption.get
  val period = BillingPeriod.monthFrom(LocalDate.parse("2026-12-01"))
  val bad = Membership.open("m-4471", basic, Vector(p1, p2, p3), period)
  println(s"  open(basic, 3 plates)  -> ${bad.left.toOption.get}")
  val (m0, opened) = Membership.open("m-4471", family, Vector(p1, p2), period).toOption.get
  println(s"  open(family, 2 plates) -> accepted")
  println(s"  state  : ${m0.state}  period=${m0.period}")
  println(s"  events : ${opened.mkString(", ")}")
  println(s"  price  : ${PlanId.monthlyPrice(m0.planId)} per period")
  println(line)

  println("STEP 3 - eight commands through the root, one transaction each")
  val cmds = List(
    Register("AA9090XX"), Register("BC4242ZZ"),
    Redeem("KA1234AB", "2026-12-07"), Redeem("KA5678CD", "2026-12-07"),
    Redeem("AA9090XX", "2026-12-08"), Redeem("BC4242ZZ", "2026-12-08"),
    Change("basic"), Change("fleet")
  )
  println(f"   # | ${"command"}%-32s | result | state after")
  var m = m0
  var accepted = 0
  var eventsOut = List.empty[Event]
  var rejections = Map.empty[String, Int]
  cmds.zipWithIndex.foreach { case (c, i) =>
    val label = c match
      case Register(raw)   => s"registerPlate($raw)"
      case Redeem(raw, on) => s"redeemWash($raw, $on)"
      case Change(raw)     => s"changePlan($raw)"
    val decision: Decision = c match
      case Register(raw)   => Plate.parse(raw).flatMap(m.registerPlate)
      case Redeem(raw, on) => Plate.parse(raw).flatMap(pl => m.redeemWash(pl, LocalDate.parse(on)))
      case Change(raw)     => PlanId.parse(raw).flatMap(m.changePlan)
    decision match
      case Right((next, evs)) =>
        m = next
        accepted += 1
        eventsOut = eventsOut ++ evs
        println(f"  ${i + 1}%2d | $label%-32s | ACCEPT | ${m.state}")
        evs.foreach(e => println(f"     | ${""}%-32s |  event | $e"))
      case Left(err) =>
        rejections = rejections.updated(err.productPrefix, rejections.getOrElse(err.productPrefix, 0) + 1)
        println(f"  ${i + 1}%2d | $label%-32s | REJECT | ${m.state}")
        println(f"     | ${""}%-32s |  error | $err")
  }
  println(line)

  println("STEP 4 - what the boundary caught")
  println(s"  commands=${cmds.size} accepted=$accepted rejected=${cmds.size - accepted} events=${eventsOut.size}")
  rejections.toList.sortBy(_._1).foreach { case (k, v) => println(f"  rejected by $k%-28s $v") }
  println(s"  plates now: ${m.plates.map(_.value).mkString(", ")}")
  println(line)

  println("STEP 5 - aggregate size: what one redeemWash costs under three designs")
  val washesAllTime = 420
  val washesThisPeriod = 31
  val washesPerDay = 6
  println(s"  history: washesAllTime=$washesAllTime washesThisPeriod=$washesThisPeriod" +
          s" plates=${m.plates.size} washesPerDay=$washesPerDay")
  case class Design(name: String, rowsLoaded: Int, rootWritesPerDay: Int, note: String)
  val designs = List(
    Design("A whole history inside", 1 + washesAllTime, washesPerDay, "root + every wash ever"),
    Design("B this period inside", 1 + washesThisPeriod, washesPerDay, "root + this period's washes"),
    Design("C root + value objects", 1, 1, "root row only; wash is its own aggregate")
  )
  println(f"  ${"design"}%-24s | ${"rowsLoaded"}%10s | ${"rootWrites/day"}%14s | contents")
  designs.foreach(d => println(f"  ${d.name}%-24s | ${d.rowsLoaded}%10d | ${d.rootWritesPerDay}%14d | ${d.note}"))
  println(s"  ratio A:C rowsLoaded = ${designs.head.rowsLoaded}:${designs.last.rowsLoaded}" +
          s"  rootWrites = ${designs.head.rootWritesPerDay}:${designs.last.rootWritesPerDay}")
  println(line)

  println("STEP 6 - does WashTransaction belong in the Membership aggregate?")
  println("  No. The only membership rule a wash must respect is 'at most one included wash")
  println("  per day', and the root enforces it from one field (lastIncludedWashOn =")
  println(s"  ${m.lastIncludedWashOn.getOrElse("none")}), so not a single WashTransaction has to be loaded to decide.")
  println("  Putting them inside would pull 420 rows into every transaction and serialise 6")
  println("  unrelated wash writes a day on one root row, for consistency nobody asked for.")

  assert(accepted == 4, s"expected 4 accepted, got $accepted")
  assert(rejections.getOrElse("TooManyPlatesForPlan", 0) == 1, "invariant 1 must fire once")
  assert(rejections.getOrElse("WashAlreadyRedeemedOn", 0) == 1, "invariant 2 must fire once")
  assert(rejections.getOrElse("DowngradeWouldStrandPlates", 0) == 1, "downgrade guard must fire once")
  println("\nassertions passed: both invariants were enforced inside the boundary, not by the caller")
```

Real output (`python3 dojo/engine/run_lab.py 2026-12-26-1`):

```text
STEP 1 - value objects: equal by value, validated once at the edge
  Plate.parse("ka 1234 ab") = Right(Plate(KA1234AB))
  Plate.parse("KA1234AB")   = Right(Plate(KA1234AB))
  a == b                    = true
  Plate.parse("??")         = Left(InvalidPlate(??))
  Money.ofCents(3990)       = Right(EUR 39.90)
  Money.ofCents(-1)         = Left(NegativeMoney(-1))
  PlanId.parse("gold")      = Left(UnknownPlan(gold))
  new Ref("m-4471") == new Ref("m-4471") = false
--------------------------------------------------------------------------------------
STEP 2 - open the aggregate (invariant 1 is checked before it exists)
  open(basic, 3 plates)  -> TooManyPlatesForPlan(basic,1,3)
  open(family, 2 plates) -> accepted
  state  : plan=family(3) plates=2 lastWash=none        period=2026-12-01..2026-12-31
  events : MembershipOpened(m-4471,family,2,2026-12-01..2026-12-31)
  price  : EUR 39.90 per period
--------------------------------------------------------------------------------------
STEP 3 - eight commands through the root, one transaction each
   # | command                          | result | state after
   1 | registerPlate(AA9090XX)          | ACCEPT | plan=family(3) plates=3 lastWash=none      
     |                                  |  event | PlateRegistered(m-4471,AA9090XX)
   2 | registerPlate(BC4242ZZ)          | REJECT | plan=family(3) plates=3 lastWash=none      
     |                                  |  error | TooManyPlatesForPlan(family,3,4)
   3 | redeemWash(KA1234AB, 2026-12-07) | ACCEPT | plan=family(3) plates=3 lastWash=2026-12-07
     |                                  |  event | WashRedeemed(m-4471,KA1234AB,2026-12-07)
   4 | redeemWash(KA5678CD, 2026-12-07) | REJECT | plan=family(3) plates=3 lastWash=2026-12-07
     |                                  |  error | WashAlreadyRedeemedOn(2026-12-07)
   5 | redeemWash(AA9090XX, 2026-12-08) | ACCEPT | plan=family(3) plates=3 lastWash=2026-12-08
     |                                  |  event | WashRedeemed(m-4471,AA9090XX,2026-12-08)
   6 | redeemWash(BC4242ZZ, 2026-12-08) | REJECT | plan=family(3) plates=3 lastWash=2026-12-08
     |                                  |  error | PlateNotOnMembership(BC4242ZZ)
   7 | changePlan(basic)                | REJECT | plan=family(3) plates=3 lastWash=2026-12-08
     |                                  |  error | DowngradeWouldStrandPlates(basic,1,3)
   8 | changePlan(fleet)                | ACCEPT | plan=fleet(10) plates=3 lastWash=2026-12-08
     |                                  |  event | PlanChanged(m-4471,family,fleet,2027-01-01)
--------------------------------------------------------------------------------------
STEP 4 - what the boundary caught
  commands=8 accepted=4 rejected=4 events=4
  rejected by DowngradeWouldStrandPlates   1
  rejected by PlateNotOnMembership         1
  rejected by TooManyPlatesForPlan         1
  rejected by WashAlreadyRedeemedOn        1
  plates now: KA1234AB, KA5678CD, AA9090XX
--------------------------------------------------------------------------------------
STEP 5 - aggregate size: what one redeemWash costs under three designs
  history: washesAllTime=420 washesThisPeriod=31 plates=3 washesPerDay=6
  design                   | rowsLoaded | rootWrites/day | contents
  A whole history inside   |        421 |              6 | root + every wash ever
  B this period inside     |         32 |              6 | root + this period's washes
  C root + value objects   |          1 |              1 | root row only; wash is its own aggregate
  ratio A:C rowsLoaded = 421:1  rootWrites = 6:1
--------------------------------------------------------------------------------------
STEP 6 - does WashTransaction belong in the Membership aggregate?
  No. The only membership rule a wash must respect is 'at most one included wash
  per day', and the root enforces it from one field (lastIncludedWashOn =
  2026-12-08), so not a single WashTransaction has to be loaded to decide.
  Putting them inside would pull 420 rows into every transaction and serialise 6
  unrelated wash writes a day on one root row, for consistency nobody asked for.

assertions passed: both invariants were enforced inside the boundary, not by the caller
```

### Reading the output

**Step 1 and 2 — the value types.** `Plate.parse("ka 1234 ab")` and `Plate.parse("KA1234AB")` both produce `Right(Plate(KA1234AB))`, and `a == b` is `true`: the smart constructor strips spaces and upper-cases, so normalisation happens once rather than at every comparison. `new Ref("m-4471") == new Ref("m-4471")` is `false` — reference equality, the right default for an entity. Three bad inputs come back as named `Left`s, and `Membership.open(basic, 3 plates)` is refused with `TooManyPlatesForPlan(basic,1,3)`: plan `basic` allows 1, the caller asked for 3.

**Verdict:** illegal values and illegal aggregates are unconstructible, so every rule below this line can assume valid inputs.

**Step 3 — one row per command.** Columns: `#` the command's order; `command` the call on the root; `result` ACCEPT or REJECT; `state after` the root's state *after* the attempt — `plan=family(3)` means plan `family` with a 3-plate limit, `plates=3` the plates registered now, `lastWash` the only wash state the root keeps. Lower is better for `plates` only in the sense that it must never exceed the number in brackets.

| # | command | result | why |
|---|---|---|---|
| 1 | registerPlate(AA9090XX) | ACCEPT | 2 + 1 = 3, and 3 ≤ 3 |
| 2 | registerPlate(BC4242ZZ) | REJECT | 3 + 1 = 4 > 3 → `TooManyPlatesForPlan(family,3,4)` |
| 3 | redeemWash(KA1234AB, 2026-12-07) | ACCEPT | `lastWash` was none → set to 2026-12-07 |
| 4 | redeemWash(KA5678CD, 2026-12-07) | REJECT | `lastWash` already 2026-12-07 → `WashAlreadyRedeemedOn` |
| 5 | redeemWash(AA9090XX, 2026-12-08) | ACCEPT | 2026-12-08 ≠ 2026-12-07 and is later |
| 6 | redeemWash(BC4242ZZ, 2026-12-08) | REJECT | that plate was never registered (command 2 failed) |
| 7 | changePlan(basic) | REJECT | `basic` allows 1 < 3 registered → `DowngradeWouldStrandPlates(basic,1,3)` |
| 8 | changePlan(fleet) | ACCEPT | `fleet` allows 10 ≥ 3, effective 2027-01-01 |

Trace command 2 digit by digit: `plates.size` is 3, `plates.size + 1` is 4, `platesAllowed` for `family` is 3, and `4 > 3`, so the root returns `Left(TooManyPlatesForPlan("family", 3, 4))` and the state line is byte-for-byte the same as after command 1 — a rejected command mutates nothing. Command 7 is the interesting one: it is invariant 1 being enforced by a *different* command. A downgrade is not a plate operation, but it changes the limit the plate rule is measured against, so the root has to re-check the rule before allowing it. That is exactly the kind of coupling an aggregate exists to hold in one place.

**Verdict:** both required invariants (plate limit, one included wash per day) fired once each, from inside the root, with no caller-side validation — and the plan change was caught by the same boundary.

**Step 4 — the tally.** `commands=8 accepted=4 rejected=4 events=4`: one event per accepted command, four distinct named errors, one occurrence each. Events equal to accepted commands is the property you want — the aggregate never silently changes state without saying what happened.

**Verdict:** the four assertions at the end of the program pass, so the invariants are tested, not just asserted in prose.

**Step 5 — what the boundary costs.** Columns: `rowsLoaded` is what a repository must read and write back for one `redeemWash` under that design (lower is better); `rootWrites/day` is how many writes a day must serialise on the single root row (lower is better, because every one of them is a lock and a potential optimistic-concurrency retry).

| design | rowsLoaded | rootWrites/day | contents |
|---|---|---|---|
| A whole history inside | 421 | 6 | root + every wash ever |
| B this period inside | 32 | 6 | root + this period's washes |
| C root + value objects | 1 | 1 | root row only; wash is its own aggregate |

The arithmetic: design A loads 1 root row + 420 lifetime `WashTransaction` rows = **421**; B loads 1 + 31 = **32**; C loads **1**, because `Plate`, `PlanId` and `BillingPeriod` are value objects serialised *into* the root row, not separate rows. For writes, A and B must write the root for all 6 washes a day (the wash lives inside the boundary), while C writes the root only for the single *included* wash — the other 5 are paid washes that touch no membership rule and write only their own `WashTransaction` row. So 421 : 1 on rows and 6 : 1 on contention.

**Verdict:** the invariants cost one field (`lastIncludedWashOn`), not a collection, so the small boundary is not a compromise — it enforces exactly the same two rules with 1/421 of the I/O.

**Step 6 — the decision.** `WashTransaction` stays outside. The only membership rule a wash must satisfy is "at most one included wash per calendar day", and the root decides that from `lastIncludedWashOn = 2026-12-08` without loading a single transaction; everything else about a wash — the lane, the package, the receipt, the price — belongs to Wash Operations and changes on its own schedule. Pulling it inside would buy transactional consistency for a rule nobody stated, and pay for it with 421-row loads and six serialised writes a day on one row.

### Cause → consequence

1. **Cause:** the business states a rule that must hold at every instant ("a plan's plate limit", "one included wash per day").
2. **Mechanism:** that rule, and only that rule, defines a consistency boundary; the root keeps the minimum state needed to check it (one `Option[LocalDate]`, not a wash collection) and refuses any command that would break it.
3. **Consequence:** the aggregate stays one row. A command loads one row, decides, writes one row, and emits an event; concurrent washes on the same membership contend only when both are *included* washes on the same day — which is the business rule itself, not an artefact of the model.
4. **In practice:** when someone in grooming asks to "just keep the wash history on the membership so we can show it", the answer is a counter-question — does any rule need the history to be correct *in the same transaction*? If not, it is a read model fed by `WashRedeemed`, and the boundary stays at one row. That question is also your early warning for the opposite failure: an aggregate that is too small, where a genuine invariant now spans two boundaries and has to be repaired by a compensating action instead of being refused outright.

## Self-check
1. Your team wants `Membership` to expose `plates: Vector[Plate]` publicly so a service can call `membership.plates(0).reassignTo(otherMember)`. Name the two DDD rules this breaks and the concrete failure it produces. <details><summary>Answer</summary>It breaks "all outside references go to the aggregate root" (the service holds and mutates an inner object directly) and, if `Plate` were mutable, value-object immutability. The concrete failure: the plate-limit and per-day invariants are enforced in `Membership`'s methods, so a change made through the inner object bypasses them entirely and the aggregate can be persisted in a state its own rules forbid. The fix is a root method, `membership.reassignPlate(plate, otherMembershipId)`, returning `Either[DomainError, (Membership, List[Event])]` — or, if the other membership must change in the same breath, two aggregates and a domain event, since a transaction may not span both.</details>
2. A wash is redeemed at a site at 23:59 and the site's till is offline until 00:10, so the command reaches the server with `at = 2026-12-07` after a wash on `2026-12-08` was already recorded. What does the lab's root do, and why is that the right behaviour for an aggregate rather than something to fix by sorting? <details><summary>Answer</summary>`redeemWash` returns `Left(BackdatedWash(2026-12-07, 2026-12-08))`: the root keeps only `lastIncludedWashOn`, so it cannot verify "one per day" for any day before the last one it saw, and it refuses rather than guess. That is correct aggregate behaviour — the boundary never accepts a command whose invariant it cannot actually check. The business fix is outside the boundary: either widen the state the root keeps (a set of days in the current period, still one row), or treat the late wash as a paid `WashTransaction` and reconcile with a credit, which is an eventual-consistency decision between two aggregates.</details>
3. Billing wants "a member's total spend this year" shown on the membership screen, and someone proposes adding `totalSpend: Money` to the `Membership` root, updated in the same transaction as every payment. Argue the decision with Vernon's rules. <details><summary>Answer</summary>Ask whether it is a true invariant: is there a command that must be refused because `totalSpend` would be wrong? No — nothing about a plate, a redemption or a plan change depends on it. It is therefore a report, and "any rule that spans AGGREGATES will not be expected to be up-to-date at all times" (Evans, quoted in Vernon, *Effective Aggregate Design, Part II*). Putting it on the root would make every payment in the Payments aggregate write the Membership row too — two aggregates in one transaction, which the rules forbid — and would add contention proportional to payment volume. Build it as a read model fed by the payment events; if the business later needs a hard spend cap enforced at redemption time, *that* is a true invariant, and the right move is to put a small `spentThisPeriod` counter on the root, not a yearly total.</details>

## Sources
- [DDD_Aggregate (Martin Fowler, bliki)](https://martinfowler.com/bliki/DDD_Aggregate.html) — Martin Fowler, 23 April 2013 — the definitions quoted in "The idea": an aggregate as a cluster treated as a single unit, the aggregate root as the only legal target of outside references, and transactions not crossing aggregate boundaries; also the order-and-line-items example redrawn as Figure 1 (whole entry; accessed 2026-12-26)
- [ValueObject (Martin Fowler, bliki)](https://martinfowler.com/bliki/ValueObject.html) — Martin Fowler, 14 November 2016 — the value-object definition (equal by the value of their properties) and the immutability rule quoted in "Entity or value object" (whole entry; accessed 2026-12-26)
- [Effective Aggregate Design (Vaughn Vernon)](https://www.dddcommunity.org/library/vernon_2011/) — Vaughn Vernon, 1 October 2011 — the three-part series' landing page, which frames aggregates as a tactical-modelling trap and points at the PDFs below (accessed 2026-12-26)
- [Effective Aggregate Design, Part I: Modeling a Single Aggregate (PDF)](https://dddcommunity.org/wp-content/uploads/files/pdf_articles/Vernon_2011_1.pdf) — Vaughn Vernon, 2011 — the "true invariants" and "small aggregates" rules, both quoted verbatim (accessed 2026-12-26)
- [Effective Aggregate Design, Part II: Making Aggregates Work Together (PDF)](https://www.dddcommunity.org/wp-content/uploads/files/pdf_articles/Vernon_2011_2.pdf) — Vaughn Vernon, 2011 — "reference other aggregates by identity", the one-instance-per-transaction rule, and the Evans sentence about rules that span aggregates (accessed 2026-12-26)
- Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software*, 2003 — ch. 5 "A Model Expressed in Software" (entities and value objects) and ch. 6 "The Life Cycle of a Domain Object" (the Aggregate, Repository and Factory patterns, p. 128) — the original formulation this rung restates; cited inline, quoted only as relayed by Vernon
- Related in your knowledge base: `06-databases-and-distributed-data/Event-Sourcing-Guide.md` for what happens when the events in Figure 4 become the system of record rather than a notification.

## Next on this track
Next on Software architecture & design: **Documenting architecture I — the C4 model** (rung 9 of 20, Intermediate).
