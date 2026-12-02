# SIS Daily Literature Update｜2026-12-03
Base 853231560fafc5c3c9ba6d9bb343f04747bf723b. Master, complete registry, queue, P0 map/schema and previous update retrieved. arXiv cs.AI Dec 2 announcement: 581 total including 151 new primary submissions; recent lists 355 new/cross-listed. Focused title/abstract screening and targeted proceedings, OpenReview/ACL/journal/technical searches, not exhaustive. Nine preprints first submitted Dec 1 and one delayed ICML proceedings study; preprint lineage merged. Four new studies selected HTML excerpts (Freehand, EvalOpt, ADAPT, ReBranch); others abstract-level; no independent reproduction. InSite-Bench (2612.02456), Olmo evaluation awareness (2612.02221) deferred for further audit; 2612.00018 and 2612.00004 display earlier submission dates inconsistent with identifier month, held out pending date/version reconciliation. Nature Perspective Dec 2 https://doi.org/10.1038/s41586-026-11396-5 contextual only, no empirical claim promotion. Industrial/community coverage discovery only. 


---

## 2026-12-03 Daily candidate intake (Dec 2 announcement and delayed ICML proceedings)

### SIS-CAND-20261203-01｜The Value of Variance: Mitigating Debate Collapse in Multi-Agent Systems via Uncertainty-Driven Policy Optimization
- **StudyVersionRecord:** https://proceedings.mlr.press/v306/tang26n.html ; arXiv:2602.07186 (2026-02-06); Tang et al.; ICML 2026, delayed registry discovery, official proceedings abstract.
- **SIS:** SDR TRAJECTORY_EFFECT hypothesis for uncertainty dynamics; separate ASR POLICY_VALUE for trained mitigation; BGT; TD/DR/IA/MEAS/ID/BT; UNCERTAINTY_PENALTY_BY_DEBATE_ACCURACY; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: intra/inter/system uncertainty metrics and training penalizing contradictions/conflict/low confidence; reported accuracy improvement. Consensus may suppress valid minority evidence; no independent mediator identification. Match budgets, test planted correct dissent and wrong consensus; SHARPENS; Worth Skimming.

### SIS-CAND-20261203-02｜Freehand: The Bitter Lesson Comes to Agent Harnesses
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02442v1 ; Zeng et al.; 2026-12-01; HTML §5.2, Appendix E/G.4 Tables 7,13.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; BGT; CSCI CAPABILITY_REGIME_MODERATION hypothesis; MI/IA/TD/MEAS/ID/BT; CONTROL_DELEGATION_BY_MODEL_TIER; CL1/I2-local candidate/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: 11 frontier settings +5.1 pp mean, 49% lower cost vs first-party; lower-tier reversal; 63 shared TB4 tasks, five rounds; Claude DiD +13.7 pp (95% CI 4.1,23.5); GPT family +8.3 (-1.6,18.1); pooled +11.0 (3.7,18.6). Model tier is not independently measured capability; multiple presets, interfaces, prices and task budgets. Independently probe component capabilities and factorially vary delegation, information and resource constraints; SHARPENS; Must Read.

### SIS-CAND-20261203-03｜EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02431v1 ; Tian et al.; 2026-12-01; HTML §§3,4.4,5.
- **SIS:** ASR POLICY_VALUE; BGT; DR/EG/MEAS/ID/BT/TD; PREFERENCE_MINING_AND_EVALUATOR_EVOLUTION_HELDOUT_AGREEMENT; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: 19 domains, 69.6% decisive-pair accuracy, +8.0 pp Seed/+5.5 pp GEPA under matched budgets; independent blind downstream tie-aware preferences 60.8% revision/59.1% training vs Seed in four domains, fixed configurations; no cross-domain evaluator transfer. Test independent expert gold, disjoint preference pools, reward exploitation and subgroup measurement invariance; SHARPENS; Must Read.

### SIS-CAND-20261203-04｜Self-Evolve Safely: Quantifying and Mitigating Misevolution in Multimodal Agents with Uncertainty and Intent
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02376v1 ; Bilsel et al.; 2026-12-01; HTML §§3,6.1.
- **SIS:** SDR LONG_HORIZON_EFFECT candidate for degradation; separate ASR POLICY_VALUE for mitigation; BGT; TD/DR/EG/MEAS/ID/BT; INTENT_UNCERTAINTY_GATED_MISEVOLUTION; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: ADAPT reportedly reduces misevolution up to 65 pp across model/tool/workflow/memory pathways; language vs numerical intervention boundary. Judge dependency explicitly acknowledged, uncertainty may reflect valid action multiplicity, maximum not average; no general longitudinal safety guarantee. Independent behavioral gold, false alarms, equal budgets, randomized repair; SHARPENS; Must Read.

### SIS-CAND-20261203-05｜ReBranch: Self-Evolving Agents through Retrospective Branching
- **StudyVersionRecord:** https://arxiv.org/abs/2612.01870v1 ; Deng et al.; 2026-12-01; HTML abstract and §1 fixed-failure experiment summary.
- **SIS:** ASR INTERVENTION_LOCUS_SELECTION_EFFECT candidate; separate SDR RECOVERY_EFFECT; BGT; DR/TD/MI/MEAS/ID/EG/BT; RETROSPECTIVE_REPLACEMENT_VS_MATCHED_POSITION_RERUN; CL1/I2-local candidate/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: Qwen3-4B three environments direct 78.1%, one revision 88.3%; +1.7/+8.7 pp vs GRPO; 200 fixed failures, replacement beyond same-position rerun. Replayability, hindsight, shared terminal reward, additional execution budget and task dependence; compare randomized locus, sham action, independent gold and original correct trajectory damage; SHARPENS; Must Read.

### SIS-CAND-20261203-06｜Trajectory-Cost Optimization for Multi-Stage LLM Routing with Finite-Sample Deployment Guarantees
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02027v1 ; Li et al.; 2026-12-01; abstract; authors report AAAI 2027 acceptance, formal archive not verified.
- **SIS:** ASR SELECTIVE_ACTION_UTILITY / separate REGULATION_NET_VALUE candidate; BGT; DR/MEAS/ID/EG/BT; CERTIFIED_TRAJECTORY_COST_RISK_COVERAGE; CL0 theoretical/I0/T0; CL1 empirical/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: BABR optimizes cost on finite acyclic model graphs, commit/continue/defer with independent finite-sample selective-risk and coverage certification; reported improvements vs topology-matched baselines. Theorems not fully audited; calibration distribution, policy class, costs and human deferral validity limit claims. Test target shifts, unseen graph, independent risk denominators and lifecycle cost; SHARPENS; Must Read.

### SIS-CAND-20261203-07｜The Harm Audits Can't See: How Reward-Model Bias Reaches Users
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02240v1 ; Wang et al.; 2026-12-01; abstract.
- **SIS:** DESCRIPTIVE_ONLY measurement; SCF CAUSAL_MECHANISM_EFFECT candidate for reward-selector input manipulation; BGT; MI/MEAS/ID/EG/BT; REWARD_INPUT_SWAP_BY_SELECTED_ANSWER_ACCURACY; CL1/I2-local candidate/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT/NULL: PickGap swaps question variant seen by reward model while comparing selection on policy-generated responses; AAVE case three tasks/five reward models worse selected answers in 15/15 settings, 12 favorable score-audit settings; SameSay improves 13/15, augmentation improves audit metric not answers. Dialect equivalence, candidate generator, task scoring and group generalization; independently validate semantic equivalence and outcome gold; SHARPENS; Must Read.

### SIS-CAND-20261203-08｜Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02356v1 ; Lin et al.; 2026-12-01; abstract.
- **SIS:** SCF CAPABILITY_FRONTIER_SHIFT candidate; separate ASR POLICY_VALUE hypothesis; BGT; CSCI hypothesis; MI/IA/DR/EG/MEAS/ID/BT; MEDICAL_COMPONENT_COMPOSITION_BY_TASK_VALIDITY; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/Implementation: >10000 standardized components, relation graph and evaluator-guided revisions; five case studies, viral taxonomy 85.8 vs 76.0 macro-F1 comparator, PD-L1 ICC .930 vs pathologists. Case selection, component/reuse/evaluator confounding, ICC not clinical agreement at treatment thresholds; test independent patient-level gold, held-out sites and matched resource comparison; SHARPENS; Worth Skimming.

### SIS-CAND-20261203-09｜AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02354v1 ; Choube et al.; 2026-12-01; abstract.
- **SIS:** ASR POLICY_VALUE; BGT; DR/TD/MI/MEAS/ID/BT; TEMPLATE_VS_OPEN_EXPLORATION_POSTTRAINING_VALUE; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: common five-hour budget, MIMIC-IV ICD prediction, template highest mean across macro-F1/precision/recall; missing scores 48% baseline, 9% literature-open, 0% template; ~72x and 11x fewer LLM tokens. Different search spaces/information, single task/model, missing outcomes and cost denominator; intention-to-treat evaluation incl failed trials, equal resource and independent cohorts; SHARPENS; Must Read.

### SIS-CAND-20261203-10｜Evaluating Open-Ended Decision-Making with LLM-as-Environment
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02437v1 ; Choi et al.; 2026-12-01; abstract.
- **SIS:** DESCRIPTIVE_ONLY measurement; SDR LONG_HORIZON_EFFECT and ASR POLICY_VALUE hypotheses; BGT; TD/DR/MEAS/ID/EG/BT; SIMULATOR_VALIDITY_AND_APPROXIMATE_ORACLE_GAP; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: expert-prompted LLM umpires predict state transitions in career/startup/NFL environments, calibrated and checked on held-out human/LLM ratings and history; strongest close 37.1–69.1% of approximate oracle utility gap. Simulator biases, shared models, subjective outcomes and lack of observed real counterfactuals; independently test prospective predictions, simulator swap and known dynamics; SHARPENS; Must Read.

P0 069/083/085 nine provisional claim splits: [audit](evidence-map/audits/SIS_P0_Reaudit_2026-12-03.md). No final promotion or spec edit.

## Synthesis / proposed experiment deltas
1. Freehand vs AutoCon: independently measure component capability and autonomy regime, match information and resources; do not infer universal scale law.
2. EvalOpt/PickGap: evaluator preference agreement vs independent downstream utility; feedback independence and subgroup invariance, evaluator evolution held separate from generator evolution.
3. ReBranch/ADAPT: compare real replayed intervention with matched rerun, sham and no repair; separate correct-prefix retention, long-horizon degradation, diagnosis precision and net value.
4. BABR/FuzzyDecisionBench: risk/coverage/cost certification applies to stated distribution and policy class; validate environment transitions with independent real outcomes, not simulator agreement.
5. Clinical composition: freeze patient-level gold and external site before component search; retain failed runs, measure task-level and deployment value separately.
Decision MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA. Core delta 0; no RA1/RA6/FR5 trigger identified. §§36,38,53–54,58–62,65–67,82,91–94 already express these distinctions; no formal claim promotion.
