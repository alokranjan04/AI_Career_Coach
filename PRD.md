# PRD — AI Recruiter Readiness Platform
### (Career Storytelling & Video Profile)

**Status:** v2.0 (foundational set)
**Last updated:** June 9, 2026
**Owner:** Alok Ranjan
**Companion docs:** `MVP-Tech-Doc.md`, `Architecture.md`, `System-Design.md`

---

## 1. Problem & Opportunity

Most candidates are screened out not because they lack ability, but because they cannot *communicate* their ability under interview conditions. Existing tools optimize for the wrong target: they help people memorize scripts, which recruiters can spot and discount instantly.

There is an opportunity to build a platform that measures and improves **recruiter readiness** — the ability to communicate one's work credibly and authentically — and gates a polished, recruiter-facing recording behind objective evidence of that readiness.

The guiding question for everything we build and score:

> **"Would a recruiter shortlist this candidate, for this target role, after watching the recording?"**

This explicitly replaces the anti-pattern *"Did the candidate memorize a perfect script?"* Scripted, robotic, or over-rehearsed delivery is penalized, not rewarded.

---

## 2. Product Vision

Turn a resume into a recruiter-ready professional narrative, coach the candidate through repeated practice, evaluate communication with multimodal AI, and prepare them to produce a high-quality recorded profile backed by real work samples.

The journey is linear and gated:

> **Calibrate → Resume → Validate → Career Story → Practice → Coaching → Readiness → Portfolio → Recording → Report**

The recording is *evidence of readiness*, not the product. We are a **Recruiter Readiness Platform**, not a video tool.

---

## 3. Target Users & Personas

| Persona | Need | Primary value |
|---------|------|---------------|
| **Active job-seeker** (IC → senior) | Stand out in screening rounds | Story generation, practice, readiness score |
| **Career switcher** | Reframe transferable experience | Knowledge Graph + role calibration |
| **Senior / executive candidate** | Executive presence on camera | Presence scoring, exec interviewer persona |
| **Returner / re-entrant** | Rebuild interview confidence | Voice coach, progress trends |

Secondary (future): bootcamps, universities, and outplacement firms who deploy the platform to cohorts.

---

## 4. Goals & Non-Goals

### 4.1 Goals
- Convert an unstructured resume into a structured, **candidate-validated** profile (Knowledge Graph).
- Calibrate coaching and scoring to a specific target role, industry, seniority, and geography.
- Generate conversational narratives at three lengths — talking points, never verbatim scripts.
- Deliver realistic, role-specific mock interviews with full multimodal capture.
- Score across independent, transparent, mathematically defined dimensions.
- Coach toward measurable improvement across attempts.
- Curate and sequence real work samples into a showcase.
- Gate recording behind objective readiness thresholds.
- Produce a polished recording plus a recruiter-facing readiness report.
- Offer an always-available voice career coach (in-browser and outbound phone).

### 4.2 Non-Goals (v1)
- Job board, ATS, or recruiter-side marketplace.
- Resume editing/generation (resume is input, not output).
- Live human coaching or human review.
- Languages beyond English (Hinglish for the India market is an explicit open decision — §9).

---

## 5. Functional Scope (Stages)

This section is the product-level summary; technical depth lives in `System-Design.md`.

| Stage | Name | Purpose | Key output |
|-------|------|---------|------------|
| 0 | Target Calibration | Capture target role/industry/seniority/geography | Calibration profile |
| 1 | Resume Understanding | Extract structured career facts | Candidate Knowledge Graph |
| 1.5 | Knowledge Graph Validation | Candidate confirms/corrects inferred facts | Validated Knowledge Graph |
| 2 | Career Story Generation | 30s / 90s / 3-min conversational narratives | Editable talking points |
| 3 | Practice Mode | Role-specific mock interviews, one question at a time | Captured sessions (text/audio/video) |
| 4 | Multimodal Analysis | Analyze audio/video/text into base-dimension signals | Signal set per session |
| 5 | Scoring Model | Base dimensions → composites → overall | Transparent scores + rationale |
| 6 | Coaching Loop | Strengths, gaps, model answers, trends | Per-attempt coaching |
| 6.5 | Voice Career Coach | On-demand voice agent (in-browser + outbound phone) | Conversational coaching |
| 7 | Readiness Gate | Enforce thresholds before recording | Recording eligibility |
| 8 | Portfolio Evidence Layer | Curate & sequence work samples | Showcase sequence |
| 9 | Recording Studio | Webcam/screen/teleprompter recording | Final recording + transcript |
| 10 | Final Review | Recruiter Readiness Report | Exportable report + LinkedIn bio |

### 5.1 Scoring model (product view)

Five **base dimensions** (0–100, measured directly): Content Quality, Communication Quality, Confidence, Storytelling, Professional Presence.

Two **composites** (derived, transparent formulas):

```text
Recruiter Readiness = 0.30·Content + 0.25·Communication + 0.20·Confidence
                    + 0.15·Storytelling + 0.10·Professional Presence

Overall Readiness   = 0.60·Recruiter Readiness + 0.40·Role Readiness
```

**Role Readiness** re-weights the base dimensions per target role and adds role-competency checks. No single opaque score is ever shown; every score carries a plain-language rationale.

### 5.2 Readiness Gate (all must hold)

| Score | Threshold |
|-------|-----------|
| Recruiter Readiness | ≥ 90 |
| Role Readiness | ≥ 85 |
| Content / Communication / Confidence / Storytelling / Professional Presence | ≥ 85 each |

Audio-only sessions (voice coach / phone) do not by themselves satisfy the Professional Presence threshold.

---

## 6. Quality & Trust Requirements (product-level)

These are first-class product requirements, not just engineering concerns. Technical controls are in `Architecture.md` §Cross-cutting and `System-Design.md`.

- **Accuracy:** every extracted fact is traceable to the resume or flagged as inferred; scores are reproducible and explained; the candidate validates the Knowledge Graph before it propagates.
- **Governance:** model versions, scoring weights, and prompts are versioned; an audit trail explains every score and recommendation; bias is monitored across demographics, accents, and geographies.
- **Privacy & consent:** audio/video and transcripts are sensitive personal data; explicit consent and recording disclosure are required; candidates can delete any session; retention is documented and enforced.
- **Fairness:** scoring baselines for pace, energy, and presence must be calibrated across cultures and speaking styles to avoid penalizing accent or neurodivergence.

---

## 7. Success Metrics

**North-star:** recruiter shortlist rate of platform-produced recordings vs. baseline (measured via partner recruiters / structured panels).

**Product KPIs:**
- Activation: % of sign-ups that complete a validated Knowledge Graph.
- Engagement: median practice attempts per candidate; voice-coach sessions per active user.
- Improvement: median delta in Overall Readiness between attempt 1 and the gating attempt.
- Conversion: % of candidates who reach Recording Eligible.
- Outcome: self-reported interview/offer rate (survey), shortlist rate (panel).

**Quality KPIs:**
- Knowledge Graph correction rate (proxy for extraction accuracy).
- Score reproducibility variance (same input → same score within tolerance).
- Fairness deltas across cohorts within agreed bounds.

---

## 8. Release Strategy

1. **MVP** (see `MVP-Tech-Doc.md`) — prove the core loop: Calibrate → Resume → Validate → Story → Practice (text+audio) → Scoring → Coaching.
2. **V1** — add video/multimodal analysis, full scoring, Readiness Gate, Recording Studio, Final Review, Voice Coach Mode A (in-browser).
3. **V1.x fast-follow** — Portfolio Evidence Layer, Voice Coach Mode B (outbound phone, post-compliance sign-off), analytics dashboard, multi-tenant cohort support.

---

## 9. Open Product Decisions

- Should the Voice Career Coach support **Hinglish** for India? Differentiator vs. the v1 English-only non-goal.
- Are Readiness Gate thresholds **fixed or tuned per role/seniority** (e.g., higher Presence bar for exec roles)?
- How are **role-competency frameworks** sourced and maintained — curated, or learned from outcome data?
- **Retention period** for audio/video — fixed default and candidate-configurable range?
- Per-session **cost ceiling** for voice/phone, and whether outbound calls are metered or capped per candidate.
- Monetization model (subscription, per-recording, B2B cohort) — out of scope for this doc set, flagged for product.

---

## 10. Glossary

- **Candidate Knowledge Graph (CKG):** structured, candidate-validated representation of career facts; source of truth across stages.
- **Base dimension:** one of five directly measured scores.
- **Recruiter Readiness / Role Readiness / Overall Readiness:** the composite scores defined in §5.1.
- **Recording Eligible:** state in which all Readiness Gate thresholds are met.
- **Voice Career Coach:** always-available conversational voice agent (in-browser Mode A, outbound phone Mode B).
- **Audio-only mode:** scoring path that omits Professional Presence for voice/phone sessions.
