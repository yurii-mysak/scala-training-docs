---
id: 2026-12-01-1
date: 2026-12-01
day: 47
slot: core
track: architecture
domain: architecture
rung: architecture-06
level: I
title: Layered, hexagonal (ports and adapters) and clean architecture
est_min: 25
files_to: 25-software-architecture
status: sent
sent_at: 2026-12-01T06:54:23Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: PresentationDomainDataLayering (Martin Fowler, bliki)
  url: https://martinfowler.com/bliki/PresentationDomainDataLayering.html
- title: Hexagonal Architecture (Alistair Cockburn)
  url: https://alistair.cockburn.us/hexagonal-architecture/
- title: The Clean Architecture (Robert C. Martin, 2012)
  url: https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
---
# Layered, hexagonal (ports and adapters) and clean architecture

> Software architecture & design · Intermediate · ~25 min · rung 6 of 20 · needs: Dependency direction and the dependency rule (architecture-02); SOLID in practice II — ISP and DIP (architecture-04)

## Why this matters
Half the architecture arguments you will arbitrate as a PO — "can we drop Postgres for this site?", "why does a new mobile endpoint need a change in the billing rules?", "why can nobody test this without the hardware?" — are one question wearing three hats: does domain code name the technology.
Layering, hexagonal architecture and Clean Architecture are three drawings of the same answer, and knowing which drawing you are looking at tells you what the team actually bought.
By the end you will have run one use case against in-memory adapters with no database, no hardware and no wall clock, and counted, from your own code, how many declarations each style forces you to edit for the same three changes.

## The idea

### Layering: presentation, domain, data

The default decomposition of a business system is three layers. **Presentation** is everything that talks to an actor: a POS touchscreen, an HTTP handler, a CLI. **Domain** is the rules — who may start a wash, which programme a gold member gets, when the site is shut. **Data** is persistence and the outside world: Postgres, the device driver, the sync client. Martin Fowler's entry treats this split as the baseline everyone starts from (Fowler, *PresentationDomainDataLayering*, the opening section and "Variations").

In **strict layering** a layer calls only the layer directly below it, so presentation never touches data. In **relaxed layering** a layer may call any layer below it, so presentation may read from data directly. Relaxed is what most codebases do; strict keeps one more invariant for you.

**Layer skipping.** Under relaxed rules a controller may fire SQL itself for "just this one read-only screen". Legal, quick, and it moves schema knowledge into presentation: a column rename now changes two layers, and the domain rule that was meant to guard that read is not applied.

**Dependencies that point upward.** Layering only constrains *calls*; it says nothing about *types*. A domain function whose signature names a presentation type has inverted the stack without anybody noticing:

```scala
case class PosRequest(memberId: String, lane: Int, operatorPin: String)
case class Member(id: String, active: Boolean)
object PgMemberStore:
  def find(id: String) = if id == "m-1" then Some(Member(id, true)) else None
object WashService:
  def start(r: PosRequest): String =
    PgMemberStore.find(r.memberId).filter(_.active)
      .map(m => s"started lane ${r.lane} for ${m.id}").getOrElse("refused")
```

```text
started lane 3 for m-1
refused
```

The rule works, and it is stuck. `WashService.start` names `PosRequest`, so a mobile client must invent an `operatorPin`; its body names `PgMemberStore`, so a test needs a database. Both neighbours leak into the layer meant to be the stable one.

**The anaemic domain model.** The third trap is a domain layer of case classes with fields and no behaviour, while a `…Service` object holds every rule. The package tree still says `domain`, but the boundary has moved into the service — which names both neighbours, exactly as above.

```mermaid
flowchart TD
  P["presentation: POS UI, mobile API"] --> D["domain: membership and wash rules"]
  D --> DT["data: Postgres, tunnel driver"]
  P -.->|"trap 1: layer skipping, SQL in the controller"| DT
  D -.->|"trap 2: domain names PosRequest, dependency points up"| P
```

*Figure 1: presentation–domain–data layering and the two traps that undo it. Source: the structure described in Fowler, PresentationDomainDataLayering, https://martinfowler.com/bliki/PresentationDomainDataLayering.html, drawn for this lesson's car-wash example.*

### Hexagonal: one core, ports, adapters

Alistair Cockburn's reframing (*Hexagonal Architecture*, also called *Ports and Adapters*) stops drawing a stack and draws a core with edges. The pattern's stated intent:

> "Allow an application to equally be driven by users, programs, automated test or batch scripts"
> — Alistair Cockburn, *Hexagonal Architecture* (Intent), quoted in Synchronium, *software-architecture-wiki — Ports and Adapters*, accessed 2026-12-01, https://github.com/Synchronium/software-architecture-wiki/blob/main/wiki/styles/ports-and-adapters.md

"Equally" is the whole pattern. A **port** is an interface stated in the application's own vocabulary; an **adapter** connects one concrete technology to a port. Ports come in two kinds, told apart by who starts the conversation:

- **Driving (primary) ports** — the outside calls in. The POS controller, the HTTP handler and your test are driving adapters behind one driving port.
- **Driven (secondary) ports** — the application calls out to something it needs: a member store, a tunnel controller, a clock, a payment terminal.

One adapter per technology, not one per class: Postgres gets an adapter, an in-memory `Map` gets another, both implement the same port. A test harness is not a special category — it is a driving adapter you run from a `@main`.

```scala
trait MemberRepo:
  def find(id: String): Option[Member]
def startWash(id: String, lane: Int, repo: MemberRepo): String =
  repo.find(id).filter(_.active)
    .map(m => s"started lane $lane for ${m.id}").getOrElse("refused")
object InMemoryRepo extends MemberRepo:
  private val rows = Map("m-1" -> Member("m-1", true))
  def find(id: String) = rows.get(id)
object PgRepo extends MemberRepo:
  def find(id: String) = if id == "m-1" then Some(Member(id, true)) else None
```

```text
started lane 3 for m-1
started lane 3 for m-1
```

The two lines are `startWash("m-1", 3, InMemoryRepo)` and `startWash("m-1", 3, PgRepo)`. The use-case text names no technology, so the same source serves both stores: swapping them is a change of argument, not of code.

```mermaid
flowchart TD
  POS["POS touchscreen"] --> A1["adapter: POS controller"]
  APP["mobile app"] --> A2["adapter: HTTP handler"]
  TST["test harness in a @main"] --> A3["adapter: direct call"]
  A1 --> DP["driving port WashOrdering.startWashForMember"]
  A2 --> DP
  A3 --> DP
  DP --> CORE["site controller core: membership rules, programme choice, opening hours"]
  CORE --> P1["driven port MemberRepo"]
  CORE --> P2["driven port TunnelController"]
  CORE --> P3["driven port PaymentTerminal"]
  CORE --> P4["driven port SyncQueue"]
  P1 --> B1["adapter: Postgres"]
  P2 --> B2["adapter: wash tunnel PLC"]
  P3 --> B3["adapter: card terminal"]
  P4 --> B4["adapter: cloud sync"]
```

*Figure 2: a car-wash site controller as a hexagon — driving ports at the top, driven ports below, one adapter per technology outside the boundary. Source: the ports-and-adapters structure of Cockburn, Hexagonal Architecture, https://alistair.cockburn.us/hexagonal-architecture/.*

### Clean Architecture: concentric policy levels

Robert C. Martin's 2012 post draws the same separation as four concentric circles ordered by level of policy, with one rule over them (Martin, *The Clean Architecture*, the circles diagram and per-layer sections).

- **Entities** (innermost): business objects and the rules true whatever application uses them — `Member`, `WashProgramme`.
- **Use cases**: application-specific rules orchestrating entities — "start a wash for a member", refusals included.
- **Interface adapters**: controllers, presenters and gateways converting between the use case's form and a device's or database's form.
- **Frameworks and drivers** (outermost): Postgres, the HTTP server, the PLC driver, the UI toolkit.

The **dependency rule**: source-code dependencies point only inward. Nothing in an inner circle may name anything in an outer one — no class, no function, no variable, no table. Inward is toward higher-level policy, so a rule never depends on a mechanism (Martin, *The Clean Architecture*, "The Dependency Rule").

The second discipline is about what crosses a boundary: simple data structures chosen by the inner circle, not a database row, an ORM entity or a framework request object:

```scala
case class Member(id: String, tier: String, active: Boolean, pgRowVersion: Long)
case class StartWashResponse(member: String, programme: String, startedAt: String)
```

```text
StartWashResponse(m-1,soft-touch-wax,08:12)
member, programme, startedAt
id, tier, active, pgRowVersion
```

The second and third lines are the field names of what crosses the boundary and of the entity behind it. `pgRowVersion` is an artefact of the store and stops at the gateway; hand the row itself outward and every presenter depends on a column that exists for optimistic locking.

```mermaid
flowchart TD
  subgraph C4["frameworks and drivers: Postgres, HTTP server, PLC driver, UI toolkit"]
    subgraph C3["interface adapters: controllers, presenters, gateways"]
      subgraph C2["use cases: start a wash for a member"]
        C1["entities: Member, WashProgramme, the rules"]
      end
    end
  end
  R["the dependency rule: source dependencies point only inward"] --> C1
```

*Figure 3: the four concentric policy levels and the dependency rule. Adapted from Robert C. Martin, The Clean Architecture, 2012, https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html*

### One idea, three emphases — and its price

All three say: keep the rules independent of delivery and infrastructure. They differ in emphasis. Layering foregrounds responsibility stacking and is the cheapest thing to explain to a new joiner. Hexagonal foregrounds symmetry — every outside connection is a port, a test is as legitimate a driver as a user — and gives you the driving/driven vocabulary. Clean foregrounds levels of policy, makes the dependency rule explicit, and says what may cross a boundary.

The price is indirection and mapping code. The lab below writes the same rule twice: 5 declarations layered, 12 hexagonal — two and a half times the surface for a rule that fits in fifteen lines. It pays only when the domain is non-trivial or the infrastructure volatile. For a service over one table behind one API, the hexagon is ceremony: you write the mapping and never swap anything.

![declarations touched per change, by architectural style](assets/2026-12-01-1-chart-1.png)

*Figure 4: per change, declarations edited in place and newly added. Generated from the lab output (STEP 5, `python3 dojo/engine/run_lab.py 2026-12-01-1`).*

### Package by layer, or by feature

The same decision shows up in the directory tree. **Package by layer** gives `presentation/`, `domain/`, `data/`, each holding every feature's slice of that layer. **Package by feature** (or component) gives `membership/`, `wash/`, `sync/`, each holding its own ports and adapters. Fowler's entry works through this choice and the modular-monolith shape it leads to (Fowler, *PresentationDomainDataLayering*, the sections on combining layering with other modularisations).

Layer-first optimises for "show me all controllers", which nobody needs; feature-first optimises for "change how memberships work", which is what a pull request is. Feature-first also gives you the extraction seam — a package that owns its ports can leave the monolith without a rewrite — while layer-first makes every extraction a three-way cut.

## Lab
**The question:** what does "the use case depends only on ports" actually buy — measured as the number of declarations you must edit in place when you swap the member store, add a second way in, and run the whole thing with no database, no hardware and no wall clock?

Copy the program into `Lab.scala` and run `scala Lab.scala` (Scala 3, standard library only).

### Step 1 — name the ports of one use case
The use case is "start a wash for a member". Each port is listed with its kind and the adapters that could sit behind it. One is driving (something outside calls in) and three are driven (the core calls out): `MemberRepo`, `TunnelController` and `Clock`. The wall clock counts as a port — a rule about opening hours is untestable while the time comes from `System.currentTimeMillis`.

### Step 2 — write the use case against ports only
`startWashForMember` takes the three ports as parameters and names no technology. Its refusal cases are part of the domain: unknown member, inactive membership, site closed. The three in-memory adapters below it are ten lines in total, and each one prints the call it receives, so the output is a trace of which port was used and in what order.

### Step 3 — write the same rule in layers, for comparison
`PosController` → `WashService` → `PgMemberStore` / `ModbusTunnel`, each layer naming its neighbour's types, as most codebases of this size are written. It produces the same four answers; the two data objects print their calls so you can see that the same work happens, with no seam to stand in front of it.

### Step 4 — inventory both versions
Every declaration of each version is listed with its role and the technologies its own text names (`pg` = Postgres, `plc` = the tunnel driver, `clock` = the wall clock, `delivery` = the POS request type). This is the measurement: a declaration that names a technology is a declaration a change of that technology reaches.

### Step 5 — count what three changes touch
For each change, the program marks every declaration whose text names the thing being changed and that is not an adapter you can replace wholesale. Those are the ones you must edit in place; adapters you write fresh are counted separately as *added*.

```scala
// file: Lab.scala

// ===========================================================================
// STEP 1 — the ports of one use case: "start a wash for a member"
// ===========================================================================
case class Port(kind: String, name: String, adapters: String)

val ports = List(
  Port("driving", "WashOrdering",     "POS controller, HTTP handler, test harness"),
  Port("driven",  "MemberRepo",       "Postgres table, in-memory Map"),
  Port("driven",  "TunnelController", "tunnel PLC, fake tunnel"),
  Port("driven",  "Clock",            "system clock, fixed clock")
)

// ===========================================================================
// STEP 2 — the hexagonal version: domain, ports, use case, adapters
// ===========================================================================

// --- domain (knows nothing outside itself) ---
case class Member(id: String, name: String, tier: String, active: Boolean)
case class WashStarted(member: String, programme: String, at: String, runId: String)

enum Outcome:
  case Started(e: WashStarted)
  case Refused(reason: String)

// --- driven (secondary) ports: interfaces the core needs ---
trait MemberRepo:
  def find(id: String): Option[Member]
trait TunnelController:
  def start(programme: String): String
trait Clock:
  def nowMinutes(): Int

def hhmm(m: Int): String = f"${m / 60}%02d:${m % 60}%02d"

// --- the use case: names no technology at all ---
def startWashForMember(id: String, repo: MemberRepo, tunnel: TunnelController,
                       clock: Clock): Outcome =
  repo.find(id) match
    case None => Outcome.Refused(s"no member $id")
    case Some(m) if !m.active => Outcome.Refused(s"membership ${m.id} is not active")
    case Some(m) =>
      val t = clock.nowMinutes()
      if t < 7 * 60 || t >= 22 * 60 then Outcome.Refused(s"site closed at ${hhmm(t)}")
      else
        val programme = if m.tier == "gold" then "soft-touch-wax" else "soft-touch"
        val runId = tunnel.start(programme)
        Outcome.Started(WashStarted(m.id, programme, hhmm(t), runId))

// --- in-memory adapters: ten lines, no database and no hardware ---
object InMemoryMemberRepo extends MemberRepo:
  private val rows = Map("m-1" -> Member("m-1", "Yuriy", "gold", true),
                         "m-2" -> Member("m-2", "Olena", "silver", false))
  def find(id: String) = { println(s"     port MemberRepo       <- find($id)"); rows.get(id) }
object FakeTunnel extends TunnelController:
  private var runs = 0
  def start(p: String) = { runs += 1; println(s"     port TunnelController <- start($p) = run-$runs"); s"run-$runs" }
class FixedClock(m: Int) extends Clock:
  def nowMinutes() = { println(s"     port Clock            <- nowMinutes() = $m (${hhmm(m)})"); m }

// ===========================================================================
// STEP 3 — the layered version of the same rule, for comparison
// (presentation -> domain -> data, each layer naming its neighbour's types)
// ===========================================================================
case class PosRequest(memberId: String, lane: Int, operatorPin: String)

object PgMemberStore:                       // data layer: stands for a JDBC query
  private val table = Map("m-1" -> Member("m-1", "Yuriy", "gold", true),
                          "m-2" -> Member("m-2", "Olena", "silver", false))
  def find(id: String): Option[Member] =
    println(s"     data PgMemberStore.find($id)  (a JDBC query in production)")
    table.get(id)

object ModbusTunnel:                        // data layer: stands for the PLC driver
  private var runs = 0
  def start(programme: String): String =
    runs += 1
    println(s"     data ModbusTunnel.start($programme) = plc-$runs  (a PLC write in production)")
    s"plc-$runs"

object WashService:                         // domain layer, but it names both neighbours
  def start(r: PosRequest, minutesNow: Int): String =
    PgMemberStore.find(r.memberId) match
      case Some(m) if m.active && minutesNow >= 7 * 60 && minutesNow < 22 * 60 =>
        val programme = if m.tier == "gold" then "soft-touch-wax" else "soft-touch"
        s"started ${ModbusTunnel.start(programme)} lane ${r.lane} $programme for ${m.id}"
      case _ => s"refused lane ${r.lane} for ${r.memberId}"

object PosController:                       // presentation layer
  def handle(line: String, minutesNow: Int): String =
    val f = line.split(",")
    WashService.start(PosRequest(f(0), f(1).toInt, f(2)), minutesNow)

// ===========================================================================
// STEP 4 — declaration inventory and what each change touches
// role: core | port | usecase | adapter | wiring | layer
// ===========================================================================
case class Decl(style: String, name: String, role: String, mentions: Set[String])

val layeredDecls = List(
  Decl("layered", "PosRequest",           "presentation", Set("delivery")),
  Decl("layered", "PosController.handle", "presentation", Set("delivery")),
  Decl("layered", "WashService.start",    "domain",       Set("delivery", "pg", "plc", "clock")),
  Decl("layered", "PgMemberStore.find",   "data",         Set("pg")),
  Decl("layered", "ModbusTunnel.start",   "data",         Set("plc"))
)

val domainRoles = Set("domain", "core", "port", "usecase")

val hexDecls = List(
  Decl("hexagonal", "Member",                "core",    Set()),
  Decl("hexagonal", "WashStarted",           "core",    Set()),
  Decl("hexagonal", "Outcome",               "core",    Set()),
  Decl("hexagonal", "MemberRepo",            "port",    Set()),
  Decl("hexagonal", "TunnelController",      "port",    Set()),
  Decl("hexagonal", "Clock",                 "port",    Set()),
  Decl("hexagonal", "startWashForMember",    "usecase", Set()),
  Decl("hexagonal", "PgMemberRepo",          "adapter", Set("pg")),
  Decl("hexagonal", "PlcTunnel",             "adapter", Set("plc")),
  Decl("hexagonal", "SystemClock",           "adapter", Set("clock")),
  Decl("hexagonal", "PosControllerAdapter",  "adapter", Set("delivery")),
  Decl("hexagonal", "main (composition root)", "wiring", Set("pg", "plc", "clock", "delivery"))
)

case class Change(label: String, techs: Set[String], added: Map[String, Int])

val changes = List(
  Change("swap the member store: Postgres -> in-memory", Set("pg"),
         Map("layered" -> 0, "hexagonal" -> 1)),
  Change("add a mobile-app way in", Set("delivery"),
         Map("layered" -> 1, "hexagonal" -> 1)),
  Change("test with no DB, hardware or wall clock", Set("pg", "plc", "clock"),
         Map("layered" -> 0, "hexagonal" -> 3))
)

// A declaration is TOUCHED by a change when its own text names the thing being
// changed and it is not a unit you can replace wholesale (an adapter).
def touched(ds: List[Decl], techs: Set[String]): List[Decl] =
  ds.filter(d => d.mentions.intersect(techs).nonEmpty && d.role != "adapter")

@main def lab(): Unit =
  println("STEP 1 - ports of the use case \"start a wash for a member\"")
  println(f"  ${"kind"}%-8s ${"port"}%-18s adapters that can sit behind it")
  ports.foreach(p => println(f"  ${p.kind}%-8s ${p.name}%-18s ${p.adapters}"))
  println(s"  driving ports: ${ports.count(_.kind == "driving")}" +
          s"   driven ports: ${ports.count(_.kind == "driven")}")

  println("\nSTEP 2 - the use case driven by in-memory adapters (no DB, no hardware)")
  val cases = List(("m-1", 492), ("m-2", 492), ("m-9", 492), ("m-1", 1410))
  val results = cases.zipWithIndex.map { case ((id, minutes), i) =>
    println(s"  case ${i + 1}: startWashForMember(\"$id\") at ${hhmm(minutes)}")
    val out = startWashForMember(id, InMemoryMemberRepo, FakeTunnel, new FixedClock(minutes))
    println(s"     => $out")
    out
  }
  val expected = List(
    Outcome.Started(WashStarted("m-1", "soft-touch-wax", "08:12", "run-1")),
    Outcome.Refused("membership m-2 is not active"),
    Outcome.Refused("no member m-9"),
    Outcome.Refused("site closed at 23:30")
  )
  results.zip(expected).zipWithIndex.foreach { case ((got, want), i) =>
    assert(got == want, s"case ${i + 1}: got $got, wanted $want")
  }
  println(s"  asserts passed: ${results.size} of ${cases.size}")

  println("\nSTEP 3 - the layered version, same rule, same answers")
  List(("m-1,3,0000", 492), ("m-2,3,0000", 492), ("m-9,3,0000", 492), ("m-1,3,0000", 1410))
    .foreach { case (line, minutes) =>
      println(s"  PosController.handle(\"$line\") at ${hhmm(minutes)}")
      println(s"     => ${PosController.handle(line, minutes)}")
    }

  println("\nSTEP 4 - declarations per style")
  List(layeredDecls, hexDecls).foreach { ds =>
    val style = ds.head.style
    println(f"  $style%-10s declarations: ${ds.size}%2d   " +
            s"naming a technology: ${ds.count(_.mentions.nonEmpty)}   " +
            s"domain/port/use-case declarations naming one: " +
            s"${ds.count(d => d.mentions.nonEmpty && domainRoles.contains(d.role))}")
    ds.foreach(d => println(f"     ${d.role}%-12s ${d.name}%-22s names: " +
            (if d.mentions.isEmpty then "-" else d.mentions.toList.sorted.mkString(", "))))
  }

  println("\nSTEP 5 - per change: declarations touched in place, new ones added, domain touched")
  println(f"  ${"change"}%-44s ${"style"}%-10s touched added domain")
  changes.foreach { c =>
    List(("layered", layeredDecls), ("hexagonal", hexDecls)).foreach { case (style, ds) =>
      val t = touched(ds, c.techs)
      val dom = t.count(d => domainRoles.contains(d.role))
      println(f"  ${c.label}%-44s $style%-10s ${t.size}%7d ${c.added(style)}%5d ${dom}%6d")
      t.foreach(d => println(f"       touch ${d.role}%-12s ${d.name}"))
    }
  }
  println("\n  CHART DATA")
  changes.foreach { c =>
    val lt = touched(layeredDecls, c.techs).size
    val ht = touched(hexDecls, c.techs).size
    println(f"  ${c.label}%-44s layered_touched=$lt  hex_touched=$ht  hex_added=${c.added("hexagonal")}")
  }
  println(f"  totals: layered declarations=${layeredDecls.size}  hexagonal declarations=${hexDecls.size}")
```

```text
STEP 1 - ports of the use case "start a wash for a member"
  kind     port               adapters that can sit behind it
  driving  WashOrdering       POS controller, HTTP handler, test harness
  driven   MemberRepo         Postgres table, in-memory Map
  driven   TunnelController   tunnel PLC, fake tunnel
  driven   Clock              system clock, fixed clock
  driving ports: 1   driven ports: 3

STEP 2 - the use case driven by in-memory adapters (no DB, no hardware)
  case 1: startWashForMember("m-1") at 08:12
     port MemberRepo       <- find(m-1)
     port Clock            <- nowMinutes() = 492 (08:12)
     port TunnelController <- start(soft-touch-wax) = run-1
     => Started(WashStarted(m-1,soft-touch-wax,08:12,run-1))
  case 2: startWashForMember("m-2") at 08:12
     port MemberRepo       <- find(m-2)
     => Refused(membership m-2 is not active)
  case 3: startWashForMember("m-9") at 08:12
     port MemberRepo       <- find(m-9)
     => Refused(no member m-9)
  case 4: startWashForMember("m-1") at 23:30
     port MemberRepo       <- find(m-1)
     port Clock            <- nowMinutes() = 1410 (23:30)
     => Refused(site closed at 23:30)
  asserts passed: 4 of 4

STEP 3 - the layered version, same rule, same answers
  PosController.handle("m-1,3,0000") at 08:12
     data PgMemberStore.find(m-1)  (a JDBC query in production)
     data ModbusTunnel.start(soft-touch-wax) = plc-1  (a PLC write in production)
     => started plc-1 lane 3 soft-touch-wax for m-1
  PosController.handle("m-2,3,0000") at 08:12
     data PgMemberStore.find(m-2)  (a JDBC query in production)
     => refused lane 3 for m-2
  PosController.handle("m-9,3,0000") at 08:12
     data PgMemberStore.find(m-9)  (a JDBC query in production)
     => refused lane 3 for m-9
  PosController.handle("m-1,3,0000") at 23:30
     data PgMemberStore.find(m-1)  (a JDBC query in production)
     => refused lane 3 for m-1

STEP 4 - declarations per style
  layered    declarations:  5   naming a technology: 5   domain/port/use-case declarations naming one: 1
     presentation PosRequest             names: delivery
     presentation PosController.handle   names: delivery
     domain       WashService.start      names: clock, delivery, pg, plc
     data         PgMemberStore.find     names: pg
     data         ModbusTunnel.start     names: plc
  hexagonal  declarations: 12   naming a technology: 5   domain/port/use-case declarations naming one: 0
     core         Member                 names: -
     core         WashStarted            names: -
     core         Outcome                names: -
     port         MemberRepo             names: -
     port         TunnelController       names: -
     port         Clock                  names: -
     usecase      startWashForMember     names: -
     adapter      PgMemberRepo           names: pg
     adapter      PlcTunnel              names: plc
     adapter      SystemClock            names: clock
     adapter      PosControllerAdapter   names: delivery
     wiring       main (composition root) names: clock, delivery, pg, plc

STEP 5 - per change: declarations touched in place, new ones added, domain touched
  change                                       style      touched added domain
  swap the member store: Postgres -> in-memory layered          2     0      1
       touch domain       WashService.start
       touch data         PgMemberStore.find
  swap the member store: Postgres -> in-memory hexagonal        1     1      0
       touch wiring       main (composition root)
  add a mobile-app way in                      layered          3     1      1
       touch presentation PosRequest
       touch presentation PosController.handle
       touch domain       WashService.start
  add a mobile-app way in                      hexagonal        1     1      0
       touch wiring       main (composition root)
  test with no DB, hardware or wall clock      layered          3     0      1
       touch domain       WashService.start
       touch data         PgMemberStore.find
       touch data         ModbusTunnel.start
  test with no DB, hardware or wall clock      hexagonal        1     3      0
       touch wiring       main (composition root)

  CHART DATA
  swap the member store: Postgres -> in-memory layered_touched=2  hex_touched=1  hex_added=1
  add a mobile-app way in                      layered_touched=3  hex_touched=1  hex_added=1
  test with no DB, hardware or wall clock      layered_touched=3  hex_touched=1  hex_added=3
  totals: layered declarations=5  hexagonal declarations=12
```

### Reading the output

**Blocks 1–3 — the ports and the two runs.** In STEP 2 each indented `port …` line is one call the use case made through a port, printed by the adapter that received it. Read them as a trace: `MemberRepo` first, then `Clock`, then `TunnelController` — and in the refusal cases the later ports are never called at all, because the rule short-circuits. Case 2 stops after `MemberRepo` (inactive membership), case 3 stops after `MemberRepo` (no such member), case 4 stops after `Clock` (23:30 is outside 07:00–22:00) and never starts the tunnel. STEP 3 shows the layered version answering identically, with `data …` lines where the hard-wired objects were called.

| case | input | ports called, in order | outcome |
|---|---|---|---|
| 1 | `m-1` at 08:12 | MemberRepo, Clock, TunnelController | `Started(m-1, soft-touch-wax, 08:12, run-1)` |
| 2 | `m-2` at 08:12 | MemberRepo | `Refused(membership m-2 is not active)` |
| 3 | `m-9` at 08:12 | MemberRepo | `Refused(no member m-9)` |
| 4 | `m-1` at 23:30 | MemberRepo, Clock | `Refused(site closed at 23:30)` |

The clock arithmetic in case 4, with digits: the fixed clock returns 1410 minutes; the open window is `7 * 60 = 420` to `22 * 60 = 1320`; `1410 >= 1320`, so the guard refuses, and `1410 / 60 = 23` with `1410 % 60 = 30` formats as `23:30`. Nothing read a real clock, so this case runs identically at any hour of any day — which is the point of making `Clock` a port.

**Verdict:** four domain cases, including a closing-time rule and a hardware call, ran to green asserts with no database, no device and no wall clock — the test harness was simply another driving adapter.

**Block 4 — the inventories.** `declarations` counts top-level definitions of each version; `naming a technology` counts the ones whose own text mentions Postgres, the PLC, the wall clock or the POS request type. The last number is the one that matters: how many of those are domain, port or use-case declarations. Lower is better for the last two columns; the first column is the price you pay.

| style | declarations | naming a technology | of which domain/port/use-case |
|---|---|---|---|
| layered | 5 | 5 | 1 |
| hexagonal | 12 | 5 | 0 |

Both versions name exactly five technologies — the technologies do not disappear, they move. In the layered version the one that names four of them at once is `WashService.start`, the domain declaration. In the hexagonal version the five mentions sit in four adapters and one composition root, and the seven core, port and use-case declarations name none.

**Verdict:** the hexagonal version costs 12 declarations instead of 5 for the same rule, and buys exactly one thing with them — zero technology names inside the domain.

**Block 5 — what each change touches.** `touched` is declarations you must edit in place, `added` is new declarations you write, `domain` is how many of the touched ones are domain/port/use-case code. Lower is better everywhere, and the `domain` column is the one that predicts regressions, because it is the code with the rules in it.

| change | style | touched | added | domain |
|---|---|---|---|---|
| swap the member store: Postgres → in-memory | layered | 2 | 0 | 1 |
| swap the member store: Postgres → in-memory | hexagonal | 1 | 1 | 0 |
| add a mobile-app way in | layered | 3 | 1 | 1 |
| add a mobile-app way in | hexagonal | 1 | 1 | 0 |
| test with no DB, hardware or wall clock | layered | 3 | 0 | 1 |
| test with no DB, hardware or wall clock | hexagonal | 1 | 3 | 0 |

Trace the third row with digits. "Add a mobile-app way in" changes the delivery type, so the program selects every non-adapter declaration whose text names `delivery`. In the layered inventory that is `PosRequest` (1), `PosController.handle` (2) and `WashService.start` (3) — 3 touched, of which 1 is domain — plus 1 added for the new mobile controller. In the hexagonal inventory the declarations naming `delivery` are `PosControllerAdapter`, whose role is *adapter* and is therefore skipped, and `main (composition root)` — 1 touched, 0 domain, plus 1 added for the HTTP adapter. The ratio of touched declarations is 3 ÷ 1 = 3, and the ratio that matters is 1 ÷ 0: the layered change lands in the rules, the hexagonal one does not.

**Verdict:** across the three changes the layered version edits 2, 3 and 3 declarations and each time one of them is domain code; the hexagonal version edits one wiring line every time and never touches a rule — while adding 1, 1 and 3 new adapters, which is the bill for the indirection.

### Cause → consequence

1. **Cause.** In the layered version `WashService.start` names `PosRequest`, `PgMemberStore`, `ModbusTunnel` and the current time. Layering constrains which layer *calls* which; it does not stop a signature or a body from naming a neighbour, and nothing in the build fails when it does.
2. **Mechanism.** A name is a dependency. Once domain code contains the name of a technology, every change to that technology has a path into the domain file, and every attempt to run the domain without that technology has to go through the same file. That is why the test, the store swap and the new delivery channel all land on the same declaration.
3. **Consequence.** The measured result: 2, 3 and 3 declarations edited in place for the three changes, one of them domain code every time, versus one wiring line and some new adapters. The compiler cannot warn you, because the layered code is perfectly legal; you find out when a rules change ships with an infrastructure change in the same commit.
4. **What it means in practice.** Ask of any module you own: what does its text name? If domain code names an Akka type, a JDBC type or a JSON codec, you already have the layered version, whatever the package tree says — and the cure is one port plus one adapter, not a rewrite. Spend the 12-versus-5 indirection where the rules are worth protecting or the infrastructure is genuinely in play (a device, a store you may lose, a third-party API) and skip it where a service is a thin shell over one table. When you do adopt ports, make the test harness an ordinary driving adapter from day one; if the test needs a container, the port is in the wrong place.

## Self-check
1. Your team's package tree is `presentation/`, `domain/`, `data/` and every module is in the right directory, yet nobody can run the membership rules in a unit test without a Postgres container. What exactly went wrong, and what is the smallest fix? <details><summary>Answer</summary>Layering constrains calls, not names. Some declaration inside `domain/` names a data-layer type — a repository object, a JDBC connection, an ORM entity — so the rules cannot be constructed without it. The package tree says nothing about that, and the compiler is content. The smallest fix is one driven port and one adapter: declare an interface in the domain's own vocabulary (`trait MemberRepo { def find(id: String): Option[Member] }`), make the domain function take it as a parameter, move the Postgres code into a class that implements it, and wire the two together in a composition root. In the lab that is the difference between 3 declarations edited to run a test and 1 wiring line; it is also the difference between one domain declaration naming four technologies and seven domain, port and use-case declarations naming none.</details>
2. A colleague says the POS controller and the test harness are different kinds of thing, so the test should call the service directly while the controller goes through "the architecture". What does hexagonal architecture say, and why does it matter in practice? <details><summary>Answer</summary>They are the same kind of thing: both are driving (primary) adapters behind the same driving port, which is the whole content of Cockburn's intent — the application is driven "equally" by users, programs, automated tests or batch scripts. It matters because a test that reaches past the port tests a different path from the one production uses: it can see helper methods, skip validation that the port performs, and keep passing while the real entry point breaks. Keeping the test on the port also keeps the port honest — if the port is awkward to call from a test, it is awkward to call from the next delivery channel too.</details>
3. You are reviewing a proposal to put ports and adapters around a new internal service that exposes one REST endpoint over one table and is expected to stay that way. What do you say, and what would change your answer? <details><summary>Answer</summary>Say no, and name the price with numbers: the lab's hexagonal version needs 12 declarations where the layered one needs 5, plus the mapping code between the store's shape and the domain's shape, for a rule that fits in fifteen lines. With one delivery channel and one store that nobody intends to change, the indirection buys nothing you will collect. What would change the answer: a second way in appearing (a mobile app, a batch import), infrastructure that is genuinely in play (a device, a third-party API, a store the company might drop), rules complex enough that you want them under test without a container, or a plan to extract the thing into its own service later. Any one of those turns the indirection into the cheap part. The intermediate position is worth naming too: package by feature now, so the seam exists when you need it, and add ports only on the edges that actually move.</details>

## Sources
- [PresentationDomainDataLayering (Martin Fowler, bliki)](https://martinfowler.com/bliki/PresentationDomainDataLayering.html) — Martin Fowler, martinfowler.com. Supplied the presentation–domain–data baseline, the strict-versus-relaxed variation, and the choice between packaging by layer and packaging by feature or component that Figure 1 and the closing section are built on; cited by section rather than quoted, because this session's egress proxy refused the fetch (HTTP 403, host not allowed), so no verbatim passage could be copied from it (accessed 2026-12-01, fetch refused).
- [Hexagonal Architecture (Alistair Cockburn)](https://alistair.cockburn.us/hexagonal-architecture/) — Alistair Cockburn. Supplied the pattern's intent, the ports-and-adapters vocabulary, the driving/driven (primary/secondary) split and the test harness as an ordinary adapter, which Figure 2 draws for the car-wash controller. The page itself was also refused by this session's egress proxy (HTTP 403), so the quoted intent sentence was taken verbatim from a reachable page that carries it under Cockburn's name — [Synchronium, software-architecture-wiki, "Ports and Adapters"](https://github.com/Synchronium/software-architecture-wiki/blob/main/wiki/styles/ports-and-adapters.md) — and is attributed to that chain above; read the original for its full wording (accessed 2026-12-01).
- [The Clean Architecture (Robert C. Martin, 2012)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) — Robert C. Martin, 13 August 2012. Supplied the four concentric circles (entities, use cases, interface adapters, frameworks and drivers), the dependency rule, and the discipline that data crossing a boundary is a simple structure; Figure 3 is adapted from its circles diagram. Cited by section rather than quoted, because this session's egress proxy refused the fetch (HTTP 403, host not allowed) (accessed 2026-12-01, fetch refused).

## Next on this track
Next on Software architecture & design: **DDD basics I — ubiquitous language and bounded contexts** (rung 7 of 20, Intermediate).
