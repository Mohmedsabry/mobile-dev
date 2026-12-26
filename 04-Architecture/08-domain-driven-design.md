# Domain-Driven Design (DDD): Modeling Complex Business Domains

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01, 04 and 06 of this phase, Phase 1 file 03 (sealed/data/value classes)

## Why it matters

Most bugs in business apps aren't technical. They come from code that **doesn't match how the
business works**: a "booking" that means three different things in three places, rules spread across
ViewModels, SQL and backend controllers, and a model nobody dares to change.

**Domain-Driven Design** (Eric Evans, 2003) is a set of ideas for putting the business domain at the
center of the design:
- **Strategic DDD:** how to split a big system into parts with clear boundaries (bounded contexts).
  This drives modularization, microservices and team ownership.
- **Tactical DDD:** how to model the inside of one part (entities, value objects, aggregates, domain
  events) so business rules are explicit and protected.

Senior and staff engineers use DDD vocabulary in design reviews and system design interviews. And for
a medical product like MedicaProf, with appointments, clinics, payments, prescriptions and patients,
the domain is complex enough that DDD pays off.

---

## 1. Ubiquitous language

**One shared vocabulary** between domain experts (doctors, clinic staff, product) and engineers,
used **everywhere**: conversations, tickets, code, database, API and UI.

| Ambiguous today | Ubiquitous language (decided with domain experts) |
|---|---|
| "booking", "reservation", "appointment", "visit" used interchangeably | **Appointment** = a reserved time slot with a doctor; **Visit** = what happens when the patient arrives (check-in → consultation → follow-up) |
| "cancel" by patient vs by doctor vs no-show | **CancelledByPatient**, **CancelledByDoctor**, **NoShow** (different rules: refunds, penalties) |
| "doctor's clinic" | **Clinic** (a physical place) vs **Practice** (the doctor's business across clinics) |

- If the code says `Booking` but doctors say "appointment", every conversation needs translation, and
  translation causes bugs. **Rename the code.**
- Keep a short **glossary** in the repository (a Markdown file next to the domain module) and update
  it when you learn something new.
- The language is only valid **inside a context** (section 2): "Patient" may mean different things
  to the booking team and the medical records team. That's fine and expected.

---

## 2. Bounded contexts (strategic DDD)

A **bounded context** is a boundary inside which a model and its language are consistent. Different
contexts can model the "same" thing differently, for different purposes.

```
┌──────────────── Scheduling ────────────────┐   ┌──────────── Billing ────────────┐
│ Doctor (availability, slots)               │   │ Payer, Invoice, Refund           │
│ Appointment (slot, status, patient ref)    │──►│ "AppointmentCompleted" → invoice │
│ Patient = name + phone (to contact)        │   │ Patient = payer + payment method │
└────────────────────────────────────────────┘   └──────────────────────────────────┘
          │ AppointmentBooked
          ▼
┌──────────── Notifications ─────────┐   ┌──────── Medical Records ─────────────┐
│ Recipient, Channel (SMS/push),      │   │ Patient = full medical history,       │
│ Template, DeliveryAttempt           │   │ Diagnosis, Prescription (strict access)│
└─────────────────────────────────────┘   └───────────────────────────────────────┘
```

- Each context has its **own model**, its own code module (or service), and ideally **one owning
  team**.
- **A shared "Patient" class used everywhere is a trap.** It grows huge, every change breaks someone,
  and sensitive medical fields leak into contexts that shouldn't see them (Phase 8).
- **Subdomains** help prioritize:
  - **Core domain:** what makes the product special (for MedicaProf, maybe smart scheduling and the
    doctor workflow). Invest your best engineers and DDD effort here.
  - **Supporting subdomains:** needed, but not special (clinic setup, reporting).
  - **Generic subdomains:** solved problems: buy or use a library (authentication, payments via
    Paymob, SMS sending).

### Context mapping
How contexts relate:

| Relationship | Meaning |
|---|---|
| **Customer/Supplier** | the downstream team's needs influence the upstream team's API |
| **Conformist** | downstream simply accepts upstream's model (common with big external APIs) |
| **Anti-Corruption Layer (ACL)** | downstream translates the upstream model into its own, so the foreign model doesn't leak in |
| **Open Host Service / Published Language** | upstream offers a well-documented API/event schema for many consumers |
| **Shared Kernel** | a small model shared by two contexts (keep it tiny, change it together) |
| **Separate Ways** | no integration; duplicate instead |

```kotlin
// Anti-corruption layer: Paymob's model never leaks into Billing's domain
class PaymobPaymentGateway(private val api: PaymobApi) : PaymentGateway {     // PaymentGateway is Billing's port
    override suspend fun charge(invoice: Invoice): PaymentResult {
        val resp = api.createIntention(PaymobIntentionRequest(
            amount_cents = invoice.total.minorUnits, currency = invoice.total.currency.code, /* ... */))
        return when (resp.status) {
            "success" -> PaymentResult.Succeeded(PaymentReference(resp.id))
            "pending" -> PaymentResult.Pending(PaymentReference(resp.id))
            else      -> PaymentResult.Declined(reason = resp.data_message ?: "unknown")
        }
    }
}
```

### Bounded contexts → modules, services and teams
- In a **modular monolith** (the right default, Phase 13), each bounded context is a module with a
  public API and private internals (Phase 4 file 06).
- In **microservices**, a service should not be **smaller** than a bounded context. Splitting one
  context across services creates chatty, tightly coupled services.
- On **mobile**, feature modules often follow contexts (`:feature:scheduling`, `:feature:billing`),
  and the backend's contexts shape the API.
- **Conway's law:** systems mirror the communication structure of the teams that build them. Align
  context boundaries with team boundaries ("Team Topologies").

---

## 3. Tactical building blocks

### Value objects
Immutable, defined by their values, and **validate themselves**. Kotlin `value class` and `data
class` are perfect for them.

```kotlin
@JvmInline
value class PhoneNumber private constructor(val e164: String) {
    companion object {
        fun parse(raw: String, country: Country): Result<PhoneNumber> =
            PhoneRules.normalize(raw, country)                          // the same rules as Pro's phone validation
                ?.let { Result.success(PhoneNumber(it)) }
                ?: Result.failure(InvalidPhone(raw))
    }
}

data class Money(val minorUnits: Long, val currency: Currency) {
    init { require(minorUnits >= 0) { "Money cannot be negative" } }
    operator fun plus(other: Money): Money {
        require(currency == other.currency) { "Currency mismatch" }
        return copy(minorUnits = minorUnits + other.minorUnits)
    }
}

data class TimeSlot(val start: Instant, val end: Instant) {
    init { require(end > start) }
    fun overlaps(other: TimeSlot) = start < other.end && other.start < end
}
```

- **No primitive obsession:** a function taking `(String, String, Long)` is easy to call wrong. One
  taking `(PhoneNumber, ClinicId, Money)` isn't.
- An invalid value object **can't exist**, so validation isn't repeated everywhere.

### Entities
Objects with an **identity** that stays the same while their attributes change (`Appointment` with
`AppointmentId`). Two entities with equal fields but different IDs are different.

### Aggregates (the most important tactical idea)
An **aggregate** is a cluster of objects treated as **one unit for changes**, with one **aggregate
root** that protects the rules (**invariants**).

```kotlin
class DoctorSchedule private constructor(          // aggregate root
    val doctorId: DoctorId,
    val date: LocalDate,
    private val appointments: MutableList<Appointment>,
    private val events: MutableList<DomainEvent> = mutableListOf(),
) {
    fun book(slot: TimeSlot, patient: PatientRef): Appointment {
        require(appointments.none { it.isActive && it.slot.overlaps(slot) }) { "Slot already taken" }   // invariant
        require(activeCount() < MAX_PER_DAY) { "Daily limit reached" }                                // invariant
        val appt = Appointment.new(slot, patient)
        appointments += appt
        events += AppointmentBooked(appt.id, doctorId, slot)
        return appt
    }

    fun cancelByPatient(id: AppointmentId, now: Instant): CancellationOutcome {
        val appt = appointments.first { it.id == id }
        val outcome = if (appt.slot.start - now >= 24.hours) CancellationOutcome.FullRefund else CancellationOutcome.NoRefund
        appt.cancel(CancelReason.ByPatient)
        events += AppointmentCancelled(id, CancelReason.ByPatient, outcome)
        return outcome
    }

    fun pullEvents(): List<DomainEvent> = events.toList().also { events.clear() }
    private fun activeCount() = appointments.count { it.isActive }
}
```

**Aggregate rules (Vaughn Vernon's "Effective Aggregate Design"):**
1. **Protect invariants inside the boundary.** Everything that must be consistent **immediately**
   belongs in one aggregate ("no double booking for a doctor on a day").
2. **Keep aggregates small.** A huge `Clinic` aggregate with all doctors, all appointments and all
   patients causes locking conflicts and slow loads.
3. **Reference other aggregates by ID** (`PatientRef(id)`), not by object.
4. **One aggregate per transaction.** Changes to other aggregates happen through **domain events**
   with eventual consistency (Phase 11 file 07).
5. Use **optimistic locking** (a version column) so two concurrent bookings can't both succeed
   (Phase 11 file 04).

### Domain events
"Something important happened in the domain": `AppointmentBooked`, `AppointmentCancelled`. They
decouple contexts (Billing reacts to `AppointmentCompleted`), and they're published reliably with an
outbox (Phase 11 file 07).

### Repositories, domain services, factories
- **Repository:** loads and saves **whole aggregates** (`DoctorScheduleRepository.get(doctorId,
  date)`), hiding the database. One repository per aggregate root, not per table.
- **Domain service:** domain logic that doesn't belong to one entity (`SlotAvailabilityService`
  combining a doctor's schedule and the clinic's opening hours).
- **Application service / use case:** orchestrates (load aggregate → call domain method → save →
  publish events). It has no business rules itself (file 04, clean architecture).
- **Factory:** complex creation logic (`Appointment.new`, `DoctorSchedule.create`).

---

## 4. DDD and clean architecture together

```
UI / API controllers  →  Application layer (use cases: BookAppointment, CancelAppointment)
                                   │
                                   ▼
                         Domain layer (aggregates, value objects, domain events, domain services)
                                   ▲
Infrastructure (Room / PostgreSQL repositories, Paymob ACL, Kafka/outbox publishers) implements domain ports
```

- The **domain layer has no framework dependencies** (no Android, Ktor, Room annotations). It's pure
  Kotlin, so it's easy to test, and it can be shared with KMP and the server (Phase 14 file 07).
- **Mobile vs backend:** the backend is usually the **source of truth** for aggregates and
  invariants. The mobile app keeps a **read model** plus **client-side validation** (value objects
  like `PhoneNumber`) for fast feedback. Don't duplicate complex invariants on the client unless
  offline mode requires it (Phase 4 file 07).
- **Anemic domain model** (a well-known anti-pattern): entities are just data classes with
  getters/setters, and all rules live in "service" classes. It's fine for simple CRUD, but in a
  complex domain it spreads rules everywhere.

---

## 5. Discovering the model

- **Event Storming** (Alberto Brandolini): a workshop with sticky notes. Orange = domain events
  (past tense), blue = commands, yellow = actors, pink = hotspots (questions, conflicts), then group
  them into aggregates and contexts. Remote tools: Miro, FigJam.
- **Domain Storytelling:** domain experts tell a story ("the receptionist checks in the patient, then
  …") drawn as pictographs.
- **Example mapping** and real scenarios from doctors: ask "what happens when…?" ("…a doctor cancels
  a full day?", "…a patient is late by 20 minutes?").
- **Context map diagram:** draw contexts and their relationships, and keep it in the repository's
  docs.
- The model is **never finished**. When a conversation reveals a new concept ("oh, a *walk-in* isn't
  an appointment"), refactor the code toward the deeper insight.

---

## 6. When DDD is worth it (and when not)

| Use DDD (tactical + strategic) | Skip the heavy parts |
|---|---|
| complex rules that change often (scheduling, pricing, insurance, medical workflows) | simple CRUD (settings, static content) |
| several teams on one product | one small team, small app |
| long-lived core product | prototypes, short-lived projects |
| domain experts available to talk to | no access to the business |

- **Strategic DDD** (ubiquitous language, bounded contexts, context maps) is almost always useful,
  even in small projects. It's mostly about thinking and naming.
- **Tactical patterns** are tools, not rules. Use value objects everywhere (cheap and very helpful),
  and aggregates where invariants matter. Don't wrap trivial CRUD in aggregates, factories and
  domain services.

---

## Pitfalls

- One giant shared model ("the `Patient` class") used by every context.
- Huge aggregates (`Clinic` containing everything): conflicts and slow loads.
- Changing several aggregates in one transaction instead of using events.
- Business rules in ViewModels, controllers or SQL instead of the domain layer.
- Primitive obsession (`String` phone numbers, `Double` money).
- Framework annotations inside the domain model.
- Applying every tactical pattern to simple CRUD ("DDD theater").
- Inventing the language without talking to domain experts.

---

## Interview questions

1. What is ubiquitous language, and why does it matter?
2. What is a bounded context? How do contexts map to modules, services and teams?
3. Explain core, supporting and generic subdomains with an example.
4. What is an anti-corruption layer, and when do you need one?
5. Entity vs value object? Give examples from a medical booking app.
6. What is an aggregate? How do you decide its boundaries?
7. Why should one transaction change only one aggregate?
8. When is DDD overkill?

---

## Exercises

1. **Glossary.** Write a ubiquitous-language glossary for MedicaProf (20 terms) after asking a doctor
   or product person how they describe appointments, visits, cancellations and clinics. Find 3 places
   where Pro's code uses different words, and propose renames.
2. **Context map.** Draw MedicaProf's bounded contexts (Scheduling, Billing, Notifications, Medical
   Records, Identity, Clinic Management) and the relationships between them.
3. **Value objects.** Replace primitive `String` phone numbers and `Double` prices in one module with
   `PhoneNumber` and `Money` value objects, with tests for every validation rule.
4. **Aggregate.** Implement `DoctorSchedule` with the no-double-booking and daily-limit invariants,
   domain events, and a repository with optimistic locking. Test concurrent bookings.
5. **ACL.** Wrap the Paymob (or another external) API in an anti-corruption layer, and write tests
   proving that Paymob field names never appear outside it.
6. **Event storming.** Run a solo (or team) event-storming session for "patient books → pays →
   attends → gets a prescription → follow-up", and turn the result into aggregates and contexts.

---

## Resources (with what you'll learn there)

### Books
- **"Learning Domain-Driven Design"** (Vlad Khononov, O'Reilly, 2021)
  - The most approachable modern introduction: subdomains, bounded contexts, context mapping,
    aggregates and how DDD fits architecture choices. **Start here.**
- **"Domain-Driven Design: Tackling Complexity in the Heart of Software"** (Eric Evans, the "blue book")
  - The original. Dense, but the source of all the concepts. Read parts I and IV (strategic design)
    after Khononov.
- **"Implementing Domain-Driven Design"** (Vaughn Vernon, the "red book") and **"Domain-Driven Design Distilled"** (Vaughn Vernon)
  - Practical implementation of aggregates, events and context mapping. "Distilled" is a short
    overview.
- **"Team Topologies"** (Matthew Skelton and Manuel Pais)
  - How team structure and Conway's law relate to system boundaries.

### Articles and talks (search by exact title)
- **"Effective Aggregate Design"** (Vaughn Vernon, three-part essay, free PDF)
  - The rules for small aggregates, references by ID, and eventual consistency between aggregates.
- **"BoundedContext"**, **"UbiquitousLanguage"** and **"AnemicDomainModel"** (Martin Fowler, bliki)
  - Short, clear explanations of each idea.
- **"Domain-Driven Design Reference"** (Eric Evans, free PDF)
  - A compact summary of every DDD pattern with definitions.
- **"Introducing EventStorming"** (Alberto Brandolini) and **eventstorming.com**
  - How to run event storming workshops.
- **DDD Crew** (github.com/ddd-crew)
  - Free templates: bounded context canvas, context mapping, aggregate design canvas, and more.
- **"Domain Modeling Made Functional"** (Scott Wlaschin, book; examples in F#, ideas map well to Kotlin)
  - Modeling with types: making illegal states unrepresentable with sealed types and value objects.

---

## Checklist

- [ ] I can build and maintain a ubiquitous language with domain experts
- [ ] I can identify bounded contexts and subdomains, and draw a context map
- [ ] I use anti-corruption layers to keep external models out of my domain
- [ ] I use value objects instead of primitives, and design small aggregates that protect invariants
- [ ] I connect aggregates through domain events and keep the domain layer framework-free
- [ ] I know when DDD helps and when it's overkill

## My notes

_Write your 5-line summary here after finishing the file._
