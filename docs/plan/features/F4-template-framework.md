# F4 — Specialty Template Framework (schema DSL, registry, rendering)

Status: plan · Owner: F4 · Binding contracts: `docs/plan/00-shared-contracts.md`

## 1. Goal & user stories

Provide the specialty-agnostic machinery that turns declarative template files into validated
`TemplateDefinition` objects, serves them (versioned, per tenant) to the pipeline and UI, validates and
renders `DraftNote`s against them, and loads specialty packs as plugins. Core services never contain
dermatology/PT/dental logic; they only interpret templates and pack manifests.

User stories
- **Pack author (F5):** I write templates in YAML, run `scribe-tpl lint/preview`, and get precise errors
  (file:line) before publishing a pack.
- **Note-gen (F3):** Given an `Encounter.template_id`, I fetch the resolved template plus a JSON Schema and
  prompt fragments, so the LLM returns structured output that already conforms.
- **Review UI (F6):** I get a template with widget ids and validation results per field so I can render forms
  (body map, tooth chart, ROM table) and block signing on errors.
- **Clinic admin:** I hide/rename a section, change defaults, or add a clinic-specific field without forking
  the vendor template, and still receive upstream template updates.
- **Platform ops:** I publish, deprecate, and roll back template versions; existing drafts keep pointing at the
  version they were generated with, and can be migrated on demand.
- **EHR gateway (F8) / Coding (F7):** I read a pack's export and code mappings by template field, not by
  hard-coded specialty logic.

## 2. Scope / non-goals

In scope: YAML DSL + compiler, field-type library, validation rules engine, JSON Schema generator, template
registry service (CRUD, semver, lifecycle, tenant overlays), specialty pack manifest + loader, note renderer
(text/HTML/PDF), DraftNote version migration, `scribe-tpl` CLI.

Non-goals: specialty content (templates, vocab, prompts — F5); prompting/LLM calls (F3); review UI
widgets themselves (F6 implements widget ids F4 declares); coding logic (F7); vendor export transforms
(F8 executes mappings F4 only stores/validates); WYSIWYG template editor (later); PHI storage (templates
contain no PHI).

## 3. Architecture & components

```
packages/template-dsl/        # pure library, no I/O to services
  dsl/        yaml_loader.py (line-aware), compiler.py (YAML -> TemplateDefinition), includes/fragments
  types/      field-type registry: text, enum, multi_enum, number, measurement, date, body_site, tooth,
              code, table, bool  (each: value schema, normalizer, renderer, default widget id)
  rules/      expression language (CEL-subset), rule evaluator -> ValidationReport
  schema/     jsonschema_gen.py (TemplateDefinition -> JSON Schema 2020-12 for DraftNote.fields)
  overlay/    tenant overlay merge (JSON-Merge-Patch-like ops keyed by section_id/field_id)
  migrate/    migration DSL + executor (DraftNote vN -> vM)
  render/     note renderer: Jinja2 (sandboxed) -> text/HTML; HTML -> PDF (WeasyPrint)
  packs/      manifest model, loader, integrity check, entry-point discovery
packages/template-dsl-ts/     # generated TS types + validator (ajv) for F6 client-side validation
services/template-registry/   # FastAPI: storage, lifecycle, overlays, resolution, caching, render API
tools/scribe-tpl/             # CLI wrapping packages/template-dsl
```

Resolution flow: `GET /templates/{template_id}/resolved?tenant_id&version` → base version (pinned or
latest published compatible) → apply tenant overlay chain (org → clinic) → compile check → cache by
`(template_id, version, overlay_hash)` in Redis → returns `TemplateDefinition` + `resolved_hash`.

## 4. Contracts consumed / produced

Consumed: `TemplateDefinition`, `Section`, `Field` (binding shape; F4 is the producer/authority of their
*values*, not their shape), `DraftNote`, `FieldValue`, `Encounter.template_id` / `Encounter.specialty`,
`AuditEvent`, `CodeSuggestion.system` enum (for code-field validation).

Produced:
- `TemplateDefinition` instances (only F4 emits them; others never construct templates).
- Derived artifacts: `TemplateJsonSchema` (JSON Schema for `DraftNote.fields` + `narrative_sections`),
  `ValidationReport`, rendered note (text/HTML/PDF bytes), migrated `DraftNote` (new `template_version`).
- Events: emits `note.updated` when a DraftNote is migrated to a new template version (existing event, no new
  payload fields). Emits `AuditEvent` for every template publish/deprecate/overlay change and render of a note.
- Feature-local events (not in shared list, internal to registry consumers; see §10): `template.published`,
  `template.deprecated` — used for cache invalidation only.

Field extensions: everything beyond the binding `Field` keys lives under `Field.validation` (rules) and the
`x-` keys described in §10 (pending orchestrator decision). Until approved, F4 keeps them in a sidecar
`TemplateUiSpec` keyed by `field_id`, served alongside the template.

## 5. Data model additions (feature-local, all in registry service; RLS on `tenant_id`, NULL = global)

- `template_version` `{template_id, version, tenant_id NULL, specialty, pack_id, pack_version, status:
  draft|published|deprecated|retired, definition_json, ui_spec_json, json_schema, source_yaml_sha256,
  published_at, published_by, deprecated_reason}` — PK `(template_id, version)`; immutable once published.
- `template_overlay` `{overlay_id, tenant_id, scope: org|clinic, scope_ref, template_id, base_version_range
  (semver range), ops_json, version int, created_by, created_at}`.
- `template_migration` `{template_id, from_version, to_version, ops_json, lossy bool}`.
- `specialty_pack` `{pack_id, version, manifest_json, sha256, signature, status, installed_at}` and
  `tenant_pack` `{tenant_id, pack_id, version_range, enabled}`.
- `TemplateUiSpec` (served object) `{template_id, version, fields: {field_id: {label, widget, help,
  visible_if, default, columns?}}, layout?}`.
- `ValidationReport` `{note_id, template_id, template_version, ok, issues: [{field_id|section_id, rule_id,
  severity: error|warning|info, message, blocks_signing}]}`.

## 6. Specialty Pack Manifest (spec other features rely on)

A pack is a directory `specialties/<pack_id>/` (or a wheel exposing entry point
`scribe.specialty_packs`) with `pack.yaml` at its root:

```yaml
manifest_version: 1                 # manifest format version, owned by F4
pack_id: dermatology                # [a-z0-9_]+, unique
version: 1.4.0                      # semver of the pack
specialty: dermatology              # value used in Encounter.specialty
display_name: Dermatology
requires: { framework: ">=1.0,<2", packs: [] }  # framework = packages/template-dsl version
templates:                          # each file compiles to one TemplateDefinition
  - id: derm_skin_check             # == template_id
    file: templates/skin_check.yaml
    visit_types: [new_patient, follow_up, full_body_exam]
    default: true                   # default template for this specialty when visit_type matches
migrations: [migrations/skin_check_1_to_2.yaml]
fragments: [templates/_fragments/*.yaml]        # reusable sections/fields (include:)
vocab:                              # consumed by F2 (ASR boosting) and F3 (normalization)
  - id: derm_lesion_morphology
    file: vocab/morphology.csv      # columns: term, synonyms (|-sep), code_system?, code?, weight?
    use: [asr_boost, normalization, enum_source]
body_site_map: anatomy/body_sites.yaml          # optional; body_site ids + labels + SNOMED codes
tooth_numbering: universal                      # optional: universal|fdi|palmer (dentistry)
prompts:                            # consumed by F3; opaque text with {{ }} placeholders F3 defines
  - id: derm_system
    file: prompts/system.md
    applies_to: ["*"]               # template ids or "*"
    role: system|section_guidance|few_shot
    version: 3                      # becomes part of DraftNote.generated_by.prompt_version
ui_widgets:                         # consumed by F6; F4 validates ids exist in F6 widget registry list
  - field_type: body_site
    widget: body_map.v1
  - template: pt_eval
    field: rom_table
    widget: rom_grid.v1
code_mappings:                      # consumed by F7
  - file: codes/derm_cpt_rules.yaml # rules: field predicate -> {system, code, rationale_template}
    systems: [CPT, ICD-10-CM]
export_mappings:                    # consumed by F8; keyed by ExportJob.target
  - target: fhir
    file: export/fhir.yaml          # template field paths -> FHIR resource paths
  - target: modmed_ema
    file: export/modmed.yaml
renderers:                          # optional overrides of default note layout
  - template: derm_skin_check
    format: html|text
    file: render/skin_check.html.j2
assets: [assets/body_map.svg]
signature: pack.sig                 # detached Ed25519 signature over sorted file sha256 list
```

Rules: every referenced file must exist and be inside the pack directory; ids are unique within the pack and
globally namespaced as `<pack_id>/<id>` when referenced cross-pack; `template_id`s must be globally unique
(convention `<pack_id>_<name>`). Loader returns a `LoadedPack` `{manifest, templates: [TemplateDefinition],
ui_specs, json_schemas, vocab, prompts, code_mappings, export_mappings, renderers, sha256}`. Accessors other
features use: `get_vocab(specialty)`, `get_prompts(template_id)`, `get_code_mappings(template_id)`,
`get_export_mapping(template_id, target)`, `get_ui_spec(template_id, version)`. The content of prompt,
code-mapping and export-mapping files is owned by their consuming features (F3/F7/F8), which publish their
own JSON Schema; F4 validates files against those schemas at load time if registered.

## 7. Template DSL (authoring format, summary)

```yaml
template_id: pt_eval
version: 2.1.0
title: PT Initial Evaluation
include: [_fragments/subjective.yaml]
sections:
  - section_id: objective
    title: Objective
    fields:
      - field_id: rom_table
        type: table
        label: Range of motion
        columns:
          - {id: joint, type: body_site}
          - {id: motion, type: enum, options: [flexion, extension, abduction]}
          - {id: active_deg, type: measurement, units: [deg], range: [0, 180]}
        extraction_hint: "Each joint/motion pair measured with a goniometer."
      - field_id: pain_nrs
        type: number
        range: [0, 10]
        required: true
rules:
  - id: pain_location_if_pain
    when: "fields.pain_nrs > 0"
    require: [pain_location]
    severity: error
output_mappings: { fhir: { ref: export/fhir.yaml } }
```
Compiler output: binding `TemplateDefinition` (labels/widgets/columns/visible_if → `TemplateUiSpec` until §10
is resolved; `range`, `pattern`, `rules` → `Field.validation`). Field-type value shapes:
`measurement {value, unit}`; `body_site {site_id, laterality?, label}`; `tooth {system, number, surfaces?[]}`;
`code {system, code, display}`; `table [ {col_id: value} ]`; `date` ISO-8601.

## 8. Implementation milestones

**M1 — Core models & field types (wk 1–2)**
- Pydantic models mirroring binding `TemplateDefinition/Section/Field`; `TemplateUiSpec`, `ValidationReport`.
- Field-type registry with value schema + normalizer for all 11 types.
- AC: round-trip (model → JSON → model) for all types; unknown field type rejected; 100% type coverage tests.

**M2 — YAML DSL compiler + lint (wk 2–3)**
- Line-aware YAML loader, includes/fragments, id uniqueness, enum/vocab references, error with file:line.
- AC: 20+ negative fixtures produce stable, located error messages; compile is deterministic (same hash).

**M3 — JSON Schema generation + validation rules engine (wk 3–4)**
- Generate JSON Schema 2020-12 for `DraftNote.fields` (each field wrapped as `FieldValue`) and an
  LLM-oriented variant (value + evidence only, no `status` defaults) sized for Claude tool/structured output.
- Rules: required, range, pattern, enum membership, cross-field (`when/require/forbid/assert`) via sandboxed
  CEL-subset; severities and `blocks_signing`.
- AC: every generated schema validates against metaschema; property tests: values generated from schema pass
  validation; rules evaluator < 5 ms for 200-field note.

**M4 — Specialty pack manifest + loader (wk 4–5)**
- Manifest model (§6), path sandboxing, signature/hash verification, entry-point discovery, `LoadedPack`.
- AC: sample "toy" pack (non-clinical) loads; tampered file fails signature; missing file / duplicate id /
  incompatible `requires.framework` rejected with clear errors.

**M5 — Template registry service (wk 5–7)**
- FastAPI: `POST /templates` (draft), `POST /templates/{id}/{ver}/publish|deprecate|retire`,
  `GET /templates?specialty&visit_type`, `GET /templates/{id}/resolved`, `GET .../json-schema`,
  `GET .../ui-spec`, pack install/enable per tenant. Semver policy enforced: removing/retyping a field or
  making it required = major; adding optional field = minor; text/hint changes = patch (auto-diff check).
- Overlays: ops `hide_field`, `relabel`, `set_default`, `add_field` (namespaced `x_<tenant>_*`),
  `add_rule`, `reorder`, `set_required` (only tightening). Overlay validated against every base version in range.
- Redis cache + invalidation on publish/overlay change; AuditEvent for every mutation; RLS.
- AC: published versions immutable (409 on edit); overlay survives upstream minor bump; resolution p95 < 20 ms
  cached; tenant A cannot read tenant B overlays (RLS test).

**M6 — Note rendering (wk 7–8)**
- Default renderer per field type; section ordering; narrative sections; pack `renderers` overrides in
  sandboxed Jinja2; text, HTML (accessible, print CSS), PDF via WeasyPrint; optional evidence footnotes;
  SignedNote attestation block.
- AC: golden-file snapshots for text/HTML; PDF renders < 1 s for typical note; templates cannot access
  filesystem/network (sandbox escape tests).

**M7 — DraftNote migration (wk 8–9)**
- Migration ops: `rename_field`, `move_field`, `split/merge` (with expression), `convert_type`, `map_enum`,
  `drop_field` (lossy), `default`. Auto-generate trivial migrations from diff for minor versions; chaining
  across versions. Migrated values keep evidence; transformed values get status `inferred` unless identity.
- Registry API `POST /notes/migrate` (stateless: takes DraftNote, returns migrated DraftNote + report);
  caller (F6/F3) persists and emits `note.updated`. Signed notes are never migrated.
- AC: chain 1.0→1.1→2.0 works; lossy migrations require explicit flag; evidence preserved.

**M8 — `scribe-tpl` CLI + TS package (wk 9–10)**
- `scribe-tpl lint|compile|schema|preview --sample note.json --format html|pdf|text|diff old new|semver-check|
  pack verify|pack sign|migrate --dry-run`. Preview starts a local hot-reload HTML server.
- `packages/template-dsl-ts`: generated TS types + ajv validator + rule evaluator parity for F6.
- AC: CI job for F5 packs runs `scribe-tpl pack verify`; TS and Python rule evaluators agree on shared
  conformance suite.

## 9. Testing strategy

- Unit: per field type, compiler errors, rules, overlay ops, migration ops.
- Property-based (Hypothesis): schema → random valid notes → validate/render/migrate never crash.
- Conformance suite (`packages/template-dsl/conformance/*.json`): shared fixtures run by Python and TS.
- Golden files for rendering; JSON Schema snapshot tests per published template (detect accidental breaks).
- LLM compatibility test: generated schemas accepted by Claude structured-output/tool input limits (depth,
  size, supported keywords) — checked in CI against a keyword allowlist; one nightly live call with F3.
- Integration: registry + Postgres RLS + Redis cache invalidation; pack install end-to-end with toy pack.
- Security: Jinja2/CEL sandbox escapes, path traversal in manifests, oversized YAML (billion laughs).

## 10. Risks & open questions

Risks
1. **Binding `Field` shape lacks UI/structure keys** (label, columns for `table`, visible_if, widget) — the
   sidecar `TemplateUiSpec` works but splits truth across two objects; see CCR-1.
2. **Overlay drift**: tenant overlays break when upstream publishes a major version; mitigation: overlays pinned
   to semver ranges, registry blocks auto-upgrade and flags tenants needing re-validation.
3. **LLM schema limits**: large templates (dental full charting, 32 teeth × surfaces) may exceed practical
   structured-output size/complexity; mitigation: per-section schema slicing that F3 can call section by section.
4. Migration correctness for in-flight drafts (lossy conversions silently dropping clinical data).
5. Expression-language sandboxing and evaluator parity between Python and TS.

Open questions
- Should clinic-added fields (`x_<tenant>_*`) be exportable via F8 mappings, or render-only?
- Is template `version` pinned at `Encounter` creation or at draft time? (Proposal: at draft time, recorded
  in `DraftNote.template_version`; `Encounter.template_id` stays version-less.)
- Pack signing key management/ownership (F9?).
- Who maintains the F6 widget-id registry that manifest `ui_widgets` are validated against?

## 11. Dependencies on other features

- **F3** consumes resolved templates, JSON Schema (full + per-section) and prompt fragments; F4 needs F3's
  prompt-fragment placeholder spec and `prompt_version` semantics.
- **F5** authors all specialty content in the manifest format here; blocked on M2+M4 (toy pack unblocks early).
- **F6** consumes `TemplateUiSpec`, `ValidationReport`, TS validator, migrate API, HTML render preview;
  provides the widget-id list.
- **F7** consumes `code_mappings` via loader; provides its mapping-file JSON Schema.
- **F8** consumes `export_mappings` and PDF renderer (`ExportJob.target = "pdf"`); provides mapping schema.
- **F9** audit sink for `AuditEvent`, KMS/signing keys for pack signatures, RLS conventions.
- **F2** consumes `vocab` with `use: asr_boost`. **F1** reads template list for visit_type selection only.

## 12. Contract change requests

- **CCR-1 (Field):** add optional `label: string`, `help?: string`, `widget?: string`, `columns?: [Field]`
  (required for `type: "table"`), `visible_if?: string` (rule expression), `default?: any`. Without it,
  F4 ships these in sidecar `TemplateUiSpec` (backward compatible either way).
- **CCR-2 (TemplateDefinition):** add optional `rules: [Rule]` (cross-field validation) and `status:
  "draft"|"published"|"deprecated"` and `pack: {pack_id, version}`. Fallback: rules folded into
  `Field.validation`, status/pack kept registry-side.
- **CCR-3 (Events):** add `template.published` and `template.deprecated` `{template_id, version, tenant_id?,
  pack_id}` to the shared event list (cache invalidation in F3/F6). Fallback: registry-internal pub/sub.
