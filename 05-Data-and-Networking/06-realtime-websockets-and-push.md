# Realtime: WebSockets, SSE and Push

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01–05, Phase 2 background work

## Why it matters

MedicaProf has realtime features:
- consultation chat,
- appointment status updates,
- "the doctor is ready" notifications,
- possibly video calls.

Realtime is hard on mobile:
- networks drop,
- the OS kills background connections to save battery,
- users switch between Wi-Fi and 4G,
- doze mode delays everything.

Choosing the right mechanism (and combining it with push + sync) decides whether messages arrive
reliably without draining the battery.

---

## 1. Options compared

| Technique | How | Latency | Server cost | Direction | Mobile notes |
|---|---|---|---|---|---|
| **Short polling** | request every N seconds | up to N s | high (many empty responses) | client pull | drains battery, wakes the radio repeatedly |
| **Long polling** | request hangs until data or timeout, then repeats | low | medium | server → client (emulated) | works through any proxy. A fallback |
| **SSE** (Server-Sent Events) | one HTTP response streams `text/event-stream` events | low | low | **server → client only** | simple, auto-reconnect with `Last-Event-ID`, HTTP/2-friendly |
| **WebSocket** | HTTP upgrade to a persistent full-duplex TCP connection | lowest | low per message, but a connection per user | **both directions** | the best for chat in the foreground; must handle reconnects |
| **Push (FCM)** | Google's servers deliver to the device through a shared system connection | seconds (not guaranteed) | very low | server → device | **works when the app is closed**; payload ≤ 4 KB; delivery can be delayed |
| **gRPC streaming** | HTTP/2 streams with Protobuf | low | low | both | typed. Needs gRPC infrastructure |

### The mobile radio problem
A cellular radio uses lots of power when active and stays in a high-power "tail" state for
several seconds after each transfer. Frequent small requests (polling every 30s) keep the radio
from ever sleeping, so **polling is a battery killer**. Batch work, prefer push, and keep
connections only while the user is actually looking.

### A sensible architecture for MedicaProf
- **Foreground, chat screen open:** a WebSocket for instant messages and typing indicators.
- **App in background or closed:** **FCM** notifications (display or data), which trigger a
  **sync** of the relevant data.
- **On reconnect / app open:** an **incremental sync** to fill gaps. Never rely on the socket
  alone, because you'll miss messages while it was down.
- **Status updates on screens without chat:** SSE or just refresh on push.

---

## 2. WebSockets with OkHttp

```kotlin
class ChatSocket @Inject constructor(
    private val client: OkHttpClient,
    private val json: Json,
) {
    fun connect(ticketId: String, token: String): Flow<SocketEvent> = callbackFlow {
        val request = Request.Builder()
            .url("wss://api.medicaprof.com/ws/tickets/$ticketId")
            .header("Authorization", "Bearer $token")                // or a short-lived ticket in the first message
            .build()

        val ws = client.newWebSocket(request, object : WebSocketListener() {
            override fun onOpen(webSocket: WebSocket, response: Response) { trySend(SocketEvent.Connected) }
            override fun onMessage(webSocket: WebSocket, text: String) {
                trySend(SocketEvent.Message(json.decodeFromString<ServerFrame>(text)))
            }
            override fun onClosing(webSocket: WebSocket, code: Int, reason: String) { webSocket.close(1000, null) }
            override fun onClosed(webSocket: WebSocket, code: Int, reason: String) { close() }
            override fun onFailure(webSocket: WebSocket, t: Throwable, response: Response?) { close(t) }
        })

        awaitClose { ws.close(1000, "client closed") }               // collector cancelled → close socket
    }
}
```

The client needs ping configuration so dead connections are detected:

```kotlin
val wsClient = client.newBuilder()
    .pingInterval(20, TimeUnit.SECONDS)      // OkHttp sends pings; a missing pong → onFailure
    .readTimeout(0, TimeUnit.MILLISECONDS)   // no read timeout on long-lived sockets
    .build()
```

### Reconnection with backoff, tied to lifecycle

```kotlin
fun messages(ticketId: String): Flow<SocketEvent> = flow {
    var attempt = 0
    while (currentCoroutineContext().isActive) {
        try {
            socket.connect(ticketId, tokens.access()).collect { event ->
                if (event is SocketEvent.Connected) { attempt = 0; emit(SocketEvent.Syncing); syncMissedMessages(ticketId) }
                emit(event)
            }
        } catch (e: CancellationException) { throw e }
          catch (e: Exception) { emit(SocketEvent.Disconnected(e)) }
        attempt++
        delay(backoffWithJitter(attempt))                    // 1s, 2s, 4s … max 30s (file 01)
        connectivity.awaitOnline()                           // don't spin while offline
    }
}
```

- **Collect only while the screen is visible.** `collectAsStateWithLifecycle()` or
  `repeatOnLifecycle(STARTED)` stops the flow, and the socket closes in the background
  automatically. Android will kill background sockets anyway, so plan for it.
- **On every (re)connect, sync missed messages** via REST (`GET /messages?after=<lastId>`). The
  socket is for low latency. Sync is for correctness.
- **Authentication:** tokens expire during long connections. Reconnect with a fresh token on
  4401/close codes. Some backends send the token in the first frame instead of headers.
- **Network changes:** observe `ConnectivityManager.NetworkCallback` and reconnect immediately when
  the network becomes available, instead of waiting for the backoff.

### Message design
- **Frames:** JSON envelope `{"type":"message","id":"…","clientId":"…","payload":{…}}`, with
  **types** (`message`, `typing`, `read`, `ack`, `error`) as a sealed hierarchy.
- **Client IDs + acks:** the client sends `clientId` (a UUID) and shows the message as "sending".
  The server acks with `{clientId, serverId, sentAt}`, and the client marks it sent. Unacked
  messages after a timeout are resent with the same clientId (idempotent on the server).
- **Ordering:** server-assigned sequence numbers per conversation. The client detects gaps
  (seq 41 → 43) and triggers a sync.
- **Backpressure:** `trySend` on a `callbackFlow` channel can fail if the consumer is slow.
  Use `buffer(capacity)` and decide on overflow (drop typing indicators, never drop messages).
  OkHttp's `send()` returns false if its outgoing queue exceeds 16 MB.

### Offline queue
Messages typed offline go into the **outbox** (Phase 4, file 07) with status "pending". They're
sent through REST or the socket when connected, and WorkManager guarantees delivery if the app is
closed.

---

## 3. Server-Sent Events (SSE)

Use SSE when the server only needs to push (status updates, queue position "you are #3", live
dashboards).

```kotlin
val factory = EventSources.createFactory(client)          // okhttp-sse artifact
val source = factory.newEventSource(
    Request.Builder().url("https://api.medicaprof.com/appointments/42/events").header("Accept", "text/event-stream").build(),
    object : EventSourceListener() {
        override fun onEvent(eventSource: EventSource, id: String?, type: String?, data: String) { /* parse */ }
        override fun onFailure(eventSource: EventSource, t: Throwable?, response: Response?) { /* reconnect */ }
    })
```

The wire format is plain text: `id: 17\nevent: status\ndata: {"status":"doctor_ready"}\n\n`. On
reconnect, sending `Last-Event-ID: 17` lets the server resume. It's simpler than WebSockets, works
with normal HTTP infrastructure, and multiplexes over HTTP/2. Ktor also supports SSE.

---

## 4. Push notifications with FCM

### Message types

| Type | Payload | App in foreground | App in background/killed |
|---|---|---|---|
| **Notification message** | `notification: {title, body}` | `onMessageReceived` is called. You display it | **the system shows it automatically**. Your code doesn't run until tap |
| **Data message** | `data: {…}` only | `onMessageReceived` | `onMessageReceived` is called (high priority wakes the app briefly) |
| Both | notification + data | `onMessageReceived` | system shows the notification. Data goes to the tap intent's extras |

For full control (localized text, grouping, deciding whether to show at all), use **data
messages** and build notifications yourself.

```kotlin
@AndroidEntryPoint
class MedicaMessagingService : FirebaseMessagingService() {
    @Inject lateinit var syncScheduler: SyncScheduler
    @Inject lateinit var notifier: AppNotifier

    override fun onMessageReceived(message: RemoteMessage) {
        when (message.data["type"]) {
            "chat_message" -> {
                syncScheduler.syncTicket(message.data.getValue("ticket_id"))     // expedited WorkManager job
                notifier.showChatMessage(message.data)                           // unless that chat is open
            }
            "appointment_updated" -> syncScheduler.syncAppointments()
        }
    }

    override fun onNewToken(token: String) { syncScheduler.uploadPushToken(token) }   // send to backend (also after login)
}
```

### The "push as a wake-up signal + sync" pattern
- **Don't trust push payloads as data.** They're size-limited (4 KB), may be delayed, collapsed or
  dropped, and arrive out of order.
- Treat a push as **"something changed in X"**. Enqueue a sync for X, and the DB updates the UI.
- **Collapse keys** (`collapse_key`) let the server replace pending messages ("5 new messages"
  instead of 5 pushes).
- **Priority:** `high` wakes the device from Doze for user-visible, time-sensitive messages (a new
  chat message). Overusing it (high priority without showing a notification) gets your app's
  messages **deprioritized** by FCM. Use `normal` for background syncs.
- `onMessageReceived` must finish quickly (about 10–20s). Do real work in **WorkManager**
  (expedited work for urgent syncs).

### Notifications done right
- **Channels** (Android 8+): separate channels for chat, appointments, reminders and marketing.
  The user controls each one.
- **POST_NOTIFICATIONS permission** (Android 13+): ask in context ("Get notified when the doctor
  replies?"), not at first launch.
- **Privacy:** for medical apps, keep sensitive content out of lock-screen notifications
  (`setVisibility(VISIBILITY_PRIVATE)` + a `publicVersion` saying "New message"). Never put
  diagnoses or test results in push payloads (they travel through Google's servers, and appear on
  lock screens and smartwatches).
- **Deep links** from notifications open the right screen with a correct back stack (Phase 3,
  navigation).
- **Token lifecycle:** upload the token after login, **delete or unregister it on logout** (or one
  user's phone gets another user's medical notifications!), and handle `onNewToken`.

---

## 5. WebRTC basics (video consultations)

WebRTC enables peer-to-peer audio, video and data with low latency. Pieces:

```
Doctor app                  Signaling server (your backend, WebSocket)                 Patient app
    │── offer (SDP) ──────────────────────►│──────────────────────────────────────────►│
    │◄──────────────────────────────────────│◄──────────────── answer (SDP) ────────────│
    │◄── ICE candidates ───────────────────►│◄──────────────── ICE candidates ─────────►│
    │                                                                                   │
    │◄══════════════ media (SRTP) directly, or via TURN relay, or via SFU ═════════════►│
```

- **Signaling:** exchanging **SDP** offers and answers (codecs, media capabilities) and **ICE
  candidates** (possible network addresses). WebRTC doesn't define signaling. You use your own
  WebSocket.
- **STUN:** helps a device discover its public IP and port behind NAT (cheap).
- **TURN:** relays media when a direct connection is impossible (symmetric NAT, strict corporate
  or hospital firewalls). Costs bandwidth. **Needed for maybe 10–20% of calls**, and more on
  restrictive networks.
- **ICE:** the process of trying candidates (host, server-reflexive via STUN, relay via TURN) and
  picking the best working path.
- **SFU (Selective Forwarding Unit):** a server that receives each participant's stream and
  forwards it to the others. Needed for group calls, recording, and server-side control. Examples:
  LiveKit, mediasoup, Janus, Jitsi.
- **Media is encrypted** (DTLS-SRTP), but an SFU can access media unless you use end-to-end
  encryption (Insertable Streams). That's relevant for medical privacy and compliance.
- On Android: use the `org.webrtc` library or (much easier) a managed SDK like LiveKit, Twilio,
  Agora, Daily or Vonage. These handle TURN, SFU, reconnection, bandwidth adaptation and
  Compose/View renderers.
- **Calls UX on Android:**
  - the **Telecom / Core-Telecom** Jetpack library integrates calls with the system (Bluetooth
    headsets, call-style notifications),
  - a **foreground service** with types `microphone|camera` (Android 14 requires explicit types),
  - `CallStyle` notifications,
  - picture-in-picture.

---

## 6. Battery and network cost

| Practice | Why |
|---|---|
| Keep sockets only while the relevant screen is visible | background sockets drain battery and get killed anyway |
| Prefer push over polling for background updates | one shared system connection (FCM) for all apps |
| Batch non-urgent work with WorkManager constraints | the radio wakes once instead of many times |
| Reasonable ping intervals (20–60s) | each ping wakes the radio |
| Compress payloads (permessage-deflate for WebSocket, gzip for HTTP) | fewer bytes, less radio time |
| Use `normal` priority FCM for non-urgent data | avoids waking the device from Doze |
| Measure with **Battery Historian**, **Energy Profiler**, **Power Profiler** (Android Studio, on supported devices) | assumptions about battery are usually wrong |

---

## Pitfalls

1. Relying on the socket alone without syncing missed messages on reconnect.
2. Reconnecting in a tight loop without backoff, or while offline.
3. Keeping sockets open in the background.
4. Treating push payloads as the source of truth.
5. High-priority FCM data messages without showing notifications (deprioritization).
6. Sensitive medical text in notifications and push payloads.
7. Not unregistering push tokens on logout.
8. No client IDs and acks: duplicate or lost messages on resend.
9. Using polling every few seconds for "realtime".
10. Forgetting the TURN server for video calls ("works at home, fails at the hospital").

---

## Interview questions

1. Compare polling, long polling, SSE, WebSockets and push. When do you use each?
2. How would you design reliable chat delivery (ordering, acks, offline)?
3. How do you handle WebSocket reconnection on mobile?
4. Notification vs data messages in FCM: how do they behave when the app is killed?
5. Why is "push as a wake-up signal + sync" a good pattern?
6. How do you protect medical privacy in notifications?
7. Explain WebRTC signaling, STUN, TURN and SFU.
8. Why is polling bad for battery?

---

## Exercises

1. **Chat over WebSockets.** Build a chat screen in MedicaLab with OkHttp WebSocket (or Ktor),
   reconnection with backoff, sync-on-reconnect, client IDs + acks, and an offline outbox. Test it
   with airplane mode toggles.
2. **Sequence diagram.** Write a sequence diagram of how a video call starts in your app (or would
   start): signaling, push to wake the callee, ICE, TURN fallback.
3. **Battery experiment.** Compare a 30-second polling loop vs FCM push for an hour on a real
   device. Use Battery Historian or the Power Profiler and write down the results.
4. **Notification privacy audit.** Check every notification in both apps for sensitive content
   on the lock screen and fix it with `publicVersion`.
5. **Token lifecycle.** Verify that push tokens are uploaded after login and removed on logout in
   both apps.

---

## Resources (with what you'll learn there)

### Official documentation
- **OkHttp WebSockets**: https://lysine.dev/okhttp/5.x/okhttp/okhttp3/-web-socket/
  - The WebSocket API, the listener callbacks, queue limits, and close codes.
- **Ktor client WebSockets**: https://ktor.io/docs/client-websockets.html
  - Sessions, frames, pings, and KMP support.
- **MDN: WebSockets API**: https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API
  - Protocol concepts, the handshake, close codes. Web-focused but protocol-universal.
- **MDN: Server-sent events**: https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events
  - The event stream format, reconnection, and `Last-Event-ID`.
- **RFC 6455: The WebSocket Protocol**: https://www.rfc-editor.org/rfc/rfc6455
  - Framing, ping/pong, and close handshake details.
- **Firebase Cloud Messaging (Android)**: https://firebase.google.com/docs/cloud-messaging/android/client
  - Setup, tokens, receiving messages, and message types.
- **FCM: About messages / message priority**: https://firebase.google.com/docs/cloud-messaging/customize-messages/set-message-type
  - Notification vs data messages, collapsible messages, priority, TTL, and deprioritization rules.
- **Notifications on Android**: https://developer.android.com/develop/ui/views/notifications
  - Channels, the POST_NOTIFICATIONS permission, lock-screen visibility, CallStyle, and grouping.
- **Optimize for Doze and App Standby**: https://developer.android.com/training/monitoring-device-state/doze-standby
  - How Doze restricts network and alarms, and which FCM messages bypass it.
- **WebRTC for Android**: https://webrtc.github.io/webrtc-org/native-code/android/
  - Building and using the native WebRTC library.
- **Core-Telecom (Jetpack)**: https://developer.android.com/develop/connectivity/telecom/voip-app/telecom
  - Integrating VoIP calls with the system telecom stack.
- **Android Studio Power Profiler**: https://developer.android.com/studio/profile/power-profiler
  - Measuring per-component power use on supported devices.

### Articles and books (search by exact title)
- **"High Performance Browser Networking"**, Ilya Grigorik (https://hpbn.co): chapters "Mobile
  Networks", "Optimizing for Mobile Networks", "WebSocket", "WebRTC"
  - Radio resource control states, why polling kills batteries, and WebSocket and WebRTC
    internals.
- **"WebRTC for the Curious"**: https://webrtcforthecurious.com/
  - A free book explaining signaling, ICE, STUN/TURN, DTLS-SRTP and media in depth, from
    implementers.
- **"Real-time messaging at Slack"** / **"How Discord handles millions of WebSocket connections"**,
  engineering blogs
  - Production chat architectures: gateways, sequence numbers, resume, and backpressure.
- **"Building a reliable chat app on Android"**, *ProAndroidDev* (Medium)
  - Client-side patterns: optimistic sending, acks, retries, Room as SSOT for messages.
- **"Notification best practices"**, Android Developers (Medium / docs)
  - Respecting users, channels and importance, and avoiding notification fatigue.

---

## Checklist

- [ ] I can choose the right realtime mechanism and justify it
- [ ] I built a WebSocket chat with reconnection, sync and acks
- [ ] I implemented push-as-sync with privacy-safe notifications
- [ ] I can explain WebRTC's components
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
