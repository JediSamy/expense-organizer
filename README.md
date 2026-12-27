# Expense Organizer

> Keep your family's spreadsheet. Lose the nightly batch entry.

A personal-finance app for logging each cash or UPI payment in a few seconds, right after you
pay, with AI category suggestions. It exports your data as an Excel workbook **in your own
layout, with live formulas**, or syncs it to Google Sheets.

Built end-to-end with an AI coding agent (Claude Code): the developer directed, reviewed and
approved; tests, CI and security scans served as the guardrails.

**Status:** 🚧 Phase 0: Foundations. See the [roadmap](docs/SOP.md).

## Tech stack
Django · Django REST Framework · PostgreSQL · Redis · Celery · Claude API (structured outputs, tool use, agents) · React + TypeScript · React Native (Expo) · Docker · GitHub Actions

## Docs
- [Feasibility & SOP](docs/SOP.md)
- [Local setup](docs/SETUP.md)
- [Architecture decisions](docs/adr/)
- [Future scope](docs/FUTURE_SCOPE.md)

## Why this exists
My family has tracked every rupee in a hand-maintained Excel workbook for 20 years. The
workbook is great; typing every expense into it at night is not. This project keeps the
workbook as the output and automates the input.
