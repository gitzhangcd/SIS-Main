# SIS Daily Literature Update｜2026-11-30
Base 27e4b946385a4e42b27e7089093071e9a66ff8c7. Master, complete registry, queue, evidence-map, ClaimRecord schema and prior daily note fetched. Normative §§9,23,26,30,36–38,54–59,66–72,82,91–94,165–170,FR1–6 checked. arXiv cs.AI recent remains Nov 26 (248 entries); no verified new release after prior run. Targeted arXiv, ACL, ICML/PMLR, NeurIPS/OpenReview, journal, project/community searches; not exhaustive. Ten delayed-discovery studies: seven peer-reviewed and three preprints; no new posting claimed. Identifier/title dedup; four verified preprint-to-formal lineages (SEPO, PRIG, ARC, AutoDNA); other lineages unresolved. Procedure full HTML selected sections, AutoDNA publisher abstract and extended data captions (full text paywalled), other candidates mainly abstract. Community AutoDNA discussion https://theimpactofai.net/story/can-ai-agents-run-a-dna-lab-autodna-2026/ discovery-only; no independent reproduction. 


---

## 2026-11-30 Daily candidate intake (delayed discovery)

### SIS-CAND-20261130-01｜SEPO: Evidence-Grounded Prompt Optimization via Structural Editing
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.1895/; Ma et al.; Findings EMNLP October 2026; arXiv:2608.28067 (2026-08-28), same study; abstract.
- **SIS:** ASR POLICY_VALUE; BGT; DR/MI/EG/MEAS/ID/BT; TYPED_EDIT_EFFECT_LINEAGE_OPTIMIZATION_VALUE; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation: 14 held-out tasks, macro accuracy 61.9/73.3%, +3.1/+2.2 pp vs GEPA, 2.9M vs 4.1M optimization tokens, prompts >5x shorter. Typed units and edit-to-fixed/broken-example records; structure, search and feedback co-vary. Equal budget factorial typed edits vs full rewrites, true vs shuffled lineage; fresh reruns. SHARPENS; Must Read.

### SIS-CAND-20261130-02｜Systematic Failures in Collective Reasoning under Distributed Information in Multi-Agent LLMs
- **StudyVersionRecord:** https://proceedings.mlr.press/v306/li26ej.html; Li, Naito, Shirado; ICML 2026, PMLR 306; abstract; preprint lineage unresolved.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; BGT; IA/MI/MEAS/ID/BT; DISTRIBUTED_VS_COMPLETE_INFORMATION_GROUP_ACCURACY; CL1/I1/T1; CSCI hypothesis; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** LIMIT/SUPPORT: 65 tasks, 15 models; distributed group 30.1% vs single full information 80.7%; structured communication helps across families. Information availability and organization differ; not pure group-size effect. Match total evidence, capacity, communication and latent missing facts; independent component capability measure. SHARPENS; Must Read.

### SIS-CAND-20261130-03｜On Group Relative Policy Optimization Collapse in Agent Search: The Lazy Likelihood-Displacement
- **StudyVersionRecord:** https://proceedings.mlr.press/v306/deng26k.html; Deng et al.; ICML 2026 PMLR 306; abstract; preprint lineage unresolved.
- **SIS:** SDR TRAJECTORY_EFFECT candidate (collapse); separate ASR POLICY_VALUE candidate (conditional regularization); BGT; TD/MI/DR/MEAS/ID/BT; LIKELIHOOD_DECAY_GRADIENT_COLLAPSE; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: early stagnation, steady decay, accelerated collapse; likelihood preservation triggered on decreases; reported relative +45.2/+37.1% vs vanilla GRPO for Qwen2.5 3B/7B across seven benchmarks. Mediation not identified by abstract; learning rate/reward/gradient clipping confounds. Perturb likelihood and gradient separately, compare matched always-on regularizer. SHARPENS; Must Read.

### SIS-CAND-20261130-04｜An AI-native experimental laboratory for autonomous biomolecular operations
- **StudyVersionRecord:** https://doi.org/10.1038/s41586-026-11228-6; Wu et al.; Nature 2026-11-04, vol 659 pp1103-1111, PMID 42983087; arXiv:2507.02379 2025-07-03 (earlier title engineering), same study; publisher abstract and extended data captions.
- **SIS:** SCF CAPABILITY_FRONTIER_SHIFT; separate ASR scheduling hypothesis; BGT; MI/IA/TD/DR/MEAS/EG/ID/BT; PHYSICAL_LAB_VALIDATED_OUTPUT_AND_RESOURCE_FRONTIER; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation: >20 instrument types and >11,000 steps; four applications, matched expert synthesis yields, concurrent protocols 3.2x faster, exact digital recovery and KRAS G13D validation. Extended Data Fig 7 representative of two independent runs; not patient safety validation or isolated AI effect. Physical constraints, maintenance, task mix and cost; matched manual/static automation, independent lab and blinded outcome gold. SHARPENS; Must Read.

### SIS-CAND-20261130-05｜Localizing Prompt Ambiguity in Large Language Models with Probe-Targeted Attribution
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.2103/; Ramesh et al.; Findings EMNLP October 2026; arXiv:2606.05486 2026-06-03, same study; abstract.
- **SIS:** DESCRIPTIVE_ONLY instrument; BGT; MI/MEAS/ID/BT; LATENT_AMBIGUITY_SPAN_LOCALIZATION; SCF MEDIATED_MECHANISM_EFFECT hypothesis only; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: linear probe and gradient attribution to token positions, synthetic span rewrites plus human gold; AUROC .840 synthetic/.891 gold; out-of-domain signal reported. Probe can exploit rewrite artifacts; localization not causal repair. Blind natural ambiguity, span-only intervention and matched sham. SHARPENS; Must Read.

### SIS-CAND-20261130-06｜Agent-Trident: A Three-Level Progressive Diagnostic Benchmark for Tool-Use Hallucination in LLM Agents
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.1862/; Li et al.; Findings EMNLP October 2026; abstract; preprint lineage unresolved.
- **SIS:** DESCRIPTIVE_ONLY; BGT; TD/MEAS/ID/EG/BT; JUDGMENT_PLANNING_EXECUTION_BOTTLENECK_CCM; SDR PROPAGATION_EFFECT hypothesis only; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 1120 samples, 20 subdomains, 7 structures, 29 models; best CCM 42.79%, not ordinary task success. Stage metric, evaluator and task dependence; inject fault per stage, independent outcome, compare repair and aggregation. SHARPENS; Worth Skimming.

### SIS-CAND-20261130-07｜ARC: Active and Reflection-driven Context Management for Long-Horizon Information Seeking Agents
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-acl.930/; Yao et al.; Findings ACL July 2026; arXiv:2601.12030 2026-01-17, same study; abstract.
- **SIS:** ASR POLICY_VALUE; BGT; DR/TD/EG/MEAS/ID/BT; REFLECTION_CONDITIONAL_CONTEXT_REVISION; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation: active context monitoring and revision vs passive compression, up to 11 percentage-point accuracy improvement on BrowseComp-ZH with Qwen2.5-32B. Additional inference/information and trigger accuracy confound. Compare equal-capacity fixed schedule, randomized trigger and adaptive revision with independent gold. SHARPENS; Worth Skimming.

### SIS-CAND-20261130-08｜Procedure Inference as Memory: Learning Recruiter Decision Procedures from OKF-Structured Episodes in Multi-Session Hiring Assistants
- **StudyVersionRecord:** https://arxiv.org/html/2611.34576v1; Bodigutla et al.; 2026-11-25; delayed discovery; Results/Discussion, Tables 2–3 and App F/G.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate; separate ASR SELECTIVE_ACTION_UTILITY hypothesis; BGT; MI/TD/DR/EG/MEAS/ID/BT; LINEAGE_RETRIEVAL_PROCEDURE_VS_EVIDENCE_SELECTION; CL1/I1/T2 performance-only; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/NULL: simulated hiring, day15 20 arm-specific cases; RL procedure 6/10 correct abstain and 6/10 exact field vs OKF 3/10 and 6/10; Jev 9/10 and 0/10; 119 missing reference-record occurrences present in frozen indexes. PersonaMem-v2 custom 255-question subset 50.2 vs 49.4 OKF not significant, 48.6 full history. Reference labels blinded LLM consensus not human truth; different case trajectories, simulated preferences, cost. Paired fixed cases, known latent process vs decision-time evidence, independent human audit. SHARPENS; Must Read.

### SIS-CAND-20261130-09｜EXPOSURE: Explaining Sources of Uncertainty in Reinforcement Learning
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34248v1; Farhadyar et al.; 2026-11-25; delayed discovery; abstract; submitted ESANN 2027 not accepted.
- **SIS:** DESCRIPTIVE_ONLY instrument; BGT; MEAS/ID/MI/BT; OBSERVATION_VS_ENVIRONMENT_RETURN_VARIANCE_ATTRIBUTION; ASR VALUE_OF_INFORMATION hypothesis; CL1/I1/T0; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** INSTRUMENT: mask-aware belief network, Shapley explanation of return uncertainty from missing features vs intrinsic environment randomness and belief entropy; exact Shapley gold in tic-tac-toe and Minesweeper. Attribution depends on belief/model and feature distribution; not causal value of probes. Exact posterior with independently manipulated observability and stochasticity; test actual decision utility. SHARPENS; Worth Skimming.

### SIS-CAND-20261130-10｜A Learning-Rate-Gated Failure of GRPO in a Small Language and Vision-Language Model Web Agent: A Controlled Null and Its Mechanism
- **StudyVersionRecord:** https://arxiv.org/abs/2607.12640; Gan et al.; 2026-07-14; delayed discovery; abstract.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/MEAS/ID/BT/IA; GRPO_HEADROOM_LEARNING_RATE_CONDITIONAL_GAIN; CL1/I2-local candidate/T1; CSCI hypothesis; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** NULL/LIMIT/SUPPORT: 18-run control grid, 25 eval seeds, six training seeds, 4B–8B, no credible gain on already-mastered tasks; text track higher LR harm; reachable-by-sampling tasks +22 points; layer grafting and scale-specific effective rank association. Different settings and headroom not independently randomized; mechanism mediation not established, abstract only. Match task difficulty and sampled-vs-greedy headroom, manipulate LR and layer intervention. SHARPENS; Must Read.

Source reconciliation: existing SIS-LIT-027 EDGE formal https://aclanthology.org/2026.findings-emnlp.387/ and SIS-LIT-054 TRAJDEBUG formal https://aclanthology.org/2026.findings-emnlp.437/; retain prior audit status, no duplicate intake. BID-SPO already SIS-CAND-20261026-02; AgentRx already registered. P0 022/057/074: [audit](evidence-map/audits/SIS_P0_Reaudit_2026-11-30.md). No final promotions.

## P0
022,057,074 nine first-coder provisional claims; see [audit](../evidence-map/audits/SIS_P0_Reaudit_2026-11-30.md). Source 022/057 abstract only, 074 PDF §4.4. No promotions. 
## Synthesis / experiments
1. Edit lineage vs causal edit effect: SEPO/HRPO; typed/full edit × authentic/shuffled lineage × independent rerun, equal resource capacity; kill if effect vanishes when evaluation independent.
2. Distributed evidence vs individual competence: HiddenBench/EXPOSURE/Procedure; fixed task information, allocate hidden observations, exact belief/independent gold, test active probing and abstention vs random; kill if benefit explained by more initial evidence.
3. Training dynamics and headroom: LLD/GRPO null; learning rate × headroom × regularizer × seeds; measure trajectories and critical capability retention, isolate mediator; kill if gains vanish or harm remains under matched baseline.
4. Physical and tool outcome validity: AutoDNA/TRIDENT/PRIG; stage faults, independent artifact or physical gold; localization vs actual downstream repair; kill if internal verification passes while independent outcome fails.
Impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH, ScientificCoreDelta=0; no SPEC_REVISION_CANDIDATE. Existing §§9,27,31,36–38,54,57–62,66–70 and canonical estimands express all candidates; no RA1/RA6/FR5 trigger. No spec edit.
