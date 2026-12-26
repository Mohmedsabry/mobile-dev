# Payments Outside Play: Paymob, Stripe and Google Pay

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** file 03 (which flows may use other payments), Phase 8 file 05 (HMAC), Phase 11 files 01 (idempotency) and 06 (queues, outbox)

## Why it matters

Patients pay for **real-world services**: clinic appointments, home visits, lab tests,
medicine delivery. These payments **must not** go through Play Billing (file 03). They go through
a **payment gateway**. In Egypt and the region that is often Paymob (cards, mobile wallets,
Fawry-style cash references, installments). Internationally it's often Stripe. Google Pay sits
on top of either.

Payments are **distributed systems with money**:
- the network fails after the user paid,
- the user closes the app during 3-D Secure,
- callbacks arrive twice, late, or out of order.

A senior designs the **order state machine on the server**, trusts only **verified server
callbacks**, and never touches raw card numbers.

---

## 1. Core rules (any gateway)

1. **The server creates the payment and owns the truth.** The app never sends "amount = 300" and
   says "paid". The server computes the amount from the booking.
2. **Never handle raw card data in your app or server.** Use the gateway's hosted page or native
   SDK, which tokenizes cards. This keeps you in the simplest **PCI DSS** level (SAQ A). Storing
   or logging a card number is a serious breach.
3. **The app's "success" screen is not proof of payment.** Only a **verified webhook/callback**
   (or a server-side status query) marks an order as paid.
4. **Idempotency everywhere** (Phase 11 file 01):
   - creating a payment uses an idempotency key (double taps, retries),
   - webhook processing is idempotent (the same callback can arrive 3 times).
5. **Money is stored as an integer in minor units** (piasters / cents: `30000` = 300.00 EGP) plus
   a currency code. Never use `Double`.
6. **Reconcile.** A daily job compares your orders with the gateway's transaction report. It
   catches missed webhooks.

### The order state machine

```
CREATED ──create payment──▶ PAYMENT_PENDING ──webhook success──▶ PAID ──▶ (CONFIRMED booking)
   │                              │
   │                              ├──webhook failure──▶ PAYMENT_FAILED (user can retry)
   │                              └──timeout (e.g. 30 min, no webhook)──▶ query gateway ──▶ PAID / EXPIRED
   └──user cancels──▶ CANCELLED
PAID ──doctor cancels / refund──▶ REFUND_PENDING ──webhook──▶ REFUNDED
```

- **Hold the slot** while payment is pending (with an expiry), so two patients can't pay for the
  same slot. Release it when the payment fails or expires (Phase 11, transactions and locks).
- Store **every** gateway event (raw payload, received time, verification result) in a
  `payment_events` table. It's your audit log for disputes (Phase 11 file 05, audit logs).

---

## 2. Paymob (Egypt and the region)

Paymob supports cards (Visa, Mastercard, Meeza), mobile wallets (Vodafone Cash and others),
cash/kiosk reference payments, installments (for example valU), and Apple/Google Pay in some
setups. The modern integration is the **Intention API** with **Unified Checkout**, or Paymob's
native mobile SDK.

> Paymob's API and field names change over time. Always check developers.paymob.com for the current
> endpoints. The flow below is the stable idea.

### Flow

```
App ── POST /bookings/{id}/payments ──▶ Your server
Your server ── POST /v1/intention/ (secret key, amount, currency, payment_methods, billing_data,
               special_reference = your order id, notification_url) ──▶ Paymob
Paymob ──▶ client_secret
Your server ──▶ App: { clientSecret, publicKey }
App ── opens Paymob SDK / Unified Checkout with publicKey + clientSecret ──▶ user pays (3-D Secure)
Paymob ── POST notification_url (transaction callback with HMAC) ──▶ Your server  ← THE TRUTH
Paymob ── redirects / SDK result ──▶ App (only a hint: "probably succeeded")
App ── polls GET /bookings/{id} until PAID or FAILED (or listens for a push) ──▶ shows result
```

### Server: create the intention (Ktor sketch)

```kotlin
post("/bookings/{id}/payments") {
    val user = call.principal<UserPrincipal>()!!
    val booking = bookings.getForPatient(call.parameters["id"]!!, user.id)
    val idemKey = call.request.header("Idempotency-Key") ?: return@post call.respond(HttpStatusCode.BadRequest)

    val payment = payments.findByIdempotencyKey(idemKey) ?: run {
        val order = payments.createOrder(booking, amountMinor = booking.feeMinor, currency = "EGP", idemKey)
        val intention = paymob.createIntention(
            amountCents = order.amountMinor,
            currency = order.currency,
            paymentMethods = listOf(config.cardIntegrationId, config.walletIntegrationId),
            specialReference = order.id,                     // your id, comes back in the callback
            billingData = BillingData.minimal(user),         // only the fields Paymob requires
            notificationUrl = "${config.publicBaseUrl}/webhooks/paymob",
        )
        payments.attachIntention(order.id, intention.id, intention.clientSecret)
    }
    call.respond(PaymentStart(clientSecret = payment.clientSecret, publicKey = config.paymobPublicKey))
}
```

- The **secret key** and the **HMAC secret** live only on the server (secret manager, Phase 12).
- The **public key** can be in the app.

### Server: verify the callback with HMAC (Phase 8 file 05)

Paymob signs the transaction callback with **HMAC-SHA512**. You rebuild the string from a fixed
list of fields of the transaction object, **in the documented order**, and compare it with the
`hmac` value in **constant time**.

```kotlin
// The exact field list and order come from Paymob's "HMAC calculation" docs — keep it in one place and test it.
private val TRANSACTION_HMAC_FIELDS = listOf(
    "amount_cents", "created_at", "currency", "error_occured", "has_parent_transaction", "id",
    "integration_id", "is_3d_secure", "is_auth", "is_capture", "is_refunded", "is_standalone_payment",
    "is_voided", "order.id", "owner", "pending", "source_data.pan", "source_data.sub_type",
    "source_data.type", "success",
)

fun verifyPaymob(obj: JsonObject, receivedHmac: String, secret: ByteArray): Boolean {
    val data = TRANSACTION_HMAC_FIELDS.joinToString("") { path -> obj.readPath(path).toPaymobString() }
    val mac = Mac.getInstance("HmacSHA512").apply { init(SecretKeySpec(secret, "HmacSHA512")) }
    val expected = mac.doFinal(data.toByteArray(Charsets.UTF_8)).toHex()
    return MessageDigest.isEqual(expected.toByteArray(), receivedHmac.lowercase().toByteArray())
}

post("/webhooks/paymob") {
    val body = call.receive<JsonObject>()
    val hmac = call.request.queryParameters["hmac"].orEmpty()
    val obj = body["obj"]!!.jsonObject
    paymentEvents.store(provider = "paymob", raw = body, verified = verifyPaymob(obj, hmac, secret))
    if (!verifyPaymob(obj, hmac, secret)) return@post call.respond(HttpStatusCode.Unauthorized)

    // idempotent: same transaction id processed once (unique index on provider + transaction id)
    payments.applyGatewayResult(
        orderRef = obj.readPath("order.merchant_order_id") /* or special_reference */,
        transactionId = obj.readPath("id"),
        success = obj.readPath("success") == "true",
        pending = obj.readPath("pending") == "true",
        amountMinor = obj.readPath("amount_cents").toLong(),   // CHECK it equals the order amount
    )
    call.respond(HttpStatusCode.OK)  // reply fast; do heavy work (emails, push) via the outbox
}
```

**Check these in the callback:** a valid HMAC, the **amount and currency equal your order**, the
order is in `PAYMENT_PENDING`, and the transaction id hasn't been processed before. Booleans must
be formatted exactly as Paymob expects (`"true"` / `"false"`) when building the HMAC string.
Write a unit test with a real sample payload from the docs.

### Cash and wallet payments
- **Kiosk / reference-code payments:** the user gets a reference number and pays later at a
  shop. The order stays `PAYMENT_PENDING` for hours or days. Hold the appointment slot only for a
  limited time, and say so clearly in the UI.
- **Wallets:** the user approves in their wallet app or by OTP. The app may be killed meanwhile.
  This is another reason why only the server's state counts.

---

## 3. Stripe (international)

> Stripe doesn't currently onboard businesses based in Egypt (check the list of supported
> countries). It's still the reference design for payment APIs, and it's widely used abroad.

### Flow
1. The server creates a **PaymentIntent** (`amount`, `currency`, `customer`,
   `automatic_payment_methods`), with an `Idempotency-Key` header. It returns the
   `client_secret` (plus an ephemeral key and the customer id, if you save cards).
2. The app shows **PaymentSheet**: Stripe's ready-made UI for cards, Google Pay, 3-D Secure, and
   saved cards.
3. Stripe sends a **webhook**, `payment_intent.succeeded` or `payment_intent.payment_failed`,
   signed with the `Stripe-Signature` header (HMAC-SHA256 over `timestamp.payload`, with a
   tolerance for replay protection). Verify it with the official library:
   `Webhook.constructEvent(payload, sigHeader, endpointSecret)`.

```kotlin
// Android, Stripe Android SDK (Compose)
@Composable
fun PayWithStripe(start: PaymentStart, onResult: (PaymentSheetResult) -> Unit) {
    val paymentSheet = rememberPaymentSheet(onResult)
    Button(onClick = {
        paymentSheet.presentWithPaymentIntent(
            start.clientSecret,
            PaymentSheet.Configuration(
                merchantDisplayName = "MedicaLab",
                googlePay = PaymentSheet.GooglePayConfiguration(
                    environment = PaymentSheet.GooglePayConfiguration.Environment.Test,
                    countryCode = "US",
                ),
            ),
        )
    }) { Text(stringResource(R.string.pay_now)) }
}
// PaymentSheetResult.Completed → show "processing", then wait for the server to confirm PAID.
```

**Concepts worth knowing even if you use Paymob:**
- **Authorize then capture** (`capture_method = manual`): hold the money when booking, and
  capture it after the visit. Cancel the hold if the doctor cancels. This is useful for no-show
  policies.
- **SetupIntent:** save a card for later without charging it now.
- **Strong Customer Authentication / 3-D Secure:** the SDK handles the challenge.
- **Disputes / chargebacks:** keep evidence (booking, visit record, audit logs).

---

## 4. Google Pay

The Google Pay API returns an **encrypted payment token** that your **gateway** processes. You
never see card numbers.

- **Easiest:** enable Google Pay inside the gateway's SDK (Stripe PaymentSheet, Paymob's
  checkout if your account supports it).
- **Direct integration:** `PaymentsClient` → `isReadyToPay` → `loadPaymentData` with a
  `PaymentDataRequest` JSON. `tokenizationSpecification.type = "PAYMENT_GATEWAY"` with your
  gateway's name and merchant id. Then send the token to your server, which sends it to the
  gateway. Use the official **Compose Pay button** library
  (`com.google.pay.button:compose-pay-button`) for the branded button.
- Google Pay has its own **brand guidelines and production access** request (you send
  screenshots of your integration for approval).

---

## 5. Client architecture and UX

```
:feature:checkout
  CheckoutViewModel
    - startPayment(): POST /bookings/{id}/payments (Idempotency-Key = UUID kept in SavedStateHandle)
    - opens gateway SDK
    - onGatewayResult(): don't trust it → state = Verifying
    - poll GET /bookings/{id} every 2 s for up to ~60 s, or wait for an FCM data message
    - state = Paid | Failed(reason) | StillPending (show "We'll notify you")
```

- Keep the idempotency key in `SavedStateHandle`, so it survives process death (Phase 2 file 02).
  After a crash, the app resumes the same payment instead of creating a second one.
- **Process death during 3-D Secure:** when the app restarts, load the order state from the
  server. Never show "Payment failed" just because the SDK callback was lost.
- **Clear messages:** "Payment received, booking confirmed", "Payment is being verified" (with a
  push notification later), "Payment failed. You were not charged" (only when the server says so).
- **Prevent double payment:** disable the button while a request is running, and the server
  returns the existing payment for the same idempotency key.
- **Receipts:** generate them on the server (PDF or email) with an invoice number. In Egypt,
  check the e-invoice / e-receipt requirements for your business type.
- **Localization:** amounts formatted with the user's locale (`NumberFormat.getCurrencyInstance`
  with `Currency.getInstance("EGP")`), in Arabic digits if the app uses them.

---

## 6. Refunds, cancellations and medical-specific rules

- **Refund policy** (doctor cancels: full refund; patient cancels less than 24 hours before:
  partial) is **business logic on the server**, in one place, and tested.
- Refunds are asynchronous: `REFUND_PENDING` → webhook → `REFUNDED`. Tell the user how long the
  money takes to arrive (cards: days; wallets: faster).
- **Splitting money with doctors / clinics** (marketplace): you need a gateway feature for split
  payments or payouts (Stripe Connect; check Paymob's options), plus KYC for doctors. Don't hold
  other people's money in your own account without legal advice.
- **No medical data in payment metadata.** The gateway doesn't need "psychiatry consultation".
  Send a neutral description ("Appointment #A1234") and minimal billing data.

---

## 7. Testing

- **Sandbox / test mode** for every gateway, with its test cards (success, decline, 3-D Secure
  challenge, insufficient funds).
- **Webhook tests:** unit-test HMAC / signature verification with recorded payloads. Test a
  wrong signature, a duplicate event, a wrong amount, and a webhook that arrives **before** the
  app's result.
- **Local webhooks:** use a tunnel (ngrok, Cloudflare Tunnel) or Stripe CLI `stripe listen`.
- **Chaos tests:** kill the app during 3-D Secure, turn off the network right after paying,
  double-tap "Pay". The order must end up correct and charged once.
- **Reconciliation job test:** a missed webhook must be fixed by the daily job.

---

## Pitfalls

- Marking an order as paid from the app's callback instead of the verified webhook.
- Amount computed or sent by the client.
- Not checking the amount and currency in the webhook (someone can pay 1 EGP for a 300 EGP order).
- HMAC compared with `==` instead of constant time, or built with fields in the wrong order.
- Non-idempotent webhook handling, so the booking is confirmed twice or the patient gets two emails.
- `Double` for money.
- Logging full callback payloads that include personal data, in plain logs.
- Using a gateway for digital in-app goods (Play policy violation) or Play Billing for
  physical services.
- No timeout / expiry for pending payments, so slots stay blocked forever.
- Secret keys in the APK.

---

## Interview questions

1. Why is the app's payment result not enough to confirm a booking?
2. Draw the order state machine for a paid appointment.
3. How do you verify a Paymob or Stripe webhook?
4. How do you prevent double charging when the user taps "Pay" twice or the app crashes?
5. Why store money as integer minor units?
6. What is PCI DSS SAQ A, and how do hosted fields or SDKs help?
7. What's the difference between authorize and capture, and when would you use it?
8. How do you handle cash/kiosk payments that complete hours later?
9. What does reconciliation catch?

---

## Exercises

1. **State machine.** Implement the payment order state machine in your Ktor server with
   PostgreSQL. Transitions in one place, with unit tests for every allowed and forbidden
   transition.
2. **Paymob sandbox.** Create a Paymob test account. Build `POST /bookings/{id}/payments`
   (Intention API) and `POST /webhooks/paymob` with HMAC verification and idempotency. Pay with
   test cards from the app.
3. **Webhook test suite.** Record 5 callback payloads (success, failure, pending, refund,
   duplicate) and write tests for each, including a tampered one.
4. **Checkout screen.** Build the checkout ViewModel with idempotency key in `SavedStateHandle`,
   a Verifying state with polling, and a "still pending" state. Test process death during payment.
5. **Reconciliation.** Write a daily job that lists the gateway's transactions for yesterday and
   fixes orders whose webhook was missed.
6. **Stripe (optional).** Do the same flow with Stripe test mode and PaymentSheet, and compare the
   two APIs in a short ADR (Phase 13 file 03).

---

## Resources (with what you'll learn there)

### Official documentation
- **Paymob Developers**: https://developers.paymob.com/paymob-docs
  - The Intention API, Unified Checkout, the native Android SDK, integration ids per payment
    method, and the transaction callback format.
- **Paymob: HMAC calculation**: https://developers.paymob.com/paymob-docs/developers/webhook-callbacks-and-hmac/hmac/hmac-transaction-callback
  - The exact field list and order for transaction, card token and redirection callbacks, and a
    worked example.
- **Stripe: Accept a payment (Android, PaymentSheet)**: https://docs.stripe.com/payments/accept-a-payment?platform=android
  - Server PaymentIntent creation, PaymentSheet in Compose, Google Pay, and handling results.
- **Stripe: Webhooks and signature verification**: https://docs.stripe.com/webhooks
  - Event delivery, retries, the `Stripe-Signature` scheme, replay tolerance, and best practices.
- **Stripe: Idempotent requests**: https://docs.stripe.com/api/idempotent_requests
  - How idempotency keys work and how long they're kept. A model for your own APIs.
- **Stripe: Place a hold on a payment method**: https://docs.stripe.com/payments/place-a-hold-on-a-payment-method
  - Authorize-then-capture, hold durations, and cancelling holds.
- **Google Pay API for Android**: https://developers.google.com/pay/api/android/overview
  - `PaymentsClient`, `isReadyToPay`, gateway tokenization, brand guidelines and the production
    access checklist.
- **Compose Pay Button**: https://github.com/google-pay/compose-pay-button
  - The official branded Google Pay button for Compose.
- **PCI DSS: Self-Assessment Questionnaire A**: https://www.pcisecuritystandards.org/document_library/
  - What "fully outsourced card handling" means and why it's the easiest compliance level.

### Articles and books (search by exact title)
- **"Designing robust and predictable APIs with idempotency"** (Brandur Leach, Stripe blog)
  - The classic article on idempotency keys, atomic phases and recovery points in payment systems.
- **"Implementing Stripe-like Idempotency Keys in Postgres"** (Brandur Leach)
  - A full PostgreSQL implementation you can copy for your booking payments.
- **"Payments system design"** / **"Designing a payment system"** (Alex Xu, *System Design Interview Vol. 2*, chapter "Payment System")
  - Pay-in flow, ledger, reconciliation, retries, exactly-once delivery, and handling failed payments.
- **"Patterns for money"** (Martin Fowler, "Money" pattern in *Patterns of Enterprise Application Architecture*)
  - Why money is an amount + currency value object, and rounding rules.
- **"Stripe's guide to 3D Secure and SCA"** (stripe.com/guides/strong-customer-authentication)
  - Why 3-D Secure challenges happen and how they affect UX.

---

## Checklist

- [ ] My server creates payments, computes amounts, and owns the order state
- [ ] I verify webhooks (HMAC / signature, amount, currency, idempotency)
- [ ] My app never trusts the SDK result alone and survives process death mid-payment
- [ ] Money is integer minor units + currency everywhere
- [ ] I have refunds, expiry of pending payments and reconciliation
- [ ] I know which flows are Play Billing and which are gateway payments

## My notes

_Write your 5-line summary here after finishing the file._
