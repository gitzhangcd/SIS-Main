# SIS P0 Deep Claim-Level Re-Audit — 2026-12-14

Authority: SIS v0.3.1; P0 v0.1; ClaimRecord schema. Base 045b79eb3c229e72ff666bca9226087c231dd9a1. First coder only, second coder/adjudication PENDING. Historical labels and prior audit 2026-10-24 preserved.

## SIS-LIT-010 | Control-Data Flow Separation
Study lineage arXiv:2609.00621 → EMNLP Findings October 2026, DOI 10.18653/2026.findings-emnlp.2198. Official PDF https://aclanthology.org/2026.findings-emnlp.2198.pdf §4.1–5.3, Table 2 p47082 (visually checked), Table 4 p47083, Tables 8–10 pp47092–47093. Official version already noted Dec 5; no new Study.

New evidence: sequential component addition, reduced optimization budget, 3 seeds, N=12 review subset. Review stability/Jaccard: naive 0/0, schema only 100/26.8, schema+retry 100/26.9, full 100/38.0. Synthetic underwriting stability/accuracy: naive 97.8/44.4, schema only 98.9/34.4, schema+retry 100/37.8, full 100/51.1. Thus reliability and task quality not identical; schema-only can lower task accuracy. Table 8 DSPy variants also 100% strict stability on scaled review subset, though its workflow lacks same explicit routing. Table 4 one seed per family: OpenAI fixed J43.4 vs separated 42.2; no universal performance advantage. Eventual validity includes bounded retries and controlled failure handling, not every raw generation valid.

| Claim | Decision | Route / estimand / profile | Ceiling / identification / transport |
|---|---|---|---|
|010-C1|Confirm bounded package performance; add negative boundary|SCF ORGANIZATION_EFFECT; BGT; MI/MEAS/ID/BT|CL1 I1 T1|
|010-C2a|Split schema scaffold incremental stability contrast|SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/MEAS/ID/BT|CL1, local I2 candidate T0; conditional contrast, small sample, prompt information changes|
|010-C2b|Split retry incremental stability and cost|SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/MEAS/ID/BT|CL1 I1 T0; no full cost accounting; eventual vs first-pass|
|010-C3a|Split new observed feedback contrast from mediation hypothesis|SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/MEAS/ID/BT|CL1 I1 T0; fixed scaffold/retry, feedback information changes; review 26.9→38.0, underwriting 37.8→51.1|
|010-C3b|Retain full causal mediation only as hypothesis|SCF MEDIATED_MECHANISM_EFFECT; BGT; MI/IA/ID/BT|CL0 I0 T0; no mediator intervention|

Evidence role measurement; controlled schema constraint implementation conditional, not empirical system law. Sequential additions not full factorial; interactions, resource and information governance, shared judge, task selection and stochasticity constrain ceiling. CSCI not established by model family comparison. Kill: randomized schema x retry x feedback full factorial, same semantic instructions and budget, measure first-pass validity, eventual validity, controlled abort, task utility and actual cost separately; independent evaluation across tasks and executor capability constructs. No final promotion; no T3/T4. AgentGrad HTML attempted but unavailable, no queue change.
Formal impact MEASUREMENT_IDENTIFICATION_DELTA.
