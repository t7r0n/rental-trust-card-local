# Research And Plan Review

Project: `rental-risk-card`

## Refined Thesis

AI-assisted rental search needs a fast, explainable trust signal for listings before suspicious duplicates, anomalous prices, or unverified sources reach renters.

The implementation is intentionally local and synthetic, but the test harness is shaped around the real operating question: can the proposed artifact create evidence a founder, CTO, or marketplace leader would immediately recognize as useful?

## Fresh Sources Checked

- Public rental-scam and marketplace-trust patterns.
- Local synthetic rental-listing trust fixture model.

## Plan Excerpt Used

## The Gap

Rental marketplaces can surface listings through websites, apps, and conversational AI, but the user often sees property details before seeing a clear trust explanation. A suspicious listing may be duplicated, underpriced, newly posted by an untrusted account, or missing verified source evidence.

The missing artifact is a per-listing trust card that gives renters and downstream agents a compact score with evidence: source quality, photo duplication, price anomaly, account age, moderation history, and comparable-market context.

## The Project - `rental-risk-card`

> A local rental trust-card harness that scores synthetic listings and explains the evidence behind each fraud or reliability signal.

**What it is.** A deterministic CLI, fixture generator, evaluator, dashboard, benchmark, and evidence-pack exporter. It models listing source provenance, image-cluster duplication, price anomalies, account risk, and moderation-ready explanations.

**Why it solves the gap.** Three vectors:

1. **Explainable trust.** A score is paired with concrete evidence, not just a badge.
2. **Agent-safe output.** The card can be consumed by a UI, an LLM tool, or a moderation queue.
3. **Replayable marketplace QA.** Synthetic listings make it possible to regression-test trust rules without production data.

**The demonstration moment.** A search result set includes six synthetic rentals. Two are green because the feed and price evidence align. Four are yellow/red due to duplicate-photo clusters, anomalous prices, or weak account history. The dashboard shows why each card was labeled and which cases should go to moderation.

## Prototype Plan

- **Fixture generator:** deterministic clean and suspicious rental-listing cases.
- **Evaluator:** scores source provenance, duplicate-photo risk, price anomaly, and moderation readiness.
- **Dashboard:** visualizes trust distribution, evidence coverage, failure modes, and top risky listings.
- **Evidence pack:** Markdown plus zipped artifacts for portable review.
- **What I measure:**
  - Source provenance confidence.
  - Duplicate-photo detection.
  - Price anomaly risk.
  - Moderation readiness.

## Build Acceptance Criteria

- Deterministic local fixtures.
- Domain-specific metrics and failure modes.
- Passing unit tests.
- Passing CLI verifier.
- Static dashboard generated locally.
- Benchmark output under the project `outputs/` folder.
- Public-safe README: no founder emails, no private outreach text, no credentials.
