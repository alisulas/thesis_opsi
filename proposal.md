# Minimum Target-Domain Data for Transfer Learning in Crop Yield Prediction
## A Study on Data-Rich → Data-Poor Knowledge Transfer for Southeast Asian Rice

**Author**: Ali Sulas Hidayat
**Supervisor**: Prof. Taufiq Asyhari
**Program**: Master of Data Science, Monash University Indonesia
**Status**: Proposal **v0.2** — sharpened from v0.1 via Phase 1 review (see §10 change log).

---

## 1. Background

Crop yield prediction underpins food-security planning, agricultural market forecasting, and adaptation policy. Machine-learning approaches over remote-sensing time series have advanced predictive accuracy in regions with extensive ground-truth records, particularly the United States, the European Union, and Japan, where decades of standardised yield reporting at fine spatial resolution support data-hungry models.

Progress has not transferred uniformly. In many tropical and developing regions, yield records are coarser (often only provincial), shorter, less consistent, and disconnected from the spatial granularity at which satellite data are available. Southeast Asian rice production is a clear example: Indonesia, Vietnam, and Thailand together account for a substantial share of global rice supply, yet their yield-monitoring systems are coarser and less continuous than those of major temperate grain-producing nations.

Transfer learning offers a principled bridge: pre-train a model on a data-rich source, adapt it to a data-poor target with limited local labels. Empirical evidence from agricultural applications confirms that fine-tuning, domain-adversarial methods, and distribution-alignment methods can recover meaningful predictive performance under sparse target labels.

What remains unresolved is the practical question:

> *Given my actual local data budget, can transfer learning deliver an operationally useful yield model — and if not yet, how much more local data do I need?*

This proposal targets that question. Importantly, **source-target gaps in agricultural transfer learning span multiple dimensions**: data availability, climate, soil, and management practices. We treat **data availability as the primary axis** of investigation while measuring climate and management as covariates that may modulate the data requirement. This framing keeps the practitioner-facing question central without hiding the confounders that a Q1 reviewer will press.

---

## 2. Research gap

A close reading of the agricultural transfer-learning literature surfaces five gaps. Together, they explain why practitioners in data-poor regions cannot consult the literature for actionable guidance on local data requirements.

### Gap 1 — Fixed-sample evaluation
Existing studies adopt whatever target-domain data they happen to have. They report performance at that single point and do not characterise how performance depends on the size of the target sample. Consequently they cannot answer the operational question of how much local data is enough.

### Gap 2 — Absence of learning-curve characterisation in agricultural TL
Sample-complexity tools — power-law learning curves, MDL-style descriptions of marginal information — are well established in mainstream machine learning. Their use in agricultural transfer learning is rare across **both deep-learning and gradient-boosting** model families. The few studies that vary sample size do so informally and do not fit a curve.

### Gap 3 — No empirical minimum-data threshold for crop yield TL
Without learning-curve analysis there is no published estimate of the minimum target-domain sample size $N^*$ at which a transferred yield model becomes operationally reliable for a stated accuracy bar. Practitioners and policy designers must guess.

### Gap 4 — Linkage of measured domain shift to data requirements as an open methodological question
Domain shift between source and target is sometimes measured (MMD, divergence statistics) and sometimes used to motivate methods. The empirical linkage **from measured shift to data requirements** is not yet a central object of study. **This work introduces that linkage as a primary methodological contribution**: we measure shift along climate and management dimensions and characterise its relationship to $N^*$.

### Gap 5 — Southeast Asian rice underrepresented, especially with intra-country structure
The few cross-region TL yield studies in the literature focus on US→Brazil, US→India, US→Kenya, and intra-temperate transfers. None addresses data-rich → data-poor transfer for rice prediction in Indonesia, Vietnam, and Thailand. Critically, no published study to our knowledge analyses **intra-country variation** in SE-Asian rice TL — yet provincial-level variation in climate and management within each country is substantial and offers the structure needed to quantify the shift-to-$N^*$ relationship.

---

## 3. Research question

### Primary

> *How much target-domain training data is required for a transfer-learning rice yield model, pretrained in a data-rich source region, to reach operationally useful accuracy when applied to data-poor Southeast Asian production environments?*

**Operationally useful accuracy** is anchored to **seasonal yield variability**, not an arbitrary fraction of the mean. A transferred model is *operationally useful* in a province at sample size $N$ if its RMSE($N$) is no larger than the **interquartile range (IQR) of seasonal yield** in that province across the study window. This anchors the threshold to data-driven natural variability that practitioners and reviewers can both inspect. Sensitivity to alternative anchors (0.5×IQR, 1.5×IQR, 1σ) is reported.

### Secondary

1. **Country-level**: How does $N^*$ vary across Indonesia, Vietnam, and Thailand?
2. **Domain-shift linkage**: Across **15 source-target pairs** (5 provinces × 3 countries), how does $N^*$ relate to measured domain shift along climate and management dimensions? With $n=15$ pairs, the relationship is tractable as a multivariate descriptive analysis rather than a 3-point comparison.
3. **Method-family efficiency**: Which family of TL strategies is most data-efficient — deep-learning (fine-tuning, DANN, CORAL/MMD) or gradient-boosting (source-only, source-pretrain + target re-fit, instance-weighted pooling)? The contrast between the two families is itself a contribution; the literature evaluates them in isolation.

---

## 4. Objectives

1. Quantify the relationship between target-domain sample size and predictive performance via learning-curve fits on transfer-learned rice yield models.
2. Estimate $N^*$ for each of 15 province-level source-target pairs (5 provinces × 3 target countries) under multiple operational thresholds.
3. Measure source-target domain shift along **climate and management** dimensions and characterise its empirical relationship to $N^*$.
4. Compare data efficiency across **deep-learning** and **gradient-boosting** TL strategies under matched data budgets.
5. Release reproducible code, harmonised data pipelines, and an open dataset to support future SE-Asian rice yield research.

---

## 5. Scope and constraints

### In scope
- Rice (paddy) yield prediction
- Targets: 5 provinces in each of Indonesia, Vietnam, Thailand at admin-1 / admin-2 aggregation (final granularity set in Phase 2)
- A single data-rich source domain (chosen Phase 2; default candidate USA)
- Lightweight model architectures consistent with M1-class compute (≤2M parameters for deep models)

### Out of scope
- Pixel-level mapping (compute envelope precludes it)
- Crops other than rice
- **Soil** features (free but adds engineering overhead disproportionate to expected variance contribution; flagged as future work in §7)
- Real-time deployment

### Inputs
- Satellite imagery: MODIS NDVI / EVI time series; Landsat 8/9 supplementary; Sentinel-1 SAR considered for cloud-affected periods if Phase 2 confirms feasibility
- Crop yield statistics: BPS (Indonesia), GSO (Vietnam), OAE (Thailand) at province level
- **ERA5-Land monthly precipitation**: included because rainfall is the dominant yield driver in monsoon SE Asia, and excluding it would expose the work to desk rejection at agronomy / RS venues. Free via Copernicus / GEE; integration overhead acceptable.

---

## 6. Methodology — committed at family level, individual architecture open

The proposal commits to a **method-family ablation**: deep-learning TL strategies vs. gradient-boosting TL strategies, both evaluated under the same learning-curve framework. Specific architectures within each family are tuned in Phase 3 with evidence from baselines.

### 6.1 Source pre-training
- **DL family**: a small CNN-LSTM or temporal convolutional network (≤2M parameters) trained on the source-domain rice yield record over multi-year satellite + precipitation time series.
- **GBM family**: gradient-boosted regression (XGBoost or LightGBM) over the same feature time series with engineered seasonal aggregates.

### 6.2 Target adaptation
- **DL family**: fine-tuning (full and last-N layers), DANN (domain-adversarial), CORAL / MMD distribution alignment.
- **GBM family** (TL strategies adapted from the gradient-boosting literature, since GBM does not "fine-tune" in the DL sense):
  - **source-only** baseline (predict on target with no adaptation),
  - **source-pretrain + target re-fit** (continue boosting rounds on the target subset, controlled by added rounds and learning rate),
  - **instance-weighted pooling** (combine source + target with a weighting schedule favouring target).
- The DL ↔ GBM contrast is treated as a methodological dimension of analysis, not a horse-race; we report data efficiency (i.e., $N^*$) within each family.

### 6.3 Learning curves
- Power-law fit $E(N) = \alpha N^{-\beta} + b$ for each method × pair combination.
- Five independent random target subsets per $N$ value; multi-seed within each subset for stochastic methods.
- Bootstrap resampling ($B = 1000$) for $N^*$ confidence intervals.
- Goodness-of-fit reported (residual analysis; alternative log-linear and exponential fits as robustness).

### 6.4 Domain-shift measurement
For each of the 15 source-target pairs:
- **Climate shift**: MMD on ERA5-Land monthly precipitation aggregates. Supplementary indicator: Köppen class difference. Temperature aggregates added if Phase 2 confirms zero-cost.
- **Management shift**: proxied by observable structure — cropping intensity (number of seasons per year), planting-date distribution from satellite phenology, and irrigation prevalence where reported.
- **Soil shift**: not measured in v0.2 (omission deliberate; future work).
- All shift statistics are standardised and stored as features for the shift-to-$N^*$ analysis (RQ 2).

### 6.5 Operational threshold and $N^*$
- For each province, IQR of seasonal yield is computed over the longest available reliable window (final window choice in Phase 2; sensitivity reported).
- A model is operationally useful at $N$ if RMSE($N$) ≤ IQR.
- $N^*$ is the smallest $N$ where this holds and the upper 95% bootstrap CI also ≤ IQR.
- Sensitivity at 0.5×IQR, 1.5×IQR, and 1σ.

---

## 7. Expected contributions

1. **$N^*$ estimates for 15 SE-Asian rice province-level source-target pairs**, with bootstrap CIs across multiple operational thresholds.
2. **Empirical mapping from multi-dimensional domain shift to $N^*$**, linking measurable climate and management gaps to data requirements — to our knowledge not previously the central object of an agricultural TL study.
3. **Comparative data-efficiency analysis across deep-learning and gradient-boosting TL families** under matched budgets, addressing a literature gap where DL-vs-GBM TL is rarely contrasted within a single study.
4. **Reproducible benchmark and open data pipeline** for SE-Asian rice yield TL, including harmonised province-level yield series and satellite/precipitation feature tensors.
5. **Future-work flag**: extension to soil-shift inclusion and to crops beyond rice; we deliberately mark these as subsequent rather than buried-in-limitations.

---

## 8. Open questions to resolve in Phase 1-2

- **Source domain final choice**: USA (USDA NASS rice)? A more rice-similar source (Japan, China)? Decision driven by domain-shift evidence and access cost.
- **Province selection within each target country**: which 5 provinces, and by what criterion (rice production volume, agroecological diversity, data completeness, or a balanced combination)?
- **IQR temporal window**: full historical record, last 10 years, or rolling window?
- **Multi-target framing for learning curves**: pool 15 pairs, leave-one-country-out, or treat each pair independently?
- **Train/val/test split protocol**: leave-one-year-out CV for source pre-training; for target, held-out years vs. held-out provinces — possibly both for robustness.

These will be answered with evidence in the first three weeks and recorded in `docs/DECISIONS.md`.

---

## 9. Pitfalls anticipated

- **Province-level intra-country yield data may not exist for all 15 cells.** Phase 2 inventory must verify availability for Indonesia, Vietnam, Thailand at province level over a long-enough window. Fallback: drop to admin-1 only, or replace some provinces with district-level pooling.
- **GBM "transfer learning" is a fuzzy term in the literature.** Section 6.2 names the three GBM TL strategies explicitly, but a reviewer may push on why these and not TrAdaBoost or stacking. Justification: the chosen three are the cleanest match to the DL adaptation strategies for an apples-to-apples comparison.
- **MMD on precipitation alone is a partial measure of climate shift.** Temperature is added if Phase 2 confirms cost-zero; otherwise this is acknowledged as a limitation, not a flaw.
- **15 pairs is statistically tractable but not abundant.** Shift-to-$N^*$ findings will be reported as descriptive multivariate analysis, not causal claims, with all 15 pairs visualised so a reviewer can read the data behind the curve.

---

## 10. Change log

**v0.1 → v0.2** (2026-04-30, Phase 1 sharpening session, recorded as D015-D021 in `docs/DECISIONS.md`):

- Climate, soil, and management reintroduced as **measured covariates** alongside the primary data-availability axis (D015).
- **Operational threshold** redefined as RMSE vs. province-specific yield IQR, replacing the floating "RMSE ≤ 15% of mean yield" formulation (D016). IQR chosen over σ for robustness to yield-disaster outliers.
- **Gap 4** reframed: from claimed absence of any prior linkage to "linkage as a primary methodological contribution of this work" (D017).
- **Secondary RQ 2 expanded** from 3 country-level points to 15 province-level pairs (5 × 3) with multivariate descriptive framing (D018).
- **ERA5-Land precipitation added** as input feature; soil deliberately omitted with future-work flag (D019).
- **Methodology committed** to a DL-vs-GBM family ablation, with three explicit GBM TL strategies (D020).
- **"First systematic" claim removed**, replaced with specific contributions list (D021).

---

## 11. References

References to be added during Phase 1 literature review (via NotebookLM proxy + Zotero). Cite keys will be tracked in `manuscript/refs.bib` and structured notes in `docs/LITERATURE.md`. No paper will be cited in this proposal that has not been read and notes recorded.
