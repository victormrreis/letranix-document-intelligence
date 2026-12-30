<p align="center"><img src="docs/assets/banner.svg" alt="LETRANIX — Document Intelligence Platform" width="100%"></p>

[Português](docs/README_PT.md) · [Five-minute demo](docs/DEMO.md) · [Run locally](#installation) · [Test results](#tests)

**Where did this value come from?** Select a field in LETRANIX and the viewer takes you to the page and highlights the text behind it. You can check an invoice total, correct a misread order number or flag a discrepancy before approving the record.

LETRANIX runs OCR and field extraction locally. **Approving a record and sending it are separate decisions.** The demo lets you try both on one machine.

> This is a source-available portfolio project. The sample documents, names and amounts are synthetic. No open-source license is granted. See [rights and distribution](docs/THIRD_PARTY.md).

![An inspection report with the selected field highlighted on the scanned page](docs/assets/04-ocr-review.png)

## What changes after review?

Suppose a supplier labels its order number `Job reference`. When a reviewer fills in the missing number and approves the document, LETRANIX can learn the new label from the surrounding text. A rule needs support from two distinct documents by default. The system disables it if contradictions outnumber confirmations.

The [learning benchmark](docs/evaluation/learning.json) compares the same **338 fields in 60 held-out synthetic text documents** before and after learning from approved examples.

| Test result | Templates only | After learning |
| --- | ---: | ---: |
| Exact matches after normalisation | 54.4% | **95.3%** |
| Values supplied for fields that should be empty | 0 | 0 |

The benchmark uses 60 separate training documents and 30 validation documents to choose the activation threshold. It measures extraction from text. [OCR quality on scanned pages](docs/evaluation/ocr-preprocessing.json) is a separate experiment.

## Key features

| Workflow | What you can do |
| --- | --- |
| Document hub | Drop files into the app or an inbox folder. Search names, OCR text and field values with SQLite FTS5, filter by status or issue, process batches and export CSV or JSON. SHA-256 checks catch duplicate files. |
| OCR pipeline | Read embedded PDF text or process scanned pages, PNG, JPEG, multi-page TIFF and WebP images. Import UTF-8 text directly. The background queue supports progress tracking, cancellation and crash recovery. |
| Structured extraction | Define text, identifier, date, number, money and enum fields. Templates handle label variants, values below labels and line-item tables. Validation flags conflicting candidates and unexpected formats. |
| Assisted review | Inspect source lines and recognition scores, compare candidates, edit tables and save drafts. Each decision records which values the reviewer confirmed, corrected or entered. |
| Learning from review | Inspect rules for new labels, recurring corrections and character substitutions. A Naive Bayes classifier learns document types from approvals. |
| Integrations | Deliver `letranix.record/v1` records to a local ledger or a bundled demo HTTP API. A persistent outbox retries transient failures with exponential backoff. Idempotency keys let the destination recognise repeated requests. |
| Audit & settings | Filter the audit trail, adjust processing settings, back up a workspace and restore it. Versioned migrations handle database upgrades. |
| Desktop | Run the same interface in a Tauri 2 shell. The webview has no IPC, filesystem or shell permissions. |

## Gallery

| Overview | Documents | Fields and line items |
|---|---|---|
| ![Overview](docs/assets/01-overview.png) | ![Document hub](docs/assets/03-documents.png) | ![Invoice fields and table](docs/assets/05-fields-table.png) |
| **Review history** | **Integrations** | **Learning** |
| ![History](docs/assets/06-history.png) | ![Integrations](docs/assets/07-integrations.png) | ![Learning evaluation](docs/assets/09-learning.png) |
| **Audit trail** | **Document types** | **Settings** |
| ![Audit](docs/assets/08-audit.png) | ![Templates](docs/assets/10-types.png) | ![Settings](docs/assets/11-settings.png) |

Playwright captures the screenshots from a fresh workspace with synthetic documents when you set `LETRANIX_SCREENSHOTS=1` and run `npm run test:e2e`.

## OCR in action

![Four documents move from import through background OCR and review to delivery](docs/assets/demo.gif)

This Playwright recording runs at 2.5× speed. One of the four documents is a two-page scanned PDF. In the inspection report pictured above, LETRANIX corrected a −2° skew and drew a box around each recognised line. The score next to a line comes from the OCR engine. It measures recognition confidence for that line, not the accuracy of the extracted field.

## Assisted review

1. Select a field to see its source, extraction rule and any warnings. The interface distinguishes values read from labels, inferred values and missing fields.
2. Pick a candidate, enter a correction or flag an inconsistency. The browser restores your draft if you reload the page.
3. Resolve flags and check required fields, formats and allowed values before approving. Rejection and reopening each require a reason.
4. Check the decision history. Approved corrections can teach the system new rules. Choose **Send to destination** separately to preview and authorise delivery.

See the [review workflow](docs/REVIEW_WORKFLOW.md) for examples of ambiguous dates, missing fields and OCR errors.

## Architecture

```mermaid
flowchart LR
  subgraph Desktop["Tauri 2 shell (optional)"]
    W[WebView]
  end
  B[Browser] --> UI
  W --> UI
  UI[React 19 + TypeScript SPA] -->|same-origin, session token| API[FastAPI loopback API]
  API --> S[Service layer]
  S --> Q[[Job worker]]
  Q --> OCR[Format detection, PDF render, preprocessing, RapidOCR]
  OCR --> X[Template extraction + learned rules + classifier]
  S --> DB[(SQLite WAL: documents, pages, reviews, rules, outbox, audit, FTS5)]
  S --> F[(Original files and page images)]
  S --> O[[Outbox worker]]
  O --> L[Local ledger]
  O -->|HTTP + Idempotency-Key| M[Fictitious records API]
```

The [architecture guide](docs/ARCHITECTURE.md) diagrams the OCR pipeline, review states, data model and delivery sequence.

## Technologies

Python 3.12 · FastAPI · SQLite (WAL, FTS5, versioned migrations) · RapidOCR on ONNX Runtime (CPU, offline) · pypdf + pypdfium2 · Pillow/NumPy · React 19 · TypeScript · Vite · Tauri 2 (Rust) · pytest · Playwright · Ruff · Bandit · ESLint · Prettier · Gitleaks · pip-audit.

## Installation

The tested setup uses Windows, Python 3.12 and Node.js 24. Only the desktop shell requires Rust and WebView2. From the repository root, run the following commands in PowerShell.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
npm ci
npm run build
```

`requirements.txt` covers the basic runtime. `requirements-ocr.txt` adds image recognition. The commands above use `requirements-lock.txt` to reproduce the validated environment.

## Running

```powershell
.\.venv\Scripts\python.exe -m letranix demo                       # generate and import six synthetic documents
.\.venv\Scripts\python.exe -m letranix serve --with-destination   # http://127.0.0.1:8795 (+ demo API on :8797)
```

Open [the local app](http://127.0.0.1:8795) and select `inspection-report.png` in **Documents**. Select a field to see its source on the page. To test the HTTP integration, follow the [demo walkthrough](docs/DEMO.md).

For the desktop app, run `cargo build --manifest-path src-tauri/Cargo.toml` and launch `src-tauri\target\debug\letranix-desktop.exe`. The shell reuses an existing service or starts one from `.venv` and stops it on exit.

The [setup guide](docs/GETTING_STARTED.md) covers custom workspaces and the `letranix evaluate`, `letranix benchmark` and `letranix mock-destination` commands.

## Tests

The [local validation report](docs/VALIDATION.md) records these results on Windows 11. For the Python commands, activate the virtual environment first. Browser tests require Playwright's Chromium browser (`npx playwright install chromium`).

| Suite | Command | Last local result |
|---|---|---|
| Backend unit, service, API, real OCR, real HTTP integration, migration, backup | `python -m pytest -q` | **75 passed** |
| Browser end-to-end on a fresh workspace | `npm run test:e2e` | **3 passed** |
| Static checks | `npm run typecheck`, `npm run lint`, `npm run format:check`, `ruff check`, `bandit -r letranix` | clean |
| Learning benchmark | `python -m letranix evaluate` | [learning.json](docs/evaluation/learning.json) |
| OCR preprocessing benchmark | `python -m letranix benchmark` | [ocr-preprocessing.json](docs/evaluation/ocr-preprocessing.json) |
| Performance | `python scripts/perf.py` | [performance.json](docs/evaluation/performance.json) |

See the [capability matrix](docs/CAPABILITIES.md) for implementation status and test coverage by feature.

## Security and privacy

- The service binds to `127.0.0.1` and checks Host and Origin headers. It uses a per-start session token, a strict content security policy and `nosniff`. CORS is disabled.
- Document processing stays on the machine. The HTTP adapter requires explicit authorisation and accepts only loopback destinations, with redirects disabled.
- Generated identifiers determine storage paths. The importer limits file size, page count and pixel count and rejects damaged files.
- Queries use parameters and quoted full-text search terms. CSV export neutralises spreadsheet formulas. Restore checks the contents of backup archives.
- The audit trail stores identifiers and event codes without document text.

Read the [threat model](docs/SECURITY.md) before working with sensitive files.

## Roadmap

- Sandboxed parsing with CPU/memory budgets per document.
- Encrypted workspace storage and authenticated multi-user reviewers.
- Packaged installer with an embedded Python runtime (blocked today, see limitations).
- A second OCR engine (Tesseract) behind the existing engine setting, with a comparative benchmark.
- Handwriting evaluation on a licensed or self-collected dataset.

## Known limitations

- **OCR.** PP-OCR sometimes drops spaces in large text. The repair step catches changes from lowercase to uppercase (`CarlaModelo` → `Carla Modelo`). Reviewers still need to catch joined lowercase words. The preprocessing benchmark covers ten synthetic images. Handwriting remains untested.
- **Learning.** The evaluation covers rules and a statistical classifier on synthetic data. Performance on other document layouts is unknown.
- **Workspace.** One user and one process per workspace. Reviewers supply their own names. Storage is unencrypted, and parsers run without a sandbox.
- **Desktop.** The shell depends on the repository's `.venv`. A documented build-time Rust advisory for `block-buffer 0.10.4` via `tauri-codegen` blocks binary distribution. No installer is published.
- **Rights.** No open-source license is granted. See [docs/THIRD_PARTY.md](docs/THIRD_PARTY.md).
