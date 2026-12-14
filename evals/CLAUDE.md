# evals/

Offline quality checks on synthetic data only.

- `wer/`: speech accuracy (jiwer). `notes/`: field precision/recall + unsupported-value count. `judge/`: open LLM, a
  different model from the note writer; rubric in `judge/rubric.md`.
- Run: `make eval`. Thresholds: `thresholds.yaml`. Changing one needs orchestrator approval logged in `docs/plan/STATE.md`.
- Output: `reports/<date>.md`, summary table only.
