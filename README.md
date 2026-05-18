# Rental Trust Card Local

Offline rental listing fraud, duplicate, and affordability-risk scoring with renter-safe explanations.

This is a local-first, synthetic-data prototype inspired by a company-specific project plan for **Zumper**. It is built to demonstrate the engineering shape of `trust-cardamom` without private data, credentials, external APIs, or hosted services.

## Why it matters

Rental marketplaces need visible trust artifacts that catch scam listings without over-blocking legitimate landlords.

## What it does

- Generates deterministic synthetic `listing` scenarios.
- Scores each scenario against domain-specific quality gates.
- Produces evidence-backed findings for realistic failure modes.
- Writes a static dashboard, JSON reports, benchmark output, and a portable demo pack.
- Exposes a JSONL tool loop for local agent integration.

## Metrics

- `scam_recall`
- `false_positive_rate`
- `duplicate_cluster_quality`
- `renter_explanation_score`

## Failure modes

- `stolen_photos`
- `below_market_lure`
- `off_platform_payment`
- `identity_mismatch`

## Quickstart

```bash
uv sync --extra dev
uv run rental-trust init-demo --force
uv run rental-trust run-suite
uv run rental-trust verify
uv run rental-trust dashboard
uv run rental-trust benchmark --iterations 100
uv run rental-trust export-demo-pack
```

## Expected outputs

- `data/scenarios.json`
- `outputs/summary.json`
- `outputs/reports.json`
- `outputs/evidence_pack.md`
- `outputs/dashboard.html`
- `outputs/benchmark.json`
- `outputs/demo-pack.zip`

## Validation

```bash
uv run ruff check .
uv run pytest -q
uv run rental-trust run-suite
uv run rental-trust verify
uv run rental-trust benchmark --iterations 100
```

## Demo hook

A renter-facing trust card shows verified signals, suspicious patterns, and a safe next step in one screen.
