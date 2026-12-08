# Handover — Regis (compliance-checker), `Final_Work` branch

Written 8 December 2026 for the next Claude session. Everything below was checked against
the repository on that date. Numbers marked **verified** were re-run, not copied from
other docs.

---

## 1. What the project is

**Regis** is a web platform for Indian NBFCs (non-banking financial companies).

- **What it does:** turns a short company-profile questionnaire into a dated compliance
  calendar, covering which obligations apply, when each is due and who owns it. It then
  runs the work through a maker–checker workflow:
  - evidence upload and validation
  - reminders and escalations
  - an append-only audit trail
  - board reports
  - a read-only "Copilot" that answers questions from the company's own data
- **Who it is for:** the B.Tech coursework project **BCSE497J – Project-I** at VIT Vellore,
  School of Computer Science and Engineering (SCOPE), Fall Semester 2026-27.
  - Students: Mrinali Bhardwaj (23BCE0910), Ameesha Gupta (23BCE0984), Soumyaditya Dey
    (23BCE0224)
  - Guide: Prof. Sarwesh P, Associate Professor Grade-1
  - Head of Department: Prof. Bhoominathan P
- **Stack:** FastAPI + SQLAlchemy 2 + Alembic, PostgreSQL 16 (row-level security), Redis + Arq
  worker, MinIO/S3 for evidence files, Next.js 14 + React Query frontend. AI (Anthropic
  Claude) is optional and only assists.
- **Core idea:** five deterministic "engines" (pure Python functions, no DB or network)
  make every compliance decision. Golden tests lock their outputs. AI never changes
  compliance state; a person confirms.

## 2. Where the code lives — read this first

Repository: `MrinaliBhardwaj/compliance-checker` on GitHub.

| Branch | What it is | Use it? |
|---|---|---|
| **`Final_Work`** | **The final project.** Latest commit `d16946a` (28 Oct 2026). 70 commits on top of `Frosty`. | **Yes — continue here.** |
| `Frosty` | Earlier line (frontend rework, Review-2). `Final_Work` branches from its head `c8f7014`. | History only |
| `claude/startup-guidance-nfpbqu` | A different line. Commit `0654da6` here is the version the **report and Review-3 slides** were evaluated on. | No (see §7) |
| `main` | Stale (28 Jul 2026). | No |
| `claude/frosty-run-local`, `ledger-ux-rework` | Side experiments | No |

**Start the next session on `Final_Work`**: `git fetch origin Final_Work && git checkout Final_Work`.

Note that a session's default "designated branch" may be a `claude/...` branch. If the
work should land on `Final_Work`, say so explicitly in the first message. Otherwise the
assistant will (correctly) refuse to push to it without permission.

## 3. Repository layout on `Final_Work`

The repo was **flattened** in commit `d4480c6`: there is no longer a `regis/` folder.
Old docs and paths that say `regis/backend/...` now mean `backend/...`.

```
backend/
  app/
    engines/      profile_extraction, applicability, instance_generator,
                  document_intelligence, copilot (+ thresholds, statuses)
    modules/      auth, team, onboarding, obligations, documents, notify,
                  reports, legal_updates, copilot, audit   (41 endpoints)
    models/       SQLAlchemy models (19 tables)
    core/         config (REGIS_* env vars), db + tenant scoping, security,
                  rate limiting, storage, audit
    ai/           optional LLM / OCR / RAG seams
    jobs/worker.py  Arq jobs (IST): 00:30 overdue count, 06:00 reminders,
                    01:00 on the 1st calendar roll-over
    seed/         nbfc_obligation_library_seed.json + loader (python -m app.seed.cli)
  alembic/versions/  0001–0010
  tests/          golden/ (5 files), unit/, integration/
  pyproject.toml  extras: [dev], [ocr]
frontend/         Next.js 14 app: app/ (pages), components/, lib/ (api client, auth)
scripts/          dev.sh (services + migrations + tests), demo.sh
docker-compose.yml  postgres, postgres-init, redis, minio, qdrant, api, worker, demo
Makefile          install-dev, up, dev, test, lint, format, ci-check, build-frontend
README.md         full project guide (architecture, run, config, API) — up to date
```

Library content: **29 laws, 106 obligation templates** (verified from the seed JSON). All
templates are `DRAFT_UNVERIFIED`.

## 4. How to run and test

From README §8, still correct:

- **Full stack:**
  - `docker compose up --build -d`
  - then `cd frontend && npm install && npm run dev`
  - Web app at :3000, API docs at :8000/docs, MinIO console at :9001 (`regis` / `regis-secret`).
- **Backend only (SQLite):**
  - `cd backend && pip install -e ".[dev,ocr]"`
  - set `REGIS_DATABASE_URL=sqlite+pysqlite:///dev.db REGIS_JWT_SECRET=dev`
  - `alembic upgrade head && python -m app.seed.cli && uvicorn app.main:app`

**Test status (verified 8 Dec 2026, Python 3.11.18, SQLAlchemy 2.1.10, Alembic 1.20.1, no
Postgres, no Tesseract):**

```
cd backend && pip install -e ".[dev,ocr]" && python -m pytest -q
1 failed, 177 passed, 6 skipped
```

- **The 6 skips are expected:**
  - 5 need `REGIS_TEST_PG_URL`, a live Postgres reached as the non-superuser `regis_app`.
    See README §10.
  - 1 needs the `tesseract` binary.
- **The 1 failure is new and worth fixing first:**
  `tests/integration/test_migrations_sqlite.py::test_migrated_schema_matches_the_models`.
  - **Cause:** `app/models/system.py:68` declares `confidence: Mapped[float | None] = mapped_column()`.
    Newer SQLAlchemy 2.1 maps a bare `float` to `Double`, while migration 0001 created
    `sa.Float()`, so the drift check reports a type change on `copilot_messages.confidence`.
  - **Likely cause:** `pyproject.toml` only pins `sqlalchemy>=2.0`. The README's "177 passed,
    6 skipped" was produced with an older SQLAlchemy.
  - **Fix options:** `mapped_column(Float)` in the model (preferred, no migration needed),
    or pin `sqlalchemy<2.1`.
- **Install the `[ocr]` extra.** With only `[dev]`, two OCR unit tests fail on missing
  modules.
- The frontend has **no automated tests**. `npm run build` is the type check.
- **There is no CI on GitHub.** The `.github/` workflow was deliberately untracked and is
  kept only on the user's machine. `make ci-check` runs ruff, black, isort and mypy locally.

## 5. Rules the code relies on (don't break these)

- **Engines are the source of truth and are pure functions.** Their reference outputs are
  locked by `tests/golden/`. If a change moves a golden number, update the expected value
  in the same commit and say why.
- **Tenant isolation is in PostgreSQL** (`FORCE ROW LEVEL SECURITY` and `app.current_org`
  per transaction). SQLite has no RLS, so RLS tests must run on Postgres as `regis_app`,
  never as the `regis` superuser.
- **The audit log is append-only**: a DB trigger blocks UPDATE and DELETE.
- **Overdue is computed on read**, never stored (migration 0007, BUG-04).
- **Maker ≠ checker:**
  - `submitted_by` is stored (migration 0008).
  - When the submitter approves their own item, it is a recorded *self-approval* with a
    reason.
- **The API enforces reasons** (≥ 8 chars) for reject, mark N/A, reopen, evidence override,
  override-linking and self-approval.
- **Unverified content is labelled.** Applicability confidence is capped at 0.70 and
  reports carry a "provisional" banner until a CS/CA verifies a template.
- **Membership is re-checked on every request**, so role changes and removals apply
  immediately.

## 6. Kept out of git on purpose (lives only on the user's computer)

The `.gitignore` on `Final_Work` excludes these. A cloud session **cannot see them**
unless the user uploads them:

- `DECISIONS.md` (the decision log; commit messages cite its `BUG-xx` / `DOC-xx` / `P3` IDs)
- `BUILD_PLAN.md`
- `Compliance docs/` (original PRD `phase1_mvp_prd.md`, the five engine specs and reference
  engines, the library spreadsheet)
- `presentation/`, `DOC Req/`, `regis/review2/` (college material)
- `CURRENT_STATUS.md`, `PROJECT_CONTEXT_HANDOFF*.md`
- `.github/` (CI workflow) and `.claude/`
- `regis/infra/` (an empty Terraform placeholder)

Most of these can be recovered from git history, because they were removed in commit
`b7e9804`. For example:

`git show b7e9804^:"Compliance docs/phase1_mvp_prd.md"` or `git show b7e9804^:DECISIONS.md`

They may have changed locally since then.

## 7. Coursework deliverables and how they relate to `Final_Work`

These were produced in an earlier chat. The files are with the user; the build scripts
lived in a temporary scratchpad and **no longer exist**.

1. **Final report (VIT BCSE497J template), the students' own rewritten text:**
   `BCSE497J_Report_Regis_Formatted.docx` / `.pdf`, 28 pages.
   - The students' wording was kept; only errors, headings, tables, code names and
     formulas were fixed.
   - `CHANGES.md` lists every edit.
   - 35 IEEE references, Appendix A with 3 verbatim code listings.
2. **Condensed report** (assistant's wording), 28 pages, and an earlier 49-page version.
3. **Review-3 slides** `Review3_Regis.pptx` (14 slides on the college template). Still to do
   by the students:
   - Slide 2: paste the guide's real approval-mail screenshot.
   - Slide 7: confirm the SDGs (9, 16), TRL 4 and the outcome.
   - Slide 13: fill or delete the yellow publication/patent line.

**Important mismatch.** The report and slides describe commit **`0654da6` on
`claude/startup-guidance-nfpbqu`**, not `Final_Work`. Their numbers differ from
`Final_Work`:

| Item | Report / slides (0654da6) | `Final_Work` (d16946a) |
|---|---|---|
| Obligation templates | 107 | **106** |
| Tests | 228 backend + 6 browser, 86% coverage | **184** collected (177 pass, 1 fail, 6 skip), ~85% per README; browser tests not in repo |
| Golden: Profile A / C, messy profile | 70/1/39, 65/27/15, 73 applicable | 69/1/39, 61/27/18, 61/33 (README §4) |

Several limitations the report lists are **fixed on `Final_Work`**:

| Limitation in the report | Fixed on `Final_Work` by |
|---|---|
| Fixed placeholder anchor dates | Onboarding now collects AGM / TDS / licence dates; unknown anchors are parked as "awaiting a date" (`12cccf1`) |
| One person can submit and approve | Maker ≠ checker with audited self-approval (`e43b025`) |
| Override reason was a fixed string | Reasons enforced by the API (`8f06df4`) |
| Escalation stopped after day 1 | Overdue computed on read, so the escalation ladder fires (`73affec`) |

Some limitations **still hold**:

- The DB `holiday_calendar` is not passed to the generator. The `holidays` hook exists in
  `instance_generator.py`, but no caller supplies it.
- Evidence completeness matches by document type only (`document_intelligence.completeness`).
- The library is unverified; nothing is deployed (no Terraform in the repo now).
- Copilot retrieval over regulatory text is not wired (Qdrant is provisioned).
- There are no frontend tests.

If the report or slides must describe the final code, update these numbers and the
limitations section. Re-run the tests and the golden values on `Final_Work` first.

## 8. Suggested next steps

1. Fix the SQLAlchemy drift test (§4) and pin dependency upper bounds in `pyproject.toml`.
2. Decide whether CI should run on GitHub. Re-adding `.github/workflows` means removing
   it from `.gitignore`.
3. Wire `holiday_calendar` into generation, and require a form or reference match for
   primary evidence.
4. Bring the README test count up to date ("183 tests / 177 passed" → actual).
5. If any coursework remains, re-align the report and slides with `Final_Work` (§7).

## 9. Notes for the assistant

- **Run commands from the right folder:** the backend runs from `backend/` and the
  frontend from `frontend/`; no `regis/` prefix.
- **Postgres-only tests:** `docker compose up -d postgres` creates the `regis_app` role via
  `postgres-init`. Then export
  `REGIS_TEST_PG_URL=postgresql+psycopg://regis_app:regis_app_pw@localhost:5432/regis_test`.
- **Commit style on this branch:** conventional prefixes (`fix(scope):`, `feat`, `perf`,
  `docs`, `chore`). Messages cite tracker IDs (`BUG-xx`, `DOC-xx`, `P3`) from the local
  `DECISIONS.md`.
- **Don't invent results.** The report deliberately states what is unverified (legal
  content, AI accuracy, production behaviour). Keep that honesty in any new writing.
