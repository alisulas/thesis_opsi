# Reviewer Questions — Anticipated

Pre-empt the questions a Q1 reviewer is likely to ask. Build this list early; answer each in the manuscript before submission. Update as we read closer competitors and as `peer-reviewer` agent rounds surface new ones.

---

## Foundational

1. Is the gap real, or is there a paper we missed that already does this?
2. Why these three target countries specifically — would the result generalise to other rice-producing data-poor regions?
3. Why one source domain only (e.g., USA) — would multi-source pre-training change N*?
4. Why "minimum" data — practitioners may have more; is N* the most useful quantity to report?

## Methodology

5. ~~How is "operationally useful accuracy" justified?~~ **Addressed in v0.2 (D016)**: RMSE ≤ province-specific IQR of seasonal yield, with sensitivity at 0.5×, 1.5×, 1σ. New sub-question: why IQR over σ, and what temporal window for IQR?
6. How are train / val / test splits constructed to avoid temporal or spatial leakage?
7. How many seeds and which statistical test for "method A > method B" claims?
8. How is hyperparameter tuning done at small target sample sizes without overfitting the validation set?
9. Power-law fit `αN^(-β) + b` — how is goodness-of-fit assessed? What if the true curve is not a power law?

## Domain shift

10. How is domain shift quantified, and is the chosen statistic (MMD) appropriate for the feature space used?
11. ~~Is the relationship between domain shift and N* causal, correlative, or descriptive?~~ **Refined in v0.2 (D018)**: with $n=15$ pairs, framed as multivariate **descriptive** analysis, not causal. New sub-question: is $n=15$ enough to support multivariate description, and how is it visualised?

## Data and reproducibility

12. How representative are the chosen target provinces of the broader country? Bias risk?
13. Is the satellite preprocessing pipeline reproducible? Cloud masking, gap filling, temporal aggregation?
14. Are the yield records homogeneous over the study period? Definitional changes? Reporting frequency?
15. Are smallholder vs commercial yield differences captured or confounded?

## Generalisation

16. Would the same N* hold for different operational thresholds (10%, 20%)?
17. Would N* hold under deliberate adversarial domain shift (e.g., test on a province held out from training)?
18. How transferable is the conclusion to crops other than rice — even informally?

## Reviewer 2 (skeptical)

19. Is this just another "transfer learning works in agriculture" paper with a sample-size axis bolted on?
20. The "minimum data threshold" framing is intuitive but is the actual contribution methodologically novel, or just an empirical exercise?
21. Why not a Bayesian model with informative priors instead of TL — wouldn't that solve the data-scarcity problem more elegantly?

## New questions surfaced by v0.2

22. **IQR sub-decision**: why IQR over σ specifically, and over which temporal window (full history, last 10 years, rolling)?
23. **GBM "transfer learning" semantics**: why these three GBM TL strategies (source-only, pretrain+refit, instance-weighted) and not TrAdaBoost or stacking? How is GBM fine-tuning made comparable to DL fine-tuning in a way that justifies the apples-to-apples claim?
24. **Province selection**: by what criterion are 5 provinces chosen per target country? How is cherry-picking guarded against — pre-registered protocol, or sensitivity analysis with alternative selections?
25. **Statistical power for shift-to-$N^*$ mapping**: with $n=15$ pairs and multiple shift dimensions, what's the descriptive resolution achievable? Pre-register the visualisation and reporting protocol.
26. **Soil omission**: precipitation is included but soil is not — why exactly is the soil-shift contribution presumed small? Is there literature evidence on relative contribution to yield variance?
27. **Climate shift via precipitation MMD**: why precipitation alone rather than a multivariate climate space (T, radiation, precipitation, VPD)? What's the cost of adding temperature given ERA5-Land has it?
28. **"Family ablation" framing**: is the DL-vs-GBM contrast a true contribution or just two parallel experiments? Reviewer may push for an explicit hypothesis on which family wins under which shift conditions.
29. **Intra-country structure assumes provincial yield data exists**: what's the contingency if Phase 2 inventory shows fewer than 5 provinces per country with adequate yield data?

---

## Status
- [x] Operational accuracy threshold answered (D016) — sub-decision on IQR window pending
- [x] Domain-shift framing refined to descriptive multivariate (D018)
- [ ] Answers for Q1-4, 6-10, 12-21 drafted in manuscript Methods / Discussion
- [ ] Q22-29 (new in v0.2) answered with Phase 1-2 evidence
- [ ] Run `peer-reviewer` agent on draft sections to surface further questions
- [ ] Re-review this list after Phase 2 data inventory and Phase 3 baselines
