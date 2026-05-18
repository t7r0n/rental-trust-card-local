# Rental Trust Card Local

Offline rental listing fraud, duplicate, and affordability-risk scoring with renter-safe explanations.

The useful claim is narrow and testable: Rental marketplaces need visible trust artifacts that catch scam listings without over-blocking legitimate landlords. A renter-facing trust card shows verified signals, suspicious patterns, and a safe next step in one screen.

## Failure model

Offline rental listing fraud, duplicate, and affordability-risk scoring with renter-safe explanations.

## Measurement loop

- Builds 220 synthetic `listing` cases for the `trust-cardamom` workflow, including clean and degraded paths.
- Grades `listing` runs on `scam_recall`, `false_positive_rate`, `duplicate_cluster_quality`, and `renter_explanation_score` so the pass/fail result has named evidence behind it.
- Exercises failure modes around `stolen_photos`, `below_market_lure`, `off_platform_payment`, and `identity_mismatch` instead of leaving those edge cases as prose.
- Materializes the `trust-cardamom` review packet as JSON, dashboard HTML, benchmark output, and a portable demo bundle.

## Commands

```bash
uv sync --extra dev
uv run rental-trust init-demo --force
uv run rental-trust run-suite
uv run rental-trust verify
uv run rental-trust dashboard
uv run rental-trust benchmark --iterations 100
uv run rental-trust export-demo-pack
```

## Outputs

- `data/scenarios.json`
- `outputs/summary.json`
- `outputs/reports.json`
- `outputs/evidence_pack.md`
- `outputs/dashboard.html`
- `outputs/benchmark.json`
- `outputs/demo-pack.zip`

## Test path

```bash
uv run ruff check .
uv run pytest -q
uv run rental-trust run-suite
uv run rental-trust verify
uv run rental-trust benchmark --iterations 100
```

## Local-only contract

`Rental Trust Card Local` checks in synthetic fixtures only. Runtime state, dashboards, caches, virtual environments, and generated packs stay out of git.
