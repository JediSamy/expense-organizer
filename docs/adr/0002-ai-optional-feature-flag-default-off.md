# ADR 0002: AI features are optional and ship disabled by default

- **Status:** Accepted
- **Date:** 2026-12-26

## Context
Phase 5 and Phase 7 call the Claude API through the `anthropic` SDK. API usage is billed
pay-as-you-go to a Claude Console account, separate from a claude.ai or Claude Code plan. The
developer is concerned about cost and wants to build the whole product first without paying for
the API, and decide on a Console account at Phase 5.

## Decision
- Every AI feature sits behind the `AI_ENABLED` setting, default `False` (already in `.env.example`).
- The core product (manual entry, ledger, Excel export, Sheets sync) never depends on the API.
- At the start of Phase 5 the developer decides whether to open a Console account. If yes, a
  **monthly spend limit is set in the Console before any key or login is used**.
- If no, category suggestion (5.2) runs on user history only (Postgres similarity, no LLM) and
  the LLM-only steps (5.3, 5.4, 5.6) are skipped or deferred.
- The model stays configurable via `AI_MODEL`; the `apps/ai` wrapper stays thin so a different
  provider could be swapped in later (that swap would need its own ADR).

## Consequences
- ✅ No spend and no API credentials needed through Phases 0–4 and 6.
- ✅ Forces graceful degradation: the app must work when AI is off or the API is down.
- ✅ Cost is bounded by a Console limit, `AICallLog` cost logging, and per-user rate limits (5.5).
- ❌ Without the API, quick-text entry and AI setup assist are unavailable, and so is part of
  the learning goal (structured outputs, evals, agents). Phase 7 depends on the same decision.

## Alternatives rejected
- **Local model (Ollama) or another provider's free tier as the default:** free, but weaker at
  structured extraction, needs local hardware or sends data to another provider, and departs
  from the stack in CLAUDE.md. Revisit with a new ADR if the developer chooses not to pay.
