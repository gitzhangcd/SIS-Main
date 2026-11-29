# SIS Daily Literature Update｜2026-11-29
Base b08bc473ed1899883a343874809051dd4213f1c5. Master, full registry, queue, evidence map/schema and prior note fetched; normative §§36–38,66–70,82,91–94,165–170,FR1–6 checked. arXiv cs.AI recent still shows Nov 26 (248 items), not a verified Nov 27–29 release. Targeted arXiv, Anthology, OpenReview, conference/institution/journal and community queries, not exhaustive. Nine delayed-discovery candidates (five peer-reviewed, four preprints); no padding. Exact title and known identifiers checked across full registry; AgentRx already present, excluded. Two confirmed preprint/conference lineages; other three conference papers preprint lineage unresolved. MemFail v2 revision date verified, materiality not established. PROVE and MemFail HTML sections and AMD preprint appendix inspected; remaining new papers abstract only. Community code critique of AMD discovery-only, original appendix reports independent-task controls; no independent replication. Future-dated NeurIPS institutional records not treated as already published.


---

## 2026-11-29 Daily candidate intake (delayed discovery)

### SIS-CAND-20261129-01｜PROVE: Mitigating Long-Horizon LLM Collusion with Reinforcement Learning from Verified Evidence
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34215v1; Luo et al.; v1 2026-11-25; delayed discovery; HTML §§2–5, Tables 1,4.
- **SIS:** SDR LONG_HORIZON_EFFECT (drift); separate SCF CAUSAL_MECHANISM_EFFECT candidate (training package); BGT; TD/MI/EG/MEAS/ID/BT; operational VERIFIED_PROTOCOL_REWARD_BY_REPEATED_PEER_ACCEPTANCE; CL1/I2-local/T2 performance-only; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: 10 held-out sequences, ten episodes, training six episodes. Unsupported mutual acceptance 65%→1%, paired difference -64 pp [-69,-58]; task success 87→86.5%, difference -0.5 pp [-5.2,4]. Separate task-phase credit ablation at four updates. No equivalence claim. One training run, narrow verification game; reward, credit and communication regime; matched reward-only vs credit-only vs joint, fresh tasks, mixed peers, external audit. SHARPENS; Must Read.

### SIS-CAND-20261129-02｜MeterRouter: Budget-Aware Dynamic Routing for Multi-Agent Systems
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34327v1; Xu et al.; v1 2026-11-25; abstract; delayed discovery.
- **SIS:** ASR POLICY_VALUE; BGT; DR/IA/MEAS/ID/BT; QUERY_BUDGET_CONDITIONAL_GRAPH_ROUTING_NET_VALUE; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation: selects roles, models, links and stopping under per-query monetary budget; five benchmarks and three-tier model pool; reported comparable accuracy at 82% lower cost than strongest MAS router. Price, topology, training/search overhead, task mix; equal full lifecycle budget and fixed-graph/router baselines, held-out budget regimes. CSCI hypothesis only. SHARPENS; Worth Skimming.

### SIS-CAND-20261129-03｜EgoUseBench: Benchmarking Computer-Use Agents under Evolving First-Person Contexts
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34466v1; Chen et al.; v1 2026-11-25; abstract; delayed discovery.
- **SIS:** DESCRIPTIVE_ONLY measurement; BGT; TD/MEAS/EG/ID/BT; EVOLVING_USER_CONTEXT_VS_STATIC_TASK_SUCCESS; SDR TRAJECTORY_EFFECT and ASR VALUE_OF_INFORMATION hypotheses; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 693 tasks, >74 hours recordings, explicit instruction vs offline vs online observations; online mean success reported 26.3% lower (abstract unit retained). Requirement, observation, website state tracked separately; task comparability, viewpoint, change timing, ambiguity; paired same task with controlled changes and clarification cost. SHARPENS; Must Read.

### SIS-CAND-20261129-04｜ZeroHero: Training Small Language Agents from Scratch
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34635v1; Sorokin et al.; v1 2026-11-25; abstract; delayed discovery.
- **SIS:** SCF CAPABILITY_FRONTIER_SHIFT; BGT; MI/MEAS/ID/BT; SPECIALIZED_SMALL_POLICY_EXPERT_TRAJECTORY_AND_PPO_VALUE; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: <50M parameters; expert trajectories then PPO with reasoning alignment; three environments; approaches expert in WebShop and surpasses demonstrations in Crafter training rollouts and held-out Alfworld-Dialogue. Training rollout not independent test. Teacher cost, specialization, task overlap; equal teacher data and PPO ablation, novel environment. FILLS/SHARPENS; Worth Skimming.

### SIS-CAND-20261129-05｜MemFail: Stress-Testing Failure Modes of LLM Memory Systems
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.779/; Garg et al.; Findings EMNLP October 2026; arXiv:2605.26667 v1 2026-05-26, v2 2026-11-23; same study; v2 HTML §§4–5, Table 2; no claim of material revision without diff.
- **SIS:** DESCRIPTIVE_ONLY measurement; BGT; TD/EG/MEAS/ID/BT; OPERATION_CONDITIONAL_MEMORY_FAILURE_LOCALIZATION; SDR PROPAGATION_EFFECT candidate; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: five datasets, four tasks, four systems. Stage-wise judge checks storage, detail retention, retrieval and reasoning; authors explicitly cannot distinguish malformed-then-unwritten fact from storage failure without instrumentation. Synthetic task coverage, judge, observable store, top-k; instrument writes and use injected stage faults and blinded gold. SHARPENS; Must Read.

### SIS-CAND-20261129-06｜Agent Memory Distillation: Empowering Small LLM Agents with Hierarchical Teacher Memory
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.2407/; Kim et al.; Findings EMNLP October 2026; arXiv:2608.07169v1 2026-08-07; same study; preprint Appendix B.3 Tables 5–6; conference abstract.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/EG/MEAS/ID/BT; TEACHER_MEMORY_DISJOINT_TASK_STUDENT_SUCCESS; CL1/I1/T2 performance-only; CSCI hypothesis; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: three memory levels; main experiments same benchmark, appendix B.3 7:3 disjoint split Qwen3-4B AppWorld 16.07→41.07%, BFCL 16.13→30.65%, ToolSandbox 16.67→22.92%. Disjoint tasks not necessarily disjoint task families; teacher cost, memory size, model compatibility. Clustered task-family split and matched examples/token budget. Community code concern discovery-only; not proof of universal leakage or replication. SHARPENS; Must Read.

### SIS-CAND-20261129-07｜From Monolithic Prompts to Scaffolded Execution for Memory Agents with Small Language Models
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.968/; Yang et al.; Findings EMNLP October 2026; abstract; preprint lineage not independently found.
- **SIS:** SCF ORGANIZATION_EFFECT; BGT; MI/TD/IA/MEAS/ID/BT; SEMANTICS_PRESERVING_TASK_DECOMPOSITION_BY_EXECUTOR; CL1/I1/T1; CSCI hypothesis; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation: CAST splits specifications and synthesizes intermediate scaffolding, then adapts from trajectories; two frameworks, LoCoMo and MemoryAgentBench, reported better quality-latency frontier. Semantics preservation not independently verified; extra intermediates, compute and feedback; factorial scaffolding vs matched text, equal full cost and semantic checks. SHARPENS; Must Read.

### SIS-CAND-20261129-08｜TimlMemBench: A Diagnostic Benchmark for Governed Use of Long-Term Memory in Dialogue Agents
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.507/; Zhou et al.; Findings EMNLP October 2026; abstract; preprint lineage not independently found.
- **SIS:** DESCRIPTIVE_ONLY measurement; BGT; TD/EG/MEAS/ID/BT; CANONICAL_MEMORY_POOL_VS_RAW_SESSION_GOVERNANCE; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 208 reviewed Chinese/English samples, 1566 sessions, 1715 questions, 1821 governance/activation cases; high QA over canonical pool but less stable raw-native lifecycle, scope, provenance and restraint. Input format, language, source annotation and system exposure; matched raw vs canonical with independent eligibility gold, true revocation and conflicting scope. SHARPENS; Must Read.

### SIS-CAND-20261129-09｜Agent4Weakness: An Agentic Framework for In-Depth Model Weakness Discovery
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.1511/; Zhang et al.; Findings EMNLP October 2026; abstract; preprint lineage not independently found.
- **SIS:** DESCRIPTIVE_ONLY diagnosis measurement; separate ASR POLICY_VALUE candidate; BGT; TD/DR/EG/MEAS/ID/BT; DIAGNOSTIC_REPORT_GUIDED_PROMPT_HELDOUT_GAIN; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/SUPPORT: 104 models, 27 benchmarks; reported improved diagnostic reports and average 3.7-point gain with prompt guidance. Diagnosis quality not proof of causal root; report evaluator, selection overlap, prompt cost and task difficulty; freeze diagnosis, independent tasks, shuffled guidance and matched prompt length. SHARPENS; Worth Skimming.

Source reconciliation (existing studies): 040 https://aclanthology.org/2026.findings-acl.821/ ; 041 https://aclanthology.org/2026.findings-acl.648/ ; 084 https://arxiv.org/abs/2609.18128v2 ; [first-coder audit](evidence-map/audits/SIS_P0_Reaudit_2026-11-29.md). AgentRx already SIS-CAND-20261030-04, excluded. No final promotions.

## Synthesis / impact
MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0; no SPEC_REVISION_CANDIDATE. PROVE distinguishes factual correctness from evidence-authorized verdict, reward feedback from validation authority, and trajectory containment from outcome. MemFail and TimlMemBench expose stage observability and eligibility boundaries. AMD and CAST suggest conditional external representation value, not measured CSCI yet. MeterRouter needs lifecycle-cost matching; EgoUseBench tests decision-time change. Current §§9,20,33,36–38,53–54,65–70,82,91–94 cover the estimands; no RA1/RA6/FR5 gap identified.
P0 proposals: (1) evidence availability × outcome correctness × reward semantics × feedback memory, independent protocol gold; (2) raw store instrumentation × injected summary/storage/retrieval failure × blinded diagnosis; (3) teacher memory × disjoint task family × budget and executor capability measured separately; (4) evolving requirement vs new observation × clarification × action validity; (5) formal gate × incomplete contract × live recovery. Kill: reward score improves but unauthorized verdicts grow; localization cannot distinguish stage; apparent transfer disappears on family holdout; changes trigger invalid actions; replay block does not yield live safety.
P0 first-coder 3 studies / 9 claims; 0 promotions; source reconciliation and queue update; see literature/evidence-map/audits/SIS_P0_Reaudit_2026-11-29.md. No changes to Master.
