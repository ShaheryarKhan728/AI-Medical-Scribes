# F6 — Clinician Review & Sign-off Workspace

Owner: F6. Binding contracts: `docs/plan/00-shared-contracts.md` (not redefined here).

## 1) Goal & user stories

Goal: the clinician should be able to go from "draft ready" to "signed" in under 60 seconds for a routine visit,
and should be able to trust every value because it is one click from the transcript and audio it came from.

User stories
- **Inbox.** As a clinician I see my encounters grouped by `Encounter.status`, with drafts that need review
  (`in_review`) at the top and sorted by age. I can see the count of missing and low-confidence fields before I
  open a note.
- **Evidence.** When I click a field, the transcript scrolls to and highlights the `FieldValue.evidence` segments,
  and audio plays from `start_ms`.
- **Trust flags.** A field with `status` = `inferred`, a field with `status` = `missing` and `required`, and a field with
  `confidence` below the threshold each look visibly different. I cannot sign until every required missing field is resolved.
- **Edit.** I change a value inline and its status becomes `clinician_edited`. I can undo the change. Autosave
  happens within 1 s.
- **Regenerate.** I ask for a single section to be regenerated, with optional guidance ("emphasize the gait
  findings"). My edits in other sections are kept.
- **Specialty widgets.** A dermatologist marks lesions on a body map. A dentist charts teeth and 6-point perio
  depths on a tablet chairside. A PT enters ROM/MMT in a table and keeps an exercise flowsheet.
- **Codes.** I accept or reject each `CodeSuggestion` and can see its evidence. Only accepted codes become
  `final_codes`.
- **Sign.** I attest and sign, a `SignedNote` is produced, and export starts. After signing, I can add a
  timestamped addendum but cannot edit the signed content.
- **Live drafting.** While the draft is still being generated, sections stream in live and I can start reviewing
  early sections.
- **Quality lead.** As a quality lead I see edit-distance metrics per template, field and model/prompt version,
  so I can find weak extractions.

## 2) Scope / non-goals

In scope:
- `apps/review-web`, a React SPA that supports desktop and tablet.
- `services/review-api`, the BFF and API gateway (REST + WebSocket).
- The widget registry SDK (`packages/review-widgets-sdk`) and generic widgets.
- The flows for sign, attest and addendum.
- Edit telemetry.
- Accessibility to WCAG 2.2 AA.

Non-goals:
- Capture (F1) and ASR (F2).
- Note-generation logic and prompts (F3). F6 only *requests* regeneration.
- Template authoring UI (F4).
- Specialty-specific widget implementations. F5 packs ship these. F6 ships the registry, the generic fallbacks
  and one reference widget per specialty, which F5 owns after M5.
- Code inference (F7).
- EHR transport (F8).
- Identity provider, KMS and audit storage (F9). F6 calls into these.
- Patient-facing views.
- Offline review.

**BFF placement.** F6 owns `services/review-api`. It is UI-shaped: it aggregates Encounter, DraftNote, segments,
codes and template into one view model, and it fans out pub/sub to the WebSocket. It is deliberately thin: it
holds no generation or export logic, and its writes go to the review tables plus emitted events.

AuthN and AuthZ middleware (OIDC, tenant RLS context, role checks) come from the shared package
`packages/authz`, which F9 owns. If the orchestrator later introduces a platform-wide API gateway, `review-api`
sits behind it unchanged.

## 3) Architecture & components

```
apps/review-web/                React 18 + TS, Vite, TanStack Query, Zustand (local UI state), React Router
  src/inbox/                    encounter list, filters, status tabs, keyboard nav
  src/workspace/                NoteWorkspace layout (note pane | transcript pane | codes drawer)
    note/                       SectionView, FieldRow, FieldFlags, NarrativeEditor (TipTap, plain-text out)
    transcript/                 TranscriptPane (virtualized), EvidenceHighlighter, AudioPlayer (HLS-less, ranged MP3/Opus)
    codes/                      CodeSuggestionPanel
    sign/                       SignDialog, AttestationText, AddendumEditor
  src/widgets/                  registry runtime + generic widgets per Field.type
  src/realtime/                 WS client, reconnect + resume-from-cursor, query-cache patching
  src/telemetry/                edit-distance calc (client preview), UX timing
  src/a11y/, src/hotkeys/       focus management, shortcut map (tinykeys), skip links
packages/review-widgets-sdk/    types + helpers for pack widgets (published to packs)
packages/review-api-client/     generated TS client from review-api OpenAPI
services/review-api/            FastAPI
  routers/encounters.py         inbox, encounter view model
  routers/notes.py              field patch, narrative patch, regenerate, sign, addendum
  routers/codes.py              accept/reject
  routers/media.py              presigned audio range URLs (audit-logged)
  ws/hub.py                     WS endpoint; subscribes Redis Streams -> per-tenant/per-encounter channels
  domain/signing.py             canonicalize + content_hash, SignedNote assembly
  domain/telemetry.py           edit-distance metrics
  db/                           Alembic migrations for feature-local tables (Section 5)
```

How it works:
- **Reading a note.** `GET /encounters/{id}/workspace` returns {Encounter, TemplateDefinition, DraftNote
  (with the edits overlay applied), TranscriptSegment[], CodeSuggestion[], widget manifest refs, revision}.
- **Writes.** Each `PATCH` carries `If-Match: revision`. The server persists to `review_field_edit`, applies the
  edit to the working DraftNote and emits `note.updated`.
- **Real-time.** The WebSocket at `/ws?encounter_id=` relays `transcript.segment`, `note.drafted`,
  `note.updated` (including those from other tabs or devices), `codes.suggested`, `note.signed` and
  `export.completed` / `export.failed`. The client patches its TanStack cache.
- **Reconnect.** On reconnect the client sends `last_event_id`, and the hub replays from the Redis Stream.
- **Audio.** The server maps `start_ms` to `AudioChunk.seq`, using cumulative `duration_ms`, and returns
  short-lived presigned URLs for the covering chunks. The client decodes Opus with WebAudio, or with an
  opus-decoder WASM fallback on Safari. Playback is gapless across chunks.
- **Tablet.** The layout is responsive. On widths of 1024px or less the transcript becomes a bottom sheet.
  Hit targets are at least 44px, and Pointer Events support pen/finger on the charts.
- **Keyboard map.**

  | Key | Action |
  |---|---|
  | `j` / `k` | Next / previous field |
  | `n` | Next flagged field |
  | `e` / `Enter` | Edit |
  | `Esc` | Cancel |
  | `space` | Play / pause evidence |
  | `[` / `]` | Previous / next evidence segment |
  | `r` | Regenerate section |
  | `c` | Codes panel |
  | `a` / `x` | Accept / reject code |
  | `Ctrl+Enter` | Sign |
  | `?` | Cheat sheet |

## 4) Contracts consumed / produced

| Contract | Consumed | Produced | Notes |
|---|---|---|---|
| Encounter | ✔ | status `in_review` to `signed` (through the sign transaction) | Inbox and header |
| TemplateDefinition / Section / Field | ✔ | | Drives rendering. `Field.type` selects the generic widget |
| DraftNote / FieldValue | ✔ | Working copy updated; FieldValue.status set to `clinician_edited` | Evidence highlighting |
| TranscriptSegment | ✔ | | Live, via `transcript.segment` |
| AudioChunk | ✔ (storage_uri → presigned) | | Playback only |
| CodeSuggestion | ✔ | `accepted` set true or false | Accepted items become `final_codes` |
| SignedNote | | ✔ | `content_hash` over canonical JSON (see CR-4) |
| AuditEvent | | ✔ for every read and write (view note, play audio, edit, sign, addendum) | Through the F9 audit client |

Events:
- **Consumed:** `transcript.segment`, `transcript.completed`, `note.drafted`, `note.updated` (from F3 regeneration),
  `codes.suggested`, `export.completed`, `export.failed`.
- **Produced:** `note.updated` (clinician edits), `note.signed`, `export.requested`, and, pending CR-2 and CR-3,
  `note.regenerate_requested` and `note.amended`.

## 5) Data model additions (feature-local)

Every table carries `tenant_id` and Postgres row-level security. PHI columns use KMS envelope encryption through
F9's helper.

- `review_note_state` `{note_id PK, encounter_id, revision int, working_fields jsonb, working_narrative jsonb, locked_by?, locked_at?, updated_at}`
  - The clinician's working copy. The original DraftNote stays immutable for telemetry.
- `review_field_edit` `{edit_id, note_id, field_id|section_id, before jsonb, after jsonb, actor, at, revision, source: "keyboard"|"widget"|"regenerate_accept"}`
- `review_regen_request` `{request_id, note_id, section_id, guidance text, requested_by, requested_at, status, result_revision?}`
- `review_signature` `{note_id, signed_by, signed_at, attestation_text, attestation_version, content_hash, signing_method: "password_reauth"|"webauthn"}`
- `review_addendum` `{addendum_id, note_id, author, text, created_at, content_hash, prev_hash}`
  - Hash-chained to the SignedNote.
- `review_edit_metrics` `{note_id, template_id, template_version, model, prompt_version, field_id, field_type, original_status, final_status, char_edit_distance, normalized_distance, token_edit_distance, accepted_unchanged bool, time_to_sign_ms}`
  - Written at sign time. Exposed through `GET /metrics/edit-distance` and the warehouse export.
- `review_user_prefs` `{clinician_id, layout, hotkey_overrides, confidence_threshold_view}`

## 6) Widget registry spec

**Declaring a widget.** A specialty pack ships `specialties/<pack>/ui/widgets.manifest.json` and an ES module
bundle that is built against `@scribe/review-widgets-sdk` with React as a peer dependency. The manifest looks like this:

```json
{ "pack": "dentistry", "sdk": "^1.0", "bundle": "widgets.js", "integrity": "sha384-…",
  "widgets": [
    { "widget_id": "dental.tooth_chart", "export": "ToothChart",
      "binds": { "field_types": ["tooth", "table"], "template_fields": ["dental_exam.restorations"] },
      "value_schema": "schemas/tooth_chart.v1.json", "tablet_optimized": true },
    { "widget_id": "dental.perio_6pt", "export": "PerioChart", "binds": { "template_fields": ["perio.pocket_depths"] },
      "value_schema": "schemas/perio_6pt.v1.json" } ] }
```

**Resolution order** for each Field:
1. An explicit `Field.ui.widget`, if CR-1 is accepted.
2. A manifest `binds.template_fields` match on `section_id.field_id`.
3. A manifest `binds.field_types` match within the same pack.
4. The generic fallback for `Field.type`.

**Generic fallbacks** by `Field.type`:

| Field.type | Fallback widget |
|---|---|
| text | Autosizing textarea |
| enum | Combobox |
| multi_enum | Chip multiselect |
| number | Numeric input with validation |
| measurement | Number + `units` select |
| date | Date picker |
| body_site | Searchable SNOMED body-site list |
| tooth | Universal/FDI numeric picker |
| code | Code search |
| table | Editable grid |
| bool | Tri-state toggle (yes / no / not addressed) |

**Props contract** (`WidgetProps<V>`, SDK v1):

```ts
interface WidgetProps<V> {
  field: Field;                       // from TemplateDefinition (read-only)
  value: FieldValue & { value: V };   // current working value incl. confidence/evidence/status
  onChange(next: V, meta?: { subPath?: string }): void;   // host sets status=clinician_edited, debounced save
  onEvidenceFocus(evidence: FieldValue["evidence"][number]): void; // host highlights transcript + plays audio
  readOnly: boolean;                  // true after signing / for non-signers
  density: "compact" | "comfortable" | "touch";
  locale: string; specialty: string;
  validation: { errors: { path: string; message: string }[] };
  a11y: { labelId: string; describedById: string };      // widget must wire these
  subValueFlags?: Record<string, { confidence: number; status: FieldValue["status"] }>; // per-tooth/per-lesion flags
}
```

**Widget obligations:**
- The widget is a pure controlled component.
- It must not perform network I/O. Its `value` must validate against `value_schema`.
- It provides a keyboard path equivalent to every pointer action.
- It exports `summarize(value): string`, which is used for the read-only and print views and for the
  edit-distance text form.
- It may export `diff(a, b): number` for a structured edit distance, for example the count of teeth that changed.

**Isolation:**
- Pack bundles load from our own origin with SRI.
- Bundles are rendered inside an error boundary that degrades to the generic widget and logs an error.
- CSP forbids `eval` and third-party origins.
- In CI, every pack widget must pass the SDK contract test kit, which covers controlled behavior, axe checks,
  keyboard operability and schema round-trip.

## 7) Implementation milestones

**M1 — Skeleton & read-only workspace.**
- Tasks:
  - Scaffold `review-api`: authz middleware, RLS session, audit hook.
  - Implement the workspace and inbox endpoints, the OpenAPI spec and the generated client.
  - Build the inbox UI and the read-only NoteWorkspace with generic widgets.
  - Seed fixtures: one DraftNote per specialty.
- Acceptance criteria:
  - The inbox lists encounters by status, scoped to the tenant (an RLS test proves cross-tenant isolation).
  - Each fixture note renders every Field.type.
  - Every GET emits an AuditEvent.

**M2 — Evidence & audio.**
- Tasks:
  - Build the virtualized transcript pane and the click-to-highlight behavior.
  - Implement the media router (offset → chunk mapping, presigned URLs).
  - Build the gapless Opus player and the confidence, inferred and missing flags.
- Acceptance criteria:
  - Clicking a field highlights all of its evidence segments within 100 ms.
  - Audio starts within 300 ms of `start_ms` (±250 ms accuracy).
  - Flags are distinguishable without color (icon plus text).

**M3 — Editing & concurrency.**
- Tasks:
  - Implement the field and narrative PATCH endpoints with `If-Match` revision, and the `review_field_edit` log.
  - Build undo/redo, debounced autosave and `note.updated` emission.
  - Implement the keyboard map.
- Acceptance criteria:
  - An edit sets `status` to `clinician_edited`.
  - Concurrent edits from two tabs produce a 409 and a merge prompt. No silent overwrite occurs.
  - A full review can be done keyboard-only (scripted Playwright run, no mouse).

**M4 — Real-time.**
- Tasks:
  - Build the WS hub (Redis Streams consumer groups, per-encounter fan-out, resume by `last_event_id`).
  - Add progressive rendering while the encounter is in `drafting`.
  - Show a live transcript tail.
- Acceptance criteria:
  - A section appears within 1 s of `note.drafted` / `note.updated`.
  - After a forced disconnect, the client resyncs with no lost or duplicated events.
  - The hub handles 2k concurrent sockets per instance in a load test.

**M5 — Widget registry & specialty references.**
- Tasks:
  - Ship the SDK, manifest loader, resolution order, error boundary and contract test kit.
  - Build reference widgets with F5:
    - Dermatology: body map with lesion inventory.
    - Dentistry: tooth chart and 6-point perio chart.
    - PT: ROM/MMT table and exercise flowsheet.
- Acceptance criteria:
  - A pack can add a widget without any change to F6 code.
  - A broken widget falls back to the generic widget.
  - The perio chart supports entry of 6 sites × 32 teeth by keypad on an iPad in 3 min or less in a usability test.

**M6 — Regenerate section & codes.**
- Tasks:
  - Build the regenerate action (CR-2) with a diff preview: accept or discard the regenerated section.
  - Build the CodeSuggestion panel: evidence links, accept/reject, and bulk-accept above a confidence threshold.
- Acceptance criteria:
  - Regeneration never overwrites `clinician_edited` fields unless the clinician explicitly accepts the change.
  - Code decisions persist and show up as `accepted`.

**M7 — Sign, attest, export, addendum.**
- Tasks:
  - Build sign validation (required fields resolved, codes reviewed).
  - Add re-authentication (WebAuthn or password via the IdP step-up).
  - Assemble the SignedNote: canonical JSON and `content_hash`.
  - Commit atomically: `review_signature`, Encounter `signed`, emit `note.signed` and `export.requested`.
  - Show export status in the UI.
  - Build the addendum flow (CR-3).
- Acceptance criteria:
  - The signed note is immutable. A PATCH returns 423.
  - The hash verifies when recomputed.
  - `export.requested` is emitted exactly once, using the outbox pattern.
  - An addendum is hash-chained and audited.

**M8 — Telemetry, accessibility & hardening.**
- Tasks:
  - Compute edit-distance metrics at sign time and build the metrics endpoint and dashboard tile.
  - Run an axe and screen-reader audit (NVDA, VoiceOver iPadOS).
  - Write performance budgets.
  - Run a pen-test handoff to F9.
- Acceptance criteria:
  - The metrics match a hand-computed fixture set.
  - Zero axe-critical findings, and WCAG 2.2 AA is met on the workspace.
  - Time to interactive is 2.5 s or less on a mid-tier tablet for a 30-minute encounter.

## 8) Testing strategy

- **Unit tests.**
  - API: pytest.
  - UI: Vitest + Testing Library.
  - Areas covered: the edit-distance functions, offset-to-chunk mapping, canonicalization and hash, widget
    resolution order, and revision conflicts.
- **Contract tests.**
  - Pydantic models are imported from the shared `packages/contracts`, so there are no local copies.
  - A schema snapshot test fails if the shared objects drift.
  - The widget SDK contract kit runs in each pack's CI.
- **Integration tests.** docker-compose with Postgres, Redis and MinIO.
  - Replay a recorded event stream (segments → draft → codes) and assert the WebSocket output and the final
    SignedNote.
  - Verify RLS with two tenants.
- **E2E tests.** Playwright, desktop Chrome and WebKit, with an iPad viewport plus touch emulation.
  - Run the golden-path review per specialty, a keyboard-only run, the sign-and-addendum flow, and a
    reconnection chaos test.
- **Accessibility tests.** axe-core in CI, plus a manual screen-reader script per release.
- **Load tests.** k6 for the WS hub and the workspace GET with a 2-hour transcript.
- **Usability tests.** A moderated session with 2 clinicians per specialty before GA, measuring time-to-sign and
  edits per note.

## 9) Risks & open questions

**Risks**
1. **Automation bias / rubber-stamp signing.** Clinicians may sign without reviewing.
   - Mitigation: block signing on unresolved required missing fields, and require an explicit acknowledgment for
     inferred fields.
   - Track time-to-sign outliers, for example a sign within 5 s of opening a long note.
2. **Audio and evidence alignment drift.** ASR timestamps vs. chunk boundaries, or segment re-finalization
   (`is_final` updates), could make evidence point to the wrong place.
   - Mitigation: key on `segment_id`, and re-resolve evidence on `transcript.completed`.
3. **Pack widget quality and security.** Third-party-style bundles run in the PHI context.
   - Mitigation: SRI, CSP, the contract kit and error boundaries.
   - Longer term: sandboxed iframes if packs are ever external.
4. **Concurrency between regeneration and clinician edits.**
   - Mitigation: revisions, plus regeneration that only proposes a diff.
5. **Tablet performance for the perio chart** (192 inputs).
   - Mitigation: virtualized grid and keypad entry mode.

**Open questions**
- Does attestation text vary by jurisdiction or payer? Assumption: it is tenant-configurable and versioned.
- Is co-signature needed, for example for a PT assistant (PTA) and supervising PT, or for dental hygienist
  findings? This would likely require a `cosign` extension in a future contract change.
- Should edit telemetry feed back to F3 as training data? This needs F9 consent and BAA review.
- Is the reading-pane audio allowed on shared clinic devices? A mute or headphone policy may be needed.

## 10) Dependencies

| Feature | What F6 needs from it |
|---|---|
| **F1 capture** | Encounter + ConsentRecord exist and `AudioChunk` objects are stored. A tablet deep link lets the user go from capture to review |
| **F2 ASR** | `transcript.segment` with stable `segment_id` and ms timestamps on the same timeline as the audio chunks |
| **F3 note generation** | `note.drafted` / `note.updated` (section-level for streaming), and handling of `note.regenerate_requested` (CR-2) |
| **F4 template framework** | TemplateDefinition fetch by `template_id`+`version`, and validation rules runnable client-side (JSON Schema) |
| **F5 specialty packs** | Widget bundles and manifests (dermatology, PT and dental reference widgets after M5), plus value schemas |
| **F7 coding assist** | `codes.suggested` with stable IDs (CR-5) and evidence |
| **F8 EHR gateway** | Consumes `export.requested`, emits `export.completed` / `export.failed`, and handles amended notes (CR-3) |
| **F9 security/compliance** | `packages/authz` (OIDC, roles, RLS context), audit client, KMS helper, step-up re-auth for signing, and retention policy for addenda |

## 11) Contract change requests

- **CR-1: optional UI hint on Field.**
  - Change: add optional `ui?: {widget?: string, props?: object}` to `Field`, so templates can pin a pack widget.
  - Fallback if declined: manifest `binds` only.
- **CR-2: regeneration request event.**
  - Add event `note.regenerate_requested {note_id, section_id, guidance?, requested_by, base_revision}`.
  - F3 answers with `note.updated` scoped to that section.
- **CR-3: addenda and amendment event.**
  - Add canonical object `NoteAddendum {addendum_id, note_id, author, text, created_at, content_hash, prev_hash}`.
  - Add event `note.amended`, so F8 can export the amendment (FHIR DocumentReference `relatesTo: appends`).
  - The orchestrator should decide whether Encounter status needs an `amended` value, or whether it stays `exported`.
- **CR-4: canonical form for `SignedNote.content_hash`.** Specify it as SHA-256 over RFC 8785 (JCS) canonical
  JSON of the SignedNote, excluding `content_hash`, so F8 and F9 can verify it.
- **CR-5: stable suggestion ID.** Add `suggestion_id` to `CodeSuggestion`, so accept/reject updates are
  unambiguous when the same code is suggested twice or re-suggested after a regeneration.
- **CR-6: optimistic concurrency on DraftNote.**
  - Add `revision: int` to `DraftNote`, and include it in the `note.updated` payload, so F3 regeneration and F6
    edits can detect conflicts.
  - Alternative: F6 keeps the revision locally in `review_note_state`, but then F3 cannot detect stale bases.
