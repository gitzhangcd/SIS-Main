# SIS P0 Claim-Level Re-Audit｜2026-12-02
Base c4fc429609f47a88b8ef79de300bb64f6f383a8c. First coder only; historical registry labels preserved, final program/CL/transport pending independent second coder and adjudication. Scope: 025 selected full-text methods/results, 028 author abstract indexed by arXiv, 029 publisher indexed abstract and arXiv mirror (direct pages access-limited); no independent reproduction. Evidence levels below provisional. 

## SIS-LIT-025 ARISE-RL
Source https://arxiv.org/html/2609.01058v1 §§3,5, Tables 2–3; author abstract https://arxiv.org/abs/2609.01058.
- 025-C1 | ASR POLICY_VALUE | BGT; DR/EG/MEAS/ID/BT | full generator-solver/rubric co-evolution vs baselines, VitaBench .256→.417 across three cycles | CL1/I1/T1 SUPPORT | same judge family and simulator, no independently varied training runs confirmed; equal budget and independent expert gold.
- 025-C2 | ASR SELECTIVE_ACTION_UTILITY | BGT; DR/MEAS/EG/ID/BT | full vs no reward gate .599 vs .523 ECR-Travel, vs no RG-SED .518 | CL1/I2-local candidate/T1 SUPPORT | component ablation not entire causal pathway, judge-dependent outcome; equal memory exposure and randomized gate with fresh gold.
- 025-C3 | SCF MEDIATED_MECHANISM_EFFECT hypothesis | MI/EG/MEAS/ID/BT; BGT | grounded rubric and learning signal mediate skill gain | CL0/I0/T0 | tool-grounded rubric ablation .549 vs .599 ECR-Travel supports package contrast CL1, not mediation; manipulate rubric correctness independently of task difficulty and judge. 
Decision SPLIT/CONFIRM; no promotion.

## SIS-LIT-028 MASkills
Source https://arxiv.org/abs/2609.02094 (author abstract indexed; HTML unavailable).
- 028-C1 | SCF CAPABILITY_FRONTIER_SHIFT candidate | MI/MEAS/ID/BT; BGT | continual skill pipeline vs baselines on HotpotQA/LoCoMo/GAIA | CL1/I1/T1 SUPPORT, abstract only | independent held-out task families and matched resources.
- 028-C2 | ASR POLICY_VALUE candidate | DR/EG/MEAS/ID/BT; BGT | credit assignment and momentum-smoothed refinement/consolidation/pruning | CL0/I0/T0 as separate mechanism hypothesis | independently ablate credit and momentum under equal search budgets.
- 028-C3 | SDR LONG_HORIZON_EFFECT candidate | TD/EG/MEAS/ID/BT; BGT | persistent skill updates retain previous capabilities | CL0/I0/T0 | no verified longitudinal retention table; freeze state and test prior/novel tasks at each update. 
Decision SPLIT/ABSTRACT_CONFIRMED; full text pending.

## SIS-LIT-029 How Fast Do Agents Rot?
Source indexed publisher abstract https://www.jidmis.org/index.php/jidmis/article/view/2722 (2026-09-02 indexed publication, direct page challenge; peer review/VoR qualification pending); https://www.alphaxiv.org/abs/2609.01660 author abstract mirror; arXiv ID from registry, direct abs/HTML unavailable.
- 029-C1 | SDR LONG_HORIZON_EFFECT | TD/MEAS/ID/BT; BGT | success vs horizon in nine models, four task families, 10664 analyzed trajectories; agentic task nearly zero by 16 steps as reported | CL1/I1/T1 SUPPORT/LIMIT | tasks and horizons, dependence and survivor selection; compare matched nested horizons and clustered survival analysis.
- 029-C2 | SDR TRAJECTORY_EFFECT | TD/MI/MEAS/ID/BT; BGT | bounded vs unbounded context logit slopes -.69 vs -.44, p=3e-6 as reported | CL1/I1/T1 LIMIT | truncation removes information, not pure context length; randomize irrelevant context length vs necessary information and step count.
- 029-C3 | SDR LONG_HORIZON_EFFECT / geometric-law hypothesis | TD/MEAS/ID/BT; BGT | per-step reliability predicts longer-horizon performance | CL0 mechanism/law hypothesis; descriptive fit CL1/I1/T1 | independence/stationarity not established, extrapolation not transport; compare heterogeneous hazards and held-out real workflows. 
Decision SPLIT/CONSERVATIVE; source class retained until final verification; full text pending.

No CL2/CL3 or T3/T4 adjudication; no changes to master.
