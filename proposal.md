# Minimum Target-Domain Data for Transfer Learning in Crop Yield Prediction
## A Study on Data-Rich → Data-Poor Knowledge Transfer for Southeast Asian Rice

**Author**: Ali Sulas Hidayat
**Supervisor**: Prof. Taufiq Asyhari
**Program**: Master of Data Science, Monash University Indonesia
**Status**: Proposal v0.1 — focused on research gap and research question. Methodology deliberately left open for Phase 1-2 refinement.

---

## 1. Background

Crop yield prediction underpins food-security planning, agricultural market forecasting, and adaptation policy. Machine-learning approaches over remote-sensing time series have advanced predictive accuracy substantially in regions with extensive ground-truth records, particularly the United States, the European Union, and Japan, where decades of standardised yield reporting at fine spatial resolution support data-hungry models.

Progress has not transferred uniformly. In many tropical and developing regions, yield records are coarser (often only provincial), shorter, less consistent, and frequently disconnected from the spatial granularity at which satellite data are available. Southeast Asian rice production is a clear example. Indonesia, Vietnam, and Thailand together account for a substantial share of global rice supply, yet their yield-monitoring systems are coarser and less continuous than those of major temperate grain-producing nations.

Transfer learning offers a principled bridge: pre-train a model on a data-rich source, adapt it to a data-poor target with limited local labels. Empirical evidence from agricultural applications confirms that fine-tuning, domain-adversarial methods, and distribution-alignment methods can recover meaningful predictive performance under sparse target labels. What remains unresolved is the **practical question for practitioners and policy planners**:

> *Given my actual local data budget, can transfer learning deliver an operationally useful yield model — and if not yet, how much more local data do I need?*

This proposal targets that practical question.

---

## 2. Research gap

A close reading of the agricultural transfer-learning literature surfaces five gaps. Together, they explain why practitioners in data-poor regions cannot consult the literature for actionable guidance on local data requirements.

### Gap 1 — Fixed-sample evaluation
Existing studies adopt whatever target-domain data they happen to have. They report performance at that single point and do not characterise how performance depends on the size of the target sample. As a result, they cannot answer the operational question of how much local data is enough.

### Gap 2 — Absence of learning-curve characterisation in agricultural TL
Sample-complexity tools — power-law learning curves, MDL-style descriptions of marginal information — are well established in mainstream machine learning. Their use in agricultural transfer learning is rare, and in **crop yield prediction specifically** almost absent. The few studies that vary sample size do so informally and do not fit a curve.

### Gap 3 — No empirical minimum-data threshold for crop yield TL
Without learning-curve analysis there is no published estimate of the minimum target-domain sample size N* at which a transferred yield model becomes operationally reliable for a stated accuracy bar. Practitioners and policy designers must guess.

### Gap 4 — Domain-shift quantification disconnected from data requirements
Domain shift between source and target is sometimes measured (e.g., MMD, divergence statistics) and sometimes used to motivate methods, but it is rarely linked back to data requirements. The community lacks an empirical mapping from "how different is the target" to "how much target data is needed".

### Gap 5 — Southeast Asian rice underrepresented in cross-region transfer studies
The few cross-region TL yield studies in the literature focus on US→Brazil, US→India, US→Kenya, and intra-temperate transfers. No published study addresses data-rich → data-poor transfer specifically for rice prediction in Indonesia, Vietnam, and Thailand, despite these countries' importance to global food supply.

---

## 3. Research question

### Primary question

> *How much target-domain training data is required for a transfer-learning crop yield model, pretrained in a data-rich source region, to reach operationally useful accuracy when applied to data-poor Southeast Asian rice production environments?*

"Operationally useful accuracy" will be defined relative to mean yield (e.g., RMSE ≤ 15% of mean yield, with sensitivity at 10% and 20%).

### Secondary questions

1. How does the minimum viable target-domain sample size N* vary across Indonesia, Vietnam, and Thailand?
2. To what extent does N* correlate with measured source-target domain shift?
3. Which family of transfer-learning methods (fine-tuning, domain-adversarial, distribution-alignment) yields the most data-efficient transfer in this setting?

---

## 4. Objectives

1. Quantify the relationship between target-domain sample size and predictive performance, using a learning-curve fit on transfer-learned rice yield models.
2. Estimate N* — the minimum target-domain sample size at which the model meets a predefined operational error threshold — for Indonesia, Vietnam, and Thailand.
3. Measure source-target domain shift and characterise its empirical relationship to N*.
4. Compare multiple transfer-learning method families (fine-tuning, domain-adversarial, distribution-alignment) under matched experimental conditions to identify the most data-efficient.
5. Release reproducible code, harmonised data pipelines, and an open dataset to support future SE-Asian rice yield research.

---

## 5. Scope and constraints

### In scope
- Rice (paddy) yield prediction
- Targets: Indonesia, Vietnam, Thailand at provincial / admin-2 aggregation
- A single data-rich source domain (chosen in Phase 2; default candidate USA)
- Lightweight model architectures consistent with M1-class compute (≤2M params for deep models)

### Out of scope
- Pixel-level mapping (compute envelope precludes it)
- Crops other than rice
- Multi-modal inputs beyond standard remote-sensing + crop yield, unless cheap and reliable weather/soil sources prove to be available
- Real-time deployment

### Data philosophy
Default lean toward **satellite imagery + crop yield statistics only** because they are the cheapest and easiest to access at SE-Asian scope. Weather/soil data will be added only if a free and reliable source is identified during Phase 2 data inventory.

---

## 6. Provisional methodology — to be solidified in Phase 1-2

The methodology is **deliberately left open**. The proposal commits to the research gap and research question above, not to a specific architecture. Phase 1 will close the 3-5 closest competitor studies; Phase 2 will close the data inventory; only then will the model family be locked in `docs/DECISIONS.md`.

Candidate paths under consideration include:

- **Source pre-training** on a CNN-LSTM, Temporal Convolutional Network, MLP-Mixer, or gradient-boosted regressor — chosen for compute fit, not theoretical purity
- **Target adaptation** via fine-tuning, domain-adversarial training (DANN), and distribution-alignment (CORAL or MMD) variants
- **Learning curves** via power-law fit `E(N) = αN^(-β) + b`, with bootstrap confidence intervals
- **Domain shift** via MMD or related statistics on source-target feature distributions
- **Operational threshold** based on RMSE / mean yield, with sensitivity at 10% and 20%

A locked methodology decision will appear as a D-series entry in `docs/DECISIONS.md` before Phase 3 begins.

---

## 7. Expected contributions

1. The first systematic learning-curve analysis of transfer learning for rice yield prediction across three Southeast Asian targets (Indonesia, Vietnam, Thailand).
2. Empirically estimated minimum target-domain sample sizes N* with bootstrap confidence intervals.
3. An empirical relationship between source-target domain shift and N*.
4. A comparative evaluation of TL method families under matched data budgets.
5. A reproducible benchmark and open data pipeline for SE-Asian rice yield TL research.

---

## 8. Open questions to resolve in Phase 1

- Source domain: USA (USDA NASS rice)? A more rice-similar source (Japan, China)? Decision driven by domain-shift evidence and access cost.
- Modelling unit: provincial vs sub-provincial?
- Multi-target framing: pool the three SE-Asia countries, evaluate leave-one-out, or keep fully independent?
- Evaluation protocol: leave-one-year-out CV, temporal holdout, spatial holdout, or combination?
- Operational threshold value: RMSE 15% of mean yield, or country-specific?

These will be resolved with evidence in the first three weeks and recorded in `docs/DECISIONS.md`.

---

## 9. Notes on what changed from earlier drafts

This v0.1 of the proposal is a **fresh restatement focused on gap and research question**. Earlier drafts framed the work as cross-climate (temperate-to-tropical) and pre-committed to a specific architecture (CNN-LSTM). Both choices have been intentionally removed:

- The cross-climate framing is an **orthogonal axis** to data availability and adds confounding without strengthening the gap. The current framing — data-rich → data-poor — is cleaner and more directly tied to the practitioner's question.
- Pre-committing to CNN-LSTM closed off lighter, more compute-efficient alternatives that may better fit M1-class compute and the modest sample sizes available. Methodology will be fixed by evidence in Phase 1-2, not by inheritance from earlier drafts.

---

## 10. References

References to be added during Phase 1 literature review (via NotebookLM proxy + Zotero). Cite keys will be tracked in `manuscript/refs.bib` and structured notes in `docs/LITERATURE.md`. No paper will be cited in this proposal that has not been read and notes recorded.
