# SIS P0 Claim-Level Re-Audit｜2026-12-03
Base 853231560fafc5c3c9ba6d9bb343f04747bf723b. First coder only; preserve historical paper labels and final columns. Selected primary full-text sections, no independent reproduction. Second coder and adjudication pending.

## SIS-LIT-069 Stellar Colosseum
Source https://arxiv.org/html/2609.15983v2 §§3.1,4.2.1, evaluation table (TCS-Bench); v1 Sep 14, v2 Sep 15.
- 069-C1 | SCF ORGANIZATION_EFFECT candidate | BGT; MI/IA/MEAS/ID/BT | Gemini 3.1 Pro direct 30.3%, Colosseum 54.0%; resource and search bundle differ | CL1/I1/T1 SUPPORT | matched full inference cost and independent proof checking.
- 069-C2 | ASR SELECTIVE_ACTION_UTILITY hypothesis | DR/TD/EG/MEAS/ID/BT; BGT | readiness gate determines whether stable proof route should decompose | CL0/I0/T0 as isolated policy claim | random/fixed vs evidence-gated decomposition, equal budget, independent proof gold.
- 069-C3 | ASR POLICY_VALUE | DR/IA/MEAS/ID/BT; BGT | cross-model selection 71.0%, oracle best-of-two 77.3%, individual runs 54/55%; selection gap, not same-cost pure selector effect | CL1/I1/T1 SUPPORT/LIMIT | fixed candidate pool, blinded selector, cost and overlap.
Decision SPLIT/CONFIRM.

## SIS-LIT-083 Self-Evolving Search Index
Source https://arxiv.org/abs/2609.19656 (retrieved full text §§4–5, Appendix C.5, Table 18; Sep 17).
- 083-C1 | SCF CAUSAL_MECHANISM_EFFECT candidate | MI/MEAS/ID/BT; BGT | full index evolution vs base across retrievers; BM25 14.5→20.4 nDCG@10 on BRIGHT | CL1/I1/T1 SUPPORT | package changes representation and query exploration, independently test new corpus/task families.
- 083-C2 | ASR VALUE_OF_INFORMATION candidate | DR/EG/MEAS/ID/BT; BGT | equal query-count lexical-dissimilarity ablation and query source comparison; BM25 ReasonIR HQ 17.5 vs simulator 20.4 | CL1/I1/T1 SUPPORT/LIMIT | different generation/validation costs and query semantics; randomized equal-cost exploration and real query gold.
- 083-C3 | ASR SELECTIVE_ACTION_UTILITY candidate | DR/EG/MEAS/ID/BT; BGT | validation checks separately ablated, co-retrieval inputs retained; effects on nDCG | CL1/I1/T1 SUPPORT | judge backbone shared with optimizer, cannot certify individual edit causal value; sham edits, independent blind retrieval relevance and no-regression.
Decision SPLIT/CONFIRM; cross-retriever reoptimization not frozen-asset transport.

## SIS-LIT-085 AutoData
Source https://arxiv.org/abs/2609.19754 (retrieved full text §5 Table 1, §6; Sep 17).
- 085-C1 | SCF CAPABILITY_FRONTIER_SHIFT candidate | MI/MEAS/ID/BT; BGT | proxy-selected recipe vs human pipelines, significant val-bpb gain depth 8–20, three training seeds | CL1/I1/T1 SUPPORT | same pool, paired tests with three seeds, adaptive search cost and metric; fresh pools, matched selection resources.
- 085-C2 | SCF CAPABILITY_FRONTIER_SHIFT / cross-scale transfer | MI/MEAS/ID/BT; BGT | recipe at depth 24 similar to ClimbMix; downstream CORE gains not significant | CL1/I1/T2 performance-only LIMIT/NULL signal, not equivalence | preregister noninferiority, broader scales and downstream tasks.
- 085-C3 | ASR POLICY_VALUE hypothesis | DR/MI/MEAS/ID/BT; BGT | executable heuristic search over features; feature combinations differ by optimizer | CL0/I0/T0 for independent search-mechanism effect | matched candidate generation, random and standard optimizer baselines, independent proxy/target tests.
Decision SPLIT/CONFIRM/BOUNDARY; no CL2+ or T3+.
