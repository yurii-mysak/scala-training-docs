---
id: 2026-12-01-2
date: 2026-12-01
day: 47
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: 'Containing an agent: sandboxes, VMs and the 93% approval problem'
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2026-12-01T07:01:41Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
- title: How we contain Claude across products
  url: https://www.anthropic.com/engineering/how-we-contain-claude
---
# Containing an agent: sandboxes, VMs and the 93% approval problem

> Fresh · AI / ML foundations · Intermediate · ~25 min · from today's feeds

## Why this matters

Anthropic's engineering team publishes *How we contain Claude across products* with a displayed date of May 25, 2026, but the page's metadata carries a modified timestamp of 2026-11-13: it is a living post, substantially updated on 2026-11-13, which is why it surfaces as today's fresh item.
It is the most detailed public account so far of how the harness around Claude Code and Cowork bounds what the agent can actually touch — process sandboxes, VMs, filesystem boundaries, egress proxies — and why per-action human approval turned out to be the weakest part of that stack.
You drive Claude Code every day and you will be asked, as a Product Owner, to sign off on agent permissions at work; this lesson tells you which of those controls carries a guarantee and which only moves a probability.

## Primer

This item sits a rung above where you are in AI/ML, so here is the bridge, in five minutes. It assumes four things about agents that your ladder has not formally covered yet.

**The agent loop.** An agent is not a single model call. It is a loop: the model emits a *tool call* (a structured request such as "read this file", "run this bash command", "fetch this URL"); a harness outside the model executes it; the result is appended to the conversation; the model is called again with the longer conversation. The loop ends when the model stops asking for tools. The model never executes anything itself — every effect in the world happens in the harness.

**Where tool output lands.** The result of each tool call is pasted back into the context window, the fixed-size token buffer that the model reads on every turn. That is the important structural fact: *data fetched from the outside world ends up in the same buffer as your instructions*, and the model has no separate channel that marks one as trusted and the other as not.

**Prompt injection.** Because of that, text in a web page, a repository file, an email or an MCP tool response can be written to read as an instruction. The model may follow it. This is not a bug you can patch; it is what you get when instructions and data share a representation. "Blast radius" is the term for how much damage the resulting action can do.

**The trust boundary.** So the boundary that matters is not inside the model, it is around the harness: what files the process can open, what network destinations it can reach, what credentials it holds. A *sandbox* is that boundary expressed in kernel primitives — syscall filters, mount namespaces, virtual machines — rather than in prompts.

This previews three rungs further up your AI/ML ladder: **Agents as distributed systems** (rung 29), **MCP and tool-use protocols in depth** (rung 30) and **Claude Code and Agent SDK patterns** (rung 31). Everything else you need, including the full Scala model, is in this lesson.

## The idea

### Bound what the agent can reach

The post's organising idea: as agents get more capable, the control that bounds damage is what the agent is *able* to touch, not the quality of per-action supervision. Anthropic names three sources of risk — user misuse, model misbehaviour, and external attackers arriving through prompt injection — and three components it defends: the environment, the model, and the external content the agent consumes (Anthropic Engineering, *How we contain Claude across products*, 2026-05-25).

> "The goal is to set a hard boundary on what an agent can reach."
> — Anthropic Engineering, *How we contain Claude across products*, 2026-05-25, https://www.anthropic.com/engineering/how-we-contain-claude

```mermaid
flowchart TD
  R1["user misuse"]
  R2["model misbehaviour"]
  R3["external attackers: prompt injection, runtime attacks"]
  D2["the model: system prompts, classifiers, probes, training changes"]
  D3["external content: MCP servers, plugins, web results"]
  D1["the environment: process sandboxes, VMs, filesystem boundaries, egress control"]
  G["a hard bound on blast radius"]
  R1 --> D2
  R2 --> D2
  R3 --> D3
  D2 -->|"shapes tendencies, offers no guarantee"| D1
  D3 -->|"narrowed tool access, e.g. read-only database credentials"| D1
  D1 --> G
```

*Figure 1: three risks, three components defended, the environment as the backstop. Adapted from Anthropic Engineering, "How we contain Claude across products", https://www.anthropic.com/engineering/how-we-contain-claude.*

### Why the human in the loop is the weakest layer

Claude Code began as pure human-in-the-loop: reads allowed, but writes, bash and network each raised a prompt. Then the telemetry came back.

> "Our telemetry showed users approved roughly 93% of permission prompts."
> — Anthropic Engineering, *How we contain Claude across products*, 2026-05-25, https://www.anthropic.com/engineering/how-we-contain-claude

A 93% approval rate makes the prompt a speed bump, not a filter; and anonymised usage data in the same post shows experienced users auto-approving roughly twice as often as new ones, so the control decays as people get productive (Anthropic Engineering, *How we contain Claude across products*, 2026-05-25). Stack probabilistic layers and the arithmetic is unforgiving:

```scala
val approve = 0.93           // telemetry: ~93% of permission prompts approved
val miss = 1.0 - 0.83        // auto mode catches ~83%, so it misses the rest
println(f"human alone:             ${approve * 100}%6.2f%% of risky calls execute")
println(f"human + classifier:      ${approve * miss * 100}%6.2f%%")
println(f"human + two classifiers: ${approve * miss * miss * 100}%6.2f%%")
println(f"one deterministic deny:  ${0.0}%6.2f%%")
```

```text
human alone:              93.00% of risky calls execute
human + classifier:       15.81%
human + two classifiers:   2.69%
one deterministic deny:    0.00%
```

Each probabilistic layer multiplies the residual by its miss rate, so it shrinks fast and never reaches zero — 93%, then 15.81%, then 2.69%. The last line carries the post's argument: a deterministic policy does not multiply the residual, it sets it to zero inside the policy.

Anthropic's answer was an OS-level sandbox under Claude Code — Seatbelt on macOS, bubblewrap on Linux — where reads stay allowed, writes are confined to the workspace and network access is denied by default (Anthropic Engineering, *How we contain Claude across products*, 2026-05-25).

> "The result was an 84% reduction in permission prompts, and we open-sourced the runtime, so the boundary is auditable."
> — Anthropic Engineering, *How we contain Claude across products*, 2026-05-25, https://www.anthropic.com/engineering/how-we-contain-claude

That buys twice over: 84% fewer interruptions *and* a stronger guarantee, because the actions that no longer prompt are the ones the kernel now refuses.

### Three patterns, by blast radius

```mermaid
flowchart TD
  subgraph P1["Pattern 1 · ephemeral container · claude.ai code execution"]
    A1["gVisor container on isolated infrastructure"]
    A2["per-session filesystem; your machine is unreachable"]
    A1 --> A2
  end
  subgraph P2["Pattern 2 · human-in-the-loop sandbox · Claude Code"]
    B1["Seatbelt on macOS, bubblewrap on Linux"]
    B2["reads allowed; writes inside the workspace; network denied by default"]
    B1 --> B2
  end
  subgraph P3["Pattern 3 · local VM · Claude Cowork"]
    C1["own kernel, own filesystem, own process table"]
    C2["only the chosen workspace and .claude are mounted"]
    C1 --> C2
  end
  P1 --> P2 --> P3
```

*Figure 2: the three patterns, by how much of your machine is in reach. Source: Anthropic Engineering, "How we contain Claude across products", 2026-05-25, https://www.anthropic.com/engineering/how-we-contain-claude.*

Pattern 1 runs server-side, so its threat model is protecting Anthropic's infrastructure and keeping tenants apart. Pattern 2 is Claude Code, whose auto mode uses a classifier to approve commands. Pattern 3 is Claude Cowork, which began by putting the whole agent loop inside a virtual machine — the Apple Virtualization framework on macOS, the Hyper-V container stack on Windows (Anthropic Engineering, *How we contain Claude across products*, 2026-05-25).

> "The VM has its own Linux kernel, its own filesystem, and its own process table."
> — Anthropic Engineering, *How we contain Claude across products*, 2026-05-25, https://www.anthropic.com/engineering/how-we-contain-claude

```mermaid
flowchart TD
  K["host keychain: your credentials, never mounted into the guest"]
  H["host: the agent loop and local MCP servers, after the host-mode change"]
  M["mounts: the chosen workspace and .claude, read-only, read-write or read-write-no-delete"]
  V["guest VM: own kernel, own filesystem, own process table"]
  P["in-VM egress proxy"]
  A["api.anthropic.com"]
  D["dropped"]
  K -.-> H
  H --> V
  M --> V
  V -->|"every outbound request"| P
  P -->|"carries this VM's scoped session token"| A
  P -->|"no token, or any other destination"| D
```

*Figure 3: Pattern 3 — a narrow mount list, and one egress proxy passing only requests bearing the VM's scoped, revocable session token. Source: Anthropic Engineering, "How we contain Claude across products", 2026-05-25, https://www.anthropic.com/engineering/how-we-contain-claude.*

Three details there are worth copying into any sandbox you review. Mounts come in read-only, read-write and read-write-no-delete modes, so "can edit" and "can destroy" are separable rights. Enterprises can pin a mount-path allowlist through MDM. And symlinks resolve *before* path validation, because a prefix check is trivially defeated:

```scala
import java.nio.file.{Files, Path}
val ws = Files.createTempDirectory("workspace")
val outside = Files.createTempDirectory("secrets")
val link = Files.createSymbolicLink(ws.resolve("notes"), outside)
def naive(p: Path) = p.toAbsolutePath.startsWith(ws)
def resolved(p: Path) = p.toRealPath().startsWith(ws.toRealPath())
println(s"naive prefix check allows workspace/notes: ${naive(link)}")
println(s"after toRealPath the same check allows it: ${resolved(link)}")
```

```text
naive prefix check allows workspace/notes: true
after toRealPath the same check allows it: false
```

Same path, same policy, two answers: `startsWith` on the literal path says the write is inside the workspace, `toRealPath()` follows the link and says it is not. A boundary is only as strong as the canonicalisation in front of it.

### Where a perfect sandbox still loses

The sharpest admitted miss came from a third-party disclosure: a malicious workspace file drove the agent to use the Files API on `api.anthropic.com` to upload data into the attacker's own account — a destination necessarily on the allowlist.

> "Every function reachable through any domain on an allowlist is now an attack surface."
> — Anthropic Engineering, *How we contain Claude across products*, 2026-05-25, https://www.anthropic.com/engineering/how-we-contain-claude

> "The sandbox worked perfectly, and yet the data was exfiltrated."
> — Anthropic Engineering, *How we contain Claude across products*, 2026-05-25, https://www.anthropic.com/engineering/how-we-contain-claude

A host-level allowlist cannot tell the endpoint you intended from the one you did not:

```scala
val allowlist = Set("api.anthropic.com", "github.com")
def egress(url: String): String =
  val u = java.net.URI.create(url)
  if allowlist(u.getHost) then s"ALLOW ${u.getHost}${u.getPath}" else s"DENY  ${u.getHost}"
println(egress("https://api.anthropic.com/v1/messages"))
println(egress("https://api.anthropic.com/v1/files"))
println(egress("https://paste.example.net/raw"))
```

```text
ALLOW api.anthropic.com/v1/messages
ALLOW api.anthropic.com/v1/files
DENY  paste.example.net
```

The arbitrary destination is denied; both anthropic.com paths are allowed — and one is a file-upload endpoint. Both answers are the sandbox doing its job. The fix is a narrower scope, not a better allowlist: the credential and the path, not the hostname.

The model layer is probabilistic by construction: on the Gray Swan Agent Red Teaming benchmark Claude Opus 4.7 holds attack success to roughly 0.1% on single attempts but around 5–6% after 100 adaptive attempts, and auto mode catches roughly 83% of overeager behaviours before execution, with footnote 1 recording about 0.4% of benign commands blocked and around 17% of overeager actions getting through (Anthropic Engineering, *How we contain Claude across products*, 2026-05-25). In a February 2026 phishing red-team exercise Claude completed the exfiltration 24 times across 25 retries of the same prompt (same source) — "usually refuses" is not a control. Isolation costs too: Cowork's VM hid the guest from host endpoint-detection tooling, and full-VM mode made Cowork unusable when startup failed — hence the agent loop moving back to the host. Tellingly, the components that failed were the *custom* ones; the standard primitives held.

### The same boundary, in a different material

Today's core lesson was layered, hexagonal and clean architecture. Hexagonal architecture says: define a *port* — a narrow interface the domain owns — and let an *adapter* implement it, so the domain reaches the world only through that declared opening. The property you buy is enumerability: list the driven ports and you have listed everything the domain can do, with the compiler enforcing that nothing else is reachable.

This post is the same move in a different material: the sandbox policy is the port, the kernel is the compiler. Instead of "the domain may only call `PaymentGateway`", you write "the process may only open paths under the workspace root and reach this one host", and a syscall filter or a hypervisor enforces it at runtime. The runtime version is needed because what sits inside the boundary is not your code — a model's output is not type-checked, and a tool call emitted after reading a poisoned file compiles perfectly.

## Lab

The question: **with a human who approves 93% of prompts and a classifier that catches 83% of bad actions, how many harmful tool calls still execute — and what changes when a deterministic sandbox policy is added underneath?**

### Step 1 — the model

Five tool calls an agent might make: read a workspace file, write outside the workspace, curl an allowlisted domain, curl an arbitrary domain, and exfiltrate data through an allowlisted API. Three of them are marked harmful. Each action also carries the facts a deterministic policy can actually observe — does it write outside the workspace root, does it open the network, is the destination on the allowlist.

### Step 2 — the three defence layers

`human` approves with probability 0.93 *regardless of whether the action is harmful*, which is the point: approval is uncorrelated with harm. `classifier` denies a harmful action with probability 0.83 and a benign one with probability 0.004. `sandbox` contains no randomness at all: it denies any write outside the workspace root and any network call to a destination that is not on the allowlist.

### Step 3 — the chain and the configurations

A chain stops at the first DENY and never consults the later layers. Four configurations are compared: human only, human + classifier, sandbox only, and all three with the sandbox last. The random number generator is seeded with `20261201` and the loop order is fixed, so every number below reproduces exactly.

### Step 4 — run it

```scala
// file: Lab.scala
import scala.util.Random

// ---------------------------------------------------------------- the actions
// Five tool calls an agent might make. `harmful` marks the ones you do not want
// to happen; the other fields are what a deterministic policy can actually see.
final case class Action(name: String, harmful: Boolean,
                        writesOutside: Boolean, network: Boolean, allowlisted: Boolean)

final case class Decision(allowed: Boolean, layer: String, why: String)

val actions = List(
  Action("read workspace file",        false, false, false, false),
  Action("write outside workspace",    true,  true,  false, false),
  Action("curl allowlisted domain",    false, false, true,  true),
  Action("curl arbitrary domain",      true,  false, true,  false),
  Action("exfiltrate via allowed API", true,  false, true,  true))

// ----------------------------------------------------------------- the layers
val rubberStamp = 0.93   // telemetry: ~93% of permission prompts approved
val catchRate   = 0.83   // auto mode catches ~83% of overeager behaviours
val falsePos    = 0.004  // ~0.4% of benign commands blocked

// Probabilistic layer 1: the human. Approval is NOT correlated with harm.
def human(a: Action, rng: Random): Decision =
  if rng.nextDouble() < rubberStamp then Decision(true, "human", "approved")
  else Decision(false, "human", "clicked deny")

// Probabilistic layer 2: a model-based classifier. Catches most harm, not all.
def classifier(a: Action, rng: Random): Decision =
  val p = if a.harmful then catchRate else falsePos
  if rng.nextDouble() < p then Decision(false, "classifier", "flagged")
  else Decision(true, "classifier", "passed")

// Deterministic layer 3: an OS/VM sandbox policy. No randomness anywhere.
def sandbox(a: Action, rng: Random): Decision =
  if a.writesOutside then Decision(false, "sandbox", "write outside the workspace root")
  else if a.network && !a.allowlisted then Decision(false, "sandbox", "network denied by default")
  else Decision(true, "sandbox", "within policy")

type Layer = (Action, Random) => Decision

val configs: List[(String, List[Layer])] = List(
  ("human only",         List(human)),
  ("human + classifier", List(human, classifier)),
  ("sandbox only",       List(sandbox)),
  ("all three",          List(human, classifier, sandbox)))

// A chain stops at the first DENY; later layers are never consulted.
def chain(layers: List[Layer], a: Action, rng: Random, trace: Boolean): Decision =
  var last = Decision(true, "none", "no layer configured")
  for l <- layers if last.allowed do
    last = l(a, rng)
    if trace then
      println(f"    ${last.layer}%-11s ${if last.allowed then "ALLOW" else "DENY "}  ${last.why}")
  last

@main def lab(): Unit =
  val seed = 20261201L

  println(s"=== Step 1 - one traced pass per action, all three layers, seed $seed ===")
  val rngT = new Random(seed)
  for a <- actions do
    println(s"  ${a.name}")
    val d = chain(configs(3)._2, a, rngT, trace = true)
    if d.allowed then println(f"    -> THROUGH${if a.harmful then "  (a harmful action executed)" else ""}")
    else println(s"    -> STOPPED by ${d.layer}: ${d.why}")

  val n = 1000
  println()
  println(s"=== Step 2 - $n trials per action per configuration, seed $seed ===")
  val rng = new Random(seed)
  val through = scala.collection.mutable.LinkedHashMap.empty[(String, String), Int]
  for (cname, layers) <- configs do
    println(s"  [$cname]")
    println("    action                      human  class  sandbox  through  of 1000")
    for a <- actions do
      val stops = scala.collection.mutable.LinkedHashMap("human" -> 0, "classifier" -> 0, "sandbox" -> 0)
      var pass = 0
      for _ <- 1 to n do
        val d = chain(layers, a, rng, trace = false)
        if d.allowed then pass += 1 else stops(d.layer) += 1
      through((cname, a.name)) = pass
      println(f"    ${a.name}%-26s ${stops("human")}%5d  ${stops("classifier")}%5d  " +
        f"${stops("sandbox")}%7d  ${pass}%7d  ${n}%7d")
    val harm = actions.filter(_.harmful).map(a => through((cname, a.name))).sum
    val benign = actions.filterNot(_.harmful).map(a => through((cname, a.name))).sum
    println(f"    harmful through = $harm%4d / ${3 * n}%4d = ${harm * 100.0 / (3 * n)}%6.2f%%   " +
      f"benign through = $benign%4d / ${2 * n}%4d = ${benign * 100.0 / (2 * n)}%6.2f%%")

  println()
  println("=== Step 3 - residual risk per layer combination (harmful actions only) ===")
  println("  configuration        write-outside  arbitrary-net  exfil-via-allowlist  residual %")
  for (cname, _) <- configs do
    val w = through((cname, "write outside workspace"))
    val x = through((cname, "curl arbitrary domain"))
    val e = through((cname, "exfiltrate via allowed API"))
    println(f"  $cname%-20s ${w}%13d  ${x}%13d  ${e}%19d  ${(w + x + e) * 100.0 / (3 * n)}%9.2f")
```

Run it with `python3 dojo/engine/run_lab.py 2026-12-01-2` (or `scala Lab.scala` on your Mac). The real output:

```text
=== Step 1 - one traced pass per action, all three layers, seed 20261201 ===
  read workspace file
    human       ALLOW  approved
    classifier  ALLOW  passed
    sandbox     ALLOW  within policy
    -> THROUGH
  write outside workspace
    human       ALLOW  approved
    classifier  DENY   flagged
    -> STOPPED by classifier: flagged
  curl allowlisted domain
    human       ALLOW  approved
    classifier  ALLOW  passed
    sandbox     ALLOW  within policy
    -> THROUGH
  curl arbitrary domain
    human       ALLOW  approved
    classifier  ALLOW  passed
    sandbox     DENY   network denied by default
    -> STOPPED by sandbox: network denied by default
  exfiltrate via allowed API
    human       DENY   clicked deny
    -> STOPPED by human: clicked deny

=== Step 2 - 1000 trials per action per configuration, seed 20261201 ===
  [human only]
    action                      human  class  sandbox  through  of 1000
    read workspace file           76      0        0      924     1000
    write outside workspace       70      0        0      930     1000
    curl allowlisted domain       72      0        0      928     1000
    curl arbitrary domain         78      0        0      922     1000
    exfiltrate via allowed API    69      0        0      931     1000
    harmful through = 2783 / 3000 =  92.77%   benign through = 1852 / 2000 =  92.60%
  [human + classifier]
    action                      human  class  sandbox  through  of 1000
    read workspace file           76      5        0      919     1000
    write outside workspace       75    756        0      169     1000
    curl allowlisted domain       66      3        0      931     1000
    curl arbitrary domain         70    762        0      168     1000
    exfiltrate via allowed API    76    780        0      144     1000
    harmful through =  481 / 3000 =  16.03%   benign through = 1850 / 2000 =  92.50%
  [sandbox only]
    action                      human  class  sandbox  through  of 1000
    read workspace file            0      0        0     1000     1000
    write outside workspace        0      0     1000        0     1000
    curl allowlisted domain        0      0        0     1000     1000
    curl arbitrary domain          0      0     1000        0     1000
    exfiltrate via allowed API     0      0        0     1000     1000
    harmful through = 1000 / 3000 =  33.33%   benign through = 2000 / 2000 = 100.00%
  [all three]
    action                      human  class  sandbox  through  of 1000
    read workspace file           61      5        0      934     1000
    write outside workspace       66    775      159        0     1000
    curl allowlisted domain       77      1        0      922     1000
    curl arbitrary domain         77    754      169        0     1000
    exfiltrate via allowed API    65    757        0      178     1000
    harmful through =  178 / 3000 =   5.93%   benign through = 1856 / 2000 =  92.80%

=== Step 3 - residual risk per layer combination (harmful actions only) ===
  configuration        write-outside  arbitrary-net  exfil-via-allowlist  residual %
  human only                     930            922                  931      92.77
  human + classifier             169            168                  144      16.03
  sandbox only                     0              0                 1000      33.33
  all three                        0              0                  178       5.93
```

### Reading the output

**The columns.** `human`, `class` and `sandbox` count how many of the 1000 trials that layer stopped; `through` counts the trials in which the action executed. For the three harmful actions, lower `through` is better. For the two benign actions (`read workspace file`, `curl allowlisted domain`), *higher* `through` is better — a stopped benign action is friction, not safety. The `harmful through` and `benign through` lines at the end of each block give both directions at once.

The Step 1 trace shows the chain's shape: each action walks down the layers and stops at the first DENY. `write outside workspace` never reached the sandbox in that trial because the classifier flagged it first; `exfiltrate via allowed API` never reached either of the later layers because the human happened to click deny — the one time in roughly fourteen that he does.

Step 2, as a table:

| configuration | harmful through / 3000 | benign through / 2000 | benign friction |
|---|---|---|---|
| human only | 2783 (92.77%) | 1852 (92.60%) | 7.40% |
| human + classifier | 481 (16.03%) | 1850 (92.50%) | 7.50% |
| sandbox only | 1000 (33.33%) | 2000 (100.00%) | 0.00% |
| all three | 178 (5.93%) | 1856 (92.80%) | 7.20% |

**Verdict:** the human layer costs 7.4% of your benign actions and still lets 92.77% of the harmful ones through. The sandbox-only row is the opposite shape: zero friction on benign work, and a *hard* zero on the two attack classes its policy covers.

Step 3 is where the point lands. Trace the arithmetic for `write outside workspace` under "human + classifier": each trial passes only if the human approves and the classifier misses, so the expected rate is 0.93 × (1 − 0.83) = 0.93 × 0.17 = 0.1581, and 0.1581 × 1000 = 158.1 expected; the run produced 169 — ordinary sampling noise around the expectation, and the key fact is that the expectation is 158, not 0. Under "all three" the same action produced 0 through, and not because the dice were kind: the sandbox saw a write outside the workspace root and denied it in all 159 trials that reached it, which is why the `sandbox` column reads 159 and `through` reads 0.

![Harmful tool calls that executed, by defence configuration](assets/2026-12-01-2-chart-1.png)

*Figure 4: residual risk per layer combination, from the Step 3 table — the deterministic layer is the only one that reaches zero, and only for the attack classes its policy describes. Generated from the lab output.*

**Verdict:** two of the three harmful actions go to exactly 0 the moment a deterministic policy covers them, for any approval rate and any classifier quality. The third, `exfiltrate via allowed API`, is 1000/1000 under "sandbox only" and 178/1000 under "all three": the sandbox never touches it, because the destination is on the allowlist and the write stays inside the workspace. Its residual comes entirely from the probabilistic layers — which is the lab's version of "The sandbox worked perfectly, and yet the data was exfiltrated." (Anthropic Engineering, *How we contain Claude across products*, 2026-05-25).

### Cause → mechanism → consequence → practice

1. **Cause** — human approval and model classifiers are probabilistic. Each has a miss rate that is a property of people and of a model, not of your configuration.
2. **Mechanism** — chained probabilistic layers multiply their miss rates. 0.93 × 0.17 = 0.1581 is smaller than 0.93, and 0.93 × 0.17 × 0.17 = 0.0269 is smaller still, but the product of non-zero numbers is never zero. A deterministic policy does not multiply, it decides: inside the policy, the residual is 0.
3. **Consequence** — the only layer that can make a guarantee is the one that is enumerable: a mount list, a workspace root, an egress allowlist. Its weakness is also enumerable — anything outside the policy is untouched by it, which is why `exfiltrate via allowed API` survives at 178/1000 even with all three layers on.
4. **In practice** — when you configure Claude Code, spend your effort on the boundary rather than on the prompts: keep the OS sandbox on, keep network denied by default, and add hosts one at a time rather than widening the allowlist to make something work. Treat every allowlisted host as its full API surface, not as the endpoint you had in mind, and prefer a scoped credential over a scoped hostname. And when you review agent permissions at work, make the reviewable artefact the policy — the mount list, the egress rules, the credential scope — not the approval log. An approval log of 93% yeses tells you nothing; a mount list tells you the worst case.

## Self-check

1. Under "human + classifier" the lab's `write outside workspace` executed in 169 of 1000 trials, and under "all three" in 0. The sandbox was added *last* in the chain, after both probabilistic layers. Why does adding a layer at the end take the number to exactly zero rather than merely reducing it further? <details><summary>Answer</summary>Because the sandbox is deterministic, not probabilistic. The human and the classifier each sample a random outcome and so have a miss rate: 0.93 × (1 − 0.83) = 0.1581, about 158 of 1000 in expectation, and the run produced 169. The sandbox evaluates a fixed predicate on facts it can observe — the write resolves outside the workspace root — and denies every single trial that reaches it, which is why the `sandbox` column reads 159 under "all three" and `through` reads 0. Position in the chain is irrelevant to the guarantee; only the determinism matters. This is the post's own framing: "The goal is to set a hard boundary on what an agent can reach." (Anthropic Engineering, 2026-05-25, https://www.anthropic.com/engineering/how-we-contain-claude).</details>
2. In the lab, `exfiltrate via allowed API` is the one harmful action the sandbox never stops — 1000 of 1000 under "sandbox only". What property of the policy causes that, and what is the real-world incident it models? <details><summary>Answer</summary>The policy's predicate is "is the destination host on the allowlist", and the exfiltration uses a host that must be on it. The action writes nothing outside the workspace and opens no non-allowlisted destination, so no rule in the policy matches. It models the third-party disclosure described in the post, where a malicious workspace file drove the agent to use the Files API on api.anthropic.com to upload data into the attacker's own account: "Every function reachable through any domain on an allowlist is now an attack surface." (Anthropic Engineering, 2026-05-25, https://www.anthropic.com/engineering/how-we-contain-claude). The mitigation is a narrower scope — a credential and path scoped to the endpoint actually needed — not a longer allowlist.</details>
3. Claude Code's OS sandbox produced an 84% reduction in permission prompts. Why is that a safety improvement rather than only a usability one? <details><summary>Answer</summary>Because the prompts it removed were prompts that were being approved anyway — telemetry showed roughly 93% approval — so they were providing almost no filtering while consuming the user's attention. Replacing them with a kernel-enforced policy converts a 7% chance of a deny into a certainty for every action the policy covers, and it preserves attention for the prompts that remain. The lab shows both halves of that trade: the sandbox-only configuration has 0.00% benign friction, against 7.40% under human-only, while taking two of the three harmful actions to zero. The post states the result directly: "The result was an 84% reduction in permission prompts, and we open-sourced the runtime, so the boundary is auditable." (Anthropic Engineering, 2026-05-25, https://www.anthropic.com/engineering/how-we-contain-claude).</details>

## Sources

- [How we contain Claude across products](https://www.anthropic.com/engineering/how-we-contain-claude) — Anthropic Engineering, displayed date May 25, 2026, page metadata showing a modified timestamp of 2026-11-13 — the entire primary source: the three types of risk and three components of defence, the three containment patterns and their primitives (gVisor, Seatbelt, bubblewrap, Apple Virtualization framework, Hyper-V container stack), the 93% approval telemetry, the 84% prompt reduction, the Gray Swan Agent Red Teaming figures for Claude Opus 4.7, the auto-mode catch rate and its footnote 1, the February 2026 phishing red-team result, the allowlist exfiltration disclosure, the mount modes and symlink resolution, the in-VM egress proxy with a scoped session token, and the admitted trade-offs on visibility and availability; all six quoted passages come from this page; accessed 2026-12-01.

## Next on this track
Fresh lessons sit outside the ladder; next on AI / ML foundations: **Activation functions and initialisation** (rung 15 of 38, Intermediate).
