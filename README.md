# Pramaan — Agentic Placement Intelligence Platform
*(Quasar 5.0 Hackathon · Domain: EdTech · VPPCOE&VA)*

> *"One college. Verified skill profiles. Explainable decisions. Human-controlled automation. Fair and auditable placement outcomes."*

Multi-tenant campus placement intelligence platform turning consented student artifacts (GitHub commits, LeetCode stats, Judge0 coding tests, lab records, mentor attestations, and live **Prove-It Authorship Vivas**) into a **5-state Verified Skill Graph**, closing gaps pre-recruitment, and orchestrating **deterministic, fair, officer-approved campus drives** ending in portable **Open Badges 3.0 / W3C Verifiable Credentials**.

---

## Architecture & Engineering Specification (`docs/`)

| # | Document | Scope |
|---|---|---|
| 00 | [`docs/00-reference-notes.md`](./docs/00-reference-notes.md) | Forensic code & license audit of 16 reference repositories + hardware-calibrated Ollama (`Qwen 2.5-Coder` + `nomic-embed-text`) assessment |
| 01 | [`docs/01-PRD.md`](./docs/01-PRD.md) | Problem framing, personas, 6 unified PS KPIs, non-goals, and 100%-complete 40-row PS Requirement Traceability Matrix |
| 02 | [`docs/02-differentiators.md`](./docs/02-differentiators.md) | Adversarial `/court` stress-test, blunt `Wow × Build Efficiency` ranking, 2 new proposals (*Polytechnic Lab Parity Bridge*, *Mid-Drive JD Drift Radar*), and Hero Feature justification |
| 03 | [`docs/03-architecture.md`](./docs/03-architecture.md) | System topology (`Next.js 15 + FastAPI + LangGraph + Supabase RLS/pgvector + Judge0 + Hybrid Gemini/Groq/Ollama`) & 3 core journey sequence flows |
| 04 | [`docs/04-agents.md`](./docs/04-agents.md) | 24-node LangGraph `v1.2.x` design, replay-safe typed `interrupt()` gates, 100% deterministic JSON eligibility & 4/5ths fairness engines, and classical `scikit-learn` risk forecaster |
| 05 | [`docs/05-data-model.md`](./docs/05-data-model.md) | Complete PostgreSQL 16 + `pgvector` DDL (`tenant_id` + `FORCE RLS`, 5-state skill machine trigger, `SHA-256` hash-chained `audit_log`, DPDP consent ledger, versioned rules, and Cross-Tenant Leak Test) |
| 06 | [`docs/06-api-and-frontend.md`](./docs/06-api-and-frontend.md) | REST/SSE/WebSocket contracts, exact PS-mirrored Student (8) & Admin (12) dashboard routes, end-to-end persona flows, and live Glass-Box Agent Timeline |
| 07 | [`docs/07-demo-script.md`](./docs/07-demo-script.md) | Timed 5-minute "Rahul" live demo script ending on the Hero Moment (Prove-It Viva + Judge0 + Judge phone QR scan), 200-student seed plan, and real-vs-mocked matrix |
| 08 | [`docs/08-ppt-outline.md`](./docs/08-ppt-outline.md) | 12-slide pitch deck blueprint hooked on the `56.35%` India Skills Report 2026 employability stat |
| 09 | [`docs/09-build-plan.md`](./docs/09-build-plan.md) | 5-phase execution plan, 4-builder task split, `15.2 GB` RAM hardware budget, risk playbook, and Hour-26 Cut List |
