# SIS Daily Literature Update｜2026-12-04
Base 192bf48a0c0b67b100113ed59f30de7fbe1e5de8. Master, complete registry and queue, P0 map/schema, Dec 3 update and audit retrieved. Dec 3 arXiv cs.AI new listing 408 total, 87 primary; recent 243 new/cross-listed. Focused search arXiv, proceedings/ACL/OpenReview, journal, author and technical sources; not exhaustive. Nine paper candidates (one peer-reviewed, eight preprints), all checked by exact title/ID against complete registry; one official technical report discovery only. Selected full-text excerpts for Handoffs, Write-time verification, RankCert and Nature article; others abstract only. Nature exact earlier preprint lineage unresolved, related workshop noted; no duplicate ID assigned. No independent reproduction.


---

## 2026-12-04 Daily candidate intake (Dec 3 announcement and delayed discovery)

### SIS-CAND-20261204-01｜Interpretable attribution of decision-relevant uncertainty in AI
- **StudyVersionRecord:** https://doi.org/10.1038/s42256-026-01340-7 ; Nartallo-Kaluarachchi et al.; Nature Machine Intelligence, version of record Dec 2; Results, Formal guarantees, Discussion; related earlier GFlowNet workshop/preprint 2510.21523 (not established as identical version); journal notes preprint, exact linkage pending.
- **SIS:** DESCRIPTIVE_ONLY measurement; ASR VALUE_OF_INFORMATION hypothesis; BGT; MI/DR/MEAS/ID/BT; UNCERTAINTY_MODE_BY_DECISION_VALUE_STABILITY; CL1/I1/T1, conditional mathematical results CL0/I0/T0. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: polynomial chaos surrogate fitted to objective/policy ensembles; three real-data studies. Uniform reward shift leaves softmax unchanged (T6); high variance can have zero decision relevance. Closed-loop acquisition unvalidated; low-dimensional basis, policy path, dependence, fit and training noise. Compare actual decision-value gain of variance-ranked vs value-ranked probes under equal cost and independent utility. SHARPENS; Must Read.

### SIS-CAND-20261204-02｜What Survives Preregistered Testing in Multi-Agent Handoffs?
- **StudyVersionRecord:** https://arxiv.org/abs/2612.04274v1 ; Chen et al.; Dec 2; abstract, §13.2 and equivalence protocol.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; BGT; CSCI hypothesis only; MI/IA/MEAS/ID/BT; HANDOFF_VISIBILITY_FORM_REREAD_BY_CONSTRAINT_VALIDITY; CL1/I2-local/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** NULL/LIMIT/INSTRUMENT: >8000 workflows, nine models, seven preregistered layers reported; reread Qwen3-8B original +5.6 pp Holm p=.028, fresh +2.4 p=.44; I² 86/87% for visibility/form; v9 Holm TOST ±10 pp equivalence on three interface contrasts for four of five new models. Ceiling and truncation; empty summaries and non-delegation artifacts. Independently verify preregistration hashes, manipulation, harder roots and cost. SHARPENS/CHALLENGES universal interface benefit; Must Read.

### SIS-CAND-20261204-03｜Additive write-time verification corrects early-committed visual errors
- **StudyVersionRecord:** https://arxiv.org/abs/2612.04227v1 ; He and Liò; Dec 2; §2.1, Methods, extended timing results.
- **SIS:** SDR PROPAGATION_EFFECT candidate; separate ASR POLICY_VALUE for online verification; BGT; TD/MI/DR/MEAS/ID/EG/BT; EARLY_VS_LATE_WRONG_CLAMP_SPILLOVER; CL1/I2-local/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: 2x2 timing × correctness, 106 clusters, 320 variants, four seeds, Dream-VL DiD .2003 [.1484,.2540], LLaDA .1248 [.1045,.1458]; nine VLMs up to 20.7 pp count score gain. Repeated answer slots, decoding type, monitor and external verifier costs, dependence across seeds. Test equally costly posthoc repair vs early intervention with independent gold. SHARPENS; Must Read.

### SIS-CAND-20261204-04｜RankCert: Certifying Close Comparisons in AI Leaderboards with FDR-Controlled Deployment Decisions
- **StudyVersionRecord:** https://arxiv.org/abs/2612.04061v1 ; Yao et al.; Dec 2; theorem 2, Tables 5,7.
- **SIS:** ASR SELECTIVE_ACTION_UTILITY candidate; descriptive measurement separate; BGT; DR/MEAS/ID/EG/BT; CLEAN_PERFORMANCE_ADMISSION_FDR_POWER; CL1/I1/T1; theorem CL0/I0/T0. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: weak-oracle and contamination bounds, simultaneous intervals and e-BH gate; semi-sim Table7 naive FDR .39/.77 vs RankCert 0; cross-judge Table5 .249/.154 vs 0, higher FNR. Validity conditional on valid e-values and audit bounds, held-out judge proxy, not human truth; test misspecified bounds and prospective gold, count abstentions. SHARPENS; Must Read.

### SIS-CAND-20261204-05｜CrossIRT: From Fragmented Agent Leaderboards to Transferable Process Signals
- **StudyVersionRecord:** https://arxiv.org/abs/2612.04148v1 ; Chen et al.; Dec 2; abstract; author reports AAAI-27 acceptance, proceedings unverified.
- **SIS:** DESCRIPTIVE_ONLY; BGT; MEAS/TD/ID/BT; CROSS_BENCHMARK_PROCESS_SIGNAL_PREDICTIVE_VALIDITY; CL1/I1/T1 (predictive signal generalization, no frozen mechanism transfer). Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 48 models, 13 families, seven benchmarks, reconstruct trajectory-level metrics without new rollouts. Native signals weak across benchmarks, refined signals better. IRT model fit, linking respondents, missingness, leakage between tasks/model families. Leave-family/benchmark-out validation; independently measure component capabilities. SHARPENS; Must Read.

### SIS-CAND-20261204-06｜Shell or Screen? Benchmarking Personal Assistant Agents on a Computer in Use
- **StudyVersionRecord:** https://arxiv.org/abs/2612.04217v1 ; Zhao et al.; Dec 2; abstract.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate for supplied context; ASR VALUE_OF_INFORMATION hypothesis; BGT; MI/DR/MEAS/ID/EG/BT; SITUATION_FACTS_AND_INTENT_BY_TASK_SUCCESS; CL1/I1/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: 207 tasks, 15 models, best 59.9%; seven-model followup 37.5→67.9 with reminder+facts, 82.2 with intent; interface rules little gain. Reminder and facts bundled; oracle information not attainable at no cost. Randomized fact/intent/reminder factorial with active acquisition cost. SHARPENS; Must Read.

### SIS-CAND-20261204-07｜ReproBoundary: How Reliably Can Coding Agents Reproduce AI Research Papers?
- **StudyVersionRecord:** https://arxiv.org/abs/2612.03381v1 ; Sun et al.; Dec 2; abstract.
- **SIS:** DESCRIPTIVE_ONLY; BGT; TD/MEAS/EG/ID/BT; VERIFIED_EXECUTION_AND_RECOMPUTED_REPRODUCTION_METRICS; CL1/I1/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 47 tasks from seven conferences, 423 runs, nine configurations, five models, 23.9% execution success, 16.9% assessable runs safety violations. Trace verification + frozen recomputation; task sampling, missing safety assessments and reproducibility tolerance; independent reproduction and stratified failure injection. SHARPENS; Must Read.

### SIS-CAND-20261204-08｜PhoneBench: Phone Agents Ace Existing Benchmarks but Fail Everyday Tasks
- **StudyVersionRecord:** https://arxiv.org/abs/2611.41383v1 ; Aijaz et al.; Nov 30, delayed discovery; abstract.
- **SIS:** DESCRIPTIVE_ONLY measurement; SCF CAPABILITY_FRONTIER_SHIFT candidate for training package; BGT; MEAS/ID/EG/TD/BT; NEAR_MISS_CHECKER_VALIDITY_AND_CROSS_APP_VALUE_TRANSFER; CL1/I1/T1; training target benchmark gains not causal transport. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 178 hard tasks, best 10.5% over three trials; 32% MobileWorld GUI tasks and 14% audited AndroidWorld tasks accept wrong end states; training improves multiple benchmarks. Emulator/app stand-ins, generator overlap and scoring denominator; mutation-test state validators, independent task-family split. SHARPENS; Must Read.

### SIS-CAND-20261204-09｜Language models as blind estimators of real-world health data
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02538v1 ; Perez; Dec 1, Dec 3 announcement; abstract.
- **SIS:** DESCRIPTIVE_ONLY; BGT; MEAS/ID/EG/BT; UNPUBLISHED_HEALTH_AGGREGATE_ESTIMATION_CALIBRATION; CL1/I1/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 150 questions across NHANES, MIMIC-IV and All of Us; no tools/data, 3 repeats, best 49% within 10%, nominal 90% interval coverage 89–91%, more reasoning at most 14% error reduction up to 5.3x cost. Literature screen not proof of no training exposure; question selection, aggregate vs subgroup calibration, shared errors. Prospective data-snapshot gold and coverage by strata. SHARPENS; Worth Skimming.

Technical primary report, separate from paper candidates: [Scale RSI Bench](https://labs.scale.com/leaderboard/rsi-bench), announced Dec 2; DISCOVERY_ONLY pending independent reproduction; 45 R&D tasks, hidden tests, 3 attempts (some 2), normalized gap closed top configuration 29.7, pretraining best 6.2. DESCRIPTIVE_ONLY, BGT; MEAS/EG/ID/BT; R_AND_D_FIXED_BUDGET_HIDDEN_TEST_GAP_CLOSURE; CL0 discovery-only, I0/T0 for independent validation. One harness per model, theoretical-best denominator, excluded refusals, invalid submissions zero. Does not measure successor-to-successor recursive gain. Related news discovery only.

P0 013/035/061 nine provisional claims: [audit](evidence-map/audits/SIS_P0_Reaudit_2026-12-04.md). No final promotion or spec edit.

## Synthesis / proposed experiments
1. Decision-relevant uncertainty vs raw variance: use equal-cost variance vs decision-VOI probe policies with independent utility, not stability alone.
2. Interface nulls require equivalence, manipulation validity, task headroom, held-out roots; no CSCI from model IDs alone.
3. Early error propagation: factorial timing × validity, target repair vs sham with same budget.
4. Certification must separate weak oracle, contamination, FDR and false negatives; cross-benchmark signals require independent measurement invariance.
5. Scientific R&D task improvement is not recursive successor improvement; frozen state, non-regression and independent tests.
Impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH, ScientificCoreDelta 0. §§33,36–38,53–54,58–62,65–68,74–82,91–94 express the findings; no evidence for RA1/RA6/FR5. No core revision. P0 split 9 claims, final promotions zero, pending second coder. Technical/community analyses discovery only.
