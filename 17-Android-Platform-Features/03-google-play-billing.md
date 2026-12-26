# Google Play Billing (In-App Purchases and Subscriptions)

> **Status:** ✅ Written in full · **Time:** ~7 hours · **Prerequisites:** Phase 11 files 01 (API design, idempotency) and 05 (server auth), Phase 8 file 03 (network security)

## Why it matters

If your app sells **digital** things inside the app (a "Pro" plan, premium features, extra
storage, content), Google Play requires **Google Play Billing**. Billing is where small bugs
cost real money:
- a purchase that is not acknowledged is **refunded automatically after 3 days**,
- a subscription that is not checked on the server can be faked,
- a missed "on hold" event gives paid features away for free.

A senior knows the purchase lifecycle, the server-side verification, the subscription states,
and the **policy** (what must use Play Billing and what must not).

> **Versions:** Play Billing Library (PBL) changes yearly, and Google sets deadlines for moving
> to newer versions. Code here follows PBL 7/8. Check the release notes for the version you use.

---

## 1. Policy first: what must use Play Billing?

| You sell | Payment method |
|---|---|
| Digital features or content used **in the app** (Pro plan, premium reports, ad removal, extra storage) | **Google Play Billing** (or an approved alternative billing program in some regions) |
| **Physical goods** (medicine delivery, lab kits) | your own payment provider (Paymob, Stripe, …). Play Billing is **not allowed** for these |
| **Physical / real-world services** (an in-person clinic visit, a home visit, a lab test at a branch) | your own payment provider |
| Peer-to-peer payments, donations to registered charities (with rules), bill payments | usually your own provider. Check the policy's exception list |

**For MedicaProf / MedicaLab:**
- "MedicaProf Pro, a monthly plan for doctors with analytics and unlimited clinics" is
  **digital** → Play Billing.
- "Pay for an in-person appointment at the clinic" is a **real-world service** → Paymob / Stripe
  (file 04).
- Live online consultations are a grey area that depends on how the policy treats services by a
  real professional. Read the **Payments policy** exceptions carefully, and ask Play support
  before launch if needed. (Apple has an explicit rule for one-to-one live services. Google's
  wording is different.)

**Alternative billing:** in some regions (for example the EEA, India, South Korea, and the US
after the Epic v. Google rulings) Google runs programs such as **user choice billing**,
**alternative billing only**, or **external offers**. They have their own fees, APIs and rules,
and they change often. Treat them as a separate project, with a lawyer and the current docs.

**Service fee (typical):** 15% for subscriptions, and 15% on the first $1M of revenue per year
for other products (30% after that). Check the current numbers.

---

## 2. Products in Play Console

- **One-time products:**
  - **Consumable:** can be bought again (credits, "one extra report export").
  - **Non-consumable:** bought once, owned forever ("lifetime Pro", "remove ads").
  - Newer PBL versions add **purchase options and offers for one-time products** (for example
    rent vs buy, pre-orders, discounts).
- **Subscriptions** have three levels:
  - **Subscription** (`medicaprof_pro`): the entitlement.
  - **Base plans** (`monthly`, `yearly`, `prepaid-monthly`): billing period, price per country,
    auto-renewing or prepaid.
  - **Offers** (`free-trial-7d`, `intro-50-off`): free trials, introductory prices, and
    eligibility rules (new customers only, upgrade, developer-determined).
- **Testing:** **license testers** (accounts added in Play Console) buy for free with test cards,
  and test subscriptions renew quickly (for example, a monthly plan renews every 5 minutes).
  The app must be uploaded to at least the internal testing track.

---

## 3. The client flow

```
connect → query products → show prices → launchBillingFlow → onPurchasesUpdated
       → send token to YOUR server → server verifies + grants + acknowledges
       → app refreshes entitlement from YOUR server
```

### Connect

```kotlin
class BillingDataSource(
    context: Context,
    private val scope: CoroutineScope,
    private val api: EntitlementApi,          // your backend
) : PurchasesUpdatedListener {

    private val client = BillingClient.newBuilder(context)
        .setListener(this)
        .enablePendingPurchases(
            PendingPurchasesParams.newBuilder().enableOneTimeProducts().build()
        )
        .enableAutoServiceReconnection()      // PBL 8+: reconnects automatically
        .build()

    fun start() {
        client.startConnection(object : BillingClientStateListener {
            override fun onBillingSetupFinished(result: BillingResult) {
                if (result.responseCode == BillingClient.BillingResponseCode.OK) {
                    scope.launch { refreshPurchases() }   // handle purchases made while the app was closed
                }
            }
            override fun onBillingServiceDisconnected() { /* PBL < 8: retry with backoff */ }
        })
    }
```

### Query products and show **localized** prices

```kotlin
    suspend fun loadProPlans(): List<ProductDetails> {
        val params = QueryProductDetailsParams.newBuilder()
            .setProductList(listOf(
                QueryProductDetailsParams.Product.newBuilder()
                    .setProductId("medicaprof_pro")
                    .setProductType(BillingClient.ProductType.SUBS)
                    .build()
            ))
            .build()
        val result = client.queryProductDetails(params)   // billing-ktx
        return result.productDetailsList.orEmpty()
    }
```

- **Never hard-code prices.** Show `pricingPhases.pricingPhaseList[i].formattedPrice` from
  `subscriptionOfferDetails`. It's localized (EGP, EUR, …).
- One product has several **offers** (one per base plan, plus the offers you are eligible for).
  Each has an `offerToken`. Choose the one to show (for example, the free trial if the user is
  eligible, otherwise the base plan).

### Launch the purchase

```kotlin
    fun buy(activity: Activity, product: ProductDetails, offerToken: String, userId: String) {
        val params = BillingFlowParams.newBuilder()
            .setProductDetailsParamsList(listOf(
                BillingFlowParams.ProductDetailsParams.newBuilder()
                    .setProductDetails(product)
                    .setOfferToken(offerToken)
                    .build()
            ))
            .setObfuscatedAccountId(sha256(userId))   // links the purchase to YOUR user, no PII
            .build()
        client.launchBillingFlow(activity, params)
    }
```

### Handle the result

```kotlin
    override fun onPurchasesUpdated(result: BillingResult, purchases: List<Purchase>?) {
        when (result.responseCode) {
            BillingClient.BillingResponseCode.OK -> purchases?.forEach { handle(it) }
            BillingClient.BillingResponseCode.USER_CANCELED -> { /* do nothing */ }
            BillingClient.BillingResponseCode.ITEM_ALREADY_OWNED -> scope.launch { refreshPurchases() }
            else -> { /* show error, log result.debugMessage (no PII) */ }
        }
    }

    private fun handle(purchase: Purchase) {
        when (purchase.purchaseState) {
            Purchase.PurchaseState.PURCHASED -> scope.launch {
                // the server verifies with Google, grants, and acknowledges
                api.verifyPlayPurchase(purchase.purchaseToken, purchase.products)
            }
            Purchase.PurchaseState.PENDING -> { /* show "payment pending" (cash payment, slow card) — do NOT grant */ }
            else -> Unit
        }
    }

    suspend fun refreshPurchases() {
        val subs = client.queryPurchasesAsync(
            QueryPurchasesParams.newBuilder().setProductType(BillingClient.ProductType.SUBS).build()
        )
        subs.purchasesList.filter { !it.isAcknowledged && it.purchaseState == Purchase.PurchaseState.PURCHASED }
            .forEach { handle(it) }
    }
}
```

**Key rules:**
- Call `queryPurchasesAsync` on **every app start / resume**. Purchases can complete while the
  app is closed (pending payments, purchases on another device, purchases from the Play Store
  directly, or a crash just after paying).
- **Acknowledge within 3 days**, or Google refunds the purchase. Acknowledge from the server
  (Play Developer API) after granting, or from the client with `acknowledgePurchase` after the
  server confirms. Consumables are **consumed** instead (`consumeAsync`), which also
  acknowledges them.
- **Pending purchases** (cash payments at a store, slow payment methods, which are common in
  Egypt and other markets) must not unlock anything until they become `PURCHASED`.
- `queryPurchaseHistoryAsync` was removed in PBL 8. Use your server records, or
  `queryPurchasesAsync` for active purchases.

---

## 4. Server-side verification (required for a real app)

The client is not trusted (Phase 8). A rooted device can fake `onPurchasesUpdated`. **Your
server decides who has Pro.**

1. The app sends the `purchaseToken` to your server (authenticated user, HTTPS).
2. The server calls the **Google Play Developer API** with a service account:
   - subscriptions: `purchases.subscriptionsv2.get(packageName, token)`,
   - one-time products: `purchases.products.get` (or the newer product purchase API, if available).
3. The server checks:
   - the `packageName` and product match,
   - the state is active,
   - the `obfuscatedExternalAccountId` matches the user (stops token sharing between accounts),
   - the **token has not already been used by another user** (store tokens with a unique index).
4. The server **grants** the entitlement in its database (idempotently, Phase 11 file 01),
   then **acknowledges**.
5. The app reads the entitlement from **your** API (`GET /me/entitlements`), not from the
   billing library.

```kotlin
// Ktor server sketch (Phase 11 file 02)
post("/billing/play/verify") {
    val user = call.principal<UserPrincipal>()!!
    val req = call.receive<VerifyPlayPurchase>()
    val sub = playApi.purchases().subscriptionsv2().get(PACKAGE, req.purchaseToken).execute()

    require(sub.externalAccountIdentifiers?.obfuscatedExternalAccountId == sha256(user.id)) { "account mismatch" }
    val active = sub.subscriptionState in setOf("SUBSCRIPTION_STATE_ACTIVE", "SUBSCRIPTION_STATE_IN_GRACE_PERIOD")
    val expiry = sub.lineItems.maxOf { Instant.parse(it.expiryTime) }

    entitlements.upsertFromPlay(user.id, req.purchaseToken, sub.linkedPurchaseToken, active, expiry) // unique token
    if (sub.acknowledgementState == "ACKNOWLEDGEMENT_STATE_PENDING") {
        playApi.purchases().subscriptions().acknowledge(PACKAGE, sub.lineItems.first().productId, req.purchaseToken, null).execute()
    }
    call.respond(entitlements.current(user.id))
}
```

### Real-time developer notifications (RTDN)
Subscriptions change **without** the app being open: renewals, cancellations, refunds, payment
failures. Google publishes these events to a **Cloud Pub/Sub** topic that you set in Play
Console.
- The notification contains only the **token and the type**. Always call
  `subscriptionsv2.get` again to get the real state. Never trust the notification type alone.
- Main types: `PURCHASED`, `RENEWED`, `CANCELED` (still active until expiry), `IN_GRACE_PERIOD`,
  `ON_HOLD`, `RECOVERED`, `PAUSED`, `RESTARTED`, `REVOKED` (refunded, remove access now),
  `EXPIRED`.
- Process them **idempotently** and out of order (Phase 11 file 06: queues, at-least-once
  delivery).
- Also poll the **Voided Purchases API** for refunds and chargebacks on one-time products.

---

## 5. Subscription states you must handle

| State | Access? | UX |
|---|---|---|
| Active | yes | normal |
| Canceled (but not expired) | **yes, until the expiry time** | "Your plan ends on 12 March", with a resubscribe button |
| Grace period (payment failed, retrying) | **yes** | banner: "Fix your payment method", with a deep link to Play subscriptions |
| Account hold (grace period ended, still failing) | **no** | "Your payment failed. Fix it to restore Pro" |
| Paused | no | "Pro resumes on …" |
| Expired / revoked | no | upsell |

- Deep link to manage a subscription:
  `https://play.google.com/store/account/subscriptions?sku=medicaprof_pro&package=com.medicaprof.pro`.
- **Upgrades and downgrades** (monthly → yearly): use `SubscriptionUpdateParams` with the old
  token and a **replacement mode** (`WITH_TIME_PRORATION`, `CHARGE_PRORATED_PRICE`, `DEFERRED`,
  …). The new purchase has a `linkedPurchaseToken` that points to the old one. Your server must
  move the entitlement and **stop** using the old token.
- **Price changes:** Play notifies users. For price increases, users may need to accept, or
  the subscription cancels. Read the price-change docs before you change prices.

---

## 6. Architecture

```
:core:billing      BillingDataSource (wraps BillingClient), interface BillingRepository
:data:entitlements EntitlementRepository — source of truth = your API, cached in DataStore/Room
:feature:paywall   PaywallViewModel → ProductDetails UI models, purchase actions
```

- Expose `entitlements: StateFlow<Entitlements>` from the repository. Features check
  `entitlements.isPro`, not the billing library.
- Cache entitlements locally with an expiry, so Pro still works offline for a while.
- Keep `BillingClient` in a singleton scope (one connection per app). Don't create one per
  screen.
- **Paywall UX:** show what Pro gives, show the localized price and the trial length, add a
  "restore purchases" button (it calls `refreshPurchases()` + server sync), and include links to
  the terms and privacy policy. Don't block core medical safety features behind a paywall.

---

## 7. Testing

- **Unit tests:** fake `BillingRepository` (purchase success, pending, cancelled, already owned,
  network error).
- **License testers** on the internal track, with test cards: "always approves", "always
  declines", "slow test card" (to test pending purchases).
- **Play Billing Lab** app: change the country, speed up subscription time, and test
  grace / hold states.
- **Server:** test RTDN handling with recorded Pub/Sub messages, including duplicates and
  out-of-order messages.
- Test **refund** flows: refund a test purchase from Play Console, check that the `REVOKED`
  notification removes access.

---

## Pitfalls

- Granting Pro on the client only, without server verification.
- Forgetting to acknowledge, so purchases get auto-refunded after 3 days.
- Not calling `queryPurchasesAsync` at startup, so purchases are lost after a crash.
- Granting access for `PENDING` purchases.
- Hard-coded prices instead of `formattedPrice`.
- Ignoring grace period / account hold / revoked states.
- Trusting the RTDN type without calling the API.
- Reusing one purchase token for several accounts (no unique constraint).
- Using Play Billing for physical goods, or a card form for digital goods. Both break the policy.
- One `BillingClient` per screen, leaking connections.

---

## Interview questions

1. Which purchases must use Play Billing, and which must not?
2. Walk through the purchase flow from showing a price to unlocking the feature.
3. Why verify purchases on the server, and what do you check?
4. What happens if you don't acknowledge a purchase?
5. What are RTDNs, and why must you re-fetch the subscription state?
6. Explain grace period vs account hold vs canceled.
7. How do upgrades work, and what is `linkedPurchaseToken`?
8. How do you handle pending purchases?
9. How do you test subscriptions without paying?

---

## Exercises

1. **Product setup.** In a test Play Console app, create `medicaprof_pro` with monthly and yearly
   base plans and a 7-day free trial offer for new customers.
2. **Billing module.** Build `:core:billing` with the client code above: connection, product
   query, localized paywall, purchase, pending handling, and a restore button.
3. **Server.** Add `/billing/play/verify` and an RTDN Pub/Sub handler to your Ktor server (Phase
   11). Store entitlements in PostgreSQL with a unique token index. Handle all states from
   section 5.
4. **Lifecycle tests.** With license testers: buy, let it renew, cancel, make the payment fail
   (grace period → hold), recover, refund. Check the server state after each step.
5. **Policy note.** Write a one-page note for MedicaProf: which flows use Play Billing, which use
   Paymob, and why, with links to the policy sections.

---

## Resources (with what you'll learn there)

### Official documentation
- **Google Play's billing system overview**: https://developer.android.com/google/play/billing
  - Products, the overall purchase flow, and how the library, Play Console and the Developer API
    fit together.
- **Integrate the Google Play Billing Library into your app**: https://developer.android.com/google/play/billing/integrate
  - Connection, querying products, launching the flow, processing and acknowledging purchases.
- **Play Billing Library release notes and migration guides**: https://developer.android.com/google/play/billing/release-notes
  - What changed per version (auto reconnection, removed history API, one-time product offers)
    and deprecation deadlines.
- **Backend integration (Fight fraud and abuse / Verify purchases)**: https://developer.android.com/google/play/billing/backend and https://developer.android.com/google/play/billing/security
  - Why and how to verify on the server, and how to use obfuscated account IDs.
- **Subscription lifecycle**: https://developer.android.com/google/play/billing/lifecycle/subscriptions
  - All states (grace period, hold, pause, cancel), upgrade/downgrade replacement modes, and
    what to show users.
- **Real-time developer notifications reference**: https://developer.android.com/google/play/billing/rtdn-reference
  - Message format and every notification type.
- **Google Play Developer API: purchases.subscriptionsv2**: https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2
  - The full `SubscriptionPurchaseV2` resource: states, line items, linked tokens.
- **Test Google Play Billing**: https://developer.android.com/google/play/billing/test
  - License testers, test cards, accelerated renewals, and Play Billing Lab.
- **Play Console Help: Payments policy**: https://support.google.com/googleplay/android-developer/answer/9858738
  - The rules on what needs Play Billing and the exceptions (physical goods, services, etc.).
- **Understanding Google Play's service fees**: https://support.google.com/googleplay/android-developer/answer/112622
  - Current fee levels for subscriptions and other products.
- **Alternative billing / user choice billing programs**: https://support.google.com/googleplay/android-developer/answer/13821247
  - Which regions have which programs, and their requirements.

### Samples, articles and talks (search by exact title)
- **"play-billing-samples"** (github.com/android/play-billing-samples)
  - Google's sample app and backend ("ClassyTaxi"), with subscriptions, server verification and RTDN.
- **"Subscriptions in Google Play: the new model"** (Android Developers blog / I/O talk)
  - Why subscriptions moved to subscriptions → base plans → offers, and how to migrate.
- **"Protect your app from purchase fraud"** (Android Developers Medium)
  - Server verification, obfuscated IDs, and token reuse attacks.
- **"RevenueCat blog: Google Play Billing guides"** (revenuecat.com/blog)
  - Clear practical guides on grace periods, account hold, price changes and testing. RevenueCat
    is also a paid SDK that hides much of this complexity.

---

## Checklist

- [ ] I can say which MedicaProf flows need Play Billing and which don't
- [ ] My client handles connect, products, purchase, pending and restore
- [ ] My server verifies, grants idempotently, acknowledges, and processes RTDN
- [ ] I handle every subscription state with the right UX
- [ ] I tested the full lifecycle with license testers

## My notes

_Write your 5-line summary here after finishing the file._
