# Sovereign Document AI — Errors & Fixes Log

**Pipeline version:** `2026.12.v2` | **Schema version:** `1.1.0` | **Run mode:** `smoke_test` | **Runtime:** Google Colab (CPU)  
**BASE_DIR:** `/content/sovereign_doc_pipeline` | **Date:** 2025-12-22

## Errors, Warnings & Positive Checks

### E-001 — HF_TOKEN Not Configured
- **Cell:** 0.2 / 0.2b
- **Symptom:** `HF_TOKEN configured: False`.
- **Root cause:** Token was not added to Colab Secrets, or "Notebook access" was disabled.
- **Fix:** Created a Read token named `HF_TOKEN` on Hugging Face, added it to Colab Secrets with "Notebook access" enabled, and re-ran cell 0.2.
- **Verification / Status:** **Resolved** — `HF_TOKEN configured: True`, `env set: True`, authenticated via `whoami()`.

### E-002 — Schema Smoke Test Validation
- **Cell:** 1.2
- **Symptom:** None (validation check).
- **Result:** Passed — `Valid Tier A example passed` and all 4 strict validator rejections triggered (`abstain=True` with value, `abstain=True` with `confidence=1.0`, `text_span` with fabricated `bbox`, `text_span` missing `span_id`).
- **Status:** **Resolved** (expected behavior confirmed).

### E-003 — SROIE HF Dataset Unavailable
- **Cell:** 2.3
- **Symptom:** `darentang/sroie` failed with `RuntimeError: Dataset scripts are no longer supported, but found sroie.py`; `r3gm/SROIE` failed with `RepositoryNotFoundError: 404`.
- **Root cause:** Canonical SROIE uses a legacy `sroie.py` loader script unsupported by `datasets 4.x`, and `r3gm/SROIE` does not exist on the Hub.
- **Impact:** Fell back to synthetic data (12 synthetic, 0 real).
- **Planned fix (per `.txt` log):** Pin `datasets>=2.18,<4.0` in cell 0.1 and keep `hf_candidates = ["darentang/sroie"]` in cell 2.1.
- **Notebook check:** Not present in the attached `.ipynb` — cell 0.1 still has `"datasets>=2.18"`, cell 2.1 still lists `["darentang/sroie", "r3gm/SROIE", "nielsr/sroie", "GokulPravin/SROIE", "kiyer16/sroie"]`, and cell 2.3 has no saved outputs.
- **Status:** **Open — fix not yet applied in attached notebook**.

### E-004 — CUAD HF Dataset Unavailable
- **Cell:** 2.3
- **Symptom:** `theatticusproject/cuad-qa` failed with `RuntimeError: Dataset scripts are no longer supported, but found cuad-qa.py`.
- **Root cause:** Canonical CUAD uses a legacy `cuad-qa.py` loader script incompatible with `datasets 4.x`; `theatticusproject/cuad` contains raw JSON/CSV/PDF files rather than a Hugging Face datasets-formatted repository.
- **Impact:** Fell back to synthetic data (10 synthetic, 0 real).
- **Planned fix (per `.txt` log):** Pin `datasets>=2.18,<4.0` in cell 0.1 and keep `hf_candidates = ["theatticusproject/cuad-qa"]` in cell 2.1.
- **Notebook check:** Not present in the attached `.ipynb` — cell 0.1 still has `"datasets>=2.18"`, cell 2.1 still lists `["theatticusproject/cuad-qa", "kiddothe2b/cuad", "saransh-thakur/cuad", "dvgodoy/cuad"]`, and cell 2.3 has no saved outputs.
- **Status:** **Open — fix not yet applied in attached notebook**.

### E-005 — Kleister NDA Rows Quarantined
- **Cell:** 2.3
- **Symptom:** 14 × `[kleister_nda] <doc_id>: Evidence lost or exceeded max_doc_chars window`.
- **Root cause:** `party` and `effective_date` evidence snippets span more than `max_doc_chars = 24000` characters; `window_text_around_evidence` returns empty text to trigger quarantine instead of silently truncating.
- **Impact:** 14 / 114 (~12.3%) rows quarantined, within `max_ingest_failure_rate = 0.25`.
- **Status:** **Expected behavior** — no fix needed.

### E-006 — DocILE Synthetic Fallback
- **Cell:** 2.3
- **Symptom:** Produced 12 synthetic records and 0 real records (`local_docile_dir = None` in cell 0.3).
- **Root cause:** DocILE has no auto-downloader; it requires a research token from `https://docile.rossum.ai/` and manual download via `download_dataset.sh`.
- **Impact:** DocILE Tier A mapper not validated on real annotations during `smoke_test`.
- **Status:** **Known limitation** — production TODO (obtain token, download locally, set `CFG.local_docile_dir`).

### DocVQA — Positive Gated Ingestion
- **Cell:** 2.3
- **Result:** `lmms-lab/DocVQA` (gated, `eval_only` tier) ingested 100 / 100 real records with 0 synthetic and 0 failures after `HF_TOKEN` authentication.
- **Routing:** Strictly isolated to `eval_only/` (never added to training splits); `save_docvqa_images = False` avoids saving images when OCR text is present.
- **Status:** **Passed (real data)**; confirm license permits current use before production.

## Dataset Status (`smoke_test`)

| Dataset | Tier | Attempted | Ingested | Real | Synthetic | Failed / Quarantined | Status |
|---|---|---:|---:|---:|---:|---:|---|
| `funsd` | `tier_a_canonical` | 100 | 100 | 100 | 0 | 0 | Real |
| `cord` | `tier_a_canonical` | 100 | 100 | 100 | 0 | 0 | Real |
| `sroie` | `tier_a_canonical` | 0 | 12 | 0 | 12 | 0 | Synthetic fallback (open, E-003 fix not yet in notebook) |
| `docile` | `tier_a_canonical` | 0 | 12 | 0 | 12 | 0 | Synthetic fallback (manual download required, E-006) |
| `kleister_nda` | `tier_a_canonical` | 114 | 100 | 100 | 0 | 14 | Real (14 expected quarantines, E-005) |
| `cuad` | `tier_b_task_specific` | 0 | 10 | 0 | 10 | 0 | Synthetic fallback (open, E-004 fix not yet in notebook) |
| `contractnli` | `tier_b_task_specific` | 100 | 100 | 100 | 0 | 0 | Real |
| `docvqa` | `eval_only` | 100 | 100 | 100 | 0 | 0 | Real (eval-only) |

**Totals:** 14 quarantine events (all `kleister_nda`) | **Synthetic-fallback datasets:** `sroie`, `docile`, `cuad` (excluded from training when `exclude_synthetic_from_training = True`).
