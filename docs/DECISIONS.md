# Decisions Log

ADR-style. Append-only. Each entry: ID | date | decision | rationale | status.

When updating an existing decision (revision/reversal), add a new entry rather than editing the old one. Use status `Superseded by Dxxx`.

---

## D001 — Repo path & strategy
- **Date**: 2026-04-28
- **Decision**: Repo at `/Users/alisulas/ClaudeQ/thesis_opus`. Strategy: replication-with-twist, not novel-method invention.
- **Rationale**: Timeline ~4 months (guidance). Ambitious novel method not survivable. Twist = quantitative N* analysis for SE Asia rice TL.
- **Status**: Active

## D002 — Target venue tier
- **Date**: 2026-04-28
- **Decision**: Target Q1 fast-turnaround journal: Smart Agricultural Technology, JAG, or Computers and Electronics in Agriculture.
- **Rationale**: Q1 required for graduation; turnaround time more important than maximum IF given timeline.
- **Status**: Active. Final choice via journal-match exercise at end of Phase 4.

## D003 — Modelling unit
- **Date**: 2026-04-28
- **Decision**: Provincial / admin-2 aggregated yield, NOT pixel-level.
- **Rationale**: Compute envelope (M1, ~2M params) precludes pixel-level. SE-Asia ground truth is also provincial in BPS / GSO / OAE.
- **Status**: Active

## D004 — Source country default (provisional)
- **Date**: 2026-04-28
- **Decision**: Default source = USA (USDA NASS, county-level rice yield). Open to pivot.
- **Rationale**: Best public county-level rice yield record. May pivot to Japan or other rice-similar source in Phase 2 if domain shift is unacceptable or access cheaper elsewhere.
- **Status**: Provisional, revisit at end of Phase 2

## D005 — Tool stack
- **Date**: 2026-04-28
- **Decision**: Obsidian via MCP (vault `~/ObsidianVault`) + Zotero + Better BibTeX + NotebookLM (PDF proxy) + LaTeX/biblatex + DeepSeek V4 via OpenCode for mechanical tasks.
- **Rationale**: Token efficiency (PDFs never enter Claude context). DeepSeek/OpenCode covers Haiku-tier mechanical work, saving Claude tokens.
- **Status**: Active

## D006 — Multi-target framing
- **Date**: 2026-04-28
- **Decision**: Three target countries: Indonesia, Vietnam, Thailand. Specific framing (pooled vs leave-one-out vs independent) open until Phase 1.
- **Rationale**: User specified all three. Cross-country evidence on N* strengthens the contribution and reviewer credibility.
- **Status**: Provisional, framing locked in Phase 1

## D007 — Proposal framing scope
- **Date**: 2026-04-28
- **Decision**: Proposal frames the work as "data-rich → data-poor" knowledge transfer. **NOT** "cross-climate" or "temperate-to-tropical".
- **Rationale**: User explicit guidance. Cross-climate is an orthogonal axis that adds confounding without strengthening the data-requirement gap. Cleaner framing keeps the gap and question tightly coupled to the practitioner's actual question.
- **Status**: Active

## D008 — Methodology deliberately open at proposal stage
- **Date**: 2026-04-28
- **Decision**: Proposal v0.1 commits to gap + research question only. Architecture (CNN-LSTM, TCN, MLP-Mixer, gradient boosting, etc.) NOT pre-committed.
- **Rationale**: Earlier drafts pre-committed to CNN-LSTM. That closed off lighter alternatives that may fit M1 compute better. Methodology to lock at end of Phase 1 with evidence.
- **Status**: Active

## D009 — Risk register skipped
- **Date**: 2026-04-28
- **Decision**: No formal `RISKS.md` with likelihood/impact/mitigation columns. Risk handling via `DECISIONS.md` entries (when material) and `ERROR_LOG.md` (when realised).
- **Rationale**: Single-author thesis with AI agents as collaborators. Formal risk register is overhead without team to coordinate. Decisions log + error log capture the same signal in lower-friction form.
- **Status**: Active

## D010 — Timeline flexibility
- **Date**: 2026-04-28
- **Decision**: Phase timing in plan is **guidance**, not strict gate. Phases may overlap (especially writing and experiments).
- **Rationale**: Solo work allows flexible reordering. Hard gating wastes calendar time when one track stalls.
- **Status**: Active

## D011 — Data source priority
- **Date**: 2026-04-28
- **Decision**: Lean toward **satellite imagery + crop yield statistics only**. Weather and soil deferred unless a free, reliable source is identified during Phase 2 inventory.
- **Rationale**: Cost and access simplicity. Adding weather/soil only if cost is zero and integration overhead is low.
- **Status**: Provisional, revisit during Phase 2 data inventory

## D012 — Tech-stack decision protocol
- **Date**: 2026-04-28
- **Decision**: When a paid GPU/cloud/library/service decision arises, Claude must present a comparison table (cost, compute, fit) and ask the user before committing. Default to M1 local where viable.
- **Rationale**: Avoid silent commits to paid stacks. User retains cost control.
- **Status**: Active

## D013 — Skill/Agent split for experimentation
- **Date**: 2026-04-28
- **Decision**: Two artefacts:
  - **Skill** `tl-experiment-template` — generates `experiments/EXX/{config.yaml, run.sh, README.md}` from template (file scaffolding only, no execution)
  - **Agent** `experiment-runner` — executes train + eval, logs to `results/`, auto-updates `DECISIONS.md`, auto-appends to `ERROR_LOG.md` on failure (multi-step, state-aware)
- **Rationale**: User feedback: original `tl-experiment` blurred a stateless template generator with a stateful runner. Splitting clarifies responsibility and makes each artefact testable independently.
- **Status**: Active. Build only when needed (≥3 manual experiments first).

## D014 — Cross-model review pattern
- **Date**: 2026-04-28
- **Decision**: For high-stakes outputs (proposal sections, manuscript abstract/discussion, final result tables), use cross-model review: Claude executes, DeepSeek V4 (via OpenCode) reviews, or vice versa.
- **Rationale**: Diverse model families catch different failure modes. Particularly valuable for novelty claims and overclaiming.
- **Status**: Active for Phase 4-5 outputs.

## D015 — Climate as measured covariate, not primary axis
- **Date**: 2026-04-30
- **Decision**: Data availability remains the primary axis of investigation. Climate and management treated as **measured covariates** entering domain-shift analysis. Soil deferred (D019).
- **Rationale**: Q1 reviewer in RS / agronomy will flag climate as confounding for cross-region yield TL. Treating it as covariate addresses the concern without obscuring the practitioner-facing question. Phase 1 sharpening Issue 0.
- **Status**: Active

## D016 — Operational threshold = RMSE ≤ IQR of seasonal yield
- **Date**: 2026-04-30
- **Decision**: A model is operationally useful at $N$ if RMSE($N$) ≤ province-specific IQR of seasonal yield. $N^*$ requires the upper 95% bootstrap CI on RMSE also ≤ IQR. Sensitivity reported at 0.5×IQR, 1.5×IQR, 1σ.
- **Rationale**: Anchors threshold to data-driven natural variability (defensible) instead of arbitrary 15% of mean (indefensible). IQR chosen over σ for robustness to yield-disaster outliers (flood, plant disease, reporting changes). Phase 1 sharpening Issue 1.
- **Status**: Active. **Sub-decision pending**: IQR temporal window (full history / 10y / rolling) to be locked in Phase 2.

## D017 — Gap 4 reframe: shift-to-data-requirement linkage as primary contribution
- **Date**: 2026-04-30
- **Decision**: Gap 4 reframed from "no prior linkage" (absence claim) to "this work introduces shift-to-data-requirement linkage as a primary methodological contribution" (constructive framing).
- **Rationale**: Cannot defend absence-of-prior-work claim. Constructive framing positions the contribution positively. Phase 1 sharpening Issue 2.
- **Status**: Active

## D018 — Intra-country structure: 15 source-target pairs (5 provinces × 3 countries)
- **Date**: 2026-04-30
- **Decision**: Province-level analysis with 5 provinces per target country = 15 source-target pairs. Enables multivariate descriptive analysis of the shift-to-$N^*$ relationship instead of a 3-point comparison.
- **Rationale**: 3-country comparison was statistically vacuous. 15 pairs is tractable. Phase 1 sharpening Issue 3.
- **Status**: **Provisional** — Phase 2 must verify province-level yield data availability for all three target countries before this is locked. Fallback: admin-1 with district-level pooling.

## D019 — ERA5-Land precipitation included; soil omitted
- **Date**: 2026-04-30
- **Decision**: Add ERA5-Land monthly precipitation aggregates as an input feature. Omit soil features (free but adds engineering overhead disproportionate to expected variance contribution).
- **Rationale**: Precipitation is the dominant yield driver in monsoon SE Asia; excluding it invites desk rejection at agronomy / RS venues. Soil less central to seasonal variability and adds preprocessing overhead. Soil omission flagged as future work in proposal §7. Phase 1 sharpening Issue 4.
- **Status**: Active

## D020 — Method-family commitment: DL + GBM ablation
- **Date**: 2026-04-30
- **Decision**: Both deep-learning and gradient-boosting TL families evaluated under the same learning-curve framework, treated as a method-family dimension of analysis (not a horse-race). DL strategies: fine-tuning, DANN, CORAL/MMD. GBM TL strategies: source-only, source-pretrain + target re-fit, instance-weighted pooling.
- **Rationale**: Aligns with the broader Gap 2 framing (learning curves rare across both families). DL-vs-GBM contrast is itself a literature contribution. Within each family, specific architecture/strategy chosen by Phase 3 baseline evidence. Phase 1 sharpening Issue 5.
- **Status**: Active

## D021 — Replace "first systematic" claims with specific contributions
- **Date**: 2026-04-30
- **Decision**: Proposal §7 contributions written as specific listed items ($N^*$ estimates, shift-to-$N^*$ mapping, DL-vs-GBM contrast, open pipeline). No "first" claims.
- **Rationale**: "First" claims invite reviewers to find counterexamples and are rhetorically weak. Specific contributions land without that risk. Phase 1 sharpening Issue 6.
- **Status**: Active

---

## Pending decisions (will become D-series entries when resolved)

- **Source domain final choice** (USA vs Japan vs other) — Phase 2, after domain-shift measurement
- **Province selection** (which 5 provinces per country, by what criterion) — Phase 2
- **IQR temporal window** (full / 10y / rolling) — Phase 2
- **Multi-target framing for learning-curve fits** (pool 15 pairs / leave-one-country-out / independent) — Phase 1
- **Train/val/test split protocol** — Phase 1
- **Specific DL architecture** within DL family (CNN-LSTM / TCN / small transformer) — Phase 3 baselines
- **Specific GBM library** (XGBoost vs LightGBM) — Phase 3 baselines
- **LaTeX journal template** — end of Phase 4
