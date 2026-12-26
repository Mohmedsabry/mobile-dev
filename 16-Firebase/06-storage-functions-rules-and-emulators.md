# Cloud Storage, Cloud Functions, Security Rules and the Emulator Suite

> **Status:** ✅ Written in full · **Time:** ~7 hours · **Prerequisites:** files 01–03, Phase 11 file 06 (async processing)

## Why it matters

Clients talking directly to Firestore and Storage is fast to build. Real products still need:
- **trusted server logic** (booking rules, payments, notifications, denormalization),
- **file handling** (lab results, profile photos),
- **a way to test all of it locally** without touching production.

Cloud Functions provide the server logic. Security rules protect direct access. The **Emulator
Suite** makes the whole thing testable in CI. This file connects them into a production workflow.

---

## 1. Cloud Storage for Firebase

Cloud Storage for Firebase is **Google Cloud Storage** with Firebase SDKs, Auth integration and
security rules.

```kotlin
class FirebaseFileRepository(private val storage: FirebaseStorage) {

    // Resumable upload with progress, as a Flow
    fun uploadLabResult(uid: String, docId: String, file: Uri, mime: String): Flow<UploadState> = callbackFlow {
        val ref = storage.reference.child("users/$uid/results/$docId.pdf")
        val meta = storageMetadata { contentType = mime; setCustomMetadata("uploadedBy", uid) }
        val task = ref.putFile(file, meta)
        task.addOnProgressListener { trySend(UploadState.Progress(it.bytesTransferred, it.totalByteCount)) }
            .addOnSuccessListener { trySend(UploadState.Done(ref.path)); close() }
            .addOnFailureListener { close(it) }
        awaitClose { if (task.isInProgress) task.cancel() }
    }
}
```

- **Uploads are resumable within a process:** `UploadTask` has `pause()`/`resume()`, and you can
  persist `task.snapshot.uploadSessionUri` to **resume after process death**
  (`putFile(uri, metadata, sessionUri)`). For guaranteed background uploads, run them inside a
  **WorkManager** worker with a foreground notification (Phase 13, file 02 design).
- **Downloads:**
  - `getBytes(maxSize)` (small files),
  - `getFile(localFile)`,
  - or `downloadUrl` (a **long-lived token URL**: anyone with the URL can read the file, so don't
    use it for medical files).
  - For sensitive files, download through the authenticated SDK (rules apply), or have a function
    issue **short-lived signed URLs** (Phase 8, file 05).
- **Images:**
  - compress or resize on the device before upload,
  - use the **Resize Images extension** to generate thumbnails,
  - serve them through a CDN with versioned paths.
- **Buckets:** new default buckets use the `*.firebasestorage.app` domain, and since late 2024
  creating or keeping default buckets requires the **Blaze plan** (check the current policy).
  Choose the bucket location near your users and Firestore region.
- **Security for medical files:**
  - store them under per-user paths,
  - enforce rules (below),
  - consider **malware scanning** (a function on upload with a scanning service) before other
    users (doctors) open patient-uploaded files,
  - and set **retention/lifecycle rules** (GCS lifecycle) to match your data retention policy.

### Storage security rules

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /users/{uid}/results/{fileName} {
      allow read: if request.auth != null
        && (request.auth.uid == uid
            || firestore.exists(/databases/(default)/documents/careTeams/$(uid)/doctors/$(request.auth.uid)));  // cross-service rules
      allow write: if request.auth != null && request.auth.uid == uid
        && request.resource.size < 15 * 1024 * 1024
        && request.resource.contentType.matches('application/pdf|image/.*');
      allow delete: if false;                          // deletions only via backend (audit trail)
    }
    match /public/doctors/{doctorId}/{fileName} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.uid == doctorId
        && request.resource.size < 2 * 1024 * 1024
        && request.resource.contentType.matches('image/.*');
    }
  }
}
```

- `request.resource` is the incoming file (size, contentType, metadata), and `resource` is the
  existing one.
- **Cross-service rules** (`firestore.get()`/`firestore.exists()`) let Storage rules check
  Firestore data (for example a care-team relationship). They're billed as Firestore reads.
- Content type is **client-declared**. Validate it on the server too, for anything that matters.

---

## 2. Cloud Functions for Firebase

### Concepts
- **Serverless functions** (Node.js/TypeScript or Python) triggered by:
  - **HTTPS requests** (`onRequest`),
  - **callable functions** (`onCall`: an SDK-friendly RPC with auth and App Check context),
  - **Firestore / RTDB / Storage / Auth events**,
  - **Pub/Sub** messages,
  - **schedules** (`onSchedule`),
  - **task queues** (`onTaskDispatched`),
  - **Remote Config** and **Crashlytics alerts**, among others.
- **2nd gen functions run on Cloud Run:**
  - concurrency (one instance serves many requests),
  - longer timeouts (up to 60 min for HTTP),
  - bigger instances,
  - `minInstances` to reduce cold starts.
  - Prefer 2nd gen for new code.
- They're billed by invocations, compute time and networking (Blaze required).

### A callable function: booking with business rules on the server

```ts
// functions/src/booking.ts
import { onCall, HttpsError } from "firebase-functions/v2/https";
import { getFirestore, FieldValue } from "firebase-admin/firestore";

export const bookAppointment = onCall(
  { region: "europe-west1", enforceAppCheck: true, consumeAppCheckToken: true, minInstances: 1 },
  async (request) => {
    if (!request.auth) throw new HttpsError("unauthenticated", "Sign in required");
    const { clinicId, slotId, idempotencyKey } = request.data ?? {};
    if (typeof slotId !== "string" || typeof clinicId !== "string" || typeof idempotencyKey !== "string")
      throw new HttpsError("invalid-argument", "Bad request");

    const db = getFirestore();
    const uid = request.auth.uid;
    const idemRef = db.doc(`idempotency/${uid}_${idempotencyKey}`);
    const slotRef = db.doc(`clinics/${clinicId}/slots/${slotId}`);

    return db.runTransaction(async (tx) => {
      const idem = await tx.get(idemRef);
      if (idem.exists) return idem.data()!.result;                         // retry → same result (Phase 11 file 01)

      const slot = await tx.get(slotRef);
      if (!slot.exists) throw new HttpsError("not-found", "Slot not found");
      if (slot.get("status") !== "free") throw new HttpsError("already-exists", "SLOT_UNAVAILABLE");

      const apptRef = db.collection("appointments").doc();
      tx.update(slotRef, { status: "booked", patientId: uid, bookedAt: FieldValue.serverTimestamp() });
      tx.set(apptRef, { clinicId, slotId, patientId: uid, doctorId: slot.get("doctorId"),
                        startsAt: slot.get("startsAt"), status: "booked", createdAt: FieldValue.serverTimestamp() });
      const result = { appointmentId: apptRef.id };
      tx.set(idemRef, { result, createdAt: FieldValue.serverTimestamp() });
      return result;
    });
  });
```

```kotlin
// Android
val result = Firebase.functions("europe-west1")
    .getHttpsCallable("bookAppointment")
    .call(mapOf("clinicId" to cId, "slotId" to sId, "idempotencyKey" to key))   // key saved before calling, reused on retry
    .await()
val appointmentId = (result.getData() as Map<*, *>)["appointmentId"] as String
// Errors: FirebaseFunctionsException.code == ALREADY_EXISTS → "Slot just taken", refresh slots
```

Security rules should then **deny direct client writes** to `slots` and `appointments`
(`allow write: if false`). All bookings go through the function.

### Event-triggered functions

```ts
import { onDocumentUpdated } from "firebase-functions/v2/firestore";
import { getMessaging } from "firebase-admin/messaging";

// Keep denormalized copies in sync + notify — idempotently
export const onDoctorUpdated = onDocumentUpdated("clinics/{clinicId}/doctors/{doctorId}", async (event) => {
  const before = event.data?.before.data(); const after = event.data?.after.data();
  if (!before || !after || before.name === after.name) return;                    // ignore irrelevant changes (and own writes)
  const threads = await getFirestore().collection("threads").where("doctorId", "==", event.params.doctorId).get();
  const batch = getFirestore().batch();
  threads.forEach((t) => batch.update(t.ref, { doctorName: after.name }));
  await batch.commit();                                                            // > 500 docs → chunk it
});
```

- **Event triggers are at-least-once.** Functions can run **more than once** for the same event,
  so make them **idempotent** (use `event.id` as a dedup key for side effects such as sending
  notifications).
- **Avoid infinite loops:** a function that writes to the document that triggers it must detect
  "no relevant change" and stop.
- **Retries:** enable `retry: true` for transient failures on event functions, with idempotency
  plus a dead-letter strategy (Phase 11, file 06).
- **Scheduled functions:**

```ts
onSchedule({ schedule: "0 2 * * *", timeZone: "Africa/Cairo" }, markNoShows)
```

  Always set the time zone (Phase 11, file 04).
- **Secrets:** `defineSecret("PAYMOB_HMAC_SECRET")` uses Secret Manager. Never put secrets in
  code or in `.env` files committed to git.
- **Cold starts:**
  - keep global initialization light,
  - use `minInstances` for user-facing callables,
  - choose regions near users **and** near your Firestore location.

### Functions vs your own backend (Phase 11)
| | Cloud Functions | Ktor/Spring service on Cloud Run |
|---|---|---|
| Effort | low, with event triggers built in | more setup, full control |
| Language | Node/TS, Python (no Kotlin runtime) | Kotlin (share code via KMP) |
| Complex domains | can become scattered "function soup" | structured layers, easier testing |
| Cost at low traffic | very low | low (scale to zero) |
| Lock-in | high (Firebase triggers) | low |

A common, healthy mix: **Firebase for auth, realtime and files + functions for glue** (triggers,
notifications), and **a Kotlin service for the core domain** (booking, payments) that talks to
Firestore through the Admin SDK, or to PostgreSQL.

### Other server-side Firebase products (know they exist)
- **Firebase Extensions:** prebuilt functions (Resize Images, Trigger Email, Stripe payments,
  Algolia/Typesense search sync, BigQuery export, translate text).
- **Firebase Data Connect** (GA 2025): a **PostgreSQL (Cloud SQL)** backend with a GraphQL-based
  schema and queries, generated type-safe Kotlin/Swift SDKs, and auth integration. It's an option
  when you want relational data with the Firebase developer experience.
- **Firebase AI Logic** (formerly "Vertex AI in Firebase", renamed in 2025): call Gemini models
  from the app with App Check protection. For medical apps, think hard about privacy, accuracy and
  regulation before sending any patient data to an AI model.
- **Firebase App Hosting / Hosting:** web hosting for companion web apps and admin panels.

---

## 3. Security rules: a unified approach

Rules exist for **Firestore**, **Realtime Database** and **Storage** (files 02, 03, and above).
**Principles:**
1. **Deny by default.** Open only what each screen needs.
2. **Authenticate** (`request.auth != null`), then **authorize** by ownership/role/relationship.
3. **Validate every write:** allowed fields, types, sizes, immutable fields, and server
   timestamps.
4. **Move sensitive writes to functions** (bookings, payments, role changes) and deny clients.
5. **Remember the cost and limits** of `get()`/`exists()` lookups.
6. **Version and review rules like code.** Deploy them from git with the CLI, never by editing in
   the console.
7. **Test every rule** with the emulator (allowed and denied cases).

### Rules unit tests

```ts
// tests/firestore.rules.test.ts (Vitest/Jest) — runs against the Firestore emulator
import { initializeTestEnvironment, assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { readFileSync } from "node:fs";

const env = await initializeTestEnvironment({
  projectId: "demo-medicalab",                               // "demo-" prefix → emulator only, never touches real projects
  firestore: { rules: readFileSync("firestore.rules", "utf8"), host: "127.0.0.1", port: 8080 },
});

test("patient cannot read another patient's thread", async () => {
  await env.withSecurityRulesDisabled(async (ctx) => {
    await ctx.firestore().doc("threads/t1").set({ participants: ["patientA", "doctorX"] });
  });
  const patientB = env.authenticatedContext("patientB").firestore();
  await assertFails(patientB.doc("threads/t1").get());
  const patientA = env.authenticatedContext("patientA").firestore();
  await assertSucceeds(patientA.doc("threads/t1").get());
});

test("clients cannot write slots directly", async () => {
  const p = env.authenticatedContext("patientA").firestore();
  await assertFails(p.doc("clinics/c1/slots/s1").update({ status: "booked" }));
});
```

---

## 4. The Firebase Emulator Suite

Run Auth, Firestore, Realtime Database, Storage, Functions, Pub/Sub, Hosting and Eventarc
**locally**, with a UI at `http://localhost:4000`.

```json
// firebase.json
{
  "firestore": { "rules": "firestore.rules", "indexes": "firestore.indexes.json" },
  "database": { "rules": "database.rules.json" },
  "storage": { "rules": "storage.rules" },
  "functions": [{ "source": "functions", "codebase": "default" }],
  "emulators": {
    "auth": { "port": 9099 }, "firestore": { "port": 8080 }, "database": { "port": 9000 },
    "storage": { "port": 9199 }, "functions": { "port": 5001 }, "ui": { "enabled": true, "port": 4000 },
    "singleProjectMode": true
  }
}
```

```bash
firebase emulators:start --import=./seed --export-on-exit      # seed data, persist between runs
firebase emulators:exec --only firestore,auth "npm test"        # CI: start, run tests, stop
```

```kotlin
// Android debug builds → emulators (10.0.2.2 = host machine from the Android emulator)
if (BuildConfig.USE_FIREBASE_EMULATORS) {
    Firebase.auth.useEmulator("10.0.2.2", 9099)
    Firebase.firestore.useEmulator("10.0.2.2", 8080)
    Firebase.database.useEmulator("10.0.2.2", 9000)
    Firebase.storage.useEmulator("10.0.2.2", 9199)
    Firebase.functions.useEmulator("10.0.2.2", 5001)
}
// Call useEmulator BEFORE any other use of each instance. Cleartext to 10.0.2.2 must be allowed in a debug network security config.
```

**What it gives you:**
- **free, fast, isolated development** (no risk to production data or bills),
- **rules unit tests and integration tests in CI**,
- **instrumented Android tests against real Firebase behavior** (create users in the Auth
  emulator, seed Firestore, run the UI test, and reset between tests with the emulator REST
  endpoints),
- trying triggers locally (a Firestore write triggers your function in the Functions emulator).

**Limits:**
- it isn't identical to production (quotas, some indexes, App Check, and performance differ),
- use **`demo-*` project IDs** so nothing can reach real resources,
- keep a small staging project for final end-to-end checks.

---

## Pitfalls

1. Public `downloadUrl`s for medical files.
2. Storage rules that check only `auth != null`.
3. Trusting client content types and sizes without server-side checks for sensitive flows.
4. Business-critical writes (bookings, payments) done directly from clients.
5. Non-idempotent event functions (duplicate notifications or charges). Self-triggering loops.
6. Secrets in function code or committed `.env` files.
7. Rules edited in the console and never tested.
8. Developing against production. No emulator in CI.
9. A functions region far from the Firestore location (latency and egress).

---

## Interview questions

1. How do you protect patient-uploaded files in Firebase Storage?
2. Why use a callable function for booking instead of a client transaction?
3. Event-triggered functions are at-least-once. What does that mean for your code?
4. How do you avoid infinite trigger loops?
5. Cloud Functions vs a Kotlin backend: how do you split responsibilities?
6. How do you test security rules?
7. What does the Emulator Suite give you, and what are its limits?

---

## Exercises

1. **Lab-result uploads.** Implement resumable uploads in a WorkManager worker (persisting the
   session URI), per-user paths, rules with size/type checks, and care-team read access via
   cross-service rules. Serve downloads through a function that issues 10-minute signed URLs.
2. **Booking callable.** Implement `bookAppointment` with App Check enforcement, a transaction and
   idempotency. Deny direct client writes in the rules. Test concurrent bookings in the emulator.
3. **Triggers.** Implement `onDoctorUpdated` denormalization and an `onDocumentCreated` trigger on
   messages that sends an FCM data message, idempotently (dedup by `event.id`).
4. **Rules test suite.** Write at least 15 rules tests across Firestore, RTDB and Storage (allowed
   and denied), and run them in CI with `firebase emulators:exec`.
5. **Emulator-backed UI test.** Write an instrumented Compose test that signs in an emulator user,
   seeds a thread, sends a message, and asserts it appears, resetting emulator data between tests.

---

## Resources (with what you'll learn there)

### Official documentation
- **Cloud Storage for Firebase (Android)**: https://firebase.google.com/docs/storage/android/start
  - Uploads (pause/resume, sessions), downloads, metadata, and listing files.
- **Storage security rules**: https://firebase.google.com/docs/storage/security
  - Conditions on size, type, metadata, and cross-service rules with Firestore.
- **Cloud Functions for Firebase**: https://firebase.google.com/docs/functions
  - 2nd gen, triggers (HTTP, callable, Firestore, RTDB, Storage, Auth, scheduled, task queues),
    configuration, secrets, and regions.
- **Call functions from your app (callable)**: https://firebase.google.com/docs/functions/callable
  - Auth/App Check context, error codes, the Android client, and App Check enforcement and
    replay protection.
- **Tips and tricks / idempotency and retries**: https://firebase.google.com/docs/functions/tips and https://firebase.google.com/docs/functions/retries
  - Cold starts, global scope, idempotent functions, and retry semantics.
- **Firebase Extensions**: https://extensions.dev/
  - The catalog of prebuilt backend features.
- **Firebase Data Connect**: https://firebase.google.com/docs/data-connect
  - The PostgreSQL-backed Firebase backend with generated SDKs.
- **Firebase AI Logic**: https://firebase.google.com/docs/ai-logic
  - Calling Gemini from apps with App Check, and its pricing and privacy considerations.
- **Firebase Local Emulator Suite**: https://firebase.google.com/docs/emulator-suite
  - Install, configure, connect apps, import/export data, `demo-` projects, and CI usage.
- **Test security rules**: https://firebase.google.com/docs/rules/unit-tests
  - `@firebase/rules-unit-testing` APIs and examples for Firestore, RTDB and Storage.

### Articles and talks (search by exact title)
- **"Firebase Security Rules: the complete guide"** / **"Security Rules and Auth"** (Firebase YouTube series)
  - Patterns for role-based and relationship-based access, plus common holes.
- **"Cloud Functions 2nd gen: what's new"** (Google Cloud blog)
  - Concurrency, timeouts, instance sizes, and the Eventarc-based triggers.
- **"Unit testing security rules with the Firebase Emulator Suite"** (Firebase blog)
  - Setting up rules tests in CI.
- **"Avoiding infinite loops in Cloud Functions"** / **"Idempotent Cloud Functions"** (Google Cloud docs and community posts)
  - Patterns to detect self-triggered writes and deduplicate events.

---

## Checklist

- [ ] Medical files are protected by rules, signed URLs and size/type checks
- [ ] Bookings go through an App Check-enforced, idempotent callable function
- [ ] Event functions are idempotent and loop-safe
- [ ] Rules for all three products have unit tests running in CI
- [ ] My app runs fully against the Emulator Suite in debug and tests

## My notes

_Write your 5-line summary here after finishing the file._
