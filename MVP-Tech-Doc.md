# MVP Technical Document — AI Recruiter Readiness Platform

**Status:** v2.0 (foundational set)
**Last updated:** June 9, 2026
**Owner:** Alok Ranjan
**Companion docs:** `PRD.md`, `Architecture.md`, `System-Design.md`

---

## 1. MVP Thesis

> **Prove that the platform can take a real resume, produce a credible career story, run a useful practice interview, and return transparent, trustworthy scores that improve across attempts — and that candidates feel measurably more ready.**

Everything that does not serve that proof is deferred. The MVP deliberately drops video, telephony, the recording studio, and the portfolio layer. It keeps the part that is hardest to fake and most central to the value proposition: **resume → validated facts → story → practice → transparent scoring → coaching**, with **audio** (not video) as the multimodal signal.

---

## 2. Scope

### 2.1 In scope (the core loop)

| Stage | MVP behavior |
|-------|--------------|
| 0 — Calibration | Single form: target role (from a fixed list of ~8 roles), seniority, geography. |
| 1 — Resume Understanding | Upload PDF/DOCX → extract structured Knowledge Graph via Gemini. |
| 1.5 — Validation | Candidate reviews extracted/inferred fields and confirms/corrects. |
| 2 — Story Generation | 30s + 90s versions (drop 3-min for MVP); regenerate/edit. |
| 3 — Practice Mode | Text + **audio** mock interview, recruiter persona only, 5 fixed-but-adaptive questions. |
| 4 — Analysis | Audio + transcript signals only (no vision). |
| 5 — Scoring | Four base dimensions (Content, Communication, Confidence, Storytelling) + a Recruiter Readiness composite **re-normalized over those four** (the 0.10 Professional Presence weight is dropped and the remaining weights rescaled to sum to 1). Professional Presence and Role Readiness deferred. |
| 6 — Coaching | Strengths, gaps, one model answer, progress trend across attempts. |

### 2.2 Explicitly out of scope (deferred to V1+)

Video capture and vision analysis; Professional Presence scoring; Role Readiness composite and per-role frameworks; Readiness Gate enforcement (shown as advisory only); Recording Studio; Portfolio Evidence Layer; Final Review report; Voice Career Coach (both modes); multi-tenant cohorts; telephony/Vobiz.

### 2.3 Rationale for the cuts

- **Vision/video** is the most expensive signal to build and the least necessary to prove the thesis — audio already exercises Confidence and Communication.
- **Telephony (Vobiz Mode B)** carries compliance overhead (TCPA/PECR/DPDP) that should not gate a learning MVP.
- **Recording Studio + Final Review** are downstream of readiness; we must first prove readiness can be measured and improved.

---

## 3. MVP Architecture (lean)

```
Browser (React SPA)
   │  HTTPS / WSS
   ▼
API Gateway (Cloud Run: api-service, FastAPI)
   ├── Auth (Firebase Auth / Identity Platform)
   ├── Resume pipeline ──► Gemini 2.5 Pro (extraction) ──► Knowledge Graph
   ├── Story service   ──► Gemini 2.5 Pro
   ├── Practice service──► Gemini Live (audio) over WebSocket
   ├── Scoring engine  ──► rule-based metrics + Gemini (LLM judge)
   └── Coaching service──► Gemini 2.5 Pro
   │
   ▼
Data: Postgres (Cloud SQL) — profiles, sessions, scores
      GCS — resume files, audio recordings
      Memorystore (Redis) — session/turn cache (optional in MVP)
```

Single region (`us-central1` or `asia-south1` depending on launch market). One Cloud Run API service plus the Gemini Live audio pipeline as a dedicated Cloud Run service (long-lived WebSocket, min-instances ≥ 1 for warm start). This mirrors the proven Mydoot voice deployment pattern.

---

## 4. Technology Choices (MVP)

| Concern | Choice | Why |
|---------|--------|-----|
| Frontend | React + Vite, Tailwind | Fast SPA; audio capture via MediaRecorder/WebAudio. |
| API | FastAPI on Cloud Run | Python aligns with Gemini SDKs and the Mydoot codebase. |
| LLM (text) | Gemini 2.5 Pro | Resume understanding, story, LLM-judge scoring. |
| Voice | Gemini Live native audio | Low-latency practice; STT+LLM+TTS in one model. |
| Auth | Firebase Auth / Identity Platform | Managed, cheap, supports social + email. |
| DB | Cloud SQL (Postgres) | Relational profile/session/score data; JSONB for the Knowledge Graph. |
| Object store | Cloud Storage (GCS) | Resumes, audio; lifecycle rules for retention. |
| Cache | Memorystore (Redis) | Turn/session state; optional for MVP. |
| CI/CD | GitHub Actions → Cloud Run | Same pipeline as Mydoot. |
| Secrets | Secret Manager | API keys, DB creds. |
| Observability | Cloud Logging + Cloud Monitoring | Structured logs, latency dashboards. |

---

## 5. Data Model (MVP, simplified)

```sql
-- Candidate profile + calibration
candidate(id PK, email, created_at, target_role, seniority, geography)

-- Validated Knowledge Graph stored as versioned JSONB
knowledge_graph(id PK, candidate_id FK, version, status,        -- draft|validated
                graph JSONB, created_at)

-- Generated narratives
story(id PK, candidate_id FK, version_label,                    -- '30s'|'90s'
      content TEXT, edited BOOL, created_at)

-- Practice sessions
practice_session(id PK, candidate_id FK, persona, started_at, ended_at,
                 transcript JSONB, audio_gcs_uri, attempt_number)

-- Scores (one row per session per dimension + composites)
score(id PK, session_id FK, dimension,                          -- content|communication|confidence|storytelling|recruiter_readiness
      value NUMERIC, rationale TEXT, model_version, weights_version, created_at)

-- Coaching output
coaching(id PK, session_id FK, strengths JSONB, gaps JSONB,
         model_answer TEXT, created_at)

-- Consent + audit
consent_log(id PK, candidate_id FK, type, granted_at, detail JSONB)
audit_event(id PK, candidate_id FK, actor, action, payload JSONB, created_at)
```

The Knowledge Graph is stored as versioned JSONB so extraction/validation are auditable and re-runnable. Scores carry `model_version` and `weights_version` from day one — cheap to add, essential for governance later.

---

## 6. The Scoring Engine (MVP)

Hybrid, because pure-LLM scores are not reproducible and pure-rules miss nuance.

- **Rule-based signals (deterministic):** words-per-minute (pace), filler-word rate, average/max pause length, repetition rate, answer length vs. target. Computed from transcript + audio timing.
- **LLM-judge signals (Gemini, low temperature, structured output):** relevance, completeness, evidence/metrics presence, narrative flow, problem–solution framing — returned as a JSON rubric with per-criterion 0–100 and a one-line justification.
- **Aggregation:** each base dimension is a documented weighted blend of its rule + LLM signals; `Recruiter Readiness` uses the §PRD formula. All weights live in a versioned config file, not in code.

**Reproducibility guard:** the LLM judge runs at `temperature=0` with a fixed prompt + schema; the same transcript scored twice must land within a tolerance band (tracked as a quality KPI).

---

## 7. Cross-cutting (MVP-appropriate, not gold-plated)

- **Security:** TLS everywhere; Identity Platform JWT on every API call; secrets in Secret Manager; least-privilege service accounts; GCS buckets private with signed URLs.
- **Privacy:** consent captured before any audio recording; per-candidate delete endpoint that purges DB rows + GCS objects; GCS lifecycle rule auto-deletes audio after the configured retention window.
- **Governance:** `model_version` + `weights_version` on every score; prompts version-controlled in the repo; an `audit_event` row for each scoring and each Knowledge Graph mutation.
- **Cost control:** Gemini calls capped per candidate per day; practice sessions time-boxed; Cloud Run min-instances kept low except the voice service.
- **Monitoring:** structured logs with `candidate_id`/`session_id`; dashboards for API latency, Gemini latency/error rate, and per-call cost; alert on error-rate and cost-spike.

---

## 8. Milestones & Effort (indicative)

| Milestone | Deliverable | Rough effort |
|-----------|-------------|--------------|
| M0 | Repo, CI/CD, auth, skeleton API + SPA | 1–2 weeks |
| M1 | Resume → Knowledge Graph + validation UI | 2 weeks |
| M2 | Story generation (30s/90s) + editing | 1 week |
| M3 | Practice Mode (text+audio) over Gemini Live | 2–3 weeks |
| M4 | Scoring engine (4 dims + composite) + rationale | 2 weeks |
| M5 | Coaching + progress trend + polish | 1–2 weeks |
| M6 | Hardening: consent/delete, dashboards, load test | 1–2 weeks |

Target: a usable end-to-end MVP in roughly **10–13 weeks** with a small team.

---

## 9. MVP Success Criteria (go/no-go to V1)

- **Works end-to-end:** ≥ 90% of test resumes produce a validated Knowledge Graph without manual fixup.
- **Accuracy:** Knowledge Graph correction rate (fields edited at validation) below an agreed threshold (e.g., < 15% of fields).
- **Trust:** score reproducibility within tolerance on repeat runs; users rate score rationales as "useful" ≥ 70%.
- **Improvement signal:** median Overall (here, Recruiter Readiness) improves measurably between attempt 1 and attempt 3 in a pilot cohort.
- **Readiness perception:** pilot users self-report increased interview confidence.

If these hold, proceed to V1 (video/multimodal, full scoring, gate, studio, voice coach). If not, iterate on the scoring engine and Knowledge Graph accuracy before adding surface area.

---

## 10. Known MVP Limitations (accepted)

- No video → no Professional Presence; readiness is partial and advisory only.
- Single interviewer persona and a small question bank.
- English only.
- No telephony, no recording studio, no portfolio, no final report.
- Single region, single tenant.

These are intentional and documented so V1 planning starts from an honest baseline.
