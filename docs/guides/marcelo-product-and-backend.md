# Guide: Product, backend & frontend (Marcelo)

You own the **product shell** of IncidentRoom: the backend, storage, infrastructure and UI that turn the data pipeline and the agents into a usable application. You also own the user journeys, the robustness/injection tests and the usability review.

Issues: **#6, #7, #8** (milestone v0.1, due 14/12).
Read first: `docs/proposal.md` (sections 3, 4, 6 and 10) and `docs/contracts/event-schema.md`.

---

## Principles the backend must enforce

1. **Raw evidence is immutable.** Raw files and event rows are written once and never updated.
2. **Derived data is separate.** Findings, hypotheses, reviewer notes and agent outputs live in their own tables and only reference evidence by `line_id`.
3. **Everything is audited.** Agent outputs and reviewer actions go to an append-only audit log.
4. **No real side effects.** Remediation is a data record. No endpoint executes commands.
5. **Hard limits.** Upload size/type limits and a per-case token/cost budget are checked server-side.

---

## #6 Backend skeleton: FastAPI + DB schema

Suggested layout:
```
src/
  api/          # FastAPI routers
  db/           # SQLAlchemy models + session, Alembic migrations
  services/     # import, case logic, audit
  detection/    # Gaurav
  agents/       # Hari
tests/
```

### Tables (v0.1)

| Table | Key columns | Notes |
|---|---|---|
| `raw_files` | `id`, `name`, `sha256`, `size_bytes`, `line_count`, `imported_at` | File stored read-only on disk; hash checked on read |
| `events` | contract fields + `raw_file_id` | Insert-only. Unique on (`raw_file_id`, `line_id`) |
| `block_labels` | `block_id`, `label`, `split` | From Gaurav's `labels.csv` |
| `cases` | `id`, `title`, `status`, `time_from`, `time_to`, `owner`, `token_budget`, `tokens_used`, `created_at` | Status: `open → investigating → in_review → closed` |
| `anomaly_findings` | `id`, `case_id`, `block_id`, `predicted`, `score`, `model`, `model_version` | |
| `hypotheses` | `id`, `case_id`, `summary`, `confidence`, `limits`, `status`, `version`, `parent_id` | A revision creates a new row with `parent_id`; old versions are kept |
| `claims` / `claim_evidence` | `claim.kind` (observed/inferred), `claim_evidence.line_id` | FK to events guarantees that cited lines exist |
| `audit_log` | `id`, `ts`, `actor` (agent name / user), `action`, `case_id`, `payload_json` | Append-only |

### Enforcing immutability (and testing it)
- Expose no update/delete routes for `raw_files` or `events`.
- On SQLite: add triggers that `RAISE(ABORT)` on `UPDATE`/`DELETE` of `events` and `audit_log`.
- Store raw files with read-only permissions and verify `sha256` whenever a file is read.
- Tests: updating an event fails, deleting an audit row fails, and a tampered raw file is detected.

### Endpoints (v0.1)
- `GET /health`
- `POST /imports`: multipart upload. Validates the extension/MIME type, a max size (for example 50 MB) and a max line count. Stores the file, parses it with Gaurav's parser, inserts events, and returns `{raw_file_id, line_count, failed_lines, duplicates}`.
- `GET /events?raw_file_id=&from=&to=&block_id=&template_id=&level=`: paginated.
- `POST /cases`, `GET /cases`, `GET /cases/{id}`

Invalid input returns clear 4xx errors with a message the UI can show. A failed import must leave no half-written data, so do it in a single transaction.

## #7 Docker Compose, .env.example and CI

- `docker-compose.yml` with services `api` (FastAPI/uvicorn) and `web` (Vite dev server or a built static app), plus a volume for `data/` and the SQLite file.
- `.env.example`: `GEMINI_API_KEY=`, `DATABASE_URL=sqlite:///./data/incidentroom.db`, `MAX_UPLOAD_MB=50`, `CASE_TOKEN_BUDGET=200000`.
- `.github/workflows/ci.yml`: Python setup, `pip install -r requirements.txt`, `ruff check`, `pytest`; Node setup, `npm ci`, `npm run build` for `web/`.
- CI must not need a real API key. LLM calls in tests are mocked or use cached responses.
- Update the README sections "Getting started" and "Tests".

## #8 Frontend scaffold: React + TypeScript

- `web/` with Vite + React + TS. Suggested additions: React Router, TanStack Query (API calls) and a simple component library.
- Typed API client. Optionally generate it from FastAPI's OpenAPI schema (`openapi-typescript`).
- Pages, stubbed for v0.1:
  1. **Cases**: list and create a case.
  2. **Case workspace**: time filter, anomaly timeline (placeholder), event table.
  3. **Hypothesis review**: cards with claims, observed/inferred badges and cited lines (placeholder data).
  4. **Report**: preview plus export button (disabled).
- **Import form**: file picker with client-side size/type checks. Show the server's validation errors and an import summary (lines, failed, duplicates).

---

## Definition of done (v0.1)
- [ ] `docker compose up` starts API + web from a clean clone with `.env.example`
- [ ] Importing the subset stores all lines; immutability tests pass
- [ ] CI is green on `main`
- [ ] Frontend shows real imported events in the case workspace
- [ ] `PROGRESS.md` updated with your part

## Coordination checkpoints
- **Gaurav:** agree on the parser's output format (`events.parquet` or JSONL) and the parser function signature you call from `/imports`.
- **Hari:** the Pydantic models in `src/agents/schemas.py` should map 1:1 to `hypotheses`, `claims` and `claim_evidence`, so agent outputs can be stored without translation.

## After v0.1 (preview)
- v0.2: wire the agents into case workflows (run triage → hypotheses → review), build the accept/reject/revise actions with audit, and the report export (Markdown/JSON).
- Sanitiser / injection guard: log text always reaches the LLM as delimited data; flag lines that look like instructions.
- Robustness and journey tests J1–J5 (`tests/journeys/`), the dashboard, and the usability review with 3 external testers.
