# Architecture — AI Recruiter Readiness Platform

**Status:** v2.0 (foundational set)
**Last updated:** June 9, 2026
**Owner:** Alok Ranjan
**Companion docs:** `PRD.md`, `MVP-Tech-Doc.md`, `System-Design.md`

This document describes **how the production system fits together**: the major components, how data flows between them, the deployment topology on Google Cloud, and how the cross-cutting concerns — accuracy, governance, security, scalability, performance, cost, monitoring — are addressed at the architecture level. Service-level internals (APIs, schemas, algorithms) are in `System-Design.md`.

---

## 1. Architectural Principles

1. **Evidence over assertion.** Every fact traces to source; every score is explainable and reproducible. Trust is a feature.
2. **Separation of planes.** A stateless request plane, a stateful real-time (voice/video) plane, and an asynchronous analysis plane scale and fail independently.
3. **Managed-first.** Prefer GCP managed services (Cloud Run, Cloud SQL, Pub/Sub, Vertex AI) over self-hosted infrastructure to keep the team small and reliability high.
4. **Versioned intelligence.** Models, prompts, scoring weights, and role frameworks are configuration, versioned and auditable — never hard-coded.
5. **Privacy by design.** Consent, retention, and deletion are built into the data model and storage lifecycle, not bolted on.
6. **Reuse what's proven.** The voice subsystem reuses the production Mydoot stack (Vobiz SIP + Gemini Live + LangGraph + Cloud Run).

---

## 2. System Context

```
            ┌─────────────────────────────────────────────┐
            │                  Candidate                   │
            │   Web SPA (React)   ·   Phone (PSTN, Mode B)  │
            └───────────────┬───────────────┬──────────────┘
                            │ HTTPS/WSS      │ SIP
                            ▼                ▼
                  ┌───────────────────────────────────┐
                  │       Recruiter Readiness Platform │
                  │  (GCP project, multi-service)       │
                  └───────────────────────────────────┘
                            │            │            │
              ┌─────────────┘            │            └─────────────┐
              ▼                          ▼                          ▼
      Vertex AI / Gemini          Vobiz SIP Trunk            Google Workspace
   (2.5 Pro, Gemini Live,        (telephony, Mode B)        (Sheets/Gmail export,
    Vision, embeddings)                                       optional integrations)
```

External dependencies: **Vertex AI / Gemini** (intelligence), **Vobiz** (telephony), optional **Workspace** (export), and an **email/notification** provider. Everything else is first-party within the GCP project.

---

## 3. Logical Components

The platform decomposes into three planes plus shared data and platform services.

### 3.1 Request Plane (stateless, synchronous)

| Component | Responsibility |
|-----------|----------------|
| **API Gateway / BFF** | AuthN/Z, rate limiting, request routing, response shaping for the SPA. |
| **Profile & Calibration Service** | Candidate accounts, target calibration, profile lifecycle. |
| **Resume Service** | Resume ingestion, extraction orchestration, Knowledge Graph versioning. |
| **Story Service** | Narrative generation, edit/regenerate/expand/simplify. |
| **Coaching Service** | Per-session feedback, model answers, progress trends. |
| **Portfolio Service** | Artifact upload, relevance rating, showcase sequencing. |
| **Report Service** | Final Review report generation and export (PDF/LinkedIn bio). |

### 3.2 Real-time Plane (stateful, low-latency)

| Component | Responsibility |
|-----------|----------------|
| **Practice Session Service** | Mock-interview orchestration over **Gemini Live**; manages WebSocket turns, persona, adaptive questioning. |
| **Voice Career Coach Service** | Shared agent core; **Mode A** in-browser WebRTC, **Mode B** outbound PSTN via Vobiz; LangGraph dialogue state. |
| **Recording Studio Service** | Webcam/screen capture signaling, retake management, transcript generation. |

### 3.3 Analysis Plane (asynchronous, throughput-oriented)

| Component | Responsibility |
|-----------|----------------|
| **Multimodal Analysis Workers** | Consume completed sessions; run audio, vision, and text signal extraction. |
| **Scoring Engine** | Hybrid rule-based + LLM-judge scoring → base dimensions → composites; emits rationale + versions. |
| **Readiness Evaluator** | Applies the Readiness Gate; updates eligibility. |
| **Analytics/Trends Aggregator** | Builds per-candidate, per-dimension improvement trends and cohort metrics. |

### 3.4 Shared Data & Platform Services

Relational store (Cloud SQL/Postgres), object store (GCS), cache (Memorystore), vector store (Vertex AI Vector Search / pgvector) for Knowledge-Graph-grounded retrieval, message bus (Pub/Sub), Secret Manager, and the observability/governance stack.

---

## 4. Data Flow (happy path)

```
1. Calibrate ─► Profile Service stores target.
2. Upload resume ─► Resume Service ─► Gemini (extract) ─► Knowledge Graph v1 (draft, JSONB).
3. Validate ─► candidate confirms ─► Knowledge Graph v1 (validated). Audit row written.
4. Generate story ─► Story Service ─► Gemini (grounded on CKG) ─► stored narratives.
5. Practice ─► Practice Session Service ◄WSS► Gemini Live; transcript+audio(+video) saved to GCS.
6. Session end ─► Pub/Sub event ─► Analysis Workers extract signals.
7. Scoring Engine ─► base dimensions + composites + rationale (with model/weights versions).
8. Readiness Evaluator ─► updates gate status. Coaching Service emits feedback + trend.
9. When eligible ─► Portfolio + Recording Studio ─► final recording.
10. Report Service ─► Final Review report; exportable.
```

The boundary between steps 5 and 6 is the **plane boundary**: real-time capture is decoupled from heavy analysis via Pub/Sub, so a slow scoring run never blocks a live interview, and analysis can scale on its own.

---

## 5. Deployment Topology (GCP)

```
                       Cloud Load Balancer (HTTPS) + Cloud Armor (WAF/DDoS)
                                          │
                 ┌────────────────────────┼────────────────────────┐
                 ▼                         ▼                         ▼
        Cloud Run: api-bff         Cloud Run: practice-rt     Cloud Run: voice-coach
        (stateless, autoscale)     (WebSocket, min≥1)         (WSS + Vobiz, min≥1)
                 │                         │                         │
                 ├─────────────► Pub/Sub (session.completed, score.requested) ─────────┐
                 │                                                                      ▼
                 │                                                        Cloud Run: analysis-workers
                 │                                                        Cloud Run: scoring-engine
                 ▼                                                                      │
        ┌─────────────────────────── Shared data layer ───────────────────────────────┘
        │  Cloud SQL (Postgres, HA)   GCS (resumes/media)   Memorystore (Redis)
        │  Vector Search / pgvector   Secret Manager        Cloud KMS (CMEK)
        └──────────────────────────────────────────────────────────────────────────────
                 │
                 ▼
        Vertex AI: Gemini 2.5 Pro · Gemini Live · Vision · Embeddings
```

- **Compute:** Cloud Run services, one per bounded context, independently autoscaled. Real-time services (practice, voice) run with `min-instances ≥ 1` for warm WebSockets; stateless services scale to zero off-peak.
- **Multi-region & data residency:** deploy per-region stacks (e.g., `us`, `eu`, `asia-south1`) to honor GDPR/DPDP residency. The candidate's geography (Stage 0) routes their data to the correct regional stack.
- **CI/CD:** GitHub Actions → Artifact Registry → Cloud Run, with environment promotion (dev → staging → prod) and infrastructure as code (Terraform).

---

## 6. Cross-cutting Concerns

### 6.1 Accuracy

- **Grounded generation:** stories, coaching, and the voice coach are constrained to the **validated** Knowledge Graph via retrieval (vector store), reducing hallucination.
- **Human-in-the-loop validation** (Stage 1.5) gates propagation of inferred facts.
- **Hybrid, reproducible scoring:** deterministic rule signals + low-temperature LLM-judge with fixed schema; reproducibility tracked as a KPI.
- **Eval harness:** a golden set of resumes/sessions with expected outputs runs in CI to catch regressions when models or prompts change.

### 6.2 Governance

- **Versioned intelligence:** `model_version`, `prompt_version`, `weights_version`, `role_framework_version` recorded on every generated artifact and score.
- **Audit trail:** every Knowledge Graph mutation, score, and recommendation produces an immutable audit event.
- **Bias & fairness monitoring:** aggregate score distributions monitored across declared cohorts (geography, accent proxy, age band where lawfully available); drift and disparity alerts.
- **Model lifecycle:** new model/prompt/weights versions ship behind flags, validated against the eval harness and a shadow-scoring comparison before promotion.

### 6.3 Security

- **Edge:** Cloud Armor (WAF, rate limiting, DDoS) in front of the load balancer.
- **Identity:** Identity Platform / Firebase Auth; short-lived JWTs; per-service least-privilege service accounts; Workload Identity (no static keys).
- **Data:** TLS in transit; encryption at rest with **CMEK** via Cloud KMS for sensitive media; GCS buckets private, accessed via signed URLs; VPC Service Controls around the data perimeter.
- **Secrets:** Secret Manager only; no secrets in images or env files.
- **Tenancy:** row-level `tenant_id`/`candidate_id` scoping; for B2B cohorts, logical isolation with per-tenant data partitions.
- **Voice/telephony:** consent and recording disclosure enforced before media flows; signed webhooks from Vobiz; SIP credentials in Secret Manager.

### 6.4 Scalability

- **Plane independence:** request, real-time, and analysis planes scale on different signals (RPS, concurrent sessions, queue depth).
- **Async decoupling:** Pub/Sub absorbs analysis bursts; workers scale on backlog with dead-letter queues.
- **Stateless services** autoscale horizontally; real-time services scale on concurrent-connection metrics.
- **Data:** Cloud SQL with read replicas; partition large tables (sessions, scores) by time/candidate; vector store scales independently.

### 6.5 Performance

- **Latency budget (real-time):** practice/voice target sub-second turn start; Gemini Live keeps STT+LLM+TTS in one model to minimize hops; barge-in for natural turn-taking.
- **Warm capacity:** `min-instances` on real-time services; connection pooling to Cloud SQL via a pooler.
- **Caching:** Memorystore for session/turn state and frequently read profile/CKG data; CDN for static SPA assets.
- **Right model for the job:** Gemini Flash-class for latency-critical voice turns, Pro-class for deep extraction/scoring.

### 6.6 Cost

- **Model spend is the dominant cost.** Controls: per-candidate daily token/minute budgets; time-boxed sessions; Flash vs. Pro routing; prompt-caching of the static CKG context; batch scoring where real-time isn't required.
- **Infra:** scale-to-zero on stateless services; min-instances only where warmth is required; GCS lifecycle tiering + auto-deletion at retention.
- **Visibility:** per-candidate and per-feature cost attribution via billing labels; cost dashboards and spike alerts (carried over from the Mydoot cost model: ~₹0.64/min blended voice).

### 6.7 Monitoring & Observability

- **Three pillars:** structured logs (with `candidate_id`/`session_id`/`trace_id`), metrics (Cloud Monitoring), and traces (Cloud Trace / OpenTelemetry) across service hops including Gemini calls.
- **Product/quality telemetry:** Knowledge Graph correction rate, score reproducibility variance, fairness deltas, readiness-progression — emitted as metrics, not just logs.
- **Dashboards:** API & real-time latency, Gemini latency/error/cost, queue depth, session success rate, and the per-call observability view reused from Mydoot (`/calls`-style drill-down).
- **Alerting & SLOs:** error-budget-based alerts on availability and latency SLOs (see `System-Design.md`); paging on auth failures spikes, cost spikes, and analysis backlog growth.

---

## 7. Key Architectural Decisions (ADR summary)

| # | Decision | Rationale | Trade-off |
|---|----------|-----------|-----------|
| 1 | Three-plane split (request/real-time/analysis) | Independent scaling & failure isolation | More services to operate |
| 2 | Cloud Run over GKE | Smaller ops burden; fits team size | Less fine-grained control |
| 3 | Gemini Live for voice | Single-model low latency; proven in Mydoot | Vendor lock-in to Gemini |
| 4 | Async scoring via Pub/Sub | Live sessions never blocked by analysis | Eventual-consistency UX for scores |
| 5 | Versioned weights/prompts as config | Governance & reproducibility | Config management overhead |
| 6 | Per-region stacks for residency | GDPR/DPDP compliance | Deployment duplication |
| 7 | CMEK + VPC-SC around media | Strong data protection for sensitive PII | Added key/perimeter management |

---

## 8. Failure & Resilience (architecture level)

- **Graceful degradation:** if scoring/analysis is delayed, the candidate still completes the session; scores arrive asynchronously with a "processing" state.
- **Voice fallbacks:** if Gemini Live degrades, fall back to a slower STT→LLM→TTS path (the Mydoot backup pipeline pattern); dropped calls still email/store a transcript.
- **Data durability:** Cloud SQL HA with PITR; GCS multi-region buckets for media; Pub/Sub with dead-letter queues and replay.
- **Idempotency:** session-completion and scoring events are idempotent (keyed by session id) so retries are safe.

See `System-Design.md` for SLOs, capacity numbers, schemas, and per-service API contracts.
