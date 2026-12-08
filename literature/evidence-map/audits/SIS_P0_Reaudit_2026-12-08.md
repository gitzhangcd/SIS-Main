# SIS P0 Claim-Level Re-Audit｜2026-12-08
Base d1d94effe1b7340585be633434d1ca95f9603408. First coder only; no independent reproduction or final promotion. Historical registry triage and final adjudication columns unchanged.

## SIS-LIT-030 What LLM Trading Agents Actually Do in Production
Source https://arxiv.org/html/2609.05663v1 (Sep 4); §§2,4,5.3–5.4, abstract. Two deployments share design lineage but different markets and time; second mostly paper trades. Do not infer investment efficacy.
- 030-C1 | SCF ORGANIZATION_EFFECT candidate; BGT; MI/IA/MEAS/ID/BT | operational display boundary rank3/4 regression discontinuity selection ratio 1.75 [1.49,2.06] (§4, Fig 3); CL1/I2-local candidate/T0, conditional identification requires continuity/no manipulation and no coincident threshold. Not causal effect on profit. Randomize display at fixed underlying information and test actual selection.
- 030-C2 | DESCRIPTIVE_ONLY; TD/MEAS/ID/BT | 416 paired replay scenarios, no statistically distinguishable decision quality across models; two fleets no directional edge, DXAP 41% vs retail benchmark 50% roundtrip win rate. CL1/I1/T1 descriptive negative, not equivalence nor randomized deployment. Compare matched risk/fees/time and equivalence margin.
- 030-C3 | DESCRIPTIVE_ONLY instrument; MI/MEAS/ID/EG/BT | §5.4 probe +.015 PR-AUC over concrete features but incremental information only after order line; different encoder and executor. CL1/I1/T0 LIMIT; predictive signal not decision-time information or internal knowledge. Freeze pre-action state and use independent prospectively validated probe. SPLIT/CONFIRM, selected text reviewed.

## SIS-LIT-092 GUIDE
Source https://arxiv.org/abs/2609.21285 (Sep 18), rendered manuscript §6.2 Figs 9–10; no confirmed formal venue.
- 092-C1 | ASR POLICY_VALUE candidate; BGT; DR/EG/MEAS/ID/BT | twelve practitioners, 240 blind comparisons, 61.5% decisive preference for aligned vs initial, 8/12 favored, 3 tied, 1 opposed (participant sign test p=.04). CL1/I1/T1 SUPPORT; self preferences and short sessions, generator/scorer/references jointly change. Crossed participant/task analysis, independent conformance criteria.
- 092-C2 | ASR VALUE_OF_INFORMATION candidate; DR/MI/MEAS/ID/BT | preference feedback final pairwise accuracy 64.7% sequential, 59.6% fixed-target, reference averaging did not consistently help (Fig 10). CL1/I1/T0; same interaction history, no standalone randomized edit vs rating effect. Compare equal-time edits, pairwise rankings, random feedback.
- 092-C3 | DESCRIPTIVE_ONLY; MEAS/EG/ID/BT | held-out screen conformance scorer vs LLM baselines reported stronger; CL1/I1/T1; synthetic/real screens, user preference not independent accessibility/functional validity. Test independent designers and real execution constraints. SPLIT/CONFIRM.

## SIS-LIT-116 Agensh
Source https://arxiv.org/html/2609.26781v1 (Sep 22), §3.1 Figs 1,5; author project https://agens-harness.github.io/project/ same study.
- 116-C1 | SCF CAPABILITY_FRONTIER_SHIFT candidate; BGT; MI/IA/MEAS/ID/BT | fixed 6h, five hardest ProgramBench tasks mean test pass 19.31% (1) → 28.78% (128); CL1/I1/T1; compute capacity increases, selected task set, wall-clock not equal total resources. Match aggregate compute and vary parallelism independently.
- 116-C2 | SCF ORGANIZATION_EFFECT hypothesis; IA/MI/MEAS/ID/BT | decentralized workspace/message/context bundled, no matched central organization established in reviewed comparison; CL0/I0/T0 for isolated architecture effect. Randomize central/decentral at equal worker count and capacity.
- 116-C3 | SDR TRAJECTORY_EFFECT candidate; TD/IA/MEAS/ID/BT | pandoc 1/128/1024 test pass 33.89/50.94/55.06% in 6h; observed specialization and coordination, CL1/I1/T0 for this scale case; mechanism mediation CL0. Independent tasks and seeds, measure coordination cost, manipulate role emergence. SPLIT/CONFIRM.
No final CL2+ or T3+ confirmations. Second coder/adjudication pending.
