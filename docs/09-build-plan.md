# 09 — Phased Build Plan, Squad Ownership, Risk Matrix & Ruthless Cut List
## Pramaan — Execution Blueprint (`PPT Round → 36h MVP Sprint → Stage Polish`)

> **Engineering Discipline (`/karpathy-guidelines` + `writing-plans`):** Build the trust spine first (`RLS + Audit + Seed`), get the Hero Feature (`Prove-It Viva + Judge0 + QR VC`) running end-to-end by **Hour 15**, de-bottleneck Python agent work across Builders 3 & 4, and enforce a strict Hour-26 Cut List so nothing shown on stage is half-baked.

---

## 1. Phased Execution Timeline

### Phase 0 — PPT Screening Round & Pre-Sprint Environment Lock
- **Deliverables:**
  1. 12-slide high-impact pitch deck (`docs/08-ppt-outline.md`) with real data visualizations and architectural diagrams.
  2. Pre-verified dev infrastructure checklist (zero application business code pre-written if restricted; pure environment readiness):
     - Supabase project created (`pgvector` enabled), `docker compose pull judge0/judge0:1.13.1` cached locally on demo laptop (`>= 16GB RAM`), `cloudflared` tunnel binary installed (for mobile QR verification), and 3 API keys tested (`GEMINI_API_KEY` pool, `GROQ_API_KEY` fallback, `TAVILY_API_KEY`).
- **Exit Gate:** Deck reviewed against every row of `docs/01-PRD.md`; Judge0 container runs `print(2+2)` in `< 100ms` offline.

---

### Phase 1 — Multi-Tenant Trust Spine & Seed Universe (`Hours 0 – 6`)
- **Goal:** Every table, RLS policy, hash-chained audit trigger, role shell, and 200-student college dataset live before building features.
- **Tasks & Verifiable Checks:**
  - `[Builder 4]` Run SQL migrations `001`–`008` (`docs/05-data-model.md`) → **Verify:** `pytest tests/security/test_rls_cross_tenant_leak.py` exits `0`.
  - `[Builder 4]` Build `scripts/seed_demo.py` (`VPPCOE&VA` 200 students + Rahul + `Govt Polytechnic` 35 students + 45 ESCO/NSQF skills + 10 companies + 3 drives) → **Verify:** `SELECT count(*) FROM students` returns `235` under service role and `200` under `VPPCOE&VA` Officer JWT.
  - `[Builder 3]` Stand up FastAPI + JWT tenant middleware + `@audited_node` SSE broker (`GET /api/v1/events/agent-timeline`) + `AsyncPostgresSaver.setup()` → **Verify:** `GET /api/v1/audit/verify-chain` returns `{"valid": true}`.
  - `[Builder 1 & 2]` Scaffold Next.js 15 App Router + `shadcn/ui` + `WorkspaceShell.tsx` (exact 8 Student + 12 Officer sidebar titles, ported tokens from `SAHAYA.AI`) + live `GlassBoxTimeline.tsx` drawer → **Verify:** `pnpm build` passes cleanly.

---

### Phase 2 — Evidence Graph, Hero Feature ("Prove-It" Viva) & Skill Passport (`Hours 6 – 15`)
- **Goal:** Ship the Hero Demo path end-to-end early while the team is fresh.
- **Tasks & Verifiable Checks:**
  - `[Builder 3]` Implement DPDP Consent API + GitHub read-only OAuth + `git_attribution_miner.py` (non-fork `touched_paths` + `+` diff hunks + commit coherence) + LeetCode GraphQL sync → **Verify:** Rahul's `PostgreSQL` & `Python` transition `claimed → evidence_linked`.
  - `[Builder 3]` Build **Self-Contained Judge0 Harness Builder** + Gemini Live WebSocket Viva proxy (`GatedLiveRequestQueue` ported from `clair-ai` + zero-LLM `viva_turn_validator`) → **Verify:** Reference modification passes `4/4` in local Docker Judge0 before task presentation.
  - `[Builder 1]` Build `SkillStateKanban.tsx`, `RadialSkillGraph.tsx` (`SAHAYA.AI` `ConceptMap` port), and **`ProveItVivaArena.tsx`** (Monaco + 24kHz PCM audio + `Alt+T` Web Speech / Text fallback from `SAHAYA.AI` `useSpeechTracker`) → **Verify:** Completing Viva + 4-line edit flips skill to `Verified ✓`.
  - `[Builder 4 & 1]` Implement `vc_passport_signer.py` (`Ed25519` Open Badges 3.0 `vc+jwt` + `/.well-known/did.json`) + mobile `/verify/[vcUrn]` page + `SkillPassportQrModal.tsx` → **Verify:** Scanning QR on a real phone over `cloudflared` tunnel shows `Signature Valid ✓`.

---

### Phase 3 — Deterministic Drives, Fairness Tripwire, Mock Drive & What-If Loop (`Hours 15 – 24`)
- **Goal:** Complete Journey B (Mock Drive → Learning Path) and Journey C (Email → Drive → Eligibility → Fairness → HITL).
- **Tasks & Verifiable Checks:**
  - `[Builder 3]` Implement `eligibility_engine.py` (versioned JSON AST), `fairness_auditor.py` (4/5ths `< 0.80` + `n < 5` small-sample guard), and `DriveOrchestratorState` (`interrupt()` #1 & #2) → **Verify:** Unit tests prove `0` LLM calls inside eligibility/fairness + AST test confirms shortlist cannot publish without approved `approvals` row.
  - `[Builder 2]` Build `/officer/drive-management` (`EmailAutopilotDropzone` + clash-free calendar), `/officer/eligibility-rules`, `/officer/fairness-check` (`FairnessTripwireCard`), and `/officer/approvals` (`ApprovalQueueDrawer`) → **Verify:** Dropping FinStack email pauses at `interrupt()`, evaluates 200 students in `< 50ms`, triggers `0.74` IT hold, and resumes on Officer sign-off.
  - `[Builder 1]` Build `/student/mock-drive` (30 unique Aptitude MCQs + `2 × 10` Judge0 coding + 5-turn Role Interview + Personal Report), `/student/learning-path`, `/student/my-drives` (clause breakdown + **Appeal**), `/student/target-companies` (**What-If Simulator**), and **1-Click Verified Resume** (`check_resume.py` anti-hallucination port).

---

### Phase 4 — Proactive Intelligence Agents, Recruiter Search & NAAC Export (`Hours 24 – 30`)
- **Goal:** Light up the remaining Officer intelligence modules and exports.
- **Tasks & Verifiable Checks:**
  - `[Builder 4]` Train & wire `placement_risk_ml.py` (calibrated `scikit-learn` `LogisticRegression` on 8 non-demographic features + log-odds plain-English reasons + Mentor Assignment `interrupt()` #3) + `accreditation_export.py` (1-click **NAAC/NIRF** `.xlsx` & PDF) → **Verify:** `.xlsx` opens cleanly in Excel with 4 sheets.
  - `[Builder 3 & 4]` Wire `industry_skill_gap_profiler` (Darwinbox/Greenhouse JSON fetchers ported from `career-ops`/`AutoInternshipClaude` + 24h-cached Tavily) → **Verify:** Surfaces `"40% Docker demand vs 10% Verified"` alert.
  - `[Builder 2]` Build `/officer/cohort-dashboard` (6 KPIs + Branch × Skill Heatmap + `60% → 25%` SQL Workshop ROI chart), `/officer/industry-skill-gap`, `/officer/predictive-analytics`, `/officer/recruiter-search`, `/officer/bulk-mailing`, `/officer/mock-drive-setup`, and `/officer/governance-tenants` (`RlsLeakTestRunner`) + `/student/privacy-consent` (1-click GitHub revoke).

---

### Phase 5 — Sabotage Testing, Polish & 3× Dress Rehearsal (`Hours 30 – 36`)
- **Goal:** Freeze features at Hour 30; spend 6 hours breaking and hardening the 5-minute Rahul storyline.
- **Checks:**
  1. Unplug internet / kill Gemini key mid-Viva → Confirm `Alt+T` fallback + Groq fallback keep UI working with zero uncaught errors.
  2. Test QR scan from 3 different phones (Android + iOS) on mobile cellular data (not campus Wi-Fi) via `cloudflared` HTTPS URL.
  3. Run 3 timed `4:50` end-to-end demo rehearsals (`scripts/reset_rahul_demo_state.py` resets Rahul's `PostgreSQL` back to `evidence_linked` in `1` second between judge rounds!).

---

## 2. De-Bottlenecked Squad Ownership Matrix

*(Explicitly balances Python/Data workload across Builders 3 & 4 so Builder 3 is never a single point of failure.)*

| Role | Primary Owner | Core Deliverables |
|---|---|---|
| **Builder 1 — Student UX, Monaco & Live Audio** | Frontend / Full-Stack TS #1 | All 8 `/student/*` routes, `ProveItVivaArena` (Monaco + `clair-ai` PCM WebAudio + `SAHAYA.AI` `useSpeechTracker`), `WhatIfSimulatorCard`, `SkillPassportQrModal`, public `/verify/[vcUrn]`, 1-Click Resume print template. |
| **Builder 2 — Officer Cockpit, Governance & Charts** | Frontend / Full-Stack TS #2 | All 12 `/officer/*` routes, `/recruiter/search`, `/university/overview`, `CohortSkillHeatmap`, `RuleBuilderStudio`, `FairnessTripwireCard`, `ApprovalQueueDrawer`, `GlassBoxTimeline` SSE drawer, `RlsLeakTestRunner`. |
| **Builder 3 — LangGraph Orchestrator & Judge0** | Python / Agent Lead | FastAPI gateway, LangGraph `StateGraph` + `AsyncPostgresSaver` + `interrupt()`, `eligibility_engine.py`, `fairness_auditor.py`, `git_attribution_miner.py`, Judge0 CE Docker integration, Gemini Live WebSocket bridge. |
| **Builder 4 — Supabase RLS, Classical ML, VCs & Pitch** | Data / Security / Pitch Lead | Postgres DDL + RLS + `audit_log` triggers + `pytest` leak suite, `seed_demo.py` (200 students + ESCO/NSQF), `placement_risk_ml.py` (`scikit-learn`), `vc_passport_signer.py` (`Ed25519`), `check_resume.py` port, NAAC `.xlsx` export, 12-slide PPT & demo reset script. |

---

## 3. Technical Risk & Mitigation Playbook

| # | High-Probability Risk | Concrete Engineering Mitigation |
|---|---|---|
| 1 | **Arbitrary Repo Imports Fail in Single-File Judge0** *(Caught by `court-skill`)* | `prove_it_function_picker` prefers pure/stdlib student functions via `ast.parse`; for framework-coupled functions (`FastAPI`/`SQLAlchemy`), it wraps the core logic in a **self-contained single-file Judge0 adapter with an in-memory `sqlite3`/stub fixture** and **validates `4/4` green on the reference solution before displaying the prompt**. |
| 2 | **Noisy Hackathon Hall / Campus Wi-Fi Drops Gemini Live WebSocket** | Push-to-talk mic button (blocks ambient chatter) + `GatedLiveRequestQueue` auto-reconnect + **`Alt+T` 1-click switch to Browser Web Speech / Text Viva** (`0` WebSocket dependency) + **Express Demo Timer (`60s` Viva + `90s` edit)**. |
| 3 | **Gemini Free-Tier `429 RESOURCE_EXHAUSTED` During Judging** | Round-robin pool of 3 team AI Studio keys + `thinking_budget=0` on extraction nodes + automatic cascade to **`groq/llama-3.3-70b-versatile`** (ported from `SAHAYA.AI`) + deterministic SHA-256 prompt-response cache for repeated demo inputs. |
| 4 | **GitHub API `60 req/hr` Unauthenticated Limit** | Authenticated read-only OAuth token raises quota to **`5,000 req/hr`**; conditional `ETag` caching + pre-cached `rahul/finstack-ledger-api` diff bundle guarantees instant demo replay even if GitHub is unreachable. |
| 5 | **Local Docker Judge0 Eats Laptop RAM or Stalls on Windows WSL2** | Pin Judge0 workers to `MAX_QUEUE_SIZE=16`, `2` worker replicas (`~1.2 GB` RAM total), pre-warm containers at boot, and include a deterministic sandboxed Python/`sqlite3` subprocess fallback for the 3 demo coding tasks. |
| 6 | **Judge's Phone Can't Open `http://localhost:3000/verify/...` on QR Scan** | Run `cloudflared tunnel --url http://localhost:3000` (free, zero-config HTTPS public URL) or deploy the stateless `/verify/[vcUrn]` + `/.well-known/did.json` route to **Vercel** so any phone on 4G/5G verifies the `Ed25519` JWT instantly. |
| 7 | **LangGraph `Command(resume=...)` Re-Runs Side Effects** | Isolate every `interrupt()` in a pure gate node; enforce via automated AST test (`tests/agents/test_interrupt_purity.py`). |

---

## 4. The Ruthless "Cut List" (If Running Behind at Hour 26)

We **never** cut RLS, the 5-state Skill Graph, **Prove-It Viva + Judge0**, Deterministic Eligibility, the 4/5ths Fairness Tripwire, Officer `interrupt()` HITL, or the QR Skill Passport. If behind schedule at Hour 26, drop or simplify in this exact order:

1. **Drop First — Live Outbound Resend SMTP in `Bulk Mailing` (`/officer/bulk-mailing`):** Keep template merge preview + in-app Simulated Outreach Tracker (`Sent / Opened / Replied` over the 10 seeded companies); skip live SMTP DNS verification. *(Saves 1.5h; zero demo impact.)*
2. **Drop Second — Full CRUD UI in `Mock Drive Setup` (`/officer/mock-drive-setup`):** Render read-only table of the seeded 90 Aptitude + 10 Judge0 questions with an **"Approve AI Role Questions"** toggle rather than building rich question-creation forms. *(Saves 2h; P1 screen still works in Q&A.)*
3. **Drop Third — Live Multi-Board Scraping During Demo in `Industry Skill-Gap Profiler`:** Pre-run the Greenhouse/Ashby/Darwinbox scraper before stage time to populate `industry_skill_signals`, keeping a fast **"Re-Scan Cached Feed"** button in UI instead of waiting 20s on live external HTTP calls. *(Saves 1.5h; faster demo.)*
4. **Drop Fourth — University-Level Multi-College Rollup (`/university/overview`):** Keep the 2-College Tenant Switcher + Live RLS Leak Test on `/officer/governance-tenants`, and render `/university/overview` as a clean 4-card read-only SQL summary view. *(Saves 1.5h.)*
5. **Simplify Fifth — Non-Repo OCR Parsing:** Accept PDF/image upload + SHA-256 hash + **Faculty Mentor 1-Click Sign-Off** to reach `Verified`, skipping automated certificate OCR text extraction. *(Saves 1.5h while preserving full Polytechnic/Lab parity.)*

---

## 5. Recommended Bonus Additions (Zero-Cost High-Leverage Extras)

Per your instruction to flag beneficial extra APIs/tools/guards worth adding:
1. **`GROQ_API_KEY` (Free Tier — `llama-3.3-70b-versatile`):** Instant `400+ tok/s` backup if Gemini Flash hits a 429 rate limit mid-pitch (your team already uses this in `SAHAYA.AI`).
2. **`TAVILY_API_KEY` (Free 1,000 searches/mo):** Powers live Indian market trend citations in the Industry Skill-Gap Profiler (also already integrated in `SAHAYA.AI`).
3. **Cloudflare Quick Tunnel (`cloudflared` — Free, zero account required):** Exposes `/verify/[vcUrn]` over public HTTPS so any judge's phone on cellular data can scan the Skill Passport QR live.
4. **1-Second Demo Reset Script (`scripts/reset_rahul_demo_state.py`):** Hackathons often have **3–4 rounds of judging** (booth walk-by → domain panel → grand finale). A single CLI command resetting Rahul's `PostgreSQL` back to `Evidence-linked` and clearing the draft `FinStack` email lets you run the exact live demo cleanly 10 times in a row.

5. **Local Ollama (`nomic-embed-text:v1.5` + `qwen2.5-coder:1.5b/3b`):** Eliminates 100% of embedding rate limits via `POST /api/embed`, gives us complete offline stage immunity if venue Wi-Fi drops, and unlocks a **Strict-University Air-Gapped DPDP Mode** (`tenants.llm_privacy_mode = 'strict_local_ollama'`) for Slide 9 & Judge Q&A.
6. **In-App "System Trust & Benchmarks" Tab (Inspired by `MasterG`, 1st Place IITB Eduthon):** Embeds live empirical latency, RAM, RLS `0-row` leak proof, and `SHA-256` chain integrity charts directly inside `/officer/governance-tenants`.

---

## 6. Hardware-Calibrated RAM Budget (`15.2 GB` Demo Machine Verified)

Measured against our actual Windows 11 machine (`15.2 GB usable RAM`, integrated `AMD Radeon Graphics`) so the demo laptop never swaps or lags onstage:

| Process / Container | Capped RAM Allocation | Configuration Guardrail |
|---|---|---|
| **Windows 11 OS + Chrome (3 tabs + Slides)** | `~6.0 GB` | Close unused Electron apps before stage pitch |
| **WSL2 + Docker Desktop (`Judge0 CE` + worker)** | `~2.2 GB` | `.wslconfig`: `memory=3GB`; Judge0 `MAX_QUEUE_SIZE=16`, `2` workers |
| **Next.js 15 (`pnpm start` production build for stage)** | `~0.6 GB` | Run `pnpm build && pnpm start` onstage (`3×` lower RAM & faster routes than `next dev`) |
| **FastAPI + LangGraph + `scikit-learn` (`uvicorn`)** | `~0.5 GB` | Single async worker (`--workers 1`) |
| **Local Ollama (`nomic-embed-text` + `qwen2.5-coder:1.5b`)** | `~1.6 GB` | `OLLAMA_KEEP_ALIVE=5m`, `OLLAMA_NUM_PARALLEL=1`, `num_ctx=4096` *(run `7B` only on LAN GPU or cloud)* |
| **Total Peak Demo Footprint** | **`~10.9 GB / 15.2 GB`** | **`> 4.3 GB` free headroom — zero swap thrashing!** |
