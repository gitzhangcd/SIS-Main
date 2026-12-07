# SIS P0 Claim-Level Re-Audit｜2026-12-07
Base 316f53d3ab5cdf8dccdcf8187e2f93332864488c. First coder only. No independent reproduction; final columns and historical registry labels retained.

## SIS-LIT-065 CREW
Sources https://aclanthology.org/2026.emnlp-main.2052/ (October 2026), https://arxiv.org/abs/2609.15721 (September 14), same lineage. Preprint §§4.2–4.3 Tables 1–4; formal abstract verified.
- 065-C1 | ASR POLICY_VALUE candidate | BGT; DR/IA/MEAS/ID/EG/BT | learned decentralized action selection: overall judge score 3.82 vs architecture-aware centralized 3.80, citation verification 99.33 vs 99.67%, tokens 198.74K vs 181.29K, time 755 vs 822 s (Table 1). CL1/I1/T1 SUPPORT/LIMIT; not universal superiority. Match full training/inference cost and independently audit citations and claims.
- 065-C2 | SCF ORGANIZATION_EFFECT candidate | MI/IA/MEAS/ID/BT | naive orchestrator 3.40 vs architecture-aware 3.80, bundled structural change, CL1/I1/T1. Separate shared workspace, local knowledge and action set via factorial intervention.
- 065-C3 | ASR POLICY_VALUE transfer candidate | DR/MEAS/ID/BT; BGT | trained controller applied to other inference models and Multi-News without retraining; CL1/I1/T2 performance-only; token cost much higher than long-context baseline, some citation metrics lower. Test same budget on independent domain gold, no causal invariance. SPLIT/CONFIRM; preprint selected tables checked, final version tables pending.

## SIS-LIT-071 SVMemAgent
Source https://arxiv.org/abs/2609.18540 (September 16), original abstract; HTML unavailable.
- 071-C1 | ASR ACTION_SELECTION_EFFECT candidate | DR/TD/MEAS/ID/BT; BGT | online replace/discard decisions under unknown future query and bounded frames; reported advantage over online baselines and competitive offline methods; CL1/I1/T1. Equal frame and compute budgets, held-out query distribution.
- 071-C2 | SCF CAUSAL_MECHANISM_EFFECT hypothesis | MI/MEAS/ID/BT | preference for text-containing frames observed, causal value not identified; CL0/I0/T0 for independent mechanism. Randomized retention of textual/nontext cues with equal information.
- 071-C3 | DESCRIPTIVE_ONLY boundary | TD/MEAS/ID/BT | online vs offline privileged query/future observations are different information regimes, CL0/I0/T0 design distinction; compare matched legal information and downstream error. SPLIT; FULLTEXT_PENDING.

## SIS-LIT-080 Semantic Layer Induction
Source https://arxiv.org/abs/2609.19615 (September 17), primary rendered text §§4.1–4.6 Tables 1–3.
- 080-C1 | SCF ORGANIZATION_EFFECT candidate | MI/MEAS/ID/BT; BGT | 100 mappings, five human experts, blind review full pipeline 82.3 vs initial 51.6 on 100-point scale, reported p<.01; CL1/I1/T1 SUPPORT; bundled steps, one retailer dataset, rater clustering/selection. Independent task-level truth and paired clustered analysis.
- 080-C2 | SCF CAUSAL_MECHANISM_EFFECT candidate | MI/MEAS/ID/BT | removing embedding retrieval (BM25 only) score 57.8 vs 82.3; removal of feature identification 64.1; CL1/I1/T1, ablations change information supply. Match retrieval budget and evidence, sham links and independent mapping validity.
- 080-C3 | DESCRIPTIVE_ONLY instrument | MEAS/EG/ID/BT | 500 annotated mappings, reported judge/human kappa .87; maintenance 10→2 hours/week in author experiment, distinct efficiency claim CL1/I1/T1; agreement not truth, evaluator overlap, no independent cross-domain transfer. Evaluate calibration on new business domain and intentionally invalid mappings. SPLIT/CONFIRM.
No final CL2+ or T3+ confirmation.
