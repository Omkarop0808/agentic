# 07 — 5-Minute Live Demo Storyline, Seed Data Plan & Real-vs-Mocked Matrix
## Pramaan — Built Around the PS's Own "Rahul" Story, Ending on the Hero Moment

---

## 1. Demo Philosophy

Judges watch 25 teams click through dead CRUD tables. Our 5-minute demo:
1. **Uses every exact example from `quasar-problem-statements.pdf` (Pages 16–18)** (`Rahul`, `200 LeetCode problems`, `5 projects`, `Backend Developer`, `Aptitude 21/30`, `Machine 12/20`, `Weak in SQL`, `CSE SQL 60% → 25%`, `Docker 40% JDs vs 10% batch`) so judges subconsciously tick off every line of their own rubric.
2. **Builds escalating tension across Officer → Student → Recruiter** and **ends on the Hero Moment** (*Prove-It Viva + Live Judge0 Modification + Judge scanning the Ed25519 Skill Passport QR with their own phone*).
3. **Never gambles on venue Wi-Fi or room noise:** Push-to-talk audio + `Alt+T` instant Web Speech / Text fallback + local Docker Judge0 + pre-warmed Rahul GitHub repo ensure `0%` stage crash probability.

---

## 2. Minute-by-Minute 5:00 Demo Script

### Act 1 — `0:00 – 0:50` · The Officer Cockpit & Multi-Tenant Trust Layer
- **On Screen:** Open `/officer/cohort-dashboard` logged in as **Prof. Kulkarni (T&P Officer, VPPCOE&VA)** — populated with **200 synthetic students, 10 companies, 3 drives**.
- **Presenter Action & Narration:**
  1. Point to the **6-KPI Executive Strip** and the **Branch × Skill Weakness Heatmap**: *"56.35% graduate employability isn't a talent shortage—it's an evidence and timing failure. Here in CSE, our pre-season Mock Drive caught 60% SQL weakness; after one targeted SQL workshop, verified weakness dropped to 25% and shortlisting rose +14%."*
  2. Click the **Industry Skill-Gap Profiler** alert pill: *"Live ATS ingestion flags that 40% of new Backend JDs demand Docker, while only 10% of our batch has Verified proof."*
  3. Click **"Run RLS Cross-Tenant Leak Test"** in the top trust bar (`4s`): Green badge flashes `0 rows leaked from Tenant B (Govt Polytechnic Mumbai)` + `Audit Chain VALID (#1,048 SHA-256 links)`.

---

### Act 2 — `0:50 – 1:55` · Recruiter Email → Drive Autopilot → Fairness Tripwire → Officer HITL
- **On Screen:** Navigate to `/officer/drive-management` with the right-hand **Glass-Box Live Agent Timeline** open.
- **Presenter Action & Narration:**
  1. Drop a real, messy recruiter email from **FinStack Technologies** (`"Hiring Backend SWE, 14 LPA Dream Tier, visiting next Thursday, min 7.5 CGPA, 0 active backlogs, need hands-on Python, PostgreSQL & Docker"`).
  2. Watch the **Glass-Box Timeline** stream live (`~6s`):
     - `email_jd_two_pass_parser` extracts structured JD + drafts **Eligibility Rule `v1`** JSON AST.
     - `clash_free_calendar_solver` detects a CSE exam clash on Thursday morning and proposes **Friday 10:00 AM**.
     - Graph pauses at **`interrupt()` #1** in the **Officer Approval Queue**.
  3. Officer clicks **Approve Slot & Rule `v1`** → **Deterministic Eligibility Engine** evaluates all 200 students in `35ms` (`0` LLM tokens) → **Fairness Tripwire** flashes amber!
  4. Open **Fairness Check** card: *"IT branch impact ratio is `0.74` (`< 0.80` four-fifths benchmark) because 11 strong IT builders have PostgreSQL/Docker in `Evidence-linked` state awaiting verification. Shortlist release is automatically held until students verify or the Officer signs off."*

---

### Act 3 — `1:55 – 3:05` · Rahul's Student Workspace: Mock Drive Report, Learning Path & What-If Simulator
- **On Screen:** Switch browser profile to **Rahul Sharma (B.E. CSE · Roll `VPP-CSE-042`)** on `/student/skill-profile`.
- **Presenter Action & Narration:**
  1. Show Rahul's dynamic profile auto-built from consented **GitHub (5 repos, read-only OAuth)**, **LeetCode (200 solved)**, and **Python Certificate**—zero uploaded PDF resume.
  2. Click `/student/mock-drive` (completed report card): *"Rahul targeted Backend Developer: **Aptitude 21/30**, **Machine Test 12/20**, **Interview flagged Database Locking** → Plain-language report: 'Weak in SQL + Problem Solving'."*
  3. Show `/student/learning-path`: Rahul completed **2 Judge0 SQL practice sets** and pushed a mini-project PR (`rahul/finstack-ledger-api`), moving **PostgreSQL & Python Backend** to **`Evidence-linked`**.
  4. Click `/student/target-companies` → Toggle **PostgreSQL = Verified** + **Docker = Verified** on the **"What-If" Counterfactual Simulator**:
     - Counter animates live via deterministic rule re-evaluation: **`Eligible Drives: 4 → 11 (+7 drives)` · `Placement Readiness: 31% → 58%`**.
  5. Open `/student/my-drives` → FinStack Backend shows **`Not Eligible (Rule v1)`**: *"Clause `mandatory_verified_backend` failed: PostgreSQL is `Evidence-linked`, requires `Verified`."* Rahul clicks **"Prove It Now"**!

---

### Act 4 — `3:05 – 5:00` · THE HERO MOMENT: "Prove-It" Viva + Live Judge0 Modification + Judge QR Scan
- **On Screen:** Full-screen **Prove-It Authorship Arena** (`/student/viva/[sessionId]`).
- **Presenter Action & Narration:**
  1. **Authorship & Coherence Check (`3:05 – 3:20`):** Left pane highlights `settle_invoice_tx()` from `rahul/finstack-ledger-api/ledger.py`, selected via **`git blame`** (`14 incremental commits over 9 days · Commit Coherence: 0.91 · Zero AI-detector penalties`).
  2. **Live Adaptive Voice Viva (`3:20 – 4:00`):**
     - Click **Start Voice Viva** (Gemini Live `24kHz` audio; presenter or volunteer Judge answers one crisp repo-specific question):
       - *Agent:* *"Rahul, in line 42 of `settle_invoice_tx`, why did you wrap the balance check in `SELECT ... FOR UPDATE` instead of reading balance in Python first?"*
       - *Rahul/Presenter:* *"To lock the ledger row inside the Postgres transaction and prevent race-condition double-spends under concurrent requests."*
       - *Agent:* *"Spot on—that prevents lost updates. Now complete the 90-second live modification in the editor."*
  3. **Live Modification Graded by Judge0 (`4:00 – 4:35`):**
     - Monaco prompt: *"Add an `idempotency_key` guard to `settle_invoice_tx()` so duplicate webhook retries return the existing `tx_id` without debiting twice."*
     - Presenter uncomments/types the 4-line guard and clicks **Submit & Run Hidden Tests**.
     - Local Docker **Judge0 CE** executes 4 hidden SQLite/Python concurrency & retry tests → **`4 / 4 Passed (41ms)`**!
  4. **Payoff & Judge Phone QR Scan (`4:35 – 5:00`):**
     - Skill badge animates **`Evidence-linked → Verified ✓ (Confidence: 0.94 · Valid until 1 Dec 2027)`**.
     - An **Open Badges 3.0 / W3C Verifiable Credential QR Code** renders large on the projector.
     - **Presenter invites a Judge:** *"Scan this QR right now with your phone camera."*
     - Judge's phone opens `/verify/urn:uuid:...` → Green banner: **`Cryptographic Signature Verified (Ed25519 · VPPCOE&VA did:web)`**, displaying commit `a91f3c`, Viva score `9.2/10`, and Judge0 `4/4`.
     - Back on projector: FinStack Backend flips to **`Eligible ✓`**, Rahul clicks **1-Click Tailored Resume** (verified `0` hallucinated claims), and the Glass-Box Audit Chain ticks up to `#1,054`. **End at `4:55`.**

---

## 3. Deterministic Seed-Data Plan (`scripts/seed_demo.py`)

Running `python scripts/seed_demo.py` populates a realistic, mathematically coherent dataset in `< 8` seconds:

| Entity | Seed Count | Purpose in Demo |
|---|---|---|
| **Universities & Tenants (Colleges)** | `1` University (`Mumbai Tech University`) · **`2` Colleges:** Tenant A = `VPPCOE&VA` (`200` students), Tenant B = `Govt Polytechnic Mumbai` (`35` diploma students) | Proves DB-level RLS isolation (`0` leaked rows) + Polytechnic `32.92%` inclusion narrative + non-repo lab evidence. |
| **Students (`VPPCOE&VA`)** | **`200` students** across `CSE (70)`, `IT (60)`, `AI&DS (40)`, `EXTC (30)` — including flagship persona **Rahul Sharma** + `4` under-18 freshman/diploma records (`is_minor=True`) | Makes Cohort Heatmaps, Predictive Risk ML (`68%` forecast, `45` early-support flags), and Four-Fifths Fairness ratios statistically realistic. |
| **Skills Taxonomy** | `45` canonical engineering & core skills mapped to real **ESCO URIs**, **O*NET codes**, and **NSQF Levels 4–7** | Powers ESCO/NSQF compliance badges, `pgvector` semantic JD matching, and Skill Passport VCs. |
| **Student Skill States & Evidence** | `~1,400` `student_skills` rows distributed across `Claimed (35%)`, `Observed (20%)`, `Evidence-linked (22%)`, `Verified (18%)`, `Expired (5%)` (incl. 1-year-old expired Python proof example) | Demonstrates all 5 lifecycle states + expiry prompt immediately on load. |
| **Companies & Industry Signals** | **`10` companies** (`FinStack`, `CloudPulse`, `ByteForge`, `DataWeave`, `Nagarro-style`, `TCS Digital-style`, `EmbeddedSys`, etc.) + `120` parsed ATS JDs | Drives the `"40% JDs ask Docker vs 10% batch Verified"` Industry Skill-Gap alert + Bulk Mailing CRM. |
| **Campus Drives** | **`3` active drives:** (1) `DataWeave Analytics` (`Shortlist Released`), (2) `CloudPulse SRE` (`Fairness Tripwire Hold — 0.74 ratio`), (3) `FinStack Backend` (`Created live from email during Act 2`) | Lets judges inspect every stage of the drive lifecycle without waiting. |
| **Training Interventions** | `2` workshops (`CSE SQL Intensive Workshop: 60% weak → 25% weak`, `Git & Docker Bootcamp: Scheduled`) | Directly renders the PS's before-vs-after ROI chart on Slide 7 & Act 1. |

---

## 4. Honest Real-vs-Mocked Matrix (Hackathon Transparency)

| Subsystem | Real vs. Seeded/Simulated in Demo | Why |
|---|---|---|
| **PostgreSQL RLS, Skill Triggers & SHA-256 Audit Chain** | **100% Real** (Live Supabase Postgres + live `pytest`/SQL leak probe) | Judges will test multi-tenancy and auditability; faking RLS is fatal. |
| **Deterministic Eligibility Engine & What-If Simulator** | **100% Real** (Live JSON AST evaluation across all 200 DB students in `<40ms`) | Core PS non-negotiable; reproducible & appealable on click. |
| **Four-Fifths Fairness Tripwire & LangGraph `interrupt()`** | **100% Real** (`AsyncPostgresSaver` checkpoints + live Officer pause/resume) | Proves genuine human-in-the-loop agentic governance. |
| **Prove-It Viva + Monaco + Judge0 Execution** | **100% Real** (Gemini Live WebSocket + Web Speech fallback + local Docker Judge0 CE) | Hero feature—must survive live judge interaction. |
| **Open Badges 3.0 `Ed25519` VC Signing & QR Verification** | **100% Real** (`PyJWT` `EdDSA` signature + public `/verify/[vcUrn]` route via Cloudflare Tunnel / Vercel URL so judge's phone reaches it) | Judge scanning the QR on their own phone is the mic-drop moment. |
| **Classical ML Placement Risk Model** | **100% Real `scikit-learn` model** trained on the 200-student historical/synthetic cohort CSV with live log-odds feature attributions | Fast, deterministic, interpretable, zero hallucination. |
| **GitHub OAuth & LeetCode GraphQL** | **Real live API** for Rahul's real GitHub/LeetCode account + cached ETag snapshot fallback if GitHub Wi-Fi throttles | Best of both worlds: genuine live ingestion + zero network fragility. |
| **200-Student Cohort & 120 Historical ATS JDs** | **Synthetic Seeded Cohort** + live on-demand ATS fetch (`Greenhouse`/`Ashby` public JSON) button | DPDP-safe (zero real student PII leaked) while keeping live scraper working on click. |
| **Recruiter Email Inbound & Bulk Mailing** | **Simulated In-App T&P Inbox** for instant stage demo + optional Resend SMTP toggle | Avoids 30–90s Gmail IMAP polling lag or spam-folder failures during a 5-minute pitch. |
| **NAAC / NIRF Accreditation Export** | **Real generated multi-sheet `.xlsx` (`openpyxl`) + print-styled PDF** from live tenant SQL aggregates | Exact level of fidelity required—no external government portal API exists anyway. |
