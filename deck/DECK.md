---
title: Real-Time Claims Intelligence
subtitle: Current claim state, governed, in the application, not last night's extract
audience: Business stakeholder (VP Claims Products) + Technical stakeholder (Chief Data Platform Architect)
---

Markdown copy of the submitted 10-slide Google Slides deck. Cascade Benefit Systems is fictional and all data is synthetic.

---

## Slide 1. Real-time claims intelligence

Current claim state, governed, in the application, not last night's extract.
Cascade Benefit Systems (fictional company, 100% synthetic data).

---

## Slide 2. Problem: every consumer reads yesterday's data

VP Claims Products scorecard: claim-to-availability latency, disposition-to-action time, analyst self-serve rate.

Claims live on a DB2/CICS mainframe. Every consumer reads a nightly batch extract that is already stale.

Downstream consequences:
- Nothing fires when a claim is disposed
- Cross-claim analytics are multi-week SQL tickets
- Denied/pending dollars roll to the CFO
- PHI governance (HIPAA, HITRUST) sits with the CISO

Diagram: DB2/CICS mainframe → nightly batch extract → App A, App B, App C (already stale).

---

## Slide 3. Stakes: $23.9M in denied and pending claims needs action now

| Metric | Value |
|---|---|
| Total billed | $82.2M (50,000 claims) |
| Denied | $10.7M (6,492 claims) |
| Pending rework | $13.2M (8,079 claims) |
| Dispositions that never fired a downstream action | ~40% |

The event-blindness gap: claims are decided, but nothing happens next. Recovering ~10% of the pool is ~$2.4M/yr (estimate; validate in POC).

Source: synthetic claims dataset, 50,000 records (`evidence/RUN_EVIDENCE.md`).

---

## Slide 4. Solution: one governed schema, six connected layers

Every layer reads the same governed schema. No drift.

Lakeflow (ingest + stream) → Unity Catalog (PK/FK RELY, metric views, PHI masks) → Lakebase (claims ODS: relational + JSON) → Genie + AI agent (triage, NL to MEASURE()) → Databricks Apps (claims review UI) → ML prioritization (MLflow model, scored queue).

Unity Catalog governance spans every layer.

---

## Slide 5. Capabilities: five new capabilities for the claims team

- Current claim state in the app: replaces the nightly extract with near-real-time data.
- Ask Genie in plain English: certified-metric SQL via MEASURE(). No SQL tickets.
- AI triage agent: scores each claim on disposition and proposes the next action (validated; serving pending).
- Hybrid semantic + keyword search: find similar prior cases across 500 narratives via pgvector + BM25.
- ML-prioritized review queue: 50,000 claims scored and ranked so analysts focus on the highest-impact cases first.

---

## Slide 6. Proof: every layer ran on the synthetic claims book

- 5 PKs + 5 FKs declared RELY: optimizer and Genie trust the joins.
- PHI masked and verified holding: masking set at the governance layer.
- Genie NL to MEASURE() trace: Partially Paid is the biggest gap at 59.0%.
- Lakebase hybrid query + search: pgvector + BM25 reciprocal-rank fusion over 500 narratives.
- Triage agent dossier returned: claim C000022633, ML review score 0.834.
- 50,000 claims scored: full prioritization table populated end to end.

Source: POC workspace. All evidence committed as text in `evidence/`.

---

## Slide 7. Outcomes: every outcome has a named owner

| Owner | Outcome |
|---|---|
| VP Claims Products | Claim-to-availability moves from nightly batch to near-real-time |
| VP Claims Products | Close the ~40% disposition-action gap with event-driven triggers |
| CFO | Cut exposure in the $23.9M denied + pending rework pool (~$2.4M/yr recoverable, est.) |
| CISO | One PHI masking story across notebook, Genie, and Model Serving with traceable lineage |
| VP Claims Products | Analysts self-serve via Genie instead of filing multi-week SQL tickets |

---

## Slide 8. Technical depth: governance-first, right engine per job

- Certified Unity Catalog metric views: declared RELY keys so Genie and the optimizer trust joins. Certified metrics are the single source of truth.
- Right engine per job: lakehouse analytics for scale, Lakebase Postgres + JSONB for OLTP, pgvector + BM25 hybrid search for retrieval.
- Governed AI via Unity Gateway: model traffic routed through Unity Gateway. PHI masking enforced at the governance layer, not the app.
- Resilient MLflow ResponsesAgent: code-based agent with tool-calling (Genie, claim brief, triage). Degrades gracefully on a single tool error.

---

## Slide 9. Status: POC is live, with honest caveats

- Unity Catalog metric views certified and queryable
- Databricks App serving the claims review UI
- 50,000 claims scored into the prioritization table
- Serving the agent and the model is one command away, currently gated by a shared-metastore model quota, not code

Test AUC 0.9241, reported as optimistic because the synthetic label is partly derived from features. A production model on real claims data would need independent validation.

Source: MLflow experiment tracking, manual-review classification model.

---

## Slide 10. The ask: green-light a scoped pilot on one line of business

Pilot scope:
- Point Lakeflow at a de-identified extract
- Stand up the Lakebase claims ODS behind the member application

Measure over one quarter:
- Claim-to-availability latency
- Disposition-to-action time
- Analyst self-serve rate
- CFO's rework-pool exposure
- Recovered rework dollars vs. the $23.9M baseline

Low incremental cost. Reuses the governed lakehouse and serverless compute you already own.
