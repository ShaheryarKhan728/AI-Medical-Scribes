# Tech Choices Explained (Plain Language)

This is a guide for the product owner. It covers each of the 9 features: which tools it uses, why we
picked them, what else we could have used, and what goes **in** and comes **out** of each tool.

The tool choices come from the feature plans in `features/`. Where a plan did not compare alternatives,
the orchestrator added the comparison.

> **Update 2026-11-26:** the product owner chose **open self-hosted AI models instead of Claude**, **local disk
> storage for development**, and **web capture first (mobile later)**. Rows below that mention Claude, S3/MinIO
> or Expo/React Native will be revised after the review round. See the decision log in [README.md](README.md).

---

## Part 1: Common questions

### How do the PT details (pain score, joint angles, sets/reps, minutes) get filled in?
Mostly **from the normal conversation**. The note writer (F3) only fills a field when it can find the words in the transcript.

| Where the info comes from | Example | What the system does |
|---|---|---|
| Said naturally during the visit | "Pain today is about a 6 out of 10." "You're at 95… okay, 100 degrees." | Fills the field and uses the **final** number said. Links it to that moment in the audio. |
| A quick aside by the therapist (dictation) | "Note: 15 minutes ther-ex, 10 manual." | Treated as the most trustworthy source. It overrides chit-chat. |
| Copied from the last visit (carry-forward) | Yesterday's exercise list | Pre-filled from the last **signed** note. Only what changed is updated from today's talk. |
| Never said | Strength grade not mentioned | Left **blank and flagged**. The system never guesses numbers. The therapist types it on the review screen. |
| Typed by the therapist | Anything missed | Typed in the review screen (F6) before signing. |

Clinicians will need one small habit: **say measurements and minutes out loud**. Many already do,
because they say them to the patient. Treatment minutes (used for billing) are only taken from an explicit
statement, never estimated.

### What does "tuned to medical words" mean?
A general speech-to-text engine hears "tooth number fourteen M O D" and may write "two fourteen mod".
Tuning means giving it hints and clean-up rules for the specialty. Each specialty pack has an `asr/` folder with:

1. **Hint word list ("hotwords")**: words the engine should expect, such as *goniometer, LEFS, mesial, seborrheic
   keratosis*. The engine favours these when it's unsure.
2. **Starter prompt**: a short paragraph of typical vocabulary given to the engine up front. Whisper supports this.
3. **Fix-up list**: common mishearings mapped to the correct term ("sebborreic carotosis" → "seborrheic keratosis").
4. **Number rules**: turn spoken forms into data ("number three M O D" → tooth 3, surfaces M,O,D; "ninety
   degrees of flexion" → 90°).
5. **Noise settings**: filters for dental drills or gym music.

There is **no retraining** of the speech model at the start. Fine-tuning, meaning teaching the model with our own audio,
is only a backup plan (F2 milestone M7) if the hints aren't accurate enough.

### Do I have to write the specialty packs? What about the test conversations?
**You don't write them by hand, but a licensed clinician must check them.**

- **AI agents can draft almost all of it**: forms, vocabulary lists, number rules, AI instructions, billing-code
  rules and test scripts.
- **Licensed clinicians must review and sign off** before anything goes live. The plan asks for 2 PTs,
  2 dermatologists and 2 dentists, at least one of whom understands billing. This is a safety and legal need, not a formality.
  Your job is to **find and pay these reviewers**.
- **Test conversations ("golden transcripts")**:
  - Real patient recordings are **never** put in the code repo.
  - Clinicians write realistic **scripts** (AI can draft them). Role-players, such as clinicians and actors, **record** them,
    including noisy ones, interruptions and corrections.
  - Each test case includes the transcript plus the "correct answer" note, so we can automatically score the AI.
  - Targets: 14 PT cases for the pilot, growing to 30+ per specialty.
  - Later, real cases can be added only when the patient agreed to research use and the data has been de-identified (names and other identifying details removed).

### What is an EHR?
**Electronic Health Record.** It's the clinic's main software where patient charts live, for example **WebPT**
for physical therapy, **ModMed** for dermatology, **Open Dental / Dentrix** for dentistry, and **Epic** in hospitals.
Our scribe does **not** replace it. We write the note and then **send it into** the EHR.

### What is FHIR?
**FHIR** (pronounced "fire") is the **common language** health software uses to exchange data. It's a standard set of
web formats for things like "patient", "clinical note", "observation" and "procedure". If an EHR "speaks FHIR",
we can send our note to it without a custom integration. Many large EHRs (Epic, Oracle Health/Cerner) support it.
Smaller specialty systems often don't, so those need custom connectors.

### How is AI processing of patient conversations governed?
There are rules at every step. Feature F9 owns them.

| Question | Our rule |
|---|---|
| Did the patient agree? | The consent record must include **"AI processing"**. If it doesn't, or the patient withdraws, the AI step **refuses to run**. |
| Can the AI company keep or learn from our data? | No. A signed **BAA** (HIPAA's legal agreement for handling patient data) plus **zero-data-retention** terms with Anthropic and the speech vendor mean they don't store or train on it. |
| Can data leak to other AI services? | No. An **allowlist** blocks every outside connection except approved vendors with signed agreements, in code and at the network firewall. |
| Is patient talk saved in logs? | No. Logs and monitoring carry IDs only, never conversation text. |
| What if someone says something tricky that confuses the AI? | Transcripts are treated as **data, never instructions**. The AI has no ability to take actions, its output is checked against a strict format, and a test set of "trick" phrases runs in CI. |
| Can the AI invent facts? | Every value must quote the transcript. A checking pass removes anything without proof. CI blocks any AI-instruction change that increases made-up facts. |
| Who is responsible for the note? | **The clinician.** The AI only drafts. Nothing reaches the EHR or billing until a clinician reviews and signs. Billing codes are suggestions only. |
| Can we tell later what the AI did? | Every AI call is logged in a tamper-proof audit log (who, when, which model, which instruction version). The note records the exact model and instruction version. |
| How long is audio kept? | Deleted automatically (default **7 days after signing**; each clinic can set 0–90 days). |
| Is it regulated as a medical device? | We position it as a **documentation tool** that gives no diagnosis or treatment advice. A legal memo is needed to confirm. |
| Can we use conversations to improve the product? | Only with a separate patient permission ("de-identified research"), after removing names, IDs and other identifiers, and checked by a human. |

Legal items (state recording laws, how long records are kept, device rules) are flagged for a healthcare lawyer to review.

---

## Part 2: Tools used in every feature

| Tool | What it is (simple) | Why we chose it | Other options | Why not those |
|---|---|---|---|---|
| **Python** | Main programming language for the server side | Best ecosystem for AI, speech and healthcare libraries | Node.js, Go, Java | Node and Go have weaker AI/speech libraries. Java is slower to build with for a small team. |
| **FastAPI** | Framework for building the web APIs each service exposes | Fast, modern, checks data shapes automatically, popular | Django, Flask | Django is heavier than we need. Flask lacks built-in data checking. |
| **Pydantic** | Library that defines and checks data shapes (Encounter, DraftNote…) | Makes the shared contracts real, checked code | Plain dicts, marshmallow | Plain dicts are unchecked. marshmallow is older and slower. |
| **PostgreSQL** | Main database | Reliable. **Row-level security** keeps clinics' data apart in the database itself. | MySQL, MongoDB | MySQL has weaker row-level security. MongoDB is a poor fit for strict medical records. |
| **Redis Streams** | Message queue that passes events between features ("audio stored", "note drafted") | Simple, fast, already used for caching | Kafka, RabbitMQ, AWS SQS | Kafka is overkill until we're large (plan: move later). RabbitMQ is another system to run. SQS ties us to one cloud. |
| **S3-compatible storage (MinIO locally)** | File storage for audio, PDFs, photos | Cheap, scales, supports encryption and "write-once" locking | Database blobs, local disk | Databases get slow with big files. Local disk doesn't scale or replicate. |
| **Docker Compose** | Runs everything on a laptop for testing | Every developer gets the same setup | Manual installs | Manual installs are slow and inconsistent. |
| **TypeScript + React** | Language and library for screens | The most common choice, with lots of developers and components | Vue, Angular, Svelte | All workable. React has the largest talent pool and component ecosystem. |
| **Claude API** (Anthropic) | The AI model that understands conversations | Strong at long medical text, structured output and following rules. BAA and zero-retention available. | OpenAI GPT, Google Gemini, open models (Llama) self-hosted | Any could work. Claude was chosen as the default. Self-hosting means running our own GPUs and getting lower quality. |

---

## Part 3: Feature-by-feature charts

Each chart reads: **Tool** → what it's for → why → alternatives → **what goes in → what comes out** → **when it's used**.

### F1: Recorder and patient consent

| Tool | Used for | Why chosen | Other options (why not) | In → Out | When |
|---|---|---|---|---|---|
| **Expo / React Native** | Phone app (iPhone + Android) from one codebase | One team builds both phones and shares code with the web app | Native Swift + Kotlin apps (2× work); Flutter (different language from our web) | Clinician taps → app screens | Before and during the visit |
| **Custom Swift (iOS) + Kotlin (Android) recorder module** | The actual recording inside the app | Needs to keep recording in the background, in a pocket, for an hour | `expo-av` (simple, but can't record reliably in background or give raw audio) | Microphone sound → raw audio frames | During the visit |
| **Opus codec (libopus)** | Shrinks audio about 20× while keeping speech clear | Made for speech, small files, works on bad Wi-Fi | MP3 (worse for speech), WAV (huge files), AAC (licensing quirks) | Raw audio → small 5-second audio chunks | During the visit |
| **RNNoise + high-pass filter** | Cleans background noise (drills, gym music) | Small, runs on the phone, open source | Cloud noise removal (sends audio out earlier, slower); none (worse accuracy) | Noisy audio → cleaner audio | During the visit |
| **SQLite + encrypted files (phone), IndexedDB (web)** | Saves chunks on the device until uploaded | Nothing is lost if Wi-Fi drops | Keep in memory only (lost if app crashes) | Audio chunks → safe local queue | When the network is bad |
| **WebSocket** | Live, two-way connection to upload chunks | Low delay, the server confirms each chunk | Plain uploads (more overhead per chunk), WebRTC (built for calls, complex) | Chunks → server receipts | During the visit |
| **Browser recording APIs (getUserMedia, WebCodecs)** | Web version of the recorder | Works in any modern browser, no install | Desktop app (needs installation) | Mic → Opus chunks | During the visit (web) |
| **capture-ingest service (FastAPI)** | Receives chunks, checks them, stores them | See Part 2 | — | Chunks → stored files + "audio stored" events | During and after the visit |
| **Playwright** | Automated tests of the web recorder with fake audio | Tests Chrome and Safari engines | Selenium (slower, flakier) | Test audio file → pass/fail | In testing |

### F2: Speech to text and "who said what"

| Tool | Used for | Why chosen | Other options (why not) | In → Out | When |
|---|---|---|---|---|---|
| **Whisper (via faster-whisper) on our own GPU** | Turns speech into text | Accurate, accepts vocabulary hints, data stays with us, no per-minute fee at scale | Cloud speech only (cost per minute, data leaves us); older engines like Kaldi (less accurate) | Audio → text + word timings | After each chunk arrives |
| **Cloud medical speech service** (AWS Transcribe Medical or Deepgram, picked at milestone M3) | Second, backup speech engine | Fallback if our GPU is down; some clinics may prefer it | Only one engine (single point of failure) | Audio → text | Backup / per clinic setting |
| **Provider switch ("router")** | Our own code that picks which engine to use | Swap vendors without changing the rest of the system | Hard-wire one vendor (locked in) | Audio + clinic setting → chosen engine | Every chunk |
| **PyAV (opus decoder)** | Opens the compressed audio | Standard, reliable | ffmpeg command line (slower, clunkier) | Opus chunk → raw audio | First step on each chunk |
| **Silero VAD** | Detects "someone is speaking" vs silence | Stops Whisper from making up words during silence | WebRTC VAD (less accurate in noise) | Audio → speech/no-speech | Before transcribing |
| **DeepFilterNet / RNNoise + drill filter** | Extra noise cleaning on the server | Tested on our noise samples; turned on only if it helps | No cleaning | Noisy audio → cleaner audio | Before transcribing |
| **pyannote-style diarization** | Groups the voices: "speaker A, speaker B" | Best open-source option | Cloud diarization only (when we use the cloud engine, we use theirs) | Audio → speaker turns | After transcribing |
| **Claude Haiku** (small, cheap AI) | Decides which speaker is the clinician, patient or hygienist | Understands context ("open wide" = clinician) | Rules only (break with 3+ speakers); voice enrollment (extra setup, optional later) | First minutes of transcript → role labels | Once per visit |
| **Specialty pack `asr/` files** | Hint words, fix-up list, number rules | See "What does tuned mean" above | — | Raw text → clean medical text | After transcribing |
| **WER test harness** | Measures the error rate on test recordings | Proves accuracy before release | Manual spot-checks (not repeatable) | Test audio + correct text → error score | In testing, every release |

### F3: Note writer (AI)

| Tool | Used for | Why chosen | Other options (why not) | In → Out | When |
|---|---|---|---|---|---|
| **Claude Opus** (big, smartest AI) | 4 passes: (1) pull out facts with quotes, (2) fill the form, (3) write paragraphs, (4) double-check every value | Highest accuracy on long, messy conversations | One single AI call (more errors); smaller model only (less accurate) | Transcript + form → draft note | After the visit ends |
| **Claude Haiku** | Cheap tasks: tagging small-talk vs clinical talk, splitting very long visits | About 10× cheaper for simple jobs | Use Opus for everything (costly) | Transcript lines → tags | Start of note writing |
| **Structured output (JSON Schema)** | Forces the AI to answer in the exact form shape | No broken or missing fields | Free text then parsing (error-prone) | Form definition → strict answer shape | Every AI call |
| **Prompt caching** | Re-uses the unchanged part of the instructions | Cuts cost and time | No caching (pay for the same text every time) | Instructions → cheaper repeat calls | Every AI call |
| **Quote checker (our own code)** | Confirms each quote really exists in the transcript | Catches made-up facts without another AI call | Trust the AI (unsafe) | Draft + transcript → removed or flagged values | After pass 4 |
| **Recorded AI answers ("cassettes")** | Saved AI replies so tests run without calling the AI | Fast, free, repeatable tests | Live calls in every test (slow, costly, varies) | Test input → saved answer | In testing |
| **Golden test set + AI judge** | Scores notes against the correct answer; Opus grades the paragraphs | Catches quality drops automatically | Human review only (slow) | Test transcripts → scores | Every instruction change (CI) |

### F4: Form builder (template framework)

| Tool | Used for | Why chosen | Other options (why not) | In → Out | When |
|---|---|---|---|---|---|
| **YAML files** | Where forms are written | Easy for humans (and clinicians) to read and edit | JSON (noisy to edit); a visual form builder (much more work, later maybe) | Author's form → YAML text | When building a pack |
| **Compiler (our own Python)** | Checks the YAML and turns it into the official form format | Precise errors with line numbers | Hand-checking | YAML → validated form definition | When a pack is published |
| **JSON Schema** | Generates the "answer shape" the AI must follow | Industry standard; Claude understands it | Custom format (no tools support it) | Form → AI answer shape | When a form is published |
| **CEL-style rule expressions** | Rules like "if knee surgery, range of motion is required" | Safe, simple, can't run harmful code | Python code in forms (unsafe); JSONLogic (harder to read) | Note values → pass / warning / block | While reviewing, before signing |
| **Jinja2 (sandboxed)** | Turns a filled form into readable note text/HTML | Standard templating, safe mode | Hand-written formatting per form (slow) | Filled note → text/HTML | Showing and exporting the note |
| **WeasyPrint** | Turns HTML into PDF | Pure Python, good layout | Headless Chrome (heavy to run), wkhtmltopdf (outdated) | HTML → PDF | Export |
| **Ed25519 signatures** | Signs each specialty pack | Proves a pack wasn't tampered with | No signing (risky) | Pack files → signature | Pack release and install |
| **template-registry service** | Stores versions of forms, clinic customizations | Clinics can tweak forms without copying them | Forms only in code (no per-clinic changes) | Form + clinic changes → final form | Start of each visit |
| **`scribe-tpl` command-line tool** | Lint and preview forms on a laptop | Fast feedback for pack authors | — | YAML → errors / preview | When building a pack |

### F5: Specialty packs (PT first, then dermatology, then dentistry)

These packs are mostly **content**, not software. The tools are the formats and the review process.

| Tool / item | Used for | Why chosen | Other options (why not) | In → Out | When |
|---|---|---|---|---|---|
| **Form YAML (F4 format)** | PT forms: evaluation, daily note, progress, re-eval, discharge | Reuses the form builder | — | Clinical knowledge → forms | Pack authoring |
| **Vocabulary + number rules (F2 format)** | Exercise names, test names, spoken numbers | Improves speech accuracy | — | Terms → speech hints | Pack authoring |
| **AI instruction snippets (F3 format)** | Specialty rules like "minutes only if explicitly said" | Keeps specialty rules out of the core code | Hard-code rules in F3 (every specialty change touches core) | Rules → AI instructions | Pack authoring |
| **Billing rule files (F7 format)** | E.g., PT 8-minute rule settings | Same reason | — | Rules → code suggestions | Pack authoring |
| **Export mapping files (F8 format)** | Which field goes where in WebPT/FHIR | Same reason | — | Mapping → export | Pack authoring |
| **Golden test cases** | Scripted, role-played visits with the "right answer" | Measures quality without real patient data | Real recordings (privacy risk) | Script → recorded test + expected note | Pack authoring, then every change |
| **AI agents (drafting)** | Draft forms, vocab, scripts | Fast first drafts | Clinicians writing from scratch (slow, expensive) | Specialty knowledge → drafts | Pack authoring |
| **Licensed clinician sign-off (`SME_SIGNOFF.yaml`)** | Review and approval record | Safety, accuracy, liability | Skip review (unsafe) | Drafts → approved pack | Before any release |

### F6: Review and sign screen

| Tool | Used for | Why chosen | Other options (why not) | In → Out | When |
|---|---|---|---|---|---|
| **React + TypeScript + Vite** | The web app clinicians use | Fast to build; Vite makes development quick | Next.js (server features we don't need), Angular (heavier) | Note data → screens | Review time |
| **TanStack Query** | Fetches and caches data from the server | Handles loading, retry and refresh well | Hand-written fetching (bug-prone), Redux (more boilerplate) | API → screen data | Review time |
| **Zustand** | Small local screen state (which field is selected) | Tiny and simple | Redux (more code) | Clicks → screen state | Review time |
| **WebSocket hub** | Live updates as the draft arrives | Note appears without refreshing | Polling every few seconds (slow, wasteful) | Events → live screen updates | While the note is being written |
| **Audio player with timestamps** | Click a field → hear that moment | Builds trust; easy to verify | Text-only evidence (harder to check) | Evidence link → audio clip | Review time |
| **Widget registry + SDK** | Plug-in screen parts per specialty (exercise table, ROM table, later body map, tooth chart) | New specialty = new widgets, no core rewrite | One fixed screen for all (poor fit) | Field + value → specialty control | Review time |
| **SRI + CSP (browser security rules)** | Make sure plug-in code is ours and unmodified | Plug-ins sit next to patient data | Trust all code (risky) | Code files → allowed/blocked | Page load |
| **review-api service (FastAPI)** | The single backend the screen talks to | One clean place for screen logic | Screen calls each service directly (messy, harder to secure) | Requests → combined data | Review time |
| **Vitest, Playwright, axe-core** | Unit tests, full click-through tests, accessibility checks | Standard, fast | Jest (slower with Vite); manual testing only | App → pass/fail | In testing |

### F7: Billing code helper

| Tool | Used for | Why chosen | Other options (why not) | In → Out | When |
|---|---|---|---|---|---|
| **Rule engine (JSONLogic rules in YAML)** | Exact rules: PT 8-minute rule, dental code by number of surfaces | Billing math must be exact and repeatable, not "AI-guessed" | AI only (can't be audited, may vary); full rule products like Drools (Java, heavy) | Note facts → procedure codes + units | After the draft is ready |
| **Claude Opus** | Picks the best diagnosis codes from a short list | Reading clinical meaning is what AI is good at | Keyword matching (misses context) | Note + candidate codes → chosen diagnoses with reasons | After the draft is ready |
| **Claude Haiku** | Cheap yes/no checks ("is there a new problem?") | Low cost | Opus for everything (costly) | Note → simple answers | After the draft is ready |
| **Official code tables** | ICD-10, HCPCS, NCCI/MUE (free, from CMS); CPT (AMA) and CDT (ADA) are **licensed** | Every suggestion is checked against the real code list | Hand-made lists (outdated, risky) | Code → valid/invalid | Every suggestion |
| **Validator** | Checks code pairs that can't be billed together, max units | Prevents claim denials | Skip (more denials) | Codes → cleaned list + warnings | Every suggestion |
| **Gap prompts** | "Mention lesion size to support code X" | Better documentation, no upcoding | — | Missing info → prompt to clinician | Review time |
| **Monitoring dashboard** | Watches each clinician's code patterns | Catches risky billing patterns early | No monitoring (legal risk) | Accepted codes → reports | Ongoing |

### F8: Sending notes to the clinic's software (EHR connector)

| Tool | Used for | Why chosen | Other options (why not) | In → Out | When |
|---|---|---|---|---|---|
| **PDF + copy-to-clipboard** | Works with **any** EHR on day one | No partnership needed | Wait for integrations (blocks launch) | Signed note → PDF / pasteable text | After signing (MVP) |
| **FHIR R4 + SMART on FHIR** | Standard way to send notes to FHIR-speaking EHRs; SMART = standard login and launch from inside the EHR | One build works with many EHRs | Custom build per EHR (slow) | Signed note → FHIR documents in EHR | After signing |
| **HAPI / Medplum** | Free test FHIR servers | Test without a real hospital | Test only in vendor sandboxes (slow access) | Our output → test results | In testing |
| **HL7 v2 (MLLP) + Mirth** | Older hospital message format | Many hospitals still run on it | Skip hospitals | Note → HL7 message | Later phase |
| **Vendor APIs** (WebPT, ModMed, Open Dental, Dentrix…) | Direct write into specialty systems | Some don't support FHIR | — | Note → vendor's format | After partnerships (details unverified) |
| **On-premise bridge (.NET or Go Windows service)** | Small program installed at dental offices whose software runs on a local server | Only way to reach local-only dental systems, using outgoing connections only | Ask clinics to open firewall ports (unsafe, rejected by IT) | Note from cloud → local dental software | Dental phase |
| **Retry queue + dead-letter queue** | Retries failed sends; parks failed ones for a human | Nothing is lost silently | Fire and forget (lost notes) | Failed export → retry or alert | When exports fail |
| **Patient matching logic** | Make sure the note goes to the right patient | Wrong-patient notes are dangerous | Match on name only (risky) | Schedule / EHR IDs → linked patient | Start of visit |

### F9: Security, privacy and AI rules

| Tool | Used for | Why chosen | Other options (why not) | In → Out | When |
|---|---|---|---|---|---|
| **OIDC / SAML single sign-on + SCIM** | Clinic staff log in with their existing work accounts (Okta, Microsoft, Google) | Clinics control who has access; staff who leave are removed quickly | Our own usernames/passwords only (weaker, extra work for clinics) | Staff login → verified identity | Every login |
| **MFA (WebAuthn / authenticator apps)** | Second login step | Required for patient data access | SMS codes (easier to hijack) | Login → verified user | Login and signing |
| **OPA or Cedar policies** | Who can do what (clinician signs, assistant edits) | Rules written in one place, testable | Permission checks scattered in code (error-prone) | User + action → allow/deny | Every request |
| **Postgres row-level security** | Clinic A can never see Clinic B's data | Enforced by the database itself, not just app code | App-only checks (one bug = data leak) | Query → only own clinic's rows | Every database query |
| **Cloud KMS, one key per clinic** | Encryption keys | Deleting a clinic's key makes its data unreadable | One shared key (bigger blast radius) | Data → encrypted data | Every save/read |
| **TLS 1.2+/mTLS** | Encryption on the network | Industry standard | — | Traffic → encrypted traffic | Always |
| **Append-only, hash-chained audit log + S3 Object Lock** | Records who viewed or changed what; can't be secretly edited | HIPAA requires access tracking; tamper-proof | Normal logs (can be edited or deleted) | Every action → permanent record | Always |
| **llm-guard (our wrapper)** | Every AI and speech call goes through it: approved vendors only, no-retention settings, no patient text in logs | One choke point for AI governance | Each feature calls AI directly (inconsistent) | AI request → approved, logged call | Every AI call |
| **Egress firewall allowlist** | Blocks connections to unapproved services | Backup to the code checks | Trust code only | Outgoing traffic → allowed/blocked | Always |
| **Retention service** | Auto-deletes audio after N days | Less stored data = less risk | Keep forever (more risk) | Policy + signed note → deletion | Daily |
| **Consent rules table** | Which states need everyone's permission to record | Different laws by state | One rule for all (illegal in some states) | Location + people → consent required | Start of visit |
| **De-identification pipeline + human check** | Strips identifiers before data is used for improvement | Only with patient permission | Use raw data (illegal) | Consented notes → anonymous data | Ongoing (later) |
| **gitleaks, secrets manager** | Keeps passwords and keys out of code | Prevents accidental leaks | Keys in config files (risky) | Code → leak alerts | Every commit |
| **SIEM + pen tests + SOC 2** | Security monitoring, outside hacker testing, formal certification | Customers and hospitals require it | — | Logs → alerts; system → findings / certificate | Before launch, then yearly |

---

## Part 4: The whole flow in one picture

```
 Visit starts
   │  Patient agrees (consent: recording + AI processing)                         [F1, F9]
   ▼
 Phone records → Opus chunks → upload → stored encrypted                          [F1]
   ▼
 Whisper (+ hints from specialty pack) → transcript; Haiku labels who's who      [F2, F5]
   ▼
 Claude Opus: facts with quotes → fill PT form → write paragraphs → double-check   [F3, F4, F5]
   ▼
 Rule engine + Claude: suggested billing codes                                    [F7]
   ▼
 Therapist reviews (clicks to hear evidence), fixes, accepts codes, signs         [F6]
   ▼
 PDF / clipboard / FHIR → clinic's EHR                                            [F8]
   ▼
 Audio auto-deleted after 7 days; every step was logged in the audit trail        [F9]
```
