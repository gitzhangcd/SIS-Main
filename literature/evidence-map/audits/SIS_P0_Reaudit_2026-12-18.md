# SIS P0 Deep Claim-Level Re-Audit | 2026-12-18

Authority SIS v0.3.1, previous audit 2026-10-31. SIS-LIT-050 / TraceElephant, ACL 2026 Long https://aclanthology.org/2026.acl-long.912/ same lineage arXiv:2604.22708. Reviewed formal PDF https://aclanthology.org/2026.acl-long.912.pdf §§3.4,4.1–4.2, Tables 2–3 pp.19892–19893 (PDF pp.5–6 visual check), Appendix A.5. First coder only; not independent reproduction.

| Claim | Anchor and new audit | Routing / profile | Ceiling / decision |
|---|---|---|---|
| 050-C1 | Table 3: All-at-Once full vs neither metadata nor input: agent .62 vs .51, step .28 vs .16. Static Agentic .66 vs .54 and .30 vs .17. Relative step gain from partial baseline ~75–76.5%; actual relative loss from full baseline ~43%, not 76% loss. | SCF CAUSAL_MECHANISM_EFFECT candidate BGT MI/MEAS/ID/BT; target is diagnostic accuracy not trajectory effect. | CL1/I2-local candidate/T0; refine routing from SDR; no final promotion. Information volume and content differ by design; not equal-cost effect. |
| 050-C2 | §3.4 and Appendix A.5: three annotators; initial Krippendorff alpha .72 agent, .64 step; uncertain cases resolved by consensus. | DESCRIPTIVE_ONLY BGT MEAS/EG/ID/BT; LABEL_AGREEMENT_CONSTRUCT_VALIDITY | CL1/I1/T0; confirm measurement, consensus not causal Gold. |
| 050-C3a | Table 2: dynamic vs static agentic step 33.3 vs30.3% with reference outcome, 27.6 vs26.1 without; agent 66.7 vs65.9 and 60.6 vs59.1. | SCF ORGANIZATION_EFFECT candidate BGT MI/TD/MEAS/ID/BT for interactive diagnostic policy bundle | CL1/I1/T1; split new observed diagnostic effect, additional queries/ground-truth regime confound. |
| 050-C3b | Dynamic method replays candidate steps; scoring compares against human labels, not average true recovery. | SDR RECOVERY_EFFECT and ASR INTERVENTION_LOCUS_SELECTION_EFFECT as separate untested questions | CL0/I0/T0; original recovery hypothesis remains unproven. |

Kill: freeze initial state, randomize observation fields and dynamic probe access, record total compute, construct multiple fault ground truths using real same-prefix randomized intervention / sham / no change, report label agreement and recovery separately. No T3/T4 or final CL2+ promotion; second coder pending.
