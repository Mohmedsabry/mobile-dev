# Phase 17: Android Platform Features — Overview

**Weeks:** 50–54 (each file can also be studied on its own, whenever a feature needs it)  
**Goal:** Know the platform features that product teams ask for most: adaptive UI, maps and
location, money (Play Billing, payments, ads), Play in-app updates, on-device AI, camera and
media, Bluetooth and Health Connect, biometrics and passkeys, widgets and Wear OS. For each one,
know the APIs, the **Play policies**, the privacy rules, and the failure modes. Interviews for
senior roles often ask "how would you build X?" about exactly these features.

## Files in order

1. [Adaptive Layouts, Foldables, Edge-to-Edge and Predictive Back](01-adaptive-layouts-edge-to-edge-and-predictive-back.md)
1. [Maps and Location](02-maps-and-location.md)
1. [Google Play Billing (In-App Purchases and Subscriptions)](03-google-play-billing.md)
1. [Payments Outside Play: Paymob, Stripe and Google Pay](04-payments-paymob-stripe-google-pay.md)
1. [Ads with AdMob, Consent (UMP) and Ad Policies](05-ads-admob-and-consent.md)
1. [In-App Updates, In-App Review and Other Play Core Features](06-in-app-updates-review-and-play-features.md)
1. [On-Device AI: ML Kit, Gemini Nano and LiteRT](07-on-device-ai.md)
1. [Camera and Media: CameraX, Photo Picker and Media3](08-camera-and-media.md)
1. [Bluetooth Low Energy and Health Connect](09-bluetooth-ble-and-health-connect.md)
1. [Biometrics and Passkeys](10-biometrics-and-passkeys.md)
1. [Widgets (Glance), Wear OS, Android TV and Android Auto](11-widgets-wear-os-tv-and-auto.md)
1. [Video Calls with WebRTC: Doctor–Patient Teleconsultation](12-video-calls-webrtc.md)

## How this phase connects to the rest

- Adaptive layouts build on Phase 3 (Compose layouts, navigation).
- Billing, payments and passkeys depend on server work from Phase 11 (auth, webhooks,
  idempotency) and Phase 8 (HMAC webhook verification in file 05, Keystore in file 02).
- Ads, maps, Health Connect, camera and location all need runtime permissions and data
  declarations from Phase 2 file 04 and Phase 8 file 04 (privacy, Data safety form).
- In-app updates connect to Phase 9 file 03 (staged rollouts, forced update flags) and Phase 16
  file 04 (Remote Config).
- On-device AI connects to Phase 7 (model size, startup, memory) and Phase 16 (Firebase AI Logic).

## Capstone (end of phase)

"MedicaProf Platform Pack", built in a sample project (or behind flags in MedicaProf / Pro):
- **Adaptive:** the doctor's appointment list uses `ListDetailPaneScaffold` on tablets and
  foldables, the app is fully edge-to-edge, and predictive back works on every screen.
- **Maps:** a "clinics near me" map with clustering, approximate-location support, and a
  "directions" intent.
- **Money:** a Pro subscription with Play Billing, verified on the server with RTDN, **and**
  booking a physical clinic visit paid with Paymob, with HMAC-verified callbacks. Write a short
  note that explains which flow must use Play Billing and why.
- **Ads (patient app only, optional):** an adaptive banner shown after UMP consent, never on
  medical screens.
- **Updates:** a flexible in-app update with a "restart to update" snackbar, plus an immediate
  update for high-priority releases. The in-app review prompt appears after a successful
  booking.
- **AI:** on-device document scanning for lab reports, plus ML Kit translation EN↔AR of the
  scanned text, with a clear "not medical advice" label.
- **Devices:** read blood pressure from Health Connect, plus a BLE demo against a nRF Connect
  simulated Blood Pressure service.
- **Security:** biometric unlock with a Keystore-bound `CryptoObject` and a passkey sign-in.
- **Glance:** a widget for the doctor's "next appointment", and a Wear OS tile (optional).

## Done when

- [ ] Every file's checklist is ticked in [PROGRESS.md](../PROGRESS.md)
- [ ] The capstone runs on a phone, a tablet or foldable emulator, and (optionally) a Wear emulator
- [ ] You can explain the Play policy for every money flow without notes
- [ ] You can explain each file's main idea in 2 minutes without notes
