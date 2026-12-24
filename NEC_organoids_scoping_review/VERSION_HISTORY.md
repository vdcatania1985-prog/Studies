# Version history

**Proposed register — 19 December 2026**

| Date | Component | Version | Status |
|---|---|---|---|
| November 2026 | Manuscript | Audited second draft | Historical |
| November 2026 | Extraction matrix | v4 | Historical |
| 14 Dec 2026 | Manuscript | v6 | Preserved predecessor |
| 14 Dec 2026 | Manuscript | v7 PROVISIONAL | Current writing baseline |
| 10 Nov 2026 | Dataset | v13 | Historical data baseline, preserved unchanged. File identity verified 24 Dec 2026 (P14). |
| By 14 Dec 2026 | CORE41 register | v0.2–v0.5 | Intermediate development |
| 14 Dec 2026 | CORE41 register | v0.6 | Current pre-review baseline |
| 14 Dec 2026 | Reviewer modules | R1/R2 v0.6 | Independent copies; preserve unchanged |
| 16 Dec 2026 | Reviewer guidance | Pilot and full review | Prepared |
| 16 Dec 2026 | Source retrieval materials | December update | Partial retrieval |
| 19 Dec 2026 | Project documentation | Proposed update | Awaiting author approval |

## Version control rules

- Preserve all historical baselines.
- Do not overwrite extracted evidence before adjudication.
- Distinguish source availability from scientific validation.
- Record each correction with the previous value, proposed value, reason and source.
- Keep reviewer decisions separate until independent submissions are received.
- Store restricted working materials outside the repository.
- Do not designate a version as final without explicit approval.

## Dataset v13 verification (P14)

- File Library record (10 Nov 2026) — `NEC_Dataset_Centrale_v13_Buonpane_Audit_CORE.xlsx` (464,610 bytes).
- SHA-256 — `20e55cd34a01d58cff1e3580360cb243c7b91b174b13a4e581c5a046cf45c022`
- Historical evidence (14 Dec 2026) — `NEC_CORE41_matrice_molecolare_v0_1.xlsx` and `NEC_CORE41_matrice_molecolare_v0_2.xlsx` both record this filename and digest in `LEGGIMI!B10:B11`. `build_nec.py` (lines 6 and 24) documents the binary SHA-256 calculation.
- Direct check (24 Dec 2026) — `sha256sum` and Python `hashlib.sha256` on the standalone file retrieved from File Library both matched the historical digest.

No new scientific analysis was performed for this documentation update.
