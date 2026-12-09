# SIS P0 Claim-Level Re-Audit｜2026-12-09
Base 3a15b8b3cb0e3dce8a95a1156bd4a2441dfca9b7. First coder only. No final promotion. Selected remaining unaudited rows 067, 100, 121. Historical registry triage and final columns unchanged.

## SIS-LIT-067 Blueprint First, Model Second
Sources: IEEE VOR https://ieeexplore.ieee.org/abstract/document/11756466 DOI 10.1109/ICSME67971.2026.00018 (conference Sep 14–18, indexed Nov 3); https://arxiv.org/abs/2508.02721 (Aug 1 2025), https://conf.researchr.org/details/icsme-2026/icsme-2026-papers/9/Blueprint-First-Model-Second-A-Framework-for-Deterministic-LLM-Workflow. Identical title/authors, different reported evaluation sets, reconcile as one lineage; do not combine numbers. VOR abstract only.
- 067-C1 | SCF ORGANIZATION_EFFECT candidate; BGT; MI/IA/MEAS/ID/BT | IEEE abstract TravelPlanner 35.56 vs 18.00% on same Claude-Sonnet-4, 11 vs 275 constraint violations, 10.2 vs 14.0 steps. CL1/I1/T1 SUPPORT/LIMIT; expert blueprint adds task knowledge and restricts action space, same model not matched information or cost. Matched blueprint information with free planning vs enforced control.
- 067-C2 | SCF CAUSAL_MECHANISM_EFFECT hypothesis; MI/MEAS/ID/EG/BT | isolated deterministic control contribution not identified by architecture comparison. CL0/I0/T0; distinguish protocol correctness from task correctness; corrupt blueprint while preserving execution.
- 067-C3 | SCF/BGT CAPABILITY_FRONTIER_SHIFT candidate; MI/MEAS/ID/BT | preprint/conference abstract tau-bench +10.1pp, VOR reports ScienceWorld/ALFWorld and two deployments; CL1/I1/T1 only; no fixed asset or causal transport established. Require version-specific full tables and independent domain holdout. SPLIT/CONFIRM source, no final promotion.

## SIS-LIT-100 Data Agents: Agentic Data Systems
Sources: https://arxiv.org/abs/2609.24137 (Sep 21); IEEE TKDE 38(12), 8081–8095, publisher TOC https://www.computer.org/csdl/journal/tk/2026/12 ; DOI 10.1109/TKDE.2026.3736532. Full text inaccessible; same title/authors. 
- 100-C1 | DESCRIPTIVE_ONLY; MI/DR/EG/BT | semantic operators, organization, pipeline orchestration, feedback, memory, proactive adaptation are architecture descriptions, CL0/I0/T0 implementation, not six primitives. 
- 100-C2 | SCF ORGANIZATION_EFFECT candidate; BGT; MI/IA/MEAS/ID/BT | two specialized systems, benchmark improvements reported without accessible effect tables. CL1/I1 provisional ceiling/T1; matched interface, information, budget and independent outputs required.
- 100-C3 | ASR POLICY_VALUE hypothesis; DR/TD/MEAS/ID/BT | adaptive refinement independent benefit not established; CL0/I0/T0. Test frozen architecture and static vs adaptive policy, independent tasks. SPLIT source verification/claim demotion candidate only.

## SIS-LIT-121 DolphinBench
Source https://arxiv.org/html/2609.24971v2 (Sep 22 revision), §3 Test Verification, grading and results table. Three personas, ~500k tokens each, 200 tasks/persona.
- 121-C1 | DESCRIPTIVE_ONLY instrument; MI/MEAS/ID/EG/BT | history-required cases selected by twice pass with oracle history and twice fail without, fixed tasks/tools/starting records; CL1/I1/T0. Selection on GPT-5.6-Luna behavior limits construct generality; oracle availability not real retrieval. Validate independent executor and naturally sampled cases.
- 121-C2 | SCF CAPABILITY_FRONTIER_SHIFT candidate; BGT; MI/MEAS/ID/BT | Hermes GPT-5.6-Luna built-in 65.67%, $61.48; Mem0 70.67%, $96.21; MiniMax M3 built-in 26.50%, $107.03; Mem0 47.83%, $148.02. CL1/I1/T1 SUPPORT/LIMIT. Costs are reported per evaluation condition, not lifetime; hybrid deterministic and LLM judges. Separate quality/cost/latency and repeated stochastic trials.
- 121-C3 | SCF/BGT CSCI hypothesis only; MI/IA/MEAS/ID/BT | differing memory gains by backbone not measured capability × mechanism, CL0/I0/T0 for causal moderation; observed multi-backbone performance CL1/I1/T1. Match history content, independently measure component capability, freeze memory asset for target evaluation. SPLIT/CONFIRM.
No final CL2+ or T3+ confirmations. Second coder/adjudication pending.
