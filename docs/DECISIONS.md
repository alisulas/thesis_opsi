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

---

## Pending decisions (will become D-series entries when resolved)

- Source domain final choice (USA vs Japan vs other) — Phase 2
- Multi-target framing (pooled / leave-one-out / independent) — Phase 1
- Modelling architecture (gradient boosting baseline + which DL family) — end of Phase 1
- Operational accuracy threshold (RMSE 15% of mean vs country-specific) — Phase 1
- Train/val/test split protocol — Phase 1
- Weather/soil inclusion (yes/no, which source) — Phase 2
- LaTeX journal template — end of Phase 4
