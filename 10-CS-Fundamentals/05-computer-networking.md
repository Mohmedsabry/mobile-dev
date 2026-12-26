# Computer Networking

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** Phase 5 file 01 (HTTP from the client side)

## Why it matters

Phase 5 covered HTTP from the app's point of view. This file goes **underneath**: IP, DNS, TCP,
TLS and QUIC. When a user says:
- "the app is slow at the hospital",
- "it fails only on mobile data",
- "the first request takes 3 seconds",

the answer is usually at these layers: DNS latency, TCP slow start, TLS handshakes, NAT timeouts,
or radio state transitions.

---

## 1. Layered models

| OSI layer | TCP/IP layer | Protocols | What it does |
|---|---|---|---|
| 7 Application | Application | HTTP, DNS, TLS*, WebSocket, gRPC | app semantics |
| 6 Presentation | ↑ | (encoding, encryption: TLS often placed here) | |
| 5 Session | ↑ | | |
| 4 Transport | Transport | **TCP**, **UDP**, **QUIC** (over UDP) | end-to-end delivery between ports |
| 3 Network | Internet | **IP** (v4/v6), ICMP | routing packets between hosts across networks |
| 2 Data link | Link | Ethernet, Wi-Fi (802.11), cellular (LTE/5G NR) | frames on a local link, MAC addresses |
| 1 Physical | ↑ | radio, copper, fiber | bits |

**Encapsulation:** your JSON → HTTP message → TLS records → TCP segments → IP packets → Wi-Fi
frames → radio waves. The receiver unwraps in reverse.

---

## 2. IP: addressing and routing

- **IPv4:** 32-bit addresses (`41.33.12.5`), about 4.3 billion. They were exhausted long ago, hence
  NAT.
- **IPv6:** 128-bit (`2001:db8::1`). No NAT needed, simpler headers. Mobile carriers widely use
  IPv6 (often **IPv6-only with NAT64/DNS64 or 464XLAT** to reach IPv4 servers). Your backend
  should support IPv6 (AAAA records), and never hard-code IPv4 literals in apps.
- **Routing:** each router forwards packets toward the destination based on its routing table.
  Packets of the same connection can take different paths. **BGP** connects autonomous systems
  (ISPs) on the internet.
- **MTU:** the maximum packet size (~1500 bytes on Ethernet, often less on mobile). Larger data is
  split into segments.
- **ICMP:** control messages (`ping`, `traceroute` use it).

### NAT (Network Address Translation)
A home router or **carrier-grade NAT (CGNAT)** maps many private addresses (`192.168.x.x`,
`10.x.x.x`) to one public IP, tracking connections by port.

Consequences for apps:
- **Inbound connections to phones aren't possible.** Servers can't call the device directly. That's
  why **push (FCM)** exists, and why WebRTC needs **STUN/TURN** (Phase 5, file 06).
- **NAT mapping timeouts:** idle TCP connections get silently dropped by NAT boxes (sometimes after
  30 s – 5 min on mobile carriers). Long-lived WebSockets need **heartbeats** (pings) to keep
  mappings alive and detect dead connections.

---

## 3. DNS: turning names into addresses

```
App → OS resolver (cache) → recursive resolver (ISP / 8.8.8.8 / 1.1.1.1)
      → root servers (".") → TLD servers (".com") → authoritative servers (medicaprof.com)
      ← A/AAAA record: api.medicaprof.com → 203.0.113.10 (TTL 300s)
```

- **Record types:** `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias), `MX` (mail), `TXT` (verification,
  SPF), `NS`, `SRV`, `HTTPS/SVCB` (advertise HTTP/3 and other parameters).
- **TTL:** how long resolvers cache the answer. A low TTL means faster failover but more lookups.
- **Cost on mobile:** a DNS lookup is a full round trip to a resolver (20–200+ ms on cellular).
  OkHttp caches connections, so reusing one client avoids repeated lookups.
- **Private DNS (DNS-over-TLS)** is built into Android 9+, and **DNS-over-HTTPS** is supported too.
  It encrypts queries.
- **Happy Eyeballs:** clients try IPv6 and IPv4 in parallel (slightly staggered) and use whichever
  connects first. OkHttp implements a version of it, which avoids long stalls on broken IPv6.
- **Failure modes:**
  - captive portals (hotel or hospital Wi-Fi intercepting DNS until login),
  - DNS-based blocking,
  - stale records after a server migration.

---

## 4. TCP: reliable byte streams

### The three-way handshake

```
Client                    Server
  │ ── SYN (seq=x) ─────────► │
  │ ◄── SYN-ACK (seq=y, ack=x+1)
  │ ── ACK (ack=y+1) ───────► │     → 1 RTT before any data
```

### What TCP guarantees
- **Reliable, ordered delivery:** sequence numbers, acknowledgments, retransmission of lost
  segments.
- **Flow control:** the receiver's **window** tells the sender how much it can accept.
- **Congestion control:** the sender limits the rate to avoid overwhelming the network.
  - **Slow start:** start with a small **congestion window** (~10 segments ≈ 14 KB) and double it
    every RTT until loss or a threshold. **A new connection can't use full bandwidth
    immediately.** That's one reason the first requests are slow, and why connection reuse
    matters.
  - On loss: reduce the window (Reno/CUBIC: multiplicative decrease). **BBR** (Google) models
    bandwidth and RTT instead of reacting to loss, which performs better on lossy mobile links.
- **Head-of-line (HOL) blocking:** a lost segment blocks **all later data** in the stream until
  it's retransmitted. With HTTP/2 over TCP, one lost packet stalls **all multiplexed requests**.
- **Connection teardown:** FIN/ACK. `TIME_WAIT` holds the port briefly. RST is an abrupt reset.

### UDP
- **No connection, no reliability, no ordering, no congestion control.** It's just datagrams with
  ports and a checksum.
- Used for:
  - DNS,
  - real-time media (WebRTC's RTP/SRTP: late data is useless, so don't retransmit),
  - games,
  - **QUIC** (which builds its own reliability on top).

---

## 5. TLS 1.3: secure channels

(Phase 8, file 03 covered the security side. Here's the networking side.)

```
Client                                         Server
  │ ClientHello (+ key_share, supported ciphers, SNI=api.medicaprof.com, ALPN=h2,http/1.1)
  │ ───────────────────────────────────────────► │
  │ ◄─ ServerHello (+ key_share) {EncryptedExtensions, Certificate, CertificateVerify, Finished}
  │ {Finished} + first HTTP request ────────────► │    → 1 RTT for TLS 1.3 (2 RTT in TLS 1.2)
```

- **SNI (Server Name Indication):** the hostname, sent so one IP can serve many certificates. It's
  visible in plaintext unless **ECH** (Encrypted Client Hello) is used.
- **ALPN:** negotiates HTTP/2 vs HTTP/1.1 during the handshake.
- **Session resumption / 0-RTT:** reconnecting clients can send data immediately with a PSK. 0-RTT
  data is **replayable**, so only use it for idempotent requests.
- **Certificates and chains of trust:**
  - the server sends a leaf certificate + intermediates,
  - the client builds a chain to a **root CA** in its trust store,
  - it checks signatures, validity dates, hostname (SAN), revocation (OCSP stapling, CRLs), and
    **Certificate Transparency** logs.
- **Cost on a fresh connection:**
  - DNS (1 RTT),
  - TCP (1 RTT),
  - TLS 1.3 (1 RTT),
  - then the HTTP request (1 RTT).
  - That's **≈ 4 RTTs**. At 150 ms mobile RTT, that's **600 ms before the first response byte**,
    plus slow start for large responses.

---

## 6. HTTP/2 and HTTP/3 over QUIC

### HTTP/2
- **One TCP connection, many multiplexed streams** (requests and responses interleaved as frames).
- **HPACK** header compression (repeated headers like `Authorization` and `User-Agent` become tiny).
- Stream priorities, server push (deprecated in practice, and removed from browsers).
- **Problem:** TCP-level HOL blocking. A lost packet stalls every stream.

### HTTP/3 and QUIC
- **QUIC** is a transport over **UDP** with **built-in TLS 1.3**, **independent streams** (loss in
  one stream doesn't block the others), and its own congestion control (userspace, evolves fast).
- **Handshake:** transport + crypto combined → **1 RTT** for new connections, **0-RTT** on
  resumption.
- **Connection migration:** connections are identified by a **connection ID**, not the IP/port
  4-tuple. When a phone moves **Wi-Fi → 4G** (new IP), the QUIC connection **survives**. TCP
  connections would die and need a new handshake. That's a big deal for mobile.
- **Adoption:**
  - Google, YouTube, Meta, Cloudflare and most CDNs serve HTTP/3,
  - on Android, **Cronet** (Chrome's network stack, available as a library or via Google Play
    Services) supports QUIC/HTTP/3,
  - OkHttp doesn't support HTTP/3 natively (as of this writing, check current status).
  - Servers advertise HTTP/3 with the `Alt-Svc` header or DNS HTTPS records.
- Some networks block UDP. Clients fall back to TCP (HTTP/2).

---

## 7. CDNs, load balancers and the path to your backend

```
Phone ─► (cellular/Wi-Fi) ─► carrier/ISP ─► internet ─► CDN edge (PoP near the user)
      ─► (cache hit? serve) else ─► origin load balancer ─► API servers ─► DB
```

- **CDN (Content Delivery Network):** edge servers worldwide (Cloudflare, CloudFront, Fastly,
  Akamai). They:
  - cache static assets (doctor photos, app config),
  - **terminate TLS close to the user** (a shorter RTT for handshakes),
  - absorb DDoS,
  - can cache API responses with proper `Cache-Control`.
  - For users in Egypt, a nearby PoP vs a server in Frankfurt or Virginia can cut 50–150 ms per
    RTT.
- **Load balancers:**
  - **L4** (TCP/UDP, by IP/port: fast, protocol-agnostic),
  - **L7** (HTTP-aware: routes by path or header, terminates TLS, adds `X-Forwarded-For`, does
    health checks, sticky sessions). Examples: AWS ALB/NLB, GCP Load Balancing, Nginx/Envoy/HAProxy.
  - Algorithms: round robin, least connections, consistent hashing (Phase 13).
- **Reverse proxies / API gateways:** auth, rate limiting, request IDs, routing to microservices
  (Phase 11, 12).

---

## 8. Mobile network realities

### Latency and bandwidth
| Network | Typical RTT | Notes |
|---|---|---|
| Wi-Fi (good) | 10–40 ms | but shared, and congested in hospitals and cafes |
| 5G | 10–30 ms | varies widely |
| 4G/LTE | 30–100 ms | |
| 3G | 100–500 ms | still present in some areas |
| 2G/EDGE | 300–1000 ms | rural fallback |

**Latency matters more than bandwidth** for API-heavy apps: many small requests are dominated by
RTTs. Reduce round trips:
- connection reuse,
- HTTP/2 multiplexing,
- batching endpoints / BFF (Phase 11),
- caching,
- fewer sequential dependent calls.

### Radio Resource Control (RRC) states
A cellular modem has power states: **idle** (low power) → **connected/active** (high power).
Promotion from idle takes **tens to hundreds of ms** (adding latency to the first request after
idle), and after transfer the radio stays in high power for a **tail time** of several seconds.
Frequent small transfers (polling, analytics pings) keep the radio awake, which drains battery
(Phase 5, file 06). **Batch** network work and **prefetch** wisely.

### Network switching and offline
- Wi-Fi ↔ cellular switches change the IP, killing TCP connections (QUIC migrates).
- Use **`ConnectivityManager.NetworkCallback`** to react to network changes (reconnect sockets,
  trigger sync). Use `NetworkCapabilities` (`NET_CAPABILITY_VALIDATED` = actually reaches the
  internet, `NOT_METERED`).
- **Captive portals:** connected to Wi-Fi with no internet until login. Requests hang or return
  the portal's HTML (breaking JSON parsing). Check `VALIDATED`, and handle unexpected content
  types.
- **Metered networks and Data Saver:** respect `ConnectivityManager.isActiveNetworkMetered` and
  `RESTRICT_BACKGROUND_STATUS`, and defer big downloads to Wi-Fi with WorkManager constraints
  (`NetworkType.UNMETERED`).

### Tools
- **Wireshark / tcpdump:** packet capture (on an emulator: `emulator -tcpdump file.pcap`, or
  capture on your computer's hotspot interface). See DNS, the TCP handshake, TLS ClientHello
  (SNI), and the encrypted records.
- **OkHttp `EventListener`:** per-call timings (DNS, connect, secure connect, request, response,
  TTFB) inside the app (Phase 5, file 02).
- **Chrome DevTools-like timing** in proxies (Charles/Proxyman) for per-request phase timings.
- `ping`, `traceroute`/`mtr`, `dig`/`nslookup`, `curl -w` with timing variables:

```bash
curl -o /dev/null -s -w "dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}\n" https://api.medicaprof.com/health
```

---

## Pitfalls

1. A new HTTP client or connection per request (repeated DNS + TCP + TLS + slow start).
2. Many sequential dependent API calls on screen load.
3. Assuming IPv4, or hard-coding IP addresses.
4. Long-lived sockets without heartbeats (silent NAT drops).
5. Treating "connected to Wi-Fi" as "online" (captive portals).
6. Polling and chatty analytics keeping the radio awake.
7. Ignoring metered networks for large downloads.
8. Diagnosing "slow" without phase-level timings (DNS vs TLS vs server).

---

## Interview questions

1. Walk through everything that happens when the app calls `https://api.medicaprof.com/doctors`.
2. What's the difference between TCP and UDP? Why is QUIC built on UDP?
3. What's TCP slow start, and why does it make first requests slower?
4. What's head-of-line blocking? How do HTTP/2 and HTTP/3 differ here?
5. How does DNS resolution work? What does TTL control?
6. Why can't a server open a connection to a phone directly?
7. What's connection migration, and why does it matter for mobile?
8. What does a CDN do for an API-heavy app?
9. What are radio states, and how do they affect battery and latency?
10. How would you explain to a junior why the first request is slower than the second?

---

## Exercises

1. **Packet trace.** Capture a request from the emulator to your API with Wireshark/tcpdump.
   Annotate: DNS query and response, TCP handshake, TLS ClientHello (find SNI and ALPN),
   encrypted application data, FIN.
2. **Phase timings.** Add an OkHttp `EventListener` (debug) and measure DNS + connect + TLS + TTFB
   for the first and second request on Wi-Fi and throttled 3G. Explain the difference.
3. **Junior explanation.** Write a one-page explanation (in your notes) of why the first request
   is slower than the second (DNS cache, connection pool, TLS resumption, slow start, radio state).
4. **curl timings.** Use `curl -w` against your API from Cairo-region and a distant region (or a
   VPN). Compare with and without a CDN, if available.
5. **Network callbacks.** Implement a `ConnectivityObserver` flow (`callbackFlow` +
   `NetworkCallback`) exposing online/offline/validated/metered state, and use it to trigger sync
   and pause socket reconnects.

---

## Resources (with what you'll learn there)

### Books
- **High Performance Browser Networking** (Ilya Grigorik), **free online**: https://hpbn.co/
  - Latency vs bandwidth, TCP (slow start, HOL), UDP, TLS, **mobile networks** (RRC states,
    radio energy), HTTP/1.1–2, WebSocket, WebRTC. **The most relevant networking book for app
    developers. Read the TCP, TLS and mobile chapters.**
- **Computer Networking: A Top-Down Approach, 8th ed.** (Kurose & Ross) + free lectures:
  https://gaia.cs.umass.edu/kurose_ross/
  - A complete course from the application layer down, with Wireshark labs.
- **TCP/IP Illustrated, Vol. 1** (Stevens, Fall)
  - A packet-level reference for IP, TCP, UDP, DNS. Deep detail when you need it.

### Official documentation and specs
- **Android: Monitor connectivity status**: https://developer.android.com/develop/connectivity/network-ops/reading-network-state
  - NetworkCallback, NetworkCapabilities, validated vs connected, metered networks.
- **Android: Optimize network data usage / Data Saver**: https://developer.android.com/develop/connectivity/network-ops/data-saver
  - Respecting the background data restriction.
- **Cronet**: https://developer.android.com/develop/connectivity/cronet
  - Chrome's network stack for Android: HTTP/2, QUIC/HTTP/3, Brotli, and its OkHttp bridge.
- **RFC 9000 (QUIC)** and **RFC 9114 (HTTP/3)**: https://www.rfc-editor.org/rfc/rfc9000 and https://www.rfc-editor.org/rfc/rfc9114
  - Connection IDs, migration, streams, and loss recovery. Read the introductions.
- **RFC 8446 (TLS 1.3)**: https://www.rfc-editor.org/rfc/rfc8446
  - The handshake protocol, 0-RTT, and its anti-replay considerations.
- **Cloudflare Learning Center**: https://www.cloudflare.com/learning/
  - Excellent short explainers on DNS, CDNs, TLS, HTTP/3, load balancing, DDoS and BGP.

### Articles and tools (search by exact title)
- **"The Illustrated TLS 1.3 Connection"**: https://tls13.xargs.org/ and **"The Illustrated QUIC Connection"**: https://quic.xargs.org/
  - Byte-by-byte annotated handshakes. Remarkable for understanding.
- **"HTTP/3 explained"**, Daniel Stenberg (curl author), free: https://http3-explained.haxx.se/
  - Why QUIC and HTTP/3 exist, and how they differ from HTTP/2, in plain language.
- **"How DNS works"** (comic): https://howdns.works/
  - A fun, accurate visual explanation of DNS resolution.
- **"Taking a deeper look at HTTP/3 on mobile"**, Uber engineering blog ("Employing QUIC Protocol
  to Optimize Uber's App Performance")
  - Real tail-latency improvements from QUIC on mobile networks.
- **Wireshark User's Guide**: https://www.wireshark.org/docs/wsug_html_chunked/
  - Capturing and filtering (`dns`, `tcp.flags.syn==1`, `tls.handshake`).

---

## Checklist

- [ ] I can explain each layer and encapsulation
- [ ] I traced and annotated a real request
- [ ] I can explain slow start, HOL blocking and QUIC migration
- [ ] I measured request phase timings in my app
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
