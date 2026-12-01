# SIS Daily Literature Update｜2026-12-01
Base 1f81dba3604001d43b64a524eb88d6f43892419b; master, complete registry, queue, P0 evidence map, ClaimRecord schema and previous note retrieved; relevant §§9,23–38,40–50,54,58–62,66–68,82,91–94,165–170 checked. arXiv cs.AI new 2026-11-30: 656 entries including 176 new primary submissions; recent 410 new/cross-listed. Selected title screening, not exhaustive full-text review. All ten candidates first submitted 25–27 Nov; newly announced Nov 30. Targeted ACL Anthology, OpenReview/NeurIPS, ICML/ICLR proceedings, journals and community discovery search; no additional independently verified formal new studies selected. Two author acceptance statements kept as preprints pending official archival source. All ten identifiers and titles absent from complete registry. Counterfactual Debugging, Harness Tax and Reward Hacking selected HTML sections/tables checked; others mainly abstracts (Synergy/Recombination HTML outline only). No independent reproduction.


---

## 2026-12-01 Daily candidate intake (new announcement 2026-11-30)

### SIS-CAND-20261201-01｜Counterfactual Debugging the World Model Transfer Gap
- **StudyVersionRecord:** https://arxiv.org/abs/2611.35226v1; Li et al.; 2026-11-25; HTML §§3–4, Table 1, Appendix A. Preprint source; no independently verified formal archive.
- **SIS:** SDR PROPAGATION_EFFECT (candidate); BGT; TD/MI/MEAS/ID/BT; TRAJECTORY_SPECIFIC_COUNTERFACTUAL_GAP_ATTRIBUTION; CL1 empirical/I2-local/T1; theoretical construction CL0 (not empirical promotion); provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: structural causal model and counterfactual Shapley over transition/reward replacements; recursive partition recovers full gap on reported Pong cases, flat method fails at longer horizons under 5k rollout sweep. Sparse causal steps, sign consistency, replay access/coupling, sim-to-sim not physical transport. Test dense mixed-sign effects, alternative couplings and locked replay gold; SHARPENS; Must Read.

### SIS-CAND-20261201-02｜Prompt Optimization Makes Reward Hacking Legible
- **StudyVersionRecord:** https://arxiv.org/abs/2611.35282v1; Biddulph & Carroll; 2026-11-25; author reports NeurIPS acceptance, independent archival confirmation unavailable; HTML §§4.1–4.2, Appendix G.3 Table 6. Preprint source; no independently verified formal archive.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate for representation/edit; BGT; MI/EG/MEAS/ID/BT; OPTIMIZATION_LOCUS_BY_HACK_DETECTABILITY_AND_SANITIZATION_TRUE_REWARD; CL1/I1–I2-local/T1; separate ASR POLICY_VALUE hypothesis; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: GEPA prompts expose exploit strategies more consistently than RL CoT in studied settings; editing unwanted instructions lowers hacking and improves true reward. Word Chain specific vs generic sanitization hacking .247 vs .434, post-GEPA .470; known exploit descriptions and model-based monitor, resource/optimization locus differ. Blind unknown-exploit removal, sham deletion and equal budget independent outcome; SHARPENS; Must Read.

### SIS-CAND-20261201-03｜Harness Tax for GUI Agents
- **StudyVersionRecord:** https://arxiv.org/abs/2611.36377v1; Zhao et al.; 2026-11-26; HTML §5.3. Preprint source; no independently verified formal archive.
- **SIS:** SCF MECHANISM_INTERACTION_EFFECT candidate; BGT; CSCI hypothesis only; MI/IA/TD/MEAS/ID/BT; ACTION_INTERFACE_BY_MODEL_CONDITIONAL_SCORE; CL1/I2-local candidate/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** LIMIT/SUPPORT: 126 configurations, eight models; §5.3 18 matched settings switching to primitive interface raises Kimi K3 score 38.52 points and lowers Qwen3.8 Flash Next 34.48. Protocol and history effects also conditional. Model ID not independent capability construct; 55-task exploratory subset, API constraints and token resources. Independently measure component capability and repeat balanced interface × model regime; SHARPENS; Must Read.

### SIS-CAND-20261201-04｜Quantifying Human-AI Synergy
- **StudyVersionRecord:** https://arxiv.org/abs/2611.36154v1; Riedl & Weidmann; 2026-11-26; abstract, HTML section index. Preprint source; no independently verified formal archive.
- **SIS:** SCF MECHANISM_INTERACTION_EFFECT candidate; BGT; CSCI hypothesis pending independent construct/interaction audit; IA/MI/MEAS/ID/BT; SOLO_VS_COLLABORATIVE_LATENT_ABILITY_AND_INTERACTIVE_SYNERGY; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: latent ability estimates with item difficulty; interactive dataset 667 people/396 questions/11008 answers; static advice negative-control dataset 1621 people/65840 answers shows gains where AI correct and losses where wrong. Distinct populations/tasks, latent model dependence, ToM proxy not causal mediator. Randomize interaction vs advice on same people/tasks and independently measure component capabilities; SHARPENS; Must Read.

### SIS-CAND-20261201-05｜Simplicity is Enough: ReAct Agents for Prompt Optimization
- **StudyVersionRecord:** https://arxiv.org/abs/2611.36061v1; Dumitrescu et al.; 2026-11-26; abstract; author reports NeurIPS acceptance, formal archive not independently verified. Preprint source; no independently verified formal archive.
- **SIS:** ASR POLICY_VALUE candidate; BGT; DR/MI/EG/MEAS/ID/BT; SIMPLE_REFLECTIVE_OPTIMIZER_VS_SPECIALIZED_SEARCH_NET_VALUE; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: ReAPO error analysis/evaluation/reflection loop reports comparable or better performance with 2–7x fewer evaluation rollouts, repeated-run CIs. Calls not equivalent to complete optimization cost; optimizer model, candidate selection, search budget. Compare fixed budget and equal information vs specialized optimizer, fresh test runs; CHALLENGES complexity preference, not SIS; Must Read.

### SIS-CAND-20261201-06｜Fine-MFA: Towards Fine-grained Failure Attribution for Multimodal Agents
- **StudyVersionRecord:** https://arxiv.org/abs/2611.35768v1; Zhao et al.; 2026-11-26; abstract. Preprint source; no independently verified formal archive.
- **SIS:** DESCRIPTIVE_ONLY instrument, SDR PROPAGATION_EFFECT and RECOVERY_EFFECT candidates (separate claims); BGT; TD/MI/EG/MEAS/ID/BT; MULTIMODAL_EVIDENCE_GROUNDED_DIAGNOSIS_AND_RECOVERY; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: annotated GUI and embodied failure trajectories; evidence-grounded explanations can coexist with propagation errors; visual evidence helps cross-modal diagnosis and reported recovery. Annotation not causal ground truth, additional information and recovery strategy confounds. Inject known causal faults, matched evidence, targeted vs sham repair; SHARPENS; Must Read.

### SIS-CAND-20261201-07｜Recombination without composition leads to systematic limits of meta-learned neural networks for compositionality
- **StudyVersionRecord:** https://arxiv.org/abs/2611.37618v1; Willkomm et al.; 2026-11-27; abstract and HTML section index. Preprint source; no independently verified formal archive.
- **SIS:** DESCRIPTIVE_ONLY measurement; SCF CAPABILITY_FRONTIER_SHIFT candidate; BGT; MI/MEAS/ID/BT; ATTESTED_RULE_RECOMBINATION_VS_NOVEL_RULE_COMPOSITION; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** LIMIT/NULL: MLC Transformer/LSTM high scores on previously attested structures, individual rules solved but composition fails even within training range; length/width and rule-form boundaries. Formal grammar distribution and specific meta-learning settings constrain external validity; matched exposure, rule depth and independent semantic gold; SHARPENS; Must Read.

### SIS-CAND-20261201-08｜MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses
- **StudyVersionRecord:** https://arxiv.org/abs/2611.37957v1; Yang et al.; 2026-11-27; abstract; project multiverse-benchmark.com. Preprint source; no independently verified formal archive.
- **SIS:** DESCRIPTIVE_ONLY measurement; SCF ORGANIZATION_EFFECT and ASR VALUE_OF_INFORMATION candidates; BGT; IA/DR/TD/EG/MEAS/ID/BT; CROSS_SERVICE_CONSTRAINT_AND_CLARIFICATION_SUCCESS; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 35 simulated services/809 tools; 12 models, five harnesses; best pair 70%, open-weight 52.4%; 29.5% multi-turn attempts miss necessary user clarification. Average end-user harness nearly bare despite heterogeneous effects. User simulator, infrastructure and verifier faults; independent fault labels and matched information/clarification costs; SHARPENS; Must Read.

### SIS-CAND-20261201-09｜Trident: A Tri-LLM Architecture for Securing Dynamic Agentic AI Systems
- **StudyVersionRecord:** https://arxiv.org/abs/2611.35150v1; Dasu et al.; 2026-11-25; abstract; distinct from Agent-Trident diagnostic benchmark. Preprint source; no independently verified formal archive.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; BGT; IA/MI/DR/EG/MEAS/ID/BT; BOUNDED_UNTRUSTED_INFLUENCE_BY_TASK_UTILITY; CL1/I1/T1 empirical, CL0/I0/T0 conditional formal claim; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: separation of permissions and information; deterministic reference monitor, finite influence/feedback budgets, Lean-checked guarantees under stated threat model; ReplanInject task completion 54–74% under attack. Formal policy compliance not complete real-world safety; policy completeness, threat model, utility and authority assumptions. Independent policy gold and fixed adversarial evaluation; SHARPENS; Worth Skimming.

### SIS-CAND-20261201-10｜CytoCoScientist: Within-Task Recursive Self-Improvement for Autonomous Biological Research
- **StudyVersionRecord:** https://arxiv.org/abs/2611.37495v1; Huo et al.; 2026-11-27; abstract. Preprint source; no independently verified formal archive.
- **SIS:** ASR POLICY_VALUE candidate for within-task branch/critique/completion selection; separate SDR LONG_HORIZON_EFFECT candidate; BGT; DR/TD/MI/EG/MEAS/ID/BT; WITHIN_TASK_EVIDENCE_GATED_SCIENTIFIC_REVISION; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: fixed weights, persistent provenance state, isolated execution and outer review; OpenProblems three-tissue MSE -4.7% vs MAGIC, TCGA-LUAD fixed split C-index +0.0508 vs matched DeepProg; retracted unsupported chromatin-contact claim. Computational examples not wet-lab validation, bundled controls, selection and leakage risks; equal budget blind gold, branch/critique/gate ablation, independent cohort; SHARPENS; Must Read.

P0 039/043/079 source verification and nine provisional claim splits: [audit](evidence-map/audits/SIS_P0_Reaudit_2026-12-01.md). Historic IDs retained; no final promotion. Sports Agent arXiv:2611.33700 discovered via AgentsPulse 2026-11-30; deferred for full-text review, not intake. AgentRx already registered; no duplicate. No spec edit.

## P0
039,043,079 nine first-coder provisional claims, abstract level only, no promotions. [Audit](../evidence-map/audits/SIS_P0_Reaudit_2026-12-01.md).
## Synthesis / experiments
- Trajectory-specific causality: counterfactual substitution under sparse same-sign vs dense mixed-sign faults; compare attribution to actual repair; kill if selected sites fail to recover independent outcome.
- Representation and governance: optimize same task with proxy vs independent true reward; typed/text vs parameters, specific vs unknown exploit and sham editing; measure detectability, true reward, retained ability; kill if gains merely remove legitimate performance.
- Component-interface conditionality: balance interfaces, independently measure capabilities, hold information/cost and tasks fixed; test interaction rather than ModelID. Compare human interactive vs static advice matched within task/person.
- Scientific validity and selection: freeze evolution/admission/test, equal total resources, randomized lineage, paired independent re-runs; separate computational outcome from scientific warrant and physical validation. 
- Influence/clarification: measure legitimate adaptation and unauthorized influence with independent specification gold; distinguish missing observation and actual state.
Formal Impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta=0; no SPEC_REVISION_CANDIDATE. Conditional mechanism effects, trajectory counterfactuals, latent capability moderation, policy value and measurement contracts already express these questions. No RA1/RA6/FR5 evidence; no spec edit.
