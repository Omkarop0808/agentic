# 01 — Product Requirements Document (PRD)
## Pramaan — Agentic Placement Intelligence Platform
*(Quasar 5.0 Hackathon · Domain: EdTech · VPPCOE&VA)*

---

## 1. Executive Summary & Problem Statement

Indian colleges and Training & Placement (T&P) cells still run campus recruitment on **static PDF resumes, manual Excel eligibility filters, WhatsApp announcements, and reactive last-minute training**.

Per the **India Skills Report 2026** cited in the Quasar EdTech Problem Statement:
- Overall Indian graduate employability stands at **56.35%** (**~78–80%** in CS/IT, **32.92%** in polytechnics), yet employers report acute hiring friction—especially for **AI and modern engineering skills**.
- **The core failure is match and verification, not candidate volume:**
  1. **Unverified claims:** Resumes list 20 buzzwords (`Docker`, `FastAPI`, `PostgreSQL`, `PyTorch`) with zero proof of authorship. Recruiters waste interview bandwidth screening out inflated claims, while genuine builders with non-traditional or lab evidence get filtered out by CGPA cutoffs.
  2. **Reactive training:** Colleges discover cohort skill gaps *after* companies reject batches during placement season, rather than 6 months prior when targeted workshops can close the gap.
  3. **Opaque spreadsheet workflows:** Eligibility checks (`CGPA`, active backlogs, branch, one-offer locks) live in brittle Excel sheets that cannot be reproduced, audited, appealed, or checked for demographic disparity.
  4. **Fragmented governance:** Student code access, personal data sharing (India DPDP Act 2023), cross-college data isolation, and NAAC/NIRF reporting lack a unified, tamper-evident trust layer.

**Our Solution (`Pramaan` — Sanskrit for *Verifiable Proof*):**
A **multi-tenant, human-governed Agentic Placement Intelligence Platform** that turns consented student artifacts (GitHub commits, LeetCode stats, Judge0 machine tests, lab/competition records, mentor attestations, and live repo walkthroughs) into a **5-state Verified Skill Graph**, generates **evidence-producing AI Learning Paths**, and orchestrates **deterministic, fair, officer-approved campus drives**—ending in portable **Open Badges 3.0 / W3C Verifiable Credentials**.

> **Tagline (aligned to PS):** *"One college. Verified skill profiles. Explainable decisions. Human-controlled automation. Fair and auditable placement outcomes."*

---

## 2. Explicit Working Assumptions (Step 2 Baseline)

Following `/karpathy-guidelines` (*surface assumptions explicitly*), this specification locks the following build parameters:
1. **Team & Capacity:** 4-member engineering squad (`2 Frontend/Full-Stack TypeScript`, `1 Python/FastAPI/LangGraph Agent Engineer`, `1 Supabase/ML/DevOps & Pitch Lead`) executing a **PPT screening round** followed by a **24–36h final build sprint**.
2. **Budget (`₹0` / Free-Tier & Local-Ollama Resilient):** Supabase Free Tier (Postgres 16 + Auth + RLS + Storage + `pgvector`), **Tri-Mode Hybrid AI (`google-genai` Gemini 2.5 Flash/Live → Groq `llama-3.3-70b-versatile` → Local Ollama `qwen2.5-coder:1.5b/3b`)** + **Local `nomic-embed-text:v1.5` (`768`-dim via Ollama `/api/embed` or `fastembed` ONNX — `0` cloud embedding quota)**, and **local Docker Judge0 CE** (bypassing RapidAPI's 50-calls/day wall).
3. **Demo Environment:** Live 5-minute offline/stage pitch (potentially noisy room + shared campus Wi-Fi). Every live voice/external API flow includes a **push-to-talk + 1-click text/cached fallback** so venue Wi-Fi or mic noise can never brick the demo.
4. **Multi-Role & Multi-Tenant MVP Depth:** Deep interactive cockpits for **Student** (8 PS modules) and **T&P Officer** (12 PS modules), a focused **Recruiter Verified-Search Portal**, a **2-College Tenant Switcher + Live Automated RLS Leak-Test Runner** (`VPPCOE&VA` vs `Demo Polytechnic`), and a read-only **University Admin** rollup view.
5. **Email Autopilot & Bulk Mail Transport:** **Hybrid T&P Inbox**—an in-app Simulated Inbox + Webhook endpoint for instant, zero-latency live demos (a judge can paste/forward any messy recruiter JD email live on stage), paired with an optional Resend/SMTP adapter for real outbound delivery.

---

## 3. User Personas & Role Hierarchy

Every user belongs to a `tenant_id` (College) under an optional parent `university_id`, enforced at the database layer via PostgreSQL Row-Level Security (RLS).

| Persona | Role Key | Primary Jobs-to-be-Done | Key Pain Solved |
|---|---|---|---|
| **Student** *(e.g., Rahul, B.E. CSE / Polytechnic)* | `student` | Connect GitHub/LeetCode/certs with revocable consent; prove skills via **Prove-It Viva**; take 3-round Mock Drives; complete gap-closing tasks; check drive eligibility & appeal; generate 1-click verified resumes & QR Skill Passports. | Never uploads static PDF resumes; sees exact plain-language reasons for every score and failed rule; builds real proof before drives arrive. |
| **T&P Officer / Dept Coordinator** | `tpo_officer`, `dept_coordinator` | Monitor cohort skill heatmaps & rising industry gaps; schedule targeted workshops and track before/after ROI; auto-allocate drives from recruiter emails; author versioned eligibility rules; approve/override agent shortlists & fairness flags; export 1-click NAAC/NIRF reports. | Eliminates Excel filtering, calendar clashes, manual NAAC spreadsheets, and unexplainable AI black-box Liability. |
| **Faculty Mentor** | `mentor` | Sign off non-repo evidence (hardware/polytechnic labs, offline competitions) and mentor students routed from Officer-reviewed early-support cohorts. | Gives non-CS and lab-focused students a first-class path to `Verified` status. |
| **Recruiter** *(Officer-approved, time-scoped)* | `recruiter` | Submit JD/requirements; search consented candidates by **Verified** skills (`ESCO`/`NSQF`); inspect commit/viva/Judge0 proof & match reason codes; review clash-free interview slots & issue offers. | Zero resume keyword spam; cryptographic proof (`Open Badges 3.0 VC`) that candidates wrote and understand their code. |
| **University / College Admin** | `university_admin`, `college_admin` | Configure tenant policies, rate limits, per-tenant `AES-256-GCM` signing keys, DPDP retention windows, and compare aggregated KPIs across constituent colleges without leaking student PII across college boundaries. | Scales cleanly from 1-college pilot (`VPPCOE&VA`) to university-wide deployment (`Mumbai University` cluster). |

---

## 4. Goals & Success Metrics

Our platform tracks and displays the **6 exact KPIs mandated on Page 15 of the PS** in a single unified Officer/University view:

| # | PS Metric Name | Operational Formula in `Pramaan` | Demo Seeded Baseline → Target |
|---|---|---|---|
| 1 | **Placement Rate** | `accepted_unique_student_offers / opted_in_graduating_cohort` | `58.0% → 74.5%` (forecasted post-intervention) |
| 2 | **Verified Skill Coverage** | `avg(verified_skills_count / target_role_required_skills_count)` across active cohort | `31.0% → 68.4%` |
| 3 | **Skill-Gap Closure Rate** | `gaps_moved_to_verified_after_learning_path / total_identified_mock_and_jd_gaps` | `60% SQL weak → 25% SQL weak` (+58% closure) |
| 4 | **Shortlist-to-Offer Ratio** | `final_offers_issued / approved_shortlisted_candidates` | `14.2% → 29.8%` (higher recruiter conversion via verified proof) |
| 5 | **Time-to-Shortlist** | `median(shortlist_officer_approved_at - drive_jd_ingested_at)` | `4.5 days (Excel) → 11 minutes (Drive Autopilot + HITL)` |
| 6 | **Recruiter Engagement Score** | Weighted composite (`0–100`): repeat drives, evidence-link click-through, shortlist turnaround, offer completion | `84 / 100` across 10 seeded companies |

---

## 5. Non-Goals (Deliberate Scope Boundaries)

To ship a **flawless, verifiable prototype** rather than sprawling brokenware:
1. **No AI-Generated-Code Detection Scores:** Per explicit PS mandate (Page 14), we **never** run GPTZero/Copyleaks-style code detectors or penalize students for AI assistance. Authorship integrity is verified strictly through **git-blame commit coherence, repo-specific Viva walkthroughs, live Monaco+Judge0 modification tasks, and mentor attestations**.
2. **No LLM-Based Eligibility or Black-Box Candidate Ranking:** Eligibility decisions execute in a **100% deterministic Python rule engine** over versioned JSON ASTs. Recruiter candidate discovery filters by verified skill states and shows explicit reason codes—never an opaque LLM "fit score."
3. **No Blockchain / Crypto Tokens:** Portable credentials use standard **IMS Open Badges 3.0 / W3C Verifiable Credentials (`vc+jwt` signed with `Ed25519`)**, verifiable offline via QR code and `/.well-known/did.json`.
4. **No Full University ERP / Attendance / Fee Management:** Academic marks (`CGPA`, `10th`, `12th`, `active_backlogs`) are imported via Registrar CSV/API sync with verified lock flags; we do not rebuild examination or fee ledgers.
5. **No Unsupervised Autonomous Outreach or Rejection:** Agents draft schedules, shortlists, bulk invites, and support recommendations, but **LangGraph `interrupt()`** blocks execution until a T&P Officer approves. No student is ever auto-labelled `"at-risk"` or `"failing"` without human review.

---

## 6. Complete PS Requirement Traceability Matrix (100% PDF Coverage)

Every requirement from **Pages 13–18** of `quasar-problem-statements.pdf` is mapped below.
- **P0 (Must-Have Live in 5-Min Demo):** End-to-end functional with real DB, real rules/agents, and live UI.
- **P1 (Functional in Prototype / Judge Q&A Ready):** Implemented in schema + API + UI using seeded/deterministic flows ready if judges click around during Q&A.
- **P2 (Architectural Foundation / Config Stub):** Enforced in schema/middleware with pilot configuration UI for scale narrative.

### 6.1 Core Definition, Architecture & Business Requirements (Pages 13–15)

| Req ID | PDF Section & Exact Requirement | `Pramaan` Feature & Technical Mechanism | Priority |
|---|---|---|---|
| **PS-01** | **Multi-Tenant Platform (p. 13, 15):** Each college = separate tenant; DB-level enforcement (RLS); automated cross-tenant leak tests. | `tenant_id UUID NOT NULL` on all 22 tables + PostgreSQL `ENABLE ROW LEVEL SECURITY` + `FORCE ROW LEVEL SECURITY` bound to JWT `app_metadata.tenant_id`, plus `pytest tests/security/test_rls_isolation.py` & live Officer UI "Run Leak Test" button. | **P0** |
| **PS-02** | **Optional Siloed Storage for Strict Universities (p. 15):** Support isolated storage buckets/schemas per strict tenant. | Per-tenant Supabase Storage bucket prefix + `tenants.storage_mode` (`shared_rls` \| `siloed_bucket`) policy enforcement on artifact/certificate uploads. | **P2** |
| **PS-03** | **Scalable Rollout & Hierarchical Roles (p. 13, 15, 18):** Pilot → university → multi-college; roles (`university, college, department, officer`); per-tenant config, rate limits, encryption keys. | `universities → tenants (colleges) → departments → users` RBAC hierarchy; per-tenant `tenant_configs` (rate-limit token buckets + `AES-256-GCM` wrapped `Ed25519` VC signing keys). | **P1** |
| **PS-04** | **Student-Owned Dynamic Profile & On-Demand Views (p. 14):** Independent of static resume file; updated from evidence; resumes & recruiter views generated on demand. | Canonical `student_skills` + `evidence_items` graph; 1-click tailored HTML/PDF Resume Generator guarded by zero-LLM fact-checker (`check_resume.py` port) + dynamic Recruiter Evidence View. | **P0** |
| **PS-05** | **5-State Evidence-Gated Verification (p. 13, 14):** States `Claimed, Observed, Evidence-linked, Verified, Expired`; never show Verified without proof; show linked evidence, confidence, expiry/re-verify date. | DB-enforced state-transition trigger on `student_skills` (`CHECK (state != 'verified' OR cardinality(evidence_ids) > 0)`), storing `confidence (0–1)`, `verified_at`, and `expires_at` (default +365 days). | **P0** |
| **PS-06** | **Consent-Based Repo + Non-Repo Ingestion (p. 14):** Explicit, revocable, read-only least-privilege GitHub access; support lab work, competitions, certs so no student (incl. polytechnic/non-CS) is disadvantaged. | Read-only GitHub OAuth (`read:user`, public/selected repo metadata) gated by active `consents` row + LeetCode public GraphQL + Non-Repo Proof Uploader (lab PDFs, contest ranks, certificates) + Faculty Mentor Attestation sign-off. | **P0** |
| **PS-07** | **Standards-Aligned Taxonomy & Portable Credentials (p. 14):** Map to **ESCO, O*NET, NSQF**; support **Open Badges 3.0 & W3C VC**. | Canonical `skills_taxonomy` seeded with ESCO URI, O*NET-SOC code, and India NSQF Level (3–8); Verified skills mint an **Open Badges 3.0 `vc+jwt`** signed with tenant `Ed25519` key + offline-verifiable QR code (**Skill Passport**). | **P0** |
| **PS-08** | **Industry-Demand Alignment (p. 13, 14):** Ingest recruiter JDs + hiring trends; live in-demand skill view vs cohort verified skills. | **Industry Skill-Gap Profiler Agent** ingesting Darwinbox/Eightfold/Greenhouse/Ashby JSON feeds + campus JDs, normalizing to `skills_taxonomy`, and computing live `demand_pct - cohort_verified_pct` deltas. | **P0** |
| **PS-09** | **Personalised AI Learning Paths Creating New Proof (p. 13, 14):** Target verified gaps for chosen role; recommend mini-projects + practice tasks producing new verifiable evidence (not passive course completions). | **Gap & Learning Path Planner Agent** generating role-targeted sprints where each milestone requires a verifiable artifact (GitHub repo PR, Judge0 SQL/coding pass, or lab upload) that feeds straight back into Skill Verification. | **P0** |
| **PS-10** | **Proactive Training Planning & Post-Intervention Gain (p. 14):** Pre-season cohort gap heatmaps + recommended interventions; measure post-intervention gain in verified skills + shortlisting rates. | `training_interventions` tracker linked to cohort snapshots—displays before/after delta (`CSE SQL weak 60% → Workshop → 25%`, shortlist rate `+14%`). | **P0** |
| **PS-11** | **Declarative Versioned Eligibility Engine (p. 13, 14):** Configurable rules (academics, backlogs, skills, policy limits); records `rule_version + inputs` → reproducible, appealable. | Pure-Python deterministic JSON AST evaluator (`eligibility_engine.py`); immutable `eligibility_rules(id, drive_id, version, rules_json)` + `eligibility_decisions(rule_version, inputs_snapshot, passed, failed_clauses)` + student appeal workflow. | **P0** |
| **PS-12** | **Coordinated Clash-Free Drive Management (p. 13, 14):** Single calendar + workflow for recruiter onboarding, scheduling, shortlists, assessments, interviews, offers; prevent clashes. | Unified Drive State Machine (`draft → scheduled → shortlist_pending → approved → assessment → interview → offers_released`) with deterministic interval-overlap clash detection across batch/branch calendars. | **P0** |
| **PS-13** | **Recruiter Talent Discovery w/ Reason Codes (p. 14):** Searchable evidence-backed candidate views by verified skills; reason codes for every match; **no ranking by unexplained score**. | Faceted filter engine over consented `Verified`/`Evidence-linked` skills returning structured `match_reasons[]` (e.g., `[VERIFIED: Python via Viva #104, Judge0 18/20]`), sorted transparently by matched mandatory criteria count. | **P0** |
| **PS-14** | **Agentic Automation + Mandatory Officer HITL (p. 14, 15):** AI agents for ingestion, profiling, gap analysis, eligibility, scheduling; **any action affecting candidacy needs T&P officer review/override**; log every agent action. | LangGraph `StateGraph` pausing via typed `interrupt(payload, response_schema=OfficerDecision)` before shortlist publication, drive slot confirmation, appeal resolution, mentor-support tagging, or fairness override. | **P0** |
| **PS-15** | **Plain-Language Explainable Scoring (p. 14):** Every score/recommendation shows evidence, contributing factors, confidence in plain language for students, officers, recruiters. | Standardized `ScoreExplanation` contract (`summary_plain`, `evidence_refs[]`, `factors[{name, weight, delta}]`, `confidence_band`) rendered as an interactive `"Why this result?"` drawer everywhere in the UI. | **P0** |
| **PS-16** | **Privacy & India DPDP Act 2023 + Rules 2025 (p. 14, 18):** Itemized notice + consent, purpose limitation, retention limits, breach notification, data-principal rights, verifiable parental consent & **no behavioural monitoring for under-18**. | `consents` ledger (purpose-scoped, versioned notice, 1-click revoke + token purge), outbound LLM PII redactor (`pii_interceptor.py`), Data-Principal Rights actions (Download JSON / Erasure request), Breach Notice admin banner/log, and `is_minor (<18)` flag enforcing parental attestation + disabling telemetry/risk profiling. | **P0** *(Consent/Revoke)* / **P1** *(Minor & Breach flows)* |
| **PS-17** | **Fairness Monitoring — Four-Fifths Benchmark (p. 14):** Monitor across `gender, category, branch, college tier`; four-fifths (`0.80`) impact ratio; flag disparities for human review; aligned with NYC Local Law 144 & EU AI Act high-risk direction. | Deterministic `fairness_auditor.py` computing selection rates & `impact_ratio = min_rate / max_group_rate` (plus small-sample confidence flag when `n < 5`), triggering the **Fairness Tripwire** (`interrupt()`) before shortlist release if `< 0.80`. | **P0** |
| **PS-18** | **Integrity Without Unreliable AI-Detection (p. 14):** Verify via **repo-specific walkthroughs, live modification tasks, commit-history coherence, mentor attestation**; **never** penalize on AI-generated-code detection scores. | **HERO FEATURE — "Prove-It" Viva Agent:** `git blame` function picker + commit-coherence heuristics + 2-min adaptive Gemini Live voice/text walkthrough + 8-min live Monaco modification task graded by Judge0 hidden tests (or Mentor Attestation for lab work). Zero AI-code detectors anywhere in codebase. | **P0** |
| **PS-19** | **Tamper-Evident Append-Only Audit Trail (p. 13, 14):** Covers profile changes, verification events, eligibility decisions, agent actions, data access. | PostgreSQL `audit_log` table protected by `BEFORE UPDATE OR DELETE` rejection trigger, chaining `row_hash = sha256(prev_hash || canonical_payload)` + live `"Verify Chain Integrity"` endpoint & UI badge. | **P0** |
| **PS-20** | **Unified 6-Metric Reporting & Central Workspace (p. 15):** Single view of Placement Rate, Verified Skill Coverage, Skill-Gap Closure Rate, Shortlist-to-Offer Ratio, Time-to-Shortlist, Recruiter Engagement Score; central student/recruiter workspace. | Real-time SQL materialized/indexed KPI strip at top of Officer Cockpit + unified Next.js 15 workspace switching cleanly across Student, Officer, Recruiter, and University views. | **P0** |

---

### 6.2 Essential Requirements — STUDENTS DASHBOARD (Page 16 — Exact Name Mirror)

| Req ID | Exact PS Requirement Name (p. 16) | `Pramaan` Route & Feature Implementation | Priority |
|---|---|---|---|
| **STU-01** | **Student Skill Profile** | `/student/skill-profile` — Self-populating unified profile pulling GitHub repos, LeetCode solved stats (e.g., Rahul's 200 problems, 5 projects, Python cert), taxonomy-mapped skills, **Skill Passport QR**, and **1-Click Tailored PDF Resume** (zero PDF upload required). | **P0** |
| **STU-02** | **Safe Code Import** | `/student/safe-code-import` — Purpose-scoped DPDP consent modal → Read-only GitHub OAuth import + LeetCode handle sync + Non-Repo Evidence uploader (`Lab Work`, `Certificate`, `Contest/Hackathon`) with 1-click disconnect/withdraw. | **P0** |
| **STU-03** | **Skill Proof Check** | `/student/skill-proof-check` — Interactive 5-state board (`Claimed → Observed → Evidence-linked → Verified → Expired`) showing exact commit/file/test/mentor links, expiry countdown (1-year TTL), and **"Prove It Now"** trigger to launch the Viva + Live Modification verification. | **P0** |
| **STU-04** | **Target Companies + Skill Gap** | `/student/target-companies` — Best-fit company cards comparing student's Verified skills vs company JD requirements, highlighting exact missing skills + **"What-If" Placement Simulator** (*"Verify Docker → +7 eligible drives, shortlist probability 31% → 52%"*). | **P0** |
| **STU-05** | **Mock Drive + Personal Report** | `/student/mock-drive` — Role selector (`Backend Developer`, `Data Analyst`, `Full-Stack`, `Core/Embedded`) launching 3 rounds: **(1) Aptitude:** 30 stratified unique MCQs per student; **(2) Machine Test:** 2 coding problems × 10 marks in Monaco + Judge0; **(3) Role Interview:** adaptive AI technical interview → **Personal Report** (`21/30`, `12/20`, weak topics `SQL + problem solving`, question-level mark-loss breakdown). | **P0** |
| **STU-06** | **Personal Learning Path** | `/student/learning-path` — Auto-compiled action roadmap from Mock Drive weak topics + Target Company gaps (e.g., `2 SQL Judge0 practice sets + 1 FastAPI/SQL mini-project PR`) where completing tasks attaches new `evidence_items` and unlocks Mock Drive retake. | **P0** |
| **STU-07** | **My Drives + Eligibility** | `/student/my-drives` — Live campus drives feed showing `Eligible` / `Not Eligible` badge, exact deterministic `rule_version` evaluation tree (which clause passed/failed), 1-click **Apply**, and **Appeal Decision** modal attaching fresh evidence for Officer review. | **P0** |
| **STU-08** | **My Privacy + Consent** | `/student/privacy-consent` — Granular consent ledger, 1-click **Withdraw GitHub Access** (revokes token & purges raw repo cache), recruiter visibility toggle, DPDP data export/deletion controls, under-18 protection status, and plain-English explanation log for every score. | **P0** |

---

### 6.3 Essential Requirements — ADMIN DASHBOARD (Pages 17–18 — Exact Name Mirror)

| Req ID | Exact PS Requirement Name (p. 17–18) | `Pramaan` Route & Feature Implementation | Priority |
|---|---|---|---|
| **ADM-01** | **Cohort Skill Dashboard + Reports** | `/officer/cohort-dashboard` — `Batch × Branch × Skill` weakness heatmap, 6 executive KPIs, Mock Drive round averages, top weak topics, early-support student queue, **Before-vs-After Intervention ROI chart** (`SQL weak 60% → 25%`), and **PDF/Excel report download**. | **P0** |
| **ADM-02** | **Industry Skill-Gap Profiler Agent** | `/officer/industry-skill-gap` — LangGraph agent scanning live/seeded tech JDs across Darwinbox, Eightfold, Greenhouse & Ashby, surfacing rising skills vs batch verified % (`"40% of new JDs require Docker; 10% of CSE batch Verified"`) with 1-click **"Create Workshop Intervention"**. | **P0** |
| **ADM-03** | **Predictive Placement Analytics Agent** | `/officer/predictive-analytics` — Calibrated interpretable `scikit-learn` Logistic/GradientBoosting model forecasting 6-month batch placement rate (`68%`) and surfacing feature-level reasons (`verified_skill_ratio`, `mock_machine_score`, `learning_velocity`) into an **Officer Review Queue** to assign faculty mentors (never auto-labelling students `"at-risk"`). | **P0** |
| **ADM-04** | **Mock Drive Setup** | `/officer/mock-drive-setup` — Question-bank manager for Aptitude (topic/difficulty tags) and Judge0 Machine Test problems (hidden test cases), AI-drafted role interview question review/approval, and cohort Mock Drive report explorer. | **P1** |
| **ADM-05** | **Bulk Mailing** | `/officer/bulk-mailing` — Company CRM outreach studio with reusable invitation templates, dynamic cohort-strength merge tags, 1-click batch send (Simulated Inbox + optional Resend SMTP), and reply status tracker (`Sent / Opened / Replied`). | **P1** |
| **ADM-06** | **Drive Management + Auto Allocation** | `/officer/drive-management` — Clash-free master placement calendar + **Email-to-Drive Autopilot**: drop/receive a recruiter's raw email → Agent extracts JD, drafts versioned eligibility rules, picks next clash-free slot, and pauses via `interrupt()` for 1-click Officer confirmation. | **P0** |
| **ADM-07** | **Eligibility Rules** | `/officer/eligibility-rules` — Declarative rule builder (`CGPA`, `10th/12th`, `active_backlogs`, `branches`, `required_verified_skills`, `one_offer_dream_1_5x_ctc_policy`) compiling to immutable `eligibility_rules(version)` with instant cohort simulation preview & student appeal queue. | **P0** |
| **ADM-08** | **Recruiter Candidate Search** | `/officer/recruiter-search` *(and `/recruiter/search`)* — Officer-approved recruiter access + verified-skill boolean/taxonomy search returning consented student profiles, explicit match reason codes, Viva/Judge0 artifacts, and **Skill Passport VC verification** (zero secret scores). | **P0** |
| **ADM-09** | **AI Helps, Human Decides** | `/officer/approvals` — Central **Human-in-the-Loop Command Queue** backed by LangGraph `interrupt()` + **Glass-Box Live Agent Timeline** + hash-chained `audit_log` explorer. Every shortlist, schedule, appeal, risk-mentor assignment, and fairness flag pauses here for Officer sign-off. | **P0** |
| **ADM-10** | **Fairness Check** | `/officer/fairness-check` — Four-fifths (`0.80`) impact-ratio monitor across `Gender`, `Category`, `Branch` (and `College Tier`) with **Fairness Tripwire** blocking recruiter shortlist release on `< 0.80` disparity until Officer reviews root-cause skill/rule factors and signs off. | **P0** |
| **ADM-11** | **Accreditation Reporting Suite** | `/officer/accreditation-reports` — **One-click NAAC (Criteria 5.2) & NIRF Graduation Outcome exporter** generating formatted `.xlsx` and print-ready PDF tables (placed counts, median/mean/max LPA, higher studies, branch-wise breakdown). | **P1** *(1-click export working live)* |
| **ADM-12** | **Roles + College-Separate Data** | `/officer/governance-tenants` — Hierarchical role matrix (`University → College → Department → Officer`), **2-Tenant Switcher (`VPPCOE&VA` vs `Govt Polytechnic`)**, live **"Run Cross-Tenant RLS Leak Test"** verifier, and DPDP compliance console. | **P0** |

---

## 7. Verification Criteria for PRD Sign-Off

1. **Zero Missing PDF Requirements:** All 4 Core Features (p. 13), 16 Business Requirements (p. 14), 4 Multi-Tenancy/Outcome pillars (p. 15), 8 Student Essential Requirements (p. 16), and 12 Admin Essential Requirements (p. 17–18) map 1-to-1 to named routes, database tables, and agent/deterministic modules.
2. **Hard Rules Enforced Architecturally:**
   - Skill `Verified` requires `>= 1` linked `evidence_items` enforced by Postgres `CHECK` constraint.
   - Eligibility & Fairness run in deterministic Python (`0` LLM tokens, `100%` reproducible).
   - Placement Risk uses a calibrated classical `scikit-learn` model with per-feature attributions + mandatory human mentor-assignment gate.
   - Authorship integrity uses `git blame` + Viva walkthrough + Judge0 live modification + commit coherence (`0` AI-code-detector APIs).
