# Phase 1: Kotlin Mastery — Overview

**Weeks:** 1–4  
**Goal:** Know Kotlin deeply: the type system, generics, coroutines and Flow, and what the compiler produces.

## Files in order

1. [Kotlin's Type System and Null Safety](01-type-system-and-null-safety.md)
1. [Functions, Lambdas, `inline` and `reified`](02-functions-lambdas-inline-reified.md)
1. [Classes in Depth: Data, Sealed, Value, Objects, Enums](03-classes-objects-sealed-data-value.md)
1. [Generics and Variance](04-generics-and-variance.md)
1. [Collections and Sequences](05-collections-and-sequences.md)
1. [Delegation and DSLs](06-delegation-and-dsls.md)
1. [Coroutines Fundamentals: How Suspension Really Works](07-coroutines-fundamentals.md)
1. [Structured Concurrency, Cancellation and Exceptions](08-structured-concurrency-cancellation-exceptions.md)
1. [Flow in Depth: Cold, Hot, Operators, StateFlow and SharedFlow](09-flow-in-depth.md)
1. [Kotlin Under the Hood: Compiler, Bytecode, K2 and Interop](10-kotlin-under-the-hood.md)
1. [Modern Kotlin 2.x: K2 and the New Language Features](11-modern-kotlin-2x-features.md)

## Capstone (end of phase)

**MedicaLab, part 1: the domain and data core (no UI yet).**

1. Create a new Kotlin/Android project `MedicaLab` with a pure Kotlin `domain` module.
2. Model the domain with what you learned:
   - value classes for IDs (`DoctorId`, `PatientId`, `AppointmentId`) and units (`Minutes`)
   - sealed interfaces for results and errors (`Outcome<out T>`, `AppError`)
   - an appointment state machine (`Requested → Confirmed → Completed | Cancelled`) as a pure reducer
3. Write a `FakeDoctorApi` with `delay`s and a `DoctorRepository` that:
   - loads doctor + clinics concurrently (`coroutineScope` + `async`)
   - exposes `observeDoctors(): Flow<List<Doctor>>` and a search pipeline
     (`debounce` → `distinctUntilChanged` → `flatMapLatest`)
   - refreshes the token with a `Mutex` (single flight)
4. A `freeSlots()` function using the right collections (O(n + m)).
5. A form-validation DSL with `@DslMarker`.
6. **Tests for everything** with `runTest` and Turbine. Target: 40+ tests, all under 1 second
   total thanks to virtual time.

Weekly split (realistic at ~11 h/week, see [SCHEDULE-month-1.md](../SCHEDULE-month-1.md)): week 1 → files 01–02 · week 2 → 03–04 · week 3 → 05–06 · week 4 → 07–08 · week 5 → 09–10 · week 6 → 11 + capstone.

## Done when

- [ ] Every file's checklist is ticked in [PROGRESS.md](../PROGRESS.md)
- [ ] Capstone pushed to your MedicaLab repo
- [ ] You can explain each file's main idea in 2 minutes without notes
