# 03 — System Architecture & Key Journey Request Flows
## Pramaan — Next.js 15 · FastAPI · LangGraph · Supabase (RLS + `pgvector`) · Judge0 · Gemini

---

## 1. Architectural Principles

1. **Strict Boundary Between LLM Intelligence and Deterministic Law:**
   - **Tri-Mode Hybrid LLMs (`google-genai` Gemini 2.5 Flash / Live + Groq 429 Fallback + Local Ollama `qwen2.5-coder:1.5b/3b`):** Used strictly for *unstructured-to-structured extraction* (recruiter emails, JDs), *adaptive questioning* (Prove-It Viva, Role Interview), *task synthesis* (Learning Paths), and *plain-language summaries*.
   - **Unified Zero-Quota Embeddings (`nomic-embed-text:v1.5` — `768`-dim):** Runs locally via Ollama `POST /api/embed` (or `fastembed` ONNX CPU fallback in `<25ms`), keeping all ESCO/O*NET/NSQF and JD vectors in **one consistent 768-dim latent space** with zero cloud embedding rate limits and zero deprecated `text-embedding-004` calls.
   - **Deterministic Engines (Pure Python + SQL):** Used strictly for *Skill State Transitions*, *Git-Blame Authorship Attribution*, *Versioned Eligibility Evaluation*, *Four-Fifths Fairness Auditing*, *Resume Anti-Hallucination Fact-Checking*, *Ed25519 VC Signing*, and *SHA-256 Audit Chaining*.
   - **Interpretable Classical ML (`scikit-learn`):** Used strictly for *6-Month Cohort Placement Risk Forecasting* with per-student feature attributions gated behind T&P Officer mentor assignment.
2. **Zero-Drop Stage Resilience & Strict-University Air-Gapped Mode (`₹0` Budget):**
   - **Dual-Transport Viva:** Primary bidirectional WebSocket via Gemini Live Native Audio (`GatedLiveRequestQueue` ported from `clair-ai`), backed by a 1-click switch to Browser Web Speech STT/TTS + HTTP JSON (`useSpeechTracker` ported from `SAHAYA.AI`) if venue Wi-Fi drops UDP/WebSockets.
   - **Postgres-Backed Async Queue (`SKIP LOCKED`) + Optional Redis:** Repo ingestion and JD scanning run asynchronously via a lightweight PostgreSQL `job_queue` (`FOR UPDATE SKIP LOCKED`) by default—eliminating mandatory Redis cloud setup while supporting `REDIS_URL` drop-in.
   - **Tri-Tier Quota/Offline Cascade + DPDP Air-Gapped Tenant Mode:** Every LLM call passes through `pii_interceptor.py` and cascades `gemini-2.5-flash` (`google-genai` SDK) → `groq/llama-3.3-70b-versatile` → **Local Ollama `qwen2.5-coder:1.5b/3b` (`POST /api/chat` with `format: json_schema`)**. Strict autonomous universities can set `tenants.llm_privacy_mode = 'strict_local_ollama'` so zero student code or PII ever leaves campus servers.
3. **100% Up-to-Date Non-Deprecated SDK Baseline (2026 Verified):**
   - **Google GenAI:** `google-genai >= 1.10` (`from google import genai`) — *never deprecated `google-generativeai`*.
   - **Supabase + Next.js 15:** `@supabase/ssr` + Next.js 15 async `await params` / `await searchParams` / `await cookies()` — *never deprecated `@supabase/auth-helpers-nextjs`*.
   - **FastAPI + Pydantic v2:** `@asynccontextmanager async def lifespan(app)` + Pydantic v2 `ConfigDict` / `model_dump()` — *never deprecated `@app.on_event` or `.dict()`*.
   - **Ollama v0.6+:** `POST /api/chat` (`format: json_schema`) and batch `POST /api/embed` (`{ model, input: [...] }`) — *never deprecated `/api/embeddings`*.
   - **LangGraph v1.2.x:** Explicit `StateGraph` + `typing_extensions.TypedDict` + `Command(goto=..., update=...)` + `AsyncPostgresSaver` (`psycopg` v3 `dict_row`, `LANGGRAPH_STRICT_MSGPACK=true`) — *never maintenance-only `langgraph-supervisor`*.

---

## 2. High-Level System Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Next.js 15 App Router (TypeScript + Tailwind + shadcn/ui)"]
        StuUI["Student Workspace (8 PS Modules + Monaco + Viva Audio)"]
        OffUI["T&P Officer Cockpit (12 PS Modules + HITL Queue + Heatmaps)"]
        RecUI["Recruiter Search & Public QR VC Verifier (/verify)"]
        TimelineUI["Glass-Box Live Agent Timeline (SSE + Supabase Realtime)"]
    end

    subgraph Backend["FastAPI + LangGraph Service (Python 3.11+)"]
        APIGW["FastAPI REST + SSE + WebSocket Gateway (JWT + Tenant Context)"]
        PII["DPDP PII Redactor & Consent Guard"]
        subgraph LG["LangGraph Durable StateGraph (AsyncPostgresSaver)"]
            Sup["Supervisor & Event Router (Command / Send)"]
            IngestAg["Evidence Ingestion & Git Attribution Agent"]
            VivaAg["Prove-It Viva & Turn-Validator Agent"]
            GapAg["Gap, Learning Path & Industry Profiler Agents"]
            MockAg["Mock Drive Runner & Personal Report Agent"]
            DriveAg["Drive Orchestrator Agent (interrupt HITL)"]
        end
        subgraph DetCore["Deterministic & Classical ML Core (Zero LLM)"]
            EligEng["Versioned JSON Eligibility Engine"]
            FairEng["Four-Fifths Fairness Tripwire"]
            RiskML["Calibrated Risk ML + Feature Reasons (scikit-learn)"]
            VCSign["Open Badges 3.0 Ed25519 VC Signer & Resume Fact-Checker"]
        end
        Worker["Async Job Worker (Postgres SKIP LOCKED / Redis ARQ)"]
    end

    subgraph Data["Supabase PostgreSQL 16 (Multi-Tenant Trust Layer)"]
        RLS["22 Tenant Tables (tenant_id + FORCE RLS)"]
        PGV["pgvector HNSW (ESCO / O*NET / NSQF + JD Embeddings)"]
        Audit["Append-Only SHA-256 Hash-Chained audit_log"]
        Ckpt["LangGraph Checkpoints (checkpoints / checkpoint_writes)"]
        Store["Supabase Storage (Certs / Labs / Siloed Tenant Buckets)"]
    end

    subgraph Sandbox["Code Execution"]
        J0["Judge0 CE (Local Docker Sandbox - Python / C++ / Java / SQL / JS)"]
    end

    subgraph AI["Hybrid Cloud + Local Ollama AI Tier"]
        GemLive["Gemini Live API (Bidirectional 16kHz/24kHz PCM Viva)"]
        GemFlash["Gemini 2.5 Flash / Pro (google-genai SDK)"]
        GroqFB["Groq Llama-3.3-70B (429 Quota Fallback)"]
        OllamaLoc["Local Ollama (qwen2.5-coder:1.5b/3b + nomic-embed-text 768d)"]
    end

    subgraph Ext["External Evidence & Market Sources"]
        GH["GitHub REST / GraphQL (Read-Only OAuth + Blame / Diffs)"]
        LC["LeetCode Public GraphQL (Solved + Topic Tag Counts)"]
        Boards["Public ATS Feeds (Darwinbox, Eightfold, Greenhouse, Ashby) + Tavily"]
        MailGW["Hybrid T&P Inbox (Simulated Live Webhook + Resend SMTP)"]
    end

    StuUI & OffUI & RecUI <-->|"HTTPS REST + JWT"| APIGW
    StuUI <-->|"WebSocket PCM Audio + Events"| VivaAg
    APIGW -->|"Server-Sent Events (SSE)"| TimelineUI
    RLS -.->|"Supabase Realtime (postgres_changes)"| OffUI

    APIGW --> PII --> Sup
    APIGW --> DetCore
    Worker --> IngestAg & GapAg

    VivaAg <--> GemLive
    IngestAg & GapAg & MockAg & DriveAg --> GemFlash
    GemFlash -.->|"On HTTP 429"| GroqFB
    GroqFB -.->|"Offline / Strict DPDP Mode"| OllamaLoc
    IngestAg & GapAg -->|"POST /api/embed (768d)"| OllamaLoc

    VivaAg & MockAg <-->|"Submission + Hidden Tests"| J0
    IngestAg -->|"Read-Only Token"| GH & LC
    GapAg --> Boards
    MailGW --> DriveAg

    Sup & DetCore <--> RLS & PGV & Ckpt & Store
    Sup & DetCore -->|"Every Action Logged"| Audit
```

---

## 3. Component Responsibilities & Hosting Topology

| Component | Stack / Package | Runtime Role | ₹0 Demo / Prod Path |
|---|---|---|---|
| **Web Frontend** | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, `shadcn/ui`, Recharts, `@monaco-editor/react`, custom SVG `RadarChart`/`ConceptMap` | Role-scoped dashboards (`Student`, `Officer`, `Recruiter`, `University`), SSE timeline consumer, PCM WebAudio streamer, offline QR credential verifier | Local `pnpm dev` / Vercel Free Tier |
| **API & Agent Service** | Python 3.11, FastAPI, `langgraph==1.2.x`, `langgraph-checkpoint-postgres==3.2.x`, `psycopg[binary]`, `pydantic>=2.7` | JWT verification, LangGraph state machines, `interrupt()` pause/resume, SSE event bus, deterministic engines, VC signing (`PyJWT` + `cryptography`) | Local `uvicorn` / Render or Cloud Run Free Tier |
| **Database & Auth** | Supabase (PostgreSQL 16 + `pgvector` + GoTrue Auth + Realtime + Storage) | DB-level `tenant_id` RLS isolation, skill state triggers, hash-chained `audit_log`, LangGraph durable checkpoints | Supabase Free Tier |
| **Async Task Queue** | PostgreSQL `job_queue` (`FOR UPDATE SKIP LOCKED`) default; optional `arq` + Upstash Redis | Background GitHub repo diff mining, batch JD scraping, cohort risk batch refresh | Built into Supabase Postgres (`₹0`) |
| **Code Execution Sandbox** | Judge0 CE (`judge0/judge0:1.13.1` Docker Compose) | Executes Mock Drive Machine Test (`2 × 10 marks`) and Prove-It Viva live modification tasks against hidden test suites (Python, SQL/SQLite, C++, Java, JS) | Local Docker Compose (zero daily API cap) |
| **Taxonomy & VCs** | Seeded `ESCO v1.2` + `O*NET` + `NSQF` table; `Ed25519` (`EdDSA`) `vc+jwt` + `did:web` endpoint | Maps every skill and JD requirement to global/Indian standards; issues offline-verifiable Open Badges 3.0 credentials | Hosted via `GET /.well-known/did.json` |

---

## 4. End-to-End Request Flows for the 3 Core Journeys

### Journey A: GitHub Consent → Attribution Mining → Prove-It Viva → Verified Skill & VC

```mermaid
sequenceDiagram
    autonumber
    actor Stu as Student (Rahul)
    participant UI as Next.js Student UI
    participant API as FastAPI + LangGraph
    participant DB as Supabase (RLS + Audit)
    participant GH as GitHub API (Read-Only)
    participant Live as Gemini Live / Flash
    participant J0 as Judge0 Sandbox

    Stu->>UI: Grants DPDP Consent ("github_repo_read") + OAuth
    UI->>API: POST /api/v1/consents + OAuth callback
    API->>DB: Insert consents row + append audit_log (CONSENT_GRANTED)
    API->>GH: Fetch non-fork repos, authored commits & unified "+" diffs
    GH-->>API: Commits, touched_paths, manifest & AST/regex signals
    API->>DB: Upsert evidence_items + transition student_skills -> "evidence_linked"
    API-->>UI: SSE Timeline: "Found 14 authored commits in fastapi-order-service -> Python: Evidence-linked"

    Stu->>UI: Clicks "Prove It" on Python / FastAPI skill
    UI->>API: POST /api/v1/viva/start (skill_id)
    API->>DB: Select non-trivial student-authored function via git_blame_sha + compute commit_coherence
    API<<->>Live: Stream 2-min adaptive Viva on authored function (Zero-LLM Validator checks each turn)
    UI<<->>API: Bidirectional Audio / Text turns (2-3 repo-specific questions)

    API-->>UI: Unlock 8-min Live Modification Task in Monaco ("Add TTL cache to calculate_fare()")
    Stu->>UI: Submits modified code
    UI->>API: POST /api/v1/viva/{id}/submit-code
    API->>J0: Run submitted code against 4 hidden test cases
    J0-->>API: 4/4 Passed (time: 42ms)
    API->>DB: Compute confidence (walkthrough + Judge0 + commit_coherence) -> Update student_skills = "verified" (expires +365d)
    API->>DB: Sign Ed25519 Open Badges 3.0 vc+jwt -> Insert credentials + audit_log (SKILL_VERIFIED)
    API-->>UI: Render "Verified ✓" badge + Scannable Skill Passport QR
```

**Key Architectural Guarantees in Journey A:**
- **Group-Project Anti-Free-Riding:** `git_attribution_miner.py` ignores forked repos and restricts code/manifest signals strictly to `touched_paths` and `+` diff lines authored by the student's verified GitHub account.
- **Zero AI-Code Detectors:** Even if a student used Copilot while building the repo months ago, passing a live walkthrough of *why* their code works + modifying their own function against Judge0 hidden tests proves real comprehension fairly.
- **Instant Revocation:** If Rahul clicks **"Withdraw GitHub Access"** later, `consents.encrypted_oauth_token` is purged immediately and cached raw repo snippets are deleted while preserving audit integrity.

---

### Journey B: Mock Drive (3 Rounds) → Personal Report → Evidence-Creating Learning Path

```mermaid
sequenceDiagram
    autonumber
    actor Stu as Student (Rahul)
    participant UI as Next.js Mock Drive UI
    participant API as FastAPI + Mock Drive Graph
    participant J0 as Judge0 Sandbox
    participant LLM as Gemini 2.5 Flash (PII-Redacted)
    participant DB as Supabase (RLS + Audit)

    Stu->>UI: Picks Target Role ("Backend Developer") & starts Mock Drive
    UI->>API: POST /api/v1/mock-drives/start
    API->>DB: Stratified random sample: 30 unique Aptitude Qs + 2x10m Machine Qs (SQL + DSA)
    API-->>UI: Deliver Round 1 (30 Aptitude MCQs)

    Stu->>UI: Submits Round 1 -> Enters Round 2 (Monaco Machine Test: 2 Qs x 10 marks)
    Stu->>UI: Submits SQL + Python solutions
    UI->>API: POST /api/v1/mock-drives/{id}/machine-submit
    API->>J0: Execute against hidden test cases (partial marks per test case)
    J0-->>API: Q1 (Python Arrays): 9/10, Q2 (SQL Joins & Window Funcs): 3/10 -> Total 12/20

    Stu->>UI: Completes Round 3 (5-turn Adaptive Role Interview on Backend & DBs)
    UI->>API: POST /api/v1/mock-drives/{id}/finish
    API->>DB: Deterministic topic aggregator computes scores (Aptitude 21/30, Machine 12/20) & weak_topics ["SQL", "Problem Solving"]
    API->>LLM: Generate plain-language Personal Report + Learning Path tasks anchored to weak_topics & company gaps
    LLM-->>API: Structured JSON: Report + 2 SQL Judge0 Practice Sets + 1 Mini-Project spec
    API->>DB: Persist personal_report_json, learning_paths, learning_tasks + audit_log (MOCK_COMPLETED)
    API-->>UI: Show Personal Report + Learning Path ("Complete 2 SQL sets + 1 mini-project -> New Proof -> Retake")
```

**Key Architectural Guarantees in Journey B:**
- **Unique Exam Integrity:** Aptitude draws 30 stratified questions (`10 Quant + 10 Logical + 10 Role/Verbal`) per student using seeded exclusion against prior attempts so sitting side-by-side produces distinct papers.
- **Closed-Loop Proof Creation:** Completing a Learning Path SQL set in Judge0 or linking a mini-project PR creates a real `evidence_items` row that upgrades `SQL` from `claimed`/`observed` → `evidence_linked`/`verified`, directly shifting cohort heatmaps (`60% weak → 25% weak`).

---

### Journey C: Recruiter Email → Drive Autopilot → Deterministic Eligibility → Fairness Gate → Officer Approval

```mermaid
sequenceDiagram
    autonumber
    actor Rec as Recruiter / Simulated Inbox
    participant API as FastAPI + Drive Orchestrator Graph
    participant LLM as Gemini 2.5 Flash (Two-Pass JD Parser)
    participant Elig as Deterministic Eligibility Engine
    participant Fair as Four-Fifths Fairness Auditor
    participant DB as Supabase (RLS + Checkpoints + Audit)
    actor Off as T&P Officer

    Rec->>API: POST /api/v1/inbox/inbound-email (Raw JD email + preferred dates)
    API->>LLM: Pass 1: Extract structured JD, CTC, branch/CGPA/backlog rules & ESCO skills (fenced untrusted input)
    LLM-->>API: Draft Drive DTO + Draft Eligibility Rules JSON (v1)
    API->>DB: Deterministic Calendar Solver finds first clash-free slot across CSE/IT schedule
    API->>DB: Save LangGraph checkpoint & pause at interrupt() #1 ("confirm_drive_and_slot")
    API-->>Off: Realtime Alert in Officer Approval Queue + Glass-Box Timeline

    Off->>API: POST /api/v1/approvals/{id}/decide (Approves Slot + Rule v1)
    API->>DB: Resume Graph via Command(resume=...) -> Lock eligibility_rules v1 + audit_log (DRIVE_APPROVED)

    API->>Elig: Evaluate all 200 tenant students deterministically against Rule v1
    Elig->>DB: Bulk insert 200 eligibility_decisions (rule_version=1, inputs_snapshot, passed/failed clauses)

    API->>Fair: Audit eligible/shortlisted pool across Gender, Category, Branch (4/5ths threshold = 0.80)
    alt All Impact Ratios >= 0.80
        Fair->>DB: Save fairness_reports (PASS) -> Pause at interrupt() #2 ("release_shortlist_to_recruiter")
    else Any Impact Ratio < 0.80 (e.g., IT Branch or Female ratio = 0.71)
        Fair->>DB: Trigger FAIRNESS TRIPWIRE -> Save fairness_reports (HOLD) + root-cause clause attribution
        Fair->>DB: Pause at interrupt() #2 with mandatory disparity review banner
    end

    Off->>API: Reviews shortlist, reason codes & fairness report -> Approves release with signed note
    API->>DB: Resume Graph downstream node -> Update drive = "shortlist_released" + audit_log (SHORTLIST_RELEASED)
    API-->>Rec: Unlock Consented Evidence-Backed Shortlist in Recruiter Portal
```

**Key Architectural Guarantees in Journey C:**
- **Side-Effect Placement Rule (LangGraph Replay Safety):** Because `Command(resume=...)` replays the interrupted node from line 1, JD parsing and deterministic eligibility run in upstream nodes, `approval_gate` contains *only* `interrupt()`, and DB status publication + notifications execute strictly in the downstream node.
- **Zero-LLM Eligibility & Fairness:** If a student asks *"Why wasn't I shortlisted for FinStack Backend?"*, the UI renders the exact `eligibility_decisions` snapshot (`Rule v1 · Clause min_cgpa passed [8.1 >= 7.5] · Clause mandatory_verified_backend failed [PostgreSQL is 'claimed', requires 'verified']`) with a 1-click **Appeal** button.
