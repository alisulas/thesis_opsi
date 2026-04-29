# Reviewer Questions — Anticipated

Pre-empt the questions a Q1 reviewer is likely to ask. Build this list early; answer each in the manuscript before submission. Update as we read closer competitors and as `peer-reviewer` agent rounds surface new ones.

---

## Foundational

1. Is the gap real, or is there a paper we missed that already does this?
2. Why these three target countries specifically — would the result generalise to other rice-producing data-poor regions?
3. Why one source domain only (e.g., USA) — would multi-source pre-training change N*?
4. Why "minimum" data — practitioners may have more; is N* the most useful quantity to report?

## Methodology

5. How is "operationally useful accuracy" justified? RMSE 15% of mean yield is one threshold — why not country-specific or task-specific?
6. How are train / val / test splits constructed to avoid temporal or spatial leakage?
7. How many seeds and which statistical test is used for "method A > method B" claims?
8. How is hyperparameter tuning done at small target sample sizes without overfitting the validation set?
9. Power-law fit `αN^(-β) + b` — how is goodness-of-fit assessed? What if the true curve is not a power law?

## Domain shift

10. How is domain shift quantified, and is the chosen statistic (e.g., MMD) appropriate for the feature space used?
11. Is the relationship between domain shift and N* causal, correlative, or descriptive?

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

---

## Status
- [ ] Answers drafted in manuscript Methods / Discussion sections
- [ ] Run `peer-reviewer` agent on draft sections to surface additional questions
- [ ] Re-review this list after Phase 2 data inventory and Phase 3 baselines
