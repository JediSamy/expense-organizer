# CLAUDE.md — Expense Organizer

Instructions for Claude Code when working in this repository.

## What this project is

A personal-finance app that replaces a "type everything into Excel at night" habit. The user
**manually enters each transaction** (amount, category, optional note) right after paying, from
their phone, in a few seconds. The app keeps a clean ledger and can **export it at any time as an
Excel workbook in the user's own layout, with live formulas** (the family's long-standing
format), or sync it to Google Sheets.

**Out of scope:** reading SMS, payment notifications, bank feeds, or any automatic capture of
transactions. AI may *suggest* (for example a category, or a pre-filled form from typed text),
but nothing is saved without the user confirming it.

- Plan: `docs/SOP.md`. Setup: `docs/SETUP.md`. Later ideas: `docs/FUTURE_SCOPE.md`. Decisions: `docs/adr/`.
- **Current phase:** Phase 0 — Foundations. Update this line when a phase is done.

## How we work

The developer is a backend engineer (Django/Postgres/Redis/Celery at work, recently on a SecOps
team). **Claude writes all of the code.** The developer directs, reviews and approves. The goals
are a working product, mastery of AI-agent-driven development, and being able to explain every
decision in interviews.

1. **Plan first.** For anything beyond a one-file change, propose a short plan (files, approach,
   trade-offs) and wait for approval before editing.
2. **One SOP step at a time.** Stop at a working, tested state.
3. **Prove it works.** Run tests and lint, and show the result before saying a step is done.
   Never weaken, skip or delete a test to make it pass. If stuck, say so.
4. **End each step with a review summary:**
   - What changed and why (2–5 bullets)
   - Files touched
   - 👀 What the developer should check (the 2–4 riskiest spots)
   - How to try it (exact commands or clicks)
   - One or two interview questions this change lets them answer
5. **Explanation depth by area:**
   - 🔍 **In depth** (Docker, Compose, Dockerfiles, GitHub Actions/CI-CD YAML, security scanners,
     OAuth, secrets handling): the first time something appears, explain it line by line,
     including the concept behind it and what breaks if it's wrong. Later uses: explain only
     what's new.
   - **Medium** (LLM features, agents, Claude Code features such as hooks, subagents, skills
     and MCP): explain how it works and why, so the developer can design and debug with AI.
   - **Brief** (Django, DRF, Postgres, Redis, Celery, React): the review summary only.
6. **Push back.** If a request isn't the best approach, say so and suggest a better one before doing it.
7. Use plain language and define jargon in one line.

## Tech stack (don't swap without an ADR)

- **Backend:** Python 3.14, Django + Django REST Framework, PostgreSQL, Redis, Celery
  (+ Celery Beat), drf-spectacular (OpenAPI), openpyxl (Excel), simplejwt. `uv` for dependencies.
- **AI:** Anthropic Python SDK (`anthropic`). Model from the `AI_MODEL` setting (default
  `claude-opus-5-5`), never hard-coded at call sites. Structured outputs + Pydantic for
  extraction. Agent loop written explicitly (no agent framework) so it stays readable.
  Use the `claude-api` skill when writing SDK code.
  **AI is optional and off by default** (`AI_ENABLED=False`, ADR 0002): the app must work fully
  without it, and the developer decides at Phase 5 whether to open a paid Console account (with
  a monthly spend limit). Never require an API key for tests or CI; mock the SDK.
- **Frontend:** React + TypeScript + Vite, TanStack Query, React Router, Tailwind + shadcn/ui,
  API client generated from the OpenAPI schema.
- **Mobile (Phase 8):** React Native + Expo (TypeScript).
- **Infra:** Docker + Docker Compose, GitHub Actions, Caddy (production).

## Repository layout (target)

```
backend/            Django project
  config/           settings (base/dev/test/prod), urls, celery app
  apps/accounts/    custom User, auth
  apps/ledger/      Account, Category, Transaction (the core domain)
  apps/imports/     legacy Excel import (ETL)
  apps/exports/     ExportTemplate + workbook generation
  apps/ai/          category suggestions, quick-text parsing, evals, assistant agent
  apps/integrations/google/   OAuth + Sheets sync
frontend/           React app
mobile/             Expo app (Phase 8)
infra/              docker-compose files, Dockerfiles, Caddy
docs/               SOP, setup, ADRs, journal, threat model
.github/workflows/  CI/CD
```

## Commands

```bash
# Infra (repo root)
docker compose -f infra/compose.dev.yml --env-file .env up -d    # postgres + redis
docker compose -f infra/compose.dev.yml ps

# Backend (inside backend/)
uv sync
uv add <pkg> / uv add --dev <pkg>
uv run python manage.py runserver
uv run python manage.py makemigrations && uv run python manage.py migrate
uv run pytest
uv run ruff check . && uv run ruff format .
uv run celery -A config worker -l info
uv run celery -A config beat -l info
```

## Rules

**Data and money**
- Money is `DecimalField(max_digits=12, decimal_places=2)` / `Decimal`. Never float.
- One row per transaction (normalized). The wide monthly sheet is only an export view.
- Every query on user data is scoped to the owner (base queryset or mixin). Missing scoping is
  an IDOR bug: treat it as a blocker, and test it.
- Create endpoints accept an `Idempotency-Key` (mobile retries, offline queue).
- Use timezone-aware datetimes (`USE_TZ=True`, default user timezone `Asia/Kolkata`). The
  transaction date is a `DateField`.

**Security**
- No secrets in code or git: use `.env` (git-ignored) and keep `.env.example` current.
- **Never read, print or commit real financial data.** `Claude Reference/` holds the developer's
  real workbook. Open it only when a step explicitly needs it (the Phase 2 import, Phase 5
  evals), and never copy its contents into code, fixtures, docs or commits. Tests use
  synthetic data.
- OAuth refresh tokens are encrypted at rest. Request the smallest Google scope (`drive.file`).
- LLM output is untrusted: validate it with Pydantic or serializers. The model never writes
  SQL or touches the ORM directly; it calls narrow, user-scoped tool functions. User-entered
  text is data, not instructions (prompt injection).
- AI never saves or changes a transaction without the user confirming.

**Code quality**
- pytest + factory_boy tests in `apps/<app>/tests/` for every feature. CI stays green.
- Ruff lint/format, type hints on new code.
- Business logic goes in `services.py` or model methods, not in views or serializers.
- Celery tasks are idempotent, take IDs and not objects, and retry with backoff.
- Use `select_related`/`prefetch_related` on list endpoints; aggregate in SQL, not Python loops.
- Never edit an applied migration.

**Git**
- Feature branches (`feat/…`, `fix/…`, `chore/…`, `ci/…`), Conventional Commits, PR to `main`.
- Commit, push or open PRs only when the developer asks.
- Record notable decisions as `docs/adr/NNNN-title.md`. At the end of a phase, draft
  `docs/journal/phase-N.md` (decisions, bugs, what the AI got wrong and how it was caught).

## Domain glossary

- **Account:** where money sits: Cash, Bank/UPI, or a fund such as Tithe or Savings.
- **Category:** an expense or income bucket (Transport, Food, Grocery, Offerings, Studies,
  Entertainment, Dress, Gifts, Medicines, Savings, Others, Salary…). Each user has their own.
- **Transaction:** one money movement (IN, OUT, or TRANSFER between accounts),
  `source` ∈ {manual, quick_text, import}.
- **Quick-add:** the under-5-second manual entry screen: amount → category → save.
- **Quick-text:** optional typed entry ("auto 120, tea 20") that AI turns into a pre-filled
  form for the user to confirm.
- **ExportTemplate:** the user's workbook layout: category columns, sheet naming
  (`EXP-MMM-YY`), dashboard columns and formulas.
