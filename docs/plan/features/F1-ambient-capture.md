# F1 — Ambient Audio Capture & Patient Consent

Status: Draft plan · Owner: F1 · Binding contracts: `docs/plan/00-shared-contracts.md`

## 1. Goal & user stories

**Goal:** Reliably capture the full clinician–patient conversation in real clinics (noisy, poor Wi-Fi,
phones in pockets), only after documented patient consent, and deliver ordered, integrity-checked
`AudioChunk`s to object storage with events that downstream ASR (F2) can consume in near-real time.

User stories:
- **US1 (clinician, consent):** Before recording, I pick how the patient consented (verbal, written, or
  digital) and the scopes. Recording cannot start until a `ConsentRecord` exists.
- **US2 (patient, digital consent):** I read a plain-language consent screen on the clinic tablet (or
  a QR link on my phone), and sign or tap to agree. I can decline, and then nothing is recorded.
- **US3 (clinician, controls):** I start, pause (for example while the patient changes or for a
  sensitive aside), resume, and stop the encounter with one tap, a lock-screen control or a headset button.
- **US4 (PT clinician):** The phone stays in my pocket for a 45-minute gym session. Recording survives
  the screen locking and backgrounding and doesn't drain the battery.
- **US5 (dentist):** Drills and suction are running. Speech stays usable, and I can see a warning if
  audio quality is poor.
- **US6 (front office / IT):** A fixed room mic (web client on a room PC) can record an encounter
  instead of, or alongside, the clinician's phone.
- **US7 (clinician, bad Wi-Fi):** If the network drops, recording continues locally and uploads
  automatically when the network is back. Nothing is lost, and I see "3 min pending upload".
- **US8 (compliance):** Every consent, start/pause/stop, upload and playback action is audited, and
  recordings without valid consent are rejected server-side.

## 2. Scope / non-goals

In scope:
- Expo/React Native mobile capture app (`apps/capture-mobile`) and web capture client (`apps/capture-web`).
- Consent flow (verbal/written/digital), consent gating on client **and** server.
- Encounter capture lifecycle: start / pause / resume / stop; producing `encounter.started` and `encounter.capture_ended`.
- Opus 16 kHz mono encoding, chunking (default 5 s chunks), WebSocket streaming with acks.
- Encrypted on-device buffer, resumable upload (WebSocket replay + HTTP PUT fallback).
- Client-side noise handling (high-pass filter, noise suppression, AGC, VAD and quality metrics).
- Multi-device capture (phone + room mic) with per-device chunk streams.
- iOS/Android background recording, interruptions (phone calls) and battery limits.
- `services/capture-ingest`: auth, consent check, chunk validation, store to S3, emit `audio.chunk_stored`.

Non-goals:
- Transcription, diarization and speaker labels (F2). Note generation (F3).
- Choosing the best channel when several devices record (F2 decides; F1 only provides aligned streams).
- Patient identity matching and scheduling. `patient_ref` comes from the encounter creator (F8 schedule pull or manual entry).
- Audio retention/deletion policy engine (F9). F1 tags objects so F9 can enforce the policy.
- Audio playback UI for review (F6).

## 3. Architecture & components

```
apps/capture-mobile (Expo RN)         apps/capture-web (React)
  ├─ consent/        (flows, signature pad, QR handoff)
  ├─ recorder/       (native module: AVAudioEngine / AudioRecord → DSP → Opus)
  ├─ buffer/         (encrypted SQLite + files: pending chunks, upload cursor)
  ├─ uplink/         (WS client, ack window, backoff, HTTP fallback)
  └─ session/        (state machine: idle→consented→recording⇄paused→stopping→ended)
packages/capture-protocol   (TS + Pydantic: WS frame schemas, shared state machine spec)
packages/audio-dsp          (shared DSP params; WASM RNNoise for web; config per specialty pack)
services/capture-ingest (FastAPI)
  ├─ api/consent.py         POST /encounters/{id}/consent, GET consent text (versioned)
  ├─ api/encounters.py      POST /encounters (status=capturing), POST /{id}/stop
  ├─ ws/stream.py           WS /v1/capture/{encounter_id}/devices/{device_id}
  ├─ api/chunks.py          PUT /v1/capture/{encounter_id}/chunks/{device_id}/{seq} (fallback/resume)
  ├─ storage.py             S3 put (SSE-KMS), sha256 verification, idempotent key
  ├─ finalizer.py           completeness check → encounter.capture_ended
  └─ events.py              Redis Streams publisher (outbox pattern)
```

Key design decisions:
- **Native capture module** (Expo config plugin + Swift/Kotlin) instead of `expo-av`. We need
  continuous PCM frames, background audio sessions and on-device Opus encoding (libopus). `expo-av`
  file-based recording can't stream chunks reliably.
- **Opus in Ogg pages, 16 kHz mono, about 24 kbps VBR, 20 ms frames, 5 s chunks.** Each chunk is
  independently decodable (has its own Ogg header), so F2 can process any chunk alone. That's about 15 KB per chunk and 11 MB per hour.
- **Encrypt at rest on device:** AES-GCM with a key in iOS Keychain or Android Keystore. On web, use a non-extractable
  WebCrypto key in IndexedDB. Buffered chunks are deleted only after the server acks.
- **Ingest is stateless.** Per-device upload cursors live in Redis, and durable chunk rows live in Postgres.
- **Idempotency:** the object key is `tenants/{tenant_id}/encounters/{encounter_id}/{device_id}/{seq:06d}.ogg`.
  A re-upload with the same sha256 is a no-op ack. A different sha256 for the same seq is rejected and audited.
- **Monotonic `seq` per encounter.** The ingest service assigns the global `AudioChunk.seq` in arrival
  order per (encounter, device). The client `device_seq` is kept feature-local (see §5 and §10).
- **Pause** stops the mic, so no audio is captured while paused. The pause span is recorded locally (§5), so
  F2 knows the timeline has a gap.

WebSocket protocol (`packages/capture-protocol`): binary frames are `[header JSON len][header][ogg bytes]`. The
header is `{device_seq, device_start_ms, duration_ms, sha256, vad_speech_ratio, snr_db}`. Server replies
`{ack: device_seq, seq}` or `{nack: device_seq, reason}`. Control frames are `hello{resume_from}`,
`pause`, `resume`, `stop{final_device_seq}`, `heartbeat`. Auth is a short-lived JWT (5 min, refreshed in-band) tied to
tenant, clinician and device.

## 4. Contracts consumed / produced

Consumed:
- `Encounter`: created by F1 when capture starts (or adopted if F8 pre-created it from the schedule).
  F1 sets `status="capturing"`, `consent_id`, `started_at`, `ended_at`, and `status="failed"` on an unrecoverable capture.
- Specialty pack config (F5) for DSP presets, such as `dentistry` → aggressive drill-band suppression and
  `physical_therapy` → far-field AGC. It's read as opaque config and never hard-coded.
- Auth and tenant identity, KMS keys, the audit sink (F9).

Produced:
- `ConsentRecord`: exactly one per encounter before any audio is accepted. `scope` must include
  `"recording"` to accept audio. Missing `"ai_processing"` blocks F2 downstream (F1 just records it).
- `AudioChunk`: one per stored chunk, with `codec="opus"` and `sample_rate=16000`.
- `AuditEvent`: consent captured/declined, capture started/paused/resumed/stopped, chunk stored,
  chunk rejected, device joined/left, consent override attempts.
- Events:
  - `encounter.started`: when the first device begins after consent.
  - `audio.chunk_stored`: payload is the `AudioChunk` (plus the feature-local extras in §10 if approved).
  - `encounter.capture_ended`: emitted once, after stop **and** all devices have uploaded through
    `final_device_seq` (or a 24 h drain timeout lapses, with `incomplete=true` in the details).

## 5. Data model additions (feature-local)

Postgres (schema `capture`; every table has `tenant_id` and RLS):
- `capture_devices` `{device_id, tenant_id, clinician_id?, kind: "phone"|"tablet"|"room_mic"|"web", platform, app_version, registered_at, revoked_at}`
- `capture_sessions` `{encounter_id, device_id, tenant_id, role: "primary"|"secondary", joined_at, left_at, final_device_seq, last_acked_device_seq, state}`
- `capture_chunks` `{encounter_id, seq, device_id, device_seq, device_start_ms, duration_ms, storage_uri, sha256, vad_speech_ratio, snr_db, received_at, late: bool}`, unique (encounter_id, device_id, device_seq)
- `capture_pauses` `{encounter_id, device_id, paused_at_ms, resumed_at_ms, reason: "manual"|"interruption"|"system"}`
- `consent_artifacts` `{consent_id, tenant_id, consent_text_version, language, signature_uri?, witness_id?, patient_signer_name?, declined: bool}`. Written and digital signatures are stored as encrypted S3 objects.
- `consent_texts` `{version, tenant_id?, language, body_md, effective_from}`
- `event_outbox` (shared pattern, F1 instance) for transactional event publishing.

Device-local storage: encrypted SQLite tables `pending_chunks`, `session_state`, `upload_cursor`.

## 6. Implementation milestones

**M1 — Protocol, ingest skeleton, consent API (backend first)**
- Define WS and HTTP frame schemas in `packages/capture-protocol` (TS + Pydantic, generated from one JSON Schema).
- `capture-ingest`: POST /encounters, consent endpoints, WS endpoint, S3 store with SSE-KMS, `capture_chunks`, outbox to Redis Streams.
- Server-side consent gate: WS upgrade is rejected (4403) unless a non-declined `ConsentRecord` with `recording` scope exists.
- AC: A scripted Python client streams 60 Ogg/Opus chunks. 60 `audio.chunk_stored` events arrive with correct
  sha256. Duplicate uploads are idempotent. Streaming without consent is rejected and audited.

**M2 — Web capture client (fastest end-to-end path)**
- `getUserMedia` (with `noiseSuppression`, `echoCancellation:false`, `autoGainControl`) → AudioWorklet resample to 16 kHz →
  WebCodecs `AudioEncoder` (opus), with a fallback to opus-wasm (`opus-recorder`/libopus WASM) for Safari < 26.
- Consent screens (verbal attestation checkbox, written = photo upload, digital = signature pad), plus start/pause/resume/stop UI.
- IndexedDB encrypted buffer, plus a WS uplink with an ack window (max 12 in flight) and exponential backoff.
- AC: A 30-minute recording in Chrome, Edge and Safari produces a contiguous chunk sequence. Killing the network for 5 min
  loses nothing, and the backlog drains within 60 s of reconnect.

**M3 — Mobile native recorder (foreground)**
- Expo config plugin with a Swift module (AVAudioEngine, `.playAndRecord`/`.record` category, `measurement`
  mode off, voice processing on) and a Kotlin module (AudioRecord `VOICE_RECOGNITION` source, NoiseSuppressor/AGC where available).
- On-device libopus encode, 5 s Ogg chunk writer, encrypted file buffer and an SQLite queue.
- Consent flows in RN, including QR handoff for patient-device digital consent (short-lived signed URL, no PHI in the URL).
- AC: Builds for iOS 17+ and Android 10+. A 30 min foreground recording has ≤ 0.1% frame drops. Chunks validate server-side.

**M4 — Background, interruptions, battery**
- iOS: `UIBackgroundModes: audio`, handle `AVAudioSession.interruptionNotification` (auto-pause on a call,
  prompt to resume), route changes (AirPods connect), and Now Playing/lock-screen controls.
- Android: foreground service (`FOREGROUND_SERVICE_MICROPHONE`, Android 14 type), a persistent notification with
  pause/stop, and a battery-optimization exemption prompt. Handle `AudioFocus` loss.
- Batch uploads by power state (upload every 30 s when on cellular/low battery), and suspend the screen wake lock.
- Safety cap: auto-stop at a 2 h encounter max (configurable), with a warning at 90 min.
- AC: A 60 min pocket recording with the screen locked uses ≤ 8% battery on reference devices (iPhone 13, Pixel 7).
  An incoming call pauses, resume works, and the pause gap shows in `capture_pauses`. An app kill still keeps the buffered
  chunks, which upload on relaunch.

**M5 — Offline buffering & resumable upload hardening**
- `hello{resume_from}` handshake. The server returns its `last_acked_device_seq`, and the client resends the gaps.
- HTTP PUT fallback for networks that block WS (some clinic proxies), with the same idempotency.
- Device storage guard: warn at 500 MB free, refuse to start below 200 MB. Upload priority is oldest first.
- Finalizer: after `stop`, wait for all devices to reach `final_device_seq`, then emit `encounter.capture_ended`. A 24 h
  drain timeout marks the encounter `incomplete` and notifies the clinician.
- AC: A chaos test (random 10–120 s network drops, 30% packet loss via toxiproxy, app kill and relaunch) gives
  100% chunk delivery with no duplicates in S3. `capture_ended` is emitted exactly once.

**M6 — Noise handling & quality signals**
- DSP chain: 80 Hz high-pass, RNNoise (mobile native / web WASM) with a specialty-pack preset (dental
  notch/band suppression for 2–8 kHz drill tones, applied only when speech is not present), and AGC tuned for far-field.
- Per-chunk `snr_db`, `vad_speech_ratio` and clipping %. A live UI meter shows "audio poor — move phone closer".
- Option to also upload unprocessed audio (A/B, internal only and gated by flag) to tune DSP against F2 WER.
- AC: On a recorded corpus (dental drill, PT gym music, quiet derm room), F2 WER with the DSP chain is ≤ the WER without it.
  The poor-audio warning fires when SNR < 5 dB for more than 20 s.

**M7 — Multi-device capture**
- Device registration and pairing: the room mic (web kiosk) joins an encounter via a clinician-scanned QR code or a room
  assignment. Roles are primary or secondary.
- Clock alignment: NTP-style offset estimate in `hello`/`heartbeat` (RTT/2). `device_start_ms` is normalized to the
  encounter timeline. A 1 kHz chirp isn't needed for v1.
- Stop on primary stops all devices. A secondary leaving doesn't end the encounter.
- AC: Phone + room mic for 20 min. Both streams are stored, aligned within ±150 ms (checked against a clap test), and
  `capture_ended` waits for both.

**M8 — Compliance hardening & release**
- Audit coverage review with F9. Consent text versioning and localization (EN/ES). MDM/managed-device config for room
  kiosks. Remote device revocation. Pen-test findings fixed. Crash-free sessions ≥ 99.5% in beta.
- AC: F9 sign-off checklist passes, and every capture action maps to an `AuditEvent`. Beta runs in 3 pilot clinics (one per specialty).

## 7. Testing strategy

- **Unit:** session state machine (property tests for all transition sequences), chunker boundary math,
  sha256/idempotency logic, consent gate, finalizer completeness.
- **Contract tests:** JSON Schema conformance for WS frames and the `AudioChunk`/event payloads, shared with the F2 consumer tests.
- **Integration:** ingest service against MinIO, Postgres and Redis in docker-compose. A Python fake client replays fixture audio.
- **Chaos/network:** toxiproxy profiles (clinic Wi-Fi: 300 ms jitter, 10% loss, 60 s outages) in CI nightly.
- **Device lab:** Detox (RN) plus manual scripts on a device matrix (iPhone SE3/13/15, Pixel 7, Samsung A-series
  low-end, iPad for kiosk). Background/lock and call-interruption scripts. Battery measured via Xcode Energy Log / Battery Historian.
- **Web:** Playwright with a fake media stream (`--use-file-for-fake-audio-capture`) on Chrome, plus WebKit for the Safari path.
- **Audio quality:** a corpus of 30 consented or synthetic recordings per specialty environment. Track SNR and F2 WER per DSP config.
- **Load:** 500 concurrent encounters × 2 devices for each ingest replica. p99 ack latency < 500 ms.
- **Security:** consent-bypass attempts, cross-tenant encounter_id guessing, replay of expired JWTs, and tampered sha256.

## 8. Risks & open questions

Risks:
1. **iOS/Android background kills.** OS audio-session interruptions, OEM battery killers (Samsung, Xiaomi) and
   Android 14+ foreground-service rules can stop capture silently. *Mitigation:* foreground service plus a heartbeat
   watchdog. The server flags "device silent > 30 s while recording" and pushes a notification to the clinician. Buffered audio is never discarded.
2. **Far-field and noisy audio quality** (phone in pocket muffles audio, drills and gym music mask it) hurts F2 and F3 accuracy.
   *Mitigation:* DSP presets, a room-mic option, live quality feedback and a measured WER gate (M6). We may need clip-on mic guidance.
3. **Consent validity and legal variance.** Two-party/all-party consent states, minors and guardians, and verbal consent
   evidentiary strength. *Mitigation:* versioned consent text, a witness field, tenant-configurable required methods, and F9/legal review.
4. Device-side PHI: lost or stolen phones with buffered audio. Mitigated by Keystore/Keychain encryption, app PIN/biometric unlock,
   and remote revoke that wipes the buffer on the next launch.
5. Data loss when a device is destroyed before upload. That audio is unrecoverable, so the UI must surface the pending backlog prominently.

Open questions:
- Should a verbal consent statement also be recorded as audio at the start (the first chunk) as evidence? That needs F9/legal input.
- Is 5 s the right chunk size for F2's streaming latency target, or does F2 want 2 s? (It's configurable, defaulting to 5 s.)
- When the patient revokes consent mid-encounter, do we delete the captured audio or keep it but block processing? (F9 policy.)
- Do the room mics need to support dedicated hardware (USB array mics on a kiosk PC), or only the browser default input?
- Who creates `Encounter` when F8 has pulled the schedule? F1 adopts it if an `encounter_id` is supplied, and otherwise creates it.

## 9. Dependencies on other features

- **F2 ASR:** consumes `audio.chunk_stored` / `encounter.capture_ended`. F1 must agree with F2 on chunk size, Ogg
  framing, how multi-device streams are distinguished, and pause-gap semantics. F2 owns the WER corpus evaluation used in M6.
- **F5 specialty packs:** provide the DSP preset config (`capture.dsp_preset`) and optional consent text addenda per specialty.
- **F4 template framework:** only `template_id`/`visit_type` selection at encounter start (it's passed through, and F1 doesn't interpret it).
- **F6 clinician review UI:** shows capture completeness/incomplete flags and pause gaps. F1 provides signed playback URLs via an API.
- **F8 EHR gateway:** may pre-create `Encounter` with `patient_ref` from the schedule. F1 adopts it.
- **F9 security/compliance:** KMS keys, audit sink, auth/JWT issuance, device MDM policy, retention/deletion of
  audio objects, consent policy per jurisdiction, and the pen-test.
- **F3, F7:** no direct dependency.

## 10. Contract change requests

1. **`AudioChunk` add optional fields** `device_id: string`, `start_ms: int` (offset from encounter start,
   clock-aligned) and `tenant_id`. Reason: multi-device capture and pause gaps make `seq` alone ambiguous for timeline
   reconstruction, F2 needs `start_ms` to emit correct `TranscriptSegment.start_ms`, and the cross-cutting rule
   requires `tenant_id` on every row. All three are additive and backward compatible.
2. **Define the `encounter.capture_ended` payload** as `{encounter_id, tenant_id, device_ids, total_chunks, total_duration_ms,
   pauses: [{start_ms, end_ms}], incomplete: bool}`. Today no event payloads are specified, and F2 needs completeness info to finalize.
3. **`ConsentRecord` add optional `revoked_at`** to represent mid-encounter revocation without deleting the record (it is not a new status).
