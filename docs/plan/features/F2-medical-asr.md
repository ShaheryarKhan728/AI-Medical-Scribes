# F2 — Medical Speech Recognition & Speaker Diarization

Owner: F2 ASR team · Status: Plan (draft) · Binding contracts: `docs/plan/00-shared-contracts.md`

## 1) Goal & user stories

**Goal:** Turn stored encounter audio (`AudioChunk`) into an accurate, speaker-attributed, specialty-aware
transcript (`TranscriptSegment` stream + `transcript.completed`). It has to be fast enough for live
partials and accurate enough on specialty terms and numbers (tooth numbers, perio depths, ROM degrees,
lesion sizes) that note generation (F3) can extract structured fields with evidence.

User stories:
- As a **dentist**, when I say "number fourteen MOD composite, pocket depths three two four", the transcript reads
  `#14 MOD composite, pocket depths 3-2-4`, even with the handpiece running.
- As a **hygienist** charting perio aloud, my readings are attributed to me (not the dentist or patient), in order,
  with no dropped digits.
- As a **dermatologist**, morphology terms ("erythematous scaly plaque", "pearly papule with telangiectasia",
  "4 by 6 millimeter") come out spelled and normalized correctly.
- As a **physical therapist** in a noisy gym, "knee flexion one-twenty degrees, extension minus five" becomes
  `knee flexion 120°, extension -5°`, attributed to the clinician.
- As a **clinician reviewing a note (F6)**, I can click any evidence quote and land on the exact transcript segment
  and timestamp.
- As a **tenant admin**, I can choose self-hosted ASR (data stays in our VPC) or a BAA-covered cloud medical ASR,
  per tenant, and see cost per encounter.
- As an **ML engineer**, I can run a WER and medical-term-error-rate report per specialty against a fixed test set
  before any model, provider, or vocabulary change ships.

## 2) Scope / non-goals

In scope:
- `services/asr`: a worker that consumes `audio.chunk_stored` and emits `transcript.segment` (partial + final)
  and `transcript.completed`.
- A provider abstraction with ≥2 implementations: self-hosted Whisper-family (faster-whisper / CTranslate2 on GPU)
  and one cloud medical ASR (e.g., AWS Transcribe Medical or Deepgram medical, chosen at M3 under a BAA).
- Per-tenant provider selection and fallback policy.
- Speaker diarization and role labeling (clinician / patient / other, with a feature-local role detail for
  assistant/hygienist).
- Vocabulary biasing driven by specialty packs (F5): hotwords, initial prompt, phrase boosts, and post-ASR
  correction lexicon.
- Number/measurement normalization (dental tooth/surface notation, perio charts, mm/cm sizes, degrees, reps/sets, MMT grades).
- Noise robustness: VAD gating, denoise front end, and noise-augmented evaluation for dental drill, suction and gym noise.
- WER evaluation harness and specialty test sets; latency and cost dashboards.

Non-goals:
- Audio capture, device mic handling, upload/chunking (F1).
- Note generation, field extraction, and summarization (F3). F2 normalizes surface form only and never infers clinical facts.
- Template definitions (F4). Authoring the content of the specialty vocab (F5 owns the data, F2 owns the loader and schema needs).
- Transcript editing UI (F6). Translation and non-English ASR (English-only at v1; see open questions).
- Training foundation ASR models from scratch. Fine-tuning or adapters are optional later work (M7).

## 3) Architecture & components

```
audio.chunk_stored ─▶ [ingest] ─▶ per-encounter session (Redis state) ─▶ [preprocess: decode opus→PCM16k, VAD, denoise]
      ─▶ [provider router] ─▶ ASR provider (whisper-selfhosted | cloud-medical) ─▶ raw hypotheses + word timings
      ─▶ [diarization] ─▶ [role labeler] ─▶ [vocab corrector] ─▶ [normalizer] ─▶ [segmenter/stabilizer]
      ─▶ transcript.segment (is_final=false|true) ─▶ persist ─▶ on capture_ended+drain ─▶ [finalize pass] ─▶ transcript.completed
```

Directories:
- `services/asr/app/main.py`: FastAPI with health, admin, and a read API (`GET /encounters/{id}/transcript`) for F3/F6.
- `services/asr/app/worker/`: stream consumers (consumer group `asr`) for `audio.chunk_stored` and `encounter.capture_ended`.
- `services/asr/app/session/`: per-encounter session state (rolling audio buffer, last committed offset, speaker
  embeddings, seq gap tracking) in Redis, with Postgres for durable checkpoints.
- `services/asr/app/preprocess/`: opus decode (libopus via PyAV), resample check, Silero VAD, optional denoise
  (RNNoise / DeepFilterNet), and band-stop profile for high-pitch dental handpieces (~3–8 kHz tonal), selected by specialty pack.
- `services/asr/app/providers/`: `base.py` (`AsrProvider` protocol: `capabilities()`, `transcribe_stream()`,
  `transcribe_batch()`), `whisper_local.py`, `cloud_medical.py`, `fake.py` (deterministic, for tests).
- `services/asr/app/router.py`: picks a provider from `tenant_asr_config` and handles circuit-breaker fallback.
- `services/asr/app/diarization/`: pyannote-class embedding and clustering for self-hosted; uses provider diarization when supported.
- `services/asr/app/roles/`: role labeler (heuristics + `claude-haiku-5-5` classifier over first N minutes; enrollment voiceprint optional).
- `services/asr/app/vocab/`: loader for specialty-pack ASR vocab (`specialties/<pack>/asr/`), bias compiler (per
  provider format), and post-ASR fuzzy corrector (phonetic + edit distance against lexicon).
- `services/asr/app/normalize/`: rule-based ITN (inverse text normalization) engine with per-pack grammars
  (tooth numbers, surfaces, perio sequences, measurements, degrees, MMT, reps×sets).
- `services/asr/app/finalize/`: end-of-encounter second pass (higher-accuracy batch decode plus global re-diarization)
  that emits superseding finals.
- `packages/asr-eval/`: WER harness (CLI `asr-eval run --suite dentistry`), metrics, and report generation.
- `packages/contracts` (shared, existing): imports `TranscriptSegment`, `AudioChunk`, and event envelopes. F2 must not fork these.
- `infra/asr/`: GPU node pool (e.g., L4/A10G), model cache volume, and autoscaling on stream lag.

Key design choices:
- **Streaming model:** chunk-level near-real-time. Partials come from a sliding 10–15 s window on every chunk.
  Finals are committed when VAD detects a ≥600 ms pause or the window passes 20 s (LocalAgreement-2 stabilization).
- **Two-pass:** pass 1 (streaming) gives live feedback. Pass 2 (finalize) re-decodes the full audio with a larger
  model and beam and full-context diarization. Pass-2 finals supersede pass-1 segments (see CCR-2).
- **Idempotency:** a (`encounter_id`, `seq`) pair is processed at most once (dedupe on `sha256`). Out-of-order chunks
  are buffered until gap ≤ 5 s or a timeout, then processed with a gap marker.
- **PHI:** audio is read via short-lived signed URIs. Decoded PCM lives only in memory or encrypted tmpfs. Cloud
  providers are used only where a BAA exists and tenant config allows it (`phi_egress_allowed`).

## 4) Contracts consumed/produced

Consumed:
- Event `audio.chunk_stored` carrying **AudioChunk** (`encounter_id, seq, codec: opus, sample_rate: 16000, duration_ms, storage_uri, sha256`).
- Event `encounter.started`: reads **Encounter** (`tenant_id, specialty, visit_type, clinician_id`) to warm the session and load the pack vocab.
- Event `encounter.capture_ended`: triggers drain, finalize, and `transcript.completed`.
- **ConsentRecord**: F2 verifies that scope includes `ai_processing` before any decode and refuses (emitting a failure) otherwise.
- Specialty pack ASR assets from F5 (feature-local schema in §5, requested from F5).

Produced:
- Event `transcript.segment` carrying **TranscriptSegment** (`encounter_id, segment_id, speaker, start_ms, end_ms, text,
  confidence, is_final`). `speaker` uses only the contract enum. Hygienist/assistant map to `"other"` until CCR-1 is decided.
  `start_ms` and `end_ms` are encounter-relative, computed from cumulative `AudioChunk.duration_ms` by `seq`.
- Event `transcript.completed` (payload proposed in CCR-3).
- **AuditEvent** for every audio read, provider call (with provider id and region), transcript write, and transcript read via API.
- Encounter status transition `capturing → transcribing` (on first final) and the failure path to `failed`. The
  transition to `drafting` belongs to F3. If the orchestrator prefers a single status owner, this becomes an event only.

## 5) Data model additions (feature-local)

All tables carry `tenant_id` with Postgres RLS. Text columns that contain PHI are envelope-encrypted.
- `asr_tenant_config(tenant_id PK, primary_provider, fallback_provider, phi_egress_allowed bool, allowed_regions[],
  model_tier: "fast"|"accurate", finalize_pass_enabled bool, enrollment_enabled bool, updated_by, updated_at)`
- `asr_session(encounter_id PK, tenant_id, specialty, provider_used, pack_version, last_seq, committed_ms,
  state: "active"|"draining"|"finalizing"|"done"|"failed", error, started_at, completed_at)`
- `transcript_segment_store(segment_id PK, encounter_id, tenant_id, pass: 1|2, revision int, superseded_by,
  speaker, speaker_cluster, role_detail: "dentist"|"hygienist"|"assistant"|"therapist"|"aide"|null, start_ms,
  end_ms, text_enc, raw_text_enc, confidence, is_final, words_enc jsonb [{w,start_ms,end_ms,conf}], created_at)`.
  `raw_text` (before normalization) is kept so F6 can show the "heard as" view and the eval harness can work.
- `asr_usage(encounter_id, tenant_id, provider, audio_ms, gpu_ms, cost_usd_micros, rtf, created_at)` for cost tracking.
- `speaker_enrollment(clinician_id, tenant_id, embedding_enc, model_version, consent_ref, created_at)`: optional, M5.
- Specialty pack ASR asset schema (requested from F5, files under `specialties/<pack>/asr/`):
  `hotwords.yaml` (term, weight, phonetic variants), `prompt.txt` (Whisper initial prompt ≤ 224 tokens),
  `lexicon.tsv` (misrecognition → canonical), `itn_rules.yaml` (normalization grammar), `noise_profile.yaml`
  (denoise preset), `roles.yaml` (role cues, e.g., "probing", "open wide" → clinician).

## 6) Implementation milestones

**M1 — Skeleton, fake provider, contract wiring (1.5 wks)**
- Scaffold `services/asr`, consumer group on `audio.chunk_stored` and `encounter.capture_ended`, and session state.
- Opus decode, seq ordering and gap handling, `fake` provider, emit `transcript.segment` and `transcript.completed`.
- Consent check, AuditEvent emission, RLS migrations for §5 tables.
- AC: replaying a recorded encounter fixture through Redis produces ordered, idempotent segments (duplicate chunk
  causes no duplicate output). Encounter-relative timestamps are within 50 ms of ground truth. A missing consent scope emits failure plus audit.

**M2 — Self-hosted Whisper provider + streaming (2 wks)**
- faster-whisper (large-v3-turbo for streaming, large-v3 for finalize) on GPU with Silero VAD, sliding-window partials, and LocalAgreement commit.
- Finalize pass with superseding finals. Model cache and warm pool.
- AC: on the general-medical dev set, WER ≤ 12% for pass 1 and ≤ 9% for pass 2. Partial latency p95 ≤ 2.0 s after chunk
  stored. Final-segment latency p95 ≤ 4 s after end of utterance. `transcript.completed` p95 ≤ 60 s after capture end
  for a 20-min visit. RTF ≤ 0.15 on one L4.

**M3 — Provider abstraction + cloud medical provider + tenant routing (1.5 wks)**
- `AsrProvider` protocol and capability flags (streaming, diarization, custom vocab, word timings, region).
- Cloud adapter (vendor chosen by BAA availability and bake-off on the M6 harness). Router with per-tenant config,
  circuit breaker, and fallback (never falls back to cloud if `phi_egress_allowed=false`).
- Admin API to set `asr_tenant_config` (audited).
- AC: contract tests pass identically for whisper, cloud, and fake. Injected provider outage switches over in ≤ 10 s
  with no lost chunks. A tenant with egress disabled never makes a cloud call (verified by egress-deny test).

**M4 — Specialty vocabulary biasing + normalization (2 wks)**
- Pack loader with versioning and hot reload, compiling to Whisper prompt/hotwords and the cloud custom-vocabulary format.
- Post-ASR lexicon corrector (Double Metaphone + edit distance, confidence-gated, word timings kept).
- ITN engine with initial grammars:
  - Dentistry: Universal (1–32, A–T) tooth numbering and surfaces (M,O,D,B,L,F,I combos), perio six-point sequences
    ("three two four" → `3-2-4`), BOP/recession/mobility/furcation, quadrant terms.
  - Dermatology: dimensions ("four by six millimeters" → `4 x 6 mm`), Fitzpatrick type, morphology lexicon, body-site terms.
  - PT: degrees and negative ROM, MMT ("four plus out of five" → `4+/5`), sets×reps, pain scales (`6/10`), laterality.
- Normalization keeps `raw_text`. Ambiguous numbers (e.g., "fourteen fifteen") stay unnormalized and get a lowered confidence flag.
- AC: on specialty test sets, medical-term error rate (MTER) is ≥ 30% lower than M2 baseline. Numeric-entity accuracy
  ≥ 97% for dental tooth/surface and perio sequences and ≥ 95% for PT ROM/MMT. Overall WER does not regress.

**M5 — Diarization + role labeling (2 wks)**
- Self-hosted diarization (embedding + clustering with online assignment and global re-cluster in finalize). Provider
  diarization used when available.
- Role labeler: pack `roles.yaml` cues, speaking-share and question-pattern heuristics, and a `claude-haiku-5-5`
  classification over pass-1 text (cluster → role) with confidence. Optional clinician voice enrollment.
- Map roles to the contract `speaker` enum, with `role_detail` stored locally (CCR-1).
- AC: DER ≤ 15% on the 2–3-speaker dental set and ≤ 12% on derm/PT. Role-attribution accuracy (by speech duration)
  ≥ 95% for clinician vs patient and ≥ 85% for hygienist/assistant vs dentist. Uncertain clusters emit `"unknown"`, never a guess.

**M6 — Evaluation harness + specialty test sets (runs in parallel from M2, 2 wks)**
- `packages/asr-eval`: WER, CER, MTER (term list from packs), numeric-entity F1, DER, role accuracy, latency, and
  cost. Text normalization before scoring uses Whisper EnglishTextNormalizer plus pack ITN.
- Test sets (de-identified, consented, or synthetic role-play by clinicians): ≥ 5 h each for dentistry, dermatology,
  and PT, with stratified noise conditions (clean, drill/suction, gym/music) and noise augmentation (MUSAN plus recorded
  handpiece/ultrasonic scaler/treadmill clips at SNR 0–15 dB).
- CI gate: a PR touching `services/asr` or `specialties/*/asr` runs the "smoke" suite (30 min of audio). Nightly runs the full suite.
  Regression > 1.0 abs WER or > 2% numeric accuracy blocks the PR.
- AC: reproducible report (HTML + JSON) per provider/pack version. Baseline published for both providers.

**M7 — Noise robustness, hardening, cost/latency SLOs (2 wks)**
- Pack-selected denoise presets, A/B'd on the harness (enabled only if WER improves). VAD tuning for drill bursts.
- Optional LoRA fine-tune of Whisper on de-identified specialty data, if M4 targets are missed.
- Autoscaling on stream lag, backpressure, dead-letter queue, retry policy, and chaos tests. Per-encounter cost metering.
- AC: in the drill/gym noise stratum, WER is ≤ 1.5× the clean WER. Cost ≤ $0.10 per 20-min encounter self-hosted at
  60% GPU utilization (cloud cost tracked separately). Error budget is 99.5% of encounters completed without manual
  retry. The load test handles 200 concurrent encounters per GPU pool with p95 targets held.

## 7) Testing strategy

- **Unit:** ITN grammars (table-driven, hundreds of cases per pack, including negatives like "number 14" in non-dental
  context), lexicon corrector, seq ordering/gap logic, timestamp math, role mapping, and bias compilers per provider.
- **Contract tests:** the provider conformance suite runs against every `AsrProvider`. Schema tests make sure emitted
  events validate against `packages/contracts` (`TranscriptSegment`, envelope).
- **Integration:** docker-compose with Redis, Postgres, MinIO, and the fake provider. Replay recorded encounter fixtures end to end.
  The GPU job runs the real whisper path nightly.
- **Accuracy:** the M6 harness with CI smoke and nightly full runs. Per-stratum dashboards. Golden "trap" utterances
  (e.g., "#3 vs #13", "plus five vs minus five").
- **Load/latency:** k6 or Locust synthetic chunk producer, measuring p50/p95 partial/final latency, stream lag, and GPU utilization.
- **Security:** egress-deny test for non-BAA tenants, check that no PHI appears in logs (log scrubber test), audit coverage
  test (every read/write has an AuditEvent), and RLS cross-tenant read test.
- **Downstream:** shared fixture with F3, so F3's extraction tests consume F2's real normalized output.

## 8) Risks & open questions

Risks:
1. **Numeric/term misrecognition in noise.** Tooth numbers, perio depths, and ROM signs are high-stakes. A single dropped digit
   corrupts a chart. Mitigation: ITN with confidence gating, keeping `raw_text`, a finalize pass, and F6 highlighting
   low-confidence numeric tokens. Numeric accuracy is a first-class metric.
2. **Diarization/role errors with 3+ speakers** (dentist, hygienist, assistant, masked patient with mouth open and short
   utterances). Mitigation: enrollment, pack role cues, `"unknown"` instead of guessing, and global re-cluster.
3. **Test data scarcity and PHI constraints.** Real specialty audio is hard to obtain legally. Mitigation: clinician
   role-play recordings, consented de-identified pilots under a BAA, and synthetic TTS plus noise mixing (only for augmentation, never as the sole benchmark).
4. Whisper hallucinations on silence or noise (repeated phrases, invented text). Mitigation: VAD gating,
   `no_speech_prob`/compression-ratio filters, and a hallucination detector in the eval harness.
5. GPU cost and capacity spikes (morning clinic peaks). Mitigation: autoscaling, a `fast` tier, and cloud overflow where egress is allowed.

Open questions:
- Should `transcript.segment` partials go to F6 live, or only finals? This decides the fan-out volume.
- Which tooth numbering systems are needed at launch (Universal only, or also FDI/Palmer for non-US tenants)? This is an F5 pack decision.
- Is Spanish or bilingual visit support needed for v1? It affects provider choice and the eval sets.
- Audio retention after transcription is defined by F9. F2 assumes it never deletes source audio itself.
- Should F2 or the orchestrator own `Encounter.status = transcribing`?

## 9) Dependencies on other features

- **F1 capture:** produces `AudioChunk` and `audio.chunk_stored` with monotonically assigned `seq`, plus `encounter.capture_ended`.
  Assumes opus/16 kHz mono, chunk duration 1–10 s, and a final chunk flagged by `capture_ended` carrying the last seq (or F2 infers it).
- **F3 note generation:** consumes `transcript.segment` (finals) and `transcript.completed`. It must handle superseded segments
  (pass-2) by treating the latest revision as authoritative and citing only `segment_id`s present at `transcript.completed`.
- **F4 template framework:** no direct dependency. Field types `tooth`/`measurement` inform the ITN output formats (aligned with F4).
- **F5 specialty packs:** must ship the `asr/` asset folder (§5 schema) per pack. F2 provides the schema, validator, and loader.
- **F6 clinician review UI:** reads the transcript via the F2 read API or events. Shows `raw_text` vs normalized text and low-confidence tokens.
  Optionally renders live partials.
- **F7 coding assist:** indirect only, through F3 evidence.
- **F8 EHR gateway:** none.
- **F9 security/compliance:** KMS keys, AuditEvent sink, BAA registry (which cloud providers and regions are allowed), audio
  retention policy, and log scrubbing standards. F2 needs F9's BAA registry before M3 ships to production.

## 10) Contract change requests

- **CCR-1: speaker role detail.** The shared `speaker` enum cannot express hygienist/assistant/aide, which matters for dental and PT
  notes (e.g., who performed the perio charting). Request: add optional `speaker_role_detail: string|null` (values from the specialty
  pack, e.g., "hygienist", "dental_assistant", "pt_aide") and optional `speaker_label: string` (stable diarization cluster id, e.g.,
  "spk_2") to **TranscriptSegment**. Fallback without approval: map to `"other"` and keep the detail feature-local.
- **CCR-2: partial/revision semantics.** Partials and pass-2 finals replace earlier segments, and the contract has no way to express this.
  Request: add optional `revision: int` (default 0) and `supersedes: [segment_id]` to **TranscriptSegment**. Rule: consumers
  keep the highest revision, and a final with `supersedes` invalidates the listed segments.
- **CCR-3: `transcript.completed` payload.** It is currently undefined. Proposal: `{encounter_id, tenant_id, final_segment_ids: [..],
  duration_ms, provider, model_version, pack_version, language, quality: {avg_confidence, low_confidence_ratio}, completed_at}`.
- **CCR-4 (optional, low priority):** add optional `raw_text` and `words: [{w, start_ms, end_ms, confidence}]` to **TranscriptSegment**,
  so F3 evidence quotes and F6 highlighting can point at exact word spans. Fallback: F2 read API exposes them.
