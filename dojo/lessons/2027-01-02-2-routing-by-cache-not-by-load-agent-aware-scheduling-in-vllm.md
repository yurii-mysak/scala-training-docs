---
id: 2027-01-02-2
date: 2027-01-02
day: 72
slot: fresh
track: fresh
domain: ai-ml
rung: null
level: I
title: 'Routing by cache, not by load: agent-aware scheduling in vLLM-Router'
est_min: 25
files_to: 24-ai-ml-foundations
status: sent
sent_at: 2027-01-02T07:00:54Z
marked_at: null
filed_to: null
review_due: null
primer_needed: true
sources:
- title: 'From Requests to Programs: Agent-Aware Scheduling in vLLM-Router'
  url: https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling
- title: 'KV Cache Routing: Why Standard Load Balancers Break Prefix Caching (and How to Fix It)'
  url: https://www.truefoundry.com/blog/kv-cache-routing-why-standard-load-balancers-break-prefix-caching-and-how-to-fix-it
---
# Routing by cache, not by load: agent-aware scheduling in vLLM-Router

> Fresh · AI / ML foundations · Intermediate · ~25 min · from today's feeds

## Why this matters
On 28 December 2026 the vLLM-Router Team published "From Requests to Programs: Agent-Aware Scheduling in vLLM-Router" on the vLLM Project blog, describing a scheduler that routes an LLM request by where its cached context already lives rather than by which replica looks least busy. It opens on a paradox you would recognise from any cache-warm service:

> "With a 95% prefix cache hit rate, why would a request still spend nearly 20 seconds in a queue?"
> — vLLM-Router Team, *From Requests to Programs: Agent-Aware Scheduling in vLLM-Router*, 2026-12-28, https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling

You have spent today's first lesson on partitioning and request routing in data systems; this is the same problem with a softer partition map, because in LLM serving the "partition" a replica owns is a cached token prefix that can evaporate without anyone being told.
It is worth your 25 minutes because it is a clean case of a distributed-systems decision (placement) being driven entirely by a memory-locality fact, and because the post is unusually honest about which of its numbers you should not trust.

## Primer
Four terms carry the rest of this lesson.

A transformer generates text in two stages. **Prefill** reads the whole prompt at once and, for every token, computes the key and value vectors that attention needs; those vectors are cached in accelerator memory as the **KV cache**, because a token's key and value never change once computed. **Decode** then emits output tokens one at a time, each step attending over the cache and appending one more entry to it. Prefill is a large, parallel, compute-bound burst proportional to prompt length; decode is a long sequence of small, memory-bound steps.

**TTFT** — time to first token — is the wall-clock time from the request arriving to the first output token reaching the client: queue wait plus prefill, so it is the number prefill cost lands on. The steady rate afterwards is **TPOT**, time per output token.

The key economic fact: prefill is **recomputable but expensive**. If a replica still holds the KV entries for the first 7,600 tokens of your 8,000-token prompt, it only prefills the last 400. If it holds none, it prefills all 8,000 for bit-identical results at twenty times the cost. Reusing those entries across requests that share an opening is **prefix caching**. It works because agent conversations are nested prefixes: turn 4's prompt is turn 3's prompt plus a tool result plus a reply.

Finally, **disaggregated serving** splits the two stages onto different machines: **P workers** do prefill only, **D workers** do decode only, and the KV cache produced by P is transferred over the network to D. The alternative, both stages on one worker, is **colocated** serving. Disaggregation lets you size the two kinds of hardware separately, at the cost of a KV transfer per request.

## The idea

### An inference router is a request-routing tier, and the partition is a prefix

A partitioned data system answers one question on every request: which node do I send this to? Hashing the key mod N is the naive answer, rejected because changing N reshuffles almost every key. Real systems instead keep a **fixed, larger number of partitions** and assign many to each node, so adding a node moves whole partitions rather than keys; or they **split partitions dynamically** as data grows; or they scale the partition count **proportionally to the node count**. Whichever scheme, somebody must know the mapping: any node can accept a request and forward it (gossip), a **routing tier** in front can hold the map, or clients can be partition-aware. The map usually lives in a coordination service such as ZooKeeper, which notifies the tier when a partition moves.

An LLM inference router is that tier, but a replica owns no keyspace: any replica can serve any request correctly. It owns **cached token prefixes**, and that ownership is soft — acquired by serving a request, lost silently when the blocks are evicted. So the map is not authoritative state in ZooKeeper; it is an index the router rebuilds continuously from events the workers emit.

```mermaid
flowchart TD
  CL["Client request: a key k, or an agent's next turn"] --> RT["Routing tier / inference router"]
  RT --> M["Map: which node holds which partition"]
  M --> N1["Replica 1"]
  M --> N2["Replica 2"]
  M --> N3["Replica 3"]
  ZK["Data system: ZooKeeper holds the map, changes only on rebalancing"] -.-> M
  EV["LLM serving: workers emit KV cache events, map changes every second"] -.-> M
```
*Figure 1: the same tier, two kinds of map. Source: routing-tier structure from Kleppmann, DDIA ch. 6, "Request Routing"; the KV-event variant from vLLM-Router Team, 2026-12-28, https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling*

### Routing on load alone throws the cache away

A plain load balancer is correct and wasteful: it sees requests, not prefixes, so it sends turn 4 of a conversation to whichever replica is idle, and that replica recomputes everything.

> "Round-robin sends it to Replica 2 — which has no cache for that prefix, so it recomputes the full prefill from scratch."
> — Amrutha Potluri, TrueFoundry, *KV Cache Routing: Why Standard Load Balancers Break Prefix Caching (and How to Fix It)*, 2026-06-22 (updated 2026-10-15), https://www.truefoundry.com/blog/kv-cache-routing-why-standard-load-balancers-break-prefix-caching-and-how-to-fix-it

That is a vendor post whose headline percentages are borrowed from other projects' benchmarks rather than measured by its author — framing, not evidence. The size of the waste is arithmetic you can do yourself. Take a five-turn program whose context grows from 2,000 to 5,000 tokens:

```scala
// file: Lab.scala
@main def reuse(): Unit =
  val prompts = List(2000, 2600, 3400, 4100, 5000)  // context size at each of 5 turns
  var prev = 0
  var sticky = 0
  for p <- prompts do
    sticky += p - math.min(prev, p)                 // only the new suffix is missing
    prev = p
  val rotate = prompts.sum                          // a fresh replica holds nothing
  println(s"prompt tokens sent over the program: ${prompts.sum}")
  println(s"re-prefilled, one replica for all turns: $sticky")
  println(s"re-prefilled, a different replica each turn: $rotate")
```

```text
prompt tokens sent over the program: 17100
re-prefilled, one replica for all turns: 5000
re-prefilled, a different replica each turn: 17100
```

Staying put re-prefills 5,000 tokens — exactly the final context length, because each turn only adds a suffix. Rotating re-prefills 17,100: a 3.4× bill for identical output. The post measures the same effect on a real trace — in its AgentX 256k simulation 3.1% of input tokens fell outside the local prefix when a session stayed on one replica, against 11.2% when rotating across four replicas (vLLM-Router Team, 2026-12-28).

### Routing on the prefix alone skews the cluster

The obvious fix — always send a session back to the replica with the longest matching prefix — fails the other way:

> "Routing by the longest prefix match alone can concentrate enough work on one replica to erase the savings."
> — vLLM-Router Team, *From Requests to Programs: Agent-Aware Scheduling in vLLM-Router*, 2026-12-28, https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling

Sessions are not equal — some run six long turns, some three short ones — and a prefix-sticky router has no mechanism to notice. The fix is to score cache hit and queue depth in one unit, milliseconds of replica time:

```scala
// file: Lab.scala
@main def score(): Unit =
  val prompt = 8000
  val cached = Array(7600, 0, 0, 0)             // replica 0 already holds this prefix
  val wait   = Array(900.0, 120.0, 60.0, 0.0)   // ms of queue ahead of this request
  for r <- 0 until 4 do
    val miss = prompt - cached(r)
    val prefill = miss * 0.05                   // 0.05 ms of replica time per token
    val head = f"replica $r: miss $miss%5d  prefill $prefill%6.1f ms"
    println(head + f"  wait ${wait(r)}%6.1f ms  score ${wait(r) + prefill}%6.1f")
```

```text
replica 0: miss   400  prefill   20.0 ms  wait  900.0 ms  score  920.0
replica 1: miss  8000  prefill  400.0 ms  wait  120.0 ms  score  520.0
replica 2: miss  8000  prefill  400.0 ms  wait   60.0 ms  score  460.0
replica 3: miss  8000  prefill  400.0 ms  wait    0.0 ms  score  400.0
```

Replica 0 wins on cache by a mile — 400 missing tokens against 8,000 — and still loses, because the 380 ms it saves on prefill is buried under 900 ms of queue. That comparison is the whole routing policy; the lab replays a fleet of sessions under all three rules:

![Grouped bars: re-prefilled tokens and mean TTFT proxy for three routing policies](assets/2027-01-02-2-chart-1.png)
*Figure 2: the trade-off, in simulation. Generated from the lab output below (`python3 dojo/engine/run_lab.py 2027-01-02-2`), spec in `dojo/lessons/assets/2027-01-02-2-chart-1.json`. Simulated numbers, not the post's measurements.*

### From requests to programs

The post's contribution is a change of scheduling unit:

> "vLLM-Router extends scheduling from individual requests to multi-turn programs."
> — vLLM-Router Team, *From Requests to Programs: Agent-Aware Scheduling in vLLM-Router*, 2026-12-28, https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling

A coding agent makes many model calls for one task, with tool runs between them. Scheduled per request, each call is an unrelated stranger, and a replica whose agents are all off running tests looks idle right up to the moment they come back. Every request therefore carries a **Program ID**, and four mechanisms hang off it.

- **Request preparation**: a two-level tokenizer cache (L0 exact match, L1 longest verified prefix) stops long contexts being re-tokenized every turn; median frontend time fell from 58–70 ms to 3.2–3.5 ms in a mock-worker test (vLLM-Router Team, 2026-12-28).
- **Agent-aware admission control**: turns of one program share admission state and queue globally; the scheduler checks KV capacity for the turn, reserves headroom for the context it will grow into, and rechecks before confirming. A "Progress-TTL" fits a log-normal distribution to each replica's recent inter-turn gaps to decide how long to hold a paused program's slot, 10 s by default.
- **KV-aware load balancing**: the router subscribes to worker KV events over ZeroMQ, keeps a per-replica prefix index, and scores each candidate by projected load after placement — the new request's work plus in-flight remaining work. Disaggregated, it also tracks prefill progress per P worker and can bypass P when the uncached suffix is short.
- **Session affinity**: a Program ID binds to one execution replica (colocated) or decode replica (disaggregated). The binding does not pin KV blocks, so reuse still needs a matching prefix and resident blocks: affinity is a hint, not a lease.

```mermaid
flowchart TD
  R["Turn arrives carrying a Program ID"] --> T["Tokenizer cache: L0 exact, L1 longest verified prefix"]
  T --> A["Admission: KV capacity now, plus headroom for context growth"]
  A --> B["Binding: has this Program ID been placed before?"]
  B --> S["Score every replica: projected load after placement"]
  P["Per-replica prefix index, rebuilt from worker KV events over ZeroMQ"] --> S
  S --> C["Place on the lowest score, refresh the Program ID binding"]
  C --> W["Worker prefills the missing suffix, decodes, emits KV events"]
  W --> P
```
*Figure 3: the scheduling loop; the prefix index is the feedback path. Source: vLLM-Router Team, 2026-12-28, https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling*

```mermaid
flowchart TD
  A["Router binds the Program ID to a replica"] --> B["Colocated deployment?"]
  B --> C["Yes: that execution replica prefills the missing suffix"]
  C --> D["The same replica decodes; the KV cache never leaves it"]
  B --> E["No: the binding names a decode worker D"]
  E --> F["Is the uncached suffix short?"]
  F --> G["Short: bypass the prefill workers, prefill the suffix on D"]
  F --> H["Long: pick a prefill worker P by its prefill progress"]
  H --> I["Transfer the KV cache from P to D over the network"]
  G --> J["D decodes"]
  I --> J
```
*Figure 4: the two request paths. Adapted from vLLM-Router Team, "From Requests to Programs: Agent-Aware Scheduling in vLLM-Router", 2026-12-28, https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling*

### What they measured, and what they tell you not to conclude

Setup: DeepSeek-V4.1-Flash-1017 on vLLM 0.32.0, the AgentX Full trace (393 sessions, 98,827 requests), one hour on 16 NVIDIA H20-3e GPUs, single replay, seed 42, against vLLM-Router 0.1.15 (consistent hashing), Dynamo v1.7.0 and SMG v1.15.0 (vLLM-Router Team, 2026-12-28). Colocated, 128 sessions:

> "Clients received the first token 5.58 seconds sooner on average (15.65 vs. 21.23 seconds)."
> — vLLM-Router Team, *From Requests to Programs: Agent-Aware Scheduling in vLLM-Router*, 2026-12-28, https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling

That is 26.26% lower TTFT; engine queue time fell from 19.58 s to 8.52 s, and output throughput was 1,854.10 against 1,851.55 tokens/s — a tie (vLLM-Router Team, 2026-12-28). On Ascend 910C at 64 sessions, throughput was 994.85 vs 792.93 tokens/s, +25.47% (vLLM-Router Team, 2026-12-28).

Then the caveats. First, the compared systems differ in worker protocol, tokenizer cache and scheduling policy at once:

> "the measurements cannot isolate the effect of any one feature."
> — vLLM-Router Team, *From Requests to Programs: Agent-Aware Scheduling in vLLM-Router*, 2026-12-28, https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling

Second, every data point is a **single replay**, so small gaps are practical ties — that +0.14% throughput means nothing. Third, not every metric improved: colocated at 128 sessions vLLM-Router had the **highest** mean TPOT of the four (65.31 ms), worse P99 end-to-end than Dynamo at several concurrency levels, worse P99 TTFT than Dynamo when disaggregated, and disaggregated 64-session throughput below SMG's (1,954.79 vs 1,979.58 tokens/s) (vLLM-Router Team, 2026-12-28). Fourth, some results come from experimental builds — KV-aware program scheduling merged to `main` only later, in PR #797 — and the queueing totals are estimates because the stage counters cover slightly different request populations (vLLM-Router Team, 2026-12-28). The shape of the claim: faster first token under agentic load, paid for in per-token rate and tail latency.

## Lab

**The question this lab answers: when you replay multi-turn agent sessions across four replicas, how much prefill does each routing policy waste, how unevenly does it load the cluster, and which one delivers the lowest time to first token?**

This is a model of the mechanism, not a reproduction of the post's benchmark. The numbers below come from a deterministic simulation with made-up cost constants; the post's measured figures stay in the section above, with their citations. What transfers is the *direction* of each effect.

### Step 1 — the workload

Twelve agent programs, generated from seed 42. Each has 3 to 6 turns. Turn 0 sends a 1,000–3,000-token system prompt and brief; every later turn appends 300–1,200 tokens of tool output and previous reply, so the context is a growing nested prefix. Each turn generates 150–400 output tokens, then the agent "thinks" (runs a tool) for 200–1,500 ms before the next turn arrives. Programs start staggered, 120 ms apart.

### Step 2 — the cluster and the cost model

Four replicas, each serving one request at a time. Prefill costs 0.05 ms of replica time per **missing** token; decode costs 1.2 ms per generated token. A replica's KV blocks hold at most three programs' prefixes, LRU — this is what makes affinity a hint rather than a lease, exactly as the post describes. TTFT proxy = queue wait + prefill of the missing suffix.

### Step 3 — the three policies

`rr` sends turn *n* to replica *n* mod 4. `lpm` sends a turn to the replica holding the longest matching prefix, and hashes the Program ID when nothing matches. `scored` picks the replica minimising `queue wait + prefill of the missing suffix` — the vLLM-Router idea, in one line.

### Step 4 — run it

```scala
// file: Lab.scala
import scala.collection.mutable

/** A turn of one agent program: the prompt it sends and the tokens it generates. */
case class Turn(session: Int, idx: Int, promptTokens: Int, newTokens: Int,
                outTokens: Int, thinkMs: Int)

/** Deterministic LCG so the whole replay is reproducible from one seed. */
final class Rng(seed: Long):
  private var s: Long = seed
  def nextInt(lo: Int, hi: Int): Int =
    s = s * 6364136223846793005L + 1442695040888963407L
    val v = ((s >>> 33) & 0x7fffffffL).toInt
    lo + v % (hi - lo + 1)

object Sim:
  val Replicas     = 4
  val CacheSlots   = 3        // session prefixes a replica's KV blocks can hold (LRU)
  val MsPerPrefill = 0.05     // ms of replica time per prefilled prompt token
  val MsPerDecode  = 1.2      // ms of replica time per generated token

  /** 12 multi-turn agent sessions, heterogeneous on purpose. */
  def sessions(seed: Long): Vector[Vector[Turn]] =
    val r = new Rng(seed)
    (0 until 12).toVector.map { sid =>
      val turns = r.nextInt(3, 6)
      val base  = r.nextInt(1000, 3000)          // system prompt + task brief
      var ctx   = base
      (0 until turns).toVector.map { t =>
        val grow = if t == 0 then base else r.nextInt(300, 1200)  // tool output + last reply
        if t > 0 then ctx += grow
        Turn(sid, t, ctx, grow, r.nextInt(150, 400), r.nextInt(200, 1500))
      }
    }

  case class Row(session: Int, turn: Int, replica: Int, prompt: Int, hit: Int,
                 miss: Int, waitMs: Double, prefillMs: Double, ttftMs: Double)

  def run(policy: String, ss: Vector[Vector[Turn]]): (Vector[Row], Array[Double]) =
    val busy   = Array.fill(Replicas)(0.0)                       // replica free-at clock, ms
    val work   = Array.fill(Replicas)(0.0)                       // replica compute actually done, ms
    val cache  = Array.fill(Replicas)(mutable.LinkedHashMap.empty[Int, Int])  // sid -> prefix len
    var rr     = 0
    val rows   = mutable.ArrayBuffer.empty[Row]
    // event queue: (arrivalMs, sid, turnIdx), earliest first, sid breaks ties
    val pq = mutable.PriorityQueue.empty[(Double, Int, Int)](
      Ordering.by[(Double, Int, Int), (Double, Int)](t => (-t._1, -t._2)))
    for sid <- ss.indices do pq.enqueue((sid * 120.0, sid, 0))

    def cached(r: Int, sid: Int, prompt: Int): Int =
      math.min(cache(r).getOrElse(sid, 0), prompt)

    while pq.nonEmpty do
      val (arrive, sid, ti) = pq.dequeue()
      val tn = ss(sid)(ti)
      val wait = (r: Int) => math.max(0.0, busy(r) - arrive)
      val pre  = (r: Int) => (tn.promptTokens - cached(r, sid, tn.promptTokens)) * MsPerPrefill
      val pick = policy match
        case "rr"  => val x = rr % Replicas; rr += 1; x
        case "lpm" =>
          val best = (0 until Replicas).maxBy(r => cached(r, sid, tn.promptTokens))
          if cached(best, sid, tn.promptTokens) > 0 then best
          else math.abs(s"prog-$sid".hashCode) % Replicas      // no match: hash the program id
        case _     => (0 until Replicas).minBy(r => wait(r) + pre(r))
      val hit   = cached(pick, sid, tn.promptTokens)
      val miss  = tn.promptTokens - hit
      val pfill = miss * MsPerPrefill
      val w     = wait(pick)
      work(pick) += pfill + tn.outTokens * MsPerDecode
      busy(pick) = math.max(arrive, busy(pick)) + pfill + tn.outTokens * MsPerDecode
      rows += Row(sid, ti, pick, tn.promptTokens, hit, miss, w, pfill, w + pfill)
      // KV blocks: this replica now holds this session's full context, LRU-evict the rest
      val c = cache(pick)
      c.remove(sid); c.put(sid, tn.promptTokens)
      while c.size > CacheSlots do c.remove(c.head._1)
      if ti + 1 < ss(sid).size then
        pq.enqueue((busy(pick) + ss(sid)(ti + 1).thinkMs, sid, ti + 1))
    (rows.toVector, work)

@main def lab(): Unit =
  val ss = Sim.sessions(42L)
  val names = Vector("rr" -> "round-robin", "lpm" -> "longest-prefix only",
                     "scored" -> "prefix + projected load")
  val totalPrompt = ss.flatten.map(_.promptTokens).sum
  println(s"sessions ${ss.size}, turns ${ss.flatten.size}, replicas ${Sim.Replicas}, " +
          s"cache slots/replica ${Sim.CacheSlots}, prompt tokens $totalPrompt, seed 42")

  val summary = mutable.ArrayBuffer.empty[(String, Long, Double, Double, Array[Double])]
  for (key, label) <- names do
    val (rows, work) = Sim.run(key, ss)
    println(s"\n=== policy: $label ===")
    println(f"${"sess"}%5s ${"turns"}%6s ${"prompt"}%8s ${"re-prefill"}%11s ${"reuse%"}%7s ${"replicas"}%10s ${"meanTTFT"}%9s")
    for sid <- ss.indices do
      val rs = rows.filter(_.session == sid)
      val p  = rs.map(_.prompt).sum
      val m  = rs.map(_.miss).sum
      val reps = rs.map(_.replica).distinct.sorted.mkString(",")
      println(f"$sid%5d ${rs.size}%6d $p%8d $m%11d ${100.0 * (p - m) / p}%6.1f%% $reps%10s ${rs.map(_.ttftMs).sum / rs.size}%8.1f")
    val miss = rows.map(_.miss.toLong).sum
    val mean = rows.map(_.ttftMs).sum / rows.size
    val mx   = rows.map(_.ttftMs).max
    val wait = rows.map(_.waitMs).sum / rows.size
    val mu   = work.sum / work.length
    val cv   = math.sqrt(work.map(b => (b - mu) * (b - mu)).sum / work.length) / mu
    println(f"TOTAL re-prefilled $miss tokens (${100.0 * miss / totalPrompt}%.1f%% of all prompt tokens, ${miss / 1000.0}%.1f ktokens)")
    println(f"  replica work ms: ${work.map(b => f"$b%.0f").mkString(" ")}  total ${work.sum}%.0f  max/min ${work.max / work.min}%.2f  CV ${cv}%.3f")
    println(f"  TTFT proxy ms: mean ${mean}%.1f  max ${mx}%.1f  (mean queue wait ${wait}%.1f, mean prefill ${mean - wait}%.1f)")
    summary += ((label, miss, mean, wait, work))

  println("\n=== side by side ===")
  println(f"${"policy"}%26s ${"re-prefill tok"}%14s ${"ktok"}%6s ${"meanTTFT ms"}%12s ${"meanWait ms"}%12s ${"work max/min"}%13s")
  for (label, miss, mean, wait, work) <- summary do
    println(f"$label%26s $miss%14d ${miss / 1000.0}%6.1f ${mean}%12.1f ${wait}%12.1f ${work.max / work.min}%13.2f")
  println("\nper-replica work ms (for the chart):")
  for (label, _, _, _, work) <- summary do
    println(f"$label%26s  " + work.map(w => f"$w%.0f").mkString(" "))
```

`python3 dojo/engine/run_lab.py 2027-01-02-2`, or `scala Lab.scala` on your Mac. Real output:

```text
sessions 12, turns 49, replicas 4, cache slots/replica 3, prompt tokens 164175, seed 42

=== policy: round-robin ===
 sess  turns   prompt  re-prefill  reuse%   replicas  meanTTFT
    0      5    18507       15107   18.4%        0,2    239.8
    1      5    15638       15638    0.0%      1,2,3    301.4
    2      3     6778        6778    0.0%      0,2,3    232.4
    3      4    16748       12984   22.5%        2,3    218.5
    4      6    23045       16015   30.5%      0,1,3    150.4
    5      3     6769        6769    0.0%        1,3    314.8
    6      3     6234        6234    0.0%      0,1,3    180.3
    7      3     7649        7649    0.0%        0,1    165.6
    8      3     7971        7971    0.0%      1,2,3    320.0
    9      5    21602       17446   19.2%      0,2,3    263.2
   10      4    10760        9245   14.1%        0,1    210.3
   11      5    22474       22474    0.0%    0,1,2,3    371.3
TOTAL re-prefilled 144310 tokens (87.9% of all prompt tokens, 144.3 ktokens)
  replica work ms: 5807 5056 5685 6864  total 23412  max/min 1.36  CV 0.111
  TTFT proxy ms: mean 247.7  max 686.7  (mean queue wait 100.4, mean prefill 147.3)

=== policy: longest-prefix only ===
 sess  turns   prompt  re-prefill  reuse%   replicas  meanTTFT
    0      5    18507        5585   69.8%          3    158.2
    1      5    15638       11267   28.0%          2    351.4
    2      3     6778        3257   51.9%          1     75.3
    3      4    16748        5443   67.5%          0    122.8
    4      6    23045        5509   76.1%          3    108.1
    5      3     6769        6769    0.0%          2    373.5
    6      3     6234        2751   55.9%          1    106.8
    7      3     7649        3558   53.5%          0     91.4
    8      3     7971        3590   55.0%          3    165.7
    9      5    21602       12181   43.6%          2    374.3
   10      4    10760        6723   37.5%          2    501.6
   11      5    22474        6542   70.9%          1    167.7
TOTAL re-prefilled 73175 tokens (44.6% of all prompt tokens, 73.2 ktokens)
  replica work ms: 2808 4525 7113 5409  total 19855  max/min 2.53  CV 0.313
  TTFT proxy ms: mean 221.3  max 1084.6  (mean queue wait 146.6, mean prefill 74.7)

=== policy: prefix + projected load ===
 sess  turns   prompt  re-prefill  reuse%   replicas  meanTTFT
    0      5    18507       10601   42.7%      0,1,2    194.1
    1      5    15638        9533   39.0%      1,2,3    197.0
    2      3     6778        4583   32.4%        1,2    164.0
    3      4    16748        8082   51.7%        1,3    141.2
    4      6    23045       12573   45.4%        0,2    132.6
    5      3     6769        4637   31.5%        0,1    160.5
    6      3     6234        6234    0.0%      0,1,2    156.8
    7      3     7649        3558   53.5%          3    127.1
    8      3     7971        5340   33.0%          0    201.2
    9      5    21602        5635   73.9%          3    129.6
   10      4    10760       10760    0.0%      0,1,3    164.5
   11      5    22474        8913   60.3%        1,2    246.9
TOTAL re-prefilled 90449 tokens (55.1% of all prompt tokens, 90.4 ktokens)
  replica work ms: 5209 5086 5698 4726  total 20719  max/min 1.21  CV 0.067
  TTFT proxy ms: mean 169.1  max 497.5  (mean queue wait 76.8, mean prefill 92.3)

=== side by side ===
                    policy re-prefill tok   ktok  meanTTFT ms  meanWait ms  work max/min
               round-robin         144310  144.3        247.7        100.4          1.36
       longest-prefix only          73175   73.2        221.3        146.6          2.53
   prefix + projected load          90449   90.4        169.1         76.8          1.21

per-replica work ms (for the chart):
               round-robin  5807 5056 5685 6864
       longest-prefix only  2808 4525 7113 5409
   prefix + projected load  5209 5086 5698 4726
```

### Reading the output

**The per-session columns.** `prompt` is every prompt token the program sent across all its turns; `re-prefill` is how many of those had to be recomputed because no replica held them; `reuse%` is `(prompt − re-prefill) / prompt`, **higher is better**; `replicas` lists every replica the program touched, and a single number there means perfect affinity; `meanTTFT` is the average of `queue wait + prefill` over the program's turns, in ms, **lower is better**.

**The per-policy footer.** `replica work ms` is the compute each replica actually performed (prefill plus decode), so `max/min` and `CV` (standard deviation over mean) measure how lopsided the cluster is, **lower is better**. `mean` TTFT proxy splits into `mean queue wait` and `mean prefill`, which is the whole trade-off in two numbers.

| policy | re-prefilled tokens | mean prefill ms | mean queue wait ms | mean TTFT ms | max TTFT ms | work max/min |
|---|---|---|---|---|---|---|
| round-robin | 144,310 (87.9%) | 147.3 | 100.4 | 247.7 | 686.7 | 1.36 |
| longest-prefix only | 73,175 (44.6%) | 74.7 | 146.6 | 221.3 | 1084.6 | 2.53 |
| prefix + projected load | 90,449 (55.1%) | 92.3 | 76.8 | 169.1 | 497.5 | 1.21 |

Trace one program with digits. Program 4 runs six turns and sends 23,045 prompt tokens. Under `lpm` it stays on replica 3 for all six turns and re-prefills 5,509 tokens — which is exactly its final context length, because after turn 0 each turn adds only a suffix and the prefix is still resident: `(23045 − 5509) / 23045 = 76.1%` reuse. Under `rr` the same program is scattered over replicas 0, 1 and 3 and re-prefills 16,015 tokens, reuse 30.5%. The difference, `16015 − 5509 = 10,506` tokens, is pure recomputation of bytes that already existed somewhere in the cluster.

**Verdict: affinity is worth roughly 2.5× on prefill work for a long program, and round-robin destroys it by construction — 87.9% of all prompt tokens re-prefilled across the fleet.**

Now trace the cost of that affinity. Under `lpm`, replica 2 ends up holding programs 1, 5, 9 and 10 — four programs in three cache slots — so program 5 is evicted between every one of its turns and scores **0.0%** reuse despite never leaving replica 2, while programs 9 and 10 wait behind each other: their mean TTFT is 374.3 ms and 501.6 ms against program 2's 75.3 ms on the lightly-loaded replica 1. Replica 0 performs 2,808 ms of work while replica 2 performs 7,113 ms: `7113 / 2808 = 2.53×`. The cluster has an idle quarter and a hot quarter at the same time.

![Grouped bars: replica compute per replica under three routing policies](assets/2027-01-02-2-chart-2.png)
*Figure 5: the same four replicas under the three policies. Generated from the lab output above (`python3 dojo/engine/run_lab.py 2027-01-02-2`), spec in `dojo/lessons/assets/2027-01-02-2-chart-2.json`.*

**Verdict: prefix-only routing is not a load-balancing policy at all — it is a placement policy that happens to ignore load, and on heterogeneous sessions it produces a 2.53× skew and the worst tail of the three (1084.6 ms).**

Finally, the scored policy, traced in full. It re-prefills 90,449 tokens against `lpm`'s 73,175 — it gives up `90449 − 73175 = 17,274` tokens of reuse. At 0.05 ms per token that is `17274 × 0.05 = 863.7` ms of extra prefill, spread over 49 turns: `863.7 / 49 = 17.6` ms per turn, which is exactly the gap between the two `mean prefill` figures (`92.3 − 74.7 = 17.6`). What it buys is queue wait: `146.6 − 76.8 = 69.8` ms per turn. Net: `69.8 − 17.6 = 52.2` ms, and `221.3 − 169.1 = 52.2`. The arithmetic closes to the decimal.

**Verdict: paying 17.6 ms of recomputation per turn to avoid 69.8 ms of queueing is a 4:1 trade, which is why the scored policy beats both of the single-criterion policies on mean TTFT (169.1 ms), on tail TTFT (497.5 ms) and on cluster skew (1.21×) simultaneously. Round-robin's flat-looking 1.36× skew is flat work that is 13% larger than it needed to be.**

### Cause → mechanism → consequence → practice

1. **Cause** — an agent program's turns are nested prefixes of each other, and the KV cache that a replica built for turn *n* is valid for turn *n+1* only on that same replica, only while the blocks are still resident.
2. **Mechanism** — a router that scores replicas on load alone cannot see the prefix, so it recomputes it (87.9% of prompt tokens in the lab); a router that scores on prefix alone cannot see the queue, so it piles heterogeneous programs onto the replica that happens to hold them (2.53× skew). Scoring both in the same unit — milliseconds of replica time — makes them comparable, and the router gives up the small quantity to avoid the large one.
3. **Consequence** — in the lab, mean TTFT falls from 221.3 ms to 169.1 ms, a 23.6% reduction, while re-prefilled tokens rise 24%. On the authors' real trace the same design direction produced a 26.26% TTFT reduction, 15.65 s against 21.23 s (vLLM-Router Team, 2026-12-28), with engine queue time falling from 19.58 s to 8.52 s — and a higher mean TPOT than all three competitors at that operating point.
4. **In practice** — when you put a routing tier in front of any cache-warm backend, the partition map is soft state, so build it from the backend's own eviction events rather than from your placement decisions, and never let affinity become a hard binding: your router's idea of what is cached will be wrong within seconds. Score locality and queueing in one unit so the policy has a single number to minimise. And when you evaluate a scheduler like this for your own product, ask which metric regressed — here it is tail latency and per-token rate — because a scheduler that improves the mean by reordering a queue has to take those milliseconds from somewhere.

## Self-check
1. Your router binds a Program ID to replica 2 and the next turn arrives 90 seconds later. The prefix index says replica 2 still holds 31,000 of the turn's 32,000 tokens. Why might the turn still pay a full 32,000-token prefill, and what does that tell you about the binding? <details><summary>Answer</summary>Because the binding does not pin KV blocks. In the intervening 90 seconds replica 2 served other programs and its block allocator evicted this program's blocks under memory pressure; the prefix index is built from the workers' KV events and can lag or be stale for an idle program. Affinity is a hint that makes reuse *likely*, not a lease that makes it *certain* — reuse still requires both a matching prefix and resident blocks. This is the difference from a data-system partition map: there, a node that owns partition 7 owns it until a rebalance moves it, and the map in ZooKeeper is authoritative. Here the "map" is a cache-residency observation with a short half-life, which is why the router also reserves headroom and uses a bounded Progress-TTL (10 s by default) rather than holding slots indefinitely.</details>
2. In the lab, `lpm` re-prefilled 73,175 tokens and `scored` re-prefilled 90,449, yet `scored` had the lower mean TTFT. Reconstruct the arithmetic that makes that possible, and name the condition under which it would stop being true. <details><summary>Answer</summary>The extra 17,274 tokens cost `17274 × 0.05 ms = 863.7 ms` of prefill in total, which over 49 turns is 17.6 ms per turn — exactly the gap between the two mean prefill figures, 92.3 and 74.7. Mean queue wait fell from 146.6 ms to 76.8 ms, a 69.8 ms saving per turn. `69.8 − 17.6 = 52.2 ms`, and mean TTFT duly fell from 221.3 to 169.1. The trade stops paying when queue wait is small relative to prefill cost: at low concurrency every replica is idle, `wait(r) = 0` for all r, the score collapses to prefill cost alone, and the scored policy degenerates (correctly) into longest-prefix matching. It also stops paying if prompts get long enough or prefill expensive enough that one recomputation outweighs several requests' worth of queueing — which is the regime the post's P-worker bypass targets.</details>
3. The post reports 26.26% lower TTFT and a 0.14% throughput difference in the same experiment, and states that the measurements cannot isolate the effect of any one feature. How should you read those three facts together before proposing this for a production fleet? <details><summary>Answer</summary>The 0.14% throughput difference (1,854.10 vs 1,851.55 tokens/s) is a tie: it comes from a single one-hour replay with seed 42, there is no repetition and no confidence interval, so anything at that magnitude is noise. The 26.26% TTFT reduction is large enough to survive that objection, but the isolation caveat means you cannot attribute it to KV-aware routing specifically — the compared systems differ in worker protocol, tokenizer cache and scheduling policy at once, and the tokenizer cache alone removed 55–67 ms of frontend time per request in their mock-worker test. So the defensible reading is: the whole system shortens the queue for agentic workloads, by an amount worth measuring on your own trace, with a known regression in mean TPOT (65.31 ms, the highest of the four systems at that point) and in P99 tail against Dynamo. Before proposing it, replay your own traffic, repeat the run, and decide whether your product is TTFT-sensitive (interactive agents) or TPOT-sensitive (long streamed answers).</details>

## Sources
- [From Requests to Programs: Agent-Aware Scheduling in vLLM-Router](https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling) — vLLM-Router Team, vLLM Project, 2026-12-28 — the primary source: the queueing paradox at a 95% prefix hit rate, the program-level scheduling unit, the four mechanisms (tokenizer cache, agent-aware admission with Progress-TTL, KV-event-driven prefix indexing over ZeroMQ, session affinity), the colocated and disaggregated request paths replicated in Figure 4, the 3.1% vs 11.2% out-of-prefix token figures, the H20-3e and Ascend 910C benchmark numbers, and the stated limitations the lesson's final section is built on; accessed 2027-01-02.
- [KV Cache Routing: Why Standard Load Balancers Break Prefix Caching (and How to Fix It)](https://www.truefoundry.com/blog/kv-cache-routing-why-standard-load-balancers-break-prefix-caching-and-how-to-fix-it) — Amrutha Potluri, TrueFoundry, 2026-06-22, updated 2026-10-15 — the framing of why a round-robin balancer destroys prefix reuse, quoted once. A vendor post whose headline figures are borrowed from other projects' benchmarks rather than measured by its author, so it is used for framing only and carries no numeric claim in this lesson; accessed 2027-01-02.
- Designing Data-Intensive Applications, 1st edition — ch. 6 "Partitioning", §"Rebalancing Partitions" and §"Request Routing" — the partitioning and routing-tier vocabulary restated in "The idea": why hash mod N is rejected, fixed versus dynamic partitioning, partitions proportional to nodes, the three routing options and ZooKeeper as the partition map.

## Next on this track
Fresh lessons sit outside the ladder; next on AI / ML foundations: **The Transformer, block by block** (rung 22 of 38, Intermediate).
