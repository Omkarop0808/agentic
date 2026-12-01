# 04 — LangGraph Multi-Agent Design, HITL Interrupts, Deterministic Engines & Risk ML
## Pramaan — `langgraph==1.2.x` + `AsyncPostgresSaver` + Zero-LLM Governance Gates

---

## 1. Non-Negotiable Agent Engineering Rules

1. **Eligibility & Fairness Are 100% Deterministic Code (`0` LLM Calls):**
   - `deterministic_eligibility_node` evaluates versioned JSON AST rules (`eligibility_rules.rules_json`) against frozen student snapshots. Same `rule_version` + same `inputs_snapshot` = identical boolean & clause trace forever.
   - `four_fifths_fairness_node` computes exact selection rates and `impact_ratio = rate(group) / max_rate(dimension)` across `gender`, `category`, `branch`, and `college_tier`.
2. **Placement Risk Is Classical Interpretable ML (`0` LLM Calls for Scoring):**
   - Uses a calibrated `scikit-learn` `LogisticRegression` / `HistGradientBoostingClassifier` over **8 strictly non-demographic competency & engagement features** (protected attributes `gender`, `category`, and `is_minor` are excluded by schema; under-18 students are skipped per DPDP Section 9). Outputs calibrated placement probability + top feature-level reasons, and routes straight to an **Officer `interrupt()` queue** for mentor assignment—never auto-labelling a student `"at-risk"` or `"failing"`.
3. **Explicit `StateGraph` + `Command` (No Deprecated Wrappers):**
   - Per LangGraph `v1.2.24` architecture guidelines, we avoid maintenance-only `langgraph-supervisor` and wire explicit `StateGraph` nodes using `typing_extensions.TypedDict`, `Command(goto=..., update=...)`, and `Send` parallel fan-out.
4. **Replay-Safe Human-in-the-Loop (`interrupt()`):**
   - Because `Command(resume=...)` re-executes the paused node from line 1, **every `interrupt()` lives in a dedicated side-effect-free gate node** (`*_approval_gate`). Computation happens upstream; DB publication, emails, and recruiter visibility unlock strictly downstream.
5. **Universal Audit & Timeline Decorator (`@audited_node`):**
   - Every graph node is wrapped by `@audited_node`, which atomically appends an immutable row to `audit_log` (triggering the Postgres `SHA-256` hash chain) and publishes a live event to the **Glass-Box Agent Timeline** SSE stream.

---

## 2. LangGraph Topology Diagram

```mermaid
flowchart TB
    subgraph StuGraph["Graph 1: Student Competency & Verification Graph"]
        S1["consent_guard_node (Deterministic)"] --> S2["repo_and_leetcode_miner (Deterministic)"]
        S2 --> S3["taxonomy_mapper_node (Deterministic + pgvector)"]
        S3 --> S4["prove_it_function_picker (Deterministic git blame)"]
        S4 --> S5["viva_interviewer_node (Gemini Live / Flash)"]
        S5 --> S5V["viva_turn_validator (Deterministic Zero-LLM Check)"]
        S5V -->|"3 turns complete"| S6["live_mod_judge0_grader (Deterministic Judge0)"]
        S6 -->|"Passed"| S7["vc_passport_signer (Deterministic Ed25519)"]
        S3 --> S8["gap_and_path_planner (Deterministic Diff + Gemini Tasks)"]
    end

    subgraph MockGraph["Graph 2: 3-Round Mock Drive Graph"]
        M1["aptitude_sampler_30q (Deterministic Stratified)"] --> M2["machine_test_judge0_2x10 (Deterministic Judge0)"]
        M2 --> M3["role_interview_agent (Gemini Flash + Turn Validator)"]
        M3 --> M4["personal_report_synthesizer (Deterministic Scores + Gemini Summary)"]
        M4 --> S8
    end

    subgraph DriveGraph["Graph 3: Officer Drive Autopilot & Governance Graph"]
        D1["email_jd_two_pass_parser (Gemini Flash + PII Redactor)"] --> D2["clash_free_calendar_solver (Deterministic Interval Tree)"]
        D2 --> INT1[["INTERRUPT #1: officer_drive_confirm_gate"]]
        INT1 -->|"Approved"| D3["lock_rule_version_node (Deterministic DB)"]
        D3 --> D4["deterministic_eligibility_node (100% Deterministic JSON AST)"]
        D4 --> D5["four_fifths_fairness_node (100% Deterministic < 0.80 Tripwire)"]
        D5 --> INT2[["INTERRUPT #2: officer_shortlist_release_gate"]]
        INT2 -->|"Officer Signs Off"| D6["publish_shortlist_and_notify (Downstream Side Effects)"]
    end

    subgraph BatchAgents["Graph 4 & 5: Proactive Intelligence Agents"]
        B1["industry_jd_scraper (Deterministic ATS Feeds + Tavily)"] --> B2["skill_trend_normalizer (Gemini Flash + Cohort Delta Math)"]
        R1["placement_risk_ml_scorer (Classical ML + Feature Attributions)"] --> INT3[["INTERRUPT #3: officer_mentor_assignment_gate"]]
        INT3 -->|"Officer Assigns Mentors"| R2["apply_mentor_assignments_node"]
    end
```

---

## 3. Complete Node Catalog (Inputs, Outputs, Tools, Mode)

| Node Name | Execution Type | Inputs | Outputs (`State` Update) | External Tools / Services |
|---|---|---|---|---|
| `consent_guard_node` | **Deterministic** | `tenant_id, student_id, required_purpose` | `consent_valid, token_ref` | Supabase `consents` query |
| `repo_and_leetcode_miner` | **Deterministic** | `github_username, token_ref, leetcode_username` | `raw_evidence[], commit_coherence_by_repo` | GitHub REST/GraphQL (`blame`, unified `+` diffs, non-fork filter), LeetCode GraphQL |
| `non_repo_evidence_parser` | **Hybrid** (`Gemini Flash` OCR/parse + **Deterministic** SHA-256 & Mentor gate) | `uploaded_file_url, evidence_type` | `raw_evidence[]` | `pii_interceptor`, Gemini `2.5-flash` (`thinking_budget=0`), Supabase Storage |
| `taxonomy_mapper_node` | **Deterministic + Vector** | `extracted_skill_terms[]` | `mapped_skills[{skill_id, esco_uri, nsqf_level, state}]` | Exact alias lookup → `pgvector` HNSW cosine `>= 0.86` (`nomic-embed-text:v1.5` 768d via Ollama `/api/embed` or `fastembed`) |
| `prove_it_function_picker` | **Deterministic** | `student_id, skill_id, repo_evidence` | `target_file, target_fn, blame_sha, mod_spec` | Python AST / regex symbol extractor over student-authored `+` diff hunks |
| `viva_interviewer_node` | **LLM** (`Gemini Live` audio / `Gemini Flash` fallback) | `target_fn_code, viva_turns, turn_idx` | `candidate_question` | Gemini Live WebSocket (`GatedLiveRequestQueue`) or Flash HTTP |
| `viva_turn_validator` | **Deterministic (Zero-LLM)** | `candidate_question, target_fn_code` | `validated_question` or triggers 1 retry | Regex checks: `<= 280` chars, single `?`, zero code-answer leak |
| `live_mod_judge0_grader` | **Deterministic** | `submitted_code, hidden_tests[]` | `judge0_passed, final_confidence, new_skill_state` | Local Docker **Judge0 CE** `/submissions/batch` |
| `vc_passport_signer` | **Deterministic** | `student_skill_id, evidence_ids[]` | `vc_urn, vc_jwt, qr_url` | `tenant_signing_keys` (`AES-256-GCM` unwrap) + `PyJWT` (`EdDSA` / `Ed25519`) |
| `aptitude_sampler_30q` | **Deterministic** | `student_id, target_role` | `aptitude_q_ids[30]` | Stratified SQL sampler (`10 Quant + 10 Logical + 10 Domain`, seed-deduped) |
| `machine_test_judge0_2x10` | **Deterministic** | `code_submissions[2]` | `machine_score (0..20), topic_losses[]` | **Judge0 CE** hidden test runner |
| `role_interview_agent` | **LLM** (`Gemini Flash`) | `target_role, transcript` | `interview_score, rubric_notes` | Gemini `2.5-flash` structured JSON rubric |
| `personal_report_synthesizer` | **Hybrid** (**Deterministic** math + **LLM** plain prose) | `round_scores, topic_losses` | `personal_report_json, weak_topics[]` | Pure Python topic aggregator + Gemini summary |
| `gap_and_path_planner` | **Hybrid** (**Deterministic** set diff + **LLM** task specs) | `verified_skills, weak_topics, target_role` | `learning_path_id, tasks[]` | ESCO/JD skill set diff + Gemini `2.5-flash` mini-project builder |
| `tailored_resume_generator` | **Hybrid** (**LLM** phrasing + **Deterministic** `check_resume.py` gate) | `verified_profile, target_jd` | `resume_pdf_url, fact_check_report` | Gemini bullet framing + zero-LLM `new_numbers` / `new_terms` blocker |
| `what_if_simulator` | **Deterministic + Classical ML** | `student_id, hypothetical_skill_slugs[]` | `delta_eligible_drives, prob_before, prob_after` | Re-runs `eligibility_engine` across open drives + `placement_risk_ml` (`<40ms`) |
| `email_jd_two_pass_parser` | **LLM** (`Gemini Flash` Two-Pass) | `raw_email_text` | `draft_drive, draft_rules_json` | Untrusted-content XML fence + `pii_interceptor` + Two-Pass schema (`career-ops` pattern) |
| `clash_free_calendar_solver` | **Deterministic** | `preferred_dates[], target_branches[]` | `proposed_slot_start, proposed_slot_end, clashes_avoided[]` | Interval-overlap solver over `drives` + academic blackout dates |
| `officer_drive_confirm_gate` | **HITL `interrupt()` #1** | `draft_drive, draft_rules_json, proposed_slot` | `OfficerDriveDecision` | LangGraph `interrupt(..., response_schema=OfficerDriveDecision)` |
| `deterministic_eligibility_node` | **100% Deterministic** | `drive_id, rule_version, rules_json` | `eligible_student_ids[], decision_count` | Pure Python JSON AST rule engine (`eligibility_engine.py`) |
| `four_fifths_fairness_node` | **100% Deterministic** | `drive_id, candidate_pool` | `fairness_reports[], tripwire_triggered` | Pure Python 4/5ths (`< 0.80`) + Fisher exact small-sample flag (`fairness_auditor.py`) |
| `officer_shortlist_release_gate` | **HITL `interrupt()` #2** | `shortlist_summary, fairness_reports, tripwire_triggered` | `OfficerShortlistDecision` | LangGraph `interrupt(..., response_schema=OfficerShortlistDecision)` |
| `industry_skill_gap_profiler` | **Hybrid** (**Deterministic** HTTP + **LLM** normalize + **Deterministic** % math) | `tenant_id, role_cluster` | `industry_skill_signals[]` | Darwinbox, Eightfold, Greenhouse, Ashby JSON fetchers + 24h-cached Tavily |
| `placement_risk_ml_scorer` | **Classical ML** (`scikit-learn`) | `tenant_id, cohort_features_df` | `batch_forecast_pct, flagged_candidates_with_reasons[]` | Calibrated `LogisticRegression` + exact log-odds feature attributions → **HITL `interrupt()` #3** |

---

## 4. Shared State Schema & Typed `interrupt()` Contracts

```python
# app/agents/schemas.py
import operator
from typing import Annotated, Literal
from typing_extensions import TypedDict          # Mandatory per LangGraph v1.2 Ruff rule
from pydantic import BaseModel, Field


class AuditBreadcrumb(TypedDict):
    node: str
    event_type: str
    summary: str
    row_hash: str


# ---------- Graph 3: Drive Orchestrator Shared State ----------
class DriveOrchestratorState(TypedDict):
    tenant_id: str
    actor_user_id: str
    raw_email_text: str
    draft_drive: dict
    draft_rules_json: dict
    proposed_slot: dict
    drive_id: str
    active_rule_version: int
    eligible_student_ids: list[str]
    ineligible_count: int
    fairness_reports: list[dict]
    tripwire_triggered: bool
    shortlist_released: bool
    timeline_events: Annotated[list[AuditBreadcrumb], operator.add]


# ---------- Typed Pydantic Schemas for LangGraph interrupt() ----------
class OfficerDriveDecision(BaseModel):
    action: Literal["approve", "edit_and_approve", "reject"]
    edited_slot_start: str | None = None
    edited_slot_end: str | None = None
    edited_rules_json: dict | None = None
    officer_note: str = Field(min_length=3)


class OfficerShortlistDecision(BaseModel):
    action: Literal["approve_release", "re_open_rules", "reject"]
    fairness_acknowledgement_note: str | None = Field(
        default=None,
        description="Required (>= 15 chars) whenever tripwire_triggered is True",
    )


class OfficerMentorAssignmentDecision(BaseModel):
    approved_assignments: list[dict]             # [{"student_id": "...", "mentor_id": "..."}]
    dismissed_student_ids: list[str] = []
    officer_note: str
```

### Replay-Safe `interrupt()` Gate Implementation

```python
# app/agents/nodes/approval_gates.py
from langgraph.types import Command, interrupt
from app.agents.schemas import (
    DriveOrchestratorState,
    OfficerShortlistDecision,
)


def officer_shortlist_release_gate(
    state: DriveOrchestratorState,
) -> Command[Literal["publish_shortlist_and_notify", "email_jd_two_pass_parser", "__end__"]]:
    # Pure pause point: ZERO DB mutations or emails above interrupt()!
    decision: OfficerShortlistDecision = interrupt(
        {
            "approval_kind": "release_shortlist_to_recruiter",
            "drive_id": state["drive_id"],
            "eligible_count": len(state["eligible_student_ids"]),
            "ineligible_count": state["ineligible_count"],
            "tripwire_triggered": state["tripwire_triggered"],
            "fairness_reports": state["fairness_reports"],
        },
        response_schema=OfficerShortlistDecision,
    )

    if state["tripwire_triggered"] and (
        not decision.fairness_acknowledgement_note
        or len(decision.fairness_acknowledgement_note.strip()) < 15
    ):
        raise ValueError("Fairness Tripwire active: Officer must record a >=15-char review justification.")

    if decision.action == "approve_release":
        return Command(goto="publish_shortlist_and_notify", update={"shortlist_released": True})
    if decision.action == "re_open_rules":
        return Command(goto="email_jd_two_pass_parser")
    return Command(goto="__end__", update={"shortlist_released": False})
```

---

## 5. Deterministic Engines (Eligibility & Fairness)

### 5.1 Deterministic Eligibility Engine (`app/core/eligibility_engine.py`)
```python
SKILL_RANK = {"claimed": 1, "observed": 2, "evidence_linked": 3, "verified": 4, "expired": 0}
OPS = {
    ">=": lambda a, b: a >= b,
    "<=": lambda a, b: a <= b,
    "==": lambda a, b: a == b,
    "in": lambda a, b: a in b,
}


def evaluate_student_deterministically(student_snapshot: dict, rules_json: dict) -> dict:
    passed_clauses: list[str] = []
    failed_clauses: list[dict] = []

    for clause in rules_json["all_of"]:
        cid = clause["clause_id"]
        if "field" in clause:
            actual = student_snapshot.get(clause["field"])
            ok = OPS[clause["op"]](actual, clause["value"])
            reason = f"{clause['label']} (yours: {actual})"
        elif clause.get("policy") == "allow_if_unplaced_or_ctc_multiplier":
            held_ctc = float(student_snapshot["highest_ctc_lpa"])
            drive_ctc = float(rules_json["drive_ctc_lpa"])
            mult = float(clause["multiplier"])
            ok = (student_snapshot["offer_tier_held"] == "unplaced") or (drive_ctc >= held_ctc * mult)
            reason = f"{clause['label']} (held CTC: {held_ctc} LPA, drive: {drive_ctc} LPA)"
        elif "skill_gate" in clause:
            gate = clause["skill_gate"]
            req_rank = SKILL_RANK[gate["min_state"]]
            skills_map = student_snapshot["skills_by_slug"]  # {slug: state}
            checks = [SKILL_RANK.get(skills_map.get(s, "expired"), 0) >= req_rank for s in gate["slugs"]]
            ok = all(checks) if gate["match"] == "all" else any(checks)
            reason = f"{clause['label']} (current states: { {s: skills_map.get(s, 'none') for s in gate['slugs']} })"
        else:
            raise ValueError(f"Unknown deterministic clause: {cid}")

        if ok:
            passed_clauses.append(cid)
        else:
            failed_clauses.append({"clause_id": cid, "label": clause["label"], "detail": reason})

    return {
        "eligible": len(failed_clauses) == 0,
        "passed_clauses": passed_clauses,
        "failed_clauses": failed_clauses,
    }
```

### 5.2 Deterministic Four-Fifths Fairness Auditor (`app/core/fairness_auditor.py`)
- Groups evaluated students across `gender`, `category`, `branch` (and `college_tier` for multi-college drives).
- Computes `selection_rate(g) = selected_count(g) / applicant_or_cohort_count(g)`.
- Finds `reference_rate = max(selection_rate(g) for g in groups if count(g) >= 5)`.
- Computes `impact_ratio(g) = selection_rate(g) / reference_rate`.
- **Small-Sample Guard (Statistician Safeguard):** Groups with `count(g) < 5` receive `small_sample_warning = True` and are displayed transparently to the Officer without triggering false-positive statistical locks on tiny denominators; any group with `count(g) >= 5` and `impact_ratio < 0.800` sets `tripwire_triggered = True` and identifies which `failed_clauses` disproportionately excluded that group.

---

## 6. Classical ML Placement Risk Forecaster (`app/core/placement_risk_ml.py`)

- **Model:** `CalibratedClassifierCV(LogisticRegression(C=1.0, class_weight="balanced"), method="sigmoid", cv=5)` serialized via `joblib`.
- **8 Strictly Non-Demographic Features** *(zero gender/caste/age inputs; minors `is_minor=True` excluded)*:
  1. `verified_skill_ratio`: `verified_skills / target_role_required_skills`
  2. `evidence_linked_count`: active `evidence_linked` + `verified` artifacts
  3. `mock_aptitude_pct`: latest Mock Drive Aptitude `score / 30`
  4. `mock_machine_pct`: latest Mock Drive Machine Test `score / 20`
  5. `mock_interview_pct`: latest Mock Drive Interview `score / 20`
  6. `learning_task_velocity_30d`: proof-producing tasks completed in last 30 days
  7. `cgpa_normalized`: `cgpa / 10.0`
  8. `active_backlogs_capped`: `min(active_backlogs, 4)`
- **Exact Feature-Level Plain-Language Reasons:**
  For each student $i$, contribution of feature $j$ in log-odds space is $\Delta_j = w_j \cdot (x_{i,j} - \bar{x}_j)$, ranked by magnitude and translated into plain English:
  > *"Placement readiness forecast: **44%** (Confidence: Medium-High). Primary factors lowering readiness: (1) Only 1/5 Backend core skills Verified (`-22%`), (2) Mock Machine SQL score 3/10 (`-14%`). Positive factor: Zero active backlogs (`+8%`). Suggested action: Assign Faculty Mentor + SQL Learning Path."*

---

## 7. Universal Audit & SSE Timeline Decorator + Retries/Fallbacks

```python
# app/agents/audit_wrapper.py
import functools
from app.db.audit import append_audit_row_and_publish_sse


def audited_node(node_name: str, event_type: str):
    def decorator(fn):
        @functools.wraps(fn)
        async def wrapper(state: dict, *args, **kwargs):
            result = await fn(state, *args, **kwargs)
            row_hash = await append_audit_row_and_publish_sse(
                tenant_id=state["tenant_id"],
                actor_user_id=state.get("actor_user_id"),
                actor_role="agent",
                agent_node=node_name,
                event_type=event_type,
                entity_type="workflow_thread",
                entity_id=state.get("drive_id") or state.get("student_id", "batch"),
                payload={"summary": f"{node_name} completed", "keys_updated": list(result.keys()) if isinstance(result, dict) else ["Command"]},
            )
            if isinstance(result, dict):
                return {
                    **result,
                    "timeline_events": [{
                        "node": node_name,
                        "event_type": event_type,
                        "summary": f"{node_name} verified & hash-chained",
                        "row_hash": row_hash[:12],
                    }],
                }
            return result
        return wrapper
    return decorator
```

### Tri-Mode Hybrid LLM & Local Ollama Router (`app/core/llm_router.py`)
Calibrated specifically to a `15.2 GB RAM` demo laptop alongside Docker Judge0 (`< 2.2 GB` Ollama budget via `OLLAMA_KEEP_ALIVE=5m` and `OLLAMA_NUM_PARALLEL=1`) while scaling to GPU servers for strict universities:
- **Embeddings (Always Local, `0` Cloud Quota):** `nomic-embed-text:v1.5` (`768`-dim, `274 MB`) via Ollama `POST /api/embed` (with `fastembed` ONNX `nomic-ai/nomic-embed-text-v1.5` fallback if Ollama isn't running) guarantees one unified 768-dim vector space across ESCO taxonomy and scraped JDs.
- **Code Diff Summarization & Judge0 Stub Helper (Optional Local First):** `qwen2.5-coder:1.5b` (or `qwen2.5-coder:3b` when Judge0 is idle; `qwen2.5-coder:7b` on remote/LAN GPU) handles `<120`-line `git blame` hunk summaries and structured JSON (`POST /api/chat` with `format: Model.model_json_schema()`) without burning Gemini RPM.
- **Strict-University Air-Gapped Tenant Policy:** When `tenants.llm_privacy_mode == "strict_local_ollama"`, `llm_router.py` bypasses Gemini and Groq completely and routes 100% of inference to `OLLAMA_BASE_URL` for zero external data transfer.

### Retry & Fallback Matrix
| Failure Mode | Automatic Mitigation |
|---|---|
| **Gemini HTTP 429 / 503 / Offline Wi-Fi** | `tenacity` backoff (2 retries, `0.8s → 2.0s`) → cascade `gemini-2.5-flash` (`google-genai`) → `groq/llama-3.3-70b-versatile` → **Local Ollama `qwen2.5-coder:1.5b/3b`** (`POST /api/chat` JSON schema). |
| **Malformed LLM JSON** | Strict Pydantic v2 `response_schema` / Ollama `format` JSON schema + 1 automatic JSON-repair pass (`thinking_budget=0`). |
| **Gemini Live WebSocket Drop (`1008`/`1011`)** | `GatedLiveRequestQueue` auto-reconnects injecting last 6 Viva turns; `Alt+T` 1-click UI fallback to Browser Web Speech STT/TTS (`useSpeechTracker`) + HTTP/Ollama JSON. |
| **GitHub Unauthenticated / Rate Limit** | Authenticated student OAuth token gives `5,000 req/hr`; cached ETag responses in Supabase Storage + pre-seeded snapshot fallback for demo user Rahul. |
| **Judge0 Container Busy / Timeout** | `max_cpu_time_limit=3.0s`, queue depth cap, pre-flight reference test check, plus isolated local Python/SQLite test-runner fallback for demo problems. |
