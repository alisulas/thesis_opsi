# Project Brief — Thesis Opus

**Last updated**: 2026-04-28

## What
Master's thesis on **transfer learning for rice yield prediction** from a data-rich source domain to data-poor Southeast Asian targets (Indonesia, Vietnam, Thailand). The novel angle is **quantifying minimum target-domain sample size N*** at which transfer learning meets an operational accuracy threshold.

## Why
Practitioners and policy planners in SE-Asian rice production have no empirical guidance on how much local yield data they need to make machine-learning yield prediction viable. Existing literature evaluates transfer learning at fixed sample sizes and does not characterise the data-requirement curve.

## Status
- Phase 0 (foundation): in progress
- Proposal v0.1 written, focused on gap + research question. Methodology open.
- Source domain candidate: USA (default). Final choice TBD Phase 2.
- Targets: Indonesia + Vietnam + Thailand, rice
- Compute: M1 local + Colab Free fallback
- Tool stack: Obsidian (via MCP, vault `~/ObsidianVault`) + Zotero+Better BibTeX + NotebookLM (PDF proxy) + LaTeX + DeepSeek V4/OpenCode for mechanical work

## Hard constraints
- Submission deadline: < 4 months (guidance, not strict — phases may overlap)
- Q1 journal target tier: Smart Agricultural Technology, JAG, Computers and Electronics in Agriculture
- LaTeX submission

## Data philosophy
Lean toward **satellite + crop yield only** for cost and access simplicity. Weather + soil added only if free and reliable source identified during Phase 2 inventory.

## Decisions stream
See `docs/DECISIONS.md`.

## Next concrete actions
1. Phase 1 literature review via NotebookLM — identify 3-5 closest competitors on TL + agriculture + sample-size angle
2. Phase 1 sharpening session on `proposal.md` with Opus 4.7 — close 4 open questions in section 8
3. Phase 2 data inventory — yield data per target country + free satellite indices
4. Resolve source-country choice with evidence
