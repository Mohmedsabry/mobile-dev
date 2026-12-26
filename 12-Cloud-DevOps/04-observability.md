# Observability: Logs, Metrics, Traces

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** Phase 9 file 03 (app monitoring), Phase 11 (a backend)

## Why it matters

"The app is slow" or "booking failed for some users" can't be fixed if you can't **see** what
happened. Observability lets you ask new questions about production **without shipping new
code**. Together, mobile + backend observability answers:
- Is the problem in the app, the network, or the server?
- For which users?
- Since which release?

Monitoring tells you **that** something is wrong. Observability helps you find **why**.

---

## 1. The three signals (plus one)

| Signal | What | Best for | Cost |
|---|---|---|---|
| **Logs** | timestamped events (ideally structured JSON) | details of specific events, errors, audits | high at volume |
| **Metrics** | numeric time series (counters, gauges, histograms) with labels | dashboards, alerts, trends. Cheap aggregates | low (watch label cardinality) |
| **Traces** | a request's path across services as a tree of **spans** with timings | latency breakdowns, dependencies, "where did the time go" | medium (sample) |
| **Profiles** (continuous profiling) | CPU and memory by code path over time | hot code paths in production | low–medium |

They connect: a metric alert (p95 latency up) → exemplar traces (slow requests) → logs for that
trace ID (the error details). **Correlation IDs** make this possible.

---

## 2. Structured logging and correlation IDs

### Structured logs (JSON lines)

```json
{"ts":"2026-12-19T10:15:03.412Z","level":"WARN","service":"medicalab-api","env":"prod","version":"1.4.2",
 "requestId":"req_01JF3K9","traceId":"4bf92f3577b34da6a3ce929d0e0e4736","spanId":"00f067aa0ba902b7",
 "userIdHash":"u_9f2c","route":"POST /v1/appointments","status":409,"durationMs":84,
 "event":"booking.rejected","reason":"SLOT_UNAVAILABLE","doctorId":"d_123","appVersion":"android-3.8.0"}
```

- **Machine-parseable fields** let you filter: `event="booking.rejected" AND version="1.4.2"`.
  Free text can't do that reliably.
- In Ktor/Logback, use `logstash-logback-encoder` (JSON) + MDC fields (`requestId`, `traceId`)
  from the `CallId` plugin and OpenTelemetry.
- **Log levels:**
  - **ERROR:** needs attention (a failed operation with impact),
  - **WARN:** unexpected but handled,
  - **INFO:** business events and lifecycle,
  - **DEBUG:** diagnostics (off in production or sampled).
  - Don't log expected client errors as ERROR, or alerts become noise.
- **Never log:** passwords, tokens, OTPs, full card numbers, **medical content** (diagnoses,
  notes), or raw national IDs. Hash or omit user identifiers where possible (Phase 8, file 04 and
  Phase 11, file 05). Add a **redaction** layer as a safety net.
- **Log volume costs money.** Sample high-volume success logs, and keep errors at 100%.

### Correlation from the app to the backend

```kotlin
// Android: OkHttp interceptor adds IDs to every request
class CorrelationInterceptor(private val session: SessionInfo) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val requestId = "and_" + UUID.randomUUID().toString().replace("-", "").take(20)
        val traceId = randomHex(32); val spanId = randomHex(16)
        val req = chain.request().newBuilder()
            .header("X-Request-Id", requestId)
            .header("traceparent", "00-$traceId-$spanId-01")          // W3C Trace Context → backend joins the trace
            .header("X-App-Version", BuildConfig.VERSION_NAME)
            .header("X-Device-Session", session.id)                   // anonymous session ID, not a device identifier
            .build()
        val response = chain.proceed(req)
        if (!response.isSuccessful) {
            // Attach to crash/non-fatal reports & local logs → support can search backend logs by requestId
            Log.w("Http", "HTTP ${response.code} ${req.url.encodedPath} requestId=$requestId")
        }
        return response
    }
}
```

- The backend reads `X-Request-Id` (or generates one) and returns it in the response. Show it in
  the app's error UI or debug menu ("Error code: req_01JF3K9"), so support can find the exact
  server logs.
- **W3C `traceparent`** lets OpenTelemetry on the backend continue the **same trace** started on
  the device. Firebase Performance / Crashlytics or Embrace/Sentry mobile SDKs can add these
  automatically.

---

## 3. Metrics: RED and USE methods

### RED (for request-driven services: every API endpoint)
- **Rate:** requests per second.
- **Errors:** failed requests per second (or the error ratio).
- **Duration:** latency distribution (**p50, p95, p99**, never just the average).

### USE (for resources: CPU, memory, DB connections, queues)
- **Utilization:** % of time busy / % used.
- **Saturation:** queued work (pool wait time, run queue, queue depth).
- **Errors:** resource errors (connection timeouts, OOM kills).

### Four golden signals (Google SRE)
Latency, traffic, errors, saturation. Essentially RED + saturation.

### Metric types
| Type | Example | Notes |
|---|---|---|
| Counter (only goes up) | `http_server_requests_total{route,method,status}` | query `rate()` over time |
| Gauge | `db_pool_active_connections`, `queue_depth` | current value |
| **Histogram** | `http_server_request_duration_seconds_bucket{le="0.1"}` | aggregatable percentiles (`histogram_quantile`) |
| Summary | client-side quantiles | not aggregatable across instances: prefer histograms |

### Prometheus + Grafana

```kotlin
// Ktor: Micrometer plugin → Prometheus registry
val prometheus = PrometheusMeterRegistry(PrometheusConfig.DEFAULT)
install(MicrometerMetrics) {
    registry = prometheus
    meterBinders = listOf(JvmMemoryMetrics(), JvmGcMetrics(), ProcessorMetrics(), JvmThreadMetrics())
    distributionStatisticConfig = DistributionStatisticConfig.Builder().percentilesHistogram(true).build()
}
routing { get("/metrics") { call.respond(prometheus.scrape()) } }       // protect or expose only internally

// Business metrics
val bookings = Counter.builder("medicalab_bookings_total").tag("result", "success").register(prometheus)
val bookingConflicts = Counter.builder("medicalab_bookings_total").tag("result", "conflict").register(prometheus)
```

```promql
# Request rate per route
sum by (route) (rate(http_server_requests_seconds_count[5m]))
# Error ratio (5xx)
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) / sum(rate(http_server_requests_seconds_count[5m]))
# p95 latency per route
histogram_quantile(0.95, sum by (le, route) (rate(http_server_requests_seconds_bucket[5m])))
# DB pool saturation
hikaricp_connections_pending
```

- **Prometheus** scrapes `/metrics` endpoints and stores time series. **Grafana** builds dashboards
  and alerts. Managed options:
  - Google Cloud Managed Service for Prometheus,
  - Grafana Cloud,
  - Datadog, New Relic,
  - Cloud Monitoring (Cloud Run gives request count, latency and instance metrics automatically).
- **Cardinality:** every unique label combination is a separate series. **Never use user IDs,
  request IDs, or raw URLs as labels.** Use route templates (`/v1/doctors/{id}`).

---

## 4. Distributed tracing with OpenTelemetry

```
Trace 4bf92f35… "POST /v1/appointments" (total 412 ms)
├─ [android] okhttp POST /v1/appointments ..................... 412 ms (client span: DNS/TLS/network)
│  └─ [api] POST /v1/appointments ............................. 180 ms
│     ├─ auth.verifyJwt .........................................   2 ms
│     ├─ db: SELECT slots … FOR UPDATE ...........................  12 ms
│     ├─ db: INSERT appointments .................................   6 ms
│     ├─ db: INSERT outbox .......................................   3 ms
│     └─ redis DEL doctor:v1:… ...................................   1 ms
└─ (network + radio ≈ 230 ms)  ← most of the user's wait was the network, not the server
```

- **OpenTelemetry (OTel)** is the vendor-neutral standard (CNCF) for traces, metrics and logs:
  APIs, SDKs, **auto-instrumentation**, the OTLP protocol, and the **Collector**.
- **JVM auto-instrumentation:** the `opentelemetry-javaagent.jar` (`-javaagent:`) instruments Ktor
  (server + client), JDBC, Lettuce/Redis, Kafka, gRPC, and more with no code changes. There's also
  a Ktor-specific OTel instrumentation library.
- **Manual spans** for business steps:

```kotlin
val tracer = GlobalOpenTelemetry.getTracer("medicalab.booking")
suspend fun book(cmd: BookCommand): Appointment {
    val span = tracer.spanBuilder("booking.book").setAttribute("doctor.id", cmd.doctorId.toString()).startSpan()
    return try {
        span.makeCurrent().use { withContext(Context.current().asContextElement()) { doBook(cmd) } }  // propagate across coroutines
    } catch (e: SlotUnavailable) {
        span.setAttribute("booking.result", "conflict"); throw e
    } catch (e: Exception) {
        span.recordException(e); span.setStatus(StatusCode.ERROR); throw e
    } finally { span.end() }
}
```

- **Context propagation:**
  - across HTTP with `traceparent` headers,
  - across queues by putting trace context in message attributes,
  - across coroutines with `opentelemetry-extension-kotlin` (`asContextElement()`).
- **Backends:**
  - Jaeger, Grafana Tempo (open source),
  - Google Cloud Trace, AWS X-Ray,
  - Honeycomb, Datadog, Lightstep, New Relic.
  - The OTel Collector receives OTLP and exports to any of them (no vendor lock-in).
- **Sampling:**
  - head sampling (e.g., keep 10% of traces decided at the start),
  - **tail sampling** in the Collector (keep all errors and slow traces, plus a % of the rest).
- **Mobile tracing:** OpenTelemetry Android (opentelemetry-android), Embrace, Sentry, and Firebase
  Performance traces. The device span shows network time and on-device work that server traces
  can't see.

---

## 5. SLIs, SLOs, error budgets and alerting

### Definitions
- **SLI (indicator):** a measurement of user experience, as a ratio of good events to total
  events. For example: "the proportion of `POST /v1/appointments` requests that return non-5xx
  within 1 s".
- **SLO (objective):** the target for an SLI over a window, e.g., **99.5% over 28 days**.
- **SLA (agreement):** a contractual promise with penalties (usually looser than the SLO).
- **Error budget** = 1 − SLO. 99.5% over 28 days allows about **3.4 hours** of "bad" minutes, or
  0.5% bad requests.
  - **Budget left → ship features faster.**
  - **Budget burned → prioritize reliability work** (freeze risky launches).
  - It turns reliability into a shared, objective decision between product and engineering.

### Example SLOs for MedicaLab
| User journey | SLI | SLO |
|---|---|---|
| Booking | successful (non-5xx, not timed out) booking requests / all booking requests | 99.9% / 28 d |
| Booking latency | booking requests completed under 800 ms (server-side) | 99% / 28 d |
| Doctor search | search requests under 500 ms and successful | 99.5% / 28 d |
| Reminders | reminders delivered to FCM within 5 min of the scheduled time | 99% / 28 d |
| App (mobile) | crash-free users (Crashlytics) | ≥ 99.5% |

### Alerting that doesn't cry wolf
- **Alert on symptoms (SLO burn), not causes.** "Error budget burning 14× faster than allowed"
  beats "CPU > 80%" (high CPU without user impact isn't a page).
- **Multi-window, multi-burn-rate alerts** (Google SRE workbook):
  - **page** if 2% of the monthly budget burns in 1 hour (burn rate 14.4, confirmed over 5 min),
  - **ticket** if 10% burns in 3 days.
- **Every page must be actionable, urgent and real,** with a **runbook link** (what to check, how
  to mitigate). Review alerts monthly. Delete or tune the noisy ones.
- **Severity routing:** pages (on-call phone) for user-facing outages. Tickets or Slack for slow
  burns, capacity, and certificate expiry warnings.
- **Mobile alerts:** crash-free rate drops after a staged rollout (pause the rollout: Phase 9,
  file 03), spikes in ANRs, spikes in API error rates by app version.

---

## 6. Mobile + backend correlation in practice

1. **Same IDs everywhere:** `requestId` and `traceparent` from the app's interceptor, logged on
   both sides.
2. **Version dimensions:** the app sends `X-App-Version`. Backend metrics and logs include it, so
   you can answer "errors only from Android 3.8.0" (maybe a bad client build).
3. **Client-side network metrics:** OkHttp `EventListener` timings (DNS, connect, TLS, TTFB)
   reported as aggregated metrics (Firebase Performance does this automatically) show **the
   network portion** that server metrics miss.
4. **Crash and non-fatal reports** include the last `requestId`s (breadcrumbs), so you can jump
   from a crash to server logs.
5. **One dashboard per user journey:** "Book appointment" shows app-side success rate and latency
   (from the device), API RED metrics, DB latency, and conflicts per minute. Mobile and backend
   engineers look at the same picture.
6. **Privacy:** pseudonymous session IDs, no PHI in telemetry, consent for analytics where
   required, and retention limits.

---

## Pitfalls

1. Unstructured, inconsistent log messages. Logging everything at INFO/ERROR.
2. PHI, tokens or passwords in logs or telemetry.
3. High-cardinality metric labels (user IDs, raw paths) exploding cost.
4. Averages instead of percentiles.
5. No correlation ID between the app, gateway and services.
6. Alerts on causes (CPU) instead of symptoms (SLO burn). Alerts without runbooks.
7. Tracing without propagation through queues and coroutines (broken traces).
8. 100% trace sampling at scale (cost), or sampling that drops error traces.
9. SLOs nobody looks at or acts on.

---

## Interview questions

1. Logs vs metrics vs traces: what is each best for?
2. What's structured logging and why does it matter?
3. Explain the RED and USE methods.
4. Why use percentiles instead of averages? Why histograms instead of summaries?
5. How does distributed tracing work across services, queues and coroutines?
6. SLI vs SLO vs SLA? What's an error budget and how is it used?
7. How do you design alerts that don't cause alert fatigue?
8. How would you trace a slow booking from the user's phone to the database?

---

## Exercises

1. **Structured logs + request IDs.** Add JSON logging with `requestId`/`traceId` in the Ktor
   backend, and the `CorrelationInterceptor` in the app. Show the request ID in the app's error
   UI (debug builds), and find the matching backend log line.
2. **Grafana dashboard.** Run Prometheus + Grafana (compose). Expose Micrometer metrics, then build
   a RED dashboard (rate, error ratio, p50/p95/p99 per route) plus DB pool saturation and booking
   business metrics. Load-test it with k6 to see the graphs move.
3. **Tracing.** Run the OTel Java agent + Jaeger (or Tempo). View a booking trace with DB spans.
   Add a manual `booking.book` span with coroutine context propagation, and propagate context
   through the outbox → consumer.
4. **SLOs.** Define three SLOs for MedicaLab (as in the table), implement them as PromQL recording
   rules, and create a multi-window burn-rate alert for each, with a short runbook.

---

## Resources (with what you'll learn there)

### Books
- **Site Reliability Engineering** and **The Site Reliability Workbook** (Google), **free**: https://sre.google/books/
  - Monitoring distributed systems (the four golden signals), SLOs, error budgets, alerting on
    SLOs (multi-window burn rates), and on-call. **Read: "Service Level Objectives", "Monitoring
    Distributed Systems", "Alerting on SLOs".**
- **Observability Engineering** (Charity Majors, Liz Fong-Jones, George Miranda)
  - High-cardinality events, debugging unknown-unknowns, and observability-driven development.
- **Implementing Service Level Objectives** (Alex Hidalgo)
  - Choosing SLIs, setting targets, error budget policies, and SLO culture.

### Official documentation
- **OpenTelemetry docs**: https://opentelemetry.io/docs/
  - Concepts (traces, metrics, logs, context propagation), the Java agent, the Collector, and
    sampling.
- **OpenTelemetry Java instrumentation**: https://github.com/open-telemetry/opentelemetry-java-instrumentation
  - Supported libraries (Ktor, JDBC, Lettuce, Kafka…) and agent configuration.
- **OpenTelemetry Android**: https://github.com/open-telemetry/opentelemetry-android
  - Mobile tracing, sessions, crash and ANR reporting via OTel.
- **W3C Trace Context**: https://www.w3.org/TR/trace-context/
  - The `traceparent` / `tracestate` header format.
- **Prometheus docs**: https://prometheus.io/docs/ (see "Metric types", "Histograms and summaries", "Naming", and "Alerting rules")
  - Data model, PromQL, histograms vs summaries, and naming conventions.
- **Grafana docs**: https://grafana.com/docs/grafana/latest/
  - Dashboards, variables, alerting, and Tempo/Loki for traces and logs.
- **Micrometer**: https://docs.micrometer.io/micrometer/reference/ and **Ktor Micrometer metrics**: https://ktor.io/docs/server-metrics-micrometer.html
  - Meters, registries, percentile histograms, and Ktor integration.

### Articles and talks (search by exact title)
- **"The RED Method: key metrics for microservices architecture"**, Tom Wilkie (Weaveworks / Grafana blog)
  - The origin of RED, and how to build dashboards around it.
- **"The USE Method"**, Brendan Gregg: https://www.brendangregg.com/usemethod.html
  - Systematic resource analysis with per-resource checklists.
- **"My Philosophy on Alerting"**, Rob Ewaschuk (Google, free doc)
  - Pages must be urgent, actionable and user-visible. Symptom-based alerting.
- **"How NOT to Measure Latency"**, Gil Tene (talk)
  - Why averages lie, coordinated omission, and percentiles done right.
- **"Distributed Systems Observability"**, Cindy Sridharan (free O'Reilly report) and the article **"Logs and Metrics"** (Medium)
  - The three pillars and their trade-offs, and what to use when.
- **"Mobile observability"**, Embrace / Sentry engineering blogs
  - What's different on mobile: sessions, network variability, app versions, and offline.

---

## Checklist

- [ ] Logs are structured, correlated, and free of sensitive data
- [ ] I have a RED dashboard with percentiles
- [ ] I can follow a trace from the phone to the database
- [ ] I defined SLOs with burn-rate alerts and runbooks
- [ ] I can explain observability trade-offs and costs

## My notes

_Write your 5-line summary here after finishing the file._
