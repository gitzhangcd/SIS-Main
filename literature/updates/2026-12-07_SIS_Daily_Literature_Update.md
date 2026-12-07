# SIS Daily Literature Update｜2026-12-07

Base 316f53d3ab5cdf8dccdcf8187e2f93332864488c. arXiv cs.AI recent https://arxiv.org/list/cs.AI/recent remains Dec 4 (285 new+cross-listed); seven delayed discoveries from Dec 3 submissions, two historical ICML papers with preprint lineage. Targeted search (not exhaustive) of arXiv, ACL, PMLR, OpenReview, ICLR, NeurIPS and Nature; NeurIPS virtual blocked, no independently verified community replication. Selected HTML sections for MaxSAT, VeilGRPO, CADAgentBench, P0 CREW and telemetry; remainder abstract-level, no independent reproduction. Nine new candidates, dedup by exact title and IDs against full Registry; no final promotion. Existing CREW formal lineage reconciled rather than duplicate. 

### SIS-CAND-20261207-01｜AgentSelect: Benchmark for Narrative Query-to-Agent Recommendation
- **StudyVersionRecord:** https://proceedings.mlr.press/v306/shi26ac.html ; https://arxiv.org/abs/2603.03761; Shi et al.; ICML July 6–11, PMLR 306, delayed discovery; preprint March 4, same lineage; abstracts.
- **SIS:** DESCRIPTIVE_ONLY for instrument; ASR ACTION_SELECTION_EFFECT hypothesis; BGT; DR/MEAS/IA/ID/BT; QUERY_CONDITIONAL_CONFIGURATION_RECOMMENDATION; CL1/I1/T2 performance-only candidate. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 111179 queries, 107721 configurations, 251103 positive-only interactions from >40 sources; controlled profile edits and unseen marketplace reported. Recommendation relevance is not execution utility; missing negatives, synthetic composition, popularity and catalog shift. Randomize actual execution of matched configurations, independent success/cost. SHARPENS; Worth Skimming.

### SIS-CAND-20261207-02｜Data Agent: Learning to Select Data via End-to-End Dynamic Optimization
- **StudyVersionRecord:** https://proceedings.mlr.press/v306/yang26bq.html ; https://arxiv.org/abs/2603.07433; Yang et al.; ICML July 6–11, PMLR 306, delayed discovery; March 8 preprint; abstracts.
- **SIS:** ASR POLICY_VALUE candidate; BGT; DR/TD/MEAS/ID/BT; TRAINING_STATE_CONDITIONED_SAMPLE_SELECTION_NET_VALUE; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: learned sample selection combining difficulty and uncertainty, adaptive weighting; reported >50% cost reduction on ImageNet-1k and MMLU at maintained performance. Full cost and variance not audited; repeated optimization across datasets not fixed policy transfer. Equal lifecycle compute, fixed/random/uncertainty-only and independent test. SHARPENS; Worth Skimming.

### SIS-CAND-20261207-03｜From Static Portfolios to Online Switching: Robust MaxSAT Stochastic Local Search with Trajectory-Aware Selection
- **StudyVersionRecord:** https://arxiv.org/html/2612.05946v1; Ye et al.; submitted Dec 3, Dec 4 listing; § online selection Tables 1–2.
- **SIS:** ASR ACTION_SELECTION_EFFECT candidate; BGT; DR/TD/MEAS/ID/BT; STATE_PRESERVING_ONLINE_SOLVER_SWITCH_NET_VALUE; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/NULL/LIMIT: 4 solvers × 2 tracks, AS or OAS improves mean score over best fixed config in 7/8; SATLike unweighted OAS .645 vs best .714; USWLS weighted AS .759 vs OAS .722. Prediction charged to time budget, solver state retained, train mse24/test mse23, one fixed seed per instance, nominal paired tests. Random/fixed schedule, fresh seeds, switching cost/state reset factorial. SHARPENS; Must Read.

### SIS-CAND-20261207-04｜Online Active Testing: Adaptive Importance Sampling for Unbiased Risk Estimation in Data Streams
- **StudyVersionRecord:** https://arxiv.org/abs/2612.05567v1; Schmutz et al.; Dec 3, Dec 4 listing; abstract only.
- **SIS:** DESCRIPTIVE_ONLY instrument; ASR VALUE_OF_INFORMATION/POLICY_VALUE candidate for sampling; BGT; DR/MEAS/ID/EG/BT; STREAMING_RISK_ESTIMATION_AT_LABEL_BUDGET; conditional theory CL0/I0/T0; empirical CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/SUPPORT: online adaptive importance sampling, variance criterion expected second loss moment; molecular simulation task requires ~35% labels to match uniform estimator accuracy vs oracle ~20%. Need positivity, known selection probabilities, conditional design and drift audit; not downstream decision utility. Compare uniform, uncertainty and loss-second-moment sampling under known streaming truth. SHARPENS; Must Read.

### SIS-CAND-20261207-05｜VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents
- **StudyVersionRecord:** https://arxiv.org/html/2612.05497v1; Sun et al.; Dec 3, Dec 4 listing; §4.3 and appendices referenced therein.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate for training; SDR TRAJECTORY_EFFECT hypothesis; BGT; MI/TD/MEAS/ID/BT; OBSERVATION_MASKING_AND_RESPONSE_FILTERING_ROBUSTNESS; CL1/I2-local candidate/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/NULL: full rollout then mask observations and exclude immediate following response loss; WebShop latest observation 4.60→43.87%, ALFWorld latest step 16.42→63.43%; unseen summary perturbation WebShop 13→44.47%, ALFWorld content truncation −5.22pp; some null comparisons. 3 WebShop seeds; training time 99.4 vs 103 min inconsistent direction across seeds. Training exposure/checkpoint selection, missingness distribution, loss filtering confound; factorial with equal rollout and independent corruption families. SHARPENS; Must Read.

### SIS-CAND-20261207-06｜CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows
- **StudyVersionRecord:** https://arxiv.org/html/2612.06015v1; Liu et al.; Dec 3, Dec 4 listing; §§3–5, App B.3, D.2 Table 8.
- **SIS:** DESCRIPTIVE_ONLY instrument; SCF CAPABILITY_FRONTIER_SHIFT hypothesis; BGT; MEAS/EG/ID/BT/TD; VISIBLE_VS_HELDOUT_PHYSICAL_LOAD_FEASIBILITY; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 200 tasks, 11 agents, strongest 75% overall; 100 design tasks with 310 hidden load cases. Top reported design model visible feasibility 98%, offline 70%, 93.3% failures hidden-only. Rule-based isolated FEM, not physical specimen validation; load perturbation template, material assumptions, geometry and task distribution. Test unseen load families and independent simulation/physical gold. SHARPENS; Must Read.

### SIS-CAND-20261207-07｜FireAnt: Efficient on-device agentic phone control
- **StudyVersionRecord:** https://arxiv.org/abs/2612.06285v1; Jalalirad et al.; Dec 3, Dec 4 listing; abstract and HTML contents inspected.
- **SIS:** SCF ORGANIZATION_EFFECT/CAPABILITY_FRONTIER_SHIFT candidates; BGT; CSCI hypothesis; MI/IA/MEAS/ID/BT; API_INTERFACE_AND_PORTABLE_ACTION_LAYER_SYSTEM_FRONTIER; CL1/I1/T2 performance-only candidate. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation: jointly design API-first mock environment, structured action policy and portable adapter; same policy deployable without retraining; reported Pareto advantage on two benchmarks and on-device demonstration. Training data, modality, execution affordances, hardware and budget jointly change; not isolated API effect. Freeze executor and task, cross interface × training regime; compare target app outcomes. SHARPENS; Must Read.

### SIS-CAND-20261207-08｜See, Plan, Act: Aligning Task Progress and Action Execution in GUI Reinforcement Learning
- **StudyVersionRecord:** https://arxiv.org/abs/2612.05569v1; Liu et al.; Dec 3, Dec 4 listing; abstract only.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/TD/MEAS/ID/EG/BT; PROGRESS_AND_EXECUTION_CREDIT_ASSIGNMENT_GAIN; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: SPACE separates step progress and visual action feedback, 844 tasks with executable checks, 4 benchmarks; reported +14.3/+5.7pp over GRPO at 4B/9B. Reward/checker validity, training budget and credit components need full audit; not mediation. Factorial progress credit × execution credit with independent gold. SHARPENS; Worth Skimming.

### SIS-CAND-20261207-09｜Evaluating Enterprise Agents From the Traces They Leave
- **StudyVersionRecord:** https://arxiv.org/abs/2612.05459v1; Antonelli et al.; Dec 3, Dec 4 listing; abstract only.
- **SIS:** DESCRIPTIVE_ONLY instrument; BGT; TD/EG/MEAS/ID/BT; POSTHOC_TRACE_METRIC_VALIDITY_AND_COVERAGE; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/implementation: taxonomy 93 frameworks; Syllo-Eval reads existing traces with score provenance, 4 agents/3 benchmarks; human agreement and document relevance recovery reported; 800k-token comparison counts unscored lists as zero. Trace missingness, scoring coverage and evaluator overlap; not causal failure attribution. Inject hidden faults, report coverage and accuracy conditional on scoring separately. SHARPENS; Worth Skimming.

## Synthesis / proposed experiments
1. Distinguish unbiased monitoring from optimization or deployment value: online inverse-probability risk estimation with positive sampling propensities, independent calibration, drift and effective sample size checks.
2. Compare static selection, state-preserving switching and reset switching with equal full costs, fixed and random controls; negative results important.
3. Test representation robustness under controlled missing observations, not only full context; independent new missingness families and state-sufficiency checks.
4. Distinguish visible validation from hidden physical feasibility, measurement coverage from accuracy, and recommendation relevance from actual task utility.
Impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0. §§9,36,38,54,66–67,82,91–94 cover questions; no evidence requiring new canonical estimand or nonreplaceable capability. No normative change.

P0 065/071/080: [audit](../evidence-map/audits/SIS_P0_Reaudit_2026-12-07.md).
