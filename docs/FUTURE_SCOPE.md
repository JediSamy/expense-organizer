# Future Scope: from project to product

These are not part of the SOP. They are the branches that could turn Expense Organizer into
something people would choose over existing apps (Money Manager, Spendee, YNAB, INDmoney,
Axio, and the late Walnut).

## The positioning

Most expense apps make you adopt *their* format. Our angle: **"Keep your family's spreadsheet.
Lose the nightly batch entry."** That means seconds-fast manual entry right after paying, AI
suggestions that learn *your* habits, and an export that matches the workbook your family has
trusted for 20 years.
Indian-first (UPI, cash, tithe/offerings, joint families) is the starting market.

## 1. Even faster manual entry
- Voice entry: say "auto one twenty" → a pre-filled form to confirm.
- WhatsApp / Telegram bot: message "food 80" to log it (the user still types each entry).
- Wear OS / smartwatch quick-add; lock-screen widget.
- iOS app (Expo already supports it) with a Shortcuts action.
- Templates for repeat entries ("Office cab ₹300" in one tap).
- Month-end "Did you miss anything?" check that compares totals with the cash/UPI balance the user enters.

## 2. Money features
- Budgets per category with rollover, savings goals, envelope budgeting.
- Recurring transactions and **subscription detection** (Netflix, gym, SIPs).
- Bill splitting with friends (Splitwise-like), with settle-up via UPI deep links.
- Multi-currency for travel; loans and EMIs; credit-card cycle tracking.
- Net worth: PPF, EPF, mutual funds, FDs, gold.
- Tax helper: 80C/80D tracking, an ITR-ready yearly summary.
- Cash-flow forecasting ("you'll be ₹4k short by the 28th"), and anomaly or duplicate-charge detection.

## 3. Family and sharing
- **Household ledgers**: dad, mom and kids each capture, and one shared family workbook. Roles
  (owner/editor/viewer), per-member visibility.
- Dad-friendly mode: he keeps typing into his Excel, and we **import diffs** from his uploaded
  file and merge (conflict resolution).
- Live Excel sync through Microsoft Graph (OneDrive / Excel Online), alongside Google Sheets.

## 4. AI
- Fine-tuned or small on-device classifier for categorization (privacy + zero cost), with the LLM as fallback.
- Embeddings + pgvector for semantic search ("that dinner with the boys in March").
- Proactive agent: weekly check-ins, "you spent 40% more on food; want a budget?"
- Natural-language report builder: "make me a sheet of all medical expenses for insurance claims".
- Multilingual input (Tamil, Hindi, Tanglish).

## 5. Platform and scale
- Kubernetes (or ECS) with autoscaling for workers; separate queues per workload (AI, export, sync).
- Postgres read replicas; partition `transaction` by date; PgBouncer connection pooling.
- Event-driven architecture (Kafka/Redpanda) once there are many consumers of "transaction created".
- Analytics warehouse (dbt + DuckDB/BigQuery) for product metrics.
- Feature flags, A/B testing of prompts and onboarding.
- Offline-first mobile with a proper sync engine (CRDTs or server-authoritative change log).

## 6. Trust, privacy and compliance (essential for a fintech product)
- **DPDP Act 2023 (India)** compliance: consent records, purpose limitation, data export and deletion.
- End-to-end encrypted or "local-first" mode, where AI runs only on anonymized text.
- SOC 2-style controls, an audit log, a regular third-party VAPT, and a bug bounty.
- PII redaction before sending anything to an LLM; regional data residency.

## 7. Business
- Freemium: free manual + export; paid AI capture, family ledgers, bank feeds, Sheets/Excel live sync.
- Template marketplace (family ledger, freelancer, small shop, church treasurer).
- B2B2C: small businesses or churches tracking offerings and expenses with the same engine.
