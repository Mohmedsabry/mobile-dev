# Server-Side Memory: JVM in Containers, Caches and Databases

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** file 03 (GC), Phase 11 (backend), Phase 12 files 02 (Docker) and 03 (Kubernetes), Phase 12 file 04 (observability)

## Why it matters

The MedicaLab backend (Ktor or Spring Boot on the JVM, PostgreSQL, Redis) runs in **containers with
hard memory limits**. When a container goes over its limit, the kernel kills it: **`OOMKilled`,
exit code 137**, with no Java stack trace. Requests fail, and pods restart in loops.

Common causes:
- a JVM heap sized for the host, not the container,
- forgetting non-heap memory,
- unbounded caches,
- Netty direct buffers,
- loading a whole table into memory,
- a PostgreSQL `work_mem` that multiplies across connections.

Seniors size memory **end to end**: JVM heap + non-heap + container limit + database + cache, and
they monitor each one.

---

## 1. JVM process memory: more than the heap

| Area | What | Typical size / control |
|---|---|---|
| **Java heap** | your objects | `-Xmx` or `-XX:MaxRAMPercentage` |
| **Metaspace** | class metadata (Spring/Ktor + libraries: tens to hundreds of MB) | `-XX:MaxMetaspaceSize` (unlimited by default) |
| **Code cache** | JIT-compiled code | ~48–240 MB, `-XX:ReservedCodeCacheSize` |
| **Thread stacks** | about **1 MB reserved per platform thread** (`-Xss`) | 200 threads ≈ up to 200 MB (touched pages count) |
| **Direct / off-heap buffers** | `ByteBuffer.allocateDirect`, **Netty's pooled buffers** (Ktor Netty engine, gRPC, Reactor Netty) | `-XX:MaxDirectMemorySize` (defaults to the heap max) |
| **GC overhead** | remembered sets, marking bitmaps (G1, ZGC) | a few % to 10%+ of the heap |
| **Native libraries / malloc** | compression (zlib), TLS, JNI libs | varies; glibc malloc arenas can grow (`MALLOC_ARENA_MAX`) |

**Rule of thumb:** process RSS ≈ heap + **25–50% extra** for non-heap memory in a typical service.
Measure it (section 5).

**Native Memory Tracking:**

```bash
java -XX:NativeMemoryTracking=summary -jar medica-server.jar
jcmd <pid> VM.native_memory summary       # heap, class (metaspace), thread, code, GC, internal, other…
```

---

## 2. Sizing the JVM for containers

- Modern JDKs (10+) are **container-aware**: they read the cgroup memory limit.
- **Don't set `-Xmx` equal to the container limit.** Use a percentage:

```dockerfile
FROM eclipse-temurin:21-jre
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=70 -XX:InitialRAMPercentage=50 \
  -XX:+UseG1GC -XX:+ExitOnOutOfMemoryError -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/dumps -Xlog:gc*:file=/logs/gc.log:time,uptime:filecount=5,filesize=20m"
COPY build/libs/medica-server-all.jar /app/app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

- **`MaxRAMPercentage` 60–75%** leaves room for non-heap memory. Smaller containers need a **lower**
  percentage, because non-heap memory is relatively bigger.
- **`-XX:+ExitOnOutOfMemoryError`**: after a Java OOM, the JVM is in an unknown state. It's better
  to exit and let Kubernetes restart the pod than to limp along.
- **`HeapDumpOnOutOfMemoryError`** to a mounted volume. Heap dumps contain **PHI and secrets**, so
  restrict access and delete them after analysis.
- **Kubernetes:**
  - set the memory **request = limit** for predictable behavior (Guaranteed QoS for critical
    services),
  - watch for `OOMKilled` in `kubectl describe pod` and in the events,
  - container memory metrics: `container_memory_working_set_bytes` (what the OOM killer looks at).
- **Java OOM vs container OOMKilled:**
  - `java.lang.OutOfMemoryError: Java heap space` = the heap is full (in your logs).
  - `OOMKilled` (137) = the whole **process** exceeded the cgroup limit (non-heap memory, or `-Xmx`
    too high). No Java log line at all.

**Startup and footprint options:** Class Data Sharing (AppCDS), CRaC, and GraalVM Native Image
reduce startup time and memory (Native Image uses much less RSS, but has build constraints).
Useful for scale-to-zero services (Cloud Run, Phase 12 file 03).

---

## 3. Threads, virtual threads and coroutines

- **Platform threads** cost stack memory and kernel resources. Thread-per-request with a 500-thread
  pool costs a lot of memory.
- **Kotlin coroutines (Ktor)** and **Java 21 virtual threads** (Spring Boot with
  `spring.threads.virtual.enabled=true`) handle many concurrent requests with a few platform
  threads. Their stacks live on the heap and grow as needed.
- **Watch out:** virtual threads and coroutines make it easy to start **100,000 concurrent
  operations**, each holding a request body or a database row in memory. **Limit concurrency** with
  semaphores, connection pools and bounded queues (Phase 11 file 06).

---

## 4. Common server memory problems

| Problem | Example | Fix |
|---|---|---|
| **Unbounded in-memory cache** | `ConcurrentHashMap` cache of doctors' schedules that never evicts | **Caffeine** with `maximumSize` / `maximumWeight` + `expireAfterWrite`, or Redis |
| **Loading everything** | `SELECT * FROM appointments` into a `List` for an export | stream with a cursor/fetch size (JDBC `setFetchSize`, Exposed/jOOQ streaming), paginate, write the output as a stream |
| **Huge request/response bodies** | accepting a 200 MB upload into a `ByteArray` | streaming uploads to object storage (signed URLs, Phase 8 file 05), request size limits |
| **ThreadLocal leaks** | thread pool threads keep `ThreadLocal` values forever | clear them in `finally`, prefer coroutine context elements |
| **Classloader / metaspace leaks** | repeated redeploys in the same JVM, dynamic proxies or scripts generating classes | restart instead of hot redeploy, cap metaspace, find the generator |
| **Netty direct memory leaks** | `ByteBuf`s not released in custom handlers | `-Dio.netty.leakDetection.level=paranoid` in tests, release buffers (`ReferenceCountUtil.release`) |
| **Logging huge objects** | logging full payloads | log ids and sizes, never PHI |
| **Per-request big allocations** | building a 20 MB JSON in memory per request | streaming serialization, pagination |

---

## 5. Observability for memory

- **JVM metrics** (Micrometer/OpenTelemetry, Phase 12 file 04):
  - `jvm.memory.used` by area (heap, non-heap, per pool),
  - `jvm.gc.pause` and GC time %,
  - `jvm.buffer.memory.used` (direct buffers),
  - thread count.
- **Container metrics:** working set vs limit. Alert at about 85–90% of the limit.
- **The leak signal:** heap **after GC** (the "floor") that keeps rising over hours, independent of
  traffic.
- **Tools:**
  - `jcmd <pid> GC.heap_info`, `jcmd <pid> GC.class_histogram` (a quick top-classes list),
  - `jcmd <pid> GC.heap_dump /dumps/x.hprof`, then **Eclipse MAT** (file 05),
  - **JDK Flight Recorder (JFR)** for allocation profiling in production at low overhead
    (`jcmd <pid> JFR.start duration=60s filename=rec.jfr`), viewed in JDK Mission Control,
  - **async-profiler** in allocation mode for flame graphs.
- **Load testing** (k6, Gatling) with realistic data volumes. Watch the heap floor, the GC time and
  the RSS during a 1-hour soak test.

---

## 6. Redis memory

- Redis keeps **all data in RAM**. Set `maxmemory` and an **eviction policy**:
  - `allkeys-lru` / `allkeys-lfu`: a pure cache, evict any key.
  - `volatile-lru` / `volatile-ttl`: evict only keys with a TTL.
  - `noeviction`: writes fail when memory is full. Use it for data you must not lose (but then Redis
    is a database, so plan persistence).
- **Always set TTLs** on cache keys. Avoid **big keys** (one hash with a million fields). Use
  `MEMORY USAGE key`, `redis-cli --bigkeys` and `INFO memory` (`used_memory`, fragmentation ratio).
- Memory fragmentation and fork-based persistence (RDB/AOF rewrite uses copy-on-write) can need up
  to **2×** memory during a snapshot. Leave headroom.

---

## 7. PostgreSQL memory

| Setting | Meaning | Typical starting point |
|---|---|---|
| `shared_buffers` | Postgres's own page cache | ~25% of RAM |
| `effective_cache_size` | a **hint** for the planner (OS cache + shared buffers) | ~50–75% of RAM |
| `work_mem` | memory **per sort/hash operation, per query node, per connection** | small (4–64 MB). It **multiplies**: 200 connections × 3 sorts × 32 MB = 19 GB! |
| `maintenance_work_mem` | VACUUM, CREATE INDEX | larger (256 MB–1 GB) |
| connections | each backend process uses several MB | keep connections low, use **PgBouncer** / HikariCP pools |

- Queries that spill to disk (`EXPLAIN (ANALYZE, BUFFERS)` shows "Sort Method: external merge") may
  need more `work_mem` **for that query only** (`SET LOCAL work_mem`), not globally.
- **Connection pools:** your app's pool size × number of pods = total connections. Kubernetes
  autoscaling can exhaust the database's memory and connection slots (Phase 11 file 04).
- Managed databases (Cloud SQL, RDS) choose defaults by instance size. Still check `work_mem` and
  connection counts.

---

## Pitfalls

- `-Xmx` = the container limit, so the container gets `OOMKilled`.
- Ignoring metaspace, thread stacks and direct buffers.
- Unbounded caches (`HashMap` caches, Redis keys without TTL).
- Loading whole tables or whole files into memory.
- Unlimited concurrency with coroutines or virtual threads.
- Continuing after `OutOfMemoryError` instead of exiting.
- Heap dumps with PHI left on shared disks.
- Large global `work_mem` with many connections.
- Autoscaling app pods without limiting total database connections.

---

## Interview questions

1. What's the difference between a Java `OutOfMemoryError` and a container `OOMKilled`?
2. How do you size the JVM heap for a 1 GB container, and why not 1 GB?
3. Which non-heap memory areas does a JVM service have?
4. How do you find a memory leak in a running JVM service?
5. How do virtual threads or coroutines change memory usage, and what's the new risk?
6. Which Redis eviction policy for a pure cache, and why set TTLs?
7. Why can `work_mem` exhaust a PostgreSQL server's memory?
8. How do autoscaling and connection pools interact with database memory?

---

## Exercises

1. **Container sizing.** Run your Ktor server in Docker with a 512 MB limit. Try `-Xmx512m` under
   load and watch the `OOMKilled`. Then use `MaxRAMPercentage=70` and compare RSS with Native
   Memory Tracking.
2. **NMT report.** Capture `VM.native_memory summary` under load, and write down each area's size.
3. **Leak hunt.** Add an unbounded `ConcurrentHashMap` cache to an endpoint, run a 30-minute k6 soak
   test, watch the heap floor rise, take a heap dump, and find it in MAT. Replace it with Caffeine.
4. **Streaming export.** Implement a CSV export of 1M appointments with streaming from PostgreSQL
   to the HTTP response, and compare the peak heap with a load-everything version.
5. **Redis and Postgres review.** Set `maxmemory`, an eviction policy and TTLs in Redis. Review
   `work_mem`, `shared_buffers` and connection counts in PostgreSQL for your deployment.

---

## Resources (with what you'll learn there)

### Official documentation
- **HotSpot: Native Memory Tracking**: https://docs.oracle.com/en/java/javase/21/troubleshoot/diagnostic-tools.html#GUID-5EF7BB07-C903-4EBD-A9C2-EC0E44048D37
  - Tracking JVM native memory areas with `jcmd`.
- **Java troubleshooting guide: memory leaks / OutOfMemoryError**: https://docs.oracle.com/en/java/javase/21/troubleshoot/troubleshooting-memory-leaks.html
  - Every type of `OutOfMemoryError` message and how to diagnose it.
- **JDK Flight Recorder and Mission Control**: https://docs.oracle.com/en/java/java-components/jdk-mission-control/
  - Low-overhead allocation and GC profiling in production.
- **Kubernetes: Resource management for pods and containers**: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
  - Requests, limits, QoS classes, and `OOMKilled`.
- **Spring Boot: Virtual threads**: https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html
  - Enabling virtual threads and what changes.
- **Caffeine**: https://github.com/ben-manes/caffeine/wiki
  - Size- and weight-based eviction, expiry, and statistics.
- **Netty: Reference counted objects and leak detection**: https://netty.io/wiki/reference-counted-objects.html
  - `ByteBuf` lifecycle and the leak detector levels.
- **Redis: Key eviction and memory optimization**: https://redis.io/docs/latest/develop/reference/eviction/ and https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/
  - Policies, `maxmemory`, and reducing memory use.
- **PostgreSQL: Resource consumption (memory settings)**: https://www.postgresql.org/docs/current/runtime-config-resource.html
  - `shared_buffers`, `work_mem`, `maintenance_work_mem`, and how they're used.

### Articles and talks (search by exact title)
- **"Java in containers: best practices"** / **"JVM memory settings in a container environment"** (Microsoft Learn Java docs, Red Hat Developer articles)
  - Container awareness, `MaxRAMPercentage`, and why heap ≠ process memory.
- **"Native memory tracking in JVM"** / **"Off-heap memory leaks"** (Andrei Pangin talks and articles; async-profiler author)
  - Finding non-heap leaks, with real examples.
- **async-profiler**: https://github.com/async-profiler/async-profiler
  - Allocation and native memory flame graphs for JVM services.
- **"Tuning PostgreSQL work_mem"** (Crunchy Data / EDB / pganalyze blogs; search by title)
  - How `work_mem` multiplies, and how to set it safely.
- **PgTune**: https://pgtune.leopard.in.ua/
  - A starting point for PostgreSQL memory settings by RAM size and workload.

---

## Checklist

- [ ] I can list all JVM memory areas and measure them with NMT
- [ ] My containers use a heap percentage with room for non-heap memory, and exit on OOM
- [ ] My caches are bounded, and I stream large data
- [ ] I monitor heap-after-GC, GC time and container working set, with alerts
- [ ] I've configured Redis eviction and PostgreSQL memory settings sensibly

## My notes

_Write your 5-line summary here after finishing the file._
