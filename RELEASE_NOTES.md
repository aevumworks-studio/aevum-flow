# ÆVUM FLOW — Founders Beta v0.1.0 — Release notes

Pre-release. Free evaluation, no card, no automatic charges, no account
required for local work.

## Available today

- 11 local tools: CSV/Excel cleaning, Excel→CSV, PDF inspect/merge/
  split/extract/rotate, file duplicates/inventory/rename preview.
- FLOW INSIGHT preview with concrete changes; single-use consent bound
  to the previewed changes; originals never modified.
- FLOW BATCH (persistent queue, per-file progress, safe cancellation,
  resume without duplicating outputs).
- FLOW VISION local OCR ES/EN (Tesseract, offline) with confidence and
  doubtful-word warnings; automatic skew correction for PNG images and
  scanned-PDF renders; retry with a clear warning when quality is low.
- FLOW COMPARE, FLOW STUDIO, FLOW ONECLICK invoice demo, FLOW IMPACT.
- FLOW GUARDIAN preventive validation, FLOW LEDGER invoice records with
  per-field evidence and human review, FLOW RECONCILE explained matching
  (never auto-merged).
- Adaptive recipes (reuse a process when columns are renamed, with your
  confirmation), smart duplicates (exact/similar/versions, read-only,
  never deletes), FLOW FINDER local content search in a folder you
  authorize (derived, deletable index).
- Bilingual ES/EN interface, light/dark modes, keyboard accessible.
- Native Reader (DUAL CORE) for PDFs plus Privacy Center deletion of
  local history/recents/preferences (originals/results preserved).
- Bundled engine: no Python, Ollama or development tools required.

## Experimental

- FLOW AUTOPILOT: off by default, revocable folder authorization,
  Review Inbox; no background daemon.
- OCR and OneClick amount extraction. Extracted amounts are **never**
  confirmed automatically: review them. Ambiguous separators
  (e.g. `1.234` / `1,234`) are flagged as doubtful.

## Not in this version (future)

- Active FLOW WATCH folder monitoring, accounts, subscriptions,
  licenses, payments, cloud sync, remote AI, teams.

## Known limitations

- OCR: very tilted (>15°), blurry or low-contrast photos may fail or
  produce doubtful words; the app warns instead of inventing text.
  Skew correction currently applies to PNG images and PDF renders,
  not JPEG photos.
- Scanned-PDF OCR needs rendered pages or embedded images; corrupt or
  encrypted PDFs are rejected with a clear error.
- Excel charts/images may be lost when editing with openpyxl; the app
  warns. Formulas are preserved but not recalculated.
- Rename tool produces a preview report only; it does not rename files.
- Windows and macOS builds are **not validated yet** in this beta.

## Validation evidence (synthetic, honest scope)

- Automated regression: see release gate in the project documentation.
- Reality Lab (15 synthetic hard cases): mean word F1 1.000 and money
  fields 51/51 after skew correction. Synthetic documents are cleaner
  than real-world photos; this does not prove real-world accuracy.
- Human and commercial validation: pending — that is the purpose of
  this Founders Beta.

## Launch status (2026-12-14)

- Ubuntu/Debian x86_64 only in this Founders Beta. Windows and macOS
  are not validated and no installers are offered for them yet.
- Human validation by the product owner and independent users is the
  purpose of this beta; it is not yet demonstrated.
- Legal documents (LICENSE/TERMS) are drafts pending review with the
  adult representative / qualified counsel before commercial use.
- Installers are unsigned; verify SHA256SUMS.txt before installing.
  A hash next to a download verifies integrity, not publisher identity.
