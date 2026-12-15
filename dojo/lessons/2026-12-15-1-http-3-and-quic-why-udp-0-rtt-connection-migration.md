---
id: 2026-12-15-1
date: 2026-12-15
day: 57
slot: core
track: networking
domain: networking
rung: networking-07
level: I
title: 'HTTP/3 and QUIC: why UDP, 0-RTT, connection migration'
est_min: 30
files_to: 10-networking
status: sent
sent_at: 2026-12-15T06:53:38Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: 'RFC 9000: QUIC, a UDP-Based Multiplexed and Secure Transport'
  url: https://www.rfc-editor.org/rfc/rfc9000.html
- title: What is HTTP/3? (Cloudflare Learning Center)
  url: https://www.cloudflare.com/learning/performance/what-is-http3/
- title: The Road to QUIC (Cloudflare blog)
  url: https://blog.cloudflare.com/the-road-to-quic/
---
# HTTP/3 and QUIC: why UDP, 0-RTT, connection migration

> Networking, modern · Intermediate · ~30 min · rung 7 of 16 · needs: UDP and when to choose it (networking-04); TLS 1.3 handshake and certificates in practice (networking-05); HTTP/1.1 vs HTTP/2: multiplexing, HPACK, head-of-line blocking (networking-06)

## Why this matters
HTTP/2 fixed application-level head-of-line blocking by multiplexing streams onto one TCP connection, and in doing so moved the blocking one layer down: TCP hands the application a single ordered byte stream, so one lost segment holds back every stream behind it, no matter which stream the lost bytes belonged to.
QUIC is the answer to that, and it is not a tweak — it is a complete transport (connection setup, loss recovery, congestion control, flow control, multiplexing) rebuilt in user space on top of UDP, with TLS 1.3 folded into its own handshake; HTTP/3 is just HTTP mapped onto it.
As a product owner you will be asked "should we turn on HTTP/3?", and as the engineer in the room you need the real answer: what it buys on lossy mobile links, what it costs in CPU and observability, and when it silently falls back to TCP.

## The idea

### Why UDP was the only deployable choice

TCP is implemented in kernels, and the path between two kernels is full of **middleboxes** — NATs, firewalls, layer-4 load balancers, "transparent" proxies — that parse TCP headers, keep per-connection state and drop what they do not recognise. The result is **ossification**: a protocol stops being changeable because too much deployed equipment depends on its exact shape. Shipping a new transport as a new IP protocol number is worse still: most NATs forward only TCP, UDP and ICMP.

UDP is the escape hatch. Its header is eight bytes — source port, destination port, length, checksum — and it carries no connection state a middlebox could tie itself to. Everything above it is opaque payload. So QUIC runs as a library inside the application process (Chrome, curl, nginx, an Akka or Netty client): a new version ships with your binary, not with a kernel upgrade on every machine on Earth. It also encrypts nearly all of its own header fields and all of its payload with keys derived in the handshake, so a middlebox cannot come to depend on fields it cannot read (RFC 9000 §12.3, §17.2).

```mermaid
flowchart TD
  A["HTTP/3 request and response"] --> B["QUIC: streams, loss recovery, congestion control"]
  B --> C["TLS 1.3 keys, produced inside the QUIC handshake"]
  C --> D["QUIC packet: small header, everything else encrypted"]
  D --> E["UDP datagram, usually port 443"]
  E --> F["IP, routers, NATs, firewalls"]
  B --> G["Ships inside the app binary, not the kernel"]
  F --> H["A middlebox can read: UDP ports and a connection ID"]
```

*Figure 1: where QUIC sits and what a middlebox can still read. Source: RFC 9000 §12.3, §17.2, https://www.rfc-editor.org/rfc/rfc9000.html*

### One handshake instead of two

With TCP you pay a round trip for the three-way handshake (SYN, SYN-ACK, ACK) and another for TLS 1.3 (ClientHello, then ServerHello with certificate and Finished) before the first request byte leaves. QUIC carries the TLS 1.3 handshake messages inside its own `CRYPTO` frames, so setup and key agreement are one flight: one round trip to a server you have never met (RFC 9000 §7). Holding a session ticket from an earlier connection, the client derives an early-data key and puts the request in the first flight — **0-RTT** (RFC 9001 §4.6, §4.6.1).

```scala
val rtt = 60
val setup = List(("TCP + TLS 1.3", 2), ("QUIC, new connection", 1), ("QUIC, 0-RTT resumption", 0))
for (name, rounds) <- setup do
  println(f"$name%-23s $rounds RTT to first request byte = ${rounds * rtt}%3d ms")
```

```text
TCP + TLS 1.3           2 RTT to first request byte = 120 ms
QUIC, new connection    1 RTT to first request byte =  60 ms
QUIC, 0-RTT resumption  0 RTT to first request byte =   0 ms
```

On a 60 ms link the handshake alone is 120 ms of dead time for TCP plus TLS, 60 ms for a fresh QUIC connection and nothing on resumption — which is why 0-RTT matters most for short, bursty API traffic.

0-RTT carries the same caveat as TLS 1.3 early data: nothing in that first flight proves freshness, so an attacker who captures it can replay it (RFC 9001 §9.2). The rule is the one you already apply to idempotency keys — only safe, idempotent requests go in early data, and the server must reject or de-duplicate the rest (RFC 9001 §4.6.1).

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: TCP + TLS 1.3 - two round trips first
    C->>S: SYN
    S->>C: SYN-ACK
    C->>S: ACK, then TLS ClientHello
    S->>C: ServerHello, certificate, Finished
    C->>S: Finished, then GET /index.html
    Note over C,S: QUIC, new connection - one round trip
    C->>S: Initial: ClientHello and transport parameters
    S->>C: Initial and Handshake: ServerHello, certificate, Finished
    C->>S: Handshake Finished, then GET /index.html
    Note over C,S: QUIC resumed - zero round trips
    C->>S: Initial and 0-RTT: ClientHello, then GET /index.html
    S->>C: Handshake and 1-RTT: 200 OK
```

*Figure 2: the round-trip ladder before the first request byte. Adapted from RFC 9000 §7 / §9, https://www.rfc-editor.org/rfc/rfc9000.html*

### Streams that fail independently

A **stream** in QUIC is an ordered sequence of bytes with its own identifier; the two low bits of that identifier say who opened it and whether it is bidirectional (RFC 9000 §2.1). The difference from HTTP/2 is where reassembly happens. HTTP/2's streams are frames inside one TCP byte stream, and TCP delivers bytes in order, so the kernel holds everything that arrives after a gap. QUIC's streams are frames inside QUIC packets and QUIC reassembles each stream itself, so a gap holds back only the stream whose bytes are missing (RFC 9000 §2.2).

> "QUIC streams are delivered independently, such that in most cases packet loss affecting one stream doesn't affect others."
> — Alessandro Ghedini, *The Road to QUIC*, Cloudflare blog, 26 July 2018, https://blog.cloudflare.com/the-road-to-quic/

The arithmetic is small. Packet 9 is lost; stream 5 owns packets 5 and 11, both of which arrive on time:

```scala
val sent = Map(5 -> 1, 9 -> 2, 11 -> 2)
val lost = Set(9)
def arrival(p: Int): Int = sent(p) + (if lost(p) then 2 else 0)
val s5 = List(5, 11)
val quic = s5.map(arrival).max
val tcp = sent.keys.filter(_ <= s5.max).map(arrival).max
println(s"stream 5 done: QUIC round $quic, TCP round $tcp")
```

```text
stream 5 done: QUIC round 2, TCP round 4
```

QUIC takes the maximum over stream 5's own packets; TCP takes it over every packet earlier in the byte stream, which includes the lost packet 9 belonging to a different stream. Same network, same loss, double the completion time — for the stream that lost nothing.

![per-stream completion rounds, QUIC versus TCP](assets/2026-12-15-1-chart-1.png)

*Figure 3: with 2 packets lost of 24, four of six streams finish later on TCP because of other streams' losses. Generated from the lab output (STEP 3).*

### Connection IDs and migration

A TCP connection *is* its 4-tuple: source address, source port, destination address, destination port. Change any of them — walk out of Wi-Fi range, let the NAT rebind the port — and the connection no longer exists. QUIC instead names the connection with a **connection ID**, an opaque variable-length value each endpoint chooses and the peer echoes in every packet; endpoints keep a pool of spare IDs and rotate them so an observer cannot link the old path to the new one (RFC 9000 §5.1, §9.5).

```scala
case class Path(ip: String, port: Int)
val wifi = Path("192.0.2.17", 51311)
val lte = Path("198.51.100.42", 44120)
val cid = "4a1f9c3e"
println(s"TCP  keys on the 4-tuple, same connection? ${wifi == lte}")
println(s"QUIC keys on the connection ID, same?      ${cid == cid}")
```

```text
TCP  keys on the 4-tuple, same connection? false
QUIC keys on the connection ID, same?      true
```

The lookup key is the whole argument: TCP's key changed, QUIC's did not, so the server finds the same connection state, keys and open streams.

> "QUIC is designed to be fast and to support switching rapidly between networks."
> — Cloudflare, *What is HTTP/3?*, Cloudflare Learning Center, accessed 2026-12-15, https://www.cloudflare.com/learning/performance/what-is-http3/

Migration is not free of checks. A packet with a known connection ID from a new address could be an attacker redirecting traffic at a victim, so the server probes the new path with a `PATH_CHALLENGE` frame carrying random data and accepts it only when a `PATH_RESPONSE` returns the same data (RFC 9000 §8.2, §9.3). Probing runs alongside normal traffic, so the user sees no handshake. What does reset is the congestion controller: the new path's capacity is unknown (RFC 9000 §9.4).

```mermaid
flowchart TD
  A["Client on Wi-Fi 192.0.2.17 port 51311"] --> B["QUIC packets carry connection ID 4a1f9c3e"]
  B --> C["Server looks up state by connection ID"]
  D["Phone switches to LTE 198.51.100.42 port 44120"] --> E["Same connection ID, new 4-tuple"]
  E --> C
  C --> F["Server sends PATH_CHALLENGE to the new address"]
  F --> G["Client returns PATH_RESPONSE with the same data"]
  G --> H["Path validated, congestion window restarts, streams continue"]
```

*Figure 4: connection migration, keyed on the connection ID rather than the 4-tuple. Source: RFC 9000 §9.1–§9.4, https://www.rfc-editor.org/rfc/rfc9000.html*

### Discovery, fallback and the bill

Nothing in a URL says h3. A client reaches an origin over TCP first and learns about HTTP/3 from an **Alt-Svc** response header naming the ALPN token `h3` and a port, then uses QUIC for later requests (RFC 9114 §3.1.1). The faster route is DNS: an **HTTPS resource record** carries an `alpn` service parameter listing `h3`, so QUIC can be opened on the first connection with no TCP warm-up (RFC 9460 §7.1, §9, published November 2023). Where UDP/443 is blocked the client falls back to TCP, which is why "we enabled HTTP/3" never means "all our traffic is HTTP/3".

The bill: QUIC does reassembly, loss detection and crypto in user space, so it costs more CPU per byte than kernel TCP with hardware offload; headers are encrypted, so `tcpdump` shows almost nothing and you need `SSLKEYLOGFILE` plus `qlog` instrumentation instead of a packet trace; and every load balancer, WAF and DDoS appliance on the path must understand UDP/443 and route by connection ID.

![handshake and blocking cost in milliseconds](assets/2026-12-15-1-chart-2.png)

*Figure 5: what each configuration costs on the lab's workload at a 60 ms RTT. Generated from the lab output (STEP 4).*

## Lab
**The question:** on a 60 ms link that drops two packets out of 24, how many round trips does each of six concurrent streams need under TCP's single ordered byte stream versus QUIC's per-stream delivery, and what do the handshake and a network change add on top?

This container has no route to the open Internet, so the runnable part is a simulation with real arithmetic: it builds a packet schedule, applies a fixed loss pattern and computes completion both ways. The commands for watching the real thing are in Step 6, to run on your Mac. Copy the program into `Lab.scala` and run `scala Lab.scala` (Scala 3, standard library only).

### Step 1 — the workload and the model
Six streams needing 3, 5, 4, 6, 2 and 4 packets, 24 packets in all; the sender puts six packets in flight per round; one round is one RTT of 60 ms. Packets 9 and 20 are dropped once each. A lost packet costs two rounds to repair: one for a later packet to expose the gap, one for the retransmission to arrive. The model's three simplifications are deliberate — a fixed window instead of a congestion controller, a fixed repair time instead of RTO maths, and equal-sized packets — and none of them favours either side, because both transports see the identical schedule and identical losses.

### Step 2 — the send schedule
Packets are handed to streams round-robin, so the loss falls where it would on a real multiplexed connection. The program prints every packet with its stream, the round it was sent in, whether it was dropped and the round it was actually delivered.

### Step 3 — completion per stream, both ways
For QUIC, a stream is complete when the last of **its own** packets has arrived. For TCP, a stream is complete when every packet up to and including its last packet has arrived, because the kernel will not hand over bytes with a hole in front of them. The program prints both and names the packet that blocked each stream.

### Step 4 — add the handshake
Two round trips of setup for TCP plus TLS 1.3, one for a new QUIC connection, zero for a 0-RTT resumption, then the mean stream completion and the last byte of the page in milliseconds.

### Step 5 — the client changes network
After round 3 the phone moves from Wi-Fi to LTE. The program prices the recovery for each transport.

```scala
// file: Lab.scala
import scala.collection.mutable

// ===========================================================================
// STEP 1 - the workload and the model
// ===========================================================================
val RTT      = 60                       // ms for one round trip (a typical mobile link)
val PER_RND  = 6                        // packets the sender may put in flight per round
val SIZES    = Vector(3, 5, 4, 6, 2, 4) // packets each of the six streams needs
val LOST     = Set(9, 20)               // the fixed loss pattern: dropped once each
val REPAIR   = 2                        // rounds to expose the gap and carry the retransmission

def roundSent(p: Int): Int = (p - 1) / PER_RND + 1
def delivered(p: Int): Int = roundSent(p) + (if LOST(p) then REPAIR else 0)

@main def lab(): Unit =
  val nS = SIZES.length
  val total = SIZES.sum
  println("STEP 1 - workload and model")
  println(f"  streams=$nS  packets=$total  packets per round=$PER_RND  RTT=$RTT ms")
  println(f"  dropped once: packets ${LOST.toList.sorted.mkString(" and ")}" +
    f" (repair costs $REPAIR rounds)")
  for s <- 0 until nS do println(f"  stream ${s + 1}: ${SIZES(s)}%2d packets")

  // =========================================================================
  // STEP 2 - the send schedule: packets are interleaved fairly across streams
  // =========================================================================
  val left = SIZES.toArray
  val owner = mutable.ArrayBuffer[Int]()
  while left.exists(_ > 0) do
    for s <- 0 until nS if left(s) > 0 do
      owner += s
      left(s) -= 1
  println()
  println("STEP 2 - send schedule (pkt = connection-wide packet number)")
  println("  pkt stream round-sent lost round-delivered")
  for p <- 1 to total do
    val mark = if LOST(p) then "YES " else "  . "
    println(f"  $p%3d  s${owner(p - 1) + 1}      ${roundSent(p)}%2d       $mark     ${delivered(p)}%2d")

  // =========================================================================
  // STEP 3 - completion per stream: one ordered byte stream vs per-stream
  // =========================================================================
  val pkts = (1 to total).toList
  val byStream = pkts.groupBy(p => owner(p - 1))
  println()
  println("STEP 3 - when each stream is complete, in rounds")
  println("  stream pkts last-pkt QUIC TCP blocked-by")
  val rows = for s <- 0 until nS yield
    val ps = byStream(s).sorted
    val last = ps.max
    val quicR = ps.map(delivered).max
    val earlier = pkts.filter(_ <= last)
    val tcpR = earlier.map(delivered).max
    val culprit = earlier.filter(p => delivered(p) == tcpR).min
    val blame = if culprit == last || owner(culprit - 1) == s then "-"
                else f"pkt $culprit (s${owner(culprit - 1) + 1})"
    println(f"  s${s + 1}     ${ps.length}%4d ${last}%7d ${quicR}%5d ${tcpR}%4d  $blame")
    (quicR, tcpR)
  val quicSum = rows.map(_._1).sum
  val tcpSum = rows.map(_._2).sum
  val quicMean = quicSum.toDouble / nS
  val tcpMean = tcpSum.toDouble / nS
  val blockedRounds = tcpSum - quicSum
  println(f"  mean completion: QUIC $quicMean%.2f rounds, TCP $tcpMean%.2f rounds")
  println(f"  stream-rounds spent blocked on another stream's loss: $blockedRounds" +
    f" = ${blockedRounds * RTT} ms")
  println(f"  last byte of the page: QUIC round ${rows.map(_._1).max}," +
    f" TCP round ${rows.map(_._2).max}")

  // =========================================================================
  // STEP 4 - add the handshake: time to first request byte, then page totals
  // =========================================================================
  val tail = rows.map(_._2).max
  val tailQ = rows.map(_._1).max
  val configs = List(
    ("HTTP/2 over TCP + TLS 1.3", 2, tcpMean, tail),
    ("HTTP/3 over QUIC, new", 1, quicMean, tailQ),
    ("HTTP/3 over QUIC, 0-RTT", 0, quicMean, tailQ))
  println()
  println("STEP 4 - handshake rounds plus delivery")
  println("  configuration               hs-RTT first-byte-ms mean-stream-ms last-byte-ms")
  for (name, hs, mean, lastR) <- configs do
    println(f"  $name%-26s $hs%6d ${hs * RTT}%13d ${(hs + mean) * RTT}%14.0f ${(hs + lastR) * RTT}%12d")

  // =========================================================================
  // STEP 5 - the client changes network after round 3 (Wi-Fi -> LTE)
  // =========================================================================
  println()
  println("STEP 5 - the client's address changes after round 3")
  val tcpRecover = List(("TCP handshake", 1), ("TLS 1.3 resumption", 1), ("re-issue requests", 1))
  for (what, r) <- tcpRecover do println(f"  TCP:  $what%-20s +$r RTT")
  println(f"  TCP:  total added latency ${tcpRecover.map(_._2).sum} RTT =" +
    f" ${tcpRecover.map(_._2).sum * RTT} ms, congestion window restarts")
  println("  QUIC: same connection ID, packets keep flowing   +0 RTT")
  println("  QUIC: PATH_CHALLENGE / PATH_RESPONSE run in parallel on the new path")
  println(f"  QUIC: total added latency 0 RTT = 0 ms, congestion window restarts")
```

Run it with `scala Lab.scala`. The real output:

```text
STEP 1 - workload and model
  streams=6  packets=24  packets per round=6  RTT=60 ms
  dropped once: packets 9 and 20 (repair costs 2 rounds)
  stream 1:  3 packets
  stream 2:  5 packets
  stream 3:  4 packets
  stream 4:  6 packets
  stream 5:  2 packets
  stream 6:  4 packets

STEP 2 - send schedule (pkt = connection-wide packet number)
  pkt stream round-sent lost round-delivered
    1  s1       1         .       1
    2  s2       1         .       1
    3  s3       1         .       1
    4  s4       1         .       1
    5  s5       1         .       1
    6  s6       1         .       1
    7  s1       2         .       2
    8  s2       2         .       2
    9  s3       2       YES       4
   10  s4       2         .       2
   11  s5       2         .       2
   12  s6       2         .       2
   13  s1       3         .       3
   14  s2       3         .       3
   15  s3       3         .       3
   16  s4       3         .       3
   17  s6       3         .       3
   18  s2       3         .       3
   19  s3       4         .       4
   20  s4       4       YES       6
   21  s6       4         .       4
   22  s2       4         .       4
   23  s4       4         .       4
   24  s4       4         .       4

STEP 3 - when each stream is complete, in rounds
  stream pkts last-pkt QUIC TCP blocked-by
  s1        3      13     3    4  pkt 9 (s3)
  s2        5      22     4    6  pkt 20 (s4)
  s3        4      19     4    4  -
  s4        6      24     6    6  -
  s5        2      11     2    4  pkt 9 (s3)
  s6        4      21     4    6  pkt 20 (s4)
  mean completion: QUIC 3.83 rounds, TCP 5.00 rounds
  stream-rounds spent blocked on another stream's loss: 7 = 420 ms
  last byte of the page: QUIC round 6, TCP round 6

STEP 4 - handshake rounds plus delivery
  configuration               hs-RTT first-byte-ms mean-stream-ms last-byte-ms
  HTTP/2 over TCP + TLS 1.3       2           120            420          480
  HTTP/3 over QUIC, new           1            60            290          420
  HTTP/3 over QUIC, 0-RTT         0             0            230          360

STEP 5 - the client's address changes after round 3
  TCP:  TCP handshake        +1 RTT
  TCP:  TLS 1.3 resumption   +1 RTT
  TCP:  re-issue requests    +1 RTT
  TCP:  total added latency 3 RTT = 180 ms, congestion window restarts
  QUIC: same connection ID, packets keep flowing   +0 RTT
  QUIC: PATH_CHALLENGE / PATH_RESPONSE run in parallel on the new path
  QUIC: total added latency 0 RTT = 0 ms, congestion window restarts
```

### Reading the output

**Step 2 columns.** `pkt` is the connection-wide packet number, the order the bytes occupy in TCP's single stream. `round-sent` is `(pkt - 1) / 6 + 1`, since six packets go out per round. `lost` marks the two dropped packets. `round-delivered` is `round-sent` for an intact packet and `round-sent + 2` for a dropped one. Lower is better everywhere.

**Verdict:** two packets out of 24 are late, packet 9 by two rounds and packet 20 by two rounds — an 8.3 % loss rate, high but ordinary for a train or a lift.

**Step 3 columns.** `pkts` is how many packets the stream owns, `last-pkt` its highest packet number, `QUIC` the round it completes under per-stream delivery, `TCP` the round it completes under one ordered byte stream, and `blocked-by` the foreign packet that held it up. Lower rounds are better; a `blocked-by` entry is pure waste, since that stream lost nothing.

Trace stream 5 with digits. It owns packets 5 and 11. Packet 5 was sent in round `(5-1)/6+1 = 1` and arrived in round 1; packet 11 was sent in round `(11-1)/6+1 = 2` and arrived in round 2. QUIC therefore completes it at `max(1, 2) = 2`. TCP must wait for every packet up to 11, which includes packet 9: sent in round 2, lost, delivered in round `2 + 2 = 4`. So TCP completes stream 5 at `max(1,1,1,1,1,1,2,2,4,2,2) = 4`. Two rounds of waiting, 120 ms, for a stream that was never hit.

| stream | packets | last pkt | QUIC | TCP | blocked by |
|---|---|---|---|---|---|
| s1 | 3 | 13 | 3 | 4 | pkt 9 (s3) |
| s2 | 5 | 22 | 4 | 6 | pkt 20 (s4) |
| s3 | 4 | 19 | 4 | 4 | — |
| s4 | 6 | 24 | 6 | 6 | — |
| s5 | 2 | 11 | 2 | 4 | pkt 9 (s3) |
| s6 | 4 | 21 | 4 | 6 | pkt 20 (s4) |

**Verdict:** mean completion 3.83 rounds on QUIC against 5.00 on TCP; four of the six streams finish later on TCP only because of losses that belonged to other streams; the waste totals 7 stream-rounds, 420 ms. The last byte of the page lands in round 6 either way, because the stream that actually lost packet 20 is also the longest — QUIC does not shorten the tail here, it unblocks everything standing behind it.

**Step 4 columns.** `hs-RTT` is the round trips of setup before the first request byte, `first-byte-ms` the same number in milliseconds, `mean-stream-ms` the average time a stream is complete, `last-byte-ms` the whole page. Lower is better. `(2 + 5.00) × 60 = 420` ms mean for HTTP/2 over TCP; `(1 + 3.83) × 60 = 290` ms for a new QUIC connection; `(0 + 3.83) × 60 = 230` ms on 0-RTT resumption.

**Verdict:** 45 % off the mean stream completion going from HTTP/2 over TCP to a resumed HTTP/3 connection on this workload — roughly a third of it from the handshake and two thirds from independent streams.

**Step 5.** TCP's connection is dead the moment the source address changes: a new TCP handshake, a TLS 1.3 resumption and a re-issued request, 3 RTT = 180 ms, plus a cold congestion window. QUIC's connection ID still matches, so nothing is added to the latency path; only the congestion controller restarts, because the new path's capacity is unknown (RFC 9000 §9.4).

**Verdict:** 180 ms against 0 ms per network change. On a commute with a handful of Wi-Fi-to-LTE transitions this is the single largest difference the user feels.

### Step 6 — on your Mac, watch the real thing
These observe a live server, so run them locally; do not expect output from a sandbox.

```bash
curl -sI https://www.cloudflare.com | grep -i alt-svc
dig www.cloudflare.com HTTPS +short
curl -V | grep -i HTTP3
curl -s -o /dev/null -w '%{http_version} %{time_connect} %{time_appconnect}\n' --http3 https://www.cloudflare.com
curl -s -o /dev/null -w '%{http_version} %{time_connect} %{time_appconnect}\n' --http2 https://www.cloudflare.com
sudo tcpdump -i en0 -nn -c 20 'udp port 443'
```

What to look for: the `alt-svc` header should name `h3` with a `ma` (max-age) in seconds; the `HTTPS` record should list an `alpn` parameter containing `h3` (on an older `dig`, ask for `TYPE65`). With `--http3`, `%{http_version}` prints `3` and `%{time_appconnect}` is close to `%{time_connect}`, because there is no separate TLS phase to time; with `--http2` the gap between the two is a full round trip. In the `tcpdump` capture you will see UDP datagrams to port 443 whose contents are opaque — that is the encrypted header protection, and it is exactly why your existing packet-level tooling stops being useful. If `curl -V` does not list `HTTP3`, open Chrome DevTools → Network, right-click the column headers, enable **Protocol**, and reload: the rows will read `h3`.

### Cause → consequence

1. **Cause:** TCP's API is one ordered byte stream, and TCP is implemented in kernels and depended on by middleboxes, so it cannot be changed quickly.
2. **Mechanism:** QUIC is built on UDP in user space and does its own per-stream reassembly, folds TLS 1.3 into its handshake, and names connections with a connection ID rather than the 4-tuple.
3. **Consequence:** a lost packet stalls only the streams whose bytes it carried (7 stream-rounds saved here, 420 ms), setup drops from 2 RTT to 1 or 0, and a network change costs 0 RTT instead of 180 ms.
4. **In practice:** turn HTTP/3 on at the edge for browser and mobile traffic, where loss and network changes are real, and measure CPU per request before and after; keep HTTP/2 for east-west service-to-service traffic on a reliable datacentre network, where there is little loss to recover from and no migration to survive; and before you promise anyone a number, check that UDP/443 is actually reaching you — the fallback to TCP is silent.

## Self-check
1. HTTP/2 already multiplexes many requests onto one connection. Why does a single lost packet still delay requests that lost nothing, and what exactly does QUIC change? <details><summary>Answer</summary>HTTP/2's streams are frames inside one TCP connection, and TCP's contract is a single ordered byte stream: the kernel will not deliver bytes that sit after a gap, even when those bytes belong to a different stream, so every stream behind the hole waits for the retransmission. QUIC does reassembly itself, per stream, so only the streams whose bytes were in the lost packet wait (RFC 9000 §2.2). In the lab, stream 5 completed in round 2 on QUIC and round 4 on TCP, blocked by packet 9 which belonged to stream 3.</details>
2. A colleague proposes sending every request in QUIC 0-RTT early data to save a round trip. What do you tell him? <details><summary>Answer</summary>0-RTT data has no replay protection: an attacker who records the first flight can send it again, and the server cannot tell the difference, because the keys are derived from a cached session ticket rather than from a fresh exchange (RFC 9001 §9.2). Only idempotent requests belong in early data — a GET, not a POST that moves money — and the server must be able to reject 0-RTT or de-duplicate it (RFC 9001 §4.6.1). The saving is real (60 ms on the lab's link) but it applies to the first flight only, so it matters for short bursty API calls and barely at all for a long download.</details>
3. A phone moves from Wi-Fi to LTE mid-download. Walk through what QUIC does, and name the one thing that still gets worse. <details><summary>Answer</summary>The client keeps sending packets carrying the same connection ID from its new address; the server looks up connection state by that ID rather than by the 4-tuple, so keys and open streams survive (RFC 9000 §5.1, §9). Because a packet from an unverified address could be an attempt to redirect traffic at a victim, the server validates the new path with a PATH_CHALLENGE frame containing random data and accepts it when the matching PATH_RESPONSE comes back, while normal traffic continues (RFC 9000 §8.2, §9.3). What still gets worse is the congestion controller: the new path's capacity is unknown, so the sender restarts its estimate (RFC 9000 §9.4). Endpoints also rotate connection IDs on migration so observers cannot link the two paths (RFC 9000 §9.5).</details>

## Sources
- [RFC 9000: QUIC, a UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000.html) — IETF, May 2021 — §2 "Streams" and §2.1 for stream identifiers and per-stream delivery, §5.1 "Connection ID", §7 "Cryptographic and Transport Handshake" for the 1-RTT setup, §8.2 and §9.1–§9.6 for path validation, migration, congestion reset and connection-ID privacy, §12.3 and §17.2 for header encryption (accessed 2026-12-15).
- [RFC 9001: Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001.html) — IETF, May 2021 — §4.6 "0-RTT" and §4.6.1 "Enabling 0-RTT" for early data, §9.2 "Replay Attacks with 0-RTT" for the replay caveat (accessed 2026-12-15).
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html) — IETF, June 2022 — §3.1.1 "HTTP Alternative Services" for Alt-Svc discovery and the `h3` ALPN token (accessed 2026-12-15).
- [RFC 9460: Service Binding and Parameter Specification via the DNS](https://www.rfc-editor.org/rfc/rfc9460.html) — IETF, November 2023 — §7.1 for the `alpn` service parameter and §9 for the HTTPS resource record used to find HTTP/3 without a TCP warm-up (accessed 2026-12-15).
- [The Road to QUIC](https://blog.cloudflare.com/the-road-to-quic/) — Alessandro Ghedini, Cloudflare, 26 July 2018 — the quoted sentence on independent stream delivery, and the framing of ossification and connection IDs (accessed 2026-12-15).
- [What is HTTP/3?](https://www.cloudflare.com/learning/performance/what-is-http3/) — Cloudflare Learning Center — the quoted sentence on switching between networks, and the plain-language framing of the combined handshake (accessed 2026-12-15).

## Next on this track
Next on Networking, modern: **Modern DNS: resolution path, DoH/DoT, DNSSEC, TTL games** (rung 8 of 16, Intermediate).
