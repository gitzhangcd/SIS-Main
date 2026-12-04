# SIS P0 Claim-Level Re-Audit｜2026-12-04
Base 192bf48a0c0b67b100113ed59f30de7fbe1e5de8. First coder only; source version from arXiv abstract/full-text rendering, selected sections, no independent reproduction; second coder and adjudication pending. Preserve historical labels/final columns.

## SIS-LIT-013 Bilevel Coordinated Reflection
Source https://arxiv.org/abs/2609.02750 (Sep 2; §§3.3–3.4, Table 4 and Limitations).
- 013-C1 | ASR POLICY_VALUE | BGT; DR/EG/MEAS/ID/BT | grounded acceptance vs ungated, Kimi 72.2 vs 58.4% reported matched backbone/budget; public 70.8 not controlled. CL1/I1/T1 SUPPORT, verifier incomplete and selection/coordination cost; independent hidden tests, match resource and candidate pools.
- 013-C2 | ASR VALUE_OF_INFORMATION hypothesis | DR/EG/ID/BT | text-indistinguishable environments theorem; conditional impossibility of uniformly improving text-only gate. CL0/I0/T0 LIMIT theoretical; manipulate latent state, same transcript, randomly assign grounded probe.
- 013-C3 | SDR LONG_HORIZON_EFFECT | TD/DR/MEAS/ID/BT; BGT | re-anchored vs stale gate postshift regret 12.6 vs 38.2 in controlled setting; CL1/I2-local/T1 SUPPORT/LIMIT; calibrated verifier, piecewise stationarity, no general switching-regret guarantee; test imperfect verifier and varying shifts. SPLIT/CONFIRM.

## SIS-LIT-035 Decoupling Readiness from Release
Source https://arxiv.org/abs/2609.10964 (Sep 10; Experiments, Ablation Studies Fig 3).
- 035-C1 | ASR POLICY_VALUE | DR/TD/MEAS/ID/BT; BGT | P95 1986.3→568.0 s at .9 workflows/s Llama-3.3-70B SWE-bench trace; CL1/I1/T1 SUPPORT; trace replay, arrival assumptions, quality not measured; validate live arrival/workload and end-to-end quality.
- 035-C2 | ASR ACTION_SELECTION_EFFECT candidate | DR/MEAS/ID/BT | same adaptive budget, tail-aware vs FIFO P95 reductions 59.51%,63.51%; CL1/I2-local/T1 SUPPORT; fixed traces and engine; equal work, randomized arrivals and replicate.
- 035-C3 | ASR REGULATION_NET_VALUE candidate | DR/TD/MEAS/ID/BT; BGT | adaptive vs fixed budget same ordering 10.68%,11.62% lower P95; low load near equal to eager; CL1/I1/T1 LIMIT/SUPPORT; measure fairness, throughput, overhead; held-out traffic with fixed SLA. SPLIT/CONFIRM; no live causal transport.

## SIS-LIT-061 ScienceBuddy
Source https://arxiv.org/abs/2609.17523 (Sep 15; introduction and case-study description).
- 061-C1 | SCF CAPABILITY_FRONTIER_SHIFT candidate | MI/MEAS/ID/BT; BGT | fixed model harness refinement first-response accuracy on feedback-accessible tasks; CL1/I1/T1 SUPPORT/implementation; independent holdout not established from excerpt; fresh tasks and equal search cost.
- 061-C2 | SCF CAUSAL_MECHANISM_EFFECT candidate | MI/MEAS/ID/BT | model learning under fixed H0 common panel, rubric-supervised GRPO; CL1/I1/T1 SUPPORT; training exposure and rubric overlap; blind task-family test, fixed training budget.
- 061-C3 | SCF MECHANISM_INTERACTION_EFFECT hypothesis | MI/IA/TD/MEAS/ID/BT; CSCI hypothesis/BGT | nested harness/model loops proposed; separate case studies not factorial interaction; CL0/I0/T0; 2x2 model update × harness update, repeated frozen states, independent capability probes and validation. SPLIT; no synergy promotion.

Final CL/primary/transport columns unchanged. No independent second coder. No CL2+ or T3+ confirmation.
