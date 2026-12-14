# specialties/

Clinical content as data. One pack per dir; entry point `<pack>/pack.yaml` (format: `docs/plan/features/F4-template-framework.md` §6).

- No code and no PHI. Golden cases are synthetic.
- Ranges, required fields, vocab, normalization and prompts live here, never in backend code.
- CPT/CDT: code numbers + our own short labels only. Never official descriptors (licensed).
- Any content change: bump the pack version and set `SME_SIGNOFF.yaml` status to `pending`.
- Validate: `make pack-check PACK=<pack>`
