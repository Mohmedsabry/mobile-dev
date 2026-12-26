# Healthcare Software: FHIR, HL7, Medical Codes, DICOM and Medical Device Rules

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01, 04 and 05 of this phase, Phase 4 file 08 (domain-driven design), Phase 8 (security and privacy)

## Why it matters

You work on apps for doctors. Many developers know Kotlin. **Few know Kotlin and healthcare**, and that
combination is valuable.

Health data has its own language. Hospitals, labs and insurers exchange it with shared standards, and
some software is legally a medical device. You don't need to be an expert, but you should know the main
ideas, so you don't invent a worse version, and so you know when to ask one.

> This file is a developer's overview, not legal or medical advice. Rules change and differ by country.
> Check with a professional before you release a health feature.

---

## 1. The landscape

| Name | What it is |
|---|---|
| **EHR / EMR** | the system holding patient records in a hospital or clinic |
| **LIS / RIS** | laboratory and radiology systems |
| **PACS** | storage for medical images |
| **HL7 v2** | an older message format, still used widely inside hospitals |
| **FHIR** | the modern standard: JSON over a REST API |
| **DICOM** | the standard for medical images |
| **ICD, SNOMED CT, LOINC, ATC** | code systems, so everyone means the same thing |

Three levels of working together:
1. **Transport:** can I send you a message?
2. **Structure:** can you read the fields? (FHIR, HL7 v2)
3. **Meaning:** do we mean the same thing? (code systems)

Level 3 is the hard one. "Sugar: 110" is useless without knowing which test, which unit, and whether the
patient was fasting.

---

## 2. FHIR

**FHIR** (say "fire") splits health data into **resources** with a REST API. Version **R4** is the most
widely used. R5 exists, but always check which version your partner supports.

| Resource | In a booking app |
|---|---|
| `Patient`, `Practitioner` | patient, doctor |
| `Organization`, `Location` | clinic as a business, clinic as a place |
| `Schedule`, `Slot`, `Appointment` | working hours, free times, booking |
| `Encounter` | the visit that really happened |
| `Observation` | one measurement: blood pressure, glucose |
| `Condition`, `AllergyIntolerance` | diagnosis, allergy |
| `MedicationRequest` | prescription |
| `DiagnosticReport`, `DocumentReference` | lab report, attached file |

**`Appointment` and `Encounter` are separate on purpose.** A booking is a plan, and a visit is what
happened. A walk-in has a visit with no booking, and a no-show has a booking with no visit.

```json
{
  "resourceType": "Observation",
  "status": "final",
  "code": { "coding": [{ "system": "http://loinc.org", "code": "8867-4", "display": "Heart rate" }] },
  "subject": { "reference": "Patient/123" },
  "effectiveDateTime": "2027-01-10T09:30:00+02:00",
  "valueQuantity": { "value": 72, "unit": "beats/minute", "system": "http://unitsofmeasure.org", "code": "/min" }
}
```

Look at what it includes: the **meaning** (LOINC code), the **unit** in a standard form (UCUM), the
**time with its zone**, and a **status**.

```
GET /Patient/123
GET /Observation?patient=123&code=http://loinc.org|8867-4&_sort=-date
GET /Appointment?practitioner=77&date=ge2027-01-10&status=booked
```

A search returns a **`Bundle`**. Results come in pages, so follow the link named `next`:

```kotlin
@Serializable data class Bundle(val entry: List<Entry> = emptyList(), val link: List<Link> = emptyList())
@Serializable data class Entry(val resource: JsonObject? = null)
@Serializable data class Link(val relation: String, val url: String)

suspend fun searchAll(client: HttpClient, firstUrl: String): List<JsonObject> = buildList {
    var url: String? = firstUrl
    while (url != null) {
        val bundle: Bundle = client.get(url).body()          // Json { ignoreUnknownKeys = true }
        bundle.entry.mapNotNullTo(this) { it.resource }
        url = bundle.link.firstOrNull { it.relation == "next" }?.url
    }
}
```

In production, also limit the number of pages, and check that `next` points to the same server before you
send your token to it.

**Things to know:**
- **Profiles.** Base FHIR is flexible, and almost every field is optional. Countries and projects publish
  stricter rules (an *implementation guide*). "We support FHIR" means little until you ask **which version
  and which profile**.
- **Extensions** add fields that the standard doesn't have.
- **SMART on FHIR** uses OAuth 2.0 to let an app open inside a hospital system with limited access.
- **Don't write your own server** if you can avoid it. HAPI FHIR is a mature open-source one in Java.

**Should your app use FHIR inside?** Usually not. Keep your own simple domain model, and translate at the
border with an anti-corruption layer (Phase 4 file 08). Still, FHIR is an excellent checklist when you
design tables: it shows which fields and statuses you forgot.

---

## 3. HL7 v2

You'll meet it when connecting to a hospital or lab machine. It's text with separators:

```
MSH|^~\&|LAB|CITYLAB|CLINIC|MAADI|20270110093000||ORU^R01|MSG001|P|2.5
PID|1||123^^^CLINIC||HASSAN^MONA||19850412|F
OBX|1|NM|2339-0^Glucose^LN||110|mg/dL|70-99|H|||F
```

`MSH` is the header, `PID` the patient, and `OBX` one result: glucose 110 mg/dL, normal range 70–99,
marked **H** (high), final.

Every site uses it a little differently. Use a library (HAPI HL7v2), ask for **real sample messages**
early, send an acknowledgement, and make processing idempotent, because messages get sent twice.

---

## 4. Code systems

| System | For | Note |
|---|---|---|
| **ICD-10 / ICD-11** (WHO) | diagnoses, statistics, billing | many countries still use their own ICD-10 version |
| **SNOMED CT** | detailed clinical terms | needs a license; free use depends on the country |
| **LOINC** | lab tests and measurements | free, with license terms |
| **ATC** (WHO), **RxNorm** (US) | medicines | brand names differ by country |
| **UCUM** | units | prevents unit mistakes |

**Rules for developers:**
- Store **system + code + version + the text the doctor saw**. Codes change, and an old record must still
  show what was written at that time.
- Doctors shouldn't have to search codes by number. Offer search with Arabic, French and English synonyms,
  plus recent and favorite items (file 08).
- Always allow free text. Forcing a code gives you wrong codes.
- Check the license before you put a code list inside an app.

---

## 5. DICOM images

A DICOM file holds the image **and** patient data: name, birth date, machine and settings.

- A **study** contains **series**, and a series contains **images**. One CT scan can have hundreds.
- **DICOMweb** is the REST version: search, download and upload over HTTP.
- On mobile, don't load a whole CT study. Let the server create previews, and download only what's visible
  (Phase 18 file 06).
- **Removing the patient's name isn't enough.** Data hides in many tags, in private tags, and sometimes in
  the picture itself. Use a proper de-identification tool.
- **A preview isn't for diagnosis.** Diagnostic viewers have legal and quality requirements. If yours is
  only for reference, say so in the interface.

---

## 6. Designing for patient safety

A small bug here can hurt someone. Good habits:

- **Right patient.** Two patients can share a name. Show two identifiers, such as name and birth date, on
  every screen where something is written or prescribed.
- **Doses.** Write `0.5 mg`, never `.5 mg`. Write `5 mg`, never `5.0 mg`. A missed dot means 10 times the
  dose.
- **Units.** Store the unit with the value, and use `BigDecimal`. Glucose of 110 mg/dL is about 6.1
  mmol/L, so mixing them up is dangerous.
- **Arabic and RTL.** Numbers, units and ranges like `70–99 mg/dL` can be displayed in the wrong order
  inside Arabic text. Test on a device (Phase 3 file 09).
- **"Unknown" isn't "none".** An empty allergy list may mean "no allergies" or "nobody asked". Store them
  as different values.
- **Never delete a record.** Correct it with a new version, and keep the old one with who, when and why.
  FHIR uses the status `entered-in-error`.
- **Show how old data is,** especially offline: "Updated 3 days ago".
- **Too many alerts are dangerous.** When every screen warns, doctors click past the important one.
- **Two kinds of time:** when it happened, and when it was entered.

```kotlin
sealed interface AllergyStatus {
    data object NotAsked : AllergyStatus
    data object NoneKnown : AllergyStatus
    data class Known(val allergies: List<Allergy>) : AllergyStatus {
        init { require(allergies.isNotEmpty()) }
    }
}
```

**Prescriptions:** a prescription needs the medicine, strength, form, dose, frequency, duration and the
prescriber. Electronic prescriptions and signatures have national rules, so check them before you call
your feature an "e-prescription".

---

## 7. Is your app a medical device?

The key question is the **intended purpose**: what you **say** it does, in the app, on the store page and
in marketing.

| Usually not a device | May be a device |
|---|---|
| booking, reminders, billing | calculates a dose for a patient |
| storing and showing records | analyzes a photo or ECG to find a disease |
| general health education | recommends a treatment, or sorts patients by urgency |

A disclaimer such as "not medical advice" doesn't change what the feature does.

**Who decides:** the FDA in the US, the MDR rules in the EU, and the national authority elsewhere (in
Egypt, the Egyptian Drug Authority). The EU rules put much decision-supporting software in higher classes,
which need an outside review.

**Standards you may hear about:**

| Standard | Topic |
|---|---|
| **IEC 62304** | software development process for medical software |
| **ISO 14971** | risk management |
| **ISO 13485** | quality management system |
| **IEC 62366** | usability |

They mostly ask for things good teams already do: written requirements, tests linked to requirements,
risk analysis, version control and handling of problems, **with evidence**.

**What to do:** when an idea sounds like diagnosis, dosing or urgency, stop and ask for regulatory advice
**before** building it. Changing the scope early is cheap.

---

## 8. Privacy in health apps

Phase 8 covers security. For health data in particular:

- Health data is a **special category** under GDPR, and is sensitive data under Egypt's data protection law
  (Law 151 of 2020). It needs a clear legal basis and stronger protection.
- **HIPAA** applies to certain US organizations and their partners, not to every health app.
- **Hosting can be regulated.** In France, hosting patient health data generally requires an **HDS**
  certified provider. Check this before you choose a cloud region for French clinics.
- **Access by relationship.** A doctor should see their own patients, not everyone. If emergencies need an
  exception ("break the glass"), ask for a reason, log it, and review it later.
- **Log every read,** not only changes, with who, which patient and when. Keep health details out of the
  log text.
- **Medical records often must be kept for years,** so "delete my account" isn't the same as "delete my
  medical record". Get legal advice and explain it to users.
- **No health data in push messages, analytics, crash reports or URLs.** "Your HIV test is ready" on a
  lock screen is a serious breach.
- Use **synthetic patients** for tests and demos. Never copy production data.

---

## 9. Connecting to another system: a checklist

1. Which standard, **version and profile**? Is there a test server?
2. Can we see 20 real (anonymized) examples?
3. How do we match patients? A name isn't enough. Wrong matching mixes two people's records.
4. Which side is the source of truth for each field?
5. What happens with duplicates, late messages, corrections and cancellations?
6. Who is called at 2 a.m. when results stop arriving?
7. Which agreements and consents are needed?

Plan extra time. The meeting and data-quality work usually takes longer than the code.

---

## Pitfalls

- A number stored without its unit or time zone.
- Mixing up booking and visit.
- "Supports FHIR" without a version and profile.
- Empty meaning "none".
- Overwriting or deleting clinical data.
- Removing only the name, and calling data anonymous.
- Adding "suggested diagnosis" without asking whether it makes the app a medical device.
- Real patient data in a test environment.

---

## Interview questions

1. What is FHIR, and how is it different from HL7 v2?
2. Why does FHIR separate `Appointment` and `Encounter`?
3. Why do you need code systems like LOINC and ICD?
4. Would you use FHIR resources as your internal database model? Why?
5. How would you design correcting a wrong clinical note?
6. What makes software a medical device?
7. Which safety problems can a user interface cause in a medical app?
8. How do you control and record access to patient data?

---

## Exercises

1. **Explore FHIR.** On the public HAPI test server, find a patient and their observations, and follow the
   `next` link. Never send real data there: it's public.
2. **Map your model.** Map MedicaLab's doctor, clinic, slot, booking and visit to FHIR resources. Which
   fields or statuses are you missing?
3. **Translate.** Write a mapper from FHIR `Appointment` to your domain model, with tests for `booked`,
   `cancelled`, `noshow` and an unknown status.
4. **Fake patients.** Generate 100 patients with Synthea and load them into a local HAPI FHIR server in
   Docker.
5. **Safety review.** Check 3 Pro screens against section 6, and list the risks.
6. **Device or not?** Write 10 possible features for a doctor's app, and mark each one: clearly fine, or
   ask first. Explain why.

---

## Resources (with what you'll learn there)

### Standards
- **FHIR R4**: https://hl7.org/fhir/R4/
  - The specification. Start with the overview, then `Patient`, `Appointment` and `Observation`.
- **HAPI FHIR**: https://hapifhir.io/
  - The open-source Java library and server. The public test server is at https://hapi.fhir.org/
- **Open Health Stack** and **Android FHIR SDK** (Google): https://developers.google.com/open-health-stack and https://github.com/google/android-fhir
  - Kotlin libraries for offline health apps that use FHIR.
- **SMART App Launch**: https://build.fhir.org/ig/HL7/smart-app-launch/
  - Secure app access to health record systems with OAuth.
- **ICD** (WHO): https://icd.who.int/
  - Browse diagnosis codes, and use the ICD API.
- **SNOMED CT**: https://www.snomed.org/ and **LOINC** (search "LOINC")
  - What each system covers, and its license.
- **DICOM**: https://www.dicomstandard.org/ and **Orthanc**: https://www.orthanc-server.com/
  - The standard, and a small open-source image server to practice with.
- **Synthea**: https://github.com/synthetichealth/synthea
  - Creates realistic fake patients.

### Rules
- **FDA: Device Software Functions and Mobile Medical Applications**: https://www.fda.gov/medical-devices/digital-health-center-excellence/device-software-functions-including-mobile-medical-applications
  - Examples of software that is and isn't regulated in the US.
- **European Commission: Medical Devices**: https://health.ec.europa.eu/medical-devices-sector_en
  - EU rules, and the guidance on software (search "MDCG 2019-11").
- **WHO: Ethics and governance of artificial intelligence for health**: https://www.who.int/publications/i/item/9789240029200
  - Principles for AI in health products.

### Books
- **"Principles of Health Interoperability"** (Tim Benson and Grahame Grieve)
  - HL7, SNOMED CT and FHIR, co-written by one of FHIR's creators.

---

## Checklist

- [ ] I can explain FHIR, HL7 v2, DICOM and the main code systems
- [ ] I can read a FHIR resource and page through a search
- [ ] I keep my own domain model, and translate at the border
- [ ] I store units, times, status and history correctly
- [ ] I can spot features that may be medical devices, and I ask first
- [ ] I know the special privacy rules for health data in my markets

## My notes

_Write your 5-line summary here after finishing the file._
