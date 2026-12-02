---
id: 2026-12-02-1
date: 2026-12-02
day: 48
slot: core
track: networking
domain: networking
rung: networking-06
level: I
title: 'HTTP/1.1 vs HTTP/2: multiplexing, HPACK, head-of-line blocking'
est_min: 25
files_to: 10-networking
status: sent
sent_at: 2026-12-02T06:54:16Z
marked_at: null
filed_to: null
review_due: null
sources:
- title: High Performance Browser Networking, ch. 12 "HTTP/2"
  url: https://hpbn.co/http2/
- title: 'RFC 9113: HTTP/2'
  url: https://www.rfc-editor.org/rfc/rfc9113.html
- title: HTTP/2 vs. HTTP/1.1 (Cloudflare Learning Center)
  url: https://www.cloudflare.com/learning/performance/http2-vs-http1.1/
---
# HTTP/1.1 vs HTTP/2: multiplexing, HPACK, head-of-line blocking

> Networking, modern · Intermediate · ~25 min · rung 6 of 16 · needs: Congestion control intuition: slow start, CUBIC vs BBR (networking-03); TLS 1.3 handshake and certificates in practice (networking-05)

## Why this matters
Every gRPC call your services make and every request Akka HTTP's client pool sends over HTTP/2 rides on the machinery in this lesson, so the connection model underneath your code decides how your RPCs queue, how they balance across pods and which of them fail together.
HTTP/2 kept HTTP's semantics — same methods, same status codes, same header fields — and replaced the wire format with binary frames on multiplexed streams over a single TCP connection, plus header compression; that fixed three concrete HTTP/1.1 problems and introduced one operational trap that bites exactly the systems you run.
By the end you will have measured, from your own code, the header bytes HPACK saves across 24 requests and how many streams one lost TCP segment stalls on each layout — the number that is the whole argument for HTTP/3.

## The idea

### What HTTP/1.1 actually allows

In HTTP/1.1 a response carries no identifier linking it to its request; the client matches responses by **order on the connection**. So a connection can have one request outstanding: a 200-byte JSON the server takes 400 ms to produce blocks the 2 MB image behind it. That is **application-level head-of-line blocking** — a property of the framing, not the network.

**Pipelining** — send request 2 before response 1 arrives — did not fix it: responses must still return in request order, and intermediaries mishandled them badly enough that browsers never enabled it (Grigorik, *High Performance Browser Networking*, ch. 12, "Design and Technical Goals"). The workaround was **six connections per origin**: six TCP and six TLS handshakes, six cold congestion windows, six copies of every header.

```scala
def roundsH1(n: Int, conns: Int): Int = math.ceil(n.toDouble / conns).toInt
val rtt = 40
for n <- List(6, 24, 90) do
  val h1 = roundsH1(n, 6)
  println(f"$n%3d requests: HTTP/1.1 $h1%2d rounds = ${h1 * rtt}%4d ms," +
    f"  HTTP/2 1 round = $rtt ms")
```

```text
  6 requests: HTTP/1.1  1 rounds =   40 ms,  HTTP/2 1 round = 40 ms
 24 requests: HTTP/1.1  4 rounds =  160 ms,  HTTP/2 1 round = 40 ms
 90 requests: HTTP/1.1 15 rounds =  600 ms,  HTTP/2 1 round = 40 ms
```

Six connections turn a request count into a round-trip count: 90 requests on a 40 ms link need 15 batches, 600 ms of waiting before the last is even asked for. Multiplexed, the count stops mattering.

### Frames, streams and messages

HTTP/2 keeps HTTP's semantics and puts a new framing layer underneath — three nested terms (Grigorik, *High Performance Browser Networking*, ch. 12, "Streams, Messages, and Frames"):

- a **frame** is the smallest unit on the wire. RFC 9113 §4.1: "All frames begin with a fixed 9-octet header followed by a variable-length frame payload." The header carries length, type (`HEADERS`, `DATA`, `SETTINGS`, `WINDOW_UPDATE`…), flags and a stream identifier;
- a **message** is one HTTP request or response: a `HEADERS` frame and zero or more `DATA` frames;
- a **stream** is a bidirectional flow of frames inside the connection, named by that identifier; client ids are odd, server ids even, always increasing.

Because every frame names its stream, the sender may interleave and the receiver still reassembles each message. Order matters *within* a stream — RFC 9113 §5: "Recipients process frames in the order they are received" — and not at all across them, which is what buys the concurrency.

```mermaid
flowchart TD
  A["HTTP/1.1: 6 TCP connections"] --> A1["conn 1: GET /a, wait, 200 /a"]
  A --> A2["conn 2: GET /b, wait, 200 /b"]
  A --> A3["conn 3: GET /c, wait, 200 /c"]
  A3 --> AL["segment lost on conn 3: only conn 3 stalls"]
  B["HTTP/2: 1 TCP connection"] --> B1["HEADERS s1, s3, s5 sent together"]
  B1 --> B2["DATA s1, s5, s3, s1 interleaved"]
  B2 --> BL["segment lost: TCP holds the byte stream"]
  BL --> BS["streams 1, 3 and 5 all wait"]
```

*Figure 1: the same page on six HTTP/1.1 connections and on one HTTP/2 connection, and what one lost segment costs. Source: RFC 9113 §5, https://www.rfc-editor.org/rfc/rfc9113.html.*

Streams also carry credit-based **flow control**. RFC 9113 §5.2.1: "The initial value for the flow-control window is 65,535 octets for both new streams and the overall connection" — one window per stream plus one per connection, advanced by `WINDOW_UPDATE`. It sits above TCP's window because a slow consumer must not stop the connection; §5.2.2 requires that "Endpoints MUST read and process HTTP/2 frames from the TCP receive buffer as soon as data is available".

```mermaid
flowchart TD
  F["HTTP/2 frame: 9-octet header, then payload"] --> L["Length, 24 bits"]
  L --> T["Type, 8 bits"]
  T --> FL["Flags, 8 bits"]
  FL --> R["R, 1 reserved bit"]
  R --> S["Stream Identifier, 31 bits"]
  S --> P["Frame Payload, Length octets"]
```

*Figure 2: the fixed 9-octet frame header; its Stream Identifier is what sorts interleaved frames back into messages. Adapted from RFC 9113 §4.1, https://www.rfc-editor.org/rfc/rfc9113.html*

Cloudflare's explainer names the result:

> "This method of data delivery is known as multiplexing."
> — Cloudflare, *HTTP/2 vs. HTTP/1.1: How Do They Affect Web Performance?*, undated Cloudflare Learning Center page, accessed 2026-12-02, https://www.cloudflare.com/learning/performance/http2-vs-http1.1/

### HPACK: tables instead of a compressor

HTTP/1.1 sends header fields as plain text every time, and requests are header-heavy: cookie, user-agent and accept run to 200 bytes identical on all 24 requests of a page. The obvious fix — DEFLATE over the headers, as SPDY did — was a security hole: when compressed length depends on whether attacker-supplied text matches a secret, the attacker recovers the secret from ciphertext lengths. That is CRIME, and why HPACK is purpose-built (RFC 7541 §1.1).

HPACK replaces the compressor with three mechanisms (RFC 7541):

1. a **static table** of 61 entries fixed in the spec (Appendix A): `:method GET` is 2, `:scheme https` 7, `accept-encoding: gzip, deflate` 16, `cookie` name 32, `user-agent` name 58;
2. a **dynamic table** per connection and direction holding field lines already sent, indexed from 62 up. RFC 9113 §4.3.1: "Field compression is stateful" — one encoder and one decoder context per connection, bounded by `SETTINGS_HEADER_TABLE_SIZE`, initially 4,096 bytes;
3. a **static Huffman code** (Appendix B) for the literal octets that remain.

A field line that hits either table becomes a one-byte index:

```scala
def h1Line(n: String, v: String): Int = n.length + 2 + v.length + 2
val cookie = "sid=3f9a1c7e5b2d4f80a6c1; cart=17; ab=blue"
val fields = List(("accept-encoding", "gzip, deflate"), ("cookie", cookie))
val hpack = Map(("accept-encoding", "gzip, deflate") -> "static index 16",
  (("cookie", cookie)) -> "dynamic index 62")
for (n, v) <- fields do
  println(f"$n%-16s ${h1Line(n, v)}%3d B of HTTP/1.1 text -> 1 B, ${hpack((n, v))}")
```

```text
accept-encoding   32 B of HTTP/1.1 text -> 1 B, static index 16
cookie            52 B of HTTP/1.1 text -> 1 B, dynamic index 62
```

`accept-encoding: gzip, deflate` is in the spec's own table, so it costs one byte even on the first request; the 52-byte cookie line costs its literal once and one byte thereafter. Statefulness is the trick and the caveat: a value an attacker can influence must stay out of the dynamic table, hence HPACK's "never indexed" representation (RFC 7541 §6.2.3, §7.1). Because "Each field block is processed as a discrete unit" (RFC 9113 §4.3), skipping one desynchronises the decoder.

![cumulative request-header bytes, HTTP/1.1 text versus HTTP/2 with HPACK](assets/2026-12-02-1-chart-1.png)

*Figure 3: HTTP/1.1 pays 218 B per request forever; HPACK pays 126 B once, then 34 B. Generated from the lab output (STEP 2).*

### What HTTP/2 could not fix

All of this sits on one TCP connection, which delivers a single ordered byte stream. When a segment is lost, the kernel holds every byte that arrived after it until the retransmission lands; it cannot see that those bytes belong to different streams. Head-of-line blocking reappears one layer down, worse in scope: six connections stall a sixth of the work, one stalls everything.

![streams stalled by one lost segment: 4 of 24 versus 24 of 24](assets/2026-12-02-1-chart-2.png)

*Figure 4: the same lost segment, measured as streams stalled on each layout. Generated from the lab output (STEP 4).*

The trade usually pays — the lab's page finishes in 160 ms against 280 ms even with the loss — and Cloudflare's verdict is general:

> "In particular, HTTP/2 is much faster and more efficient than HTTP/1.1."
> — Cloudflare, *HTTP/2 vs. HTTP/1.1: How Do They Affect Web Performance?*, undated Cloudflare Learning Center page, accessed 2026-12-02, https://www.cloudflare.com/learning/performance/http2-vs-http1.1/

But it worsens as loss rises, and no HTTP/2 implementation can fix it: reassembly happens in a kernel that cannot see streams. Hence HTTP/3 — the same framing on QUIC over UDP, where each stream has its own delivery order.

### Operational consequences you will meet

**One connection per origin.** An HTTP/2 client opens one long-lived connection, so a layer-4 balancer that distributes *connections* distributes one and every request lands on one backend. The fix is a layer-7 proxy that spreads *requests*, or client-side balancing over several connections — this is why gRPC behind a plain Kubernetes `ClusterIP` Service pins all traffic to one pod.

**Connection coalescing.** A client may reuse a connection for another origin when the certificate covers it and it resolves to the same address (RFC 9113 §9.1.1); a misrouted request returns `421 Misdirected Request`, and domain sharding stops helping.

**Concurrency is negotiated.** The peer advertises `SETTINGS_MAX_CONCURRENT_STREAMS` (RFC 9113 §5.1.2); streams beyond it queue client-side. When an Akka HTTP or gRPC client looks slow on an idle network, read that and the flow-control windows first.

## Lab
**The question:** for one page of 24 sub-resources on a 40 ms link, how many request round trips and how many header bytes does each scheme cost, and when one TCP segment is lost, how many streams stall?

The program is a simulation with real arithmetic — it models HPACK's tables and the two transport layouts, so it runs with no network. Copy it into `Lab.scala` and run `scala Lab.scala` (Scala 3, standard library only).

### Step 1 — the workload and the model
24 sub-resources from one origin, 40 ms RTT. HTTP/1.1 opens 6 connections with one outstanding request each; HTTP/2 opens one connection and interleaves 24 streams. The model's three assumptions are printed so you can argue with them: the fixed 9-octet frame header (RFC 9113 §4.1), a 4,096-byte dynamic table, and Huffman modelled as a flat 80 % of the value octets — the real code is RFC 7541 Appendix B, and `h2load` reports the measured saving on a live server.

### Step 2 — header bytes, field by field
The same request is written twice: as HTTP/1.1 request text (request line, five header lines, blank line) and as an HPACK field block. The program prints every field of request 1 with its representation and its octet count, then every field of request 2 to show the dynamic table doing its job, then all 24 requests with running totals.

### Step 3 — round trips to get the requests out
`ceil(24 / 6)` request rounds for HTTP/1.1 against one for HTTP/2, plus two round trips of setup each (TCP handshake, then TLS 1.3), with the six HTTP/1.1 connections opening in parallel.

### Step 4 — one lost TCP segment
A single segment is dropped once every request is in flight. The program lists which requests sit on the affected connection in each layout and counts stalled streams and stream-milliseconds lost.

### Step 5 — the connection flow-control window
With the default 65,535-octet connection window, how many `WINDOW_UPDATE` frames the client must send before 24 responses of 30,000 bytes can finish.

```scala
// file: Lab.scala
import scala.collection.mutable

// ===========================================================================
// STEP 1 - the workload and the model
// ===========================================================================
val N      = 24    // sub-resources the page pulls from one origin
val CONNS  = 6     // parallel HTTP/1.1 connections a browser opens per origin
val RTT    = 40    // ms for one round trip
val HUFF   = 0.8   // modelled Huffman cost factor on value octets (RFC 7541 App. B)
val FRAME  = 9     // bytes of fixed HTTP/2 frame header (RFC 9113 section 4.1)
val DYNMAX = 4096  // SETTINGS_HEADER_TABLE_SIZE initial value, bytes
val WINDOW = 65535 // initial flow-control window, octets (RFC 9113 section 5.2.1)
val BODY   = 30000 // bytes of response body per sub-resource

final case class Field(name: String, value: String)

def pathOf(i: Int): String = f"/assets/chunk-$i%02d.js"

val tailFields = List(
  Field("user-agent", "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)"),
  Field("accept", "*/*"),
  Field("accept-encoding", "gzip, deflate"),
  Field("cookie", "sid=3f9a1c7e5b2d4f80a6c1; cart=17; ab=blue")
)

def fieldsFor(i: Int): List[Field] =
  List(
    Field(":method", "GET"),
    Field(":scheme", "https"),
    Field(":authority", "shop.example.com"),
    Field(":path", pathOf(i))
  ) ++ tailFields

// the same request written out as HTTP/1.1 text
val h1Headers = List(
  ("Host", "shop.example.com"),
  ("User-Agent", "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)"),
  ("Accept", "*/*"),
  ("Accept-Encoding", "gzip, deflate"),
  ("Cookie", "sid=3f9a1c7e5b2d4f80a6c1; cart=17; ab=blue")
)

def h1Bytes(i: Int): Int =
  val requestLine = s"GET ${pathOf(i)} HTTP/1.1\r\n".length
  val headerLines = h1Headers.map((n, v) => n.length + 2 + v.length + 2).sum
  requestLine + headerLines + 2

// ===========================================================================
// STEP 2 - HPACK: static table, dynamic table, Huffman
// ===========================================================================
// RFC 7541 Appendix A has 61 static entries, so dynamic indices start at 62.
val staticExact: Map[(String, String), Int] = Map(
  (":method", "GET") -> 2,
  (":scheme", "https") -> 7,
  ("accept-encoding", "gzip, deflate") -> 16
)
val staticName: Map[String, Int] = Map(
  ":authority" -> 1, ":path" -> 4, "accept" -> 19, "cookie" -> 32, "user-agent" -> 58
)

val dyn = mutable.ArrayBuffer.empty[Field] // position 0 = newest = HPACK index 62
def entrySize(f: Field): Int = f.name.length + f.value.length + 32 // RFC 7541 4.1
def dynSize: Int = dyn.map(entrySize).sum
def dynIndex(f: Field): Option[Int] =
  val i = dyn.indexWhere(x => x.name == f.name && x.value == f.value)
  if i >= 0 then Some(62 + i) else None
def dynInsert(f: Field): Unit =
  dyn.prepend(f)
  while dynSize > DYNMAX && dyn.nonEmpty do dyn.remove(dyn.length - 1)

def huff(s: String): Int = math.ceil(s.length * HUFF).toInt

/** encoded octets, and how the field line was represented */
def encode(f: Field, intoTable: Boolean): (Int, String) =
  staticExact.get((f.name, f.value)) match
    case Some(i) => (1, s"indexed, static $i")
    case None =>
      dynIndex(f) match
        case Some(i) => (1, s"indexed, dynamic $i")
        case None =>
          val ni = staticName.getOrElse(f.name, 0)
          val bytes = 1 + 1 + huff(f.value)
          val how =
            if intoTable then s"literal+index, name $ni, value ${huff(f.value)}B"
            else s"literal, no index, name $ni, value ${huff(f.value)}B"
          if intoTable then dynInsert(f)
          (bytes, how)

@main def lab(): Unit =
  println("=== STEP 1 - the workload =========================================")
  println(s"page pulls N=$N sub-resources from one origin; RTT=$RTT ms")
  println(s"HTTP/1.1: $CONNS connections, 1 outstanding request each (no pipelining)")
  println(s"HTTP/2:   1 connection, $N interleaved streams, HPACK on the headers")
  println(s"model: Huffman costs ${math.round(HUFF * 100)}% of value octets;" +
    s" frame header = $FRAME B; dynamic table = $DYNMAX B")
  println(s"one HTTP/1.1 request as text = ${h1Bytes(1)} B (request line + 5 headers + CRLF)")
  println()

  println("=== STEP 2 - header bytes per request =============================")
  println("field-by-field, request 1 (cold HPACK tables):")
  var h2First = 0
  for f <- fieldsFor(1) do
    val (b, how) = encode(f, intoTable = f.name != ":path")
    h2First += b
    println(f"  ${f.name}%-16s ${b}%3d B  $how")
  println(f"  request 1 field block = $h2First%3d B + $FRAME B frame header" +
    f" = ${h2First + FRAME}%3d B   (HTTP/1.1: ${h1Bytes(1)}%3d B)")
  println(s"  dynamic table now holds ${dyn.length} entries, $dynSize of $DYNMAX B")
  println()
  println("field-by-field, request 2 (warm HPACK tables):")
  var h2Second = 0
  for f <- fieldsFor(2) do
    val (b, how) = encode(f, intoTable = f.name != ":path")
    h2Second += b
    println(f"  ${f.name}%-16s ${b}%3d B  $how")
  println(f"  request 2 field block = $h2Second%3d B + $FRAME B frame header" +
    f" = ${h2Second + FRAME}%3d B   (HTTP/1.1: ${h1Bytes(2)}%3d B)")
  println()

  // replay all N requests on a fresh encoder to get the cumulative totals
  dyn.clear()
  println(" req  stream  h1conn   h1 B   h2 B   h1 cum   h2 cum")
  var h1Cum = 0
  var h2Cum = 0
  for i <- 1 to N do
    val bytes = fieldsFor(i).map(f => encode(f, intoTable = f.name != ":path")._1).sum + FRAME
    h1Cum += h1Bytes(i)
    h2Cum += bytes
    println(f"$i%4d  ${2 * i - 1}%6d  ${(i - 1) % CONNS + 1}%6d  ${h1Bytes(i)}%5d  $bytes%5d  $h1Cum%7d  $h2Cum%7d")
  println(f"TOTAL request headers: HTTP/1.1 $h1Cum B, HTTP/2 + HPACK $h2Cum B," +
    f" saving ${100.0 * (h1Cum - h2Cum) / h1Cum}%.1f%%, ratio ${h1Cum.toDouble / h2Cum}%.2fx")
  println()

  println("=== STEP 3 - round trips to get all requests out ==================")
  val h1Rounds = math.ceil(N.toDouble / CONNS).toInt
  val h2Rounds = 1
  val setup = 2 // 1 RTT TCP handshake + 1 RTT TLS 1.3; connections open in parallel
  println(f"HTTP/1.1: ceil($N / $CONNS) = $h1Rounds request rounds" +
    f" + $setup RTT setup = ${(h1Rounds + setup) * RTT}%4d ms")
  println(f"HTTP/2:   $N streams interleaved = $h2Rounds request round" +
    f" + $setup RTT setup = ${(h2Rounds + setup) * RTT}%4d ms")
  println(f"HTTP/1.1 also pays $CONNS handshakes and $CONNS congestion windows;" +
    f" HTTP/2 pays 1 of each")
  println()

  println("=== STEP 4 - one lost TCP segment =================================")
  val lossConn = 3
  val h1Stalled = (1 to N).filter(i => (i - 1) % CONNS + 1 == lossConn)
  println("a single segment is dropped once every request is in flight")
  println(f"HTTP/1.1: loss on connection $lossConn stalls requests ${h1Stalled.mkString(",")}")
  println(f"          ${h1Stalled.size}%2d of $N streams stall for 1 RTT" +
    f" = ${h1Stalled.size * RTT}%4d stream-ms lost")
  println(f"HTTP/2:   loss on the one connection stalls streams 1..${2 * N - 1} (all odd ids)")
  println(f"          $N%2d of $N streams stall for 1 RTT" +
    f" = ${N * RTT}%4d stream-ms lost")
  println(f"page completion: HTTP/1.1 ${(h1Rounds + setup) * RTT + RTT}%4d ms," +
    f" HTTP/2 ${(h2Rounds + setup) * RTT + RTT}%4d ms")
  println()

  println("=== STEP 5 - the connection flow-control window ===================")
  val totalBody = N * BODY
  val updates = math.ceil((totalBody - WINDOW).toDouble / WINDOW).toInt
  println(f"$N responses x $BODY B = $totalBody B of DATA to deliver")
  println(f"initial connection window = $WINDOW B, so the client must send at least")
  println(f"ceil(($totalBody - $WINDOW) / $WINDOW) = $updates WINDOW_UPDATE frames")
  println(f"a client that never updates the window moves only $WINDOW B" +
    f" = ${100.0 * WINDOW / totalBody}%.1f%% of the page")
```

```text
=== STEP 1 - the workload =========================================
page pulls N=24 sub-resources from one origin; RTT=40 ms
HTTP/1.1: 6 connections, 1 outstanding request each (no pipelining)
HTTP/2:   1 connection, 24 interleaved streams, HPACK on the headers
model: Huffman costs 80% of value octets; frame header = 9 B; dynamic table = 4096 B
one HTTP/1.1 request as text = 218 B (request line + 5 headers + CRLF)

=== STEP 2 - header bytes per request =============================
field-by-field, request 1 (cold HPACK tables):
  :method            1 B  indexed, static 2
  :scheme            1 B  indexed, static 7
  :authority        15 B  literal+index, name 1, value 13B
  :path             18 B  literal, no index, name 4, value 16B
  user-agent        40 B  literal+index, name 58, value 38B
  accept             5 B  literal+index, name 19, value 3B
  accept-encoding    1 B  indexed, static 16
  cookie            36 B  literal+index, name 32, value 34B
  request 1 field block = 117 B + 9 B frame header = 126 B   (HTTP/1.1: 218 B)
  dynamic table now holds 4 entries, 268 of 4096 B

field-by-field, request 2 (warm HPACK tables):
  :method            1 B  indexed, static 2
  :scheme            1 B  indexed, static 7
  :authority         1 B  indexed, dynamic 65
  :path             18 B  literal, no index, name 4, value 16B
  user-agent         1 B  indexed, dynamic 64
  accept             1 B  indexed, dynamic 63
  accept-encoding    1 B  indexed, static 16
  cookie             1 B  indexed, dynamic 62
  request 2 field block =  25 B + 9 B frame header =  34 B   (HTTP/1.1: 218 B)

 req  stream  h1conn   h1 B   h2 B   h1 cum   h2 cum
   1       1       1    218    126      218      126
   2       3       2    218     34      436      160
   3       5       3    218     34      654      194
   4       7       4    218     34      872      228
   5       9       5    218     34     1090      262
   6      11       6    218     34     1308      296
   7      13       1    218     34     1526      330
   8      15       2    218     34     1744      364
   9      17       3    218     34     1962      398
  10      19       4    218     34     2180      432
  11      21       5    218     34     2398      466
  12      23       6    218     34     2616      500
  13      25       1    218     34     2834      534
  14      27       2    218     34     3052      568
  15      29       3    218     34     3270      602
  16      31       4    218     34     3488      636
  17      33       5    218     34     3706      670
  18      35       6    218     34     3924      704
  19      37       1    218     34     4142      738
  20      39       2    218     34     4360      772
  21      41       3    218     34     4578      806
  22      43       4    218     34     4796      840
  23      45       5    218     34     5014      874
  24      47       6    218     34     5232      908
TOTAL request headers: HTTP/1.1 5232 B, HTTP/2 + HPACK 908 B, saving 82.6%, ratio 5.76x

=== STEP 3 - round trips to get all requests out ==================
HTTP/1.1: ceil(24 / 6) = 4 request rounds + 2 RTT setup =  240 ms
HTTP/2:   24 streams interleaved = 1 request round + 2 RTT setup =  120 ms
HTTP/1.1 also pays 6 handshakes and 6 congestion windows; HTTP/2 pays 1 of each

=== STEP 4 - one lost TCP segment =================================
a single segment is dropped once every request is in flight
HTTP/1.1: loss on connection 3 stalls requests 3,9,15,21
           4 of 24 streams stall for 1 RTT =  160 stream-ms lost
HTTP/2:   loss on the one connection stalls streams 1..47 (all odd ids)
          24 of 24 streams stall for 1 RTT =  960 stream-ms lost
page completion: HTTP/1.1  280 ms, HTTP/2  160 ms

=== STEP 5 - the connection flow-control window ===================
24 responses x 30000 B = 720000 B of DATA to deliver
initial connection window = 65535 B, so the client must send at least
ceil((720000 - 65535) / 65535) = 10 WINDOW_UPDATE frames
a client that never updates the window moves only 65535 B = 9.1% of the page
```

### Step 6 — the same thing against a real server, on your Mac
These commands observe a live HTTP/2 endpoint. I could not run them for you: the course container has no outbound network, so there is no real output to paste — run them yourself and compare the shapes with the simulation above.

```bash
brew install nghttp2
curl -v --http2 -o /dev/null https://nghttp2.org/          # look for the ALPN line: h2
curl -s -o /dev/null -w '%{http_version}\n' --http1.1 https://nghttp2.org/
curl -s -o /dev/null -w '%{http_version}\n' --http2    https://nghttp2.org/
nghttp -nv https://nghttp2.org/      # SETTINGS, HEADERS, DATA frames with stream ids
h2load -n 20 -c 1 -m 10 https://nghttp2.org/   # reports header "space savings" from HPACK
```

Expect `nghttp -nv` to show `SETTINGS` first, then `HEADERS` on stream 1 and `DATA` frames whose `stream_id` values are odd and interleaved once more than one request is in flight; `h2load` prints a "space savings" percentage for request and response headers, which is the real-world version of the 82.6 % the lab computed.

### Reading the output

**Block 1 — the model.** `218 B` is the HTTP/1.1 request as text; it never shrinks, because HTTP/1.1 has no header compression at all. The three printed assumptions are the only places the simulation is not exact arithmetic: a flat 80 % Huffman cost, a 9-byte frame header, and a 4,096-byte dynamic table.

**Block 2 — field by field.** Each line is one HPACK field line: its name, the octets it costs, and the representation chosen. `indexed, static N` is a one-byte reference into the spec's own table; `indexed, dynamic N` is a one-byte reference into this connection's table; `literal+index` costs a name-index byte, a length byte and the Huffman-coded value, and adds the entry to the dynamic table; `literal, no index` costs the same but adds nothing. Lower is better.

| field | request 1 | request 2 | why |
|---|---|---|---|
| `:method GET` | 1 B | 1 B | exact match, static index 2 |
| `:scheme https` | 1 B | 1 B | exact match, static index 7 |
| `:authority` | 15 B | 1 B | literal once, then dynamic index 65 |
| `:path` | 18 B | 18 B | unique per request, never indexed |
| `user-agent` | 40 B | 1 B | literal once, then dynamic index 64 |
| `accept` | 5 B | 1 B | literal once, then dynamic index 63 |
| `accept-encoding` | 1 B | 1 B | exact match, static index 16 |
| `cookie` | 36 B | 1 B | literal once, then dynamic index 62 |
| **field block** | **117 B** | **25 B** | + 9 B frame header = 126 B / 34 B |

Trace the `cookie` line with digits. Its value is 42 characters; the model charges Huffman `ceil(42 × 0.8) = ceil(33.6) = 34` octets, plus one byte for the indexed-name prefix (`cookie` is static name 32) and one length byte: `1 + 1 + 34 = 36 B`. The dynamic-table entry it creates costs `len("cookie") + len(value) + 32 = 6 + 42 + 32 = 80 B` (RFC 7541 §4.1), and the four entries created by request 1 total 268 B of the 4,096 B table — so nothing is ever evicted here, and every later request pays one byte. In HTTP/1.1 text that same field is `"Cookie" + ": " + value + CRLF = 6 + 2 + 42 + 2 = 52 B`, every single time.

**Verdict:** request 1 costs 126 B against HTTP/1.1's 218 B; request 2 costs 34 B against the same 218 B. Across all 24 requests that is 908 B versus 5,232 B — an 82.6 % saving, a factor of 5.76 — and the saving grows with every additional request on the connection, which is Figure 3's flattening orange line.

**Block 3 — round trips.** `rounds` is how many times the client must wait a full RTT before it can even ask for the next batch. Lower is better.

| scheme | setup | request rounds | time to all requests sent |
|---|---|---|---|
| HTTP/1.1, 6 connections | 2 RTT = 80 ms | `ceil(24/6) = 4` = 160 ms | 240 ms |
| HTTP/2, 1 connection | 2 RTT = 80 ms | 1 = 40 ms | 120 ms |

**Verdict:** the multiplexed connection gets all 24 requests out in one round trip instead of four — 120 ms against 240 ms — and it pays one handshake and warms one congestion window instead of six.

**Block 4 — the lost segment.** `streams stalled` is how many in-flight messages pause for the retransmission; `stream-ms lost` is that count times the RTT. Lower is better, and the two layouts differ by 6×.

| layout | streams stalled | stream-ms lost | page completion with the loss |
|---|---|---|---|
| HTTP/1.1, 6 connections | 4 of 24 (requests 3, 9, 15, 21) | 160 | 280 ms |
| HTTP/2, 1 connection | 24 of 24 (streams 1…47) | 960 | 160 ms |

The arithmetic: requests are dealt round-robin, so connection 3 carries requests where `(i − 1) mod 6 + 1 = 3`, i.e. i = 3, 9, 15, 21 — `24 / 6 = 4` of them, `4 × 40 = 160` stream-ms. On HTTP/2 every stream shares one byte stream, so all 24 pause: `24 × 40 = 960` stream-ms, exactly `960 / 160 = 6×` worse, which is the same 6 as the connection count.

**Verdict:** HTTP/2 still finishes the page sooner (160 ms against 280 ms) because it saved three round trips up front, but it spreads the damage of a single loss over every stream instead of a sixth of them — and that ratio gets worse, not better, as the number of concurrent streams on the connection grows.

**Block 5 — flow control.** `WINDOW_UPDATE` count is the minimum number of credit frames the receiver must send. Higher is not worse here; it is simply the bookkeeping the default window forces. `(720000 − 65535) / 65535 = 9.98…`, rounded up to 10, and a client that never sends one moves `65535 / 720000 = 9.1 %` of the page before everything stops.

**Verdict:** the default 65,535-octet connection window is small relative to a real page or a streaming RPC; tuning it (and the per-stream window) is a routine HTTP/2 client setting, and a client that forgets to update it looks like a network problem that no packet capture explains.

### Cause → consequence

1. **Cause.** HTTP/1.1 identifies responses by their order on the connection, so one connection can carry one request at a time; HTTP/2 tags every frame with a stream identifier in a fixed 9-octet header (RFC 9113 §4.1), so one connection can carry many.
2. **Mechanism.** Tagged frames let the sender interleave and the receiver demultiplex, which removes the HTTP-level queue (4 round trips → 1) and lets header state be shared across all requests on the connection (5,232 B → 908 B). But the frames still travel inside one TCP byte stream, which the kernel delivers strictly in order and which knows nothing about streams.
3. **Consequence.** A single lost segment stalls every stream on the connection — 24 of 24 in the lab, against 4 of 24 when the same work is spread over six connections — and the gap scales with how much you multiplex. No HTTP/2 implementation can fix this, because the reassembly happens below it.
4. **What it means in practice.** For your Scala services: a gRPC or Akka HTTP client holds one long-lived HTTP/2 connection per origin, so (a) put a layer-7 proxy or client-side balancing in front of a pool of pods, because a layer-4 balancer will pin every RPC to one backend; (b) expect correlated latency — one loss pauses every in-flight RPC on that connection, so your p99 is a property of the connection, not of the request; (c) when throughput plateaus with an idle network, read `SETTINGS_MAX_CONCURRENT_STREAMS` and the flow-control windows before blaming the application; and (d) on lossy paths — mobile, cross-region — this is the exact pain HTTP/3 was built to remove, which is the next rung.

## Self-check
1. A colleague proposes "fixing" HTTP/1.1 latency by turning on pipelining instead of migrating to HTTP/2. What does pipelining actually change, and what does it not? <details><summary>Answer</summary>Pipelining lets the client send request N+1 before response N has arrived, so it removes the round trip spent waiting to *ask*. It does not change response ordering: HTTP/1.1 responses carry no request identifier, so they must come back in the order the requests were sent, and a slow first response still blocks every response behind it on that connection. You keep the head-of-line blocking and add the risk that an intermediary reorders or mishandles the pipelined requests — which is why browsers never enabled it by default. HTTP/2 fixes it properly by putting a stream identifier in every frame header, so responses may come back interleaved and in any order.</details>
2. Why did HTTP/2 get a purpose-built header format (HPACK) rather than simply running DEFLATE over the header block, and what does that design still require you to be careful about? <details><summary>Answer</summary>Running a general compressor over a block that mixes attacker-controlled text with a secret leaks the secret: the compressed length tells the attacker whether their guess matched, so they can recover a session cookie byte by byte. That is the CRIME attack, and it is the motivation RFC 7541 §1.1 gives for HPACK. HPACK replaces the adaptive compressor with a 61-entry static table (Appendix A), a per-connection dynamic table addressed from index 62 upwards, and a fixed Huffman code (Appendix B), so a repeated field line costs one byte without any length-dependent matching against a sliding window. The care that remains: the dynamic table is still shared state, so a value an attacker can influence must be sent as a literal that is never added to the table (RFC 7541 §6.2.3, §7.1) — in the lab, `:path` is encoded as a literal with no table insert for the same reason, since every path is unique anyway.</details>
3. Your gRPC service behind a Kubernetes `ClusterIP` Service shows one pod at 90 % CPU and nine pods idle, and its p99 latency spikes for all callers at the same instants. Explain both symptoms from this lesson, and name a fix for each. <details><summary>Answer</summary>Both come from "one long-lived HTTP/2 connection per origin". The imbalance: a layer-4 Service balances *connections*, and each client opens exactly one, so every RPC from that client lands on whichever pod won the connection; the fix is a layer-7 proxy that terminates HTTP/2 and spreads requests (Envoy, an ingress with gRPC support, a service mesh), or client-side load balancing that resolves all endpoints and deliberately opens several connections. The correlated spikes: every RPC is a stream on that one TCP connection, so a single lost segment stalls all of them until the retransmission — the lab's 24-of-24 case — and the p99 becomes a property of the connection rather than of any request. Fixes are to reduce the blast radius (several connections per origin), to tune the HTTP/2 flow-control windows and `SETTINGS_MAX_CONCURRENT_STREAMS` so stalls are not also queueing, and, on lossy paths, to move to HTTP/3 over QUIC, where each stream has its own delivery order.</details>

## Sources
- [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html) — IETF, June 2022. Supplied the frame layout replicated in Figure 2 (§4.1, "All frames begin with a fixed 9-octet header followed by a variable-length frame payload"), the stream and ordering rules quoted in "Frames, streams and messages" (§5), per-stream and per-connection flow control and the 65,535-octet initial window (§5.2.1, §5.2.2), the stateful field compression and discrete field blocks (§4.3, §4.3.1, including `SETTINGS_HEADER_TABLE_SIZE` at 4,096 bytes), `SETTINGS_MAX_CONCURRENT_STREAMS` (§5.1.2) and connection reuse with `421 Misdirected Request` (§9.1.1) (accessed 2026-12-02).
- [RFC 7541: HPACK — Header Compression for HTTP/2](https://www.rfc-editor.org/rfc/rfc7541.html) — IETF, May 2015. Supplied the CRIME motivation for a purpose-built format (§1.1), the 61-entry static table and the indices used in the lab (Appendix A), the Huffman code (Appendix B), the dynamic-table entry size of name + value + 32 octets (§4.1) and the "never indexed" guidance for attacker-influenced values (§6.2.3, §7.1) (accessed 2026-12-02).
- [High Performance Browser Networking, ch. 12 "HTTP/2"](https://hpbn.co/http2/) — Ilya Grigorik, O'Reilly. Supplied the framing vocabulary used in "Frames, streams and messages" ("Streams, Messages, and Frames") and the account of why pipelining was not the answer and one connection per origin was ("Design and Technical Goals") (accessed 2026-12-02).
- [HTTP/2 vs. HTTP/1.1 (Cloudflare Learning Center)](https://www.cloudflare.com/learning/performance/http2-vs-http1.1/) — Cloudflare, undated Learning Center page. Supplied the two verbatim passages quoted above, naming interleaved delivery "multiplexing" and stating the overall performance verdict (accessed 2026-12-02).
- Related in your knowledge base: `10-networking/` is where this lesson files once you mark it passed, alongside the TLS and congestion-control rungs it builds on.

## Next on this track
Next on Networking, modern: **HTTP/3 and QUIC: why UDP, 0-RTT, connection migration** (rung 7 of 16, Intermediate).
