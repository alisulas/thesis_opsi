# Thesis Opus — Crop Yield TL: Data-Rich → Data-Poor

Master thesis. Transfer learning from a data-rich source domain to data-poor Southeast Asian targets (Indonesia, Vietnam, Thailand) for **rice yield prediction**. Q1 publication required for graduation.

## Research direction (current state)

- **Research question**: How much target-domain data is needed for transfer learning to reach operationally useful crop yield prediction in data-poor regions?
- **Framing**: data-rich → data-poor knowledge transfer. **NOT** framed as cross-climate / temperate-to-tropical (orthogonal axis, omitted by choice).
- **Targets**: Indonesia, Vietnam, Thailand. Multi-target framing (pooled vs leave-one-out vs independent) → resolved in Phase 1.
- **Crop**: rice (paddy).
- **Source domain**: TBD Phase 2. Default candidate USA (USDA NASS).
- **Methodology**: deliberately **open** at proposal stage. Locked at end of Phase 1 in `docs/DECISIONS.md`.
- **Novelty angle**: minimum viable target-domain sample size N* with learning-curve characterisation.

## Hard constraints

- **Deadline**: < 4 months until first submission (guidance, not strict — phases may overlap).
- **Compute**: MacBook M1 (8-16GB unified, MPS backend). Method must fit lightweight envelope (~2M params for DL). Colab Free fallback. **Saat butuh GPU/cloud, present comparison table dulu — tanya user, baru commit**.
- **Submission**: Q1 journal LaTeX. Target tier: Smart Agricultural Technology, JAG, Computers and Electronics in Agriculture.
- **Strategy**: replication-with-twist, not novel-method invention. Twist = data requirement quantification (N*) for SE Asia rice TL.

## Tool stack

- **This repo** (`/Users/alisulas/ClaudeQ/thesis_opus`): code, configs, manuscript
- **Obsidian (via MCP)**: vault at `~/ObsidianVault`. Claude Code access via Obsidian MCP server. Use for paper notes, daily journal, knowledge graph
- **Zotero + Better BibTeX**: paper library, auto-export → `manuscript/refs.bib`
- **NotebookLM**: PDF Q&A proxy. Claude does **NOT** load PDFs into context — always proxy via NotebookLM, save essence only to `docs/LITERATURE.md`
- **LaTeX**: TeXLive + biblatex/biber for submission
- **DeepSeek V4 via OpenCode**: tersedia lokal. Route Haiku-tier mechanical work here when possible (preprocessing, satellite download, format conversion). Hemat token Claude side.

## Conventions

- Experiment naming: `E001_baseline`, `E002_<method>`, sequential
- Commit style: Conventional Commits (`feat:`, `fix:`, `docs:`, `exp:`, `chore:`)
- 1 experiment = 1 branch (or self-contained PR)
- Random seed: 42 default, multi-seed `[42, 1337, 7, 23, 99]` for paper claims
- Tag milestones: `v0.1-proposal-final`, `v0.2-data-pipeline-ready`, `v0.3-baseline-done`, ...
- Update `docs/DECISIONS.md` for every non-trivial choice (link from commit msg if possible)
- Append to `docs/ERROR_LOG.md` when something breaks (auto via hook when configured)

## Model routing (per task)

| Task | Model | Why |
|---|---|---|
| Plan / methodology / novelty / peer review | Opus 4.7 (high/xhigh) | Stake tertinggi |
| Implementation / writing / code review | Sonnet 4.6 | Balanced default |
| LaTeX cleanup, format conversion, scaffolding | Haiku 4.5 | Mekanis |
| Batch preprocessing, satellite download, run scripts | DeepSeek V4 (OpenCode) | Hemat Claude tokens |
| Cross-model review of high-stakes output | Different model than executor | Adversarial check |

Switch via `/model` mid-session. Common per-experiment pattern: Opus → Sonnet → Haiku/DeepSeek → Opus.

## Don't do (recurring traps)

- Jangan load PDF ke context — selalu via NotebookLM proxy
- Jangan lock methodology sebelum Phase 1 lit + Phase 2 data inventory selesai
- Jangan tambah Sentinel-2 10m / Vision Transformer besar — over-engineer untuk M1
- Jangan claim "cross-climate" framing — current focus is data-rich → data-poor
- Jangan commit `data/raw/` (DVC track only)
- Jangan invent metric — stick to RMSE, MAE, R² on yield (t/ha)
- Jangan cite paper tanpa entry di `docs/LITERATURE.md` (bukti sudah dibaca via NotebookLM)
- Jangan pilih GPU provider / paid service tanpa comparison table + persetujuan user

## Reference docs (loaded saat relevan, bukan setiap session)

- `docs/PROJECT_BRIEF.md` — 1-page state of the project
- `docs/DECISIONS.md` — keputusan + alasan + tanggal (ADR style, append-only)
- `docs/DATA_INVENTORY.md` — data tersedia, missing, source URL
- `docs/LITERATURE.md` — paper notes essence (from NotebookLM)
- `docs/ERROR_LOG.md` — auto-populated, errors + resolutions
- `docs/REVIEWER_QUESTIONS.md` — antisipasi pertanyaan reviewer
- `docs/RETRO/YYYY-WW.md` — weekly retrospectives
- `proposal.md` — current proposal (gap + research question fokus)

## Per-session start ritual

```
Resume sesi. Hari ini: <task spesifik>.
Cek: PROJECT_BRIEF.md, DECISIONS.md (last 3 entries).
```

Hindari "bacakan semua paper yang sudah saya review" → boros 30k+ token. Selalu via NotebookLM proxy.
