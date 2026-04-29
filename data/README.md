# Data

Raw, interim, and processed datasets for the thesis. **Not all data is committed to git** — `data/raw/` and the larger derived stages are tracked via DVC (configured Day 2 or later).

## Layout

- `raw/` — original, untouched downloads. Read-only after fetch. Provenance recorded below.
- `interim/` — partial transformations (e.g., harmonised yield CSV, clipped imagery)
- `processed/` — model-ready features (e.g., per-province per-year time-series tensors)

## Provenance log

Update each row when a new source is added. Include URL, license, fetch date, version/edition, and SHA256 of any large file (or DVC pointer).

| Source | URL | License | Fetched | Notes |
|---|---|---|---|---|
| _(empty — populated during Phase 2)_ | | | | |

## Reproducibility

- Every dataset that contributes to a result must have a fetch script in `notebooks/` or `experiments/EXX/scripts/` that can be re-run.
- Cite source in `manuscript/main.tex` Methods section.
- Avoid manual edits — record every transformation as code.
