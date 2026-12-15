# ÆVUM FLOW — Founders Beta v0.1.0

**Private. Powerful. Yours. / Privado. Potente. Tuyo.**

ÆVUM FLOW processes your documents and data **on your own computer**: no
uploads, no account required for local work, and nothing runs without a
preview showing the concrete changes and your explicit confirmation.

ÆVUM FLOW procesa tus documentos y datos **en tu propio equipo**: sin
subidas, sin cuenta obligatoria para trabajar en local y sin ejecutar nada
sin una vista previa con los cambios concretos y tu confirmación explícita.

## What it does today / Qué hace hoy

- Clean and normalize Excel/CSV tables (duplicates, spaces, headers,
  safe type conversion) with before → after preview.
- PDF tools: inspect, merge, split, extract and rotate pages.
- Local OCR in Spanish and English for scanned PDFs and images
  (experimental; always verify extracted amounts).
- File inventory and real duplicate detection by hash (read-only).
- FLOW BATCH: process many files with a persistent queue; one failure
  does not stop the batch.
- FLOW COMPARE: understandable differences between CSV, Excel, text
  and text-based PDF documents.
- FLOW STUDIO: build reusable automations visually, no code.
- FLOW ONECLICK: invoice demo flow — inspect, extract, validate totals,
  organize and export.
- FLOW IMPACT: local statistics separating measured time from estimates.
- History and recovery for interrupted jobs. Originals are never modified.
- Native Reader (DUAL CORE): lightweight PDF reader without WebView —
  continuous scroll, search, bookmarks, thumbnails on demand, tabs,
  annotate/highlight/visual-sign into a new copy, print via CUPS, and a
  Workspace button that hands the document/page over and closes the Reader
  once the Workspace confirms it is ready. On the reference OptiPlex
  (Linux, synthetic PDFs, external PSS): ~17.8 MB for 50/500-page docs.
  Your mileage varies; no claim is made versus other platforms.
- Privacy Center (Settings / Reader "Privacidad"): delete local job
  history, recent documents and preferences. Originals and results are
  never deleted by this action.

## Founders Beta conditions / Condiciones de la beta

- Free evaluation: Free and Plus capabilities unlocked, **no card, no
  automatic charges, no account** for local operations.
- This is a beta: bugs are expected and feedback is the point.
- Experimental: OCR, OneClick. Future (not in this version): active
  folder watching (FLOW WATCH), accounts, licenses, payments, cloud sync.
- Known limitations: see `RELEASE_NOTES.md`. Very tilted or blurry
  photos may fail OCR; extracted amounts always require human review.
- Reference prices for the future: Free $0, Plus $10/month, Pro $25/month,
  Ultimate $50/month. Nothing is charged in this beta.

## Platforms / Plataformas

| Platform | Status |
|---|---|
| Ubuntu / Debian x86_64 (.deb, AppImage) | Tested (see release notes) |
| Windows 10/11 x86_64 | Not yet validated — do not assume support |
| macOS Apple Silicon / Intel | Not yet validated — do not assume support |

Windows 10 general support has ended; Windows 11 is recommended for
security. Windows 7/8 are not supported.

## Install / Instalación

See `INSTALL.md`. Verify downloads against `SHA256SUMS.txt`.

## Privacy / Privacidad

Local-first: documents stay on your device. No mandatory telemetry.
See `PRIVACY.md`.

## Feedback

Bugs → GitHub Issues. Ideas → GitHub Discussions. Never include personal
documents or confidential data in public reports. Security issues: see
`SECURITY.md` (private reporting).

## License

ÆVUM FLOW is proprietary software; a free beta download is not an
open-source license. See `LICENSE`. Third-party components and their
licenses: `THIRD_PARTY_LICENSES.txt`.

![ÆVUM FLOW Founders Beta — Home (ES, dark)](screenshots/home-es-dark.png)
