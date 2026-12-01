# 00 — Reference Repositories & Prior-Art Code Audit

*Audited on 1 Dec 2026 across `./references/` (shallow-cloned `--depth 1`, read-only).*

---

## 1. Clone & License Summary Matrix

Out of **16** target repositories (9 core + 6 added EdTech/career repos + 1 planning methodology skill), **14 cloned into `./references/`** (note: `study_Easy` cloned its `.git` object store cleanly while failing Windows NTFS worktree checkout on a trailing-space filename) and **2 failed** (`BackendNeuron/ai-interviewer` and `arasovic/gitwho` — deleted, renamed, or private on GitHub).

| # | Repository | Clone | Exact License | Copy/Reuse Legal? | Quality | Verdict |
|---|---|---|---|---|---|---|
| 1 | `langchain-ai/langgraph` | OK | **MIT** | Yes (install via PyPI) | 9.5/10 | **Runtime dependency** (`langgraph`, `langgraph-checkpoint-postgres`) |
| 2 | `shwetam19/hr-copilot` | OK | **NO LICENSE (All Rights Reserved)** | **NO** | 3.5/10 | **Reference only** (has runtime `KeyError` crash + zero HITL) |
| 3 | `Ajithbalakrishnan/LangGraph_Based_Resume_Screener` | OK | **Apache-2.0** | Yes (but broken) | 1.5/10 | **Discard** (zero LangGraph code; crashes on upload) |
| 4 | `BackendNeuron/ai-interviewer` | **FAILED** | N/A (404 / Private) | N/A | N/A | **Skipped** (dead/private repo URL) |
| 5 | `andidev30/clair-ai` | OK | **MIT** | **Yes** (with attribution) | 8.0/10 | **Cherry-pick voice/WebAudio modules** (`ai/main.py`, `useAudioStream.ts`) |
| 6 | `arasovic/gitwho` | **FAILED** | N/A (404 / Private) | N/A | N/A | **Skipped** (dead/private repo URL) |
| 7 | `COSC-499-W2025/capstone-project-team-1` | OK | **NO LICENSE (All Rights Reserved)** | **NO** | 7.0/10 | **Clean-room pattern study only** (user-scoped git-diff attribution) |
| 8 | `schroedinger-hat/certo` | OK | **AGPL-3.0 (FLAGGED)** | **NO (Network Copyleft)** | 7.5 Ops / 4.0 Crypto | **Clean-room study only** (AGPL poison pill + broken W3C VC proof check) |
| 9 | `HacktopiaTnp/hackto` | OK | **DEFECTIVE** (No `LICENSE` file; README says "MIT") | **Unsafe / No** | 2.5/10 | **Domain checklist only** (90% fake in-memory arrays, 0 Prisma models) |
| 10 | `pqthangv/AutoInternshipClaude` | OK | **MIT** | **Yes** (with attribution) | 6.5/10 | **Borrow specific Python verifiers** (`check_resume.py`, `ats_check.py`, ATS fetchers) |
| 11 | `career-ops-hq/career-ops` | OK | **MIT** (+ `TRADEMARK.md` on name) | **Yes** (code is MIT; use own brand) | 9.0/10 | **Borrow specific logic/prompts** (India fresher rules, 2-pass JD eval, GitHub proof) |
| 12 | `naimulRakib/study_Easy` | Git DB OK (NTFS fail) | **NO LICENSE** + **AGPLv3 `iText` (FLAGGED)** | **NO** | 2.0/10 | **Discard** (JavaFX desktop app, leaked live keys, AI-detector evasion tool) |
| 13 | `eiki-tomobe/EduAgent` | OK | **STRICT `All Rights Reserved` (`ADR-033`)** | **NO (MIT revoked)** | 9.0/10 | **Clean-room architecture study only** (zero-LLM validator node, AST HITL tests) |
| 14 | `Omkarop0808/SAHAYA.AI` *(First-Party)* | OK | **1st-Party Team Owned** (0 GPL deps; skip `gsap`) | **YES (Our Own Code)** | 7.0/10 | **Port battle-tested UI/Voice/Monaco/Gemini-cascade modules** (saves 12–18h) |
| 15 | `alexyc9381/court-skill` *(Planning Skill)* | OK | **MIT** | Yes (used for planning trial) | 8.5/10 | **Used in Step 3** to put our differentiators & architecture on adversarial jury trial |
| 16 | `swapnilsubhashpatil/MasterG` | OK | **MIT** | **Yes** (with attribution) | 7.5/10 | **Borrow Hybrid Offline/Ollama Router, `ViewerRouter.tsx` & In-App Benchmarks UX** |

---

## 2. Plain Verdict: Fork a Base vs. Build from Scratch?

**Build from scratch. Do NOT fork any repository as a base.**

Your instinct in `QUASAR_EdTech_Research.md` holds up completely under source-code inspection—and the evidence is even stronger than "none covers >10% of the PS":
1. **Legal landmines eliminate 4 repos immediately:** `certo` is strictly **AGPL-3.0** (network copyleft); `capstone-project-team-1` and `hr-copilot` have **no license** (All Rights Reserved under default copyright); `hackto` lacks a `LICENSE` file.
2. **Architectural mismatch eliminates the 3 strongest MIT repos as bases:**
   - `career-ops` (`v1.40.0`) is an awesome engineering artifact (2,002 test files), but its core architectural law is **"local Markdown files on one user's disk are canonical"** (`127.0.0.1` loopback UI, zero auth, zero Postgres/RLS, 1-candidate-to-N-jobs topology). Retrofitting multi-tenant college isolation, officer approval queues, and M-students-to-N-drives onto flat Markdown files would take longer than building cleanly on Supabase + FastAPI + LangGraph.
   - `clair-ai` couples its backend to **Go 1.25 (Fiber) + MongoDB + Google ADK** with in-memory session dicts.
   - `AutoInternshipClaude` is a local Claude Desktop Cowork skill + Chrome extension backed by `tracker.xlsx`—and philosophically **adversarial** to a T&P platform (it instructs the agent to inflate skill self-ratings and bypass graduation-year cutoffs).
3. **High-leverage selective reuse (what we SHOULD borrow legally under MIT):**
   - Install `langgraph` + `langgraph-checkpoint-postgres` directly from PyPI.
   - Port/adapt **Gemini Live WebSocket audio gating + PCM WebAudio streaming** from `clair-ai` (`MIT`) for our **Prove-It Viva Agent**.
   - Port **zero-LLM resume fact-checking & ATS linting** from `AutoInternshipClaude` (`MIT`) so our one-click student resumes never hallucinate metrics or skills.
   - Port **Two-Pass JD requirement extraction, India campus/fresher domain heuristics, ATS JSON providers (Darwinbox/Eightfold/Greenhouse/Lever/Ashby), and GitHub fork-ignoring skill proof tiers** from `career-ops` (`MIT`) into Python/FastAPI.

---

## 3. Repository Notes (Core 9 from `AGENT_PROMPT.md`)

### 3.1 `langchain-ai/langgraph` (`./references/langgraph`)
- **What it solves:** Low-level durable execution runtime (`v1.2.24`) for stateful, multi-actor Python agent graphs with superstep state reducers, streaming (`values`, `updates`, `messages`, `custom`), parallel map-reduce (`Send`), human-in-the-loop pause/resume (`interrupt()`), and Postgres checkpointing (`langgraph-checkpoint-postgres==3.2.1`).
- **One pattern worth reusing:** Native `StateGraph` routing via `Command(goto=..., update=...)` + typed `interrupt(payload, response_schema=PydanticModel)` (`libs/langgraph/langgraph/types.py`) backed by `AsyncPostgresSaver` (`libs/checkpoint-postgres/langgraph/checkpoint/postgres/aio.py` with mandatory `autocommit=True, row_factory=dict_row, prepare_threshold=0` for Supabase/PgBouncer compatibility).
- **Weakness / caveats:** High-level wrappers (`langgraph-supervisor`, `prebuilt` `create_react_agent`) are officially marked **maintenance-only** in `AGENTS.md`—we should write explicit `StateGraph` nodes + `Command` edges rather than importing `langgraph-supervisor`. Also, resuming an `interrupt()` **replays the paused node from line 1**, so side effects (DB writes, emails) must sit in a downstream node, never above `interrupt()`.
- **Licence:** **MIT License** (`LICENSE`, `libs/*/LICENSE`). Safe to install via PyPI (`uv add langgraph langgraph-checkpoint-postgres "psycopg[binary]"`).

### 3.2 `shwetam19/hr-copilot` (`./references/hr-copilot`)
- **What it solves:** Toy 6-node LangGraph + Streamlit batch pipeline (`JDAnalyzer → ResumeParser → CandidateRanker → EmailGenerator → CalendarAgent → NotifierAgent`) that parses PDF resumes with `pdfplumber` + Gemini, scores them 0–100, books Google Calendar slots, and posts to Slack.
- **One pattern worth reusing:** Two-stage JSON normalization (structuring both JD and candidate profile into strict Pydantic schemas before scoring) with a flat `WorkflowState` `TypedDict` (`orchestrator/state/context.py`).
- **Weakness:** Crashes deterministically with `KeyError: 'calendars'` whenever zero candidates score `>= 75` (`orchestrator/graph/nodes.py`), mutates state dicts in place, ranks candidates via an opaque LLM score (violating the PS), and executes live Google Calendar + Slack side effects with **zero human-in-the-loop `interrupt()`**.
- **Licence:** **NO LICENSE — All Rights Reserved.** Do **not** copy any code.

### 3.3 `Ajithbalakrishnan/LangGraph_Based_Resume_Screener` (`./references/LangGraph_Based_Resume_Screener`)
- **What it solves:** Intended as a Streamlit RAG resume screener over ChromaDB; in reality, **contains zero LangGraph code anywhere** (`README.md` line 34 literally states: ``LangGraph - LLM agent integration (Yet to be implemented)``).
- **One pattern worth reusing:** Conceptual idea in `src/main.py` of normalizing messy candidate text into standardized facets (`experience`, `technical_skills`, `education`) prior to vector embedding so JD similarity search doesn't match formatting boilerplate.
- **Weakness:** Completely broken abandonware—missing `requirements.txt`/`environment.yml`, calls removed `PyPDF2.PdfFileReader` APIs, passes invalid OpenAI message roles causing immediate `AttributeError`, and commits binary ChromaDB/pickle files to git.
- **Licence:** **Apache-2.0** (`LICENSE`), though zero code is worth salvaging.

### 3.4 `BackendNeuron/ai-interviewer` *(Clone Failed — Skipped)*
- **Status:** `git clone` failed (`Repository not found` / private or deleted on GitHub). Covered cleanly by `clair-ai` (voice/live coding) + `capstone-project-team-1` (repo-diff analysis).

### 3.5 `andidev30/clair-ai` (`./references/clair-ai`)
- **What it solves:** Real-time autonomous voice + in-browser Monaco coding interviewer powered by Gemini Live native audio (`gemini-2.5-flash-preview-native-audio-dialog`) and 1 FPS screen vision.
- **One pattern worth reusing:** `GatedLiveRequestQueue` + auto-reconnect transcript injection in `ai/main.py` (lines 29–59, 498–580, 690–736) paired with gapless 24kHz PCM playback in `ui/src/hooks/useAudioStream.ts`—prevents Gemini Live WebSocket `1008` protocol crashes when tool calls overlap with mic audio frames.
- **Weakness:** Backend is Go (Fiber) + MongoDB + Google ADK with process-local in-memory session dicts (`_session_states`), has **no Judge0 code execution** behind Monaco (LLM only watches the screen), and includes screen-based AI-tool detection (we must **exclude** AI-code-detection penalties to obey the PS's anti-AI-detector rule, replacing passive watching with Judge0 hidden tests + repo-commit viva).
- **Licence:** **MIT License** (`LICENSE`). Safe to adapt `ai/main.py` audio-gating logic and `ui/src/hooks/useAudioStream.ts` with MIT notice.

### 3.6 `arasovic/gitwho` *(Clone Failed — Skipped)*
- **Status:** `git clone` failed (`Repository not found` / private or deleted on GitHub). Covered by `capstone-project-team-1` and `career-ops/skill-proof-core.mjs`.

### 3.7 `COSC-499-W2025/capstone-project-team-1` (`./references/capstone-project-team-1`)
- **What it solves:** UBC Okanagan capstone **"Artifact Miner"** (`src/artifactminer/`)—extracts deterministic, user-attributed skills and deduplicated project evidence from Git repositories without LLM calls, then uses a local `llama.cpp` model only for prose summarization.
- **One pattern worth reusing:** **Collaborative user-scoped git attribution** (`src/artifactminer/skills/user_profile.py` + `skill_extractor.py` + `evidence/orchestrator.py`): detects multi-author repos and restricts manifest, infrastructure, and code-pattern extraction strictly to `touched_paths` and unified-diff `+` lines authored by the student—solving group-project free-riding at zero LLM token cost.
- **Weakness:** Single-user localhost SQLite architecture (`Consent.id == 1`), synchronous `git` CLI subprocesses inside `async def` FastAPI routes, naive substring matching on manifests instead of structured lockfile parsing, and spoofable raw `git log --author` email matching unless paired with verified GitHub OAuth account/commit APIs.
- **Licence:** **NO LICENSE — All Rights Reserved** (6 named student authors, no `LICENSE` file or `pyproject.toml` license key). **Clean-room architectural inspiration only; copy zero code.**

### 3.8 `schroedinger-hat/certo` (`./references/certo`)
- **What it solves:** Digital badge issuance & verification platform targeting Open Badges 3.0 (`OpenBadgeCredential`) and W3C Verifiable Credentials v2 with Ed25519 keys.
- **One pattern worth reusing:** Clean architectural separation in `src/backend/src/utils/signing-key-provider.ts` + `key-encryption.ts` + `did-web.ts`: per-tenant `Ed25519` keypairs encrypted at rest with `AES-256-GCM` (`iv || authTag || ciphertext`) in a route-less table, paired with public JWK discovery via `/.well-known/did.json` (`did:web`).
- **Weakness:** **Severe cryptographic & spec bugs uncovered in `credential.ts` and `verification.ts`:** (1) signs the internal Strapi DTO (`{ credentialId, achievement: 1, ... }`) as a compact JWT instead of signing the OBv3 JSON-LD payload or issuing a spec-compliant `vc+jwt`; (2) `verifyProof()` only checks `jwtVerify(proof.jws, publicKey)` **without verifying that the JWT claims match the outer credential JSON**, allowing trivial proof transplantation onto forged badges; (3) stores `StatusList2021` revocations as a CSV string instead of a compressed bitstring. Also tightly coupled to Strapi 5 + Nuxt 4.
- **Licence:** **AGPL-3.0 (FLAGGED — DO NOT COPY CODE).** Confirmed in `LICENSE`, `README.md`, and `sdk/package.json`. Re-implement OBv3 `vc+jwt` (EdDSA / Ed25519 via Python `PyJWT` + `cryptography`) cleanly from the IMS Global Open Badges 3.0 spec.

### 3.9 `HacktopiaTnp/hackto` (`./references/hackto`)
- **What it solves:** Prototype UI/API for an Indian engineering college Training & Placement (T&P) portal (student dossiers, JAFs, drives, one-offer policy, blacklists, resume books, OA coding rooms).
- **One pattern worth reusing:** **Indian T&P policy & student-dossier domain taxonomy** (`backend/src/modules/one-offer-policy/`, `placement-policies/`, `blacklist/`, and the 26-section Haveloc-style student dossier in `frontend/src/app/components/StudentProfile.tsx`): **One-Offer Lock**, **1.5x CTC Dream-Tier Upgrade Appeals**, **Active Backlog Gating**, and **No-Show / Offer-Reneging Blacklist Appeals**.
- **Weakness:** Classic hackathon "Potemkin village"—18 of 22 backend modules mutate hardcoded in-memory JS arrays (`prisma/schema.prisma` has **0 models**), `StudentProfile.tsx` is 1,352 lines of static hardcoded JSX, multi-tenant RLS is broken (`BaseRepository.ts` never executes `SET LOCAL app.current_tenant_id`), `/api/v1/*` routes have zero auth middleware mounted, client-side ATS weights sum to `130%`, and a private SSL key (`certs/key.pem`) is committed to git.
- **Licence:** **DEFECTIVE / AMBIGUOUS** (no `LICENSE` file anywhere; `README.md` L290 only prints the bare words `"MIT License"`). Treat strictly as a UX/domain feature checklist; copy zero code.

---

## 4. Deep Dive: `AutoInternshipClaude` & `career-ops`

### 4.1 `pqthangv/AutoInternshipClaude` (`./references/AutoInternshipClaude`)

#### A. What It Does
A **single-student, high-volume US internship application automation kit** ("400 applications in 4 days") consisting of two Claude Cowork / Claude Code skills (`internship-application/` and `internship-tracker/`) plus a Manifest V3 Chrome Extension (`autointernship/`):
1. **Queue Discovery (`find_internships.py`):** Pulls US Summer 2027 GitHub internship lists (`SimplifyJobs`, `speedyapply`, `vanshb03`), deduplicates against `tracker.xlsx`, caps applications at 2/company/day, and writes `jobs.txt`.
2. **Zero-Browser ATS Fetcher & Regex Screener (`fetch_posting.py`):** Fetches structured JDs + application questions directly from 15+ ATS JSON/HTML endpoints (Greenhouse, Ashby, Lever, Workday, SmartRecruiters, Rippling, iCIMS, Oracle Cloud, etc.) and runs deterministic sentence-level regex screening (`skip` / `check` / `ok` with verbatim quotes).
3. **3-Pass LaTeX/DOCX Resume Tailoring + Deterministic Fact-Check (`check_tailored.py`):** Compiles `.tex`/`.docx` resumes and runs zero-LLM verification (`check_resume.py`, `compare_bullets.py`, `ats_check.py`) to catch hallucinated numbers, invented tech terms, dropped contact hyperlinks, >1-page overflow, and ATS parsing defects.
4. **Hybrid Browser Autofill (`autointernship/autofill.js`):** Chrome extension deterministically fills standard ATS inputs from `chrome.storage.local`, outlines unfilled custom inputs in amber, and hands off to Claude-in-Chrome to complete open-ended questions and log to `tracker.xlsx`.

#### B. PS Requirement Coverage Mapping (`AutoInternshipClaude`)
Covers **~8% of the EdTech PS** (strictly narrow sub-parts of 3 requirements, while actively violating 4 core governance requirements):

| PS Requirement | Coverage | Specific Notes |
|---|---|---|
| **Student: Student Skill Profile (1-click Resume)** | **Partial** | Strong 1-page PDF compilation + zero-hallucination fact-checking (`check_resume.py`, `ats_check.py`), but reads static `master.tex`/`profile.json` rather than a dynamic evidence graph. |
| **Admin: Industry Skill-Gap Profiler Agent (JD Ingestion)** | **Partial** | `fetch_posting.py` cleanly ingests JDs across 15+ ATS APIs without headless browsers, though it computes individual keyword diffs rather than cohort-wide rising-skill trends. |
| **Student: My Drives + Eligibility** | **Partial / Inverted** | `fetch_posting.py::screen()` extracts verbatim eligibility quotes, **but** `SKILL.md:91` & `autofill.js` intentionally bypass graduation-year and eligibility cutoffs. |
| **Core: Evidence-Gated Verification** | **None (Violates)** | Trusts student claims blindly; `filling.md:84` instructs the agent to pick the *highest* self-rating for listed skills and *middle* rating for skills the student lacks. |
| **Core: Multi-Tenancy, RLS, Officer HITL, Fairness, Mock Drive, Learning Paths, Audit Log, VCs** | **0%** | Single-user local folder (`tracker.xlsx` + `profile.json`); no database, no college/officer roles, no assessments, no credentials. |

#### C. Tech Stack & Fit with Ours (`Next.js 15 + FastAPI + LangGraph + Supabase`)
- **Its Stack:** Python 3 stdlib + `openpyxl`/`pypdf`/`pdfplumber` CLI scripts, Vanilla JS Chrome Extension (MV3), LaTeX (`pdflatex`/`tectonic`), Poppler CLI, Markdown prompts orchestrated externally by paid Claude Desktop / Claude-in-Chrome.
- **Stack Fit: ~5% (Python language only).** Zero Next.js, zero FastAPI, zero LangGraph, zero Supabase/Postgres, zero Gemini. However, its standalone pure-Python scripts (`check_resume.py`, `ats_check.py`, `fetch_posting.py`) drop cleanly into a Python FastAPI service as utility modules.

#### D. Code Quality & Does It Actually Run?
- **Code Quality (6.5/10):** Battle-tested against real ATS edge cases (Workday 403 payloads, XeTeX `fi/fl` ligature bugs, iCIMS iframe traps), **but** monolithic procedural scripts (`fetch_posting.py` is 2,129 LOC; `autofill.js` is 1,818 LOC), **0 tests**, **0 type hints**, no `pyproject.toml`/`requirements.txt`, and byte-for-byte duplicated scripts across folders.
- **Does it run on our machine (`c:\dev\quosar`)?**
  - **Partially runs out-of-the-box:** `find_internships.py`, `fetch_posting.py`, `compare_bullets.py`, and `tracker.py` run immediately on local `Python 3.11.0` (`openpyxl` is installed), and `autointernship/` loads unpacked in Chrome.
  - **Breaks on resume build & full loop:** `build_resume.py` exits with code `3` because neither `tectonic` nor `pdflatex` is installed locally; `pypdf` and `pdfplumber` are missing; and the end-to-end agent requires paid Claude Desktop Cowork + Claude-in-Chrome.

#### E. Licence & Legal Reusability
- **MIT License** (`LICENSE`, `Copyright (c) 2026 Thang Phung`). **100% legally reusable** in our hackathon codebase—just preserve the MIT copyright header in any adapted utility file.

#### F. Verdict: Borrow Specific Parts Only
- **Do NOT use as a base.**
- **Borrow / adapt these exact files into our FastAPI backend:**
  1. `internship-application/scripts/check_resume.py` (185 LOC) — deterministic anti-hallucination gate verifying that our AI-tailored student resumes introduce zero invented metrics (`new_numbers`) or unverified skills (`new_terms`) beyond the student's Verified Skill Profile.
  2. `internship-application/scripts/ats_check.py` — fast Python ATS check (ligatures, run-together words, 3-way JD keyword coverage).
  3. `internship-application/scripts/fetch_posting.py` (L227–795 ATS JSON fetchers) — lightweight Python JD scrapers to seed/feed our **Industry Skill-Gap Profiler Agent**.
  4. `internship-application/references/tailoring.md` — anti-scope-inflation prompt rules (`"contributed to"` != `"led"`).

---

### 4.2 `career-ops-hq/career-ops` (`./references/career-ops`)

#### A. What It Does
A **production-grade, local-first AI job-search operating system (`v1.40.0`, 800+ contributors)** combining:
1. **Multi-CLI Agent Modes & Headless Gemini Runners:** 55 Markdown workflow modes (`modes/*.md`) + 22 country layers—**including a dedicated India market layer (`modes/in/`)**—plus headless Node Gemini evaluators (`gemini-eval.mjs`, `batch-evaluate-gemini.mjs`).
2. **161-Provider Zero-Token ATS Scanner (`scan.mjs`, `providers/*.mjs`):** Queries Greenhouse, Ashby, Lever, Workday, **Darwinbox**, **Eightfold**, SmartRecruiters, etc. with SSRF guards, liveness checks (`check-liveness.mjs`), and ghost-job repost detection (`detect-reposts.mjs`).
3. **Two-Pass A–H Evaluation & Evidence Verification:** Evaluates JDs in two strict passes (Pass 1 extracts JD requirement importance `critical..low_signal` and evidence tier `stated|structural|inferred` *before* loading candidate data; Pass 2 maps candidate proof), runs zero-LLM GitHub skill verification (`skill-proof-core.mjs`, `github-evidence.mjs`), checks claim provenance (`verify-cv-facts.mjs`, `story-provenance-check.mjs`), tracks JD edits (`role-change-radar.mjs`), and renders tailored CVs via Playwright/LaTeX without ever auto-submitting forms.
4. **Local Next.js 16 Dashboard (`web/`) & Go TUI (`dashboard/`):** Reads/writes canonical Markdown files (`data/applications.md`, `data/pipeline.md`, `reports/*.md`) indexed into local `node:sqlite`.

#### B. PS Requirement Coverage Mapping (`career-ops`)
Covers **~22–25% of the EdTech PS at the single-student component level**, while covering **0% of multi-tenant institutional, assessment, and T&P governance infrastructure**:

| PS Requirement | Coverage | Specific Notes |
|---|---|---|
| **Student: Skill Proof Check & Safe Code Import** | **Partial (Strong logic)** | `skill-proof-core.mjs`, `github-evidence.mjs`, and `evidence-freshness.mjs` classify GitHub repo proof into `STRONG` / `PARTIAL` / `NO EVIDENCE` (ignoring forks & `node_modules`) and track freshness—directly maps to `Observed` vs `Evidence-linked` states, though lacks live viva/modification verification and 5-state DB lifecycle. |
| **Student: Target Companies + Skill Gap** | **Strong (1-to-N)** | `modes/oferta.md` (Two-Pass A–H rubric) + `jd-skill-gap.mjs` compute explainable company fit, verbatim gap analysis, and confidence levels (`High|Medium|Low`). |
| **Student: Student Skill Profile (1-click Resume)** | **Partial** | `generate-pdf.mjs` + `verify-cv-facts.mjs` + `story-provenance-check.mjs` generate clean, fact-checked resumes, though anchored to self-authored `cv.md` rather than registrar/verified DB records. |
| **Student: My Privacy + Consent** | **Partial** | `lib/pii-interceptor.mjs` & `lib/privacy-guard.mjs` strip PII before outbound LLM calls; lacks DPDP consent ledger, parental/under-18 rules, and OAuth revocation UI. |
| **Admin: Industry Skill-Gap Profiler Agent** | **Partial (Strong ingestion)** | 161 ATS fetchers (`providers/*.mjs` including Indian enterprise ATS **Darwinbox** & **Eightfold**) + `skill-extract.mjs` solve live JD ingestion; lacks cohort aggregation against batch verified skills. |
| **Admin: Eligibility Rules & India Campus Rules** | **Domain rules only** | `modes/in/_shared.md` & `modes/in/offer.md` codify Indian fresher rules (batch year, 10th/12th/CGPA, `"no active backlogs"`, circuital branch gates, CTC vs in-hand LPA, service bonds), **but** evaluate them via LLM prompt rather than a deterministic versioned rule engine. |
| **Admin: Fairness Check & Explainability** | **Partial (JD-side only)** | `modes/oferta-signals/*` + `templates/protected-grounds.yml` flag biased/fee-scam JDs with verbatim quotes, and scores include plain-language confidence—but lacks **cohort selection four-fifths impact-ratio auditing**. |
| **Student: Mock Drive (Aptitude + Machine Test + Viva) & Learning Path** | **0%** | No aptitude engine, no Judge0 coding test, no voice interview, no task-based learning path generator. |
| **Admin: Multi-Tenancy (RLS), Cohort Heatmap, Predictive Risk ML, Bulk Mail, Drive Calendar/Email Autopilot, Recruiter Search, Officer HITL Queue, Open Badges 3.0 / W3C VC, Hash-Chained Audit, NAAC/NIRF Export** | **0%** | Strictly single-user local Markdown files on `127.0.0.1` with zero auth, zero database tables, and zero T&P officer or recruiter personas. |

#### C. Tech Stack & Fit with Ours (`Next.js 15 + FastAPI + LangGraph + Supabase`)
- **Its Stack:** Node.js ESM (`*.mjs`, Node >=22.13), `node:sqlite`, `@google/generative-ai`, Playwright, Go `1.26` Bubbletea TUI (`dashboard/`), and **Next.js 16.4 (App Router) + React 19 + TypeScript + Tailwind v4** (`web/`).
- **Stack Fit: ~35–40%.**
  - **Fits:** Next.js App Router + React 19 + Tailwind UI patterns (`web/`) and Gemini Flash prompt-budgeting/backoff patterns (`gemini-eval.mjs`, `lib/context-budget.mjs`).
  - **Mismatches:** 100% of backend/agent logic is Node `.mjs` scripts over flat Markdown files—zero Python, zero FastAPI, zero LangGraph, zero Supabase/Postgres/RLS.

#### D. Code Quality & Does It Actually Run?
- **Code Quality (9.0/10):** Exceptionally high—**2,002 automated test files** (`1,561` core + `441` web), strict pure-core vs I/O separation (`skill-proof-core.mjs` vs `skill-proof.mjs`), SSRF guards across all 161 scrapers, prompt-injection isolation wrappers for untrusted JDs, and outbound PII interception.
- **Does it run on our machine (`c:\dev\quosar`)?**
  - **Not before `npm install`:** `node_modules` is absent in the shallow clone (`node doctor.mjs` cleanly reports missing dependencies).
  - **Runs cleanly after install:** Local `Node v24.20.0` meets `^22.13.0 || >=23.4.0` (including native `node:sqlite`). Running `npm install`, setting `GEMINI_API_KEY`, and initializing `cv.md` + `config/profile.yml` enables the scanner, Gemini evaluator, verifiers, test suite, and Next.js `web/` app on Windows. *(Two optional pieces fail without extra tools: `dashboard/` requires Go `1.26.0` vs local `1.23.12`, and `github-evidence.mjs` requires authenticated `gh` CLI.)*

#### E. Licence & Legal Reusability
- **Code is MIT License** (`LICENSE` + `package.json`, `Copyright (c) 2026 Santiago Fernández de Valderrama`).
- **Trademark Caveat (`TRADEMARK.md`):** The name/logo `"career-ops"` is reserved—we **can freely copy, port, and modify any code/prompts under MIT**, provided we keep the MIT copyright notice in adapted files and use our own project name (never branding it `"career-ops"` or `"Powered by career-ops"`).

#### F. Verdict: Borrow Specific Parts (Port to Python / Next.js 15), Do NOT Use as Base
- **Do NOT use as a base** (fighting its "local Markdown files are canonical, zero auth, single-candidate" architecture would cripple a multi-tenant Supabase + LangGraph platform).
- **Borrow / port these exact high-value files (with MIT attribution):**
  1. `skill-proof-core.mjs` & `github-evidence.mjs` → Port heuristics to Python for our deterministic **Skill Verification Agent** (`Observed` vs `Evidence-linked` gating: ignoring forks/`node_modules`, distinguishing `STRONG` code/config corroboration from `PARTIAL` README/manifest-only mentions, verifying authored commits/PRs).
  2. `modes/oferta.md` & `modes/_shared.md` → Adapt the **Two-Pass anti-bias JD evaluation prompt** (extracting JD requirement importance + evidence tier *before* loading student profile, plus untrusted-JD prompt-injection fencing).
  3. `modes/in/_shared.md` & `modes/in/offer.md` → Seed our **India Campus Eligibility & JD Parser** with its Indian fresher domain rules (batch cutoffs, CGPA/10th/12th, active backlogs, circuital branch mappings, CTC vs fixed/in-hand LPA & bond detection).
  4. `verify-cv-facts.mjs` & `story-provenance-check.mjs` → Adapt anti-conflation rules (`"used X"` != `"built X"`, durable `unconfirmed` claim states) for student profile & resume generation.
  5. `providers/darwinbox.mjs`, `providers/eightfold.mjs`, `providers/greenhouse.mjs`, `providers/lever.mjs`, `providers/ashby.mjs` → Port JSON endpoint specs + SSRF guards to Python `httpx` for our **Industry Skill-Gap Profiler Agent** (Darwinbox and Eightfold are huge in Indian campus/enterprise hiring).
  6. `lib/pii-interceptor.mjs` → Port regex PII redaction middleware into our FastAPI Gemini wrapper for **DPDP Act 2023 purpose-limitation compliance**.
  7. `role-change-radar.mjs` → Reuse the immutable-baseline diffing concept so T&P officers get alerted if a company edits JD eligibility/CTC mid-drive.

---

### 4.3 `naimulRakib/study_Easy` (`./references/study_Easy`)

#### A. What It Does
Internally named **Scholar Grid** (`com.scholar.*`)—a monolithic **Java 21 + JavaFX 21 desktop client** with an embedded Spring Boot 3.4 context (`port 8080`) combining local PDF RAG (`PDFBox` + `SQLiteVectorStore` + Ollama/OpenRouter), Pomodoro study rooms, campus group chat, a competitive-programming handle tracker (`ECAService.java` fetching public counts from LeetCode GraphQL, Codeforces REST, GitHub REST, and Devpost HTML), and a 6-stage Groq DSA problem solver (`PluginResourceController.java`) that includes **"Stage 4: Humanize"**—an AI-detection-evasion code rewriter.

#### B. PS Requirement Coverage Mapping (`study_Easy`)
Covers **~5–8% adjacent metadata only** (`0%` institutional placement workflows, and actively **violates** integrity & RLS rules):
- **Student Skill Profile (~15%):** Fetches raw solved counts from LeetCode/Codeforces/GitHub into `eca_platform_stats`, with zero taxonomy, skill verification, or resume generation.
- **Personal Learning Path (~10%):** One-shot OpenRouter prompt generating static competitive-programming markdown checklists.
- **Skill Proof Check / Multi-Tenant RLS / Mock Drive / Drives / Eligibility / Fairness / VCs / Audit:** **0%.** Worse, `db/008_channel_isolation.sql` uses nullable `channel_id` with **zero Postgres RLS**, `application.properties` embeds Supabase's `service_role` secret directly inside the desktop client, and its "Humanize" tool disguises AI-written code.

#### C. Tech Stack & Fit (`~20%` — DB/API vendor overlap only, `0%` code fit)
- **Its Stack:** Java 21, JavaFX 21 (FXML), Spring Boot 3.4, Gradle 9.4 + conflicting Maven `pom.xml`, Supabase JDBC/REST + SQLite, Ollama + Groq + OpenRouter + `langchain4j-google-ai-gemini`.
- **Fit:** Incompatible with `Next.js 15 + FastAPI + LangGraph`.

#### D. Code Quality & Does It Actually Run?
- **Quality (2.0/10):** Hard-fails `git checkout` on Windows NTFS because `CalendarController.java ` (trailing space!) is committed in `src/` and `bin/`; commits `.gradle/`, `bin/`, `build/`, `target/`, `.bak` files, a non-existent `server/` instruction in README, static mutable `AuthService.CURRENT_USER_ID`, **1 test file** across 134 classes, and **leaks live plaintext Supabase `service_role` & Postgres passwords in git**.
- **Runs?** **No** on Windows out-of-the-box without sparse-checkout surgery + JavaFX SDK 21 + `.env` keys.

#### E. Licence & Verdict
- **Licence:** **NO LICENSE (All Rights Reserved)** + bundles **AGPLv3** `com.itextpdf:itext7-core` & `html2pdf` (**FLAGGED**).
- **Verdict:** **DISCARD COMPLETELY.** Copy zero code and never touch its leaked credentials. (Only standard public `leetcode.com/graphql` `matchedUser` schema knowledge is relevant, implemented cleanly from scratch in Python.)

---

### 4.4 `eiki-tomobe/EduAgent` (`./references/EduAgent`)

#### A. What It Does
An unmodified re-upload of `francisnguyenanh/EduAgent`—a two-tier **K-12/humanities classroom Socratic essay-debate coach & teacher digest system** built on **Python 3.11 + FastAPI + Google ADK2 (`google-adk>=2.3.0`) + Vertex AI (`gemini-3.5-flash` / `gemma-4`) + Firestore + Cloud Pub/Sub**:
- **Tier 1 (`tier1_pipeline.py`):** Dual-model handwriting OCR check (`Gemini` vs `Gemma 4` similarity gate), prompt-injection sanitizer, deterministic Socratic persona router (`The Skeptic`, `The Devil's Advocate`, etc.), 3-turn debate loop with **zero-LLM regex turn validator** (`validator.py`), 4-axis essay reasoning scorer + OLS slope/volatility tracker (`student_profile.py`), and post-debate reflection check.
- **Tier 2 (`aggregator/`):** Pub/Sub OIDC webhook → Firestore idempotency + 120s class debounce → **100% deterministic `priority_engine.py`** clustering class-wide logical fallacies and ranking students needing teacher help → Gemini 15-min mini-lesson digest → **compose-only Gmail draft** (enforced by an AST test `test_gmail_mcp_never_sends.py`).

#### B. PS Requirement Coverage Mapping (`EduAgent`)
Covers **~12% architectural/conceptual patterns only** (`0%` placement, coding, drives, JDs, or credentials—wrong domain):
- **Cohort Heatmap / Predictive Priority (~25% conceptual):** `aggregator/priority_engine.py` demonstrates clean, zero-LLM cohort weakness clustering and explainable student priority ranking.
- **AI Helps, Human Decides (~25% pattern):** Dual human gates (OCR text confirmation + compose-only Gmail teacher draft verified by AST tests).
- **Privacy (~25% docs/TTL):** Strong STRIDE threat model, PII stripped before LLM calls, 24h Firestore session TTL.
- **All Campus Placement, Repo Verification, Mock Drive (Aptitude/Judge0), Eligibility, Fairness 4/5ths, Supabase RLS, VCs, Hash Audit:** **0%.**

#### C. Tech Stack & Fit (`~35%`)
- **Its Stack:** Python 3.11 + **FastAPI** + Pydantic v2 + Tenacity + **`google-genai` SDK**, paired with Google ADK2 + Firestore + Pub/Sub + a 1,383-line embedded Vanilla HTML string (`demo_page.py`).
- **Fit:** FastAPI + Pydantic + `google-genai` match; ADK2, Firestore, Pub/Sub, and inline Vanilla HTML mismatch our `Next.js 15 + LangGraph + Supabase` stack.

#### D. Code Quality & Does It Actually Run?
- **Quality (9.0/10):** Exemplary engineering—**357 unit tests (`88%` coverage)**, **50 sabotage-verified eval cases (`ADR-019`)**, pure-core vs I/O separation, and Windows `gcloud.cmd` portability fixes.
- **Runs?** Unit tests pass locally once `google-adk` is installed; full server requires an active GCP project with Vertex AI, Firestore Native, and Pub/Sub provisioned.

#### E. Licence & Verdict
- **Licence:** **STRICT `All Rights Reserved`** (`LICENSE` + `ADR-033` explicitly documents revoking MIT to forbid copying or derivative works). **Copy ZERO lines of code.**
- **Verdict:** **Clean-Room Architectural Inspiration Only.** Re-implement 4 un-copyrightable engineering practices in our own codebase:
  1. **Zero-LLM Turn Validator Node** in our Viva/Interview graph (enforcing single question, length cap, and zero solution leaks before sending to student).
  2. **AST Security Regression Test** (`test_no_unapproved_candidacy_side_effects.py`) proving shortlist/outreach handlers cannot execute without a signed `approvals` record.
  3. **`thinking_budget=0`** on fast Gemini structured-JSON extraction calls vs full reasoning budget on evaluation synthesis, wrapped with `tenacity` retries.
  4. **Pure-Function Cohort Priority Math** separate from database I/O.

---

### 4.5 `Omkarop0808/SAHAYA.AI` (`./references/SAHAYA.AI` — Our Own First-Party Prior Project)

#### A. What It Does
Our team's previously built **B2C Student Learning & Career Prep Platform** split into **Study World** (PDF/YouTube Smart Upload Hub, SM-2 spaced repetition, RandomForest study-hour predictor) and **Career World** (`ProblemArena.jsx` Monaco DSA practice + 3-tier Socratic hints, `AlgorithmVisualizer.jsx` + `tracer.py`, `InterviewLab.jsx` voice/webcam mock interviews & ZegoCloud WebRTC GDs, `ResumeHubV2.jsx` JD scanner + Tavily live role intel, `SkillScanTabs.jsx`, and `JobHunter.jsx` n8n/WhatsApp pipeline).

#### B. PS Requirement Coverage Mapping (`SAHAYA.AI`)
Covers **~25–30% of Student-side UI & AI service plumbing**, while covering **0% of multi-tenant T&P governance, evidence-gated verification, deterministic eligibility, fairness, and VCs**:
- **Mock Drive UI (~45%):** Ready-made adaptive MCQ quiz UI, Monaco coding arena (`ProblemArena.jsx`), and voice interview UI (`InterviewLab.jsx` + `useSpeechTracker.jsx`)—needs multi-language Judge0 hidden tests (replacing `node:vm`) and repo-commit Viva (replacing generic questions).
- **Student Readiness, JD Gap & Learning Path UI (~50%):** `ResumeHubV2.jsx`, `SkillScanTabs.jsx`, `RoadmapVisualization.jsx`, and `srsCore.js` provide polished Green/Yellow/Red gap cards, SVG `RadarChart` / `ScoreRing` / radial `ConceptMap`, and phased task cards.
- **Predictive ML & Market Intel (~30% template):** `backend/ai_service/` (`scikit-learn` `RandomForest` + `joblib`) and `services/tavily.js` (24h-cached market search).
- **Multi-Tenant RLS, 5-State Evidence Graph, Officer HITL (`LangGraph`), Declarative Eligibility, Fairness 4/5ths, Open Badges VC, Hash Audit, NAAC/NIRF:** **0%** (uses single-table `app_data_rows` JSONB with `SUPABASE_SERVICE_ROLE_KEY`, bypassing RLS).

#### C. Tech Stack & Fit (`~35–40%` — High UI & AI-Pattern Reusability)
- **Its Stack:** Vite 5 + React 18 (`.jsx`) + Tailwind CSS 3 + Framer Motion + Monaco Editor + Express 4 + Supabase (`app_data_rows` + Realtime) + Python Flask/`scikit-learn` sidecar + Gemini `v1beta` / Groq / Tavily / Twilio-Meta WhatsApp.
- **Fit:** Individual React + Tailwind + Monaco + SVG chart components port to **Next.js 15 App Router (`.tsx`)** in minutes (`'use client'` + TypeScript props), and its Gemini 429 model-cascade + JSON-repair + `scikit-learn` patterns port directly to **FastAPI**.

#### D. Code Quality & Does It Actually Run?
- **Quality (7.0/10):** Great UI polish (`CareerShell.jsx`, zero-dep SVG charts) and resilient LLM quota cascades (`services/gemini.js`), but untyped `.jsx`/`.js`, 0 unit tests, full-table memory overwrite in `middleware/db.js`, split-brain local JSON DB in `interviewLab.js`, and a fake base64-markdown `.pdf` export in `career-roadmap/service.js`.
- **Runs?** **Yes**—tested `predict.py`, `tracer.py`, and `rag_cli.py` live on `c:\dev\quosar` (`EXIT: 0` out-of-the-box!); Express + Vite run cleanly after `npm install` + `.env`.

#### E. Licence & First-Party Legal Status
- **100% First-Party Team Copyright** (`Omkarop0808` + team). Lockfile audit confirms **0 GPL/AGPL/LGPL dependencies** across `frontend/`, `backend/`, and `requirements.txt`.
- **Two clean-hygiene exclusions when porting to `Pramaan`:**
  1. **Skip `gsap`** (uses proprietary GSAP "No Charge" license; use MIT `framer-motion` only).
  2. **Strip `useFaceMonitor.jsx` (`face-api.js` webcam emotion/stress scoring)**—emotion recognition in hiring/assessments violates EU AI Act Annex III, NYC Local Law 144 fairness direction, and DPDP Section 9 (under-18 behavioural monitoring ban).

#### F. Verdict — Scaffold Cleanly from Scratch, Port These 10 Exact `SAHAYA.AI` Modules (Saves ~12–18 Hours)
1. `frontend/src/components/career/CareerShell.jsx` + `styles/career.css` → Responsive glassmorphic workspace shell & tokens.
2. `frontend/src/pages/career/InterviewLab.jsx` (`RadarChart` L1474–1492, `ScoreRing` L1619–1636, `ReportScreen` L1495–1616) → Zero-dependency SVG charts & Mock Drive report accordion.
3. `frontend/src/pages/SmartUploadHub.jsx` (`ConceptMap` L31–120) → Interactive radial SVG **Verified Skill Graph** explorer.
4. `frontend/src/components/PageStates.jsx` → Skeleton, Empty, and Retryable Error states.
5. `frontend/src/pages/career/ProblemArena.jsx` (L429–506) → Monaco split-pane coding arena + 3-tier Socratic Hint Ladder (wired to FastAPI + Judge0).
6. `frontend/src/hooks/useSpeechTracker.jsx` → Browser Web Speech STT/TTS **zero-quota, zero-latency fallback** for **Prove-It Viva** if venue Wi-Fi drops Gemini Live WebSockets.
7. `frontend/src/pages/career/ResumeHubV2.jsx` & `SkillScanTabs.jsx` → Green/Yellow/Red JD skill-gap & quick-win ROI cards.
8. `frontend/src/features/career-roadmap/RoadmapVisualization.jsx` + `PhaseCard.jsx` + `backend/services/srsCore.js` → Learning Path timeline & SM-2 practice scheduling.
9. `backend/services/gemini.js` & `careerAi.js` → Port **Gemini `thinkingBudget: 0` + 429 multi-model/Groq cascade + JSON self-repair** to Python FastAPI.
10. `backend/services/tavily.js` + `backend/ai_service/ai_engine/model_predictor.py` + `frontend/src/context/GamificationContext.jsx` (L58–85) → 24h-cached Tavily JD trend search, `scikit-learn` `joblib` model loader, and Supabase `postgres_changes` Realtime listener.

---

### 4.6 `alexyc9381/court-skill` (`./references/court-skill` — Adversarial Planning Skill)
- **Licence:** **MIT License** (`LICENSE`, Alex Chen).
- **Role in Our Planning:** Used directly in **Step 3 (`docs/02-differentiators.md`)**—running an adversarial Prosecutor vs. Defense + 6-persona Jury (`The Engineer`, `The Retired Judge`, `The Lawyer`, `The Competitor`, `The Statistician`, `The Designer`) to stress-test our 5 differentiators and bake the Jury's **"Conditions for Acquittal"** directly into our architecture and demo cut-list.

---

### 4.7 `swapnilsubhashpatil/MasterG` (`./references/MasterG` — 1st Place, Eduthon Techfest IIT Bombay)

#### A. What It Does
An **offline-first multilingual K-12 learning & document RAG platform** (React 19 + TypeScript web app, Express TS backend, Python NLLB-200 Indic translation proxy, and Expo React Native mobile app with `llama.rn`) featuring:
1. **Strict `@document` Scoped RAG (`decisionEngine.service.ts`):** Typing `@filename.pdf` forces strict retrieval & post-rerank filtering exclusively inside that document, failing fast rather than hallucinating across unrelated files.
2. **Hybrid Online / Offline Ollama Toggle (`USE_OFFLINE_MODE = offline | online | auto`):** Switches seamlessly between cloud APIs (`Groq` Layer-1 router + `Gemini` Layer-3 synthesis) and 100% local **Ollama** inference + local embeddings.
3. **Document Previewer & LMR Studio (`ViewerRouter.tsx`, `LMRPage.tsx`):** Unified PDF/DOCX/Image/Text preview modals plus quiz, recall-notes, and topic-plan generators.
4. **In-App Technical Benchmarks & Rubric Showcase (`BenchmarksPage.tsx`, `PitchPage.tsx`):** Interactive Recharts benchmark dashboards comparing SLM reasoning vs RAM vs CPU tok/s alongside clickable PS requirement proof cards—a decisive reason it won **1st Place at IIT Bombay Techfest**.

#### B. PS Requirement Coverage Mapping (`MasterG`)
Covers **~10–12% adjacent UI/offline-AI patterns** (`0%` campus placement workflows):
- **Safe Code / Non-Repo Evidence Preview (~40% UI helper):** `frontend/src/components/viewers/ViewerRouter.tsx` + `DocumentPreviewModal.tsx` cleanly render uploaded certificates, lab PDFs, and images.
- **Strict University Privacy / DPDP Air-Gapped Mode (~35% infra pattern):** Its `online | auto | offline` Ollama router directly enables **zero-cloud-exfiltration mode** for strict universities (PS Page 15).
- **Multi-Tenancy (RLS), 5-State Skill Graph, GitHub Blame, Judge0, Campus Drives, Deterministic Eligibility, 4/5ths Fairness, Officer HITL, Open Badges VCs, Hash Audit, NAAC/NIRF:** **0%** (uses unauthenticated local MongoDB + ChromaDB).

#### C. Tech Stack & Fit (`~30–35%`)
- **Its Stack:** React 19 + TypeScript + Vite + Tailwind + Recharts + KaTeX (`frontend/`), Express + TypeScript + MongoDB + ChromaDB + Ollama + Tesseract (`backend/`), Expo React Native (`app/`).
- **Fit:** `frontend/` (React 19 + TypeScript `.tsx` + Tailwind + Recharts) drops cleanly into Next.js 15; `backend/` (MongoDB + ChromaDB + Express) mismatches our `FastAPI + LangGraph + Supabase Postgres` core.

#### D. Code Quality, Deprecation Catch & Runnable Status
- **Quality (7.5/10):** Clean TypeScript interfaces and thoughtful low-RAM engineering, with three caveats we fix when borrowing: (1) **0 automated test files**, (2) leftover `.old.tsx` duplicates, and (3) **Deprecated Ollama Endpoint Caught:** `ollamaEmbedding.service.ts` (L61) calls `POST /api/embeddings` (`{ model, prompt }`), which Ollama deprecated in favor of **`POST /api/embed` (`{ model, input: string[] }`)** supporting native batch arrays in one HTTP call.
- **Runs?** Requires `npm install` + running MongoDB (`:27017`), ChromaDB (`:8000`), and `ollama serve` (`:11434`).

#### E. Licence & Verdict
- **Licence:** **MIT License** (`LICENSE`, `Copyright (c) 2025 Ayush`). **100% legally reusable** with MIT notice.
- **Verdict — Borrow 4 Specific Patterns/Files (Do NOT Use as Base):**
  1. `frontend/src/components/viewers/ViewerRouter.tsx` & `ui/DocumentPreviewModal.tsx` → Port into Next.js 15 for instant in-modal preview of student Certificates & Polytechnic Lab PDFs.
  2. `frontend/src/components/ui/MicButton.tsx` & `StreamingMessage.tsx` → Clean TypeScript push-to-talk mic button & streaming step renderer.
  3. `backend/src/services/decisionEngine.service.ts` (`@entity` strict scoping) → Allow Officers/Recruiters to type `@rahul` or `@finstack` to hard-scope evidence queries with zero cross-document bleed.
  4. `frontend/src/pages/BenchmarksPage.tsx` concept → Embed a live **"System Trust & Benchmarks"** tab inside `/officer/governance-tenants` showing measured deterministic engine speed (`<40ms`), RLS leak-test `0 rows`, SHA-256 chain integrity, and hybrid cloud/local LLM latency.

---

## 5. Hardware-Calibrated Local Ollama (`Qwen 2.5` + `nomic-embed-text`) Assessment

We inspected our actual demo machine (`15.2 GB RAM`, `AMD Radeon Integrated Graphics`, Windows 11). Running a `7B`–`14B` local LLM concurrently with Windows 11 (`4.5 GB`), Docker/WSL2 Judge0 (`2.2 GB`), Next.js 15 (`1.4 GB`), FastAPI (`0.7 GB`), and Chrome (`2.0 GB`) would exceed `15.2 GB` and cause stage-killing disk-swap thrashing. Instead, **right-sized Ollama models give us 4 massive wins at `₹0` cost and `< 2.2 GB` RAM:**

| Role in `Pramaan` | Exact Ollama Model (`v0.6+` Non-Deprecated API) | Disk / Peak RAM | Speed on Our CPU/iGPU | Why It Beats Cloud-Only |
|---|---|---|---|---|
| **1. Primary Vector Embeddings (`pgvector`)** | `nomic-embed-text:v1.5` via **`POST /api/embed`** *(fallback: `fastembed` ONNX)* | `274 MB` / `~450 MB` | `< 25 ms` per batch | **Eliminates 100% of embedding API rate limits**, replaces deprecated `text-embedding-004`, and keeps all 768-dim ESCO/JD vectors in one unified latent space offline & online. |
| **2. Tier-3 Offline Stage Fallback & Fast Code Diff Summary** | `qwen2.5-coder:1.5b` (or `qwen2.5-coder:3b` when Docker Judge0 idle; `OLLAMA_KEEP_ALIVE=5m`) via **`POST /api/chat`** (`format: json_schema`) | `1.0–1.9 GB` / `~1.6–2.4 GB` | `25–48 tok/s` | Superior JSON schema adherence & Python/SQL comprehension vs `deepseek-r1:1.5b` (zero wasted `<think>` latency on structured JSON extraction) if venue Wi-Fi drops completely. |
| **3. Strict-University DPDP Air-Gapped Mode** | `qwen2.5-coder:7b` *(on college/LAN GPU server via `OLLAMA_BASE_URL`)* | `4.7 GB` (remote/on-prem) | `60+ tok/s` (GPU) | Lets strict/autonomous universities set `tenants.llm_privacy_mode = 'strict_local_ollama'` so **zero student code or PII ever leaves campus servers** (PS Page 14 & 15). |
