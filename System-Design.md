# System Design — AI Recruiter Readiness Platform

**Status:** v2.0 (foundational set)
**Last updated:** June 9, 2026
**Owner:** Alok Ranjan
**Companion docs:** `PRD.md`, `MVP-Tech-Doc.md`, `Architecture.md`

The technical blueprint: service contracts, data schemas, the scoring engine and multimodal pipeline internals, the voice agent design, sequence flows, SLOs, capacity, security controls, and failure modes. Architecture-level rationale lives in `Architecture.md`.

---

## 1. Service Catalog & Contracts

All services are Cloud Run, communicate over HTTPS (sync) or Pub/Sub (async), authenticate with short-lived JWTs, and carry a `trace_id`. Representative APIs below (not exhaustive).

### 1.1 Profile & Calibration Service
```
POST /v1/candidates                  → create candidate
PUT  /v1/candidates/{id}/calibration  body: {target_role, industry, seniority, geography}
GET  /v1/candidates/{id}              → profile + current readiness state
DELETE /v1/candidates/{id}            → cascade delete (DB + GCS), writes audit + tombstone
```

### 1.2 Resume Service
```
POST /v1/candidates/{id}/resume      multipart file → {job_id}
GET  /v1/knowledge-graph/{id}        → latest CKG (draft|validated), versioned
POST /v1/knowledge-graph/{id}/validate  body: {confirmations[], corrections[]} → validated CKG
```
Extraction is async: upload returns a `job_id`; a Pub/Sub `resume.uploaded` event triggers the extraction worker; the SPA polls or subscribes to completion.

### 1.3 Story Service
```
POST /v1/stories                     body: {candidate_id, version: 30s|90s|3m}
POST /v1/stories/{id}/transform      body: {op: regenerate|edit|expand|simplify, content?}
```

### 1.4 Practice Session Service (real-time)
```
POST /v1/practice/sessions           body: {candidate_id, persona} → {session_id, ws_url}
WSS  {ws_url}                         bidirectional audio/video + control frames
POST /v1/practice/sessions/{id}/end  → finalize; emits session.completed
```

### 1.5 Scoring Engine (async + query)
```
(consumes) session.completed
(emits)    score.completed {session_id, scores[], versions}
GET /v1/sessions/{id}/scores         → dimensions + composites + rationale
```

### 1.6 Voice Career Coach Service (real-time)
```
POST /v1/coach/sessions              body: {candidate_id, mode: webrtc|phone, phone?} → {session_id, ws_url|call_status}
POST /webhooks/vobiz/answer          Vobiz inbound/outbound bridge (Mode B)
```

### 1.7 Portfolio, Recording Studio, Report — see §6, §7.

---

## 2. Data Model (production)

Postgres (Cloud SQL, HA). Sensitive media in GCS (CMEK). Vectors in Vector Search/pgvector.

```sql
-- Identity & tenancy
CREATE TABLE tenant(id UUID PK, name, plan, region, created_at);
CREATE TABLE candidate(
  id UUID PK, tenant_id UUID FK, email CITEXT UNIQUE, auth_uid TEXT,
  target_role TEXT, industry TEXT, seniority TEXT, geography TEXT,
  readiness_state TEXT,            -- not_ready|eligible
  created_at TIMESTAMPTZ, deleted_at TIMESTAMPTZ);

-- Knowledge Graph (versioned, JSONB)
CREATE TABLE knowledge_graph(
  id UUID PK, candidate_id UUID FK, version INT, status TEXT,   -- draft|validated
  graph JSONB,                     -- entities, edges, provenance spans, inferred flags
  model_version TEXT, prompt_version TEXT, created_at TIMESTAMPTZ,
  UNIQUE(candidate_id, version));

-- Narratives
CREATE TABLE story(
  id UUID PK, candidate_id UUID FK, version_label TEXT,         -- 30s|90s|3m
  content TEXT, edited BOOL, model_version TEXT, created_at TIMESTAMPTZ);

-- Sessions (practice + coach + recording share a base)
CREATE TABLE session(
  id UUID PK, candidate_id UUID FK, kind TEXT,                  -- practice|coach|recording
  persona TEXT, mode TEXT,                                      -- video|audio_only|phone
  attempt_number INT, started_at TIMESTAMPTZ, ended_at TIMESTAMPTZ,
  transcript JSONB, media_gcs_uri TEXT, status TEXT)            -- live|processing|scored|failed
  PARTITION BY RANGE (started_at);

-- Multimodal signals (one row per signal group)
CREATE TABLE signal(
  id UUID PK, session_id UUID FK, modality TEXT,                -- audio|video|text
  payload JSONB,                   -- e.g. {wpm, filler_rate, pauses[], eye_contact_pct}
  created_at TIMESTAMPTZ);

-- Scores
CREATE TABLE score(
  id UUID PK, session_id UUID FK, dimension TEXT,               -- base dims + composites
  value NUMERIC(5,2), rationale TEXT, contributing JSONB,       -- signal→weight breakdown
  model_version TEXT, weights_version TEXT, role_framework_version TEXT,
  created_at TIMESTAMPTZ);

-- Coaching
CREATE TABLE coaching(
  id UUID PK, session_id UUID FK, strengths JSONB, gaps JSONB,
  missed JSONB, model_answer TEXT, tips JSONB, created_at TIMESTAMPTZ);

-- Portfolio
CREATE TABLE artifact(
  id UUID PK, candidate_id UUID FK, type TEXT, gcs_uri TEXT,
  relevance NUMERIC, mapped_claims JSONB, sequence_order INT, created_at TIMESTAMPTZ);

-- Governance & privacy
CREATE TABLE consent_log(id UUID PK, candidate_id UUID FK, type TEXT, granted_at TIMESTAMPTZ, detail JSONB);
CREATE TABLE audit_event(id UUID PK, tenant_id UUID, candidate_id UUID, actor TEXT, action TEXT, payload JSONB, created_at TIMESTAMPTZ);
```

**Knowledge Graph JSONB shape** (illustrative):
```json
{
  "entities": [
    {"id":"role_1","type":"role","title":"Engineering Manager","start":"2021","end":"present",
     "provenance":{"resume_span":[120,168]},"inferred":false,"confirmed":true},
    {"id":"proj_3","type":"project","name":"Billing migration","impact":"cut latency 40%",
     "provenance":{"resume_span":[402,455]},"inferred":true,"confirmed":false}
  ],
  "edges": [{"from":"role_1","to":"proj_3","rel":"led"}]
}
```

---

## 3. Multimodal Analysis Pipeline

Triggered by `session.completed`. Workers fan out by modality, then a reducer assembles the signal set.

```
session.completed
   ├─ Audio worker:  diarize → align transcript → compute wpm, filler_rate,
   │                 pause_distribution, pitch_stability, energy → signal(audio)
   ├─ Vision worker: sample frames → eye_contact %, gaze_offscreen,
   │                 posture, facial_engagement, attention → signal(video)
   └─ Text worker:   structure, relevance, evidence/metrics, jargon,
                     problem-solution framing (Gemini, structured) → signal(text)
        │
        ▼
   Signal reducer → normalized feature vector per dimension → scoring.requested
```

- **Audio** signals are deterministic DSP + forced alignment (rule-based, reproducible).
- **Vision** uses Vertex AI Vision / Gemini multimodal on sampled frames (not every frame — cost/perf).
- **Text** uses Gemini with a fixed rubric schema at `temperature=0`.
- **Audio-only mode** skips the vision worker; Professional Presence is recorded as `not_assessed`.

---

## 4. Scoring Engine (the trust core)

### 4.1 Pipeline
```
features (rule signals) + rubric (LLM judge) 
   → per-dimension blend (versioned weights) 
   → base dimension scores [0..100] + rationale 
   → composites (Recruiter Readiness, Role Readiness, Overall) 
   → persist score rows (with all *_version fields) 
   → score.completed
```

### 4.2 Base dimension computation
Each dimension `d` = `Σ (signal_i × w_i)` where signals are min-max normalized to 0–100 against **calibrated baselines** (per geography/role to avoid penalizing accent or style). Weights live in `scoring-weights.<version>.yaml`:

```yaml
version: 2025-12-01
dimensions:
  confidence:
    pace_score: 0.30          # rule
    pause_score: 0.25         # rule
    pitch_stability: 0.20     # rule
    hesitation_llm: 0.25      # llm-judge
  communication_quality:
    clarity_llm: 0.35
    structure_llm: 0.25
    filler_rate: 0.20         # rule
    conciseness: 0.20
  # ...content, storytelling, professional_presence
```

### 4.3 Composites
```
RecruiterReadiness = 0.30·Content + 0.25·Communication + 0.20·Confidence
                   + 0.15·Storytelling + 0.10·ProfessionalPresence
RoleReadiness      = Σ(dimension·roleWeight[role]) + roleCompetencyScore
Overall            = 0.60·RecruiterReadiness + 0.40·RoleReadiness
```
`roleCompetencyScore` comes from a role framework file (`role-frameworks.<version>.yaml`) that lists competencies and how to detect them from transcript content.

### 4.4 Reproducibility & accuracy controls
- LLM judge: fixed prompt + JSON schema, `temperature=0`, response validated against schema; retries on malformed output.
- **Reproducibility KPI:** same session re-scored must land within ±tolerance; variance monitored.
- **Eval harness:** golden dataset (resumes + sessions + expected scores) runs in CI; promotion of any new model/prompt/weights requires passing thresholds + a **shadow-scoring** diff against current production.
- **Calibration:** baselines reviewed against cohort distributions; fairness deltas tracked (§9).

### 4.5 Readiness Gate
Pure function over the latest scores; deterministic; emits `readiness.changed`. Thresholds in config so they can be tuned per role/seniority (open decision in PRD §9).

---

## 5. Real-time Subsystems

### 5.1 Practice Session (Gemini Live)
```
SPA ⇄ WSS ⇄ practice-rt (Cloud Run, min≥1)
     audio/video frames in → Gemini Live → audio out + transcript
     LangGraph-style controller injects: persona, target role, next-question policy
     barge-in supported (RMS gate); turns persisted incrementally
on end → write transcript+media to GCS → publish session.completed
```
Adaptive questioning: the controller picks the next question from a role-weighted bank conditioned on prior answers and CKG gaps.

### 5.2 Voice Career Coach (reuses Mydoot stack)
- **Shared agent core** with two front doors:
  - **Mode A (WebRTC):** browser mic ⇄ `voice-coach` Cloud Run ⇄ Gemini Live. The instant "Call Me Now" button.
  - **Mode B (PSTN):** Vobiz SIP trunk → `POST /webhooks/vobiz/answer` → WSS bridge (mu-law 8kHz ⇄ PCM) ⇄ Gemini Live. Phone-screen simulation.
- **Grounding:** retrieves validated CKG + score history into the system context each turn (vector store + compressed summary), so advice is specific.
- **Dialogue state:** LangGraph graph redesigned from Mydoot's slot-filling into open coaching intents (advise / drill / reassure / mock-answer).
- **Compliance gates (Mode B):** consent + recording disclosure spoken at start; `consent_log` row written with number/timestamp/trigger; local-hours check; opt-out honored. (US TCPA/TSR, UK PECR/UK-GDPR, India TRAI/DPDP — product guidance, confirm with counsel.)
- **Audio-only scoring** applies to both modes.

### 5.3 Recording Studio
WebRTC capture (webcam + screen), retake management, noise reduction, server-side transcript per take. Final take stored to GCS; triggers `session.completed (kind=recording)` for final analysis and the Report Service.

---

## 6. Sequence — End-to-End Scoring

```
Candidate            practice-rt        GCS         Pub/Sub        analysis        scoring        DB
   │  start            │                 │            │              │              │            │
   ├──WSS audio───────►│ (Gemini Live)   │            │              │              │            │
   │◄─audio/transcript─┤                 │            │              │              │            │
   │  end              ├──media/transcript►          │              │              │            │
   │                   ├──────────────────publish session.completed─►│              │            │
   │                   │                 │            ├──fan-out─────►│ extract sigs │            │
   │                   │                 │            │              ├─signals──────────────────►│
   │                   │                 │            ├──scoring.requested──────────►│            │
   │                   │                 │            │              │              ├─scores────►│
   │                   │                 │            │◄─score.completed─────────────┤            │
   │◄── GET scores (dimensions + rationale + versions) ─────────────────────────────────────────┤
```

---

## 7. Final Review & Report
Report Service composes the Recruiter Readiness Report (Executive Summary, Communication Assessment, strengths/gaps, LinkedIn Summary, Bio, Recommended Roles) from the final recording's scores + CKG, renders to PDF, and stores it. Recommended roles are justified against CKG entities and demonstrated competencies.

---

## 8. SLOs & Capacity

| Service | SLO (availability) | Latency target | Scale signal |
|---------|--------------------|----------------|--------------|
| api-bff | 99.9% | p95 < 300ms | RPS |
| practice-rt / voice-coach | 99.5% | turn start p95 < 800ms | concurrent sessions |
| scoring-engine | 99.5% (async) | p95 < 60s end-to-end | queue depth |
| resume extraction | 99% (async) | p95 < 45s | queue depth |

**Capacity approach:** real-time services sized by peak concurrent sessions × per-session CPU/mem, with `min-instances` covering baseline; async planes sized by backlog burn-down target (e.g., drain p95 < 60s at 3× average load). Cloud SQL with read replicas; `session`/`score`/`signal` tables partitioned by time.

---

## 9. Governance, Privacy & Fairness (implementation)

- **Versioning everywhere:** `model_version`, `prompt_version`, `weights_version`, `role_framework_version` persisted on artifacts and scores; prompts and config in Git, released via tagged versions.
- **Audit:** `audit_event` written for every CKG mutation, score, recommendation, consent change, and deletion.
- **Consent & retention:** `consent_log` before any capture; GCS lifecycle auto-deletes media at the configured retention; `DELETE /candidates/{id}` cascades DB + GCS + vector entries and records a tombstone.
- **Data residency:** per-region stacks; candidate geography routes storage and processing.
- **Fairness:** scheduled job computes score distributions per cohort; disparity beyond bounds raises an alert and blocks weight promotion until reviewed; baselines are accent/style-calibrated.
- **Access control:** least-privilege service accounts, Workload Identity, VPC-SC perimeter around data + Vertex AI, CMEK for media buckets.

---

## 10. Failure Modes & Mitigations

| Failure | Impact | Mitigation |
|---------|--------|------------|
| Gemini Live degradation | Practice/coach quality drops | Fall back to STT→LLM→TTS backup path (Mydoot pattern); notify user |
| Scoring worker crash | Scores delayed | Idempotent retries; DLQ + replay; session shows "processing" |
| Malformed LLM-judge output | Score blocked | Schema validation + bounded retries; flag for manual eval |
| Dropped phone call (Mode B) | Incomplete session | Always persist+email transcript; resumable session |
| Cloud SQL failover | Brief write pause | HA + PITR; app retries with backoff; idempotent writes |
| Cost spike (runaway tokens) | Budget overrun | Per-candidate budgets, circuit-breaker, cost-spike alert |
| Hallucinated facts in story | Trust damage | Generation grounded on validated CKG; provenance shown; eval harness |

---

## 11. Tech Stack Summary

| Layer | Technology |
|-------|-----------|
| Frontend | React + Vite, Tailwind, WebRTC/MediaRecorder |
| Backend | FastAPI on Cloud Run (one service per bounded context) |
| Intelligence | Vertex AI — Gemini 2.5 Pro (extract/score/story), Gemini Live (voice), Vision, embeddings |
| Voice/telephony | Gemini Live + Vobiz SIP (Mode B), LangGraph dialogue state |
| Data | Cloud SQL (Postgres HA), GCS (CMEK), Memorystore (Redis), Vector Search/pgvector |
| Messaging | Pub/Sub (+ DLQ) |
| Identity & secrets | Identity Platform / Firebase Auth, Secret Manager, Cloud KMS |
| Edge & security | Cloud Load Balancing, Cloud Armor, VPC Service Controls |
| Delivery | GitHub Actions → Artifact Registry → Cloud Run; Terraform (IaC) |
| Observability | Cloud Logging, Monitoring, Trace; OpenTelemetry; custom quality metrics |

---

## 12. Build Sequencing (maps to PRD release strategy)
1. Core loop (MVP): profile, resume→CKG→validate, story, practice (audio), scoring (4 dims), coaching. (See `MVP-Tech-Doc.md`.)
2. V1: vision/multimodal, Professional Presence, Role Readiness, Readiness Gate enforcement, Recording Studio, Final Review, Voice Coach Mode A.
3. V1.x: Portfolio Evidence Layer, Voice Coach Mode B (post-compliance), analytics dashboard, multi-tenant cohorts, multi-region.
