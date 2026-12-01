# 06 — REST/SSE/WebSocket API Contracts & Next.js 15 Frontend Architecture
## Pramaan — Exact PS Dashboard Mirror + Live Glass-Box Agent Timeline

---

## 1. Next.js 15 App Router Map (Exact Mirror of PS Pages 16–18)

Every navigation label in the Student and Officer sidebars **matches the exact wording in `quasar-problem-statements.pdf` (Pages 16–18)** so judges checking off the rubric find every requirement in `< 3` seconds.

### 1.1 Student Dashboard Routes (`app/(workspace)/student/...`) — 8 Essential Requirements

| # | Exact Sidebar Title (PS p. 16) | Next.js 15 Route | Key UI Views & Actions |
|---|---|---|---|
| 1 | **Student Skill Profile** | `/student/skill-profile` | Unified dynamic profile (GitHub, LeetCode 200+ stats, projects, certs), radial SVG **Verified Skill Graph** (`SAHAYA.AI` `ConceptMap` port), **Skill Passport QR**, and **1-Click Tailored Resume** button. |
| 2 | **Safe Code Import** | `/student/safe-code-import` | Itemized DPDP consent notice → Read-only GitHub OAuth connect, LeetCode handle sync, Non-Repo Proof Uploader (`Lab Work`, `Certificate`, `Contest/Hackathon`), Mentor Attestation request. |
| 3 | **Skill Proof Check** | `/student/skill-proof-check` | 5-column Kanban/state matrix (`Claimed → Observed → Evidence-linked → Verified → Expired`), linked commit/blame/test pills, 1-year expiry badges, and **"Prove It (Viva + Live Task)"** launch CTA. |
| 4 | **Target Companies + Skill Gap** | `/student/target-companies` | Best-fit company cards ranked transparently by matched Verified skills, Green/Amber/Red skill-gap diff, and interactive **"What-If" Counterfactual Simulator** (*"Toggle Docker → +7 drives, shortlist chance 31% → 52%"*). |
| 5 | **Mock Drive + Personal Report** | `/student/mock-drive` | Role picker (`Backend Developer`, etc.) → **Round 1:** 30 unique Aptitude MCQs → **Round 2:** 2 × 10-mark Monaco + Judge0 coding problems → **Round 3:** Role Interview → **Personal Report** (`21/30`, `12/20`, weak topics `SQL + problem solving`, item-level mark loss). |
| 6 | **Personal Learning Path** | `/student/learning-path` | Vertical milestone roadmap generated from Mock Drive report + company skill gaps (`2 SQL Judge0 practice sets + 1 mini-project PR`) → auto-links new proof → unlocks **Retake Mock Drive**. |
| 7 | **My Drives + Eligibility** | `/student/my-drives` | Upcoming campus drives, deterministic `Eligible` / `Not Eligible` badge, expandable `Rule vN` clause-by-clause pass/fail tree, 1-click **Apply**, and **Appeal Decision** drawer. |
| 8 | **My Privacy + Consent** | `/student/privacy-consent` | Active consent toggles, 1-click **Withdraw GitHub Access**, Recruiter visibility switch, DPDP JSON export / erasure request, Under-18 safeguard status, and plain-English `"Why every score was given"` log. |

*(Dedicated immersive modal/sub-route: `/student/viva/[sessionId]` for the **Prove-It Viva + Live Modification Arena**.)*

---

### 1.2 Admin / T&P Officer Routes (`app/(workspace)/officer/...`) — 12 Essential Requirements

| # | Exact Sidebar Title (PS p. 17–18) | Next.js 15 Route | Key UI Views & Actions |
|---|---|---|---|
| 1 | **Cohort Skill Dashboard + Reports** | `/officer/cohort-dashboard` | 6-KPI executive strip (`Placement Rate`, `Verified Skill Coverage`, `Skill-Gap Closure`, `Shortlist-to-Offer`, `Time-to-Shortlist`, `Recruiter Engagement`), `Batch × Branch × Skill` weakness heatmap, **Before-vs-After Intervention ROI chart** (`SQL weak 60% → 25%`), PDF/Excel download. |
| 2 | **Industry Skill-Gap Profiler Agent** | `/officer/industry-skill-gap` | Live JD demand vs Cohort Verified % comparison chart, rising-skill alerts (`"40% of new JDs ask Docker · 10% of batch Verified"`), 1-click **"Schedule Training Workshop"**. |
| 3 | **Predictive Placement Analytics Agent** | `/officer/predictive-analytics` | 6-month batch placement forecast gauge (`68%`), early-support candidate review table with per-feature attribution bars (never auto-labelled `"at-risk"`), bulk **"Approve & Assign Faculty Mentors"** HITL action. |
| 4 | **Mock Drive Setup** | `/officer/mock-drive-setup` | Aptitude & Judge0 Machine Test question-bank CRUD, AI-generated role interview question review/sign-off, cohort Mock Drive report explorer. |
| 5 | **Bulk Mailing** | `/officer/bulk-mailing` | Company database table, reusable invitation mail template editor with cohort-stat merge tags, 1-click **Send to All Selected Companies**, and reply status funnel (`Sent → Opened → Replied`). |
| 6 | **Drive Management + Auto Allocation** | `/officer/drive-management` | Master clash-free calendar (`Visits, Tests, Shortlists, Interviews, Offers`) + **Email-to-Drive Autopilot Dropzone** (paste/receive recruiter email → Agent drafts JD, Rule v1 & clash-free slot → Officer 1-click confirm). |
| 7 | **Eligibility Rules** | `/officer/eligibility-rules` | Visual + JSON declarative rule builder (`CGPA`, `10th/12th`, `active_backlogs`, `branches`, `verified_skills`, `1.5x Dream Upgrade`), version history diff (`v1`, `v2`), live cohort impact preview, and Student Appeal queue. |
| 8 | **Recruiter Candidate Search** | `/officer/recruiter-search` | Manage approved recruiter access + live preview of Verified-Skill search returning consented candidates, explicit **Match Reason Codes**, and VC links (zero secret scores). |
| 9 | **AI Helps, Human Decides** | `/officer/approvals` | Central **LangGraph `interrupt()` Approval Queue** (Drive slots, Shortlists, Appeals, Mentor assignments, Fairness sign-offs) + **Glass-Box Live Agent Timeline** + SHA-256 **Audit Chain Verifier**. |
| 10 | **Fairness Check** | `/officer/fairness-check` | Four-fifths (`0.80`) impact-ratio matrix across `Gender`, `Category`, `Branch`, `College Tier`, **Fairness Tripwire** hold banner, root-cause failed-clause drilldown, and documented Officer review workflow. |
| 11 | **Accreditation Reporting Suite** | `/officer/accreditation-reports` | **1-Click NAAC Criteria 5.2 & NIRF Export** preview + `.xlsx` / PDF download (placement counts, median/mean/max LPA, higher studies, branch-wise career outcomes). |
| 12 | **Roles + College-Separate Data** | `/officer/governance-tenants` | 4-tier RBAC matrix (`University → College → Department → Officer`), **Live Tenant Switcher (`VPPCOE&VA` ↔ `Govt Polytechnic`)**, **"Run Automated RLS Leak Test"** live terminal badge, and DPDP settings. |

### 1.3 Recruiter, University & Public Credential Routes
- `/recruiter/search` — Time-scoped Recruiter talent discovery with Verified-skill filters, match reason codes, and interview feedback/offer actions.
- `/university/overview` — Read-only multi-college aggregate KPI comparison (zero student PII across colleges).
- `/verify/[vcUrn]` & `/.well-known/did.json` — Public mobile-first **Skill Passport Verifier** opened when a judge or recruiter scans a student's QR code; cryptographically verifies the `Ed25519` `vc+jwt` signature against the college's `did:web` public JWK and displays the immutable evidence trail.

---

## 2. FastAPI REST, SSE & WebSocket Endpoint Catalog

All authenticated endpoints require `Authorization: Bearer <supabase_jwt>` and enforce tenant isolation in both FastAPI middleware and PostgreSQL RLS.

### 2.1 Profile, Consent, Ingestion & Prove-It Viva
| Method & Path | Role | Purpose & Key Payload |
|---|---|---|
| `POST /api/v1/consents` | `student` | Grant/revoke DPDP purpose consent (`purpose`, `granted`); revocation purges OAuth token immediately. |
| `POST /api/v1/ingest/github` | `student` | Enqueues async repo & `git blame` diff attribution mining; emits live SSE steps. |
| `POST /api/v1/ingest/leetcode` | `student` | Pulls public LeetCode GraphQL solved & tag counts into `evidence_items`. |
| `POST /api/v1/ingest/non-repo` | `student`, `mentor` | Uploads lab/cert/contest artifact (`multipart/form-data`) or records Faculty Mentor attestation. |
| `GET /api/v1/students/me/skill-graph` | `student` | Returns 5-state skills, ESCO/O*NET/NSQF tags, linked evidence, confidence, expiry, and `ScoreExplanation`. |
| `POST /api/v1/students/me/resume` | `student` | Generates 1-click tailored HTML/PDF resume verified by `check_resume.py` (zero invented claims). |
| `POST /api/v1/viva/sessions` | `student` | Creates a **Prove-It Viva** session for an `evidence_linked` skill; picks authored function & mod spec. |
| `WS /ws/v1/viva/{session_id}` | `student` | Bidirectional 16kHz/24kHz PCM Gemini Live voice Viva (with `mode=text_fallback` HTTP turn alternative). |
| `POST /api/v1/viva/{session_id}/submit-mod` | `student` | Runs Monaco modification code against Judge0 hidden tests; transitions skill to `verified` & signs `vc+jwt`. |
| `POST /api/v1/simulator/what-if` | `student` | Counterfactual simulation: `{ "add_verified_skills": ["docker"] }` → returns `+N` drives & updated readiness %. |

### 2.2 Mock Drive & Learning Paths
| Method & Path | Role | Purpose & Key Payload |
|---|---|---|
| `POST /api/v1/mock-drives` | `student` | Starts 3-round Mock Drive (`target_role`); returns 30 unique stratified Aptitude MCQs. |
| `POST /api/v1/mock-drives/{id}/aptitude` | `student` | Grades Round 1 (`0..30`) and unlocks Round 2 (`2 × 10` marks Judge0 coding). |
| `POST /api/v1/mock-drives/{id}/machine` | `student` | Executes 2 coding submissions in Judge0 CE; unlocks Round 3 Role Interview. |
| `POST /api/v1/mock-drives/{id}/interview-turn` | `student` | Advances 5-turn role interview; on completion, generates Personal Report + Personal Learning Path. |
| `POST /api/v1/learning-tasks/{id}/complete` | `student` | Verifies Judge0 practice set or mini-project PR, attaches `evidence_item`, and updates skill state. |

### 2.3 Officer Orchestration, Eligibility, Fairness, HITL & Exports
| Method & Path | Role | Purpose & Key Payload |
|---|---|---|
| `POST /api/v1/inbox/inbound-email` | `tpo_officer`, `webhook` | Triggers **Drive Orchestrator Graph** from raw recruiter email; pauses at `interrupt()` #1. |
| `POST /api/v1/drives/{id}/rules` | `tpo_officer` | Publishes new immutable `eligibility_rules(version)` JSON AST and runs deterministic cohort preview. |
| `POST /api/v1/drives/{id}/evaluate` | `tpo_officer` | Runs deterministic eligibility + 4/5ths fairness check across cohort; pauses at `interrupt()` #2. |
| `POST /api/v1/drives/{id}/appeal` | `student` | Submits structured appeal on a failed clause with optional new `evidence_id`. |
| `GET /api/v1/approvals` | `tpo_officer` | Lists pending LangGraph `interrupt()` items with full diff, evidence, and fairness badges. |
| `POST /api/v1/approvals/{id}/decide` | `tpo_officer` | Invokes `Command(resume=decision)` on the paused LangGraph thread and records signed `audit_log`. |
| `POST /api/v1/agents/industry-gap/run` | `tpo_officer` | Runs **Industry Skill-Gap Profiler** across ATS feeds + cohort Verified skills. |
| `POST /api/v1/agents/placement-risk/run` | `tpo_officer` | Runs classical ML **Predictive Risk Forecaster** and queues Mentor Assignment `interrupt()`. |
| `POST /api/v1/outreach/bulk-send` | `tpo_officer` | Dispatches templated invites to selected companies and tracks open/reply webhooks. |
| `GET /api/v1/recruiter/candidates` | `recruiter`, `tpo_officer` | Faceted search by Verified skills (`ESCO`/`slug`), returning consented profiles + explicit match reason codes. |
| `GET /api/v1/reports/accreditation` | `tpo_officer` | Streams 1-click **NAAC / NIRF** `.xlsx` or print-ready PDF report. |
| `POST /api/v1/security/run-leak-test` | `tpo_officer`, `college_admin` | Runs live cross-tenant RLS read/write probe against Tenant B and returns pass/fail proof log. |
| `GET /api/v1/audit/verify-chain` | `tpo_officer` | Recomputes every `SHA-256` link from `GENESIS` to head `seq` and returns integrity status (`VALID`). |
| `GET /api/v1/credentials/{vc_urn}/verify` | `public` | Offline/online cryptographic `Ed25519` verification of a student's Open Badges 3.0 `vc+jwt`. |
| `GET /api/v1/events/agent-timeline` | `student`, `tpo_officer` | **Server-Sent Events (SSE)** stream of real-time agent steps + hash-chained audit breadcrumbs. |

---

## 3. Key Frontend Component Architecture

```text
src/components/
├── shell/
│   ├── WorkspaceShell.tsx          # Role-aware sidebar (exact PS names) + Tenant Switcher + Live Timeline Drawer
│   └── ExplainabilityDrawer.tsx    # Universal "Why this score?" plain-language evidence + factor breakdown
├── student/
│   ├── SkillStateKanban.tsx        # Claimed -> Observed -> Evidence-linked -> Verified -> Expired board
│   ├── RadialSkillGraph.tsx        # Zoomable SVG skill-to-evidence graph (ported from SAHAYA.AI ConceptMap)
│   ├── ProveItVivaArena.tsx        # Split-pane: Blame Code + Dual-Mode Voice Viva + Monaco + Judge0 Runner
│   ├── WhatIfSimulatorCard.tsx     # Interactive skill toggle -> live drive count + readiness probability delta
│   └── SkillPassportQrModal.tsx    # Signed Open Badges 3.0 QR card + downloadable JSON-LD / JWT badge
├── officer/
│   ├── SixKpiExecutiveStrip.tsx    # Placement Rate, Skill Coverage, Gap Closure, Shortlist-to-Offer, Time, Engagement
│   ├── CohortSkillHeatmap.tsx      # Recharts / SVG matrix: Branch x Batch x Weak Skill % + Workshop ROI delta
│   ├── EmailAutopilotDropzone.tsx  # Paste/select recruiter email -> watch live JD/Rule/Calendar extraction
│   ├── RuleBuilderStudio.tsx       # Visual clause editor <-> deterministic JSON AST + live cohort counter
│   ├── FairnessTripwireCard.tsx    # 4/5ths (< 0.80) group bar chart + small-sample badge + Officer sign-off gate
│   ├── ApprovalQueueDrawer.tsx     # Renders typed JSON Schema forms from LangGraph Interrupt.response_schema
│   └── RlsLeakTestRunner.tsx       # Live execution console proving 0 rows leaked from College B
└── shared/
    └── GlassBoxTimeline.tsx        # Live SSE stream showing node name, latency, action, and truncated SHA-256 hash
```

---

## 4. How the Glass-Box Live Agent Timeline Streams to the UI

Instead of hiding multi-agent orchestration behind a spinner, every LangGraph node execution streams live to the right-hand **Glass-Box Timeline** rail:

1. **Producer (`@audited_node` in FastAPI):**
   Whenever any LangGraph node finishes (`repo_and_leetcode_miner`, `email_jd_two_pass_parser`, `deterministic_eligibility_node`, `four_fifths_fairness_node`, or `interrupt()`), `append_audit_row_and_publish_sse()` writes the row to `audit_log` (obtaining `seq` and `row_hash`) and pushes a typed JSON event into an in-process `TenantEventBroker` (`dict[UUID, set[asyncio.Queue]]`) plus `PG NOTIFY`.
2. **SSE Endpoint (`GET /api/v1/events/agent-timeline`):**
   - Validates tenant & role from JWT (`student` receives only their own `student_id` events; `tpo_officer` receives all tenant workflow events).
   - Supports `Last-Event-ID: <seq>`: on reconnect, queries `SELECT * FROM audit_log WHERE tenant_id = $1 AND seq > $2 ORDER BY seq ASC LIMIT 50` so zero steps are missed during Wi-Fi hiccups.
   - Emits standard SSE frames every step (+ 15s heartbeat comment `: keepalive`):
     ```text
     id: 1042
     event: agent_step
     data: {"seq":1042,"node":"four_fifths_fairness_node","status":"interrupt_hold","summary":"Shortlist held: IT branch impact ratio 0.74 (< 0.80 benchmark). Awaiting Officer review.","prev_hash":"9a81f2...","row_hash":"4c02e9...","ts":"2026-12-01T18:10:04Z"}
     ```
3. **Consumer (`useAgentTimeline.ts` in Next.js 15):**
   Subscribes via `fetchEventSource` (supporting `Authorization` headers), appends animated step cards in real time, and lets judges click any `row_hash` chip (`#4c02e9`) to inspect the raw tamper-evident chain link.


---

## 5. End-to-End Persona User Flows (Zero Dead-End Screens)

Every screen in the application connects into a closed, self-consistent loop across all four roles:

### 5.1 Student Closed-Loop Flow (`Rahul`)
```mermaid
flowchart LR
    Login["Sign In (Supabase SSR JWT)"] --> Consent["Safe Code Import (Grant DPDP Consent)"]
    Consent --> Ingest["Import GitHub + LeetCode + Cert/Lab PDF"]
    Ingest --> Board["Skill Proof Check (Claimed / Observed / Evidence-linked)"]
    Board -->|"Click Prove It"| Viva["Prove-It Viva + Judge0 Mod (or Mentor Sign-Off)"]
    Viva -->|"PASS"| Verified["Skill = Verified + Open Badges 3.0 QR"]
    Board -->|"Take Practice"| Mock["3-Round Mock Drive (30 MCQ + 2x10 Judge0 + Role Viva)"]
    Mock --> Report["Personal Report (Weak Topics + Marks Lost)"]
    Report --> Path["Personal Learning Path (Practice Sets + Mini-Project)"]
    Path -->|"New Proof Linked"| Board
    Verified --> Sim["Target Companies + What-If Simulator"]
    Verified --> Drives["My Drives + Deterministic Rule Tree"]
    Drives -->|"Eligible"| Apply["1-Click Apply + 1-Click Verified Resume"]
    Drives -->|"Failed Clause + Fresh Proof"| Appeal["Submit Structured Appeal -> Officer Queue"]
```

### 5.2 T&P Officer & Faculty Mentor Closed-Loop Flow
```mermaid
flowchart LR
    Cockpit["Cohort Skill Dashboard (6 KPIs + Branch x Skill Heatmap)"] --> Gap["Industry Skill-Gap Agent (40% Docker Alert)"]
    Gap --> Workshop["Schedule Workshop -> Track Before/After ROI (60% -> 25% Weak)"]
    Cockpit --> Risk["Predictive Placement ML (68% Forecast + Feature Reasons)"]
    Risk -->|"interrupt() #3"| Mentors["Officer Reviews & Assigns Faculty Mentors"]
    Email["Inbound Recruiter Email / Bulk Mail Reply"] --> Auto["Drive Autopilot (Two-Pass JD + Clash-Free Slot + Rule v1)"]
    Auto -->|"interrupt() #1"| ApproveSlot["Officer Confirms Slot & Locks Rule v1"]
    ApproveSlot --> Eval["Deterministic Eligibility (200 Students in <40ms)"]
    Eval --> Fair["Four-Fifths Fairness Check (< 0.80 Tripwire)"]
    Fair -->|"interrupt() #2"| Release["Officer Signs Off -> Shortlist Released to Recruiter"]
    Cockpit --> Export["1-Click NAAC / NIRF Excel & PDF Export"]
```

### 5.3 Recruiter & QR Verifier Flow
1. Officer approves company recruiter email → Recruiter logs into `/recruiter/search` (scoped strictly to consented students in that tenant).
2. Recruiter filters by `Verified: Python + PostgreSQL` (or types `@rahul` strict entity filter ported from `MasterG`) → inspects explicit **Match Reason Codes**, `ViewerRouterModal.tsx` lab/cert previews (`MasterG` MIT port), and Judge0/Viva scores (zero black-box ranking).
3. Recruiter or Judge scans **Skill Passport QR** → `/verify/[vcUrn]` verifies `Ed25519` `vc+jwt` against `/.well-known/did.json` and displays immutable proof.

---

## 6. Non-Deprecated Next.js 15 / React 19 Engineering Rules

To prevent framework-version bugs during the sprint, all frontend code adheres strictly to current 2026 APIs:
1. **Supabase Auth SSR:** Use **`@supabase/ssr`** (`createBrowserClient`, `createServerClient` in `middleware.ts`) — *never* the deprecated `@supabase/auth-helpers-nextjs` package.
2. **Next.js 15 Async Request APIs:** Dynamic route `params`, `searchParams`, `cookies()`, and `headers()` are Promises in Next.js 15—always `const { vcUrn } = await params;` in Server Components and Route Handlers.
3. **Artifact Preview & System Benchmarks (`MasterG` MIT Additions):**
   - `ViewerRouterModal.tsx` renders PDFs, images, and lab Markdown inline inside `Skill Proof Check` and `Officer Appeal Review`.
   - `/officer/governance-tenants` includes a **"System Trust & Benchmarks"** tab displaying live measured latencies (`Eligibility Engine: ~35ms`, `SHA-256 Chain Check: ~11ms`, `RLS Leak Probe: 0 leaked rows`, and active LLM tier status `Gemini 2.5 ↔ Groq ↔ Local Ollama`).
