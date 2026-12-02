# SIS Daily Literature Update｜2026-12-02
Base c4fc429609f47a88b8ef79de300bb64f6f383a8c. Master, complete registry, queue, P0 map/schema and previous note retrieved. arXiv cs.AI 2026-12-01 new 872 total records, 208 new primary submissions; focused screening, not exhaustive. Eight new preprints first submitted Nov 27–30, one newly discovered revised preprint (SIM v2; no material-delta claim), one peer-reviewed early article Dec 1. Targeted proceedings/OpenReview/ACL/journal and technical discovery queries; no other confirmed formal archives admitted. Primary-source version/title dedup. Selected HTML sections for TAME, BranchCert, Measure Then Revise, evidence transfer, decomposition and SIRCA; others abstract level. No independent reproduction. Community and official industrial reports discovery-only. Other promising leads deferred for audit: arXiv:2611.38105, 2611.38195, 2611.38501, 2611.38107. 


---

## 2026-12-02 Daily candidate intake (Dec 1 announcement and publisher early article)

### SIS-CAND-20261202-01｜A real-world evaluation of LLM medication safety reviews in NHS primary care
- **StudyVersionRecord:** https://www.nature.com/articles/s41746-026-03457-w ; arXiv:2512.21127 (2025-12-24); Normand et al.; 2026-12-01 peer-reviewed accepted early article, not final VoR; publisher abstract and earlier preprint abstract.
- **SIS:** DESCRIPTIVE_ONLY; SDR RECOVERY_EFFECT and SCF CAPABILITY_FRONTIER_SHIFT future hypotheses; BGT; MEAS/EG/ID/BT/TD; ISSUE_DETECTION_VS_COMPLETE_ISSUE_INTERVENTION_VALIDITY; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: publisher confirms 46.9% fully correct issue-intervention pairs; preprint reports 277 risk-enriched patients, sensitivity 100%, specificity 83.1%, clinician reference. Retrospective, enrichment, reference variability, local care processes; no patient benefit or causal mechanism identification. Independent clinician adjudication and complete action-level gold; SHARPENS; Must Read.

### SIS-CAND-20261202-02｜TAME: A Unified Acceptance Model for Self-Improvement Loops with Statistical Guarantees
- **StudyVersionRecord:** https://arxiv.org/abs/2611.40416v1; Hamm & Zhang; 2026-11-30; HTML Lemma 1, Theorems 1–2, Proposition 1, limitations.
- **SIS:** ASR POLICY_VALUE candidate; separate SDR LONG_HORIZON_EFFECT; BGT; DR/TD/EG/MEAS/ID/BT; ANCHOR_CONDITIONAL_CUMULATIVE_REGRESSION_BOUND; CL0 formal/I0/T0, CL1 simulation/I1/T0; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: start/record anchors bound category degradation by tolerance plus twice estimation error; incumbent anchor admits cumulative k*eta loss in a constructed chain. Fresh iid items fixed after candidates, fixed evaluator, measured categories only; reuse requires limited acceptance-bit disclosure and finite horizon. Test adaptive leakage, dependent tasks and evolving gold; SHARPENS; Must Read.

### SIS-CAND-20261202-03｜Pay Once, Certify Every Round: Anytime-Valid Verdicts for Self-Improving Programs
- **StudyVersionRecord:** https://arxiv.org/abs/2611.41181v1; Wang et al.; 2026-11-30; HTML Theorem 2, Table 3, §5.5.
- **SIS:** ASR SELECTIVE_ACTION_UTILITY / POLICY_VALUE candidate; BGT; DR/EG/MEAS/ID/BT; ANYTIME_FINITE_TABLE_ACCEPTANCE_ERROR_VS_EXECUTION_COST; CL0 formal/I0/T0; CL1 empirical/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: BranchCert uses shared parent, random without-replacement order, confidence sequences and fixed history predictions; ACCEPT/NONE BETTER/UNDECIDED. Across seven live tool-use tables agrees with full table; fixed order ablation errs in 20.8% of decided HELM runs. Finite table not population guarantee, fresh executions differ even temperature zero, chain error spending required; compare fresh family-level gold and cost including executed unread cells; SHARPENS; Must Read.

### SIS-CAND-20261202-04｜Measure Then Revise: Budgeted Compute Routers From a Harness Self-Improvement Loop
- **StudyVersionRecord:** https://arxiv.org/abs/2611.39968v1; Sah et al.; 2026-11-29; HTML §§5.1–5.5, Table 4 discussion.
- **SIS:** ASR REGULATION_NET_VALUE candidate; BGT; CSCI hypothesis; DR/MI/TD/MEAS/ID/BT; MEASURE_REVISE_VS_DISCARD_BUDGET_COMPLIANCE_AND_HELDOUT_GAIN; CL1/I1–I2-local candidate/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/NULL: 75 loops, 966 harnesses, >445k conversations; text guidelines/guards -3.0 to +0.2 pp held-out; revision violations 38/72 to 2/72; six seeds +11.6±2.9 pp vs +5.4±6.4 discard. Uniform medium +9.1±2.1 pp at 1.64x vs 1.79x tokens, no significant absolute accuracy difference. Executor response to compute, seed/task clustering, output-token proxy not lifecycle cost; equal resource frontier and independent executor capability; SHARPENS; Must Read.

### SIS-CAND-20261202-05｜Selective Verification of Transferred Evidence-Interaction Explanations in Retrieval-Augmented Language Models
- **StudyVersionRecord:** https://arxiv.org/abs/2611.38190v1; Nasir & Khan; 2026-11-27; HTML §§5.1–5.5.
- **SIS:** ASR VALUE_OF_INFORMATION candidate; separate SCF MECHANISM_INTERACTION_EFFECT candidate; BGT, CSCI hypothesis only; DR/MI/IA/EG/MEAS/ID/BT; TARGET_VERIFICATION_OF_SOURCE_EVIDENCE_CONTRASTS; CL1/I2-local candidate/T2 performance-only (not T3/T4); provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/NULL: 4 passages/16 subsets, 4 deletion and 6 pairwise contrasts; 5 readers, 3 datasets, 900 evaluation questions, independent reference bank. At 32 responses corrected contrast error .025 vs .040 target-only (Holm p<.001); PPO .026 no supported advantage. Fixed passages, decoding, reference answer, shared templates; input intervention not internal mediation. Test unseen passage/task families and contradictory priors; SHARPENS; Must Read.

### SIS-CAND-20261202-06｜Rethinking Decomposition: A Controlled Pilot Study of Agentic Text-to-SQL
- **StudyVersionRecord:** https://arxiv.org/abs/2611.38183v1; Liao et al.; 2026-11-27; author reports IEEE Big Data acceptance; archival publication not verified; HTML §IV, Table II.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; separate ASR ACTION_SELECTION_EFFECT; BGT; MI/IA/DR/MEAS/ID/BT; MATCHED_DIRECT_VS_DECOMPOSITION_EXECUTION_ACCURACY_LATENCY; CL1/I2-local candidate/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** LIMIT/NULL: 100 custom + 62 BIRD questions; GPT-4.1 mini direct 86%, both decompositions 85%, paired CI [-4.4,+2.4] and [-7.5,+5.5] pp; forced decomposition 72–97/100 depending on model, latency >2x, 96.9% valid subquestions. Non-significance not equivalence, retries/composer and actual routing differ, limited questions. Matched compute and mandatory manipulation checks; CHALLENGES complexity assumption, not SIS; Must Read.

### SIS-CAND-20261202-07｜SIRCA: Root Cause Attribution in LLM Agent Trajectories via Static Interventions
- **StudyVersionRecord:** https://arxiv.org/abs/2611.38588v1; Jiang et al.; 2026-11-28; HTML §3.4, §4.1 and abstract.
- **SIS:** DESCRIPTIVE_ONLY diagnostic; SDR PROPAGATION_EFFECT/RECOVERY_EFFECT hypotheses; BGT; TD/MI/EG/MEAS/ID/BT; FEEDBACK_ANCHORED_STATIC_GRAPH_LOCALIZATION; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: static graph removal and LLM-scored hypothetical repairs, not executed counterfactuals. Relative localization gains 36.59% AG and 13.51% HC Who&When; wireless dataset 50 with multi-root annotations; judge dependence, graph validity, labels not causal gold. Compare targeted vs sham replay in frozen state; SHARPENS; Must Read.

### SIS-CAND-20261202-08｜RSI-Atlas: From Paper Chains to Verified Research Steps
- **StudyVersionRecord:** https://arxiv.org/abs/2611.38294v1; Xiao et al.; 2026-11-27; technical report preprint abstract.
- **SIS:** DESCRIPTIVE_ONLY instrument; SCF CAPABILITY_FRONTIER_SHIFT and ASR POLICY_VALUE future candidates; BGT; MEAS/EG/ID/BT/TD; FROZEN_PROTOCOL_RESEARCH_STEP_REPRODUCTION_AND_NOVELTY; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 7317 papers, 1236 citation chains, pilot 20 tasks/6 chains; two systems improve 12 and 10 tasks, operator code repairs separate; 3/12 improvements on two ablation chains contradict proposed mechanism, 6 routes match references. Public reference contamination, pilot size, evaluator/protocol and human repairs; hidden time-frozen references and independent reproduction; SHARPENS; Must Read.

### SIS-CAND-20261202-09｜Self-Improvement Memory Enables Continual Recursive Self-Improvement
- **StudyVersionRecord:** https://arxiv.org/abs/2611.18856v2 ; v1 https://arxiv.org/abs/2611.18856v1; Yu et al.; v1 2026-11-13, v2 2026-11-29, newly discovered revision; abstracts identical in checked fields, material revision not asserted.
- **SIS:** ASR POLICY_VALUE candidate; BGT; DR/TD/EG/MEAS/ID/BT; OPTIMIZER_EDIT_HISTORY_TRANSFER_VS_HARNESS_ONLY; CL1/I1/T2 performance-only; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: across four domains stores rationale, prediction, outcomes and context for optimizer; coding ten paired independent source runs +2.36 points p=.003 vs harness-only. Source history info volume, compatible target selection and lifecycle costs; random/sham history, held-out task families and fixed transfer budget; SHARPENS; Must Read.

### SIS-CAND-20261202-10｜StateForge: Synthesizing Verifiable Long-Horizon Data for Tool-Using Agents via State-Change Supervision
- **StudyVersionRecord:** https://arxiv.org/abs/2611.38108v1; Fei et al.; 2026-11-27; abstract.
- **SIS:** SCF CAPABILITY_FRONTIER_SHIFT candidate; separate SDR RECOVERY_EFFECT hypothesis; BGT; MI/TD/EG/MEAS/ID/BT; STATE_CHANGE_SUPERVISION_VS_REFERENCE_CALL_MATCHING; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/Implementation: 544 executable environments, 1697 tasks, mean 69 calls; 4B model reports 91.17% tau2 macro success, 43.33% DeepPlanning Shopping, 27.25% BFCL-v3 multi-turn overall. Generated state definition and reward share assumptions, training package/data confounding; independent state gold and matched training, alternative valid paths; SHARPENS; Worth Skimming.

P0 025/028/029 nine provisional claim splits: [audit](evidence-map/audits/SIS_P0_Reaudit_2026-12-02.md). No final promotion or spec edit.

## SIS impact
MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; core pressure WATCH, ScientificCoreDelta=0, ProgramArchitectureDelta=0; no SPEC_REVISION_CANDIDATE. §§3,9,16,20,36–38,53–56,58–62,66–68,82,91–94,165–170: anchor-relative longitudinal retention, sequential validation error, target intervention verification, proxy vs executed counterfactual and independent clinical endpoints all expressible. No new primitive. 
Suggested experiments: (1) start/record/incumbent anchor × tolerance × evaluation noise with locked hidden categories and fresh gold; (2) sequential accept/reject/undecided with alpha spending across rounds and independent family-level test; (3) fixed effort vs measured revised compute router, full lifecycle budget, independent executor compute-response construct; (4) source prior × target evidence intervention × randomized contradictory histories; (5) static localization vs executed targeted/sham repair with known causal gold. Separate conditional formal claims from CL1 empirical findings; no final promotion. See literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-02.md.
