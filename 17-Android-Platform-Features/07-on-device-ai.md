# On-Device AI: ML Kit, Gemini Nano and LiteRT

> **Status:** ✅ Written in full · **Time:** ~7 hours · **Prerequisites:** Phase 7 (memory, startup), Phase 8 file 04 (privacy), Phase 2 file 03 (background work)

## Why it matters

On-device AI runs models **on the phone**: no network, low latency, no per-request cost, and
**data never leaves the device**. That last point matters a lot for medical data. Today you can
scan documents, read text, read barcodes, translate, detect language, summarize and rewrite
text, and run your own custom models, all locally.

Product managers now ask "can we add AI?" in almost every planning meeting. A senior knows:
- which tool fits (ML Kit vs Gemini Nano vs LiteRT vs a cloud model),
- the device limits and language limits (Arabic is often **not** supported),
- the performance cost,
- and the **medical-regulatory line**: helping the user is fine, diagnosing is not.

> **This area changes fast.** Names and APIs moved several times (TensorFlow Lite → LiteRT, MediaPipe
> LLM Inference → LiteRT-LM, Vertex AI in Firebase → Firebase AI Logic, new ML Kit GenAI APIs).
> Check the current docs before you build.

---

## 1. Choosing the right tool

| Need | Tool | Notes |
|---|---|---|
| Barcode / QR, text recognition (OCR), face detection, document scanning, translation, language ID, entity extraction | **ML Kit** (task APIs) | easy, free, works on almost all devices |
| Summarize, proofread, rewrite, describe an image, free prompts, **on device** | **ML Kit GenAI APIs** (Gemini Nano via **AICore**) | only on supported devices, limited languages |
| Your own model (a classifier trained on your data, an image segmentation model) | **LiteRT** (formerly TensorFlow Lite), or **MediaPipe Tasks** for ready pipelines | you own the model, its accuracy and its size |
| Open LLMs on device (Gemma) | **LiteRT-LM** / MediaPipe LLM Inference | large downloads (hundreds of MB to GBs), high-end devices |
| Big reasoning, Arabic text, long documents | **Cloud model** (Gemini API through **Firebase AI Logic**, or your server) | needs network, consent, and a data-processing agreement for health data |

**Decision questions:**
1. Can the data leave the device? (For health data, often "only with explicit consent and a
   proper agreement".)
2. Which **languages**? (Check that Arabic is supported for every API.)
3. Which **devices** do your users have? (Gemini Nano runs only on recent flagship devices.
   Many MedicaLab patients use mid-range phones.)
4. What happens when the model is wrong? (Design for errors, see section 7.)

---

## 2. ML Kit task APIs

### Document scanner (great for lab reports and prescriptions)
The ML Kit document scanner gives you a full scanning UI (edge detection, crop, filters,
multi-page, PDF output) **without the camera permission**. It runs through Google Play services.

```kotlin
val options = GmsDocumentScannerOptions.Builder()
    .setGalleryImportAllowed(true)
    .setPageLimit(5)
    .setResultFormats(GmsDocumentScannerOptions.RESULT_FORMAT_JPEG, GmsDocumentScannerOptions.RESULT_FORMAT_PDF)
    .setScannerMode(GmsDocumentScannerOptions.SCANNER_MODE_FULL)
    .build()
val scanner = GmsDocumentScanning.getClient(options)

val launcher = rememberLauncherForActivityResult(ActivityResultContracts.StartIntentSenderForResult()) { result ->
    if (result.resultCode == Activity.RESULT_OK) {
        val scan = GmsDocumentScanningResult.fromActivityResultIntent(result.data)
        val pdfUri = scan?.pdf?.uri          // upload as the lab report
        val pages = scan?.pages?.map { it.imageUri }
    }
}

Button(onClick = {
    scanner.getStartScanIntent(activity)
        .addOnSuccessListener { launcher.launch(IntentSenderRequest.Builder(it).build()) }
}) { Text(stringResource(R.string.scan_report)) }
```

### Text recognition (OCR)
- Text Recognition v2 supports the Latin, Chinese, Devanagari, Japanese and Korean scripts.
  **Arabic is not supported** (check the current list). For Arabic lab reports you need another
  option: a cloud OCR/LLM with consent, or your own model.
- The result is structured: blocks → lines → elements, with bounding boxes. Use the boxes to
  highlight or to map values ("Hemoglobin ... 13.2 g/dL").

```kotlin
val recognizer = TextRecognition.getClient(TextRecognizerOptions.DEFAULT_OPTIONS)
suspend fun readText(context: Context, uri: Uri): Text =
    recognizer.process(InputImage.fromFilePath(context, uri)).await()
```

### Barcode scanning
- Medicine packs often carry **GS1 DataMatrix** codes with the product code (GTIN), the expiry
  date, the batch and a serial number. ML Kit reads DataMatrix. Parse the GS1 application
  identifiers yourself (01 = GTIN, 17 = expiry, 10 = batch, 21 = serial).
- For live scanning, use CameraX `ImageAnalysis` (file 08) with the ML Kit analyzer
  (`MlKitAnalyzer`), or the **Google code scanner** (`GmsBarcodeScanning`), which needs no camera
  permission and has a ready UI.

### Translation and language ID
- **On-device translation** supports many languages, including Arabic, English and French.
  Each language model is roughly 30 MB and is downloaded on demand.
  - Download only on Wi-Fi if you can: `DownloadConditions.Builder().requireWifi()`.
  - Delete unused models.
- **Quality:** fine for general text, **not** reliable for medical instructions. Never translate
  a dosage instruction automatically without a human check. Label it "machine translation".
- **Language ID** detects the language of a text (for example, to pick the right translation or
  keyboard).

### Bundled vs unbundled models
- **Bundled:** the model is in your APK. It works right away, but it adds MBs.
- **Unbundled (Play services):** the model is downloaded by Play services and shared between
  apps. Your APK stays small, but the first use may need a download.
  - Check availability with `ModuleInstallClient`, or wait for the download.

---

## 3. Gemini Nano with the ML Kit GenAI APIs

**AICore** is a system service on supported devices that runs **Gemini Nano**. The ML Kit GenAI
APIs give you ready, tuned features:

| API | Example in MedicaProf |
|---|---|
| **Summarization** | summarize a long patient message for the doctor |
| **Proofreading** | fix typos in a doctor's note |
| **Rewriting** | make a message to the patient friendlier or shorter |
| **Image description** | accessibility description of an uploaded image |
| **Prompt API** | your own prompt (for example, extract fields as JSON); newer, check its status |

```kotlin
// Shape of the API — names can change; check the current ML Kit GenAI docs
val summarizer = Summarization.getClient(
    SummarizerOptions.builder(context)
        .setInputType(SummarizerOptions.InputType.CONVERSATION)
        .setOutputType(SummarizerOptions.OutputType.THREE_BULLETS)
        .setLanguage(SummarizerOptions.Language.ENGLISH)
        .build()
)

suspend fun summarize(text: String, onPartial: (String) -> Unit): String? {
    when (summarizer.checkFeatureStatus().await()) {
        FeatureStatus.UNAVAILABLE -> return null                 // device not supported → hide the feature
        FeatureStatus.DOWNLOADABLE -> summarizer.downloadFeature(downloadCallback).await()
        FeatureStatus.DOWNLOADING -> return null                 // show "preparing…" and try later
        FeatureStatus.AVAILABLE -> Unit
    }
    val request = SummarizationRequest.builder(text).build()
    return summarizer.runInference(request) { chunk -> onPartial(chunk) }.await().summary  // streams chunks
}
// summarizer.close() when done
```

**Limits to plan for:**
- **Devices:** only recent devices with AICore (for example Pixel 9 and newer, recent Samsung
  Galaxy S models, and others). Always check `checkFeatureStatus()` and **hide the feature** when
  it's unavailable.
- **Languages:** mostly English at first, with a few more languages added over time. Check Arabic
  support before promising anything.
- **Input size:** Gemini Nano has a small context window (a few thousand tokens). Long texts must
  be split.
- **Foreground only, quotas:** AICore may refuse when the app is in the background, or when too
  many requests run (to protect battery). Handle "busy" errors.
- **Quality:** a small model. Good for summaries and rewrites, weak at facts and math. **Never**
  for diagnosis or dosage.

---

## 4. LiteRT (formerly TensorFlow Lite) and MediaPipe

Use LiteRT when **you** trained a model (or use an open model) and need full control.

```kotlin
// Classic Interpreter API (LiteRT keeps it). Newer "CompiledModel" API adds easier GPU/NPU use.
class XrayQualityClassifier(context: Context) : Closeable {
    private val interpreter = Interpreter(
        FileUtil.loadMappedFile(context, "xray_quality_int8.tflite"),
        Interpreter.Options().apply { setNumThreads(4) /* addDelegate(GpuDelegate()) if supported */ },
    )

    fun classify(input: ByteBuffer): FloatArray {
        val output = Array(1) { FloatArray(3) }       // [good, blurry, wrong_orientation]
        interpreter.run(input, output)
        return output[0]
    }

    override fun close() = interpreter.close()
}
```

**Senior topics:**
- **Quantization:** float32 → float16 or int8 makes the model 2–4× smaller and faster, with a
  small accuracy loss. **Measure** the accuracy after quantization on your test set.
- **Delegates / accelerators:** CPU (XNNPACK), GPU, NPU (vendor-specific). Fall back to the CPU
  when an accelerator isn't supported, and test on low-end devices.
- **Runtime from Play services:** `play-services-tflite` provides the runtime without bundling
  it in your APK.
- **Model delivery:** don't put a 200 MB model in the APK. Use **Play for On-device AI** (AI
  packs, delivered with Play Asset Delivery, file 06), or download from your server with
  integrity checks (a hash) and versioning.
- **Threading:** load the model off the main thread, **reuse** the interpreter (loading is slow),
  run inference on `Dispatchers.Default`, and close it when done.
- **MediaPipe Tasks:** ready pipelines (image classification, object detection, face and hand
  landmarks, text classification, audio classification) on top of LiteRT, with simple Kotlin
  APIs. They're faster to integrate than raw LiteRT.

### LLMs on device (Gemma)
- Libraries like **LiteRT-LM** (successor of MediaPipe LLM Inference) run open models such as
  Gemma variants locally.
- Costs: downloads from hundreds of MB to GBs, lots of RAM, heat and battery. Only for high-end
  devices and special cases (fully offline clinics, strict privacy).

---

## 5. Cloud AI with Firebase AI Logic (when on-device isn't enough)

- **Firebase AI Logic** (formerly "Vertex AI in Firebase") calls Gemini models from the app,
  with **App Check** (Phase 16 file 01) so that only your app can use your quota.
- Use it for: Arabic text, long documents, structured extraction of lab reports, better quality.
- **Health data in the cloud needs:**
  - explicit user consent ("Send this report to Google's AI service to extract the values?"),
  - checking the provider's terms for health data and your local law (Egypt's Personal Data
    Protection Law, GDPR, HIPAA for US users),
  - no data used for training (check the settings and terms),
  - removing identifiers you don't need (name, national ID) before sending.
- **Hybrid design:** try on-device first (private, free), fall back to cloud with consent, or
  offer a "basic offline / advanced online" choice.
- **Prompt injection:** text inside a scanned document can contain instructions. Treat model
  output as **untrusted input**: validate it against a schema, and never let it trigger actions
  directly.

---

## 6. Performance and architecture

```
:core:ai
  interface DocumentScanner, interface TextExtractor, interface Summarizer
  MlKitTextExtractor, GeminiNanoSummarizer, CloudSummarizer (fallback), FakeSummarizer (tests)
:feature:labreport
  LabReportViewModel → state: Idle | Scanning | Extracting(progress) | Review(fields) | Error
```

- Put each AI capability behind an **interface** with a fake. Tests must not depend on models.
- Expose **capability checks** (`isAvailable(): Flow<AiAvailability>`), so the UI can hide or
  show features.
- Measure **latency, memory and battery** with the Profiler and Macrobenchmark (Phase 7), on a
  low-end device.
- Warm up models only when the feature is likely to be used, not at app start.
- Use **WorkManager** for long batch jobs (for example, indexing old scanned reports) with
  constraints (charging, unmetered network).

---

## 7. Medical safety and regulation

- **Software as a Medical Device (SaMD):** software that diagnoses, treats or recommends
  treatment can be regulated as a medical device (FDA in the US, EU MDR, and national authorities
  such as Egypt's EDA). "Highlights values outside the reference range printed on your report" is
  very different from "you may have anemia". Talk to the product and legal teams before shipping
  any AI feature that interprets medical data.
- **Human in the loop:** AI suggests and a human confirms. Extracted lab values go to a **review
  screen** where the user (or the doctor) checks each value before saving.
- **Show uncertainty:** low-confidence fields are highlighted, and the original image is shown
  next to the extracted value.
- **Clear labels:** "AI-generated summary, may contain mistakes." "Not medical advice."
- **Never automate:** dosages, drug interactions, diagnoses, triage priority, without a
  validated, approved system.
- **Evaluation:** build a test set (with permission, de-identified) and measure accuracy per field
  and per language before launch, and again after every model update.
- **Bias:** check the results across languages, skin tones (for image models), and age groups.

---

## Pitfalls

- Assuming Gemini Nano exists on all devices, so the feature crashes or is empty on most phones.
- Assuming Arabic support (OCR v2 and many GenAI APIs don't support it).
- Loading models on the main thread, or loading a new interpreter for each request.
- Bundling huge models in the APK.
- Sending health data to a cloud model without consent or an agreement.
- Trusting model output: no schema validation, no human review.
- No fallback when the model download is pending or fails.
- Quantizing without measuring accuracy.
- Shipping a feature that "interprets" medical data without a regulatory review.

---

## Interview questions

1. ML Kit vs Gemini Nano vs LiteRT vs a cloud model: how do you choose?
2. What is AICore, and what must the app check before using a GenAI API?
3. Bundled vs unbundled ML Kit models: what are the trade-offs?
4. What is quantization, and how do you check that it didn't break the model?
5. How do you deliver a 300 MB model to users?
6. How would you design a "scan your lab report" feature safely?
7. What is prompt injection in a document-scanning feature, and how do you defend against it?
8. When does a medical app's AI feature become a regulated medical device?

---

## Exercises

1. **Scan and upload.** Add the ML Kit document scanner to MedicaLab's "upload lab report" flow
   (PDF output, page limit 5). No camera permission needed.
2. **Extract and review.** Run OCR on English lab reports, map lines like `Hemoglobin 13.2 g/dL`
   into fields with a parser, and build a review screen with confidence highlighting and the
   original image side by side.
3. **Translate.** Add EN↔AR translation of a doctor's free-text instructions, with model download
   on Wi-Fi only and a "machine translation" label. Write down three medical sentences it
   translates badly.
4. **Gemini Nano (if you have a supported device or emulator image).** Summarize long patient
   messages for doctors with streaming output. Hide the feature on unsupported devices, and test
   every `FeatureStatus`.
5. **Medicine barcode.** Scan GS1 DataMatrix codes with the Google code scanner, and parse GTIN,
   expiry and batch. Show "expired" warnings.
6. **Decision ADR.** Write an ADR (Phase 13 file 03): on-device vs cloud extraction of Arabic lab
   reports. Cover privacy, consent, cost, accuracy and regulation.

---

## Resources (with what you'll learn there)

### Official documentation
- **ML Kit overview**: https://developers.google.com/ml-kit
  - All task APIs (vision, natural language, GenAI), and bundled vs unbundled models.
- **ML Kit Document Scanner**: https://developers.google.com/ml-kit/vision/doc-scanner
  - The ready scanner UI, options, PDF output, and why no camera permission is needed.
- **ML Kit Text Recognition v2**: https://developers.google.com/ml-kit/vision/text-recognition/v2
  - Supported scripts, the result structure, and image quality tips.
- **ML Kit Barcode Scanning** and **Google code scanner**: https://developers.google.com/ml-kit/vision/barcode-scanning and https://developers.google.com/ml-kit/vision/barcode-scanning/code-scanner
  - Formats (including DataMatrix), live scanning with CameraX, and the permission-free scanner.
- **ML Kit On-device Translation** and **Language ID**: https://developers.google.com/ml-kit/language/translation and https://developers.google.com/ml-kit/language/identification
  - Supported languages, model downloads, and limits.
- **Gemini Nano on Android / ML Kit GenAI APIs**: https://developer.android.com/ai/gemini-nano and https://developers.google.com/ml-kit/genai
  - AICore, supported devices, feature status, summarization, proofreading, rewriting, image
    description and the Prompt API.
- **Android AI overview (choose the right solution)**: https://developer.android.com/ai
  - Google's guide to on-device vs cloud, and when to use each product.
- **LiteRT (formerly TensorFlow Lite)**: https://ai.google.dev/edge/litert
  - Running models, the new CompiledModel API, GPU/NPU acceleration, and model conversion.
- **LiteRT model optimization (quantization)**: https://ai.google.dev/edge/litert/models/model_optimization
  - Post-training quantization types and their accuracy and size trade-offs.
- **MediaPipe Solutions (Tasks)**: https://ai.google.dev/edge/mediapipe/solutions/guide
  - Ready vision, text and audio pipelines, and LLM inference.
- **Play for On-device AI**: https://developer.android.com/google/play/on-device-ai
  - Delivering models as AI packs with Play, including device targeting.
- **Firebase AI Logic**: https://firebase.google.com/docs/ai-logic
  - Calling Gemini from Android with App Check, structured output, and pricing.
- **FDA: Software as a Medical Device (SaMD)**: https://www.fda.gov/medical-devices/digital-health-center-excellence/software-medical-device-samd
  - When software counts as a medical device, and the risk-based approach.

### Articles and talks (search by exact title)
- **"On-device GenAI APIs as part of ML Kit"** / **"What's new in Android AI"** (Android Developers blog, Google I/O)
  - The yearly updates to Gemini Nano, ML Kit GenAI and device support.
- **"Introducing LiteRT: Google's high-performance runtime for on-device AI"** (Google Developers Blog)
  - Why TensorFlow Lite was renamed, and what changed.
- **"OWASP Top 10 for Large Language Model Applications"**: https://owasp.org/www-project-top-10-for-large-language-model-applications/
  - Prompt injection, insecure output handling, and sensitive data disclosure.
- **"Good Machine Learning Practice for Medical Device Development: Guiding Principles"** (FDA, Health Canada, MHRA)
  - Ten principles for building and validating medical ML: data quality, human-AI teamwork,
    monitoring.
- **"Chip Huyen — Designing Machine Learning Systems"** (book, O'Reilly)
  - Model evaluation, data distribution shift and monitoring in production.

---

## Checklist

- [ ] I can choose between ML Kit, Gemini Nano, LiteRT and cloud for a feature
- [ ] I check device and language support, and hide unsupported features
- [ ] I load and run models off the main thread and deliver big models properly
- [ ] I treat model output as untrusted and use human review for medical data
- [ ] I know when an AI feature needs a regulatory review

## My notes

_Write your 5-line summary here after finishing the file._
