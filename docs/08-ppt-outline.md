# 08 — 12-Slide Winning Pitch Deck Outline
## Pramaan — Agentic Placement Intelligence Platform
*(Quasar 5.0 Hackathon · EdTech Domain · Hooked on India Skills Report 2026)*

---

## Deck Design Strategy (Applying `slides` Skill Principles)

- **One Core Message Per Slide:** Judges skim slides in 5 seconds while listening to you. Every slide has a bold thesis headline, **one visual hero** (diagram, screenshot, or data callout), and zero walls of bullet text.
- **Mirror the PS Rubric Verbatim:** Slide 7 names the exact Admin agents (`Industry Skill-Gap Profiler`, `Predictive Placement Analytics`, `Drive Management + Auto Allocation`, `Fairness Check`, `Accreditation Reporting Suite`) so judges tick off every box effortlessly.
- **Visual Theme:** Clean editorial dark/slate + high-contrast emerald (`Verified`), amber (`Evidence-linked / HITL Hold`), and indigo (`Deterministic Rule`) status tokens—zero generic AI purple gradients.

---

## Slide-by-Slide Blueprint (12 Slides)

### Slide 1 — Title & The Hook
- **Slide Title:** **56.35% of Indian Graduates Are Employable. Placement Cells Still Filter Them in Excel.**
- **One Core Message:** Campus hiring isn't failing on graduate volume—it's failing because colleges match unverified PDF claims too late using manual spreadsheets.
- **Visuals to Show:**
  - Giant stat callout (`56.35% Overall · ~78–80% CS/IT · 32.92% Polytechnic` — *India Skills Report 2026*) contrasted with a split graphic: *Left:* messy Excel filter + buzzword-stuffed resume PDF; *Right:* **Pramaan** Verified Skill Graph + cryptographic QR badge.
  - Subtitle: **Pramaan — Multi-Tenant Agentic Placement Intelligence Platform** + Team details.
- **Speaker Notes:**
  > "India Skills Report 2026 shows 56.35% of graduates—and nearly 80% in CS/IT—are employable, yet employers still struggle to hire, especially in AI and systems roles, while polytechnic employability lags at 32.9%. Why? Because colleges run placements on unverified PDF resumes, brittle Excel filters, and training workshops booked *after* companies reject the batch. Pramaan replaces guesswork with verifiable proof."

---

### Slide 2 — The 3 Structural Breakdowns in Campus Placements
- **Slide Title:** **Why Resumes Lie, Training Arrives Late, and Spreadsheets Break Trust**
- **One Core Message:** Unverified claims hurt recruiters, late gap detection hurts students, and opaque manual shortlisting hurts institutional fairness.
- **Visuals to Show:**
  - 3-column pain matrix with concrete failure examples:
    1. **Claim Inflation vs. Hidden Builders:** Anyone writes `"Docker, FastAPI, PostgreSQL"` on a PDF; polytechnic/lab builders with real work get filtered out by blunt CGPA cutoffs.
    2. **Post-Mortem Training:** T&P discovers 60% of CSE fails SQL *during* hiring season instead of 6 months prior.
    3. **Zero Auditability or Recourse:** Spreadsheet eligibility has no version history, no appeal trail, no 4/5ths bias check, and days of manual NAAC/NIRF compilation.
- **Speaker Notes:**
  > "Every stakeholder loses today. Recruiters burn interview hours weeding out Copilot-copied repos. Students find out they're ineligible without knowing which rule failed or how to appeal. And T&P officers carry personal liability for manual shortlists, calendar clashes, and week-long NAAC Excel exports."

---

### Slide 3 — Solution in One Line: The End-to-End Evidence Chain
- **Slide Title:** **From Raw Student Artifacts to Fair, Officer-Governed Campus Offers**
- **One Core Message:** One multi-tenant platform turns consented student proof into a dynamic Skill Graph, closes gaps before drives, and automates hiring with humans in command.
- **Visuals to Show:**
  - Horizontal 5-stage pipeline chevron:
    `1. Consented Evidence (GitHub, LeetCode, Labs, Certs)` → `2. 5-State Verified Skill Graph (ESCO / NSQF)` → `3. Gap-Bridging Paths & 3-Round Mock Drives` → `4. Deterministic Drives + Officer HITL` → `5. Open Badges 3.0 Skill Passport`.
  - Bottom callout banner quoting the PS: *"One college. Verified skill profiles. Explainable decisions. Human-controlled automation."*
- **Speaker Notes:**
  > "Pramaan connects the entire lifecycle under strict college-level isolation. Students link GitHub, LeetCode, or lab artifacts once with revocable consent; never upload a PDF resume again. Gaps trigger proof-producing tasks, and placement drives run on deterministic versioned rules where an officer approves every consequential decision."

---

### Slide 4 — HERO FEATURE: "Prove-It" Proof-of-Authorship Viva Agent
- **Slide Title:** **We Don't Use Broken AI-Code Detectors. We Make Students Prove Authorship Live.**
- **One Core Message:** Authorship integrity is verified through `git blame` walkthroughs, a live Judge0 code modification task, and commit coherence—never unreliable AI-detection scores.
- **Visuals to Show:**
  - 4-step architectural flow diagram of **Prove-It Viva**:
    1. **`git blame` Attribution & Coherence:** Isolates student-authored `+` diff lines (blocks group-project free-riding; scores incremental commit history).
    2. **Adaptive Voice Viva (Gemini Live):** 2-minute repo walkthrough (*"Why `SELECT FOR UPDATE` in `settle_invoice_tx()`?"*) with zero-LLM turn validation + noisy-venue text fallback.
    3. **Self-Contained Judge0 Live Modification:** Pre-validated sandbox harness asks student to add a real constraint (`idempotency_key`) graded against hidden tests.
    4. **Cryptographic Mint:** Transitions skill to `Verified ✓` with confidence, 1-year expiry, and signed `Ed25519` credential.
- **Speaker Notes:**
  > "Every competitor has an LLM read a README and hallucinate a skill score. Worse, AI-code detectors falsely punish honest students—which the PS explicitly forbids. Our hero feature, Prove-It Viva, pulls a function *you* authored via git blame, interviews you live on *why* you wrote it that way, and gives you a live modification task graded by Judge0 hidden tests."

---

### Slide 5 — The 5-State Skill Machine & Standards Taxonomy
- **Slide Title:** **No Skill Is Ever Shown as "Verified" Without Linked Evidence**
- **One Core Message:** A Postgres-enforced 5-state machine separates self-claims from verified proof, mapped to ESCO, O*NET, and India NSQF.
- **Visuals to Show:**
  - State transition diagram: `Claimed (0.15)` → `Observed (README/Fork · 0.35)` → `Evidence-linked (Commits/LeetCode/Cert · 0.65)` → `Verified (Viva+Judge0 / Mentor Sign-Off · 0.90+)` → `Expired (>365 days · Refresh Required)`.
  - Annotated UI card for `PostgreSQL` showing: `ESCO URI`, `NSQF Level 6`, `Commit #a91f3c`, `Judge0 4/4`, `Expires: 01 Dec 2027`, plus **Non-Repo Parity badge** (*Polytechnic Lab Record + Faculty Mentor Attestation → Verified*).
- **Speaker Notes:**
  > "At the database constraint level, a skill cannot enter Verified state with an empty evidence array. Notice two critical details: proof older than one year automatically moves to Expired so profiles stay fresh, and hardware or polytechnic students verify skills via lab artifacts and faculty mentor sign-off—so non-GitHub students are never disadvantaged."

---

### Slide 6 — Student Workspace: Rahul's Journey + "What-If" Simulator
- **Slide Title:** **Rahul's Cockpit: 3-Round Mock Drives, Proof-Creating Tasks & Counterfactual Clarity**
- **One Core Message:** Students see exactly where they stand, why a rule failed, and which single skill unlocks the most campus drives.
- **Visuals to Show:**
  - Annotated UI bento of the **8 Student Essential Modules**:
    - **Rahul's Profile:** `200 LeetCode · 5 Projects · 1-Click Verified Resume`.
    - **Mock Drive Report:** `Aptitude 21/30 (unique paper) · Machine 12/20 · Role Interview → Weak in SQL + Problem Solving`.
    - **Learning Path:** `2 Judge0 SQL sets + 1 Mini-Project → New Proof → Retake`.
    - **"What-If" Simulator Callout:** *"Verify **Docker** → Eligible Drives jump `4 → 11 (+7)`, Readiness `31% → 58%`."*
- **Speaker Notes:**
  > "Meet Rahul from the PS. He takes a 3-round Mock Drive—30 unique aptitude questions, 2 Judge0 coding problems, and a Backend role interview—pinpointing SQL weakness. Instead of telling him 'watch a 20-hour video,' Pramaan assigns 2 SQL practice sets and a mini-project that generate new proof, while our deterministic What-If Simulator proves verifying Docker unlocks 7 more drives."

---

### Slide 7 — T&P Officer Cockpit: Proactive Intelligence & Drive Autopilot
- **Slide Title:** **Officer Command Center: Spot Cohort Gaps 6 Months Early & Run Drives from One Email**
- **One Core Message:** Five specialized intelligence workflows turn reactive T&P administration into proactive, one-calendar orchestration.
- **Visuals to Show:**
  - Mockup/screenshot of the Officer Cockpit highlighting the exact PS modules:
    1. **Cohort Skill Heatmap & Workshop ROI:** `CSE SQL Weak: 60% (Jan) → SQL Workshop → 25% (Feb), Shortlist +14%`.
    2. **Industry Skill-Gap Profiler Agent:** `40% of new Backend JDs ask Docker · 10% of batch Verified → [Schedule Bootcamp]`.
    3. **Predictive Placement Analytics Agent:** Classical `scikit-learn` forecast (`68% likely · 45 early-support candidates`) with per-feature reasons for mentor assignment.
    4. **Drive Management + Auto Allocation & Bulk Mailing:** Raw recruiter email → parsed JD + clash-free calendar slot + versioned Rule `v1`.
    5. **Accreditation Reporting Suite:** 1-click **NAAC / NIRF** Excel & PDF export.
- **Speaker Notes:**
  > "For the T&P Officer, Pramaan replaces 12 disconnected spreadsheets. Our Industry Skill-Gap Agent scans live ATS feeds to warn that 40% of jobs ask for Docker while only 10% of the batch is verified. Our classical ML model flags students needing mentor support 6 months early with transparent feature reasons. And forwarding a recruiter's email drafts the entire drive and clash-free slot automatically."

---

### Slide 8 — Multi-Agent Architecture (`LangGraph`) & Deterministic Law
- **Slide Title:** **AI Agents Handle Extraction & Coaching. Deterministic Code Governs Eligibility & Fairness.**
- **One Core Message:** We never let an LLM decide who is eligible or shortlist-worthy—LangGraph orchestrates AI extraction around pure-code rule engines and human `interrupt()` gates.
- **Visuals to Show:**
  - Clean diagram of our **LangGraph `StateGraph` (`AsyncPostgresSaver`)**:
    - *Blue Nodes (Gemini 2.5 Flash / Live):* JD Two-Pass Parser, Viva Walkthrough, Mock Role Interview, Learning Task Synthesis.
    - *Green Nodes (100% Deterministic Python — `0` LLM calls):* Git-Blame Miner, Versioned JSON Eligibility Engine, Four-Fifths Fairness Auditor, Resume Anti-Hallucination Gate.
    - *Amber Hexagons (`interrupt()` HITL Gates):* Officer Drive Confirm, Shortlist & Fairness Sign-Off, Appeal Override, Mentor Cohort Assignment.
- **Speaker Notes:**
  > "If a judge asks 'Is your eligibility reproducible?', our answer is an unequivocal yes—zero LLM tokens touch eligibility or fairness. LangGraph runs durable Postgres-checkpointed workflows where Gemini handles unstructured JDs and voice vivas, deterministic Python evaluates versioned JSON rules, and LangGraph `interrupt()` halts execution until the officer clicks approve."

---

### Slide 9 — Multi-Tenant Governance, Fairness Tripwire & DPDP Trust Layer
- **Slide Title:** **Enterprise Governance: Postgres RLS, 4/5ths Fairness Tripwire, Hash Audit & Portable VCs**
- **One Core Message:** Trust isn't a policy slide—it is enforced by database triggers, cryptographic signatures, and automated cross-tenant leak tests.
- **Visuals to Show:**
  - 4-quadrant Trust Shield visual:
    1. **DB-Level Tenant Isolation:** `tenant_id + FORCE RLS` + automated `pytest` Cross-Tenant Leak Test (`0` rows leaked between colleges).
    2. **Fairness Tripwire (NYC LL144 / EU AI Act direction):** Blocks shortlist release whenever any gender/category/branch impact ratio `< 0.80` until Officer review.
    3. **Tamper-Evident Audit Chain:** Append-only `audit_log` (`sha256(prev_hash || row)`) streamed live via the **Glass-Box Agent Timeline**.
    4. **DPDP Act 2023 + Skill Passport:** Granular revocable consent, outbound LLM PII redaction, Under-18 profiling ban, and `Ed25519`-signed **Open Badges 3.0 QR**.
- **Speaker Notes:**
  > "Four hard guardrails protect students and colleges: PostgreSQL Row-Level Security verified by an automated cross-tenant leak test; a Fairness Tripwire that pauses any shortlist failing the 0.80 four-fifths rule; a SHA-256 hash-chained audit log streamed live to the UI; and full India DPDP 2023 compliance including 1-click GitHub token revocation and offline-verifiable Open Badges 3.0 credentials."

---

### Slide 10 — Tech Stack & Scale Path (Pilot → University → Multi-College)
- **Slide Title:** **Built on Battle-Tested Open Standards to Scale from One College to an Entire University**
- **One Core Message:** Modular, ₹0-pilot-friendly architecture scales horizontally with per-tenant keys, rate limits, and optional siloed storage.
- **Visuals to Show:**
  - Left: Clean layered stack (`Next.js 15 + TypeScript + shadcn/ui` · `FastAPI + LangGraph + scikit-learn` · `Supabase Postgres 16 + RLS + pgvector` · `Gemini 2.5 + Judge0 CE` · `Open Badges 3.0 Ed25519`).
  - Right: 3-stage rollout staircase:
    - **Stage 1 — Single-College Pilot (`VPPCOE&VA`):** Shared Postgres with `FORCE RLS`, 200–2,000 students, local/container Judge0 worker.
    - **Stage 2 — Affiliated University Cluster:** Hierarchical RBAC (`University → College → Dept → Officer`), university-wide aggregate benchmarks without PII sharing.
    - **Stage 3 — Strict Enterprise / Autonomous Universities:** `storage_mode = siloed_bucket`, per-tenant `AES-256-GCM` KMS keys, dedicated Redis/Judge0 worker pools & tenant RPM quotas.
- **Speaker Notes:**
  > "Our stack pairs Next.js 15 and FastAPI with LangGraph's Postgres checkpointer, Supabase RLS plus pgvector, Gemini, and Judge0. Because tenant_id, hierarchical RBAC, per-tenant Ed25519 signing keys, and storage-isolation modes are built into day-one DDL, a single-college pilot scales cleanly to an entire university cluster."

---

### Slide 11 — Measurable Impact: The 6 Unified Placement KPIs
- **Slide Title:** **Quantifiable Placement Lift: Faster Shortlists, Verified Proof, Higher Offer Conversion**
- **One Core Message:** Replacing resume guesswork with pre-season gap closure and verified matching measurably moves every core T&P metric.
- **Visuals to Show:**
  - Clean before/after comparison table & bar chart of the **6 PS-mandated metrics** *(clearly labelled as Pilot Seeded Simulation + Pre/Post Workshop Benchmark)*:
    - **Time-to-Shortlist:** `4.5 Days (Excel) → 11 Minutes`
    - **Verified Skill Coverage:** `31% → 68%`
    - **Skill-Gap Closure Rate (CSE SQL Pilot):** `60% Weak → 25% Weak`
    - **Shortlist-to-Offer Ratio:** `14.2% → 29.8%`
    - **Forecasted Batch Placement Rate:** `58.0% → 74.5%`
    - **Recruiter Engagement Score:** `84 / 100`
- **Speaker Notes:**
  > "Every metric the PS asks for lives on one unified dashboard. In our 200-student seeded college simulation, automating email-to-shortlist compresses turnaround from four days to 11 minutes, pre-season workshops cut cohort SQL weakness from 60% to 25%, and recruiters interviewing verified candidates double shortlist-to-offer conversion."

---

### Slide 12 — Live Demo Preview, Team & Execution Roadmap
- **Slide Title:** **Live in Our Prototype Today — Ready toScan on Your Phone**
- **One Core Message:** We aren't pitching wireframes—watch Rahul go from an email-triggered drive gap to a live Prove-It Viva and scan his signed Skill Passport QR yourself.
- **Visuals to Show:**
  - Top: 4-beat visual strip of our **5-Minute Live Demo** (`Officer Heatmap & Leak Test` → `Email-to-Drive + Fairness Hold` → `Rahul What-If Simulator` → `Live Viva + Judge0 + Judge Phone QR Scan`).
  - Bottom Left: **4-Person Squad & Role Ownership** (`Frontend/Workspace`, `Frontend/Monaco+Charts`, `Python/LangGraph/Judge0`, `Supabase RLS/ML/VC`).
  - Bottom Right: Post-hackathon 90-day pilot roadmap (`ERP CSV Sync → VPPCOE&VA Mock Drive Pilot → Recruiter Sandbox`).
- **Speaker Notes:**
  > "Everything we just walked through is architected for live verification—from automated cross-tenant RLS leak tests to deterministic eligibility appeals. In our live demo, we'll drop a real recruiter email, trigger the Fairness Tripwire, run Rahul through a live Prove-It Viva and Judge0 modification, and let you scan his Ed25519 Skill Passport right from your phone. Thank you—we're ready for your questions."
