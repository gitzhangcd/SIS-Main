# SIS P0 Claim-Level Re-Audit｜2026-12-05
Base f704b96598f5816793eeb2ffcafd40c687654faf. First coder only; no independent reproduction, second coder and adjudication pending. Preserve historical registry labels and final columns. Source eligibility updated; no automatic promotion.

## SIS-LIT-058 LIMBO
Source https://arxiv.org/abs/2609.14138 (Sep 12; author abstract; HTML inaccessible, ICTAI final archive unverified).
- 058-C1 | ASR REGULATION_NET_VALUE candidate | DR/MEAS/ID/BT; BGT | online allocation vs fixed replay, near strongest baseline accuracy at ~53% average inference cost reduction (up to ~83%); CL1/I1/T1 SUPPORT; accuracy tolerance, cost accounting, task order; equal total cost independent stream.
- 058-C2 | ASR ACTION_SELECTION_EFFECT hypothesis | DR/MI/ID/BT | independent replay-vs-other allocation effect not identified from abstract; CL0/I0/T0; randomized same-history replay dosage vs retrieval/verification, no-memory baseline.
- 058-C3 | ASR POLICY_VALUE candidate | BGT; DR/MEAS/ID/BT | online adaptation across three backbones/environment without retraining reported; CL1/I1/T1, not established frozen-policy transport; compare frozen source policy vs re-adapted policy on disjoint task streams. SPLIT/CONFIRM; FULLTEXT_PENDING.

## SIS-LIT-093 Ontology-to-tools compilation
Source https://arxiv.org/html/2602.03439v1 (§4.1–4.2, §5.1, Tables 7.2–7.3; Feb 3 arXiv version; HTML internal release date differs, no journal lineage asserted).
- 093-C1 | SCF CAPABILITY_FRONTIER_SHIFT candidate | MI/EG/MEAS/ID/BT; BGT | 30 MOP synthesis papers, macro F1 .785; graph-recoverable semantic/content accuracy, CL1/I1/T1 SUPPORT/implementation; no general matched plain-prompt comparison; independent content and constraint Gold.
- 093-C2 | SCF CAUSAL_MECHANISM_EFFECT candidate | MI/EG/MEAS/ID/BT | remove runtime constraint feedback, synthesis step F1 .843→.572 (Table 7.3); CL1/I2-local candidate/T1 SUPPORT/LIMIT; several checks removed together, SPARQL scoring shared with ontology; isolate checks, sham feedback and independent human fact annotation.
- 093-C3 | SCF CAUSAL_MECHANISM_EFFECT hypothesis | MI/ID/BT; BGT | robustness to ontology change and cross-domain compilation not tested (§5.1); CL0/I0/T0 LIMIT; compile unseen ontology, freeze extractor and independent Gold. SPLIT; no transport promotion.

## SIS-LIT-099 RAFT
Source https://aclanthology.org/2026.emnlp-industry.21/ (October 2026 official abstract) and https://arxiv.org/abs/2609.20754 (Sep 17); one Study lineage. Fulltext HTML inaccessible.
- 099-C1 | SCF CAUSAL_MECHANISM_EFFECT candidate | MI/MEAS/ID/BT; BGT | stage-anchored retrieval vs vanilla and graph RAG, Case Hit increases reported significant; CL1/I1/T1 SUPPORT; synthetic Windows support cases, abstraction and retrieval jointly change; matched retrieval budget and component ablations.
- 099-C2 | SCF CAPABILITY_FRONTIER_SHIFT candidate | MI/MEAS/ID/BT; BGT | real Apache Jira duplicate labels directional validation; CL1/I1/T2 performance-only candidate (frozen asset not established, keep T1 pending); duplicate label not verified matching root cause; blind independently adjudicated retrieval.
- 099-C3 | ASR VALUE_OF_INFORMATION hypothesis | DR/TD/EG/MEAS/ID/BT | retrieving at current stage may improve next action or recovery but only retrieval evaluated; CL0/I0/T0 LIMIT; randomize stage-aware retrieval in actual troubleshooting and measure resolution and cost. SPLIT/CONFIRM; FULLTEXT_PENDING.

Final CL, primary and transport columns unchanged. No CL2+ or T3+ confirmation.
