# 05 — Database Schema, RLS Multi-Tenancy, State Machines & Audit Chain
## Pramaan — Supabase PostgreSQL 16 + `pgvector` + Row-Level Security

---

## 1. Core Data-Layer Guarantees

1. **Every Operational Table Carries `tenant_id UUID NOT NULL`:** Enforced via `ENABLE ROW LEVEL SECURITY` + `FORCE ROW LEVEL SECURITY`.
2. **Cryptographic JWT Claims (`app_metadata`, Never `user_metadata`):** Supabase RLS reads `(auth.jwt() -> 'app_metadata' ->> 'tenant_id')::uuid`—which only server-side admin keys can set—preventing any client from spoofing `tenant_id` via `supabase.auth.updateUser()`.
3. **Database-Enforced Skill Integrity:** A `CHECK` constraint and a `BEFORE INSERT OR UPDATE` state-machine trigger guarantee **a skill can never reach `evidence_linked` or `verified` with an empty `evidence_ids` array**, nor jump directly from `claimed` to `verified` without linked proof.
4. **Tamper-Evident Hash-Chained Audit Trail:** `audit_log` rejects `UPDATE` and `DELETE` at the trigger level and computes `row_hash = encode(digest(prev_hash || canonical_row_string, 'sha256'), 'hex')` serialized per tenant via `pg_advisory_xact_lock`.
5. **Immutable Versioned Eligibility Rules:** `eligibility_rules` blocks `UPDATE`/`DELETE`, guaranteeing every `eligibility_decisions` row (`rule_version + inputs_snapshot`) is 100% reproducible for appeals and audits.

---

## 2. Extensions & JWT Security Helper Functions

```sql
-- 001_extensions_and_auth_helpers.sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "vector";

CREATE SCHEMA IF NOT EXISTS app_sec;

-- Server-signed tenant_id from Supabase JWT app_metadata (unforgeable by client)
CREATE OR REPLACE FUNCTION app_sec.current_tenant_id()
RETURNS UUID
LANGUAGE sql STABLE
AS $$
  SELECT NULLIF(auth.jwt() -> 'app_metadata' ->> 'tenant_id', '')::uuid;
$$;

CREATE OR REPLACE FUNCTION app_sec.current_role()
RETURNS TEXT
LANGUAGE sql STABLE
AS $$
  SELECT COALESCE(auth.jwt() -> 'app_metadata' ->> 'role', 'anonymous');
$$;

CREATE OR REPLACE FUNCTION app_sec.current_university_id()
RETURNS UUID
LANGUAGE sql STABLE
AS $$
  SELECT NULLIF(auth.jwt() -> 'app_metadata' ->> 'university_id', '')::uuid;
$$;
```

---

## 3. Complete PostgreSQL DDL (`tenant_id` Across All Tables)

### 3.1 Multi-Tenant Hierarchy & Encrypted VC Keys

```sql
-- 002_tenancy_and_users.sql
CREATE TABLE universities (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  code TEXT UNIQUE NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE tenants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(), -- Canonical tenant_id for each College
  university_id UUID REFERENCES universities(id),
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,                     -- Used in did:web:<host>:tenants:<slug>
  college_tier TEXT NOT NULL DEFAULT 'tier_2'
    CHECK (college_tier IN ('tier_1', 'tier_2', 'tier_3', 'polytechnic')),
  storage_mode TEXT NOT NULL DEFAULT 'shared_rls'
    CHECK (storage_mode IN ('shared_rls', 'siloed_bucket')),
  llm_privacy_mode TEXT NOT NULL DEFAULT 'hybrid_cloud'
    CHECK (llm_privacy_mode IN ('hybrid_cloud', 'strict_local_ollama')),
  rate_limit_rpm INT NOT NULL DEFAULT 120,
  dpdp_retention_days INT NOT NULL DEFAULT 1095, -- 3 years post-graduation default
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Route-less table: private Ed25519 keys encrypted with AES-256-GCM (iv || tag || ciphertext)
CREATE TABLE tenant_signing_keys (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  kid TEXT NOT NULL,                             -- Key ID published in /.well-known/did.json
  public_jwk JSONB NOT NULL,
  encrypted_pkcs8_b64 TEXT NOT NULL,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, kid)
);
REVOKE ALL ON tenant_signing_keys FROM anon, authenticated;

CREATE TABLE departments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  code TEXT NOT NULL,                            -- e.g. 'CSE', 'IT', 'EXTC', 'MECH_POLY'
  name TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, code)
);

CREATE TABLE users (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  department_id UUID REFERENCES departments(id),
  role TEXT NOT NULL CHECK (role IN (
    'university_admin', 'college_admin', 'dept_coordinator',
    'tpo_officer', 'mentor', 'student', 'recruiter'
  )),
  full_name TEXT NOT NULL,
  email TEXT NOT NULL,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, email)
);
```

### 3.2 Students, DPDP Consent Ledger & Standards Taxonomy

```sql
-- 003_students_consents_taxonomy.sql
CREATE TABLE students (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  user_id UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
  department_id UUID NOT NULL REFERENCES departments(id),
  roll_number TEXT NOT NULL,
  graduation_year INT NOT NULL,
  degree_program TEXT NOT NULL CHECK (degree_program IN ('BE_BTECH', 'MTECH_MCA', 'DIPLOMA_POLY')),
  cgpa NUMERIC(4,2) NOT NULL CHECK (cgpa BETWEEN 0 AND 10),
  tenth_pct NUMERIC(5,2) NOT NULL CHECK (tenth_pct BETWEEN 0 AND 100),
  twelfth_or_diploma_pct NUMERIC(5,2) NOT NULL CHECK (twelfth_or_diploma_pct BETWEEN 0 AND 100),
  active_backlogs INT NOT NULL DEFAULT 0 CHECK (active_backlogs >= 0),
  history_backlogs INT NOT NULL DEFAULT 0 CHECK (history_backlogs >= 0),
  academic_verified BOOLEAN NOT NULL DEFAULT FALSE,
  -- Fairness-only attributes: isolated from Recruiter views & ML Risk features
  gender TEXT CHECK (gender IN ('female', 'male', 'non_binary', 'prefer_not_to_say')),
  category TEXT CHECK (category IN ('general', 'obc', 'sc', 'st', 'ews', 'pwd', 'undisclosed')),
  date_of_birth DATE NOT NULL,
  is_minor BOOLEAN NOT NULL DEFAULT FALSE,       -- DPDP Sec 9: disables behavioural/risk profiling if TRUE
  github_username TEXT,
  leetcode_username TEXT,
  target_roles TEXT[] NOT NULL DEFAULT ARRAY['Backend Developer'],
  offer_tier_held TEXT NOT NULL DEFAULT 'unplaced'
    CHECK (offer_tier_held IN ('unplaced', 'regular', 'dream', 'super_dream', 'higher_studies', 'entrepreneur')),
  highest_ctc_lpa NUMERIC(6,2) NOT NULL DEFAULT 0,
  is_blacklisted BOOLEAN NOT NULL DEFAULT FALSE,
  assigned_mentor_id UUID REFERENCES users(id),
  -- Never 'at_risk' without human review (PS ADM-09)
  support_status TEXT NOT NULL DEFAULT 'none'
    CHECK (support_status IN ('none', 'pending_officer_review', 'mentor_assigned', 'dismissed')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, roll_number)
);

-- India DPDP Act 2023 + Rules 2025 Purpose-Scoped Consent Ledger
CREATE TABLE consents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  student_id UUID NOT NULL REFERENCES students(id) ON DELETE CASCADE,
  purpose TEXT NOT NULL CHECK (purpose IN (
    'github_repo_read',
    'leetcode_public_sync',
    'recruiter_skill_profile_share',
    'fairness_aggregate_audit',
    'parental_verifiable_consent_u18'
  )),
  notice_version TEXT NOT NULL DEFAULT 'dpdp-2025-v1.0',
  granted BOOLEAN NOT NULL,
  encrypted_oauth_token TEXT,                    -- Purged immediately on revocation
  guardian_attestation_json JSONB,               -- Required if students.is_minor = TRUE
  granted_at TIMESTAMPTZ,
  revoked_at TIMESTAMPTZ,
  retention_until TIMESTAMPTZ NOT NULL,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, student_id, purpose)
);

-- ESCO / O*NET / India NSQF Aligned Skill Taxonomy (tenant_id = college or global seed tenant)
CREATE TABLE skills_taxonomy (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  canonical_name TEXT NOT NULL,                  -- e.g. 'Docker', 'PostgreSQL', 'FastAPI'
  slug TEXT NOT NULL,
  domain TEXT NOT NULL,                          -- 'backend', 'data', 'devops', 'embedded', 'core'
  esco_uri TEXT,                                 -- e.g. 'http://data.europa.eu/esco/skill/...'
  onet_element_id TEXT,                          -- e.g. '2.B.3.b'
  nsqf_level INT CHECK (nsqf_level BETWEEN 1 AND 10),
  aliases TEXT[] NOT NULL DEFAULT '{}',
  embedding VECTOR(768),                         -- nomic-embed-text:v1.5 (768d unified local/ONNX vector space)
  UNIQUE (tenant_id, slug)
);
CREATE INDEX idx_skills_embedding ON skills_taxonomy USING hnsw (embedding vector_cosine_ops);
```

### 3.3 Evidence Graph, 5-State Skill Machine & Prove-It Viva

```sql
-- 004_evidence_skills_viva.sql
CREATE TYPE skill_lifecycle_state AS ENUM (
  'claimed',          -- Self-declared by student; 0 proof
  'observed',         -- Weak/indirect signal (README mention, unattributed repo manifest, forked repo)
  'evidence_linked',  -- Strong attributed artifact (git blame commits, LeetCode tag stats, cert PDF)
  'verified',         -- Passed Prove-It Viva + Judge0 live task, Mock Machine Test, or Mentor sign-off
  'expired'           -- Proof older than TTL (default 365 days); prompts refresh
);

CREATE TABLE evidence_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  student_id UUID NOT NULL REFERENCES students(id) ON DELETE CASCADE,
  source_type TEXT NOT NULL CHECK (source_type IN (
    'github_authored_commit', 'github_merged_pr', 'leetcode_profile',
    'viva_walkthrough_and_mod', 'mock_machine_judge0',
    'lab_work', 'certificate', 'competition', 'mentor_attestation'
  )),
  source_url TEXT,
  repo_full_name TEXT,
  commit_sha TEXT,
  authored_lines_added INT,
  commit_coherence_score NUMERIC(4,3) CHECK (commit_coherence_score BETWEEN 0 AND 1),
  artifact_sha256 TEXT NOT NULL,
  corroboration_tier TEXT NOT NULL CHECK (corroboration_tier IN ('weak_observed', 'strong_linked', 'verified_proof')),
  mentor_reviewer_id UUID REFERENCES users(id),
  summary_plain TEXT NOT NULL,
  metadata_json JSONB NOT NULL DEFAULT '{}'::jsonb,
  observed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, student_id, artifact_sha256)
);

CREATE TABLE student_skills (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  student_id UUID NOT NULL REFERENCES students(id) ON DELETE CASCADE,
  skill_id UUID NOT NULL REFERENCES skills_taxonomy(id) ON DELETE CASCADE,
  state skill_lifecycle_state NOT NULL DEFAULT 'claimed',
  confidence NUMERIC(4,3) NOT NULL DEFAULT 0.150 CHECK (confidence BETWEEN 0 AND 1),
  evidence_ids UUID[] NOT NULL DEFAULT '{}',
  explanation_plain TEXT NOT NULL,
  factors_json JSONB NOT NULL DEFAULT '[]'::jsonb,
  verified_at TIMESTAMPTZ,
  expires_at TIMESTAMPTZ,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, student_id, skill_id),
  -- HARD PS INVARIANT: Never 'evidence_linked' or 'verified' without >= 1 evidence item
  CONSTRAINT chk_verified_requires_evidence CHECK (
    state NOT IN ('evidence_linked', 'verified')
    OR (cardinality(evidence_ids) >= 1)
  ),
  CONSTRAINT chk_verified_timestamps CHECK (
    state != 'verified' OR (verified_at IS NOT NULL AND expires_at IS NOT NULL)
  )
);

CREATE TABLE viva_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  student_id UUID NOT NULL REFERENCES students(id) ON DELETE CASCADE,
  skill_id UUID NOT NULL REFERENCES skills_taxonomy(id),
  repo_full_name TEXT NOT NULL,
  target_file_path TEXT NOT NULL,
  target_function_name TEXT NOT NULL,
  git_blame_commit_sha TEXT NOT NULL,
  commit_coherence_score NUMERIC(4,3) NOT NULL,
  mode TEXT NOT NULL DEFAULT 'voice_gemini_live' CHECK (mode IN ('voice_gemini_live', 'text_fallback')),
  viva_questions_and_turns JSONB NOT NULL DEFAULT '[]'::jsonb,
  walkthrough_score NUMERIC(4,2) CHECK (walkthrough_score BETWEEN 0 AND 10),
  live_mod_prompt TEXT NOT NULL,
  live_mod_starter_code TEXT NOT NULL,
  live_mod_submitted_code TEXT,
  judge0_tests_passed INT DEFAULT 0,
  judge0_tests_total INT NOT NULL DEFAULT 4,
  final_confidence NUMERIC(4,3),
  passed BOOLEAN,
  status TEXT NOT NULL DEFAULT 'in_progress' CHECK (status IN ('in_progress', 'completed', 'abandoned')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  completed_at TIMESTAMPTZ
);
```

### 3.4 Mock Drives, Learning Paths, Campus Drives, Deterministic Eligibility & Governance

```sql
-- 005_mock_learning_drives_governance.sql
CREATE TABLE question_bank (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  round_type TEXT NOT NULL CHECK (round_type IN ('aptitude', 'machine_coding', 'role_interview')),
  role_tag TEXT NOT NULL,
  topic TEXT NOT NULL,                           -- e.g. 'SQL Joins', 'Arrays', 'Quant', 'Concurrency'
  difficulty TEXT NOT NULL CHECK (difficulty IN ('easy', 'medium', 'hard')),
  prompt_md TEXT NOT NULL,
  mcq_options JSONB,
  mcq_correct_idx INT,
  judge0_language_ids INT[],
  starter_code_json JSONB,
  hidden_test_cases_json JSONB,                  -- Never returned to Student API
  approved_by_officer UUID REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
REVOKE SELECT (mcq_correct_idx, hidden_test_cases_json) ON question_bank FROM anon, authenticated;

CREATE TABLE mock_drives (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  student_id UUID NOT NULL REFERENCES students(id) ON DELETE CASCADE,
  target_role TEXT NOT NULL,
  aptitude_question_ids UUID[] NOT NULL,         -- 30 unique stratified Qs per student
  machine_question_ids UUID[] NOT NULL,          -- 2 coding Qs x 10 marks
  aptitude_score INT CHECK (aptitude_score BETWEEN 0 AND 30),
  machine_score NUMERIC(4,1) CHECK (machine_score BETWEEN 0 AND 20),
  interview_score NUMERIC(4,1) CHECK (interview_score BETWEEN 0 AND 20),
  weak_topics TEXT[] NOT NULL DEFAULT '{}',
  personal_report_json JSONB,                    -- Score breakdown, where marks lost, plain-English feedback
  status TEXT NOT NULL DEFAULT 'aptitude_in_progress'
    CHECK (status IN ('aptitude_in_progress', 'machine_in_progress', 'interview_in_progress', 'completed')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  completed_at TIMESTAMPTZ
);

CREATE TABLE learning_paths (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  student_id UUID NOT NULL REFERENCES students(id) ON DELETE CASCADE,
  source_mock_drive_id UUID REFERENCES mock_drives(id),
  target_role TEXT NOT NULL,
  gap_skill_ids UUID[] NOT NULL,
  status TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'completed')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE learning_tasks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  learning_path_id UUID NOT NULL REFERENCES learning_paths(id) ON DELETE CASCADE,
  student_id UUID NOT NULL REFERENCES students(id) ON DELETE CASCADE,
  skill_id UUID NOT NULL REFERENCES skills_taxonomy(id),
  task_type TEXT NOT NULL CHECK (task_type IN ('judge0_practice_set', 'mini_project_repo', 'lab_record')),
  title TEXT NOT NULL,
  instructions_md TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'todo' CHECK (status IN ('todo', 'in_progress', 'proof_linked')),
  produced_evidence_id UUID REFERENCES evidence_items(id),
  completed_at TIMESTAMPTZ
);

CREATE TABLE companies (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  industry TEXT NOT NULL,
  tier TEXT NOT NULL DEFAULT 'regular' CHECK (tier IN ('regular', 'dream', 'super_dream')),
  hr_contact_email TEXT NOT NULL,
  approved_recruiter_ids UUID[] NOT NULL DEFAULT '{}',
  bulk_mail_status TEXT NOT NULL DEFAULT 'not_contacted'
    CHECK (bulk_mail_status IN ('not_contacted', 'sent', 'opened', 'replied', 'drive_created')),
  last_contacted_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE drives (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  company_id UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  role_title TEXT NOT NULL,
  offer_tier TEXT NOT NULL CHECK (offer_tier IN ('regular', 'dream', 'super_dream')),
  ctc_lpa NUMERIC(6,2) NOT NULL,
  fixed_lpa NUMERIC(6,2),
  source_email_raw TEXT,
  jd_text TEXT NOT NULL,
  jd_baseline_sha256 TEXT NOT NULL,              -- Role Change Radar drift check
  jd_embedding VECTOR(768),
  slot_start TIMESTAMPTZ,
  slot_end TIMESTAMPTZ,
  active_rule_version INT NOT NULL DEFAULT 1,
  status TEXT NOT NULL DEFAULT 'draft_pending_approval' CHECK (status IN (
    'draft_pending_approval', 'scheduled_open', 'shortlist_fairness_hold',
    'shortlist_pending_approval', 'shortlist_released', 'interviews_ongoing', 'completed'
  )),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Append-Only Versioned Eligibility Rules (JSON AST)
CREATE TABLE eligibility_rules (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  drive_id UUID NOT NULL REFERENCES drives(id) ON DELETE CASCADE,
  version INT NOT NULL,
  rules_json JSONB NOT NULL,
  created_by UUID NOT NULL REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, drive_id, version)
);

CREATE TABLE eligibility_decisions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  drive_id UUID NOT NULL REFERENCES drives(id) ON DELETE CASCADE,
  student_id UUID NOT NULL REFERENCES students(id) ON DELETE CASCADE,
  rule_version INT NOT NULL,
  inputs_snapshot JSONB NOT NULL,                -- Exact frozen academic + skill state snapshot
  eligible BOOLEAN NOT NULL,
  passed_clauses TEXT[] NOT NULL DEFAULT '{}',
  failed_clauses JSONB NOT NULL DEFAULT '[]'::jsonb,
  applied BOOLEAN NOT NULL DEFAULT FALSE,
  shortlisted BOOLEAN NOT NULL DEFAULT FALSE,
  offer_extended BOOLEAN NOT NULL DEFAULT FALSE,
  appeal_status TEXT NOT NULL DEFAULT 'none'
    CHECK (appeal_status IN ('none', 'pending_officer', 'approved_override', 'rejected')),
  appeal_reason TEXT,
  appeal_evidence_id UUID REFERENCES evidence_items(id),
  officer_override_by UUID REFERENCES users(id),
  officer_override_note TEXT,
  evaluated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, drive_id, student_id, rule_version)
);

-- LangGraph interrupt() Human-in-the-Loop Approval Queue
CREATE TABLE approvals (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  langgraph_thread_id TEXT NOT NULL,
  langgraph_interrupt_id TEXT NOT NULL,
  action_type TEXT NOT NULL CHECK (action_type IN (
    'confirm_drive_and_slot',
    'release_shortlist_to_recruiter',
    'resolve_eligibility_appeal',
    'assign_mentor_support_cohort',
    'acknowledge_fairness_disparity'
  )),
  summary_plain TEXT NOT NULL,
  proposed_payload JSONB NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending', 'approved', 'edited_approved', 'rejected')),
  decided_by UUID REFERENCES users(id),
  decision_note TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  decided_at TIMESTAMPTZ
);

CREATE TABLE fairness_reports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  drive_id UUID NOT NULL REFERENCES drives(id) ON DELETE CASCADE,
  dimension TEXT NOT NULL CHECK (dimension IN ('gender', 'category', 'branch', 'college_tier')),
  group_metrics JSONB NOT NULL,                  -- [{group, eligible_n, selected_n, rate, impact_ratio, small_sample}]
  min_impact_ratio NUMERIC(4,3) NOT NULL,
  four_fifths_passed BOOLEAN NOT NULL,           -- FALSE if min_impact_ratio < 0.800 (with n >= 5)
  tripwire_triggered BOOLEAN NOT NULL,
  approval_id UUID REFERENCES approvals(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE credentials (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  student_id UUID NOT NULL REFERENCES students(id) ON DELETE CASCADE,
  student_skill_id UUID NOT NULL REFERENCES student_skills(id) ON DELETE CASCADE,
  vc_urn TEXT UNIQUE NOT NULL,                   -- urn:uuid:...
  vc_jwt TEXT NOT NULL,                          -- Signed EdDSA Open Badges 3.0 vc+jwt
  vc_document JSONB NOT NULL,
  revoked BOOLEAN NOT NULL DEFAULT FALSE,
  issued_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  expires_at TIMESTAMPTZ NOT NULL
);

CREATE TABLE training_interventions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  department_id UUID REFERENCES departments(id),
  skill_id UUID NOT NULL REFERENCES skills_taxonomy(id),
  title TEXT NOT NULL,                           -- e.g. 'CSE Intensive SQL & Query Optimization Workshop'
  pre_weak_pct NUMERIC(5,2) NOT NULL,            -- e.g. 60.00
  post_weak_pct NUMERIC(5,2),                    -- e.g. 25.00
  pre_shortlist_pct NUMERIC(5,2),
  post_shortlist_pct NUMERIC(5,2),
  scheduled_date DATE NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE industry_skill_signals (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  skill_id UUID NOT NULL REFERENCES skills_taxonomy(id),
  window_days INT NOT NULL DEFAULT 30,
  sampled_jds_count INT NOT NULL,
  jd_demand_pct NUMERIC(5,2) NOT NULL,           -- e.g. 40.00% of Backend JDs ask Docker
  cohort_verified_pct NUMERIC(5,2) NOT NULL,     -- e.g. 10.00% of batch Verified
  gap_delta_pct NUMERIC(5,2) NOT NULL,           -- +30.00% alert
  sample_sources JSONB NOT NULL DEFAULT '[]'::jsonb,
  computed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Postgres-Backed Async Worker Queue (FOR UPDATE SKIP LOCKED — zero mandatory cloud Redis)
CREATE TABLE job_queue (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  job_type TEXT NOT NULL CHECK (job_type IN ('github_ingest', 'industry_jd_scan', 'risk_ml_batch')),
  payload_json JSONB NOT NULL DEFAULT '{}'::jsonb,
  status TEXT NOT NULL DEFAULT 'queued' CHECK (status IN ('queued', 'running', 'completed', 'failed')),
  attempts INT NOT NULL DEFAULT 0,
  last_error TEXT,
  run_after TIMESTAMPTZ NOT NULL DEFAULT now(),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  completed_at TIMESTAMPTZ
);
CREATE INDEX idx_job_queue_poll ON job_queue (status, run_after) WHERE status = 'queued';
```

---

## 4. Skill Lifecycle State Machine (`student_skills`)

### 4.1 Allowed State Transitions

```mermaid
stateDiagram-v2
    [*] --> claimed : Student adds skill manually
    [*] --> observed : Repo README / fork / unattributed manifest
    [*] --> evidence_linked : Authored commits / LeetCode / Cert uploaded
    claimed --> observed : Weak signal ingested
    claimed --> evidence_linked : Strong attributed artifact linked
    observed --> evidence_linked : Authored commits / PR / Lab uploaded
    evidence_linked --> verified : Prove-It Viva + Judge0 PASS or Mentor Sign-Off
    verified --> expired : now() > expires_at (365d TTL) or Consent Revoked
    expired --> evidence_linked : Fresh commit / practice task linked
    expired --> verified : Re-verified via Viva / Machine Test
```

### 4.2 Database Trigger Enforcing Legal Transitions

```sql
-- 006_skill_state_machine_trigger.sql
CREATE OR REPLACE FUNCTION enforce_skill_state_machine()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
  v_has_verified_proof BOOLEAN;
BEGIN
  -- 1. Enforce legal state transitions on UPDATE
  IF TG_OP = 'UPDATE' THEN
    IF OLD.state = 'claimed' AND NEW.state = 'verified' THEN
      RAISE EXCEPTION 'Illegal skill transition: claimed -> verified requires passing through evidence_linked first';
    END IF;
    IF OLD.state = 'verified' AND NEW.state IN ('claimed', 'observed') THEN
      RAISE EXCEPTION 'Illegal downgrade from verified to %; expire the skill instead', NEW.state;
    END IF;
  END IF;

  -- 2. On BOTH INSERT and UPDATE, entering 'verified' requires >=1 linked 'verified_proof' evidence item
  IF NEW.state = 'verified' THEN
    SELECT EXISTS (
      SELECT 1 FROM evidence_items e
      WHERE e.tenant_id = NEW.tenant_id
        AND e.student_id = NEW.student_id
        AND e.id = ANY(NEW.evidence_ids)
        AND e.corroboration_tier = 'verified_proof'
    ) INTO v_has_verified_proof;

    IF NOT v_has_verified_proof THEN
      RAISE EXCEPTION 'Cannot mark skill verified without at least one verified_proof evidence item (Viva+Judge0, Mock Machine, or Mentor Attestation)';
    END IF;

    NEW.verified_at := COALESCE(NEW.verified_at, now());
    NEW.expires_at  := COALESCE(NEW.expires_at, NEW.verified_at + INTERVAL '365 days');
  END IF;

  NEW.updated_at := now();
  RETURN NEW;
END;
$$;

CREATE TRIGGER trg_student_skills_state
BEFORE INSERT OR UPDATE ON student_skills
FOR EACH ROW EXECUTE FUNCTION enforce_skill_state_machine();
```

---

## 5. Tamper-Evident Hash-Chained Audit Log (`audit_log`)

```sql
-- 007_hash_chained_audit_log.sql
CREATE TABLE audit_log (
  seq BIGSERIAL PRIMARY KEY,
  id UUID NOT NULL UNIQUE DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE RESTRICT,
  actor_user_id UUID REFERENCES users(id),
  actor_role TEXT NOT NULL,                      -- 'student', 'tpo_officer', 'recruiter', 'agent', 'system'
  agent_node TEXT,                               -- e.g. 'eligibility_engine', 'prove_it_viva', 'fairness_auditor'
  event_type TEXT NOT NULL,                      -- e.g. 'SKILL_VERIFIED', 'ELIGIBILITY_EVALUATED', 'SHORTLIST_APPROVED'
  entity_type TEXT NOT NULL,
  entity_id TEXT NOT NULL,
  payload JSONB NOT NULL,
  prev_hash TEXT NOT NULL,
  row_hash TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_tenant_seq ON audit_log (tenant_id, seq DESC);

CREATE OR REPLACE FUNCTION audit_log_chain_hash()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
  v_prev_hash TEXT;
  v_canonical TEXT;
BEGIN
  -- Serialize concurrent writes within the same tenant so the hash chain never forks
  PERFORM pg_advisory_xact_lock(hashtext(NEW.tenant_id::text));

  SELECT row_hash INTO v_prev_hash
  FROM audit_log
  WHERE tenant_id = NEW.tenant_id
  ORDER BY seq DESC
  LIMIT 1;

  NEW.prev_hash := COALESCE(v_prev_hash, 'GENESIS_00000000000000000000000000000000000000000000000000000000');
  NEW.created_at := COALESCE(NEW.created_at, clock_timestamp());

  v_canonical := concat_ws('|',
    NEW.tenant_id::text,
    COALESCE(NEW.actor_user_id::text, 'SYSTEM'),
    NEW.actor_role,
    COALESCE(NEW.agent_node, ''),
    NEW.event_type,
    NEW.entity_type,
    NEW.entity_id,
    NEW.payload::text,
    NEW.prev_hash,
    extract(epoch FROM NEW.created_at)::text
  );

  NEW.row_hash := encode(digest(v_canonical, 'sha256'), 'hex');
  RETURN NEW;
END;
$$;

CREATE TRIGGER trg_audit_log_hash
BEFORE INSERT ON audit_log
FOR EACH ROW EXECUTE FUNCTION audit_log_chain_hash();

CREATE OR REPLACE FUNCTION prevent_mutation()
RETURNS TRIGGER LANGUAGE plpgsql AS $$
BEGIN
  RAISE EXCEPTION 'Table % is append-only and immutable', TG_TABLE_NAME;
END;
$$;

CREATE TRIGGER trg_audit_log_immutable
BEFORE UPDATE OR DELETE ON audit_log
FOR EACH ROW EXECUTE FUNCTION prevent_mutation();

CREATE TRIGGER trg_eligibility_rules_immutable
BEFORE UPDATE OR DELETE ON eligibility_rules
FOR EACH ROW EXECUTE FUNCTION prevent_mutation();
```

---

## 6. Versioned Eligibility Rules JSON Schema (`eligibility_rules.rules_json`)

Deterministic JSON AST evaluated in pure Python (`0` LLM calls), capturing real Indian T&P rules (CGPA, 10th/12th, backlogs, branches, skill state requirements, and Dream-tier 1.5x CTC upgrade locks):

```json
{
  "schema_version": "1.0",
  "drive_tier": "dream",
  "drive_ctc_lpa": 14.0,
  "all_of": [
    { "clause_id": "min_cgpa", "field": "cgpa", "op": ">=", "value": 7.5, "label": "CGPA >= 7.50" },
    { "clause_id": "min_10th", "field": "tenth_pct", "op": ">=", "value": 60.0, "label": "10th Marks >= 60%" },
    { "clause_id": "min_12th", "field": "twelfth_or_diploma_pct", "op": ">=", "value": 60.0, "label": "12th / Diploma >= 60%" },
    { "clause_id": "zero_active_backlogs", "field": "active_backlogs", "op": "==", "value": 0, "label": "Zero Active Backlogs" },
    { "clause_id": "allowed_branches", "field": "department_code", "op": "in", "value": ["CSE", "IT", "AIDS"], "label": "Branch in CSE / IT / AI&DS" },
    { "clause_id": "not_blacklisted", "field": "is_blacklisted", "op": "==", "value": false, "label": "Clear T&P Conduct Standing" },
    {
      "clause_id": "one_offer_dream_upgrade",
      "policy": "allow_if_unplaced_or_ctc_multiplier",
      "multiplier": 1.5,
      "label": "Unplaced OR Dream Upgrade (>= 1.5x current highest CTC)"
    },
    {
      "clause_id": "mandatory_verified_backend",
      "skill_gate": {
        "slugs": ["python", "postgresql"],
        "min_state": "verified",
        "match": "all"
      },
      "label": "Verified proof in both Python and PostgreSQL"
    },
    {
      "clause_id": "preferred_container_skill",
      "skill_gate": {
        "slugs": ["docker", "kubernetes"],
        "min_state": "evidence_linked",
        "match": "any"
      },
      "label": "At least Evidence-linked in Docker or Kubernetes"
    }
  ]
}
```

---

## 7. Row-Level Security (RLS) Policies

```sql
-- 008_rls_policies.sql
DO $$
DECLARE
  t TEXT;
BEGIN
  FOREACH t IN ARRAY ARRAY[
    'departments','users','students','consents','skills_taxonomy',
    'evidence_items','student_skills','viva_sessions','question_bank',
    'mock_drives','learning_paths','learning_tasks','companies','drives',
    'eligibility_rules','eligibility_decisions','approvals',
    'fairness_reports','credentials','training_interventions',
    'industry_skill_signals','job_queue','audit_log'
  ]
  LOOP
    EXECUTE format('ALTER TABLE %I ENABLE ROW LEVEL SECURITY;', t);
    EXECUTE format('ALTER TABLE %I FORCE ROW LEVEL SECURITY;', t);

    -- Baseline Tenant Boundary Policy: zero cross-college reads or writes
    EXECUTE format($pol$
      CREATE POLICY tenant_isolation_select ON %I
      FOR SELECT TO authenticated
      USING (tenant_id = app_sec.current_tenant_id());
    $pol$, t);

    EXECUTE format($pol$
      CREATE POLICY tenant_isolation_write ON %I
      FOR ALL TO authenticated
      USING (tenant_id = app_sec.current_tenant_id())
      WITH CHECK (tenant_id = app_sec.current_tenant_id());
    $pol$, t);
  END LOOP;
END;
$$;

-- Fine-grained intra-tenant RBAC refinement on `students`:
-- Students read/edit own record; Officers/Coords read tenant cohort;
-- Recruiters ONLY see students with active 'recruiter_skill_profile_share' consent!
DROP POLICY tenant_isolation_select ON students;

CREATE POLICY students_role_scoped_select ON students
FOR SELECT TO authenticated
USING (
  tenant_id = app_sec.current_tenant_id()
  AND (
    user_id = auth.uid()
    OR app_sec.current_role() IN ('college_admin', 'tpo_officer', 'dept_coordinator', 'mentor')
    OR (
      app_sec.current_role() = 'recruiter'
      AND EXISTS (
        SELECT 1 FROM consents c
        WHERE c.tenant_id = students.tenant_id
          AND c.student_id = students.id
          AND c.purpose = 'recruiter_skill_profile_share'
          AND c.granted = TRUE
          AND c.revoked_at IS NULL
      )
    )
  )
);

-- Read-Only Cross-College KPI Rollup for `university_admin` (Zero Student PII Exposed)
CREATE OR REPLACE FUNCTION app_sec.get_university_kpi_rollup()
RETURNS TABLE (
  tenant_id UUID,
  college_name TEXT,
  college_tier TEXT,
  total_students BIGINT,
  placed_students BIGINT,
  placement_rate_pct NUMERIC(5,2),
  verified_skill_rows BIGINT
)
LANGUAGE plpgsql SECURITY DEFINER STABLE
SET search_path = public, app_sec
AS $$
BEGIN
  IF app_sec.current_role() != 'university_admin' THEN
    RAISE EXCEPTION 'Access denied: university_admin role required';
  END IF;

  RETURN QUERY
  SELECT
    t.id,
    t.name,
    t.college_tier,
    COUNT(DISTINCT s.id) AS total_students,
    COUNT(DISTINCT s.id) FILTER (WHERE s.offer_tier_held IN ('regular', 'dream', 'super_dream')) AS placed_students,
    ROUND(
      100.0 * COUNT(DISTINCT s.id) FILTER (WHERE s.offer_tier_held IN ('regular', 'dream', 'super_dream'))
      / NULLIF(COUNT(DISTINCT s.id), 0), 2
    ) AS placement_rate_pct,
    COUNT(ss.id) FILTER (WHERE ss.state = 'verified') AS verified_skill_rows
  FROM tenants t
  LEFT JOIN students s ON s.tenant_id = t.id
  LEFT JOIN student_skills ss ON ss.tenant_id = t.id AND ss.student_id = s.id
  WHERE t.university_id = app_sec.current_university_id()
  GROUP BY t.id, t.name, t.college_tier;
END;
$$;
```

---

## 8. Automated Cross-Tenant Leak Test (`pytest` + SQL Harness)

Run on every CI commit and wired to a live **"Run Cross-Tenant Leak Test"** button on the Officer Governance page (`/officer/governance-tenants`):

```python
# tests/security/test_rls_cross_tenant_leak.py
import json
import pytest
import psycopg

TENANT_A = "11111111-1111-1111-1111-111111111111"  # VPPCOE&VA (Pilot College)
TENANT_B = "22222222-2222-2222-2222-222222222222"  # Govt Polytechnic Mumbai
OFFICER_A_UID = "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"


def assume_jwt(cur: psycopg.Cursor, uid: str, tenant_id: str, role: str) -> None:
    claims = json.dumps({
        "sub": uid,
        "role": "authenticated",
        "app_metadata": {"tenant_id": tenant_id, "role": role},
    })
    cur.execute("SET LOCAL ROLE authenticated;")
    cur.execute("SELECT set_config('request.jwt.claims', %s, true);", (claims,))


def test_cross_tenant_read_and_write_blocked(db_conn: psycopg.Connection):
    with db_conn.transaction():
        cur = db_conn.cursor()
        assume_jwt(cur, OFFICER_A_UID, TENANT_A, "tpo_officer")

        # 1. Cross-tenant SELECT must return 0 rows for College B across every sensitive table
        for table in ("students", "student_skills", "evidence_items", "drives", "audit_log"):
            cur.execute(f"SELECT count(*) FROM {table} WHERE tenant_id = %s;", (TENANT_B,))
            leaked_rows = cur.fetchone()[0]
            assert leaked_rows == 0, f"CRITICAL RLS LEAK: {leaked_rows} rows leaked from {table}!"

        # 2. Cross-tenant INSERT with forged tenant_id = TENANT_B must raise InsufficientPrivilege
        with pytest.raises(psycopg.errors.InsufficientPrivilege):
            cur.execute(
                """
                INSERT INTO companies (tenant_id, name, industry, hr_contact_email)
                VALUES (%s, 'Forged Corp', 'Software', 'hr@forged.example')
                """,
                (TENANT_B,),
            )
```
