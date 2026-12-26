# Phase 16: Firebase — Overview

**Weeks:** 47–49 (or study it right after Phase 5 if your apps already use Firebase heavily)  
**Goal:** Use Firebase as a senior engineer would: know each product's data model, limits, costs,
security rules and failure modes, and know when Firebase is the right tool and when a custom
backend (Phase 11) is better.

## Files in order

1. [Firebase Setup, Authentication and App Check](01-setup-auth-and-app-check.md)
1. [Cloud Firestore in Depth](02-cloud-firestore.md)
1. [Realtime Database and Presence](03-realtime-database-and-presence.md)
1. [Remote Config, A/B Testing, FCM and In-App Messaging](04-remote-config-ab-testing-and-messaging.md)
1. [Crashlytics, Analytics, Performance Monitoring and App Distribution](05-crashlytics-analytics-performance-distribution.md)
1. [Cloud Storage, Cloud Functions, Security Rules and the Emulator Suite](06-storage-functions-rules-and-emulators.md)
1. [Firebase in Kotlin Multiplatform](07-firebase-in-kmp.md)

## How this phase connects to the rest

- Security rules and App Check build on Phase 8 (including file 05, HMAC and integrity).
- Firestore and Realtime Database offline behavior builds on Phase 4 file 07 (offline-first) and
  Phase 10 file 06 (consistency, CAP).
- Remote Config and A/B testing extend Phase 9 file 03 (feature flags, staged rollouts).
- Firebase in KMP builds on Phase 14 file 01.

## Capstone (end of phase)

A "MedicaLab Live" feature set built on Firebase, tested entirely on the Emulator Suite:
- Firebase Auth (phone + Google) with App Check (Play Integrity) enforced,
- a live clinic queue ("your turn in 3 patients") in Realtime Database, with doctor presence,
- clinic chat in Firestore with offline support and security rules (patients see only their
  threads), with rules unit tests,
- a callable Cloud Function `bookAppointment` that enforces App Check and prevents double booking
  with a transaction,
- Remote Config flags (with real-time updates) gating the feature, plus a staged rollout tied to
  Crashlytics,
- Crashlytics + Analytics (no PHI, consent respected) + Performance traces,
- the shared repository layer moved to KMP with the GitLive SDK.

## Done when

- [ ] Every file's checklist is ticked in [PROGRESS.md](../PROGRESS.md)
- [ ] Capstone pushed to your MedicaLab repo, with rules tests in CI
- [ ] You can explain each file's main idea in 2 minutes without notes
