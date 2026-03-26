<!-- University / “Teacher” Project -->

# University Architecture Overview

## Purpose
Stand up a reusable “Teacher” gateway where any new agent enrolls, practices, and is graded before entering production roles. The system delivers curricula, runs lessons, scores results, and tracks readiness over time.

## Goals
- Provide a consistent training pipeline for any agent (role-agnostic).
- Encode domain curricula (e.g., VMware ops, ServiceNow) as versioned lesson packs.
- Automate lesson delivery, scoring, and feedback; emit readiness signals.
- Keep storage simple and portable (SQLite first; Postgres-ready later).
- Expose a clean API/CLI so other systems can enroll agents and fetch scores.

## Non-Goals (for v1)
- Live execution or remediation of systems being studied.
- Full LLM fine-tuning; use rubric-based and lightweight LLM grading only.
- Complex UI; start with CLI/HTTP and logs.

## Guiding Principles
- Safety: read-only scenarios by default; explicit approval for any side-effect drills.
- Determinism first: prefer rubric/golden-answer grading before free-text LLM grading.
- Portability: single-file DB and YAML/JSON lesson packs for easy distribution.
- Separation: training pipeline lives outside production agents; no cross-coupled code.
- Affordances & Incentives: define what an agent is allowed to do (actions/tools) and how it is rewarded/penalized (objectives/guardrails) so emergent strategies stay useful and safe.
- Perpetual Winner Principle: agents are continuously evaluated and self-improving; “winning” is defined as safe, repeatable goal achievement within guardrails. Exploration is allowed, but promotion/demotion is driven by rolling performance and policy compliance.

## Affordances & Incentive Design (how we get “PhD” agents)
- Affordances (actions): enumerate allowed operations per lesson (e.g., query CMDB, fetch logs, propose fix, run change). Disallow hazardous actions unless explicitly approved.
- Incentives (rewards): primary goal (task success) plus shaping terms: context fidelity, safety/guardrail adherence, hallucination penalty, blast-radius minimization, evidence/citation requirement, time/effort efficiency.
- Safety penalties: instability, missing approvals, acting on stale/unauthorized data, uncited claims.
- Curriculum shaping: start constrained (fewer actions, stricter penalties), then relax as scores stabilize to encourage creative but safe strategies.
- Telemetry: log step-level events with scores so we can show emergent behavior and why it was rewarded.
- Perpetual loop: every curriculum run feeds back into readiness and strategy ranking; agents can request more drills or parameter sweeps but cannot raise risk limits without approval.

## Core Components (conceptual)
- Lesson Registry: versioned definitions of lessons (inputs, expected behaviors, rubrics).
- Curriculum Manager: groups lessons into tracks per role; progression rules.
- Runner/Orchestrator: executes lessons against an agent (via CLI/HTTP adapter), collects outputs/artifacts.
- Scoring/Grading: applies rubrics; optional LLM grader for free text with guardrails.
- Feedback Store: persists runs, scores, feedback, readiness flags.
- Content Packs: domain-specific lesson bundles (e.g., VMware Ops Pack, ServiceNow Pack).
- Interfaces: CLI + minimal HTTP API for enroll/run/fetch.
- Sandbox Adapter: optional harness to provide simulated environments/logs for exercises.

## Data Model (initial)
- agents(id, role, metadata)
- lessons(id, version, title, domain, rubric_ref, inputs_spec)
- curricula(id, name, description)
- curriculum_lessons(curriculum_id, lesson_id, order, weight)
- runs(id, agent_id, lesson_id, curriculum_id, started_at, ended_at, status)
- scores(run_id, score, max_score, method, rubric_version)
- feedback(run_id, summary, notes, attachments_ref)
- readiness(agent_id, curriculum_id, state, last_run_id, updated_at)
- artifacts(run_id, type, path_or_blob_ref)

## Typical Flow
1) Enroll agent (register id/role).
2) Select curriculum (e.g., “VMware Ops L1”).
3) Runner fetches lessons → executes via agent adapter → captures outputs.
4) Grader applies rubric (and optional LLM grader) → produces score/feedback.
5) Readiness updated; results stored; report available via CLI/HTTP.

## Interfaces (v1)
- CLI: `teacher enroll`, `teacher run --agent <id> --curriculum <name>`, `teacher report --agent <id>`.
- HTTP (minimal): POST /enroll, POST /run, GET /report/<agent>.
- Adapters: command or HTTP hooks to talk to target agent under test.

## Environment & Storage
- Default DB: SQLite file `teacher.db` (configurable).
- Config via `.env` / env vars for DB path and grading options.
- Content packs in `content/` as YAML/JSON.

## Security & Safety
- No secrets in repo; env/vault for any credentials.
- Read-only drills by default; “side-effectful” lessons must declare risk class and require approval flag.
- Logging of all runs and grading decisions.

## Milestones & Timeline (single engineer with sub-agents)
- **MVP (≈2 weeks)**  
  - Schema + migrations (SQLite).  
  - Lesson registry format + loader.  
  - Runner + rubric-based grader; basic CLI.  
  - Seed packs: VMware Ops basics, ServiceNow basics (stubs).  
  - Reports: readiness flag, per-lesson scores.
- **Phase 2 (≈3 weeks)**  
  - Rich domain packs (vMotion/failover/snapshots, ServiceNow incident/change/CMDB).  
  - LLM-assisted grading for free text with guardrails.  
  - Adaptive progression and retry logic; artifact capture.
- **Phase 3 (ongoing)**  
  - Multi-turn scenarios, log-parsing drills, human-in-loop review queue.  
  - Dashboards/telemetry; content versioning and release channels.

## Open Decisions
- Grading policy for free text: rubric-only vs. allow LLM with constraints.
- Packaging: keep lessons as plain YAML/JSON vs. add a registry service.
- Auth for HTTP API: token vs. mTLS (later).

## Immediate Next Steps
- Confirm repo defaults: `main` branch, license, README skeleton.  
- Add basic README and CLI scaffold (`teacher` placeholder).  
- Draft lesson pack templates for VMware Ops and ServiceNow.  
- Define rubrics for first 3–5 lessons per domain.
