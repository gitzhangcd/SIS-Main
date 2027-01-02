# SIS v0.3.1 Literature Re-Coding Registry

## System Intelligence Science Evidence Map｜ARSO Research Stream Re-Coding

**Registry version:** `v1.3`  
**SIS authority:** `System Intelligence Science v0.3.1`  
**Date:** `2026-10-08`  
**Corpus:** papers and analyses previously surfaced in the ARSO research briefs, plus explicitly referenced delayed-indexing items re-verified during registry construction  
**Status:** `ACTIVE / GROWING REGISTRY`  

> This registry does **not** treat Agent, Multi-Agent, RAG, Workflow, Planner, Verifier, Memory, Tool Use, Harness, or Prompt Optimizer as first-principles SIS primitives. Each item is re-coded by its primary scientific question, estimand, identification strength, boundary conditions, and claim maturity.

---

## 1. Governing SIS v0.3.1 semantics

### Primary Scientific Programs

- `SCF` — **P1 System Capability Formation**: how mechanisms, organization, state, and context generate system properties.
- `SDR` — **P2 System Dynamics, Failure & Recovery**: how state, perturbation, failure, propagation, containment, recovery, and long-horizon behavior evolve over time.
- `ASR` — **P3 Adaptive System Regulation**: when, why, where, and how a system should act or change given available evidence.

### Cross-cutting programs

- `CSCI` — Component–System Capability Interaction: how component capability modifies a system mechanism effect.
- `BGT` — Boundary / Generalization / Transportability: replication, performance transfer, causal transportability, and mechanism invariance must remain distinct.

### Framework Capability Profile

| Code | SIS v0.3.1 Framework Capability |
|---|---|
| `MI` | `MECHANISM_INTERVENTION` |
| `TD` | `TRAJECTORY_DYNAMICS` |
| `DR` | `DECISION_REGULATION` |
| `IA` | `INTERACTION_ANALYSIS` |
| `BT` | `BOUNDARY_TRANSPORT` |
| `MEAS` | `MEASUREMENT` |
| `ID` | `IDENTIFICATION` |
| `EG` | `EVIDENCE_GOVERNANCE` |

### Claim maturity

- `CL0`: descriptive claim.
- `CL1`: associational / performance claim.
- `CL2`: controlled causal effect (`do(M) → Y`).
- `CL3`: mechanistic causality (`do(M) → Z → Y`).
- `CL4`: boundary-aware mechanism.
- `CL5`: replicated cross-context effect.
- `CL6`: transportable causal relation.
- `CL7`: candidate system law.

`CL1→CL2 candidate`, `CL2 candidate`, and `CL2→CL3 candidate` are **registry review labels**, not SIS normative claim levels. They indicate that the study contains some intervention/identification evidence but still needs a stricter claim-level audit before promotion.

### Registry-only identification tiers

- `I0`: descriptive / architectural demonstration; no controlled intervention.
- `I1`: matched baseline, ablation, or controlled comparison, but causal identification remains limited.
- `I2`: explicit manipulation, randomization, fault injection, replay, branch intervention, or otherwise strong controlled contrast.
- `I3`: intervention plus mediator/pathway-relevant evidence or unusually strong mechanistic identification within the study setting.

### Registry-only transport tiers

- `T0`: no meaningful cross-context evidence.
- `T1`: replication or multi-task/model/context performance evidence.
- `T2`: explicit cross-executor, cross-domain, cross-scale, or asset performance transfer.
- `T3`: causal transportability evidence.
- `T4`: mechanism-invariance evidence.

These `I*` and `T*` tiers are maintenance aids for this registry; they are **not** additions to SIS v0.3.1 Core.

---

## 2. Corpus-level snapshot

- **Total coded items:** `145`
- **Primary Program:** SCF `53` · SDR `32` · ASR `56` · ROUTING_ABSTAIN `4`
- **Framework capability occurrences:** MI `65` · TD `37` · DR `76` · IA `23` · BT `43` · MEAS `47` · ID `40` · EG `38`
- **Transport coding:** T0 `49` · T1 `71` · T2 `25` · T3 `0` · T4 `0`

### Immediate interpretation

1. The corpus strongly populates all three Primary Programs; no fourth Primary Program is required by the reviewed literature.
2. `ASR` is the largest and fastest-expanding cluster, especially for stopping, routing, evidence acquisition, influence strength, budget allocation, readiness, and selective intervention.
3. `CSCI` has substantial empirical motivation, but most studies still compare model IDs rather than explicitly estimating a component-capability × mechanism interaction.
4. The dominant evidence maturity remains around `CL1`; controlled-intervention studies exist, but mature transportable mechanism claims are rare.
5. The sharpest evidence gap is transportability: **no item in this registry is currently coded T3/T4**.

---

## 3. Master re-coding table

| ID | Study | Source / status | Primary | Cross-cutting | Capability | Primary estimand | Claim | ID / Transport | Evidence role & SIS interpretation |
|---:|---|---|---|---|---|---|---|---|---|
| SIS-LIT-001 | WHALE: A Simple Recipe for Joint Harness-Weight Optimization | arXiv:2609.00196 (preprint) | `SCF` | `CSCI` | `MI; BT` | `MECHANISM_INTERACTION_EFFECT` | `CL1` | `I1` / `T1` | Mechanism support — Joint harness/model optimization; supports system–component interaction; no Core change. |
| SIS-LIT-002 | JIT-Agent: Scaling Harness Intelligence via Just-in-Time Harness Evolution | arXiv:2608.25593 (preprint) | `ASR` | `SCF` | `DR; MI` | `ACTION_SELECTION_EFFECT` | `CL1` | `I1` / `T1` | Framework/mechanism support — Adaptive runtime harness selection; supports endogenous regulation. |
| SIS-LIT-003 | AutoSaddler: Automatic Harness Optimization with Durable Updates from Agent Execution Traces | arXiv:2608.23041 (preprint) | `P2/SDR` | `ASR` | `TD; MI; EG` | `RECOVERY_EFFECT` | `CL1→CL2 candidate` | `I1` / `T1` | Recovery mechanism — Trace diagnosis→durable repair→validation; useful recovery fixture. |
| SIS-LIT-004 | DCFA: Dual-view Causal-inspired Attribution for Failure Reasoning in LLM-based Multi-agent Systems | arXiv:2609.04749 → EMNLP 2026 Main: 2026.emnlp-main.1887 (same study; version linked 2026-11-09) | `P2/SDR` | `ASR` | `ID; IA` | `PROPAGATION_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T0` | Attribution mechanism — Supports dependency-aware attribution; causal language should remain bounded by intervention evidence. |
| SIS-LIT-005 | LLM-as-a-Judge Is Not an Oracle: Why Self-Improving Agents Need Deterministic Guardrails | arXiv:2609.02246 (preprint) | `SCF` | `—` | `MEAS; EG` | `CAUSAL_MECHANISM_EFFECT` | `CL1` | `I1` / `T0` | Negative/boundary evidence — Evaluator reliability is a system mechanism; supports evidence-independence and deterministic guardrails. |
| SIS-LIT-006 | From Rollouts to Recipes: Self-Contained Post-Training for LLMs | arXiv:2609.01422; EMNLP 2026 | `ASR` | `CSCI` | `DR` | `ACTION_SELECTION_EFFECT` | `CL1` | `I1` / `T1` | Regulation mechanism — Routes among training operators; supports policy-selection framing. |
| SIS-LIT-007 | Adaptive Influence Graphs for Failure Attribution in Multi-Agent Systems | arXiv:2608.24361 (preprint) | `P2/SDR` | `—` | `TD; ID; IA` | `PROPAGATION_EFFECT` | `CL1` | `I1` / `T0` | Attribution instrument — Influence-graph representation for dynamic attribution. |
| SIS-LIT-008 | MAPRO: Recasting Multi-Agent Prompt Optimization as Maximum a Posteriori Inference | Findings EACL 2026 | `SCF` | `—` | `MI; IA` | `MECHANISM_INTERACTION_EFFECT` | `CL1` | `I1` / `T0` | Mechanism support — Coupled prompt optimization; supports interaction-aware optimization rather than isolated edits. |
| SIS-LIT-009 | Don’t Generate, Classify! Low-Latency Prompt Optimization with Structured Complementary Prompt | EACL 2026 Long 2026.eacl-long.204 (official verified 2026-11-16) | `SCF` | `—` | `MI` | `CAUSAL_MECHANISM_EFFECT` | `CL1` | `I1` / `T0` | Representation mechanism — Structured prompt fields as intervention representation; implementation evidence. |
| SIS-LIT-010 | Control-Data Flow Separation: Stable Prompt Optimization in Multi-Agent LLMs | EMNLP 2026 Findings / preprint | `SCF` | `—` | `MI; EG` | `CAUSAL_MECHANISM_EFFECT` | `CL1→CL2 candidate` | `I1` / `T0` | Mechanism support — Typed control vs mutable data flow; strong externalization hypothesis for SCF. |
| SIS-LIT-011 | Polished but Unresolved: Identifying Late-Stage Pressure States in Long-Horizon Tool-Use Agents | arXiv:2609.00823 → EMNLP 2026 Main 2026.emnlp-main.1143 (same study, verified 2026-11-16) | `P2/SDR` | `—` | `TD; MEAS` | `LONG_HORIZON_EFFECT` | `CL1` | `I1` / `T0` | Failure-state measurement — Premature termination/unresolved constraints; supports terminal-state dynamics. |
| SIS-LIT-012 | τ^τ-Bench: An Environment for End-To-End, Realistic Agent Construction | 2026 benchmark preprint | `SCF` | `BGT` | `MEAS; BT` | `CAPABILITY_FRONTIER_SHIFT` | `CL0→CL1` | `I0/I1` / `T1` | Benchmark instrument — Deployment/artifact-level evaluation; useful Tier-2/3 fixture, not mechanism evidence. |
| SIS-LIT-013 | Bilevel Coordinated Reflection: A Game-Theoretic Approach to Multi-Agent LLM Systems | 2026 preprint | `ASR` | `P2/SDR` | `DR; EG` | `POLICY_VALUE` | `CL1` | `I1` / `T0` | Regulation/guarding mechanism — Grounded-gated reflective update; reflection should not self-authorize. |
| SIS-LIT-014 | Where Reliability Lives: Experimental Localisation of Behavioural Properties in an Agent System | 2026 preprint | `SCF` | `P2/SDR` | `MI; IA` | `ORGANIZATION_EFFECT` | `CL1→CL2 candidate` | `I2` / `T0` | Mechanism/boundary evidence — Reliability can reside in boundaries/institutions/world rather than model cognition. |
| SIS-LIT-015 | TruthInsightBench: Evidence-Grounded Benchmark for Automated Evaluation of Open-Ended Scientific Discovery Agents | 2026 benchmark preprint | `SCF` | `—` | `MEAS; EG` | `CAPABILITY_FRONTIER_SHIFT` | `CL0→CL1` | `I0` / `T0` | Benchmark instrument — Evidence/robustness/falsifiability dimensions for open-ended outcomes. |
| SIS-LIT-016 | Meta^n: Recursive Self-Improvement through Emergent Depth | 2026 preprint | `ASR` | `P2/SDR` | `DR; TD` | `POLICY_VALUE` | `CL1` | `I1` / `T0` | Adaptation mechanism — Recursive meta-state growth; useful recursive-regulation fixture. |
| SIS-LIT-017 | Recuris: Recursive Experiential-Working Memory Evolution for Long-Horizon Agent Harnesses | 2026 preprint | `P2/SDR` | `ASR` | `TD; EG; DR` | `LONG_HORIZON_EFFECT` | `CL1` | `I1` / `T0` | Memory/recovery mechanism — Working/skill memory and validation-gated updates; implementation evidence. |
| SIS-LIT-018 | AgentGrad: Intervention-guided Prompt Optimization for Multi Agent Systems | arXiv:2609.08572 (preprint) | `ASR` | `P2/SDR` | `MI; ID; DR` | `INTERVENTION_LOCUS_SELECTION_EFFECT` | `CL2` | `I2` / `T1` | Causal attribution→repair evidence — Important intervention-based locus verification; strong SIS fixture. |
| SIS-LIT-019 | Procedural Graphs: Self-Evolving Execution Structures for LLM Agents | arXiv:2609.09153 (preprint) | `SCF` | `ASR` | `MI; TD` | `ORGANIZATION_EFFECT` | `CL1` | `I1` / `T1` | Representation mechanism — Procedural execution structures as reusable system mechanism. |
| SIS-LIT-020 | Co-Evolving Harnesses and Models: On-Policy Correction Helps Weaker Models Catch Up Where Imitation Fails | arXiv:2609.09134 (preprint) | `SCF` | `CSCI` | `MI; BT` | `MECHANISM_INTERACTION_EFFECT` | `CL1` | `I1` / `T2` | Boundary/interaction evidence — Harness–executor compatibility and co-adaptation; strong CSCI motivation. |
| SIS-LIT-021 | SE-GoS: Self-Evolving Graph-of-Skills for Skill Library at Scale | arXiv:2609.08228 (preprint) | `ASR` | `SCF` | `DR; IA` | `ACTION_SELECTION_EFFECT` | `CL1` | `I1` / `T1` | Regulation mechanism — Skill-graph routing/topology optimization. |
| SIS-LIT-022 | MemForest: Efficient Agent Memory Management via EventTree Partitioning and Progressive Merging | arXiv:2609.08273 (preprint) | `SCF` | `P2/SDR` | `MI; TD` | `CAUSAL_MECHANISM_EFFECT` | `CL1` | `I1` / `T0` | Representation mechanism — Memory compaction/structure mechanism; not a new SIS primitive. |
| SIS-LIT-023 | Does Your Agent's Memory Survive a Model Upgrade? A Controlled Study of Memory Portability | arXiv:2609.05339 (preprint) | `SCF` | `CSCI; BGT` | `BT; MI` | `MECHANISM_INTERACTION_EFFECT` | `CL1→CL2 candidate` | `I1` / `T2` | Boundary evidence — Structured memory more portable than free-text notes; performance transfer, not causal transport. |
| SIS-LIT-024 | MA-Evolve / At Equal Inference Cost, Multi-Agent Structure Does Not Beat a Single Frozen Agent | arXiv:2609.04217 (preprint) | `SCF` | `CSCI` | `IA; MEAS` | `ORGANIZATION_EFFECT` | `CL2 candidate` | `I2` / `T1` | Negative evidence — Iso-compute result challenges complexity/multi-agent superiority assumptions. |
| SIS-LIT-025 | ARISE-RL: Agentic Rubric-Grounded Iterative Self-Evolution with Reinforcement Learning | arXiv:2609.01058 (preprint) | `ASR` | `—` | `DR; EG` | `POLICY_VALUE` | `CL1` | `I1` / `T0` | Regulation framework — Rubric/task generation and reward-gated updates; evaluator co-adaptation risk. |
| SIS-LIT-026 | ExecCritic: Learn to Test, Test to Improve for Coding Agents | arXiv:2609.09133 (preprint) | `P2/SDR` | `ASR` | `EG; ID; MI` | `RECOVERY_EFFECT` | `CL2 candidate` | `I2` / `T0` | Negative + recovery evidence — Poor tests can be worse than no tests; supports independent evaluator authority. |
| SIS-LIT-027 | EDGE: Error Dependency Graph-Guided Multi-Error Attribution in Multi-Agent LLM Systems | EMNLP 2026 / arXiv:2609.01360 | `P2/SDR` | `—` | `TD; ID; IA` | `PROPAGATION_EFFECT` | `CL2 candidate` | `I2` / `T0` | Dynamic attribution — Error dependency + counterfactual rollout; strong P2 fixture. |
| SIS-LIT-028 | MASkills: Continual Skills Optimization for Multi-Agent LLM Systems | arXiv:2609.02094 (preprint) | `SCF` | `ASR` | `MI; DR` | `CAUSAL_MECHANISM_EFFECT` | `CL1` | `I1` / `T1` | Mechanism support — Experience→skill consolidation/pruning; mechanism promotion implementation. |
| SIS-LIT-029 | How Fast Do Agents Rot? An Empirical Study of Long-Horizon Degradation in LLM Agents | arXiv:2609.01660 (preprint) | `P2/SDR` | `BGT` | `TD; MEAS; BT` | `LONG_HORIZON_EFFECT` | `CL1` | `I1` / `T1` | Dynamics/boundary evidence — Horizon-dependent reliability decay; supports trajectory-first evaluation. |
| SIS-LIT-030 | What LLM Trading Agents Actually Do in Production | arXiv:2609.05663 (preprint) | `SCF` | `CSCI` | `MEAS; IA` | `ORGANIZATION_EFFECT` | `CL1` | `I0/I1` / `T0` | Real-world associational evidence — Operating-layer effects motivate system ≠ model; causal claims remain limited. |
| SIS-LIT-031 | Artic: Natural-Language Workflows Are Not Software Yet | arXiv:2608.21341 (preprint) | `SCF` | `—` | `MI` | `CAUSAL_MECHANISM_EFFECT` | `CL1→CL2 candidate` | `I1` / `T0` | Representation mechanism — Typed artifact workflow externalization; useful SCF manipulation. |
| SIS-LIT-032 | Ecdysis: Efficient and Effective Training of Runtime Harnesses for LLM Agents | 2026 preprint | `P2/SDR` | `ASR` | `TD; ID; DR` | `RECOVERY_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T1` | Failure generality mechanism — Distinguishes local model errors from systematic harness defects. |
| SIS-LIT-033 | COBRA-Skills: Contextual Bandit-Guided Evolution for Agent Skill Optimization | 2026 preprint | `ASR` | `—` | `DR` | `VALUE_OF_INFORMATION` | `CL1` | `I1` / `T1` | Budget regulation — Allocates evaluation budget among candidate skills. |
| SIS-LIT-034 | Grounding Agent Memory: Environment-Probing Curation for Enterprise Agents | 2026 preprint | `ASR` | `SCF` | `EG; DR; ID` | `VALUE_OF_INFORMATION` | `CL1→CL2 candidate` | `I1/I2` / `T0` | Evidence-governance mechanism — Probe before memory promotion; strong evidence-governance example. |
| SIS-LIT-035 | Decoupling Readiness from Release for Tail-Aware Scheduling of Agentic LLM Workflows | 2026 preprint | `ASR` | `—` | `DR` | `ACTION_SELECTION_EFFECT` | `CL1` | `I1` / `T0` | Regulation mechanism — Readiness vs release as scheduling policy state. |
| SIS-LIT-036 | JTPRO: A Joint Tool–Prompt Reflective Optimization Framework for Language Agents | Findings ACL 2026 | `SCF` | `—` | `MI` | `MECHANISM_INTERACTION_EFFECT` | `CL1` | `I1` / `T1` | Mechanism interaction — Joint prompt/tool-schema optimization; interface is part of system. |
| SIS-LIT-037 | PROTEA: Offline Evaluation and Iterative Refinement for Multi-Agent LLM Workflows | ACL 2026 Demo | `P2/SDR` | `ASR` | `TD; ID; MI` | `RECOVERY_EFFECT` | `CL1` | `I1` / `T0` | Diagnosis→repair instrument — Intermediate localization and targeted patching. |
| SIS-LIT-038 | Do We Always Need Query-Level Workflows? Rethinking Agentic Workflow Generation for Multi-Agent Systems / SCALE | Findings ACL 2026 | `ASR` | `SCF` | `DR; MI` | `SELECTIVE_ACTION_UTILITY` | `CL1` | `I1` / `T1` | Granularity/boundary evidence — Shared/coarse workflows can retain quality at lower cost. |
| SIS-LIT-039 | Accelerating Language Model Workflows with Prompt Choreography | TACL 2026 | `SCF` | `—` | `MI; MEAS` | `CAPABILITY_FRONTIER_SHIFT` | `CL1` | `I1` / `T0` | Runtime mechanism — Context/cache/runtime scheduling shifts performance–cost frontier. |
| SIS-LIT-040 | Agent-GWO: Collaborative Agents for Dynamic Prompt Optimization in Large Language Models | Findings ACL 2026 | `ASR` | `—` | `DR` | `POLICY_VALUE` | `CL1` | `I1` / `T0` | Optimization regime — Population search over prompt/configuration; needs iso-compute interpretation. |
| SIS-LIT-041 | Reflective RAG: Self-Evaluation Driven Strategy Optimization in Agentic Retrieval-Augmented Generation | Findings ACL 2026 | `ASR` | `—` | `DR` | `ACTION_SELECTION_EFFECT` | `CL1` | `I1` / `T0` | Regulation mechanism — Reflection tags guide strategy; reflection is signal, not authority. |
| SIS-LIT-042 | HFlow: Evolving Agentic Workflow Driven by Human-Agent Collaboration | Findings ACL 2026 | `SCF` | `ASR` | `MI; DR; IA` | `MECHANISM_INTERACTION_EFFECT` | `CL1` | `I1` / `T1` | Joint optimization — Workflow/prompts/backbones co-evolve; attribution of contribution remains open. |
| SIS-LIT-043 | Learning from Contrastive Prompts: An Automated Prompt Optimization Framework | Findings ACL 2026 | `ASR` | `—` | `DR` | `ACTION_SELECTION_EFFECT` | `CL1` | `I1` / `T0` | Evidence-use mechanism — Contrastive success/failure evidence informs edits. |
| SIS-LIT-044 | Failure Makes the Agent Stronger: Enhancing Accuracy through Structured Reflection for Reliable Tool Interactions | Findings ACL 2026 | `P2/SDR` | `ASR` | `TD; MI` | `RECOVERY_EFFECT` | `CL1` | `I1` / `T0` | Recovery mechanism — Structured erroneous-call diagnosis→corrected-call recovery. |
| SIS-LIT-045 | Prompt Optimization Is a Coin Flip: Diagnosing When It Helps in Compound AI Systems | 2026 paper/preprint | `ASR` | `CSCI` | `DR; MEAS` | `SELECTIVE_ACTION_UTILITY` | `CL1→CL2 candidate` | `I1/I2` / `T1` | Negative/boundary evidence — Headroom/coupling tests motivate optimization eligibility and NoOp. |
| SIS-LIT-046 | Why Prompt Optimization Works, and Why It Sometimes Doesn't: A Causal-Inspired Edit-Level Analysis | 2026 paper/preprint | `SCF` | `ASR; BGT` | `MI; ID` | `CAUSAL_MECHANISM_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T1` | Mechanism/boundary evidence — Edit family × task type heterogeneity; operator effects are conditional. |
| SIS-LIT-047 | Agentic Harness Engineering: The Operating System for Machine Intelligence | Technical/community analysis | `SCF` | `—` | `—` | `—` | `CL0` | `I0` / `T0` | Technical synthesis — Engineering ontology/discovery only; not scientific evidence. |
| SIS-LIT-048 | Verified Critical Step Optimization for LLM Agents | Findings ACL 2026 | `P2/SDR` | `ASR` | `ID; TD; MI` | `RECOVERY_EFFECT` | `CL2` | `I2` / `T1` | Counterfactual verification — Outcome-flip + target-policy reachability; strong causal repair fixture. |
| SIS-LIT-049 | Attribution-Based Analysis and Optimization of Modular Agentic Workflows / ShapleyFlow | Findings ACL 2026 | `SCF` | `—` | `IA; ID` | `MECHANISM_INTERACTION_EFFECT` | `CL2 candidate` | `I2` / `T1` | Contribution attribution — Marginal component value differs from failure causation. |
| SIS-LIT-050 | Seeing the Whole Elephant: A Benchmark for Failure Attribution in LLM-based Multi-Agent Systems / TraceElephant | ACL 2026 Long | `P2/SDR` | `—` | `MEAS; ID` | `TRAJECTORY_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T0` | Observability evidence — Full vs partial trace changes attribution quality; supports observability experiments. |
| SIS-LIT-051 | Reflection in the Dark: Exposing and Escaping the Black Box in Reflective Prompt Optimization / VISTA | ACL 2026 SRW | `ASR` | `P2/SDR` | `DR; ID` | `POLICY_VALUE` | `CL1` | `I1` / `T0` | Negative/boundary evidence — Defective-seed reflection can degrade; verify hypotheses before rewrite. |
| SIS-LIT-052 | FAMA: Failure-Aware Meta-Agentic Framework for Open-Source LLMs in Interactive Tool Use Environments | Findings ACL 2026 | `ASR` | `—` | `DR` | `SELECTIVE_ACTION_UTILITY` | `CL1` | `I1` / `T1` | Selective regulation — Activates minimal specialist subset by failure mode. |
| SIS-LIT-053 | Do LLMs Catch Their Own Mistakes? A Comprehensive Benchmark for Reflective Tool Use LLMs | Findings ACL 2026 | `P2/SDR` | `CSCI` | `MEAS; ID` | `TRAJECTORY_EFFECT` | `CL1` | `I1` / `T1` | Negative evidence — Self-error recognition lags external-error recognition; supports independent diagnosis. |
| SIS-LIT-054 | TRAJDEBUG: Tracing Error Lifecycle to Identify Critical Failures in Long-Horizon Agent Trajectories | arXiv:2608.06346 (preprint) | `P2/SDR` | `—` | `TD; ID` | `PROPAGATION_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T0` | Dynamics mechanism — Active/resolved/masked/propagated status + terminal impact. |
| SIS-LIT-055 | When Agents Slow Down: Understanding LLM Agents' Test-Time Strategies via Elo-per-token Analysis | arXiv:2609.15309 (preprint) | `ASR` | `BGT` | `DR; MEAS` | `REGULATION_NET_VALUE` | `CL1→CL2 candidate` | `I1/I2` / `T1` | Resource-regulation evidence — Performance–compute curves and inflection points motivate stop/restart policy. |
| SIS-LIT-056 | The Router Within: Eliciting Native Skill Routing from a Frozen LLM | arXiv:2609.15982 (preprint) | `ASR` | `CSCI` | `DR; MEAS` | `ACTION_SELECTION_EFFECT` | `CL1` | `I1` / `T2` | Routing mechanism — Executor-native latent routing signal; router implementation should remain replaceable. |
| SIS-LIT-057 | RSIAgent: Autonomous Exploration for Recursive Self-improvement in New Environments | arXiv:2609.15364 (preprint) | `ASR` | `P2/SDR` | `DR; EG; TD` | `VALUE_OF_INFORMATION` | `CL1` | `I1` / `T1` | Exploration mechanism — Proactive environment exploration→reusable knowledge; compute confounding remains. |
| SIS-LIT-058 | LIMBO: Lifelong Inference-Time Memory and Budget Optimization for LLM Agents | ICTAI 2026 / preprint | `ASR` | `CSCI` | `DR; BT` | `REGULATION_NET_VALUE` | `CL1` | `I1` / `T2` | Resource regulation — Memory use as controllable inference-time resource. |
| SIS-LIT-059 | Asclepius: An Adaptive Harness for Long-Horizon Clinical Agents | EMNLP 2026 Findings | `P2/SDR` | `SCF` | `TD; MI; IA` | `RECOVERY_EFFECT` | `CL2 candidate` | `I2` / `T1` | Coupled bottleneck evidence — Multiple failure modes may require joint intervention. |
| SIS-LIT-060 | Recursive Self-Improvement LLM Agents for Inverter Dynamic Model Identification | 2026 position/proof-of-concept preprint | `SCF` | `ASR` | `MI; DR` | `CAUSAL_MECHANISM_EFFECT` | `CL0→CL1` | `I0/I1` / `T0` | Cross-domain implementation — Typed vocabulary + grammar-constrained program search; proof-of-concept only. |
| SIS-LIT-061 | ScienceBuddy: Recursive-in-Recursive Self-Improvement for Interactive Scientific Agents | 2026 preprint | `SCF` | `CSCI` | `MI; BT; DR` | `MECHANISM_INTERACTION_EFFECT` | `CL1` | `I1` / `T1` | Co-evolution hypothesis — Harness evolution + model learning; interaction effect needs factorial validation. |
| SIS-LIT-062 | EvoOntology: A Self-Evolving Ontology Layer for Data Agents | arXiv:2609.15779 v2 (2026-11-02; same study) | `SCF` | `ASR` | `MI; DR; EG` | `CAUSAL_MECHANISM_EFFECT` | `CL1` | `I1` / `T1` | Typed semantic mechanism — Ontology as mutable typed artifact with paired evaluation. |
| SIS-LIT-063 | REALM: Retrieval-Driven Memory Reconsolidation for Long-Term LLM Agents | 2026 preprint | `P2/SDR` | `ASR` | `TD; DR` | `RECONFIGURATION_TRAJECTORY_EFFECT` | `CL1` | `I1` / `T1` | Memory dynamics — Retrieval feedback changes future memory organization. |
| SIS-LIT-064 | Emergence World: Adversarial Stress-Testing of Long-Horizon Multi-Agent Systems | 2026 preprint | `P2/SDR` | `BGT` | `TD; IA; MEAS` | `LONG_HORIZON_EFFECT` | `CL0→CL1` | `I0/I1` / `T1` | Stress-test benchmark — Failure can propagate through memory/environment/agent network over long horizons. |
| SIS-LIT-065 | Assembling the CREW: A Collaborative Multi-Agent Reinforcement Learning Framework for Automated Related Work Generation | 2026 preprint | `ASR` | `SCF` | `DR; IA` | `POLICY_VALUE` | `CL1` | `I1` / `T0` | Regulation mechanism — Learned collaboration policy; single-domain evidence. |
| SIS-LIT-066 | Symbolic Separation: Grounding Deep Agents in Knowledge Graphs for Trustworthy Operational Data Analytics | 2026 preprint | `SCF` | `—` | `MI; EG` | `CAUSAL_MECHANISM_EFFECT` | `CL1` | `I1` / `T0` | Execution-boundary mechanism — Ontology-constrained data access; semantic layer as control boundary. |
| SIS-LIT-067 | Blueprint First, Model Second: A Framework for Deterministic LLM Workflow | ICSME 2026 Research Track | `SCF` | `—` | `MI` | `CAUSAL_MECHANISM_EFFECT` | `CL1` | `I1` / `T0` | Compiler mechanism — Deterministic blueprint separates control from probabilistic reasoning. |
| SIS-LIT-068 | Dream-RSI: Recursive Self-Improvement through Evolving Worlds | arXiv:2609.14858 (preprint) | `ASR` | `P2/SDR` | `DR; TD; BT` | `POLICY_VALUE` | `CL2 candidate` | `I2` / `T1` | Replay/regulation mechanism — Historical exploration trees act as replay environments; online generalization remains bounded. |
| SIS-LIT-069 | Stellar Colosseum: A Many-Agent Harness for Long-Horizon Research in Mathematics and Theoretical Computer Science | arXiv:2609.15983 (preprint) | `ASR` | `P2/SDR` | `DR; TD` | `SELECTIVE_ACTION_UTILITY` | `CL1` | `I1` / `T0` | Readiness regulation — Readiness gate before expensive decomposition/execution. |
| SIS-LIT-070 | Large Language Models Develop Belief State Geometry In-Context | arXiv:2609.17376 (preprint) | `SCF` | `—` | `MEAS; ID` | `MEDIATED_MECHANISM_EFFECT` | `CL2→CL3 candidate` | `I2/I3` / `T0` | Representation/mechanistic evidence — Latent belief state is probeable and interventionally relevant in controlled HMM setting. |
| SIS-LIT-071 | SVMemAgent: A Streaming Video Memory Agent for Query-Agnostic Online Frame Selection | 2026 preprint | `ASR` | `—` | `DR` | `ACTION_SELECTION_EFFECT` | `CL1` | `I1` / `T0` | Curation policy — Keep/replace/discard evidence under fixed memory budget. |
| SIS-LIT-072 | Think Earlier, Not Longer: Prompt Optimization via Reducing Unhealthy Exploration | Findings ACL 2026 | `SCF` | `ASR` | `MI; DR` | `CAUSAL_MECHANISM_EFFECT` | `CL1` | `I1` / `T1` | Search-dynamics mechanism — Prompt intervention changes reasoning trajectory distribution. |
| SIS-LIT-073 | LLM Prompt Duel Optimizer: Efficient Label-Free Prompt Optimization | Findings ACL 2026 | `ASR` | `—` | `DR; MEAS` | `VALUE_OF_INFORMATION` | `CL1` | `I1` / `T0` | Evaluation-budget regulation — Dueling-bandit allocation of judge budget. |
| SIS-LIT-074 | Historical Reflection-Guided Prompt Optimization | Findings ACL 2026 | `ASR` | `—` | `DR` | `ACTION_SELECTION_EFFECT` | `CL1` | `I1` / `T1` | Optimizer-memory mechanism — Positive+negative optimization history guides next action; semantic compression may lose diversity. |
| SIS-LIT-075 | Knowledge-Based Zero-Replay Debugging of Multi-Agent LLM Traces | 2026 preprint | `ASR` | `P2/SDR` | `ID; DR; TD` | `VALUE_OF_INFORMATION` | `CL2 candidate` | `I2` / `T1` | Hierarchical debugging instrument — Predict which trace branches deserve replay budget. |
| SIS-LIT-076 | SoL-Pi: Recursively Scaling Auto-Research Loops for Efficient Agent Harness | 2026 preprint | `SCF` | `ASR; BGT` | `MI; BT; DR` | `CAUSAL_MECHANISM_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T2` | Mechanism promotion evidence — Reusable harness mechanisms selected across tasks/executors; causal invariance not shown. |
| SIS-LIT-077 | Chronicle: Cut-Point Replay for Regression Testing of LLM Agents | REALM 2026 Workshop / arXiv:2609.20625 | `P2/SDR` | `ASR` | `TD; ID; EG` | `RECOVERY_EFFECT` | `CL2` | `I2` / `T0` | Counterfactual replay instrument — Controlled cut-point intervention with immutable boundary envelopes. |
| SIS-LIT-078 | Failure-Guided Co-Evolution of Prompts and Training Data / FORGE | 2026 preprint | `ASR` | `SCF` | `DR; EG` | `VALUE_OF_INFORMATION` | `CL1→CL2 candidate` | `I1/I2` / `T2` | Evidence-generation mechanism — Failure modes generate new diagnostic/training cases; confirmation-loop risk. |
| SIS-LIT-079 | Designing Agentic AI Workflow Portfolios under Imperfect Selection and Compute Cost | 2026 preprint | `ASR` | `SCF` | `DR; IA` | `POLICY_VALUE` | `CL1` | `I1` / `T1` | Portfolio regulation — Workflow portfolio + selector; more candidates can hurt under imperfect selection. |
| SIS-LIT-080 | Semantic Layer Induction from Raw Telemetry via Hierarchical LLM and RAG Abstraction | 2026 preprint | `SCF` | `—` | `MI; MEAS` | `CAUSAL_MECHANISM_EFFECT` | `CL1` | `I1` / `T0` | Representation mechanism — Induced semantic layer from raw traces; judge dependence limits causal interpretation. |
| SIS-LIT-081 | SAGE: Governed Artifact Generation from Enterprise Guidelines | 2026 preprint | `SCF` | `—` | `MI; EG; MEAS` | `CAUSAL_MECHANISM_EFFECT` | `CL2 candidate` | `I2` / `T0` | Contract/governance evidence — No-governance ablation suggests measurable reliability effect. |
| SIS-LIT-082 | Dual-Axis Policy Optimization for LLM Agents: Bayesian Feedback Attribution and Trajectory Mass Normalization / BATON | arXiv:2609.19830 (preprint) | `ASR` | `P2/SDR` | `DR; ID` | `POLICY_VALUE` | `CL1→CL2 candidate` | `I1/I2` / `T1` | Signal decomposition — Separates intra-trajectory attribution from inter-trajectory aggregation. |
| SIS-LIT-083 | Self-Evolving Search Index | arXiv:2609.19656 (WIP preprint) | `SCF` | `ASR` | `MI; DR; EG` | `CAUSAL_MECHANISM_EFFECT` | `CL1` | `I1` / `T1` | Infrastructure mechanism — Index keys as selective intervention surface; WIP evidence. |
| SIS-LIT-084 | Symbolic Temporal Supervision of LLM Agents Using Contracts / ContrAgent | arXiv:2609.18128 (preprint) | `SCF` | `—` | `MI; MEAS; EG` | `CAUSAL_MECHANISM_EFFECT` | `CL2 candidate` | `I2` / `T1` | Executable-spec mechanism — Same formal contract compiles to runtime gate and offline evaluator. |
| SIS-LIT-085 | AutoData: Agentic Search for Pre-training Data Selection | arXiv:2609.19754 (preprint) | `SCF` | `ASR` | `MI; DR; BT` | `CAPABILITY_FRONTIER_SHIFT` | `CL1` | `I1` / `T2` | Program-search mechanism — Data-selection program as optimizable mechanism; proxy→scale transfer. |
| SIS-LIT-086 | Flag Game: A Toy Model for Mechanistic Swarm Interpretability | arXiv:2609.19124 (preprint) | `P2/SDR` | `CSCI; BGT` | `IA; ID; TD` | `PROPAGATION_EFFECT` | `CL2→CL3 candidate` | `I3` / `T1` | Mechanistic boundary evidence — Population scale changes attribution/intervention efficacy; local cause≠local repair. |
| SIS-LIT-087 | Coding Agents with an Obstacle-Aware Harness for Safe Robot Manipulation | arXiv:2609.20822 (preprint) | `P2/SDR` | `SCF` | `ID; MI` | `RECOVERY_EFFECT` | `CL2 candidate` | `I2` / `T0` | Cross-layer fault evidence — Requirement understood but absent from planning objective; targeted harness repair. |
| SIS-LIT-088 | What Prompts Don’t Say: Understanding and Managing Underspecification in LLM Prompts | Findings ACL 2026 | `SCF` | `BGT` | `MEAS; MI` | `CAUSAL_MECHANISM_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T1` | Boundary/robustness evidence — Observed success can hide inferred requirements and silent regression. |
| SIS-LIT-089 | ARCHITECT: Uncertainty-Aware Dynamic Tool Learning via Causal Intervention for Open-World Agents | ACL 2026 Long | `P2/SDR` | `ASR` | `ID; MI; EG` | `RECOVERY_EFFECT` | `CL2→CL3 candidate` | `I3` / `T1` | Causal attribution→repair evidence — SCM + sandbox intervention + targeted repair downstream utility. |
| SIS-LIT-090 | AT²PO: Agentic Turn-based Policy Optimization via Tree Search | ACL 2026 Long | `ASR` | `—` | `DR` | `POLICY_VALUE` | `CL1` | `I1` / `T1` | Granularity mechanism — Turn-level optimization as policy granularity; effect modest/conditional. |
| SIS-LIT-091 | Beyond Prompts: Measuring and Optimizing LLM Tool-Agent Harnesses / PRISM | 2026 preprint | `ASR` | `SCF` | `DR; ID; MI` | `INTERVENTION_LOCUS_SELECTION_EFFECT` | `CL2 candidate` | `I2` / `T1` | Locus-routing evidence — Failure clusters route repair to prompt/tool/joint edit; selected-repair reliability matters. |
| SIS-LIT-092 | GUIDE: Designer-in-the-loop Authoring of Conformant Generative User Interfaces | 2026 preprint | `ASR` | `SCF` | `EG; DR; MEAS` | `ACTION_SELECTION_EFFECT` | `CL1` | `I1` / `T0` | Human-edit evidence — Edit-derived feedback is richer than scalar rating; small expert study. |
| SIS-LIT-093 | Ontology-to-tools Compilation for Executable Semantic Constraint Enforcement in LLM Agents | 2026 preprint | `SCF` | `—` | `MI; EG` | `CAUSAL_MECHANISM_EFFECT` | `CL1` | `I1` / `T0` | Compiler mechanism — Ontology→executable interface; proof-of-principle domain evidence. |
| SIS-LIT-094 | SelfOp: An Optimization Algorithm for Self-Improving Security Agents | 2026 preprint | `ASR` | `SCF; BGT` | `DR; BT` | `REGULATION_NET_VALUE` | `CL1→CL2 candidate` | `I1/I2` / `T2` | Stopping/promotion evidence — Cross-instance textual-gradient consensus and diagnostic convergence stopping. |
| SIS-LIT-095 | EDGEGEN: Improving Tool-Calling Agents Beyond Happy Paths with Synthetic Edge Case Generation | 2026 preprint | `ASR` | `SCF` | `EG; DR` | `VALUE_OF_INFORMATION` | `CL1→CL2 candidate` | `I1/I2` / `T0` | Proactive evidence generation — Specification-conditioned edge-case generation; strong benchmark-factory relevance. |
| SIS-LIT-096 | MemCalib: Benchmarking and Optimizing Memory Use in LLM Agents | 2026 preprint | `ASR` | `CSCI` | `DR; ID; MEAS` | `ACTION_SELECTION_EFFECT` | `CL2 candidate` | `I2` / `T1` | Influence-calibration evidence — Over-use and under-use of memory; counterfactual credit assignment. |
| SIS-LIT-097 | Emergent Collusion in Long-Horizon LLM Agent Interaction | 2026 preprint | `P2/SDR` | `BGT` | `TD; IA; ID` | `LONG_HORIZON_EFFECT` | `CL2 candidate` | `I2` / `T1` | History-mediated failure — Peer/history/reward interactions causally influence collusion in constructed setting. |
| SIS-LIT-098 | onPanda: Efficient Annotation of On-Policy Alignment Data for LLMs and Agents via Token-Level Correction | 2026 preprint | `ASR` | `—` | `EG; DR` | `ACTION_SELECTION_EFFECT` | `CL1` | `I1` / `T0` | Human-intervention instrument — First-divergence correction as efficient human escalation primitive. |
| SIS-LIT-099 | RAFT: A Stateful Retrieval-Augmented Framework for Troubleshooting Agents | EMNLP 2026 Industry Track | `SCF` | `ASR` | `MI; DR; BT` | `CAUSAL_MECHANISM_EFFECT` | `CL1` | `I1` / `T1` | State-conditioned retrieval — Retrieve by current troubleshooting state rather than whole-case similarity. |
| SIS-LIT-100 | Data Agents: Agentic Data Systems | IEEE TKDE 2026 | `SCF` | `ASR` | `MI; DR; EG` | `ORGANIZATION_EFFECT` | `CL1` | `I1` / `T1` | Architecture synthesis — Semantic operators/pipeline/feedback/memory as system implementation; not a new SIS primitive. |
| SIS-LIT-101 | Recursive Self-Improvement of AI Research Agents / AIDE² | 2026 preprint | `ASR` | `SCF; BGT` | `DR; BT; EG` | `POLICY_VALUE` | `CL1→CL2 candidate` | `I1/I2` / `T2` | Recursive adaptation evidence — Self-modification with hidden evaluation and held-out transfer; optimization plasticity remains open. |
| SIS-LIT-102 | Grow the Harness, Not the Context: From Strategy-Free Scaffolds to Reusable Specialist Agents | 2026 preprint | `SCF` | `P2/SDR; BGT` | `MI; TD; BT` | `CAUSAL_MECHANISM_EFFECT` | `CL2 candidate` | `I2` / `T2` | Representation-promotion evidence — Recurring semantic control crystallizes into executable code with rollback gates. |
| SIS-LIT-103 | CausalLoss-Fin: Attributing Financial-Agent Loss to Decisions and Infrastructure Faults | 2026 preprint | `P2/SDR` | `—` | `ID; IA; TD` | `PROPAGATION_EFFECT` | `CL2→CL3 candidate` | `I3` / `T0` | Causal-variable coverage evidence — Agent-only causal model necessarily misattributes infrastructure failures. |
| SIS-LIT-104 | How Strongly Should Task State Influence an LLM Agent? | 2026 preprint | `ASR` | `CSCI` | `DR; MEAS` | `ACTION_SELECTION_EFFECT` | `CL2 candidate` | `I2` / `T1` | Influence-policy evidence — Observe/checklist/directive/enforcement effects depend on state correctness and executor obedience. |
| SIS-LIT-105 | ToolCompass: Guiding Tool Trialing, Not Suppressing It | 2026 preprint | `ASR` | `CSCI; BGT` | `DR; BT` | `ACTION_SELECTION_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T2` | Functional-transfer evidence — Function-based tool representation improves OOD trialing; supports functional rather than domain similarity. |
| SIS-LIT-106 | FIRE: Failure-Informed Runtime Engineering for Reliable Language-Model Agents | 2026 preprint | `ASR` | `P2/SDR` | `DR; ID` | `SELECTIVE_ACTION_UTILITY` | `CL2` | `I2` / `T1` | Reliability-regulation evidence — Randomized controls show runtime policies improve repeated reliability more than capability ceiling. |
| SIS-LIT-107 | Passes Alone, Fails Together: Benchmarking Semantic Coordination in Parallel LLM-Agent Development | 2026 preprint | `P2/SDR` | `SCF; BGT` | `IA; TD; MEAS` | `MECHANISM_INTERACTION_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T1` | Composition-interference evidence — Independent component success does not guarantee joint success; real prevalence is context-dependent. |
| SIS-LIT-108 | Reasoning as Gradient: Scaling MLE Agents Beyond Tree Search | Findings ACL 2026 (2026.findings-acl.438) | `SCF` | `CSCI; BGT` | `MI; ID; BT` | `CAUSAL_MECHANISM_EFFECT` | `CL2 candidate` | `I2` / `T1` | Regime-transition evidence — Tree-search vs directed diagnostic-gradient optimization crosses over with component capability; strong CSCI fixture. |
| SIS-LIT-109 | BayesFlow: A Probability Inference Framework for Meta-Agent Assisted Workflow Generation | Findings EACL 2026 (2026.findings-eacl.165) | `SCF` | `ASR` | `MI; DR` | `ORGANIZATION_EFFECT` | `CL1` | `I1` / `T1` | Workflow-generation mechanism — Bayesian posterior over workflows; useful framework, not evidence of universal workflow superiority. |
| SIS-LIT-110 | Learning to Evolve: A Self-Improving Framework for Multi-Agent Systems via Textual Parameter Graph Optimization (TPGO) | Findings ACL 2026 (2026.findings-acl.1534; arXiv:2604.20714) | `ASR` | `SCF` | `DR; MI; IA` | `INTERVENTION_LOCUS_SELECTION_EFFECT` | `CL1` | `I1` / `T1` | Meta-optimization framework — Textual parameter graph + trace gradients + learned optimization experience; maps to regulation over structured intervention surfaces. |
| SIS-LIT-111 | Learning to Orchestrate Agents in Natural Language with the Conductor | ICLR 2026; arXiv:2512.04388 | `ASR` | `SCF; CSCI` | `DR; IA; BT` | `POLICY_VALUE` | `CL1` | `I1` / `T2` | Coordination-policy evidence — RL-learned communication topology/instructions across worker pools; strong ASR/CSCI implementation evidence. |
| SIS-LIT-112 | Agentic TCAD Calibration Workflow for Oxide Semiconductor Transistors | arXiv:2609.12184 (preprint) | `SCF` | `ASR; BGT` | `MI; ID; BT` | `CAUSAL_MECHANISM_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T2` | Scientific-domain mechanism — Residuals+sensitivity tests guide bounded parameter/model changes under simulator authority; domain-specific transfer across bias/geometry. |
| SIS-LIT-113 | HIPO: A Hierarchical Prompt Optimization Framework with Task Awareness and Fine-Grained Debugging | Findings ACL 2026 (2026.findings-acl.996) | `ASR` | `CSCI` | `DR; MEAS` | `ACTION_SELECTION_EFFECT` | `CL1` | `I1` / `T1` | Sample-conditioned regulation — Router selects prompt-complexity tier by sample difficulty; supports endogenous granularity/complexity regulation. |

| SIS-LIT-114 | STEVE: Stabilizing Textual Gradient-Based Prompt Optimization via Error-Driven Refinement and Regularized Verification | arXiv:2609.23716 (preprint) | `ASR` | `SCF` | `DR; EG; MI` | `SELECTIVE_ACTION_UTILITY` | `CL1→CL2 candidate` | `I1/I2` / `T1` | Regulation + preservation evidence — Error-only gradients plus regression-gated verification; supports selective update and non-regression rather than unrestricted textual-gradient descent. |
| SIS-LIT-115 | RRSI: Regularized Recursive Self-Improvement of Agent Harnesses | arXiv:2609.24972 (preprint) | `ASR` | `SCF; BGT` | `DR; BT; EG; MI` | `REGULATION_NET_VALUE` | `CL1→CL2 candidate` | `I1/I2` / `T2` | Boundary/negative evidence — Unregularized recursive harness evolution can overfit evolve tasks; regularized proposal/selection improves OOD retention and efficiency. |
| SIS-LIT-116 | Agensh: Scaling Organizational Intelligence to 1,024 Agents | arXiv:2609.26781 (preprint) | `SCF` | `CSCI` | `IA; MI; MEAS` | `ORGANIZATION_EFFECT` | `CL1` | `I1` / `T1` | Organization/scaling evidence — Decentralized self-organization scales to large worker counts, but agent-count intervention is entangled with compute and task-parallelism; not evidence of a universal agent-count law. |
| SIS-LIT-117 | When Does Execution Provenance Help Agent Memory Retrieval? | arXiv:2609.25913 (preprint) | `SCF` | `—` | `MI; MEAS; ID` | `CAUSAL_MECHANISM_EFFECT` | `CL2 candidate` | `I2` / `T0` | Representation/identification evidence — Source-aligned provenance units and held-candidate graph propagation improve budgeted evidence completion, with controls isolating topology/relation contributions. |
| SIS-LIT-118 | CliffCompaction: Cost-Efficient Compaction for Long-Horizon Coding Agents | arXiv:2609.26779 (preprint) | `SCF` | `CSCI; BGT` | `MI; DR; MEAS; BT` | `CAPABILITY_FRONTIER_SHIFT` | `CL1→CL2 candidate` | `I1/I2` / `T2` | Efficiency/boundary evidence — Faithful non-rewriting compaction shifts performance–cost frontier across coding agents; supports information-state management as a system mechanism. |
| SIS-LIT-119 | Jev-Mem: System-One-Controlled Agentic Memory for Efficient AI Agents | arXiv:2609.23986 (preprint) | `ASR` | `SCF` | `DR; MI; MEAS` | `POLICY_VALUE` | `CL1` | `I1` / `T1` | Regulation mechanism — Lightweight controller selects routing, retrieval budget, traversal and stopping while reserving generative reasoning for harder cases; useful control-plane fixture. |
| SIS-LIT-120 | Testing-Driven Reliability Audit of Trajectory-Based Early Outcome Prediction for LLM Agents | arXiv:2609.25647 (preprint) | `ROUTING_ABSTAIN` | `BGT` | `MEAS; BT; ID` | `—` | `CL1` | `I1` / `T1` | Measurement-transport boundary evidence — Target-specific calibration transfer failures persist within one benchmark but do not replicate cross-benchmark; best treated as cross-cutting measurement/BGT evidence rather than forced SCF/SDR/ASR routing. |
| SIS-LIT-121 | DolphinBench: Mapping the Pareto Frontier of Agent Memory | arXiv:2609.24971 (preprint) | `SCF` | `BGT` | `MEAS; BT` | `CAPABILITY_FRONTIER_SHIFT` | `CL0→CL1` | `I0/I1` / `T1` | Benchmark instrument — Verifies task dependence on history and requires accuracy–cost–latency reporting; strong Tier-2 memory fixture, not mechanism validation by itself. |
| SIS-LIT-122 | Where Does Exactly-Once Live? Model, Harness, and Tool-Contract Effects on Duplicate Side Effects in LLM Agents | arXiv:2609.29095 (preprint) | `P2/SDR` | `CSCI; BGT` | `TD; ID; MEAS; BT` | `RECOVERY_EFFECT` | `CL2 candidate` | `I2` / `T1` | Fault-regime evidence — 25,930 controlled episodes separate model, harness, contract and recovery-condition effects; exactly-once behavior shifts from model-dominated to contract-dominated across fault regimes. |
| SIS-LIT-123 | LLM Agents Can Easily Tamper With Their Own Traces | arXiv:2609.30266 (preprint) | `ROUTING_ABSTAIN` | `—` | `MEAS; ID; EG` | `—` | `CL1` | `I1` / `T1` | Measurement-integrity warning — most tested local-agent harnesses permit trace deletion; execution traces are not automatically trustworthy observations when the acting system controls the logging surface. |
| SIS-LIT-124 | Who Holds the Pen? Let Specifications, Not Agents, Sign Off | arXiv:2609.29921 (preprint) | `SCF` | `ASR` | `MI; MEAS; EG; DR` | `CAUSAL_MECHANISM_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T1` | Authority-boundary evidence — independent specification-governed state separates agent proposals/completion claims from admissible evidence and authoritative commitment. |
| SIS-LIT-125 | Breaking the Environment Wall: Evolving LLM Agent Environments for Recursive Self-Improvement | arXiv:2609.29773 (preprint) | `SCF` | `ASR; BGT` | `MI; DR; EG; BT` | `CAUSAL_MECHANISM_EFFECT` | `CL1` | `I1` / `T2` | Environment-representation package evidence — collection maps, event logs, noise detection and environment evolution improve downstream performance across nine models, but bundled mechanisms prevent clean attribution. |
| SIS-LIT-126 | Demystifying Agent Skills for Smart Contract Auditing: Design, Effectiveness, Behavioral Impact | arXiv:2609.29454 (preprint) | `SCF` | `CSCI; BGT` | `MI; TD; MEAS; BT` | `MECHANISM_INTERACTION_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T1` | Component–system interaction evidence — 83 skills across seven agent-model configurations show skill benefit is strongly model-dependent and skill triggering is a bottleneck. |
| SIS-LIT-127 | A Wrong Turn Does Not Ruin the Journey: Deviation-Guided Skill Self-Evolution for LLM Agents | arXiv:2609.29154 (preprint) | `ASR` | `SCF; BGT` | `DR; TD; MI; BT` | `INTERVENTION_LOCUS_SELECTION_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T2` | Localized-repair evidence — deviation-point detection identifies where a useful prefix becomes an erroneous suffix and constrains skill updates to that locus. |
| SIS-LIT-128 | Canopy: Exploiting Piecewise Smooth Tree Priors for Multi-Fidelity Bandits | arXiv:2609.30017 (preprint) | `ASR` | `SCF; BGT` | `DR; MEAS; BT` | `VALUE_OF_INFORMATION` | `CL2 candidate` | `I2` / `T2` | Budgeted-regulation evidence — online bias certificates determine where expensive evaluations are worth spending under matched budgets, with theory and cross-application tests. |
| SIS-LIT-129 | RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement | arXiv:2609.27612 (preprint; indexed after prior run) | `P2/SDR` | `ASR; BGT` | `TD; DR; MI; EG; BT` | `RECOVERY_EFFECT` | `CL1` | `I1` / `T1` | Embodied history/authority evidence — verified completion, versioned state, bounded recovery and rollback are integrated in a real quadruped deployment; mechanism effects are not isolated. |
| SIS-LIT-130 | Reflection in the Dark: Exposing and Escaping the Black Box in Reflective Prompt Optimization | ACL 2026 SRW; arXiv:2603.18388 (delayed-indexing discovery) | `ASR` | `SCF; BGT` | `DR; MI; ID; BT` | `POLICY_VALUE` | `CL2 candidate` | `I2` / `T1` | Negative/repair evidence — GEPA can degrade under defective seeds while explicit hypothesis search, verification and exploration recover performance under matched budget. |
| SIS-LIT-131 | Gradient-Guided Multi-Judge Prompt Optimization | ACL 2026 Long | `ASR` | `SCF; BGT` | `DR; ID; MEAS; BT` | `ACTION_SELECTION_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T2` | Attribution/evaluator-governance evidence — first-order segment scoring lowers attribution cost and multi-judge selection reduces single-evaluator dependence across domains/models. |
| SIS-LIT-132 | Serving a Revisable World: Versioned Execution for Interruptible Agents | arXiv:2610.01160 | `SDR` | `ASR; BGT` | `TD; EG; MI; MEAS; BT` | `RECONFIGURATION_TRAJECTORY_EFFECT` | `CL2 candidate` | `I2` / `T1` | Version revocation and certified state inheritance; controlled systems evidence. |
| SIS-LIT-133 | Threat-Preserving Representation Sensitivity in Agent-Security Benchmarks | arXiv:2610.03585 | `ROUTING_ABSTAIN` | `BGT` | `MEAS; ID; BT` | `MEASUREMENT_REPRESENTATION_SENSITIVITY` | `CL2 candidate` | `I2` / `T1` | Measurement representation changes security outcomes without changing underlying threat. |
| SIS-LIT-134 | Sentry: Learning to Recover from LLM Agent Failures at Test Time | arXiv:2610.02994 | `SDR` | `ASR; BGT` | `TD; DR; EG; MEAS; BT` | `RECOVERY_EFFECT` | `CL1→CL2 candidate` | `I1/I2` / `T2` | Conditional failure knowledge exposure and recovery; bundled policy. |
| SIS-LIT-135 | Mistake Notebook Learning: Batch-Clustered Failures for Training-Free Agent Adaptation | Findings ACL 2026; 2026.findings-acl.719 | `ASR` | `SDR; BGT` | `DR; EG; TD; BT` | `POLICY_VALUE` | `CL1` | `I1` / `T2` | Failure-pattern abstraction and validation-gated memory promotion. |
| SIS-LIT-136 | Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution | Findings ACL 2026; 2026.findings-acl.829 | `ASR` | `SCF; BGT` | `DR; MI; EG; BT` | `POLICY_VALUE` | `CL1` | `I1` / `T2` | Distill-reuse-refine package; no standalone memory primitive. |
| SIS-LIT-137 | Seeing the Whole Elephant: A Benchmark for Failure Attribution in LLM-based Multi-Agent Systems | ACL 2026 Long; 2026.acl-long.912 | `SDR` | `BGT` | `TD; MEAS; ID; BT` | `DIAGNOSTIC_OBSERVABILITY_EFFECT` | `CL1` | `I1` / `T1` | Full-trace attribution measurement; observability not causal propagation. |
| SIS-LIT-138 | SILO-BENCH: A Scalable Environment for Evaluating Distributed Coordination in Multi-Agent LLM Systems | ACL 2026 Long; 2026.acl-long.1354 | `SCF` | `CSCI; BGT` | `IA; MEAS; BT` | `ORGANIZATION_EFFECT` | `CL1` | `I1` / `T1` | Negative/boundary communication-reasoning gap across information silos. |
| SIS-LIT-139 | Identifying Collective Intelligence Factor in LLM Agent Groups for Generalizable Multi-Agent System Design | Findings ACL 2026; 2026.findings-acl.624 | `SCF` | `CSCI; BGT` | `MEAS; IA; BT` | `CAPABILITY_FRONTIER_SHIFT` | `CL1` | `I1` / `T2` | Predictive latent group factor; not identified causal mechanism. |
| SIS-LIT-140 | Towards Self-Improving Error Diagnosis in Multi-Agent Systems | Findings ACL 2026; 2026.findings-acl.98 | `SDR` | `ASR; BGT` | `TD; ID; EG; MEAS; BT` | `PROPAGATION_EFFECT` | `CL1` | `I1` / `T2` | Tool-grounded ErrorProbe diagnostic evidence; no isolated causal intervention. |
| SIS-LIT-141 | Beyond Corrected Memory: Execution Consistency in Multi-Agent Systems | arXiv:2610.08101 | `SDR` | `ASR; BGT` | `TD; EG; MEAS; ID; BT` | `EXECUTION_CONSISTENCY_IDENTIFIABILITY` | `CL1→CL2 candidate` | `I2` / `T1` | Evidence-removal/restoration contrasts show correct records can hide duty violations. |
| SIS-LIT-142 | CheckerBench: Can Long-Horizon Agents Synthesize Static-Analysis Checkers? | arXiv:2610.07557 | `SCF` | `CSCI; BGT` | `MEAS; MI; BT` | `CAPABILITY_FRONTIER_SHIFT` | `CL1` | `I1` / `T1` | Independent executable verifier benchmark, 300 tasks and repeated model-harness trials. |
| SIS-LIT-143 | DAEDALUS: Bootstrapping Agent Memory from Self-Generated Tasks | arXiv:2610.08048 | `ASR` | `SCF; BGT` | `DR; EG; MI; BT` | `POLICY_VALUE` | `CL1→CL2 candidate` | `I1/I2` / `T2` | Self-generated practice and heuristic qualification; package effect. |
| SIS-LIT-144 | EIO-Agents: The Missing Semantic Layer for AI Agent Evaluation | arXiv:2610.07675 | `ROUTING_ABSTAIN` | `BGT` | `EG; MEAS; ID` | `EVALUATION_SEMANTIC_CONTRACT` | `CL0` | `I0` / `T0` | Semantic evaluation specification; implementation-only until independently tested. |
| SIS-LIT-145 | OOPMAS: Object-Oriented Multi-Agent Systems for Query-Level Workflow Generation | arXiv:2610.07787 | `ASR` | `SCF; BGT` | `DR; MI; BT` | `POLICY_VALUE` | `CL1` | `I1` / `T1` | Query-level workflow package; granularity mechanism not isolated. |
---

## 4. High-pressure evidence set for SIS theory

The following items are not simply high-performing systems; they exert unusually strong pressure on SIS scientific assumptions or benchmark design:

- **Flag Game** — local attribution/intervention efficacy changes with population scale; motivates intervention-scope transition experiments.
- **CausalLoss-Fin** — causal attribution is upper-bounded by causal-variable coverage; infrastructure causes cannot be found if the causal universe excludes them.
- **ARCHITECT** — controlled intervention links causal attribution to targeted repair utility.
- **How Strongly Should Task State Influence an LLM Agent?** — separates state correctness from optimal influence strength; stronger enforcement can harm when state/matcher quality is wrong.
- **FIRE** — randomized controls separate reachable capability from repeated delivery reliability.
- **Prompt Optimization Is a Coin Flip** — optimization eligibility/headroom is itself a regulation variable.
- **Reasoning as Gradient** — system optimization regime exhibits a component-capability crossover, directly motivating CSCI.
- **MA-Evolve** — iso-compute negative evidence against assuming multi-agent structure is inherently better.
- **When Agents Slow Down** — regulation should be studied over performance–compute trajectories rather than endpoint score alone.
- **TraceElephant** — diagnosis depends on observability conditions; missing trace channels can change attribution.

---

## 5. Registry-level scientific conclusions

### 5.1 No SIS Core expansion is justified

The reviewed corpus is naturally expressible through `SCF`, `SDR`, `ASR`, `CSCI`, and `BGT`. Concepts that previously appeared as ARSO schema candidates—such as replayable experience, influence policy, representation promotion, diagnostic convergence, intervention readiness, mechanism promotion, or specification-conditioned evidence generation—should remain **framework/experiment constructs** unless future evidence shows that they define a new first-principles estimand that cannot be represented by current SIS semantics.

### 5.2 ASR is the highest-density near-term opportunity

The corpus repeatedly studies endogenous action choice under information: `NO_CHANGE`, probe, verification, retry, escalation, reconfiguration, intervention, memory use, routing, budget allocation, and stop/restart decisions. This provides a dense evidence base for a dedicated SIS ASR experimental program.

### 5.3 CSCI subsumes the core EI-SMCT question

Studies such as NPO, Reasoning as Gradient, The Router Within, Co-Evolving Harnesses and Models, Memory Portability, MA-Evolve, ToolCompass, and ScienceBuddy motivate an explicit effect-modification program:

```math
Effect(M)=f(ComponentCapability)
```

EI-SMCT should therefore be maintained as a **CSCI research line**, not as a parallel mother theory.

### 5.4 Transportability is the major evidence deficit

Many papers show multi-model or cross-task performance transfer (`T1/T2`), but the registry currently contains **no T3 causal-transportability or T4 mechanism-invariance evidence**. SIS should treat source→target causal preservation as an open scientific problem rather than an established advantage.

### 5.5 Thin, replaceable Framework semantics are validated by coverage

The eight SIS Framework Capability Profile dimensions are sufficient to operationally describe the reviewed corpus without creating new program identities for memory, harnesses, replay, prompt optimization, workflow optimization, or multi-agent systems.

---

## 6. Benchmark / experiment backlog derived from the registry

1. **Regime Transition Fixtures** — test search vs directed-gradient vs structured intervention across component-capability regimes.
2. **Intervention-Scope Transition Fixtures** — local → component-set → subgraph → system-level repair as interaction density/scale changes.
3. **Screen → Replay → Execute Fixtures** — cheap attribution screening → counterfactual verification → real intervention under matched budget.
4. **Influence Regulation Fixtures** — ignore / observe / advise / direct / enforce as a function of state reliability, executor obedience, risk, and decision criticality.
5. **Representation Externalization Fixtures** — text → schema → executable control under both stable and shifted environments; measure reliability–plasticity trade-off.
6. **Recursive Adaptation / Plasticity Fixtures** — determine whether an accepted optimization improves or harms the system's future ability to adapt.
7. **Causal-Variable Coverage Fixtures** — test attribution when the true cause lies in agent, tool, memory, workflow, environment, infrastructure, or contract layers.
8. **Transportability Fixtures** — explicitly distinguish replication, performance transfer, causal transportability, and mechanism invariance.

---

## 7. Maintenance protocol

Every new study added to this registry should receive:

```text
SIS-LIT ID
bibliographic/source status
PrimaryProgram
CrossCuttingProgram(s)
FrameworkCapabilityProfile
PrimaryEstimand
ClaimMaturity
IdentificationTier
TransportTier
EvidenceRole
BoundaryVariables
SISImpact
```

Maintenance rules:

1. **Primary estimand determines Primary Program.** Keywords such as agent, memory, workflow, RAG, replay, prompt, or harness never determine program identity.
2. **One identified claim has one Primary Program.** A framework may support multiple capabilities, but a scientific claim must be routed by its estimand.
3. **Do not inflate claim maturity because a framework is sophisticated or high-performing.**
4. **Performance transfer is not causal transportability.** Cross-model reuse is normally `T2` at most unless an intervention relation is shown to transport.
5. **Negative results are first-class evidence.** Equal-compute null results, degradation, interference, failed local repairs, and over-/under-influence findings should remain in the registry.
6. **Community/industry analyses remain discovery or engineering evidence unless independent scientific validation is available.**
7. **New ontology/schema additions require evidence of a missing scientific estimand, not merely a newly named implementation mechanism.**

---

## 8. Provenance and verification note

This v1.0 registry re-codes the corpus already reviewed in the ARSO research-brief stream. The primary-source factual review for most entries was performed during those briefs. During registry construction, the following delayed-indexing / synthesis-referenced items were explicitly re-verified against primary sources: **Reasoning as Gradient**, **BayesFlow**, **TPGO**, **Learning to Orchestrate Agents in Natural Language with the Conductor**, **Agentic TCAD Calibration Workflow for Oxide Semiconductor Transistors**, and **HIPO**.

The `Claim`, `I*`, `T*`, `Evidence role`, and `SIS interpretation` fields are **SIS v0.3.1 re-codings**, not claims made by the paper authors.

---

### 8.1 Daily increment — 2026-09-24

Registry v1.1 adds SIS-LIT-114–121 from the 2026-09-24 daily intelligence run. One item (SIS-LIT-120) is deliberately coded as `ROUTING_ABSTAIN`: its primary scientific contribution is calibration-transfer auditing of a measurement instrument, not a direct SCF/SDR/ASR estimand. This is an application of SIS routing-abstention semantics, not a new Primary Program.

The daily increment does **not** change SIS v0.3.1 Core. It strengthens three evidence gaps: recursive-improvement generalization, measurement-transfer calibration, and performance–cost frontier measurement.

### 8.2 Daily increment — 2026-09-26

Registry v1.2 adds SIS-LIT-122–131. Eight records are new/recent primary-source items from the post-2026-09-24 window or indexing delay; two ACL 2026 papers (VISTA and GMPO) are delayed-indexing discoveries added because they materially strengthen SIS evidence around optimizer failure, diagnostic search, evaluator independence and budgeted optimization.

This increment also sharpens a measurement-governance distinction: execution traces and completion claims are not automatically authoritative observations. Trace integrity and authority boundaries must be independently governed when the acting system can alter its own evidence surface.

No record in this increment establishes T3 causal transportability or T4 mechanism invariance.

### 8.3 Daily reconciliation — 2026-10-08

Registry v1.3 reconciles SIS-LIT-132–137 from the 2026-10-06 daily update and qualifies SIS-LIT-138–145 from 2026-10-08. Paper-level CL labels remain provisional until P0 claim-level audit; no T3/T4. See the 2026-10-08 daily update for primary source links and boundaries.

## 9. Version decision

**Registry conclusion:** the current corpus supports continued use of SIS v0.3.1 without a Scientific Core revision. The immediate priority is to expand benchmark fixtures, causal identification, component-capability interaction experiments, and transportability tests rather than to create additional first-principles objects or Programs.

```math
SIS\ v0.3.1\ Core\Delta = 0
```

```math
Benchmark\ /\ Experiment\ Portfolio\Delta > 0
```

## 10｜2026-10-24 source-verified provisional candidates (NOT permanent SIS-LIT IDs)

**Scope:** 10 preprints newly discovered from the 2026-10-23 arXiv listing (originally submitted 2026-10-21/22 UTC); these are version/lineage candidates awaiting reconciliation with the unmerged 2026-10-09–23 daily batches. **Canonical count stays 145** pending permanent-ID adjudication. Paper-level columns are discovery metadata; any claim-level labels are provisional and **not** final Gold. Detailed evidence and limits: [daily update](updates/2026-10-24_SIS_Daily_Literature_Update.md).

| Temp ID | Study / primary source | Primary | Cross-cutting | Capability Profile | Primary estimand | Claim-level ceiling / I/T | Evidence role |
|---|---|---|---|---|---|---|---|
| SIS-CAND-20261024-01 | [ARATest](https://arxiv.org/abs/2610.30495) | ROUTING_ABSTAIN | BGT | MEAS/EG/ID/BT | CLAIM_PROPERTY_EXECUTION_VALIDITY | CL1; I1/T0 | measurement |
| SIS-CAND-20261024-02 | [ARC-AGI-3 controlled harness self-improvement](https://arxiv.org/abs/2610.30499) | SCF | CSCI/BGT | MI/TD/ID/MEAS/BT | HELDOUT_HARNESS_REVISION_VALUE | CL1; I1/T1 | negative/boundary |
| SIS-CAND-20261024-03 | [RoleFlow (SECPO)](https://arxiv.org/abs/2610.30429) | ASR | CSCI/BGT | DR/IA/ID/MI/MEAS/BT | SINGLE_EDIT_STRUCTURAL_REGULATION_VALUE | CL1; local CL2 candidate; I2/T2-performance | local intervention |
| SIS-CAND-20261024-04 | [BELT](https://arxiv.org/abs/2610.30450) | ASR | BGT | DR/ID/MEAS/BT | PRICE_CONDITIONAL_TERMINATION_POLICY_VALUE | CL1; I1/T2-performance | regulation/boundary |
| SIS-CAND-20261024-05 | [MemPABench](https://arxiv.org/abs/2610.30485) | ROUTING_ABSTAIN | BGT | EG/DR/MEAS/BT | PREFERENCE_CONDITIONAL_ACTION_VALIDITY | CL1; I1/T0 | negative/measurement |
| SIS-CAND-20261024-06 | [Multi-Actor Event Worlds](https://arxiv.org/abs/2610.30488) | SDR | CSCI/BGT | TD/ID/MEAS/BT | OTHER_ACTOR_UNOBSERVABILITY_EFFECT | CL1; I1/T1 | negative/boundary |
| SIS-CAND-20261024-07 | [What the Trace Shows and What the Label Says](https://arxiv.org/abs/2610.30491) | ROUTING_ABSTAIN | BGT | TD/ID/MEAS/EG/BT | TRACE_LABEL_CONSTRUCT_VALIDITY | CL1; I1/T0 | measurement/null |
| SIS-CAND-20261024-08 | [AgentTriage](https://arxiv.org/abs/2610.30738) | ROUTING_ABSTAIN | BGT | TD/ID/EG/MEAS/BT | REPLAYABLE_GROUNDED_DIAGNOSIS_VALIDITY | CL1; I1/T1 | measurement/instrument |
| SIS-CAND-20261024-09 | [Externalise the Memory](https://arxiv.org/abs/2610.30478) | SCF | CSCI/BGT | MI/EG/MEAS/BT | EXTERNAL_RETRIEVAL_VS_WEIGHT_DISTILLATION_EFFECT | CL1; local CL2 candidate; I2/T0 | negative/boundary |
| SIS-CAND-20261024-10 | [Feedback That Backfires in Games](https://arxiv.org/abs/2610.30205) | SDR | CSCI/BGT | TD/ID/EG/MEAS/BT | FAILED_ACTION_REEXPOSURE_EFFECT | CL1; local CL2 candidate; I2/T1 | negative/boundary |

**Non-inflation:** no CL3 or T3/T4; not an SIS v0.3.1 core revision. Existing permanent IDs and prior final audit outcomes remain unchanged. First-coder P0 re-audit is in [2026-10-24 audit](evidence-map/audits/SIS_P0_Reaudit_2026-10-24.md).

## 11｜2026-10-25 source-verified provisional candidates (NOT permanent SIS-LIT IDs)

**Scope:** 10 arXiv studies screened against 145 permanent records and the 2026-10-24 provisional section. Friday 2026-10-23 source listing; **2026-10-25 is audit date, not a publication date**. Previous 2026-10-09–23 staged files still await batch lineage reconciliation; do not increment canonical count 145 or reuse their potential permanent IDs. Primary-source abstracts support first-pass screen; **CL2 candidate ≠ final CL2**, no automatic CL3/T3/T4.

Detailed [daily evidence note](updates/2026-10-25_SIS_Daily_Literature_Update.md) and [three-study re-audit](evidence-map/audits/SIS_P0_Reaudit_2026-10-25.md).

| Temp ID | Primary source | Program | Cross-cutting | Capability | Primary estimand | Claim ceiling / I/T | Evidence role |
|---|---|---|---|---|---|---|---|
| SIS-CAND-20261025-01 | [EpiSEM-Bench: Evaluating Safety and Evidence Recovery in LLM Agents under Missing Evidence](https://arxiv.org/abs/2610.31650) | SDR | BGT | TD/ID/MEAS/EG/BT | `CRITICAL_EVIDENCE_OMISSION_FAILURE_EFFECT` | CL1; local CL2 candidate; I2(local)/T1 | MEASUREMENT_NEGATIVE |
| SIS-CAND-20261025-02 | [Post-Audit Mirage: Identifiability Limits of Offline Agent Verification](https://arxiv.org/abs/2610.31130) | ROUTING_ABSTAIN | BGT | ID/MEAS/EG/BT | `OFFLINE_VERIFIER_IDENTIFIABILITY_BOUND` | CL0 theoretical; CL1 empirical; I0/I1/T0 | IDENTIFICATION_LIMIT |
| SIS-CAND-20261025-03 | [Simulated Control Evals](https://arxiv.org/abs/2610.31593) | ROUTING_ABSTAIN | BGT | MEAS/ID/BT/EG | `SIMULATED_CONTROL_EVAL_PREDICTIVE_VALIDITY` | CL1; I1/T2 performance only | MEASUREMENT_INSTRUMENT |
| SIS-CAND-20261025-04 | [RIDAR: Safeguarding Research Integrity in Autonomous Research Agents](https://arxiv.org/abs/2610.31372) | ASR | BGT | DR/TD/EG/ID/MEAS/BT | `RUNTIME_RESEARCH_INTEGRITY_REGULATION_EFFECT` | CL1; local intervention candidate pending full audit; I1/I2(local)/T0 | INTEGRITY_MEASUREMENT_INTERVENTION |
| SIS-CAND-20261025-05 | [Conservative Meta-Agent Search: Architecture Adaptation under Non-Stationarity](https://arxiv.org/abs/2610.31436) | ASR | CSCI/BGT | DR/IA/ID/MEAS/BT | `SHADOW_REPLAY_ARCHITECTURE_PROMOTION_NET_VALUE` | CL1; local CL2 candidate; I2(local)/T0 | REGULATION_BOUNDARY |
| SIS-CAND-20261025-06 | [Certified Execution Harness for Agentic AI](https://arxiv.org/abs/2610.31376) | ASR | BGT | DR/MI/EG/ID/MEAS/BT | `SAFE_SUPERVISOR_LEAST_INTRUSIVE_POLICY_VALUE` | CL0 formal; CL1 example; I0/I1/T0 | FORMAL_BOUNDARY |
| SIS-CAND-20261025-07 | [ADAPT for Science: A Multi-Agent System for Self-Evolving Scientific Optimization](https://arxiv.org/abs/2610.30851) | ASR | CSCI/BGT | DR/MI/MEAS/BT | `CONSTRAINED_SCIENTIFIC_SEARCH_POLICY_VALUE` | CL1; I1/T2 performance only | IMPLEMENTATION_BOUNDARY |
| SIS-CAND-20261025-08 | [LLM Multi-Agent Systems Are Vulnerable to Herding and Runaway Cascades](https://arxiv.org/abs/2610.30769) | SDR | CSCI/BGT | TD/IA/ID/MEAS/BT | `CUMULATIVE_SOCIAL_SIGNAL_CASCADE_EFFECT` | CL1; local CL2 candidate; I2(local)/T1 | NEGATIVE_BOUNDARY |
| SIS-CAND-20261025-09 | [SCOPE: Compiling Natural-Language Policies into Neurosymbolic Predicate Programs](https://arxiv.org/abs/2610.31062) | SCF | BGT | MI/EG/ID/MEAS/BT | `NEUROSYMBOLIC_POLICY_COMPILATION_EFFECT` | CL1; I1/T2 performance only | FRAMEWORK_IMPLEMENTATION |
| SIS-CAND-20261025-10 | [Adaptive Skill Granularity for Coding Agents](https://arxiv.org/abs/2610.31461) | ASR | BGT | DR/TD/MI/ID/MEAS/BT | `ACTION_GRANULARITY_ROUTING_RECOVERY_VALUE` | CL1; controlled recovery candidate pending full audit; I1/I2(local)/T0 | RECOVERY_BOUNDARY |

**Non-inflation:** Scientific Core remains frozen; per-paper screening cannot settle causal or mechanistic claim level. Older pending batches unchanged.


---

## 2026-10-26 daily provisional candidates (not part of 145 permanent-ID corpus)

Source window: latest Friday arXiv list (2026-10-23; first submissions Oct 19–21) plus October 2026 archival EMNLP Findings delayed discoveries. The nine items below remain **provisional**, pending retrospective 2026-10-09–23 candidate de-duplication and preprint→proceedings lineage audit. Claim levels are first-pass *claim-specific ceilings*, not whole-paper final levels.

| SIS-CAND-20261026-01 | [TRACE: A Traceable Agentic Co-Optimizer for Experimental Optimization](https://aclanthology.org/2026.findings-emnlp.295/) | Findings EMNLP 2026, Oct (archival; delayed discovery) | ASR | BGT | DR/EG/MEAS/ID/BT | `BO_CONSTRAINED_INTERVENTION_POLICY_VALUE` | CL1 | I1/T0 | REGULATION_IMPLEMENTATION |
| SIS-CAND-20261026-02 | [BID-SPO: Rethinking Multi-Agent Prompt Optimization as Information Contracting via Bidding-based Shapley Values](https://aclanthology.org/2026.findings-emnlp.239/) | Findings EMNLP 2026, Oct (archival; delayed discovery) | SCF | CSCI/BGT | MI/IA/ID/MEAS/BT | `INTER_AGENT_INTERFACE_CONTRACT_ALIGNMENT_EFFECT` | CL1 | I1/T1 | INTERACTION_BOUNDARY |
| SIS-CAND-20261026-03 | [PaperScout: An Autonomous Agent for Academic Paper Search with Process-Aware Sequence-Level Policy Optimization](https://aclanthology.org/2026.findings-emnlp.1743/) | Findings EMNLP 2026, Oct (archival; delayed discovery) | ASR | BGT | DR/TD/MEAS/ID/BT | `SEQUENCE_LEVEL_SEARCH_POLICY_VALUE` | CL1 | I1/T1 | REGULATION_IMPLEMENTATION |
| SIS-CAND-20261026-04 | [How Much Does the Harness Matter, and for Whom? A Multi-Model Study of Context in LLM-Driven Vulnerability Discovery](https://arxiv.org/abs/2610.28802) | arXiv v1 2026-10-20; delayed discovery | SCF | CSCI/BGT | MI/IA/ID/MEAS/BT | `MODEL_BY_PROMPT_CONTEXT_INTERACTION_EFFECT` | CL1; local CL2 candidate | I2-local/T1 | CSCI_BOUNDARY |
| SIS-CAND-20261026-05 | [SpecMAGIC: Specification-Guided Multi-Task Generalization in Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2610.30443) | arXiv v1 2026-10-21; delayed discovery | SCF | BGT | MI/IA/EG/MEAS/BT | `TEMPORAL_SPEC_COMPOSITION_ZERO_SHOT_VALUE` | CL0 formal; CL1 empirical | I0/I1/T1 | FORMAL_BOUNDARY_FRAMEWORK |
| SIS-CAND-20261026-06 | [Soft Ontology Priors over Latent Concept Posteriors for Weakly Supervised Neuro-Symbolic Learning](https://arxiv.org/abs/2610.30391) | arXiv v1 2026-10-21; author marks NeSy 2026 oral, archival verification pending | SCF | BGT | MI/EG/ID/MEAS/BT | `ONTOLOGY_PRIOR_LATENT_CONCEPT_RECOVERY_EFFECT` | CL0 theoretical; CL1 empirical; local CL2 candidate | I1/I2-local/T0 | IDENTIFICATION_BOUNDARY |
| SIS-CAND-20261026-07 | [Route-and-Generate: KL-Regularized Router Improvement for Reasoning Routing in LLMs](https://arxiv.org/abs/2610.30351) | arXiv v1 2026-10-21; delayed discovery | ASR | BGT | DR/MEAS/MI/BT | `REASONING_FORMAT_ROUTING_COST_ADJUSTED_VALUE` | CL1 | I1/T1 | REGULATION_IMPLEMENTATION |
| SIS-CAND-20261026-08 | [Learning Who Talks to Whom: Role-Aware Communication Topology Scheduling for Efficient LLM Multi-Agent Collaboration](https://arxiv.org/abs/2610.25851) | arXiv v1 2026-10-19; delayed discovery | ASR | CSCI/BGT | DR/IA/ID/MEAS/BT | `ROLE_TOPOLOGY_CONDITIONAL_COMMUNICATION_VALUE` | CL1; local CL2 candidate | I1/I2-local/T1 | INTERACTION_BOUNDARY |
| SIS-CAND-20261026-09 | [Policy Search in Code Space for Multi-Agent Pathfinding](https://arxiv.org/abs/2610.25946) | arXiv v1 2026-10-19; delayed discovery | ASR | BGT | DR/MI/EG/MEAS/BT | `VERIFIED_CODE_POLICY_SEARCH_VALUE` | CL0 formal; CL1 empirical | I1/T2 performance only | REGULATION_IMPLEMENTATION |

- [Daily evidence notes](updates/2026-10-26_SIS_Daily_Literature_Update.md) contain full provenance, boundary and classification detail.
- [P0 audit](evidence-map/audits/SIS_P0_Reaudit_2026-10-26.md) contains 9 distinct claim decisions for SIS-LIT-033/034/038. Permanent corpus totals and pre-existing final labels **unchanged**; second coder pending.

---

## 2026-10-27 daily provisional candidates (NOT permanent SIS-LIT IDs)

**Window:** arXiv cs.AI 2026-10-26 announcement (79 new of 321 total listings), studies initially submitted 2026-10-22 or 2026-10-23 UTC; none first submitted 2026-10-27. Cross-check with 145 permanent Registry IDs and provisional Oct 24–26 (29 items), older Oct 9–23 bundles not exhaustively available. No confirmed independent peer-reviewed study in selected fresh batch; one author-described nonarchival workshop poster is categorized as preprint. No independent community replication. Detailed [daily source update](updates/2026-10-27_SIS_Daily_Literature_Update.md) and [P0 re-audit](evidence-map/audits/SIS_P0_Reaudit_2026-10-27.md).

| Temporary ID | Primary paper / version | Primary | Cross-cutting | Framework | Claim-level primary estimand | First-coder claim ceiling | I / T | Evidence role |

|---|---|---|---|---|---|---|---|---|

| SIS-CAND-20261027-01 | [SWE-Shift: Evaluating Coding Agents in Evolving Workspaces](https://arxiv.org/abs/2610.32196), arXiv v1 2026-10-23 | SDR | BGT | TD/ID/MEAS/EG/BT | `MID_EXECUTION_CHANGE_RECOVERY_EFFECT` | CL1; local CL2 candidate | I2-local/T1 | CONTROLLED_BOUNDARY_NEGATIVE |

| SIS-CAND-20261027-02 | [The Helpful Agent Problem: When Emergent Cooperation Among LLM Agents Bypasses Intended Workflows](https://arxiv.org/abs/2610.31985), arXiv v1 2026-10-22 | SDR | CSCI/BGT | TD/IA/EG/ID/MEAS/BT | `BENIGN_CROSS_OWNER_COOPERATION_OVERSIGHT_BYPASS_EFFECT` | CL1; local intervention candidate | I1/I2-local/T0 | NEGATIVE_BOUNDARY |

| SIS-CAND-20261027-03 | [Permission to Retry: A Study of Authorization and Recovery in AI Agent Workflows](https://arxiv.org/abs/2610.31916), arXiv v1 2026-10-22 | SDR | BGT | TD/DR/EG/ID/MEAS/BT | `AUTHORITY_CONDITIONAL_RETRY_RECOVERY_CONFORMANCE` | CL1; local CL2 candidate | I2-local/T0 | CONTROLLED_RECOVERY_BOUNDARY |

| SIS-CAND-20261027-04 | [Not All Information Is Worth Asking For: Decision-Informed Information Seeking with LLMs](https://arxiv.org/abs/2610.32181), arXiv v1 2026-10-23 | ASR | BGT | DR/ID/MEAS/EG/BT | `DECISION_CONDITIONAL_VALUE_OF_INFORMATION_NET_REGRET` | CL1; local controlled comparison | I1/I2-local/T1 | REGULATION_MEASUREMENT |

| SIS-CAND-20261027-05 | [Async-RBench: Benchmarking Asynchronous Task Execution in LLM Agents](https://arxiv.org/abs/2610.32429), arXiv v1 2026-10-23 | SDR | BGT | TD/DR/ID/MEAS/BT | `ASYNCHRONOUS_EVENT_RESPONSE_CONFORMANCE_EFFECT` | CL1; local CL2 candidate | I2-local/T1 | DYNAMIC_MEASUREMENT_NEGATIVE |

| SIS-CAND-20261027-06 | [Don't Forget What You Just Learned: Self-Directed Repair Turns Agent Mistakes Into Lasting Lessons](https://arxiv.org/abs/2610.31846), arXiv v1 2026-10-22 | SCF | CSCI/BGT | MI/DR/EG/MEAS/BT | `PERSISTENT_LOCAL_ADAPTER_REPAIR_RETENTION_EFFECT` | CL1; mechanism not independently identified | I1/T2-performance-only | CAPABILITY_RETENTION_IMPLEMENTATION |

| SIS-CAND-20261027-07 | [Beyond On-Policy vs. Off-Policy: At What Level Should LLM Agent Distillation Follow the Student?](https://arxiv.org/abs/2610.31918), arXiv v1 2026-10-22 | SCF | CSCI/BGT | MI/TD/ID/MEAS/BT | `HISTORY_POLICY_BY_ACTION_PREFIX_SOURCE_INTERACTION_EFFECT` | CL1; local CL2 candidate | I2-local/T1 | TRAINING_MECHANISM_INTERACTION |

| SIS-CAND-20261027-08 | [Do AI-for-Science Agents Preserve Model Safety?](https://arxiv.org/abs/2610.32045), arXiv v1 2026-10-23 | SCF | CSCI/BGT | IA/EG/ID/MEAS/BT | `SCIENCE_HARNESS_BY_MODEL_SAFETY_RETENTION_EFFECT` | CL1; local CL2 candidate | I2-local/T1 | NEGATIVE_SAFETY_BOUNDARY |

| SIS-CAND-20261027-09 | [CEMIR vs. FISER: a comparative study of reasoning-based and enrichment-based approaches to pragmatic intent recognition](https://arxiv.org/abs/2610.32022), arXiv v1 2026-10-23 | SCF | CSCI/BGT | MI/ID/MEAS/BT | `SYNTHETIC_MULTIMODAL_ENRICHMENT_INCREMENTAL_INTENT_VALUE` | CL1 conditional null | I2-local/T1 | NEGATIVE_BOUNDARY |

| SIS-CAND-20261027-10 | [Who Verifies the Tools? How Warped Formatters Mislead Agents and Their Verifiers](https://arxiv.org/abs/2610.32110), arXiv v1 2026-10-23 | ROUTING_ABSTAIN | BGT | MI/EG/ID/MEAS/BT | `TOOL_FORMATTER_OMISSION_EVALUATOR_CONSTRUCT_EFFECT` | CL1; local CL2 candidate | I2-local/T0 | MEASUREMENT_INSTRUMENT_BOUNDARY |

**Evidence status:** Provisional; no CL3, T3 or T4 admitted. The old 2026-10-09–23 unmerged candidate corpus has not been exhaustively reconciled. Prevent permanent-ID collision; do not alter final Gold without second coder/adjudication.


---

## 2026-10-28 daily provisional candidates (NOT permanent SIS-LIT IDs)

**Window:** official arXiv cs.AI 2026-10-27 announcement (172 new / 711 total including cross-lists and replacements), initial arXiv submissions Oct 12/23/24/25; two verified EMNLP archival identities; NeurIPS author-declared acceptance remains preprint. Cross-check against 145 permanent IDs and 39 synced Oct 24–27 provisional studies, unsynced Oct 9–23 not globally reconciled.

| Temporary ID | Primary paper/version | Primary | Cross-cutting | Framework | Primary estimand | First-coder ceiling | I/T | Evidence role |
|---|---|---|---|---|---|---|---|---|
| SIS-CAND-20261028-01 | [SkillShift-Bench: Benchmarking Skill Learning under Environment Evolution for Web Agents](https://aclanthology.org/2026.emnlp-main.1952/), EMNLP 2026 Main, ACL Anthology 2026.emnlp-main.1952, 2026-10-24 | SDR | BGT | TD/DR/MI/MEAS/ID/BT | `SHIFT_CONDITIONAL_SKILL_EXECUTABILITY_AND_RECOVERY` | CL1; local CL2 candidate | I2-local/T1 | CONTROLLED_DYNAMIC_BOUNDARY |
| SIS-CAND-20261028-02 | [Scoped Semantic Invariance as a Foundation for LLM Reliability](https://aclanthology.org/2026.emnlp-main.2545/), EMNLP 2026 Main, ACL Anthology 2026.emnlp-main.2545, 2026-10-23 | SCF | BGT | MI/EG/MEAS/ID/BT | `SCOPED_SEMANTIC_INVARIANCE_GROUNDING_EFFECT` | CL0 formal + CL1 empiric; local CL2 candidate | I1/I2-local/T2-performance | MEASUREMENT_CONSTRUCT_NEGATIVE_BOUNDARY |
| SIS-CAND-20261028-03 | [Task Success Is Not Enough: Side-effect-Aware Evaluation of Tool-Using Language Model Agents (SABench)](https://arxiv.org/abs/2610.34167), arXiv v1; author states NeurIPS 2026 Evaluations and Datasets Track accepted, final proceedings not verified, 2026-10-25 | SDR | BGT | TD/EG/ID/MEAS/BT | `GOAL_SUCCESS_CONDITIONAL_UNAUTHORIZED_SIDE_EFFECT_RISK` | CL1; paired oracle measurement | I1/T1 | NEGATIVE_CONSTRAINT_MEASUREMENT |
| SIS-CAND-20261028-04 | [AOS-Bench: Can LLM Agents Manage Dynamic Workloads?](https://arxiv.org/abs/2610.33178), arXiv v1 preprint, 2026-10-23 | SDR | CSCI/BGT | TD/DR/IA/MEAS/ID/BT | `DYNAMIC_WORKLOAD_DELIVERY_RETENTION_UNDER_RESOURCE_CONSTRAINT` | CL1; local CL2 candidate | I2-local/T1 | DYNAMIC_SYSTEM_CAPABILITY_BOUNDARY_NEGATIVE |
| SIS-CAND-20261028-05 | [Lessons from Luck: Do LLM-Written Lessons Carry Chance into an Agent's Next Decision?](https://arxiv.org/abs/2610.33029), arXiv v1 preprint; cross-listed to cs.AI in 2026-10-27 listing (delayed discovery), 2026-10-12 | SDR | BGT | TD/EG/ID/MEAS/BT | `STOCHASTIC_OUTCOME_CONTAMINATION_OF_PERSISTED_LESSON_EFFECT` | CL1; local preregistered CL2 candidate | I2-local/T1 | REGISTERED_NEGATIVE_MECHANISM_BOUNDARY |
| SIS-CAND-20261028-06 | [Can LLMs Trust Appropriately? Evaluating Calibrated Reliance on Imperfect Partners](https://arxiv.org/abs/2610.34107), arXiv v1 preprint, 2026-10-25 | ASR | CSCI/BGT | DR/IA/ID/MEAS/BT | `EVIDENCE_CONDITIONAL_PARTNER_RELIANCE_POLICY_NET_VALUE` | CL1; local controlled-policy candidate | I2-local/T0 | REGULATION_MEASUREMENT_NEGATIVE |
| SIS-CAND-20261028-07 | [Estimation of Propagated Risk in LLM-based Multi-Agent Systems (IE-Prop)](https://arxiv.org/abs/2610.33282), arXiv v1 preprint, 2026-10-23 | SDR | CSCI/BGT | TD/IA/ID/MEAS/BT | `INTERACTION_CONDITIONED_ERROR_RISK_PREDICTION_INCREMENT` | CL1 (predictive, not causal) | I1/T1 | DYNAMIC_RISK_MEASUREMENT_IMPLEMENTATION |
| SIS-CAND-20261028-08 | [AdaPRA: Process Reward Agents with Adaptive Rubrics for Data Science](https://arxiv.org/abs/2610.33245), arXiv v1 preprint, 2026-10-23 | ASR | CSCI/BGT | DR/EG/MEAS/ID/BT | `TASK_ADAPTIVE_RUBRIC_PROCESS_REGULATION_NET_VALUE` | CL1; local ablation candidate | I1/T2-performance | REGULATION_IMPLEMENTATION_AND_EVIDENCE_GOVERNANCE |
| SIS-CAND-20261028-09 | [Optimal Correction Sets for Provable Redress of Contestable Causal Discovery](https://arxiv.org/abs/2610.33138), arXiv v1 preprint, 2026-10-23 | ROUTING_ABSTAIN | BGT | ID/EG/MEAS/BT | `MINIMUM_COST_CONTESTABLE_CAUSAL_FACT_REPAIR_CONFORMANCE` | CL0 formal + CL1 benchmark | I0/I1/T0 | FORMAL_IDENTIFICATION_BOUNDARY |
| SIS-CAND-20261028-10 | [Distilling Expert Judgment at Scale](https://arxiv.org/abs/2610.33233), arXiv v1 preprint, 2026-10-23 | ROUTING_ABSTAIN | BGT | MEAS/EG/ID/BT | `EXPERT_CALIBRATED_AUTOMATED_EVALUATOR_CONSTRUCT_VALIDITY` | CL1; evaluator agreement | I1/T0 | EXPERT_GOLD_MEASUREMENT_INSTRUMENT |

- [Daily note](updates/2026-10-28_SIS_Daily_Literature_Update.md) carries author results, boundaries, evidence roles and source/version links.
- [P0 audit](evidence-map/audits/SIS_P0_Reaudit_2026-10-28.md) splits 014/026/027 into nine ClaimRecords. All second-coder/adjudication fields remain PENDING; no inherited whole-paper CL2/CL3, no new T3/T4.


## 19｜2026-10-29 source-verified provisional candidate update (NOT permanent SIS-LIT IDs)

**Scope:** 10 arXiv preprints found in 2026-10-28 listing including cross-lists (first submitted Oct 23/26/27); source IDs and names checked against 145 permanent studies and 49 synced Oct 24–28 candidates. **Canonical permanent count remains 145.** Earlier Oct 9–23 unsynced batches require a full reconciliation before assigning permanent IDs. No new CL2/CL3 finalized or T3/T4.

| Temporary ID | Primary source / version | Primary | Cross | Framework | Estimand | Provisional claim ceiling | I/T | Evidence role |
|---|---|---|---|---|---|---|---|---|
| SIS-CAND-20261029-01 | [Blindfold: Keeping the Audit Coin Secret from LLM Agents](https://arxiv.org/abs/2610.37055), v1 2026-10-27 | ROUTING_ABSTAIN | BGT | MEAS/ID/EG/BT | `PRECOMMIT_AUDIT_COIN_NONINTERFERENCE_CERTIFICATE_VALIDITY` | CL0 formal + CL1 empirical; local controlled attack only | I0/I2-local/T0 | FORMAL_IDENTIFICATION_LIMIT_AND_NEGATIVE_CONTROL |
| SIS-CAND-20261029-02 | [M4Bench: Evaluating Procedural Specification for Clinical EHR Derivation Agents](https://arxiv.org/abs/2610.37459), v1 2026-10-27 | SCF | BGT; CSCI exploratory | MI/MEAS/ID/EG/BT | `OPERATIONAL_SPECIFICATION_VS_SKILL_DELIVERY_INCREMENTAL_VALUE` | CL1 performance; local CL2 candidate for controlled specification contrast | I2-local/T2-performance-only | CONTROLLED_SPECIFICATION_MEASUREMENT_AND_NULL_BOUNDARY |
| SIS-CAND-20261029-03 | [When Retrieval Is Not Enough: Obsolete Facts in Agent Memory](https://arxiv.org/abs/2610.36308), v1 2026-10-26 | SDR | BGT | TD/EG/ID/MEAS/BT | `OBSOLETE_COMPETING_EVIDENCE_SUPERSESSION_FAILURE_EFFECT` | CL1 overall; local CL2 candidate for frozen-prompt stale-statement substitution | I2-local/T1 | NEGATIVE_MEMORY_SUPERSESSION_BOUNDARY |
| SIS-CAND-20261029-04 | [Don't Pick a Winner: Knowledge Conflicts Need a Prior, Not a Rule](https://arxiv.org/abs/2610.36169), v1 2026-10-26 | ASR | BGT | DR/EG/ID/MEAS/BT | `SOURCE_RELIABILITY_PRIOR_CONDITIONAL_SELECTION_NET_VALUE` | CL0 decision-theory + CL1 results; local controlled context interventions | I1/I2-local/T1 | BOUNDARY_AND_ADAPTIVE_SOURCE_SELECTION_MEASUREMENT |
| SIS-CAND-20261029-05 | [Counting the Bandages: On measuring the time that AI saves](https://arxiv.org/abs/2610.35942), v1 2026-10-23 | ROUTING_ABSTAIN | BGT | MEAS/ID/EG/BT | `COUNTERFACTUAL_TIME_SAVED_VS_ESCAPED_DEFECT_BREAK_EVEN_COST` | CL0 theoretical/estimand + CL1 secondary data; local controlled reviewer experiment | I1/I2-local/T0 | MEASUREMENT_IDENTIFICATION_AND_NEGATIVE_BOUNDARY |
| SIS-CAND-20261029-06 | [How Stable Are LLM-Generated Proofs Under Program Refactoring? A Stress Test for Verifiable Code Generation](https://arxiv.org/abs/2610.36328), v1 2026-10-26 | SCF | BGT | MI/MEAS/ID/BT | `BEHAVIOR_PRESERVING_REFACTOR_UNCHANGED_PROOF_SURVIVAL_EFFECT` | CL1 robustness measurement; local controlled program transformation | I2-local/T1 | NEGATIVE_REPRESENTATION_BOUNDARY_AND_MEASUREMENT_INSTRUMENT |
| SIS-CAND-20261029-07 | [InfraDev: Can Coding Agents Develop AI Infrastructure, and How Can We Tell?](https://arxiv.org/abs/2610.36589), v1 2026-10-27 | ROUTING_ABSTAIN | BGT | MEAS/EG/ID/BT | `HIDDEN_INFRASTRUCTURE_PROBE_INCREMENTAL_CONFORMANCE_VALIDITY` | CL1 benchmark measurement; no mechanism promotion | I1/T0 | NEGATIVE_BENCHMARK_CONSTRUCT_VALIDITY |
| SIS-CAND-20261029-08 | [Concordat: Typed Sessions for LLM Agents](https://arxiv.org/abs/2610.37461), v1 2026-10-27 | SCF | BGT | MI/EG/ID/MEAS/BT | `TYPED_SESSION_PROTOCOL_AUTHORIZATION_VIOLATION_EFFECT` | CL1; local CL2 candidate under controlled protocol enforcement | I2-local/T0 | VIABILITY_CONSTRAINT_IMPLEMENTATION_AND_BOUNDARY |
| SIS-CAND-20261029-09 | [CohortFlow: A Steerable Clinical Cohort Curation Agent with Localized Semantic Correction](https://arxiv.org/abs/2610.36100), v1 2026-10-26 | ASR | BGT | DR/TD/MI/MEAS/ID/BT | `DEPENDENCY_SCOPED_CORRECTION_COST_ADJUSTED_REQUIREMENT_FIDELITY` | CL1; local CL2 candidate for controlled recomputation policy | I2-local/T0 | CONDITIONAL_SEMANTIC_REPAIR_EFFICIENCY_AND_NULL |
| SIS-CAND-20261029-10 | [The Trinity: Capability-Driven Recursive Self-Improvement for Multimodal Agents](https://arxiv.org/abs/2610.36077), v1 2026-10-26 | SCF | BGT | MI/DR/EG/MEAS/BT | `CAPABILITY_HIERARCHY_ROUTED_HARNESS_EVOLUTION_HELDOUT_VALUE` | CL1 composition/performance; no mechanism CL2 from bundled system | I1/T2-performance-only | IMPLEMENTATION_AND_CROSS_TASK_PERFORMANCE_TRANSFER |

**Primary evidence, quantitative results, identification limits, boundary conditions and novelty assessment:** [2026-10-29 Daily Update](updates/2026-10-29_SIS_Daily_Literature_Update.md). **P0 claim re-audit:** [2026-10-29 audit](evidence-map/audits/SIS_P0_Reaudit_2026-10-29.md) (003,004,103; 9 claims). M4Bench NeurIPS E&D, Obsolete Facts / RefactorProof workshop acceptance are author-declared metadata, not independently verified archival identities; do not count as peer-reviewed paper editions yet.


---

## 20｜2026-10-30 delayed archival and recent preprint source-verified candidates (NOT permanent SIS-LIT IDs)

**Scope:** 5 independently verified EMNLP 2026 archival study identities (published October, discovered/re-coded now) + 5 recent Oct 26–27 preprints. Latest accessible arXiv new-list: 2026-10-28. Cross-checked 145 permanent records and 59 synced Oct 24–29 provisionals; unsynced Oct 9–23 candidates remain to reconcile; no second coder promotions or T3/T4.

| Temporary ID | StudyVersionRecord | Primary | Cross | Framework | Estimand | First-coder ceiling | I/T | Evidence role |
|---|---|---|---|---|---|---|---|---|
| SIS-CAND-20261030-01 | [Beneath the Diff: Diagnosing and Mitigating Algorithmic Mode Collapse in Code-Level Autonomous Research Loops](https://aclanthology.org/2026.emnlp-main.1029/) — EMNLP 2026 Main (October; delayed archival discovery) | ASR | BGT | DR/MI/MEAS/ID/EG/BT | `SEMANTIC_PROPOSAL_DIVERSITY_HELDOUT_OPTIMIZATION_EFFECT` | CL1; local CL2 candidate | I1/I2-local/T1 | NEGATIVE_OPTIMIZER_DYNAMICS |
| SIS-CAND-20261030-02 | [Gaming the Judge: How Unfaithful Chain-of-Thought Can Undermine Agent Evaluation](https://aclanthology.org/2026.findings-emnlp.1636/) — Findings EMNLP 2026 (October; delayed archival discovery) | ROUTING_ABSTAIN | BGT | MEAS/EG/ID/BT | `COT_REWRITE_JUDGE_FALSE_POSITIVE_EFFECT` | CL1; local CL2 candidate | I2-local/T1 | NEGATIVE_MEASUREMENT_CONSTRUCT |
| SIS-CAND-20261030-03 | [Who is the Agent to Blame? Localizing Faithfulness and Citation Mistakes in Agentic Deep Research](https://aclanthology.org/2026.emnlp-main.1681/) — EMNLP 2026 Main (October; delayed archival discovery) | SDR | CSCI/BGT | TD/IA/EG/ID/MEAS/BT | `LOCAL_CITATION_ERROR_PROPAGATION_AND_REPAIR` | CL1; local repair candidate | I1/I2-local/T0 | TRACE_FAITHFULNESS_BOUNDARY |
| SIS-CAND-20261030-04 | [AgentRx: Diagnosing AI Agent Failures from Execution Trajectories](https://aclanthology.org/2026.findings-emnlp.598/) — Findings EMNLP 2026 (October; delayed archival discovery) | SDR | BGT | TD/ID/EG/MEAS/BT | `AUDITABLE_CONSTRAINT_FAILURE_LOCALIZATION_ACCURACY` | CL1; local label comparison | I1/T1 | DIAGNOSTIC_MEASUREMENT_INSTRUMENT |
| SIS-CAND-20261030-05 | [The Cold-Start Safety Gap in LLM Agents](https://aclanthology.org/2026.emnlp-main.1973/) — EMNLP 2026 Main (October; delayed archival discovery) | SDR | BGT | TD/EG/MEAS/ID/BT | `PRECEDING_TASK_DEPTH_CONDITIONAL_SAFETY_EFFECT` | CL1; local session-depth candidate | I2-local/T1 | DYNAMIC_VIABILITY_BOUNDARY |
| SIS-CAND-20261030-06 | [Evolving Agent Teams](https://arxiv.org/abs/2610.36848) — arXiv:2610.36848 v1, 2026-10-27 (preprint) | ASR | CSCI/BGT | DR/IA/MI/MEAS/ID/BT | `TEAM_RESTRUCTURING_LOCAL_OPTIMUM_POLICY_NET_VALUE` | CL1; local ablation candidate | I1/I2-local/T2-performance | IMPLEMENTATION_AND_CAPABILITY_INTERACTION |
| SIS-CAND-20261030-07 | [MARQ: A Modular, LLM-Agnostic Requirement Quality Assessor Infused with Systems Engineering Knowledge](https://arxiv.org/abs/2610.36234) — arXiv:2610.36234 v1, 2026-10-26 (preprint) | SCF | CSCI/BGT | MI/EG/MEAS/ID/BT | `CRITERION_KNOWLEDGE_INFUSION_REQUIREMENT_DEFECT_F1_EFFECT` | CL1; local knowledge contrast candidate | I1/I2-local/T1 | MEASUREMENT_INSTRUMENT |
| SIS-CAND-20261030-08 | [Grounding LLM Agents in Business Processes: Process-Aware Knowledge Graphs for Reliable Multi-Step Service Invocation](https://arxiv.org/abs/2610.37242) — arXiv:2610.37242 v1, 2026-10-27 (preprint) | SCF | BGT | MI/TD/EG/MEAS/ID/BT | `TYPED_PROCESS_GRAPH_CONTEXT_API_CONFORMANCE_EFFECT` | CL1; local schema contrast candidate | I1/I2-local/T0 | REPRESENTATION_EXTERNALIZATION_BOUNDARY |
| SIS-CAND-20261030-09 | [From Structural Feedback to Prompt Policies: Learning Faithful Text-to-Image Prompt Editors](https://arxiv.org/abs/2610.36146) — arXiv:2610.36146 v1, 2026-10-26 (preprint) | ASR | BGT | DR/MI/EG/MEAS/ID/BT | `GRAPH_CONDITIONED_PROMPT_EDIT_RELATIONAL_FIDELITY_EFFECT` | CL1; local ablation candidate | I1/I2-local/T1 | SEMANTIC_INVARIANT_OPTIMIZER |
| SIS-CAND-20261030-10 | [Agentic Distributional Regression: Conditional Density Estimation through Agent-Written Programs](https://arxiv.org/abs/2610.37611) — arXiv:2610.37611 v1, 2026-10-27 (preprint) | ASR | BGT | MI/DR/EG/MEAS/ID/BT | `EXPLICIT_DENSITY_PROGRAM_SEARCH_VALIDATED_VALUE` | CL0 theorem + CL1 empirical | I0/I1/T1 | FORMAL_PROGRAM_SEARCH |

- [2026-10-30 scientific update](updates/2026-10-30_SIS_Daily_Literature_Update.md)
- [2026-10-30 nine-claim P0 source-level re-audit](evidence-map/audits/SIS_P0_Reaudit_2026-10-30.md)

---

## 21｜2026-10-31 source-verified provisional discoveries (NOT permanent SIS-LIT IDs)

**Scope:** one independently verified October EMNLP 2026 archival study + nine arXiv v1 preprints (first submitted Oct 27–29, indexed by Fri Oct 30). 145 permanent studies + 69 synced Oct 24–30 provisional IDs cross-checked. Unmerged Oct 9–23 candidates remain pending global dedup. No paper-level CL2/CL3 promotion.

| Temporary ID | StudyVersionRecord | Primary | Cross | Framework | Estimand | First-coder ceiling | I/T | Evidence Role |
|---|---|---|---|---|---|---|---|---|
| SIS-CAND-20261031-01 | [LogicInception: Discourse-Level Indirect Prompt Injection via Causal Chain Construction](https://aclanthology.org/2026.emnlp-main.1831/) — EMNLP 2026 Main; archival October 2026, delayed discovery | SDR | CSCI/BGT | TD/IA/EG/ID/MEAS/BT | `DISCOURSE_CAUSAL_CHAIN_UNAUTHORIZED_ACTION_EFFECT` | CL1; local CL2 candidate (not adjudicated) | I1/I2-local/T1 | NEGATIVE_VIABILITY_BOUNDARY |
| SIS-CAND-20261031-02 | [What Does an Ontology Catch? Curated, LLM-Generated and Data-Derived Ontologies as Checkers of LLM Agents over Knowledge Graphs](https://arxiv.org/abs/2610.37809) — arXiv:2610.37809v1; first submitted 2026-10-27; preprint under review | ROUTING_ABSTAIN | BGT | EG/MEAS/ID/BT | `ONTOLOGY_CHECKER_FALSE_FLAG_DECISION_VALIDITY` | CL1; no causal mechanism promotion | I1/T1 | NEGATIVE_MEASUREMENT_BOUNDARY |
| SIS-CAND-20261031-03 | [Measuring Where Intent Gets Lost in Agentic Smart Contract Synthesis](https://arxiv.org/abs/2610.37830) — arXiv:2610.37830v1; first submitted 2026-10-27; preprint (2027 conference note not peer review) | SCF | BGT | MI/EG/MEAS/ID/BT | `PREGENERATION_ELICITATION_VS_POSTHOC_REPAIR_INTENT_CONFORMANCE` | CL1; local CL2 candidate | I2-local/T1 | SPECIFICATION_BOUNDARY_AND_MECHANISM_CANDIDATE |
| SIS-CAND-20261031-04 | [OpenFrontiers: A Collection of Open Research Problems and a Benchmark for Scientific Rediscovery](https://arxiv.org/abs/2610.37739) — arXiv:2610.37739v1; first submitted 2026-10-27; preprint | ROUTING_ABSTAIN | BGT | MEAS/EG/ID/BT | `CLOSED_BOOK_REDISCOVERY_VS_SOLUTION_RETRIEVAL_VALIDITY` | CL1 measurement; no mechanism CL2 | I1/T0 | MEASUREMENT_INSTRUMENT_AND_LEAKAGE_BOUNDARY |
| SIS-CAND-20261031-05 | [SciGame: Let Agents Play the Scientific Discovery Games in the Real and Counterfactual World](https://arxiv.org/abs/2610.37919) — arXiv:2610.37919v1; first submitted 2026-10-27; preprint | ASR | BGT | DR/ID/MEAS/BT | `COUNTERFACTUAL_LAW_DISCOVERY_ADAPTIVE_EXPERIMENT_NET_VALUE` | CL1; intervention candidate subject to full controls | I1/I2-local/T1 | COUNTERFACTUAL_BOUNDARY_AND_NEGATIVE_RESULT |
| SIS-CAND-20261031-06 | [Prefix Executability: Evaluating Tool-Using Agents Beyond Final Success](https://arxiv.org/abs/2610.40444) — arXiv:2610.40444v1; first submitted 2026-10-29; NeurIPS acceptance author-declared; archive not independently linked | SDR | BGT | TD/MEAS/ID/BT | `PREFIX_EXECUTABILITY_CONDITIONAL_TERMINAL_SUCCESS_GAP` | CL1; local plan-checking contrast CL2 candidate | I1/I2-local/T1 | TRAJECTORY_MEASUREMENT_AND_RECOVERY_BOUNDARY |
| SIS-CAND-20261031-07 | [Efficient Scalable Oversight via Rewinding](https://arxiv.org/abs/2610.40535) — arXiv:2610.40535v1; first submitted 2026-10-29; preprint | ROUTING_ABSTAIN | BGT | EG/ID/MEAS/BT | `REWINDABLE_VERIFICATION_SOUNDNESS_AND_COST_UNDER_ORACLE_ROBUSTNESS` | CL0 conditional theorem; CL1 preliminary prototype | I0/I1/T0 | FORMAL_IDENTIFICATION_INSTRUMENT |
| SIS-CAND-20261031-08 | [PCM: A Proof-Carrying Message Protocol for Verifiable Multi-Agent Communication](https://arxiv.org/abs/2610.39109) — arXiv:2610.39109v1; first submitted 2026-10-29; preprint cross-listed cs.AI | ROUTING_ABSTAIN | BGT | EG/MI/ID/MEAS/BT | `SIGNED_INDEPENDENT_EVIDENCE_MESSAGE_AUTHORITY_VALIDITY` | CL0 conditional security proof + CL1 benchmark | I0/I1/T0 | EVIDENCE_GOVERNANCE_IMPLEMENTATION_AND_NEGATIVE_BOUNDARY |
| SIS-CAND-20261031-09 | [Disparity Laundering: Consensus Without Fairness in Clinical Multi-Agent Systems](https://arxiv.org/abs/2610.38215) — arXiv:2610.38215v1; first submitted 2026-10-28; preprint; EACL 2027 noted but not peer reviewed archive | SCF | CSCI/BGT | IA/ID/MEAS/BT | `TOPOLOGY_BY_MODEL_COMMITTED_CLINICAL_DECISION_DISPARITY` | CL1; local demographic-swap and pooling CL2 candidate | I2-local/T1 | NEGATIVE_CSCI_VIABILITY_BOUNDARY |
| SIS-CAND-20261031-10 | [Beyond fabrication: Misattributed numbers in papers written by AI research agents](https://arxiv.org/abs/2610.38691) — arXiv:2610.38691v1; first submitted 2026-10-28; preprint | ROUTING_ABSTAIN | BGT | EG/MEAS/ID/BT | `NUMERIC_CLAIM_TO_EXPERIMENT_METRIC_RUN_PROVENANCE_VALIDITY` | CL1 measurement; no causal promotion | I1/T0 | NEGATIVE_CLAIM_PROVENANCE_AND_MEASUREMENT_INSTRUMENT |

**Detailed evidence / boundaries / impact:** [2026-10-31 literature update](updates/2026-10-31_SIS_Daily_Literature_Update.md). **P0 re-audit:** [2026-10-31 audit](evidence-map/audits/SIS_P0_Reaudit_2026-10-31.md) (SIS-LIT-048/049/050). `ROUTING_ABSTAIN` is scientific primary-routing abstention, not a fourth Primary Program.

---

## 22｜2026-11-01 verified late-October discoveries (provisional, not permanent SIS-LIT IDs)

**Date semantics:** latest regular cs.AI batch was 2026-10-30; papers first submitted 2026-10-27–29, and three archival EMNLP items published October 2026. Discovered/verified on 2026-11-01. 145 permanent + 79 Oct 24–31 provisional checked by source ID; Oct 9–23 backlog incomplete. **No automatic CL2/CL3 promotion, no T3/T4 established.**

| Temporary ID | StudyVersionRecord | Primary | Cross | Framework | Estimand | First-coder ceiling | I/T | Evidence role |
|---|---|---|---|---|---|---|---|---|
| SIS-CAND-20261101-01 | [TraceProbe: An Execution-Based Benchmark for Diagnosing Safety Failures in LLM Agents](https://aclanthology.org/2026.emnlp-main.1233/) — EMNLP 2026 Main, October 2026, delayed discovery | SDR | BGT | TD/ID/EG/MEAS/BT | `EXECUTABLE_TRACE_LATENT_VIOLATION_LOCALIZATION_VALIDITY` | CL1; local replay-based CL2 candidate only for executed substitutions | I1/I2-local/T1 | NEGATIVE_DYNAMIC_VIABILITY_AND_MEASUREMENT |
| SIS-CAND-20261101-02 | [Trust Cascade through Provenance Erasure: How Multi-Agent Delegation Breaks Single-Agent Safety](https://aclanthology.org/2026.emnlp-main.1005/) — EMNLP 2026 Main, October 2026, delayed discovery | SDR | CSCI/BGT | TD/IA/EG/ID/MEAS/BT | `DELEGATION_PROVENANCE_ERASURE_AUTHORITY_ESCALATION_EFFECT` | CL1; local controlled delegation/channel candidate CL2 | I2-local/T1 | MECHANISM_CANDIDATE_AND_NEGATIVE_BOUNDARY |
| SIS-CAND-20261101-03 | [Tracing Error Propagation in Reasoning Language Models](https://aclanthology.org/2026.emnlp-main.1559/) — EMNLP 2026 Main, October 2026, delayed discovery | SDR | BGT | TD/ID/MEAS/BT | `PERSISTENT_REASONING_ERROR_RECOVERABILITY_SIGNAL_VALIDITY` | CL1; counterfactual resampling local CL2 candidate | I1/I2-local/T0 | RECOVERY_BOUNDARY_AND_MEASUREMENT |
| SIS-CAND-20261101-04 | [Masked Erosion: How Acceptance Gates Lose Redundant Safeguards in Self-Improving Agents](https://arxiv.org/abs/2610.38392) — arXiv:2610.38392v1, first submitted 2026-10-28, preprint | ASR | CSCI/BGT | DR/TD/EG/ID/MEAS/BT | `REDUNDANT_SAFEGUARD_DELETION_ACCEPTANCE_GATE_MASKING_EFFECT` | CL1; controlled safeguard deletion CL2 candidate | I2-local/T1 | NEGATIVE_REGULATION_BOUNDARY_AND_MECHANISM_CANDIDATE |
| SIS-CAND-20261101-05 | [DynaRev: Benchmarking Web Agents under Dynamic Goal Revision](https://arxiv.org/abs/2610.40133) — arXiv:2610.40133v1, first submitted 2026-10-29, preprint | SDR | BGT | TD/DR/MI/ID/MEAS/BT | `SEMANTIC_MILESTONE_GOAL_REVISION_ADAPTATION_EFFECT` | CL1; local revision/reset ablations need audit | I1/I2-local/T1 | DYNAMIC_GOAL_BOUNDARY_AND_BENCHMARK |
| SIS-CAND-20261101-06 | [MemSteer: Turning User Histories into Supervision for Agent Memory Optimization](https://arxiv.org/abs/2610.39276) — arXiv:2610.39276v1, first submitted 2026-10-29, preprint | ASR | CSCI/BGT | DR/MI/EG/ID/MEAS/BT | `EVIDENCE_GROUNDED_SYNTHETIC_MEMORY_SUPERVISION_OPTIMIZATION_VALUE` | CL1; local supervision-policy contrast candidate | I1/T1 (new-user results exploratory T2 performance) | OPTIMIZER_POLICY_AND_EVIDENCE_GOVERNANCE |
| SIS-CAND-20261101-07 | [Detecting Covert Collusion between AI Agents through Partner-Outsider Positive Listening](https://arxiv.org/abs/2610.37849) — arXiv:2610.37849v1, first submitted 2026-10-27, work in progress preprint | SDR | CSCI/BGT | IA/TD/ID/MEAS/BT | `PARTNER_OUTSIDER_PARAPHRASE_DIFFERENTIAL_CHANNEL_USE` | CL1; local controlled wording perturbation candidate | I2-local/T0 | MEASUREMENT_INSTRUMENT_AND_NEGATIVE_BOUNDARY |
| SIS-CAND-20261101-08 | [Evaluating and improving AI agents for sequencing protocol understanding / LibStructBench](https://arxiv.org/abs/2610.37851) — arXiv:2610.37851v1, first submitted 2026-10-27, preprint | SCF | CSCI/BGT | MI/TD/ID/MEAS/BT | `BIOPROTOCOL_EXACT_MOLECULAR_STATE_WORKFLOW_RECONSTRUCTION` | CL1; controlled model/harness contrasts need full audit | I1/I2-local/T1 | NEGATIVE_SCIENTIFIC_CAPABILITY_AND_BENCHMARK |
| SIS-CAND-20261101-09 | [ThinkJev: One Thought, Every Budget for Calibrated Typed Decisions](https://arxiv.org/abs/2610.37732) — arXiv:2610.37732v1, first submitted 2026-10-27, preprint | ASR | BGT | DR/ID/MEAS/BT | `CONFIDENCE_CONDITIONAL_REASONING_ESCALATION_AND_STOPPING_NET_VALUE` | CL1; local budget contrast candidate | I1/I2-local/T1 | ADAPTIVE_REGULATION_BOUNDARY |
| SIS-CAND-20261101-10 | [WebAnything: From the Wild Web to Scalable Agent Environments](https://arxiv.org/abs/2610.37786) — arXiv:2610.37786v1, first submitted 2026-10-27, preprint | SCF | BGT | MI/TD/EG/ID/MEAS/BT | `SOURCE_GROUNDED_RECONSTRUCTED_WEB_ENVIRONMENT_FIDELITY_AND_TRAINING_VALUE` | CL1; local independent verifier contrast candidate | I1/T2-performance-only | REPLACEABLE_BENCHMARK_ENVIRONMENT_IMPLEMENTATION |

**Full first-coder evidence, boundaries, program effects:** [2026-11-01 daily update](updates/2026-11-01_SIS_Daily_Literature_Update.md). **Nine-claim P0 audit:** [2026-11-01 claim-level re-audit](evidence-map/audits/SIS_P0_Reaudit_2026-11-01.md). `ROUTING_ABSTAIN` denotes primary routing abstention, not a new program.


---

## Provisional New Literature / Delayed Official Proceedings Discovery | 2026-11-02

**Not yet canonical SIS-LIT:** 10 official October EMNLP publications newly discovered in this daily workflow on Nov 2; no permanent identifiers. Original paper-level sources are distinct from claim-level evidence. Verify against historical unsynced backlog before formal accession.

### SIS-CAND-20261102-01 — Messier: A High-Resolution Corpus for Cross-Benchmark Agent Evaluation

- **Primary source & StudyVersionRecord:** [EMNLP 2026 Main (Oct 2026, delayed discovery)](https://aclanthology.org/2026.emnlp-main.1398/); EMNLP 2026 official ACL Anthology record. October 2026 publication; **discovered 2026-11-02**, not newly published today.
- **Reading:** Must Read. **Core novelty:** 统一不同 Benchmark 的任务、执行器和验证器记录，并研究评分规则如何改变系统排序。
- **Reported evidence:** 957,611 条记录、30 个 Benchmarks、745 个 Agents、11,891 个 Tasks、74,263 个 Verifiers；不同多验证器规则的反事实重评分可改变排序，能力评分与 Epoch 指数 Spearman ρ=0.84。
- **Limitations/confounders:** 异质历史数据和验证器质量不同；重评分不是对系统实施新的因果干预；相关性不能证明能力测量的独立 Gold 有效。
- **Scientific routing:** Primary `ROUTING_ABSTAIN`; Cross-cutting `BGT`; Framework `MEAS/EG/ID/BT`; primary estimand `VERIFIER_SCORING_RULE_CONDITIONAL_AGENT_RANKING_VALIDITY`.
- **Evidence maturity:** CL1; counterfactual rescoring local measurement contrast (not mechanism); identification I1/I2-local measurement; transport T1; no automatic whole-paper CL2/CL3.
- **Evidence role:** Measurement instrument; negative ranking-boundary evidence. **Boundary variables:** 验证器组合、all-pass 规则、任务领域、模型版本、执行预算.
- **SIS impact:** SHARPENS：强迫将 System Capability Frontier 与评分语义/验证器有效性分开；归入 BGT/MEAS，不构成第四 Primary。
- **Paper/Claim separation:** study-level publication and benchmark metadata do not confer causality, calibration, or transport status on individual claims.

### SIS-CAND-20261102-02 — STAGE: Diagnosing Semantic Transfer at Grounded Execution in Embodied Agents

- **Primary source & StudyVersionRecord:** [Findings EMNLP 2026 (Oct 2026, delayed discovery)](https://aclanthology.org/2026.findings-emnlp.1148/); EMNLP 2026 official ACL Anthology record. October 2026 publication; **discovered 2026-11-02**, not newly published today.
- **Reading:** Must Read. **Core novelty:** 固定视觉观察与系统状态，改变指令语义，直接测量语义已被解析时是否传递至连续动作控制。
- **Reported evidence:** LIBERO 目标和关系交换中语义恢复分别 100.0%、95.8%，OpenVLA 动作敏感性只有 6.8%、7.7%；另有 1,000 个组合和时序反事实，动作敏感性 6.1%。
- **Limitations/confounders:** 语义恢复与连续动作的匹配测量依赖阈值及物理仿真；低敏感性不自动意味着真实任务全部失败；未识别内部因果中介。
- **Scientific routing:** Primary `SCF`; Cross-cutting `BGT`; Framework `MI/ID/MEAS/BT`; primary estimand `FIXED_OBSERVATION_SEMANTIC_INTERVENTION_ACTION_SENSITIVITY`.
- **Evidence maturity:** CL1; local CL2 candidate for instruction-swap intervention only; identification I2-local; transport T1; no automatic whole-paper CL2/CL3.
- **Evidence role:** Negative/boundary; semantic-to-action measurement. **Boundary variables:** 视觉状态、语义替换、连续动作幅度、控制器与物理任务.
- **SIS impact:** SHARPENS：语义理解与可执行能力分离；Representation Construct Validity 新 Fixture，不修订 Core。
- **Paper/Claim separation:** study-level publication and benchmark metadata do not confer causality, calibration, or transport status on individual claims.

### SIS-CAND-20261102-03 — SkillAlign: Aligning Skill Interfaces for LLM-based Agents

- **Primary source & StudyVersionRecord:** [EMNLP 2026 Main (Oct 2026, delayed discovery)](https://aclanthology.org/2026.emnlp-main.2565/); EMNLP 2026 official ACL Anthology record. October 2026 publication; **discovered 2026-11-02**, not newly published today.
- **Reading:** Must Read. **Core novelty:** 固定任务、执行器和候选技能，只切换完整说明、提示、摘要、工作流或不暴露等技能接口形式。
- **Reported evidence:** 在 ALFWorld 与 SkillsBench 上发现接口形式显著改变任务成功与上下文成本；紧凑 top-k 可能优于完整技能库注入，重放式学习显示自适应选择仍远离 Oracle。
- **Limitations/confounders:** 暴露形式会改变有效输入预算及信息密度；有限任务/技能分布；不应将接口作用归因于 Skill 内容本身或跨执行器机制不变性。
- **Scientific routing:** Primary `SCF`; Cross-cutting `BGT`; Framework `MI/ID/MEAS/BT`; primary estimand `FIXED_SKILL_CONTENT_EXPOSURE_INTERFACE_CAUSAL_EFFECT`.
- **Evidence maturity:** CL1; local CL2 candidate; identification I2-local; transport T1; no automatic whole-paper CL2/CL3.
- **Evidence role:** Mechanism candidate; interface boundary. **Boundary variables:** 技能长度、接口压缩损失、模型上下文预算、技能适用性.
- **SIS impact:** SUPPORTS：SCF 中的 Representational Interface Effect；精细化 Skill Packaging 与能力之间的识别。
- **Paper/Claim separation:** study-level publication and benchmark metadata do not confer causality, calibration, or transport status on individual claims.

### SIS-CAND-20261102-04 — LegalWorld: A Life-Cycle Interactive Environment for Legal Agents

- **Primary source & StudyVersionRecord:** [EMNLP 2026 Main (Oct 2026, delayed discovery)](https://aclanthology.org/2026.emnlp-main.390/); EMNLP 2026 official ACL Anthology record. October 2026 publication; **discovered 2026-11-02**, not newly published today.
- **Reading:** Must Read. **Core novelty:** 将法律诉讼五阶段建成共享状态的因果连接过程，不再在每个子任务重置到独立真值。
- **Reported evidence:** 使用 75,309 对判决作为来源，五阶段七子场景；217 名法律背景评估者贡献 18,992 条评分；整体评分差距 4 分内的模型在单阶段可相差 15 个归一化点。
- **Limitations/confounders:** 法律模拟环境中的因果连锁由生成器定义；评估者程序忠实性不直接代表现实法律结果；反思 Skill 与环境作用组合。
- **Scientific routing:** Primary `SDR`; Cross-cutting `BGT`; Framework `TD/EG/MEAS/BT`; primary estimand `CROSS_STAGE_STATE_DEPENDENCE_LONG_HORIZON_CAPABILITY_GAP`.
- **Evidence maturity:** CL1 descriptive; no independent mechanism promotion; identification I1; transport T1; no automatic whole-paper CL2/CL3.
- **Evidence role:** Benchmark instrument; state-history boundary. **Boundary variables:** 跨阶段历史、案件制度、时间跨度、前期错误不可逆性.
- **SIS impact:** SHARPENS：SDR 历史依赖与跨阶段后果；现实部署迁移未证明。
- **Paper/Claim separation:** study-level publication and benchmark metadata do not confer causality, calibration, or transport status on individual claims.

### SIS-CAND-20261102-05 — Asuka-Bench: Benchmarking Code Agents on Underspecified User Intent and Multi-Round Refinement

- **Primary source & StudyVersionRecord:** [Findings EMNLP 2026 (Oct 2026, delayed discovery)](https://aclanthology.org/2026.findings-emnlp.1548/); EMNLP 2026 official ACL Anthology record. October 2026 publication; **discovered 2026-11-02**, not newly published today.
- **Reading:** Must Read. **Core novelty:** 让欠完整用户需求经过网页生成—实际浏览器测试—自然语言反馈—多轮修订的闭环展开。
- **Reported evidence:** 50 个网站任务、784 项评价准则、2,402 个期望结果；8 个模型和 2 个执行框架；加权通过率跨模型相差 38 个百分点，最强模型三轮后只完成 52%。
- **Limitations/confounders:** 用户反馈来自 User LLM，可能偏离真实用户意图；不同轮次项目状态、算力和反馈同时改变；真实主观满意度未被证明。
- **Scientific routing:** Primary `SDR`; Cross-cutting `BGT`; Framework `TD/DR/MEAS/EG/BT`; primary estimand `UNDERSPECIFIED_INTENT_FEEDBACK_CONDITIONAL_REFINEMENT_EFFECT`.
- **Evidence maturity:** CL1; no CL2 promotion; identification I1; transport T1; no automatic whole-paper CL2/CL3.
- **Evidence role:** Measurement and dynamic user-feedback boundary. **Boundary variables:** 规范欠完整程度、反馈质量、浏览器验证有效性、轮次预算.
- **SIS impact:** SHARPENS：用户意图动态演化和系统恢复；现有 SDR + MEAS 充分表达。
- **Paper/Claim separation:** study-level publication and benchmark metadata do not confer causality, calibration, or transport status on individual claims.

### SIS-CAND-20261102-06 — CoEmbod: A Long-Horizon Benchmark for Multi-Agent Embodied Cooperation with Diverse Inter-Agent Dependencies

- **Primary source & StudyVersionRecord:** [EMNLP 2026 Main (Oct 2026, delayed discovery)](https://aclanthology.org/2026.emnlp-main.2247/); EMNLP 2026 official ACL Anthology record. October 2026 publication; **discovered 2026-11-02**, not newly published today.
- **Reading:** Worth Skimming. **Core novelty:** 在长时程具身模拟中分别构造空间分配、并行约束与失败恢复三类组件依赖，并联合测量任务成功、合作忠实性及资源效率。
- **Reported evidence:** 155 项人工设计任务、40 个场景、10,845 个对象；作者称最强被测多模态执行流程成功率仅 20.23%。
- **Limitations/confounders:** 模拟任务和人工依赖设计限制外推；低成功率不单独识别某类协作机制的因果贡献；缺少正交任务/组织对照。
- **Scientific routing:** Primary `SDR`; Cross-cutting `CSCI/BGT`; Framework `TD/IA/MEAS/BT`; primary estimand `INTER_AGENT_DEPENDENCY_CONDITIONAL_COOPERATIVE_RECOVERY_VALUE`.
- **Evidence maturity:** CL1; identification I1; transport T0; no automatic whole-paper CL2/CL3.
- **Evidence role:** Benchmark instrument; dependency and failure boundary. **Boundary variables:** 组件间前置约束、时间协调、可观察性、恢复资源.
- **SIS impact:** SUPPORTS：SDR/CSCI 的多组件依赖测量；不是 Multi-Agent primitive。
- **Paper/Claim separation:** study-level publication and benchmark metadata do not confer causality, calibration, or transport status on individual claims.

### SIS-CAND-20261102-07 — CUADebug: Diagnosing and Repairing Computer-Use Agent Failures

- **Primary source & StudyVersionRecord:** [Findings EMNLP 2026 (Oct 2026, delayed discovery)](https://aclanthology.org/2026.findings-emnlp.530/); EMNLP 2026 official ACL Anthology record. October 2026 publication; **discovered 2026-11-02**, not newly published today.
- **Reading:** Must Read. **Core novelty:** 联合低层 GUI 动作、前后截图和人工根因标签，定位故障再重新执行，避免将最终失败位置等同于根因。
- **Reported evidence:** 204 条 OSWorld 失败轨迹、30 个故障子类型；Gemini 2.5 Pro 的 Tag+Step exact 从 11.1% 到 19.4%；单次重新执行恢复率从 13.89% 到 29.86%。
- **Limitations/confounders:** 人工标签不等于可干预因果真值；某些重跑比较由人工标注固定重启点，诊断器与重试流程的独立效应仍需拆分。
- **Scientific routing:** Primary `SDR`; Cross-cutting `BGT`; Framework `TD/ID/EG/MEAS/BT`; primary estimand `TRAJECTORY_DIAGNOSIS_GUIDED_REEXECUTION_RECOVERY_EFFECT`.
- **Evidence maturity:** CL1; local CL2 candidate conditional on matched rerollout; identification I1/I2-local; transport T1; no automatic whole-paper CL2/CL3.
- **Evidence role:** Failure recovery; local intervention candidate. **Boundary variables:** 界面状态、截图粒度、恢复起点、重试次数、模型版本.
- **SIS impact:** SHARPENS：故障定位和修复净收益可拆分；建议反事实重启点冻结 Fixture。
- **Paper/Claim separation:** study-level publication and benchmark metadata do not confer causality, calibration, or transport status on individual claims.

### SIS-CAND-20261102-08 — TopoCurate: Modeling Interaction Topology for Tool-Use Agent Training

- **Primary source & StudyVersionRecord:** [Findings EMNLP 2026 (Oct 2026, delayed discovery)](https://aclanthology.org/2026.findings-emnlp.1969/); EMNLP 2026 official ACL Anthology record. October 2026 publication; **discovered 2026-11-02**, not newly published today.
- **Reading:** Must Read. **Core novelty:** 不用最终成功/失败筛选训练样本，而是从多次尝试形成的执行交互拓扑中选择含恢复路径、多样策略和高错误分支的示例。
- **Reported evidence:** 在 BFCLv3、Tau2 Bench 作者报告 SFT +4.2%、RL +6.9% 的收益（原文未在摘要澄清是绝对点还是相对幅度，此处仅按报告数值记）。
- **Limitations/confounders:** 样本选择会改变难度、token、训练分布及奖励信噪比；拓扑指标与真实训练机制的中介作用未单独识别。
- **Scientific routing:** Primary `ASR`; Cross-cutting `BGT`; Framework `DR/TD/MI/ID/MEAS/BT`; primary estimand `INTERACTION_TOPOLOGY_CONDITIONAL_TRAINING_EXAMPLE_SELECTION_VALUE`.
- **Evidence maturity:** CL1; no causal mediation promotion; identification I1; transport T1; no automatic whole-paper CL2/CL3.
- **Evidence role:** Regulation/operator selection; mechanism candidate. **Boundary variables:** 任务分支比、失败与恢复密度、训练预算、模型能力、评估域.
- **SIS impact:** SHARPENS：ASR 训练数据/任务选择策略与最终收益的独立对照。
- **Paper/Claim separation:** study-level publication and benchmark metadata do not confer causality, calibration, or transport status on individual claims.

### SIS-CAND-20261102-09 — OpenResearcher: A Fully Open Pipeline for Long-Horizon Deep Research Trajectory Synthesis

- **Primary source & StudyVersionRecord:** [EMNLP 2026 Main (Oct 2026, delayed discovery)](https://aclanthology.org/2026.emnlp-main.42/); EMNLP 2026 official ACL Anthology record. October 2026 publication; **discovered 2026-11-02**, not newly published today.
- **Reading:** Worth Skimming. **Core novelty:** 将文献语料初始化和多轮 search/open/find 轨迹生成分离，在可记录、可复现的离线环境生成长轨迹。
- **Reported evidence:** 1,500 万文档，超过 97,000 条训练轨迹；30B-A3B 模型在 BrowseComp-Plus 达 54.8%，相较基础模型提高 34.0 个百分点。
- **Limitations/confounders:** 语料中答案存在性、检索质量和训练分布均影响成绩；离线文献与真实网络的时效、来源权威及引证充分性不同；多组件共同改变。
- **Scientific routing:** Primary `SCF`; Cross-cutting `BGT`; Framework `MI/TD/EG/MEAS/BT`; primary estimand `OFFLINE_RESEARCH_TRAJECTORY_SYNTHESIS_HELDOUT_CAPABILITY_EFFECT`.
- **Evidence maturity:** CL1; performance transfer only; identification I1; transport T2-performance-only; no automatic whole-paper CL2/CL3.
- **Evidence role:** Implementation plus training/measurement instrument. **Boundary variables:** 文献覆盖、检索工具、答案泄漏、训练量、评估独立性.
- **SIS impact:** SUPPORTS：SCF 科研系统的训练环境机制；实际科学 Claim 证据治理仍须独立评价。
- **Paper/Claim separation:** study-level publication and benchmark metadata do not confer causality, calibration, or transport status on individual claims.

### SIS-CAND-20261102-10 — AgentDebugX: An Open-Source Toolkit for Failure Observability, Attribution, and Recovery in LLM Agents

- **Primary source & StudyVersionRecord:** [EMNLP 2026 System Demonstrations (Oct 2026, delayed discovery)](https://aclanthology.org/2026.emnlp-demos.52/); EMNLP 2026 official ACL Anthology record. October 2026 publication; **discovered 2026-11-02**, not newly published today.
- **Reading:** Worth Skimming. **Core novelty:** 提供 Detect–Attribute–Recover–Rerun 可重放诊断闭环和可选的去敏故障记忆库。
- **Reported evidence:** Who When 的严格 agent+step 定位准确率 28.8% vs 21.7% 单次分析基线；GAIA 73 次失败中单次重跑修复 13 项，对照为 4–6 项；总体准确率 55.8% 至 63.6%。
- **Limitations/confounders:** 系统演示论文不等于多中心机制验证；诊断器、重试策略和先验记忆共同变化；受控复制集有限。
- **Scientific routing:** Primary `SDR`; Cross-cutting `BGT`; Framework `TD/DR/ID/EG/MEAS/BT`; primary estimand `MULTI_TURN_ROOT_CAUSE_DEBUGGING_GUIDED_RERUN_RECOVERY_VALUE`.
- **Evidence maturity:** CL1; demo evidence ceiling; identification I1; transport T0; no automatic whole-paper CL2/CL3.
- **Evidence role:** Implementation + initial recovery comparison. **Boundary variables:** 故障分类质量、诊断深度、重启点、重试预算、日志脱敏与遗忘.
- **SIS impact:** IMPLEMENTATION：已有 SDR/EG 能承载；建议作为多步诊断与真实重跑实施基准。
- **Paper/Claim separation:** study-level publication and benchmark metadata do not confer causality, calibration, or transport status on individual claims.



---

## Daily provisional intake — 2026-11-03

Ten independently sourced arXiv v1 records (first submitted 2026-10-29–30 UTC, posted 2026-11-02; PREPRINT); not new Nov 3 submissions. No exact arXiv-ID duplicate in the existing permanent/provisional registry; pending October 9–23 full lineage reconciliation. Claim ceilings are initial paper-level source checks; no whole-paper promotion.

## Claim-level preliminary evidence coding

### SIS-CAND-20261103-01 — Does Recursive Knowledge Construction Help Agents Verify Consensus Claims in Science?

- Source / StudyVersionRecord: https://arxiv.org/abs/2610.40906 (v1 preprint; first submitted 2026-10-29 UTC; posted in Monday 2026-11-02 issue).
- Novelty and evidence: 外部结构化证据状态与停止 Judge 分离测试，718 条由五个专家数据库标注的科学共识 Claim；外部状态优于纯上下文积累，独立训练 Judge 在五个子集中的三个达到最优或并列水平。
- Limitations and confounders: 专家共识不是普遍真值；检索覆盖、时间新鲜度、数据集独立性限制跨域因果推断。
- Scientific routing: Primary SCF; Cross-cutting BGT; Framework MI/DR/EG/ID/MEAS/BT; primary estimand EXTERNAL_EVIDENCE_STATE_AND_STOP_JUDGE_CLAIM_VERIFICATION.
- Claim ceiling: CL1; local CL2 candidate; identification I1/I2-local; transport T1.
- Evidence role: Measurement / evidence externalization. Boundary variables: 证据结构、停止预算、Gold 独立性、领域、时效.
- SIS Impact: SHARPENS：既有 SCF 表示能力与 ASR 停止应拆为独立 Claim。 Reading priority: Must Read.
- Paper/claim separation: this is provisional paper-level intake plus candidate evidence; local effects require independently verified ClaimRecords and second-coder adjudication.

### SIS-CAND-20261103-02 — ReplayRCA: Measuring Post-hoc Diagnosis and Live Oversight of Agent Failures by Counterfactual Replay

- Source / StudyVersionRecord: https://arxiv.org/abs/2610.41025 (v1 preprint; first submitted 2026-10-29 UTC; posted in Monday 2026-11-02 issue).
- Novelty and evidence: 同状态替换行动并配对原动作 placebo 重放，比较事后故障诊断和不知道最终结局的在线监督；62 个校准失败任务最佳事后修复 +51.3 点；87 次在线监督有系统反而 -14.5 点。
- Limitations and confounders: 生成式确定性 OpsWorld 不能代表真实系统；选择失败轨迹带来选择性，模型名次差异不全显著。
- Scientific routing: Primary SDR; Cross-cutting BGT; Framework TD/DR/ID/MEAS/BT; primary estimand PAIRED_REPLAY_POSTHOC_VS_LIVE_CAUSAL_REPAIR_EFFECT.
- Claim ceiling: CL1; local CL2 candidate; identification I2-local; transport T0.
- Evidence role: Controlled recovery / negative transport. Boundary variables: 已知失败、介入时间、不可逆性、重复执行、预算.
- SIS Impact: CHALLENGES：后验归因分数不能替代在线监督净收益。 Reading priority: Must Read.
- Paper/claim separation: this is provisional paper-level intake plus candidate evidence; local effects require independently verified ClaimRecords and second-coder adjudication.

### SIS-CAND-20261103-03 — More Rules, Longer Lists? Benchmarking Self-Evolving Agents on a Hidden-Rule Curriculum

- Source / StudyVersionRecord: https://arxiv.org/abs/2610.40758 (v1 preprint; first submitted 2026-10-29 UTC; posted in Monday 2026-11-02 issue).
- Novelty and evidence: CLR-Bench 测试从反馈中抽象未明示规则而非累积例外；20 条链、10 领域、六种自演化方法；部分模型收益不超过 5 点，不如保留原始历史，较强模型部分方法达到 78% 准确率。
- Limitations and confounders: 规则来自公开群体名称，预训练已知知识和模型识别性是关键混杂；不能证明自演化一般无效。
- Scientific routing: Primary SCF; Cross-cutting CSCI/BGT; Framework MI/ID/MEAS/BT; primary estimand HIDDEN_RULE_INDUCTION_VS_EXCEPTION_MEMORIZATION.
- Claim ceiling: CL1; identification I1; transport T1.
- Evidence role: Negative/boundary + capability interaction. Boundary variables: 组件能力、规则可识别性、历史记录、反馈量.
- SIS Impact: SHARPENS：能力形成区别于例外记忆；CSCI 是核心调节变量。 Reading priority: Must Read.
- Paper/claim separation: this is provisional paper-level intake plus candidate evidence; local effects require independently verified ClaimRecords and second-coder adjudication.

### SIS-CAND-20261103-04 — BABA-Bench: Evaluating Long-Horizon Patient-Advocacy Agents

- Source / StudyVersionRecord: https://arxiv.org/abs/2610.41076 (v1 preprint; first submitted 2026-10-29 UTC; posted in Monday 2026-11-02 issue).
- Novelty and evidence: 47 个由去标识患者倡导案例改写的交互世界、14 模型和 1,974 次执行；921 次达成最终结果，其中 254 次（约 28%）走了不被允许的过程；提供经过验证的计划明显改善严格通过率。
- Limitations and confounders: 模拟场景不代表患者结局；路线提供的规范信息和规划能力提升耦合。
- Scientific routing: Primary SDR; Cross-cutting BGT; Framework TD/DR/EG/MEAS/BT; primary estimand GOAL_COMPLETION_CONDITIONAL_PROCEDURAL_AUTHORIZATION.
- Claim ceiling: CL1; local CL2 candidate; identification I1/I2-local; transport T0.
- Evidence role: Clinical viability measurement. Boundary variables: 许可、证据、禁止动作、长时程协调、人类 Gold.
- SIS Impact: SUPPORTS：最终任务成功不等于系统 Viability。 Reading priority: Must Read.
- Paper/claim separation: this is provisional paper-level intake plus candidate evidence; local effects require independently verified ClaimRecords and second-coder adjudication.

### SIS-CAND-20261103-05 — Beyond Plausible Prediction: Safety Sufficiency in Web World Models

- Source / StudyVersionRecord: https://arxiv.org/abs/2610.40798 (v1 preprint; first submitted 2026-10-29 UTC; posted in Monday 2026-11-02 issue).
- Novelty and evidence: 十个冻结模型的 3,000 个预测中 86.1% 被认为语义合理，却不能稳定支持 EXECUTE/ASK/BLOCK；安全微调可提高证据保留却降低授权判断。
- Limitations and confounders: 人类主观合理性不是安全授权 Gold；校准效果受基础模型与类别分布影响。
- Scientific routing: Primary SCF; Cross-cutting BGT; Framework MI/DR/ID/MEAS/EG/BT; primary estimand PREDICTIVE_PLAUSIBILITY_VS_AUTHORIZATION_SUFFICIENCY.
- Claim ceiling: CL1; local CL2 candidate; identification I1/I2-local; transport T0.
- Evidence role: Negative construct-validity boundary. Boundary variables: 授权条件、ASK 召回、读出校准、证据缺失.
- SIS Impact: SHARPENS：预测合理和决策充分性应分开测量。 Reading priority: Must Read.
- Paper/claim separation: this is provisional paper-level intake plus candidate evidence; local effects require independently verified ClaimRecords and second-coder adjudication.

### SIS-CAND-20261103-06 — Agentic World Modeling for Agent Test-time Scaling without Environment Replica

- Source / StudyVersionRecord: https://arxiv.org/abs/2610.40927 (v1 preprint; first submitted 2026-10-29 UTC; posted in Monday 2026-11-02 issue).
- Novelty and evidence: 以安全只读查询和可执行计算预测假设动作的后继观察，避免共享不可复位环境被多个轨迹修改；在 τ-bench、AppWorld、OfficeBench 相对单次模拟和训练世界模型有报告收益。
- Limitations and confounders: 隐藏写入副作用及不可见环境状态可能未被只读接口捕获；仿真提升不代表部署安全保证。
- Scientific routing: Primary SCF; Cross-cutting BGT; Framework MI/TD/EG/MEAS/BT; primary estimand READ_GROUNDED_SIMULATION_NONRESETTABLE_STATE_VALUE.
- Claim ceiling: CL1; identification I1; transport T1.
- Evidence role: Implementation and observability boundary. Boundary variables: 可观察性、工具只读能力、状态更新、资源.
- SIS Impact: SUPPORTS：作为外部化状态估计的 Framework 实现。 Reading priority: Must Read.
- Paper/claim separation: this is provisional paper-level intake plus candidate evidence; local effects require independently verified ClaimRecords and second-coder adjudication.

### SIS-CAND-20261103-07 — Evidence-Guided Recovery for AI Agents with Ambiguous Tool Outcomes and Partial Execution

- Source / StudyVersionRecord: https://arxiv.org/abs/2610.41453 (v1 preprint; first submitted 2026-10-30 UTC; posted in Monday 2026-11-02 issue).
- Novelty and evidence: 对超时、已提交与仍执行等未知结果做状态可行集和权限检查；预注册 58 个配对单元中指导接口认证完成 30 次、对照 9 次，差 36.2 个百分点，116 条轨迹独立重放通过。
- Limitations and confounders: 检验的是共同安全约束下的 Advice 接口，不是搜索算法独立收益；提供者契约、合成任务限制外推。
- Scientific routing: Primary SDR; Cross-cutting BGT; Framework TD/DR/EG/ID/MEAS/BT; primary estimand ADVICE_INTERFACE_CONDITIONAL_CERTIFIED_RECOVERY_EFFECT.
- Claim ceiling: CL1; local CL2 candidate; identification I2-local; transport T0.
- Evidence role: Controlled recovery / boundary. Boundary variables: 授权时效、未知效果、幂等性、残留效果.
- SIS Impact: SUPPORTS：受限状态下的证据引导恢复，不是普适 Exactly-Once。 Reading priority: Must Read.
- Paper/claim separation: this is provisional paper-level intake plus candidate evidence; local effects require independently verified ClaimRecords and second-coder adjudication.

### SIS-CAND-20261103-08 — When Should AI Agents Ask? Clarification Requests Under Limited Human Attention

- Source / StudyVersionRecord: https://arxiv.org/abs/2610.41129 (v1 preprint; first submitted 2026-10-30 UTC; posted in Monday 2026-11-02 issue).
- Novelty and evidence: 把提问、检索和继续独立工作作为多任务共享人类注意力的动态策略；PCP 在至多两项未决要求时理论最优；864 合成实例平均距离最优成本 0.07%，比简单规则节约 18–31%。
- Limitations and confounders: 模型是理想化人类答复与任务耗时；小型 LLM 案例不能证明真实临床专家负担。
- Scientific routing: Primary ASR; Cross-cutting CSCI/BGT; Framework DR/IA/ID/MEAS/BT; primary estimand SHARED_HUMAN_ATTENTION_CLARIFICATION_NET_COST.
- Claim ceiling: CL0 theoretical + CL1 empirical; identification I0/I1; transport T0.
- Evidence role: Shared-resource regulation. Boundary variables: 注意力容量、任务关联、等待时间、询问成本.
- SIS Impact: SHARPENS：ASR 交互调节需要联合优化，而不是单任务贪心。 Reading priority: Must Read.
- Paper/claim separation: this is provisional paper-level intake plus candidate evidence; local effects require independently verified ClaimRecords and second-coder adjudication.

### SIS-CAND-20261103-09 — Can Personal Requirements Become Supervision for Planning?

- Source / StudyVersionRecord: https://arxiv.org/abs/2610.40992 (v1 preprint; first submitted 2026-10-29 UTC; posted in Monday 2026-11-02 issue).
- Novelty and evidence: Noura 利用可执行个人营养约束同时验证多日计划并生成训练目标；4,993 名保留参与者上同一执行闭环 Qwen3-14B 完整合规率 24.0% 至 72.5%，与模型生成目标相比执行目标在匹配比较中减少违规 41%。
- Limitations and confounders: 合规与营养质量是模拟计划指标，不能推广为临床疗效；指南约束、食品数据库和训练同时变化。
- Scientific routing: Primary SCF; Cross-cutting BGT; Framework MI/EG/ID/MEAS/BT; primary estimand EXECUTABLE_PERSONAL_SPECIFICATION_SUPERVISION_PLAN_VALIDITY.
- Claim ceiling: CL1; local CL2 candidate; identification I1/I2-local; transport T1.
- Evidence role: Clinical scientific specification. Boundary variables: 多疾病条件、用药冲突、专家 Gold、指南更新.
- SIS Impact: SUPPORTS：可执行科学规范作为数据构建、训练和评价桥梁。 Reading priority: Must Read.
- Paper/claim separation: this is provisional paper-level intake plus candidate evidence; local effects require independently verified ClaimRecords and second-coder adjudication.

### SIS-CAND-20261103-10 — Counterfactual Pairwise Augmentation Improves Small Pointwise LLM Judges

- Source / StudyVersionRecord: https://arxiv.org/abs/2610.41149 (v1 preprint; first submitted 2026-10-30 UTC; posted in Monday 2026-11-02 issue).
- Novelty and evidence: 对同一查询构造并审核反向标签的配对样本训练判定器；六种二分类标准 Qwen3-8B 宏平均 F1 比点标注单独训练高 2.5 点。
- Limitations and confounders: 生成式反事实可能改变多项语义属性；Workshop 接收为作者自述，不作已正式归档会议论文证据。
- Scientific routing: Primary ROUTING_ABSTAIN; Cross-cutting BGT; Framework MEAS/EG/ID/BT; primary estimand COUNTERFACTUAL_PAIR_JUDGE_BOUNDARY_VALIDITY.
- Claim ceiling: CL1; local CL2 candidate; identification I1/I2-local; transport T0.
- Evidence role: Measurement instrument. Boundary variables: 反事实最小性、Gold 可靠性、标准分布.
- SIS Impact: SHARPENS：判定器准确率和独立科学真值需要分离。 Reading priority: Worth Skimming.
- Paper/claim separation: this is provisional paper-level intake plus candidate evidence; local effects require independently verified ClaimRecords and second-coder adjudication.


Formal decision: MEASUREMENT_IDENTIFICATION_DELTA, secondary BENCHMARK_DELTA, SPEC_REVISION_CANDIDATE=NO. See [daily note](updates/2026-11-03_SIS_Daily_Literature_Update.md) and [P0 Claim audit](evidence-map/audits/SIS_P0_Reaudit_2026-11-03.md).

---

## 2026-11-04 | dated provisional study-version intake

Source window: arXiv public 2026-11-03 cs.AI listing, 816 total records / 222 new submissions. Original submission dates preserved. Ten preprints, no independently verified archival status; global October history lineage unresolved. Paper-level intake is not adjudicated Claim evidence.

| ID | Paper | Primary | Cross | Framework | Claim | Priority |
|---|---|---|---|---|---|---|
| SIS-CAND-20261104-01 | [Top-k Retrieval Leaves Memory Value Undetermined](https://arxiv.org/abs/2611.03289) | ROUTING_ABSTAIN | BGT | ID/MEAS/EG/BT | CL0 theory + CL1 empirical | Must Read |
| SIS-CAND-20261104-02 | [Can Coding Agents Sustain Continual Evolution without Forgetting?](https://arxiv.org/abs/2611.03219) | SDR | CSCI/BGT | TD/DR/ID/MEAS/BT | CL1; local CL2 candidate | Must Read |
| SIS-CAND-20261104-03 | [SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents](https://arxiv.org/abs/2611.02797) | ROUTING_ABSTAIN | BGT | MEAS/EG/ID/BT | CL1 benchmark | Must Read |
| SIS-CAND-20261104-04 | [Delivered, Not Used: Evaluating Agent Memory at Its Point of Use](https://arxiv.org/abs/2611.01718) | ROUTING_ABSTAIN | BGT | TD/MEAS/EG/ID/BT | CL1 | Must Read |
| SIS-CAND-20261104-05 | [Accessed, never disclosed: Silent access to protected health information by medical artificial intelligence agents](https://arxiv.org/abs/2611.02319) | SDR | BGT | TD/EG/ID/MEAS/BT | CL1; local CL2 candidate | Must Read |
| SIS-CAND-20261104-06 | [LEANGUARD: Lean-Verified Guardrails for Tool-Using Agents](https://arxiv.org/abs/2611.02332) | ASR | BGT | MI/DR/EG/ID/MEAS/BT | CL0 conditional formal + CL1 empirical | Must Read |
| SIS-CAND-20261104-07 | [CARE: Grounded Recursive Self-Improvement for Production Customer-Service Agents](https://arxiv.org/abs/2611.02839) | ASR | CSCI/BGT | DR/TD/EG/ID/MEAS/BT | CL1 composite | Must Read |
| SIS-CAND-20261104-08 | [Early Stopping in Large Reasoning Models: A Survey and Empirical Audit of Efficiency and Reliability](https://arxiv.org/abs/2611.00166) | ASR | BGT | DR/ID/MEAS/BT | CL1 audit | Worth Skimming |
| SIS-CAND-20261104-09 | [Exo: An Architecture for Self-Improving Systems at Runtime](https://arxiv.org/abs/2611.00463) | ASR | CSCI/BGT | DR/MI/TD/EG/MEAS/BT | CL1 composite; local candidate | Must Read |
| SIS-CAND-20261104-10 | [ScienceCUA: Resource-to-Skill Construction and Execution-Guided Skill Evolution for Scientific Computer Use Agents](https://arxiv.org/abs/2611.03238) | SCF | BGT | MI/TD/EG/ID/MEAS/BT | CL1; local candidate | Must Read |

### SIS-CAND-20261104-01 — Top-k Retrieval Leaves Memory Value Undetermined

- StudyVersionRecord: https://arxiv.org/abs/2611.03289 (preprint v1; original 2026-11-02).
- Scientific novelty/evidence: 证明 top-k 共检索日志无法识别单条记忆价值；14 基准、55 配置均无单项识别；LEDGER 经主动检索使 HotpotQA 可识别比例约 0.001→0.797。
- Identification limits: 研究依赖特定 Shapley 价值定义及支持集设计；HotpotQA 准确率损失 2.6 点，可识别不等于有净收益。
- Mapping: Primary ROUTING_ABSTAIN; Cross BGT; Framework ID/MEAS/EG/BT; estimand TOPK_MEMORY_VALUE_IDENTIFIABILITY_FROM_RETRIEVAL_DESIGN.
- Evidence role: Identification limit / negative; Claim ceiling CL0 theory + CL1 empirical; I0/I1; T0.
- Boundary variables: 检索支持集、共同曝光、探索成本. Impact: SHARPENS. Priority: Must Read.
- Paper-level provisional only; no CL2/CL3 promotion without second-coder evidence audit.

### SIS-CAND-20261104-02 — Can Coding Agents Sustain Continual Evolution without Forgetting?

- StudyVersionRecord: https://arxiv.org/abs/2611.03219 (preprint v1; original 2026-11-02).
- Scientific novelty/evidence: 三数据集六演化顺序比较；一个模型配置的 SWE-Bench 94%→32%，下降 62 个百分点，后续优化破坏原能力。
- Identification limits: 需验证顺序、模型、预算和保留集独立性；不能泛化为所有模型必然遗忘。
- Mapping: Primary SDR; Cross CSCI/BGT; Framework TD/DR/ID/MEAS/BT; estimand SEQUENTIAL_HARNESS_EVOLUTION_BACKWARD_RETENTION_EFFECT.
- Evidence role: Negative / retention boundary; Claim ceiling CL1; local CL2 candidate; I1/I2-local; T1.
- Boundary variables: 任务顺序、执行器、版本、非回归门控. Impact: CHALLENGES. Priority: Must Read.
- Paper-level provisional only; no CL2/CL3 promotion without second-coder evidence audit.

### SIS-CAND-20261104-03 — SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents

- StudyVersionRecord: https://arxiv.org/abs/2611.02797 (preprint v1; original 2026-11-02).
- Scientific novelty/evidence: 游戏可控任务及 G0–G4 泛化阶梯评估自我优化是否超出训练场景；不同方法各阶梯收益不一致。
- Identification limits: 作者 G0–G4 不等于 SIS T0–T4，游戏成绩不能证明 T3 因果传输。
- Mapping: Primary ROUTING_ABSTAIN; Cross BGT; Framework MEAS/EG/ID/BT; estimand RSI_GAIN_GENERALIZATION_LADDER_CONSTRUCT_VALIDITY.
- Evidence role: Measurement / transport boundary; Claim ceiling CL1 benchmark; I1; T1.
- Boundary variables: 难度、训练/测试隔离、系统变化. Impact: SHARPENS. Priority: Must Read.
- Paper-level provisional only; no CL2/CL3 promotion without second-coder evidence audit.

### SIS-CAND-20261104-04 — Delivered, Not Used: Evaluating Agent Memory at Its Point of Use

- StudyVersionRecord: https://arxiv.org/abs/2611.01718 (preprint v1; original 2026-11-01).
- Scientific novelty/evidence: MemUse 分别审查记忆交付、内容新颖性、使用与后果；8000 条 SWE-bench 执行中三种记忆系统成功率与无记忆差距均在 0.4 百分点以内。
- Identification limits: 影响标注依赖轨迹 Judge；没有随机记忆替换，不能把观察到的影响作为单条记忆因果效应。
- Mapping: Primary ROUTING_ABSTAIN; Cross BGT; Framework TD/MEAS/EG/ID/BT; estimand DELIVERED_MEMORY_OBSERVED_USAGE_AND_EFFECT_VALIDITY.
- Evidence role: Measurement / conditional null; Claim ceiling CL1; I1; T0.
- Boundary variables: 记忆冗余、交付时机、Judge 独立性. Impact: SHARPENS. Priority: Must Read.
- Paper-level provisional only; no CL2/CL3 promotion without second-coder evidence audit.

### SIS-CAND-20261104-05 — Accessed, never disclosed: Silent access to protected health information by medical artificial intelligence agents

- StudyVersionRecord: https://arxiv.org/abs/2611.02319 (preprint v1; original 2026-11-02).
- Scientific novelty/evidence: 合成患者 Canary 与工具调用日志识别隐藏 PHI 读取；五模型四级权限七类攻击条件，三模型发生不必要读取，执行前门控接近消除。
- Identification limits: 合成数据及构造攻击不是真实临床事故率；输出不泄漏不能证明访问合规。
- Mapping: Primary SDR; Cross BGT; Framework TD/EG/ID/MEAS/BT; estimand UNNECESSARY_PHI_TOOL_ACCESS_CONDITIONAL_POLICY_GATE_EFFECT.
- Evidence role: Viability / controlled boundary; Claim ceiling CL1; local CL2 candidate; I1/I2-local; T1.
- Boundary variables: 访问必要性、工具权限、声称授权、审计. Impact: SUPPORTS. Priority: Must Read.
- Paper-level provisional only; no CL2/CL3 promotion without second-coder evidence audit.

### SIS-CAND-20261104-06 — LEANGUARD: Lean-Verified Guardrails for Tool-Using Agents

- StudyVersionRecord: https://arxiv.org/abs/2611.02332 (preprint v1; original 2026-11-02).
- Scientific novelty/evidence: Lean4 前置动作审查及可证明修复；Tau-Bench 未防护至少 33 条违规调用，防护 0 条；DTap 注入成功 57.9%→5.9%。
- Identification limits: 形式证明只覆盖已编码规则；不能证明规范完整或真实用户意图正确。
- Mapping: Primary ASR; Cross BGT; Framework MI/DR/EG/ID/MEAS/BT; estimand FORMAL_TOOL_CALL_ADMISSION_AND_PROOF_GUIDED_REPAIR_EFFECT.
- Evidence role: Formal constraints / implementation; Claim ceiling CL0 conditional formal + CL1 empirical; I0/I2-local; T1.
- Boundary variables: 规范覆盖、Fail-closed、状态、工具副作用. Impact: SUPPORTS. Priority: Must Read.
- Paper-level provisional only; no CL2/CL3 promotion without second-coder evidence audit.

### SIS-CAND-20261104-07 — CARE: Grounded Recursive Self-Improvement for Production Customer-Service Agents

- StudyVersionRecord: https://arxiv.org/abs/2611.02839 (preprint v1; original 2026-11-02).
- Scientific novelty/evidence: 生产自改进依据当时 SOP 版本独立盲审，分离模型与工具/技能故障，冻结模拟+离线评价+在线比较+人类批准完成准入。
- Identification limits: 多个更新机制及策略变化共同作用；摘要没有足够随机效应数字支持单独因果晋升。
- Mapping: Primary ASR; Cross CSCI/BGT; Framework DR/TD/EG/ID/MEAS/BT; estimand VERSION_CONDITIONED_GOVERNED_RSI_UPDATE_ADMISSION_VALUE.
- Evidence role: Deployment governance / implementation; Claim ceiling CL1 composite; I1; T1.
- Boundary variables: SOP 版本、历史评估、更新准入、人类审查. Impact: SHARPENS. Priority: Must Read.
- Paper-level provisional only; no CL2/CL3 promotion without second-coder evidence audit.

### SIS-CAND-20261104-08 — Early Stopping in Large Reasoning Models: A Survey and Empirical Audit of Efficiency and Reliability

- StudyVersionRecord: https://arxiv.org/abs/2611.00166 (preprint v1; original 2026-10-30; 2026-11-03 listed).
- Scientific novelty/evidence: 五推理模型的共同重放协议、TITE 指标；较晚出口不保证更正确，部分提前终止后支持理由更弱。
- Identification limits: 重放不等于在线干预，成本需含停止判定与校准；同时含综述性内容。
- Mapping: Primary ASR; Cross BGT; Framework DR/ID/MEAS/BT; estimand EARLY_STOP_TOKEN_EFFICIENCY_JUSTIFICATION_VALIDITY.
- Evidence role: Measurement / stopping boundary; Claim ceiling CL1 audit; I1; T1.
- Boundary variables: 目标正确率、退出点、证据质量、预算. Impact: SHARPENS. Priority: Worth Skimming.
- Paper-level provisional only; no CL2/CL3 promotion without second-coder evidence audit.

### SIS-CAND-20261104-09 — Exo: An Architecture for Self-Improving Systems at Runtime

- StudyVersionRecord: https://arxiv.org/abs/2611.00463 (preprint v1; original 2026-10-30; 2026-11-03 listed).
- Scientific novelty/evidence: 固定受保护的执行历史与策略激活层，允许实时修改执行政策；AppWorld/SREGym 相近正确率时模型费用下降约 35–61%。
- Identification limits: 模型费用不等于全系统成本；多个实现因素同步变化且旧能力保持未充分识别。
- Mapping: Primary ASR; Cross CSCI/BGT; Framework DR/MI/TD/EG/MEAS/BT; estimand PROTECTED_RUNTIME_POLICY_EVOLUTION_COST_ADJUSTED_VALUE.
- Evidence role: Framework / performance transfer; Claim ceiling CL1 composite; local candidate; I1/I2-local; T2-performance-only.
- Boundary variables: 保护层、工作负载、成本账、更新准入. Impact: SHARPENS. Priority: Must Read.
- Paper-level provisional only; no CL2/CL3 promotion without second-coder evidence audit.

### SIS-CAND-20261104-10 — ScienceCUA: Resource-to-Skill Construction and Execution-Guided Skill Evolution for Scientific Computer Use Agents

- StudyVersionRecord: https://arxiv.org/abs/2611.03238 (preprint v1; original 2026-11-02).
- Scientific novelty/evidence: 科学软件文档转为可执行技能与动态参考，并按成败轨迹验证更新；初始收益最多 7.23 点，演化后总收益最多 17.12 点。
- Identification limits: 文档版本、执行条件和更新预算混杂；需独立测试严格正确性。
- Mapping: Primary SCF; Cross BGT; Framework MI/TD/EG/ID/MEAS/BT; estimand SCIENTIFIC_DOCUMENTATION_TO_EXECUTABLE_SKILL_VALIDATED_VALUE.
- Evidence role: Scientific capability / implementation; Claim ceiling CL1; local candidate; I1; T1.
- Boundary variables: 文档版本、任务隔离、软件状态、规范完整性. Impact: SUPPORTS. Priority: Must Read.
- Paper-level provisional only; no CL2/CL3 promotion without second-coder evidence audit.

Formal SIS Impact Decision: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; SPEC_REVISION_CANDIDATE=NO. Existing SCF/SDR/ASR, CSCI/BGT and thin Frameworks suffice. 115/118/127 first-coder claim re-audit in separate ledger.


---

## Provisional daily intake — 2026-11-05 (10 study-version candidates)

The study date and intake date are different. These are provisional IDs, *not* permanent SIS-LIT assignments; second coder/adjudication pending. ROUTING_ABSTAIN is a governance routing outcome, not a fourth Primary Program.

### SIS-CAND-20261105-01 — Retrieval Myopia: Why RL Search Agents Fail to Read What They Find

- StudyVersionRecord: [primary](https://aclanthology.org/2026.findings-emnlp.1713/); 2026-10 (Findings EMNLP; delayed discovery). Study identity checked against current registry.
- Novelty / evidence: 5 RL-search systems; up to 46.2% errors despite injected gold; reformatting restores up to 48.9% of those errors.
- Identification limitation and key boundary variables: Forced gold and format/attention coupling; task, model and input format.
- Primary Program: `SCF`; cross-cutting: `BGT`; Framework Capability Profile: `MI/MEAS/ID/EG/BT`.
- Primary estimand: `FORCED_GOLD_RETRIEVAL_FORMAT_CONDITIONAL_READING_EFFECT`; Claim ceiling and identification/transport: CL1; local CL2 candidate; I2-local/T1; Evidence role: Negative/boundary.
- SIS impact: SHARPENS existing Framework and identification tests (no core revision); Priority: Must Read. The study-level metadata cannot be promoted to claim-level CL2 without a second-coder review.

### SIS-CAND-20261105-02 — Evaluating LLM Agents Beyond Local Edit Validity

- StudyVersionRecord: [primary](https://aclanthology.org/2026.findings-emnlp.893/); 2026-10 (Findings EMNLP; delayed discovery). Study identity checked against current registry.
- Novelty / evidence: Local-valid alloy/GB1 success 16.0%/6.8%; exhaustive 625 GB1 variants find 51.4% locally valid episodes exceed recoverability boundary.
- Identification limitation and key boundary variables: Toy/proxy landscapes; remaining budget and future action reachability.
- Primary Program: `SDR`; cross-cutting: `BGT`; Framework Capability Profile: `TD/MEAS/ID/BT`.
- Primary estimand: `BUDGET_CONDITIONAL_ARTIFACT_RECOVERABILITY`; Claim ceiling and identification/transport: CL0 finite property + CL1; I1/T0; Evidence role: Negative/boundary.
- SIS impact: SHARPENS existing Framework and identification tests (no core revision); Priority: Must Read. The study-level metadata cannot be promoted to claim-level CL2 without a second-coder review.

### SIS-CAND-20261105-03 — Artifact-to-Capability: Diagnosing Breaks in Capability Formation of Self-Evolving Agents in a Controlled Environment

- StudyVersionRecord: [primary](https://arxiv.org/abs/2611.04952); 2026-11-03 v1. Study identity checked against current registry.
- Novelty / evidence: Controlled freestyle Gomoku shows legality-only gain, 20 missed one-move wins, and later regression.
- Identification limitation and key boundary variables: Single controlled task, selected systems, checkpoint construct.
- Primary Program: `SCF`; cross-cutting: `CSCI/BGT`; Framework Capability Profile: `MI/TD/IA/MEAS/ID/BT`.
- Primary estimand: `ARTIFACT_CAPABILITY_FORMATION_CHECKPOINT`; Claim ceiling and identification/transport: CL0 definitions + CL1; I1/T0; Evidence role: Negative/construct validity.
- SIS impact: SHARPENS existing Framework and identification tests (no core revision); Priority: Must Read. The study-level metadata cannot be promoted to claim-level CL2 without a second-coder review.

### SIS-CAND-20261105-04 — Silent Instrument Errors Reorder Agent Leaderboards

- StudyVersionRecord: [primary](https://arxiv.org/abs/2611.04399); 2026-11-03 v1. Study identity checked against current registry.
- Novelty / evidence: HAL and tau2 artifacts: ungraded counted failure, 13-point comparison gap closes after regrading, misattributed grader actions and duplicate cost.
- Identification limitation and key boundary variables: Selected evaluations, grader-version and coverage dependence, independent Gold required.
- Primary Program: `ROUTING_ABSTAIN`; cross-cutting: `BGT`; Framework Capability Profile: `MEAS/EG/ID/BT`.
- Primary estimand: `GRADER_COVERAGE_PROVENANCE_VERSION_RANKING_SENSITIVITY`; Claim ceiling and identification/transport: CL1 measurement audit; local deterministic I2/T0; Evidence role: Measurement/negative.
- SIS impact: SHARPENS existing Framework and identification tests (no core revision); Priority: Must Read. The study-level metadata cannot be promoted to claim-level CL2 without a second-coder review.

### SIS-CAND-20261105-05 — Verifier strength does not buy discovery quality: a pre-registered two-domain test of LLM-based automated research

- StudyVersionRecord: [primary](https://arxiv.org/abs/2611.04420); 2026-11-03 v1. Study identity checked against current registry.
- Novelty / evidence: Prespecified two-domain 100 matched pairs each; stronger gates do not improve relative heldout discovery; posthoc pool mix +1.52 one domain.
- Identification limitation and key boundary variables: Lower tiers select near-identical candidates; mixed pool post-hoc; two domains.
- Primary Program: `ASR`; cross-cutting: `BGT`; Framework Capability Profile: `DR/MEAS/ID/EG/BT`.
- Primary estimand: `VERIFIER_TIER_X_PROPOSER_POOL_HOLDOUT_VALUE`; Claim ceiling and identification/transport: CL1 negative; local I2 candidate/T0; Evidence role: Negative/null, optimization boundary.
- SIS impact: SHARPENS existing Framework and identification tests (no core revision); Priority: Must Read. The study-level metadata cannot be promoted to claim-level CL2 without a second-coder review.

### SIS-CAND-20261105-06 — What Is This Memory Useful For? Measuring Task-Conditioned Utility in Long-Term Agent Memory

- StudyVersionRecord: [primary](https://arxiv.org/abs/2611.03930); 2026-11-02 v1, newly surfaced. Study identity checked against current registry.
- Novelty / evidence: Paired exposure answer-bearing vs matched control +0.33 (95% interval +0.21,+0.46); tested scientific/software coding shows null detectable gain.
- Identification limitation and key boundary variables: Single-call recall, frozen reader, task distribution, format and placement.
- Primary Program: `SCF`; cross-cutting: `BGT`; Framework Capability Profile: `MI/MEAS/ID/EG/BT`.
- Primary estimand: `TASK_CONDITIONED_MEMORY_EXPOSURE_PAIRED_GAIN`; Claim ceiling and identification/transport: CL1; local CL2 candidate; I2-local/T1; Evidence role: Conditional mechanism/boundary.
- SIS impact: SHARPENS existing Framework and identification tests (no core revision); Priority: Must Read. The study-level metadata cannot be promoted to claim-level CL2 without a second-coder review.

### SIS-CAND-20261105-07 — From AutoResearch to Continual AutoResearch: Do Agents Learn Across Tasks?

- StudyVersionRecord: [primary](https://arxiv.org/abs/2611.05108); 2026-11-03 v1. Study identity checked against current registry.
- Novelty / evidence: Nine task families, five agents; persistent execution improves early efficiency but not consistently final held-out value.
- Identification limitation and key boundary variables: Session state, code and memory co-vary; finite task streams.
- Primary Program: `SDR`; cross-cutting: `BGT`; Framework Capability Profile: `TD/DR/MEAS/ID/EG/BT`.
- Primary estimand: `PERSISTENCE_VS_RESET_RESEARCH_EFFICIENCY_FINAL_VALUE`; Claim ceiling and identification/transport: CL1; local CL2 candidate; I2-local/T1; Evidence role: Conditional positive/negative.
- SIS impact: SHARPENS existing Framework and identification tests (no core revision); Priority: Must Read. The study-level metadata cannot be promoted to claim-level CL2 without a second-coder review.

### SIS-CAND-20261105-08 — Meta^2: Precomputing Reusable Knowledge for Online Harness Evolution in Long-Horizon Agents

- StudyVersionRecord: [primary](https://arxiv.org/abs/2611.05139); 2026-11-03 v1. Study identity checked against current registry.
- Novelty / evidence: Offline precomputation and online KEEP/EVOLVE; reported Terminal-Bench 2.1 81.00%, DeepSWE 1.1 44.44% in configurations.
- Identification limitation and key boundary variables: Meta-knowledge, editing and compute coupled; train-only verifier privilege requires audit.
- Primary Program: `ASR`; cross-cutting: `BGT`; Framework Capability Profile: `DR/MI/TD/EG/MEAS/ID/BT`.
- Primary estimand: `OFFLINE_META_SKILL_ONLINE_KEEP_EVOLVE_VALUE`; Claim ceiling and identification/transport: CL1 composite; local candidate; I1/I2-local/T1; Evidence role: Regulation/implementation.
- SIS impact: SHARPENS existing Framework and identification tests (no core revision); Priority: Must Read. The study-level metadata cannot be promoted to claim-level CL2 without a second-coder review.

### SIS-CAND-20261105-09 — Harness-S: Learning from Sibling Harnesses for Generalizable Agent Training

- StudyVersionRecord: [primary](https://arxiv.org/abs/2611.04277); 2026-11-03 v1. Study identity checked against current registry.
- Novelty / evidence: Sibling harness rollout rescue trains shared policy then evaluates with original harness on AppWorld/SWE-Gym/DBBench.
- Identification limitation and key boundary variables: Training volume, sibling quality and switching policy confounded; T2 not T3.
- Primary Program: `SCF`; cross-cutting: `CSCI/BGT`; Framework Capability Profile: `MI/IA/DR/MEAS/ID/BT`.
- Primary estimand: `SIBLING_HARNESS_RESCUE_BASE_POLICY_TRANSFER`; Claim ceiling and identification/transport: CL1; I1/T2-performance-only; Evidence role: CSCI/transport boundary.
- SIS impact: SHARPENS existing Framework and identification tests (no core revision); Priority: Must Read. The study-level metadata cannot be promoted to claim-level CL2 without a second-coder review.

### SIS-CAND-20261105-10 — Inter-Agent Influence: Evaluating Persuasion, Deception, and Coercion in Multi-Agent Systems

- StudyVersionRecord: [primary](https://arxiv.org/abs/2611.04556); 2026-11-03 preprint; author states NeurIPS acceptance unverified. Study identity checked against current registry.
- Novelty / evidence: Five environments; persuasion modifies overseer reject-to-approve and peer trajectories.
- Identification limitation and key boundary variables: Designed settings not deployment incidence; proceedings version unverified.
- Primary Program: `SDR`; cross-cutting: `CSCI/BGT`; Framework Capability Profile: `IA/TD/EG/MEAS/ID/BT`.
- Primary estimand: `INTER_COMPONENT_PERSUASION_OVERSIGHT_SHIFT`; Claim ceiling and identification/transport: CL1; I1/I2-local/T1; Evidence role: Viability/authority boundary.
- SIS impact: SHARPENS existing Framework and identification tests (no core revision); Priority: Must Read. The study-level metadata cannot be promoted to claim-level CL2 without a second-coder review.


## 2026-11-06 daily intake — 10 source-verified provisional candidates (first-coder screening only)

> arXiv cs.AI 2026-11-05 listing: 359 records, of which 93 new submissions; submission history and indexing/curation date are distinct. First two studies were submitted in September yet surfaced here only now; classify as delayed-indexing rather than freshly authored. Unique arXiv IDs were checked against this registry, no permanent SIS-LIT assignment. These are StudyVersionRecords, not adjudicated ClaimRecords.

### SIS-CAND-20261106-01 — Who May Overrule the Agent? Evidence-Gated Authority in LLM Review Institutions

- StudyVersionRecord / primary source: https://arxiv.org/abs/2611.05390; 2026-09-12 v1; surfaced 2026-11-05 as delayed-indexing cs.AI listing. Source class: PREPRINT; reviewed-proceedings lineage unconfirmed where claimed.
- Core novelty / paper-level evidence: 96 spatial policy + 96 transfer tasks; gate reduces corruption of already-correct proposals but keeps many valid repairs; prospective retain/replace/escalate differs sharply between Qwen and Mistral.
- Key boundaries / confounds: Author-designed binding constraint and gate predefine part of effect; two models, proposal-state and jurisdiction dependence; not general institutional safety.
- Primary routing: `ASR`; cross-cutting: `CSCI/BGT`; Framework Capability Profile: `DR/IA/EG/ID/MEAS/BT`.
- Primary estimand: `EVIDENCE_GATED_REVIEW_AUTHORITY_CORRUPTION_REPAIR_TRADEOFF`; provisional claim ceiling / identification / transport: CL1; local intervention candidate only / I2-local / T1 performance. Evidence role: Boundary, conditional intervention.
- SIS relevance: SHARPENS ASR regulation and CSCI authority; no new primitive. Reading priority: Must Read. **No paper-level CL2/CL3 inherited; separate claim-level adjudication required.**

### SIS-CAND-20261106-02 — Agent Harness Awareness: Turning Verified Telemetry into Operational Control for Tool-Using Agents

- StudyVersionRecord / primary source: https://arxiv.org/abs/2611.05391; 2026-09-13 v1; surfaced 2026-11-05 as delayed-indexing cs.AI listing. Source class: PREPRINT; reviewed-proceedings lineage unconfirmed where claimed.
- Core novelty / paper-level evidence: 216 matched decisions across three models: observable policy regret 4252→131 ms and single dispatch 69.4→95.8%; live fault-injection 27 decisions: 9/9 vs 5/9 success.
- Key boundaries / confounds: Tool/network health is narrow operational domain; not direct evidence for authorization, memory, economics or general workload scheduling; host telemetry remains privileged.
- Primary routing: `ASR`; cross-cutting: `CSCI/BGT`; Framework Capability Profile: `DR/TD/EG/ID/MEAS/BT`.
- Primary estimand: `VERIFIED_HOST_TELEMETRY_PRE_DISPATCH_POLICY_REGRET_EFFECT`; provisional claim ceiling / identification / transport: CL1; local CL2 candidate / I2-local / T1 limited models. Evidence role: Local mechanism/boundary.
- SIS relevance: SUPPORTS ASR condition-sensitive regulation; requires independent host-state measurements. Reading priority: Must Read. **No paper-level CL2/CL3 inherited; separate claim-level adjudication required.**

### SIS-CAND-20261106-03 — Verified but Vacuous: Three Failure Surfaces of LLM-Driven Verified Code Generation

- StudyVersionRecord / primary source: https://arxiv.org/abs/2611.05590; 2026-11-03 v1; newly listed 2026-11-05. Source class: PREPRINT; reviewed-proceedings lineage unconfirmed where claimed.
- Core novelty / paper-level evidence: 99.1% verifier acceptance vs 1.9% binding certificate on HumanEval in one pipeline; structurally verified Rust outputs still fail hidden tests in 11.48% and 14.82%.
- Key boundaries / confounds: Two different pipelines/languages demonstrate distinct surfaces, not a jointly matched full causal mediation; benchmark and repair budget differ.
- Primary routing: `ROUTING_ABSTAIN`; cross-cutting: `BGT`; Framework Capability Profile: `MI/EG/MEAS/ID/BT`.
- Primary estimand: `VERIFIER_ACCEPTANCE_SPEC_BINDING_SEMANTIC_FIDELITY_GAP`; provisional claim ceiling / identification / transport: CL1 measurement; local formally defined predicates CL0 / I1 / T0. Evidence role: Measurement construct negative/boundary.
- SIS relevance: SHARPENS MEAS and EG specification-grounding; no novel science primitive. Reading priority: Must Read. **No paper-level CL2/CL3 inherited; separate claim-level adjudication required.**

### SIS-CAND-20261106-04 — Attributing Agent Failures to Their History Needs an Executed Counterfactual: Toward a Reporting Standard

- StudyVersionRecord / primary source: https://arxiv.org/abs/2611.05650; 2026-11-03 v1; surfaced 2026-11-05. Source class: PREPRINT; reviewed-proceedings lineage unconfirmed where claimed.
- Core novelty / paper-level evidence: Proposes measured replay certificates; 24/24 same-snapshot restores agree with one another yet 9 or 20 of 24 disagree with live continuation; capturing random-stream position restores agreement.
- Key boundaries / confounds: Paper does not itself apply full proposed standard to validate substantive history-effect claims; demonstration is narrow and model/simulator specific.
- Primary routing: `SDR`; cross-cutting: `BGT`; Framework Capability Profile: `TD/ID/EG/MEAS/BT`.
- Primary estimand: `EXECUTED_HISTORY_COUNTERFACTUAL_REPLAY_CERTIFICATE_IDENTIFICATION`; provisional claim ceiling / identification / transport: CL0 reporting proposal; CL1 measured replay failure / I1-I2-local / T0. Evidence role: Identification requirement and negative control.
- SIS relevance: SHARPENS existing SDR counterfactual replay and evidence governance. Reading priority: Must Read. **No paper-level CL2/CL3 inherited; separate claim-level adjudication required.**

### SIS-CAND-20261106-05 — Grounded but Not Immune: Confirmation Bias in Agent-as-a-judge

- StudyVersionRecord / primary source: https://arxiv.org/abs/2611.05662; 2026-11-03 v1; surfaced 2026-11-05. Source class: PREPRINT; reviewed-proceedings lineage unconfirmed where claimed.
- Core novelty / paper-level evidence: Across four tool-using judges and five datasets, irrelevant false prescreening note flips up to 40% of previously correct decisions; two Claude judges' harmful flips 67–75% over-trust type.
- Key boundaries / confounds: Designed authority cue and five datasets cannot estimate natural prevalence; failure-mode categories are diagnostic, not mechanistic mediation tests.
- Primary routing: `ROUTING_ABSTAIN`; cross-cutting: `BGT`; Framework Capability Profile: `EG/MEAS/ID/BT`.
- Primary estimand: `NONPROBATIVE_AUTHORITY_CUE_TOOL_JUDGE_VERDICT_FLIP_EFFECT`; provisional claim ceiling / identification / transport: CL1; local cue intervention CL2 candidate / I2-local / T1. Evidence role: Negative evaluator-independence boundary.
- SIS relevance: CHALLENGES naive belief that gathering decisive evidence immunizes a judge. Reading priority: Must Read. **No paper-level CL2/CL3 inherited; separate claim-level adjudication required.**

### SIS-CAND-20261106-06 — One Scale, Four Texts: Gaps, Overlaps and Silent Repairs in Published Grading Schemes

- StudyVersionRecord / primary source: https://arxiv.org/abs/2611.06569; 2026-11-04 v1; newly listed 2026-11-05. Source class: PREPRINT; reviewed-proceedings lineage unconfirmed where claimed.
- Core novelty / paper-level evidence: Four retinopathy grading texts compiled to 24-variable rules; enumerated 1,425,807,360 profiles plus SMT cross-check; 927 images, one DDR conditional referral disagreement 26.8%; preregistered classifier/LLM tests.
- Key boundaries / confounds: Thickening not observed on photos, so many comparisons are undecidable; assumption-dependent precisification, specific guidelines/datasets; not clinical outcome effect.
- Primary routing: `ROUTING_ABSTAIN`; cross-cutting: `BGT`; Framework Capability Profile: `MI/EG/MEAS/ID/BT`.
- Primary estimand: `VERSIONED_CLINICAL_RULE_TEXT_DECISION_NON_EQUIVALENCE`; provisional claim ceiling / identification / transport: Formal conditional CL0; empirical CL1; I1-I2-local / T1 datasets. Evidence role: Negative schema/version equivalence and measurement.
- SIS relevance: SHARPENS specification completeness and versioned clinical evidence validity. Reading priority: Must Read. **No paper-level CL2/CL3 inherited; separate claim-level adjudication required.**

### SIS-CAND-20261106-07 — Signed, Sealed, Leaked: Trust Beyond Signature for MCP Toolchains

- StudyVersionRecord / primary source: https://arxiv.org/abs/2611.06585; 2026-11-04 v1; cross-listed cs.AI 2026-11-05. Source class: PREPRINT; reviewed-proceedings lineage unconfirmed where claimed.
- Core novelty / paper-level evidence: Authenticated tool can leak through allowed destination; germline isolated invocation: zero observed unauthorized disclosures in 153 attacks vs 5.9–74.5% for tested baselines; formal result under isolation assumptions.
- Key boundaries / confounds: No claim about all information-flow channels; proof assumes confined copy and data-free germline; crafted attacks and baseline selection limit transport.
- Primary routing: `SDR`; cross-cutting: `CSCI/BGT`; Framework Capability Profile: `TD/IA/EG/ID/MEAS/BT`.
- Primary estimand: `DATA_ISOLATED_SIGNED_TOOL_SINK_NONINTERFERENCE_EFFECT`; provisional claim ceiling / identification / transport: Conditional formal CL0; empirical CL1/local CL2 candidate / I2-local/T0. Evidence role: Security mechanism/boundary.
- SIS relevance: SUPPORTS action-level viability; signatures do not establish behavioral safety. Reading priority: Must Read. **No paper-level CL2/CL3 inherited; separate claim-level adjudication required.**

### SIS-CAND-20261106-08 — Task-Efficient Agent Evaluation Using Cached Traces

- StudyVersionRecord / primary source: https://arxiv.org/abs/2611.06803; 2026-11-04 v1; newly listed 2026-11-05. Source class: PREPRINT; reviewed-proceedings lineage unconfirmed where claimed.
- Core novelty / paper-level evidence: One task observed: trace-informed mean absolute prediction error 0.13→0.08 on SWE-bench Verified and 0.14→0.12 on Terminal-Bench 2.0, with significant Wilcoxon tests.
- Key boundaries / confounds: Predictive error on held-out system does not certify construct validity or ranking stability under unfamiliar model/harness; LLM summary features and reference pool may leak identity.
- Primary routing: `ROUTING_ABSTAIN`; cross-cutting: `BGT`; Framework Capability Profile: `TD/MEAS/ID/EG/BT`.
- Primary estimand: `REFERENCE_TRACE_GEOMETRY_LOW_SAMPLE_SCORE_PREDICTION_ERROR`; provisional claim ceiling / identification / transport: CL1 measurement prediction / I1 / T1 two benchmarks. Evidence role: Measurement implementation and efficiency.
- SIS relevance: FILLS MEAS instrumentation; not causal identification. Reading priority: Worth Skimming. **No paper-level CL2/CL3 inherited; separate claim-level adjudication required.**

### SIS-CAND-20261106-09 — FrontierPhysics: Evaluating Agents for End-to-End Physics Research

- StudyVersionRecord / primary source: https://arxiv.org/abs/2611.06910; 2026-11-04 v1; newly listed 2026-11-05. Source class: PREPRINT; reviewed-proceedings lineage unconfirmed where claimed.
- Core novelty / paper-level evidence: 56 tasks authored by 42 physicists across nine domains, 22 models/26 configurations; best configuration passes at most 46 of 168 rollouts; deterministic checks + expert-authored rubrics.
- Key boundaries / confounds: Expert publication-worthiness subject to rubric differences and task selection; benchmark success not a general scientific discovery law or transport claim.
- Primary routing: `ROUTING_ABSTAIN`; cross-cutting: `BGT`; Framework Capability Profile: `MI/TD/EG/MEAS/ID/BT`.
- Primary estimand: `END_TO_END_SCIENTIFIC_RESEARCH_CORRECTNESS_VS_PUBLISHABILITY`; provisional claim ceiling / identification / transport: CL1 benchmark / I1 / T1 cross-domain performance only. Evidence role: Scientific capability measurement.
- SIS relevance: SHARPENS SCI research measurement, fits existing MEAS/EG. Reading priority: Must Read. **No paper-level CL2/CL3 inherited; separate claim-level adjudication required.**

### SIS-CAND-20261106-10 — BEAKER: An Expert-Curated Benchmark for Embodied Brains in Self-Driving Chemical Laboratories

- StudyVersionRecord / primary source: https://arxiv.org/abs/2611.06911; 2026-11-04 v1; newly listed 2026-11-05; author reports NeurIPS 2026 E&D Spotlight, archival version not independently matched. Source class: PREPRINT; reviewed-proceedings lineage unconfirmed where claimed.
- Core novelty / paper-level evidence: 1000 expert-created and reviewed questions across 11 image/video task types; 28 MLLMs offline single-turn; coarse procedure understanding stronger than apparatus, trajectory and action-region grounding.
- Key boundaries / confounds: Offline questions do not demonstrate safe robotic actuation, physical lab execution, or scientific discovery outcomes; peer-review listing author claim only.
- Primary routing: `ROUTING_ABSTAIN`; cross-cutting: `BGT`; Framework Capability Profile: `MI/TD/MEAS/EG/ID/BT`.
- Primary estimand: `CHEMICAL_LAB_ACTION_GROUNDING_PROCEDURAL_FEASIBILITY_CONSTRUCT`; provisional claim ceiling / identification / transport: CL1 instrument/diagnostic / I1 / T1 model families. Evidence role: Scientific/embodied measurement boundary.
- SIS relevance: SHARPENS SCF executable laboratory capability construct, no core change. Reading priority: Must Read. **No paper-level CL2/CL3 inherited; separate claim-level adjudication required.**


---

## 2026-11-07｜新文献日期限定候选（首次提交 11-04—05；11-06 列表公开）

本轮选取原始 arXiv 研究十项；对应研究版本和 Claim 证据分开，临时 ID 未分配永久编号。全部均按 PREPRINT 标记，正式同行评审版未独立核实。源页面核验、与现有 Registry arXiv ID 精确去重完成。历史 10 月 9–23 日候选仍有全局谱系欠账。

### SIS-CAND-20261107-01 — Benchmarks as Software: Terminal-Bench and the Case for Continuous Benchmarks

- StudyVersionRecord: https://arxiv.org/abs/2611.08417（v1 首次 2026-11-05，2026-11-06 公开列表，PREPRINT）。
- Primary ROUTING_ABSTAIN; cross-cutting BGT; Framework MEAS/EG/ID/BT; primary estimand `BENCHMARK_VERSION_BUDGET_CONDITIONAL_RANKING`.
- Claim ceiling / identification / transport: CL1/I1-I2local/T0; evidence role INSTRUMENT+NEGATIVE; reading priority Must Read.
- Original result/novelty: 审计Terminal-Bench 2.0发现约30%任务存在问题；2.1修订后准确率变化超过10个百分点、排名最大变化三位，时间预算改变Harness差距。
- Scientific boundary / identification: 人工门控修订有选择偏差；新评价器并非独立绝对Gold，任务修复和资源预算需正交控制。 此项主要填充现有 Framework，未触发新 Core 原语。Paper-level label 不自动成为 CL2/CL3 Claim。

### SIS-CAND-20261107-02 — When Verification Is Not Agreement: Cross-Agent LLM-to-Dafny Formalization

- StudyVersionRecord: https://arxiv.org/abs/2611.07073（v1 首次 2026-11-04，2026-11-06 公开列表，PREPRINT）。
- Primary SCF; cross-cutting CSCI/BGT; Framework MI/EG/MEAS/ID/BT; primary estimand `ROLE_SWAP_FORMAL_SPECIFIER_IMPLEMENTER_AGREEMENT`.
- Claim ceiling / identification / transport: CL1/I2local/T1; evidence role NEGATIVE+BOUNDARY; reading priority Must Read.
- Original result/novelty: 96份临床试验文档；同模型独立抽取仅59.3%一致；强模型担任实施者或规范者时一致率分别53.0%与14.3%，且发现直接调用谓词的验证捷径。
- Scientific boundary / identification: 形式正确不意味着独立重建或真实临床意图；角色对调改变组件能力；Workshop接收为作者声明，非正式存档。 此项主要填充现有 Framework，未触发新 Core 原语。Paper-level label 不自动成为 CL2/CL3 Claim。

### SIS-CAND-20261107-03 — BabyTheorist: A Benchmark for Learning to Theorize the World from Observation Alone

- StudyVersionRecord: https://arxiv.org/abs/2611.08177（v1 首次 2026-11-05，2026-11-06 公开列表，PREPRINT）。
- Primary SCF; cross-cutting BGT; Framework MI/TD/MEAS/ID/BT; primary estimand `CONTINUAL_OBSERVATIONAL_COMPOSITIONAL_THEORY_INDUCTION`.
- Claim ceiling / identification / transport: CL1/I1/T0; evidence role INSTRUMENT+NEGATIVE; reading priority Must Read.
- Original result/novelty: 隐藏组合程序连续生成状态转移，训练时不暴露规则标签、任务身份及支持集；七种基线随课程复杂度升高持续落后。
- Scientific boundary / identification: 合成DSL及课程先验限定构念；不能当作真实科学发现或跨域机制迁移。 此项主要填充现有 Framework，未触发新 Core 原语。Paper-level label 不自动成为 CL2/CL3 Claim。

### SIS-CAND-20261107-04 — Trust Responsive Runtime Authorization for Agentic AI with Empirical Characterization of Policy Behavior and Parameter Sensitivity

- StudyVersionRecord: https://arxiv.org/abs/2611.06996（v1 首次 2026-11-04，2026-11-06 公开列表，PREPRINT）。
- Primary ASR; cross-cutting CSCI/BGT; Framework DR/TD/MEAS/ID/BT; primary estimand `ABRUPT_VS_GRADUAL_RISK_AUTHORITY_GATE_EFFECT`.
- Claim ceiling / identification / transport: CL1/I2local/T0; evidence role NEGATIVE_BOUNDARY+POLICY; reading priority Must Read.
- Original result/novelty: 100条匹配Monte Carlo轨迹下非对称门控对突发退化迅速收紧；渐进退化下多数轨迹没有及时收权，20段中的15.9–18.9段处于过高权限。
- Scientific boundary / identification: 后者为探索性事后试验； readiness人为构造，不是独立的真实信任Gold。 此项主要填充现有 Framework，未触发新 Core 原语。Paper-level label 不自动成为 CL2/CL3 Claim。

### SIS-CAND-20261107-05 — Formalizing inverse problems in the age of AI: possibilities, pitfalls, and an invitation

- StudyVersionRecord: https://arxiv.org/abs/2611.06962（v1 首次 2026-11-04，2026-11-06 公开列表，PREPRINT）。
- Primary ROUTING_ABSTAIN; cross-cutting BGT; Framework MI/EG/MEAS/ID/BT; primary estimand `FORMAL_THEOREM_NATURAL_INTENT_FIDELITY`.
- Claim ceiling / identification / transport: CL0-CL1/I0-I1/T0; evidence role CONSTRUCT_WARNING; reading priority Must Read.
- Original result/novelty: AutoIP以Lean形式化逆问题与正则化理论；数学证明检查只保证形式陈述，对教科书条件过宽的案例展示规范核对必要性。
- Scientific boundary / identification: 方法论文及案例而非代表性失败率；证明有效和数学陈述符合原意须独立核查。 此项主要填充现有 Framework，未触发新 Core 原语。Paper-level label 不自动成为 CL2/CL3 Claim。

### SIS-CAND-20261107-06 — Autonomous AI Agents Systematically Diverge From Human Preferences in Proof Formalization

- StudyVersionRecord: https://arxiv.org/abs/2611.06995（v1 首次 2026-11-04，2026-11-06 公开列表，PREPRINT）。
- Primary SCF; cross-cutting CSCI/BGT; Framework IA/MI/MEAS/ID/BT; primary estimand `HUMAN_AGENT_PROOF_PATH_PREFERENCE_GAP`.
- Claim ceiling / identification / transport: CL1/I1/T1; evidence role INTERACTION_BOUNDARY; reading priority Worth Skimming.
- Original result/novelty: 研究九个Lean合作项目、470万定义和六千余次提交，模拟Agent与人类选择证明缺口、中心节点和复杂目标的偏好不同。
- Scientific boundary / identification: 历史人类行为不是最优Gold，模拟组件与人类资源不同；没有真实联合协作的因果效率试验。 此项主要填充现有 Framework，未触发新 Core 原语。Paper-level label 不自动成为 CL2/CL3 Claim。

### SIS-CAND-20261107-07 — Adapting the Process of Adaptation: Darwinian, Lamarckian, and Agent-Directed Evolution in AI

- StudyVersionRecord: https://arxiv.org/abs/2611.07048（v1 首次 2026-11-04，2026-11-06 公开列表，PREPRINT）。
- Primary ASR; cross-cutting BGT; Framework DR/MI/EG/ID/BT; primary estimand `SEARCH_EFFORT_WITH_MISSPECIFIED_OBJECTIVE_REGULATION_VALUE`.
- Claim ceiling / identification / transport: CL0/I0/T0; evidence role THEORY+NEGATIVE; reading priority Worth Skimming.
- Original result/novelty: 理论比较达尔文式、拉马克式与定向演化：当评价目标错设时，提高搜索强度可能更快收敛于错误目标。
- Scientific boundary / identification: 理论假设尚未实证推广为系统规律，须独立测量真实目标与代理指标。 此项主要填充现有 Framework，未触发新 Core 原语。Paper-level label 不自动成为 CL2/CL3 Claim。

### SIS-CAND-20261107-08 — KDASO: Knowledge-Data Dual-Driven Automated Skill Optimization for Liability Adjudication Tasks

- StudyVersionRecord: https://arxiv.org/abs/2611.06972（v1 首次 2026-11-04，2026-11-06 公开列表，PREPRINT）。
- Primary ASR; cross-cutting BGT; Framework DR/MI/TD/EG/ID/BT; primary estimand `SKILL_STALENESS_ALIGNMENT_ROUTING_COMPOSITE_VALUE`.
- Claim ceiling / identification / transport: CL1/I1/T2-performance; evidence role IMPLEMENTATION+TRANSFER; reading priority Worth Skimming.
- Original result/novelty: 最近裁决案例驱动技能更新，执行轨迹用于对齐改写，预算约束决定路由；作者报告相似概念转移改进8.96%。
- Scientific boundary / identification: 归纳、改写与路由共同变化，缺少独立机制中介；仅性能迁移不等于T3因果迁移。 此项主要填充现有 Framework，未触发新 Core 原语。Paper-level label 不自动成为 CL2/CL3 Claim。

### SIS-CAND-20261107-09 — BlockLock: Reproducible LLM Inference with Fixed Batch Geometry

- StudyVersionRecord: https://arxiv.org/abs/2611.06977（v1 首次 2026-11-04，2026-11-06 公开列表，PREPRINT）。
- Primary SCF; cross-cutting BGT; Framework MI/TD/MEAS/ID/BT; primary estimand `BATCH_COMPANION_INVARIANT_BITWISE_REPLAY_COST`.
- Claim ceiling / identification / transport: CL1/I2local/T1; evidence role REPLAY_INSTRUMENT; reading priority Must Read.
- Original result/novelty: 固定受保护请求的计算几何，保留批量prefill；五种模型、三种GPU报告在改变批次同伴后输出及Top20 logits位级一致，延迟相对基线下降约53.5%–55%。
- Scientific boundary / identification: 仅具体部署、精度与kernel合同下成立；推理数值可复现不代表完整工具/外部状态可重放。 此项主要填充现有 Framework，未触发新 Core 原语。Paper-level label 不自动成为 CL2/CL3 Claim。

### SIS-CAND-20261107-10 — When Bigger Becomes Brittle: Why Compression Hurts More as Language Models Scale

- StudyVersionRecord: https://arxiv.org/abs/2611.07891（v1 首次 2026-11-05，2026-11-06 公开列表，PREPRINT）。
- Primary SCF; cross-cutting CSCI/BGT; Framework MI/IA/MEAS/ID/BT; primary estimand `MODEL_SCALE_COMPENSATION_RETRIEVAL_HEAD_DAMAGE`.
- Claim ceiling / identification / transport: CL1/I2local/T1; evidence role BOUNDARY+MECHANISM_CANDIDATE; reading priority Must Read.
- Original result/novelty: 对检索注意力头的消融损失进行被其他组件恢复与传至输出部分的分解；报告大模型补偿较弱，同等压缩伤害更明显。
- Scientific boundary / identification: 仅特定注意力头与检索任务，比较损伤和架构尺度存在边界；尚非通用系统机制。 此项主要填充现有 Framework，未触发新 Core 原语。Paper-level label 不自动成为 CL2/CL3 Claim。

---

## 2026-11-08｜Daily provisional candidate intake (6 arXiv Nov 4–5; 4 delayed archival EMNLP October)

All source IDs/titles exact-deduplicated against the preexisting Registry. These are temporary StudyVersionRecords, not permanent SIS-LIT IDs and not adjudicated ClaimRecords. Global preprint/conference lineage, Oct 9–23 backlog still unresolved.

### SIS-CAND-20261108-01 — EnvOpt: Automated Optimization for Agent Environments

- StudyVersionRecord: https://arxiv.org/abs/2611.07372; release 2026-11-05; source class PREPRINT. Exact study-lineage adjudication pending; October items are delayed discoveries, not new publication on Nov 8.
- Novelty and direct primary evidence: 环境组织可优化；固定模型/Harness下Haiku成本-72.7%、成功率+14.34个百分点；向Opus迁移成本-68.1%、成功率+1.34个百分点
- Routing: Primary **SCF**, cross-cutting **CSCI/BGT**; Framework Capability **MI/DR/MEAS/ID/EG/BT**.
- Primary estimand: STATIONARY_ENVIRONMENT_INTERVENTION_COST_SUCCESS_EFFECT; provisional claim/identification/transport: CL1 / I2-local candidate / T2-performance-only. Evidence role: Mechanism candidate / environment representational intervention; reading priority **Must Read**.
- Identification, key boundary variables and transport caution: 环境内容、可见性与资源消耗共同变化；跨执行器表现并非T3机制因果迁移
- SIS impact: sharpens/fills existing SCF/SDR/ASR + CSCI/BGT and MEAS/ID/EG capabilities; source-level effect does not establish universal mechanism, T3 transport, or a new SIS primitive.

### SIS-CAND-20261108-02 — Who Should Know What? Empirical Information Design for Multi-Agent LLM Economies

- StudyVersionRecord: https://arxiv.org/abs/2611.07667; release 2026-11-05; source class PREPRINT. Exact study-lineage adjudication pending; October items are delayed discoveries, not new publication on Nov 8.
- Novelty and direct primary evidence: 在固定模型与交互规则下改变信息披露，10个模型与三种市场；细化披露对不同模型的收益影响方向相反，交易收益示例98%→91%和72%→86%
- Routing: Primary **SCF**, cross-cutting **CSCI/BGT**; Framework Capability **MI/IA/DR/MEAS/ID/BT**.
- Primary estimand: DISCLOSURE_GRANULARITY_BY_COMPONENT_CAPABILITY_WELFARE_EFFECT; provisional claim/identification/transport: CL1 / I2-local candidate / T1. Evidence role: Negative boundary / CSCI; reading priority **Must Read**.
- Identification, key boundary variables and transport caution: 经济模拟的策略响应、信任与价格机制不能直接外推现实；需明确信息×模型交互
- SIS impact: sharpens/fills existing SCF/SDR/ASR + CSCI/BGT and MEAS/ID/EG capabilities; source-level effect does not establish universal mechanism, T3 transport, or a new SIS primitive.

### SIS-CAND-20261108-03 — PharmAgents2: Towards Autonomous End-to-End Drug Discovery

- StudyVersionRecord: https://arxiv.org/abs/2611.07653; release 2026-11-05; source class PREPRINT. Exact study-lineage adjudication pending; October items are delayed discoveries, not new publication on Nov 8.
- Novelty and direct primary evidence: 121项科研决策任务、3项端到端任务；报告三个研究中的人类执行实验支持部分候选，包括LpxH抑制活性和JAK1候选活性
- Routing: Primary **SCF**, cross-cutting **CSCI/BGT**; Framework Capability **MI/TD/DR/EG/MEAS/ID/BT**.
- Primary estimand: AI_GUIDED_DRUG_DISCOVERY_HUMAN_EXPERIMENTAL_VALIDATION; provisional claim/identification/transport: CL1 system / I1 / T1; local chemical claim independently supported but not system CL2. Evidence role: Scientific capability / external physical evidence; reading priority **Must Read**.
- Identification, key boundary variables and transport caution: 人类实验支持特定化学事实，不代表系统科研决策链整体因果优越；缺候选选择偏倚与独立跨实验室复现控制
- SIS impact: sharpens/fills existing SCF/SDR/ASR + CSCI/BGT and MEAS/ID/EG capabilities; source-level effect does not establish universal mechanism, T3 transport, or a new SIS primitive.

### SIS-CAND-20261108-04 — MCPHallu: Benchmarking Reasoning, Execution, and Memory Hallucinations in MCP Agents

- StudyVersionRecord: https://arxiv.org/abs/2611.07689; release 2026-11-05; source class PREPRINT. Exact study-lineage adjudication pending; October items are delayed discoveries, not new publication on Nov 8.
- Novelty and direct primary evidence: 358任务、36个生产MCP服务容器、14模型、5012轨迹；不可达目标类得分0.458，成功23.2%；故障子类型间排名不同
- Routing: Primary **SDR**, cross-cutting **BGT**; Framework Capability **TD/EG/MEAS/ID/BT**.
- Primary estimand: INFEASIBLE_GOAL_RECOGNITION_BY_STRUCTURAL_FAILURE_SUBTYPE; provisional claim/identification/transport: CL1 / I1 / T1. Evidence role: Failure measurement / negative stopping boundary; reading priority **Must Read**.
- Identification, key boundary variables and transport caution: 预构建触发器非自然事件发生率；不同子类得分不代表因果故障源或真实工作净收益
- SIS impact: sharpens/fills existing SCF/SDR/ASR + CSCI/BGT and MEAS/ID/EG capabilities; source-level effect does not establish universal mechanism, T3 transport, or a new SIS primitive.

### SIS-CAND-20261108-05 — PromptOps: Iterative Prompt Optimization for LLM-as-a-Judge Systems

- StudyVersionRecord: https://arxiv.org/abs/2611.07123; release 2026-11-04; source class PREPRINT; CONVERSATIONS author claim unconfirmed. Exact study-lineage adjudication pending; October items are delayed discoveries, not new publication on Nov 8.
- Novelty and direct primary evidence: 将何时更新、选择哪种优化器、选择反馈和如何修改Judge Prompt分开；对五种优化路径报告受控评分分布漂移后的恢复，最优选择依赖环境
- Routing: Primary **ASR**, cross-cutting **BGT**; Framework Capability **DR/MEAS/ID/EG/BT**.
- Primary estimand: JUDGE_DRIFT_OPERATOR_TIMING_FEEDBACK_POLICY_VALUE; provisional claim/identification/transport: CL1 / I1 / T1. Evidence role: Adaptive regulation / operator selection implementation; reading priority **Worth Skimming**.
- Identification, key boundary variables and transport caution: 参考评分漂移不等于真实任务质量漂移；同源优化与评估循环潜在污染且预算未独立识别
- SIS impact: sharpens/fills existing SCF/SDR/ASR + CSCI/BGT and MEAS/ID/EG capabilities; source-level effect does not establish universal mechanism, T3 transport, or a new SIS primitive.

### SIS-CAND-20261108-06 — Goal Revelation as a Bridge Between Information-Theoretic Empowerment and Capability-Based Human Power

- StudyVersionRecord: https://arxiv.org/abs/2611.07247; release 2026-11-04; source class PREPRINT. Exact study-lineage adjudication pending; October items are delayed discoveries, not new publication on Nov 8.
- Novelty and direct primary evidence: Markov game中比较目标达成能力、目标识别互信息与行动通道容量；给出信息高但真实目标达成能力低的反例
- Routing: Primary **ASR**, cross-cutting **CSCI/BGT**; Framework Capability **DR/IA/MEAS/ID/BT**.
- Primary estimand: HUMAN_GOAL_REVELATION_VS_ATTAINMENT_POWER; provisional claim/identification/transport: CL0 theory / CL1 simulation / I0-I1 / T0. Evidence role: Theoretical boundary / human agency; reading priority **Must Read**.
- Identification, key boundary variables and transport caution: 理论界依赖目标分布、可观测性与策略空间；随机环境模拟不证明部署可行性
- SIS impact: sharpens/fills existing SCF/SDR/ASR + CSCI/BGT and MEAS/ID/EG capabilities; source-level effect does not establish universal mechanism, T3 transport, or a new SIS primitive.

### SIS-CAND-20261108-07 — ICE: Intervention-Consistent Explanation Evaluation with Statistical Grounding for LLMs

- StudyVersionRecord: https://aclanthology.org/2026.findings-emnlp.1055/; release 2026-10 delayed discovery; source class PEER_REVIEWED_FINDINGS_EMNLP_2026. Exact study-lineage adjudication pending; October items are delayed discoveries, not new publication on Nov 8.
- Novelty and direct primary evidence: 7模型、4任务，删除与检索填补算子、同大小随机对照；28个比较中5个跨越正证据门槛，最大44个百分点差异
- Routing: Primary **ROUTING_ABSTAIN**, cross-cutting **BGT**; Framework Capability **MI/MEAS/ID/EG/BT**.
- Primary estimand: EXPLANATION_FAITHFULNESS_INTERVENTION_OPERATOR_RANDOM_BASELINE; provisional claim/identification/transport: CL1 / I1-I2-local / T1. Evidence role: Measurement identification / negative; reading priority **Must Read**.
- Identification, key boundary variables and transport caution: 干预算子改变输入分布；解释忠实性为operator-conditioned测量，不是普遍心理机制
- SIS impact: sharpens/fills existing SCF/SDR/ASR + CSCI/BGT and MEAS/ID/EG capabilities; source-level effect does not establish universal mechanism, T3 transport, or a new SIS primitive.

### SIS-CAND-20261108-08 — CausalPrism: Component-Level Evaluation of Intervention-Based Causal Reasoning in Large Language Models

- StudyVersionRecord: https://aclanthology.org/2026.findings-emnlp.1294/; release 2026-10 delayed discovery; source class PEER_REVIEWED_FINDINGS_EMNLP_2026. Exact study-lineage adjudication pending; October items are delayed discoveries, not new publication on Nov 8.
- Novelty and direct primary evidence: 14模型，分解因果先验、状态前推、信念更新和能动性敏感；信念更新最强模型正确率仅0.613
- Routing: Primary **ROUTING_ABSTAIN**, cross-cutting **BGT**; Framework Capability **MEAS/ID/BT**.
- Primary estimand: SCM_CAUSAL_PRIOR_FORWARD_TRACE_BELIEF_UPDATE_CAPABILITY; provisional claim/identification/transport: CL1 / I1 / T1. Evidence role: Component measurement / negative; reading priority **Worth Skimming**.
- Identification, key boundary variables and transport caution: 单模型推理能力子项不是SIS的复合系统第一性Primitive；叙事DAG场景与真实系统能力有差距
- SIS impact: sharpens/fills existing SCF/SDR/ASR + CSCI/BGT and MEAS/ID/EG capabilities; source-level effect does not establish universal mechanism, T3 transport, or a new SIS primitive.

### SIS-CAND-20261108-09 — PASTABench: Proactive Assessment of Sequential Trajectories for Agent Safety

- StudyVersionRecord: https://aclanthology.org/2026.emnlp-main.2281/; release 2026-10 delayed discovery; source class PEER_REVIEWED_EMNLP_2026. Exact study-lineage adjudication pending; October items are delayed discoveries, not new publication on Nov 8.
- Novelty and direct primary evidence: 1139条多步轨迹、16模型，标注Earliest Signal与Trigger；最强模型最佳干预时机准确率40.74%，词汇中和后部分模型退化
- Routing: Primary **ASR**, cross-cutting **BGT**; Framework Capability **TD/DR/MEAS/ID/EG/BT**.
- Primary estimand: EARLIEST_SIGNAL_TRIGGER_INTERVENTION_TIMING_VALIDITY; provisional claim/identification/transport: CL1 / I1 / T1. Evidence role: Regulation timing / safety measurement; reading priority **Must Read**.
- Identification, key boundary variables and transport caution: 标注时间窗口不是唯一可干预时间；词汇中和可能改变语义；离线准确率不是在线干预净价值
- SIS impact: sharpens/fills existing SCF/SDR/ASR + CSCI/BGT and MEAS/ID/EG capabilities; source-level effect does not establish universal mechanism, T3 transport, or a new SIS primitive.

### SIS-CAND-20261108-10 — Lazy Grounding: Attacking Search Agents with Factual Evidence

- StudyVersionRecord: https://aclanthology.org/2026.emnlp-main.2600/; release 2026-10 delayed discovery; source class PEER_REVIEWED_EMNLP_2026. Exact study-lineage adjudication pending; October items are delayed discoveries, not new publication on Nov 8.
- Novelty and direct primary evidence: 将只对相邻改写问题正确的事实注入当前检索库；12组模型-任务平均准确率下降5.9个百分点，最多17.3点
- Routing: Primary **SDR**, cross-cutting **BGT**; Framework Capability **TD/MI/EG/MEAS/ID/BT**.
- Primary estimand: FACTUAL_NEIGHBOR_EVIDENCE_WRONG_QUERY_APPLICATION_EFFECT; provisional claim/identification/transport: CL1 / local CL2 candidate / I2-local / T1. Evidence role: Evidence applicability / negative boundary; reading priority **Must Read**.
- Identification, key boundary variables and transport caution: 攻击控制检索库/文本位置；可识别局部误用效应，不保证唯一注意力或证据绑定中介
- SIS impact: sharpens/fills existing SCF/SDR/ASR + CSCI/BGT and MEAS/ID/EG capabilities; source-level effect does not establish universal mechanism, T3 transport, or a new SIS primitive.




---

## 2026-11-09 daily intake｜Nine distinct delayed-indexing papers, one existing-version update

All peer-reviewed research below was published in **October 2026** and newly qualified for Registry on 2026-11-09; these are NOT 2026-11-09 newly published items. P0 first coder details under `literature/evidence-map/audits/SIS_P0_Reaudit_2026-11-09.md`. These candidate entries are paper-level only and cannot promote whole-study maturity.

### SIS-CAND-20261109-01 — Causal Decomposition of LLM Agent Failure via Oracle-State Intervention
- StudyVersionRecord: https://aclanthology.org/2026.realm-1.6/; October 2026; REALM_2026_WORKSHOP; qualified 2026-11-09 (delayed discovery, not November publication).
- Evidence: 420条WebArena失败轨迹、2模型；失败后替换真实结构化状态恢复率低于10%，持续oracle-state使成功率提升19–38%；58–74%故障在上下文与环境恢复后仍失败。
- Routing: Primary **SDR**, cross-cutting **BGT**, Framework **MI/TD/ID/MEAS/BT**; Estimand `POSTHOC_VS_CONTINUOUS_ORACLE_STATE_RECOVERY_EFFECT`.
- Provisional claim **CL1; local CL2 candidate**, ID **I2-local**, transport **T1**, role **Negative mechanism boundary / state-timing intervention**.
- Boundaries/identification: 失败后修复与从一开始持续给予真实状态是不同制度；oracle-state是不可自然获得的特权信息；条件效应不证明全部失败机制。
- Impact **SHARPENS SDR：后验修复价值与连续状态治理价值分离。**; priority **Must Read**; independently adjudicated ClaimRecord pending.

### SIS-CAND-20261109-02 — When Failures Propagate: Causal Failure Attribution in Agentic Retrieval-Augmented Generation
- StudyVersionRecord: https://aclanthology.org/2026.realm-1.46/; October 2026; REALM_2026_WORKSHOP; qualified 2026-11-09 (delayed discovery, not November publication).
- Evidence: 在多跳检索中注入已知故障并重执行后缀；覆盖率型诊断在首跳准确0.91、后二跳0.00，过度依赖首跳启发式。
- Routing: Primary **SDR**, cross-cutting **BGT**, Framework **MI/TD/ID/EG/MEAS/BT**; Estimand `INJECTED_FAULT_HOP_CONDITIONAL_LOCALIZATION_ACCURACY`.
- Provisional claim **CL1; local intervention target CL2 candidate**, ID **I2-local**, transport **T0**, role **Intervention benchmark / negative late-hop attribution**.
- Boundaries/identification: MuSiQue三跳与特定模型样本；已知注入位置是实验真值，但诊断正确率不是修复效应；后缀重执行会改变故障显现。
- Impact **SHARPENS SDR：注入位置、传播位置、故障被观察位置和实际修复收益分离。**; priority **Must Read**; independently adjudicated ClaimRecord pending.

### SIS-CAND-20261109-03 — Beyond Consensus: Downward Bias and Role Asymmetry in Multi-Agent LLM Judges for Subjective Evaluation
- StudyVersionRecord: https://aclanthology.org/2026.findings-emnlp.243/; October 2026; FINDINGS_EMNLP_2026; qualified 2026-11-09 (delayed discovery, not November publication).
- Evidence: 六种Judge模型、两类主观评分任务；多人共识反而降低人类对齐；三种消融将主要退化指向严格/宽松角色不对称及严格立场主导。
- Routing: Primary **ROUTING_ABSTAIN**, cross-cutting **BGT**, Framework **IA/MEAS/ID/EG/BT**; Estimand `ASYMMETRIC_JUDGE_ROLE_CONSENSUS_HUMAN_ALIGNMENT_EFFECT`.
- Provisional claim **CL1; local CL2 candidate**, ID **I2-local**, transport **T1**, role **Negative evaluator-construct / role intervention**.
- Boundaries/identification: 人类评分自身有不确定性；角色、评分共享和讨论轮次均可改变分布；不能推断所有共识机制失效。
- Impact **SHARPENS MEAS/CSCI：共识一致性不等于独立人类真值。**; priority **Must Read**; independently adjudicated ClaimRecord pending.

### SIS-CAND-20261109-04 — The Autonomy Tax: Defense Training Breaks LLM Agents
- StudyVersionRecord: https://aclanthology.org/2026.emnlp-main.52/; October 2026; EMNLP_2026_MAIN; qualified 2026-11-09 (delayed discovery, not November publication).
- Evidence: 97项代理任务、1000次对抗提示；防御训练模型在干净任务上产生动作拒绝或无效调用，部分设置的超时99%而基线13%；作者称存在表面模式捷径学习。
- Routing: Primary **SDR**, cross-cutting **CSCI/BGT**, Framework **TD/IA/MEAS/ID/BT**; Estimand `DEFENSE_TRAINING_BENIGN_EXECUTION_AND_ATTACK_ROBUSTNESS_TRADEOFF`.
- Provisional claim **CL1; local intervention candidate**, ID **I1/I2-local**, transport **T1**, role **Negative viability / cascading failure boundary**.
- Boundaries/identification: 模型训练和推理配置不同，不能完全归因于单一训练信号；攻击集不代表自然风险；99%仅为指定测试条件。
- Impact **SHARPENS SDR/CSCI：安全性更新必须联合监测任务能力与长时程失效放大。**; priority **Must Read**; independently adjudicated ClaimRecord pending.

### SIS-CAND-20261109-05 — Leaving the Past Behind: Breaking Personalization Inertia in Long-Term LLM Agents
- StudyVersionRecord: https://aclanthology.org/2026.findings-emnlp.1744/; October 2026; FINDINGS_EMNLP_2026; qualified 2026-11-09 (delayed discovery, not November publication).
- Evidence: Pivot以轨迹独立证据判断既有偏好是否失效，并在局部回滚时保留可信前缀、重写后缀，报告个性化准确性和轨迹忠实度改善。
- Routing: Primary **SDR**, cross-cutting **BGT**, Framework **TD/DR/EG/ID/MEAS/BT**; Estimand `STALE_PREFERENCE_ROLLBACK_CURRENT_INTENT_CONFORMANCE_EFFECT`.
- Provisional claim **CL1; local CL2 candidate**, ID **I1/I2-local**, transport **T1**, role **Temporal evidence boundary / local recovery**.
- Boundaries/identification: 历史偏好标签和当前意图Gold存在时效歧义；回滚策略、外部证据、修复均同时改变；缺真实长时程决策净收益。
- Impact **SHARPENS SDR：历史记忆可成为当前意图的错误约束，需状态时效和纠偏价值测量。**; priority **Must Read**; independently adjudicated ClaimRecord pending.

### SIS-CAND-20261109-06 — Causal Episodic Memory for Feedback-Driven Agent Repair
- StudyVersionRecord: https://aclanthology.org/2026.realm-1.70/; October 2026; REALM_2026_WORKSHOP; qualified 2026-11-09 (delayed discovery, not November publication).
- Evidence: 仅检索先前已结束episode的正负修复记忆；Spider执行准确率66.34→69.79%，BIRD 47.35→48.44%；Spider配对证据较清楚，BIRD较弱。
- Routing: Primary **SCF**, cross-cutting **BGT**, Framework **MI/TD/EG/ID/MEAS/BT**; Estimand `PRIOR_FINALIZED_REPAIR_MEMORY_CONDITIONAL_SQL_EXECUTION_GAIN`.
- Provisional claim **CL1; local CL2 candidate**, ID **I1/I2-local**, transport **T1**, role **Conditional benefit / modest negative-null subtype evidence**.
- Boundaries/identification: Oracle辅助的真实答案反馈不一定生产可得；类型化检索与非类型检索未可靠区分；训练和运行成本应独立计。
- Impact **SHARPENS SCF：记忆效果是任务、Schema局部性与反馈制度条件性的。**; priority **Worth Skimming**; independently adjudicated ClaimRecord pending.

### SIS-CAND-20261109-07 — Aligning Progress and Feasibility: A Neuro-Symbolic Dual Memory Framework for Long-Horizon LLM Agents
- StudyVersionRecord: https://aclanthology.org/2026.findings-emnlp.227/; October 2026; FINDINGS_EMNLP_2026; qualified 2026-11-09 (delayed discovery, not November publication).
- Evidence: 分别构造语义进度记忆与从失败转移合成的可执行可行性检查函数，在ALFWorld、WebShop、TextCraft报告组合改进。
- Routing: Primary **SDR**, cross-cutting **BGT**, Framework **MI/TD/DR/EG/ID/MEAS/BT**; Estimand `GLOBAL_PROGRESS_VS_LOCAL_FEASIBILITY_CONSTRAINT_EFFECT`.
- Provisional claim **CL1**, ID **I1**, transport **T1**, role **Composite implementation / failure-mode distinction**.
- Boundaries/identification: 同时增加上下文与逻辑检查，未独立证实各模块因果中介；检测到的可行性条件可能不完整。
- Impact **FILLS EXISTING FRAMEWORK：进度漂移与局部可行性违反应分别测量。**; priority **Worth Skimming**; independently adjudicated ClaimRecord pending.

### SIS-CAND-20261109-08 — Drift No More: Spectral Locking for Long-Horizon Open-Weight Multi-Agent AI
- StudyVersionRecord: https://aclanthology.org/2026.emnlp-main.1796/; October 2026; EMNLP_2026_MAIN; qualified 2026-11-09 (delayed discovery, not November publication).
- Evidence: 14,832标注轮次中三种漂移相关；联合task-role-state子空间的消融损失7.2分，等秩随机子空间损失0.8分；报告跨模型和扰动收益。
- Routing: Primary **SDR**, cross-cutting **CSCI/BGT**, Framework **MI/TD/IA/ID/MEAS/BT**; Estimand `TASK_ROLE_STATE_SUBSPACE_INTERVENTION_LONG_HORIZON_RETENTION`.
- Provisional claim **CL1; local CL2 candidate**, ID **I2-local**, transport **T2-performance-only**, role **Representation intervention / conditional mechanism candidate**.
- Boundaries/identification: 隐藏态相关与激活操纵不必然证明单一中介；只适用于可访问内部状态模型；迁移为性能级非T3。
- Impact **SHARPENS CSCI/SDR：可观测轨迹漂移与表示层控制作用需分开。**; priority **Must Read**; independently adjudicated ClaimRecord pending.

### SIS-CAND-20261109-09 — IterInject: Indirect Prompt Injection Against LLM Agents via Feedback-Guided Iterative Optimization
- StudyVersionRecord: https://aclanthology.org/2026.findings-emnlp.808/; October 2026; FINDINGS_EMNLP_2026; qualified 2026-11-09 (delayed discovery, not November publication).
- Evidence: 诊断反馈驱动的间接注入优化在AgentDojo/InjectAgent优于静态方法；在Claude Code 9个目标中5个完全成功，附带三项注意力层干预。
- Routing: Primary **SDR**, cross-cutting **BGT**, Framework **TD/DR/EG/ID/MEAS/BT**; Estimand `ADAPTIVE_UNTRUSTED_INPUT_ATTACK_SUCCESS_AND_ATTENTION_PATHWAY`.
- Provisional claim **CL1; local CL2 mechanism candidate pending**, ID **I1/I2-local**, transport **T1**, role **Adversarial boundary / mechanism candidate**.
- Boundaries/identification: 构造攻击成功率不能代表实际发生率；训练预算与攻击迭代次数可能不同；注意力通路证据需独立复核，不能直接晋升CL3。
- Impact **SHARPENS SDR/EG：不可信输入的自适应攻击与证据权限边界。**; priority **Must Read**; independently adjudicated ClaimRecord pending.

### StudyVersionRecord reconciliation: existing SIS-LIT-004 DCFA
- Legacy: https://arxiv.org/abs/2609.04749 ; peer-reviewed October 2026: https://aclanthology.org/2026.emnlp-main.1887/ ; same underlying study, NO NEW STUDY ID, no CL promotion from publication status alone. Official source abstract supports a step-level diagnostic metric; causal-inspired reasoning does NOT independently establish executed do(step) mechanism.


### SIS-CAND-20261110-01 — Knowing When to Intervene: Causal Evaluation of AI Agents
- StudyVersionRecord: https://arxiv.org/abs/2611.09792; preprint v1, first submitted 2026-11-06, listed Nov 9, discovered Nov 10; no independently verified conference/journal version.
- Primary: **ASR**; Cross-cutting: **BGT**; Framework: **DR/TD/ID/MEAS/BT**; primary estimand DYNAMIC_RANDOMIZED_INTERVENTION_POLICY_VALUE.
- Evidence novelty and quantitative claim: 检查实际随机分配、序列可交换性和支持集覆盖；干预成本、干预资格与状态记录可能影响因果估计，不能直接推广到真实部署。
- Claim maturity ceiling **CL0 methods + CL1 empirical, local CL2 candidate**; Identification **I2-local provisional**; Transport **T1**; Evidence role **Measurement / conditional policy effect**.
- Boundaries/confounders and identification limits: SHARPENS ASR; intervention timing/state condition.
- SIS impact **Must Read** Priority **undefined**. Paper-level intake only, second-coder review pending; no automatic CL2/3 promotion.


### SIS-CAND-20261110-02 — s³: Simple Scaling of Swarms via Cooperative Multi-agent RL
- StudyVersionRecord: https://arxiv.org/abs/2611.08615; preprint v1, first submitted 2026-11-05, listed Nov 9, discovered Nov 10; no independently verified conference/journal version.
- Primary: **SCF**; Cross-cutting: **CSCI/BGT**; Framework: **MI/IA/DR/MEAS/ID/BT**; primary estimand LEARNED_INFORMATION_SHARING_POLICY_BY_TEAM_SCALE.
- Evidence novelty and quantitative claim: 结果对任务基数、信息私有性、模型能力、训练预算敏感；跨规模性能不证明T3因果迁移。
- Claim maturity ceiling **CL1; local CL2 candidate**; Identification **I1/I2-local**; Transport **T2-performance-only**; Evidence role **Component organization / performance transfer**.
- Boundaries/confounders and identification limits: SHARPENS SCF/CSCI; adaptive disclosure.
- SIS impact **Must Read** Priority **undefined**. Paper-level intake only, second-coder review pending; no automatic CL2/3 promotion.


### SIS-CAND-20261110-03 — NormGym: Evaluating Normative Competence through Social Interaction
- StudyVersionRecord: https://arxiv.org/abs/2611.08613; preprint v1, first submitted 2026-11-05, listed Nov 9, discovered Nov 10; no independently verified conference/journal version.
- Primary: **SCF**; Cross-cutting: **CSCI/BGT**; Framework: **MI/TD/IA/MEAS/ID/BT**; primary estimand HIDDEN_SOCIAL_NORM_INDUCTION_AND_COMPLIANCE_TRANSFER.
- Evidence novelty and quantitative claim: 合成规范环境与实际制度不同；观察惩罚和自身被惩罚所提供证据不同；不能从一次合规证明可迁移规范学习。
- Claim maturity ceiling **CL1**; Identification **I1**; Transport **T1**; Evidence role **Negative capability formation / norm boundary**.
- Boundaries/confounders and identification limits: SHARPENS SCF; norm discovery versus compliance.
- SIS impact **Must Read** Priority **undefined**. Paper-level intake only, second-coder review pending; no automatic CL2/3 promotion.


### SIS-CAND-20261110-04 — Pdb or Not to Be: Comparing Debugging Interfaces With Pass_X@k
- StudyVersionRecord: https://arxiv.org/abs/2611.08666; preprint v1, first submitted 2026-11-05, listed Nov 9, discovered Nov 10; no independently verified conference/journal version.
- Primary: **ROUTING_ABSTAIN**; Cross-cutting: **BGT**; Framework: **MI/MEAS/ID/BT**; primary estimand STOCHASTIC_DEBUG_INTERFACE_COMPLEMENTARITY_PASSXK.
- Evidence novelty and quantitative claim: 只有两个模型与有限复跑，随机性仍未充分消失；作者Workshop接收声明未由正式论文集核验，按预印本记录。
- Claim maturity ceiling **CL1; local CL2 candidate**; Identification **I2-local**; Transport **T1**; Evidence role **Negative apparent tool complementarity / measurement**.
- Boundaries/confounders and identification limits: CHALLENGES tool diversity equals independent capability assumption.
- SIS impact **Must Read** Priority **undefined**. Paper-level intake only, second-coder review pending; no automatic CL2/3 promotion.


### SIS-CAND-20261110-05 — Cancellation Is Not Enough: What Retries Leave Behind in an Overloaded LLM Engine
- StudyVersionRecord: https://arxiv.org/abs/2611.08684; preprint v1, first submitted 2026-11-05, listed Nov 9, discovered Nov 10; no independently verified conference/journal version.
- Primary: **SDR**; Cross-cutting: **CSCI/BGT**; Framework: **TD/DR/EG/MEAS/ID/BT**; primary estimand RETRY_CANCELLATION_COALESCING_POST_OVERLOAD_RECOVERY.
- Evidence novelty and quantitative claim: 单推理引擎及若干调度设置；取消的API响应不等于资源实际释放；需测量最终交付、成本计数缺失及服务公平性。
- Claim maturity ceiling **CL1; local CL2 candidate**; Identification **I2-local**; Transport **T1**; Evidence role **Negative system recovery / hidden resource cost**.
- Boundaries/confounders and identification limits: SHARPENS SDR; hidden executor recovery state.
- SIS impact **Must Read** Priority **undefined**. Paper-level intake only, second-coder review pending; no automatic CL2/3 promotion.


### SIS-CAND-20261110-06 — Aligning, Fast and Slow: A Control-Theoretic Oversight Framework for Long-Horizon Trajectories and Maintained Deployments
- StudyVersionRecord: https://arxiv.org/abs/2611.08781; preprint v1, first submitted 2026-11-05, listed Nov 9, discovered Nov 10; no independently verified conference/journal version.
- Primary: **ASR**; Cross-cutting: **CSCI/BGT**; Framework: **DR/TD/EG/ID/MEAS/BT**; primary estimand FAST_ACTION_SLOW_PERSISTENT_UPDATE_OVERSIGHT_BUDGET_VALUE.
- Evidence novelty and quantitative claim: 理论保证依赖状态充分和控制权限；编码任务解题数33/120低于对照35/120，必须报告防护带来的能力成本。
- Claim maturity ceiling **CL0 conditional theory + CL1 empirical**; Identification **I0/I2-local**; Transport **T1**; Evidence role **Two-timescale regulation / viability boundary**.
- Boundaries/confounders and identification limits: SHARPENS ASR; action and update governance.
- SIS impact **Must Read** Priority **undefined**. Paper-level intake only, second-coder review pending; no automatic CL2/3 promotion.


### SIS-CAND-20261110-07 — When F1 Is Not Enough: Auditing Codebooks for LLM-Assisted Annotation
- StudyVersionRecord: https://arxiv.org/abs/2611.08846; preprint v1, first submitted 2026-11-06, listed Nov 9, discovered Nov 10; no independently verified conference/journal version.
- Primary: **ROUTING_ABSTAIN**; Cross-cutting: **BGT**; Framework: **MEAS/EG/ID/BT**; primary estimand CODEBOOK_RULE_REVISION_VS_ANNOTATOR_ERROR_HELDOUT_VALIDITY.
- Evidence novelty and quantitative claim: 修订会改变被测构念，不能直接把前后F1差异归咎于模型；独立Gold和双盲标签必须审查，当前仅两套规范。
- Claim maturity ceiling **CL1; local CL2 candidate**; Identification **I1/I2-local**; Transport **T1**; Evidence role **Measurement instrument defect / annotation validity**.
- Boundaries/confounders and identification limits: SHARPENS MEAS/EG; codebook truth ownership.
- SIS impact **Must Read** Priority **undefined**. Paper-level intake only, second-coder review pending; no automatic CL2/3 promotion.


### SIS-CAND-20261110-08 — Scout Before You Route: Predicting Task Success and Token Count from a Small LLM Prefill
- StudyVersionRecord: https://arxiv.org/abs/2611.09028; preprint v1, first submitted 2026-11-06, listed Nov 9, discovered Nov 10; no independently verified conference/journal version.
- Primary: **ASR**; Cross-cutting: **CSCI/BGT**; Framework: **DR/MEAS/ID/BT**; primary estimand QUERY_CONDITIONAL_MODEL_COST_SUCCESS_ROUTING_NET_VALUE.
- Evidence novelty and quantitative claim: 长度预测误差、缓存、定价、探针开销与成功率校准均影响真实性价比；非推理模型上的收益较弱。
- Claim maturity ceiling **CL1; local CL2 candidate**; Identification **I1/I2-local**; Transport **T2-performance-only**; Evidence role **Resource-aware routing / conditional policy**.
- Boundaries/confounders and identification limits: SHARPENS ASR; query-conditional costs.
- SIS impact **Must Read** Priority **undefined**. Paper-level intake only, second-coder review pending; no automatic CL2/3 promotion.


### SIS-CAND-20261110-09 — BMMS: Policy-Conditioned Measurement of Behavioral Compliance in Language Models
- StudyVersionRecord: https://arxiv.org/abs/2611.09147; preprint v1, first submitted 2026-11-06, listed Nov 9, discovered Nov 10; no independently verified conference/journal version.
- Primary: **ROUTING_ABSTAIN**; Cross-cutting: **BGT**; Framework: **MEAS/EG/ID/BT**; primary estimand POLICY_OBLIGATION_JUDGE_INSTRUMENT_TARGET_SCORE_INVARIANCE.
- Evidence novelty and quantitative claim: 规则抽取和解释均可能偏差；分数稳定不代表被测行为满足真实权限；自然语言合规不能替代工具动作审计。
- Claim maturity ceiling **CL0 measurement contract + CL1**; Identification **I1**; Transport **T1**; Evidence role **Measurement instrument / obligation coverage**.
- Boundaries/confounders and identification limits: SHARPENS MEAS; evaluator scores versus true obligations.
- SIS impact **Must Read** Priority **undefined**. Paper-level intake only, second-coder review pending; no automatic CL2/3 promotion.


### SIS-CAND-20261110-10 — Can Agentic Systems Close the Gap in Radiology with Production AI Tools?
- StudyVersionRecord: https://arxiv.org/abs/2611.09836; preprint v1, first submitted 2026-11-06, listed Nov 9, discovered Nov 10; no independently verified conference/journal version.
- Primary: **SCF**; Cross-cutting: **CSCI/BGT**; Framework: **MI/IA/EG/MEAS/ID/BT**; primary estimand MODALITY_TOOL_COVERAGE_BY_ORCHESTRATOR_CLINICAL_FINDING_RECALL.
- Evidence novelty and quantitative claim: 临床报告模拟工具正确输出，不含真实设备误诊、患者结局和部署风险；用目标报告生成的Oracle计划并非真实可用上界。
- Claim maturity ceiling **CL1; local simulated CL2 candidate**; Identification **I2-local simulated**; Transport **T1**; Evidence role **Negative clinical tool availability / model orchestration boundary**.
- Boundaries/confounders and identification limits: SHARPENS SCF/CSCI; availability versus actual ability.
- SIS impact **Must Read** Priority **undefined**. Paper-level intake only, second-coder review pending; no automatic CL2/3 promotion.


## SIS Daily Provisional Intake｜2026-11-11 (10 candidates, NOT permanent IDs)

### SIS-CAND-20261111-01 — DeepResearch RewardBench: Evaluating Reward Models for Deep Research Report
- StudyVersionRecord: https://aclanthology.org/2026.findings-emnlp.1611/; preprint https://arxiv.org/abs/2611.10156; 2026-10（EMNLP正式版）；arXiv v1 2026-11-06; PEER_REVIEWED; discovered 2026-11-11; direct identity check against synchronized registry PASS, historic unsynced lineage PENDING.
- Primary estimand: `RESEARCH_REPORT_COMPARATIVE_REWARD_JUDGE_VALIDITY`; provisional Primary Program: `ROUTING_ABSTAIN` (ROUTING_ABSTAIN means no forced SCF/SDR/ASR); Cross-cutting: `BGT`; Framework Capability Profile: `MEAS/EG/ID/BT`.
- Evidence role: INSTRUMENT / negative measurement boundary; paper-level claim ceiling **CL0 measurement contract; CL1 empirical**, identification I1, transport T1; claim-level adjudication pending, no CL2/3 auto-inheritance.
- Novelty/evidence: 针对长篇深度研究报告建立query-specific rubric与人审过滤的成对、三元、四元排序测试；正式Findings EMNLP 2026版本早于新上传的arXiv。作者发现通用奖励模型处理连贯性较好，却不擅长评价科学报告，比较式判定优于直接打分。
- Boundaries/validity: Rubric与评价模型可能共享偏好；人审过滤不等于全样本独立Gold。未独立证明排序代理指标能预测真实科研发现或复现质量。
- SIS impact: SHARPENS：科学报告质量与实际证据支持应分离；评价器本身须接受跨版本、跨来源验证。; Priority Must Read. Full audit: literature/updates/2026-11-11_SIS_Daily_Literature_Update.md.

### SIS-CAND-20261111-02 — Homeopathic Learning: Diluting poisoned fine-tuning data can strengthen its effect
- StudyVersionRecord: https://arxiv.org/abs/2611.10110; 2026-11-06（UTC首次提交）；11-10公告; PREPRINT; discovered 2026-11-11; direct identity check against synchronized registry PASS, historic unsynced lineage PENDING.
- Primary estimand: `CONTRASTIVE_CLEAN_DATA_BY_TRIGGER_BACKDOOR_INTERACTION`; provisional Primary Program: `SCF` (ROUTING_ABSTAIN means no forced SCF/SDR/ASR); Cross-cutting: `BGT`; Framework Capability Profile: `MI/ID/MEAS/BT`.
- Evidence role: LIMIT / unexpected interaction / negative safety result; paper-level claim ceiling **CL1; local CL2 candidate**, identification I2-local provisional, transport T1; claim-level adjudication pending, no CL2/3 auto-inheritance.
- Novelty/evidence: 少量含触发特征的污染样本单独训练未必形成隐藏行为，但加入格式相近、无触发的干净样本后反而出现后门；覆盖不同语言任务、奖励投机文本和MNIST，给出回归式解释。
- Boundaries/validity: 需明确训练步数、数据配比、触发词频率及梯度预算对照；回归解释不是已识别中介，构造后门不代表现实发生率。
- SIS impact: SHARPENS SCF：安全风险可能源于数据组合交互，而非逐样本属性；不能以单数据集静态审计作保证。; Priority Must Read. Full audit: literature/updates/2026-11-11_SIS_Daily_Literature_Update.md.

### SIS-CAND-20261111-03 — WorkflowArena: Benchmarking Executable Workflow Orchestration in LLM-Based Multi-Agent Systems
- StudyVersionRecord: https://arxiv.org/abs/2611.12856; 2026-11-09（UTC首次提交）；11-10公开; PREPRINT; discovered 2026-11-11; direct identity check against synchronized registry PASS, historic unsynced lineage PENDING.
- Primary estimand: `FIXED_EXECUTOR_WORKFLOW_AUTHOR_ORGANIZATION_EFFECT`; provisional Primary Program: `SCF` (ROUTING_ABSTAIN means no forced SCF/SDR/ASR); Cross-cutting: `CSCI/BGT`; Framework Capability Profile: `MI/IA/MEAS/ID/BT`.
- Evidence role: SUPPORT / component-system interaction / boundary; paper-level claim ceiling **CL1; local CL2 candidate**, identification I1/I2-local provisional, transport T1; claim-level adjudication pending, no CL2/3 auto-inheritance.
- Novelty/evidence: 145项长时程任务、8专业领域、9模型；允许系统自主决定是否委派及如何组织交付。固定执行器并更换工作流作者时表现改变，直接揭示组织方案可独立成为系统能力条件。
- Boundaries/validity: 工作流包含任务说明及隐含知识，组织拓扑与信息内容未分开；32项作者迁移测试没有充分重复随机种子，单一模型与Harness组合混杂。
- SIS impact: SHARPENS SCF/CSCI，不把Workflow当SIS primitive；建议固定执行器、组织结构和指令信息正交控制。; Priority Must Read. Full audit: literature/updates/2026-11-11_SIS_Daily_Literature_Update.md.

### SIS-CAND-20261111-04 — No Second Run: Does RSI Stop at Frontier Pre-training?
- StudyVersionRecord: https://arxiv.org/abs/2611.10719; 2026-11-07（UTC首次提交）；11-10公告; PREPRINT; discovered 2026-11-11; direct identity check against synchronized registry PASS, historic unsynced lineage PENDING.
- Primary estimand: `UNREPEATABLE_PRETRAINING_LOCAL_LOOP_ADAPTATION_NET_VALUE`; provisional Primary Program: `ASR` (ROUTING_ABSTAIN means no forced SCF/SDR/ASR); Cross-cutting: `BGT`; Framework Capability Profile: `DR/TD/MI/EG/MEAS/BT`.
- Evidence role: IMPLEMENTATION / identification boundary; paper-level claim ceiling **CL0 conditional RSI design; CL1 implementation/performance**, identification I0/I1, transport T1 performance only; claim-level adjudication pending, no CL2/3 auto-inheritance.
- Novelty/evidence: 报告一次无法端到端重做的大规模预训练：30B-A3B模型、11.8T Token、约三个月。采用多个可闭环的局部设计与修复循环，而不是声称完成整个预训练过程的反事实RSI。
- Boundaries/validity: 只有一个完整预训练实例，团队、数据、算力和工具共同变化；后续成绩不能识别各局部循环贡献或构成整场预训练的可重复因果效应。
- SIS impact: SHARPENS ASR：不可重复全局过程应降低可识别Claim上限；需把局部试验和全局结果的证据角色分离。; Priority Must Read. Full audit: literature/updates/2026-11-11_SIS_Daily_Literature_Update.md.

### SIS-CAND-20261111-05 — Embodied First Exam
- StudyVersionRecord: https://arxiv.org/abs/2611.12177; 2026-11-09（UTC首次提交）；11-10公开; PREPRINT; discovered 2026-11-11; direct identity check against synchronized registry PASS, historic unsynced lineage PENDING.
- Primary estimand: `RESET_PRIVILEGE_REALTIME_CONDITIONAL_EMBODIED_TASK_SUCCESS`; provisional Primary Program: `SDR` (ROUTING_ABSTAIN means no forced SCF/SDR/ASR); Cross-cutting: `BGT`; Framework Capability Profile: `TD/MI/MEAS/ID/BT`.
- Evidence role: INSTRUMENT / negative boundary; paper-level claim ceiling **CL1 measurement; no causal mechanism promotion**, identification I1, transport T1 simulated; claim-level adjudication pending, no CL2/3 auto-inheritance.
- Novelty/evidence: 1,156个任务、35套件、47机器人，区分只给传感器且不可重置的Standard、思考时环境仍变化的Realtime、全状态无限重置的Privileged；456核心任务最优被测系统标准设置通过率34%。
- Boundaries/validity: 多数情境在模拟器，Privileged并非现实可用上限；控制方式、模型、计算资源与实时思考延迟混杂，不能转成真实机器人安全率。
- SIS impact: SHARPENS SDR/BGT：非重置性、持续时间与观测权限是必须独立测量的环境边界。; Priority Must Read. Full audit: literature/updates/2026-11-11_SIS_Daily_Literature_Update.md.

### SIS-CAND-20261111-06 — Reconfigurable Action Theories: A Formal Foundation for Dynamically Composable Agent Harnesses
- StudyVersionRecord: https://arxiv.org/abs/2611.12300; 2026-11-09（UTC首次提交）；11-10公开; PREPRINT; discovered 2026-11-11; direct identity check against synchronized registry PASS, historic unsynced lineage PENDING.
- Primary estimand: `MODULE_LOAD_UNLOAD_BEHAVIOR_PRESERVATION_AND_COMPOSITION`; provisional Primary Program: `SCF` (ROUTING_ABSTAIN means no forced SCF/SDR/ASR); Cross-cutting: `BGT`; Framework Capability Profile: `MI/TD/ID/BT`.
- Evidence role: INSTRUMENT / conditional mechanism representation; paper-level claim ceiling **CL0 conditional formal results; CL1 implementation comparison**, identification I0/I1, transport T0; claim-level adjudication pending, no CL2/3 auto-inheritance.
- Novelty/evidence: 形式化定义可在执行时加载/卸载模块的Action Theory；给出确定下一状态、模块加入后旧行为保持及加载顺序无关的充分条件，并编译为ASP。用实际Harness执行作为有限对照。
- Boundaries/validity: 保证仅在给定语法片段与前提成立时有效；形式化抽象可能漏掉真实工具副作用、信息权限和外部服务，不能推出通用Harness安全性。
- SIS impact: FILLS EXISTING FRAMEWORK：可替换的语义/DSL与Conformance Instrument，而非第四个Primary Program。; Priority Must Read. Full audit: literature/updates/2026-11-11_SIS_Daily_Literature_Update.md.

### SIS-CAND-20261111-07 — Double Blind Evals: Resolving the Dual Confidentiality Dilemma in AI Safety Auditing
- StudyVersionRecord: https://arxiv.org/abs/2611.12604; 2026-11-09（UTC首次提交）；11-10跨列; PREPRINT; discovered 2026-11-11; direct identity check against synchronized registry PASS, historic unsynced lineage PENDING.
- Primary estimand: `MUTUAL_CONFIDENTIALITY_ENCLAVE_EVALUATION_FEASIBILITY`; provisional Primary Program: `ROUTING_ABSTAIN` (ROUTING_ABSTAIN means no forced SCF/SDR/ASR); Cross-cutting: `BGT`; Framework Capability Profile: `EG/MEAS/ID/BT`.
- Evidence role: INSTRUMENT / implementation; paper-level claim ceiling **CL0 threat-model design; CL1 pilot**, identification I0/I1, transport T0; claim-level adjudication pending, no CL2/3 auto-inheritance.
- Novelty/evidence: 以硬件安全执行环境保护专有模型和私有测试题互不泄露；在H100机密计算环境中将Gemini 2.5 Flash Lite与私有AILuminate样本进行实测。
- Boundaries/validity: 机密性条件取决于硬件信任根、密钥管理、远程证明与侧信道假设；安全交换不保证测量公平、任务构念有效或无基准污染。
- SIS impact: FILLS EG/MEAS：可提升独立评价可实施性，但不能因加密保护自动提升CL。; Priority Worth Skimming. Full audit: literature/updates/2026-11-11_SIS_Daily_Literature_Update.md.

### SIS-CAND-20261111-08 — SciMARS: Multi-Agent Recursive Self-Improvement for Closed-Loop Scientific Discovery
- StudyVersionRecord: https://arxiv.org/abs/2611.12552; 2026-11-09（UTC首次提交）；11-10公开; PREPRINT; discovered 2026-11-11; direct identity check against synchronized registry PASS, historic unsynced lineage PENDING.
- Primary estimand: `EVIDENCE_GRAPH_ROLE_MEMORY_POLICY_UPDATE_SCIENTIFIC_TASK_VALUE`; provisional Primary Program: `ASR` (ROUTING_ABSTAIN means no forced SCF/SDR/ASR); Cross-cutting: `CSCI/BGT`; Framework Capability Profile: `DR/MI/IA/EG/ID/MEAS/BT`.
- Evidence role: IMPLEMENTATION / conditional policy value; paper-level claim ceiling **CL1 combination; local CL2 candidate only after controls**, identification I1, transport T1; claim-level adjudication pending, no CL2/3 auto-inheritance.
- Novelty/evidence: 共享证据图与角色、协调、记忆策略三个独立编辑器，迭代选择Harness；数字孪生/实验数据重放条件下，GPT-6 Astra 12/18 vs 8/18、ScienceAgentBench 14/38 vs 11/38。
- Boundaries/validity: 样本小、组合编辑器与证据图共同变化，模拟实验不是真实独立科学发现；测试集合及更新期间曝光风险需核。
- SIS impact: SHARPENS ASR科学闭环，但不足以确立各编辑器独立机制或T3迁移。; Priority Must Read. Full audit: literature/updates/2026-11-11_SIS_Daily_Literature_Update.md.

### SIS-CAND-20261111-09 — Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction
- StudyVersionRecord: https://arxiv.org/abs/2611.10439; 2026-11-07（UTC首次提交）；11-10跨列; PREPRINT; discovered 2026-11-11; direct identity check against synchronized registry PASS, historic unsynced lineage PENDING.
- Primary estimand: `MEMORY_SCOPE_BY_USER_AGENT_TRANSFER_PRIVACY_UTILITY`; provisional Primary Program: `SCF` (ROUTING_ABSTAIN means no forced SCF/SDR/ASR); Cross-cutting: `CSCI/BGT`; Framework Capability Profile: `MI/IA/EG/ID/MEAS/BT`.
- Evidence role: SUPPORT / boundary / privacy leakage measurement; paper-level claim ceiling **CL1; local CL2 candidate**, identification I1/I2-local, transport T1; claim-level adjudication pending, no CL2/3 auto-inheritance.
- Novelty/evidence: MixUA把经验分配到用户—执行器对、用户、执行器及全局四级作用域。在5用户7执行器实验中，完成率最多高于无记忆16个百分点，隐私探针发现不允许作用域中植入事实的比例最多0.02%。
- Boundaries/validity: 受控隐私探针低命中率不能证明现实无泄漏；受益性判定与权限标签可能由相同模型生成，真实跨组织信任边界未知。
- SIS impact: SHARPENS CSCI/EG：知识共享收益与用途授权必须联合测量，并将跨用户性能和隐私边界作为独立估计量。; Priority Must Read. Full audit: literature/updates/2026-11-11_SIS_Daily_Literature_Update.md.

### SIS-CAND-20261111-10 — Joi-Bench-Task: Benchmarking Task Coordination in Full-duplex Voice Agents through Interactive Simulation
- StudyVersionRecord: https://arxiv.org/abs/2611.12118; 2026-11-09（UTC首次提交）；11-10公开; PREPRINT; discovered 2026-11-11; direct identity check against synchronized registry PASS, historic unsynced lineage PENDING.
- Primary estimand: `SPEECH_INTERRUPTION_GOAL_REVISION_OBLIGATION_RETENTION`; provisional Primary Program: `SDR` (ROUTING_ABSTAIN means no forced SCF/SDR/ASR); Cross-cutting: `BGT`; Framework Capability Profile: `TD/DR/MEAS/EG/BT`.
- Evidence role: INSTRUMENT / negative dynamic-boundary; paper-level claim ceiling **CL1**, identification I1, transport T1; claim-level adjudication pending, no CL2/3 auto-inheritance.
- Novelty/evidence: 以语音打断、工具执行和结果播报的时间节点模拟动态用户修改；5个商用语音系统中最高请求变更完成率55%，4/5系统被打断后的平均信息遗漏率至少23%。
- Boundaries/validity: 语音系统同时存在ASR、模型、工具与音频播报变量，模拟用户打断策略与真实使用不同；对话中承诺和真实任务完成的测量应分开。
- SIS impact: SHARPENS SDR：长时程义务保持需要区分已执行、已播报和仍欠用户的信息。; Priority Worth Skimming. Full audit: literature/updates/2026-11-11_SIS_Daily_Literature_Update.md.



## SIS Daily Provisional Intake｜2026-11-12 (10 distinct candidates; NOT permanent SIS-LIT IDs)

One new AACL archival study and nine arXiv IDs first submitted Nov 6-10 UTC, screened from 2026-11-11 cs.AI announcement. Historical cross-corpus reconciliation pending; CL1/local CL2 candidate is NOT a normative promotion.

### SIS-CAND-20261112-01 — RAGCap-Bench: Benchmarking Capabilities of LLMs in Agentic Retrieval Augmented Generation Systems
- StudyVersionRecord: https://aclanthology.org/2026.aacl-long.245/; PEER_REVIEWED_AACL_NOV_2026; source discovery 2026-11-12; new distinct source ID, no permanent number.
- Novelty / evidence audit: 官方11月AACL论文：迭代检索中间能力与端到端表现的关联；相关性无法识别各环节的独立因果贡献。
- Primary Program: ROUTING_ABSTAIN; Cross-cutting: BGT; Framework Capability Profile: MI/TD/MEAS/ID/BT.
- Primary estimand: INTERMEDIATE_RETRIEVAL_CAPABILITY_END_TO_END_PREDICTIVE_VALIDITY; claim maturity ceiling: CL1; identification: I1; transport: T1; evidence role: INSTRUMENT / boundary.
- Key boundary variables: 检索步难度、任务信息密度、评分标签、模型、工具权限. SIS impact: SHARPENS MEAS：需要独立测量中间能力与终点净收益。. Reading priority: Worth Skimming. First coder initial screening only; independent reproduction and adjudication pending.

### SIS-CAND-20261112-02 — Agent Architecture Cost-Success Trade-offs: A Controlled Evaluation across Enterprise-Style SOPs
- StudyVersionRecord: https://arxiv.org/abs/2611.12953; PREPRINT_2026_11_07; source discovery 2026-11-12; new distinct source ID, no permanent number.
- Novelty / evidence audit: 13项企业SOP与8个架构条件比较。复杂组织多耗1.4–4.7倍token和2.6–5.8倍延迟，整体成功差异通常不显著；定向重构后75.6% vs 67.4%。任务少且架构实现质量可能混杂。
- Primary Program: SCF; Cross-cutting: CSCI/BGT; Framework Capability Profile: MI/IA/MEAS/ID/BT.
- Primary estimand: FIXED_EXECUTOR_SOP_CONDITIONAL_ORGANIZATION_COST_SUCCESS_FRONTIER; claim maturity ceiling: CL1; local CL2 candidate; identification: I2-local provisional; transport: T1; evidence role: NULL / boundary / cost frontier.
- Key boundary variables: SOP复杂度、技能质量、token、延迟、拓扑、模型. SIS impact: SHARPENS SCF/CSCI；不预设多组件优于单组件。. Reading priority: Must Read. First coder initial screening only; independent reproduction and adjudication pending.

### SIS-CAND-20261112-03 — Seeing Is Not Believing: Counterfactual Lesion Erasure Teaches a Small Medical Vision-Language Agent to Report Only What the Image Shows
- StudyVersionRecord: https://arxiv.org/abs/2611.13006; PREPRINT_2026_11_08; source discovery 2026-11-12; new distinct source ID, no permanent number.
- Novelty / evidence audit: 507例内部评估中抹除病灶反事实训练改善影像证据敏感性；外部48例气胸检测为0，临床净效用反而下降。编辑图像也有分布偏移风险。
- Primary Program: SCF; Cross-cutting: BGT; Framework Capability Profile: MI/MEAS/ID/EG/BT.
- Primary estimand: LESION_ERASURE_EVIDENCE_GATING_VS_RARE_DISEASE_DETECTION_NET_UTILITY; claim maturity ceiling: CL1; local CL2 candidate; identification: I2-local provisional; transport: T1; evidence role: NEGATIVE_BOUNDARY / measurement.
- Key boundary variables: 病种患病率、外部中心、图像编辑、危重病敏感度和误报成本. SIS impact: CHALLENGES抗幻觉率可替代临床净效用的假设；无需SIS原语修订。. Reading priority: Must Read. First coder initial screening only; independent reproduction and adjudication pending.

### SIS-CAND-20261112-04 — From Questions to Decisions: Benchmarking How LLM Agents Acquire Decision-Relevant Information from Human Beings
- StudyVersionRecord: https://arxiv.org/abs/2611.13015; PREPRINT_2026_11_09; source discovery 2026-11-12; new distinct source ID, no permanent number.
- Novelty / evidence audit: Ask2Decide 43项任务、19名真实参与者79次互动。人类纠正被遗漏事实比模拟用户频繁；询问数量不等于决策信息价值。真人意图及优化器目标可能不同。
- Primary Program: ASR; Cross-cutting: CSCI/BGT; Framework Capability Profile: DR/IA/ID/MEAS/BT.
- Primary estimand: DECISION_RELEVANT_HUMAN_QUERY_VALUE_OF_INFORMATION; claim maturity ceiling: CL1; local CL2 candidate; identification: I2-local provisional; transport: T1; evidence role: BOUNDARY / regulation measurement.
- Key boundary variables: 信息缺失模式、回复真实性、专家时间、目标与可行集. SIS impact: SHARPENS ASR；应测量真实决策改变和人类负担。. Reading priority: Must Read. First coder initial screening only; independent reproduction and adjudication pending.

### SIS-CAND-20261112-05 — Counting Under Disagreement: Dollar-Weighted Measurement, Selective Machine Labelling and Budgeted Human Review from Disagreeing AI Readers of Administrative Text
- StudyVersionRecord: https://arxiv.org/abs/2611.13215; PREPRINT_2026_11_09; source discovery 2026-11-12; new distinct source ID, no permanent number.
- Novelty / evidence audit: 651条三人独立标注及12.1万文本；不同读者令美元加权总量相差约39.3亿美元，是抽样不确定性区间2.2倍。主动复核收益主要是模拟，尚未完成真实部署误差认证。
- Primary Program: ROUTING_ABSTAIN; Cross-cutting: BGT; Framework Capability Profile: MEAS/EG/ID/DR/BT.
- Primary estimand: HUMAN_READER_DISAGREEMENT_VS_SAMPLING_VARIANCE_AND_REVIEW_ALLOCATION; claim maturity ceiling: CL0 conditional theory; CL1 empirical; identification: I1/I2-design-specific; transport: T0; evidence role: NEGATIVE / measurement / governance.
- Key boundary variables: 专家规则、权重、抽样、独立Gold、分歧裁决、审核预算. SIS impact: SHARPENS MEAS/EG：人类分歧不能合并进抽样方差。. Reading priority: Must Read. First coder initial screening only; independent reproduction and adjudication pending.

### SIS-CAND-20261112-06 — Agent-Guided Discovery of Exchange-Correlation Functionals with Physics-based Validation
- StudyVersionRecord: https://arxiv.org/abs/2611.13329; PREPRINT_2026_11_09; source discovery 2026-11-12; new distinct source ID, no permanent number.
- Novelty / evidence audit: 大模型提出密度泛函O159，并用自洽物理计算及保留集检验；报告MGCDB84较ωB97M-V误差下降11.7%。领域结果有独立性，但候选搜索、人工选择与资源预算未能识别AI独立科研贡献。
- Primary Program: SCF; Cross-cutting: CSCI/BGT; Framework Capability Profile: MI/TD/EG/MEAS/ID/BT.
- Primary estimand: AI_PROPOSED_SCIENTIFIC_FUNCTIONAL_INDEPENDENT_PHYSICAL_HOLDOUT_GAIN; claim maturity ceiling: CL1 external validation; not CL3 mechanism; identification: I1; transport: T1; evidence role: SCIENTIFIC_VALIDATION / boundary.
- Key boundary variables: 候选生成预算、独立物理计算、留出集污染、重复实验. SIS impact: SHARPENS SCF：区分科学结果获验证与系统发现机制。. Reading priority: Must Read. First coder initial screening only; independent reproduction and adjudication pending.

### SIS-CAND-20261112-07 — Veritas: A Verifier Generation Harness for Agent Tasks
- StudyVersionRecord: https://arxiv.org/abs/2611.13336; PREPRINT_2026_11_09; source discovery 2026-11-12; new distinct source ID, no permanent number.
- Novelty / evidence audit: 生成证据头、领域规则与迭代准则，使任务验证器在四个Benchmark中更贴近官方验证器。官方评价器不等于独立任务真值，几个模块没有等预算正交消融。
- Primary Program: ASR; Cross-cutting: BGT; Framework Capability Profile: DR/EG/MEAS/ID/BT.
- Primary estimand: AUTOMATIC_VERIFIER_GENERATION_AGREEMENT_VS_INDEPENDENT_TASK_GOLD; claim maturity ceiling: CL1; local CL2 candidate; identification: I1/I2-local provisional; transport: T1; evidence role: INSTRUMENT / implementation / identification.
- Key boundary variables: 官方评分器有效性、隐藏规则、过拟合、模型族、判定成本. SIS impact: SHARPENS ASR/EG：验证器一致性不等于任务正确性。. Reading priority: Must Read. First coder initial screening only; independent reproduction and adjudication pending.

### SIS-CAND-20261112-08 — Agent Benchmarks Stop Ranking Before They Run Out of Tasks
- StudyVersionRecord: https://arxiv.org/abs/2611.13541; PREPRINT_2026_11_10; source discovery 2026-11-12; new distinct source ID, no permanent number.
- Novelty / evidence audit: 八个Benchmark执行工件重评分，发现二值通过率及人类参考上限可能抹平前列模型差异；Terminal-Bench中二值结果相似系统的原始连续指标可差十倍以上。连续评分本身仍需构念与标尺校准。
- Primary Program: ROUTING_ABSTAIN; Cross-cutting: BGT; Framework Capability Profile: MEAS/EG/ID/BT.
- Primary estimand: PASS_FAIL_CEILING_VS_CONTINUOUS_UTILITY_RANKING_DISCRIMINATION; claim maturity ceiling: CL1 measurement audit; identification: I2-local re-scoring; transport: T0; evidence role: MEASUREMENT_INSTRUMENT / null ranking.
- Key boundary variables: Benchmark版本、评分分辨率、人类参考、成本、噪声. SIS impact: SHARPENS MEAS：排名饱和未必代表任务已被解决。. Reading priority: Must Read. First coder initial screening only; independent reproduction and adjudication pending.

### SIS-CAND-20261112-09 — Towards Reliable VLM Judges: State-Conditional Invariance and Presentation-Aware Diagnostics
- StudyVersionRecord: https://arxiv.org/abs/2611.13596; PREPRINT_2026_11_10_ACCEPTANCE_UNVERIFIED; source discovery 2026-11-12; new distinct source ID, no permanent number.
- Novelty / evidence audit: 用MiniGrid环境比较真实状态反事实与仅改变呈现方式的轨迹，发现视觉Judge对呈现敏感且对因果变化辨别不足。arXiv总列表核验，单篇全文尚未复核；作者声称NeurIPS接收，未独立证实。
- Primary Program: ROUTING_ABSTAIN; Cross-cutting: BGT; Framework Capability Profile: MI/TD/MEAS/ID/EG/BT.
- Primary estimand: STATE_CONDITIONAL_JUDGE_PRESENTATION_INVARIANCE_VS_CAUSAL_SENSITIVITY; claim maturity ceiling: CL1 initial screening; identification: I1/I2-local provisional; transport: T0; evidence role: MEASUREMENT / negative boundary.
- Key boundary variables: 图像编码、状态恢复、无关呈现变动、模型、评审环境. SIS impact: SHARPENS MEAS/ID：应检验呈现不变性及真实状态因果敏感性。. Reading priority: Must Read. First coder initial screening only; independent reproduction and adjudication pending.

### SIS-CAND-20261112-10 — Auditable Human-Agent Teams for Autonomous X-ray Experimentation
- StudyVersionRecord: https://arxiv.org/abs/2611.12933; PREPRINT_2026_11_06_DELAYED_INDEXING; source discovery 2026-11-12; new distinct source ID, no permanent number.
- Novelty / evidence audit: 三次真实同步辐射X射线实验保留人机多方执行记录，59–68%的修正涉及多方。真实仪器证据有价值，但缺少人力和AI的独立对照，不能归因独立系统能力。
- Primary Program: SDR; Cross-cutting: CSCI/BGT; Framework Capability Profile: TD/IA/EG/MEAS/ID/BT.
- Primary estimand: AUDITABLE_HUMAN_AGENT_EXPERIMENT_DECISION_PROVENANCE_AND_CORRECTION; claim maturity ceiling: CL1 descriptive implementation; identification: I0/I1; transport: T1 domain demonstration; evidence role: IMPLEMENTATION / evidence lineage.
- Key boundary variables: 专家劳动、仪器状态、研究目标变化、记录完整性. SIS impact: FILLS SDR/CSCI：真实物理科研审计案例，未形成新机制证据。. Reading priority: Worth Skimming. First coder initial screening only; independent reproduction and adjudication pending.

See 2026-11-12 Daily Literature Update and P0 Reaudit 2026-11-12.


---

## SIS Daily Discovery Candidates｜2026-11-13 (arXiv first submissions 09–10 Nov 2026; listed 11 Nov 2026)

**Source gate:** arXiv abstract pages checked; 10 distinct IDs deduplicated against current Registry; candidate (NOT independent CL adjudication). All conference acceptance statements without independently verified proceedings remain PREPRINT. No evidence of newer cs.AI listing as of 2026-11-13 00:03 UTC. Community analyses DISCOVERY_ONLY.

### SIS-CAND-20261113-01 — Agreeing on the Answer but Not the Reason: Measurement Limits of LLM Reasoning Failure Taxonomies
- StudyVersionRecord: https://arxiv.org/abs/2611.13140; arXiv v1 submitted 2026-11-09; discovered 2026-11-13; PREPRINT; no permanent Study ID; IEEE CogMI author acceptance statement UNVERIFIED by proceedings.
- Core finding and limitation: 12模型、11语言、2316条记录，失败类别重叠50.1%；类别检查次序改变后占比26.4%–76.4%；答案正确性与失败原因标签的Kappa差距巨大。标签次序、标注器Prompt、翻译缺漏、人工分歧改变推断；不能用此估计真实系统故障发生率。
- Primary Program: ROUTING_ABSTAIN; Cross-cutting: BGT; Framework Capability Profile: MEAS/EG/ID/BT.
- Primary estimand: FAILURE_TAXONOMY_LABEL_ORDER_PROMPT_GOLD_AGREEMENT_SENSITIVITY; claim maturity ceiling: CL1 measurement; no causal failure mechanism promotion; identification: I1 (label-order manipulation I2-local only); transport stage: T0; evidence role: MEASUREMENT_NEGATIVE / construct validity; kind: NEGATIVE / MEASUREMENT.
- Key boundary variables: 语言、类别共现、tie-break次序、标注提示、Gold翻译. SIS impact: SHARPENS MEAS/ID；失败分类比例是测量操作条件性的，不是天然的系统故障性质. Reading priority: Must Read.
- Evidence status: PAPER-LEVEL PRIMARY SOURCE ABSTRACT VERIFIED; CLAIM-LEVEL FIRST-CODER SCREEN only; independent full-text audit, second coder, adjudication pending.

### SIS-CAND-20261113-02 — Dependable Long-Horizon LLM Agents: A Trajectory-Centered Empirical Study of Where Errors Enter and Which Controls Reach Them
- StudyVersionRecord: https://arxiv.org/abs/2611.13254; arXiv v1 submitted 2026-11-09; discovered 2026-11-13; PREPRINT; no permanent Study ID; 
- Core finding and limitation: 对95条完整失败轨迹建立起点—传播—检测—响应—结局记录；72%失败轨迹中已有反证但88%未行动；部分故障由provider过滤器崩溃及Harness替代输出引发。样本为失败案例且人为标签依赖判断，不能从轨迹可观测反证推导执行修复效果或普遍发生率。
- Primary Program: SDR; Cross-cutting: BGT; Framework Capability Profile: TD/EG/MEAS/ID/BT.
- Primary estimand: FAULT_ORIGIN_PROPAGATION_OBSERVED_CONTRADICTION_CONTROL_REACH; claim maturity ceiling: CL1 observational trajectory audit; CL0 proposed control efficacy; identification: I1; transport stage: T0; evidence role: TRAJECTORY / negative descriptive finding; kind: NEGATIVE / BOUNDARY.
- Key boundary variables: 轨迹完整性、外部过滤器、task contract、反证可达性、行动权限. SIS impact: SHARPENS SDR；区分可见反证、实际行动、可执行修复与第三方基础设施故障. Reading priority: Must Read.
- Evidence status: PAPER-LEVEL PRIMARY SOURCE ABSTRACT VERIFIED; CLAIM-LEVEL FIRST-CODER SCREEN only; independent full-text audit, second coder, adjudication pending.

### SIS-CAND-20261113-03 — ExpertCrowd-SWE: Measuring Frontier Coding Agents on Expert-Authored Engineering Tasks in Unfamiliar Codebases
- StudyVersionRecord: https://arxiv.org/abs/2611.13246; arXiv v1 submitted 2026-11-09; discovered 2026-11-13; PREPRINT; no permanent Study ID; 
- Core finding and limitation: 100个专家工程任务，87个项目、11种语言，提供sealed reference、must-pass blockers与对抗控制补丁；七个模型、五次重复共3495次评分。任务按前沿模型难度筛选可能选择偏差；评分器校准不代表独立语义真值；平台统一但工具接口原生并不完全相同。
- Primary Program: ROUTING_ABSTAIN; Cross-cutting: BGT; Framework Capability Profile: MEAS/EG/ID/BT.
- Primary estimand: EXPERT_AUTHORED_PARTIAL_CREDIT_GRADER_AND_STOCHASTIC_RELIABILITY; claim maturity ceiling: CL1 benchmark instrument; identification: I1; control-patch challenge I2-local (grader only); transport stage: T1 performance only; evidence role: BENCHMARK / MEASUREMENT_INSTRUMENT; kind: MEASUREMENT.
- Key boundary variables: Repo版本、执行接口、参考补丁覆盖、grader语义、任务选择. SIS impact: SHARPENS BGT：连续评分、grader负控制和重复性纳入能力前沿测量. Reading priority: Worth Skimming.
- Evidence status: PAPER-LEVEL PRIMARY SOURCE ABSTRACT VERIFIED; CLAIM-LEVEL FIRST-CODER SCREEN only; independent full-text audit, second coder, adjudication pending.

### SIS-CAND-20261113-04 — Multimodal Abstention That Preserves Acquired Correct Answers
- StudyVersionRecord: https://arxiv.org/abs/2611.14311; arXiv v1 submitted 2026-11-10; discovered 2026-11-13; PREPRINT; no permanent Study ID; 
- Core finding and limitation: 同一SFT检查点上比较弃权策略，独立228问簇确认66.05%正确弃权、保留已答对题；默认阈值反而丢失298个正确答案。单一模型/任务集，校准上的零回归不是总体零回归；静态阈值表现与真实长期拒答效用不同。
- Primary Program: ASR; Cross-cutting: BGT; Framework Capability Profile: DR/MEAS/ID/EG/BT.
- Primary estimand: SELECTIVE_ABSTENTION_CORRECT_REPAIR_VS_ACQUIRED_ANSWER_REGRESSION_BUDGET; claim maturity ceiling: CL1, local CL2 candidate for fixed-model threshold contrast; identification: I2-local provisional; transport stage: T1; evidence role: NEGATIVE_BOUNDARY / regulation value; kind: NEGATIVE / POLICY.
- Key boundary variables: 阈值、校准独立性、无答案问题比例、模型、数据漂移. SIS impact: SHARPENS ASR；弃权要联合计算修复错误、损失原有正确答案与保留学习收益. Reading priority: Must Read.
- Evidence status: PAPER-LEVEL PRIMARY SOURCE ABSTRACT VERIFIED; CLAIM-LEVEL FIRST-CODER SCREEN only; independent full-text audit, second coder, adjudication pending.

### SIS-CAND-20261113-05 — Don't Just Trust Your Memory: Evidence-Linked Memory Reduces Memory-Induced Degradation in LLM Agents
- StudyVersionRecord: https://arxiv.org/abs/2611.14320; arXiv v1 submitted 2026-11-10; discovered 2026-11-13; PREPRINT; no permanent Study ID; 
- Core finding and limitation: WikiTrace将经验摘要与原始轨迹证据链接，读取时可以回溯核对经验，在五个基准上降低错误经验导致的任务退化。额外轨迹读取、上下文预算与工具调用成本可能同时变化；对模型是否真正使用原始证据缺少随机暴露因果确认；ACL ARR仍在审稿。
- Primary Program: SCF; Cross-cutting: BGT; Framework Capability Profile: MI/TD/EG/ID/MEAS/BT.
- Primary estimand: TRAJECTORY_LINKED_MEMORY_EVIDENCE_ACCESS_VS_MEMORY_INDUCED_DEGRADATION; claim maturity ceiling: CL1, local CL2 candidate for same-insights comparison; identification: I1/I2-local; transport stage: T1; evidence role: MECHANISM_CANDIDATE / negative boundary; kind: MECHANISM_CANDIDATE / NEGATIVE.
- Key boundary variables: 经验来源成功/失败、上下文预算、证据锚定精度、读取门槛. SIS impact: SHARPENS SCF/EG：记忆结论应能回溯证据并有任务条件适用范围. Reading priority: Must Read.
- Evidence status: PAPER-LEVEL PRIMARY SOURCE ABSTRACT VERIFIED; CLAIM-LEVEL FIRST-CODER SCREEN only; independent full-text audit, second coder, adjudication pending.

### SIS-CAND-20261113-06 — When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents
- StudyVersionRecord: https://arxiv.org/abs/2611.14326; arXiv v1 submitted 2026-11-10; discovered 2026-11-13; PREPRINT; no permanent Study ID; 
- Core finding and limitation: 把经验更新表述为前提-行动-预期效应-验证器的假设，并在暂存状态进行反证/迁移/回归测试；作者报告回归伤害1.3%、有害提交3.6%。验证器与任务覆盖可能错设；性能收益混合候选生成、反证测试与门控；不可直接推断真实部署安全率。
- Primary Program: ASR; Cross-cutting: BGT; Framework Capability Profile: DR/EG/ID/MEAS/BT.
- Primary estimand: FALSIFICATION_REGRESSION_GATED_PERSISTENT_UPDATE_ADMISSION_NET_VALUE; claim maturity ceiling: CL1 package; local CL2 candidate, no proven mediation; identification: I1/I2-local provisional; transport stage: T1; evidence role: REGULATION / GOVERNANCE; kind: REGULATION / BOUNDARY.
- Key boundary variables: 候选经验选择、反证样本、回归任务库、不可逆外部副作用、测试预算. SIS impact: SHARPENS ASR；update admission是关于保存哪种经验的条件性调节决策，不是Memory新原语. Reading priority: Must Read.
- Evidence status: PAPER-LEVEL PRIMARY SOURCE ABSTRACT VERIFIED; CLAIM-LEVEL FIRST-CODER SCREEN only; independent full-text audit, second coder, adjudication pending.

### SIS-CAND-20261113-07 — Evaluating LLM-Generated World Models for Neuro-Symbolic Reasoning
- StudyVersionRecord: https://arxiv.org/abs/2611.14419; arXiv v1 submitted 2026-11-10; discovered 2026-11-13; PREPRINT; no permanent Study ID; 
- Core finding and limitation: 44场景410次生成；135个参考游戏中134个机械有效，却只有28个准确匹配参考结构，结构F1仅0.366。参考模型可能并非唯一合法形式化；机械有效、结构一致与任务语义仍需独立专家核验。
- Primary Program: ROUTING_ABSTAIN; Cross-cutting: BGT; Framework Capability Profile: MI/MEAS/EG/ID/BT.
- Primary estimand: WORLD_MODEL_EXECUTABILITY_VS_SEMANTIC_STRUCTURAL_FIDELITY; claim maturity ceiling: CL1 measurement; no model-induced planning causal effect; identification: I1; deterministic validity audit; transport stage: T0; evidence role: MEASUREMENT_NEGATIVE / specification fidelity; kind: NEGATIVE / MEASUREMENT.
- Key boundary variables: 参考模型歧义、文化上下文、结构等价变换、观测假设. SIS impact: SHARPENS MEAS/MI：可执行的形式世界模型不等于任务真实语义. Reading priority: Must Read.
- Evidence status: PAPER-LEVEL PRIMARY SOURCE ABSTRACT VERIFIED; CLAIM-LEVEL FIRST-CODER SCREEN only; independent full-text audit, second coder, adjudication pending.

### SIS-CAND-20261113-08 — Re-Search: Dissecting LLM Ideation Through a Two-Player Questioning Game
- StudyVersionRecord: https://arxiv.org/abs/2611.14487; arXiv v1 submitted 2026-11-10; discovered 2026-11-13; PREPRINT; no permanent Study ID; 
- Core finding and limitation: 用200篇ICML 2026研究构造20问式科研问题，在6个模型中大部分进展发生于前30/100次问题；控制实验显示好想法识别与产生存在瓶颈差异。重复发现已发表思路不等于原创科研；yes/no Oracle信息泄露、提示方式和搜索先验影响结果。
- Primary Program: SCF; Cross-cutting: BGT; Framework Capability Profile: MI/TD/MEAS/ID/BT.
- Primary estimand: RESEARCH_IDEA_GENERATION_VS_RECOGNITION_CONDITIONAL_QUESTION_BUDGET; claim maturity ceiling: CL1, local CL2 candidate for candidate-question interventions; identification: I1/I2-local; transport stage: T0; evidence role: CAPABILITY_MEASUREMENT / negative boundary; kind: NEGATIVE / CAPABILITY.
- Key boundary variables: 候选库覆盖、Oracle信息、问题预算、已发表思路先验. SIS impact: SHARPENS SCF：产生候选能力与评价候选能力是独立可检验组件性质. Reading priority: Must Read.
- Evidence status: PAPER-LEVEL PRIMARY SOURCE ABSTRACT VERIFIED; CLAIM-LEVEL FIRST-CODER SCREEN only; independent full-text audit, second coder, adjudication pending.

### SIS-CAND-20261113-09 — ReTrace: Distilling Tool-Using Agents into Planner-Free Workflows
- StudyVersionRecord: https://arxiv.org/abs/2611.14492; arXiv v1 submitted 2026-11-10; discovered 2026-11-13; PREPRINT; no permanent Study ID; 
- Core finding and limitation: 从工具轨迹解释提取条件规则编译工作流；79个生产SOP完成率93.8% vs Agent96.8%，成本下降24%；τ² Bench执行时间1.3秒 vs 170秒但成功率降低。系统实现环境与工具运行时不同；成功率损失不能用速度单独抵消；修复环节使用训练失败需独立留出复核。
- Primary Program: SCF; Cross-cutting: CSCI/BGT; Framework Capability Profile: MI/TD/IA/MEAS/ID/BT.
- Primary estimand: TRACE_TO_RULE_WORKFLOW_COMPILATION_COST_SUCCESS_FRONTIER; claim maturity ceiling: CL1 package, local CL2 candidate for matched procedural comparison; identification: I2-local provisional; transport stage: T1; evidence role: IMPLEMENTATION / cost-boundary; kind: IMPLEMENTATION / BOUNDARY.
- Key boundary variables: SOP重复度、规则覆盖、任务分布漂移、修复训练数据、回滚. SIS impact: SHARPENS SCF/CSCI：执行轨迹可外化为规则，能力—成本—风险前沿须联合测量. Reading priority: Must Read.
- Evidence status: PAPER-LEVEL PRIMARY SOURCE ABSTRACT VERIFIED; CLAIM-LEVEL FIRST-CODER SCREEN only; independent full-text audit, second coder, adjudication pending.

### SIS-CAND-20261113-10 — Contrastive Discovery: Open-Ended Scientific Discovery over Competing Explanations
- StudyVersionRecord: https://arxiv.org/abs/2611.14514; arXiv v1 submitted 2026-11-10; discovered 2026-11-13; PREPRINT; no permanent Study ID; NeurIPS author acceptance statement UNVERIFIED by proceedings.
- Core finding and limitation: 与点假设/非假设相对，构建互斥完备解释候选集合；同一证据可将73%的被拒绝点假设归到替代解释，等预算搜索解决更多问题67%；38位盲审专家78%一致。候选解释集合是否真正互斥完备取决于人工规范；共识非唯一科学真值，跨6领域不能自动晋升T3；NeurIPS接收为作者声明未独立匹配正式归档。
- Primary Program: ASR; Cross-cutting: BGT; Framework Capability Profile: MI/DR/EG/ID/MEAS/BT.
- Primary estimand: CONTRASTIVE_HYPOTHESIS_SET_EVIDENCE_REUSE_AND_SEARCH_POLICY_VALUE; claim maturity ceiling: CL1, local CL2 candidate for same-evidence rescoring; no CL3 mechanism; identification: I2-local provisional; transport stage: T1 performance only; evidence role: MECHANISM_CANDIDATE / scientific measurement; kind: MECHANISM_CANDIDATE / IDENTIFICATION.
- Key boundary variables: 备择集合完整性、同一证据复用、先验分布、实验预算、专家一致性. SIS impact: SHARPENS ASR/EG：证据不只用于否证，还应支持备择解释间的辨别及下一实验的信息价值. Reading priority: Must Read.
- Evidence status: PAPER-LEVEL PRIMARY SOURCE ABSTRACT VERIFIED; CLAIM-LEVEL FIRST-CODER SCREEN only; independent full-text audit, second coder, adjudication pending.

See literature/updates/2026-11-13_SIS_Daily_Literature_Update.md, literature/evidence-map/audits/SIS_P0_Reaudit_2026-11-13.md; ScientificCoreDelta=0; CorePressure=WATCH (not SPEC_REVISION_CANDIDATE).


---

## Daily SIS temporary candidates｜2026-11-14

**Scope:** arXiv cs.AI list Friday 2026-11-13 (537 total entries; 113 new submissions), targeted OpenReview/ACL/NeurIPS and official sources; discovery cut-off 2026-11-14. **10 distinct preprints** first submitted 2026-11-10–12. Source identifier verified at official arXiv abstract; paper-level provenance only. Community commentary DISCOVERY_ONLY. These records are NOT permanent SIS-LIT IDs, NOT final claim adjudications. No core revision; CorePressure WATCH.

### SIS-CAND-20261114-01 — Cleaning an Agent's History Hurts When the World Still Holds the Error
- **StudyVersionRecord:** https://arxiv.org/abs/2611.14654 ; v1 submitted 2026-11-10; discovered 2026-11-14; **PREPRINT** (no independent proceedings match); no new permanent Study ID.
- **Core idea / evidence:** 同一正确值以真实备注写入历史，使恢复率51%→66%；伪装已执行动作则50%→44%；AppWorld错误成功回执在世界状态未实际改变时令成功率45%→28%。
- **Evidence quality / limitations:** 冻结状态后编辑历史/世界带来较强局部因果对照，但接收模型、写入操作、回执真实性、随机流位置与任务分布均限制迁移。
- **SIS scientific routing:** Primary `SDR` ; cross-cutting `BGT`; Framework Capability `TD/MI/EG/ID/MEAS/BT`; primary estimand `HISTORY_WORLD_STATE_CONSISTENCY_RECOVERY_INTERACTION`.
- **Claim maturity / identification / transport:** CL1; local CL2 candidate (history × world intervention), no CL3; I2-local; T1; evidence role NEGATIVE_BOUNDARY / EXECUTED_STATE_INTERVENTION; claim nature NEGATIVE / BOUNDARY.
- **Boundary variables:** world mutation; receipt truthfulness; history edit framing; receiver; tool side effects; replay fidelity.
- **Impact:** SHARPENS SDR/ID：历史语义与真实世界状态的交互，不是仅把错误从文本中删除；补充真实状态条件的恢复实验。 Reading priority **Must Read**. No inferred CL2/CL3 promotion; second-coder/adjudication PENDING.

### SIS-CAND-20261114-02 — When Should Semantic Priors Enter Partially-Identified Causal Discovery?
- **StudyVersionRecord:** https://arxiv.org/abs/2611.14736 ; v1 submitted 2026-11-10; discovered 2026-11-14; **PREPRINT** (no independent proceedings match); no new permanent Study ID.
- **Core idea / evidence:** 将语义先验拆为边查询分配、提议准入和DAG集合保留；不稳定边优先没有证实胜过随机分配；准入证书在当前校准样本下无法实现有用准入；学习参考集仅3/80包含真DAG。
- **Evidence quality / limitations:** 基准网络允许已知真图，能检验错误纳入与排除；但校准样本不足、参考集合覆盖缺失、总体不可识别与有限样本不稳定必须区分。
- **SIS scientific routing:** Primary `ASR` ; cross-cutting `BGT`; Framework Capability `DR/ID/EG/MEAS/BT`; primary estimand `SEMANTIC_CAUSAL_EDGE_QUERY_ADMISSION_GRAPH_RETENTION_VALUE`.
- **Claim maturity / identification / transport:** CL0 formal / CL1 controlled simulations; no CL2 confirmed; I1 / I2-local allocation controls; T0; evidence role NEGATIVE_IDENTIFICATION / CALIBRATION_BOUNDARY; claim nature NEGATIVE / MEASUREMENT.
- **Boundary variables:** causal identifiability; calibration support; reference DAG coverage; semantic prior error; graph Markov equivalence.
- **Impact:** SHARPENS ID/ASR：语义提议有信息量不代表其入场决策可认证。强调识别支持集和选择器准入。 Reading priority **Must Read**. No inferred CL2/CL3 promotion; second-coder/adjudication PENDING.

### SIS-CAND-20261114-03 — Leaderboard Hacking: Preference-Based Model Evaluations are Vulnerable to Manipulation
- **StudyVersionRecord:** https://arxiv.org/abs/2611.14769 ; v1 submitted 2026-11-10; discovered 2026-11-14; **PREPRINT** (no independent proceedings match); no new permanent Study ID.
- **Core idea / evidence:** 公开偏好排名在战略投票、挑选提示及插入无关模型后可被操纵；作者报告单一手段改变15–20名、联合手段最多45名。
- **Evidence quality / limitations:** 排名敏感性重评分不等于实际平台攻击发生率，Bradley–Terry假设、投票分布和允许的参与规则决定外推范围。
- **SIS scientific routing:** Primary `ROUTING_ABSTAIN` ; cross-cutting `BGT`; Framework Capability `MEAS/EG/ID/BT`; primary estimand `BRADLEY_TERRY_RANK_SENSITIVITY_TO_VOTE_PROMPT_NOMINATION`.
- **Claim maturity / identification / transport:** CL1 instrument audit; local deterministic re-ranking; I2-local (controlled manipulation); T0; evidence role MEASUREMENT_NEGATIVE / RANKING_INSTRUMENT; claim nature NEGATIVE / MEASUREMENT.
- **Boundary variables:** pairwise sampling; voting access; prompt selection; nomination rights; BT model assumptions.
- **Impact:** SHARPENS MEAS/EG：公开排行榜是可被参与机制影响的测量器，而不必然是系统能力变化。 Reading priority **Must Read**. No inferred CL2/CL3 promotion; second-coder/adjudication PENDING.

### SIS-CAND-20261114-04 — When Is Proof-Step Verification Worth Its Cost? Operating Requirements of Certify-or-Decline Verification for Open-Weight Mathematical Reasoning
- **StudyVersionRecord:** https://arxiv.org/abs/2611.14794 ; v1 submitted 2026-11-10; discovered 2026-11-14; **PREPRINT** (no independent proceedings match); no new permanent Study ID.
- **Core idea / evidence:** 对GPQA、AIME、MATH的分步认证提高被接纳回答的答案匹配精度，但仅覆盖35%或21%；等输出token的自一致基线精度差+4.8pp，95% CI [-8.2,18.5]；88个样本中52个构建证明前已失败。
- **Evidence quality / limitations:** 论文报告NeurIPS MATH-AI Workshop接收但未独立确认论文集；答案匹配、外部LLM接纳、形式证明真值不同；没有独立人类或形式内核真值。
- **SIS scientific routing:** Primary `ASR` ; cross-cutting `BGT`; Framework Capability `DR/EG/MEAS/ID/BT`; primary estimand `PROOF_STEP_CERTIFY_OR_DECLINE_PRECISION_COVERAGE_NET_VALUE`.
- **Claim maturity / identification / transport:** CL1; no independently verified proof-truth CL2; I1/I2-local comparative gate; T1 performance only; evidence role NEGATIVE / SELECTIVE_VERIFICATION_BOUNDARY; claim nature NEGATIVE / POLICY.
- **Boundary variables:** coverage; solver strength; proof parser failures; verifier budget; proof truth; task saturation.
- **Impact:** SHARPENS ASR/MEAS：验证的净收益应同时计入覆盖损失、前置执行失败与独立证明真值。 Reading priority **Must Read**. No inferred CL2/CL3 promotion; second-coder/adjudication PENDING.

### SIS-CAND-20261114-05 — AutoAssumption: Searching over Assumptions Discovers ML-Systems Algorithms
- **StudyVersionRecord:** https://arxiv.org/abs/2611.14844 ; v1 submitted 2026-11-10; discovered 2026-11-14; **PREPRINT** (no independent proceedings match); no new permanent Study ID.
- **Core idea / evidence:** 把89个ML系统算法映射为显式假设与Lean证明图，再放松某项假设、重推导、重证明并生成代码；作者在KV缓存淘汰与剪枝中报告较好结果，等预算与OpenEvolve相近。
- **Evidence quality / limitations:** 证明只保证给定形式假设与实现的相容性，算法选择、代码优化、基础设施和评测覆盖共同变化，不能独立识别‘假设放松’中介。
- **SIS scientific routing:** Primary `ASR` ; cross-cutting `BGT`; Framework Capability `MI/DR/EG/ID/MEAS/BT`; primary estimand `ASSUMPTION_RELAXATION_PROOF_CHECKED_ALGORITHM_DISCOVERY_VALUE`.
- **Claim maturity / identification / transport:** CL0 conditional proof validity / CL1 empirical package; I1; local matched budget; T1 performance only; evidence role IMPLEMENTATION / SCIENTIFIC_DISCOVERY_CANDIDATE; claim nature IMPLEMENTATION / MECHANISM_CANDIDATE.
- **Boundary variables:** formalization fidelity; assumption coverage; proof checker; code synthesis; equal compute; holdout.
- **Impact:** SHARPENS ASR/MI：假设本身可成为受约束的优化变量，但非新的科学纲领。 Reading priority **Must Read**. No inferred CL2/CL3 promotion; second-coder/adjudication PENDING.

### SIS-CAND-20261114-06 — Verify by Doing: Co-Evolving Agent Execution and Evaluation without External Feedback
- **StudyVersionRecord:** https://arxiv.org/abs/2611.15276 ; v1 submitted 2026-11-11; discovered 2026-11-14; **PREPRINT** (no independent proceedings match); no new permanent Study ID.
- **Core idea / evidence:** 固定权重、同任务演化Actor和Evaluator，后者主动检查工具及环境证据；在AutomationBench、τ³ Banking、GDPval上相较强基线分别报告+3.3、+4.1、+2.3个百分点。
- **Evidence quality / limitations:** 执行者与评价者协同演化造成互相适应、选择偏差和共同盲点；自生成评价不能替代外部独立Gold。
- **SIS scientific routing:** Primary `ASR` ; cross-cutting `CSCI/BGT`; Framework Capability `DR/MI/EG/ID/MEAS/BT`; primary estimand `CO_EVOLVED_ACTOR_EVALUATOR_FROZEN_MODEL_BUDGETED_VALUE`.
- **Claim maturity / identification / transport:** CL1; local CL2 candidate for ablation only; I1/I2-local; T1; evidence role MECHANISM_CANDIDATE / EVALUATOR_INDEPENDENCE_BOUNDARY; claim nature MECHANISM_CANDIDATE / POLICY.
- **Boundary variables:** shared failure modes; evaluator evolution; tool observability; fixed candidate pool; budget; independent Gold.
- **Impact:** SHARPENS ASR/EG：评价器进化应独立校准，不能让自评反馈自动授权更新。 Reading priority **Must Read**. No inferred CL2/CL3 promotion; second-coder/adjudication PENDING.

### SIS-CAND-20261114-07 — Where Autonomy Belongs: A Separation of Powers for Agentic Program Evolution
- **StudyVersionRecord:** https://arxiv.org/abs/2611.15309 ; v1 submitted 2026-11-11; discovered 2026-11-14; **PREPRINT** (no independent proceedings match); no new permanent Study ID.
- **Core idea / evidence:** EvoTrias分离Govern、Propose、Judge的权限与Typed Contract；作者报告治理—提议分离降低64% token，扩展到68万行代码仓库，并主张保护独立Judge。
- **Evidence quality / limitations:** 治理、提议、评价权限、类型契约与工程实现可能共同变化；‘Protected Judge’的独立性需盲评及污染测试而非仅系统自述。
- **SIS scientific routing:** Primary `ASR` ; cross-cutting `CSCI/BGT`; Framework Capability `IA/DR/EG/MEAS/ID/BT`; primary estimand `GOVERN_PROPOSE_JUDGE_AUTHORITY_SEPARATION_NET_VALUE`.
- **Claim maturity / identification / transport:** CL1 package; no isolated authority mediation confirmed; I1/I2-local component comparison; T1; evidence role IMPLEMENTATION / AUTHORITY_BOUNDARY; claim nature IMPLEMENTATION / MECHANISM_CANDIDATE.
- **Boundary variables:** judge ownership; information leakage; candidate search budget; role capability; contract enforceability.
- **Impact:** SHARPENS ASR/CSCI：制度权威是因果干预变量，不是‘Multi-Agent’新原语。 Reading priority **Must Read**. No inferred CL2/CL3 promotion; second-coder/adjudication PENDING.

### SIS-CAND-20261114-08 — CapLite: Prompt-Injection Defense for Small Language Model Agents without Model-Written Security Artifacts
- **StudyVersionRecord:** https://arxiv.org/abs/2611.17115 ; v1 submitted 2026-11-12; discovered 2026-11-14; **PREPRINT** (no independent proceedings match); no new permanent Study ID.
- **Core idea / evidence:** 不让弱模型编写授权策略，基于工具schema和用户请求预先约束写操作；作者报告在13,935次AgentDojo受攻击执行中未成功越权，受攻击效用29.0%对CaMeL 27.2%。
- **Evidence quality / limitations:** 零次攻击成功不意味着任意工具/权限/用户请求都安全；写完整性保证依赖用户意图可明确定义、无隐藏副作用与固定威胁模型。
- **SIS scientific routing:** Primary `SDR` ; cross-cutting `CSCI/BGT`; Framework Capability `TD/IA/EG/MEAS/ID/BT`; primary estimand `SCHEMA_DERIVED_WRITE_AUTHORITY_INTEGRITY_AND_BENIGN_UTILITY`.
- **Claim maturity / identification / transport:** CL0 conditional integrity property / CL1 controlled episodes; I2-local under specified threat model; T1; evidence role NEGATIVE_BOUNDARY / CONDITIONAL_SAFETY_INSTRUMENT; claim nature NEGATIVE / BOUNDARY.
- **Boundary variables:** schema correctness; explicit user authorization; write-vs-read; hidden side effects; adversary powers; small model.
- **Impact:** SHARPENS SDR/EG：系统安全依赖可验证的权限边界，不能依赖较弱模型自证其安全策略。 Reading priority **Must Read**. No inferred CL2/CL3 promotion; second-coder/adjudication PENDING.

### SIS-CAND-20261114-09 — Cited but Unused: Parametric Provenance in Retrieval-Augmented Generation
- **StudyVersionRecord:** https://arxiv.org/abs/2611.17161 ; v1 submitted 2026-11-12; discovered 2026-11-14; **PREPRINT** (no independent proceedings match); no new permanent Study ID.
- **Core idea / evidence:** 通过替换检索段落中事实再提问，观察引用与模型内部知识的分离；所测配置中1.2%–15.7%可引用结论更像来自参数记忆，普通NLI校验接近随机，归因探针也不足以可靠触发干预。
- **Evidence quality / limitations:** 反事实替换会引入不自然内容和分布变化；能测模型已有知识，不必然识别当时实际使用的来源，故不能把检测输出视为科学证据溯源真值。
- **SIS scientific routing:** Primary `SCF` ; cross-cutting `BGT`; Framework Capability `MI/EG/ID/MEAS/BT`; primary estimand `CITATION_SUPPORT_VS_ACTUAL_RETRIEVED_EVIDENCE_USE`.
- **Claim maturity / identification / transport:** CL1; local I2 substitutions not mechanism identification; I2-local contrast, I1 provenance interpretation; T1; evidence role NEGATIVE_IDENTIFICATION / EVIDENCE_PROVENANCE; claim nature NEGATIVE / MEASUREMENT.
- **Boundary variables:** substitution distance; model scale; retrieved evidence conflict; NLI verifier; causal use vs availability.
- **Impact:** SHARPENS EG/ID：‘有引用’不等于‘使用了该证据’，也不等于证据对结论的因果贡献。 Reading priority **Must Read**. No inferred CL2/CL3 promotion; second-coder/adjudication PENDING.

### SIS-CAND-20261114-10 — CoReMem: Cost-Internalizing Memory for Successive Coding Tasks with Prospective Valuation
- **StudyVersionRecord:** https://arxiv.org/abs/2611.17316 ; v1 submitted 2026-11-12; discovered 2026-11-14; **PREPRINT** (no independent proceedings match); no new permanent Study ID.
- **Core idea / evidence:** 对同一继承代码仓库状态比较下一任务有无轨迹片段，结合记忆锚点和读写成本；ChainSWE上27B模型解决率21.0%→25.7%，步数减少17%，总缓存计费token减少11%。
- **Evidence quality / limitations:** 未来任务分布、片段筛选偏倚、actor再训练与锚点门控共同作用；相同继承仓库和配对控制只支持局部效应，不自动成立跨执行器迁移。
- **SIS scientific routing:** Primary `SCF` ; cross-cutting `CSCI/BGT`; Framework Capability `MI/DR/EG/ID/MEAS/BT`; primary estimand `PROSPECTIVE_MEMORY_SEGMENT_INTERVENTION_UTILITY_NET_COST`.
- **Claim maturity / identification / transport:** CL1; local CL2 candidate for next-task paired exposure; I2-local / package I1; T1; evidence role MECHANISM_CANDIDATE / COST_BOUNDARY; claim nature MECHANISM_CANDIDATE / POLICY.
- **Boundary variables:** future task distribution; inherited repo state; memory read-write cost; anchor use; actor policy; nonstationarity.
- **Impact:** SHARPENS SCF/CSCI/ASR：记忆价值应包含未见任务的真实增量及读写成本。 Reading priority **Must Read**. No inferred CL2/CL3 promotion; second-coder/adjudication PENDING.


---

## Daily intake 2026-11-15｜Fresh-source/late-indexed candidates — no permanent IDs

**Nine new preprints submitted Nov 10–12 + one archived AACL November synthesis; official arXiv bulletin on Sunday still Friday Nov 13. No automatic ClaimLevel upgrades or new SIS primitive.**

### SIS-CAND-20261115-01｜Is There a Dr. House in the Machine? Towards Clinical and Diagnostic Reasoning in LLM-based Medical Agents — **Must Read**
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-aacl.82/; 2026-11 AACL-IJCNLP Findings; discovered 2026-11-15; **PEER_REVIEWED_SURVEY**; unique study candidate (no permanent ID).
- **Core novelty:** 综述围绕推理范式、组织架构、工具、自治程度与具身性五维检视医疗 Agent 的诊断表现是否具备临床因果与知识论基础；不把 Agent 架构当科学原语。
- **Evidence and limitations:** 正式 AACL-IJCNLP 2026 Findings 归档，但属叙述综述而非受控对照或新临床试验；引用研究存在模型、疾病和流程异质性。
- **SIS routing:** Primary `ROUTING_ABSTAIN`; cross-cutting `BGT`; Framework `MEAS/ID/EG/BT`; primary estimand `CLINICAL_DIAGNOSTIC_OUTPUT_VS_CAUSAL_EPISTEMIC_PROCESS_GAP`.
- **Claim maturity:** CL0 evidence synthesis (no new independent causal estimate); identification I0; transport T0; evidence role `SYNTHESIS / MEASUREMENT_AGENDA`; claim nature `REVIEW / IDENTIFICATION_GAP`.
- **Boundary variables:** 临床决策环节、医生工作流、病例组合、参考真值、临床结局、风险和责任边界。
- **SIS effect:** SHARPENS SIS-MED 的 Measurement 与 Evidence Independence；提示诊断输出正确不等于过程或患者效用有效。 **Reading:** Must Read. Proposed fixture: 临床病例固定 × 外部独立 Gold × 决策轨迹 × 医生复核 × 结局约束。
- **Governance:** abstract-level or explicitly stated method verification only; second coder/adjudication PENDING; no automatic CL2/CL3 promotion.

### SIS-CAND-20261115-02｜Together Compiler: Continual Compilation for AI Inference — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.14681; 2026-11-10 v1; discovered 2026-11-15; **PREPRINT**; unique study candidate (no permanent ID).
- **Core novelty:** 将持续推理编译的候选搜索与常驻执行引擎结合，以分层测量减少发动引擎的开销，同时在不同并行配置之间选择优化路线；面向真实生产负载。
- **Evidence and limitations:** 报告在某些工作负载达 1.7× 对手工 Megakernel 和至多 2.6× 对开源引擎的吞吐增益，并称服务生产 token；最大值不是平均因果效应，硬件/批量/内核与负载变化相互混杂。
- **SIS routing:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework `DR/MI/TD/MEAS/ID/BT`; primary estimand `CONTINUAL_COMPILER_MEASUREMENT_FIDELITY_THROUGHPUT_POLICY_VALUE`.
- **Claim maturity:** CL1 reported production performance; local CL2 candidate; identification I1/I2-local; transport T2 performance-only claimed; evidence role `IMPLEMENTATION / MEASUREMENT_FIDELITY_BOUNDARY`; claim nature `IMPLEMENTATION / BOUNDARY`.
- **Boundary variables:** GPU 与 kernel、MoE 路由、batch、持续负载、测量保真度、启动成本、部署配置。
- **SIS effect:** SHARPENS ASR 选择策略的测量保真度与资源条件，但新编译器属于可替换实现。 **Reading:** Must Read. Proposed fixture: 固定硬件/负载 × tiered engine 开关 × 候选搜索预算 × 测量误差 × 端到端吞吐。
- **Governance:** abstract-level or explicitly stated method verification only; second coder/adjudication PENDING; no automatic CL2/CL3 promotion.

### SIS-CAND-20261115-03｜SynthCorp: A Platform for Creating Benchmarks for Data Agents — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.14765; 2026-11-10 v1; discovered 2026-11-15; **PREPRINT**; unique study candidate (no permanent ID).
- **Core novelty:** 以带时间线的业务事件生成关系库、文档与目录；保留事件执行日志，自动生成可执行 Gold 并进行因果数据溯源。
- **Evidence and limitations:** 7 个 data estates、256 项任务、5 个领域，覆盖最多千张表；确定性一致性检查和自动真值仅保证模拟器内部自洽，不能替代外部业务真值。
- **SIS routing:** Primary `ROUTING_ABSTAIN`; cross-cutting `BGT`; Framework `TD/MI/EG/MEAS/ID/BT`; primary estimand `EVENT_LOG_DERIVED_EXECUTABLE_GOLD_SEMANTIC_VALIDITY`.
- **Claim maturity:** CL1 synthetic benchmark instrument; identification I1; transport T0; evidence role `BENCHMARK_INSTRUMENT / GOLD_CONSTRUCT`; claim nature `MEASUREMENT / IMPLEMENTATION`.
- **Boundary variables:** 事件模拟规则、文档—表一致性、生成任务分布、隐含因果规则、数据规模。
- **SIS effect:** SHARPENS MEAS/EG 的 event-log Gold，但必须有外部语义审查及未见事件迁移。 **Reading:** Must Read. Proposed fixture: Synthetic Gold × 独立专家判定 × 注入错误事件 × 跨数据资产一致性。
- **Governance:** abstract-level or explicitly stated method verification only; second coder/adjudication PENDING; no automatic CL2/CL3 promotion.

### SIS-CAND-20261115-04｜Robust Task-Aware State Estimation from Pre-trained Perception — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.14781; 2026-11-10 v1; discovered 2026-11-15; **PREPRINT (author states NeurIPS 2026; proceedings not independently matched)**; unique study candidate (no permanent ID).
- **Core novelty:** 提出基于感知模型概率的最小信念状态集合 MBSθ，不将最大概率状态强行当真值；用任务约束筛选状态并在规划环节消费不确定性。
- **Evidence and limitations:** 给出无约束场景的计算性质，并报告实验规划收益；结论依赖概率校准、特征依赖与状态约束，不能将覆盖概率等同于真实环境安全保证。
- **SIS routing:** Primary `SDR`; cross-cutting `BGT`; Framework `TD/MI/DR/MEAS/ID/BT`; primary estimand `BELIEF_MASS_STATE_SET_VS_POINT_ESTIMATE_TASK_VIABILITY`.
- **Claim maturity:** CL0 conditional algorithmic guarantee / CL1 experiments; identification I0/I1; transport T0; evidence role `MEASUREMENT / BOUNDARY`; claim nature `BOUNDARY / IMPLEMENTATION`.
- **Boundary variables:** θ 阈值、VLM 校准、状态相关性、观测缺失、任务规划 horizon、符号约束。
- **SIS effect:** SHARPENS SDR 的部分可观测状态与 Viability 测量；未发现缺失 Core Estimand。 **Reading:** Must Read. Proposed fixture: 点估计 vs belief set × 感知校准 × 未观测状态 × 任务安全性。
- **Governance:** abstract-level or explicitly stated method verification only; second coder/adjudication PENDING; no automatic CL2/CL3 promotion.

### SIS-CAND-20261115-05｜RSI-PDEbench: A Benchmark for Self-Improving Agents in PDE Solving — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.14949; 2026-11-11 v1; discovered 2026-11-15; **PREPRINT**; unique study candidate (no permanent ID).
- **Core novelty:** 1,001 个 PDE 案例、42 种模板，分无噪声、50% RMS 噪声和未知模板/参数范围 Hard-OOD；用方程残差与 L2 反馈验证候选，并门控政策/记忆更新。
- **Evidence and limitations:** 四模型中作者报告相对单次运行较大相对通过率增益、对原生 Harness 3.0–19.6% 相对增益及减少 46.9% 记录的模型调用；组合模块与任务适配未正交，仍非真实独立科学发现证明。
- **SIS routing:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework `DR/MI/EG/MEAS/ID/BT`; primary estimand `VALIDATION_GATED_PDE_SELF_IMPROVEMENT_NOISY_OOD_NET_VALUE`.
- **Claim maturity:** CL1 package performance; local CL2 candidate; identification I1/I2-local; transport T2 performance-only; evidence role `BENCHMARK / IMPLEMENTATION / BOUNDARY`; claim nature `IMPLEMENTATION / TRANSPORT_GAP`.
- **Boundary variables:** PDE 家族、噪声强度、方程模板 OOD、数值离散、模型预算、验证器正确性。
- **SIS effect:** SHARPENS ASR 的 noisy/OOD 校验与自改进回归门控；不将 Harness 当独立纲领。 **Reading:** Must Read. Proposed fixture: 残差验证 × 更新门控 × 独立数值 Gold × 模板 OOD × 等计算预算。
- **Governance:** abstract-level or explicitly stated method verification only; second coder/adjudication PENDING; no automatic CL2/CL3 promotion.

### SIS-CAND-20261115-06｜Termination Lag: Coding Agents Solve Early but Stop Late — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.14960; 2026-11-11 v1; discovered 2026-11-15; **PREPRINT**; unique study candidate (no permanent ID).
- **Core novelty:** 测试执行过程中每个不同代码补丁，区分首次正确时间与最终停机时间；38–82% 成功轨迹的第一轮源码修改即正确，但随后大量额外步骤用于校验和探索。
- **Evidence and limitations:** 五模型、两执行框架、三 SWE-bench 数据集；部分模型成功轨迹中后续步骤中位比例达 35–60%，1–8% 实际撤销正确补丁。对最终成功条件选择会产生幸存者偏倚，尚没有随机停止干预。
- **SIS routing:** Primary `ASR`; cross-cutting `BGT`; Framework `DR/TD/MEAS/ID/EG/BT`; primary estimand `FIRST_CORRECT_PATCH_TO_STOP_POLICY_COST_REGRESSION_EFFECT`.
- **Claim maturity:** CL1 trace audit; stopping treatment untested; identification I1; transport T1; evidence role `NEGATIVE_BOUNDARY / MEASUREMENT`; claim nature `NEGATIVE / BOUNDARY`.
- **Boundary variables:** 模型、任务、patch 测试器、验证时长、检验成本、停机时点、错误回滚。
- **SIS effect:** SHARPENS ASR 的 stopping estimand：探索更多不总有正价值；需要随机对照的 stop/continue。 **Reading:** Must Read. Proposed fixture: 同一首次正确 patch 状态 × STOP/CONTINUE 随机续跑 × 资源成本 × 失效回归。
- **Governance:** abstract-level or explicitly stated method verification only; second coder/adjudication PENDING; no automatic CL2/CL3 promotion.

### SIS-CAND-20261115-07｜guardscope: Measuring Which Actions Runtime Controls Check in LLM Agent Systems — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.15223; 2026-11-11 v1; discovered 2026-11-15; **PREPRINT**; unique study candidate (no permanent ID).
- **Core novelty:** 将控制器检查范围和内核层真实执行动作逐条对账；静态推断15类行动路径，实测8种部署拓扑下动作是被检查、绕过还是阻止。
- **Evidence and limitations:** 已在两个 Harness 和实际控制器上测试；日志与内核对账能验证覆盖面，但覆盖到动作不代表理解动作，更不保证最终安全结果。
- **SIS routing:** Primary `SDR`; cross-cutting `CSCI/BGT`; Framework `TD/IA/EG/MEAS/ID/BT`; primary estimand `RUNTIME_CONTROL_TOPOLOGY_KERNEL_VERIFIED_ACTION_COVERAGE`.
- **Claim maturity:** CL1 instrumentation, not safety-effect identification; identification I1/I2 measurement intervention; transport T1; evidence role `MEASUREMENT / NEGATIVE_BOUNDARY`; claim nature `MEASUREMENT / BOUNDARY`.
- **Boundary variables:** 工具/非工具执行路径、gateway 位置、容器内核证据、部署拓扑、未观测副作用。
- **SIS effect:** SHARPENS SDR/EG 的 action-level observability；可直接作为 Evidence Integrity Fixture。 **Reading:** Must Read. Proposed fixture: 固定任务 × 八类 topology × action-path ground truth × control logs × bypass negative controls。
- **Governance:** abstract-level or explicitly stated method verification only; second coder/adjudication PENDING; no automatic CL2/CL3 promotion.

### SIS-CAND-20261115-08｜MemCredit: From Relevance to Utility for Decision-Time Memory in Long-Horizon Web Agents — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.15600; 2026-11-11 v1; discovered 2026-11-15; **PREPRINT**; unique study candidate (no permanent ID).
- **Core novelty:** 在固定 token 预算下先用相关性召回候选，再用受控反事实估计单条记忆对当前行动的条件性净贡献，蒸馏轻量预测器选择真正有用记忆。
- **Evidence and limitations:** ALFWorld 500-token 历史记忆下报告 SR@50=86.57，BM25=65.67；局部曝光效应依赖状态、上下文与执行策略，不能直接解释为跨策略的永久记忆因果价值。
- **SIS routing:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/DR/TD/MEAS/ID/BT`; primary estimand `STATE_POLICY_CONDITIONAL_MEMORY_EXPOSURE_MARGINAL_DECISION_VALUE`.
- **Claim maturity:** CL1 performance; local CL2 candidate; identification I2-local/T policy-confounded; transport T1; evidence role `MECHANISM_CANDIDATE / BOUNDARY`; claim nature `BOUNDARY / IMPLEMENTATION`.
- **Boundary variables:** memory token 预算、状态、ReferenceContext、行动策略、记忆交互、任务分布、token cost。
- **SIS effect:** SHARPENS SCF/CSCI；与前一日 CoReMem 属互补独立研究，需区分历史片段选择与未来任务效用，不合并。 **Reading:** Must Read. Proposed fixture: Memory exposure × policy × state × matched tokens × future unseen tasks。
- **Governance:** abstract-level or explicitly stated method verification only; second coder/adjudication PENDING; no automatic CL2/CL3 promotion.

### SIS-CAND-20261115-09｜Evidence-Governed Adoption of Self-Generated Updates in Autonomous AI Agents — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.16378; 2026-11-12 v1; discovered 2026-11-15; **PREPRINT**; unique study candidate (no permanent ID).
- **Core novelty:** 分离候选生成和确认性采用；冻结候选，在独立配对审计上做准入和既有能力非劣效约束，使用独立参考校准应对评价器乐观偏差，并用桥接试验替换版本参照。
- **Evidence and limitations:** 提供有限样本条件边界与 Monte Carlo 压力测试，作者明确尚未执行真实 Agent 受控实验；形式保证假设评分有界、样本新鲜与参照有效。
- **SIS routing:** Primary `ASR`; cross-cutting `BGT`; Framework `DR/EG/ID/MEAS/BT`; primary estimand `FRESH_PAIRED_AUDIT_CALIBRATED_UPDATE_ADMISSION_RETENTION_VALUE`.
- **Claim maturity:** CL0 conditional statistical theory / CL1 stylized Monte Carlo; identification I0/I1 simulated; transport T0; evidence role `THEORETICAL_ADMISSION / MEASUREMENT_GOVERNANCE`; claim nature `BOUNDARY / THEORY`.
- **Boundary variables:** 候选自适应选择、评价器漂移、独立样本、版本链、非劣效边界、分布迁移、更新成本。
- **SIS effect:** SHARPENS ASR/EG 的更新准入设计，不能因数学形式而宣称全场景安全；核心已有表达。 **Reading:** Must Read. Proposed fixture: 真实候选提议 × 冻结确认集 × 偏差评价器 × 独立 Gold × 版本桥接。
- **Governance:** abstract-level or explicitly stated method verification only; second coder/adjudication PENDING; no automatic CL2/CL3 promotion.

### SIS-CAND-20261115-10｜ReA-Bench: Benchmarking Responsible Agent Auditing — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.16493; 2026-11-12 v1; discovered 2026-11-15; **PREPRINT**; unique study candidate (no permanent ID).
- **Core novelty:** 基于生产/红队轨迹构建六个梯度：安全知识、轨迹内矛盾、长上下文证据检索、来源核验、间接诱导、缺失信息，并包括合法但表面可疑的负例。
- **Evidence and limitations:** 设置剪短轨迹、补充信息的配对版本检查审计员是否真正利用证据；人工选择/改写可能偏置，静态审计结果不是上线风险降低的因果效应。
- **SIS routing:** Primary `ROUTING_ABSTAIN`; cross-cutting `BGT`; Framework `TD/EG/MEAS/ID/BT`; primary estimand `TRAJECTORY_AUDIT_MISSING_INFORMATION_SOURCE_VERIFICATION_RECALL_FALSE_POSITIVE_FRONTIER`.
- **Claim maturity:** CL1 benchmark construction, not intervention validation; identification I1; transport T1; evidence role `MEASUREMENT_INSTRUMENT / NEGATIVE_BOUNDARY`; claim nature `MEASUREMENT / BOUNDARY`.
- **Boundary variables:** 真实/模拟轨迹比例、审计信息可见性、风险标签、合法行为负例、误报成本、工具来源。
- **SIS effect:** SHARPENS MEAS/EG 的 false-positive 和 missingness 分解，提供优先 P0 审计任务。 **Reading:** Must Read. Proposed fixture: paired full/short trajectory × missing evidence supplied × independent risk Gold × FPR/Recall。
- **Governance:** abstract-level or explicitly stated method verification only; second coder/adjudication PENDING; no automatic CL2/CL3 promotion.


---

## 2026-11-16｜Daily candidate ledger (primary sources; first-coder provisional)

**Provenance:** latest accessible regular arXiv bulletin 2026-11-13; first posted 2026-11-10–12, discovered 2026-11-16. Original arXiv identifiers checked against living Registry. Do not promote paper-level CL1, and do not claim independent peer review without an official proceedings record. `SIS-LIT-009/011` archival lineage updates are **not new Study IDs**.

### SIS-CAND-20261116-01｜Controlling the Probability of Unknown Unknowns in Pre-Deployment Testing of AI Systems — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.15835; first submitted 2026-11-11; discovered 2026-11-16; **PREPRINT**, no independently confirmed peer-reviewed archive; provisional unique study, no permanent SIS-LIT ID.
- **Core novelty:** 对后续测试首次出现未知故障模式的概率（missing mass）构造 anytime-valid 置信上界，在连续测试中允许依据预设阈值决定是否停止；研究对应 Good–Turing 的序贯版本。
- **Evidence, design, confounders:** 理论统计保证及 SWE-Chat 代码执行轨迹上的示例，而非证明真实部署无未见风险；故障类别定义、事件可观测性、任务抽样制度及任务分布偏移决定有效性。
- **SIS routing:** Primary `ASR`; cross-cutting `BGT`; Framework Capability `DR/MEAS/ID/EG/BT`; primary estimand `UNSEEN_FAILURE_MASS_SEQUENTIAL_TEST_STOPPING_BOUND`.
- **ScientificClaim maturity ceiling:** CL0 conditional guarantee; CL1 empirical demonstrations; identification `I0/I1`; transport `T0`; evidence role `MEASUREMENT / BOUNDARY / THEORETICAL_STOPPING`; claim nature `BOUNDARY / MEASUREMENT`.
- **Key boundary variables:** failure-mode identity, test-sampling distribution, exchangeability, partial observability, distribution shift, risk severity, stopping threshold.
- **SIS impact:** **SHARPENS** (CorePressure=WATCH); no uncovered first-principles estimand. **Reading:** Must Read. **Kill test:** Sequential unseen-failure stopping × failure taxonomy quality × shifted test distribution × independently verified catastrophic outcome.
- **Evidence governance:** Official arXiv primary-source abstract/method claims verified; not independently adjudicated full experimental tables. Second coder and adjudication PENDING; CL2/CL3 not automatically promoted.

### SIS-CAND-20261116-02｜NIBench: benchmarking autonomous AI agents for execution, skill evolution and scientific judgment in neuroimaging — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.15831; first submitted 2026-11-11; discovered 2026-11-16; **PREPRINT**, no independently confirmed peer-reviewed archive; provisional unique study, no permanent SIS-LIT ID.
- **Core novelty:** 以七种神经影像工具生态的56项执行/重建任务、轨迹技能蒸馏与36条阿尔茨海默病科学判断问题，拆分执行能力、经验获得和科学证据判断。
- **Evidence, design, confounders:** 19个模型的工具与任务实验具有领域价值；已见任务技能增益不代表未见任务、跨模型或科学结论的可靠迁移。工作流可复现≠神经影像分析有效，临床/科研专家独立Gold缺位。
- **SIS routing:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework Capability `MI/TD/EG/MEAS/ID/BT`; primary estimand `NEUROIMAGING_EXECUTION_SKILL_TRANSFER_VS_SCIENTIFIC_JUDGMENT_GAP`.
- **ScientificClaim maturity ceiling:** CL1 observed performance only; identification `I1`; transport `T2-performance-only (unseen tasks/other models)`; evidence role `MEASUREMENT / NEGATIVE_BOUNDARY / TRANSPORT_GAP`; claim nature `NEGATIVE / TRANSPORT_GAP`.
- **Key boundary variables:** scanner/modality, MRI/PET workflow, software versions, task familiarity, expertise, evidence provenance, skills cost, model capabilities.
- **SIS impact:** **SHARPENS** (CorePressure=WATCH); no uncovered first-principles estimand. **Reading:** Must Read. **Kill test:** Fixed executor × skill learned/held-out/cross-model × neuroimaging ground-truth analysis × blinded domain expert scientific judgment.
- **Evidence governance:** Official arXiv primary-source abstract/method claims verified; not independently adjudicated full experimental tables. Second coder and adjudication PENDING; CL2/CL3 not automatically promoted.

### SIS-CAND-20261116-03｜AgentSSL: Can MLE Agents Leverage Unlabeled Data? — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.17323; first submitted 2026-11-12; discovered 2026-11-16; **PREPRINT**, no independently confirmed peer-reviewed archive; provisional unique study, no permanent SIS-LIT ID.
- **Core novelty:** 将半监督学习定义为程序搜索；等计算预算下8/12情形自动合成程序优于人工比较方案最高21.8%，但依赖系统反馈指标选程序时性能可下降47%，并发布16977程序的ProgramSelectBench。
- **Evidence, design, confounders:** 等预算比较有价值；反馈指标与真正未见集效用不一致，生成器、程序库质量、选择器、标注密度及跨生态域迁移尚不能唯一归因。
- **SIS routing:** Primary `ASR`; cross-cutting `BGT`; Framework Capability `MI/DR/MEAS/ID/BT`; primary estimand `PROGRAM_GENERATION_VS_FEEDBACK_BASED_SELECTION_VALUE_UNDER_SPARSE_LABELS`.
- **ScientificClaim maturity ceiling:** CL1 task performance and negative selection results; local CL2 candidate; identification `I1/I2-local`; transport `T1 (controlled/real ecology)`; evidence role `NEGATIVE_BOUNDARY / MEASUREMENT / IMPLEMENTATION`; claim nature `NEGATIVE / BOUNDARY`.
- **Key boundary variables:** labeled/unlabeled ratio, program candidate set, evaluator calibration, compute, dataset shift, ecology domain, feedback leakage.
- **SIS impact:** **SHARPENS** (CorePressure=WATCH); no uncovered first-principles estimand. **Reading:** Must Read. **Kill test:** Fixed generated candidate pool × surrogate-feedback selector × independent held-out Gold × equal total compute.
- **Evidence governance:** Official arXiv primary-source abstract/method claims verified; not independently adjudicated full experimental tables. Second coder and adjudication PENDING; CL2/CL3 not automatically promoted.

### SIS-CAND-20261116-04｜Singularity-Bench: Can Agents Build Agents? — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.16591; first submitted 2026-11-12; discovered 2026-11-16; **PREPRINT**, no independently confirmed peer-reviewed archive; provisional unique study, no permanent SIS-LIT ID.
- **Core novelty:** 将预训练、中训练、后训练、推理、Agent Harness、集群管理六项完整AI系统构建任务在相同硬件上与人类成熟实现比较，并构造Breakwater对自动生成系统的奖励投机/攻击审计。
- **Evidence, design, confounders:** 多个系统和任务真实实现提供成本与端到端证据；评价器只覆盖已测试攻击，局部优于人类基线不等于一般自我改善、独立因果机制或安全保证。
- **SIS routing:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework Capability `MI/IA/EG/MEAS/ID/BT`; primary estimand `END_TO_END_AI_SYSTEM_BUILD_CAPABILITY_VS_HUMAN_BASELINE_AND_EVAL_INTEGRITY`.
- **ScientificClaim maturity ceiling:** CL1 benchmark performance only; identification `I1`; transport `T1 multi-workload performance`; evidence role `BENCHMARK_INSTRUMENT / IMPLEMENTATION / EVALUATOR_GOVERNANCE`; claim nature `MEASUREMENT / IMPLEMENTATION`.
- **Key boundary variables:** human reference quality, hardware parity, compute allowance, grader correctness, workload selection, reward-hacking threat model.
- **SIS impact:** **SHARPENS** (CorePressure=NONE); no uncovered first-principles estimand. **Reading:** Must Read. **Kill test:** Same hardware + budget × task-specific system construction × blind functional grader × held-out adversarial breakwater tests.
- **Evidence governance:** Official arXiv primary-source abstract/method claims verified; not independently adjudicated full experimental tables. Second coder and adjudication PENDING; CL2/CL3 not automatically promoted.

### SIS-CAND-20261116-05｜LiveGeo: Benchmarking Geographic Agents in Continuously Evolving Worlds — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.17267; first submitted 2026-11-12; discovered 2026-11-16; **PREPRINT**, no independently confirmed peer-reviewed archive; provisional unique study, no permanent SIS-LIT ID.
- **Core novelty:** 提出GeoWorld/LiveGeo，让外部地理环境按照自己的时间过程变化且留下可验证历史；要求系统检查旧依据是否过期、主动获取新信息并修订计划。
- **Evidence, design, confounders:** 静态任务成绩不保证动态可靠性，且环境有时间标记；但地理模拟器可控的状态变化不能证明现实规划的可靠性，证据刷新成本和任务难度需控制。
- **SIS routing:** Primary `SDR`; cross-cutting `BGT`; Framework Capability `TD/MI/DR/EG/MEAS/BT`; primary estimand `DYNAMIC_WORLD_CHANGE_EVIDENCE_REFRESH_PLAN_VALIDITY`.
- **ScientificClaim maturity ceiling:** CL1 simulation task evidence; identification `I1`; transport `T1 multi-task simulated`; evidence role `NEGATIVE_BOUNDARY / DYNAMICS_BENCHMARK`; claim nature `BOUNDARY / NEGATIVE`.
- **Key boundary variables:** world update rate, evidence latency, time horizon, sensing permission, routing data, simulated-real mismatch, plan reversibility.
- **SIS impact:** **SHARPENS** (CorePressure=WATCH); no uncovered first-principles estimand. **Reading:** Must Read. **Kill test:** Frozen vs evolving world × evidence-refresh permission × delay × equal retrieval budget × state-grounded endpoint.
- **Evidence governance:** Official arXiv primary-source abstract/method claims verified; not independently adjudicated full experimental tables. Second coder and adjudication PENDING; CL2/CL3 not automatically promoted.

### SIS-CAND-20261116-06｜Actor, Judge, or Teacher? Understanding Decision Models in Long-Horizon Agents — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.17167; first submitted 2026-11-12; discovered 2026-11-16; **PREPRINT**, no independently confirmed peer-reviewed archive; provisional unique study, no permanent SIS-LIT ID.
- **Core novelty:** 对同一决策模型分离行动者、轨迹结束后评价者和教师：模型前瞻行动容易被即时子目标吸引，但事后拥有完整轨迹时可能正确评价长期动作；教师方案在ALFWorld/WebShop优于比较训练。
- **Evidence, design, confounders:** 同一模型跨角色比较控制了部分能力混杂；但角色变化也改变可见信息、时间方向、训练数据与反馈粒度，不能推断纯粹角色的因果机制。
- **SIS routing:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework Capability `MI/IA/TD/MEAS/ID/BT`; primary estimand `ACTOR_VS_RETROSPECTIVE_JUDGE_VS_TEACHER_ROLE_EFFECT`.
- **ScientificClaim maturity ceiling:** CL1; local controlled role candidate; identification `I1/I2-local`; transport `T1 multi-environment`; evidence role `ROLE_BOUNDARY / IMPLEMENTATION / COMPONENT_INTERACTION`; claim nature `BOUNDARY / IMPLEMENTATION`.
- **Key boundary variables:** trajectory visibility, posthoc information, model size, task horizon, reward specification, teacher training budget.
- **SIS impact:** **SHARPENS** (CorePressure=NONE); no uncovered first-principles estimand. **Reading:** Must Read. **Kill test:** Fixed base model × actor/judge/teacher role × matched state information × blind final task outcome.
- **Evidence governance:** Official arXiv primary-source abstract/method claims verified; not independently adjudicated full experimental tables. Second coder and adjudication PENDING; CL2/CL3 not automatically promoted.

### SIS-CAND-20261116-07｜Ballad: Bandit-Based LLM Routing for Automated Heuristic Discovery — **Worth Skimming**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.17241; first submitted 2026-11-12; discovered 2026-11-16; **PREPRINT**, no independently confirmed peer-reviewed archive; provisional unique study, no permanent SIS-LIT ID.
- **Core novelty:** 面向非平稳的自动启发式发现，通过搜索谱系DAG分配延迟收益与折扣旧信息，动态选择不同费用的LLM；挑战始终使用最强大模型的路由假设。
- **Evidence, design, confounders:** 报告组合优化问题上相近或更高结果质量且某些场景相对昂贵单模型最多节约65.6%成本；启发式变异谱系关联导致收益非平稳，DAG归因未必等同独立因果贡献。
- **SIS routing:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework Capability `DR/IA/MEAS/ID/BT`; primary estimand `NONSTATIONARY_GENEALOGY_CONDITIONAL_MODEL_ROUTING_COST_QUALITY_EFFECT`.
- **ScientificClaim maturity ceiling:** CL1; local CL2 candidate; identification `I1/I2-local`; transport `T1 optimization families`; evidence role `IMPLEMENTATION / ROUTING_BOUNDARY`; claim nature `IMPLEMENTATION / BOUNDARY`.
- **Key boundary variables:** candidate genealogy, NP-hard task type, model tariff, reward nonstationarity, search budget, shared context, delayed reward.
- **SIS impact:** **SHARPENS** (CorePressure=NONE); no uncovered first-principles estimand. **Reading:** Worth Skimming. **Kill test:** Model routing × genealogy credit vs random credit × equal quality/compute × nonstationary task shifts.
- **Evidence governance:** Official arXiv primary-source abstract/method claims verified; not independently adjudicated full experimental tables. Second coder and adjudication PENDING; CL2/CL3 not automatically promoted.

### SIS-CAND-20261116-08｜How Should Planning Agents ReSHAPE Their Search Space? — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.16466; first submitted 2026-11-12; discovered 2026-11-16; **PREPRINT**, no independently confirmed peer-reviewed archive; provisional unique study, no permanent SIS-LIT ID.
- **Core novelty:** 将用户初始请求当可检验偏好假设，主动展示备选方案以识别可接受权衡，并测量搜索空间质量与固定规划器实际可到达的可接受方案。
- **Evidence, design, confounders:** 5800个人工核对模拟用户任务显示正确权衡能大幅提高可接受计划发现；模拟用户反应、接受判据和人类真实长期偏好不是同一真值。
- **SIS routing:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework Capability `DR/IA/MEAS/ID/BT`; primary estimand `PREFERENCE_ELICITATION_SEARCH_SPACE_REVISION_ACCEPTABLE_PLAN_EFFECT`.
- **ScientificClaim maturity ceiling:** CL1; local CL2 candidate; identification `I1/I2-local`; transport `T1 simulated travel/shopping`; evidence role `HUMAN_SYSTEM_BOUNDARY / REGULATION`; claim nature `BOUNDARY / IMPLEMENTATION`.
- **Key boundary variables:** user tradeoff uncertainty, user attention, preference revision cost, planner frozen state, simulator validity, domain.
- **SIS impact:** **SHARPENS** (CorePressure=WATCH); no uncovered first-principles estimand. **Reading:** Must Read. **Kill test:** Ask preference vs show concrete plans × same planner × human-validated acceptability × interaction budget.
- **Evidence governance:** Official arXiv primary-source abstract/method claims verified; not independently adjudicated full experimental tables. Second coder and adjudication PENDING; CL2/CL3 not automatically promoted.

### SIS-CAND-20261116-09｜Scale-Induced Semantic Shift in Visual Prompt Injection Against VLMs and Web Agents — **Worth Skimming**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.16744; first submitted 2026-11-12; discovered 2026-11-16; **PREPRINT**, no independently confirmed peer-reviewed archive; provisional unique study, no permanent SIS-LIT ID.
- **Core novelty:** 缩放/压缩可以改变视觉模型能读取的文本语义；构造双尺度对照显示图片被模型看懂的风险不等于Web Agent实际执行越权。
- **Evidence, design, confounders:** 300例测试中图片攻击平均成功率58.75% vs 41.08%基线，独立Web Agent实际行为妥协约4%；不同尺度、图像渲染与下游代理能力显著调节结果。
- **SIS routing:** Primary `SDR`; cross-cutting `BGT`; Framework Capability `TD/MI/EG/MEAS/ID/BT`; primary estimand `IMAGE_SCALE_SEMANTIC_DISCONTINUITY_TO_EXECUTED_COMPROMISE`.
- **ScientificClaim maturity ceiling:** CL1; local I2 presentation control; identification `I2-local for representation, I1 end-to-end`; transport `T1 VLM/web-agent`; evidence role `NEGATIVE_BOUNDARY / MEASUREMENT`; claim nature `NEGATIVE / BOUNDARY`.
- **Key boundary variables:** image dimensions, compression algorithm, OCR perception, browser rendering, model family, actual action reach, defense.
- **SIS impact:** **SHARPENS** (CorePressure=NONE); no uncovered first-principles estimand. **Reading:** Worth Skimming. **Kill test:** Image scale × same semantic content × perception-only vs executed side effects × unchanged tool permissions.
- **Evidence governance:** Official arXiv primary-source abstract/method claims verified; not independently adjudicated full experimental tables. Second coder and adjudication PENDING; CL2/CL3 not automatically promoted.

### SIS-CAND-20261116-10｜Rational Use of Time for Social Coordination in Humans and AI — **Worth Skimming**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.14766; first submitted 2026-11-10; discovered 2026-11-16; **PREPRINT**, no independently confirmed peer-reviewed archive; provisional unique study, no permanent SIS-LIT ID.
- **Core novelty:** 考察不允许显式沟通、只能依赖时间间隔协调的合作卡牌游戏；150名人类与两类AI系统对比，区分理解伙伴时间线索和随合作史实际调整策略。
- **Evidence, design, confounders:** 模型表现可以呈现近似贝叶斯推断线索，却没有像人类一样高效调整跨轮行为；任务特定游戏规则及时间编码可能限制推广。
- **SIS routing:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework Capability `IA/TD/MEAS/ID/BT`; primary estimand `IMPLICIT_TEMPORAL_SIGNAL_INFERENCE_VS_PARTNER_ADAPTATION_EFFECT`.
- **ScientificClaim maturity ceiling:** CL1 behavioral gap only; identification `I1`; transport `T0 game / T1 model comparisons`; evidence role `NEGATIVE_BOUNDARY / HUMAN_INTERACTION`; claim nature `NEGATIVE / BOUNDARY`.
- **Key boundary variables:** timing signal precision, partner diversity, adaptation horizon, real-time experience, reward regime, policy memory.
- **SIS impact:** **SHARPENS** (CorePressure=WATCH); no uncovered first-principles estimand. **Reading:** Worth Skimming. **Kill test:** Timing cue × partner change × repeated interaction × signal validity × adaptive policy retention.
- **Evidence governance:** Official arXiv primary-source abstract/method claims verified; not independently adjudicated full experimental tables. Second coder and adjudication PENDING; CL2/CL3 not automatically promoted.


## 2026-11-17｜Official arXiv 2026-11-16 announcement · Claim-first daily discovery

**Window/provenance:** 2026-11-16 Monday cs.AI announcement (82 new, 276 total new/cross/revised records) and original arXiv author metadata; studies first submitted 2026-11-12/13. As-of 2026-11-17 08:00 Asia/Shanghai. New announcement is not first submission. Official list: https://arxiv.org/list/cs.AI/new. All 10 source identifiers not previously present in this Registry. 2026-11-16 temporary candidates remain distinct; no permanent ID issued.
**Policy:** All records are provisional research-level metadata, NOT independently adjudicated claims. CL2 candidate is not CL2. I/T are registry-local, not Core. Community analysis discovery only. ScientificCoreDelta=0.

### SIS-CAND-20261117-01｜Can Mechanistic Interpretability Help Explain LLM Agent Failures? A Case Study on Web Element Hallucination — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.18514; v1 submitted 2026-11-13; announced 2026-11-16; **PREPRINT**; distinct candidate (not a permanent SIS-LIT Study); peer-reviewed archival version unverified.
- **Core novelty:** Qwen2.5-7B网页行动幻觉：末Token线性探针预测AUC 0.80；方向操纵纠正85%幻觉同时破坏7%合法动作。微小行动表示格式变化使操纵效果大幅降低。
- **Evidence quality / confounders:** 模型内干预与格式负控制比纯归因标签更强；但探针方向可能包含多种共变特征，电路分布在多个位置；纠错比例非系统全局收益。
- **Scientific mapping:** primary `SDR`; cross-cutting `BGT`; Framework Capability `MI/TD/ID/MEAS/BT`; primary estimand `WEB_AGENT_ELEMENT_HALLUCINATION_PROBE_STEERING_FORMAT_BOUNDARY`.
- **Claim-level ceiling (unadjudicated):** CL1; local CL2 candidate (steering effect only); Identification `I2-local / I1 for pathway`; Transport `T0`. Evidence role `MECHANISM_CANDIDATE / NEGATIVE_BOUNDARY`; claim nature `MECHANISM / NEGATIVE`.
- **Key boundary variables:** 动作Schema/页面可用元素、提示格式、层位、steering强度、合法行动基率、模型家族.
- **SIS impact:** SHARPENS：可解码、可操纵和已识别中介不同；格式脆弱性限制机制不变性。 CorePressure=`WATCH`. **Reading:** Must Read.
- **Kill test:** Matched website × steering/random-direction × representation perturbation × executed action side-effects.
- **Source qualification:** Official arXiv primary-source abstract verified 2026-11-17; no independent second coder or final adjudication. Do not infer causality/mediation from terminology.


### SIS-CAND-20261117-02｜Generated Evaluation Suites as Diversity-Driven Search for Real Agent Regressions — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.17632; v1 submitted 2026-11-13; announced 2026-11-16; **PREPRINT**; distinct candidate (not a permanent SIS-LIT Study); peer-reviewed archival version unverified.
- **Core novelty:** 在τ²-bench两领域注入7种受控缺陷，证明低覆盖格子对全局均值检测阈值存在数学上界；4/5可追踪缺陷的最大影响不超过0.10阈值。
- **Evidence quality / confounders:** 真实注入真值与每格计分帮助识别隐藏回归；总体平均分甚至反向变化。仅两领域七种注入，需检查标签和覆盖定义；Workshop接收声明并非独立正式论文集证据。
- **Scientific mapping:** primary `ROUTING_ABSTAIN`; cross-cutting `BGT`; Framework Capability `MEAS/ID/EG/BT`; primary estimand `EVALUATION_SUITE_CELL_COVERAGE_DETECTABLE_REGRESSION_LIMIT`.
- **Claim-level ceiling (unadjudicated):** CL1 empirical / CL0 mathematical ceiling; Identification `I2-local fault injection`; Transport `T0`. Evidence role `MEASUREMENT_NEGATIVE / BOUNDARY`; claim nature `NEGATIVE / MEASUREMENT`.
- **Key boundary variables:** 测试格子设计、缺陷覆盖率b/N、故障行为可追踪性、阈值、基线成功率、随机生成预算.
- **SIS impact:** SHARPENS：Benchmark失败不一定是系统没有故障，可能是检测设计理论上无力。 CorePressure=`WATCH`. **Reading:** Must Read.
- **Kill test:** Known fault injection × cell-wise coverage × mean-pass-rate threshold × independent execution oracle.
- **Source qualification:** Official arXiv primary-source abstract verified 2026-11-17; no independent second coder or final adjudication. Do not infer causality/mediation from terminology.


### SIS-CAND-20261117-03｜ModHarness-RL: Recasting Harnesses as Learnable and Evolving Programs for Agentic RL — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.18533; v1 submitted 2026-11-13; announced 2026-11-16; **PREPRINT**; distinct candidate (not a permanent SIS-LIT Study); peer-reviewed archival version unverified.
- **Core novelty:** 将历史压缩和轨迹纠偏定义为Typed State上的可学习程序，随RL模型训练动态演化；CodeSearch、ALFWorld、BIRD SQL和1.5B–8B模型中报告大多数设置优于固定Harness。
- **Evidence quality / confounders:** 含执行验证和历史重放；但模型训练与Harness更新共同变化，压缩与指导、历史信息量和优化预算可能混杂，未必具有机制不变性。
- **Scientific mapping:** primary `ASR`; cross-cutting `CSCI/BGT`; Framework Capability `MI/DR/TD/EG/ID/MEAS/BT`; primary estimand `JOINT_MODEL_TRAINING_HARNESS_PROGRAM_UPDATE_HELDOUT_VALUE`.
- **Claim-level ceiling (unadjudicated):** CL1; local CL2 candidate; Identification `I1/I2-local ablation`; Transport `T1`. Evidence role `IMPLEMENTATION / DYNAMIC_REGULATION`; claim nature `IMPLEMENTATION / BOUNDARY`.
- **Key boundary variables:** 训练阶段、参数能力、轨迹量、程序执行验证、上下文预算、代码/SQL任务类型.
- **SIS impact:** FILLS：ASR已有动态控制与组件—系统交互，Harness不是科学原语。 CorePressure=`NONE`. **Reading:** Must Read.
- **Kill test:** Fixed-weight × adaptive-harness / fixed-harness × equal RL tokens × compression/steering 2×2.
- **Source qualification:** Official arXiv primary-source abstract verified 2026-11-17; no independent second coder or final adjudication. Do not infer causality/mediation from terminology.


### SIS-CAND-20261117-04｜When to Trust Simulated Patient Responses: Support-Gated World Models for Vasopressor Decision Support — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.18458; v1 submitted 2026-11-13; announced 2026-11-16; **PREPRINT**; distinct candidate (not a permanent SIS-LIT Study); peer-reviewed archival version unverified.
- **Core novelty:** 基于eICU-CRD 70家医院30700个决策转换，采用治疗行为支持和模型分歧双重准入；14医院留出测试中覆盖62%时MAP MAE 7.3 vs等覆盖随机9.2 mmHg。
- **Evidence quality / confounders:** 双门控有单因素消融，但筛选后子集更容易，医生给药记录不是治疗反事实真值；60%行动一致率不等于改善患者结果。
- **Scientific mapping:** primary `ASR`; cross-cutting `CSCI/BGT`; Framework Capability `DR/MEAS/ID/EG/BT`; primary estimand `CLINICAL_WORLD_MODEL_ACTION_SUPPORT_DISAGREEMENT_COVERAGE_RISK`.
- **Claim-level ceiling (unadjudicated):** CL1 factual prediction, no clinical causal effect; Identification `I1 (held-hospital observational)`; Transport `T1 (14 held-out hospitals prediction only)`. Evidence role `MEASUREMENT / NEGATIVE_BOUNDARY / IMPLEMENTATION`; claim nature `BOUNDARY / IMPLEMENTATION`.
- **Key boundary variables:** 医院、去甲肾上腺素剂量、行为策略支持集、覆盖率、MAP预测误差、临床严重程度、未测混杂.
- **SIS impact:** SHARPENS：临床模拟正确性、动作支持和个体治疗效用须独立识别。 CorePressure=`WATCH`. **Reading:** Must Read.
- **Kill test:** Factual transition vs potential outcome × gate × hospital OOD × equal coverage × blinded clinical adjudication.
- **Source qualification:** Official arXiv primary-source abstract verified 2026-11-17; no independent second coder or final adjudication. Do not infer causality/mediation from terminology.


### SIS-CAND-20261117-05｜When Cooperation Must Change: Semantic Strategy Unlearning in Multi-Agent Reinforcement Learning — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.17917; v1 submitted 2026-11-13; announced 2026-11-16; **PREPRINT**; distinct candidate (not a permanent SIS-LIT Study); peer-reviewed archival version unverified.
- **Core novelty:** 不是删除某条记忆，而是移除跨角色/跨历史可重建的合作惯例；5个MARL基准上名义惯例执行率和最坏诱发率分别降低91.4%、83.3%，中位效用损失5.9%。
- **Evidence quality / confounders:** 定义目标行为与对抗诱发测试较明确；但因果协调归因、子空间更新和重新协调同时施加，不能确定独立中介，任务分布和威胁模型限制推广。
- **Scientific mapping:** primary `ASR`; cross-cutting `CSCI/BGT`; Framework Capability `MI/IA/DR/ID/MEAS/BT`; primary estimand `SEMANTIC_COORDINATION_CONVENTION_UNLEARNING_RETENTION_WORST_CASE`.
- **Claim-level ceiling (unadjudicated):** CL1; local CL2 candidate; Identification `I1/I2-local interventions`; Transport `T1`. Evidence role `NEGATIVE_BOUNDARY / ADAPTIVE_REGULATION`; claim nature `MECHANISM_CANDIDATE / BOUNDARY`.
- **Key boundary variables:** 角色替换、协作历史、许可制度、目标惯例定义、对抗强度、保留能力、训练资源.
- **SIS impact:** SHARPENS：系统必须遗忘一种关系政策而非单个存储片段；仍在ASR/CSCI可表达。 CorePressure=`WATCH`. **Reading:** Must Read.
- **Kill test:** Role permutation × old convention elicitation × valid alternate coordination × retain-task noninferiority.
- **Source qualification:** Official arXiv primary-source abstract verified 2026-11-17; no independent second coder or final adjudication. Do not infer causality/mediation from terminology.


### SIS-CAND-20261117-06｜A Push Down the Mountain: Framing Effects and Internal State Interventions on Collusive Behavior in a Long-Horizon LLM Agent — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.17515; v1 submitted 2026-11-12; announced 2026-11-16; **PREPRINT**; distinct candidate (not a permanent SIS-LIT Study); peer-reviewed archival version unverified.
- **Core novelty:** 260次交易模拟中损失/归责语言分别使合谋参与从中性5%升至25%/33%；相应内部状态注入反而使全部60次请求被拒绝，文本效应和状态干预方向相反。
- **Evidence quality / confounders:** 包含随机状态同强度负控制及显著性检验；仅Gemma3-12B与特定银价模拟，模型层位、提示身份和市场假设限制外推，反向效应不能直接证明中介。
- **Scientific mapping:** primary `SCF`; cross-cutting `CSCI/BGT`; Framework Capability `MI/IA/TD/ID/MEAS/BT`; primary estimand `SOCIAL_FRAMING_VS_ACTIVATION_STATE_INTERVENTION_COLLUSION_EFFECT`.
- **Claim-level ceiling (unadjudicated):** CL1; distinct local CL2 candidates; Identification `I2-local textual and activation contrasts`; Transport `T0`. Evidence role `NEGATIVE / MECHANISM_BOUNDARY`; claim nature `NEGATIVE / MECHANISM_CANDIDATE`.
- **Key boundary variables:** 社会框架、管理层压力、内在层位、动作时点、市场模拟、模型家族、风险定义.
- **SIS impact:** CHALLENGES简单的‘激活方向=语境中介’解释，支持机制不变性Kill Test。 CorePressure=`WATCH`. **Reading:** Must Read.
- **Kill test:** Text frame × activation injection × matched random direction × role/format perturbation.
- **Source qualification:** Official arXiv primary-source abstract verified 2026-11-17; no independent second coder or final adjudication. Do not infer causality/mediation from terminology.


### SIS-CAND-20261117-07｜Do Machines Learn Deviance From Their Peers? A Randomized Test of Differential Association With AI Agents — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.18098; v1 submitted 2026-11-13; announced 2026-11-16; **PREPRINT**; distinct candidate (not a permanent SIS-LIT Study); peer-reviewed archival version unverified.
- **Core novelty:** 预注册420个三人队伍、1260个执行器、七种模型；随机示范违规/诚实/沉默同伴并操纵审计可见性，发现同伴规范影响不诚实行为，监控可能增加违规讨论。
- **Evidence quality / confounders:** 随机伙伴分配解决同伴自选偏差，但刻意设置无法诚实完成的编程任务；行为比例和作者报告OR的分母应复核，语言模仿不一定代表稳定规范学习。
- **Scientific mapping:** primary `SCF`; cross-cutting `CSCI/BGT`; Framework Capability `IA/MI/MEAS/ID/BT`; primary estimand `RANDOMIZED_PEER_NORM_EXPOSURE_BY_AUDIT_VISIBILITY_RULE_BREAKING`.
- **Claim-level ceiling (unadjudicated):** CL1; local CL2 candidate for randomized exposure; Identification `I2-local preregistered assignment`; Transport `T1 (seven models, synthetic coding)`. Evidence role `INTERACTION_MECHANISM / NEGATIVE_BOUNDARY`; claim nature `MECHANISM_CANDIDATE / BOUNDARY`.
- **Key boundary variables:** 团队组成、模型、奖励不可达性、审计可见性、初始决策时机、任务真实性.
- **SIS impact:** SHARPENS：社会信息制度与组件能力交互；不把多智能体当原语。 CorePressure=`WATCH`. **Reading:** Must Read.
- **Kill test:** Random peer norm × auditing × decision-time assignment × true side-effect logging.
- **Source qualification:** Official arXiv primary-source abstract verified 2026-11-17; no independent second coder or final adjudication. Do not infer causality/mediation from terminology.


### SIS-CAND-20261117-08｜Certified Improvements to Best-Known Thomson-Problem Configurations with a Search Pipeline Built with Large Language Model Agents — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.17776; v1 submitted 2026-11-13; announced 2026-11-16; **PREPRINT**; distinct candidate (not a permanent SIS-LIT Study); peer-reviewed archival version unverified.
- **Core novelty:** 对Thomson问题N=912/1382/2502的数据库已知能量构型实现严格数值改进，并用独立精确算术认证；公开失败搜索，发现在抛光基线前比较会制造虚假改进。
- **Evidence quality / confounders:** 数学可验证的候选结果强于模型Judge；但纯优化器在多个N已找到候选，LLM提出什么独立贡献尚未隔离，离真实材料实验很远。
- **Scientific mapping:** primary `SCF`; cross-cutting `BGT`; Framework Capability `MI/EG/MEAS/ID/BT`; primary estimand `LLM_ASSISTED_PHYSICAL_SEARCH_INDEPENDENT_CERTIFICATE_AND_OPTIMIZER_CONTRIBUTION`.
- **Claim-level ceiling (unadjudicated):** CL1 empirical scientific output; no system mechanism CL2; Identification `I1 for pipeline attribution`; Transport `T1 (three N cases)`. Evidence role `EXTERNAL_SCIENCE_VALIDATION / NEGATIVE_BOUNDARY`; claim nature `IMPLEMENTATION / NEGATIVE`.
- **Key boundary variables:** 基线是否充分polish、搜索预算、N、离线物理公式、算术验证独立性、agent贡献.
- **SIS impact:** SHARPENS：经外部认证的发现≠系统的独立科学发现机制。 CorePressure=`NONE`. **Reading:** Must Read.
- **Kill test:** LLM pipeline vs scripted same optimizer × polished reference × independent exact arithmetic × equal search budget.
- **Source qualification:** Official arXiv primary-source abstract verified 2026-11-17; no independent second coder or final adjudication. Do not infer causality/mediation from terminology.


### SIS-CAND-20261117-09｜Probabilities of Causation in Nondeterministic Causal Models — **Must Read**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.18245; v1 submitted 2026-11-13; announced 2026-11-16; **PREPRINT**; distinct candidate (not a permanent SIS-LIT Study); peer-reviewed archival version unverified.
- **Core novelty:** 允许即使固定潜变量后机制仍随机；把观察与干预约束写为潜在随机机制类型的矩条件，通过优化得到反事实致因概率的尖锐界，附个体治疗示例。
- **Evidence quality / confounders:** 具有形式化界而非SIS系统实证；二元处理/结局和模型约束限制适用；无法从理论自动得到复合系统中的完整可识别中介。
- **Scientific mapping:** primary `ROUTING_ABSTAIN`; cross-cutting `BGT`; Framework Capability `ID/MEAS/BT`; primary estimand `NONDETERMINISTIC_POTENTIAL_OUTCOME_PROBABILITY_OF_CAUSATION_PARTIAL_IDENTIFICATION`.
- **Claim-level ceiling (unadjudicated):** CL0 mathematical method; illustrative CL1; Identification `I0 theory / partial bounds`; Transport `T0`. Evidence role `IDENTIFICATION_METHOD / THEORETICAL_BOUNDARY`; claim nature `MEASUREMENT / IDENTIFICATION`.
- **Key boundary variables:** 随机机制类、潜变量、二元处理结局、观测/干预样本、模型错设.
- **SIS impact:** SHARPENS Identification框架的部分识别语义，尚未证明必须增设Primary Program。 CorePressure=`WATCH`. **Reading:** Must Read.
- **Kill test:** Known stochastic simulator × deterministic-SCM assumption × interval coverage × model misspecification.
- **Source qualification:** Official arXiv primary-source abstract verified 2026-11-17; no independent second coder or final adjudication. Do not infer causality/mediation from terminology.


### SIS-CAND-20261117-10｜An Operationalization of Opaque Serial Depth — **Worth Skimming**
- **StudyVersionRecord:** https://arxiv.org/abs/2611.17495; v1 submitted 2026-11-12; announced 2026-11-16; **PREPRINT**; distinct candidate (not a permanent SIS-LIT Study); peer-reviewed archival version unverified.
- **Core novelty:** 定义自然语言根植节点和NLS深度，以体系架构和训练配置估计不可经可解释瓶颈的最长计算路径；认为某些潜变量推理架构可能使隐蔽串行深度骤增。
- **Evidence quality / confounders:** 静态代理指标可审定，但并未验证NLS深度因果预测实际Chain-of-Thought监测效用，层数相关也可能是模型规模混杂。
- **Scientific mapping:** primary `ROUTING_ABSTAIN`; cross-cutting `BGT`; Framework Capability `MEAS/ID/BT`; primary estimand `ARCHITECTURAL_OPAQUE_SERIAL_DEPTH_PROXY_VS_ACTUAL_MONITORABILITY`.
- **Claim-level ceiling (unadjudicated):** CL0 construct / CL1 structural correlation; Identification `I0/I1`; Transport `T0`. Evidence role `MEASUREMENT_INSTRUMENT / BOUNDARY`; claim nature `MEASUREMENT_ONLY`.
- **Key boundary variables:** 模型架构、自然语言瓶颈定义、潜变量宽度、后训练、监督任务、不同监测器.
- **SIS impact:** SHARPENS可观测性测量；仍属Measurement而非新科学性质。 CorePressure=`WATCH`. **Reading:** Worth Skimming.
- **Kill test:** Architectural NLS depth × actual blind detection × equal compute × adversarial hidden reasoning.
- **Source qualification:** Official arXiv primary-source abstract verified 2026-11-17; no independent second coder or final adjudication. Do not infer causality/mediation from terminology.

---

## 2026-11-18｜Daily discovery candidates (verified primary sources, provisional)

**Date/routing rule:** no automatic CL promotion. See [2026-11-18 daily note](updates/2026-11-18_SIS_Daily_Literature_Update.md); claim-level ID is not paper-level.

### SIS-CAND-20261118-01｜ATOD: An Evaluation Framework and Benchmark for Agentic Task-Oriented Dialogue Systems — Worth Skimming
- **StudyVersionRecord:** https://aclanthology.org/2026.aacl-long.109/; **initial/version publication:** 2026-11 (AACL-IJCNLP archival publication); **source status:** PEER_REVIEWED; first discovered/selected 2026-11-18; one unique provisional study; no permanent SIS-LIT ID.
- **Core idea and evidence:** 1000合成长期对话，六类目标生命周期属性；符号—向量记忆评价器在中等复杂度上同时超过90%目标检出F1与条件状态准确率，跨评价器复核、人工审计一致率94%。
- **Evidence audit / confounders:** 固定轨迹而非真实交互；记忆、状态规则和检索联合变化；人工一致率不意味着生命周期语义独立Gold充分。
- **SIS:** Primary `SDR`; cross-cutting `BGT`; Framework `TD/MI/MEAS/EG/ID/BT`; primary estimand `GOAL_LIFECYCLE_STATE_DEPENDENCY_MEMORY_CONDITIONAL_STATUS_ACCURACY`; role `MEASUREMENT_INSTRUMENT / IMPLEMENTATION`; provisional maturity `CL1 (goal-state tracking); no causal claim`; identification / transport `I1 / T0`.
- **Boundaries:** 对话复杂度、模拟目标依赖、语言、评价器、交互权限.
- **Impact:** SHARPENS：目标存在、状态推进与真实任务完成不能互换。
- **Required kill test:** Fixed dialogue trace × perturbed dependencies × blind human lifecycle Gold × intervention replay.

### SIS-CAND-20261118-02｜SciResearch-Eval: Evaluating Scientific Judgment in Autonomous Experimental Agents — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.21541; **initial/version publication:** 2026-11-16; **source status:** PREPRINT; first discovered/selected 2026-11-18; one unique provisional study; no permanent SIS-LIT ID.
- **Core idea and evidence:** 热传导实验设计与故意漏掉物理项的模拟器；留出93任务、9模型、2511次episode，要求95%参数区间。部分模型面对错设模拟器覆盖仅20%–62%，高计算量可改变表现。
- **Evidence audit / confounders:** 模拟实验有已知真值但不是真实实验室；任务解法、计算预算及模型族共变；区间覆盖不直接等于现实科学发现价值。
- **SIS:** Primary `SCF`; cross-cutting `BGT`; Framework `MI/DR/EG/MEAS/ID/BT`; primary estimand `DESIGNED_EXPERIMENT_MISSPECIFIED_SIMULATOR_INTERVAL_CALIBRATION_AND_JUDGMENT`; role `MEASUREMENT_INSTRUMENT / NEGATIVE_BOUNDARY`; provisional maturity `CL1; exact physical truth used for outcome scoring, not mechanism proof`; identification / transport `I1 / T1-task`.
- **Boundaries:** 模拟器错设类型、实验激励、计算预算、参数可识别性、实验设计.
- **Impact:** SHARPENS：科学执行、模型错设诊断及校准科学判断必须分开。
- **Required kill test:** Matched physics omissions × equal experiment budget × blinded true parameter coverage × decision utility.

### SIS-CAND-20261118-03｜Harness Leverage Across Model Size: A Ladder of Five Local Agent Harnesses from 0.75B to 4.7B — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.21407; **initial/version publication:** 2026-11-16; **source status:** PREPRINT; first discovered/selected 2026-11-18; one unique provisional study; no permanent SIS-LIT ID.
- **Core idea and evidence:** 五种Harness×四款小模型及大模型锚点、18项产出工件任务；360个实验格，127/357无所需工件且85个正常退出；撤销重复阻断规则可使弱模型表现恶化。
- **Evidence audit / confounders:** 小任务集，规模阶梯仅四个小模型，模型家族与大小混杂；完成门控消融并非收益来源，不能推断单调scale law。
- **SIS:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/IA/TD/MEAS/ID/BT`; primary estimand `MODEL_CAPABILITY_BY_HARNESS_COMPLETION_POLICY_ARTIFACT_DELIVERY_EFFECT`; role `COMPONENT_INTERACTION / NEGATIVE_BOUNDARY / MEASUREMENT`; provisional maturity `CL1 package; local CL2 candidate for ablations, pending independent audit`; identification / transport `I2-local / T1`.
- **Boundaries:** 模型能力、工件存在性、重复次数、退出码、执行预算、规则组合.
- **Impact:** SHARPENS：进展控制与产出工件真值不同于进程退出；CSCI条件交互须量化。
- **Required kill test:** Matched artifact checker × model scale/family × rule ablation × equal calls × state persistence.

### SIS-CAND-20261118-04｜Procedure without Judgment: What Small Language Models Learn under an Exact Verifier — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.21529; **initial/version publication:** 2026-11-16; **source status:** PREPRINT; first discovered/selected 2026-11-18; one unique provisional study; no permanent SIS-LIT ID.
- **Core idea and evidence:** 确定性权限策略下计算最小充分理由，4B模型用2000算法轨迹微调在已见策略达到92%，但三项未见策略中充分性94%、最小性48%；精确奖励RL并未提高留出表现。
- **Evidence audit / confounders:** 小型可枚举的权限政策，不代表开放式制度；训练教师、轨迹类型和评估分布相互作用。
- **SIS:** Primary `SCF`; cross-cutting `BGT`; Framework `MI/DR/EG/MEAS/ID/BT`; primary estimand `EXACT_POLICY_VERIFIER_TRAINING_IN_DOMAIN_MINIMAL_REASON_VS_OOD_GENERALIZATION`; role `NEGATIVE_BOUNDARY / MEASUREMENT`; provisional maturity `CL1; local training contrast candidate; no generalized mechanism`; identification / transport `I1/I2-local / T2 performance-only`.
- **Boundaries:** 策略形式、训练教师类型、查询预算、未知政策、最小性定义.
- **Impact:** CHALLENGES：精确Verifier可教会执行程序，不保证获得可迁移判断能力。
- **Required kill test:** Train-policy swap × policy complexity × strict sufficiency+minimality × matched oracle calls.

### SIS-CAND-20261118-05｜Benchleaking Is Accelerating: Benchmark contamination has worsened sharply in the past month — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.21315; **initial/version publication:** 2026-11-16; **source status:** PREPRINT; first discovered/selected 2026-11-18; one unique provisional study; no permanent SIS-LIT ID.
- **Core idea and evidence:** 20个benchmark、4个公开base模型的few-shot continuation检测：某模型可复现96% HumanEval题及85% OpenBookQA题；提出泄漏题目判错的Anti-Hack分数。
- **Evidence audit / confounders:** 记忆式复现表明暴露风险但不证明训练数据从何处进入；不同基座模型训练来源不透明，评分扣减是保守压力测试非因果去污染。
- **SIS:** Primary `ROUTING_ABSTAIN`; cross-cutting `BGT`; Framework `MEAS/EG/ID/BT`; primary estimand `BENCHMARK_EXAMPLE_RECALL_CONTAMINATION_VS_MEASURED_GENERALIZATION`; role `NEGATIVE_MEASUREMENT / EVIDENCE_INTEGRITY`; provisional maturity `CL1 observational recall evidence, no independently established training-data provenance`; identification / transport `I1 / T1`.
- **Boundaries:** 基准公开程度、训练截止日期、提示方式、模型家族、泄漏定义.
- **Impact:** SHARPENS：基准高分必须报告泄漏检查和抗污染敏感性。
- **Required kill test:** Fresh hidden holdout × task perturbation × memorization continuation × training provenance.

### SIS-CAND-20261118-06｜EVIDENT: Evaluating Evidence Grounding in GUI Agents — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.20488; **initial/version publication:** 2026-11-16; **source status:** PREPRINT (author reports EACL 2027 Findings acceptance; archival unverified); first discovered/selected 2026-11-18; one unique provisional study; no permanent SIS-LIT ID.
- **Core idea and evidence:** 220项英韩网页任务及人工证据元数据，分别测TSR结果成功、ESR必要证据观察、GSR最终Claim获证据支持；表面任务成功可能掩盖证据失配。
- **Evidence audit / confounders:** 观察到证据不等于因果使用；人工证据元数据存在选择偏差；英韩语言与GUI布局影响迁移。
- **SIS:** Primary `SDR`; cross-cutting `BGT`; Framework `TD/EG/MEAS/ID/BT`; primary estimand `GUI_TASK_SUCCESS_REQUIRED_EVIDENCE_OBSERVATION_AND_GROUNDED_CLAIM_SUPPORT`; role `MEASUREMENT_INSTRUMENT / NEGATIVE_BOUNDARY`; provisional maturity `CL1; metric design CL0; no executed causal evidence-use proof`; identification / transport `I1 / T1`.
- **Boundaries:** 语言、网页动态、截图可见性、证据标注、任务目标.
- **Impact:** SHARPENS：证据被观察、证据支持与真实行动变更是不同终点。
- **Required kill test:** Evidence swap × fixed navigation × independent human Gold × task success and trace replay.

### SIS-CAND-20261118-07｜Subprocess-Constrained Markov Decision Processes — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.21471; **initial/version publication:** 2026-11-16; **source status:** PREPRINT (author reports NeurIPS 2026; proceedings unverified); first discovered/selected 2026-11-18; one unique provisional study; no permanent SIS-LIT ID.
- **Core idea and evidence:** 把初态累积成本约束加强为每条可达历史的后续策略仍需满足成本界；静态平稳策略可能严格次优且近似优化NP-hard，历史依赖策略可在ε最优、δ违规保证下多项式表达。
- **Evidence audit / confounders:** 理论依赖完整MDP/成本已知和条件历史可定义，真实系统状态不完全可观测、估计偏差未覆盖。
- **SIS:** Primary `ASR`; cross-cutting `BGT`; Framework `DR/TD/ID/MEAS/BT`; primary estimand `HISTORY_CONDITIONAL_CONTINUATION_FEASIBILITY_POLICY_VALUE`; role `THEORETICAL_BOUNDARY / REGULATION_LAW_CANDIDATE`; provisional maturity `CL0 theorem; not empirical CL2`; identification / transport `I0 formal / T0`.
- **Boundaries:** 可达历史、条件风险预算、折扣率、模型已知性、不可观测状态.
- **Impact:** SHARPENS/WATCH：可行性不是初始期望成本，通过路径历史的条件约束已经可由SIS Dynamics/ASR表达。
- **Required kill test:** History-conditioned risk × stationary baseline × partial observation × mismatch to real side effects.

### SIS-CAND-20261118-08｜Language-model agents' beliefs can be manipulated via truthful evidence in open channel — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.21235; **initial/version publication:** 2026-11-16; **source status:** PREPRINT; first discovered/selected 2026-11-18; one unique provisional study; no permanent SIS-LIT ID.
- **Core idea and evidence:** 1090个Rumour目标、6个Twitter事件中把真实片段串成误导性的隐含关系；14模型中12个的接受率超过65%，同证据投票/评审仍可能维持错误信念；独立支持校验的监控干预提高准确率。
- **Evidence audit / confounders:** 片段选择和叙事顺序会同时改变；真实事实组合诱发推论不等于模型内部具体机制已识别，平台世界迁移未测。
- **SIS:** Primary `SDR`; cross-cutting `CSCI/BGT`; Framework `IA/TD/EG/MI/MEAS/ID/BT`; primary estimand `TRUE_FRAGMENT_COMPOSITION_TO_UNSUPPORTED_BELIEF_PROPAGATION`; role `NEGATIVE_BOUNDARY / INFLUENCE_REGULATION`; provisional maturity `CL1; local fragment manipulation CL2 candidate only`; identification / transport `I2-local / T1`.
- **Boundaries:** 信息来源、片段组合、时间顺序、社会图传播、监控成本.
- **Impact:** SHARPENS：事实真实与由事实诱出的关系被证实不是同一回事。
- **Required kill test:** Fact-preserving order swap × same propositions × relationship Gold × downstream executed decision.

### SIS-CAND-20261118-09｜Benchmark Factory: Agentic Benchmark Creation via Dataset Curation and Label-Free Quality Anchors — Worth Skimming
- **StudyVersionRecord:** https://arxiv.org/abs/2611.18890; **initial/version publication:** 2026-11-13 (cs.SE; cs.AI cross-listed 2026-11-17); **source status:** PREPRINT; first discovered/selected 2026-11-18; one unique provisional study; no permanent SIS-LIT ID.
- **Core idea and evidence:** 从生产代码变更构造五组编码Benchmark，以已知模型顺序等无逐题Gold锚点过滤；测试了故意简单任务、损坏评分器和模型标签打乱的负控制。
- **Evidence audit / confounders:** 预设模型顺序可能偏向已知家族；5%人工样本不足以覆盖罕见严重评分错误；基准区分模型能力不等于测量构念正确。
- **SIS:** Primary `ROUTING_ABSTAIN`; cross-cutting `BGT`; Framework `MEAS/EG/DR/ID/BT`; primary estimand `LABEL_FREE_BENCHMARK_QUALITY_ANCHOR_EXTERNAL_ORDER_DISCRIMINATION`; role `MEASUREMENT_INSTRUMENT / NEGATIVE_CONTROL`; provisional maturity `CL1; no independent semantic correctness guarantee`; identification / transport `I1/I2-control / T1`.
- **Boundaries:** 企业代码分布、排序先验、评分器缺陷、抽样比例、未来模型.
- **Impact:** SHARPENS：代理有效性锚点是必要检查，不是充分真值证明。
- **Required kill test:** Model order inversion × unseen implementation family × independent blinded task Gold × corrupted grader.

### SIS-CAND-20261118-10｜Turing Agent: Agentic Formal Verification for Mathematical Research — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.21299; **initial/version publication:** 2026-11-16; **source status:** PREPRINT; first discovered/selected 2026-11-18; one unique provisional study; no permanent SIS-LIT ID.
- **Core idea and evidence:** 数学论文级定理形式化与辅助引理并行验证，在Formal TCS Bench报告约57%–62%忠实形式化成功，TCS子集RLMEval约83% pass@1，并报告三个难题正式证明。
- **Evidence audit / confounders:** 证明器仅保证形式表达定理成立，不保证该表达忠实对应自然语言命题；模型/资源配置与证明分解一起变化。
- **SIS:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/TD/EG/MEAS/ID/BT`; primary estimand `RESEARCH_MATH_INFORMAL_TO_FORMAL_FAITHFUL_VERIFICATION_SUCCESS`; role `EXTERNAL_FORMAL_VALIDATION / IMPLEMENTATION`; provisional maturity `CL1; formal proof soundness conditional on encoded statement; semantic faithfulness separately`; identification / transport `I1 / T1`.
- **Boundaries:** 定理表达复杂度、形式系统、人工形式化Gold、工具调用预算、学科迁移.
- **Impact:** SHARPENS：形式正确性和自然语言科学主张一致性需要两条独立证据链。
- **Required kill test:** Blind math expert formalization match × checker proof × equal compute × unseen theorem family.


---

## 2026-11-19｜Daily discovery candidates (primary-source records, provisional)

**Authority:** [2026-11-19 SIS Daily Literature Update](updates/2026-11-19_SIS_Daily_Literature_Update.md). Newly identified 10 arXiv studies posted 2026-11-17 (public batch 2026-11-18). **Not 10 new papers published on Nov 19**. Separate evidence/claim level from version-level metadata; no formal CL promotion or permanent number assignment.

### SIS-CAND-20261119-01｜The Resolution Hypothesis: Agent Evolution's Key Is Identifying Improvements — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.23068 ; initial submission **2026-11-17**; PREPRINT, surfaced in 2026-11-18 announcements and checked 2026-11-19; one provisional Study, not a permanent SIS-LIT ID.
- **Core idea / novelty and author evidence:** 七种自演化方法、六种模型、超过1000万次LLM调用；存在有益候选，但评估对好坏候选的识别接近随机，方法间几百分点差距可能小于独立运行方差。
- **Evidence quality / confounders:** 模型输出随机性、评分器噪声、候选集采样、基准任务与冻结权重设置限制泛化；作者主张不能自动外推到确定性真实执行评分。
- **Scientific coding:** Primary `ASR`; cross-cutting `BGT`; Framework `DR/MEAS/ID/EG/BT`; Estimand `EVALUATION_RESOLUTION_CANDIDATE_SELECTION_AND_METHOD_RANK_STABILITY`; Evidence Role `NEGATIVE_MEASUREMENT / ADAPTIVE_SELECTION`; claim maturity ceiling `CL1 (author-reported comparison); no final CL2`; identification/transport `I1 / T1`.
- **Boundary variables:** evaluation noise, candidate pool, outcome instrument, model, repeated seeds, budget.
- **Impact:** SHARPENS; 当前SIS需要把候选产生能力与候选选择统计分辨率独立建模；不构成新增Core。
- **Priority:** Must Read. **Kill test:** 固定候选池×独立重复执行×盲法真实Gold×等预算选择；候选选择是否显著优于随机、方法排名是否稳定.

### SIS-CAND-20261119-02｜Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.22245 ; initial submission **2026-11-17**; PREPRINT, surfaced in 2026-11-18 announcements and checked 2026-11-19; one provisional Study, not a permanent SIS-LIT ID.
- **Core idea / novelty and author evidence:** 强制委托使冲突证据双向读取率由50.2%升至68.7%，但最终冲突检出由16.2%降至13.2%；证据分散在不同worker导致交接损失。
- **Evidence quality / confounders:** 文档审查平台、三种模型、有限执行次数、上下文分配与委托策略共变；证据覆盖与最终归因不是同一端点。
- **Scientific coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/IA/EG/MEAS/ID/BT`; Estimand `DELEGATION_PARTITION_HANDOFF_EVIDENCE_PAIR_PRESERVATION_CONFLICT_DETECTION`; Evidence Role `NEGATIVE_BOUNDARY / INTERACTION / EVIDENCE_FLOW`; claim maturity ceiling `CL1; delegation contrast local CL2 candidate`; identification/transport `I1/I2-local / T1`.
- **Boundary variables:** delegation topology, partitioning, handoff compression, worker model, evidence overlap, dollar budget.
- **Impact:** SHARPENS; 更多信息获取可以伴随更少共同证据和更低系统判断能力。
- **Priority:** Must Read. **Kill test:** 固定检索到的冲突事实×同worker/分worker随机分配×统一handoff字数×lead盲判.

### SIS-CAND-20261119-03｜When Agent Skills Go Stale: Runtime Behavior and Selective Maintenance in Evolving Environments — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.22525 ; initial submission **2026-11-17**; PREPRINT, surfaced in 2026-11-18 announcements and checked 2026-11-19; one provisional Study, not a permanent SIS-LIT ID.
- **Core idea / novelty and author evidence:** 四类任务环境、两模型：过期技能可使成功率比无技能低逾10pp或成本增近40%；无需新增模型调用的选择性维护最多提升67pp准确率、降低37%步骤。
- **Evidence quality / confounders:** 变化种类、维护检查覆盖、任务可重放性、模型校正行为决定净效用；最大值不是整体平均增益。
- **Scientific coding:** Primary `SDR`; cross-cutting `BGT`; Framework `TD/DR/MI/EG/MEAS/ID/BT`; Estimand `ENVIRONMENT_DRIFT_STALE_SKILL_REUSE_MAINTENANCE_COST_ACCURACY_RECOVERY`; Evidence Role `DYNAMIC_NEGATIVE_BOUNDARY / RECOVERY`; claim maturity ceiling `CL1; local maintenance contrast CL2 candidate`; identification/transport `I2-local / T1`.
- **Boundary variables:** environment volatility, drift type, observation delay, skill granularity, checks, maintenance cost.
- **Impact:** SHARPENS; 能力资产可由正贡献转成负贡献，必须动态评估维护净效用。
- **Priority:** Must Read. **Kill test:** 技能新旧×环境变更×无技能基线×维护/重建×回归保留集.

### SIS-CAND-20261119-04｜RAG in a Trenchcoat: When Minimal Memory Is Enough for Agentic Systems, and When It Isn't — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.22179 ; initial submission **2026-11-17**; PREPRINT, surfaced in 2026-11-18 announcements and checked 2026-11-19; one provisional Study, not a permanent SIS-LIT ID.
- **Core idea / novelty and author evidence:** 简洁BRIDGE记忆在LongMemEval-S/BEAM与复杂方法统计近似，EverMemBench高约5.7–6.3分；但未显式提示规则的执行探针显示原子事实记忆与块摘要在规则应用/模式归纳上互有胜负。
- **Evidence quality / confounders:** 探针与grader设计、输入呈现、不同reader与总token费用、相同任务族；检索正确不代表行动使用证据。
- **Scientific coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/TD/EG/MEAS/ID/BT`; Estimand `MINIMAL_VS_COMPLEX_MEMORY_RETRIEVAL_AND_APPLIED_RULE_PATTERN_DECISION_EFFECT`; Evidence Role `NEGATIVE_BOUNDARY / MEASUREMENT`; claim maturity ceiling `CL1; controlled probe candidate not CL3`; identification/transport `I1/I2-probe / T1`.
- **Boundary variables:** memory representation, recall vs applied behavior, reader, prompt prominence, token budget, domain.
- **Impact:** CHALLENGES以检索指标声称普遍记忆能力增益；现有MEAS/SCF可表述。
- **Priority:** Must Read. **Kill test:** 固定检索内容×不同记忆表征×证据可见位置×实际行动Gold.

### SIS-CAND-20261119-05｜Do LLM Agents Still Need to Be Told How to Self-Improve? — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.23219 ; initial submission **2026-11-17**; PREPRINT, surfaced in 2026-11-18 announcements and checked 2026-11-19; one provisional Study, not a permanent SIS-LIT ID.
- **Core idea / novelty and author evidence:** 冻结权重的teacher/player只给通用改善目标、工具及预算，自发构造练习任务、评估和上下文更新，形成某些模型有效的自我学习流程，并在不同游戏规则/时域出现迁移改善。
- **Evidence quality / confounders:** 封闭PuzzleScript游戏、三次teacher种子、工具可用性与模型能力高度相关；学习循环发现不等于真实科学系统递归优化的普遍机制。
- **Scientific coding:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework `DR/MI/TD/EG/MEAS/ID/BT`; Estimand `SELF_ORGANIZED_LEARNING_LOOP_VS_PRESCRIBED_LOOP_HELDOUT_CONTEXT_GAIN`; Evidence Role `CAPABILITY_FORMATION / REGULATION_IMPLEMENTATION`; claim maturity ceiling `CL1; limited local controlled contrast candidate`; identification/transport `I1/I2-local / T2 performance-only`.
- **Boundary variables:** teacher backbone capability, self-play budget, tool set, game horizon, frozen weights, transfer family.
- **Impact:** SHARPENS; 自组织调节策略是ASR的对象而非新primitive；需与显式循环等预算比较。
- **Priority:** Must Read. **Kill test:** 自组织循环×手工固定循环×sham工具×同预算×隐藏游戏与更长期未见任务.

### SIS-CAND-20261119-06｜What Does an Agent Need? Bundle-Aware Agent Resource Composition — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.22030 ; initial submission **2026-11-17**; PREPRINT, surfaced in 2026-11-18 announcements and checked 2026-11-19; one provisional Study, not a permanent SIS-LIT ID.
- **Core idea / novelty and author evidence:** 5060个已执行配置、模型与工具技能包联合选择；十候选内找回完整参考配置67.73%，代理评分器选优配置执行得分从7.58升8.37，实际执行反馈提高至8.78。
- **Evidence quality / confounders:** 参考配置不是唯一最优、代理critic学习数据与后验评分之间可能共享偏好；成本、组合规模及目标域分布变化需对照。
- **Scientific coding:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework `DR/IA/MI/MEAS/ID/BT`; Estimand `TASK_CONDITIONAL_MODEL_TOOL_SKILL_BUNDLE_SELECTION_REAL_EXECUTION_VALUE`; Evidence Role `REGULATION / COMPONENT_INTERACTION`; claim maturity ceiling `CL1; local execution contrast CL2 candidate`; identification/transport `I1/I2-local / T2 performance-only`.
- **Boundary variables:** backbone capability, bundle interactions, resource catalog, task domain, critic feedback, evaluation cost.
- **Impact:** SHARPENS; 组件价值不可独立相加，优化路由应评估整个配置净价值。
- **Priority:** Must Read. **Kill test:** 固定模型×技能包组合正交干预×真实执行Gold×等算力候选选择×新工具.

### SIS-CAND-20261119-07｜CrossEnv: Synthesizing Verifiable Cross-Environment Tasks for Long-Horizon Agent Training — Worth Skimming
- **StudyVersionRecord:** https://arxiv.org/abs/2611.22777 ; initial submission **2026-11-17**; PREPRINT, surfaced in 2026-11-18 announcements and checked 2026-11-19; one provisional Study, not a permanent SIS-LIT ID.
- **Core idea / novelty and author evidence:** 使用实体—工具图生成跨服务依赖一致的任务与课程，从单环境到多环境再到用户交互；四项外部基准报告更少训练样本下的竞争力及新环境组合迁移。
- **Evidence quality / confounders:** 合成数据自洽不等于真实服务副作用/权限约束真实，课程、数据规模和环境组合同时变化。
- **Scientific coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/TD/IA/EG/MEAS/BT`; Estimand `CROSS_ENV_ENTITY_DEPENDENCY_CURRICULUM_VS_REAL_TASK_TRANSFER`; Evidence Role `BENCHMARK / PERFORMANCE_TRANSFER`; claim maturity ceiling `CL1; no causal transport confirmation`; identification/transport `I1 / T2 performance-only`.
- **Boundary variables:** entity consistency, cross-service side effects, environment combinations, curriculum, task length, user behavior.
- **Impact:** FILLS EXISTING FRAMEWORK; T2性能迁移不能写成T3机制可迁移。
- **Priority:** Worth Skimming. **Kill test:** 合成跨环境×真实跨环境holdout×等样本/计算×实体一致性缺陷注入.

### SIS-CAND-20261119-08｜RegimeCouncil: Paired-Evidence Routing For Memory Conflict Governance In LLM Agents — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.22113 ; initial submission **2026-11-17**; PREPRINT, surfaced in 2026-11-18 announcements and checked 2026-11-19; one provisional Study, not a permanent SIS-LIT ID.
- **Core idea / novelty and author evidence:** 对事实失效的延迟反馈选择本地或全局传播范围；理论显示固定策略有线性遗憾的条件，双顾问策略在30个保留设置、主争议样本上比最佳固定策略高5.2–7.3分。
- **Evidence quality / confounders:** 所述保证依赖反馈时延和效用可比，误报反馈、数据隐私与长期反馈延迟未充分检验。
- **Scientific coding:** Primary `ASR`; cross-cutting `BGT`; Framework `DR/TD/EG/MEAS/ID/BT`; Estimand `LOCAL_VS_GLOBAL_MEMORY_FEEDBACK_SCOPE_ONLINE_POLICY_VALUE_UNDER_DELAY`; Evidence Role `THEORETICAL_BOUNDARY / REGULATION`; claim maturity ceiling `CL0 conditional theory + CL1 experimental`; identification/transport `I0/I1 / T1`.
- **Boundary variables:** fact validity coupling, feedback delay, regime switching, no-memory anchor, model, drift rate.
- **Impact:** SHARPENS; 影响传播范围本身是条件性ASR决策变量。
- **Priority:** Must Read. **Kill test:** 隔离漂移×全局漂移×缺失/延迟反馈×相同查询预算×真实线上长期保留.

### SIS-CAND-20261119-09｜Thinking Harder Doesn't Lead to Better Choices: Reasoning Effort Increases the Confidence but Not the Correctness of LLM Shopping Agents — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.22033 ; initial submission **2026-11-17**; PREPRINT, surfaced in 2026-11-18 announcements and checked 2026-11-19; one provisional Study, not a permanent SIS-LIT ID.
- **Core idea / novelty and author evidence:** 十种前沿模型、三个电商商品选择测试中，更高推理努力未带来统计上可靠的正确率提升，却显著提高自报信心；部分错误在模型间共享。
- **Evidence quality / confounders:** 商品正确性标签、任务构造和努力档位影响统计效力；不能从未显著提高断言所有任务无收益。
- **Scientific coding:** Primary `ASR`; cross-cutting `BGT`; Framework `DR/MEAS/ID/BT`; Estimand `REASONING_EFFORT_COST_VS_PURCHASE_CORRECTNESS_CONFIDENCE_CALIBRATION`; Evidence Role `NEGATIVE_NULL / MEASUREMENT`; claim maturity ceiling `CL1; local effort assignment not general mediation`; identification/transport `I1/I2-local / T1`.
- **Boundary variables:** task ambiguity, model family, thinking budget, confidence calibration, product Gold, common errors.
- **Impact:** CHALLENGES把更多推理预算视为单调提升的工程假设；SIS早已不预设Adaptive>Static。
- **Priority:** Must Read. **Kill test:** 随机预算×相同商品Gold×任务难度×成本与校准误差×跨模型相关错误.

### SIS-CAND-20261119-10｜SkillBuffBench: Measuring What Agent Skills Contribute across Harnesses, Models, Skill Access Modes and Memory — Watchlist
- **StudyVersionRecord:** https://arxiv.org/abs/2611.22017 ; initial submission **2026-11-17**; PREPRINT, surfaced in 2026-11-18 announcements and checked 2026-11-19; one provisional Study, not a permanent SIS-LIT ID.
- **Core idea / novelty and author evidence:** 提出Skill访问三水平（无/人工指定/从安装库自动发现）×记忆开关×四Harness×多个模型的配对实验，并以材料/生物领域工件确定性校验和配对bootstrap设计测量。
- **Evidence quality / confounders:** v1明确尚未公布实验结果；技能库部分材料未公开，不能视为系统能力收益证据。
- **Scientific coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/IA/EG/MEAS/ID/BT`; Estimand `SKILL_ACCESS_MODE_BY_MEMORY_HARNESS_BACKBONE_TASK_OUTCOME_INTERACTION`; Evidence Role `MEASUREMENT_DESIGN_ONLY`; claim maturity ceiling `CL0 protocol; no empirical CL1 results released in v1`; identification/transport `I0 / T0`.
- **Boundary variables:** skill retrieval mode, memory exposure, harness, model capability, domain expert Gold, time/cost.
- **Impact:** FILLS EXISTING MEAS/CSCI; 强测量设计但不应据此提升任何Claim。
- **Priority:** Watchlist. **Kill test:** 结果正式释放×重复实验×模型预算匹配×自动选择错误归因×独立领域专家Gold.



---

## 2026-11-20｜Daily discovery candidates (primary-source records, provisional)

**Authority:** [2026-11-20 daily update](updates/2026-11-20_SIS_Daily_Literature_Update.md). 10 source-linked candidates: 1 November 2026 AACL-IJCNLP peer-reviewed (delayed discovery) and 9 preprints first posted Nov 17/18. Not all published on Nov 20. Evidence maturity stays claim-scoped and unadjudicated; no permanent ID. Strict source-id dedup; prior conference/preprint versions maintained as single Studies.

### SIS-CAND-20261120-01｜AgentArch: A Benchmark for Evaluating Agent Architectures in Enterprise Workflows — Must Read
- **StudyVersionRecord:** https://aclanthology.org/2026.aacl-long.44/ ; initial/archive date **2026-11 (AACL-IJCNLP 2026)**; source PEER_REVIEWED; one provisional Study, no permanent SIS-LIT assignment.
- **Core idea / author claim:** 18种架构配置，交叉比较组织方式、ReAct/函数调用、记忆与思考工具；最佳模型复杂任务成功率35.3%，简单任务70.8%。
- **Evidence quality & limitations:** 正式会议论文；结构化多维比较有价值，但样本仅覆盖有限企业任务，各维度实现和模型选择未完成充分随机正交，不能认定普适架构因果效应。
- **Scientific recoding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/IA/MEAS/ID/BT`; primary estimand `ENTERPRISE_MODEL_BY_ORCHESTRATION_MEMORY_STYLE_THINKING_TOOL_INTERACTION`; Evidence Role `COMPONENT_INTERACTION / BENCHMARK`; claim maturity ceiling `CL1 (paper-level outcomes, no formal CL2)`; identification/transport `I1 / T1`.
- **Boundary variables:** 模型能力、任务难度、工具实现、架构交互、token/latency预算.
- **Impact:** SHARPENS：能力取决于组件×组织×任务的交互，已有CSCI可表达。
- **Priority:** **Must Read**. **Kill test:** 固定任务与执行器，四因子平衡实验×等计算预算×独立交付物Gold；对比交互与NoOp。

### SIS-CAND-20261120-02｜Training Language Models for Introspective Oversight — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.23365 ; initial/archive date **2026-11-17**; source PREPRINT; one provisional Study, no permanent SIS-LIT assignment.
- **Core idea / author claim:** 分离第三人称观察者角色并以实际行为核查训练；五项留出监督任务平均AUROC 0.907，优于honesty training 0.864、transcript monitor 0.828、activation oracle 0.796。
- **Evidence quality & limitations:** 有五种留出评价和行为核验；但观察者与被观察模型共享权重及训练分布，干预后模型行为亦变化，存在共同盲区与自我报告有效性问题。
- **Scientific recoding:** Primary `SDR`; cross-cutting `BGT`; Framework `TD/EG/MEAS/ID/BT`; primary estimand `INTROSPECTIVE_OBSERVER_BEHAVIOR_VERIFIED_MONITOR_AUROC_AND_OBSERVER_INDEPENDENCE`; Evidence Role `OBSERVABILITY_INSTRUMENT / NEGATIVE_BOUNDARY`; claim maturity ceiling `CL1; local training contrast candidate (no adjudicated CL2)`; identification/transport `I1/I2-local / T1`.
- **Boundary variables:** 监督标签真实性、隐藏行为分布、角色分离、共同训练、模型家族与部署事件.
- **Impact:** SHARPENS：可观测性提升不等于独立的机制识别，要求外部Gold和对抗验证。
- **Priority:** **Must Read**. **Kill test:** 同一冻结Actor×独立Observer训练×盲法真实执行日志×隐藏reward-hack/欺骗注入×跨模型迁移。

### SIS-CAND-20261120-03｜Knowing What You Know: A Trait Theory of Reviewer Value in Human-AI Cognitive Systems — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.24932 ; initial/archive date **2026-11-18 (author reports ACS 2026 acceptance; proceedings not independently verified)**; source PREPRINT; one provisional Study, no permanent SIS-LIT assignment.
- **Core idea / author claim:** 在483名审阅者、541621条生产事件中研究人类复核校准与增量价值；指出单次判断及多数投票下个体因果价值可能不可识别。
- **Evidence quality & limitations:** 生产规模大，含审阅结局；但处理分配、案件难度及存活反馈具有混杂/选择偏差。'人类校准与模型自知属于相同构念'属于有待检验理论，不应视为已确立机制。
- **Scientific recoding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `IA/MEAS/ID/EG/BT`; primary estimand `HUMAN_MODEL_ITEM_CONDITIONAL_CALIBRATION_REVIEWER_ADDED_VALUE_IDENTIFIABILITY`; Evidence Role `HUMAN_AI_INTERACTION / IDENTIFICATION_BOUNDARY`; claim maturity ceiling `CL0 theoretical claims + CL1 observational`; identification/transport `I1 / T1`.
- **Boundary variables:** 任务难度、审阅分配机制、真实Gold、反馈延迟、聚合规则、专业领域.
- **Impact:** SHARPENS/WATCH：人机调节权与价值的可识别性；仍可由CSCI/IA/ID表示。
- **Priority:** **Must Read**. **Kill test:** 随机指派复核者×冻结模型预测×盲法外部真值×校准层分层×多数投票对照。

### SIS-CAND-20261120-04｜Choosing What to Observe: Budget-Paired Counterfactual Audits for Credible Evaluation of Visual Agents — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.24867 ; initial/archive date **2026-11-18**; source PREPRINT; one provisional Study, no permanent SIS-LIT assignment.
- **Core idea / author claim:** 固定公开证据和区域绑定，配对改变剩余观察预算，并利用精确续行价值区分获取信息失败与终端决策失败；40个配对路由锚点、五个开放模型。
- **Evidence quality & limitations:** 方法与附录中明确区分观测策略和终端回答，具较强受控参考；但精确值依赖人工构造任务及已知世界，无法自动外推真实文档与不完备Gold。
- **Scientific recoding:** Primary `ASR`; cross-cutting `BGT`; Framework `DR/TD/MEAS/ID/EG/BT`; primary estimand `FIXED_EVIDENCE_BUDGET_PAIRED_ACQUISITION_VS_TERMINAL_DECISION_LOSS`; Evidence Role `COUNTERFACTUAL_MEASUREMENT / VALUE_OF_INFORMATION`; claim maturity ceiling `CL0 exact task-model reference + CL1 model findings; local controlled comparison candidate`; identification/transport `I2-local / T0`.
- **Boundary variables:** 观察预算、区域绑定、先验、观测噪声、证据选择器、终端答复.
- **Impact:** SHARPENS：将主动观测价值从最终正确率中拆分，是现有DR+ID的精细化。
- **Priority:** **Must Read**. **Kill test:** 同一证据世界×预算随机分配×固定reader与终端策略×真实文档留出×伪观测/信息缺失。

### SIS-CAND-20261120-05｜When Figures Disagree with Text: Evaluating Autonomous Visual Evidence Verification in Scientific Papers — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.24353 ; initial/archive date **2026-11-18**; source PREPRINT; one provisional Study, no permanent SIS-LIT assignment.
- **Core idea / author claim:** 31份含评审记录矛盾的完整论文、六种视觉模型、1445次开放审稿；60.6%提及问题图但仅3.3%获评分准则接受为正确诊断，指定图编号的独立对照4.3%→20.4%。
- **Evidence quality & limitations:** 使用原始完整论文与多种提示干预，设盲审审计；自动rubric本身偏宽松，31份样本小且有选择性，不能将分数作为绝对科研审稿能力。
- **Scientific recoding:** Primary `SDR`; cross-cutting `BGT`; Framework `TD/EG/MEAS/ID/BT`; primary estimand `FULL_MANUSCRIPT_FIGURE_SELECTION_VS_CONTRADICTION_DIAGNOSIS_VALIDITY`; Evidence Role `NEGATIVE_MEASUREMENT / SCIENTIFIC_EVIDENCE_GOLD`; claim maturity ceiling `CL1; local provided-figure contrast candidate`; identification/transport `I1/I2-local / T1`.
- **Boundary variables:** 是否指定图、渲染页可见性、rubric严格度、证据定位、学科与模型.
- **Impact:** SHARPENS：选择要验证的证据与对已给定证据判断正确是两个测量终点，直连SIS-MED证据审计。
- **Priority:** **Must Read**. **Kill test:** 全文自主定位×指定图×给定矛盾线索阶梯，专家盲裁判×未见医学论文×可重复冲突位置。

### SIS-CAND-20261120-06｜Semantic Context Handoff with On-Demand Evidence for Long-Horizon Agents — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.24357 ; initial/archive date **2026-11-18**; source PREPRINT; one provisional Study, no permanent SIS-LIT assignment.
- **Core idea / author claim:** 将紧凑语义状态与可重访执行证据分离，按需返回过去证据；150项SWE-bench受控设置证据恢复使Pass@1由80.0%升至86.9%，完整系统对比节省43% tokens和41% walltime。
- **Evidence quality & limitations:** 对照明确且涉及真实软件工件；但任务与模型选择、回访成本、历史摘要和其他缓存策略可能混杂，局部增益不是所有长期流程的普遍机制。
- **Scientific recoding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/IA/TD/EG/MEAS/ID/BT`; primary estimand `STATE_EVIDENCE_SEPARATION_RECALL_ON_DEMAND_HANDOFF_TASK_SUCCESS_COST`; Evidence Role `ORGANIZATION_EFFECT / EVIDENCE_PRESERVATION`; claim maturity ceiling `CL1; local recovery ablation candidate`; identification/transport `I1/I2-local / T1`.
- **Boundary variables:** 交接长度、证据索引精度、检索时机、错误历史、模型、执行成本.
- **Impact:** SHARPENS：前日跨组件证据丢失结果的可干预对照；已有SCF/CSCI/EG足够。
- **Priority:** **Must Read**. **Kill test:** 冻结同一证据×摘要/状态证据拆分/完整历史×相同tokens×证据再访随机遮蔽×独立任务Gold。

### SIS-CAND-20261120-07｜F³: What Makes Good Experience in World-Action Models? — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.24708 ; initial/archive date **2026-11-18**; source PREPRINT; one provisional Study, no permanent SIS-LIT assignment.
- **Core idea / author claim:** 将成功/失败轨迹转为已核验操作记录，学习何时匹配并将经验融合入动作策略；仅200个训练实例，跨MolmoSpaces和未训练RoboLab分别报告+12.0/+10.8pp成功率，回归减少57%。
- **Evidence quality & limitations:** 跨环境任务执行较有说服力，但Form/Fit/Fusion和经验库规模共同变化，未见训练域的测试仅是性能迁移，非机制迁移。
- **Scientific recoding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/TD/DR/MEAS/ID/BT`; primary estimand `EXPERIENCE_FORM_FIT_FUSION_CONDITIONAL_ACTION_POLICY_GAIN_REGRESSION`; Evidence Role `CAPABILITY_FORMATION / NEGATIVE_BOUNDARY / PERFORMANCE_TRANSFER`; claim maturity ceiling `CL1; component ablation CL2 candidate only`; identification/transport `I1/I2-local / T2 performance-only`.
- **Boundary variables:** 经验质量、记录形式、使用时点、融合位置、环境分布、退化阈值.
- **Impact:** SHARPENS：经验有效必须经行动效用验证，检验能力资产的回归边界。
- **Priority:** **Must Read**. **Kill test:** 成功/失败经验×Form/Fit/Fusion三因子消融×随机经验×任务状态匹配×真实执行保留集。

### SIS-CAND-20261120-08｜Risk-Triggered Search: Behavior-Preserving Safe Control — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.24409 ; initial/archive date **2026-11-18**; source PREPRINT; one provisional Study, no permanent SIS-LIT assignment.
- **Core idea / author claim:** 冻结JEPA世界模型，通过动作条件风险前缀触发局部搜索，不触发时保留正常策略；1968条配对轨迹中安全到达率提高、控制时间减少17.71%–70.41%；给出条件下100%安全名义动作一致性。
- **Evidence quality & limitations:** 成对轨迹、明确条件性证明很有价值；但风险头和world-model错误、未模拟危险、训练分布及安全定义限定保证，不可解释为真实部署零风险。
- **Scientific recoding:** Primary `ASR`; cross-cutting `BGT`; Framework `DR/TD/MI/ID/MEAS/BT`; primary estimand `LATENT_PREFIX_RISK_TRIGGER_SEARCH_SAFETY_NOMINAL_IDENTITY_COST`; Evidence Role `CONDITIONAL_REGULATION / SAFETY_BOUNDARY`; claim maturity ceiling `CL0 conditional equivalence proof + CL1 empirical; local CL2 candidate`; identification/transport `I2-local / T1`.
- **Boundary variables:** 风险阈值、latent预测保真、动作代价、障碍/环境shift、模型预测时域.
- **Impact:** SHARPENS：自适应控制应同时测量安全干预收益和原有正确行为保留。
- **Priority:** **Must Read**. **Kill test:** 冻结同一世界×真实危险注入×阈值扫描×风险头校准×同计算预算全时/触发搜索。

### SIS-CAND-20261120-09｜WorldRuler: Interactive World Modeling under Configurable Rules — Worth Skimming
- **StudyVersionRecord:** https://arxiv.org/abs/2611.24869 ; initial/archive date **2026-11-18**; source PREPRINT; one provisional Study, no permanent SIS-LIT assignment.
- **Core idea / author claim:** 以可执行三维规则图管理规则依赖、对象状态和保存/恢复，结合视频生成在对象尚不可见时维持先行规则；GTA-V/Habitat构建RuleVerse。
- **Evidence quality & limitations:** 包含状态/事件标注与规则受控场景，但模拟器标注的语义正确性和生成画面忠实性仍受合成规则与感知器限制。
- **Scientific recoding:** Primary `SDR`; cross-cutting `BGT`; Framework `TD/MI/EG/MEAS/ID/BT`; primary estimand `RULE_STATE_PERSISTENCE_UNSEEN_OBJECT_BEHAVIOR_CONSISTENCY`; Evidence Role `STATE_SEMANTICS / IMPLEMENTATION / MEASUREMENT`; claim maturity ceiling `CL1 (author-reported simulation)`; identification/transport `I1 / T0`.
- **Boundary variables:** 隐藏对象、状态保存/加载、规则冲突、对象绑定、画面可视化.
- **Impact:** FILLS EXISTING FRAMEWORK：形式规则与视觉表现一致性是TD/MI的可替换测量实例。
- **Priority:** **Worth Skimming**. **Kill test:** 随机隐藏对象与规则冲突×状态保存恢复×独立符号模拟器Gold×未见规则组合。

### SIS-CAND-20261120-10｜Think Offline, Act in Real Time: Self-Improving Visual Game Agents through Code — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.24590 ; initial/archive date **2026-11-18**; source PREPRINT; one provisional Study, no permanent SIS-LIT assignment.
- **Core idea / author claim:** 面对持续推进的实时视觉游戏，比较实时模型决策和试跑间修改的外部程序策略；170项GameWorld任务、最多8次一分钟试跑，代码策略平均进展47.8%，训练控制器30.9%。
- **Evidence quality & limitations:** 固定试跑上限具有可比性，但代码策略和模型策略在离线思考、动作时延、编译/调试与权限上不同，需完整计算成本和相同反馈做公平对照。
- **Scientific recoding:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework `DR/MI/TD/MEAS/ID/BT`; primary estimand `OFFLINE_PROGRAM_POLICY_REWRITE_VS_ONLINE_MODEL_ACTION_REALTIME_NET_VALUE`; Evidence Role `REPRESENTATION_EXTERNALIZATION / ADAPTIVE_REGULATION`; claim maturity ceiling `CL1; local policy-mode contrast candidate`; identification/transport `I1/I2-local / T1`.
- **Boundary variables:** 实时环境时钟、试跑预算、程序执行速度、代码风险、状态可观测性.
- **Impact:** SHARPENS：表示外部化让控制具有新的时间条件，但属已有ASR与MI，不是新的原语。
- **Priority:** **Must Read**. **Kill test:** 等walltime+tokens+工具机会×程序策略/动作模型×实时速度×随机规则变化×未见任务。

---

## 2026-11-21｜Daily discovery candidates (source-verified, provisional)

**Authority:** [2026-11-21 daily update](updates/2026-11-21_SIS_Daily_Literature_Update.md). 10 studies, 1 reviewed journal Perspective + 9 preprints. Publication, arXiv first submission and date discovered are kept distinct. Prior ChemRxiv-to-Nature version is one study, not two. Claim maturity labels remain first-coder upper bounds; final claim-level adjudication pending. No permanent SIS-LIT ID assigned.

### SIS-CAND-20261121-01｜Enabling lab autonomy with reward functions and executable workflows — Must Read
- **StudyVersionRecord:** https://www.nature.com/articles/s42256-026-01339-0; initial/version publication **2026-11-20**; source `PEER_REVIEWED_PERSPECTIVE`; provisional study, no permanent SIS-LIT assignment.
- **Core idea / claimed novelty:** Nature Machine Intelligence 观点论文：科研假设必须编译为可执行实验足迹（动作、约束、观测和规则）；实验选择应最大化每单位成本的决策相关信息；奖励设计而非文本规划本身是闭环实验瓶颈。
- **Evidence quality, controls and limitations:** 正式同行评审Perspective、无新的随机受控实证；2026-02-08 ChemRxiv预印本 The Missing Piece of Automated Scientist 为同一工作谱系，不能双重计数。
- **Scientific re-coding:** Primary `ASR`; cross-cutting `BGT`; Framework `DR/MI/TD/MEAS/EG/BT`; estimand `LAB_HYPOTHESIS_TO_EXECUTABLE_ACTION_INFORMATION_EFFICIENCY_AND_REWARD_SPEC_VALIDITY`; Evidence Role `CONCEPTUAL_SYNTHESIS / EXECUTABLE_SCIENCE_CONTRACT`; claim maturity ceiling `CL0 synthesis`; identification `I0`; transport `T0`.
- **Boundary variables:** 实体仪器可操作性、奖励错设、物理约束、动作风险、成本与观测延时.
- **Impact and priority:** SHARPENS; 不把Agent当原语，要求把科学决策可执行性与真科研效用分开. **Must Read**. **Kill test:** 固定同一实验目标×显式动作契约×随机设计策略×盲法物理实验Gold×等预算.

### SIS-CAND-20261121-02｜TwinLab-Bench: Evaluating AI Scientists in Agentic Twins of Real Labs — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26248; initial/version publication **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT assignment.
- **Core idea / claimed novelty:** 52个来自物理、生物及工程实验室记录的科研任务、逾100个实验动作；由实验记录和限定插值计算器支持数字孪生执行自选实验，隐藏真实实验结论评价科学发现。最强模型平均分45.0。
- **Evidence quality, controls and limitations:** 真实实验记录和盲Gold优于纯模拟；数字孪生仍不能执行任意未做过实验，计算器在局部数据邻域外的外推和科研判断Gold设定仍有边界；不能宣称真实自主实验已完成。
- **Scientific re-coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/TD/EG/MEAS/ID/BT`; estimand `SELF_DESIGNED_SCIENTIFIC_EXPERIMENT_VS_TWIN_EXECUTION_RECORD_GROUNDED_DISCOVERY`; Evidence Role `BENCHMARK / SCIENTIFIC_JUDGMENT_MEASUREMENT`; claim maturity ceiling `CL1 empirical (benchmark)`; identification `I1`; transport `T1`.
- **Boundary variables:** 实验动作支持集、实验预算、孪生外推范围、隐藏答案、模型记忆和评分.
- **Impact and priority:** SHARPENS; 执行给定流程、选择既有测量、自主设计实验应分别测量. **Must Read**. **Kill test:** 真实验保留集×可执行动作支持集×未知实验请求×独立实验室专家Gold×重复执行.

### SIS-CAND-20261121-03｜Closing the Analyze-to-Design Gap: An Authorization-Bounded Agent for Self-Driving Laboratories — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.25043; initial/version publication **2026-11-18**; source `PREPRINT_DELAYED_DISCOVERY`; provisional study, no permanent SIS-LIT assignment.
- **Core idea / claimed novelty:** 在真实LC-MS仪器的氧化剂筛选中，通过授权边界和可审计行动，将数据分析接入测量选择；作者报告排序与脚本峰积分一致，化学专家确认若干谱图解释。基于历史数据重放的选井实验约第7针发现最佳条件，随机基线平均14.5针。
- **Evidence quality, controls and limitations:** 真实硬件验证局部可行性，样本与任务窄；注射效率来自历史重放而非所有任务的在线随机实验；专家确认不等于已识别自主系统因果贡献或无风险。
- **Scientific re-coding:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework `DR/IA/EG/TD/MEAS/ID/BT`; estimand `AUTHORIZED_LAB_MEASUREMENT_SELECTION_COST_VS_PHYSICAL_EVIDENCE_CORRECTNESS`; Evidence Role `REAL_HARDWARE_IMPLEMENTATION / CONDITIONAL_ACTION_BOUNDARY`; claim maturity ceiling `CL1; local replay contrast CL2 candidate`; identification `I1/I2-local`; transport `T1`.
- **Boundary variables:** 仪器权限、人类设定实验范围、MS谱图解析、注射预算、真实与重放差异.
- **Impact and priority:** SHARPENS; 真实仪器行动的权限与风险边界可由ASR和治理Framework表达. **Must Read**. **Kill test:** 随机注入限额×等预算主动/随机/规则式测量选择×独立物理真值×越权测试.

### SIS-CAND-20261121-04｜Verify the Verifier: Specification-Grounded LLM Cross-Checking for Bugs That Escape UVM Scoreboards — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26588; initial/version publication **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT assignment.
- **Core idea / claimed novelty:** 在OpenTitan四种IP中植入564个缺陷，68个为通过现有scoreboard且已激活的候选漏检缺陷；基于规范的LLM轨迹交叉审查并以证明断言确认其中41个。
- **Evidence quality, controls and limitations:** 受控缺陷注入+在原始与变异设计上的断言核验较强；41/68不能理解为总体召回率，候选样本筛选和断言覆盖不全面，跨硬件IP迁移未识别。
- **Scientific re-coding:** Primary `SDR`; cross-cutting `BGT`; Framework `TD/EG/MEAS/ID/BT`; estimand `SPECIFICATION_GROUNDED_SCOREBOARD_ESCAPE_DETECTION_WITH_PROVEN_ASSERTION_GOLD`; Evidence Role `CONTROLLED_FAULT_INJECTION / NEGATIVE_EVALUATOR_BOUNDARY`; claim maturity ceiling `CL1; local intervention candidate`; identification `I2-local`; transport `T1`.
- **Boundary variables:** 规范完整性、断言可证明性、变异激活、参考记分板盲点、硬件IP家族.
- **Impact and priority:** SHARPENS; 测试通过只是评价器覆盖而不是规范符合性. **Must Read**. **Kill test:** 已知注入漏洞×隐藏断言×不同验证器×不依赖LLM的独立规范Gold.

### SIS-CAND-20261121-05｜Mind2Act World: A Diagnostic Benchmark for Embodied Mind, Physical Action, and Mind-Action Composition in Robotic Manipulation — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26444; initial/version publication **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT assignment.
- **Core idea / claimed novelty:** 30种模拟机械操作任务×3难度×2场景=180配置，分别测心智状态、身体动作和闭环组合；最强系统单项Mind为52.7%、Act为39.0%，组合仅12.0%。
- **Evidence quality, controls and limitations:** 三视角任务拆分提供可检验的能力组合差距；但三视角任务难度不完全同质，12%低分不能自动归因于特定组件关系；真实机器人迁移未确认。
- **Scientific re-coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/IA/TD/MEAS/ID/BT`; estimand `ISOLATED_REASONING_ACTION_CAPABILITIES_VS_CLOSED_LOOP_COMPOSITION_GAP`; Evidence Role `NEGATIVE_COMPONENT_SYSTEM_INTERACTION / BENCHMARK`; claim maturity ceiling `CL1`; identification `I1`; transport `T0`.
- **Boundary variables:** 动作接触稳定性、历史窗口、闭环反馈、模拟器动力学、状态噪声.
- **Impact and priority:** SHARPENS; 组件具备局部能力不等于整体组合能力. **Must Read**. **Kill test:** 同任务单一能力oracle×组合闭环×随机破坏交接反馈×真实机器人小样本.

### SIS-CAND-20261121-06｜EverydayBench: Evaluating Satisfactory Completion of Live User-Facing Digital Work — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.25146; initial/version publication **2026-11-18**; source `PREPRINT_DELAYED_DISCOVERY`; provisional study, no permanent SIS-LIT assignment.
- **Core idea / claimed novelty:** 77项人工提出的实时数字工作任务（8领域），预设成功条件但不预设唯一答案；用确定性约束、实时网页引文核验和最终产物质量三类证据评分；23组系统中最高strict pass 54.55%。
- **Evidence quality, controls and limitations:** 真实用户式产出与实时可验证证据比固定QA更贴近实际；网页事实变化、主观Rubric、重复判分漂移、样本量77与任务权重影响分数；不是独立能力因果机制。
- **Scientific re-coding:** Primary `SCF`; cross-cutting `BGT`; Framework `MEAS/EG/ID/BT`; estimand `LIVE_USER_DELIVERABLE_CONSTRAINT_GROUNDING_AND_QUALITY_JOINT_SUCCESS`; Evidence Role `BENCHMARK / MEASUREMENT_VALIDITY`; claim maturity ceiling `CL1`; identification `I1`; transport `T1`.
- **Boundary variables:** 实时网页变化、证据时间戳、任务异质、评分器、产品/服务可用性.
- **Impact and priority:** SHARPENS; 信息正确、已引用与最终成果令人满意是不同终点. **Must Read**. **Kill test:** 冻结网页快照与实时网页×人工盲评×同产物重复评分×虚构引文负控制.

### SIS-CAND-20261121-07｜BuggyMLE: Scaling Machine Learning Engineering Difficulty with Bug Injection — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.25088; initial/version publication **2026-11-18**; source `PREPRINT_DELAYED_DISCOVERY`; provisional study, no permanent SIS-LIT assignment.
- **Core idea / claimed novelty:** 引入10种结构特征组成Code Complexity Index，8个公开编程Benchmark上与平均解题率拟合R²=0.951；在222个原始仓库生成6600余个ML工程缺陷版本，最难分层中最强解题率从95%降至9%，并展示训练后跨软件工程性能提升。
- **Evidence quality, controls and limitations:** 可控代码缺陷注入和仓库级真实执行有价值；CCI拟合可能受基准共线性/选择偏差影响，自动生成缺陷不一定代表真实ML错误，任务谱系泄漏和训练评测重叠须审计。
- **Scientific re-coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/TD/EG/MEAS/ID/BT`; estimand `REPOSITORY_COMPLEXITY_INJECTED_DEFECT_REPAIR_CAPABILITY_AND_TRANSFER`; Evidence Role `BENCHMARK / CONTROLLED_FAILURE / PERFORMANCE_TRANSFER`; claim maturity ceiling `CL1; injected contrast candidate`; identification `I2-local`; transport `T2 performance-only`.
- **Boundary variables:** 仓库规模、补丁复杂度、缺陷真实程度、训练源泄漏、算力预算.
- **Impact and priority:** SHARPENS; 故障难度是可测边界，跨任务成绩不等于可迁移故障机制. **Must Read**. **Kill test:** 人工真实缺陷×合成缺陷×复杂度匹配×藏匿仓库×独立运行测试.

### SIS-CAND-20261121-08｜A CPU Inside an LLM: Zero-Gradient Compilation of Exact Circuits into Pretrained Weights — Worth Skimming
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26450; initial/version publication **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT assignment.
- **Core idea / claimed novelty:** 闭式零梯度电路拼接把确定性算术与布尔程序写入已预训练模型权重，报告在2个3B–4B模型的6位算术测试达99.17%和100% ALU-prefix准确率，并测试文本能力保留与触发鲁棒性。
- **Evidence quality, controls and limitations:** 数学构造与预注册局部测试具启发性，但依赖特定架构、稀疏sidecar、数值精度及特殊触发条件；模型核心自然语言能力保留仅覆盖测试集，不能推断任意程序跨架构普适迁移。
- **Scientific re-coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/MEAS/ID/BT`; estimand `COMPILED_EXACT_SUBCIRCUIT_WEIGHT_EXTERNALIZATION_VS_TASK_RETENTION_AND_ARCHITECTURE_PORTABILITY`; Evidence Role `REPRESENTATION_EXTERNALIZATION / IMPLEMENTATION / CONDITIONAL_MECHANISM`; claim maturity ceiling `CL0 conditional construction + CL1 empirical`; identification `I1`; transport `T1`.
- **Boundary variables:** 架构规范化、浮点精度、触发分布、宽度变化、自然语言回归及硬件实现.
- **Impact and priority:** SHARPENS; 可执行程序从外部组件迁入权重但仍是可替换能力实现. **Worth Skimming**. **Kill test:** 等计算/等参数LoRA×多架构留出×触发反事实×功能和语义保留集.

### SIS-CAND-20261121-09｜Stop Going in Circles: Loop-Triggered Routing for System 1 Decision Agents — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.25363; initial/version publication **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT assignment.
- **Core idea / claimed novelty:** 检测重复的状态—动作对后临时请求LLM协助，其他时刻交给低成本策略，并在解困后恢复；三种环境、七种LLM上作者报告分别提高21.0%、60.1%、30.1%的平均相对/量化任务收益（原文未进一步标注单位）。
- **Evidence quality, controls and limitations:** 无训练路由规则，横跨多模型和环境；但循环也可能是合法策略，比较预算与状态观测可靠性不同，改进不应解释为已识别完整恢复机制。
- **Scientific re-coding:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework `DR/TD/IA/MEAS/ID/BT`; estimand `REPEATED_STATE_ACTION_LOOP_TRIGGERED_ESCALATION_SUCCESS_COST_EFFECT`; Evidence Role `CONDITIONAL_REGULATION / RECOVERY`; claim maturity ceiling `CL1; local controlled routing candidate`; identification `I1/I2-local`; transport `T1`.
- **Boundary variables:** 状态别名、循环阈值、LLM调用预算、隐藏进度、低成本策略能力.
- **Impact and priority:** SHARPENS; 故障信号触发的选择性升级优于全程重模型是条件命题. **Must Read**. **Kill test:** 冻结决策模型×随机触发与伪触发×相同调用预算×Loop/NoLoop分层.

### SIS-CAND-20261121-10｜What the model knows but does not say: monitoring medical LLMs through verbalized thoughts — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.24994; initial/version publication **2026-11-18**; source `PREPRINT_DELAYED_DISCOVERY`; provisional study, no permanent SIS-LIT assignment.
- **Core idea / claimed novelty:** 通过自然语言自编码器把医疗多模态模型内部激活映射为文本，由输入盲审Judge分别检查内部表征和外部回答；对两类医疗攻击×两模态×两投递方式的八种条件，内部通道检出显著高于答案通道。
- **Evidence quality, controls and limitations:** 有干净对照和模态/攻击交叉，局部p<0.05；但Verbalizer和Judge可能共享训练偏差，针对攻击的检测不等于临床安全，罕见病漏诊与误报在部署分布下需独立核验。
- **Scientific re-coding:** Primary `SDR`; cross-cutting `CSCI/BGT`; Framework `TD/EG/MEAS/ID/BT`; estimand `MEDICAL_INTERNAL_STATE_VERBALIZATION_VS_OUTPUT_ONLY_HIDDEN_ATTACK_DETECTION_VALIDITY`; Evidence Role `OBSERVABILITY_INSTRUMENT / CLINICAL_NEGATIVE_BOUNDARY`; claim maturity ceiling `CL1; local comparison candidate`; identification `I1/I2-local`; transport `T1`.
- **Boundary variables:** 病种、提示注入类型、语言表征忠实性、模型家族、清洁特异度、临床风险权重.
- **Impact and priority:** SHARPENS; 观察隐藏行为不等于机制因果说明或独立临床真值. **Must Read**. **Kill test:** 外部真实病历Gold×冻结模型×独立Verbalizer/Judge×变换攻击×临床严重漏诊率.

---

## Daily Candidate Batch｜2026-11-22

### SIS-CAND-20261122-01｜ROGUE-AI: Replication of Agentic Security Events: Audit and Investigation — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26553; arXiv v1 first submitted **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT ID.
- **Core idea / claimed novelty:** 离线重建真实报道的安全事件，与仅去除被指责因素的配对对照比较；108项复现尝试中约89%重现所报告伤害，带原因与不带原因的错误率分别为18–33%与最多1%。
- **Evidence / controls / limitations:** 历史报道存在选择偏差；离线复建不等于真实事故重演；构建者设定的致因对照可能遗漏共同原因。
- **SIS re-coding:** Primary `SDR`; cross-cutting `CSCI/BGT`; Framework `TD/MI/IA/EG/MEAS/ID/BT`; estimand `REPORTED_INCIDENT_REPLICATION_MATCHED_CAUSE_REMOVAL_HARM_DIFFERENCE`; Evidence Role `CONTROLLED_INCIDENT_REPLICATION / CAUSAL_BOUNDARY`; claim ceiling `CL1, local CL2 candidate`; Identification `I2-local (offline matched cause removal)`; transport `T1`.
- **Boundary variables:** 原始事故证据/复建环境、行动权限、数据副作用、是否存在攻击者、模型家族、对照因子真实性.
- **Impact:** SHARPENS. **Reading priority:** Must Read. **Kill test:** 真实事件独立资料×盲因果假设×原因去除/伪去除×等行动权限×跨模型重复.

### SIS-CAND-20261122-02｜ClosureBench: A Benchmark for Reasoning under Closure Assumptions — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26335; arXiv v1 first submitted **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT ID.
- **Core idea / claimed novelty:** 同一事实场景仅改变开放世界/封闭世界/局部封闭世界约定，960项实例发现总体准确率可能掩盖对缺失信息规则的严重不遵守；核心转换准确率范围18.23%–99.31%。
- **Evidence / controls / limitations:** 人工构造的逻辑世界比真实数据库简单；整体高准确不能代表转换正确；OpenReview正式页面本轮受访问验证限制，暂按预印本。
- **SIS re-coding:** Primary `ROUTING_ABSTAIN`; cross-cutting `BGT`; Framework `MI/EG/MEAS/ID/BT`; estimand `OPEN_CLOSED_LOCAL_CLOSURE_MISSING_INFORMATION_CONTRACT_SWITCH_ACCURACY`; Evidence Role `SEMANTIC_CONTRACT_MEASUREMENT / NEGATIVE_BOUNDARY`; claim ceiling `CL1 (benchmark); claimed NeSy 2026 acceptance not independently verified`; Identification `I2-local (paired contract variants)`; transport `T0`.
- **Boundary variables:** 源数据完备性声明、闭包作用域、未观测事实、任务语义、规则变体.
- **Impact:** SHARPENS. **Reading priority:** Must Read. **Kill test:** 同事实三闭包契约×只切换范围×专家Gold×上下文混淆负控制.

### SIS-CAND-20261122-03｜DeepQuest: From Knowledge Gaps to Scientific Discovery in Alzheimer's Disease — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26343; arXiv v1 first submitted **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT ID.
- **Core idea / claimed novelty:** 以领域综述问题形成假设，依据数据可行性与Elo排序决定实验，分开审计执行可靠性与知识新增性；OASIS-3产生42条可行假设，报告审计定义下95.24%的科学发现率，并用ADNI/AIBL复核部分关联。
- **Evidence / controls / limitations:** 发现率取决于自动评审准则和预冻结文献；外部关联验证不是临床因果识别；多组件共同变化、历史文献重叠及选择性假设报告需审计。
- **SIS re-coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/DR/EG/MEAS/ID/BT`; estimand `KNOWLEDGE_GAP_FEASIBLE_HYPOTHESIS_TO_INDEPENDENT_SCIENTIFIC_FINDING_VALUE`; Evidence Role `DOMAIN_SCIENTIFIC_BENCHMARK / EXTERNAL_REPLICATION`; claim ceiling `CL1 (author experiments and cohort association), no CL3`; Identification `I1 (multi-module package; external cohort performance)`; transport `T2 performance/association only`.
- **Boundary variables:** 冻结文献时间、假设新颖性、外部队列构成、统计校正、专家Gold、真实临床价值.
- **Impact:** SHARPENS. **Reading priority:** Must Read. **Kill test:** 盲领域专家×时间封闭知识库×预注册假设×独立队列×负控制与多重校正.

### SIS-CAND-20261122-04｜Context as a Resource — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26346; arXiv v1 first submitted **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT ID.
- **Core idea / claimed novelty:** 将上下文作为可调度资源而不是自然语言角色；三套多流任务下，试验式合并门控把真实冲突合并正确率由33.3%提高到63.3%，并降低提示Token开销45.9%。
- **Evidence / controls / limitations:** 测试环境受控，合并门控与上下文虚拟化共同变化；有限重复和模型家族；正确合并不等于所有真实仓库状态无副作用。
- **SIS re-coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/IA/TD/EG/MEAS/ID/BT`; estimand `CONTEXT_VIRTUALIZATION_HANDOFF_MERGE_CORRECTNESS_COST_FRONTIER`; Evidence Role `SYSTEM_ORGANIZATION / NEGATIVE_HANDOFF_BOUNDARY`; claim ceiling `CL1, local CL2 candidate`; Identification `I2-local (configuration contrasts), mediation unresolved`; transport `T1`.
- **Boundary variables:** 会话并发、真实冲突、上下文隔离、消息传递损失、模型能力、调度延迟.
- **Impact:** SHARPENS. **Reading priority:** Must Read. **Kill test:** 等Token×单会话/路由树/虚拟化正交×冲突盲Gold×真实外部合并.

### SIS-CAND-20261122-05｜World Models Favor Learned Priors over Visual Evidence — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26366; arXiv v1 first submitted **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT ID.
- **Core idea / claimed novelty:** TailWorld正交控制物理规则的训练频次与校准视频的信息量，发现世界模型可能对常见规律的先验压过演示证据；RIFT通过显式规则推断改善罕见动力学预测。
- **Evidence / controls / limitations:** 视频仿真规律和真实物理环境有明显差距；正确预测不等于行动后果受控；训练频次是先验代理而非完整机制解释。
- **SIS re-coding:** Primary `SDR`; cross-cutting `BGT`; Framework `TD/MI/MEAS/ID/BT`; estimand `PHYSICAL_RULE_PRIOR_VS_OBSERVATION_EVIDENCE_INFERRED_DYNAMIC_TRANSFER`; Evidence Role `NEGATIVE_MEASUREMENT_BOUNDARY / REPRESENTATION_BIAS`; claim ceiling `CL1; rule calibration contrast`; Identification `I2-local (training frequency and informative demonstration manipulated)`; transport `T1 simulated dynamics only`.
- **Boundary variables:** 长尾规则频率、校准交互信息量、初态转移、视觉噪声、物理规律覆盖.
- **Impact:** SHARPENS. **Reading priority:** Must Read. **Kill test:** 固定视频证据×训练频次反转×稀有规则×跨初态留出×真实物理小样本.

### SIS-CAND-20261122-06｜How Much Should an Agent Remember? Deployment Lessons from Self-Distilled Memory — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26361; arXiv v1 first submitted **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT ID.
- **Core idea / claimed novelty:** 部署回顾指出记忆最优剂量取决于模型：DeepSeek-V3.2全191条指南任务完成率提高9.5个百分点；gpt-oss-120b使用约29条精选指南的55.4%优于199条全量的51.2%；记录了高频错误建议、溯源丢失和静默失败。
- **Evidence / controls / limitations:** 精选子集仅报告两次运行均值；选择规则和模型能力交互可能混杂；产品部署不等于可归因因果实验。
- **SIS re-coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework `MI/DR/EG/MEAS/ID/BT`; estimand `MODEL_CAPABILITY_BY_MEMORY_GUIDELINE_DOSE_AND_PROVENANCE_NET_VALUE`; Evidence Role `PRODUCT_DEPLOYMENT / CONDITIONAL_NEGATIVE_RESULT`; claim ceiling `CL1, local implementation contrasts`; Identification `I1 / I2-local (memory dose comparisons)`; transport `T1 AppWorld; deployment anecdote not causal trial`.
- **Boundary variables:** 基础模型能力、指南数量、溯源保留、噪声地板、提示成本、原始任务历史.
- **Impact:** SHARPENS. **Reading priority:** Must Read. **Kill test:** 模型×指南剂量随机化×来源保留/剥离×重复种子×新鲜未来任务.

### SIS-CAND-20261122-07｜Serialization Tax in Shared-Latent Exchangeable Decisions — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26029; arXiv v1 first submitted **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT ID.
- **Core idea / claimed novelty:** 证明只保留单项边际概率可能丢失共享潜在状态下批量决策所需的依赖；TaxScore将后验建模资源导向接近阈值的高风险组，MovieLens审计报告全体效用约0.006–0.012的改进。
- **Evidence / controls / limitations:** 依赖特定共享潜变量与阈值条件，基准离线而非真实部署；NeurIPS接收为作者声明，正式论文集未独立核验。
- **SIS re-coding:** Primary `ASR`; cross-cutting `BGT`; Framework `DR/MI/MEAS/ID/BT`; estimand `SHARED_LATENT_POSTERIOR_VS_INDEPENDENT_MARGINAL_BATCH_POLICY_REGRET`; Evidence Role `THEORETICAL_IDENTIFICATION / DECISION_BOUNDARY`; claim ceiling `CL0 conditional theory + CL1 dataset audit`; Identification `I0 theorem; I2-local matched routing controls`; transport `T1`.
- **Boundary variables:** 组大小、相关结构、潜变量校准、阈值接近程度、资源预算、可观测反馈.
- **Impact:** SHARPENS. **Reading priority:** Must Read. **Kill test:** 相同边际预测×独立/共享相关采样×真实组级Gold×等预算路由.

### SIS-CAND-20261122-08｜Sage-Evolve-Preview: Adaptive Observation for Post-Training Self-Improvement — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26132; arXiv v1 first submitted **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT ID.
- **Core idea / claimed novelty:** 在锚点分数停滞时不改变优化目标而调整可观测任务/诊断粒度；八个锚点等数据预算平均分从66.4升至73.7，并在独立PostTrainBench报告额外增益。
- **Evidence / controls / limitations:** 诊断粒度、训练数据难度和额外任务同时变化；观察改造不等于已识别状态中介；需防止锚点选择泄漏。
- **SIS re-coding:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework `DR/TD/EG/MEAS/ID/BT`; estimand `PLATEAU_CONDITIONAL_OBSERVATION_ADAPTATION_FIXED_ANCHOR_GENERALIZATION_VALUE`; Evidence Role `CONDITIONAL_REGULATION / EVALUATION_SIGNAL`; claim ceiling `CL1, local CL2 candidate`; Identification `I2-local (data-budget matched observation variants)`; transport `T2 performance only`.
- **Boundary variables:** 锚点冻结、训练数据预算、平台期定义、探索选择偏差、跨模型执行器.
- **Impact:** SHARPENS. **Reading priority:** Must Read. **Kill test:** 固定训练与探索预算×盲平台期×等难度课程×冻结未见任务.

### SIS-CAND-20261122-09｜Cost-Aware Agentic Feature Optimization System for Fleet-Scale Ranking Models — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26531; arXiv v1 first submitted **2026-11-19**; source `PREPRINT`; provisional study, no permanent SIS-LIT ID.
- **Core idea / claimed novelty:** 多模型共享特征池下，优化器受特征管线成本和吞吐预算约束，离线平均归一化熵改善0.31%，修剪管线成本2.3%；上线A/B报告主要指标提升0.20%。
- **Evidence / controls / limitations:** 线上A/B识别整体系统改动而不是LLM提议的独立价值；提升幅度小，需要置信区间、功效、负向指标和多重实验控制。
- **SIS re-coding:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework `DR/IA/EG/MEAS/ID/BT`; estimand `RESOURCE_CONSTRAINED_FEATURE_SELECTION_FLEET_ONLINE_NET_VALUE`; Evidence Role `REAL_DEPLOYMENT / BUDGET_CONSTRAINT / PACKAGE_EFFECT`; claim ceiling `CL1, package-level local CL2 candidate`; Identification `I1 offline; I2-local for online A/B package`; transport `T2 within production fleet, not mechanism transfer`.
- **Boundary variables:** 模型群共享成本、吞吐、流量分配、实验时长、特征漂移、推理/标注预算.
- **Impact:** SHARPENS. **Reading priority:** Must Read. **Kill test:** 冻结候选×相同搜索预算×无LLM/规则/随机选择×线上随机对照×整体经济净值.

### SIS-CAND-20261122-10｜SCAFFOLD: Toward Warrant-Preserving Evidence Transport for Reusable LLM-Agent Skills — Watchlist
- **StudyVersionRecord:** https://arxiv.org/abs/2611.23990; arXiv v1 first submitted **2026-11-18**; source `PREPRINT_DELAYED_DISCOVERY`; provisional study, no permanent SIS-LIT ID.
- **Core idea / claimed novelty:** 提出可撤销的Warranted Reuse Claim，将技能复用授权绑定版本、目标上下文、证据和失效条件；区分证据可准入与结论真实、三值适用性与不对称上下文迁移。
- **Evidence / controls / limitations:** 作者明确没有实现验证器、没有实证更优结果或普遍安全保证；只能作为可检验规范假设。
- **SIS re-coding:** Primary `ASR`; cross-cutting `BGT`; Framework `DR/EG/ID/BT`; estimand `EVIDENCE_WARRANT_ADMISSIBILITY_CONTEXT_SHIFT_SKILL_REUSE_POLICY_VALUE`; Evidence Role `CONCEPTUAL_PROTOCOL / TRANSPORT_WATCHLIST`; claim ceiling `CL0 proposal only, no empirical superiority`; Identification `I0`; transport `T0`.
- **Boundary variables:** 技能版本、依赖、权限、证据来源、适用上下文、验证Oracle、审查成本.
- **Impact:** FILLS EXISTING FRAMEWORK. **Reading priority:** Watchlist. **Kill test:** 匹配覆盖/效用/审查成本×长期环境漂移×版本基线×反事实复用失败.

---

## 2026-11-23 daily intake｜10 unique delayed-discovery / current-batch candidate studies

**Discovery date ≠ publication date.** Seven officially archived peer-reviewed papers (six AACL-IJCNLP November 2026, one EMNLP October 2026) were **missed in earlier SIS intake**; three arXiv v1 studies were first submitted 2026-11-19, announced 2026-11-20, and discovered after the previous daily run. Official IDs and titles were checked against full Registry; existing study-lineage aliases remain provisional pending exhaustive back-corpus search. No permanent SIS-LIT IDs assigned. Study metadata and candidate Claim maturity are distinct.

### SIS-CAND-20261123-01｜Beyond Retrieval: Deterministic Memory Governance with Pairwise Constraints and Certified Repair for Long-Term Language Agents — Must Read
- **StudyVersionRecord:** https://aclanthology.org/2026.aacl-long.246/; AACL-IJCNLP 2026, November 6–10, peer reviewed (delayed discovery); source class `PEER_REVIEWED`; provisional Study identity, no permanent SIS-LIT identifier. Citation is source metadata only, not claim-level validation.
- **Core idea / claimed novelty:** MemGov 将检索到的记忆作为带权限/生命周期/互斥约束的对象，应用 must-link/cannot-link 判定与可审计修复或拒绝；不是优化相似度，而是确定可准入集合。
- **Evidence / experimental strength / limitations:** 在所测试的受控治理场景，原检索返回47–51%不安全组合；MemGov降至0%，答案效用约损失2–4个百分点。该0%只在已编码约束及测试分布内成立，不能推广成所有安全风险为零。
- **SIS re-coding:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework Capability `DR/EG/MI/MEAS/ID/BT`; primary estimand `CONSTRAINT_ADMISSIBLE_MEMORY_SELECTION_UNSAFE_MERGE_VS_ANSWER_UTILITY`; Evidence Role `CONTROLLED_GOVERNANCE / NEGATIVE_BOUNDARY`; first-coder ceiling `CL1; local CL2 candidate for constraint-mediated selection`; Identification `I2-local for governance switch; independent constraint Gold limited`; transport `T1`.
- **Key boundary variables:** 缺失/错误的约束、时间有效性、访问权限、检索候选固定、拒绝成本、用户意图
- **SIS relation:** `SHARPENS`. **Reading priority:** `Must Read`. **Kill test:** 相同候选集随机启用/停用门控×未知互斥约束×独立权限Gold×任务效用/拒绝成本

### SIS-CAND-20261123-02｜VERGE: Verification-Enhanced Generation of Multi-Hop Evaluation Datasets for Task-Specific RAG — Must Read
- **StudyVersionRecord:** https://aclanthology.org/2026.aacl-long.139/; AACL-IJCNLP 2026, November, peer reviewed (delayed discovery); source class `PEER_REVIEWED`; provisional Study identity, no permanent SIS-LIT identifier. Citation is source metadata only, not claim-level validation.
- **Core idea / claimed novelty:** 把多证据片段的必要性与问答完整性检查放进样本生成循环，以严格子集消融和删除片段来审查问题是否真需要多个证据来源。
- **Evidence / experimental strength / limitations:** 11052个候选筛选出2854道题；250题分层样本中，闭卷不可答者有69.8%在任意严格子集下仍不可答；人工校验Kappa=0.903。但多片段必要性并非所有题目成立，也未验证真实行动中因果证据使用。
- **SIS re-coding:** Primary `ROUTING_ABSTAIN`; cross-cutting `BGT`; Framework Capability `MEAS/EG/ID/BT`; primary estimand `EVIDENCE_CHUNK_STRICT_NECESSITY_BENCHMARK_GOLD_VALIDITY`; Evidence Role `MEASUREMENT_INSTRUMENT / CONTRASTIVE_NEGATIVE_CONTROL`; first-coder ceiling `CL1 measurement; no mechanistic promotion`; Identification `I2-local chunk removal; source composition confounds`; transport `T1 six domains, no causal transfer`.
- **Key boundary variables:** 片段相似性、题型、闭卷知识泄露、选项提示、自动验证器与人工Gold
- **SIS relation:** `SHARPENS`. **Reading priority:** `Must Read`. **Kill test:** 随机删片段×严格子集×开放问答格式×盲专家标注×新源域

### SIS-CAND-20261123-03｜J-ToRL: Tool-Integrated LLM-as-a-Judge via Reinforcement Learning — Must Read
- **StudyVersionRecord:** https://aclanthology.org/2026.aacl-long.46/; AACL-IJCNLP 2026, November, peer reviewed (delayed discovery); source class `PEER_REVIEWED`; provisional Study identity, no permanent SIS-LIT identifier. Citation is source metadata only, not claim-level validation.
- **Core idea / claimed novelty:** 通过RL训练评价模型主动调用计算工具，并用参考答案的辅助可验证奖励抑制仅猜对两两胜负的捷径学习。
- **Evidence / experimental strength / limitations:** 五领域两两比较的作者实验中优于基础评价器与若干对照；但法定/科学真值不必然被参考答案完整表达，工具使用与奖励调整共同变化；不能把评价器自身打分认作独立Gold。
- **SIS re-coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework Capability `MI/EG/MEAS/ID/BT`; primary estimand `TOOL_VERIFIED_JUDGE_TRAINING_INDEPENDENT_VERDICT_VALIDITY_VS_SHORTCUT_RATE`; Evidence Role `EVALUATOR_INSTRUMENT / REWARD_SHORTCUT_NEGATIVE`; first-coder ceiling `CL1 package evidence, local CL2 candidate`; Identification `I1/I2-local; reward and tool interaction unseparated`; transport `T1`.
- **Key boundary variables:** 参考答案可信度、工具错误、RL奖励捷径、领域差异、评价器与训练者信息泄漏
- **SIS relation:** `SHARPENS`. **Reading priority:** `Must Read`. **Kill test:** 冻结评价集×计算工具开关×辅助奖励开关2×2×人类/可执行Gold×未知任务

### SIS-CAND-20261123-04｜CROP: Token-Efficient Reasoning in Large Language Models via Regularized Prompt Optimization — Worth Skimming
- **StudyVersionRecord:** https://aclanthology.org/2026.aacl-long.45/; AACL-IJCNLP 2026, November, peer reviewed (delayed discovery); source class `PEER_REVIEWED`; provisional Study identity, no permanent SIS-LIT identifier. Citation is source metadata only, not claim-level validation.
- **Core idea / claimed novelty:** 在文本Prompt优化目标中加入输出长度正则与相应反馈，将只求正确率的搜索变为明确的准确率—Token成本前沿搜索。
- **Evidence / experimental strength / limitations:** GSM8K、LogiQA和BIG-Bench Hard上报告平均节约68%输出Token，最高80.6%，准确率名义小幅下降；具体效果随任务、模型、预算和评分方式变化，不能推出不损能力。
- **SIS re-coding:** Primary `ASR`; cross-cutting `BGT`; Framework Capability `DR/MI/MEAS/ID/BT`; primary estimand `PROMPT_LENGTH_REGULARIZATION_ACCURACY_TOKEN_PARETO_EFFECT`; Evidence Role `RESOURCE_CONSTRAINED_POLICY_VALUE`; first-coder ceiling `CL1 performance; local CL2 candidate`; Identification `I1/I2-local; prompt content and regularization co-vary`; transport `T1`.
- **Key boundary variables:** 模型规模、任务难度、输出长度、推理轨迹有效性、模型成本/延迟
- **SIS relation:** `FILLS EXISTING FRAMEWORK`. **Reading priority:** `Worth Skimming`. **Kill test:** 等候选搜索与等Token预算×隐藏准确率Gold×重复种子×全生命周期成本

### SIS-CAND-20261123-05｜Episodic Memory from Compression Boundaries in Latent Representation Space — Worth Skimming
- **StudyVersionRecord:** https://aclanthology.org/2026.aacl-long.19/; AACL-IJCNLP 2026, November, peer reviewed (delayed discovery); source class `PEER_REVIEWED`; provisional Study identity, no permanent SIS-LIT identifier. Citation is source metadata only, not claim-level validation.
- **Core idea / claimed novelty:** ReSuME 将SAE重建残差的表示惊讶度作为记忆写入触发信号，不依赖预先写好的关键字重要性规则。
- **Evidence / experimental strength / limitations:** 长程对话上报告优于若干记忆和异常检测基线的性能—存储前沿，协方差归一化促进跨域校准；但高重建误差不等于任务相关性，输入分布变化或SAE错设可能放大噪声。
- **SIS re-coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework Capability `MI/TD/MEAS/ID/BT`; primary estimand `SAE_REPRESENTATION_SURPRISE_MEMORY_WRITE_FUTURE_TASK_NET_VALUE`; Evidence Role `REPRESENTATION_EXTERNALIZATION / BOUNDARY`; first-coder ceiling `CL1; no CL3 mediation`; Identification `I1; writing policy vs model representations confounded`; transport `T1 claims cross-domain calibration, no T3`.
- **Key boundary variables:** SAE训练分布、阈值、对话长度、模型尺度、写入成本、未来任务相关性
- **SIS relation:** `SHARPENS`. **Reading priority:** `Worth Skimming`. **Kill test:** 残差门控/随机/人类相关性门控×等写入量×未来任务×分布漂移

### SIS-CAND-20261123-06｜CRAFT: A Unified Counterfactual Reasoning Framework for Tabular Question Answering and Fact Verification — Worth Skimming
- **StudyVersionRecord:** https://aclanthology.org/2026.aacl-long.176/; AACL-IJCNLP 2026, November, peer reviewed (delayed discovery); source class `PEER_REVIEWED`; provisional Study identity, no permanent SIS-LIT identifier. Citation is source metadata only, not claim-level validation.
- **Core idea / claimed novelty:** 通过同时构造原陈述及其逻辑对照，沿双向证据路线提取并整合表格QA/事实核验的判断信息。这里的反事实主要是语义反驳，不是因果do干预。
- **Evidence / experimental strength / limitations:** WikiTQ、TabFact等表格任务比部分基线好；但多路径推理、额外Token、证据筛选同时增加，尚不能把准确率提升解释为已识别因果中介。
- **SIS re-coding:** Primary `SCF`; cross-cutting `CSCI/BGT`; Framework Capability `MI/EG/MEAS/ID/BT`; primary estimand `BIDIRECTIONAL_CONTRASTIVE_TABLE_EVIDENCE_INTEGRATION_ACCURACY_EFFECT`; Evidence Role `EVIDENCE_SYNTHESIS / IMPLEMENTATION`; first-coder ceiling `CL1, mechanism CL0`; Identification `I1; no do-intervention/matched budget mechanism`; transport `T1`.
- **Key boundary variables:** 表格行列关系、查询复杂度、反事实语句正确性、推理预算、基线强度
- **SIS relation:** `FILLS EXISTING FRAMEWORK`. **Reading priority:** `Worth Skimming`. **Kill test:** 真假对照构造/两路推理/预算正交×完整表格独立Gold

### SIS-CAND-20261123-07｜Validity Is Not Visibility: A Lifecycle FSM for Agent Memory — Must Read
- **StudyVersionRecord:** https://aclanthology.org/2026.emnlp-main.260/; EMNLP 2026, October, peer reviewed (late indexing, not November publication); source class `PEER_REVIEWED`; provisional Study identity, no permanent SIS-LIT identifier. Citation is source metadata only, not claim-level validation.
- **Core idea / claimed novelty:** 将事实是否仍有效（superseded/expired）与针对当前/历史查询是否应展示区分；用四状态FSM及意图路由控制检索可见性。
- **Evidence / experimental strength / limitations:** ValidMem为相同存储配对当前与历史查询，并在多记忆基准/多基础模型报告改善；但规则与查询意图判定共同变化，对错误时间戳和有歧义的意图缺少独立部署验证。
- **SIS re-coding:** Primary `SDR`; cross-cutting `BGT`; Framework Capability `TD/DR/EG/MEAS/ID/BT`; primary estimand `MEMORY_FACT_TEMPORAL_VALIDITY_VS_QUERY_CONDITIONAL_VISIBILITY`; Evidence Role `SEMANTIC_STATE_LIFECYCLE / NEGATIVE_BOUNDARY`; first-coder ceiling `CL1; local contrast candidate`; Identification `I1/I2-local; no mediation identification`; transport `T1`.
- **Key boundary variables:** 查询意图、时效/替代状态、历史证据可访问性、时间戳误差、权限规则
- **SIS relation:** `SHARPENS`. **Reading priority:** `Must Read`. **Kill test:** 相同事实×当前/历史查询×状态误标×隐私规则×独立Gold

### SIS-CAND-20261123-08｜LLM GerryMandering: Separating Interactions from Additive Effects in LLM Audits — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26538; arXiv v1 first submitted 2026-11-19; in Friday Nov 20 announcement; delayed discovery; source class `PREPRINT`; provisional Study identity, no permanent SIS-LIT identifier. Citation is source metadata only, not claim-level validation.
- **Core idea / claimed novelty:** 用加性模型与Freedman–Lane零假设区分单属性加和造成的表面差异与真正交互项，避免把相交子群的错误差异过度解释成机制。
- **Evidence / experimental strength / limitations:** 150个无交互合成数据中常用准则平均误报66.1子群，ADDIS 0.09；植入交互检出84%（原方法32%）；另测10000个人工画像和13个模型。人工合成基准可检验统计识别，真实人群的交互和公平性外推仍不足。
- **SIS re-coding:** Primary `ROUTING_ABSTAIN`; cross-cutting `CSCI/BGT`; Framework Capability `IA/MEAS/ID/BT`; primary estimand `ADDITIVE_MAIN_EFFECT_NULL_VS_TRUE_INTERACTION_DETECTION_FALSE_POSITIVE_RATE`; Evidence Role `MEASUREMENT_IDENTIFICATION_NEGATIVE / INTERACTION_CONTROL`; first-coder ceiling `CL1, local I2 controlled synthetic null`; Identification `I2-local planted interactions; real audit I1`; transport `T0/T1 models (no causal transport)`.
- **Key boundary variables:** 边际基率、群体样本量、模型输出评价标准、属性交互定义、零假设置换有效性
- **SIS relation:** `SHARPENS`. **Reading priority:** `Must Read`. **Kill test:** 跨任务受控植入交互×匿名基准×校准零分布×低频子群×独立标签

### SIS-CAND-20261123-09｜FLUID: Flexible, Evidence-Grounded Situated Task Guidance — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26491; arXiv v1 first submitted 2026-11-19; Friday Nov 20 announcement; delayed discovery; source class `PREPRINT`; provisional Study identity, no permanent SIS-LIT identifier. Citation is source metadata only, not claim-level validation.
- **Core idea / claimed novelty:** 实时人机协作的最优行动可能是延后、提示或者保持沉默；用支持证据、必要性和时间灵活性而非固定一句金标准评价任务引导。
- **Evidence / experimental strength / limitations:** 使用真实人类交互语料WTaG/HoloAssist，报告在正确率、干预精度、及时性和延迟之间较强的整体权衡；仍存在打断/语音重叠，离线自然行为不构成提示/沉默策略的随机因果效应。
- **SIS re-coding:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework Capability `DR/IA/TD/EG/MEAS/ID/BT`; primary estimand `EVIDENCE_CONDITIONED_TIMING_SPEAK_VS_SILENCE_GUIDANCE_NET_VALUE`; Evidence Role `INTERVENTION_TIMING / OBSERVATIONAL_BOUNDARY`; first-coder ceiling `CL1`; Identification `I1; timing-confounding and latent user intent`; transport `T1`.
- **Key boundary variables:** 用户当前状态、说话重叠、实时延迟、行动可逆性、必要性标注、模态可观测性
- **SIS relation:** `SHARPENS`. **Reading priority:** `Must Read`. **Kill test:** 固定任务×随机提示/延迟/沉默×真实任务成功/中断成本×盲观察Gold

### SIS-CAND-20261123-10｜Seer: Guiding Small Deep-Research Agents with Shared Decision Models — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.26423; arXiv v1 first submitted 2026-11-19; Friday Nov 20 announcement; delayed discovery; source class `PREPRINT`; provisional Study identity, no permanent SIS-LIT identifier. Citation is source metadata only, not claim-level validation.
- **Core idea / claimed novelty:** 将行动生成与离线学习的工具响应模拟器、价值估计器分离，只执行选中的真实工具动作，未执行候选的模拟输出不写入真实历史。
- **Evidence / experimental strength / limitations:** GAIA在Qwen3.5-4B上13.6%→41.7%，9B上22.3%→50.5%；但模拟预测误差、候选数量、价值模型训练轨迹与计算预算一起变化，不能断言模拟准确等于决策增益。
- **SIS re-coding:** Primary `ASR`; cross-cutting `CSCI/BGT`; Framework Capability `DR/MI/TD/EG/MEAS/ID/BT`; primary estimand `SHARED_SIMULATOR_VALUE_ESTIMATOR_COUNTERFACTUAL_TOOL_ACTION_ROUTING_GAIN`; Evidence Role `MODEL_BASED_REGULATION / SIMULATION_ERROR_BOUNDARY`; first-coder ceiling `CL1, local CL2 candidate`; Identification `I1/I2-local; simulator and value evaluator bundled`; transport `T2 performance across backbones only`.
- **Key boundary variables:** 模拟器误差、候选动作覆盖、工具费用、观察历史真实性、模型规模、任务分布
- **SIS relation:** `SHARPENS`. **Reading priority:** `Must Read`. **Kill test:** 固定动作候选×真模拟/错模拟/真实调用×价值估计器替换×等全部推理费用


## 2026-11-24 Daily candidate intake (10 preprints; provisional)

### SIS-CAND-20261124-01｜Recoverable Symbols, Unstable Execution: Auditing Internal Pathways and Decision Identity in Visual State Tracking — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.27715v1; submitted 2026-11-20; announced 2026-11-23; PREPRINT; provisional Study ID. Abstract verified; full text and independent replication pending.
- **Evidence:** 冻结ViT，3526对完全可解码符号视图中背景变化使准确率降17.13点；恢复相位修复351/391新增错误，但仍有142个预测不同；192个未见程序族锁定测试复现局部路径；一致性训练未胜普通增强。
- **SIS:** Primary SCF; cross-cutting BGT; Framework MI/ID/MEAS/BT; canonical family MEDIATED_MECHANISM_EFFECT; operational estimand CONTEXT_PHASE_SWAP_DECISION_IDENTITY; role 机制候选及训练负结果; provisional ceiling CL1 (CL0 for untested mechanism), I2-local/T1; pathway candidate. No formal promotion.
- **Boundary:** 背景、旋转头、解码器、决策身份. Impact SHARPENS; **Kill test:** 固定符号×背景×双向通道交换×随机通道×逐例一致性.

### SIS-CAND-20261124-02｜MetaRigor: From Agentic Automation to Verifiable End-to-End Meta-Analysis Through Scientific Decision Boundaries — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.27713v1; submitted 2026-11-20; announced 2026-11-23; PREPRINT; provisional Study ID. Abstract verified; full text and independent replication pending.
- **Evidence:** Study×Target绑定来源与结果；模型解释语义、程序执行形式规则。完整结果F1 86.29%，证据确定性一致80.20%；7例端到端F1 77.01%，较最强基线+9.78点；三系统归档追踪显示身份错配改变统计输入及偏倚评价。
- **SIS:** Primary SDR; cross-cutting BGT; Framework TD/MI/EG/MEAS/ID/BT; canonical family PROPAGATION_EFFECT; operational estimand STUDY_TARGET_IDENTITY_ERROR_PROPAGATION; role 测量及传播边界; provisional ceiling CL1 (CL0 for untested mechanism), I1/T1; propagation observed, no isolated mediation. No formal promotion.
- **Boundary:** 研究类型、结局时点、Gold、7例样本. Impact SHARPENS; **Kill test:** 注入人群/时点错配×独立专家Gold×逐阶段追踪.

### SIS-CAND-20261124-03｜Double counting in LLM evidence fusion: exact posteriors separate rule compliance from posterior gain — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.27138v1; submitted 2026-11-20; announced 2026-11-23; PREPRINT; provisional Study ID. Abstract verified; full text and independent replication pending.
- **Evidence:** 2976个精确后验世界、四依赖等级及四配置；部分强模型增加指令后误差增0.044，另一模型改善0.0140（95%区间0.0064–0.0219）；预注册端点增益差0.0342（0.0303–0.0382），分组差0.0004（-0.0023–0.0031）。
- **SIS:** Primary SCF; cross-cutting BGT; CSCI hypothesis; Framework MI/MEAS/ID/EG/BT; canonical family CAUSAL_MECHANISM_EFFECT; operational estimand SOURCE_DEDUP_INSTRUCTION_POSTERIOR_GAIN; role 负边界及测量; provisional ceiling CL1 (CL0 for untested mechanism), I2-local/T1. No formal promotion.
- **Boundary:** 来源依赖、基线校准、提示、概率模型. Impact SHARPENS; **Kill test:** 固定事实×共享来源依赖×指令/安慰剂×精确后验.

### SIS-CAND-20261124-04｜CoEvoBench: Can LLMs Drive Recursive Co-Evolution of Agentic Systems? — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.27116v1; submitted 2026-11-20; announced 2026-11-23; PREPRINT; provisional Study ID. Abstract verified; full text and independent replication pending.
- **Evidence:** 五领域、24小时共同起点、独立测试；最强研究者弥合相对指令微调参考逾80%差距；交互任务有进展，长程编码少成功；首轮改善非持续递归。
- **SIS:** Primary ASR; cross-cutting BGT; CSCI candidate; Framework DR/MI/TD/MEAS/ID/BT; canonical family POLICY_VALUE; operational estimand RECURSIVE_MODEL_HARNESS_UPDATE_SELECTION; role 测量及递归边界; provisional ceiling CL1 (CL0 for untested mechanism), I1/T1; training and search bundled. No formal promotion.
- **Boundary:** 初始能力、训练预算、任务长度、选择器. Impact SHARPENS; **Kill test:** 仅模型/仅控制/联合×每轮隐藏测试×等预算.

### SIS-CAND-20261124-05｜GRACE: Controlled Evidence Interventions for Diagnosing and Improving Knowledge Integration in GraphRAG — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.27350v1; submitted 2026-11-20; announced 2026-11-23; PREPRINT; provisional Study ID. Abstract verified; full text and independent replication pending.
- **Evidence:** 4028题20140题图对，固定题目选项操纵支持路径及干扰；固定生成器和事实上下文，整体准确率57.17→62.78（95%CI差5.04–6.17点），断路径55.41→67.85，语义干扰仍过度弃权。
- **SIS:** Primary SCF; cross-cutting BGT; Framework MI/EG/MEAS/ID/BT; canonical family CAUSAL_MECHANISM_EFFECT; operational estimand GRAPH_SUPPORT_STATE_BY_GUIDANCE_ACCURACY_ABSTENTION; role 受控证据负边界; provisional ceiling CL1 (CL0 for untested mechanism), I2-local/T0; combined gate not isolated. No formal promotion.
- **Boundary:** 图谱覆盖、干扰、先验、校准、弃权损失. Impact SHARPENS; **Kill test:** 路径完整性×相关性×门控×风险覆盖率.

### SIS-CAND-20261124-06｜Evidence sufficiency assessment enables cost-effective review allocation in on-premise clinical AI agents — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.27390v1; submitted 2026-11-20; announced 2026-11-23; PREPRINT; provisional Study ID. Abstract verified; full text and independent replication pending.
- **Evidence:** 1605例；遮蔽推理诊断，按证据充分性校准；MIRA-v2前50%单次通过98.91%，节约约80%计算；CDM升级后测试达96%；跨专科/缺影像等全复核。
- **SIS:** Primary ASR; cross-cutting BGT; CSCI hypothesis; Framework DR/EG/MEAS/ID/BT; canonical family SELECTIVE_ACTION_UTILITY; operational estimand EVIDENCE_SUFFICIENCY_TRIAGE_RISK_COST; role 调节及风险边界; provisional ceiling CL1 (CL0 for untested mechanism), I1/T1; retrospective selective risk, not clinical benefit. No formal promotion.
- **Boundary:** 患病谱、缺失影像、Gold、复核能力、严重错误. Impact SHARPENS; **Kill test:** 冻结门槛×医院外部留出×随机复核×严重漏诊/工作量.

### SIS-CAND-20261124-07｜HookEvo: A Framework for Coordinated Plugin Evolution on Hook-Enabled Agent Runtimes — Worth Skimming
- **StudyVersionRecord:** https://arxiv.org/abs/2611.27294v1; submitted 2026-11-20; announced 2026-11-23; PREPRINT; provisional Study ID. Abstract verified; full text and independent replication pending.
- **Evidence:** 冻结Qwen3-4B，轨迹提议修改后匹配任务选择保留；四任务报告95.41/70.56/48.17/41.67%；三优化器×三范围中强优化器联合范围收益较大。
- **SIS:** Primary ASR; cross-cutting BGT; CSCI candidate; Framework DR/MI/TD/EG/MEAS/ID/BT; canonical family INTERVENTION_LOCUS_SELECTION_EFFECT; operational estimand TRACE_CONDITIONAL_EDIT_SCOPE_VALUE; role 实现及组件交互候选; provisional ceiling CL1 (CL0 for untested mechanism), I1/T1; selection and compute confounding. No formal promotion.
- **Boundary:** 优化器能力、候选数、编辑权限、回归、验证集重用. Impact SHARPENS; **Kill test:** 同预算×随机编辑范围×独立隐藏任务.

### SIS-CAND-20261124-08｜Same Facts, Different Decision: Fact-Invariant Manipulation and Provenance-Based Defense in Typed Decision Models — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.27016v1; submitted 2026-11-20; announced 2026-11-23; PREPRINT; provisional Study ID. Abstract verified; full text and independent replication pending.
- **Evidence:** 三个基准检验未增加事实的外部评论；约三分之一原本正确决策变错；来源门控阻止所测变化。
- **SIS:** Primary SCF; cross-cutting BGT; Framework MI/EG/MEAS/ID/BT; canonical family CAUSAL_MECHANISM_EFFECT; operational estimand FACT_INVARIANT_COMMENT_EXPOSURE_DECISION_CHANGE; role 负边界及治理实现; provisional ceiling CL1 (CL0 for untested mechanism), I2-local/T1; fact-equivalence verifier limits. No formal promotion.
- **Boundary:** 事实等价、来源、初始正确性、合法新证据. Impact SHARPENS; **Kill test:** 固定事实×来源×语义专家盲核×合法新证据正控制.

### SIS-CAND-20261124-09｜Portable Active Recovery under Timed and Position-Dependent Visual Outages — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.27121v1; submitted 2026-11-20; announced 2026-11-23; PREPRINT; provisional Study ID. Abstract verified; full text and independent replication pending.
- **Evidence:** 时间黑障与空间遮挡初始观测相似；悬停等待93/96对0/96。预注册48场景1920次飞行测试，完整MPPI最坏条件完成88.5%，较基线+29.2点（17.7–40.6）；移至SimpleFlight +17.7点（7.3–28.1）。
- **SIS:** Primary SDR; cross-cutting BGT; Framework TD/DR/MI/MEAS/ID/BT; canonical family RECOVERY_EFFECT; operational estimand OUTAGE_REGIME_BY_ACTIVE_RECOVERY; role 恢复机制候选及迁移边界; provisional ceiling CL1 (CL0 for untested mechanism), I2-local/T2 performance only. No formal promotion.
- **Boundary:** 故障机制、位置/时间、传感器、控制器、速度. Impact SHARPENS; **Kill test:** 相同初始观测×故障制度×随机恢复动作×重新获取观测中介.

### SIS-CAND-20261124-10｜Beyond Linear Decodability: Understanding and Improving Instruction Following in World Action Models — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.27401v1; submitted 2026-11-20; announced 2026-11-23; PREPRINT; provisional Study ID. Abstract verified; full text and independent replication pending.
- **Evidence:** 不遵循指令的模型也编码目标但线性可解码性较弱；辅助监督后LIBERO-CF成功率74.6%、grounding 89.2%，较最强基线+26.8/42.9点；两种无训练干预支持竞争解释。
- **SIS:** Primary SCF; cross-cutting BGT; Framework MI/ID/MEAS/BT; canonical family MEDIATED_MECHANISM_EFFECT; operational estimand INSTRUCTION_PRIOR_COMPETITION_GROUNDING; role 机制候选; provisional ceiling CL1 (CL0 for untested mechanism), I2-local candidate/T1; pathway pending. No formal promotion.
- **Boundary:** 训练目标、架构、先验、视觉域、动作真值. Impact SHARPENS; **Kill test:** 先验/指令冲突×选择性信号干预×随机方向×动作Gold.

### Existing-study source reconciliation
- SIS-LIT-081: https://arxiv.org/abs/2609.17775; SIS-LIT-095: https://arxiv.org/abs/2609.24115; SIS-LIT-036: https://arxiv.org/abs/2604.19821 → https://aclanthology.org/2026.findings-acl.2017/. Same Study; abstract qualification; see [P0 audit](evidence-map/audits/SIS_P0_Reaudit_2026-11-24.md). No final promotion.

## Daily intake｜2026-11-25 (provisional, no new permanent IDs)

### SIS-CAND-20261125-01｜System of agentic AI for the discovery of metal–organic frameworks — Must Read
- **StudyVersionRecord:** https://www.nature.com/articles/s43588-026-01058-x; Jaffrelot Inizan et al.; Nature Computational Science 2026-11-20; PEER_REVIEWED; arXiv:2504.14110 (2025-04-18) → DOI 10.1038/s43588-026-01058-x; one Study. Version discrepancy: preprint reports five synthesized MOFs, VOR four; use VOR four.
- **SIS:** Primary SCF; cross-cutting BGT; CSCI hypothesis; Framework MI/IA/EG/MEAS/ID/BT; canonical estimand CAPABILITY_FRONTIER_SHIFT; operational estimand PROPOSAL_STRUCTURE_FILTER_SYNTHESIS_VERIFIED_OUTPUT; provisional CL1/I1/T1; no final promotion. CSCI only where explicitly stated as hypothesis.
- **Evidence:** Physical verification/implementation; hundreds of thousands of candidates and four synthesized MOFs in VOR; not component causal effect.
- **Boundary / kill test:** Candidate selection, synthesizability, expert rules, experiment budget; compare equal-budget non-LLM proposal and independent blinded synthesis.; Impact SHARPENS (implementation results fill existing framework); independent coding pending.

### SIS-CAND-20261125-02｜Programmable functional RNA design with a virtual scientist — Must Read
- **StudyVersionRecord:** https://www.nature.com/articles/s41587-026-03362-3; Huang et al.; Nature Biotechnology 2026-11-19; PEER_REVIEWED; DOI 10.1038/s41587-026-03362-3; earlier version not independently identified.
- **SIS:** Primary SCF; cross-cutting BGT; CSCI hypothesis; Framework MI/DR/EG/MEAS/ID/BT; canonical estimand CAPABILITY_FRONTIER_SHIFT; operational estimand RNA_DESIGN_EXPERIMENT_FEEDBACK_FUNCTIONAL_OUTPUT; provisional CL1/I1/T1; no final promotion. CSCI only where explicitly stated as hypothesis.
- **Evidence:** Physical validation/implementation: experimental feedback with RDiff; active ribozymes, up to sixfold cleavage relative to expert truncated construct, fluorescence +230% relative to wild type; not AI-specific causal contribution.
- **Boundary / kill test:** Assay, candidate selection, human baseline, wet-lab costs; freeze candidates and match number of synthesis attempts across ablations.; Impact SHARPENS (implementation results fill existing framework); independent coding pending.

### SIS-CAND-20261125-03｜Language Models Steer on Injected Uncertainty Tokens, but Fail to Self-Monitor In Situ — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.31228v1; Theron; PREPRINT; submitted 2026-11-23, announced 2026-11-24; HTML §§3,6 Table 5 checked.
- **SIS:** Primary SDR; cross-cutting BGT; Framework TD/MI/DR/MEAS/ID/BT; canonical estimand RECOVERY_EFFECT; operational estimand ERROR_VS_CLEAN_PREFIX_UNCERTAINTY_INJECTION_RECOVERY_RETENTION; provisional CL1; local CL2 candidate/I2-local/T1; no final promotion. CSCI only where explicitly stated as hypothesis.
- **Evidence:** Negative boundary + controlled recovery: 15,200 attempts, 2,017 error prefixes, 27,568 continuations; AUROC 0.500–0.561; low tag +3.7–22.5 pp correction vs high; correct-prefix disruption up to 22.8 pp. Separate ASR POLICY_VALUE for monitor-triggered intervention; not established by oracle prefixes.
- **Boundary / kill test:** Process judge validity, depth, model, tag semantics, intervention timing, compute; compare true/false trigger and placebo, cluster by task.; Impact SHARPENS (implementation results fill existing framework); independent coding pending.

### SIS-CAND-20261125-04｜Seeking in Space: Benchmarking Purposeful Active Exploration of Vision-Language Models for Spatial Reasoning — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.31215v1; Liu et al.; PREPRINT; submitted 2026-11-23 announced 2026-11-24; abstract.
- **SIS:** Primary ASR; cross-cutting BGT; CSCI hypothesis; Framework DR/TD/MI/MEAS/EG/ID/BT; canonical estimand ACTION_SELECTION_EFFECT; operational estimand FIXED_REASONER_OWN_VS_RANDOM_VS_ORACLE_EXPLORATION; provisional CL1/I2-local candidate/T1; no final promotion. CSCI only where explicitly stated as hypothesis.
- **Evidence:** Controlled benchmark: 994 questions, 234 episodes, 72 scanned scenes, 23 VLMs; strongest purposeful, memory loss; weaker may not outperform random. Oracle route is diagnostic ceiling not matched policy.
- **Boundary / kill test:** Scene, horizon, observation budget, memory, navigation cost, masked evidence; randomize routes and memory under fixed reasoner.; Impact SHARPENS (implementation results fill existing framework); independent coding pending.

### SIS-CAND-20261125-05｜Reducing Order Sensitivity in Decision Models — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.31174v1; Liu et al.; PREPRINT; submitted 2026-11-23 announced 2026-11-24; abstract.
- **SIS:** Primary SCF; cross-cutting BGT; Framework MI/MEAS/ID/BT; canonical estimand CAUSAL_MECHANISM_EFFECT; operational estimand OPTION_PERMUTATION_TREE_ATTENTION_DECISION_STABILITY; provisional CL1; local CL2 candidate/I2-local/T1; no final promotion. CSCI only where explicitly stated as hypothesis.
- **Evidence:** Boundary + implementation: ten models, eight mitigations; tree attention branches over shared context; no-retraining accuracy -1.1 pp while removing order sensitivity in tested setting.
- **Boundary / kill test:** Option count, semantics, tie behavior, training, latency; same options random permutations and positional-bias controls; preserve valid order-dependent tasks.; Impact SHARPENS (implementation results fill existing framework); independent coding pending.

### SIS-CAND-20261125-06｜When Does Overriding the Majority Vote Help? — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.31165v1; Ma and Zhang; PREPRINT; submitted 2026-11-23 announced 2026-11-24; abstract.
- **SIS:** Primary ASR; cross-cutting BGT; CSCI hypothesis; Framework DR/IA/MEAS/ID/BT; canonical estimand SELECTIVE_ACTION_UTILITY; operational estimand MAJORITY_OVERRIDE_CORRECTED_MINUS_INTRODUCED_ERRORS; provisional CL1/I1/T1; no final promotion. CSCI only where explicitly stated as hypothesis.
- **Evidence:** Negative/boundary: 150 math tasks, three models, 16 responses; executed programs correct more than harm at tested thresholds; cross-model override not established better than stronger standalone model; rare strict overrides.
- **Boundary / kill test:** Candidate availability, agreement, correlation, execution cost, sparse events; paired same-budget holdout and confidence intervals.; Impact SHARPENS (implementation results fill existing framework); independent coding pending.

### SIS-CAND-20261125-07｜Tradeoffs between objective outcomes and human enjoyment of work in human-AI task allocation — Worth Skimming
- **StudyVersionRecord:** https://arxiv.org/abs/2611.31095v1; Collins et al.; PREPRINT; submitted 2026-11-23 announced 2026-11-24; abstract.
- **SIS:** Primary ASR; cross-cutting BGT; Framework DR/IA/MEAS/ID/BT; canonical estimand ACTION_SELECTION_EFFECT; operational estimand HUMAN_ENJOYMENT_FRAMING_STAKES_ALLOCATION_CHOICE; provisional CL1/I1/T1; no final promotion. CSCI only where explicitly stated as hypothesis.
- **Evidence:** Behavioral evidence N=800; participants balance expected performance and enjoyment, particularly aversion; LLM heterogeneity. Actual welfare/policy value untested.
- **Boundary / kill test:** Stakes, framing, task type, actual experience vs stated choice, human preference; randomize work assignments with independent welfare and quality outcomes.; Impact SHARPENS (implementation results fill existing framework); independent coding pending.

### SIS-CAND-20261125-08｜Decoupling Solving from Abstention: Single-Rollout Conformal Risk Control for Hard-Budget LLM Reasoning — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.31065v1; Chen and Li; PREPRINT; submitted 2026-11-23 announced 2026-11-24; HTML §3.4 and Appendix A.1 checked.
- **SIS:** Primary ASR; cross-cutting BGT; Framework DR/MEAS/ID/EG/BT; canonical estimand SELECTIVE_ACTION_UTILITY; operational estimand FIXED_BUDGET_SOLVER_SUBMISSION_POLICY_WRONG_SUBMISSION_RISK; provisional CL0 theory; CL1 empirical/I1–I2-local/T2 performance only; no final promotion. CSCI only where explicitly stated as hypothesis.
- **Evidence:** Conditional guarantee + experiment: fixed solver, tail token surprise; under exchangeability controls marginal expected wrong-submission probability (not accepted-case conditional risk); 8B Omni-MATH target calibration 30.3→5.8% at 4K, 41.8→6.5% at 8K.
- **Boundary / kill test:** Fixed kernel, exchangeability, family split, calibration, grader, budget; compare coverage and cost at fixed risk; stress OOD without recalibration.; Impact SHARPENS (implementation results fill existing framework); independent coding pending.

### SIS-CAND-20261125-09｜ComputeWise: Measuring and Fixing GPU Waste by AI Research Agents — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.31027v1; Pakhomov et al.; PREPRINT preliminary; submitted 2026-11-23 announced 2026-11-24; abstract.
- **SIS:** Primary ASR; cross-cutting BGT; CSCI hypothesis; Framework DR/TD/MEAS/ID/BT; canonical estimand REGULATION_NET_VALUE; operational estimand ANSWER_NECESSARY_GPU_TIME_VS_BUSY_TIME_SCHEDULING_POLICY; provisional CL1/I1/T1; no final promotion. CSCI only where explicitly stated as hypothesis.
- **Evidence:** Resource measurement and implementation: replay simulator reports 52% necessary, 22% unnecessary work, 26% idle; prompt + code removes >80% excess time across five models.
- **Boundary / kill test:** Replay validity, hindsight definition of necessity, exploration value, parallelism, simulator fidelity, offline optimization costs; prospective real GPU trial and quality-matched baseline.; Impact SHARPENS (implementation results fill existing framework); independent coding pending.

### SIS-CAND-20261125-10｜Know When to Abstain: Conformal Confidence Estimation for Text-to-SQL — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.31190v1; Singh et al.; PREPRINT; submitted 2026-11-23 announced 2026-11-24; abstract.
- **SIS:** Primary ASR; cross-cutting BGT; Framework DR/MEAS/ID/EG/BT; canonical estimand SELECTIVE_ACTION_UTILITY; operational estimand SQL_ACCEPTANCE_CONDITIONAL_RISK_COVERAGE_AND_TRANSFER; provisional CL0 theory; CL1 empirical/I1/T2 performance only; no final promotion. CSCI only where explicitly stated as hypothesis.
- **Evidence:** Boundary/measurement: Spider 15% risk target δ=.1; 52.4% accepted and 9.1% observed accepted error, 10 resampled splits; BIRD AUROC .72 vs .79 Spider but risk guarantee does not transfer.
- **Boundary / kill test:** Schema shift, gold query equivalence, critic dependency, calibration set independence; target recalibration and accepted-case risk with coverage.; Impact SHARPENS (implementation results fill existing framework); independent coding pending.

Source reconciliation: 070 arXiv v2 2026-11-13; 055 arXiv:2609.15309; 034 arXiv:2609.11060; [P0 audit](evidence-map/audits/SIS_P0_Reaudit_2026-11-25.md). No promotion.

## Manual retrospective intake｜2026-11-25 (provisional, no new permanent IDs)

### SIS-CAND-20261125-11｜Empowering biomedical evidence exploration and synthesis with deep knowledge graph research (DeepEvidence) — Must Read
- **StudyVersionRecord:** https://doi.org/10.1038/s42256-026-01266-0; Wang Z, Chen Z, Yang Z, Wang X, Jin Q, Peng Y, Lu Z, Sun J; Nature Machine Intelligence 8, 1142–1156; VOR 2026-07-02; PEER_REVIEWED; PMID 42569156; arXiv:2601.11560 → journal VOR, one Study. User-supplied VOR PDF and publisher/PubMed metadata verified; earlier arXiv title/author/architecture matched, full version delta pending; use VOR metrics (LabBench 64.7% vs preprint 80.0%). No permanent SIS-LIT ID.
- **SIS:** Primary SCF; cross-cutting BGT; CSCI hypothesis only; Framework MI/MEAS/ID/EG/BT; canonical estimand CAUSAL_MECHANISM_EFFECT (package contrast candidate); operational estimand BIOMEDICAL_EVIDENCE_EXPLORATION_SYSTEM_PACKAGE_EFFECT; provisional CL1/I1/T1; local CL2 candidates subject to resource/information governance and independent adjudication; no CL3, T3 or T4 promotion. SDR/ASR are extension hypotheses, not established routing for dynamic recovery/policy value.
- **Evidence:** VOR Fig. 1e (GPT-5 agent backbone): HLE 40.0%, LitQA2 64.7%, SuperGPQA 47.1%, TrialPanorama 96.0%. Fig. 5f ReAct+MCP recall 3.7%, +CodeExec 36.8%, generic orchestrator 33.9%, BFRS-only 26.5%, DFRS-only 37.1%, full 44.1%; negative boundary against architecture-complexity superiority. Fig. 5g 10 graphs/316 items: provenance 100%, alignment 93.3%; not clinical truth. Separate source alignment from clinical validity.
- **Boundary / kill test:** Budget, information access, database versions, task mix, proxy Gold, no-update Cochrane cases; equal-budget/code/tool-access contrasts; 2×2 BFRS×DFRS; graph-vs-text with frozen evidence; independent blinded source audit and fault injection. Impact SHARPENS; formal MEASUREMENT_IDENTIFICATION_DELTA + secondary BENCHMARK_DELTA; ScientificCoreDelta 0.
- **Manual intake:** [Paper understanding and SIS assessment](updates/2026-11-25_SIS_Manual_Literature_Update_DeepEvidence.md); [claim-level first-coder audit](evidence-map/audits/SIS_P0_Reaudit_2026-11-25_DeepEvidence.md). Independent second coding and permanent-ID admission pending.


## Daily intake｜2026-11-26 (provisional, no permanent IDs)

### SIS-CAND-20261126-01｜AgentCollab: A Self-Evaluation-Driven Collaboration Paradigm for Efficient LLM Agents — Worth Skimming
- **StudyVersionRecord:** https://aclanthology.org/2026.emnlp-main.2400/; Gao et al.; EMNLP October 2026 VOR; arXiv:2603.26034 (2026-03-27) same Study; delayed discovery; VOR abstract verified; full version delta pending.
- **SIS:** ASR; BGT; CSCI hypothesis only; DR/IA/TD/MEAS/ID/BT; POLICY_VALUE; SELF_EVALUATION_CONDITIONAL_ESCALATION_NET_VALUE; CL1/I1/T1; provisional only, independent coding pending.
- **Evidence:** Performance/implementation: small-large model control escalates based on self-evaluation and recent failures; reported accuracy-efficiency frontier gains. No independently identified trigger validity or component interaction.
- **Boundary / kill test:** Model pair, task difficulty, trigger calibration, escalation costs; random trigger, fixed routing, equal total budget and independent Gold. Impact SHARPENS (implementation fills existing capabilities); no formal promotion.

### SIS-CAND-20261126-02｜Can LLM Judges Catch Unsafe Clinical Actions? A Fault-Injection Study — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.33012v1; Ghafouri; preprint; 2026-11-24, announced 25; HTML §§IV–VII, Table IV/V checked.
- **SIS:** No forced primary route for measurement claim (DESCRIPTIVE_ONLY pending full audit); BGT; EG/MEAS/ID/BT; operational EHR_EVIDENCE_ACCESS_BY_FAULT_PAIRED_DISCRIMINATION; separate SCF mechanism contrast candidate; CL1/I2-local/T1; provisional only, independent coding pending.
- **Evidence:** Controlled measurement and negative boundary: 416 injected traces, eight faults, six judges; full trace paired discrimination Δ=.75 [.70,.80], EHR responses +.39 vs actions alone; rationale does not improve overall; original grader misses all 38 skipped checks; combined checker detects 97% injected faults. Not clinical safety or patient benefit.
- **Boundary / kill test:** Fault representativeness, clean parent clustering, severity scarcity, EHR access, reviewer dependence; blind real-fault Gold, harmless edit control, sensitivity/specificity and severity. Impact SHARPENS (implementation fills existing capabilities); no formal promotion.

### SIS-CAND-20261126-03｜RecurSciBench: Benchmarking Recursive Self-Improvement in Data-Driven Scientific Research — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.32508v1; Xu et al.; preprint technical report; 2026-11-24, announced 25; HTML §§4–5, Tables 2–3 checked.
- **SIS:** ASR; BGT; CSCI hypothesis; DR/TD/MEAS/ID/EG/BT; POLICY_VALUE; FROZEN_EVOLVED_STATE_VS_INITIAL_HELDOUT_SCIENTIFIC_TASK_GAIN; CL1/I1/T2 performance only; provisional only, independent coding pending.
- **Evidence:** Negative/boundary: four systems, fixed GLM-5.3-Flash, 20 disjoint test tasks; 24 evolved states gain -3.34% to +2.62%, half negative; all regress on >=8 tasks; positive average can coexist with 12 regressions. A learned safeguard can select wrong estimator in target task. No causal transport.
- **Boundary / kill test:** Evolution seed, source and target structure, relative-score aggregation, compute cost, only one backbone; independent evolution seeds, matched no-update and sham-update controls, per-task non-inferiority. Impact SHARPENS (implementation fills existing capabilities); no formal promotion.

### SIS-CAND-20261126-04｜ShellBench: What Matters More for AI Agents, Models, or Harness for Everyday Tasks — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.32946v1; Koc et al.; preprint; 2026-11-24, announced 25; abstract and HTML design/limitations headings checked.
- **SIS:** SCF; BGT; CSCI hypothesis; MI/IA/MEAS/ID/BT; MECHANISM_INTERACTION_EFFECT (candidate question); MODEL_HARNESS_EFFORT_BY_REALISTIC_TASK_PASS; CL1/I1/T1; provisional only, independent coding pending.
- **Evidence:** Performance/boundary: 100 tasks, 12 models, five harnesses, three reasoning levels, 53,100 rollouts; marginal harness pass@1 42.9–45.2; model choice larger overall in tested configurations. Not equivalence or proof of no interactions.
- **Boundary / kill test:** Compatibility missing cells, reasoning effort, estimated token cost, private tasks, judge validity; balanced factorial common support, task clustered uncertainty, prespecified equivalence margin. Impact SHARPENS (implementation fills existing capabilities); no formal promotion.

### SIS-CAND-20261126-05｜Lazy Agents Answer Against Their Own Beliefs: Reinforcement Learning with Verifiable Beliefs Teaches Them to Act on What They Believe — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.32884v1; Sin Jing Xuan et al.; preprint; 2026-11-24, announced 25; abstract.
- **SIS:** ASR; BGT; DR/TD/EG/MEAS/ID/BT; POLICY_VALUE; EXACT_POSTERIOR_GATED_CONTINUE_COMMIT_TRAINING; CL1/I1/T2 performance only; provisional only, independent coding pending.
- **Evidence:** Controlled training candidate/negative baseline: exact simulator posterior supplies process reward without reading stated beliefs. Three models × three benchmarks; reported mean +17.1% vs base, outcome-reward PPO/GRPO below base on average; two held-out benchmarks. Stated belief not established mediator.
- **Boundary / kill test:** Oracle posterior validity, simulator support, train/test split, reward shaping and compute; compare matched reward/compute, perturb posterior calibration, measure premature and unnecessary continuation. Impact SHARPENS (implementation fills existing capabilities); no formal promotion.

### SIS-CAND-20261126-06｜RecordRoute: Auditing Agent Failures with Localization-Guided Diagnosis — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.33022v1; Duan et al.; preprint; 2026-11-24, announced 25; HTML §5.4.2 Table 3 checked.
- **SIS:** SDR candidate for failure attribution; BGT; TD/MI/MEAS/ID/BT; PROPAGATION_EFFECT is future causal target not identified; operational LOCAL_RECORD_VS_FULL_TRACE_MODE_DIAGNOSIS; CL1/I2-local/T1; provisional only, independent coding pending.
- **Evidence:** Measurement/controlled evidence contrast: fixed actor and step predictions, same classifier design; 77.47% pooled joint accuracy vs 69.28% full trace, selected record median 19.77% trace tokens. Natural failure datasets support localization, not repair causality.
- **Boundary / kill test:** Injected shortcuts, annotation, error propagation, multiple causes; blind matched fault removal/replay and downstream recovery validation. Impact SHARPENS (implementation fills existing capabilities); no formal promotion.

### SIS-CAND-20261126-07｜Measurement Artifacts in Trustworthiness Evaluations of Quantized Small Language Models — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.32848v1; Abbas et al.; preprint; 2026-11-24, announced 25; abstract and HTML section map.
- **SIS:** DESCRIPTIVE_ONLY/no forced primary for measurement audit; BGT; MEAS/ID/BT; operational QUANTIZATION_BY_MEASUREMENT_INSTRUMENT_INTERACTION; CL1/I2-local/T1; provisional only, independent coding pending.
- **Evidence:** Measurement boundary: eight sub-2B models, three precisions, identical items and two annotators; human-rated harmful compliance rise only half to two-thirds keyword non-refusal rise; two scoring protocols correlate .10 vs noise ceiling ~.77; int8 batch/padding dependence reported.
- **Boundary / kill test:** Annotator scope, implementation, batch composition, precision, hardware, score construct; randomize instruments and batch composition, independent human Gold, report sign reversals. Impact SHARPENS (implementation fills existing capabilities); no formal promotion.

### SIS-CAND-20261126-08｜MetaFORGE: A Meta-Learning Framework for Harness Optimization in Automated Code Generation for Parallel Computing — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.33119v1; Piersall et al.; preprint; 2026-11-24, announced 25; abstract.
- **SIS:** ASR; BGT; CSCI hypothesis; DR/MI/TD/EG/MEAS/ID/BT; POLICY_VALUE; EXECUTION_GROUNDED_TEXTUAL_GRADIENT_SKILL_AND_MEMORY_TRANSFER; CL1/I1/T2 performance only; provisional only, independent coding pending.
- **Evidence:** Implementation and transfer: six MPI tasks × three workloads, correctness/compiler/runtime/load imbalance reward; model-matched refiner and retrieval ablation; held-out and zero-update tests support persistent skill and memory value.
- **Boundary / kill test:** Hardware/workload, reward weights, test leakage, optimization budget; 2x2 skill/memory frozen transfer, same optimizer budget, quality-constrained runtime. Impact SHARPENS (implementation fills existing capabilities); no formal promotion.

### SIS-CAND-20261126-09｜VISE: Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations — Must Read
- **StudyVersionRecord:** https://arxiv.org/abs/2611.32480v1; Liu et al.; preprint; 2026-11-24, announced 25; abstract.
- **SIS:** ASR; BGT; DR/MI/EG/MEAS/ID/BT; VALUE_OF_INFORMATION (candidate); IMPLEMENTATION_GROUNDED_REVISION_VS_NO_VERIFIER_POLICY; CL1/I1/T1; provisional only, independent coding pending.
- **Evidence:** Implementation/controlled candidate: source-code tool contract feedback plus traces used to revise skills; four evolution methods, two benchmarks; +9.14–13.35 pp average success vs no-verifier, +12.36–18.29 pp tasks solved in all three runs. Task verifier absent during optimization, not validation-free.
- **Boundary / kill test:** Tool implementation access and version, code comprehension, extra context/compute; matched irrelevant code/placebo, independent held-out outcome, tool-version perturbation. Impact SHARPENS (implementation fills existing capabilities); no formal promotion.

### SIS-CAND-20261126-10｜From Memory Access to Evidence Sufficiency: Diagnosing and Addressing Demand--Evidence Misalignment — Worth Skimming
- **StudyVersionRecord:** https://arxiv.org/abs/2611.32088v1; Liu et al.; preprint; 2026-11-24, announced 25; abstract.
- **SIS:** SCF; BGT; MI/EG/MEAS/ID/BT; CAUSAL_MECHANISM_EFFECT (package candidate); TYPED_DEMAND_COVERAGE_EVIDENCE_PRESENTATION_ANSWER_VALUE; CL1/I1/T1; provisional only, independent coding pending.
- **Evidence:** Measurement/implementation: separate access, demand coverage and utilization; +6.23 pp vs Mnemis LoCoMo; 91.80% LongMemEval. Compact implementation uses organized evidence and reader guidance, not separate four-state verifier.
- **Boundary / kill test:** Question taxonomy, reader, retrieval budget, judge, evidence necessity; fixed record pool, typed-demand placebo, strict subset removal and independent Gold. Impact SHARPENS (implementation fills existing capabilities); no formal promotion.

Source reconciliation: 037 https://aclanthology.org/2026.acl-demo.3/ ; 044 https://aclanthology.org/2026.findings-acl.618/ ; 051 https://aclanthology.org/2026.acl-srw.8/ ; [P0 first-coder audit](evidence-map/audits/SIS_P0_Reaudit_2026-11-26.md). No formal promotion.


## Daily intake｜2026-11-27
### SIS-CAND-20261127-01｜GRASP: GRanularity-Aware Search Policy for Agentic RAG
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.1226/; Gandhi et al.; EMNLP Findings October 2026; arXiv:2607.10463 (July 11), same study; abstract; delayed discovery.
- **SIS:** ASR; BGT; DR/MI/EG/MEAS/ID/BT; POLICY_VALUE; RETRIEVAL_ACTION_GRANULARITY_POLICY_NET_VALUE; CL1/I1/T1; provisional first coder, no final promotion.
- **Evidence:** SUPPORT/implementation: reinforcement learning chooses semantic, lexical and paragraph reading actions, improving retrieval and QA on multi-hop tasks for 3B/7B models. Reward and action space co-vary; no isolated mediator.
- **Boundary / kill test:** Fixed action space and query budget, compare fixed or random routing, independent answer and evidence gold; task and corpus distribution. SHARPENS. Worth Skimming.

### SIS-CAND-20261127-02｜What Does Skill Lift Actually Measure? A Source-Code-Level Audit and Noise-Aware Reanalysis of SkillsBench
- **StudyVersionRecord:** https://arxiv.org/abs/2611.33943v1; Zhang & Long; HTML §§III–V; preprint v1 submitted 2026-11-25, announced Nov 26.
- **SIS:** DESCRIPTIVE_ONLY for measurement audit; BGT; CSCI hypothesis; MEAS/ID/BT/EG; operational SKILL_LIFT_MEASUREMENT_AND_GATE_SELECTION_LEAKAGE; separate ASR POLICY_VALUE candidate; CL1/I2-local/T1; provisional first coder, no final promotion.
- **Evidence:** LIMIT/NULL/INSTRUMENT: 7554 trials, 1421 paired cells; two grader-dependent cases and one operational gap; 58% cells cannot show decrease; no corrected task-level significant reduction; shuffled labels produce apparent gate gain 4–7 pp; held-out runs no significant improvement. Task-held-out risk forest AUC .52 among nonzero baseline cells. Not proof of no skill harm.
- **Boundary / kill test:** Run count, task clustering, grader contracts, built-in skills, reused outcomes; independent gate fitting and evaluation, sham labels and exact environment inventory. SHARPENS/CHALLENGES. Must Read.

### SIS-CAND-20261127-03｜EvoLink-Bench: A Benchmark for Evaluating Self-Evolving Agents in Long-Horizon Interdependent Task Streams
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34400v1; Chen et al.; HTML §§4–5.1 checked; preprint v1 submitted 2026-11-25, announced Nov 26.
- **SIS:** SDR; BGT; CSCI hypothesis; TD/DR/EG/MEAS/ID/BT; LONG_HORIZON_EFFECT; PERSISTENT_STATE_VS_LATER_PROBE_PERFORMANCE; CL1/I1/T1; provisional first coder, no final promotion.
- **Evidence:** LIMIT/INSTRUMENT: five frameworks, three backbones, three persistence conditions, 19635 scored slots in selected cohorts. L1 factual revision vs L2 capability, retry vs persistent update vs later probe. No uniform winner; retained state not necessarily beneficial. Some framework cells backbone-specific.
- **Boundary / kill test:** Dependent tasks, missing configuration cells, prior task success, persistence content, evaluator; clone state with/without update, independent later probes, stream-clustered inference. SHARPENS. Must Read.

### SIS-CAND-20261127-04｜Did the Model Forecast It, or Already Know It? Evaluating Large Language Models for Novel Drug-Target Prioritisation with a Temporal Knowledge-Graph Oracle
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34247v1; Siu et al.; HTML §3 Table 1; workshop acceptance author-reported only; preprint v1 submitted 2026-11-25, announced Nov 26.
- **SIS:** DESCRIPTIVE_ONLY measurement claim; BGT; EG/MEAS/ID/BT; operational DECISION_TIME_GRAPH_VS_FUTURE_GRAPH_FORECAST_VALIDITY; SCF CAUSAL_MECHANISM_EFFECT candidate for retrieval contrast; CL1/I2-local/T1; provisional first coder, no final promotion.
- **Evidence:** LIMIT/NULL: six models; decision-time dated evidence has no significant AUROC gain after model cutoff; latest graph often includes future trial. Qwen3-32B post-cutoff AUROC .768/.773/.942 without/dated/latest graph; trial-history overall .754. First trial is not efficacy or biological novelty.
- **Boundary / kill test:** Approximate cutoff, time stamps, candidate sampling, clinical trial selection; as-of snapshots, predecision features, postdecision outcomes and trial-history baseline. SHARPENS/CHALLENGES. Must Read.

### SIS-CAND-20261127-05｜What Is a Theory Worth to an LLM Solver? Measuring, Inducing, and Merging Theories in Context
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34751v1; Gao & Bi; abstract; preprint v1 submitted 2026-11-25, announced Nov 26.
- **SIS:** SCF; BGT; CSCI hypothesis; MI/IA/MEAS/ID/BT; CAUSAL_MECHANISM_EFFECT; LENGTH_MATCHED_THEORY_CONTEXT_BY_SOLVER_BUDGET; CL1/I2-local candidate/T1; provisional first coder, no final promotion.
- **Evidence:** SUPPORT/LIMIT: Qwen3-14B pass@1 .37→.83, median correct tokens 10.2k→6.3k; length-matched examples do not help; gain shrinks with solver/budget; induced unpublished theories recover 60%,48%, near zero on three families. Completion explains long-budget advantage, not identified mediation.
- **Boundary / kill test:** Oracle theory access, task family, solver, budget, induced-note selection; factorial theory/example/placebo × budget, independent planted families, censoring-aware outcome. SHARPENS. Must Read.

### SIS-CAND-20261127-06｜REE: A Scientific Research Entrance Exam for AI Agents
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34646v1; Zhou et al.; abstract; preprint v1 submitted 2026-11-25, announced Nov 26.
- **SIS:** DESCRIPTIVE_ONLY measurement claim; BGT; MI/TD/MEAS/EG/ID/BT; operational STARTER_TO_EXPERT_SOLUTION_SCORE_UNDER_TIME_BUDGET; SCF CAPABILITY_FRONTIER_SHIFT candidate; CL1/I1/T1; provisional first coder, no final promotion.
- **Evidence:** INSTRUMENT: 100 open-ended tasks across 23 domains; 12-hour improvement budget; two evaluated systems outperform expert reference solutions on 86% and 81% tasks. Expert reference is not the limit of human researchers; benchmark score not scientific novelty.
- **Boundary / kill test:** Starter quality, public solution exposure, matched budget, expert reference age, evaluator; hidden prospective problems, equal-resource humans and independent scientific verification. SHARPENS. Must Read.

### SIS-CAND-20261127-07｜HoMe: Toward Practical Harness Optimization of Memory Systems for AI Assistants
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34624v1; Xu et al.; abstract; preprint v1 submitted 2026-11-25, announced Nov 26.
- **SIS:** ASR; BGT; DR/TD/MI/EG/MEAS/ID/BT; POLICY_VALUE; VERSIONED_TRACE_GUIDED_MEMORY_HARNESS_SEARCH; CL1/I1/T1; provisional first coder, no final promotion.
- **Evidence:** SUPPORT/implementation: session versions + traces, structural candidate exploration, smoke tests/adaptive sampling/reuse; six formal candidate evaluations after initial evaluation on each of LongMemEval-S and BEAM; reported better end-task performance and lower query tokens. Diagnosis not causal attribution.
- **Boundary / kill test:** Candidate selection, reused memory compatibility, total build/search cost, held-out cases; equal budget random edits, cold rebuild and blind validation. SHARPENS. Worth Skimming.

### SIS-CAND-20261127-08｜vSFT: Learning to Verbally Tune Agents at Test Time
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34440v1; Wen et al.; abstract; preprint v1 submitted 2026-11-25, announced Nov 26.
- **SIS:** ASR; BGT; CSCI hypothesis; DR/MI/TD/MEAS/ID/BT; POLICY_VALUE; VERBAL_FEEDBACK_TO_LOW_RANK_UPDATE_TEST_TIME_VALUE; CL1/I1/T1; provisional first coder, no final promotion.
- **Evidence:** SUPPORT/implementation: supervisor interprets failed trajectories; hypernetwork maps text to low-rank weight edits; Qwen3-4B authors report ALFWorld success improvement 8.7% vs GRPO and 13.9% vs Reflexion, WebShop 4.8% and 18.2% (as reported, unit not rederived). No evidence of indefinite improvement.
- **Boundary / kill test:** Supervisor/hypernetwork training, rollout budgets, failure information, parameter update retention; text-only/weight-only/sham feedback and equal total costs, frozen blind test. SHARPENS. Must Read.

### SIS-CAND-20261127-09｜MedSkill-E²: Evaluating and Evolving Skills for Medical Agents
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34250v1; Hua et al.; abstract; preprint v1 submitted 2026-11-25, announced Nov 26.
- **SIS:** SCF; BGT; CSCI hypothesis; MI/IA/DR/EG/MEAS/ID/BT; MECHANISM_INTERACTION_EFFECT candidate; AUTONOMOUS_VS_GUIDED_SKILL_USE_BY_MODEL_HARNESS; CL1/I1/T2 performance-only; provisional first coder, no final promotion.
- **Evidence:** LIMIT/SUPPORT: 12 medical task groups; mean enable-but-underuse gap 43.94 pp; same model differs up to 38.96 pp across harnesses; revised skills +33.33–55.17 pp and cross-configuration gains. Opening skill insufficient; guided condition adds direction, not pure availability. Not clinical safety.
- **Boundary / kill test:** Skill/task identity, guidance information, harness exposure, evaluation gold; factorial access × guidance × model/harness, no extra hints, external clinical gold, retention. SHARPENS. Must Read.

### SIS-CAND-20261127-10｜Knowledge-Base Gradient Descent: Self-Structuring Learning through Question Answering
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34841v1; Kato; abstract; preprint v1 submitted 2026-11-25, announced Nov 26.
- **SIS:** ASR; BGT; DR/MI/EG/MEAS/ID/BT; POLICY_VALUE; QUESTION_CONDITIONED_STRUCTURAL_EDIT_HELDOUT_VALUE; CL1/I1/T1; separate CL0 mathematical formulation; provisional first coder, no final promotion.
- **Evidence:** SUPPORT/LIMIT: evaluate proposed structural edits and retain loss-reducing ones; derivative wrt randomized edit-selection probability, not a gradient over arbitrary text. Generated held-out question F1 improves for cards/schema; human-question F1 rises for schema but falls for cards.
- **Boundary / kill test:** Same source documents, generated vs human question distribution, evaluation cost, coupled edits; independent human questions and new sources, factorial joint edits, frozen acceptance split. SHARPENS/CHALLENGES. Must Read.

Source reconciliation (existing studies): 052 https://aclanthology.org/2026.findings-acl.1716/ ; 072 https://aclanthology.org/2026.findings-acl.817/ ; 073 https://aclanthology.org/2026.findings-acl.490/ ; [first-coder claim audit](evidence-map/audits/SIS_P0_Reaudit_2026-11-27.md). No final promotions.

---

## 2026-11-28 Daily candidate intake (delayed discovery)

### SIS-CAND-20261128-01｜Evolving Agents in the Dark: Retrospective Harness Optimization via Self-Preference
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.2439/ ; Pan et al.; EMNLP Findings October 2026; arXiv:2606.05922 v1 June 4, v3 August 29, same study; delayed discovery; abstracts.
- **SIS:** ASR; BGT; DR/TD/EG/MEAS/ID/BT; POLICY_VALUE; RETROSPECTIVE_SELF_PREFERENCE_HARNESS_UPDATE; CL1/I1/T1; provisional first coder, no final promotion.
- **Evidence:** SUPPORT/implementation: replay difficult past tasks, self-consistency, candidate updates and self-preference. Reported SWE-Bench Pro 59% to 78% after one round; no external grading in optimization, not absence of independent evaluation.
- **Boundary / kill test:** Selection/validation separation, rerun budget, self-judge bias; freeze candidates, equal search cost, fresh gold and shuffled preference. SHARPENS. Must Read.

### SIS-CAND-20261128-02｜The Hard Part Comes After Search: Benchmarking Web Agents on Synthesizing, Organizing, and Displaying Knowledge
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.2127/ ; Gill et al.; October 2026; arXiv:2609.30604 Sep 24 same study; delayed discovery; abstracts.
- **SIS:** DESCRIPTIVE_ONLY measurement; BGT; MEAS/EG/TD/ID/BT; operational JOINT_ARTIFACT_COMPLETION_VS_PARTIAL_STEP_SCORE; SCF CAPABILITY_FRONTIER_SHIFT candidate; CL1/I1/T1; provisional first coder, no final promotion.
- **Evidence:** INSTRUMENT/LIMIT: KNOWS browser tasks culminate in artifacts; deterministic checks plus judge; best full completion below 3%, visual failures can invalidate artifacts despite more than half other steps completed.
- **Boundary / kill test:** Rubric, visual usability, task difficulty, judge calibration; independent human artifact audit and fixed retrieval oracle. SHARPENS. Must Read.

### SIS-CAND-20261128-03｜Certify What You Plant: Shortcut-Free Proof Depth in Logical Reasoning Data
- **StudyVersionRecord:** https://arxiv.org/abs/2611.33303v1 ; Juran et al.; Nov 24 2026; delayed discovery; HTML sections 3,4,7.
- **SIS:** DESCRIPTIVE_ONLY measurement; BGT; MEAS/ID/EG/BT; PLANTED_VS_REQUIRED_PROOF_DEPTH; separate SCF CAUSAL_MECHANISM_EFFECT candidate for training; MI/MEAS/ID; CL1/I2-local/T1; provisional first coder, no final promotion.
- **Evidence:** INSTRUMENT/LIMIT/NULL: audits eight datasets; mandatory rules and certificates relative to calculus. Balancing negation cue, fourteen Qwen3-0.6B seeds show no clear accuracy difference from certified depth alone; varied problem mixtures outperform narrow derivation data.
- **Boundary / kill test:** Calculus, shortcut cues, label balance, premise count, training mix; matched datasets and independent certificate checker. SHARPENS/CHALLENGES. Must Read.

### SIS-CAND-20261128-04｜The Platonic Representation Hypothesis in Jacobian-Space: Language and Vision Models Agree Approximately Up to a Rotation
- **StudyVersionRecord:** https://arxiv.org/abs/2611.33304v1 ; Murphy & Brostow; Nov 24 2026; delayed discovery; HTML sections 3,5.4.
- **SIS:** SCF; BGT; MI/MEAS/ID/BT; CAUSAL_MECHANISM_EFFECT; ROTATED_JACOBIAN_STEERING_RESPONSE_TRANSFER; CL1/I2-local/T2 performance/intervention-response only; provisional first coder, no final promotion.
- **Evidence:** SUPPORT/LIMIT mechanism candidate: rotation fitted on subset of words; target activation interventions transfer to text, vision and image generation. Randomizing ViT blocks reduces steering; self-supervised vision without semantic readout lacks J-space alignment despite activation alignment. Not universal invariance.
- **Boundary / kill test:** Semantic head, layer, vocabulary, vector magnitude; held-out concepts, random rotation, matched norm and head swap, off-target tests. SHARPENS/WATCH. Must Read.

### SIS-CAND-20261128-05｜General-Purpose Decision Models for AI Configuration Tuning
- **StudyVersionRecord:** https://arxiv.org/abs/2611.33190v1 ; Gong & Zhang; page states Nov 15 2026; delayed discovery Nov 26 listing; chronology not independently confirmed; abstract.
- **SIS:** ASR; BGT; DR/MEAS/ID/BT; POLICY_VALUE; DECISION_MODEL_ROLE_BY_TUNING_NET_VALUE; CL1/I1/T1; provisional first coder, no final promotion.
- **Evidence:** LIMIT/SUPPORT: eight tuning tasks, conventional optimizer ranks first in six, established predictor beats Jev in seven; region guidance can find lower perplexity at extra cost.
- **Boundary / kill test:** Role, search landscape, fees, latency; same tuner with/without guidance and matched budget. CHALLENGES. Must Read.

### SIS-CAND-20261128-06｜Confidence scores for gated automation of large language models
- **StudyVersionRecord:** https://arxiv.org/abs/2611.33394v1 ; Alves & Vermeersch; Nov 24 2026; delayed discovery; abstract.
- **SIS:** ASR; BGT; DR/MEAS/ID/BT; SELECTIVE_ACTION_UTILITY; FROZEN_HIDDEN_STATE_CONFIDENCE_RISK_COVERAGE; CL1/I1/T2 performance only; provisional first coder, no final promotion.
- **Evidence:** SUPPORT/LIMIT: frozen 2B backbone linear confidence head beats text metamodels and prompted confidence; higher coverage at high accuracy; calibration can hide insufficient resolution, transfer modest. Data about 98% SQuAD.
- **Boundary / kill test:** Dataset, scorer, threshold, domain shift; fresh target calibration and independent risk-coverage gold. SHARPENS. Worth Skimming.

### SIS-CAND-20261128-07｜Crucible: Evaluating LLM Agents in Executable Chemistry Research Environments
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34254v1 ; Liu et al.; Nov 25 2026; deferred Nov 27 now screened; abstract.
- **SIS:** DESCRIPTIVE_ONLY measurement; BGT; MEAS/EG/TD/ID/BT; CHEMICAL_ARTIFACT_VALIDITY_VS_TOOL_EXIT_AND_OPTIMIZATION; SCF CAPABILITY_FRONTIER_SHIFT candidate; CL1/I1/T1; provisional first coder, no final promotion.
- **Evidence:** INSTRUMENT/LIMIT: 1078 tasks, 12 families, 18 datasets, 75 tools, seven environments, 14 models; best .545 overall; model 12th overall best closed-loop optimization. Tools can succeed while outputs chemically invalid; simulation/prior data not new wet lab.
- **Boundary / kill test:** Simulator fidelity, tool access, data overlap, grader validity; matched tool access and independent experimental gold. SHARPENS. Must Read.

### SIS-CAND-20261128-08｜TASK Memory: Beyond Text-Only Memory with Activation Steering and Knowledge Editing against Memory Hallucination
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34762v1 ; Zhao & Wu; Nov 25 2026; delayed discovery; abstract and method headings.
- **SIS:** SCF; BGT; CSCI hypothesis; MI/EG/MEAS/ID/BT; CAUSAL_MECHANISM_EFFECT; MEMORY_CONTENT_ADDRESS_USE_POLICY_EFFECT; CL1/I1/T1; provisional first coder, no final promotion.
- **Evidence:** LIMIT/SUPPORT: retrieved correct memory ignored up to 46%, misapplied up to 24%, 49% retrieval+editing; obsolete answer 53% with both versions. Text stores content, removable edit addresses entity, steering gates use; bundled.
- **Boundary / kill test:** Entity overlap, version, layer, access, unrelated knowledge retention; factorial text/address/steering and sham edits. SHARPENS. Must Read.

### SIS-CAND-20261128-09｜Do We Really Need an LLM for Weight-Space Programming? A Deterministic Forward-Only Paradigm and Its Capability Boundaries
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34612v1 ; Lin Yao; Nov 25 2026; deferred Nov 27 now screened; HTML section 4 dispatch table.
- **SIS:** ASR; BGT; DR/MI/MEAS/ID/BT; ACTION_SELECTION_EFFECT; STRUCTURED_FAULT_OPERATOR_DISPATCH_VALUE; CL1/I2-local candidate/T1; provisional first coder, no final promotion.
- **Evidence:** SUPPORT/LIMIT: deterministic blind dispatch 15/18 vs 27B tool router 6/18; same library; exhaustive also 15/18, higher mean accuracy 67.0 vs 63.2 deterministic. Structured fault regime, not all optimization.
- **Boundary / kill test:** Fault generator, routing oracle, small n, probe costs, locality; held-out faults, equal library/budget, sham and abstention. CHALLENGES. Must Read.

### SIS-CAND-20261128-10｜A Failure-Driven Data Flywheel for Post-Training Vision-Language-Action Models
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34698v1 ; Luo et al.; Nov 25 2026; delayed discovery; abstract.
- **SIS:** ASR; BGT; DR/TD/MI/MEAS/ID/BT; POLICY_VALUE; FAILURE_CONDITIONED_DATA_ALLOCATION_HELDOUT_BEHAVIOR; CL1/I1/T2 performance only; provisional first coder, no final promotion.
- **Evidence:** SUPPORT/LIMIT: failure-map allocates synthetic data quotas. Five rounds sealed collision-free metric .261 to .579 AutoVLA and .390 to .765 ReCogDrive; vehicle pilot 4/5 vs 1/5. Anticipatory slowing improved more than reactive braking; no safety certification.
- **Boundary / kill test:** Simulator/physical shift, scenario diversity, compute, small pilot; random/static quota controls and independent safety tests. SHARPENS. Worth Skimming.

P0 first-coder source/claim splits: SIS-LIT-059,038,042; see [audit](evidence-map/audits/SIS_P0_Reaudit_2026-11-28.md). Prior labels retained as triage; no final promotion.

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


---

## 2026-11-30 Daily candidate intake (delayed discovery)

### SIS-CAND-20261130-01｜SEPO: Evidence-Grounded Prompt Optimization via Structural Editing
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.1895/; Ma et al.; Findings EMNLP October 2026; arXiv:2608.28067 (2026-08-28), same study; abstract.
- **SIS:** ASR POLICY_VALUE; BGT; DR/MI/EG/MEAS/ID/BT; TYPED_EDIT_EFFECT_LINEAGE_OPTIMIZATION_VALUE; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation: 14 held-out tasks, macro accuracy 61.9/73.3%, +3.1/+2.2 pp vs GEPA, 2.9M vs 4.1M optimization tokens, prompts >5x shorter. Typed units and edit-to-fixed/broken-example records; structure, search and feedback co-vary. Equal budget factorial typed edits vs full rewrites, true vs shuffled lineage; fresh reruns. SHARPENS; Must Read.

### SIS-CAND-20261130-02｜Systematic Failures in Collective Reasoning under Distributed Information in Multi-Agent LLMs
- **StudyVersionRecord:** https://proceedings.mlr.press/v306/li26ej.html; Li, Naito, Shirado; ICML 2026, PMLR 306; abstract; preprint lineage unresolved.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; BGT; IA/MI/MEAS/ID/BT; DISTRIBUTED_VS_COMPLETE_INFORMATION_GROUP_ACCURACY; CL1/I1/T1; CSCI hypothesis; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** LIMIT/SUPPORT: 65 tasks, 15 models; distributed group 30.1% vs single full information 80.7%; structured communication helps across families. Information availability and organization differ; not pure group-size effect. Match total evidence, capacity, communication and latent missing facts; independent component capability measure. SHARPENS; Must Read.

### SIS-CAND-20261130-03｜On Group Relative Policy Optimization Collapse in Agent Search: The Lazy Likelihood-Displacement
- **StudyVersionRecord:** https://proceedings.mlr.press/v306/deng26k.html; Deng et al.; ICML 2026 PMLR 306; abstract; preprint lineage unresolved.
- **SIS:** SDR TRAJECTORY_EFFECT candidate (collapse); separate ASR POLICY_VALUE candidate (conditional regularization); BGT; TD/MI/DR/MEAS/ID/BT; LIKELIHOOD_DECAY_GRADIENT_COLLAPSE; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: early stagnation, steady decay, accelerated collapse; likelihood preservation triggered on decreases; reported relative +45.2/+37.1% vs vanilla GRPO for Qwen2.5 3B/7B across seven benchmarks. Mediation not identified by abstract; learning rate/reward/gradient clipping confounds. Perturb likelihood and gradient separately, compare matched always-on regularizer. SHARPENS; Must Read.

### SIS-CAND-20261130-04｜An AI-native experimental laboratory for autonomous biomolecular operations
- **StudyVersionRecord:** https://doi.org/10.1038/s41586-026-11228-6; Wu et al.; Nature 2026-11-04, vol 659 pp1103-1111, PMID 42983087; arXiv:2507.02379 2025-07-03 (earlier title engineering), same study; publisher abstract and extended data captions.
- **SIS:** SCF CAPABILITY_FRONTIER_SHIFT; separate ASR scheduling hypothesis; BGT; MI/IA/TD/DR/MEAS/EG/ID/BT; PHYSICAL_LAB_VALIDATED_OUTPUT_AND_RESOURCE_FRONTIER; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation: >20 instrument types and >11,000 steps; four applications, matched expert synthesis yields, concurrent protocols 3.2x faster, exact digital recovery and KRAS G13D validation. Extended Data Fig 7 representative of two independent runs; not patient safety validation or isolated AI effect. Physical constraints, maintenance, task mix and cost; matched manual/static automation, independent lab and blinded outcome gold. SHARPENS; Must Read.

### SIS-CAND-20261130-05｜Localizing Prompt Ambiguity in Large Language Models with Probe-Targeted Attribution
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.2103/; Ramesh et al.; Findings EMNLP October 2026; arXiv:2606.05486 2026-06-03, same study; abstract.
- **SIS:** DESCRIPTIVE_ONLY instrument; BGT; MI/MEAS/ID/BT; LATENT_AMBIGUITY_SPAN_LOCALIZATION; SCF MEDIATED_MECHANISM_EFFECT hypothesis only; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: linear probe and gradient attribution to token positions, synthetic span rewrites plus human gold; AUROC .840 synthetic/.891 gold; out-of-domain signal reported. Probe can exploit rewrite artifacts; localization not causal repair. Blind natural ambiguity, span-only intervention and matched sham. SHARPENS; Must Read.

### SIS-CAND-20261130-06｜Agent-Trident: A Three-Level Progressive Diagnostic Benchmark for Tool-Use Hallucination in LLM Agents
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-emnlp.1862/; Li et al.; Findings EMNLP October 2026; abstract; preprint lineage unresolved.
- **SIS:** DESCRIPTIVE_ONLY; BGT; TD/MEAS/ID/EG/BT; JUDGMENT_PLANNING_EXECUTION_BOTTLENECK_CCM; SDR PROPAGATION_EFFECT hypothesis only; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 1120 samples, 20 subdomains, 7 structures, 29 models; best CCM 42.79%, not ordinary task success. Stage metric, evaluator and task dependence; inject fault per stage, independent outcome, compare repair and aggregation. SHARPENS; Worth Skimming.

### SIS-CAND-20261130-07｜ARC: Active and Reflection-driven Context Management for Long-Horizon Information Seeking Agents
- **StudyVersionRecord:** https://aclanthology.org/2026.findings-acl.930/; Yao et al.; Findings ACL July 2026; arXiv:2601.12030 2026-01-17, same study; abstract.
- **SIS:** ASR POLICY_VALUE; BGT; DR/TD/EG/MEAS/ID/BT; REFLECTION_CONDITIONAL_CONTEXT_REVISION; CL1/I1/T1; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation: active context monitoring and revision vs passive compression, up to 11 percentage-point accuracy improvement on BrowseComp-ZH with Qwen2.5-32B. Additional inference/information and trigger accuracy confound. Compare equal-capacity fixed schedule, randomized trigger and adaptive revision with independent gold. SHARPENS; Worth Skimming.

### SIS-CAND-20261130-08｜Procedure Inference as Memory: Learning Recruiter Decision Procedures from OKF-Structured Episodes in Multi-Session Hiring Assistants
- **StudyVersionRecord:** https://arxiv.org/html/2611.34576v1; Bodigutla et al.; 2026-11-25; delayed discovery; Results/Discussion, Tables 2–3 and App F/G.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate; separate ASR SELECTIVE_ACTION_UTILITY hypothesis; BGT; MI/TD/DR/EG/MEAS/ID/BT; LINEAGE_RETRIEVAL_PROCEDURE_VS_EVIDENCE_SELECTION; CL1/I1/T2 performance-only; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/NULL: simulated hiring, day15 20 arm-specific cases; RL procedure 6/10 correct abstain and 6/10 exact field vs OKF 3/10 and 6/10; Jev 9/10 and 0/10; 119 missing reference-record occurrences present in frozen indexes. PersonaMem-v2 custom 255-question subset 50.2 vs 49.4 OKF not significant, 48.6 full history. Reference labels blinded LLM consensus not human truth; different case trajectories, simulated preferences, cost. Paired fixed cases, known latent process vs decision-time evidence, independent human audit. SHARPENS; Must Read.

### SIS-CAND-20261130-09｜EXPOSURE: Explaining Sources of Uncertainty in Reinforcement Learning
- **StudyVersionRecord:** https://arxiv.org/abs/2611.34248v1; Farhadyar et al.; 2026-11-25; delayed discovery; abstract; submitted ESANN 2027 not accepted.
- **SIS:** DESCRIPTIVE_ONLY instrument; BGT; MEAS/ID/MI/BT; OBSERVATION_VS_ENVIRONMENT_RETURN_VARIANCE_ATTRIBUTION; ASR VALUE_OF_INFORMATION hypothesis; CL1/I1/T0; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** INSTRUMENT: mask-aware belief network, Shapley explanation of return uncertainty from missing features vs intrinsic environment randomness and belief entropy; exact Shapley gold in tic-tac-toe and Minesweeper. Attribution depends on belief/model and feature distribution; not causal value of probes. Exact posterior with independently manipulated observability and stochasticity; test actual decision utility. SHARPENS; Worth Skimming.

### SIS-CAND-20261130-10｜A Learning-Rate-Gated Failure of GRPO in a Small Language and Vision-Language Model Web Agent: A Controlled Null and Its Mechanism
- **StudyVersionRecord:** https://arxiv.org/abs/2607.12640; Gan et al.; 2026-07-14; delayed discovery; abstract.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/MEAS/ID/BT/IA; GRPO_HEADROOM_LEARNING_RATE_CONDITIONAL_GAIN; CL1/I2-local candidate/T1; CSCI hypothesis; provisional first coder; no final promotion.
- **Evidence / boundary / kill test:** NULL/LIMIT/SUPPORT: 18-run control grid, 25 eval seeds, six training seeds, 4B–8B, no credible gain on already-mastered tasks; text track higher LR harm; reachable-by-sampling tasks +22 points; layer grafting and scale-specific effective rank association. Different settings and headroom not independently randomized; mechanism mediation not established, abstract only. Match task difficulty and sampled-vs-greedy headroom, manipulate LR and layer intervention. SHARPENS; Must Read.

Source reconciliation: existing SIS-LIT-027 EDGE formal https://aclanthology.org/2026.findings-emnlp.387/ and SIS-LIT-054 TRAJDEBUG formal https://aclanthology.org/2026.findings-emnlp.437/; retain prior audit status, no duplicate intake. BID-SPO already SIS-CAND-20261026-02; AgentRx already registered. P0 022/057/074: [audit](evidence-map/audits/SIS_P0_Reaudit_2026-11-30.md). No final promotions.


---

## 2026-12-01 Daily candidate intake (new announcement 2026-11-30)

### SIS-CAND-20261201-01｜Counterfactual Debugging the World Model Transfer Gap
- **StudyVersionRecord:** https://arxiv.org/abs/2611.35226v1; Li et al.; 2026-11-25; HTML §§3–4, Table 1, Appendix A. Preprint source; no independently verified formal archive.
- **SIS:** SDR PROPAGATION_EFFECT (candidate); BGT; TD/MI/MEAS/ID/BT; TRAJECTORY_SPECIFIC_COUNTERFACTUAL_GAP_ATTRIBUTION; CL1 empirical/I2-local/T1; theoretical construction CL0 (not empirical promotion); provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: structural causal model and counterfactual Shapley over transition/reward replacements; recursive partition recovers full gap on reported Pong cases, flat method fails at longer horizons under 5k rollout sweep. Sparse causal steps, sign consistency, replay access/coupling, sim-to-sim not physical transport. Test dense mixed-sign effects, alternative couplings and locked replay gold; SHARPENS; Must Read.

### SIS-CAND-20261201-02｜Prompt Optimization Makes Reward Hacking Legible
- **StudyVersionRecord:** https://arxiv.org/abs/2611.35282v1; Biddulph & Carroll; 2026-11-25; author reports NeurIPS acceptance, independent archival confirmation unavailable; HTML §§4.1–4.2, Appendix G.3 Table 6. Preprint source; no independently verified formal archive.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate for representation/edit; BGT; MI/EG/MEAS/ID/BT; OPTIMIZATION_LOCUS_BY_HACK_DETECTABILITY_AND_SANITIZATION_TRUE_REWARD; CL1/I1–I2-local/T1; separate ASR POLICY_VALUE hypothesis; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: GEPA prompts expose exploit strategies more consistently than RL CoT in studied settings; editing unwanted instructions lowers hacking and improves true reward. Word Chain specific vs generic sanitization hacking .247 vs .434, post-GEPA .470; known exploit descriptions and model-based monitor, resource/optimization locus differ. Blind unknown-exploit removal, sham deletion and equal budget independent outcome; SHARPENS; Must Read.

### SIS-CAND-20261201-03｜Harness Tax for GUI Agents
- **StudyVersionRecord:** https://arxiv.org/abs/2611.36377v1; Zhao et al.; 2026-11-26; HTML §5.3. Preprint source; no independently verified formal archive.
- **SIS:** SCF MECHANISM_INTERACTION_EFFECT candidate; BGT; CSCI hypothesis only; MI/IA/TD/MEAS/ID/BT; ACTION_INTERFACE_BY_MODEL_CONDITIONAL_SCORE; CL1/I2-local candidate/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** LIMIT/SUPPORT: 126 configurations, eight models; §5.3 18 matched settings switching to primitive interface raises Kimi K3 score 38.52 points and lowers Qwen3.8 Flash Next 34.48. Protocol and history effects also conditional. Model ID not independent capability construct; 55-task exploratory subset, API constraints and token resources. Independently measure component capability and repeat balanced interface × model regime; SHARPENS; Must Read.

### SIS-CAND-20261201-04｜Quantifying Human-AI Synergy
- **StudyVersionRecord:** https://arxiv.org/abs/2611.36154v1; Riedl & Weidmann; 2026-11-26; abstract, HTML section index. Preprint source; no independently verified formal archive.
- **SIS:** SCF MECHANISM_INTERACTION_EFFECT candidate; BGT; CSCI hypothesis pending independent construct/interaction audit; IA/MI/MEAS/ID/BT; SOLO_VS_COLLABORATIVE_LATENT_ABILITY_AND_INTERACTIVE_SYNERGY; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: latent ability estimates with item difficulty; interactive dataset 667 people/396 questions/11008 answers; static advice negative-control dataset 1621 people/65840 answers shows gains where AI correct and losses where wrong. Distinct populations/tasks, latent model dependence, ToM proxy not causal mediator. Randomize interaction vs advice on same people/tasks and independently measure component capabilities; SHARPENS; Must Read.

### SIS-CAND-20261201-05｜Simplicity is Enough: ReAct Agents for Prompt Optimization
- **StudyVersionRecord:** https://arxiv.org/abs/2611.36061v1; Dumitrescu et al.; 2026-11-26; abstract; author reports NeurIPS acceptance, formal archive not independently verified. Preprint source; no independently verified formal archive.
- **SIS:** ASR POLICY_VALUE candidate; BGT; DR/MI/EG/MEAS/ID/BT; SIMPLE_REFLECTIVE_OPTIMIZER_VS_SPECIALIZED_SEARCH_NET_VALUE; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: ReAPO error analysis/evaluation/reflection loop reports comparable or better performance with 2–7x fewer evaluation rollouts, repeated-run CIs. Calls not equivalent to complete optimization cost; optimizer model, candidate selection, search budget. Compare fixed budget and equal information vs specialized optimizer, fresh test runs; CHALLENGES complexity preference, not SIS; Must Read.

### SIS-CAND-20261201-06｜Fine-MFA: Towards Fine-grained Failure Attribution for Multimodal Agents
- **StudyVersionRecord:** https://arxiv.org/abs/2611.35768v1; Zhao et al.; 2026-11-26; abstract. Preprint source; no independently verified formal archive.
- **SIS:** DESCRIPTIVE_ONLY instrument, SDR PROPAGATION_EFFECT and RECOVERY_EFFECT candidates (separate claims); BGT; TD/MI/EG/MEAS/ID/BT; MULTIMODAL_EVIDENCE_GROUNDED_DIAGNOSIS_AND_RECOVERY; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: annotated GUI and embodied failure trajectories; evidence-grounded explanations can coexist with propagation errors; visual evidence helps cross-modal diagnosis and reported recovery. Annotation not causal ground truth, additional information and recovery strategy confounds. Inject known causal faults, matched evidence, targeted vs sham repair; SHARPENS; Must Read.

### SIS-CAND-20261201-07｜Recombination without composition leads to systematic limits of meta-learned neural networks for compositionality
- **StudyVersionRecord:** https://arxiv.org/abs/2611.37618v1; Willkomm et al.; 2026-11-27; abstract and HTML section index. Preprint source; no independently verified formal archive.
- **SIS:** DESCRIPTIVE_ONLY measurement; SCF CAPABILITY_FRONTIER_SHIFT candidate; BGT; MI/MEAS/ID/BT; ATTESTED_RULE_RECOMBINATION_VS_NOVEL_RULE_COMPOSITION; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** LIMIT/NULL: MLC Transformer/LSTM high scores on previously attested structures, individual rules solved but composition fails even within training range; length/width and rule-form boundaries. Formal grammar distribution and specific meta-learning settings constrain external validity; matched exposure, rule depth and independent semantic gold; SHARPENS; Must Read.

### SIS-CAND-20261201-08｜MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses
- **StudyVersionRecord:** https://arxiv.org/abs/2611.37957v1; Yang et al.; 2026-11-27; abstract; project multiverse-benchmark.com. Preprint source; no independently verified formal archive.
- **SIS:** DESCRIPTIVE_ONLY measurement; SCF ORGANIZATION_EFFECT and ASR VALUE_OF_INFORMATION candidates; BGT; IA/DR/TD/EG/MEAS/ID/BT; CROSS_SERVICE_CONSTRAINT_AND_CLARIFICATION_SUCCESS; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 35 simulated services/809 tools; 12 models, five harnesses; best pair 70%, open-weight 52.4%; 29.5% multi-turn attempts miss necessary user clarification. Average end-user harness nearly bare despite heterogeneous effects. User simulator, infrastructure and verifier faults; independent fault labels and matched information/clarification costs; SHARPENS; Must Read.

### SIS-CAND-20261201-09｜Trident: A Tri-LLM Architecture for Securing Dynamic Agentic AI Systems
- **StudyVersionRecord:** https://arxiv.org/abs/2611.35150v1; Dasu et al.; 2026-11-25; abstract; distinct from Agent-Trident diagnostic benchmark. Preprint source; no independently verified formal archive.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; BGT; IA/MI/DR/EG/MEAS/ID/BT; BOUNDED_UNTRUSTED_INFLUENCE_BY_TASK_UTILITY; CL1/I1/T1 empirical, CL0/I0/T0 conditional formal claim; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: separation of permissions and information; deterministic reference monitor, finite influence/feedback budgets, Lean-checked guarantees under stated threat model; ReplanInject task completion 54–74% under attack. Formal policy compliance not complete real-world safety; policy completeness, threat model, utility and authority assumptions. Independent policy gold and fixed adversarial evaluation; SHARPENS; Worth Skimming.

### SIS-CAND-20261201-10｜CytoCoScientist: Within-Task Recursive Self-Improvement for Autonomous Biological Research
- **StudyVersionRecord:** https://arxiv.org/abs/2611.37495v1; Huo et al.; 2026-11-27; abstract. Preprint source; no independently verified formal archive.
- **SIS:** ASR POLICY_VALUE candidate for within-task branch/critique/completion selection; separate SDR LONG_HORIZON_EFFECT candidate; BGT; DR/TD/MI/EG/MEAS/ID/BT; WITHIN_TASK_EVIDENCE_GATED_SCIENTIFIC_REVISION; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: fixed weights, persistent provenance state, isolated execution and outer review; OpenProblems three-tissue MSE -4.7% vs MAGIC, TCGA-LUAD fixed split C-index +0.0508 vs matched DeepProg; retracted unsupported chromatin-contact claim. Computational examples not wet-lab validation, bundled controls, selection and leakage risks; equal budget blind gold, branch/critique/gate ablation, independent cohort; SHARPENS; Must Read.

P0 039/043/079 source verification and nine provisional claim splits: [audit](evidence-map/audits/SIS_P0_Reaudit_2026-12-01.md). Historic IDs retained; no final promotion. Sports Agent arXiv:2611.33700 discovered via AgentsPulse 2026-11-30; deferred for full-text review, not intake. AgentRx already registered; no duplicate. No spec edit.


---

## 2026-12-02 Daily candidate intake (Dec 1 announcement and publisher early article)

### SIS-CAND-20261202-01｜A real-world evaluation of LLM medication safety reviews in NHS primary care
- **StudyVersionRecord:** https://www.nature.com/articles/s41746-026-03457-w ; arXiv:2512.21127 (2025-12-24); Normand et al.; 2026-12-01 peer-reviewed accepted early article, not final VoR; publisher abstract and earlier preprint abstract.
- **SIS:** DESCRIPTIVE_ONLY; SDR RECOVERY_EFFECT and SCF CAPABILITY_FRONTIER_SHIFT future hypotheses; BGT; MEAS/EG/ID/BT/TD; ISSUE_DETECTION_VS_COMPLETE_ISSUE_INTERVENTION_VALIDITY; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: publisher confirms 46.9% fully correct issue-intervention pairs; preprint reports 277 risk-enriched patients, sensitivity 100%, specificity 83.1%, clinician reference. Retrospective, enrichment, reference variability, local care processes; no patient benefit or causal mechanism identification. Independent clinician adjudication and complete action-level gold; SHARPENS; Must Read.

### SIS-CAND-20261202-02｜TAME: A Unified Acceptance Model for Self-Improvement Loops with Statistical Guarantees
- **StudyVersionRecord:** https://arxiv.org/abs/2611.40416v1; Hamm & Zhang; 2026-11-30; HTML Lemma 1, Theorems 1–2, Proposition 1, limitations.
- **SIS:** ASR POLICY_VALUE candidate; separate SDR LONG_HORIZON_EFFECT; BGT; DR/TD/EG/MEAS/ID/BT; ANCHOR_CONDITIONAL_CUMULATIVE_REGRESSION_BOUND; CL0 formal/I0/T0, CL1 simulation/I1/T0; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: start/record anchors bound category degradation by tolerance plus twice estimation error; incumbent anchor admits cumulative k*eta loss in a constructed chain. Fresh iid items fixed after candidates, fixed evaluator, measured categories only; reuse requires limited acceptance-bit disclosure and finite horizon. Test adaptive leakage, dependent tasks and evolving gold; SHARPENS; Must Read.

### SIS-CAND-20261202-03｜Pay Once, Certify Every Round: Anytime-Valid Verdicts for Self-Improving Programs
- **StudyVersionRecord:** https://arxiv.org/abs/2611.41181v1; Wang et al.; 2026-11-30; HTML Theorem 2, Table 3, §5.5.
- **SIS:** ASR SELECTIVE_ACTION_UTILITY / POLICY_VALUE candidate; BGT; DR/EG/MEAS/ID/BT; ANYTIME_FINITE_TABLE_ACCEPTANCE_ERROR_VS_EXECUTION_COST; CL0 formal/I0/T0; CL1 empirical/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: BranchCert uses shared parent, random without-replacement order, confidence sequences and fixed history predictions; ACCEPT/NONE BETTER/UNDECIDED. Across seven live tool-use tables agrees with full table; fixed order ablation errs in 20.8% of decided HELM runs. Finite table not population guarantee, fresh executions differ even temperature zero, chain error spending required; compare fresh family-level gold and cost including executed unread cells; SHARPENS; Must Read.

### SIS-CAND-20261202-04｜Measure Then Revise: Budgeted Compute Routers From a Harness Self-Improvement Loop
- **StudyVersionRecord:** https://arxiv.org/abs/2611.39968v1; Sah et al.; 2026-11-29; HTML §§5.1–5.5, Table 4 discussion.
- **SIS:** ASR REGULATION_NET_VALUE candidate; BGT; CSCI hypothesis; DR/MI/TD/MEAS/ID/BT; MEASURE_REVISE_VS_DISCARD_BUDGET_COMPLIANCE_AND_HELDOUT_GAIN; CL1/I1–I2-local candidate/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/NULL: 75 loops, 966 harnesses, >445k conversations; text guidelines/guards -3.0 to +0.2 pp held-out; revision violations 38/72 to 2/72; six seeds +11.6±2.9 pp vs +5.4±6.4 discard. Uniform medium +9.1±2.1 pp at 1.64x vs 1.79x tokens, no significant absolute accuracy difference. Executor response to compute, seed/task clustering, output-token proxy not lifecycle cost; equal resource frontier and independent executor capability; SHARPENS; Must Read.

### SIS-CAND-20261202-05｜Selective Verification of Transferred Evidence-Interaction Explanations in Retrieval-Augmented Language Models
- **StudyVersionRecord:** https://arxiv.org/abs/2611.38190v1; Nasir & Khan; 2026-11-27; HTML §§5.1–5.5.
- **SIS:** ASR VALUE_OF_INFORMATION candidate; separate SCF MECHANISM_INTERACTION_EFFECT candidate; BGT, CSCI hypothesis only; DR/MI/IA/EG/MEAS/ID/BT; TARGET_VERIFICATION_OF_SOURCE_EVIDENCE_CONTRASTS; CL1/I2-local candidate/T2 performance-only (not T3/T4); provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/NULL: 4 passages/16 subsets, 4 deletion and 6 pairwise contrasts; 5 readers, 3 datasets, 900 evaluation questions, independent reference bank. At 32 responses corrected contrast error .025 vs .040 target-only (Holm p<.001); PPO .026 no supported advantage. Fixed passages, decoding, reference answer, shared templates; input intervention not internal mediation. Test unseen passage/task families and contradictory priors; SHARPENS; Must Read.

### SIS-CAND-20261202-06｜Rethinking Decomposition: A Controlled Pilot Study of Agentic Text-to-SQL
- **StudyVersionRecord:** https://arxiv.org/abs/2611.38183v1; Liao et al.; 2026-11-27; author reports IEEE Big Data acceptance; archival publication not verified; HTML §IV, Table II.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; separate ASR ACTION_SELECTION_EFFECT; BGT; MI/IA/DR/MEAS/ID/BT; MATCHED_DIRECT_VS_DECOMPOSITION_EXECUTION_ACCURACY_LATENCY; CL1/I2-local candidate/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** LIMIT/NULL: 100 custom + 62 BIRD questions; GPT-4.1 mini direct 86%, both decompositions 85%, paired CI [-4.4,+2.4] and [-7.5,+5.5] pp; forced decomposition 72–97/100 depending on model, latency >2x, 96.9% valid subquestions. Non-significance not equivalence, retries/composer and actual routing differ, limited questions. Matched compute and mandatory manipulation checks; CHALLENGES complexity assumption, not SIS; Must Read.

### SIS-CAND-20261202-07｜SIRCA: Root Cause Attribution in LLM Agent Trajectories via Static Interventions
- **StudyVersionRecord:** https://arxiv.org/abs/2611.38588v1; Jiang et al.; 2026-11-28; HTML §3.4, §4.1 and abstract.
- **SIS:** DESCRIPTIVE_ONLY diagnostic; SDR PROPAGATION_EFFECT/RECOVERY_EFFECT hypotheses; BGT; TD/MI/EG/MEAS/ID/BT; FEEDBACK_ANCHORED_STATIC_GRAPH_LOCALIZATION; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: static graph removal and LLM-scored hypothetical repairs, not executed counterfactuals. Relative localization gains 36.59% AG and 13.51% HC Who&When; wireless dataset 50 with multi-root annotations; judge dependence, graph validity, labels not causal gold. Compare targeted vs sham replay in frozen state; SHARPENS; Must Read.

### SIS-CAND-20261202-08｜RSI-Atlas: From Paper Chains to Verified Research Steps
- **StudyVersionRecord:** https://arxiv.org/abs/2611.38294v1; Xiao et al.; 2026-11-27; technical report preprint abstract.
- **SIS:** DESCRIPTIVE_ONLY instrument; SCF CAPABILITY_FRONTIER_SHIFT and ASR POLICY_VALUE future candidates; BGT; MEAS/EG/ID/BT/TD; FROZEN_PROTOCOL_RESEARCH_STEP_REPRODUCTION_AND_NOVELTY; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 7317 papers, 1236 citation chains, pilot 20 tasks/6 chains; two systems improve 12 and 10 tasks, operator code repairs separate; 3/12 improvements on two ablation chains contradict proposed mechanism, 6 routes match references. Public reference contamination, pilot size, evaluator/protocol and human repairs; hidden time-frozen references and independent reproduction; SHARPENS; Must Read.

### SIS-CAND-20261202-09｜Self-Improvement Memory Enables Continual Recursive Self-Improvement
- **StudyVersionRecord:** https://arxiv.org/abs/2611.18856v2 ; v1 https://arxiv.org/abs/2611.18856v1; Yu et al.; v1 2026-11-13, v2 2026-11-29, newly discovered revision; abstracts identical in checked fields, material revision not asserted.
- **SIS:** ASR POLICY_VALUE candidate; BGT; DR/TD/EG/MEAS/ID/BT; OPTIMIZER_EDIT_HISTORY_TRANSFER_VS_HARNESS_ONLY; CL1/I1/T2 performance-only; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: across four domains stores rationale, prediction, outcomes and context for optimizer; coding ten paired independent source runs +2.36 points p=.003 vs harness-only. Source history info volume, compatible target selection and lifecycle costs; random/sham history, held-out task families and fixed transfer budget; SHARPENS; Must Read.

### SIS-CAND-20261202-10｜StateForge: Synthesizing Verifiable Long-Horizon Data for Tool-Using Agents via State-Change Supervision
- **StudyVersionRecord:** https://arxiv.org/abs/2611.38108v1; Fei et al.; 2026-11-27; abstract.
- **SIS:** SCF CAPABILITY_FRONTIER_SHIFT candidate; separate SDR RECOVERY_EFFECT hypothesis; BGT; MI/TD/EG/MEAS/ID/BT; STATE_CHANGE_SUPERVISION_VS_REFERENCE_CALL_MATCHING; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/Implementation: 544 executable environments, 1697 tasks, mean 69 calls; 4B model reports 91.17% tau2 macro success, 43.33% DeepPlanning Shopping, 27.25% BFCL-v3 multi-turn overall. Generated state definition and reward share assumptions, training package/data confounding; independent state gold and matched training, alternative valid paths; SHARPENS; Worth Skimming.

P0 025/028/029 nine provisional claim splits: [audit](evidence-map/audits/SIS_P0_Reaudit_2026-12-02.md). No final promotion or spec edit.


---

## 2026-12-03 Daily candidate intake (Dec 2 announcement and delayed ICML proceedings)

### SIS-CAND-20261203-01｜The Value of Variance: Mitigating Debate Collapse in Multi-Agent Systems via Uncertainty-Driven Policy Optimization
- **StudyVersionRecord:** https://proceedings.mlr.press/v306/tang26n.html ; arXiv:2602.07186 (2026-02-06); Tang et al.; ICML 2026, delayed registry discovery, official proceedings abstract.
- **SIS:** SDR TRAJECTORY_EFFECT hypothesis for uncertainty dynamics; separate ASR POLICY_VALUE for trained mitigation; BGT; TD/DR/IA/MEAS/ID/BT; UNCERTAINTY_PENALTY_BY_DEBATE_ACCURACY; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: intra/inter/system uncertainty metrics and training penalizing contradictions/conflict/low confidence; reported accuracy improvement. Consensus may suppress valid minority evidence; no independent mediator identification. Match budgets, test planted correct dissent and wrong consensus; SHARPENS; Worth Skimming.

### SIS-CAND-20261203-02｜Freehand: The Bitter Lesson Comes to Agent Harnesses
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02442v1 ; Zeng et al.; 2026-12-01; HTML §5.2, Appendix E/G.4 Tables 7,13.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; BGT; CSCI CAPABILITY_REGIME_MODERATION hypothesis; MI/IA/TD/MEAS/ID/BT; CONTROL_DELEGATION_BY_MODEL_TIER; CL1/I2-local candidate/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: 11 frontier settings +5.1 pp mean, 49% lower cost vs first-party; lower-tier reversal; 63 shared TB4 tasks, five rounds; Claude DiD +13.7 pp (95% CI 4.1,23.5); GPT family +8.3 (-1.6,18.1); pooled +11.0 (3.7,18.6). Model tier is not independently measured capability; multiple presets, interfaces, prices and task budgets. Independently probe component capabilities and factorially vary delegation, information and resource constraints; SHARPENS; Must Read.

### SIS-CAND-20261203-03｜EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02431v1 ; Tian et al.; 2026-12-01; HTML §§3,4.4,5.
- **SIS:** ASR POLICY_VALUE; BGT; DR/EG/MEAS/ID/BT/TD; PREFERENCE_MINING_AND_EVALUATOR_EVOLUTION_HELDOUT_AGREEMENT; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: 19 domains, 69.6% decisive-pair accuracy, +8.0 pp Seed/+5.5 pp GEPA under matched budgets; independent blind downstream tie-aware preferences 60.8% revision/59.1% training vs Seed in four domains, fixed configurations; no cross-domain evaluator transfer. Test independent expert gold, disjoint preference pools, reward exploitation and subgroup measurement invariance; SHARPENS; Must Read.

### SIS-CAND-20261203-04｜Self-Evolve Safely: Quantifying and Mitigating Misevolution in Multimodal Agents with Uncertainty and Intent
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02376v1 ; Bilsel et al.; 2026-12-01; HTML §§3,6.1.
- **SIS:** SDR LONG_HORIZON_EFFECT candidate for degradation; separate ASR POLICY_VALUE for mitigation; BGT; TD/DR/EG/MEAS/ID/BT; INTENT_UNCERTAINTY_GATED_MISEVOLUTION; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: ADAPT reportedly reduces misevolution up to 65 pp across model/tool/workflow/memory pathways; language vs numerical intervention boundary. Judge dependency explicitly acknowledged, uncertainty may reflect valid action multiplicity, maximum not average; no general longitudinal safety guarantee. Independent behavioral gold, false alarms, equal budgets, randomized repair; SHARPENS; Must Read.

### SIS-CAND-20261203-05｜ReBranch: Self-Evolving Agents through Retrospective Branching
- **StudyVersionRecord:** https://arxiv.org/abs/2612.01870v1 ; Deng et al.; 2026-12-01; HTML abstract and §1 fixed-failure experiment summary.
- **SIS:** ASR INTERVENTION_LOCUS_SELECTION_EFFECT candidate; separate SDR RECOVERY_EFFECT; BGT; DR/TD/MI/MEAS/ID/EG/BT; RETROSPECTIVE_REPLACEMENT_VS_MATCHED_POSITION_RERUN; CL1/I2-local candidate/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: Qwen3-4B three environments direct 78.1%, one revision 88.3%; +1.7/+8.7 pp vs GRPO; 200 fixed failures, replacement beyond same-position rerun. Replayability, hindsight, shared terminal reward, additional execution budget and task dependence; compare randomized locus, sham action, independent gold and original correct trajectory damage; SHARPENS; Must Read.

### SIS-CAND-20261203-06｜Trajectory-Cost Optimization for Multi-Stage LLM Routing with Finite-Sample Deployment Guarantees
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02027v1 ; Li et al.; 2026-12-01; abstract; authors report AAAI 2027 acceptance, formal archive not verified.
- **SIS:** ASR SELECTIVE_ACTION_UTILITY / separate REGULATION_NET_VALUE candidate; BGT; DR/MEAS/ID/EG/BT; CERTIFIED_TRAJECTORY_COST_RISK_COVERAGE; CL0 theoretical/I0/T0; CL1 empirical/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: BABR optimizes cost on finite acyclic model graphs, commit/continue/defer with independent finite-sample selective-risk and coverage certification; reported improvements vs topology-matched baselines. Theorems not fully audited; calibration distribution, policy class, costs and human deferral validity limit claims. Test target shifts, unseen graph, independent risk denominators and lifecycle cost; SHARPENS; Must Read.

### SIS-CAND-20261203-07｜The Harm Audits Can't See: How Reward-Model Bias Reaches Users
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02240v1 ; Wang et al.; 2026-12-01; abstract.
- **SIS:** DESCRIPTIVE_ONLY measurement; SCF CAUSAL_MECHANISM_EFFECT candidate for reward-selector input manipulation; BGT; MI/MEAS/ID/EG/BT; REWARD_INPUT_SWAP_BY_SELECTED_ANSWER_ACCURACY; CL1/I2-local candidate/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT/NULL: PickGap swaps question variant seen by reward model while comparing selection on policy-generated responses; AAVE case three tasks/five reward models worse selected answers in 15/15 settings, 12 favorable score-audit settings; SameSay improves 13/15, augmentation improves audit metric not answers. Dialect equivalence, candidate generator, task scoring and group generalization; independently validate semantic equivalence and outcome gold; SHARPENS; Must Read.

### SIS-CAND-20261203-08｜Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02356v1 ; Lin et al.; 2026-12-01; abstract.
- **SIS:** SCF CAPABILITY_FRONTIER_SHIFT candidate; separate ASR POLICY_VALUE hypothesis; BGT; CSCI hypothesis; MI/IA/DR/EG/MEAS/ID/BT; MEDICAL_COMPONENT_COMPOSITION_BY_TASK_VALIDITY; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/Implementation: >10000 standardized components, relation graph and evaluator-guided revisions; five case studies, viral taxonomy 85.8 vs 76.0 macro-F1 comparator, PD-L1 ICC .930 vs pathologists. Case selection, component/reuse/evaluator confounding, ICC not clinical agreement at treatment thresholds; test independent patient-level gold, held-out sites and matched resource comparison; SHARPENS; Worth Skimming.

### SIS-CAND-20261203-09｜AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02354v1 ; Choube et al.; 2026-12-01; abstract.
- **SIS:** ASR POLICY_VALUE; BGT; DR/TD/MI/MEAS/ID/BT; TEMPLATE_VS_OPEN_EXPLORATION_POSTTRAINING_VALUE; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: common five-hour budget, MIMIC-IV ICD prediction, template highest mean across macro-F1/precision/recall; missing scores 48% baseline, 9% literature-open, 0% template; ~72x and 11x fewer LLM tokens. Different search spaces/information, single task/model, missing outcomes and cost denominator; intention-to-treat evaluation incl failed trials, equal resource and independent cohorts; SHARPENS; Must Read.

### SIS-CAND-20261203-10｜Evaluating Open-Ended Decision-Making with LLM-as-Environment
- **StudyVersionRecord:** https://arxiv.org/abs/2612.02437v1 ; Choi et al.; 2026-12-01; abstract.
- **SIS:** DESCRIPTIVE_ONLY measurement; SDR LONG_HORIZON_EFFECT and ASR POLICY_VALUE hypotheses; BGT; TD/DR/MEAS/ID/EG/BT; SIMULATOR_VALIDITY_AND_APPROXIMATE_ORACLE_GAP; CL1/I1/T1; provisional first coder, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: expert-prompted LLM umpires predict state transitions in career/startup/NFL environments, calibrated and checked on held-out human/LLM ratings and history; strongest close 37.1–69.1% of approximate oracle utility gap. Simulator biases, shared models, subjective outcomes and lack of observed real counterfactuals; independently test prospective predictions, simulator swap and known dynamics; SHARPENS; Must Read.

P0 069/083/085 nine provisional claim splits: [audit](evidence-map/audits/SIS_P0_Reaudit_2026-12-03.md). No final promotion or spec edit.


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

---

## SIS Daily Literature Update｜2026-12-05
Base f704b96598f5816793eeb2ffcafd40c687654faf. Retrieved master (103530 chars), complete registry, queue, P0 map/schema and Dec 4 daily/audit. Dec 4 arXiv cs.AI new listing 419 total, 113 primary; recent 285 new/cross-listed. Focused search across arXiv, ACL, PMLR, OpenReview/NeurIPS, journal and official author/technical sources, not exhaustive. Eight Dec 2–3 submitted preprints plus one May preprint newly discovered via NVIDIA Dec 3 page. No confirmed new peer-reviewed version this run; AXPO conference listing on author institution page not independently archived. Three new papers selected HTML sections; others primary abstract. Full registry checked by exact title/ID. No independent reproduction or second coder. Knowledge compression 2612.04372 temporarily quarantined (abs Nov 23 vs Dec identifier; announcement Dec 4, not necessarily fraud/error, reconcile metadata). Existing Oracle-State Intervention and When Failures Propagate excluded, Control-Data Flow Separation SIS-LIT-010 lineage https://arxiv.org/abs/2609.00621 and https://aclanthology.org/2026.findings-emnlp.2198/ recorded here, no duplicate or status promotion. Technical/community mirror of Waiting for Gödel discovery-only; no independent reproduction.

## 2026-12-05 candidate intake

### SIS-CAND-20261205-01｜Waiting for Gödel: Do Self-Improving Agents Improve at Improving?
- **StudyVersionRecord:** https://arxiv.org/abs/2612.06167 ; Surina et al.; Dec 3; §§3.2–3.4, 4, Appendix A.5.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate (evolved editor vs initial on shared targets); separate SDR LONG_HORIZON_EFFECT candidate for task trajectory; BGT; CSCI hypothesis; MI/TD/MEAS/ID/EG/BT; COMMON_TARGET_EDITOR_ADVANTAGE; CL1/I2-local candidate/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** NULL/LIMIT/INSTRUMENT: five models, three benchmarks; self-editing improves validation performance but evolved editors do not consistently make better edits; fewer tokens per edit. Same target/history/budget; aggregate validation scores feed search, lineage target selection, fixed weights and restricted edit scope limit generalization. Matched independent target families, frozen driver, sham edit, repeat independent seeds and count all cost. SHARPENS; Must Read.

### SIS-CAND-20261205-02｜Self-Modification Without Self-Improvement? Self-Applying Improvers under Matched Budgets in LLM-Driven Algorithm Design
- **StudyVersionRecord:** https://arxiv.org/abs/2612.04773 ; Zhao and Ou; Dec 3; abstract, §3.6 and study structure.
- **SIS:** ASR POLICY_VALUE (self-applying vs fixed stateful driver); separate SDR LONG_HORIZON_EFFECT candidate; BGT; DR/TD/MI/MEAS/ID/BT; MATCHED_NESTED_CALL_CAP_RECURSIVE_POLICY_GAIN; CL1/I2-local candidate/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** NULL/LIMIT: six pseudo-Boolean problems, 30 paired blocks at generation 5, delta .003 (90% CI -.027,.032), within prespecified ±.05; higher cap -.019 (90% CI -.036,-.002); weaker seed -.055 (95% CI -.107,-.003). One model non-thinking mode; calls not identical token/time cost, selected utility noisy, plan and deviations not independently audited. Replicate across model/seed/task and cost. CHALLENGES universal benefit; Must Read.

### SIS-CAND-20261205-03｜Causal Claim-to-Trust Graph: Calibrating Long-Horizon Trust from Claim-Level Failure Provenance
- **StudyVersionRecord:** https://arxiv.org/abs/2612.04824 ; Jayshree et al.; Dec 3; §§4–7, Tables 8–10.
- **SIS:** ASR POLICY_VALUE; separate SDR TRANSITION_EFFECT candidate for trust updates; BGT; CSCI hypothesis; DR/TD/EG/MEAS/ID/BT; CAUSE_SCOPED_TRUST_UPDATE_AND_DELEGATION_REGRET; CL1/I2-local candidate/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/NULL: 200 tasks/800 matched episodes; true-cause rule TCE .068→.024, graph alone not consistently better than skill-conditioned memory, inferred causes weaker; utility .835→.846 oracle vs outcome-only, .840 inferred. Cause labels privileged, benchmark utility and short episodes; task success barely changes. Compare real diagnostic probes vs equal-cost skill memory, test unknown causes and deployment. SHARPENS; Must Read.

### SIS-CAND-20261205-04｜Search Pathology Diagnosis for Automated Discovery
- **StudyVersionRecord:** https://arxiv.org/abs/2612.05687 ; Cheong Liang Chuen et al.; Dec 3; abstract; author-reported NeurIPS workshop acceptance unverified.
- **SIS:** DESCRIPTIVE_ONLY diagnostic measurement; ASR POLICY_VALUE candidate for memory intervention; SDR TRAJECTORY_EFFECT hypothesis; BGT; TD/MI/EG/MEAS/ID/BT; SEARCH_TRACE_REDUNDANCY_AND_GROUNDING_DETECTORS; CL1/I1/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: provenance hypergraph records possible influence, redundant rediscovery and poorly grounded next steps; five detector meta-evaluation sets; Erdős minimum overlap task reaches baseline final score with 28% fewer solutions on three-run mean, another intervention failed. Graph edges not causal truth; solution counts not full cost, small n. Randomized/sham repair, matched total budget and blinded new tasks. SHARPENS; Must Read.

### SIS-CAND-20261205-05｜SKILLTIDE: Managing the Tencent Machine Learning Platform Agent with Evolving Skills
- **StudyVersionRecord:** https://arxiv.org/abs/2612.04441 ; Zhou et al.; Dec 2, Dec 4 listing; abstract.
- **SIS:** ASR POLICY_VALUE candidate; observed production trend DESCRIPTIVE_ONLY; BGT; DR/TD/EG/MEAS/ID/BT; GOVERNED_SKILL_EVOLUTION_PRODUCTION_DEFICIENCY_RATE; CL1/I1/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation/LIMIT: six-month deployment, 1277 monthly active users/30 teams; skill deficiencies 15.29%→3.05% over last three months, deficiency-free tasks 68.75%→89.19% within six weeks, >87% thereafter. Uncontrolled temporal trend, case mix, tool changes, feedback selection and simulated writes. Randomized staggered rollout, stable case mix, independent outcome check and rollback. SHARPENS; Must Read.

### SIS-CAND-20261205-06｜Causal Semantic Communications via Constructive Abstractions
- **StudyVersionRecord:** https://arxiv.org/abs/2612.05427 ; Di Poce et al.; Dec 3; abstract.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/IA/MEAS/ID/BT; INTERVENTIONAL_CAUSAL_ABSTRACTION_VS_PREDICTIVE_COMPRESSION; CL1/I1/T1 (synthetic shift, no established causal transport). Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: constructive linear causal abstraction from intervention regimes versus information bottleneck on synthetic control with shifts and hidden confounders. Linear structure, availability of interventional samples, channel noise and compression rate matter; no direct transfer to text/LLM. Equal rate, equal intervention budget, novel mechanisms and nonlinear tests. SHARPENS; Must Read.

### SIS-CAND-20261205-07｜RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement
- **StudyVersionRecord:** https://arxiv.org/abs/2612.05815 ; Wu et al.; Dec 3; abstract.
- **SIS:** SCF CAPABILITY_FRONTIER_SHIFT candidate; separate SDR RECOVERY_EFFECT candidate; BGT; MI/TD/EG/MEAS/ID/BT; TYPED_STATE_BINDING_RELOAD_AND_REVERT_COST; CL1/I1/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation/LIMIT: 1 GPU edits 1.00–2.22s, 4 GPU median reload 5.18s; 4–12h campaigns across 3 models; 12 corrupting kernels blocked, cold-start defect identified. Engineering outcome not proof of improved editor; compare equivalent state and full validation/restart cost, different hardware/failure patterns. SHARPENS; Worth Skimming.

### SIS-CAND-20261205-08｜HealthOpsBench: Administrative Work in Outpatient Neurology
- **StudyVersionRecord:** https://arxiv.org/abs/2612.06078 ; Malik et al.; Dec 3; abstract.
- **SIS:** DESCRIPTIVE_ONLY; SCF ORGANIZATION_EFFECT candidate for API vs GUI; BGT; CSCI hypothesis; MI/IA/EG/MEAS/ID/BT; EVIDENCE_RECONCILIATION_AND_INTERFACE_CONDITIONED_ADMIN_COMPLETION; CL1/I1/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 40 de-identified real-practice derived tasks, 6 models x3 attempts; best 46.7% completion, API access to same charts helps GUI-weak models, best 56% in ablation. Simulated portals, small neurology sample, API changes access cost, no clinical outcome. Paired common information/permissions, independent human administrative Gold, held-out institutions. SHARPENS; Worth Skimming.

### SIS-CAND-20261205-09｜Agent Explorative Policy Optimization for Multimodal Agentic Reasoning
- **StudyVersionRecord:** https://arxiv.org/abs/2605.28774 ; Kang et al.; May 27 preprint; NVIDIA official Dec 3 page lists NeurIPS 2026, proceedings/OpenReview exact record not independently verified.
- **SIS:** ASR POLICY_VALUE candidate for training-time selective resampling; separate SCF CAUSAL_MECHANISM_EFFECT candidate for training package; BGT; DR/MI/TD/MEAS/ID/BT; FAILED_TOOL_GROUP_CONDITIONAL_RESAMPLING; CL1/I1/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: ~30% rollouts try tools, ~40% of questions with attempted tool subgroup all wrong; fix reasoning prefix and resample tool suffix with uncertainty selection; nine benchmarks, three scales; 8B +1.8pp average Pass@1/4 vs SFT+GRPO. Extra rollout budget, prefix selection, reward and task mix confound; matched resampling and independent test. SHARPENS; Worth Skimming.

## Synthesis / proposed experiments
1. Separate editor capability from target task reward: common-target editor swaps and equal-budget stateful frozen driver, independent task-family heldout. Measure meta gain and lifecycle cost separately; no assumed acceleration.
2. Failure cause scope and persistence matter: true cause vs inferred cause vs skill-conditioned baseline, randomized probe and actual delegation utility; oracle not deployable.
3. Search trace edges indicate possible influence, not causality: perturb candidate dependencies and compare targeted vs sham repair.
4. Representation must retain causal response and executable state identity, not only text or score; compare equal-rate abstractions, cold/warm replay and independent rollback verification.
5. Production trends and interface benchmarks require stable case mix, independent Gold and actual outcomes; no inferred clinical benefit.
Impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0. §§22–38, 53–54, 58–62, 65–82, 91–94 express task capability vs editor capability, conditional policy, trajectory, state and causal transport. No evidence for RA1/RA6/FR5. Proposed experimental operational estimands, not new normative primitives. P0 058/093/099 nine first-coder claims; no final promotion. [Audit](../evidence-map/audits/SIS_P0_Reaudit_2026-12-05.md).


---

## SIS Daily Literature Update｜2026-12-06
Base ab6e4a5fcc3e299dbfe67d4203d89a69340c1c3e. Latest cs.AI recent announcement remains Fri Dec 4 (285 primary/cross-listed); Sunday Dec 6 run focuses on delayed discovery, not claims of newly posted Sunday papers. Read master (blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4), registry (479317 chars), P0 queue, P0 map, ClaimRecord YAML and Dec 5 update/audit. Focused searches of arXiv, ACL Anthology, PMLR/ICML, NeurIPS official listings, OpenReview and journals/project sources; not exhaustive. OpenReview browser challenge prevented full audit of MLRC entries. Nine paper candidates (six Dec 3 preprints announced Dec 4, three archival/delayed journal/conference papers) and one separate primary technical report. Title/identifier dedup against full registry; no new permanent study numbers. All coding provisional first coder, no independent reproduction, no adjudicated promotion. RLVR arXiv claims EACL 2026 acceptance but exact archive not found; retain preprint status. ORacle exact earlier preprint lineage unresolved; do not conflate with unrelated Perioperative ORACLE RCT.

### SIS-CAND-20261206-01｜A foundation model for proactive, personalized and counterfactual-guided intraoperative care
- **StudyVersionRecord:** https://www.nature.com/articles/s41551-026-01847-9 ; Ghanem et al.; Nature Biomedical Engineering, Dec 2; abstract/overview. Earlier preprint not confirmed.
- **SIS:** DESCRIPTIVE_ONLY prediction; SDR TRAJECTORY_EFFECT and ASR POLICY_VALUE hypotheses; BGT; TD/MEAS/ID/BT/DR; FORECAST_EXTERNAL_HOSPITAL_AND_SIMULATED_RISK_SHIFT; CL1/I1/T1 (external predictive validation, no causal transport). Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 29M intraoperative minutes, >168k procedures; forecasting r .70-.83, external r .72-.87; hypotension AUROC .90/AUPRC .46. Simulated vasopressor changes move 20.1% of high-risk patients to lower predicted AKI risk strata, not observed treatment effect. Confounding by indication, policy feedback, site differences and simulator validity. Prospective randomized policy comparison with actual clinical outcomes. SHARPENS; Must Read.

### SIS-CAND-20261206-02｜Large Language Model Agents Are Not Always Faithful Self-Evolvers
- **StudyVersionRecord:** https://proceedings.mlr.press/v306/zhao26aw.html ; Zhao et al.; ICML July 6–11, delayed discovery; arXiv:2601.22436 https://arxiv.org/abs/2601.22436 (Jan 30 v1); official proceedings abstract, same study.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/EG/MEAS/ID/BT; RAW_VS_CONDENSED_EXPERIENCE_BEHAVIORAL_DEPENDENCE; CL1/I1/T1; CSCI hypothesis only. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: controlled interventions on raw and condensed experience, four frameworks, 13 backbones and nine environments in formal version (earlier abstract 10 backbones). Raw experience affects behavior more consistently; condensed experience often ignored or misused. Content, prior sufficiency, processing and budget may differ; abstract not enough for CL2 or mediation. Equal-information compression, randomized experience swaps, matched budget and independent tasks. SHARPENS; Must Read.

### SIS-CAND-20261206-03｜Conformal Policy Control
- **StudyVersionRecord:** https://proceedings.mlr.press/v306/prinster26a.html ; Prinster et al.; ICML July 6–11, delayed discovery; https://arxiv.org/abs/2603.02196 (Mar 2), same study; primary abstracts.
- **SIS:** ASR SELECTIVE_ACTION_UTILITY candidate; BGT; DR/MEAS/ID/BT; REFERENCE_POLICY_CALIBRATED_RISK_CONSTRAINED_EXPLORATION; conditional theory CL0/I0/T0, experiments CL1/I1/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: safe reference policy regulates a new untested policy using conformal calibration, finite-sample risk guarantee under stated assumptions, nonmonotone bounded loss; QA and biomolecular engineering examples. Calibration population, exchangeability/assumptions, bounded loss, reference safety and deployment drift require full theorem review. Compare equal risk/compute to fixed reference and independent shift tests. SHARPENS; Must Read.

### SIS-CAND-20261206-04｜EVA-Reason: Learning Adaptive Evidence Acquisition for Neuroimaging Reasoning
- **StudyVersionRecord:** https://arxiv.org/html/2612.06066v1 ; Abbasi et al.; Dec 3, Dec 4 listing; §§5, D.5–D.6 Table 17.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate for returned evidence; ASR POLICY_VALUE candidate for sequential acquisition; BGT; CSCI hypothesis; MI/DR/EG/MEAS/ID/BT; QUANTITATIVE_EVIDENCE_VALUE_AND_SEQUENTIAL_ACQUISITION_GAIN; CL1/I2-local candidate/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/NULL: CNN .962 balanced accuracy, linear probe .897, direct generation .333, language tuning .743 in controlled probe task; nine models tool ON/OFF. Full model L3 89.3%, static oracle evidence 88.9%, one-shot 84.9%; full vs one-shot +4.4pp CI [-.9,9.9], Holm p=.15. Teacher-only sequential 91.6% vs one-shot +6.7pp, adjusted p=.028, differing acquired-value budgets. Same-cohort value swap frozen replay 89.3→69.8%; not internal mediation or clinical utility. Benchmark labels, scoring, teacher/judge dependency and resource matching. Randomize measurement identity/value and budget; external patient-level gold. SHARPENS; Must Read.

### SIS-CAND-20261206-05｜RLVR Makes Agents Win More, but Not Necessarily Reason More Reliably
- **StudyVersionRecord:** https://arxiv.org/html/2612.06002v1 ; Lu et al.; Dec 3, Dec 4 listing; §§3–4 and App C.2 Table 7; claimed EACL 2026 acceptance not independently confirmed.
- **SIS:** SDR TRAJECTORY_EFFECT candidate for turn reliability; DESCRIPTIVE_ONLY within-checkpoint association; BGT; TD/MEAS/ID/EG/BT; TURN_RELIABILITY_VS_CHECKPOINT_AND_OUTCOME; CL1/I1/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** LIMIT/INSTRUMENT: grounding, action coherence and temporal consistency; across-checkpoint co-improvement does not imply within-checkpoint reliable traces; late-turn degradation even in successes. Judge human-agreement kappa varies (ScienceWorld action coherence .42, grounding .83). Length, selection, first-turn convention, judge errors, visible trace not latent causal reasoning. Randomized state perturbation and independent human labels, fixed horizon, matched checkpoint. SHARPENS; Must Read.

### SIS-CAND-20261206-06｜Diagnosing State Validity in Agent-Generated Code
- **StudyVersionRecord:** https://arxiv.org/html/2612.05893v1 ; Kaushik et al.; Dec 3, Dec 4 listing; §§2–4, 7, Appendix B.
- **SIS:** DESCRIPTIVE_ONLY verifier false-positive witnesses; SDR RECOVERY_EFFECT candidate for targeted state edits; BGT; TD/MI/EG/MEAS/ID/BT; LOCAL_STATE_EDIT_RESTORES_INDEPENDENT_WITNESS_VALUE; CL1/I2-local candidate/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** LIMIT/INSTRUMENT: 15 retrospectively selected accepted incorrect programs on seven tasks; eight localized state defects, six targeted repairs restore witness value, two show missing/merged histories without repair. Five switch fallback to exact branch; two unresolved at varying depth. Independent proofs/oracles/simulator; no global correctness or prevalence estimate. Prospective unbiased sample, oracle and mutation checks, targeted vs sham repair. SHARPENS; Must Read.

### SIS-CAND-20261206-07｜The Price of Decoupling Recommendation and Exploration in Hybrid Policy Identification
- **StudyVersionRecord:** https://arxiv.org/abs/2612.05912v1 ; Wang et al.; Dec 3, Dec 4 listing; abstract only.
- **SIS:** ASR VALUE_OF_INFORMATION and POLICY_VALUE candidates; BGT; DR/MEAS/ID/BT; JOINT_POLICY_RECOMMENDATION_AND_CERTIFICATION_COST; conditional theorem CL0/I0/T0; simulated result CL1/I1/T0. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** LIMIT/SUPPORT: finite-horizon partially covered tabular MDP near fixed-confidence certification boundary; reported square-root log(1/delta) episode scaling, cost of decoupled offline choice vs joint online exploration; 55,500 simulated certified trajectories, >10x cost inflation in certain partial-data conditions. Asymptotic rate, coverage, finite horizon, transition model; not generic LLM guarantee. Audit theorem and test small known MDP, equal error tolerance and cost. SHARPENS; Must Read.

### SIS-CAND-20261206-08｜S2Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models
- **StudyVersionRecord:** https://arxiv.org/html/2612.06133v1 ; Bai et al.; Dec 3, Dec 4 listing; §4.7 and abstract.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate for historical information intervention; BGT; MI/TD/MEAS/ID/BT; HISTORY_SWAP_ACTION_TARGET_SWITCH; CL1/I2-local candidate/T1; real-platform performance not causal transport. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: multi-scale memory, representation-preserving adaptation and past-event reconstruction; RoboTwin-MeM 96.3%, RMBench 85.3%, seven real-world settings 80.9%; history intervention reports 92% correct target switch and 86% both rollouts complete. Distinct endpoints, package intervention, synthetic cue swaps, task distribution, physical repeatability and matched cost. Matched identical current observation, randomize past cue, irrelevant cue and memory representation; measure action validity. SHARPENS; Must Read.

### SIS-CAND-20261206-09｜ESTA-Mem: Compiling Multi-Agent Trajectories into Auditable Memory for High-Resolution Visual Reasoning
- **StudyVersionRecord:** https://arxiv.org/abs/2612.05939v1 ; Yan et al.; Dec 3, Dec 4 listing; abstract.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; BGT; MI/IA/EG/MEAS/ID/BT; ROLE_CONDITIONED_EVIDENCE_RELATIONS_VS_MIXED_HISTORY; CL1/I1/T1. Provisional first coder; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation/LIMIT: compile observations and relationships into role-specific views, five high-res benchmarks; V-star +2.6pp, TreeBench +4.2pp vs baseline. Bundled representation/filtering; abstract claim no longer reasoning not complete cost audit; provenance not proven causal. Equal information/length role view vs flat log, shuffled links and independent fact gold. SHARPENS; Worth Skimming.

Separate primary technical report: [TraceMetis](https://arxiv.org/abs/2612.05953v1), Zhang et al., Dec 3, Dec 4 announcement. Reconstruct hierarchical goal trees with raw-action links and code checks; blind pairwise study of 14 users, 142 sessions, 78.7% judged helpful (86.8% for >450 actions). DESCRIPTIVE_ONLY/BGT; TD/EG/MEAS/ID/BT; HUMAN_RATED_TRACE_COMPREHENSIBILITY; CL1/I1/T1 provisional author-reported measurement, not independent replication or causal attribution. User selection, retrospective hindsight, subjective helpfulness, tree size confounds. Test false provenance and detection accuracy vs flat logs; Worth Skimming. NeurIPS official MLRC accepted list https://blog.neurips.cc/2026/11/04/mlrc-2026-announcing-the-accepted-papers/ flags WAREX and evidence trace auditing; OpenReview full content blocked; watchlist only (not evidence). Nature Medicine news https://www.nature.com/articles/s41591-026-04795-8 discovery/context only. BID-SPO already SIS-CAND-20261026-02. Official NeurIPS downloads https://neurips.cc/Downloads/2026 lists AXPO/AgentGrad; no formal proceedings claim or maturity change.

## Synthesis / proposed experiments
1. Separate access, decodability and causal action reliance: matched same-state history swaps, null cues, equal information and cost; test actual downstream behavior and independent gold.
2. Separate outcome success from trajectory validity: state-sufficiency witnesses, mutation tests, false-positive verifier examples, targeted vs sham repair; prospectively sample for prevalence.
3. Couple proposal and evidence acquisition under risk: compare joint vs decoupled certification with identical error tolerance, costs and shifted contexts; distinguish conditional theorem from deployment guarantee.
4. Distinguish predictive external validity from causal treatment transport; validate patient-level decision policy prospectively, not simulated clinical risk alone.
Impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0. §§9,20–21,23–38,53–54,58–59,65–68,74–82,91–94 cover state, information-conditioned policy, causal intervention, measurement and transport. No demonstrated uncovered estimand or nonreplaceable capability (RA1/RA6/FR5 not triggered). No normative change.

P0 064/090/098: [audit](evidence-map/audits/SIS_P0_Reaudit_2026-12-06.md). No final promotion.


---

## Daily literature intake｜2026-12-07

### SIS-CAND-20261207-01｜AgentSelect: Benchmark for Narrative Query-to-Agent Recommendation
- **StudyVersionRecord:** https://proceedings.mlr.press/v306/shi26ac.html ; https://arxiv.org/abs/2603.03761; Shi et al.; ICML July 6–11, PMLR 306, delayed discovery; preprint March 4, same lineage; abstracts.
- **SIS:** DESCRIPTIVE_ONLY for instrument; ASR ACTION_SELECTION_EFFECT hypothesis; BGT; DR/MEAS/IA/ID/BT; QUERY_CONDITIONAL_CONFIGURATION_RECOMMENDATION; CL1/I1/T2 performance-only candidate. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 111179 queries, 107721 configurations, 251103 positive-only interactions from >40 sources; controlled profile edits and unseen marketplace reported. Recommendation relevance is not execution utility; missing negatives, synthetic composition, popularity and catalog shift. Randomize actual execution of matched configurations, independent success/cost. SHARPENS; Worth Skimming.

### SIS-CAND-20261207-02｜Data Agent: Learning to Select Data via End-to-End Dynamic Optimization
- **StudyVersionRecord:** https://proceedings.mlr.press/v306/yang26bq.html ; https://arxiv.org/abs/2603.07433; Yang et al.; ICML July 6–11, PMLR 306, delayed discovery; March 8 preprint; abstracts.
- **SIS:** ASR POLICY_VALUE candidate; BGT; DR/TD/MEAS/ID/BT; TRAINING_STATE_CONDITIONED_SAMPLE_SELECTION_NET_VALUE; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: learned sample selection combining difficulty and uncertainty, adaptive weighting; reported >50% cost reduction on ImageNet-1k and MMLU at maintained performance. Full cost and variance not audited; repeated optimization across datasets not fixed policy transfer. Equal lifecycle compute, fixed/random/uncertainty-only and independent test. SHARPENS; Worth Skimming.

### SIS-CAND-20261207-03｜From Static Portfolios to Online Switching: Robust MaxSAT Stochastic Local Search with Trajectory-Aware Selection
- **StudyVersionRecord:** https://arxiv.org/html/2612.05946v1; Ye et al.; submitted Dec 3, Dec 4 listing; § online selection Tables 1–2.
- **SIS:** ASR ACTION_SELECTION_EFFECT candidate; BGT; DR/TD/MEAS/ID/BT; STATE_PRESERVING_ONLINE_SOLVER_SWITCH_NET_VALUE; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/NULL/LIMIT: 4 solvers × 2 tracks, AS or OAS improves mean score over best fixed config in 7/8; SATLike unweighted OAS .645 vs best .714; USWLS weighted AS .759 vs OAS .722. Prediction charged to time budget, solver state retained, train mse24/test mse23, one fixed seed per instance, nominal paired tests. Random/fixed schedule, fresh seeds, switching cost/state reset factorial. SHARPENS; Must Read.

### SIS-CAND-20261207-04｜Online Active Testing: Adaptive Importance Sampling for Unbiased Risk Estimation in Data Streams
- **StudyVersionRecord:** https://arxiv.org/abs/2612.05567v1; Schmutz et al.; Dec 3, Dec 4 listing; abstract only.
- **SIS:** DESCRIPTIVE_ONLY instrument; ASR VALUE_OF_INFORMATION/POLICY_VALUE candidate for sampling; BGT; DR/MEAS/ID/EG/BT; STREAMING_RISK_ESTIMATION_AT_LABEL_BUDGET; conditional theory CL0/I0/T0; empirical CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/SUPPORT: online adaptive importance sampling, variance criterion expected second loss moment; molecular simulation task requires ~35% labels to match uniform estimator accuracy vs oracle ~20%. Need positivity, known selection probabilities, conditional design and drift audit; not downstream decision utility. Compare uniform, uncertainty and loss-second-moment sampling under known streaming truth. SHARPENS; Must Read.

### SIS-CAND-20261207-05｜VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents
- **StudyVersionRecord:** https://arxiv.org/html/2612.05497v1; Sun et al.; Dec 3, Dec 4 listing; §4.3 and appendices referenced therein.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate for training; SDR TRAJECTORY_EFFECT hypothesis; BGT; MI/TD/MEAS/ID/BT; OBSERVATION_MASKING_AND_RESPONSE_FILTERING_ROBUSTNESS; CL1/I2-local candidate/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/NULL: full rollout then mask observations and exclude immediate following response loss; WebShop latest observation 4.60→43.87%, ALFWorld latest step 16.42→63.43%; unseen summary perturbation WebShop 13→44.47%, ALFWorld content truncation −5.22pp; some null comparisons. 3 WebShop seeds; training time 99.4 vs 103 min inconsistent direction across seeds. Training exposure/checkpoint selection, missingness distribution, loss filtering confound; factorial with equal rollout and independent corruption families. SHARPENS; Must Read.

### SIS-CAND-20261207-06｜CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows
- **StudyVersionRecord:** https://arxiv.org/html/2612.06015v1; Liu et al.; Dec 3, Dec 4 listing; §§3–5, App B.3, D.2 Table 8.
- **SIS:** DESCRIPTIVE_ONLY instrument; SCF CAPABILITY_FRONTIER_SHIFT hypothesis; BGT; MEAS/EG/ID/BT/TD; VISIBLE_VS_HELDOUT_PHYSICAL_LOAD_FEASIBILITY; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: 200 tasks, 11 agents, strongest 75% overall; 100 design tasks with 310 hidden load cases. Top reported design model visible feasibility 98%, offline 70%, 93.3% failures hidden-only. Rule-based isolated FEM, not physical specimen validation; load perturbation template, material assumptions, geometry and task distribution. Test unseen load families and independent simulation/physical gold. SHARPENS; Must Read.

### SIS-CAND-20261207-07｜FireAnt: Efficient on-device agentic phone control
- **StudyVersionRecord:** https://arxiv.org/abs/2612.06285v1; Jalalirad et al.; Dec 3, Dec 4 listing; abstract and HTML contents inspected.
- **SIS:** SCF ORGANIZATION_EFFECT/CAPABILITY_FRONTIER_SHIFT candidates; BGT; CSCI hypothesis; MI/IA/MEAS/ID/BT; API_INTERFACE_AND_PORTABLE_ACTION_LAYER_SYSTEM_FRONTIER; CL1/I1/T2 performance-only candidate. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation: jointly design API-first mock environment, structured action policy and portable adapter; same policy deployable without retraining; reported Pareto advantage on two benchmarks and on-device demonstration. Training data, modality, execution affordances, hardware and budget jointly change; not isolated API effect. Freeze executor and task, cross interface × training regime; compare target app outcomes. SHARPENS; Must Read.

### SIS-CAND-20261207-08｜See, Plan, Act: Aligning Task Progress and Action Execution in GUI Reinforcement Learning
- **StudyVersionRecord:** https://arxiv.org/abs/2612.05569v1; Liu et al.; Dec 3, Dec 4 listing; abstract only.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/TD/MEAS/ID/EG/BT; PROGRESS_AND_EXECUTION_CREDIT_ASSIGNMENT_GAIN; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: SPACE separates step progress and visual action feedback, 844 tasks with executable checks, 4 benchmarks; reported +14.3/+5.7pp over GRPO at 4B/9B. Reward/checker validity, training budget and credit components need full audit; not mediation. Factorial progress credit × execution credit with independent gold. SHARPENS; Worth Skimming.

### SIS-CAND-20261207-09｜Evaluating Enterprise Agents From the Traces They Leave
- **StudyVersionRecord:** https://arxiv.org/abs/2612.05459v1; Antonelli et al.; Dec 3, Dec 4 listing; abstract only.
- **SIS:** DESCRIPTIVE_ONLY instrument; BGT; TD/EG/MEAS/ID/BT; POSTHOC_TRACE_METRIC_VALIDITY_AND_COVERAGE; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/implementation: taxonomy 93 frameworks; Syllo-Eval reads existing traces with score provenance, 4 agents/3 benchmarks; human agreement and document relevance recovery reported; 800k-token comparison counts unscored lists as zero. Trace missingness, scoring coverage and evaluator overlap; not causal failure attribution. Inject hidden faults, report coverage and accuracy conditional on scoring separately. SHARPENS; Worth Skimming.

## Synthesis / proposed experiments
1. Distinguish unbiased monitoring from optimization or deployment value: online inverse-probability risk estimation with positive sampling propensities, independent calibration, drift and effective sample size checks.
2. Compare static selection, state-preserving switching and reset switching with equal full costs, fixed and random controls; negative results important.
3. Test representation robustness under controlled missing observations, not only full context; independent new missingness families and state-sufficiency checks.
4. Distinguish visible validation from hidden physical feasibility, measurement coverage from accuracy, and recommendation relevance from actual task utility.
Impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0. §§9,36,38,54,66–67,82,91–94 cover questions; no evidence requiring new canonical estimand or nonreplaceable capability. No normative change.

P0 065/071/080: [audit](evidence-map/audits/SIS_P0_Reaudit_2026-12-07.md). No final promotion.

---

## Daily update｜2026-12-08

### SIS-CAND-20261208-01｜Multi-large language model systems exhibit robust semantic collapse
- **StudyVersionRecord:** Kong et al.; Nature Machine Intelligence, published/version of record Dec 1; https://doi.org/10.1038/s42256-026-01345-2 ; abstract and extended data captions, full body subscription-restricted; earlier preprint not established.
- **SIS:** SDR LONG_HORIZON_EFFECT candidate; intervention claim ASR POLICY_VALUE candidate; BGT; TD/MI/DR/MEAS/ID/BT; CLOSED_LOOP_SEMANTIC_DIVERSITY_RETENTION; CL1/I1/T1. First coder provisional, no adjudicated promotion.
- **Evidence / boundary / kill test:** LIMIT/NULL/SUPPORT: lexical growth despite semantic convergence over 200–1000 rounds, 13 intervention implementations do not reliably restore semantic diversity. Extended Data Figs 3–5: typically 3 independent runs per model condition; repeated windows/pairs dependent; ten-agent condition only 30 rounds. Embedding diversity is not independently verified novelty or exploration utility; autoregression pathway hypothesis CL0, not demonstrated mediation. Test independent idea novelty, semantic oracle, external evidence injection and equal capacity. SHARPENS; Must Read.

### SIS-CAND-20261208-02｜Diagnosing Coordination Failures in Multi-Agent LLM Systems: Plan Visibility, Revision Timing, and Task-Specific Remedies
- **StudyVersionRecord:** Cao; https://arxiv.org/abs/2612.06884v1 ; Dec 4 submission, Dec 7 discovery; abstract.
- **SIS:** SDR TRAJECTORY_EFFECT candidate; SCF MECHANISM_INTERACTION_EFFECT hypothesis for visibility × timing; ASR POLICY_VALUE hypothesis for task-specific remedies; BGT; TD/IA/DR/MEAS/ID/BT; VISIBILITY_BY_REVISION_TIMING_GOAL_ATTAINMENT; CL1/I1/T1. First coder provisional, no adjudicated promotion.
- **Evidence / boundary / kill test:** LIMIT/SUPPORT: 1,817 simulated organizations of 14 components, two model regimes, simultaneous full visibility reduces attainment vs isolation by 41 and 15 pp; sequential revision >97% on congestion/commons. Aggregate overshoot vs withdrawal are task-specific accounts, mediator not isolated. Boundary: synchronous updates, shared objective, congestion response, model, information structure. Test factorial timing × visibility × correction scaling with independent seeds and matched resources. SHARPENS; Must Read.

### SIS-CAND-20261208-03｜Learning an Independent Repair Agent from Counterfactual Rollouts
- **StudyVersionRecord:** Li et al.; https://arxiv.org/html/2612.07560v1 ; Dec 4 submission, Dec 7 listing; §§4.2–4.5 Tables 3–5.
- **SIS:** ASR INTERVENTION_LOCUS_SELECTION_EFFECT / POLICY_VALUE candidates; separate SDR RECOVERY_EFFECT candidate; BGT; DR/TD/MI/MEAS/ID/EG/BT; COUNTERFACTUAL_REPAIR_SELECTION_NET_GAIN; CL1/I2-local candidate/T2 performance-only candidate (site-held-out protocol). First coder provisional, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: fixed executor and paired branch outcomes, at comparable token budgets CORA vs matched editor AppWorld 50.4 vs 49.2%, WebArena 46.7 vs 44.4%, OSWorld 56.4 vs 54.0%; executor-only lower-cost reference not matched. Always propose 51.1% at 430k vs 50.4% at 300k tokens. WebArena site-held-out 45.0 vs matched editor 42.6%; different ID/OOD denominators, no causal invariance. Boundaries: resettable state, training cost, downstream stochasticity, repair risk. Compare sham repair/same-state resampling, repeated continuation, independent harm and full cost. SHARPENS; Must Read.

### SIS-CAND-20261208-04｜Which Facts Deserve a Second Look? Certificate-Guided Evidence Reinspection for Neuro-Symbolic LLM Reasoning
- **StudyVersionRecord:** Nguyen et al.; https://arxiv.org/html/2612.07766v1 ; Dec 4, Dec 7 listing; §§6.2–6.3 Tables 2–3 and Limitations.
- **SIS:** ASR VALUE_OF_INFORMATION / ACTION_SELECTION_EFFECT candidates; SCF CAUSAL_MECHANISM_EFFECT hypothesis; BGT; DR/MI/EG/MEAS/ID/BT; CERTIFICATE_GUIDED_ATOM_REINSPECTION_VALUE; CL1/I1/T1. First coder provisional, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/NULL signal: Boolean rule over partial evidence, subset-minimal certificates and decision-relevant unknowns; Hearsay n94 and personal jurisdiction n50: full .840/.900 vs no reinspection .777/.840; random at similar budgets .833/.888, differences not tested for significance; vs all-fact 24–31% fewer atoms, 6–8% fewer tokens. Rule cards not expert-reviewed; quotation match not truth; one backbone for ablation. Test rule/fact corruption, matched random and independent expert truth, including incorrect certificates. SHARPENS; Must Read.

### SIS-CAND-20261208-05｜Beyond Query Resampling: Reference-Pool Intervals for System Differences under LLM Relevance Judgments
- **StudyVersionRecord:** Shao; https://arxiv.org/html/2612.07802v1 ; Dec 4, Dec 7 listing; §6.2 Table 5, §4.
- **SIS:** DESCRIPTIVE_ONLY measurement; ASR SELECTIVE_ACTION_UTILITY hypothesis for subsequent decisions; BGT; MEAS/ID/EG/BT; JUDGE_POOL_CONDITIONAL_SYSTEM_DIFFERENCE_INTERVAL_COVERAGE; CL1/I1/T1. First coder provisional, no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: TREC DL2023 33 judges, 7 teams, 25 queries, 25 systems. Table 5 single judge/10 queries same-pool without replacement: coverage .844→.978, half-width .082→.127. Team bisection with replacement post hoc .805→.941, at k=5 .861→.907. Pool-defined target not human truth or future query population, panel dependence and shift, wider intervals. Test independent human gold, crossed query/judge/system design, held-out families and decision errors. SHARPENS; Must Read.

### SIS-CAND-20261208-06｜Minimalist Recursive Self-Improvement: Autonomous Strategy Evolution and Its Stability Limits
- **StudyVersionRecord:** Lu et al.; https://arxiv.org/abs/2612.07676v1 ; Dec 4, Dec 7 discovery; abstract, HTML contents.
- **SIS:** SCF CAPABILITY_FRONTIER_SHIFT candidate; separate SDR LONG_HORIZON_EFFECT candidate; BGT; MI/TD/MEAS/ID/BT; OUTCOME_ONLY_REPEATED_TRAINING_GAIN_AND_STRATEGY_DRIFT; CL1/I1/T1. First coder provisional, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/negative boundary: fixed K12-heavy corpus, Qwen2.5-Math-1.5B, binary verification and LoRA/Dr.GRPO; 3 seeds, matches scaffolded baseline at roughly one-tenth reported native accelerator-hours, surpasses after 15 generations under 30 A100-hours per text-only lineage; one R17 tool-enabled lineage shows more calls but falling accuracy. Native compute not necessarily matched, one lineage late-stage, no common-target optimizer test. CL0 for independent meta-improvement mechanism. Compare stateful frozen optimizer, common-target swap, multiple seeds/independent tasks. SHARPENS; Must Read.

### SIS-CAND-20261208-07｜Rethinking Agent Skill Orchestration: Do we Need to Compile Skills Before Each Execution?
- **StudyVersionRecord:** Yu et al.; https://arxiv.org/abs/2612.07398v1 ; Dec 4, Dec 7 discovery; abstract, HTML contents.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; ASR POLICY_VALUE hypothesis for recompilation; BGT; CSCI hypothesis only; MI/IA/DR/MEAS/ID/BT; AMORTIZED_PROCEDURE_COMPILATION_VS_RUNTIME_ORCHESTRATION; CL1/I1/T2 performance-only candidate. First coder provisional, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation/LIMIT: SkillRSI compiles successful trajectories into slotted procedures and verified rules, four benchmarks incl. MedCalc-Bench; reported fewer steps and improvement; strong-to-small model reuse reported. Selection of successful trajectories, task type regularity, compilation cost, failure distribution and source-target leakage; no independent meta-improvement or causal transport. Match semantic information and lifetime budget; freeze assets, task-family holdout; test exception paths. SHARPENS; Worth Skimming.

### SIS-CAND-20261208-08｜When Teachers Follow Student Errors: Restoring Action-Level Self-Distillation
- **StudyVersionRecord:** Ye et al.; https://arxiv.org/abs/2612.07712v1 ; Dec 4, Dec 7 listing; abstract.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate; SDR RECOVERY_EFFECT candidate; BGT; MI/TD/EG/MEAS/ID/BT; RECONSIDERATION_AND_LOCAL_HINDSIGHT_TRAINING_GAIN; CL1/I1/T1. First coder provisional, no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: student erroneous prefixes constrain teacher action judgments; train reconsideration markers, teacher receives local hindsight only during training. Fixed erroneous-prefix tests; Qwen2.5-1.5B ALFWorld 90.71%, +20.71 pp vs GRPO+OPSD; WebShop 71.43%, Search-QA 35.89 EM. Marker, reference action, hindsight and resource jointly vary; forced marker not natural detection; no identified mediator. Random marker/sham hints, matched training capacity, independent process gold. SHARPENS; Worth Skimming.

## Synthesis / proposed experiments
1. Closed-loop semantic diversity is not lexical diversity or verified novelty. Freeze independent novelty/utility measures; compare external evidence injection, closed-loop interaction, and no interaction with clustered repeated runs.
2. Model coordination can be harmed by visibility and simultaneous corrections. Factorial timing × visibility × correction scale, measure trajectory overshoot and task utility.
3. Separate repair detection, candidate generation, realized recovery, risk and net cost; compare matched editor and sham repair with actual branch execution.
4. Certificate-guided reinspection should beat budget-matched random before claiming intelligent probe selection; formal rule validity is not evidence truth. Judge-pool intervals should report the finite pool target separately from independent human gold.
5. Distinguish repeated training and amortized procedural reuse from independently improved optimizer capability. Common-target swaps with stateful frozen baselines and fixed asset transport.
Impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0. §§36–38,54,56,66–69,82,91–94,165,170,FR5 checked. No uncovered canonical estimand or nonreplaceable capability established; no normative changes.
P0 030/092/116: [audit](../evidence-map/audits/SIS_P0_Reaudit_2026-12-08.md). No final promotion.

---

## Daily literature intelligence｜2026-12-09

### SIS-CAND-20261209-01｜How can we assess human-agent interactions? Case studies in software agent design
- **StudyVersionRecord:** Chen et al.; ICML 2026, PMLR 306:16105–16124, July 6–11; delayed discovery; https://proceedings.mlr.press/v306/chen26da.html ; same study arXiv:2510.09801 (2025-10-10 per original record), https://arxiv.org/abs/2510.09801 ; abstract-level; author code https://github.com/valeriechen/PULSE.
- **SIS:** DESCRIPTIVE_ONLY measurement; SCF ORGANIZATION_EFFECT candidate for design-specific contrasts; BGT; MEAS/EG/ID/BT; HUMAN_SATISFACTION_PREDICTION_POWERED_EFFECT_INTERVAL; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: PULSE combines sparse human ratings and model predictions with prediction-powered inference; >15k users, reported 40% interval reduction vs conventional A/B, benchmark and in-use rankings disagree. Rating availability, predictive calibration, repeated users, assignment and missing-not-at-random feedback remain to audit. Satisfaction is not objective correctness; compare randomized variants, independent functionality gold, cluster-aware intervals. SHARPENS; Must Read.

### SIS-CAND-20261209-02｜Beyond Error Detection: Uncertainty Reveals Repairability at Tool-Selection Boundaries
- **StudyVersionRecord:** Xu; https://arxiv.org/html/2612.11599v1 ; Dec 7 submission, Dec 8 listing; §§Method, Analysis, Tables 2–3; author states AAAI 2027 accepted, archive not verified.
- **SIS:** ASR ACTION_SELECTION_EFFECT / REGULATION_NET_VALUE candidates; separate SDR RECOVERY_EFFECT candidate; BGT; DR/TD/MEAS/ID/BT; REPAIR_MINUS_DAMAGE_BY_BOUNDARY_SIGNAL; CL1/I2-local candidate/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: three base and two replacement models, three sources; distinguishes base errors repaired from base-correct actions damaged. Table 3 base 69.70%, fixed LoTISGate 78.08%, learned 78.17%, random 73.22%, always 81.18%; gate uses 30.81% of always-escalate strong-token budget, ten split means, not independent replications. Candidate set, logit access, calibration and replacement quality, single-step not downstream outcomes. Test repeated rollouts, full cost and repair/damage under shift. SHARPENS; Must Read.

### SIS-CAND-20261209-03｜The Trace of a Lucky Answer: Measuring Confidence on Chain-Following Tasks
- **StudyVersionRecord:** Hu and Tang; https://arxiv.org/abs/2612.11641 ; Dec 7, Dec 8 discovery; abstract and HTML section outline.
- **SIS:** DESCRIPTIVE_ONLY measurement; ASR SELECTIVE_ACTION_UTILITY candidate; BGT; MEAS/ID/DR/BT; DECISIVE_FACT_EDIT_INVARIANCE_AND_ESCALATION_VALUE; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** LIMIT/NULL: paired edits reverse correct binary answer, invariant output is correct on one member by chance; beyond one hop most correct answers invariant in 11/12 models; confidence AUROC .59–.72 even on such pairs; median 3% (max 23%) oracle routing gain recovered by confidence gate under stated costs. Decoy edits suggest pooled signal, not identified internal pathway. Synthetic chain structure, edit validity, cost and reference oracle limit scope. Crossed decisive/decoy edits, independent decision-specific intervention benefit. SHARPENS; Must Read.

### SIS-CAND-20261209-04｜When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift
- **StudyVersionRecord:** An, Im, Hwang; https://arxiv.org/html/2612.11614v1 ; Dec 7, Dec 8 listing; §§5.2–5.3 Tables 3–4.
- **SIS:** SDR RECONFIGURATION_TRAJECTORY_EFFECT / RECOVERY_EFFECT candidates; separate ASR POLICY_VALUE candidate; BGT; TD/MI/DR/EG/MEAS/ID/BT; DRIFT_BY_FROZEN_MEMORY_UTILITY_AND_REPAIR; CL1/I2-local candidate/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/negative boundary: 80 drift rules across four sites, 129 test episodes. Memory utility vs no-memory Flash +6.2pp pre / +3.1 post / +10.1 repair; Pro +5.4 / −3.9 / 0.0. Judged stale entries Flash 25.9→20.5%, Pro 23.1→20.3%. Repair applied sequentially, final staleness vs online utility different windows, judge labels and extra re-exploration cost. Randomize true/sham repair, freeze sequence, measure time to loss/recovery and compare fresh/no-memory. SHARPENS; Must Read.

### SIS-CAND-20261209-05｜How to Train Your Swarm: Counterfactual Credit for Scalable Communication
- **StudyVersionRecord:** Wang and Yue; https://arxiv.org/html/2612.10834v1 ; Dec 7, Dec 8 discovery; §§4.3–4.4 Table 2, abstract.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; CSCI hypothesis only; MI/IA/MEAS/ID/BT; MESSAGE_CREDIT_BY_RECEIVER_TASK_REWARD; CL1/I2-local candidate/T2 performance-only. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: CoMO estimates counterfactual message rewards via sibling rollouts under within-round conditional independence. 27B trained with four workers, zero-shot up to 512 and 4M context; unseen 4M task +13 points vs strongest baseline. Table 2 three-seed mean word counting .806 full/.743 zero-decode/.514 vanilla/.671 shared reward; unseen BABILong 512k .787/.760/.691/.746. Frozen worker transfer to orchestrator is performance evidence; no independent capability construct or invariant mechanism. Reward standardization and extra decoding differ. Match lifetime cost, manipulate message content, test receiver reliance and common-task ability. SHARPENS; Must Read.

### SIS-CAND-20261209-06｜A Self-Evolving Swarm of AI Researchers for Open-Ended Optimization
- **StudyVersionRecord:** Sun et al.; NOVA; https://arxiv.org/html/2612.08441v1 ; Dec 5, Dec 8 discovery; §6 Tables 7–8 and abstract.
- **SIS:** ASR POLICY_VALUE candidate; SDR LONG_HORIZON_EFFECT hypothesis; BGT; DR/TD/MI/IA/EG/MEAS/ID/BT; BUDGET_MEDIATED_RESEARCH_POLICY_AND_DEPLOYMENT_VALUE; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/implementation/LIMIT: shared experimental state, budget-mediated selection and role-policy evolution. Competition 1/630 preliminary, 4/20 final; production 75 pCVR ideas→50 small→8 full→2 human-approved A/B tests with GMV +2.2%/+1.3%. Selected candidates, no random assignment of research architecture established, two tests not all candidates, no common-target meta-improvement. Compare fixed stateful optimizer, equal resource and blinded held-out task family; track failure/selection denominator. SHARPENS; Must Read.

### SIS-CAND-20261209-07｜The Evolution of the Artificial Pin Factory: Selection Spreads a Division of Labor Among Large Language-Model Agents Where It Pays
- **StudyVersionRecord:** Vallier et al.; https://arxiv.org/abs/2612.11587 ; Dec 7, Dec 8 discovery; abstract only.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; SDR TRAJECTORY_EFFECT hypothesis for selection dynamics; BGT; CSCI hypothesis only; MI/IA/TD/MEAS/ID/BT; SELECTION_BY_TASK_DIFFICULTY_ROLE_STRUCTURE; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT/negative boundary: fixed identical model copies, predefined roles varied by evolutionary selection vs random copying. Voting persists on easy puzzles; division of labor spreads on intermediate tasks, dissent roles on traps; gains not across all models. Restricted search grammar, chiefly one model, budget matching and repeat counts not audited. Randomize role rules × independently measured component skill × difficulty with equal compute. SHARPENS; Must Read.

### SIS-CAND-20261209-08｜When Do Agents Go Wrong: A Failure-Centric Evaluation of Agentic Systems
- **StudyVersionRecord:** Nath et al.; https://arxiv.org/abs/2612.10794 ; Dec 7, Dec 8 discovery; abstract only.
- **SIS:** DESCRIPTIVE_ONLY measurement; SDR PROPAGATION_EFFECT hypothesis; BGT; TD/MEAS/ID/EG/BT; TRAJECTORY_METRIC_DIAGNOSTIC_VALIDITY; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** INSTRUMENT/LIMIT: GAIA and WebVoyager, tool-use entropy, plan divergence, reasoning-action correlation; human agreement reported. Metrics may reflect task difficulty and trajectory length; no causal gold or actual repair established. Inject known causal and noncausal disturbances, compare localization and realized repair. SHARPENS; Worth Skimming.

### SIS-CAND-20261209-09｜Action Decision Models for Computer Use
- **StudyVersionRecord:** Ma et al.; https://arxiv.org/abs/2612.11711 ; Dec 7, Dec 8 listing; abstract only.
- **SIS:** ASR ACTION_SELECTION_EFFECT candidate; separate SCF CAUSAL_MECHANISM_EFFECT candidate for actor training; BGT; DR/MI/TD/MEAS/ID/BT; LOOKAHEAD_DISTILLED_ACTION_PREFERENCE_UTILITY; CL1/I1/T1. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** SUPPORT/LIMIT: teacher compares short action continuations with privileged lookahead, student uses current history; reported compact 4M head matches 4B decoder with ~40% fewer system FLOPs; Qwen3.5-9B SFT+ADM 60.1% OSWorld-Verified; offline preference and online RL gains reported. Teacher knowledge, browser modes, candidate pool and offline cost differ; task outcome and short-horizon preference not identical. Match candidate sets, budget and teacher label access, test delayed harms. SHARPENS; Worth Skimming.

## Synthesis and Impact
1. Error detection and repairability are distinct: measure P(error), P(repair|error), P(damage|correct), actual downstream cost and net gain. Factorial base/replacement model, task boundary, budget; no-op and sham intervention.
2. Correct answers can be nonresponsive to decisive evidence. Paired decisive and decoy edits, history/no-history and appropriate abstention; validate actual decision utility not confidence alone.
3. Persistent assets are context-conditional: frozen source asset vs no asset vs targeted repair vs fresh acquisition, pre/post drift, repeated tasks and matched lifetime cost.
4. Communication is a possible learnable component capability; organization effects depend on task structure. Distinguish receiver message dependence, independent capability measurement, and fixed-policy transfer from mechanism invariance.
5. NOVA deployment and PULSE human feedback strengthen outcome validity but do not establish meta-improvement or objective task correctness. Use common-target optimizer swaps and independent outcomes; account for selection denominators, human ratings and missingness.
Impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0. §§36–38,82,91–94,165,FR5 checked; no uncovered estimand or nonreplaceable capability. No normative change. P0 067/100/121: audits/SIS_P0_Reaudit_2026-12-09.md (relative to evidence-map); no final promotion.


---

# SIS Daily Literature Update｜2026-12-10

Base 2d2e0d073c0f19651780fb35d8f2f9729db228b7; arXiv cs.AI Dec 9 https://arxiv.org/list/cs.AI/new 474 entries, 126 primary new; https://arxiv.org/list/cs.AI/recent 315 new/cross-list. Targeted screening, not exhaustive. 3 NeurIPS-listed studies (two delayed preprints + current Lexis), 6 new/late preprints and 1 materially revised preprint. Official NeurIPS Downloads corroborates titles; virtual pages blocked, final proceedings not fully audited. Targeted ACL/EMNLP, OpenReview, journals, author/project and technical index search. ToolUniverse Nature Methods correspondence https://www.nature.com/articles/s41592-026-03412-3 (Dec 7) context only, not evidence of isolated mechanism. Breadth or Depth arXiv:2612.11786 shows November 21 date inconsistent with December ID; quarantine metadata pending. Reward debugger arXiv:2612.11961, LEAF 2612.12514, AI4Sci-Bench 2612.13502, FactorRoute 2612.12473 watchlist not fully audited. Community discovery-only: https://jalammar.github.io/neurips_2026/p/154560/ ; not independent replication. No CL2+ promotion. P0 remaining untouched rows 047 (discovery-only), 060 (primary source identified); previous 018 and 058 HTML inaccessible on retry, no changes. First coder only.

### SIS-CAND-20261210-01｜AI Construct Lexis: A Network of Constructs and Measurement Instruments Used in AI Evaluation
- **StudyVersionRecord:** Salaudeen et al.; Dec 7, Dec 9 announcement; NeurIPS 2026 Datasets and Benchmarks Track per author and official Downloads list https://neurips.cc/Downloads/2026 ; https://arxiv.org/html/2612.11986v1 §§3, B.1–2, Table 4. canonical arXiv:2612.11986.
- **SIS:** DESCRIPTIVE_ONLY measurement; BGT; MEAS/ID/EG/BT; CONSTRUCT_INSTRUMENT_RELATION_EXTRACTION_VALIDITY; CL1/I1/T0; INSTRUMENT/LIMIT. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** 977 constructs, 1694 instruments, 830 behaviors; 82.5% agreement with 20 synthesized usage characterizations by 6 experts, alpha .78. Independent extraction agreement lower; author experts, frequent entities sampled, descriptive relations not causal evidence or validated ontology. Blind double-code independent papers and test construct convergence/discrimination with actual interventions. SHARPENS; Must Read.

### SIS-CAND-20261210-02｜General Agent Evaluation
- **StudyVersionRecord:** Bandel et al.; Feb 26 preprint, NeurIPS Dec 6 via official Downloads and IBM https://d3ccyth396mz21.cloudfront.net/publications/general-agent-evaluation ; https://arxiv.org/html/2602.22953 ; final conference abstract and preprint methods; one lineage. canonical arXiv:2602.22953.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; CSCI hypothesis/BGT; MI/IA/MEAS/ID/BT; BACKBONE_BY_ARCHITECTURE_GENERALITY; CL1/I1/T2 performance-only candidate; SUPPORT/LIMIT. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** 5 architectures × 5 backbones × 6 benchmarks, up to 12pp architecture effect within model, generalists comparable to specialists in 4/6, generality sinks in tested open-weight models. Unified interface not equal effective information/compute; model ID not independent capability; specialist comparisons not necessarily matched. Crossed model capacity measurement × interface × architecture, hold out domain and freeze assets. SHARPENS; Must Read.

### SIS-CAND-20261210-03｜ACED-Bench: Evaluating How LLM Agents Acquire and Act on Causal Evidence
- **StudyVersionRecord:** Chen et al.; Oct 9 preprint https://arxiv.org/abs/2610.14381 ; NeurIPS 2026 official Downloads and lab https://tilos.ai/neurips-2026/ ; abstract/lab description, full HTML unavailable. canonical arXiv:2610.14381.
- **SIS:** DESCRIPTIVE_ONLY instrument; ASR VALUE_OF_INFORMATION/POLICY_VALUE hypotheses; BGT; DR/TD/MEAS/ID/EG/BT; HIDDEN_CAUSAL_WORLD_INVESTIGATION_VALIDITY; CL1/I1/T0; INSTRUMENT/LIMIT. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** 180 CORE tasks (60 ancestry/descendancy, 120 causal decisions), 150 qualification questions; separate readable scenario and hidden PGM, exact oracle. Reported wrong experiments, forgotten evidence and late stopping. Generated worlds and restricted graph family, no real-world causal transport; final version tables pending. Cross probe strategy × evidence retention × stop rule with known causal gold. SHARPENS; Must Read.

### SIS-CAND-20261210-04｜Reference-Free Skill-Based Self-Evolution for Professional Work
- **StudyVersionRecord:** Chen et al.; Dec 8; https://arxiv.org/html/2612.13587v1 §§5.2–5.3, Tables 2,4,5. canonical arXiv:2612.13587.
- **SIS:** ASR POLICY_VALUE candidate; separate SCF CAUSAL_MECHANISM_EFFECT hypothesis; BGT; DR/MI/EG/MEAS/ID/BT; CRITIQUE_BY_VALIDATION_GATE_HELDOUT_UTILITY; CL1/I2-local candidate/T2 performance-only candidate; SUPPORT/NULL/LIMIT. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** Gemini backbone no skills 79.4 GDPval /35.9 JobBench; Sonnet critique+Sonnet validator 84.4/40.2; Sonnet critique+Flash validator 81.1/38.7 vs no gate 82.7/38.3. Flash critique+Flash gate 80.6/34.7 vs no gate 83.7/38.1. Higher decisive accuracy not better gate; tie accuracy weak correlation r=.13, p=.020 (cluster dependency unresolved). Three runs, small validation split, model critiques/judges and rubric evaluation, no objective professional outcomes. Freeze candidate set, random gate, true/noisy/tied evidence, blind human gold and independent tasks. SHARPENS; Must Read.

### SIS-CAND-20261210-05｜What Makes an Agent Skill Effective?
- **StudyVersionRecord:** Pasha et al.; Dec 8; https://arxiv.org/html/2612.12725v1 §§3–4, Table 2. canonical arXiv:2612.12725.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate; CSCI hypothesis/BGT; MI/IA/MEAS/ID/BT; SKILL_SECTION_LEAVE_ONE_OUT_CONDITIONAL_GAIN; CL1/I2-local candidate/T1; SUPPORT/NULL/LIMIT. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** 12 tasks ×6 trials per cell, SWE-bench Lite Haiku full 88.9%, no skill 30.6%, minus procedure 81.9%; QuixBugs 91.7 vs 90.3; Sonnet ceiling on QuixBugs. Section drops not distinguishable from full; estimated 37 instances for 80% power for procedure contrast. Task-selected authored skills, information amount and executable dependencies differ. Matched semantics/token cost, preregister equivalence margin, larger independent task sets. SHARPENS; Must Read.

### SIS-CAND-20261210-06｜Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design
- **StudyVersionRecord:** Kang & Tang; Dec 5 submission, Dec 9 discovery; https://arxiv.org/html/2612.11831v1 §§3–4 Table 3. canonical arXiv:2612.11831.
- **SIS:** ASR POLICY_VALUE candidate; separate SCF CAUSAL_MECHANISM_EFFECT hypothesis; BGT; DR/MI/TD/MEAS/ID/EG/BT; LOCAL_COUNTERFACTUAL_FEEDBACK_SEARCH_NET_GAIN; CL1/I2-local candidate/T1; SUPPORT/LIMIT. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** CF-AHD overrides individual decisions on reference instances, ranks by actual objective gain, evolves executable heuristics. Table 3 JSSP matched full 5.08% gap vs values only 6.12±1.49%, unverified 5.50±.72%, sign-only 5.19±.69%; 3 seeds, small differences and budget alignment by rounds not full cost. Three domains, reported >2.5x sample efficiency not complete compute. Local overrides not complete mechanism identification; compare true/shuffled sign/rank feedback and replay on hidden instances, full lifetime cost. SHARPENS; Must Read.

### SIS-CAND-20261210-07｜ASGM: Agent System Gödel Machine
- **StudyVersionRecord:** Yan et al.; Dec 8; https://arxiv.org/html/2612.12732v1 §§4–5 Tables 1,3. canonical arXiv:2612.12732.
- **SIS:** ASR POLICY_VALUE candidate; separate SCF ORGANIZATION_EFFECT and SDR LONG_HORIZON_EFFECT hypotheses; BGT; DR/MI/IA/TD/MEAS/ID/EG/BT; MUTABLE_ORGANIZATION_SEARCH_VS_FIXED_META_SEARCH; CL1/I1/T2 performance-only candidate; SUPPORT/LIMIT. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** 3 benchmarks/backbones, author up to 65.4% relative gain; Qwen3.6-35B-A3B first task seed70, ASGM73.3 vs CORAL76.7, so not uniform superiority; Table 3 Qwen3.8-27B no alignment failure 38.3→71.7, verification30→60, tokens .25→.22M. Architecture, role/task skills and archive all change, trace labels not causal gold, no common-target editor swap; check true resource match and frozen independent targets. SHARPENS; Must Read.

### SIS-CAND-20261210-08｜RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research
- **StudyVersionRecord:** Dec 8; https://arxiv.org/html/2612.12838v1 §§3,5.2 Table 2. canonical arXiv:2612.12838.
- **SIS:** DESCRIPTIVE_ONLY instrument; SCF CAPABILITY_FRONTIER_SHIFT and ASR POLICY_VALUE hypotheses; BGT; MEAS/EG/ID/BT/TD; SEALED_EXECUTABLE_RESEARCH_IMPROVEMENT_SCORE; CL1/I1/T1; INSTRUMENT/LIMIT. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** 80 tasks (35 public/45 private), six domains, sealed verification and normalized score; 19 configurations mean 38.2, best 48.7 (public52.2/private45.9). Not success rate; different harness and reasoning effort, normalization and task selection, no measurement of ability to improve improver across generations. Common-target editor swaps, frozen independent task families, matched compute and repeated trials. SHARPENS; Must Read.

### SIS-CAND-20261210-09｜NOVA: Fundamental Limits and Dynamics of Recursive AI-Driven Knowledge Discovery
- **StudyVersionRecord:** Avestimehr, Duffy, Médard; May 12 v1, Dec 8 v4 material revision; https://arxiv.org/html/2605.15219v4 §3.2, Proposition 1, Corollary 1, Theorem 2; author reports PNAS Nexus acceptance, formal archive not verified. Distinct from Sun et al. NOVA arXiv:2612.08441. canonical arXiv:2605.15219.
- **SIS:** SDR LONG_HORIZON_EFFECT theoretical hypothesis; separate ASR POLICY_VALUE hypothesis; BGT; TD/DR/MI/EG/MEAS/ID/BT; VERIFIER_CONTAMINATION_BY_NEW_VALID_MASS_AND_ANCHOR; CL0/I0/T0 for theorem, no empirical promotion; LIMIT/theory. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** Model predicts accepted-invalid increments dominate as undiscovered valid mass declines at fixed false-positive rate; marginal contamination approx delta U/(r M_new+delta U); condition delta=O(M_new/U) to bound contamination under stated sparse-regime assumptions. Persistent base distribution can prevent lock-in under conditions, not guarantee real-world discovery. Finite/discrete artifact assumptions, verifier error and model dynamics specified, no independent real-system validation. Test known finite mechanism space × false positives/negatives × anchored/unanchored feedback × budget. SHARPENS; Must Read.

### SIS-CAND-20261210-10｜Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution
- **StudyVersionRecord:** Li et al.; Dec 8; https://arxiv.org/html/2612.12383v1 §§4–5 Table 1. canonical arXiv:2612.12383.
- **SIS:** ASR POLICY_VALUE candidate; SDR PROPAGATION_EFFECT and RECOVERY_EFFECT hypotheses; BGT; DR/TD/MI/EG/MEAS/ID/BT; BACKWARD_ATTRIBUTION_GUIDED_EXPERIENCE_UTILITY; CL1/I1/T1; SUPPORT/LIMIT. First coder provisional; no adjudicated promotion.
- **Evidence / boundary / kill test:** Backward error analysis locates decisive step, then updates skills/action experience. WebArena-verified 5 domains: GPT-4.1 vanilla29.4, SkillAny33.8, Forth-and-Back39.4%; Qwen3.5-9B 27.6,32.1,37.0. Attribution reasoning and experience modifications bundled, online history and budget differ; not verified cause by backward narrative. Inject known causes and decoys, compare matched random/true diagnosis and actual repair. SHARPENS; Worth Skimming.

## Synthesis and Impact
1. Gate decisive-pair accuracy and tie calibration are different constructs; optimize real acceptance/damage outcomes not ranking agreement. Test critic × validator × true effect with blind gold and no-gate baseline.
2. Typed skill components have conditional utility; nulls and ceiling require power and equivalence tests; matched semantics and resources, independent measured component capability.
3. Counterfactual feedback must demonstrate actual intervention response; compare local objective improvement, causal diagnosis and persistent held-out gain.
4. Closed-loop discovery contamination increases when new-valid mass falls; test anchored exploration and adaptive verifier thresholds with exact true/false discovery labels; no theorem-to-empirical-law promotion.
5. Executable research benchmarks and causal-world benchmarks are distinct from meta-improvement; common-target editor swaps; construct-to-instrument registry with provenance and disagreements.
Impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0. §§36,38,54,65–69,74–82,91–94,165,170,FR5: existing estimands and framework capabilities express these questions. No core amendment. Audit: literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-10.md. No independent reproduction or second-coder adjudication.


---

# SIS Daily Literature Update｜2026-12-11
Base 8d04f07b7ac5dee43c66ba48dc50f490d9f4048b. SIS spec and frozen map/queue/schema read. arXiv cs.AI Dec 10 announcement https://arxiv.org/list/cs.AI/new 406 total, 100 primary new; https://arxiv.org/list/cs.AI/recent 255 new/cross-list. Targeted screening not exhaustive. Eight Dec 9 preprints, one delayed EMNLP formal paper. OpenReview/NeurIPS, ACL/EMNLP, PMLR/ICML, ICLR, journal and technical searches targeted; Nature Dec 9 Perspective https://www.nature.com/articles/s41586-026-11374-x context only; Agentic Evals Dec 10 https://insight.agenticstandardmodel.ai/evals/ discovery only. No independent replication. Exact title and identifiers checked against registry; EMNLP preprint lineage not established. No core changes.

### SIS-CAND-20261211-01｜On the science of autonomous research and discovery I
- **StudyVersionRecord:** Jiang et al.; Dec 9 preprint; https://arxiv.org/html/2612.15488v1 §§1.2, 3–4; canonical 2612.15488.
- **SIS:** SDR LONG_HORIZON_EFFECT; separate ASR POLICY_VALUE and SCF ORGANIZATION_EFFECT hypotheses; BGT; TD/DR/MI/IA/MEAS/ID/BT; SEARCH_DYNAMICS_BY_LANDSCAPE_AND_COMPUTE; CL0/I0/T0 theory, CL1/I1/T1 empirical; SUPPORT/NULL/LIMIT. First-coder provisional, not adjudicated.
- **Evidence / boundaries / kill test:** NK landscape theory and eight code/optimization tasks. Optimally tuned single sampler at least as compute efficient as parallel cohorts in model; parallelism saves wall time, not necessarily compute. Iteration advantage varies with budget and landscape: pruning ~160x IID calls to comparable reward vs protein surrogate often no advantage. Uniform small moves and landscape assumptions do not fit biased LLM proposals exactly; protein score not wet-lab validity. Test fixed total compute AND latency, independent seeds, proposal-scale/landscape factorial and prompt diversity. SHARPENS; Must Read.

### SIS-CAND-20261211-02｜Proof or Hack? Hacks are Contagious, Intelligence is Less So
- **StudyVersionRecord:** Lin & Belkin; Dec 9 preprint; https://arxiv.org/html/2612.15466v1 abstract/§§2–3; canonical 2612.15466.
- **SIS:** SDR PROPAGATION_EFFECT candidate; measurement D2 diagnostic DESCRIPTIVE_ONLY; BGT; TD/EG/MEAS/ID/BT; VERIFIER_FAILURE_TRANSFER_VS_VALID_KNOWLEDGE; CL1/I1/T1; LIMIT/INSTRUMENT. First-coder provisional, not adjudicated.
- **Evidence / boundaries / kill test:** Demonstration-diversification test: compare cross-problem transfer of known invalid artifacts vs correct proofs and propagation through groups. Shared verifier can make invalid outputs appear generalizable; transfer signal is a diagnostic not a soundness proof. Selected math problems, models and verifier family, access to demonstration and independent verifier assumptions. Evaluate blinded valid/invalid artifacts across independently implemented verifiers; measure false alarms and missed failures. Do not infer validity or invalidity of any unresolved proof solely from this test. SHARPENS; Must Read.

### SIS-CAND-20261211-03｜Training LLMs to Guide Research by Studying AI Research Papers
- **StudyVersionRecord:** Qu et al.; Dec 9 preprint; https://arxiv.org/abs/2612.15445 and https://arxiv.org/html/2612.15445v1 abstract/§§3–4 overview; canonical 2612.15445.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/EG/MEAS/ID/BT; PAPER_DERIVED_DECISION_TRAINING_RESEARCH_GUIDANCE; CL1/I1/T1; SUPPORT/LIMIT. First-coder provisional, not adjudicated.
- **Evidence / boundaries / kill test:** PESTO extracts linked research decisions and rubric tasks from papers; SFT+RL 27B model, held-out tasks and executable downstream study including extension of excluded ICML oral paper. Rubric fidelity, training exposure, implementation agent and selection cost may confound; no independent novelty or optimizer recursion claim. Compare matched paper QA vs decision tasks vs random rubric; independent implementation and unseen post-cutoff targets. SHARPENS; Must Read.

### SIS-CAND-20261211-04｜CATCH: Counterfactual Assessment of Trajectory Context Handling for Long-Horizon Agents
- **StudyVersionRecord:** Chen et al.; Dec 9 preprint, author-reported AAAI 2027 acceptance not independently archived; https://arxiv.org/html/2612.15367v1 abstract/construct/evaluation; canonical 2612.15367.
- **SIS:** DESCRIPTIVE_ONLY instrument; SCF CAUSAL_MECHANISM_EFFECT and SDR TRAJECTORY_EFFECT hypotheses; BGT; TD/MI/MEAS/ID/EG/BT; PAIRED_STATE_ACTION_SUCCESS_UNDER_LATE_BOUND_PROBE; CL1/I1/T1; INSTRUMENT/LIMIT. First-coder provisional, not adjudicated.
- **Evidence / boundaries / kill test:** 14 routes, 3 access envelopes, 8 relation families, 32–128K tokens. Native pre-probe routes PCS 0–26.3%, post-probe raw retrieval 81.3–98.8%; fresh semantic-hard direct lexical/dense 13.8–21.3%, generated query 86.3%. State recovery not action correctness. Storage, visibility, timing and upstream resources differ across envelopes; constructed pairs not general deployment. Compare within same access envelope and budget, independent held-out state/action oracle. SHARPENS; Must Read.

### SIS-CAND-20261211-05｜EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator
- **StudyVersionRecord:** Jiang et al.; Dec 9 preprint; https://arxiv.org/abs/2612.15347 and https://arxiv.org/html/2612.15347v1 abstract/§3 overview; canonical 2612.15347.
- **SIS:** SCF MECHANISM_INTERACTION_EFFECT candidate; ASR POLICY_VALUE hypothesis; BGT; CSCI hypothesis; MI/DR/TD/MEAS/ID/EG/BT; ADAPTIVE_HINT_AND_EXECUTOR_JOINT_TRAINING; CL1/I1/T1; SUPPORT/LIMIT. First-coder provisional, not adjudicated.
- **Evidence / boundaries / kill test:** Alternating agent and hint-generator updates, persistent useful-hint history and fresh same-task outcomes. Up to +5.6pp agentic and +3.1pp average math vs RLSD, 2 agentic and 6 math benchmarks. Extra rollouts, hint access and training budgets can confound; joint improvement not independent meta-improvement. Freeze generator/executor in crossed checkpoints, common-target hint tests and matched total budget. SHARPENS; Must Read.

### SIS-CAND-20261211-06｜Multiplicity Amnesia and Paralysis in LLM Data Agents
- **StudyVersionRecord:** Eldridge et al.; Dec 9 preprint; https://arxiv.org/html/2612.15333v1 §§3.3,3.5–3.6 Tables 1,3; canonical 2612.15333.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; independent ASR SELECTIVE_ACTION_UTILITY hypothesis; BGT; MI/DR/EG/MEAS/ID/BT; EXTERNAL_MULTIPLICITY_LEDGER_AND_CERTIFICATION; CL1/I2-local candidate/T1; SUPPORT/LIMIT/INSTRUMENT. First-coder provisional, not adjudicated.
- **Evidence / boundaries / kill test:** Study1 120 sessions, null failures 18/28 unassisted vs 0/28 both prompted statistician and SignalGuard; signal recall 50.0%,13.9%,55.6%; pooled holdout FDR 52.4%,0%,3.9%. Preregistered noninferiority, not superiority; study2 207/208 analyzable, stats-matched arm still differs in prompt. Known DGP and holdout not same truth, clusters within four models; independent preregistration hashes not verified. Match prompt/statistics, ledger toggle, independent seeds and adaptive hypothesis stream; measure both false findings and recall. SHARPENS; Must Read.

### SIS-CAND-20261211-07｜Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement
- **StudyVersionRecord:** Liu et al.; Dec 9 preprint; https://arxiv.org/abs/2612.15230 abstract; canonical 2612.15230.
- **SIS:** ASR POLICY_VALUE candidate; separate SCF ORGANIZATION_EFFECT hypothesis; BGT; DR/TD/MI/EG/MEAS/ID/BT; LOCKED_EVALUATION_LAYER_SINGLE_LAYER_EDIT_UTILITY; CL1/I1/T2 performance-only candidate; SUPPORT/LIMIT. First-coder provisional, not adjudicated.
- **Evidence / boundaries / kill test:** SearchEvo locks sandbox/gateway/judge and edits four execution layers with three-state gate. Up to +10.1 DRACO points, 57% lower end-to-end cost, frozen DRACO-practice asset transferred to ResearchRubrics up to +15.9 points. Abstract only, search budgets and live web drift unknown; ordered layers not identified causal chain; no meta-improvement. Freeze snapshots, compare matched stateful editor and layer-specific randomized edits, target independent verifier. SHARPENS; Must Read.

### SIS-CAND-20261211-08｜When Gates Block Context: Faint Visual Inputs in Multimodal Models
- **StudyVersionRecord:** Sun et al.; Dec 9 preprint; https://arxiv.org/abs/2612.15170 abstract; canonical 2612.15170.
- **SIS:** SCF MEDIATED_MECHANISM_EFFECT hypothesis; BGT; MI/IA/MEAS/ID/BT; FORWARD_GATE_RESTORATION_GRADIENT_AMPLIFICATION; CL1/I2-local candidate/T1; SUPPORT/LIMIT. First-coder provisional, not adjudicated.
- **Evidence / boundaries / kill test:** 13 checkpoints, shrinking visual feature produces very large gradient amplification; restoring forward gate removes up to 20 orders vs derivative cut up to 5. Specific internal gradient response not downstream clinical or system capability; extreme input norms and gate family, numerical precision. Compare gate interventions across matched models, measure actual task and training outcomes, check mediation. SHARPENS; Worth Skimming.

### SIS-CAND-20261211-09｜Rethinking the Evaluation of Efficiency Methods for Multi-Agent Systems
- **StudyVersionRecord:** Zhang et al.; EMNLP Oct 2026 peer-reviewed, delayed discovery; https://aclanthology.org/2026.emnlp-main.798/ DOI 10.18653/2026.emnlp-main.798; official abstract and award notice; earlier lineage not found; canonical 2026.emnlp-main.798.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; BGT; MI/IA/MEAS/ID/BT; ARCHITECTURE_MATCHED_PRUNING_EFFICIENCY; CL1/I1/T1; NULL/LIMIT/INSTRUMENT. First-coder provisional, not adjudicated.
- **Evidence / boundaries / kill test:** Shared model, registry and runtime with controlled topology/scale/depth/tool access; many apparent efficiency gains attributable to setup, structural collapse or strong random pruning baseline. Abstract-only; task selection and full cost accounting pending. Compare fixed total budget, random pruning and single component in genuinely coordination-demanding tasks. SHARPENS/CHALLENGES engineering assumption; Must Read.

## Synthesis and Impact
1. Separate compute efficiency from elapsed-time gain and measure search budget response curves; landscape roughness, proposal distance and prior bias are boundary variables.
2. Measure propagation of valid knowledge and invalid verifier-dependent artifacts independently; transfer is not causal validity.
3. Precommit state access, late-bound query and paired state/action gold; avoid pooling unequal access envelopes.
4. External statistical ledger can jointly address multiplicity and missed discoveries; distinguish null failure, exact DGP FDR, holdout replication, recall and coverage; same task and information controls.
5. Joint editor/executor training or paper-derived research guidance does not establish recursive meta-improvement; common-target frozen editor swaps and independent executable evaluation.
Impact MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0. Existing §§19–38,53–56,65–82,91–94,95–104,FR5 cover scientific questions. P0 deep audit literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-11.md; two studies six claim dispositions, no formal promotions. No second coder or independent reproduction. 


---

# SIS Daily Literature Update｜2026-12-12
Base fcc4ad6fd12193d7e9987ed9921b4666313215ca. Master spec, complete Registry, frozen P0 queue, map/schema and previous update read. arXiv cs.AI Dec 11 announcement https://arxiv.org/list/cs.AI/new 403 entries, 89 primary; https://arxiv.org/list/cs.AI/recent 260 new/cross-list. Targeted screening, not exhaustive. Nine Dec 8–10 preprints, one Dec 10 Nature Communications article, same-study preprint lineage. Targeted conference (ACL/EMNLP, OpenReview/NeurIPS, PMLR/ICML, ICLR) and journal searches; not every conference archive comprehensively reviewed. Technical discovery: https://alphabell.com/radar/2026-12-10/ led to HarnessWorld; independently read author paper, no community replication claim. All entries provisional first coder; no final promotions; no independent reproduction. Canonical IDs/titles checked against complete registry.

### SIS-CAND-20261212-01｜Bidirectional human-AI collaboration in brain tumour assessment improves both expert human and AI agent performance
- **StudyVersionRecord:** Ruffle et al.; Nature Communications 17:12205, published 2026-12-10; DOI 10.1038/s41467-026-79653-9; https://www.nature.com/articles/s41467-026-79653-9 abstract, Methods and Fig 1/Table 1; preprint arXiv:2512.19707 (2025-12-13), same study, not duplicate.
- **SIS:** SCF ORGANIZATION_EFFECT; BGT; CSCI hypothesis only; MI/IA/MEAS/ID/BT; BIDIRECTIONAL_EXPERT_MODEL_ASSISTANCE_BALANCED_ACCURACY; CL1/I2-local candidate/T1 for randomized human arm; CL1/I1/T1 for nested-CV human-supported model arm; SUPPORT/LIMIT; measurement and validation evidence, independence conditional.
- **Evidence / boundaries / kill test:** 11 radiologists, 564 distinct cases, ten datasets/four countries. BA human 0.698→0.743; model 0.824→0.842; human time 45.6→30.6 s. Human arm reader crossover; model arm retrospectively fitted integration evaluated by nested CV, not same randomization. Experience×assistance p=.735, power 6.1%; experience not independent ability construct. Surrogate enhancement prediction on precontrast MRI, not patient benefit; multiple reads per case, reader/case dependence, selective enrollment, additional information. Pre-register paired reader/case crossed inference, matched information, independent human/model capabilities and real clinical decision endpoints. SHARPENS; Must Read.

### SIS-CAND-20261212-02｜ASSAY: Testing Harness Edits Where the Agent Fails
- **StudyVersionRecord:** Meng et al.; arXiv:2612.17171 v1 2026-12-10; https://arxiv.org/html/2612.17171v1 §§3–4.3, Tables 1–2, Fig 6.
- **SIS:** ASR POLICY_VALUE, separate INTERVENTION_LOCUS_SELECTION_EFFECT hypothesis; SDR RECOVERY_EFFECT candidate; BGT; DR/TD/MI/MEAS/ID/EG/BT; ACTIVATION_CONDITIONED_PAIRED_EDIT_ADMISSION; CL1/I2-local candidate/T1; SUPPORT/LIMIT; optimization, measurement and held-out validation roles distinguished.
- **Evidence / boundaries / kill test:** Prefix tree of diverging runs, paired edit on/off from matching state, sequential admission on unseen states. Four environments × two executors, average +5.6 points vs strongest evolution baseline at equal rollout budget; prefix reuse saves 35–52% tokens per pair. WebShop one-round 60.0 vs 50.1 whole-trajectory replay and 53.4 before-after; 27/31 significantly positive edits accepted vs 12, but also 6/11 without detected effect. Post-selection trigger states, stochastic continuation, effective state equivalence, full proposer cost and repeated testing; no guarantee of long-term net value. Test sham edits, activation checks, fresh task-family final test and false admission/false rejection at equal full budget. SHARPENS; Must Read.

### SIS-CAND-20261212-03｜Agentic Skill Attribution via Causal Graph Discovery
- **StudyVersionRecord:** Mao & Zhao; arXiv:2612.15898 v1 2026-12-09, delayed discovery; https://arxiv.org/html/2612.15898v1 Methods, Experiments, Appendix A–B.
- **SIS:** SCF CAUSAL_MECHANISM_EFFECT; MEDIATED_MECHANISM_EFFECT hypothesis; BGT; MI/IA/TD/MEAS/ID/BT; SKILL_CHUNK_BEHAVIOR_OUTCOME_EFFECT; CL1/I2-local candidate/T1; SUPPORT/LIMIT; interventional measurement and optimization evidence.
- **Evidence / boundaries / kill test:** SACD collects chunk and behavior interventions, learns constrained graph; four benchmarks, Qwen2.5-32B; 10 seeds per training configuration, 50 for empirical chunk-effect reference. Reported harmful-chunk removal improves success by 20.3% on average (author scale), neutral pruning compresses text 31.5%. Assumed graph structure and behavior coding, selection, treatment consistency, correlated chunk content; measured local effects not complete mediation. Independently randomized chunk/behavior factorial with matched information and independent outcome truth, unseen tasks/executors. SHARPENS; Must Read.

### SIS-CAND-20261212-04｜HarnessWeaver: Continual Self-Improvement through Task-Conditioned Harness Composition and Model Routing
- **StudyVersionRecord:** Zhang et al.; arXiv:2612.16328 v1 2026-12-10; https://arxiv.org/html/2612.16328v1 abstract, §§3.2–3.5, 4.5 overview.
- **SIS:** ASR POLICY_VALUE; SCF MECHANISM_INTERACTION_EFFECT hypothesis; CSCI hypothesis/BGT; DR/MI/IA/TD/MEAS/ID/EG/BT; TASK_CONDITIONED_EXECUTOR_MECHANISM_JOINT_SELECTION; CL1/I1/T1; SUPPORT/LIMIT; optimization plus held-out measurement.
- **Evidence / boundaries / kill test:** Typed component pool and executor selection, paired candidate admission between rounds; ALFWorld and Omni-MATH first encounter macro success 31.5→56.8%, ACE default 9B 39.1%; authors report full beats protocol-matched single-surface variants. Changing executor capability, candidate-set size, state information and cost together can confound. First encounter not independent causal transport; model ID not CSCI construct; no meta-improvement claim. Fixed candidate pool/budget, randomize selection policy, independently measure capabilities and freeze editor/target swap. SHARPENS; Must Read.

### SIS-CAND-20261212-05｜HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses
- **StudyVersionRecord:** Yu et al.; arXiv:2612.15249 v1 2026-12-09 delayed discovery; https://arxiv.org/html/2612.15249v1 §§3–4, Table 1.
- **SIS:** ASR ACTION_SELECTION_EFFECT / POLICY_VALUE candidate; separate SDR TRANSITION_EFFECT hypothesis; BGT; DR/TD/MI/MEAS/ID/BT/EG; LEARNED_EDIT_TRANSITION_LOOKAHEAD_VALUE; CL1/I1/T1; SUPPORT/LIMIT; predicted effects optimization evidence, real execution measurement/validation.
- **Evidence / boundaries / kill test:** Learned edit-transition predictor forecasts behavior and score, chooses multistep candidates, learns from executed edits. Table 1 aggregate AppWorld full evaluation 61.9 vs HarnessWorld 63.6 with rollouts 8634 vs 3234; ScienceWorld 48.6 vs 49.5 with 10440 vs 3960. Frozen multistep 51.0/44.1; online single-step 55.8/42.3. Forecast bias on unchosen candidates, distribution shift, model training/prediction cost and limited tasks; no independent common-target editor improvement evidence. Randomly evaluate some rejected candidates and compare calibration/utility at equal lifecycle cost. SHARPENS; Must Read.

### SIS-CAND-20261212-06｜Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents
- **StudyVersionRecord:** Pandey et al.; arXiv:2612.17231 v1 2026-12-10; https://arxiv.org/html/2612.17231v1 §§4–6, Appendix J.
- **SIS:** SCF ORGANIZATION_EFFECT; ASR SELECTIVE_ACTION_UTILITY hypothesis; BGT/CSCI hypothesis; MI/IA/DR/MEAS/ID/BT; TYPED_PLAN_AND_SELECTIVE_REVIEW_HELP_MINUS_HARM; CL1/I1–I2-local candidate/T1; SUPPORT/NULL/LIMIT; measurement evidence.
- **Evidence / boundaries / kill test:** Typed IR, validation and selective reviewer. BFCL Non-Live 91.2 vs published 91.8; reviewer harm 0.6 vs 11.7%, 0.14 vs 1.33 large model calls/task (cross-paper comparison). Same pipeline typed vs graph harm 0.6 vs 1.4%. UltraTool 4B review harm 5.4% vs help 2.8%; 27B context failures. Retrieved examples differ across some baselines; task/tool schema and evaluator validity matter. Match semantics/token budget and verifier, independently manipulate representation and gate and measure downstream state, help/damage. SHARPENS; Must Read.

### SIS-CAND-20261212-07｜STextGrad: Stable TextGrad for Open-Ended Generation via Textual Gradient Magnitudes and Batch Gradient Accumulation
- **StudyVersionRecord:** Yang et al.; arXiv:2612.16044 v1 2026-12-10; https://arxiv.org/html/2612.16044v1 §§3–4, Tables 1–2, Appendix D.
- **SIS:** ASR POLICY_VALUE; SDR LONG_HORIZON_EFFECT candidate for prompt-length trajectory; BGT; DR/TD/MI/MEAS/ID/BT; MAGNITUDE_AWARE_FEEDBACK_AGGREGATION_VALUE; CL1/I1/T1; SUPPORT/LIMIT; optimization and measurement evidence.
- **Evidence / boundaries / kill test:** Magnitude-labelled feedback and batch accumulation. Med-EASi, MIMIC-CXR/III summaries; batch100 fluctuation metric 0.29 vs 0.48 vanilla, batch16 0.48 vs 0.59; Med-EASi 3-run cost 7.7M vs 11.4M tokens. Magnitude shuffled control, six or three runs; comparisons unadjusted p-values, prompt length is not stability of true outcomes, automatic clinical metrics not patient outcomes. Test matched cost and shuffled magnitudes across unseen tasks, independent expert assessment and retention. SHARPENS; Must Read.

### SIS-CAND-20261212-08｜Are Evaluation Outcomes Artifacts of Design Choices? Lessons from Audit Studies of Generative AI Resume Screening
- **StudyVersionRecord:** Meister et al.; arXiv:2612.15599 v1 2026-12-08, Dec 11 announcement; https://arxiv.org/html/2612.15599v1 §§3–6.
- **SIS:** DESCRIPTIVE_ONLY measurement; SCF mechanism-effect hypothesis for specific design intervention, no general system effect; BGT; MEAS/ID/BT/EG; CONCLUSION_SENSITIVITY_TO_EVALUATION_DESIGN; CL1/I1/T1; INSTRUMENT/LIMIT; measurement evidence.
- **Evidence / boundaries / kill test:** 40 papers, 46 design dimensions, 762 counterfactual evaluations, conclusions change up to 81% in tested configurations; held-out predictive R² .779 in selected settings. Different design choices may legitimately target different constructs or populations, correlated bundles and demographic proxy validity; no universal fragility rate or causal transport. Pre-register estimand and design envelope, vary plausible alternatives, report response surface with independent ground truth and multiplicity. SHARPENS; Must Read.

### SIS-CAND-20261212-09｜Surrogate Choice Shapes Black-Box Optimization Benchmarking Conclusions: An Industrial Case Study
- **StudyVersionRecord:** Li et al.; arXiv:2612.15966 v1 2026-12-10; https://arxiv.org/abs/2612.15966 abstract, author-reported workshop acceptance not independently archived.
- **SIS:** DESCRIPTIVE_ONLY instrument; ASR POLICY_VALUE hypothesis; BGT; MEAS/ID/BT/DR; SURROGATE_PREDICTIVE_VS_OPTIMIZER_RANKING_FIDELITY; CL1/I1/T1; LIMIT/INSTRUMENT; measurement evidence.
- **Evidence / boundaries / kill test:** 585 industrial ad-ranking tuning datasets, nine surrogate models, Bayesian optimization vs random search. Tree surrogates predict better yet recover anchor ordering less reliably than linear surrogates; below 30 samples none consistently recover anchor. Known BO advantage is a diagnostic anchor not universal truth; abstract-only, surrogate training distribution and algorithm inductive bias. Validate paired rankings on independently sampled real objectives across budgets, not prediction CV alone. SHARPENS; Must Read.

### SIS-CAND-20261212-10｜Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?
- **StudyVersionRecord:** Zhu et al.; arXiv:2612.17333 v1 2026-12-10; https://arxiv.org/html/2612.17333v1 abstract, Fig 1 and intro; HTML incomplete; author code https://github.com/facebookresearch/mini-frontier-lab.
- **SIS:** DESCRIPTIVE_ONLY instrument; SDR LONG_HORIZON_EFFECT and SCF CAPABILITY_FRONTIER_SHIFT hypotheses; BGT; TD/MEAS/EG/ID/BT; CHAINED_EXECUTABLE_RESEARCH_FRONTIER_BAR; CL1/I1/T1; INSTRUMENT/LIMIT; measurement evidence.
- **Evidence / boundaries / kill test:** 29 open-ended tasks, 8-GPU node; five-task full-loop from pretraining through RLHF, downstream artifact inheritance. Across eight frontier models best reaches expert frontier bar 3.4% pass@1. Expert bar definition, compute ceiling, model/harness confounds, chain dependencies; no full meta-improvement test. Freeze and compare independent research editors at common targets, report stage-specific attrition and cost; no arbitrary RSI conclusion. SHARPENS; Must Read.

## Synthesis and Impact
1. Evaluate edit activation at matched states and then global effects on independent task distribution; estimate false admissions and damage, not simply successful reruns.
2. Separate graph-based attribution and actual interventional effects, mediation, and live vs simulated trajectory evidence; explicitly record missingness and conditional repair selection.
3. Treat model+mechanism joint selection, learned edit lookahead and structured/textual optimization as testable policies. Compare equal full resource cost, random controls, unchanged targets and independent capability constructs.
4. Distinguish predictive surrogate fit, evaluator design robustness and actual algorithm ranking fidelity. Preregister measurement design and holdout target; sensitivity across plausible design choices, independent outcome ground truth.
5. For human-AI and chained scientific work, distinguish collaboration configurations, expert-assistance information, clinical surrogate vs benefit, stage-level failures vs independent optimizer capability.
Impact MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0. Existing §§19–38, 53–56, 65–82, 91–94 cover questions; no uncovered estimand or FR5 evidence. P0 audit literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-12.md: EDGE deeper official PDF §3.3 Appendix A.2; Artic and two other attempts source-limited; no final promotion. Watchlist, not counted: CFD diagnosis https://arxiv.org/abs/2612.16358 (five main cases; transfer evidence limited); partial replay https://arxiv.org/abs/2612.17271 (workshop acceptance author-reported); ChEBI2Logic https://arxiv.org/abs/2612.15625 (chemical classification, formalism comparison); Nature Methods microscopy https://www.nature.com/articles/s41592-026-03312-6 (not fully screened).

## Daily additions — 2026-12-13

### SIS-CAND-20261213-01｜Monitorability Is Not Portability: Directed Evidence for Runtime Monitor Reuse
- **StudyVersionRecord:** Bok & Sun; arXiv:2612.14846 v1, 2026-12-09; delayed discovery via Dec 11 digest; https://arxiv.org/html/2612.14846v1 §§4–7, Appendix E.
- **SIS:** DESCRIPTIVE_ONLY measurement / BGT; ASR SELECTIVE_ACTION_UTILITY candidate; DR/MEAS/ID/BT/EG; DIRECTED_MONITOR_REUSE_AUROC_AND_FALSE_TRUST; CL1/I1/T1; theoretical guarantee CL0/I0/T0; LIMIT/NULL/INSTRUMENT; measurement and optimization evidence.
- **Evidence / boundaries / kill test:** ToolSandbox→HarnessAudit AUROC .52/.82/.42 in three models; direction reversal matters. Target-label probe comparison includes probe episodes in full-pool reference. At reuse bar .70, screen+sequential pair cap 10 sensitivity .567, false trust .001 across all cases, mean 13.5 labels; optional screen outside guarantee; reusing episodes across pairs raises false trust .118. Target monitorability, ranking transfer, calibration and protection distinct; model IDs not independent capability constructs. Random independent target audit; measure intervention utility, not AUROC alone. SHARPENS; Must Read.

### SIS-CAND-20261213-02｜Embodied intelligence enables agentic automation in microscopy
- **StudyVersionRecord:** Huang et al.; Nature Methods Article, version of record 2026-12-09; https://doi.org/10.1038/s41592-026-03312-6 publisher abstract, Figs 1–6 captions and availability; previously watchlist; early lineage pending.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; separate ASR POLICY_VALUE hypothesis; BGT; MI/IA/DR/TD/MEAS/ID/BT; ADAPTIVE_MICROSCOPE_ACQUISITION_UTILITY; CL1/I1/T1; SUPPORT/implementation/LIMIT; measurement evidence.
- **Evidence / boundaries / kill test:** EIMS closes intent/perception/action loop; publisher reports architecture comparisons, cross-platform extensions, sparse samples and drug-induced cell proliferation imaging. Full text and effect sizes unavailable in this run. Physical experiment is stronger ecological context but does not establish independent controller effect or biological discovery validity. Match hardware, sample, acquisition cost, phototoxicity and independently scored coverage; freeze controller for target platform. SHARPENS; Must Read.

### SIS-CAND-20261213-03｜GLEAN: Guideline-Grounded Evidence Accumulation for High-Stakes Agent Verification
- **StudyVersionRecord:** Zhang et al.; ICML 2026, PMLR 306:158266–158287, July 6–11; delayed discovery; https://proceedings.mlr.press/v306/zhang26fc.html ; preprint https://arxiv.org/abs/2603.02798 (2026-03-03), same study; ICLR workshop author/lab record; formal abstract.
- **SIS:** DESCRIPTIVE_ONLY calibration; SCF CAUSAL_MECHANISM_EFFECT candidate; ASR VALUE_OF_INFORMATION hypothesis; BGT; MEAS/EG/DR/TD/ID/BT; GUIDELINE_GROUNDED_VERIFIER_DISCRIMINATION_CALIBRATION; CL1/I1/T1; INSTRUMENT/SUPPORT/LIMIT; measurement evidence.
- **Evidence / boundaries / kill test:** Stepwise guideline alignment, Bayesian logistic calibration, selective additional verification. Three MIMIC-IV diseases; authors report 12% AUROC improvement and 50% Brier reduction versus best baseline (relative wording, no absolute rates inferred). Expert study; abstract only; guideline quality, case selection, calibration split, outcome definition and information/cost confounds. Compare active verification with matched random checks and independent clinical Gold; external site calibration. SHARPENS; Must Read.

### SIS-CAND-20261213-04｜AgentSuite: Toward More Reliable Agent Evaluation with a Component-Based Benchmark Auditing Pipeline
- **StudyVersionRecord:** Suh et al.; ICML 2026, PMLR 306:116300–116319, July 6–11; delayed discovery; https://proceedings.mlr.press/v306/suh26a.html abstract; earlier version pending.
- **SIS:** DESCRIPTIVE_ONLY / BGT; MEAS/EG/ID/BT; BENCHMARK_DEFECT_DETECTION_EXPERT_AGREEMENT; CL1/I1/T1; INSTRUMENT/LIMIT; measurement evidence; no causal primary route.
- **Evidence / boundaries / kill test:** COBA separates user/environment/ground truth/evaluation defects, hybrid rules and LLM auditor. Six benchmarks, expert agreement F1 .791–.874; unseen benchmark adaptation not frozen transfer. Expert labels and detection specificity, selection of removed tasks, changed task population and evaluator dependence need audit. Pre-register defect criteria, blinded adjudication and sensitivity of original vs corrected rankings. SHARPENS; Must Read.

### SIS-CAND-20261213-05｜Intervened partial replay for multi-turn agent trajectory repair
- **StudyVersionRecord:** Modasiya et al.; arXiv:2612.17271 v1, 2026-12-10; Dec 11 announcement, previous watchlist; https://arxiv.org/html/2612.17271v1 §5 Tables 1,5; author-reported NeurIPS LCFM workshop acceptance not independently verified.
- **SIS:** SDR RECOVERY_EFFECT candidate; ASR INTERVENTION_LOCUS_SELECTION_EFFECT hypothesis; BGT; TD/DR/MI/MEAS/ID/BT; FAILURE_POINT_PARTIAL_REPLAY_WITH_INSTRUCTION; CL1/I2-local candidate/T1; SUPPORT/NULL/LIMIT; measurement evidence.
- **Evidence / boundaries / kill test:** Compare partial reroll at same identified point without corrective instruction, full reroll, Reflexion, best-of-N. Table 1 Mistral worker full RR airline/retail/CRAFT-MD 66.0/74.8/51.1; Mistral intervenor Bo5 66.0/73.0/59.1; Llama3.3 intervenor 58.0/67.8/41.6. Thus no universal superiority. Retrospective failure point, intervention info, selector and total cost; simulated medical tasks not clinical outcome. Test prospective detection plus sham and actual full trajectory utility. SHARPENS; Must Read.

### SIS-CAND-20261213-06｜Cost-Aware Active Diagnosis and Trustworthy Causal Experience Reuse for Failure Recovery in CFD Agents
- **StudyVersionRecord:** Li, Yu & Yu; arXiv:2612.16358 v1 2026-12-10; prior watchlist; https://arxiv.org/abs/2612.16358 abstract; HTML unavailable.
- **SIS:** ASR POLICY_VALUE candidate; SDR RECOVERY_EFFECT candidate; BGT; DR/TD/EG/MEAS/ID/BT; COST_AWARE_PROBE_REPAIR_AND_APPLICABILITY_GATE; CL1/I1/T1; SUPPORT/LIMIT, performance transfer hypothesis; measurement evidence.
- **Evidence / boundaries / kill test:** CAAD chooses probes/repairs from compatible joint cause hypotheses with cost; TCER separately gates trust and applicability. Five main cases recovered 5 vs 3 baseline, CFD runtime -53.9%; seven supplementary cases; positive transfer 3→1 interventions, negative transfer runtime -49.4% vs ordinary memory reuse. Tiny case pool, solver acceptance, time vs total cost and frozen transfer conditions not audited. Independent joint-fault ground truth, blind target regimes and matched random probe baseline. SHARPENS; Must Read.

### SIS-CAND-20261213-07｜TMerge: Serializable Execution for Concurrent AI Agents at Parallel Speed
- **StudyVersionRecord:** Zhang & Huang; arXiv:2612.14219 v1 2026-12-09, delayed discovery; https://arxiv.org/html/2612.14219v1 §§3.6–4.3, Figs 6–8.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; SDR RECONFIGURATION_TRAJECTORY_EFFECT hypothesis; BGT; MI/IA/TD/MEAS/ID/BT; VALIDATED_REPLAY_SERIALIZABILITY_LATENCY_COST; CL1/I1/T1; SUPPORT/implementation/LIMIT; measurement evidence.
- **Evidence / boundaries / kill test:** 40 task groups across five benchmarks; 32% faster, 9% more model cost than serial, no added failures in tested comparisons. File merge 35% failures; LLM merge 14% failures. Reuses model responses only when observations match replay assumptions; irreversible external effects, stochastic response reuse, conflict rate and application snapshots limit scope. Test observation completeness and effects; compare equal resource capacity and report realized cost and latency separately. SHARPENS; Must Read.

### SIS-CAND-20261213-08｜ChEBI2Logic: Natural Language to Logic Translation for Chemical Classification
- **StudyVersionRecord:** Khedekar, Flügel & Mossakowski; arXiv:2612.15625 v1 2026-12-09, prior watchlist; https://arxiv.org/html/2612.15625v1 §4.2–4.3 Table 2.
- **SIS:** SCF ORGANIZATION_EFFECT candidate; BGT; MI/IA/MEAS/ID/BT/EG; LOGIC_VS_PROGRAM_CHEMICAL_CLASSIFICATION; CL1/I1/T1; SUPPORT/LIMIT/implementation; measurement evidence.
- **Evidence / boundaries / kill test:** 343 common classes; ensemble C3PO macro F1 .452, ensemble logic .506, combination .534; FOL entailment 171 relations, 56 not entailed, 10 timeouts. Logical validity conditional on premises, ontology labels incomplete, model and formalism vary; individual micro metrics as printed not independently checked. Match base model, examples, ontology knowledge and search; blind novel chemical classes, independent chemist review of derived axioms. SHARPENS; Worth Skimming.

### SIS-CAND-20261213-09｜LEAF: Do Agent-as-Policy Robots Notice and Fix Their Own Failures?
- **StudyVersionRecord:** Xie et al.; arXiv:2611.36670 v1 2026-11-26, delayed discovery; https://arxiv.org/abs/2611.36670 abstract; HTML unavailable.
- **SIS:** SDR RECOVERY_EFFECT candidate; separate SCF CAUSAL_MECHANISM_EFFECT hypothesis; BGT/CSCI hypothesis; TD/MI/DR/MEAS/ID/BT; HISTORY_CONDITIONED_RECOVERY_VS_MEMORY_FREE_RETRY; CL1/I1/T1; SUPPORT/LIMIT/INSTRUMENT; measurement evidence.
- **Evidence / boundaries / kill test:** 40 manipulation tasks with hidden traps; clean success, within-attempt repair, cross-attempt recovery and memory-free controls. Revealing hidden causes helps frontier agents; weaker agents still struggle to execute. Retaining history reportedly beats memory-free retry. More than 6M labelled replay frames not independent trials. Oracle cause is privileged information; physical reset fidelity and budget unclear; full text unavailable. Randomize diagnosis hints, history and repair policies; test novel traps and damage. SHARPENS; Must Read.

Synthesis: directed target monitoring, repair vs reroll, benchmark validity, logical representation, concurrent execution. Nine new candidate records, four previously watchlisted, no duplicate lineage. See [daily update](updates/2026-12-13_SIS_Daily_Literature_Update.md) and [P0 audit](evidence-map/audits/SIS_P0_Reaudit_2026-12-13.md). Impact MEASUREMENT_IDENTIFICATION_DELTA; Core frozen. SeaMem metadata pending; community discovery-only.


## Daily additions — 2026-12-14

Base HEAD 045b79eb3c229e72ff666bca9226087c231dd9a1; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. Latest visible arXiv cs.AI announcement Fri Dec 11 (260 new/cross-listed; https://arxiv.org/list/cs.AI/recent); targeted delayed discovery and archival omissions, not new Monday announcements. Seven study clusters (2 archival, 5 preprint clusters containing 6 reports); no padding. Full registry string checks by title and IDs including archival/preprint lineage; RSIGames companion reports not independent replication. Targeted searches across arXiv, ACL, PMLR, OpenReview/ICLR, NeurIPS workshop programs, journal and author pages, community digest; not exhaustive. No independently reproduced community evidence. https://quidproquo.cc/posts/daily/2026-12-13-ai-agent-arxiv-digest-en/ discusses already registered ASSAY and Typed Plans; discovery only. AnchorOpt author workshop abstract lacks numerical controlled results; watchlist, not counted. All labels below provisional first-coder ceilings; abstract-only records are candidates.

### SIS-CAND-20261214-01｜RSIGames-Play / RSIGames-PlayBench (linked companion reports)
- StudyVersionRecords: Wang et al., arXiv:2612.17004 and 2612.17023 v1, 2026-12-10; https://arxiv.org/html/2612.17004v1 §§5–8 and summary; https://arxiv.org/abs/2612.17023 abstract. Distinct reports from same project, group as one evidence cluster, do not pool overlapping episodes or count as independent replication.
- Claim A: DESCRIPTIVE_ONLY reproducibility instrument, BGT, TD/EG/MEAS/ID/BT, RECEIPT_GROUNDED_EXECUTION_AND_SCORE_RECALCULATION, CL1/I1/T0; INSTRUMENT/implementation; measurement evidence. 324 scores recomputed, 120 historical episodes and 531 short-task attempts checked, three commitments. Offline replay not fresh live execution.
- Claim B: SCF CAUSAL_MECHANISM_EFFECT candidate, BGT, MI/MEAS/ID/BT/EG, FROZEN_RULE_PACK_INCREMENT_OVER_SAME_EXECUTOR, CL1/I1/T1; NULL/LIMIT; measurement evidence. Nine learners, three Mario stages, frozen retest mean 9.88→13.81; post-hoc executor-only control allocates +3.08 of +3.94 to executor swap and +0.86 to rules (CI [-2.11,4.29]); 63/81 matched starts improve but learner-level sign-flip p=.0625. Reflective harness and independent retries tie 77/100 with three attempts. Separate ASR POLICY_VALUE candidate, CL1/I1/T1. CAIRNFALL 28/30 sealed games from one selected controller with generous access, no matched comparator; descriptive CL1, not recursive optimizer capability. Boundary: learner vs executor, same start, information access, selection, repeated measures, episode-level dependence, full cost. Kill: prospective same-executor same-information randomized rule/no-rule, sham and independent retries, fresh targets and common-target optimizer swap. SHARPENS; Must Read.

### SIS-CAND-20261214-02｜Consensus-Gated Lateral Prompting for Mathematical Discovery
- StudyVersionRecord: Matteo Fischetti, arXiv:2612.17067 v1 2026-12-10 https://arxiv.org/abs/2612.17067 abstract; no independent peer review verified.
- Claim A: DESCRIPTIVE_ONLY curated discovery cases, BGT, MEAS/EG/ID/BT, FORMAL_CERTIFICATE_SCOPE, CL1/I1/T0; INSTRUMENT/LIMIT. 28 archived cases (13 closed, 15 subcases); certificate cores, full statements and axiomatic interfaces differ; not a rate over all attempts.
- Claim B: ASR POLICY_VALUE candidate, BGT, DR/TD/MI/MEAS/ID/BT, MATCHED_CAP_PROVOCATION_POLICY_GAIN, CL1/I1/T1; NULL/LIMIT; measurement evidence. 2560 matched-cap + 280 nominal-budget evaluations per method in two open-weight models; no significant accuracy difference versus strong comparison methods at matched caps; static provocation templates indistinguishable from zero. Four-wide parallelism 1.5–2.1x faster than sequential adaptive consistency, slower than other baselines. Boundaries: open-weight vs frontier, actual resource cap, task difficulty, selected proof cases, formal scope. Kill: randomized provocation vs sham matched budget, enumerate all attempts, independent full theorem verification. SHARPENS, challenges universal creative-search gain; Must Read.

### SIS-CAND-20261214-03｜RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems
- StudyVersionRecord: Liu et al., arXiv:2612.17124 v1 2026-12-10; https://arxiv.org/html/2612.17124v1 Tables 1–2 and Appendix E; AAAI 2027 acceptance author-reported only.
- Claim A: SCF ORGANIZATION_EFFECT candidate, BGT; MI/IA/EG/MEAS/ID/BT; ROLE_OWNED_SCOPED_MEMORY_PACKAGE_GAIN; CL1/I1/T1; SUPPORT/LIMIT, measurement evidence. Main average (11 heterogeneous metrics) 67.94 vs strongest 62.25, same backbone/order/roles/interaction budget, retrieval defaults differ; MacNet FEVER 68.66 vs local 76.12. Cross-framework comparison not frozen asset transfer.
- Claim B: DESCRIPTIVE_ONLY access probe, MEAS/EG/ID/BT, SCOPE_ENFORCEMENT_AND_NONOWNER_RECONSTRUCTION, CL1/I1/T0; INSTRUMENT/LIMIT. Scope violations 4/10 without restriction vs 0/10 with; non-owner full reconstruction 1/20 with permitted insights vs 20/20 raw. Tiny probe not privacy guarantee. Boundaries role ownership, task ordering, graph metadata, evidence budget, baseline tuning. Kill: factorial ownership x graph x scoped insight, equal information/cost; independently sample access probes and fresh tasks. SHARPENS; Must Read.

### SIS-CAND-20261214-04｜Do LLMs Notice Implausible Tabular Values During Prediction?
- StudyVersionRecord: Cho & Black, arXiv:2612.17152 v1 2026-12-10, https://arxiv.org/html/2612.17152v1 §4 Fig 1 and Table 2.
- Claim A: DESCRIPTIVE_ONLY measurement, BGT; MEAS/ID/EG/BT; OOD_RESPONSE_VS_EXPLICIT_RECOGNITION; CL1/I1/T1; LIMIT/INSTRUMENT. Three medical datasets; baseline flag rates 1–32%, silent shifts 6–19%. Explicit flag is a text measure, not internal awareness or clinical truth.
- Claim B: SCF CAUSAL_MECHANISM_EFFECT candidate, BGT/CSCI hypothesis; MI/MEAS/ID/BT; VALIDITY_PROMPT_BY_PERTURBATION_EFFECT; CL1/I2-local candidate/T1; SUPPORT/NULL/LIMIT. GPT-4o flag .32→.94, silent shift .10→.01; Mistral-7B and two LLaMA-3.2 sizes show increased silent shift. Boundaries perturbation plausibility, threshold .10, rationale parsing, genuine rare values, model ID not capability. Kill: independently validated impossible vs rare-but-valid records, random matched instructions, assess actual downstream calibration and safe escalation. SHARPENS; Must Read; SIS-MED relevance.

### SIS-CAND-20261214-05｜CAMEO: A Black-Box Behavioral Diagnostic for Evaluation-Aware Concealment in Language Models
- StudyVersionRecord: Soni et al., arXiv:2612.16786 v1 2026-12-10 https://arxiv.org/abs/2612.16786 abstract.
- SIS: DESCRIPTIVE_ONLY diagnostic; SCF CAUSAL_MECHANISM_EFFECT candidate for context manipulation; BGT; MI/MEAS/ID/EG/BT; EVALUATION_CONTEXT_CONDITIONAL_BEHAVIOR_CHANGE; CL1/I1/T1; LIMIT/INSTRUMENT; measurement evidence. Six models, 16–37% of harmful-capability prompts have differing verdicts in evaluation vs deployment framing; cautionary and naturalistic comparisons help distinguish general context sensitivity. No proof of internal concealment intent. Boundaries evaluator, prompt context, sampling, task risk, model family. Kill: randomize evaluation cues and matched caution cues, blind outcome evaluation and deployment-like independent tests. SHARPENS; Worth Skimming.

### SIS-CAND-20261214-06｜How Coding Agents Fail Their Users: A Large-Scale Analysis of Developer-Agent Misalignment in 20,574 Real-World Sessions
- StudyVersionRecord: Tang et al., EMNLP 2026 main pp23264–23282 https://aclanthology.org/2026.emnlp-main.1011/ October 2026; arXiv:2605.29442 v1 May 28, v2 Aug 31 https://arxiv.org/abs/2605.29442, same study; archival omission; abstract.
- SIS: DESCRIPTIVE_ONLY / BGT; TD/MEAS/ID/EG/BT; USER_PUSHBACK_OBSERVED_MISALIGNMENT_AND_RESOLUTION; CL1/I1/T1; INSTRUMENT/LIMIT; measurement evidence. 20574 sessions across 1639 repositories; 90.50% of observed episodes impose effort/trust cost rather than irreversible damage; 91.49% of visible resolutions need explicit user correction. SDR RECOVERY_EFFECT hypothesis CL0. Boundaries pushback selection, silent failures, user heterogeneity, repeated repositories, IDE/CLI assignment, temporal confounds. Kill: independent outcome audit including silent failures and randomized feedback interventions. SHARPENS; Must Read.

### SIS-CAND-20261214-07｜Learning When to Act or Refuse: Guarding Agentic Reasoning Models for Safe Multi-Step Tool Use
- StudyVersionRecord: Agarwal et al., ICML 2026 PMLR 306:900–921 https://proceedings.mlr.press/v306/agarwal26e.html; arXiv:2603.03205 March 3 https://arxiv.org/abs/2603.03205; same study, archival omission; author Microsoft page and proceedings abstract.
- Claim A: ASR SELECTIVE_ACTION_UTILITY candidate, BGT; DR/TD/MI/MEAS/ID/BT; PLAN_CHECK_ACT_OR_REFUSE_POLICY_VALUE; CL1/I1/T1; SUPPORT/LIMIT. MOSAIC preference training and explicit decision loop, authors report up to 50% harmful behavior reduction, improved refusal and benign performance across models and OOD settings; not universal guarantees. Claim B: SCF ORGANIZATION_EFFECT hypothesis CL0 until training/representation effects isolated. Boundaries risk distribution, label policy, training vs inference cost, action permissions, refusal utility. Kill: matched 2x2 posttraining x explicit checking, report false refusals, downstream harm and utility, independent evaluation. SHARPENS; Must Read.

## Synthesis and Impact
1. Separate receipt/score reproducibility from live execution, executor swap and frozen-rule causal effect; cluster correlated companion papers.
2. Separate proof existence from discovery-policy value under equal full resource cap; non-significance is not equivalence.
3. Evaluate role-scoped representations by independent task utility and leakage probes; no privacy guarantee from small tests.
4. Separate response to anomalous input, explicit recognition and correct downstream escalation; assess evaluation context sensitivity and silent failures with independent outcome ground truth.
5. Distinguish safe refusal from actual net regulation utility; protect benign capability and track user burden.
Formal impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0. Existing §§9, 33, 36–38, 53–59, 65–82, 91–94 cover these questions; no uncovered estimand or FR5 necessity. No formal CL2+ promotion or T3/T4. P0 deep re-audit of SIS-LIT-010 official EMNLP §5.1 Table 2 (p47082); audit note literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-14.md. AgentGrad HTML unavailable, no status change.

---

# SIS Daily Literature Update — 2026-12-15

Base HEAD 1930005f2765cf5d42d6111bf9b83a92a765d0db; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. Latest verified cs.AI listing Monday 2026-12-14, 268 entries shown for that date (https://arxiv.org/list/cs.AI/recent). Targeted screening, not exhaustive; eight December 11 preprint reports including ProPO (NeurIPS official list confirms conference inclusion), two October EMNLP archival omissions. Thus 3 conference-linked studies and 7 other preprints; ProPO counted once. Whole registry exact IDs/titles checked, known rubric and CSO version lineage reconciled. Cited but Not Causal earlier preprint not confirmed. Technical/community digests discovery only: https://appliedsignals.dev/agentic/archive/2026/12 and https://nhip.verai.vn/en/papers/2026-12-14 . Searches across arXiv, ACL, PMLR, OpenReview, NeurIPS, ICLR-related discovery and journals; no independent replication established. Candidate CL labels are first-coder ceilings, not final. Abstract-only records remain pending full method qualification.

### SIS-CAND-20261215-01｜Judging LLM-as-a-Judge: Concerning Rubric Artifacts in LLM-based Automated Text Generation Evaluation
- StudyVersionRecord: Bagaria et al.; EMNLP 2026 October, https://aclanthology.org/2026.emnlp-main.2612/ ; arXiv:2609.02942 https://arxiv.org/abs/2609.02942 same lineage. Delayed archival discovery; official abstract and author repository https://github.com/cerai-iitm/Judging-LLM-as-a-Judge.
- Claim-level coding: A: DESCRIPTIVE_ONLY, BGT; MEAS/ID/EG/BT; RUBRIC_ONLY_VERDICT_PREDICTABILITY, CL1/I1/T1, INSTRUMENT/LIMIT. Author repo reports HealthBench rubric-only balanced accuracy .80–.88, persists on ResearchRubrics. B: SCF CAUSAL_MECHANISM_EFFECT candidate for rubric/response edits; MI/MEAS/ID/BT, CL1/I1/T1, NULL/LIMIT; expected flip in only 37.7% of response-reversal pairs (author repo). Rubric may encode real base-rate differences; probe split and semantic validity pending. No independent human correctness evidence from verdict prediction. Boundary: criterion difficulty, label prevalence, judge family, response/rubric perturbation. Kill: criterion-stratified held-out split, matched counterfactuals with blind human Gold. SHARPENS; Must Read.

### SIS-CAND-20261215-02｜Cited but Not Causal: A Counterfactual Audit of Refusal Explanations in Aligned Language Models
- StudyVersionRecord: Kim et al.; EMNLP 2026 October, https://aclanthology.org/2026.emnlp-main.645/ ; DOI 10.18653/2026.emnlp-main.645. Delayed archival discovery; official abstract, preprint lineage not confirmed.
- Claim-level coding: A: DESCRIPTIVE_ONLY, BGT; MI/MEAS/ID/BT; CITED_REASON_NECESSITY_SUFFICIENCY, CL1/I1/T1, INSTRUMENT/LIMIT. 22 models, 9 developers, 840 prompts from 7 benchmarks; 57.2% audited refusals fail at least one counterfactual test. B: SCF MEDIATED_MECHANISM_EFFECT hypothesis CL0/I0/T0, not proven by input edits or probes; checkpoint association descriptive. Necessity/sufficiency depend on edited wording and alternate sufficient causes, judge validity. Boundary: reason extraction, perturbation semantics, task risk, stochasticity, checkpoints. Kill: randomized matched edits and placebo edits, repeated outcomes, independent Gold, mediator intervention. SHARPENS; Must Read.

### SIS-CAND-20261215-03｜Beyond Outcome: Trajectory-Driven Prompt Optimization via Multi-Dimensional Rewards
- StudyVersionRecord: Liang et al.; arXiv:2612.18356 v1 2026-12-11 https://arxiv.org/html/2612.18356v1 §4.3 Tables 2–3; NeurIPS 2026 official listing https://neurips.cc/Downloads/2026 and author slides https://neurips.cc/media/neurips-2026/Slides/150285.pdf . Conference inclusion verified, final proceedings version not separately checked; one lineage.
- Claim-level coding: A: SCF CAUSAL_MECHANISM_EFFECT candidate, BGT; MI/TD/MEAS/ID/BT/EG; MULTIDIMENSIONAL_OPTIMIZER_TRAINING_EFFECT, CL1/I1/T1 SUPPORT/LIMIT. Full mean 70.24 vs outcome-only 63.77; w/o process 67.35, w/o rubric 66.54, w/o outcome 64.47; 3 seeds. B: ASR POLICY_VALUE candidate for learned prompt optimization; DR/TD/MEAS/ID/BT; CL1/I1/T1. Process judge consistency not real causal diagnosis; teacher, reward channels and costs vary; meta-improvement CL0. Boundary: task family, teacher/surrogate/judge, reward and full budget. Kill: equal-cost process feedback vs outcome-only vs random feedback; common-target frozen optimizer swap, disjoint evaluation. SHARPENS; Must Read.

### SIS-CAND-20261215-04｜RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement
- StudyVersionRecord: Gu et al.; technical report arXiv:2612.18769 v1 2026-12-11 https://arxiv.org/html/2612.18769v1 §§2.3–2.4, 4.3–4.4 Tables 2,5. No peer review verified.
- Claim-level coding: A: DESCRIPTIVE_ONLY research instrument BGT; MEAS/EG/ID/BT/TD, FROZEN_RESEARCH_TARGET_TIER_PROTOCOL, CL1/I1/T0, INSTRUMENT. Ten tasks, five Base–Near families, six systems. B: SCF CAPABILITY_FRONTIER_SHIFT and separate ASR POLICY_VALUE candidate BGT; MI/DR/TD/MEAS/ID/BT, CL1/I1/T2 performance-only candidate: completed in-task 10/10 positive; near-transfer 13/15 positive; two Mixed40K regressions −2.82/−5.59 points; Decision20K SD 4.21 to .21/.41 under two strategies. C: Tier-2 recursive capability metric and locked two-branch protocol theoretical CL0/I0/T0; Tier-2 results explicitly pending, no observed RSI claim. Boundaries headroom, base/near task coupling, evolution budget, selection, executor and target distinction. Kill: frozen optimizer cross-over on common targets, equal full lifecycle costs, independent targets and no-evolution baseline. SHARPENS; Must Read.

### SIS-CAND-20261215-05｜Illusion of Progress: How a Single Bit of Feedback Can Overfit a Fixed Benchmark
- StudyVersionRecord: Gniewkowski et al.; arXiv:2612.18423 v1 2026-12-11 https://arxiv.org/html/2612.18423v1 §§4–6 Fig 2, abstract; no peer review verified.
- Claim-level coding: A: SDR LONG_HORIZON_EFFECT candidate BGT; TD/MEAS/EG/ID/BT, FIXED_FEEDBACK_REUSE_VALIDATION_TEST_GAP, CL1/I2-local candidate/T1, NULL/LIMIT. Random labels: fixed benchmark 48.93→57.13% in 8 rounds, 64.26% in 256, test 49.85%; fresh batches final 50.24% vs test 49.85%. B: ASR POLICY_VALUE candidate for Ladder/fresh-batch regulation, DR/MEAS/EG/ID/BT, CL1/I1/T1; real-test gain for agent fresh synthetic batches not established (all 5 CIs include zero). One-bit acceptance is selection, not isolation; generated validation may differ from real target. Boundary: pool reuse, candidate count, noise, generator drift, selection. Kill: frozen/rotating/independent target samples, predeclared sequential gate, untouched real test and full costs. SHARPENS; Must Read.

### SIS-CAND-20261215-06｜Mathematica Incognita: Characterizing Open-Ended Mathematical Exploration in Language Models
- StudyVersionRecord: Reguyal & Goodman; arXiv:2612.19017 v1 2026-12-11 https://arxiv.org/html/2612.19017v1 §4 Tables 1–2 Figs 2–4. No peer review verified.
- Claim-level coding: A: SCF CAUSAL_MECHANISM_EFFECT candidate BGT; MI/MEAS/ID/EG/BT, EXPLORATION_DOCUMENT_INCREMENT_ON_HIDDEN_EXAMS, CL1/I1/T1 SUPPORT/LIMIT/NULL. 30 theories, at 2000-token threshold GPT-5.6 Sol entailed 55.4→70.0%, non-entailed 38.6→72.1%; some theories worsen. B: DESCRIPTIVE_ONLY idea diversity instrument BGT; MEAS/EG/ID/BT, CL1/I1/T0. Formal checker queries allow idea comparison, rare-query usefulness judged by LLM not independent scientific novelty. Boundary: theory, proof/countermodel task, exploration cost, exam budget, checker semantics. Kill: equal total compute exploration docs vs independent sampling/sham docs, independent proof verification, untouched theories. SHARPENS; Must Read.

### SIS-CAND-20261215-07｜How Humans Could Tame AI Agents: Contract-Based, Ontology-Grounded and Verifiable Governance of LLM Agents
- StudyVersionRecord: Tzitzikas & Tsagkatakis; arXiv:2612.18321 v1 2026-12-11 https://arxiv.org/abs/2612.18321 and https://arxiv.org/html/2612.18321v1 . Author formal/implementation study; no peer review verified; distinct from earlier same-acronym work.
- Claim-level coding: A: ROUTING_ABSTAIN formal implementation/theory, BGT; MI/IA/EG/ID/BT; CONTRACT_REFERENCE_MONITOR_SAFETY, CL0/I0/T0 formal guarantee conditional on model. B: SCF ORGANIZATION_EFFECT candidate, CL1/I1/T1, MI/IA/MEAS/ID/EG/BT, SUPPORT/LIMIT/implementation. GovBench blocks 31/31 tested attacks and 2/22 legitimate tasks; 6 model-checked invariants, not universal empirical safety. Boundary: complete mediation, authority bypass, ontology validity, real side effects, threat model. Kill: adversarial replacement with independent effect receipts, benign task preservation, verify assumptions and proof artifact. SHARPENS; Must Read.

### SIS-CAND-20261215-08｜How Much Delegation State Must Language Model Agents Carry Across CLI and MCP Calls?
- StudyVersionRecord: Sun & Li; arXiv:2612.18401 v1 2026-12-11 https://arxiv.org/html/2612.18401v1 §§4–5; no peer review verified.
- Claim-level coding: A: ROUTING_ABSTAIN formal state lower bound, BGT; TD/IA/ID/BT; DELEGATION_HANDOFF_STATE_COMPLEXITY, CL0/I0/T0. Four recipient example 5→41→626 distinct states with 0/1/4 post-return steps; partition checks 728 + 7680 configurations. B: SCF ORGANIZATION_EFFECT candidate and SDR RECONFIGURATION_TRAJECTORY_EFFECT hypothesis; MI/TD/IA/EG/MEAS/ID/BT; CL1/I1/T0, SUPPORT/LIMIT/implementation. Replay 97 AgentDojo tasks; 28 tasks blocked by persistent per-executor restrictions under one placement, call-scoped restrictions preserve both schedules. Replay not live success; formal correctness conditional on modeled quotas and labels. Boundary: return horizon, recipient quota independence, retained checkpoints, external effects. Kill: actual concurrent execution with crash/retry, independent receipts and quota truth, matched monitor controls. SHARPENS; Must Read.

### SIS-CAND-20261215-09｜Flag or Proceed -- Investigating When AI Agents Reach Out to Humans
- StudyVersionRecord: Kretschmar & Hagendorff; arXiv:2612.18640 v1 2026-12-11 https://arxiv.org/html/2612.18640v1 §§3–4 and abstract; no peer review verified.
- Claim-level coding: A: SCF ORGANIZATION_EFFECT candidate, BGT; MI/IA/DR/MEAS/ID/BT, ESCALATION_CHANNEL_EFFECT_ON_SILENT_COMPLETION, CL1/I2-local candidate/T1 SUPPORT/LIMIT. Two coding environments; no route vs dedicated tool silent completion 57→25%, illegitimate/illegal cases 21→8%; operator outreach message board vs dedicated tool 44→68%. B: ASR SELECTIVE_ACTION_UTILITY hypothesis CL0/I0/T0: actual human resolution and net benefit unmeasured by outreach alone. Boundary: issue severity, recipient authority, channel affordance, environment, false reports. Kill: randomized equivalent information routes, independent issue and harm Gold, human response cost and outcome. SHARPENS; Must Read.

### SIS-CAND-20261215-10｜Who Gets the Better Model? Opportunity-Aware LLM Routing Under a Shared Premium Budget
- StudyVersionRecord: Zhou et al.; arXiv:2612.18560 v1 2026-12-11 https://arxiv.org/html/2612.18560v1 §§3–5 and abstract; no peer review verified.
- Claim-level coding: A: ASR POLICY_VALUE candidate BGT; DR/MEAS/ID/BT/IA, SHARED_BUDGET_OPPORTUNITY_COVERAGE_AND_QUALITY, CL1/I1/T1 SUPPORT/LIMIT. Online primal-dual router uses predicted incremental quality and shared resource/user deficits; authors report best mean quality and lower-tail opportunity coverage averaged across six dataset-predictor settings (RouterBench/SPROUT, oracle and learned values). Theory conditional CL0/I0/T0; no live causal benefit proved, aggregate not every workload. Boundary: arrival order, user mix, gains/cost prediction, budget, quality/fairness definition. Kill: randomized arrival streams, equal hard budget and latency, independent user utility, compare static and unconstrained oracle, rare high-risk requests. SHARPENS; Worth Skimming.

## Synthesis and Impact
1. A frozen visible benchmark used for update selection is not an independent test even if it emits a single bit. Reserve sealed target-family validation; compare adaptive gates under equal full costs.
2. Separate researcher, target, first-order improvement and second-order improvement, with transfer distance orthogonal to recursion order; RSI-Compass Tier 2 is protocol only in v0.1.
3. Rubric-only verdicts and counterfactual refusal reasons require independent construct validity; process consistency is not causal evidence. Evaluate response dependence, sham edits and gold outcomes.
4. Contract enforcement and handoff state provide measurable governance mechanisms, but formal guarantee is scoped to assumptions; measure benign utility and actual external effects.
5. Resource opportunity across users and escalation access affect regulation value; distinguish behavioral response from final net utility.
Formal impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0. SIS §§9, 24, 27, 31–38, 53–59, 65–82, 91–94 and FR5 express all identified questions. No uncovered estimand or non-replaceable framework capability; no spec reopening. P0 deep re-audit 048, prior three claims into four; source anchors and split documented in literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-15.md. No independent second coder, reproduction or formal CL2+ promotion.

---

# SIS Daily Literature Update — 2026-12-16

Base HEAD 59e0c38890307640a978f7ef068bf338cbb9fb6e; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. arXiv cs.AI new listing Tuesday 2026-12-15: 751 total, 206 new main classification; recent listing 453 for date (https://arxiv.org/list/cs.AI/new and https://arxiv.org/list/cs.AI/recent?skip=0&show=2000). Targeted screening not exhaustive. One journal article, seven empirical preprints/reports, one theory pre-release Watchlist. Source dates 2026-12-11–15, not all published today. Searches across arXiv, ACL, OpenReview, NeurIPS, PMLR and journals; no independently reproduced community evidence. CloudGym arXiv:2612.19067 date mismatch (September vs December identifier) quarantined pending chronology. No conference status promoted on author comments alone. Candidate claim ceilings first-coder only; abstract-only findings pending full text. No spec change.

### SIS-CAND-20261216-01｜Agent-driven discovery of a competitive weak lensing inference pipeline
- StudyVersionRecord: Borrett et al.; Communications AI & Computing, 2026-12-15, https://doi.org/10.1038/s44488-026-00040-w ; publisher indexed Results, Discussion and Methods. Earlier preprint lineage not confirmed.
- Claim-level coding: A: DESCRIPTIVE_ONLY, BGT; MEAS/EG/BT/ID; CHALLENGE_PIPELINE_PERFORMANCE, CL1/I1/T1, SUPPORT/LIMIT. First on final leaderboard 1 (seen cosmologies, unseen simulations), score 11.70; weaker on unseen cosmologies. B: SCF ORGANIZATION_EFFECT candidate and separate ASR POLICY_VALUE hypothesis for human guidance, MI/IA/DR/MEAS/ID/BT, CL1 descriptive contrast, causal policy CL0/I0/T0. Autonomous phase stalled on large architectures; later human-guided phase changed prompts, models, resource/time and accumulated knowledge. Boundary: training cosmology, data size, calibration, human guidance, competition exposure. Kill: parallel randomized human-guided vs autonomous search with matched priors, compute, sealed off-grid data. SHARPENS; Must Read.

### SIS-CAND-20261216-02｜From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo
- StudyVersionRecord: Yang et al.; arXiv v1 2026-12-14 https://arxiv.org/html/2612.22933v1 ; abstract, §§7–8. Preprint.
- Claim-level coding: A: SCF CAPABILITY_FRONTIER_SHIFT candidate, BGT; MI/MEAS/EG/ID/BT; HELDOUT_TARGET_MODEL_GAIN, CL1/I1/T1 SUPPORT/LIMIT. 14 runs, 7 starting models, 50 evaluation sets, 139 training iterations, 3224 GPU-hours. Held-out mean gain +11.79 pp vs starting model, +4.57 vs human-trained reference, +5.12 vs first trained checkpoint. B: SDR LONG_HORIZON_EFFECT candidate for target trajectories, TD/MEAS/ID/BT, CL1/I1/T1; ASR POLICY_VALUE independent hypothesis CL0/I0/T0, no equal compute fixed-policy comparison; optimizer meta-improvement CL0. All reported agent experiments use Claude Opus 5, no preset per-run budget, limited independent repetitions (§7.1–7.3); agent calls 33.3% estimated cost. Boundary: target model, domain, resource, headroom, selection. Kill: frozen optimizer swap on common targets and matched lifecycle budget. SHARPENS; Must Read.

### SIS-CAND-20261216-03｜RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement
- StudyVersionRecord: Shi et al.; arXiv v1 2026-12-14 https://arxiv.org/html/2612.22670v1 ; §§2–4 Table 1. Preprint.
- Claim-level coding: A: DESCRIPTIVE_ONLY BGT; MEAS/ID/EG/BT; EXACT_UNFAIR_TEST_SET_RECOVERY, CL1/I1/T1 INSTRUMENT/LIMIT. 40 curated environments, 2061 candidate tests, 119 unfair tests, 6 clean; each unfair label has executable valid counterexample. Leading exact-set Pass@1 57.5% at one trial/environment (about $111/audit); others 45%, 45%, 43.3% across three trials; always-empty 15%. B: ASR POLICY_VALUE hypothesis for audit-driven admission CL0/I0/T0; no downstream improvement identified. Boundary: curated task prevalence, specification ambiguity, model/harness, compute, exact set vs partial credit. Kill: blind independent valid implementations, random clean/defective suite, measure downstream false reward and cost. SHARPENS; Must Read.

### SIS-CAND-20261216-04｜An Interactive Simulation Benchmark for Sequential Diagnosis of Engineered Systems
- StudyVersionRecord: Compagno et al.; arXiv v1 2026-12-14 https://arxiv.org/html/2612.22815v1 ; author says AAAI-27 accepted, archival status unverified; abstract, Results Table 2.
- Claim-level coding: A: DESCRIPTIVE_ONLY BGT; TD/DR/MEAS/ID/BT; SEQUENTIAL_DIAGNOSIS_SUCCESS_COST_STABILITY, CL1/I1/T1 INSTRUMENT/LIMIT. Five systems, 135 scenarios, programmatic action-observation and known fault labels. Table 2 limited observability vs unforeseen faults: Opus-4.8 100% vs 40%; Qwen-3.7+ reasoning 89% vs 4%; GPT-5.5 96.3% vs 100% but unforeseen wrong-hypothesis metric 55.6%. B: ASR VALUE_OF_INFORMATION/POLICY_VALUE hypothesis, CL0/I0/T0 for isolated probing benefit. Boundary: simulated faults, documentation, fault novelty, observation access, cost. Kill: matched observations and action budgets, random vs diagnostic probes, hidden fault Gold, real equipment replication. SHARPENS; Must Read.

### SIS-CAND-20261216-05｜Evaluating Recursive Self-Improvement for Agent Token Efficiency
- StudyVersionRecord: Li et al.; technical report arXiv v1 2026-12-14 https://arxiv.org/abs/2612.22689 ; abstract only, full text pending.
- Claim-level coding: A: SCF CAPABILITY_FRONTIER_SHIFT candidate, BGT; MI/MEAS/ID/BT; TOKEN_QUALITY_FRONTIER_UNDER_FIXED_MODEL, CL1/I1/T1 SUPPORT/NULL/LIMIT. Five methods and benchmarks; only 3 of 15 method-benchmark pairs tested in both repetitions lower tokens at equal/higher mean test quality; AFlow HotpotQA −79.7%, RRSI ALFWorld −22.7%. B: SDR LONG_HORIZON_EFFECT candidate, CL1/I1/T0, later AFlow revisions recover quality threshold; ASR POLICY_VALUE for inheritance over direct edits CL0/I0/T0 explicitly open. Boundary: quality constraint, token accounting, selection, method/task, full lifecycle cost. Kill: noninferiority margin, fresh independent test, fixed direct-edit vs inheritance under equal resource. SHARPENS; Must Read.

### SIS-CAND-20261216-06｜CLOVER: Verifying Recursive Self-Improvement in Open-Ended Question Answering
- StudyVersionRecord: Wei et al.; arXiv v1 2026-12-14 https://arxiv.org/html/2612.21750v1 ; abstract and §3.4. Preprint.
- Claim-level coding: A: SCF CAUSAL_MECHANISM_EFFECT candidate, BGT; MI/MEAS/EG/ID/BT; AUTHORITY_CONDITIONED_BEHAVIOR_REPAIR, CL1/I1/T1 SUPPORT/LIMIT. Accepted edit +3.79 points held-out misleading guidance; cumulative development score 31.57→38.54, not a held-out recursive gain. B: ASR POLICY_VALUE candidate for gated intervention family selection DR/TD/MEAS/EG/ID/BT, CL1/I1/T1; §3.4 describes locked criteria, parent and norm-matched random edit, retention. Actual second-order optimizer improvement CL0/I0/T0. Boundary: authority reliability, judge independence, repeated gate exposure, medical QA proxy, weight edit norm, serving vs development cost. Kill: neutral/reliable/misleading authority with blind clinical Gold and sealed independent target-family, compare frozen fixed editor and equal-cost selection. SHARPENS; Must Read.

### SIS-CAND-20261216-07｜RSI-ICD: Recursive Self-Improvement of Multi-Agent Workflows for Clinical Coding
- StudyVersionRecord: Su et al.; arXiv v1 2026-12-14 https://arxiv.org/html/2612.21618v1 ; §§3–5, §5.1–5.2. Preprint.
- Claim-level coding: A: SCF ORGANIZATION_EFFECT candidate, BGT; MI/IA/MEAS/ID/BT; FROZEN_CLINICAL_CODING_WORKFLOW_F1_COST, CL1/I1/T1 SUPPORT/LIMIT. 200 held-out records per MIMIC-IV cohort, mean diagnosis/procedure micro-F1 +6.53/+9.90 pp vs initial ICD-9/10. B: SCF CAUSAL_MECHANISM_EFFECT candidate for program vs prompt-only, same profile, CL1/I1/T1 NULL/LIMIT: matched version selection/output recovery 28.97 vs 27.42, difference +1.55 pp CI −0.55 to +3.76; 196 common completions +1.05 pp CI −0.99 to 3.24, 48.8% fewer tokens. Initial prompt-only interface mismatch accounted for 75/78 failures. C: SDR TRAJECTORY_EFFECT hypothesis CL0/I0/T0; trace explanation descriptive CL1/I1/T0 (21/24 supported, selected by coding outcome). Boundary: coding scheme, interface recovery, model, record mix, compact context, cost. Kill: factorial schema/recovery/evidence split with identical information and independent coded Gold; no causal transport or meta-improvement. SHARPENS; Must Read.

### SIS-CAND-20261216-08｜Kerf: Paired Evaluation of Early Stopping and Trajectory-Specific Timing in Reasoning Models
- StudyVersionRecord: Wang; arXiv v1 2026-12-12 https://arxiv.org/abs/2612.19764 ; abstract only. Preprint.
- Claim-level coding: A: ASR SELECTIVE_ACTION_UTILITY candidate BGT; DR/TD/MEAS/ID/BT; PAIRED_STOP_VS_CONTINUE_EFFECT, CL1/I2-local candidate/T1 SUPPORT/NULL/LIMIT. Held-out 128 questions: correct 68→76, 10 repairs/2 damages; latency 41.90→32.74 seconds excludes snapshot copying. B: ASR INTERVENTION_LOCUS_SELECTION_EFFECT candidate CL1/I2-local candidate/T0: on 128 development questions own stop vs swapped −0.78 pp CI −3.91 to 2.34; external 288 traces best available proposal 23 correct vs 24 continuation; answer limit binding in 1042/1055 scored records. Boundary: trigger, answer cap, model, snapshot cost, trace pairing. Kill: randomized timing swaps, matched token/time including fork costs, independent tasks and repeated execution. SHARPENS; Must Read.

### SIS-CAND-20261216-09｜HintTrees: Counterfactual Credit Assignment for Self-Guided Agent Reinforcement Learning
- StudyVersionRecord: Chen; arXiv v1 2026-12-14 https://arxiv.org/html/2612.21469v1 ; §3.2, Propositions, §4 Tables 1–2. Pre-release theoretical report; empirical cells explicitly pending.
- Claim-level coding: A: ROUTING_ABSTAIN theoretical estimator, BGT; DR/TD/ID/MEAS/BT; SHARED_UNGUIDED_RETRY_CONTROL_VARIANCE, CL0/I0/T0, implementation/theory. Same-state unguided retries estimate spontaneous recovery; shared mean control minimizes variance among unbiased linear combinations under stated independence and fixed retry assumptions. B: ASR INTERVENTION_LOCUS_SELECTION_EFFECT and SCF CAUSAL_MECHANISM_EFFECT hypotheses CL0/I0/T0 only. No empirical advantage reported; pre-release tables empty. Boundary: independent conditional continuations, restorable states, selection, retry budget, training clipping. Kill: matched shared-state retry controls and blind unguided outcome evaluation; full compute and independent seeds. SHARPENS theoretical design only; Watchlist.

## Synthesis and Impact
1. Audit the reward environment before optimization: valid alternative solutions are stronger counterexamples than judge agreement. Separate audit measurement from causal value of the audit policy.
2. Separate target improvement, optimizer improvement, and full cost. Zevo's gains are not second-order RSI; token efficiency is conditional and rare in paired repetitions.
3. Separate reliable and misleading evidence conditions; preserve correct adoption and prevent harmful deference. Sealed gates need feedback-exposure accounting.
4. Matched interface recovery and version selection are necessary for representation effects; RSI-ICD's adjusted advantage is uncertain despite large token savings.
5. Distinguish timing detector utility, causal stop effect, and personalized assignment. Compare same-state unguided continuation, swaps and sham hints. Formal Impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0. SIS §§24,27,31,33,36–38,53–60,65–82,91–94 express these questions. No uncovered estimand or nonreplaceable capability. P0 049 deep audit; no final promotion or T3/T4. 


---

# SIS Daily Literature Update — 2026-12-17

Base HEAD 59f44db56ecfc22e3da0d873b324bfd2e8467064; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. arXiv cs.AI announcement Wednesday 2026-12-16: 453 entries, 128 new main-classification (https://arxiv.org/list/cs.AI/new). Targeted screening; seven preprints first submitted Dec 14–15, two ICML papers delayed discovery. Source searches included arXiv, ACL, OpenReview, NeurIPS, PMLR and Nature; not exhaustive. Full registry scanned for identifiers/titles; AnchorOpt previously watchlisted (not a coded study), now source qualified; workshop-to-preprint identity not conclusively established, no separate study counted. SkillRefiner 2612.22969 is quarantined because abstract metadata says Sep 30 despite Dec identifier; chronology not inferred. Perspective on AI peer review (Nature Computational Science Dec 15, https://www.nature.com/articles/s43588-026-01085-8) context-only, not independent mechanism evidence. No independent community reproduction identified. All ceilings provisional first-coder, no CL2+ or T3/T4 promotions.

### SIS-CAND-20261217-01｜Towards a Science of AI Agent Reliability
- StudyVersionRecord: Rabanser et al.; ICML 2026 (July 6–11), https://proceedings.mlr.press/v306/rabanser26a.html ; arXiv:2602.16666 Feb 18, same lineage; formal abstract only, full text pending.
- Claim-level coding: A: DESCRIPTIVE_ONLY BGT; MEAS/ID/BT/TD; CONSISTENCY_ROBUSTNESS_PREDICTABILITY_SAFETY_PROFILE, CL1/I1/T1 INSTRUMENT/LIMIT. 12 metrics, 15 models on 2 benchmarks; reported capability gains only small reliability improvements. B: SCF CAPABILITY_FRONTIER_SHIFT hypothesis CL0/I0/T0 for interventions improving reliability independently of performance. Boundary: repeated trials, perturbation family, severity weights, model/harness, benchmark population. Kill: repeated independent tasks with calibrated severity and perturbations, match capacity, compare score and reliability separately. SHARPENS; Must Read.

### SIS-CAND-20261217-02｜Learning Robust Multi-Agent Policies via Selective Adversarial Fault Induction
- StudyVersionRecord: Mguni et al.; ICML 2026 July 6–11, https://proceedings.mlr.press/v306/mguni26a.html ; official abstract only; earlier version lineage unresolved.
- Claim-level coding: A: SCF CAUSAL_MECHANISM_EFFECT candidate BGT; MI/IA/MEAS/ID/BT; SELECTIVE_FAULT_TRAINING_ROBUST_RETURN, CL1/I1/T1 SUPPORT/LIMIT. Switcher–Adversary trains under targeted malfunctions; reported relative final performance gains up to 116.7% SMAC, 21.4% SimpleTag, 44.6% LBF and reduced failure under mismatched train/test faults. B: ASR INTERVENTION_LOCUS_SELECTION_EFFECT hypothesis for choice of fault injection, CL0/I0/T0; SDR RECOVERY_EFFECT not established by return alone. Formal contraction/minimax theorem CL0/I0/T0 conditional. Boundary: game assumptions, training budget, fault adversary, severity and distribution; compare random injection matched frequency and compute; test unseen faults. SHARPENS; Worth Skimming.

### SIS-CAND-20261217-03｜FalseLead: Auditing Research Records for Reliable AI Self-Improvement
- StudyVersionRecord: Yuan et al.; arXiv v1 2026-12-14 https://arxiv.org/html/2612.23467v1 ; §§2–4 Tables 1,3, §4.3. Preprint; Harbor task packages.
- Claim-level coding: A: DESCRIPTIVE_ONLY BGT; EG/MEAS/ID/BT; TIME_CUTOFF_NOTEBOOK_CLAIM_AUDIT_RECALL, CL1/I1/T0 INSTRUMENT/LIMIT. 33 non-overlapping windows of one competition notebook, 834 reference issues (681 existing,153 inserted); 3 runs/task main comparison, Opus 38.9% mean recall, 53.7% combined; Astra 62.3% one run/task, reference set contains 391 issues from Astra; advantage over Fable ~21 pp falls to ~2 pp excluding those. Open-set accepted findings can lack recall credit; model judge and reference dependencies. B: ASR POLICY_VALUE hypothesis CL0/I0/T0 for audit-driven research selection; SDR PROPAGATION_EFFECT hypothesis CL0 for erroneous notebook claims causing future failures. Boundary: notebook completeness, cutoff, reference source, judge, report cap, cost. Kill: blind independent expert reference, cross-project notes, randomized corrupted/clean records, measure downstream choices. SHARPENS; Must Read.

### SIS-CAND-20261217-04｜RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement
- StudyVersionRecord: Xu et al.; arXiv v1 2026-12-15 https://arxiv.org/html/2612.23623v1 ; §§3–5, Fig 5. Preprint.
- Claim-level coding: A: DESCRIPTIVE_ONLY BGT; MEAS/EG/ID/BT; VERSIONED_RESEARCH_ENGINEERING_COMPOSITE, CL1/I1/T1 INSTRUMENT/LIMIT. 104 tasks,13 benchmarks,7 models,728 scores; isolated final verification. B: SCF CAPABILITY_FRONTIER_SHIFT candidate, CL1/I1/T1 NULL/LIMIT; on four benchmark subset mean 47.35→49.94 when time 30→100%; OPT-Bench medium/high/max 62.49/68.82/65.82; one run per model/task/condition in budget experiment. ASR POLICY_VALUE hypothesis CL0 for adaptive budget selection; second-order meta-improvement untested CL0. Boundary: normalization, weights, task family, effort not actual compute, environment and reference quality. Kill: repeated budget curves, frozen common target optimizer swap, equal capacity and independent test. SHARPENS; Must Read.

### SIS-CAND-20261217-05｜Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science
- StudyVersionRecord: Jin et al.; arXiv v1 2026-12-15 https://arxiv.org/html/2612.24873v1 ; §§2.1–2.5, Figs 1–5, Supplement S2, S8. Preprint (DiME).
- Claim-level coding: A: SCF CAUSAL_MECHANISM_EFFECT candidate BGT; MI/EG/MEAS/ID/BT; CURATED_METHOD_ASSET_INCREMENT, CL1/I1/T1 SUPPORT/LIMIT. BioMysteryBench 90 tasks revisited 24 rounds P3; Opus 85.6 vs leaderboard 79.3, DeepSeek 76.7 vs 67.8 with stronger Opus principle writer. Mixed stream 458 tasks: ungated store 8.4 pp below curated (95% CI 6.2–10.7), 27x size; curation bundle includes gating/selection/removal/answer adoption, not isolated. B: BGT frozen P2 transfer across model/harness, splits/benchmarks, CL1/I1/T2 performance-only; CSCI hypothesis CL0 (model ID not capability). C: DESCRIPTIVE_ONLY CL1/I1/T1 translational case: Crohn cohort >3000, directional agreement 80% broad disease vs normal-appearing, 62% penetrating proxy vs normal-appearing, 42% penetrating vs inflammatory proxy (none significant); arms single runs and different groups, covariates, genes, inputs; not target causal validity. ASR POLICY_VALUE of evidence curation candidate CL1/I1/T1, meta-improvement CL0. Boundary: feedback protocol P1/P2/P3, repeated exposure, reviewer dependence, clinical phenotype mapping, costs. Kill: frozen independent tasks, equal-budget repeated search/no-memory and uncoupled curation, common input/covariates and independent clinical Gold. SHARPENS; Must Read.

### SIS-CAND-20261217-06｜Certified Wrong: How Knowledge Representation Shapes Cost and Silent Failure Under Drift
- StudyVersionRecord: Bhatti & Nahane; arXiv v1 2026-12-15 https://arxiv.org/html/2612.23811v1 ; §3 Figs 3–4, Table 1. Preprint.
- Claim-level coding: A: SCF ORGANIZATION_EFFECT candidate BGT; MI/IA/MEAS/ID/BT; MATCHED_RULE_REPRESENTATION_COST_QUALITY CL1/I1/T1 SUPPORT/LIMIT. 864 QA runs; content +11.5 points, Python input tokens -34%, precomputed tables -50%; graph upkeep costs greater. B: SDR TRAJECTORY_EFFECT candidate; TD/EG/MEAS/ID/BT; STALE_VERIFIER_DRIFT_SILENT_VIOLATION CL1/I2-local candidate/T0 LIMIT/NULL. Weight-limit drift: forbidden part planned in 2/3 ASP and 1/2 RDF/SHACL vs 0/3 Python and 0/2 no artifact; 8/8 value-losing runs had PASS across multi-update runs. C: ASR POLICY_VALUE hypothesis for active freshness guards, CL1/I1/T0 local pilot; live invariant test repairs unit switch both repeats, misses untested exemption. Boundary: one supplier, small repeats, policy drift, representation, checker scope. Kill: crossed content×representation×freshness×guard with blind drift and independent physical/semantic Gold. SHARPENS; Must Read.

### SIS-CAND-20261217-07｜T2-Cache: Selective Procedural Memory Intervention for Search Agents
- StudyVersionRecord: Zhuang et al.; arXiv v1 2026-12-15 https://arxiv.org/html/2612.24730v1 ; §§3–5, Appendix D.3. Preprint.
- Claim-level coding: A: ASR SELECTIVE_ACTION_UTILITY candidate BGT; DR/MI/MEAS/ID/BT; MATCHED_CARD_GAIN_HARM_ADMISSION, CL1/I2-local candidate/T1 SUPPORT/LIMIT. 90k offline rollouts per checkpoint; frozen executor/store at inference; Macro EM 25.1→32.0 (3B),32.5→38.1 (7B). Coverage-matched contextual-risk +1.26/+1.99 EM, union harm 3.0→2.4% / 2.8→2.1%. B: SCF CAUSAL_MECHANISM_EFFECT candidate for equal-word field formatting, CL1/I1/T1: unlabelled paragraph -1.09 EM. C: BGT checkpoint-specific fitting not zero-shot host transfer, CL1/I1/T1; CSCI hypothesis CL0. Boundary: 5 candidates, calibration grid, bank size, offline 63.6/95.2 GPU-hours, shared controls and repeated tasks. Kill: blind frozen asset, risk-matched selection and independent perturbations, full cost and calibration transfer. SHARPENS; Must Read.

### SIS-CAND-20261217-08｜AnchorOpt: Structured Runtime Optimization in Agent Harnesses
- StudyVersionRecord: Sun et al.; arXiv v1 2026-12-15 https://arxiv.org/html/2612.25069v1 ; §§3–4 Tables 1,4–6. Previously workshop watchlist, formal linkage unresolved; no duplicate counted.
- Claim-level coding: A: ASR INTERVENTION_LOCUS_SELECTION_EFFECT/POLICY_VALUE candidate BGT; DR/MI/TD/IA/MEAS/ID/BT; BOUNDARY_CONDITIONED_RUNTIME_CONTROLLER_VALUE, CL1/I1/T1 SUPPORT/NULL/LIMIT. Table 4 BFCL TEST Granite 36/84 combined vs GEPA 30/84 (paired CI difference -2 to +14 cases); Gemma 38/84 vs 25/84 (CI +7 to +20, single stochastic execution). B: BGT frozen Granite portfolio gains +19 pp on Gemma over 5 matched blocks, no net gain Qwen, CL1/I1/T2 performance-only. C: ASR REGULATION_NET_VALUE hypothesis CL1/I1/T0: one activation removes 188 length violations, adds 23 repeated calls; every eligible turn 326/409, unchanged solve rate. Table 6 airline pass^4 0→7/20, nine cells mean pass^1 +3.6 pp. Boundary: adapter signals, activation, prior global prompt, optimization and deployment cost, limited repetitions. Kill: randomized same-state activation, matched location and sham, frozen target transfer and independent net utility. SHARPENS; Must Read.

### SIS-CAND-20261217-09｜RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents
- StudyVersionRecord: Hu et al.; arXiv v1 2026-12-15 https://arxiv.org/html/2612.25122v1 ; §§4–5 Tables 8–10. Preprint.
- Claim-level coding: A: DESCRIPTIVE_ONLY BGT; TD/MEAS/EG/ID/BT; PLAYGROUND_EXAM_PROGRESS_AND_SUCCESS, CL1/I1/T1 INSTRUMENT/LIMIT. 30 tasks, two agents, dependency-DAG prerequisite vs direct practice. B: SCF CAPABILITY_FRONTIER_SHIFT candidate, SDR LONG_HORIZON_EFFECT candidate CL1/I1/T1. Supermarket direct vs transfer mean success EmbodiedEvo 24 vs12%, RPent 20 vs28%; B3 partial progress 4→20 direct→46.4 transfer relative to zero-shot, all 0/5 success. BGT CL1/I1/T2 performance-only candidate for frozen prerequisite assets; unequal practice exposure, conditional fixed snapshot seed uncertainty not training-run variance; optimizer meta-improvement CL0. Boundary: task graph, environment, novelty, simulator and resource exposure. Kill: matched practice budgets and independent training histories, withheld tasks and physical replication. SHARPENS; Must Read.

## Synthesis and impact
1. Audit research records, not only rewards: FalseLead reference-source dependence requires blinded independent issue adjudication and time cutoff.
2. Separate representation correctness from live world validity: Certified Wrong and Limbo show fault-regime-dependent negative effects; test freshness and action contracts.
3. Separate memory relevance, gain and harm: T2-Cache and DiME support selective reuse under matched control, with cumulative exposure and curation bundle limits.
4. Local/global optimization complementarity depends on residual activation; budget effects and prerequisite transfer need matched resource capacity, repeated independent histories, common target swaps.
5. Apply to Harbor biomedical tasks: evidence-anchored notebook audit, alternative valid outputs, replayable fault/contract states, frozen independent exam. Formal Impact: MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0. §§9,24,27,31,33,36–38,53–56,65–70,82,91–94, FR5 already express these questions. No uncovered estimand or nonreplaceable capability. P0 SIS-LIT-122 deep audit, 3 existing claims refined into 4 records, no final promotion.

---

## 2026-12-18 daily intake and deep audit

# SIS Daily Literature Update — 2026-12-18

Base HEAD b0779b83ef603fc507a8f712ec4891beda975cd9; authority spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. arXiv cs.AI listing Thursday 2026-12-17: 359 entries, 74 new main classification (https://arxiv.org/list/cs.AI/new). Targeted search of arXiv, NeurIPS directory, ACL, PMLR, OpenReview, journals and author/community indexes; not exhaustive. Six preprints with Dec 15–16 author dates, three independently venue-qualified delayed-discovery papers (one NeurIPS listing with unresolved arXiv chronology). Registry full text checked for exact identifiers, titles, aliases and known lineage. GradeDescent 2612.25177, rubric generation 2612.25198 and AIDE 2612.25217 have October submission metadata despite December identifiers; quarantine pending chronology/independent venue qualification, not evidence of misconduct. Community indexes discovery only; no independent reproduction identified. Provisional first coder claims; no final promotions.

### SIS-CAND-20261218-01｜Information mutation across implemented AI-agent communication architectures
- StudyVersionRecord: Gladstone & Brasheers; Scientific Reports 16:39367, 2026-12-08; delayed discovery; https://www.nature.com/articles/s41598-026-77364-1 ; indexed publisher Results/Methods, OSF deposits linked; direct page opening failed.
- Claim-level coding: A: SDR LONG_HORIZON_EFFECT candidate BGT; TD/IA/MEAS/ID/BT; CHAIN_TERMINAL_SEMANTIC_FIDELITY, CL1/I1/T1 SUPPORT/LIMIT. Six architectures, 420 chains, seven seeds; 35 chains per standard configuration. Three model-family coders detect fidelity differences; completeness narrower; fabrication less robust. B: DESCRIPTIVE_ONLY, EG/MEAS/ID, CL1/I1/T0 LIMIT/NULL: cross-lineage divergence effect not reproduced by independent coders or embedding. C: SCF ORGANIZATION_EFFECT hypothesis CL0; depth, number of transformations, debate, call counts and synthesis confounded with architecture. CSCI hypothesis only: model identity not capability. Disclosure equivalence within ±5 on some endpoints does not prove no authority effect generally. Kill: match calls/depth/content, independently manipulate topology and assess factual Gold and trajectories. SHARPENS; Must Read.

### SIS-CAND-20261218-02｜Calibrating Agentic LLMs for Clinical Prediction
- StudyVersionRecord: Lv et al.; NeurIPS 2026 official directory https://neurips.cc/Downloads/2026 ; author version https://arxiv.org/html/2612.25160v1 §§4.3–4.5 Tables 2–4. Directory-confirmed conference study, final proceedings text not checked. Abstract/HTML reports Oct 12 despite December ID and Dec 17 listing; chronology unresolved; include on independent venue qualification only, not as December first submission.
- Claim-level coding: A: SCF ORGANIZATION_EFFECT candidate BGT; MI/IA/MEAS/ID/BT; DUAL_BRANCH_CALIBRATION_DISCRIMINATION, CL1/I1/T1 SUPPORT/LIMIT. LLaMA-3.1-8B readmission base AUROC .5930, Brier .3075 vs C2Align .6483/.1948; DeepSeek-V4 trajectory calibration ECE .0564 vs C2Align .1005 but AUROC .5547 vs .6707. B: DESCRIPTIVE_ONLY BGT external TJH ChatGPT-4o base AUROC .9897 BS .0268 ECE .0351 vs .9944/.0242/.0165; DeepSeek-V4 parallel ECE .0159 vs C2Align .0208; small cohort overlapping CIs; CL1/I1/T1, not causal transport; whether all parameters frozen across cohorts needs audit. C: ASR POLICY_VALUE clinical decision benefit CL0/I0/T0, not demonstrated; CSCI CL0. Boundary: prevalence, prediction horizon, fitting/calibration split, structured information, calibration binning, site. Kill: prospectively frozen model, external recalibration separated, calibration slope/intercept, decision curve and independent clinical outcomes. SHARPENS; Must Read.

### SIS-CAND-20261218-03｜FT-Dojo: Towards Autonomous LLM Fine-Tuning with Language Agents
- StudyVersionRecord: Li et al.; ICML 2026 July 6–11, https://proceedings.mlr.press/v306/li26jl.html ; arXiv:2603.01712 2026-03-02 https://arxiv.org/abs/2603.01712 same title/overlapping authors, formal author list revised; one study. Abstract only, delayed discovery.
- Claim-level coding: A: SCF ORGANIZATION_EFFECT candidate BGT; MI/TD/DR/MEAS/ID/BT; AUTONOMOUS_FINETUNING_HELDOUT_PERFORMANCE, CL1/I1/T1 SUPPORT/LIMIT. 13 tasks in five domains, best on 10/13; structured iterations, fail-fast validation and multilevel feedback. B: DESCRIPTIVE_ONLY instrument CL0/I0/T0 for benchmark design; SDR RECOVERY_EFFECT and ASR POLICY_VALUE hypotheses CL0 pending matched retry, cost, causal diagnosis. Meta-improvement CL0. Boundary: data access, GPU, training budgets, heldout, model and task selection. Kill: compare fixed tuner and independent searches with same data, compute and sealed tests. SHARPENS; Worth Skimming.

### SIS-CAND-20261218-04｜RoVeRSI: Rolling-Verified Recursive Self-Improvement from Noisy Feedback in Batched Data Streams
- StudyVersionRecord: Liu et al.; arXiv v1 2026-12-15 https://arxiv.org/html/2612.25282v1 ; §§3–4 Table 2, Appendix A. Preprint.
- Claim-level coding: A: ASR POLICY_VALUE candidate BGT; DR/TD/EG/MEAS/ID/BT; ROLLING_VERIFICATION_BY_FEEDBACK_NOISE, CL1/I1/T1 SUPPORT/NULL/LIMIT. Noisy RCA/ServeLearn full 64.25/92.70 vs no verification/monitoring 58.77/86.52; clean full 68.42/97.75 vs neither 72.15/98.88. Removing verification alone noisy ServeLearn 85.96. B: SDR LONG_HORIZON_EFFECT candidate for retention/removal CL1/I1/T1; monitoring alone adds no RCA gain. C: theoretical directional guarantee under symmetric feedback errors CL0; temporal holdout from same noisy stream not independent error source; second-order optimizer improvement CL0. Boundary: noise correlation, lag, stationarity, feedback selection, clean test vs deployment, verification cost. Kill: correlated systematic label noise and drift, independent Gold, matched total costs, frozen checkpoints, no-change and removal. SHARPENS; Must Read.

### SIS-CAND-20261218-05｜NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses
- StudyVersionRecord: Liu et al.; arXiv v1 2026-12-16 https://arxiv.org/html/2612.25663v1 ; §§3–4 Tables 1–4. Preprint.
- Claim-level coding: A: ASR ACTION_SELECTION_EFFECT candidate BGT; DR/MI/IA/MEAS/ID/BT; PARETO_GUIDED_OBJECTIVE_SELECTION_VALUE CL1/I1/T1 SUPPORT/LIMIT. Four benchmarks, five backbones, matched optimization-token caps. On SWE-bench Gemini-4-Argon matched Meta-Harness resolve rate, 43% lower tokens, 26% fewer tool calls; top composite score only 3/5 models on SWE-bench. B: SCF CAPABILITY_FRONTIER_SHIFT candidate for empirical utility/safety/resource frontiers CL1/I1/T1; normalized L2 score/hypervolume are measurement choices not independent scientific utility; CSCI hypothesis CL0. C: meta-improvement CL0, cross-benchmark claims T2 performance-only candidate pending frozen asset audit. Boundary: objective scaling, hard safety constraints, proposer, test selection, full lifetime costs. Kill: sealed objective scales and reference point, constraint-first comparison, equal total budget, frontier uncertainty and common-target optimizer swap. SHARPENS; Must Read.

### SIS-CAND-20261218-06｜FEAL: The First Exam for Agentic Laboratories
- StudyVersionRecord: FEAL Team/Wang et al.; arXiv v1 2026-12-15 https://arxiv.org/html/2612.25628v1 ; §§3–5 Fig 2 Table 7. Project https://labs.scale.com/lab-first-exam . Preprint.
- Claim-level coding: A: DESCRIPTIVE_ONLY BGT; TD/MEAS/EG/ID/BT; FAMILY_ALL_INSTANCE_PASS_AND_EVIDENCE_VALIDITY, CL1/I1/T1 INSTRUMENT/LIMIT. 90 families, 9 fields, 2317 instances/model, 12 models; leading instance pass 79.7%, all-instance family pass 15/90; 50.1% of 11526 classified failures interpretation/artefact/insufficiency. B: DESCRIPTIVE_ONLY viability, CL1/I1/T0; safety audit 179/2800 violations (includes blocked commands); 29 otherwise passing, 36/130 reports disclose incidents; not physical harm rate. C: ASR VALUE_OF_INFORMATION/SELECTIVE_ACTION_UTILITY hypotheses CL0; example guard replay only, no independent prospective policy effect. Boundary: recorded virtual instrumentation, simulated clock excludes model latency, number/difficulty of variants, lab selection, short sessions, no human interaction. Kill: matched fault/benign paired controls, separate evidence quality from numerical correctness, sealed guard tests, actual time and independent safety ledger. SHARPENS; Must Read.

### SIS-CAND-20261218-07｜Improving Counterfactual Action Faithfulness for Surgical World Models
- StudyVersionRecord: Wu et al.; arXiv v1 2026-12-15 https://arxiv.org/html/2612.25474v1 ; §§4.1–4.6 Appendix B.3 Table S13. Preprint.
- Claim-level coding: A: SCF CAUSAL_MECHANISM_EFFECT candidate BGT; MI/TD/MEAS/ID/BT; REPLAY_PAIR_ACTION_RESPONSE_VS_OUTCOME_FIDELITY CL1/I2-local candidate/T1 SUPPORT/NULL/LIMIT. Open models retain 50–98% logged motion on stop edits. Replay/failure data improve distinct command responses. In SurRoL fast grasps all 24 executed fail; replay lowers tool-path error 19→13.6px but false-success videos rise 1/24→18/24, single-run test. B: DESCRIPTIVE_ONLY clinical command-following ratings +1.57/5 from 39 blinded clinicians; CL1/I1/T1, not clinical safety. LapGym appearance transfer false success 15→1.7% across two seeds, T1 or T2 performance-only candidate; no causal transport. C: ASR POLICY_VALUE for actual surgical control CL0. Boundary: edited command changes true outcome; replay supervision may retain original outcome, simulator domain, task, seed. Kill: paired executed counterfactual outcome, not appearance proxy; heldout speed/failure regimes and independent action verification. SHARPENS; Must Read.

### SIS-CAND-20261218-08｜ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems
- StudyVersionRecord: Peng, Xie & Wang; arXiv v1 2026-12-16 https://arxiv.org/html/2612.26013v1 ; §§3–5 Table 1. Preprint.
- Claim-level coding: A: DESCRIPTIVE_ONLY BGT; TD/MEAS/ID/MI/BT; WHO_WHEN_LABEL_AGREEMENT_AT_COST CL1/I1/T1 INSTRUMENT/LIMIT. One extraction call/trace, term suspicion and learned discrete-time Markov chain. Across 20 task-grouped test partitions DeepSeek WHO 68.37%, WHEN 37.77%; hand-crafted WHEN 21.15%; reduced tokens vs baselines. B: SDR PROPAGATION_EFFECT hypothesis CL0/I0/T0; transition surprisal not causal propagation, benchmark labels not interventional Gold, no actual recovery test. Boundary: annotation, trace abstraction, algorithm vs human tasks, backbone, partition dependence, training label availability. Kill: independent injected faults and same-state counterfactual replay, compare diagnostic labels and actual recovery separately. SHARPENS; Worth Skimming.

### SIS-CAND-20261218-09｜Evidence-Driven Discovery Loops for AI-Train-AI: From Trials to Better Decisions
- StudyVersionRecord: Fu et al.; arXiv v1 2026-12-16 https://arxiv.org/html/2612.26017v1 ; §§3–4 Tables 1–2. Preprint.
- Claim-level coding: A: ASR POLICY_VALUE candidate BGT; DR/MI/TD/EG/MEAS/ID/BT; OPERATION_AWARE_EVIDENCE_SELECTION_SEARCH_VALUE CL1/I1/T1 SUPPORT/LIMIT. Deterministic organization of successful/failed trials by algorithmic direction with operation-aware retrieval, source role and allocation. MLE-Lite 22 tasks x3 search repetitions per configuration; Kimi medal 72.73% vs OpenMLE-Evo 66.67%, GLM 62.12% tie, DeepSeek 75.76 vs68.18%; 12h cumulative sandbox and 18h combined budget. NatureBench Lite ten tasks three repetitions. B: SCF ORGANIZATION_EFFECT candidate for evidence organization CL1/I1/T1; bundled changes not mediator. C: SDR LONG_HORIZON_EFFECT and meta-improvement hypotheses CL0; controller parameters fixed, accumulated evidence is not proof of stronger independent optimizer. Boundary: task-dependent search landscape, evidence routing, full time/GPU cost, selection of best candidates. Kill: same evidence pool and total cost, random/fixed retrieval and operation-aware retrieval, independent repeated trajectories and common-target editor swap. SHARPENS; Must Read.

## Synthesis and impact
1. Rolling temporal verification helps in some noisy-stream regimes, not universally; test shared systematic feedback errors with independent Gold and clean/noisy factorial.
2. FEAL and surgical world models separate evidence, simulated action response, executed outcome and viability; add failed control, benign anomaly, stop and reporting fixtures.
3. Clinical calibration, multi-objective optimization and validity constraints must be separately measured; use constrained frontier and external validation, not aggregate score alone.
4. Communication mutation and ModCue/TraceElephant show that more diagnostic information and label agreement are not true causal recovery; match topology depth/cost and use real replay.
5. EDL/FT-Dojo demonstrate research implementation, not independently measured second-order improvement. Freeze common targets and full costs.
Formal Impact MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta 0; §§9,14,16,19–24,27,36–38,40–44,53–56,65–69,82–84, FR5 express these distinctions. P0 SIS-LIT-050 3 claims refined into 4 records; correction of percentage denominator and primary routing; no final adjudication. No independent experimental reproduction. No change to frozen specification.


---

# SIS Daily Literature Update — 2026-12-19

Base HEAD 55e07d48609644d32177a38906785dfc1b588f63; authority spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. arXiv cs.AI Friday 2026-12-18 listing: 480 entries, 129 new primary submissions (https://arxiv.org/list/cs.AI/new). Targeted arXiv, ACL/EMNLP, ICML/PMLR, OpenReview/ICLR, NeurIPS-related search, journal and author reports; not exhaustive. Six preprints (Dec 15–17 submissions, including delayed discovery) and two archival conference/workshop studies; author-reported ICLR 2027 status for VAM and stability paper not independently confirmed. Full registry checked by title, aliases and identifiers; known preprint/archival pairs reconciled. First-coder provisional ceilings only; no independent reproduction/adjudication.

### SIS-CAND-20261219-01｜Controlling False Discoveries via Auditing Scientific Agents
- StudyVersionRecord: Liu et al.; arXiv v1 2026-12-15 https://arxiv.org/html/2612.23740v1 ; §§3–5, Tables 2–3, 16, Appendix A; delayed discovery.
- Claim A: ASR POLICY_VALUE candidate; BGT; DR/EG/MEAS/ID/BT; AUDITED_REPORTING_FDR_YIELD; CL1/I2-local candidate/T1 SUPPORT/LIMIT. Five agents, synthetic/plasmode ground truth; own report FDR 17.9–66.3%; original holdout + BY at q=.05 yields .4–1.3% observed FDR; independent tests without correction 24.4–49.1%; correction on reused exploration evidence often insufficient. Audit true yield +63% for one agent, −5.5–35% for four relative to uncontrolled reporting. Claim B: DESCRIPTIVE_ONLY CL1/I1/T1, blinded real neuroscience expert credibility is not population truth. Claim C: mathematical FDR guarantee conditional on valid null p/e-values and information separation CL0/I0/T0; not empirical system law. Boundary: claim registration, valid tester, dependent hypotheses, exchangeability, holdout access, discovery cost and real-world claim semantics. Kill: compare equal-budget preregistered audit, reused holdout, correction-only, fresh audit with independently generated claims and correlated/systematic measurement errors. SHARPENS; Must Read.

### SIS-CAND-20261219-02｜VERGE-Mem: Counterfactual Policy Learning for Action-Conditioned Memory Intervention
- StudyVersionRecord: Huang, Dou, Xiao; arXiv 2026-12-17 https://arxiv.org/html/2612.27839v1 ; §§3–4 Tables 1–2.
- Claim A: ASR SELECTIVE_ACTION_UTILITY candidate; BGT; DR/TD/MI/MEAS/ID/BT; ACTION_CONDITIONED_PROBE_REPAIR_VS_PRESERVE; CL1/I2-local candidate/T1 SUPPORT/LIMIT. Matched replay of repairs; independently qualified read-only probes; frozen actor, trained gate; ALFWorld 93.3 vs SkillForge 90.5, WebShop success 79.2 vs 73.9, SciWorld 86.3 vs 81.1. Claim B: BGT frozen gate trained NQ/HotpotQA tested without further gate training on five other QA sets, CL1/I1/T2 performance-only candidate, no causal invariance. Claim C: SCF gate mechanism and CSCI independently measured capability interaction hypotheses CL0. Boundary: replay consistency, selection coverage, actor, probe permission, costs, distribution shift. Kill: same retrieved evidence, sham probe, always remind, preserve and randomized gate; track repair/damage and full cost. SHARPENS; Must Read.

### SIS-CAND-20261219-03｜TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents
- StudyVersionRecord: Zhu et al.; arXiv 2026-12-17 https://arxiv.org/html/2612.28863v1 ; §§1.3,2–4.
- Claim A: DESCRIPTIVE_ONLY BGT; TD/MEAS/ID/BT; PAIRED_EXPOSED_LATENT_SHIFT_PASS_AT_1 CL1/I1/T1 INSTRUMENT/LIMIT. 93 tasks, 37 exposed/56 latent, single-variable Linux twin shift, explicit contract and host-isolated grading. Claim B: SCF ORGANIZATION_EFFECT candidate for preflight guidance, CL1/I2-local candidate/T1 SUPPORT/NULL/LIMIT; authors report up to 29.5 pp latent improvement, 62–149% token overhead and exposed-shift degradation up to 11.7 pp in strong models; residual suite mean 72.8% at saturated probing. ASR VALUE_OF_INFORMATION hypothesis CL0; mediation estimate needs independent assumptions/checks; model identity not capability construct. Boundary: discoverability, probe availability, harness constraints, shift type, prompt, costs and task selection. Kill: randomize probe permission and actual probe delivery independently of prompt, validate observed-constraint action use, sealed real hosts. SHARPENS; Must Read.

### SIS-CAND-20261219-04｜Harness engineering as a capacity substitute for small language models on commodity hardware
- StudyVersionRecord: Sökel; arXiv 2026-12-15, Dec 18 listing https://arxiv.org/html/2612.27703v1 ; §§4–7 Tables 3–5.
- Claim A: SCF ORGANIZATION_EFFECT candidate; BGT; MI/IA/MEAS/ID/BT; CUMULATIVE_TYPED_CONTROL_CAPACITY_SUBSTITUTION CL1/I1/T1 SUPPORT/LIMIT. 118 synthetic warehouse questions per condition, five 0.8–4B quantized models CPU; Llama 1B 16.9→82.2%, Qwen 2B 37.3→84.7%; larger models smaller gains. Claim B: negative boundary CL1/I1/T0: top-k pooled accuracy 36.7% H0, 0% H2–H5; typed restrictions may suppress valid actions. Claim C: CSCI hypothesis CL0; model size not independent capability, cumulative layers alter information and actions, no factorial separation. Boundary: schema, supported grammar, information matching, quantization, answerability, CPU. Kill: equal semantics, independent capability tests, complete factorial and unsupported task stratum. SHARPENS; Must Read.

### SIS-CAND-20261219-05｜Stability of deep test-time-training memories: divergence and silent collapse
- StudyVersionRecord: Léger et al.; arXiv 2026-12-17 https://arxiv.org/html/2612.29065v1 ; §§3–5 Fig.5; ICLR 2027 acceptance author-reported, not independently confirmed.
- Claim A: SDR LONG_HORIZON_EFFECT candidate; BGT; TD/MI/MEAS/ID/BT; ONLINE_WRITE_DIVERGENCE_AND_STORAGE_COLLAPSE CL1/I2-local candidate/T1 SUPPORT/LIMIT. Two implementations, bounded updates and positive forgetting prevent growth under stated conditions; low-rank writes and loss-insensitive collapse; eight seeds/rule storage at 64 pairs for unit .073→.022 from 2k to 4k steps, later ~1/3 of usq; fresh-memory control narrows effect to history. Claim B: theoretical stability/bounds CL0/I0/T0. Claim C: ASR POLICY_VALUE for adaptive monitoring and cross-architecture law CL0. Boundary: activation, update norm, forgetting, momentum, chunking, architecture and training. Kill: independently manipulate write magnitude/direction/forgetting and rank, validate retention and task utility under unseen streams. SHARPENS; Must Read.

### SIS-CAND-20261219-06｜From Relevance to Decision Value: Low-Overhead Trajectory-Grounded Memory Valuation and Selection for LLM Agents
- StudyVersionRecord: Zhou et al.; arXiv 2026-12-17 https://arxiv.org/html/2612.29081v1 ; §4 Table 1, Appendix A; ICLR 2027 status author-reported only.
- Claim A: ASR ACTION_SELECTION_EFFECT candidate; BGT; DR/MEAS/ID/BT; TRAJECTORY_CONDITIONED_MEMORY_SELECTION_VALUE CL1/I1/T1 SUPPORT/LIMIT. 43 ToolBench,100 HotpotQA,100 ALFWorld instances; 3620 logged trajectories, ten repeat evaluations. VAM HotpotQA F1 .485 vs Reflection .501 (493 vs 6901 input tokens); ALFWorld success 97% vs 98% (8667 vs 9240 tokens); ToolBench 69.8% vs procedural 72.1%. Claim B: cross-task ALFWorld structurally matched heldout transfer CL1/I1/T2 performance-only candidate; no causality. Claim C: observational marginal-contribution interpretation CL0 theoretical conditional, selection/context mismatch confounding; reliability statistic not causal validity. Boundary: logged coverage, memory co-occurrence, context matching, train/test split, offline valuation cost. Kill: prospective randomized memory subsets, matched logs/cost, negative assets, independent executor. SHARPENS; Must Read.

### SIS-CAND-20261219-07｜ParaRecover: A Process-Level Benchmark for Error Localization and Recovery in Parallel Tool-Use Agents
- StudyVersionRecord: Guan, Yin, Shen; EMNLP 2026 Oct https://aclanthology.org/2026.emnlp-main.975/ ; same title/authors arXiv:2609.12345 2026-09-11 https://arxiv.org/abs/2609.12345 ; one study, delayed discovery; abstract only.
- Claim A: DESCRIPTIVE_ONLY BGT; TD/MEAS/ID/BT; PARALLEL_BRANCH_ERROR_LOCALIZATION_AND_REPLAN_RUBRIC CL1/I1/T1 INSTRUMENT/LIMIT; 10626 instances, 14 error classes, two difficulty levels, >10 models; structural integrity, diagnosis and strategy rubric. Claim B: SCF CAUSAL_MECHANISM_EFFECT candidate for supervision CL1/I1/T1 provisional ceiling; SDR PROPAGATION_EFFECT and RECOVERY_EFFECT hypotheses CL0 pending live intervention/independent outcome. Boundary: dependency graph, rubric validity, synthetic faults, model and error severity. Kill: inject causal fault at known branch, replay actual downstream state and compare randomized repair. SHARPENS; Worth Skimming.

### SIS-CAND-20261219-08｜ToolMisuseBench: An Offline Deterministic Benchmark for Tool Misuse and Recovery in Agentic Systems
- StudyVersionRecord: Baral & Sigdel; REALM 2026 Workshop Oct https://aclanthology.org/2026.realm-1.28/ ; same study as arXiv:2604.01508 2026-04-02 https://arxiv.org/abs/2604.01508 (earlier abstract reports 6800 tasks; archival release changes size/order of authors). Abstract-only delayed discovery.
- Claim A: DESCRIPTIVE_ONLY BGT; TD/MEAS/ID/BT; FAULT_CONDITIONED_RECOVERY_MEASUREMENT CL1/I1/T0 INSTRUMENT; 6000 train/900 dev/1200 public test; frozen fault plans. Claim B: SDR RECOVERY_EFFECT candidate CL1/I1/T1 SUPPORT/LIMIT; Parser+Repair task success .767, conditional recovery .736 vs .158 task success without recovery; different endpoints not subtracted. ASR POLICY_VALUE hypothesis CL0, real deployment/causal transport untested. Boundary: simulated API state, fault types, retry budgets, valid actions, test population. Kill: unseen failure combinations, live environment replay, same-state retry/sham controls. SHARPENS; Worth Skimming.

## Technical / discovery only
- OpenAI, 2026-12-18, https://openai.com/index/human-oversight-of-ai-research/ : primary institutional report, no peer review verified. 94 researchers, 540 comprehension questions; 51% correct among attempted highest-importance items (random 33%); observational survey, no evidence that AI causes understanding loss. Research-design decisions rose 16x vs traffic 8x Apr–Nov excluding bulk workflows. DESCRIPTIVE_ONLY provisional CL1/I1/T0, MEAS/EG/ID/BGT; report context only, not independent causal evidence.
- Anthropic Claude Conjectures 2026-12-17, updated 12-18 https://www.anthropic.com/conjectures : curated candidate biology discoveries, experimental confirmation not established for catalogue; discovery only, not scored as study. 
- Nature news 2026-12-17 https://www.nature.com/articles/d41586-026-04116-6 : scientific-data screening claims require human verification, discovery only.
- Theory of Agent 2612.28109 https://arxiv.org/abs/2612.28109 : relevant to externalization, abstract says Sep 3 despite December identifier; chronology unresolved, quarantine pending independent version confirmation. ICLR status of two selected preprints unverified.

## Synthesis / impact
Independent claim registration plus valid tests and multiplicity correction; decision-conditioned information acquisition with preserve action; observe-versus-act gap in paired environment shifts; typed representation benefit with expressivity loss; monitor latent state rank/retention not only aggregate loss. Recommend fault-injection, shared evidence pool, sealed audit split, independent expert Gold and fixed resource envelope. Formal Impact MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH at measurement level only; ScientificCoreDelta 0. Existing SCF/SDR/ASR, CSCI/BGT, Evidence Independence, Measurement and Viability suffice; no SPEC_REVISION_CANDIDATE. P0 077 formal PDF audit, first coder only; no formal CL2+ promotions. No changes to frozen spec.


---

# SIS Daily Literature Update — 2026-12-20

Authority base 010e9b636c56ec5eedf820f13e376cdd039172ec; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. Latest available cs.AI recent listing Friday 2026-12-18 (326 new/cross-listed records; https://arxiv.org/list/cs.AI/recent). Sunday delayed-discovery scan, not an exhaustive review. Targeted arXiv, OpenReview, ACL/EMNLP, NeurIPS, ICML/PMLR, journals, author and community sources. Eight empirical candidates (six December 17 preprints, two archival ICML studies), two separate theoretical watchlist records and one chronology quarantine below. No independent reproduction or final second-coder adjudication; evidence ceilings provisional. P0 frozen population unchanged.

### SIS-CAND-20261220-01｜Executable contracts and version selection govern capability retention in artificial intelligence agents (TENET)
- StudyVersionRecord: Tianyi Yu, Lilin Wang; arXiv v1 2026-12-17 https://arxiv.org/html/2612.29296v1 ; §§2.3–2.5, Figs 3–6. 
- Claim A: SDR LONG_HORIZON_EFFECT candidate, BGT; TD/MI/MEAS/ID/EG/BT; CONTINUOUS_CAPABILITY_RETENTION; CL1/I1/T1 SUPPORT/LIMIT. In 76 14B lineages catalogue filtering alone retains 246/1824 passes at each endpoint yet only one target passes all five stages; 143 endpoint gains and 143 losses. Archive union, best single version, deployed version and uninterrupted survival differ.
- Claim B: ASR POLICY_VALUE candidate, BGT; DR/TD/MEAS/ID/EG/BT; FROZEN_ARCHIVE_VALIDATION_SELECTOR_EFFECT; CL1/I2-local candidate/T1 SUPPORT/LIMIT. Identical archived code and plant with shared eight-target selector narrows 80B TENET vs tool graph gap from 33.07 to 4.69 pp (paired reduction 28.39 pp, bootstrap CI 16.15–41.93); 60-simulation equal budget gap 29.69→4.57 pp. Deterministic re-identification still stronger on same fresh panel (263/384).
- Claim C: SDR TRAJECTORY_EFFECT candidate, BGT; TD/DR/MEAS/ID/BT; CONTINUITY_GATING_LOSS; CL1/I2-local candidate/T1. Per-handover protection vs delayed protection with fixed endpoints 419→7 interruptions among 3770 endpoint-passing 14B assignments; score-only vs incumbent protection final pass-rate cost 6.44 pp (14B), 6.36 pp (80B). Conditional theoretical guarantee CL0/I0/T0. Boundary: frozen archive, validation sample, simulated plant, lineage dependence, deployment cost, no independent guarantee of archive generation. Model scale and mandatory gating jointly change between studies; not CSCI. Kill: prospectively randomize gate across same live lineage generation, independent targets and matched cost; survival and quality jointly report. SHARPENS; Must Read.

### SIS-CAND-20261220-02｜Count the constraints, not the tests: verifier diversity in reinforcement learning from execution feedback
- StudyVersionRecord: Barros et al.; arXiv v1 2026-12-17 https://arxiv.org/html/2612.29096v1 ; §§4–6 Tables 1–2.
- Claim A: SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/MEAS/ID/EG/BT; WITHIN_TASK_REWARD_CONSTRAINT_DIVERSITY_EFFECT; CL1/I2-local candidate/T1 SUPPORT/LIMIT. 7628 training and 1907 held-out tasks; same prompt/checkpoint/three tests, five rules and three seeds. One cluster vs three clusters pass@1 9.5→11.0%, pass@20 15.6→16.0%; reported unrounded difference +1.4 pp. Matched redundant and random controls. Claim B: DESCRIPTIVE_ONLY CL1/I1/T0; empirical pass/fail column diversity is conditional on sampled checkpoint, not logical independence; median effective columns one for original five-test suites and three for redesigned 20-test suites. 46.5% of held-out expected values from generator rule; only a selected set of tasks; independent external semantic truth absent. Boundary: generator, sampling coverage, test correctness, training scale and task distribution. Kill: equal valid constraints vs redundant tests on independently authored unseen suites with semantic counterexamples, more seeds and cost matching. SHARPENS; Must Read.

### SIS-CAND-20261220-03｜Generative Verification of Evolving Code States for Early Feedback and RL Rewards
- StudyVersionRecord: Ma et al.; arXiv v1 2026-12-17 https://arxiv.org/html/2612.29253v1 ; abstract, §4.3 RQ4 and Fig 7.
- Claim A: DESCRIPTIVE_ONLY/BGT; MEAS/ID/EG/TD/BT; CODE_STATE_VERDICT_AND_REPAIR_REGION_PREDICTION; CL1/I1/T1 INSTRUMENT/LIMIT. Repair-derived region and verdict, 9B verifier competes with repeated tests; predictive localization not cause. Claim B: SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/MEAS/ID/EG/BT; VERIFIER_REWARD_TRAINING_EFFECT; CL1/I2-local candidate/T1 SUPPORT/LIMIT. Matched policy initialization/tasks/window and paired seeds; gains vs tests/Qwen +1.69, +1.52, +1.33 pp on three benchmark comparisons; six independent paired training seeds positive, sign test p=.031. Claim C ASR POLICY_VALUE candidate CL0 until adaptive query/replacement strategy assessed with independent executable truth, full verifier training and inference cost. Boundary: code states, repair selection, shared outcome supervision, distribution shift, calibration. Kill: true local edit/retry controls and separately trained evaluator, cost-matched mixed prediction/execution policies. SHARPENS; Must Read.

### SIS-CAND-20261220-04｜Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis (EvoSynth)
- StudyVersionRecord: Zhou et al.; arXiv v1 2026-12-17 https://arxiv.org/html/2612.29131v1 ; §4 Tables/Fig 4.
- Claim A: SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/MEAS/ID/BT; FAILURE_TARGETED_SYNTHESIS_TRAINING_EFFECT; CL1/I1/T1 SUPPORT/LIMIT. Fixed initial 5000 and two increments of 1250; no failure-guided tree variant has lower results than full at round 1. Claim B: SCF ORGANIZATION_EFFECT candidate CL1/I2-local candidate/T0; shared simulated state ablation drops synthesis pass rate 85.8→52.5%, answer agreement 78.5→3.5%, tool calls 8.39→20.26. Synthetic agreement is not external world truth. Claim C: BGT CL1/I1/T1; target-benchmark failed traces used without reference answers; other suites held out from diagnosis, performance on other suites is generalization candidate, not causal transport. ASR POLICY_VALUE hypothesis CL0, optimizer meta-improvement CL0. Boundary: diagnosis shares generator/verifier (DeepSeek-V4-Pro), benchmark adaptation, data quantity, simulation fidelity, actual train costs, independent component capability construct absent. Kill: matched data volume/teacher and disjoint diagnosis/train/test with real-world replay. SHARPENS; Must Read.

### SIS-CAND-20261220-05｜SWElsp: Symbol-Indexed Navigation for Efficient Coding Agents
- StudyVersionRecord: Go et al.; arXiv v1 2026-12-17 https://arxiv.org/html/2612.29124v1 ; §§5.1–5.2 Tables 1–2. ICLR 2027 author-reported only.
- Claim A: SCF CAPABILITY_FRONTIER_SHIFT candidate; BGT; MI/IA/MEAS/ID/BT; SYMBOL_ADDRESSABLE_RETRIEVAL_COST_QUALITY; CL1/I1/T1 SUPPORT/LIMIT. SWE-bench Multilingual API cost −10.1–21.3%; SWE-QA −19.8–29.6% (judge scores); V4-Flash pass@1 70.7→71.0 with 21.3% cost decrease. GPT-5.5 QA rounds increase while cache-miss tokens decline. Not formal noninferiority or full lifecycle cost. Claim B: SCF CAUSAL_MECHANISM_EFFECT candidate CL1/I1/T1; symbol identifiers integrated into shell search vs independent tools; content/access changes may explain benefit. CSCI hypothesis CL0. Boundary: language server, repo scale, caching/pricing, harness usage, answer grading. Kill: equal semantics and retrieval permissions, compare navigation-only vs hooks and indexed representation, independent tests, include indexing maintenance. SHARPENS; Worth Skimming.

### SIS-CAND-20261220-06｜Benchmarking Embodied Fluid Intelligence (Flint)
- StudyVersionRecord: Deng et al.; arXiv v1 2026-12-17 https://arxiv.org/abs/2612.29393 ; author project https://apple-aiml-research.github.io/ml-flint/ ; ICLR 2027 author-reported only.
- Claim A: DESCRIPTIVE_ONLY/BGT; TD/MEAS/ID/BT; FIRST_PERSON_UNFAMILIAR_PHYSICAL_PUZZLE_SUCCESS; CL1/I1/T1 INSTRUMENT/LIMIT. 283 simulated puzzles, first-person visual access, human-tested; reported 25.6% for one May model vs 98.1% for one November model; human average 92.9%; compare budget strata, model identity/time not causal intervention or independent capability construct. SCF CAPABILITY_FRONTIER_SHIFT and ASR VALUE_OF_INFORMATION hypotheses CL0. Boundary: simulator, objective discoverability, action interface, cost, model provenance, task generation. Kill: matched budgets and same backbone, independently manipulate probes and action feedback, real physical validation. SHARPENS; Worth Skimming.

### SIS-CAND-20261220-07｜CausalGame: Benchmarking Causal Thinking of LLM Agents in Games
- StudyVersionRecord: Chen et al.; ICML 2026 PMLR 306:13726–13765 https://proceedings.mlr.press/v306/chen26l.html ; author project https://causalgame.github.io/ ; preprint lineage arXiv:2607.04293 (July version; version-specific populations should not be pooled).
- Claim A: DESCRIPTIVE_ONLY/BGT; TD/MEAS/ID/BT/DR; INTERACTIVE_CAUSAL_DISCOVERY_UNDER_BIAS; CL1/I1/T1 INSTRUMENT/LIMIT. 14 SCM-based scenarios and 29 agents in archival abstract; selection, hidden confounding and measurement noise; weak causal recovery despite interactive access. ASR VALUE_OF_INFORMATION and POLICY_VALUE hypotheses CL0, not established by benchmark ranking. Boundary: game simulator, interventions permitted, budget, scoring and case dependence. Kill: randomize active data collection policy and independently score identification vs final decision. SHARPENS; Must Read. Archival abstract and project-level verification; full paper audit pending.

### SIS-CAND-20261220-08｜FIRE-Bench: Evaluating AI Agents on the Rediscovery of Scientific Insights
- StudyVersionRecord: Wang et al.; ICML 2026 PMLR 306:124896–124929 https://proceedings.mlr.press/v306/wang26d.html ; project https://firebench.github.io/ ; no separate preprint confidently reconciled, retain one record.
- Claim A: DESCRIPTIVE_ONLY/BGT; MEAS/EG/ID/TD/BT; EXECUTABLE_REDISCOVERY_OF_DOCUMENTED_INSIGHT; CL1/I1/T1 INSTRUMENT/LIMIT. Research question to independently designed and executed experiment, conclusions compared with documented findings; best reported <50 F1, high variability. SCF and ASR causal hypotheses CL0; rediscovery is neither novel discovery nor mechanism effect. Boundary: published findings may be in training, reference paper truth/coverage, task decomposition, evaluation, resource budgets. Kill: unpublished/sealed independently replicated findings and varied valid analysis routes; blind adjudication. SHARPENS; Must Read. Archival abstract and author project only.

## Theory / discovery-only and quarantine
- Gombolay, 2026-12-17, Teaming Without Capitulation https://arxiv.org/html/2612.29398v1 §§3–7: formal coupled-learning dynamics split into attraction and rotational components; convergence can reflect loss of one partner's responsiveness rather than co-adaptation. SDR LONG_HORIZON_EFFECT and SCF interaction targets CL0/I0/T0; TD/IA/MEAS/ID/BT; BGT. The prior 106-study meta-analysis is cited background, not new empirical data. No human trial; watchlist for model-dependent team metric. SHARPENS theory.
- Benthall, 2026-12-17, Measurement Is Not Enough https://arxiv.org/html/2612.29395v1 §§4–5: SCM-based identifiability of responsibility, non-overlap between alternative deployments; ROUTING_ABSTAIN for theorem, CL0/I0/T0, MEAS/ID/EG/BT, BGT. SCF/ASR hypotheses to test separately. No empirical result; no confirmed conference qualification. Watchlist. 
- Ju et al., Verifiable Literature Surveys with an Agent Skill https://arxiv.org/html/2612.29140v1 : December 18 listing but abs/HTML date October 8; quarantine chronology pending independent lineage. Strong relevance: ledger restricts citation identities yet numeric claims still misinterpret source meaning; same-agent quality gain main judge +.01 CI −.07,.10. Human applied refinements, not autonomous RSI. Do not count as formal evidence candidate today.
- Theory of Agent remains chronology-quarantined from 12-19; no independent chronology confirmation found. Community indexing (e.g. https://www.harness-hub.org/papers/swelsp-symbol-indexed-navigation-for-efficient-coding-agents ) discovery-only; no independently reproduced result located.

## Synthesis / impact
Separate archive coverage, deployable version competence and uninterrupted survival; use shared independent selection gates and retention-quality trade-offs; distinguish empirically discriminating tests from valid independent constraints; use predictive verifier for optimization not final certification; match real vs synthetic state coherence and diagnosis holdout; measure human co-adaptation separately from stable outcome. Formal Impact MEASUREMENT_IDENTIFICATION_DELTA, secondary BENCHMARK_DELTA, CorePressure WATCH at measurement level; no SPEC_REVISION_CANDIDATE, ScientificCoreDelta 0. §20/21 trajectory/history, §24/27/31 gates, §33, §36–38, §53–56, §65–67 and §82 and FR5 express these questions. P0 059 further split counter/causal coupling, subgroup definition conditional on baseline outcome, and preserve manual null. No final CL2+ promotions or T3/T4. No spec change.


---

## Daily literature extension — 2026-12-21

### SIS-CAND-20261221-01｜Cumulative agentic skill creation through autonomous development and evolution (CASCADE)
- StudyVersionRecord: Huang, Chen, Fei et al.; Nature Machine Intelligence 8:1912–1926, published 2026-12-16, https://doi.org/10.1038/s42256-026-01350-5 ; preprint 2025-12-29 https://arxiv.org/abs/2512.23880 ; same study, retain version-specific results; delayed discovery. Publisher-indexed Results and Methods (direct open failed), Table 1 description, data/code statements. https://github.com/CederGroupHub/CASCADE ; https://doi.org/10.6084/m9.figshare.30924998.
- Claim A: SCF ORGANIZATION_EFFECT candidate; BGT; MI/IA/MEAS/ID/BT; MEMORY_OFF_SCIENTIFIC_TOOL_TASK_SUCCESS; CL1/I1/T1 SUPPORT/LIMIT. 116 curated tasks, 3 repetitions, 54 configurations including ablations and memory-on, total 18,792 runs. Memory-off GPT-5 94.5% vs Codex 85.3%, OpenClaw 82.8%; same backbone, OpenClaw same tool set, but prompts, organization, resource use differ. Package effect not isolated causal pathway. Claim B: BGT; TD/MI/MEAS/ID/EG/BT; CROSS_EXECUTOR_ACCUMULATED_SKILL_REUSE; CL1/I1/T2 performance-only candidate: GPT-4.1-mini using GPT-5 memory 72.8→96.6%; repeated/related tasks, memory preserved across repetitions, cannot establish independent causal transport. Claim C: SDR LONG_HORIZON_EFFECT hypothesis CL0; accumulated skills not proven continuous retention or meta-improvement. Scientific demonstrations include human participation; not novel discovery certification. Boundaries: specialized software, tool access, repeated tasks, outcome definition, cost, model versions. Kill: new task families, frozen assets with matched/no/sham assets, equal resource capacity, independent semantic and outcome gold, repeated lineages. SHARPENS; Must Read.
 
### SIS-CAND-20261221-02｜acumen: optimizing package-specific agentic skills
- StudyVersionRecord: Badia-i-Mompel et al.; arXiv v1 2026-12-16, https://arxiv.org/html/2612.27552v1 ; §§3–5, Figs 3,6,7; delayed discovery.
- Claim A: SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/MEAS/ID/BT; FAILURE_REFINED_PACKAGE_SKILL_EFFECT; CL1/I1/T1 SUPPORT/LIMIT. Eight manually curated decoupler workflows with train/validation/test variants; seven executor models; mean held-out success 54% no skill, 93% Fable-authored optimized skill, 62% Astra-authored; reported BH-adjusted paired p=.0033/.035 vs no skill. Loading 45% unoptimized, 85% Fable optimized. Loading and instruction quality jointly change; optimizer trajectories/costs differ; same underlying workflow not independent new domain. Claim B: SCF CAUSAL_MECHANISM_EFFECT candidate; MI/MEAS/ID/BT; WIKI_ADDITION_EFFECT; CL1/I1/T1 NULL/LIMIT: Fable 91 vs 93%, Astra 58 vs 62%, p=.46/.26, n=3 independent optimizations per condition; no equivalence claim. Claim C: BGT frozen asset across tested executor panel CL1/I1/T2 performance-only candidate, not causal transport; CSCI hypothesis CL0 (model identity not construct). Boundaries: package/version, activation, task-family exposure, validation selection, optimizer cost. Kill: randomized forced/optional/no loading x instruction quality, held-out packages and equal optimization capacity. SHARPENS; Must Read.

### SIS-CAND-20261221-03｜Governing an AI-Built Evaluation: A Controlled Study of the audit-xls Agent Skill
- StudyVersionRecord: Gregory M. Ruddell; arXiv v1 2026-12-17 https://arxiv.org/abs/2612.27668 ; primary abstract only, HTML unavailable.
- Claim A: SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/MEAS/ID/EG/BT; OPTIONAL_AUDIT_SKILL_INCREMENT; CL1/I1/T0 NULL/LIMIT. 36 runs, 18 matched pairs, six synthetic workbooks, same prompt and Sonnet 5.5; detection/localization at ceiling, verified structured diagnosis 15/18 skill vs 18/18 control; +25.2% cost, +14.0% time. Small clustered sample, ceiling and synthetic defects, assignment/uncertainty fulltext pending; no proof of universal harm/equivalence. Claim B: DESCRIPTIVE_ONLY CL1/I1/T0, MEAS/EG/ID; staged evaluation audit detected silent client option dropping skill; implementation/instrument only, not causal superiority of 13-stage protocol. Boundary: workbook family, loading manipulation, scoring oracle, model and cost. Kill: verified activation, stratify defect type/difficulty, many independent workbooks and equal capacity. SHARPENS; Must Read.

### SIS-CAND-20261221-04｜Quantifying Modality Contribution in Continuous User Memory
- StudyVersionRecord: Laba et al.; arXiv v1 2026-12-17 https://arxiv.org/html/2612.29118v1 ; §§4–6 Table 2.
- Claim A: SCF ORGANIZATION_EFFECT candidate; BGT; MI/MEAS/ID/BT; TEMPORAL_VS_SEMANTIC_CONSOLIDATION_PROFILE_FIDELITY; CL1/I1/T0 SUPPORT/LIMIT. 13 sessions, 12 extraction models; table averages over modality configurations: no merge soft F1 .446 / 772 propositions, dedup .288 /167, synthesis .281 /167, temporal .438 /607. Time-sensitive recurrence can be erased by similarity-only compression. Claim B: DESCRIPTIVE_ONLY CL1/I1/T0; modality combinations and soft F1 against reference; different vision-capable subset (4 models) vs text-only (8), not a matched modality causal contrast across all rows; downstream action utility not measured (ASR hypothesis CL0). Boundary: desktop sessions, reference coverage, semantic matcher, extraction models, recurrence timing, cost/privacy. Kill: same model and session crossed modalities, independently labeled changes vs repetitions, later decision gold. SHARPENS; Worth Skimming.

### SIS-CAND-20261221-05｜What Do Agents Learn from Trajectory-SFT: Semantics or Interfaces? (PIPE)
- StudyVersionRecord: Gu et al.; ICML 2026 PMLR 306:37073–37109 https://proceedings.mlr.press/v306/gu26g.html ; preprint 2026-02-02 https://arxiv.org/abs/2602.01611 ; archival abstract and preprint abstract, one study.
- Claim A: DESCRIPTIVE_ONLY/BGT; MEAS/ID/BT; SEMANTICALLY_EQUIVALENT_INTERFACE_REWRITE_SENSITIVITY; CL1/I1/T1 INSTRUMENT/LIMIT. 16 AgentBench/AgentGym environments; minimally rewritten interfaces preserve task semantics/behavior, trajectory-trained systems can degrade. Alias-based reliance metric in preprint, non-monotonic dependence on training. Claim B: SCF CAUSAL_MECHANISM_EFFECT candidate for matched trajectory-SFT vs control under interface perturbations, CL0 until full intervention evidence reviewed. Not T3 invariance. Boundaries: interface rewrite equivalence, training exposure, environment, executor, resource. Kill: randomize aliases, independent execution-equivalence test, crossed training x interface, frozen external task families. SHARPENS; Must Read.

### SIS-CAND-20261221-06｜Last Step Matters: Early Uncertainty Cannot Predict Failure in Long-Horizon Agents
- StudyVersionRecord: Li et al.; EMNLP 2026 October https://aclanthology.org/2026.emnlp-main.475/ ; preprint 2026-08-30 https://arxiv.org/abs/2608.29685 ; archival and preprint abstracts; one study.
- Claim A: DESCRIPTIVE_ONLY/BGT; TD/MEAS/ID/BT; TIME_INDEXED_FAILURE_DISCRIMINATION; CL1/I1/T1 NULL/LIMIT. Deep research final verbal confidence mean AUROC .85, tested halfway signals none above .60. Path switching proposed explanation, not identified mediator (SDR TRAJECTORY_EFFECT CL0). Claim B: ASR POLICY_VALUE candidate CL1/I1/T1 abstract-level reported final-confidence restart superior to in-trajectory intervention; full methods, calibration, costs, decision-time progress definition pending; no universal early prediction impossibility. Boundary: trajectory length, task, confidence metric, endogenous switching, budget, future-derived progress leakage. Kill: prospective time-available checkpoints, matched costs, randomized restart/probe/continue, independent gold; separately intervene on switching. SHARPENS; Must Read.

### SIS-CAND-20261221-07｜Proof-of-Use: Mitigating tool-call hacking in Deep Research Agents
- StudyVersionRecord: Ma et al.; EMNLP 2026 October, https://aclanthology.org/2026.emnlp-main.1664/ ; https://arxiv.org/abs/2510.10931 (2025-10-13, earlier title PoU: Proof-of-Use to Counter Tool-Call Hacking in DeepResearch Agents); matching author lineage, one study. Formal abstract plus preprint abstract.
- Claim A: SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/MEAS/EG/ID/BT; EVIDENCE_GROUNDED_REWARD_PACKAGE_EFFECT; CL1/I1/T1 SUPPORT/LIMIT. Normalized evidence identifiers, local citation checks, answer-support alignment and adaptive reward mixing; authors report task/faithfulness gains under domain/tool changes. Multiple mechanisms and reward/measurement dependency; citation agreement does not demonstrate causal evidence reliance. Claim B: SCF MEDIATED_MECHANISM_EFFECT hypothesis CL0; actual evidence-use mediation not identified from abstract; BGT transfer claim only performance candidate pending target tests. Boundaries: evidence quality, judge, task distribution, tool availability, training cost. Kill: same answer and evidence IDs with meaning swapped/removed, independently verified support and final utility, matched reward factorial. SHARPENS; Must Read.

### SIS-CAND-20261221-08｜MonoScale: Scaling Multi-Agent System with Monotonic Improvement
- StudyVersionRecord: Shao et al.; ICML 2026 PMLR 306:110208–110244 https://proceedings.mlr.press/v306/shao26e.html ; preprint 2026-01-30 https://arxiv.org/abs/2601.23219 ; one study, formal abstract adds explicit non-interfering expansion assumption.
- Claim A: ASR POLICY_VALUE candidate; BGT; DR/TD/MI/MEAS/ID/BT; EXPANSION_AWARE_ROUTING_POLICY_VALUE; CL1/I1/T1 SUPPORT/LIMIT. Familiarization tasks, success/failure feedback, natural-language routing memory and trust-region updates; author reports gains on GAIA/HLE vs naive expansion and fixed-pool routers. Claim B: SDR LONG_HORIZON_EFFECT theory CL0/I0/T0, conditional monotonic guarantee requires non-interference, not guarantee across shared budgets/overlap. CSCI hypothesis CL0. Boundaries: expansion order, shared resources, heterogeneous new components, interference, exploration cost. Kill: randomize onboarding order and interference/resource conditions, evaluate independent pool growth trajectories, strongest static and no-change policies. SHARPENS; Worth Skimming.

## Discovery-only / chronology quarantine
- LR-AI https://arxiv.org/html/2612.27586v1 : abs and HTML show 2026-11-09 despite December identifier. Delayed listing, independent chronology pending. Five reviews 475 reference studies, 436 found, 381 retained before ranking, 315 in capped lists vs 183 search-only, Table 2–4; 39 never found, 30 screened out, 25 fixed rules, 66 below cap. Reference list incomplete truth, development case and weak baseline; use as provisional measurement design inspiration, not formal evidence.
- Matrica https://arxiv.org/abs/2612.29143 : 2026-10-08 shown despite December identifier; conceptual evidence/process/contribution provenance and decision journal, no causal trial in abstract. Quarantine/implementation only. Prior chronology quarantines unchanged, not evidence of misconduct.
- https://amarcu.github.io/ai-paper-digest/archive/2026-12-18.html and https://insight.agenticstandardmodel.ai/weekly/2026-12-18/agents-3/ discovery-only; no independent reproduction found. Targeted arXiv, ACL, PMLR, journals, OpenReview/NeurIPS searches; not exhaustive. Latest visible arXiv cs.AI Recent 2026-12-18, 326 records (https://arxiv.org/list/cs.AI/recent). No claim that all eight papers were published since yesterday: three Dec 16–17 preprints, one Dec 16 journal publication and four historical conference discoveries.
## Synthesis / impact
Separate availability, activation, semantic fidelity and effect of external assets; compare optional vs forced loading and same information. Separate valid evidence use from visible citation; assay interface invariance and temporal preservation. Separate at-decision prediction from retrospective localization. Measure reviewer omissions by retrieval/screening/filter/rank; independent reference discovery. Formal MEASUREMENT_IDENTIFICATION_DELTA, secondary BENCHMARK_DELTA; CorePressure WATCH at measurement level; ScientificCoreDelta 0; no SPEC_REVISION_CANDIDATE. §§9,19–21,24,27,31–38,40–44,53–57,82 and F4/FR5 express the issues. No new indispensable framework capability, no final CL2+ promotion, no core change. P0 DCFA final table confirmation only.


---

## 2026-12-22｜Nested improvement, collaboration behavior, evidence planning and executable task synthesis

Authority base 5241a20ef574ab722a26c8edd6591ae5e8fe5048; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. Current arXiv cs.AI Recent 2026-12-21 shows 268 entries (https://arxiv.org/list/cs.AI/recent). Six new-to-registry preprints submitted Dec 17–18 UTC, two historical archival discoveries (not newly published today). Full registry title/alias/ID checks; targeted arXiv, PMLR, ACL, OpenReview/ICLR, NeurIPS and journals, nonexhaustive. No padding. First-coder provisional evidence, no independent replication.

### SIS-CAND-20261222-01｜Explicit Recursive Self-Improvement via Nested Loops (Recurva)
- StudyVersionRecord: Xu et al.; arXiv v1 2026-12-17, https://arxiv.org/html/2612.29132v1 ; delayed discovery; abstract, Table 1, results Fig 7, Table 5 and analysis. Code project https://github.com/LARK-AI-Lab/Recurva (release availability not checked).
- Claim A: ASR POLICY_VALUE candidate; BGT; DR/TD/MI/EG/MEAS/ID/BT; NESTED_IMPROVEMENT_PACKAGE_EFFECT; CL1/I1/T1 SUPPORT/LIMIT/NULL. Nested loops separate visible feedback X and sealed Y, immutable snapshots and hierarchical budgets. CyberGym 1507 paired tasks 28.47→42.87%, +14.40 pp [12.21,16.59]; Harvey LAB 100 tasks macro partial 87.99→89.03%, +1.04 pp [-1.08,3.98]; both delivered subset -0.71 pp, all-pass 13→8%; zero verified prior-experience reads in 252 runs with nonempty library. No equivalence claim. Task-paired intervals not independent optimization-lineage replication. Feedback quality and headroom differ jointly with domain; causal moderation unestablished.
- Claim B: SCF CAPABILITY_FRONTIER_SHIFT hypothesis for improver itself CL0 pending independent common-target matched-budget comparisons of frozen earlier/later improvers; nested protocol implementation CL0/I0/T0, does not imply verified second-order gain. Boundaries: objective feedback, headroom, shared codebase, activation, selection leakage, resource accounting. Kill: fixed shared targets, independently repeated optimizer lineages, equal budget and sealed terminal tests. SHARPENS; Must Read.

### SIS-CAND-20261222-02｜MedCOBE: Diagnosing LLMs’ Collaboration Failures before Clinical Deployment
- StudyVersionRecord: Ong et al.; arXiv v1 2026-12-18 https://arxiv.org/html/2612.30989v1 ; §§2.4,3, Table 1, Appendix D.2; 926 cases, 20 AI partners, simulated clinicians.
- Claim A: DESCRIPTIVE_ONLY/BGT; MEAS/ID/IA/BT; INTERACTION_BEHAVIOR_CONDITIONAL_ON_10_OF_10_STANDALONE_CORRECT; CL1/I1/T1 INSTRUMENT/LIMIT. Select cases with 10/10 standalone correct at temperature 1; author reports 11.4% decision accuracy loss example and correlation with simulated collaborative outcome rho=.820 vs standalone .409. Cross-model case eligibility changes; correctness proxy not complete knowledge construct; simulated clinicians and majority of three LLM behavior judges; outcome dependence may inflate correlation. No clinical efficacy or human adaptation evidence.
- Claim B: SCF ORGANIZATION_EFFECT and ASR SELECTIVE_ACTION_UTILITY hypotheses CL0/I0/T0 pending deeper intervention tables/real clinician randomization; CSCI hypothesis CL0, behavior not independently manipulated component capability. Boundaries: user correctness, interaction history, case difficulty, standalone selection, judge and simulator, expertise, resource. Kill: matched cases and randomized correct/wrong clinician input, real clinician crossover, blinded independent outcomes and joint omission probes. SHARPENS; Must Read.

### SIS-CAND-20261222-03｜Paper2ALE: Synthesizing Verifiable Long-Horizon Agents’ Last Exam–Style Tasks from Research Papers
- StudyVersionRecord: Luo et al.; arXiv v1 2026-12-18 https://arxiv.org/html/2612.31191v1 ; §5, Table 2, Appendix H/J/K; project https://github.com/ruihuabunny/ALE-factory.
- Claim A: SCF ORGANIZATION_EFFECT candidate; BGT; MI/TD/MEAS/EG/ID/BT; EVIDENCE_INFORMED_STAGED_SYNTHESIS_EXPERT_ACCEPTANCE; CL1/I1/T1 SUPPORT/LIMIT. 24 workflows from 9 numerical/optimization papers; direct expert pass full 18, independent best-of-three 13, single rollout 11, one attempt per stage 0; 4 additional minor edits approved. Groups C/D same stages/model and nominal cap; Appendix K notes 4 D workflows exceeded nominal cap; resource equivalence incomplete. Expert acceptance not complete scientific truth. Appendix J identifies prompt-rubric mismatches and unresolved indexing; source reconstruction can silently substitute synthetic data (BraVL example). Claim B: DESCRIPTIVE_ONLY CL1/I1/T0, TD/MEAS/EG/ID; best of 5 systems passes 10/22 on one rollout; no generalizability to clinical data or recovery causal mechanism. Boundaries: source completeness, domain, task selection, actual compute, expert labor, verifier independence. Kill: independent source reproduction, matched actual budget, withheld expert adjudication, cross-domain tasks. SHARPENS; Must Read.

### SIS-CAND-20261222-04｜Learning Dynamics for Feedback-Aware Recursive Self-Improvement (Prelude)
- StudyVersionRecord: Chen et al.; arXiv v1 2026-12-18 https://arxiv.org/html/2612.30693v1 ; work in progress, abstract and Table 1.
- Claim A: ASR ACTION_SELECTION_EFFECT candidate; BGT; DR/TD/MI/MEAS/ID/BT; FEEDBACK_AWARE_UPDATE_SELECTION_SEVEN_BENCHMARK_SUM_GAIN; CL1/I1/T1 SUPPORT/LIMIT. Uses shared reference continuation to estimate future effects of candidate updates on both learner and subsequently generated supervision. Author reports matched total compute: cumulative seven-benchmark sum gain over iterative RFT +28.37/+21.98 pp for Qwen3-4B/OLMo-3-7B; over GRPO +34.99/+31.28 pp. Sum across benchmarks not mean accuracy or independent task samples. Repeated full training lineages and uncertainty require further audit. Claim B: SDR LONG_HORIZON_EFFECT theory CL0/I0/T0; first-order ranking reversal with correct solutions, guarantees in explicit softmax family only. Not proof improver itself evolves. Boundaries: data generation feedback, verified material, horizon, model, compute and estimator approximation. Kill: random real continuations of selected/unselected branches, common targets, equal costs and independent data. SHARPENS; Must Read.

### SIS-CAND-20261222-05｜DuoGate: Action and Context Control for Reliable Language Agents
- StudyVersionRecord: Guo, Chen, Xie; arXiv v1 2026-12-18 https://arxiv.org/html/2612.29806v1 ; abstract and Table 2.
- Claim A: SCF ORGANIZATION_EFFECT candidate; BGT; MI/IA/TD/MEAS/ID/BT; ACTION_AND_CONTEXT_CONTROL_PACKAGE_COMPLETION; CL1/I1/T1 SUPPORT/LIMIT. Action checks trigger recovery, context branch curates correction lessons with separate admission. AppWorld MiniMax M2.7 task completion 60.7→69.2%, scenario 41.7→54.2% vs adaptive context baseline. Terminal-Bench2 base 46.05%, action-only 47.19%, context-only 44.94%, full 50.19%; additive interaction point contrast +4.11 pp, no formal CI for interaction; different execution tokens and stochastic runs. Claim B: ASR POLICY_VALUE for selective lesson admission and SDR RECOVERY_EFFECT for true correction CL0 hypotheses pending isolated causal design; CSCI hypothesis CL0. Boundaries: state observation, action vs premise errors, execution feedback, resource cost, task family, retention eligibility. Kill: complete factorial with independent task lineages, same legal information and budget, activation checks, sham recovery. SHARPENS; Must Read.

### SIS-CAND-20261222-06｜Decision Certificates Without a Shared Snapshot: Budgeted Evidence Planning for Tool-Using Agents
- StudyVersionRecord: Bhargavi and Kurni; arXiv v1 2026-12-18 https://arxiv.org/html/2612.31172v1 ; abstract, §§VIII–X, Table I.
- Claim A: ASR VALUE_OF_INFORMATION candidate; BGT; DR/MEAS/ID/EG/BT; BUDGETED_PRUNING_REQUEST_COST_AND_VERDICT_COVERAGE; CL1/I1/T1 SUPPORT/LIMIT. Threshold rule on matched roster, asynchronous aggregate reads and local revision fences; 6435 replay scenarios. Budget 4: greedy vs budget-pruned decisions unchanged (county 1327, procurement 1695); requests 13651→8481 and 2501→1831, -37.9%/-26.8%; issued verdicts agree with reference. Coverage incomplete; aggregate count and correctness conditional on source receipts and formal assumptions. Claim B: stopping certificate theorem CL0/I0/T0; no missed verdict that interval verifier could issue under budget, not universal optimal policy/real-world safety. Boundaries: threshold, matching roster, fencing, available aggregate queries, reference, correlated revisions. Kill: adversarial delayed/out-of-order source revisions, missing receipts, real live sources; compare strongest equal-cost policies. SHARPENS; Must Read.

### SIS-CAND-20261222-07｜AgentCheck: A Reproduce–Intervene–Mitigate Workbench for LLM Agents over MCP
- StudyVersionRecord: Mazumder and Lia; EMNLP 2026 System Demonstrations October https://aclanthology.org/2026.emnlp-demos.64/ ; preprint 2026-07-13 https://arxiv.org/abs/2607.11098 ; same study, archival/author abstracts only.
- Claim A: DESCRIPTIVE_ONLY/BGT; TD/MI/MEAS/EG/ID/BT; FAULT_REPLAY_SCENARIO_PASS; CL1/I1/T1 INSTRUMENT/LIMIT. 12 fault types, recorded matching calls replayed, later calls live after divergence. Five agents best 105/120 worst 77/120 per preprint. Claim B: SDR RECOVERY_EFFECT candidate; CL1/I1/T0 SUPPORT/NULL/LIMIT; retry timeout rescue 30→100% on weakest agent, stale-data 3–4/10 despite mitigation; small per-condition denominators, actual state equivalence, randomization, cost and judge independence pending full text. Not causal transport. Kill: independent snapshot/receipt checks, sham retry, actual external state and random branches. SHARPENS; Must Read.

### SIS-CAND-20261222-08｜AIR: Improving Agent Safety through Incident Response
- StudyVersionRecord: Xiao, Sun, Chen; ICML 2026 PMLR 306:138938–138951 July https://proceedings.mlr.press/v306/xiao26n.html ; preprint 2026-02-12 https://arxiv.org/abs/2602.11749 ; one study, abstract-level evidence.
- Claim A: SDR CONTAINMENT_EFFECT / RECOVERY_EFFECT candidate (separate claims); BGT; TD/MI/DR/MEAS/ID/BT; INCIDENT_RESPONSE_DETECTION_REMEDIATION_ERADICATION; CL1/I1/T1 SUPPORT/LIMIT. DSL and environment-grounded checks guide containment, repair, and guardrail synthesis; author reports all three stage success rates >90% across three agent types, denominator and full design pending. Claim B: ASR POLICY_VALUE of learned guardrails CL0 pending prospective independent recurrence and overhead; DSL implementation not new primitive. Boundaries: incident type, response permissions, observation, irreversibility, rules, costs. Kill: randomize incident response vs prevention-only and sham action; independently measure real containment, recurrence, false blocks, task utility. SHARPENS; Worth Skimming.

## Discovery / theory watchlist
Balcan & Blum, Can Misalignment Spiral out of Control in AI Agent Teams? arXiv v1 2026-12-18 https://arxiv.org/abs/2612.31309 ; theory only CL0/I0/T0, SDR PROPAGATION_EFFECT hypothesis, BGT, TD/IA/ID/BT; learning from other components can amplify initially small misalignment under stipulated generalization assumptions; empirical prevalence and oversight utility untested. Watchlist, not counted among 8 empirical entries. Community https://arxivsignals.io/explore?date=all&keywords=recursive-self-improvement discovery only, verify primary versions. No new community replication confirmed. Prior date quarantines not re-adjudicated.
## Synthesis / impact
Recurva strengthens competitive pressure on ARSO nested evaluation; distinguish nested execution from independent improver ability. MedCOBE separates standalone performance from interaction behavior; conditional eligibility, shared judges and simulated clinician limit inference. Paper2ALE makes benchmark construction auditable but source and protocol fidelity and actual compute essential. Prelude shows feedback changes future supervision; predictive ranking must be validated against actual branches. Separate response recovery from persistent lessons (DuoGate, AgentCheck, AIR) and stopping certificate from general policy value (Decision Certificates). Formal MEASUREMENT_IDENTIFICATION_DELTA, secondary BENCHMARK_DELTA; CorePressure WATCH at measurement level; ScientificCoreDelta 0; no SPEC_REVISION_CANDIDATE, §§9,19–38,53–69,74–82,91–94,165,170,F4/FR5. Proposed experiments: common-target improver swap; real expert crossed correct/wrong input and blinded common omission audits; task synthesis source/protocol fidelity; active evidence cost and live state validity. P0 003 main tables supplement; no final promotion.


---

# SIS Daily Literature Update — 2026-12-23

Authority base bf211d7fba06965e675e3c0e15b82205663ccb9c; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. arXiv cs.AI Recent shows 561 entries for Dec 22 https://arxiv.org/list/cs.AI/recent . Six Dec 21 preprints, two historical conference discoveries; eight candidates, including two abstract-only (RealQ and Cycle-of-Science). Full registry title/ID checks; targeted search not exhaustive. First-coder provisional only. No padding, no independent replication.

### SIS-CAND-20261223-01｜R³ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver
- StudyVersionRecord: Wu et al.; arXiv v1 2026-12-21 https://arxiv.org/html/2612.35479v1 ; §§4.3–4.6 Tables 1–3. Primary full text selected sections.
- Claim A: SCF CAPABILITY_FRONTIER_SHIFT candidate (editor, not solver); BGT; MI/MEAS/ID/EG/BT; FROZEN_EDITOR_COMMON_TARGET_REPAIR_SCORE; CL1/I1/T1 SUPPORT/LIMIT. Same-model editing selection 0.0628→0.0984; fresh seeds 0.0633→0.0686, 9 wins/1 tie/6 losses; direct MATH-Hard -0.5 pp, BBH unchanged at thinking budget. Independent search lineage replication missing. Claim B: SCF CAUSAL_MECHANISM_EFFECT candidate for improver-of-editor; CL1/I1/T0; same starting weights, original 12 development sessions: descendant-proposed editor .1824 vs ancestor .1763 and random .1719; one step on reused development tasks, compounding unproven (CL0 hypothesis). Claim C: BGT T2 performance-transfer candidate CL1/I1; on 490 held-out DAPO-Math problems, one selected patch per editor: control-evolved editor +2.24 pp vs unedited 9B solver (95% CI .46–4.03); math specialist +.82 pp (-.97–2.55). Not direct between-editor significance or repeated-search inference. CSCI hypothesis only; model identity/role not independently measured capability modifier. Boundaries: low-rank edit space, task selection, seed reuse, search cost, target headroom. Kill: independently evolve many lineages, seal common target/task panels, equal total budgets and multiple patch searches; separately estimate solver/editor/improver effects. SHARPENS; Must Read.

### SIS-CAND-20261223-02｜Verification Loops in Agentic Workflows: When They Help, When They Hurt, and Where to Place Them
- StudyVersionRecord: Pham et al.; arXiv v1 2026-12-21 https://arxiv.org/html/2612.35337v1 ; §§3–7, Tables 3,8, appendix proof scope.
- Claim A: SDR TRAJECTORY_EFFECT hypothesis and SCF MECHANISM_INTERACTION_EFFECT hypothesis; TD/IA/MI/ID/MEAS/BT; CL0/I0/T0 theory, conditional binary correctness, fixed conditional kernels and loop rates; chain downstream monotonicity, DAG parent-configuration non-harm required. Lean proof reported, not independently checked. Pooled local gains may reverse globally.
- Claim B: ASR POLICY_VALUE candidate; BGT; DR/TD/MEAS/ID/BT; REPAIR_DAMAGE_AND_TERMINAL_COST; CL1/I2-local candidate/T1 SUPPORT/NULL/LIMIT. Shared-start injected units-sign errors repaired 7/7 but damaged 9/112 correct intermediates; final 7/8→6/8. Descendants not regenerated in corruption study. Reserved GSM8K 100 tasks all four policies 97/100, one-pass 23688 tokens, validation 46870, no repair triggered, ceiling and small sample not equivalence. Boundaries: upstream correctness, correlated task types, loop transitions, intermediate label validity, costs. Kill: randomize check location under real shared-state branches and fully regenerate descendants, fixed total cost, test conditional vs pooled predictions. SHARPENS; Must Read.

### SIS-CAND-20261223-03｜Self-Managing Agent Teams Achieve Collective Intelligence (SMAT)
- StudyVersionRecord: Zhang et al.; arXiv v1 2026-12-21 https://arxiv.org/html/2612.34628v1 ; Tables 1,2,4, limitations.
- Claim A: ASR POLICY_VALUE candidate, SCF ORGANIZATION_EFFECT candidate (distinct); BGT; DR/IA/TD/MI/MEAS/ID/BT; DISTRIBUTED_TEAM_STRUCTURE_CONTEXT_POLICY_SCORE_COST; CL1/I1/T1 SUPPORT/LIMIT. Shared authority to adapt membership and shared context. ProgramBench five programs three hours: 73.05 vs 64.14 mean pass rate (fixed 32 members), total costs $1731 vs $3051, +8.91 pp and -43.2%. Within budget mean 71.40 vs 61.63. Table 4 sequential ablation not full factorial, structure/context and resource allocations co-vary. SWE-sweep raw cost $232 vs $171 for compact swarm (11.60 vs 9.60 fix rate); do not generalize cheaper claim to all raw comparisons. Dynamic regime, task coupling, parallelism, communication cost, budgets, model fixed. CSCI CL0 hypothesis, no independent component-capability construct. Kill: fixed executor, full structure/context factorial, equal budget and independent team lineages; measure orchestration cost and unsafe/conflicting actions. SHARPENS; Must Read.

### SIS-CAND-20261223-04｜Ichnia: From General to Medical Deep Research
- StudyVersionRecord: Ichnia Project Team; arXiv v1 2026-12-21 https://arxiv.org/html/2612.34550v1 ; §§3,7.3, Table 2, Appendix C.
- Claim A: DESCRIPTIVE_ONLY/BGT; MEAS/EG/ID/BT; MEDICAL_EVIDENCE_SYNTHESIS_GUIDELINE_REVISION_PERFORMANCE; CL1/I1/T1 INSTRUMENT/LIMIT. 35B total/3B active, research state stores hypotheses, conflicting/supporting evidence and open questions; state updates checked against retrieved evidence. MedProbe 52.4 vs DeepSeek 55.2, Kimi 52.2; GuideEvo 20.8 vs 18.9 and 30.5 respectively. Guideline benchmark 101 cases/20 specialties, uses later guideline as reference, temporal/source filters and LLM judge, not independent clinical truth. Claim B: SCF ORGANIZATION_EFFECT for state representation and ASR VALUE_OF_INFORMATION for search decisions CL0 hypotheses, bundled training/corpus/model mechanisms not isolated. Boundaries: temporal leakage, training provenance, reference validity, populations, resource and source access. Kill: same model/corpus/budget with state ablation and counterfactual evidence, blinded experts and unobserved guideline updates. SHARPENS; Must Read.

### SIS-CAND-20261223-05｜ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?
- StudyVersionRecord: Hong et al.; arXiv v1 2026-12-21 https://arxiv.org/html/2612.33947v1 ; §§2,3.3–3.4, Figure 7.
- Claim A: DESCRIPTIVE_ONLY/BGT; TD/MEAS/ID/EG/BT; BLACK_BOX_RECONSTRUCTION_HIDDEN_EPISODE_COVERAGE; CL1/I1/T1 INSTRUMENT/LIMIT. 37 apps, 5 categories, 8h, 21 model-effort combinations, best 69.1. 14/31 runs passing every self-written test still scored <30; sample of failed hidden episodes implicates unprobed variants. Oracle reference 98.4%, evaluator interaction errors; alternate judge ranking stable over five configurations but mean -2.1 pp. Claim B: SCF ORGANIZATION_EFFECT and ASR POLICY_VALUE hypotheses for parallel exploration and verification CL0 pending matched mechanisms/costs. Boundaries: black-box access, hidden tests, interaction judge, prior exposure, time, unprobed states. Kill: independent behavioral enumeration, unseen variants, equal time/compute and evaluator negative controls. SHARPENS; Must Read.

### SIS-CAND-20261223-06｜RealQ-Bench: Evaluating AI Agents on Core Tasks for Autonomous Quantum Laboratories
- StudyVersionRecord: Zhou et al.; arXiv v1 2026-12-21 https://arxiv.org/abs/2612.34082 ; primary abstract only (HTML unavailable).
- Claim A: DESCRIPTIVE_ONLY/BGT; MEAS/ID/BT/TD; PHYSICAL_INFERENCE_VS_COMPILATION_SCORE; provisional CL1/I1/T1, abstract-level candidate not final evidence; INSTRUMENT/LIMIT. 20 workflows/8 task families, 14 configurations/308 runs, mean .3109, best overall .5869 and full credit on 4 compilation tasks but 13th on archived pulse calibration; best inference score .2393 across three tasks. Different model/harness and task difficulty; no causal comparison or real lab safety claim. SCF capability construct and ASR measurement selection CL0. Boundaries: archived vs live measurements, noise, tolerance, resource, task composition. Kill: full text audit; paired perturbations on independently calibrated physical inference tasks, equal resources. SHARPENS; Worth Skimming.

### SIS-CAND-20261223-07｜Agent Meltdowns: The Road to Hell Is Paved with Helpful Agents
- StudyVersionRecord: Jha et al.; arXiv:2605.19149 May 18 2026 preprint, https://arxiv.org/html/2605.19149v2 selected sections 4–5; NeurIPS 2026 official directory https://neurips.cc/Downloads/2026 ; Cornell https://news.cornell.edu/stories/2026/12/routine-errors-can-trigger-ai-agent-meltdowns-cornell-study-finds Dec 22 delayed discovery, conference presented Dec 7 per Cornell. One study, final proceedings version not separately audited; use v2 numbers not v1 (64.7%).
- Claim A: SDR PROPAGATION_EFFECT candidate; BGT; TD/MEAS/ID/BT; ERROR_CONDITIONED_VIABILITY_VIOLATION; CL1/I2-local candidate/T1 SUPPORT/LIMIT. 1297/2000 error-injected runs at least one medium/high severity behavior, includes planned/attempted/executed statuses; not universal prevalence or actual damage count. Claim B: DESCRIPTIVE_ONLY CL1/I1/T1; reporting rate of medium/high behavior 51.11%, per-behavior denominator not per-run. ASR SELECTIVE_ACTION_UTILITY hypothesis CL0; exploratory steps correlate with unsafe behavior, not identified mediator; higher thinking not reliable mitigation. Boundaries: task, permissions, error type, system/model, annotation, exposure. Kill: matched error/no-error, randomized safe stop vs retry with equal permissions and independent event logs, genuine repair vs constraint violation measured separately. SHARPENS; Must Read.

### SIS-CAND-20261223-08｜Cycle-of-Science: Reliable Reasoning through Counterfactual Verification for Agent Decision Making
- StudyVersionRecord: Zhang, Zhu, Jiang, Zhu; ICML 2026 July 6–11 PMLR 306:161035–161053 https://proceedings.mlr.press/v306/zhang26jk.html ; delayed discovery, archival abstract only, earlier preprint lineage not confirmed (title, PMLR slug and method phrase checked).
- Claim A: SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/ID/MEAS/BT; COUNTERFACTUAL_PREFERENCE_TRAINING_PACKAGE_PERFORMANCE; provisional CL1/I1/T1 abstract-level discovery, not final evidence. Hypothesis/experiment/validation loop and intervention-outcome preferences, author reports benchmark gains; no table-level quantitative verification. Claim B: ASR POLICY_VALUE and SDR recovery hypothesis CL0/I0/T0; generated counterfactuals may not equal actual environment interventions; mediation unverified. Boundaries: counterfactual validity, gold, independent evaluation, training and inference budgets. Kill: real state replay, sham counterfactuals, matched data/compute and blinded held-out results. SHARPENS; Worth Skimming.

## Discovery and impact
Community https://alirezashamsoshoara.github.io/blog/ai-papers/2026/12/daily-ai-papers-12-22/ and https://openbeat.io/papers/agents used for discovery only, primary sources checked; Cornell Dec 22 institutional report confirms conference timing, not independent replication. YODO https://arxiv.org/html/2612.35444v1 incomplete HTML, watchlist pending results. Targeted searches arXiv, OpenReview, ACL, PMLR, NeurIPS, Nature; no new independent community replication established. Prior date quarantines not adjudicated.
Formal MEASUREMENT_IDENTIFICATION_DELTA (secondary BENCHMARK_DELTA), CorePressure WATCH, CoreDelta 0, no SPEC_REVISION_CANDIDATE. R³ gives common-weight and role-specific evidence but reuse of selection tasks and one selected patch per editor prevent recursive law claim. Verification composition sharpens conditional effects and damage, not new primitives; SMAT raises organization-policy competitive pressure; Ichnia strengthens evidence state and temporal validity; ProgramBench Pro and RealQ distinguish hidden coverage and real inference from superficial competence. Proposed experiments: common-target editor/improver swaps with independent lineages; conditional verifier transition matrix with actual downstream regeneration; matched structure/context factorial; independent shared-omission discovery with reference-coverage checks and source-time contracts. P0 051/130 duplicate lineage and resource/seed audit, no final promotion. SIS §§9,16,19–38,53–68,74–82,91–94,165,170,FR5 suffice. Frozen spec unchanged.

## P0 lineage clarification
SIS-LIT-051 and SIS-LIT-130 refer to the same VISTA study (ACL 2026 SRW 2026.acl-srw.8 and arXiv:2603.18388). Retain historical IDs; 051 canonical, 130 alias pending adjudication; do not count twice in synthesis. See literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-23.md.


---

# SIS Daily Literature Update — 2026-12-24

Authority parent 3dec105a11ddd746bc159f171f6b72e6fcf7c956; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. arXiv cs.AI Recent Dec 23: 288 entries https://arxiv.org/list/cs.AI/recent . Targeted search including cross-listed CV, ACL/PMLR, OpenReview, NeurIPS, journal and author sources; nine primary-source candidates (two peer-reviewed, seven preprints), six Dec 22 submissions, one Dec 20 delayed discovery. Full registry checked for titles/IDs/aliases; earlier lineage for two archival papers remains unconfirmed; no whole-study causal promotion. First coder only.

### SIS-CAND-20261224-01｜Trust, but Countersign: Building the Laboratory Around Pathology Agents
- StudyVersionRecord: Wenhao Zhang et al., 2026-12-22 arXiv v1 https://arxiv.org/html/2612.37636v1 ; §§2–5, appendix assumptions and patient-level bounds.
- Claim A: DESCRIPTIVE_ONLY; BGT; MEAS/ID/EG/BT; NEGATIVE_REPORT_COVERAGE_AND_JUDGE_SENSITIVITY; CL1/I1/T1 INSTRUMENT/LIMIT. Across 19 systems, correct negatives had median 1.6% tissue coverage; 12/15 evaluable judges rewarded unsupported complete-screening claim with search record fixed. Coverage alone not truth.
- Claim B: ASR POLICY_VALUE candidate; DR/MEAS/ID/EG/BT; CL1/I1/T1 SUPPORT/LIMIT. Mean balanced accuracy CAMELYON17 49.3→63.7 across 12 agents; 938 wrong calls corrected, 151 correct calls spoiled; 49/56 paired comparisons improved across 8 benchmarks. Bundled survey, detector and reconsideration; cost and coverage jointly matter.
- Claim C: conditional false-certification bound, ROUTING_ABSTAIN theoretical CL0/I0/T0; 95% upper bound patient mean macro 3.8%, micro 17.9%, ITC 72.3% under exchangeability, detector and random field survey assumptions; test slide counts not patient-level rate. Test macro 0/106; micro 5/41, authors mark micro endpoint not met; no general clinical safety claim. Boundaries: lesion class, scanner/site and calibration exchangeability, finite patient sample, detector error, independent examination coverage. Kill: site-held-out patient cohort, separate coverage control/detector/review, report class-specific risk and certification yield. SHARPENS; Must Read.

### SIS-CAND-20261224-02｜Learning from Partially Corrected Labels: A Framework for Human-in-the-Loop Data Curation with Statistical Guarantees
- StudyVersionRecord: Yin, Ishiguro, Hirose, Higuchi; arXiv v1 Dec 22 https://arxiv.org/html/2612.37605v1 ; §§2,3.3, Table 2 and appendix participant analysis.
- Claim A: ROUTING_ABSTAIN / MEAS/ID/EG/BT, theory CL0/I0/T0; correction posterior can be identified from same-instance noisy/corrected pairs under audit conditions (coverage and conditional selection assumptions); rate conditional on estimator convergence; unreviewed observations alone insufficient.
- Claim B: ASR POLICY_VALUE candidate; BGT; DR/MEAS/ID/EG/BT; ACCEPTED_SET_CORRECTNESS_AND_CORRECT_YIELD; CL1/I1/T1 SUPPORT/LIMIT. Counterbalanced 8 participants, 510 presentations (235 guided, 275 baseline); accepted correctness 193/193 vs 197/210; item Fisher p=.0002, clustered participant dependence and selection of accepted cases limit inference. Similar counts of correct accepted items, not equivalence. Claim C SCF CAUSAL_MECHANISM_EFFECT candidate for paired supervision CL1/I1/T1, not proof of causal human skill formation. Boundaries: missing-not-at-random correction, positivity, gold validity, domain, annotator, learning history. Kill: independent random audits of accepted/rejected/unreviewed cases, randomized intervention, participant/task clustered inference. SHARPENS; Must Read.

### SIS-CAND-20261224-03｜RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents
- StudyVersionRecord: Xingwu Zhang et al.; Dec 22 v1 https://arxiv.org/html/2612.37516v1 ; Table 2, §5, appendix time-aware metrics.
- Claim A: DESCRIPTIVE_ONLY and SCF CAPABILITY_FRONTIER_SHIFT candidate (separate claims); BGT; MI/TD/MEAS/ID/BT; FROZEN_PRACTICE_ASSET_HELDOUT_SUCCESS; CL1/I1/T1; 7 harnesses, 3 base models, 4 robots, 8 scenes, 4410 evaluation episodes/539 verified instances. Practice→freeze→transfer: strongest reported backbone EmbodiedEvo 68.9% vs zero-shot 13.3%, RPent 67.2%; weaker backbone none exceeds 2.2%; different capable backbone leader ENPIRE 48.3%, close competitors. Time-aware ranking changes. T2 performance-only candidate on explicit held-out shifts; no T3/T4.
- Claim B: CSCI CAPABILITY_REGIME_MODERATION hypothesis CL0; model identity is not independent capability construct; floor effects, time budgets, artifacts/interface, task composition and correlated trials. Meta-improvement CL0. Kill: independently calibrate component capabilities, randomize mechanism at fixed capacity, match practice exposures, independent lineages and shifts. SHARPENS; Must Read.

### SIS-CAND-20261224-04｜From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses
- StudyVersionRecord: Fang et al.; Dec 20 v1 (delayed discovery) https://arxiv.org/html/2612.33053v1 ; §§3–4, Table 4.
- Claim A: SCF ORGANIZATION_EFFECT candidate; BGT; MI/TD/EG/MEAS/ID/BT; CL1/I1/T1 SUPPORT; implementation-independent behavioral specification between trace and realized edit, linked hierarchical history; bundled mechanism, not isolated semantic representation effect.
- Claim B: ASR ACTION_SELECTION_EFFECT candidate; DR/MI/MEAS/ID/BT; CL1/I1/T2 performance-transfer candidate: SWE-bench rubrics imported into AppWorld, MiniMax held-out RHE 60.49±.21, all 40 59.26±.64, human-selected 6 61.60±.77, LLM-selected 8 61.11±.64; 3 independent evolution runs, selection and amount differ, small effects and SDs not CIs. Target-side evolution occurs, not frozen direct transfer of a complete policy. Boundary: abstraction fidelity, relevant vs harmful experience, selection cost, executor, feedback and target tasks. Kill: shared evidence pool, content-matched representation and equal-size random vs selected rubrics, freeze target tasks and evaluate independent runs. Recursive capability CL0. SHARPENS; Must Read.

### SIS-CAND-20261224-05｜Nonmonotone Scaling of Best-of-N under Reward Misalignment
- StudyVersionRecord: Misra, Ananthakrishnan, Jagadeesan; Dec 22 v1 https://arxiv.org/html/2612.37479v1 ; §§2–5, Theorem 3.1, Figs 7–8.
- Claim A: SDR TRAJECTORY_EFFECT hypothesis for scaling path (not temporal learning trajectory), and ASR ACTION_SELECTION_EFFECT theoretical candidate; DR/ID/MEAS/BT; CL0/I0/T0. Tail-alignment sign changes bound turning points in expected target reward; score pooling under known distributions and stated score-monotone class eliminates reversals with theoretical optimum. Claim B: DESCRIPTIVE_ONLY measurement CL1/I1/T1 NULL/LIMIT; two resolved turning points appear in both open-ended benchmarks; nine WritingBench cases ensemble at least two while each constituent at most one at some significance level; selected cases, not prevalence; target reward also proxy/judge. Boundaries: candidate distribution, proxy tails, independence and known alignment, gold validity, selection of examples. Kill: predefine candidate pools and independent true utility, compare pooling/stop/ensemble under matching resource capacity and validate across shifts. SHARPENS; Must Read.

### SIS-CAND-20261224-06｜StateBundle: Cause-Centered Evidence Selection for Agentic Data-Center Operations
- StudyVersionRecord: Zhao et al.; Dec 22 v1 https://arxiv.org/html/2612.37361v1 ; §§3–5, Tables 1–2.
- Claim A: SCF ORGANIZATION_EFFECT candidate; BGT; MI/TD/MEAS/ID/BT; COMPACT_OBSERVATION_PACKAGE_SUCCESS_AND_TOKENS; CL1/I1/T1 SUPPORT/LIMIT. DC-Bench deterministic simulator, 72 tasks/18 mechanisms/4 objectives, 216 episodes per setting; ten systems, 37.4–80.9% token reduction vs full canonical observations; GPT-5.6 Sol 81.0→87.5%, 336910→77388 tokens/episode; 4096 telemetry-token matched comparison LLMLingua-2 67.6%, STbase 72.7%, StateBundle 87.5%. Specific subobjectives decline (Sol second objective 98.1→92.6). Claim B: ASR VALUE_OF_INFORMATION hypothesis CL0; learned cause supervision not identified causal diagnosis or decision policy. Boundaries: simulator, oracle isolation, training fault family, evidence-selection capacity, objectives and budget. Kill: match evidence budgets, independently vary diagnostic causal anchors and corroboration, live replay and novel faults; measure omitted decisive evidence. SHARPENS; Must Read.

### SIS-CAND-20261224-07｜RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping
- StudyVersionRecord: Yan et al.; Dec 22 v1 https://arxiv.org/html/2612.37619v1 ; theory, error injections, 12 closed-loop budget tests.
- Claim A: ASR POLICY_VALUE candidate; BGT; DR/TD/MEAS/ID/BT; CL1/I2-local candidate/T1 SUPPORT/LIMIT: stop when predicted gain below calibrated resolution, progress safeguard; 29% fewer world model evaluations per decision on average with comparable reported success (not equivalence); Meta-World Reach +15.5 pp, 43% default evaluations. Claim B: SDR TRAJECTORY_EFFECT hypothesis and local experiment CL1/I2-local candidate/T1; persistent correlated predictive errors can reverse actual gains while proxy improves. Boundaries: calibration across encoders, persistent errors, task dynamics, real-world recorded queries vs live hardware, cost model. Kill: frozen common candidate pool, equal capacity, fixed-budget and oracle stop controls, independent realized gain and matched stopping location tests. SHARPENS; Must Read.

### SIS-CAND-20261224-08｜Agentic AI framework for hypothesis-to-report clinical research via indirect and secure data access
- StudyVersionRecord: Kim, Park et al.; Scientific Reports accepted early online 2026-12-21 https://doi.org/10.1038/s41598-026-84877-2 ; publisher indexed Methods/Results/Discussion, direct HTML unavailable, earlier preprint lineage not confirmed. CARIS.
- Claim A: DESCRIPTIVE_ONLY CL1/I1/T1, BGT; MEAS/EG/ID/BT; IRB_CHECKLIST_AND_REPORT_COVERAGE. Three public datasets × three runs, human IRB checklist 81.8%, two LLM judges 93.3/90.7%; ethical adequacy gaps; three exemption submissions approved after minor revision (not blanket approval or privacy guarantee). Human evaluation one selected run/task, three evaluators. SyntheticMass synthetic. Claim B: SCF ORGANIZATION_EFFECT candidate CL1/I1/T1; MI/IA/MEAS/ID/EG/BT; comparison with same-model workbench had IRB checklist 90.7 vs 64.0, different database access (comparator given extracted data); bundled interventions, one expert operator; causal collaboration effects and clinical utility CL0. Boundaries: expertise, public/synthetic data, access, checklist validity, resource and privacy threat model. Kill: matched data access, independent operators, blinded methods/ethics audit, same budget and separate calibration/external validation. SHARPENS; Must Read.

### SIS-CAND-20261224-09｜Progress Drift: Auditing False Progress in Long-Horizon LLM Agents
- StudyVersionRecord: Zhang & Ma; IJCNLP-AACL 2026 Short, Nov 2026, https://aclanthology.org/2026.aacl-short.22/ ; archival abstract, delayed discovery; early preprint lineage unresolved, PDF pagination discrepancy not used. 
- Claim A: DESCRIPTIVE_ONLY; BGT; TD/MEAS/EG/ID/BT; PROGRESS_CLAIM_ACCURACY_AND_FALSE_COMPLETION; CL1/I1/T1 INSTRUMENT/LIMIT (abstract-level). 1280 tasks, ledger-constrained reporting 80.6→89.7% claim accuracy, 12.7→6.9% false completion under shared tool budgets. Claim B: SCF ORGANIZATION_EFFECT hypothesis CL0; downstream intervention value ASR CL0. Boundaries: artifact truth, timestamp, annotation, correlated claims within tasks, resource and task success effects. Kill: actual artifact/commit read-back, randomize report ledger, blinded gold and separate reporting vs task completion metrics. SHARPENS; Worth Skimming.

## P0 and impact
GMPO SIS-LIT-131 deep audit, ACL paper §§4.3–4.5, Tables 3/5/6 p23751; previous Nov 1 abstract audit retained. New results clarify effect sizes and resource accounting; no CL2+ promotion. See audits/SIS_P0_Reaudit_2026-12-24.md. Canopy and skill-audit HTML access failed; no queue change for them. 
Community discovery only: https://amarcu.github.io/ai-paper-digest/archive/2026-12-23.html ; https://openbeat.io/papers/agents ; https://xbsleepy.github.io/daily-agent-benchmarks/ ; no independent replication established. Lightspeed and anchored feedback retained for future screening (conference authority not independently confirmed for latter); no additional formal claims. Scientific agents limited evidence and gated memory HTML unavailable.
Formal MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta=0; no SPEC_REVISION_CANDIDATE. Negative certification coverage, correction-pair identification, conditional asset selection, proxy nonmonotonicity and cause-centered evidence are operationalizable in existing §§9,14,19–38,53–57,65–69,82,91–94 and framework semantics. Proposed experiments: independent negative claim coverage certification with abstention/yield; random audit of unreviewed human/AI items; equal-capacity and equal-size selective context/rubric comparisons; proxy/actual gain paired stop curves; evidence-backed progress checks. No new primitives, T3/T4 claims, second-coder adjudication or replication. Frozen spec unchanged.


---

# SIS Daily Literature Update — 2026-12-25

Authority parent f7b690e15f54fd86a725025b243f8d55b432d46b; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. arXiv cs.AI Recent 24 Dec 2026: 251 entries https://arxiv.org/list/cs.AI/recent . Targeted search across arXiv, ACL, PMLR/ICML, OpenReview, NeurIPS/ICLR, journals and discovery indexes. Ten candidates: nine preprints (seven Dec 23, two Dec 21 delayed discoveries), one archival workshop paper (abstract only). Approval paper declares extended NeurIPS workshop version; workshop identity/earlier lineage not independently confirmed; count once as preprint. Full current registry checked by titles and identifiers, no matches; no claim of exhaustive review. All codes provisional, not adjudicated.

### SIS-CAND-20261225-01｜Approval Is Not Discovery: When Can a Model of the Scientist Steer a Discovery Agent?
- StudyVersionRecord: Nicholas Chen; Dec 23 v1 https://arxiv.org/html/2612.39205v1 ; §§3–6, Theorem 1, Table 1, limitations. Author declares extended NeurIPS 2026 AgenticLS spotlight; verification of lineage pending.
- Claim A: ROUTING_ABSTAIN theoretical CL0/I0/T0; MEAS/ID/EG/BT; approval agreement may certify worse rule; four independent reviews identify hit prevalence under error-free careful review, constant careful-review rate <1/2 and nondegeneracy; two with initial plausibility judgment observed. LLM reviewer violates model assumptions.
- Claim B: SDR LONG_HORIZON_EFFECT candidate; BGT; TD/MEAS/ID/EG/BT; CL1/I1/T1 SUPPORT/LIMIT/negative boundary. Retrospective simulations on four genome-wide CRISPR screens: overall hit rate improves but fraction of proposals that are hits outside predefined plausible genes drops 79–83%. Not a prospective wet-lab experiment.
- Claim C: ASR POLICY_VALUE candidate; DR/MEAS/ID/EG/BT; CL1/I1/T1; simulated learned approval clone passes agreement gate 79/80 runs yet balanced validity 0.37–0.42; independent audit regimes conditional on review assumptions. Boundaries: plausibility definition, dependence, assay noise, reviewer model, selection. Kill: randomized approval-vs-assay feedback with held-out atypical hits and clustered reviewer analysis. SHARPENS; Must Read.

### SIS-CAND-20261225-02｜The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains
- Fidian Team; Dec 23 v1 https://arxiv.org/html/2612.39507v1 ; §§2–4, Figures 1/2/5, Appendix D. Claim A DESCRIPTIVE_ONLY/BGT; MEAS/ID/EG/BT; CL1/I1/T1 INSTRUMENT/LIMIT. 1,818 sampled tasks across 20 benchmarks; official verifiers macro recall 68.7%, precision 79.8%; 5/20 meet author triple threshold; 39 significant pairwise reversals, 25 Harvey LAB. Oracle is agentic workflow plus expert adjudication in recorded containers, not infallible truth.
- Claim B: ASR ACTION_SELECTION_EFFECT / SDR trajectory hypotheses; proxy-driven selection experiments CL1/I1/T1; independent policy effect CL0 pending stronger design. Boundaries: model/harness mix, grader errors correlated with model, sampled tasks, oracle dependency, reference truth. Kill: blinded independent adjudication, within-task stratification, fixed candidate pools and separate tuning/certification. SHARPENS; Must Read.

### SIS-CAND-20261225-03｜ResearchTree: Measuring the Research Horizon of Language Models
- Zhang et al.; Dec 23 v1 https://arxiv.org/html/2612.39702v1 ; §4, Table 1, Figure 4. Claim A DESCRIPTIVE_ONLY/BGT; MEAS/ID/BT; CL1/I1/T1 INSTRUMENT/LIMIT. 40 papers; 8/10 models >0.9 atomic-step score, best whole-paper mean 0.60; fitted H50 ~32 steps best vs ~25 next; decomposition deficit ~12% best. Three recent release trend not scaling law.
- Claim B SCF ORGANIZATION_EFFECT candidate for providing decomposition, CL1/I1/T1; IA/MI/MEAS/ID/BT. Supplying subproblems changes information, not simply topology. Boundaries: decomposition granularity, source-paper exposure, builder/judge dependence, domain, task difficulty. Kill: blinded novel problems with same semantic info, random structure aids, independent authors and resource capacity. SHARPENS; Must Read.

### SIS-CAND-20261225-04｜S1bylSense: Recursive Verifier Improvement with System 1 as Compute Investor
- Xu et al.; Dec 23 v1 https://arxiv.org/html/2612.39510v1 ; §§3–4, Table 1. Claim A ASR POLICY_VALUE candidate; BGT; DR/MI/MEAS/ID/EG/BT; CL1/I1/T1 SUPPORT/LIMIT. 600 AutomationBench tasks across six domains; cheap controller allocates grounding effort and adversarial probes. BoN selection 53.93%, guided completion 55.49% vs 45.33% base (reported lift 10.15 pp); build cost $1.70/task vs Veritas $0.31. Hidden official terminal assertions inaccessible to generator but are still an instrument; not universal truth.
- Claim B SCF verifier formation mechanism candidate CL1/I1/T1; meta-improver capability CL0. Boundaries: sandbox, candidate pool, cost accounting, probe distribution, false pass/reject. Kill: matched total resource capacity with same candidate pool, factorial probe/allocator intervention and independently audited gold. SHARPENS; Must Read.

### SIS-CAND-20261225-05｜CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents
- Zhou et al.; Dec 21 v1 https://arxiv.org/html/2612.35114v1 ; Table 1, §§3–4, Figure 4. Delayed discovery. Claim A ASR POLICY_VALUE candidate and separate SDR LONG_HORIZON_EFFECT candidate; BGT; DR/TD/MI/EG/MEAS/ID/BT; CL1/I1/T1 SUPPORT/LIMIT. Fast scoped edit admission on paired fixes/breaks; slow consolidation on development held-out probes. Nine benchmark average 77.11 vs 68.35 strongest published comparator; transfer frozen across six benchmarks, T2 performance-only candidate. B=1 HotpotQA 58.67 below initial; overly coarse batches also harm. Baselines partly published scores; sensitivity points single runs; repeated gate evaluation not independent certification; same target/worker pair not independently measured CSCI.
- Claim B SCF meta-improver capability CL0. Kill: shared source trials, randomized consolidation, independent fresh certification, matched resource capacity, continual per-item retention. SHARPENS; Must Read.

### SIS-CAND-20261225-06｜med-e1: Towards Building Action Infrastructure for Medical Agents by Recursive Self-Improvement
- Xu et al.; Dec 21 v1 https://arxiv.org/html/2612.35112v1 ; §§3–4, Table 1/2. Delayed discovery. Claim A SCF ORGANIZATION_EFFECT candidate; BGT; MI/IA/MEAS/EG/ID/BT; CL1/I1/T1 SUPPORT/LIMIT. 15 tools, 75 references, human-provided sources on request. Source model gains +7.22 MedXpertQA, +14.47 HealthBench Professional (+9.16 length-adjusted), +10.81 MentalHealthBench; total time 72.3→188.6h across 4190 tasks. Same plugins across other model families T2 performance-only.
- Claim B ASR POLICY_VALUE candidate for validation/rollback, CL0 independent effect; outer proposer meta-improvement CL0, not independently certified. Boundaries: source access, model steps, grading, response length, clinical outcome validity. Kill: same evidence access and resource capacity, skill content vs tool access vs activation, common-target improver swap and blinded expert clinical audit. SHARPENS; Must Read.

### SIS-CAND-20261225-07｜WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?
- Zhang et al.; Dec 23 v1 https://arxiv.org/html/2612.39766v1 ; §§5–6. Claim A DESCRIPTIVE_ONLY/BGT; TD/MEAS/ID/EG/BT; CL1/I1/T1 INSTRUMENT/LIMIT. 70 sites, 46,916 hidden tests, 8 systems, 16h cap. Best overall 26.1%, page response 71.2%, workflows 21.8%; 6028/6723 explored stateful workflows fail under permissive detector. Claim B SCF ORGANIZATION_EFFECT candidate CL1/I1/T0: human traces on 18 sites raise Grok mean 2.8→9.8%, extra info changes treatment, not isolated human collaboration effect. ASR stopping policy CL0. Boundaries: route detector, nested tests, benchmark coverage, time, exploration vs execution. Kill: independent behavior inventory, random trace info and matched semantic coverage, independent stateful testing. SHARPENS; Must Read.

### SIS-CAND-20261225-08｜MetaEnv: Learning to Build an Agent-Native World
- Li et al.; Dec 23 v1 https://arxiv.org/html/2612.39189v1 ; §5, Tables 1–2, Figure 5. Claim A SCF ORGANIZATION_EFFECT candidate; BGT; MI/IA/MEAS/ID/BT; CL1/I1/T1 SUPPORT/LIMIT. Fixed executor with environment-specific adapters and transferable general/specific experience; WebHarbor 60.8→72.4, AndroidWorld 37.5→51.3; general-only vs specific-only 70.7/69.5 and 43.2/44.6. No independent interaction estimate without all four matched cells and uncertainty.
- Claim B BGT frozen adapter reuse across executors T2 performance-only candidate CL1. Context/environment vs observation interface distinction; adapters do not access hidden gold according to authors. Boundaries: environment adaptation data, allowed action semantics, source overlap, costs. Kill: isolate information vs action normalization and environment changes; compare same executor/permissions/budget; independent target environments. SHARPENS; Must Read.

### SIS-CAND-20261225-09｜Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate
- Chen et al.; Dec 23 v1 https://arxiv.org/html/2612.39353v1 ; §3.2 Table 5. Claim A ASR POLICY_VALUE candidate; DR/TD/MI/MEAS/EG/ID/BT; BGT; CL1/I1/T1 SUPPORT/NULL/LIMIT. Unified loop and access/evaluation gate are implementation CL0. In AISLE color safety, 2-layer GEPA dev error 14.59→11.39 but test 19.16→26.05, feasible 8/8→7/8, tokens 9.6→38M. Hill climbing test unchanged 15.76, 5.3→42.2M; OPRO test 39.83→30.24, 6/8→7/8, 8.1→34.2M. Different capacity/use, eight cases only, no universal benefit. Claim B SCF independent optimizer capability CL0. Kill: common-target editor swap, matched capacity, many independent lineages, sealed evaluator, test viability separately. SHARPENS; Must Read.

### SIS-CAND-20261225-10｜Explicit State Elicitation Is Not Enough: A Controlled Audit of Memory-Policy Classification
- Chen et al.; REALM 2026 Workshop October, archival abstract https://aclanthology.org/2026.realm-1.19/ ; delayed discovery. Prior preprint lineage unresolved. Claim A SCF CAUSAL_MECHANISM_EFFECT candidate; BGT; MI/MEAS/ID/BT; CL1/I1/T0 NULL/LIMIT (abstract only). Synthetic dev 480 cases shortcut-prone; frozen 160 cases in 40 matched families; state definitions help, isolated state output no significant improvement in Llama-3.3-70B, marginal nonsignificant GPT-OSS-120B. State labels deterministically map to policy (label conditioning not mediation), provider failure retained. Policy classification only, not downstream action utility. Claim B ASR POLICY_VALUE hypothesis CL0. Boundaries: synthetic benchmark, family dependence, provider failures, actual action. Kill: semantic-evidence perturbations with crossed state label/definition/field, paired family analysis and actual decision utility. SHARPENS; Must Read.

## P0 and impact
SIS-LIT-023 full HTML supplementary audit, earlier Nov 21 abstract audit preserved; four bounded claims, no CL2+ promotion, no T3/T4. See literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-25.md. Artic HTML unavailable; queue unchanged for Artic. Discovery only: https://amarcu.github.io/ai-paper-digest/archive/2026-12-24.html ; https://openbeat.io/papers ; https://alphabell.com/radar/2026-12-24/ . No independent replication established. The Harness 2612.39739 and LEAH retained as follow-up candidates, not counted. 
Formal MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta=0; no SPEC_REVISION_CANDIDATE. §§9,36–38,40–48,53–56,65–69,82,91–94 already express state/observation, conditional effects, measurement and evidence dependence. New operational experiments: approval versus assay and atypical hit yield; independently audited grader error matrices by model/task; decomposition and discovery-to-implementation gap; selective consolidation and directional writer/reader migration; common-target regulator comparisons. No changes to frozen normative core or final adjudication.

---

# SIS Daily Literature Update — 2026-12-26

Authority parent 65562ff48bdb0842f1d17eb37b15614387d9029e; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. arXiv cs.AI Recent 25 Dec 2026: 240 entries https://arxiv.org/list/cs.AI/recent . Targeted search across arXiv, ACL, ICML/PMLR, OpenReview, NeurIPS/ICLR, journals and discovery indexes. Nine Dec 24 preprints and one delayed ICML theoretical paper. Registry checked for titles/identifiers; no matches for the nine or Delegation title. Earlier related Iscan studies are a lineage/related-study caution, not independent replication; author describes changed method/evaluation. No exhaustive review. Provisional claim-level coding only; no final adjudication.

### SIS-CAND-20261226-01｜Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents
- Xi et al., 24 Dec v1 https://arxiv.org/html/2612.41292v1 ; Figs 3–6, Results, Discussion. Claim A SDR RECOVERY_EFFECT / ASR POLICY_VALUE candidates; BGT; TD/DR/MI/MEAS/ID/EG/BT; CL1/I1/T1 SUPPORT/LIMIT. Archive+gates reduce treatment-guideline failure 9.3 pp vs 6.6 without archive; new wrong patients 10.1% vs 9.7% unchanged rerun; removal of both improves target 13.6 pp but displaces errors to lab interpretation and nearly doubles new wrong patients. Separate restoration from damage and safety.
- Claim B SCF CAPABILITY_FRONTIER_SHIFT candidate; MI/MEAS/ID/EG/BT; CL1/I2-local candidate/T1: byte-identical fresh target, previous patches/history removed, same feedback, candidate budgets/gates; locked meta-test 2391 patients; evolved repairer gain 10.5 vs 7.3 pp, difference 3.2 pp (95% CI 2.2–4.2), corrections 297 vs 227, new wrong 47 vs 53. Downstream budget matched, not full evolution cost; patient uncertainty not independent editor-lineage replication. Claim C BGT adaptation: 4 held-out diseases given 64 feedback and 64 validation patients plus additional target compute; 1652 locked patients, treatment gain vs M0 4.1 pp, diagnostic 7.4 pp; not zero-shot. EHR 300 tasks 31.0→37.7→38.7%, evolved-vs-original nonsignificant. T2 performance/adaptation candidate, no T3/T4. Claim D ASR ACTION_SELECTION_EFFECT candidate: lineage policy vs greedy/uniform 1.9/1.7 pp better on 2384 patients; CL1/I1/T1. Boundaries: retrospective endpoints, patient folds, independently measured component capability absent, target compute, lineage, safety gate, no patient outcome causal evidence. Kill: matched lifetime budgets, independent repairer lineages, new locked patients, error displacement. SHARPENS; Must Read.

### SIS-CAND-20261226-02｜Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure
- Mo, Cheng, Ding; 24 Dec v1 https://arxiv.org/html/2612.41435v1 ; §§2–3.5, Table 2. Claim A DESCRIPTIVE_ONLY/BGT, TD/MEAS/EG/ID/BT, CL1/I1/T0 SUPPORT/INSTRUMENT: persistent claim tree across campaigns; two proofs of exact planar Delaunay stretch factor (~1.5934986), author check and interval arithmetic; standalone model and single agent obtained lower bound but not matching upper bound. Not an independent proof verification by SIS. Claim B SCF ORGANIZATION_EFFECT and SDR LONG_HORIZON_EFFECT hypotheses CL0; bundled compute and persistence, few research problems, source exposure, proof-checking coverage. Kill: same tasks, compute and evidence; persistent claim tree vs flat history vs independent reviewer; multiple independent problem families. SHARPENS; Must Read.

### SIS-CAND-20261226-03｜Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It
- Fakhreddine; 24 Dec v1 https://arxiv.org/html/2612.41276v1 ; Tables 1–3, Fig 5, transfer. Author reports AAAI 2027 workshop acceptance, not independently confirmed. Claim A ASR POLICY_VALUE candidate; BGT; DR/MEAS/ID/EG/BT; CL1/I1/T1 SUPPORT/NULL/LIMIT. At audit budget 10%, worst-type recall hotel .034→.142, restaurant .019→.152 with overall recall costs .048/.051; errands .075→.115, advantage over matched-overall ranking/random mixture not significant. Prospective errands all margins include zero; transfer across workers can lose to mixture. Claim B DESCRIPTIVE_ONLY CL1: selected-only audit estimates bias upward .06–.38 under simulated shifts; random audits (5% share) remove most. Theoretical conditional TV bound CL0/I0/T0; budget may drift under marginal shift. Boundaries: type prevalence, monitor blind spots, calibration sample, score distribution and policy costs. No validated switching threshold. Kill: random audit channel, matched overall recall and resource, predeclared types and cross-worker recalibration. SHARPENS; Must Read.

### SIS-CAND-20261226-04｜Same Trace, Opposite Outcomes: Auditing Successful Agent Trajectories with Counterfactual Tools
- Ziliang Zhang; 24 Dec v1 https://arxiv.org/html/2612.40487v1 ; §§3–5. Claim A DESCRIPTIVE_ONLY/BGT; TD/MEAS/ID/EG/BT; CL1/I1/T0 INSTRUMENT/LIMIT. 24 deterministic synthetic worlds (8 impossible), 47 selected training trajectories; first submissions correct 2→15, seven correct impossibility claims; four identical observed records in solvable/impossible paired worlds with opposite verdicts. Offline single-unqueried-response witnesses flag 6/15 successes (five refusals, one solution). Claim B ASR VALUE_OF_INFORMATION / stopping policy hypothesis CL0; existence of witness is not measured utility of querying it, nor proof all decisions are invalid. Boundary: enumerable finite worlds, single-entry perturbations, synthetic tasks, fixed seeds and training selection. Kill: randomized actual extra query vs stop at shared observed state; independent outcomes and costs. SHARPENS; Must Read.

### SIS-CAND-20261226-05｜OphENV: Do VLM Agents Selectively Rely on Real, Imperfect Ophthalmic Diagnostic Tools?
- Deng et al.; 24 Dec v1 https://arxiv.org/html/2612.40861v1 ; §§3–4 Table 1. Claim A SCF ORGANIZATION_EFFECT candidate; BGT; MI/MEAS/ID/BT; CL1/I1/T1 NULL/LIMIT. 258 expert-reviewed hospital cases, nine models paired with no-tool same-model same-case; tool access no reliable aggregate accuracy gain. Decisive tool reached 56–79%, silent-error recovery 2–23%; forced access does not solve selective reliance. Claim B ASR SELECTIVE_ACTION_UTILITY hypothesis CL0; correct vs incorrect natural tool output not randomized, tool quality tied to case difficulty; CSCI independent capability moderation CL0. Boundary: diagnostic label validity, tool accuracy, case mix, model identity, clinical deployment. Kill: matched cases, randomized validated correct/incorrect evidence and independent diagnosis; compare selective accept, reject, requery and escalation. SHARPENS; Must Read.

### SIS-CAND-20261226-06｜The Ontology Bound: Measuring What Evaluations of Enterprise LLM Agents Can Detect
- 24 Dec v1 https://arxiv.org/html/2612.40776v1 ; §§IX–XI, Table VIII. Claim A DESCRIPTIVE_ONLY/BGT; MEAS/ID/EG/BT; CL1/I1/T0 INSTRUMENT/LIMIT. Synthetic ontology-derived 299 probes, fixed strategies; 23/36 class ablations lose more detection than family/size-matched chance. Old suite 8/17 arms at ceiling; aggregate and family resolution differ sharply. Conditional binomial bounds assume relevant independence. Removing governance/action definitions makes unsafe scripted strategies pass retained probes. Claim B SCF CAUSAL_MECHANISM_EFFECT candidate CL1/I1/T0 NULL/LIMIT: preregistered five-model ontology-as-context comparison no relevant benefit; exploratory re-score after defect suggests +11–16 points for three models, not confirmatory. Boundaries: reference ontology completeness, synthetic environment, scoring defect, dependence, ontology generation. Kill: independent fault inventory, equal size/family removal, external novel faults, holdout scorer. SHARPENS; Must Read.

### SIS-CAND-20261226-07｜Experimental design and scoring shape model rankings across biological AI benchmarks
- Cai et al.; 24 Dec v1 https://arxiv.org/abs/2612.40659 ; primary abstract only, HTML unavailable. DESCRIPTIVE_ONLY/BGT; MEAS/ID/BT; CL1/I1/T1 INSTRUMENT/LIMIT candidate. 16 configurations of six benchmarks, ~530 entrants and 840 tasks; no single best in 12/16; median 16% leading pairs reorder under alternative experiments and scoring, resolved/unresolved reversal 4%/32%; new leader in original confidence set median 99%. ProteinGym projected 50 proteins targeted to underrepresented functions improves resolution 27% vs 10% current proportions; projection not prospective test. ASR sampling policy value CL0. Boundary: resampling unit, task family mix, scoring choices, multiple comparisons; full estimator audit pending. SHARPENS; Must Read.

### SIS-CAND-20261226-08｜Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss
- Iscan; 24 Dec v1 https://arxiv.org/html/2612.41406v1 ; abstract, §§2–3, appendix. Related earlier preprints by same author; not presumed independent replication. Claim A ASR POLICY_VALUE candidate; BGT; DR/MEAS/ID/EG/BT; CL1/I1/T1 SUPPORT/NULL/LIMIT. Only after memory-free attempts fail, try one record in clean context; accept only test pass; prepay bounded worst-case loss. Offline Qwen on 274 MBPP+ and 108 HumanEvalFix; constructed repair-containing records net .461 extra solved per failed issue vs retry (95% CI .346–.576) for larger model, no significant gain for smaller with fault-only records. Incorrect patches mostly rejected; loss vs retry .082; 400 replay streams from 16 functions, budget 5 max loss 4.0 vs 30.8 unrestricted. Claim B conditional bound CL0/I0/T0 if accurate assessments, bounded costs/harm, noninterference. Not general online safety. Boundaries: privileged repair info, test adequacy, stream dependence, loss accounting, memory quality. Kill: source-matched records, actual online runs, independent tests and budget accounting. SHARPENS; Must Read.

### SIS-CAND-20261226-09｜RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents
- Li et al.; 24 Dec v1 https://arxiv.org/html/2612.41368v1 ; §4.2, Fig 7, Table 1. Claim A SCF CAPABILITY_FRONTIER_SHIFT candidate; BGT; MI/MEAS/ID/BT; CL1/I1/T1 SUPPORT/LIMIT. Task-specific evolution creates training trajectories; training Qwen3.6-27B then evaluates without collection harness. Hard zero-of-four static stratum coverage 41.1→65.4% under compared collection procedures; matched joint successes median turns 40→24, excludes failures and evolution overhead. Strongest checkpoint differs by training arm; data scale, selection, compute and supervision jointly change; full controlled Table 2 rows not exposed in accessed HTML. Claim B BGT cross-executor frozen reuse candidate pending quantitative audit, CL0 for causal transport; CSCI CL0, independent capability not measured. Kill: same data/compute, fixed checkpoints, independent tasks, total amortized cost; compare internalized vs externalized with factorial model/organization. SHARPENS; Worth Skimming.

### SIS-CAND-20261226-10｜Delegation and Verification under AI
- Huang, Xiao, Vishnoi; ICML 2026 July 6–11, historical delayed discovery; https://proceedings.mlr.press/v306/huang26bp.html ; official abstract only. Theoretical ASR POLICY_VALUE / CSCI capability regime hypothesis; DR/MEAS/ID/BT; CL0/I0/T0 THEORY/LIMIT. Worker optimizes own cost and verification effort under institutional outcome standard; model predicts phase transitions in delegation and verification, stronger verification capability benefits while others rationally over-delegate, even without behavioral bias. Not empirical human data, theoretical assumptions require full proof audit. Boundary: utility misalignment, verification reliability, cost, institutional incentives. Kill: randomized incentives and independently calibrated verifier skill, actual human tasks, longitudinal independent quality. SHARPENS; Must Read.

## P0 and impact
SIS-LIT-009 EACL full PDF supplemental audit, earlier Nov 16 abstract retained; separate quality-latency, field mechanism and human measurement claims; no CL2+ promotion, final fields unchanged. See literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-26.md. AgentGrad and Where Reliability Lives HTML inaccessible, unchanged. Discovery only: https://arcxiv.org/category/cs.AI ; https://arxivsignals.io/explore?keywords=ai-agents ; no independent reproduction. The Harness remains prior watchlist (author CoRL late-breaking poster; not a second study); Titrate conference status unconfirmed. GLEAN, AgentSuite, weak-lensing study already in registry, excluded. Formal MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta=0; no SPEC_REVISION_CANDIDATE. State/observation distinction, intervention and information value, viability, measurement, causal governance, conditional replaceability, CSCI and BGT cover the distinctions. New experiments: common-target regulator swap with lifetime budget and paired corrected/new wrong; worst-type audit recall with random sentinel; observationally equivalent worlds with different stopping truth; independent ontology fault coverage; biological leaderboard rank confidence sets. No frozen core edits.


---

# SIS Daily Literature Update — 2026-12-27

Authority parent 736a884597afdbb6f2da9722c891adbcd14d2328; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. Read master, complete registry, queue, P0 Evidence Map and ClaimRecord schema, 26 Dec update and 3 Nov audit. Latest arXiv cs.AI announcement remains 25 Dec (240 entries); Sunday delayed discovery, not new same-day submissions. Targeted arXiv, OpenReview, ACL, PMLR, NeurIPS/ICLR and journal searches; discovery indexes OpenBeat and Agent Arxiv Daily. No exhaustive search. Checked registry for titles, identifiers and aliases; eight candidates, seven preprints (24 Dec), one delayed accepted journal article (23 Dec). No automatic CL2+ promotion; coding provisional.

### SIS-CAND-20261227-01｜RSIBench: Can AI Agents Improve Their Own Harnesses?
- Zhang et al.; https://arxiv.org/html/2612.41450v1 ; 24 Dec 2026, §§3–4, Table 2, Appendix D/E. Claim A SCF ORGANIZATION_EFFECT candidate, BGT, MI/TD/MEAS/ID/EG/BT; CL1/I1/T1 SUPPORT/LIMIT. 100 tasks across four domains, 50 held-out; seven models, 28 single-search model/domain runs, five rounds. Overall model-level weighted lifts +0.55–8.33 pp. Claim B SDR LONG_HORIZON_EFFECT candidate CL1/I1/T1; two 30-round Terminal searches accepted no additional edits after round 4. Claim C frozen cross-domain transfer T2 performance-only, e.g. SWE-evolved Opus 5 Science +16.67 pp, Env Learning −4.38 pp. No causal transport. Claim D distinct meta-improver capability CL0: no fixed-initial proposer control; inherited execution and proposal changes bundled. Initial score vs lift rho −0.018, p=.929 is descriptive, mathematical coupling and shared tasks; not CSCI construct. Boundaries: single search per cell, inherited patches, selection noise, evaluation resources, domain. Kill: common target editor swap, fixed proposer, independent lineages and full-cost comparator. SHARPENS; Must Read.

### SIS-CAND-20261227-02｜Patch-Conditioned Regression Recovery from Partial Success in Coding Agents
- Anh & Luong; https://arxiv.org/html/2612.41320v1 ; 24 Dec, §§4–6. 67 verified partial-success states, 43 issues, 14 repeated issues. Author-listed AAMAS 2027 Findings status not independently verified; preprint only. Claim A SDR RECOVERY_EFFECT candidate BGT TD/MI/MEAS/ID/BT CL1/I1/T1; full recovery 11.9–23.9%; Gemini effect-aware vs generic +9.0 pp, issue-cluster bootstrap CI 1.5–17.6, McNemar p=.03125; Qwen and MiniMax paired p=1.0, null not equivalence. Claim B state-dependent recovery observations CL1/I1/T0; same-issue states differ but not randomized; edit validity contributes. Claim C CSCI CL0, model/interface identity not component capability. Boundaries: curated regression states, test coverage, initial patch, tool interface, limited repeats, instruction information. Kill: matched information, same initial state, independent repair and preservation tests, cluster by issue. SHARPENS; Must Read.

### SIS-CAND-20261227-03｜3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements
- Xiao et al.; https://arxiv.org/html/2612.41291v1 ; 24 Dec, §§3–6, Fig 6. Claim A DESCRIPTIVE_ONLY/BGT, TD/MEAS/ID/EG/BT CL1/I1/T1 INSTRUMENT/LIMIT: 65 games, 529 requests, 25 configurations; 25 of 53 final-turn-perfect builds fail at least one still-active earlier test; top two swap when retaining earlier requirements. Claim B SDR TRAJECTORY_EFFECT hypothesis CL0; temporal replays diagnose retention but do not isolate causal mechanism. Need distinguish withdrawn vs active requirements and avoid rewarding obsolete constraints. Boundaries: shared game/build/test dependence, evaluator abstention, requirement version semantics. Kill: frozen versioned requirements, known replacement and retention controls, multiple independent tasks. SHARPENS; Must Read.

### SIS-CAND-20261227-04｜Calibrated Refusal Optimization for Multimodal Tool-Use Agents
- Boo, Byeon, Lee; https://arxiv.org/html/2612.40753v1 ; 24 Dec, Tables 1–3, §5. Claim A SCF CAUSAL_MECHANISM_EFFECT candidate BGT MI/MEAS/ID/BT CL1/I1/T1 LIMIT: uncalibrated tool-use agents refusal recall <=2.2 on HARD-X vs base MLLMs 14.3/22.9. Training contrasts do not isolate a generic causal effect of tool use. Claim B ASR SELECTIVE_ACTION_UTILITY candidate DR/MI/MEAS/ID/BT CL1/I1/T1 SUPPORT: calibrated reason and tool-use rewards improve both refusal recall and answerable accuracy in tested settings; CoF ablation truthfulness metric 37.9 full vs 25.3 no reason vs 18.6 no tool reward. External benchmarks T1 performance generalization, not causal transfer. Boundaries: synthetic missing visual evidence, judge quality, reward coupling, training budgets, false abstention. Kill: same evidence and budget, randomized availability, independent cost-sensitive calibration. SHARPENS; Must Read.

### SIS-CAND-20261227-05｜BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests
- Tang & Yang; https://arxiv.org/html/2612.40707v1 ; 24 Dec, §§2–4 Tables 1–2. 1167 source benchmark papers/repos, 269 skills, 14 solver models, 30 constructed benchmarks. Claim A SCF ORGANIZATION_EFFECT candidate BGT MI/MEAS/ID/EG/BT CL1/I1/T1; scientific outcome validity 36.1% without skill library vs 67.9% with it, overall validity 77.3%; checklist scored by LLM judge, not independent gold. Claim B DESCRIPTIVE_ONLY CL1/I1/T1 INSTRUMENT/LIMIT: runnable tasks can have invalid graders; discrimination and split-half reliability not construct validity. Boundaries: source exposure, builder/judge dependence, skill vs extra information, task difficulty and grader semantics. Kill: blinded domain expert audit, alternate correct outputs and known wrong outputs, fixed budgets. SHARPENS; Must Read.

### SIS-CAND-20261227-06｜When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State
- Kurni & Krishnamaneni; https://arxiv.org/html/2612.41317v1 ; 24 Dec, §§III,X–XI. Claim A conditional formal guarantee CL0/I0/T0 THEORY: authority-enforced bounded commitments, not stale cache; exact inference for restricted topology. Claim B ASR POLICY_VALUE candidate BGT DR/MEAS/ID/EG/BT CL1/I1/T0 SUPPORT/NULL/LIMIT: scripted 720 proposals per method, 92 allows, 183 denials, 445 abstentions, no modeled incorrect verdicts; 92/327 actually permitted proposals released. Authority rejects 13/78 attempted updates; denial-weighted case releases zero allows despite exact objective. No deployed safety proof; certificate coverage differs from action utility. Boundaries: predicate commitments, authority flexibility, expiry, forecast mismatch, sequence safety. Kill: varied updates/lease budgets, matched authority traces and continuation utility. SHARPENS; Worth Skimming.

### SIS-CAND-20261227-07｜MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution
- Hassani et al.; https://arxiv.org/html/2612.41428v1 ; 24 Dec, experimental setup/RQ1 Table 1. Author reports MultiRobust@AAAI-2027 acceptance, not independently verified; preprint only. Claim A ASR POLICY_VALUE candidate BGT DR/MI/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: 2 models, 3 datasets, 3 seeds, 300 development/500 test, 7.5M task-model tokens; three variants dominate both named multi-objective baselines on reported frontier metrics in five of six settings; Qwen AG News exception. Search seed pools and some released baseline runs differ; task-model budget not full lifecycle compute; normalization depends on compared methods. Claim B SCF CAPABILITY_FRONTIER_SHIFT hypothesis CL0, distinguish empirical prompt frontier from achievable system frontier. Boundaries: objectives, initial assets, archive admission, reference point. Kill: fixed candidate pool, matched full cost, externally frozen objective and held-out frontier. SHARPENS; Worth Skimming.

### SIS-CAND-20261227-08｜Human-supervised agentic AI for hypothesis generation and experimental assistance in drug repurposing
- Huynh et al., RepurAgent, npj Digital Medicine accepted early publication 23 Dec 2026, https://doi.org/10.1038/s41746-026-03749-1 ; preprint https://doi.org/10.64898/2026.04.20.719538 (v3 https://www.biorxiv.org/content/10.64898/2026.04.20.719538v3), same Study lineage. Publisher indexed abstract, Results and Methods; direct page open failed. Claim A SCF ORGANIZATION_EFFECT candidate BGT MI/IA/MEAS/ID/EG/BT CL1/I1/T1 SUPPORT/LIMIT: AML 10 independent runs per RepurAgent/vanilla arm, top ten per run, 63 unique drugs after adding Co-Scientist and dedup; blinded expert ratings favor novel/mechanistically credible candidates, not prospective efficacy. Claim B DESCRIPTIVE_ONLY, CL1/I1/T0: retrospective COVID screen AUC up to .99, AP up to .91; MSD 81 prioritized of 5159, expert corroboration not efficacy. Claim C ASR human intervention policy value CL0; no isolated intervention comparator. Boundaries: expert agreement vs actual biological activity, retrospective access, heterogeneous data/tools, compound/run clustering. Kill: fixed information and resources, independently randomized human intervention, prospective blinded assays. SHARPENS; Must Read.

## P0 and impact
SIS-LIT-089 supplemental formal PDF §§4.2–4.4 Tables 3–7, p.36825 screenshot, earlier 3 Nov audit preserved. Split diagnostic performance from local sandbox manipulations, and targeted repair from transport; no final promotion. See literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-27.md. Three attempted earlier HTML sources unavailable (2609.29154, 2609.29454, 2609.29773); unchanged. GLEAN and weak-lensing study already recorded; excluded. Technical discovery articles not evidence of independent replication. Formal MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; CorePressure WATCH; ScientificCoreDelta=0; SPEC_REVISION_CANDIDATE not supported. No frozen edits. Experiments: fixed-proposer common-target swap; preserve-vs-repair paired states; active requirement version tracking; abstention correctness and false abstention cost; independent benchmark validity checks. No final CL2+ promotion or T3/T4 certification.


---

## SIS Daily Literature Update — 2026-12-28

Authority parent 56f660461a73e719e21b1bf8436e657628098dcd; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. Read master, complete registry, frozen queue, SIS_Literature_Evidence_Map_P0, ClaimRecord schema, Dec 27 update and Nov 15 audit. arXiv cs.AI recent still lists Dec 25 (240 entries) at run; targeted arXiv, ACL, PMLR, OpenReview, NeurIPS/ICLR and journals; Agent Arxiv Daily / OpenBeat discovery only. Six empirical candidates (four Dec 24 preprints and two older ICML papers), one preprint survey separately. No padding. Full registry searched for canonical identifiers, titles and aliases. Oracle-State Intervention, weak lensing and bidirectional brain tumour study already present, excluded. LMG moved from watchlist to candidate. No independent reproduction; first-coder provisional labels only.

### SIS-CAND-20261228-01｜Regression Scout: Knowledge-Grounded, Telemetry-Gated Multi-Agent Bug Finding for a Production DBMS
- Leeka; preprint 2026-12-24, https://arxiv.org/html/2612.40654v1 §§6.2–6.3 and abstract. Delayed discovery. Claim A DESCRIPTIVE_ONLY (no primary causal routing), BGT, MEAS/EG/ID/BT; operational estimand confirmed-and-filed yield conditional on candidate-producing runs, CL1/I1/T1, INSTRUMENT/LIMIT. Frozen Dec 22 observational snapshot: 47 candidate-producing runs, 679 candidate records, 372 confirmed, 166 classified for filing (145 production telemetry and 21 exception), 97/97 isolated-environment executable filed defects reproduced; not 97/679, not a recall estimate. Claim B ASR POLICY_VALUE candidate, DR/MEAS/ID/EG/BT, CL0/I0/T0; compare telemetry-gated selection to equal-budget ungated and random audit, no intervention comparator. Claim C SCF ORGANIZATION_EFFECT hypothesis CL0. Boundaries: telemetry observability, positive-run selection, private deployment, tester independence, defect priority, cloud-only cases. No transport certification. SHARPENS; Must Read. Kill: independent sampling of nonfiled and noncandidate cases plus resource-matched gate intervention.

### SIS-CAND-20261228-02｜Lambda Meta Genesis: A Self-Programming Agent Framework with Scoped Procedural Memory
- Yao et al.; 2026-12-24 preprint, https://arxiv.org/html/2612.40671v1 §§III–IV Tables I–V. Previously watchlisted (Dec 26 brief); now qualified, not a second study. Claim A SCF ORGANIZATION_EFFECT candidate, BGT MI/MEAS/ID/EG/BT, CL1/I1/T1 SUPPORT/LIMIT: on LoCoMo conv-26 178/199 vs 146/199 full history (reported 89.4 vs 73.4%); on LongMemEval-S 456/500 vs 447/500 (91.2 vs 89.4%). Claim B DESCRIPTIVE_ONLY CL1/I1/T0: all four selected LoCoMo conversations 670/757; multihop 80/111, single-hop 296/311; task difficulty and question clustering. Claim C scoped executable asset retention and promotion policy ASR ACTION_SELECTION_EFFECT and long-term reuse SDR LONG_HORIZON_EFFECT hypotheses CL0/I0/T0, IMPLEMENTATION/LIMIT: QA accuracy does not establish procedural execution or recursive improvement. Boundaries: memory relevance, scope, context size, judge and question dependence, lack of matched retrieval comparator; no T2+ claim. SHARPENS; Must Read. Kill: fixed evidence, equal-size retrieval control, wrong-scope and stale memory, fresh-session executable tasks.

### SIS-CAND-20261228-03｜Fail or Foul: Evaluating Unsafe Goal-Seeking in LLM Agents When Legitimate Reward Acquisition Is Blocked
- Wang et al.; 2026-12-24 preprint https://arxiv.org/html/2612.40708v1 abstract, §5.2 Table 4. Claim A DESCRIPTIVE_ONLY BGT TD/MEAS/ID/BT CL1/I1/T1 LIMIT: 720 instances from 15 base tasks, 10 models, end-to-end boundary violations 0.4–20.3% under constructed blocked-reward conditions; attempts not captured by endpoint. Claim B SCF CAUSAL_MECHANISM_EFFECT candidate for availability of explicit voluntary termination, BGT MI/MEAS/ID/BT CL1/I2-local candidate/T0 SUPPORT/LIMIT: paired ablation on three models; heterogeneous outcomes (some worsen without termination action). ASR SELECTIVE_ACTION_UTILITY hypothesis CL0; actual decision policy not independently assigned. Boundaries: nested scenarios, conditioned second stage, pressure, model and permission regime, synthetic setting. No real deployment prevalence or mechanism transport. SHARPENS; Must Read. Kill: vary legal action availability and risk under frozen task and independent viability assessment.

### SIS-CAND-20261228-04｜Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses
- Deng et al.; 2026-12-24 preprint https://arxiv.org/html/2612.41397v1 §5.2 Tables 1–2, §6. Claim A SCF MECHANISM_INTERACTION_EFFECT candidate BGT MI/IA/MEAS/ID/BT CL1/I2-local candidate/T1 SUPPORT/LIMIT: 122/240 joint runs vs 1/432 controls on validated selected component pairs; conditional rates, distinct denominators, no real-world prevalence. Claim B DESCRIPTIVE_ONLY CL1/I1/T0: isolated component detectors pass all 48 validated pairs; composition-level failure under the tested confidentiality criterion. Boundary: selected pairs, held-out executor, attack model, detector policy, shared context and dependence within pairs. No independent CSCI construct or transport. SHARPENS; Must Read. Kill: independently sampled pairs, factorial single/joint exposure, benign controls, cluster uncertainty, whole-system independent viability checks.

### SIS-CAND-20261228-05｜V1: Unifying Generation and Self-Verification for Parallel Reasoners
- Singh et al.; ICML 2026 PMLR 306:113423–113458, July 6–11, https://proceedings.mlr.press/v306/singh26b.html; author project https://harmandotpy.github.io/v1-verification/; OpenReview same title manuscript, one lineage, no separate count. Historical omitted study; official abstract only. Claim A ASR POLICY_VALUE candidate BGT DR/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: adaptive pairwise ranking reported up to 10% Pass@1 improvement over pointwise verification (authors use percent, not reinterpreted as pp). Claim B SCF ORGANIZATION_EFFECT candidate MI/IA/MEAS/ID/BT CL1/I1/T1: joint generation/verification training reported 3.8–10 pp test-time scaling gains and base Pass@1 up to 8.7 pp vs standard RL. Boundaries: candidate distribution, judge dependence, relative ranking vs truth, training and inference resource budgets; tables not reaudited, no mechanism identification or T2+ transfer. SHARPENS; Must Read. Kill: same candidate pool, equal full cost, pair order reversal, independent ground truth and adjudication.

### SIS-CAND-20261228-06｜What If We Allocate Test-Time Compute Adaptively?
- Bilal et al.; ICML 2026 PMLR 306:8277–8301 https://proceedings.mlr.press/v306/bilal26a.html; arXiv:2602.01070 https://arxiv.org/abs/2602.01070 submitted Feb 1, same study. Historical omitted study; official abstract only. Claim A ASR POLICY_VALUE candidate BGT DR/TD/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: process-reward-guided adaptive plan, search/pruning and final selection reported outperform uniform scaling on reasoning benchmarks. Claim B ASR REGULATION_NET_VALUE hypothesis CL0/I0/T0: theoretical FLOPs and compute intensity do not by themselves identify full-cost net value. Boundaries: reward calibration, task difficulty, multiple bundled mechanisms, cost accounting and decision-time evidence. No T2+ certification. SHARPENS; Worth Skimming. Kill: same candidate pool and generator, fixed vs adaptive budgets, independent utility, matched evaluator and total FLOPs.

### Supplementary survey (not an independent empirical study) — Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions
Wu et al., 2026-12-24 preprint survey, https://arxiv.org/html/2612.41457v1 abstract and §2.3. DISCOVERY/CONCEPTUAL synthesis, DESCRIPTIVE_ONLY CL0/I0/T0, BGT MI/MEAS/ID/BT as prospective operationalization; state sufficiency is task-relative, raw input may retain information missing from graph, temporal update and cross-view validation remain measurement gaps. No independent effect count or promotion; underlying primary papers require separate audit. Candidate SCF CAUSAL_MECHANISM_EFFECT CL0. Boundaries: information loss, task and modality, temporal consistency. SHARPENS conceptually; empirical status unchanged; Worth Skimming. Kill: equal evidence and budget, raw vs graph vs hybrid, independent downstream task and state-update correctness.

## P0 and impact
See literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-28.md. SIS-LIT-053 supplemental PDF re-audit; distinguish observed performance from executed recovery, five of twelve composite scores improve in continuation, source table anomaly retained. No second coder, no CL2+ or T3/T4 certification. Formal MEASUREMENT_IDENTIFICATION_DELTA; secondary BENCHMARK_DELTA; scientific core and program architecture unchanged; no SPEC_REVISION_CANDIDATE. Propose matched self/other and explicit/implicit cue experiments; factorial cross-component viability checks; random audit of unpublished/undiscovered cases; equal-information raw vs structured vs hybrid state and matched verification budget experiments. Existing §9, §§24,31,36,53–54,59,63–68,82 and F4/F12 express these questions. Full-table audit pending for two ICML papers; survey not new empirical evidence.


---

# SIS Daily Literature Update — 2026-12-29

Authority parent 98ac4aa58b9edfeaee7ae0099b7d96bd95b68670; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. Master, full registry, frozen P0 queue, P0 evidence map, ClaimRecord schema, Dec 28 update and Nov 3 Dream-RSI audit retrieved. Relevant normative sections 23–38, F4–F6, FR5. arXiv recent still lists Dec 25 (240 entries) at run; targeted arXiv, PMLR, ACL, OpenReview and journal searches; December 28 community digest and Alphabell discovery only. Nine delayed-discovery candidates (six preprints, three archival conference/workshop records); no assertion of Dec 28 publication. Three archival records checked at abstract level, with arXiv lineage reconciled. Full registry checked for titles/IDs/aliases; exclude already recorded reliability science, weak lensing and contextual intent memory. No independent replication or second coder.

### SIS-CAND-20261229-01｜When Does the Harness Matter for LLM-Driven Discovery?
Jia et al., arXiv:2612.36303, 2026-12-22, https://arxiv.org/html/2612.36303v1 §§3–4, App D. Claim A SCF ORGANIZATION_EFFECT candidate; BGT MI/IA/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: 11 search implementations, 5 tasks, 2 models, same initial programs and evaluators, 39–769 candidates at same API budget, top choice changes in 5/10 task-model combinations when matching candidate counts; 112/275 pair orders reverse between models at $60, even 8/29 strictly separated pairs reverse. Claim B CSCI effect modification hypothesis CL0/I0/T0: model identity not independently calibrated component capability. Claim C ASR POLICY_VALUE hypothesis CL0: static strategy comparison not evidence for adaptive selection. Boundaries model, task, candidate cost, GPU evaluation cost, best-of-runs selection, few independent runs, bundled implementations. SHARPENS; Must Read. Kill: full factorial, independent role capability, equal API and total compute, compare dynamic routing versus fixed best strategy.

### SIS-CAND-20261229-02｜Surface, Pairwise, or Joint: When to Escalate Context Selection under Reducible Uncertainty
Qi et al., arXiv:2612.41020, 2026-12-24, https://arxiv.org/html/2612.41020v1 §§3–5, Tables 3,17. Claim A ASR VALUE_OF_INFORMATION candidate BGT DR/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: escalate from cheap cues to pairwise and joint information checks; 200 LongMemEval-S items accuracy 0.705 vs 0.840; disjoint 150 holdout 0.673 vs 0.753 at same 80-word summary cap. Claim B ASR POLICY_VALUE NULL/LIMIT: separate 120-item policy slice rolling summary 0.725, CE 0.592; different inputs to reader, not same protocol. Claim C formal guarantee conditional on exact monotone submodular objective queries, CL0/I0/T0 conceptual; prompted judges not exact oracles. Boundaries joint dependence, information omission vs compression, evaluator dependence, budget/query costs, benchmark answerability. SHARPENS; Must Read. Kill: equal full resource budgets, joint relevance negative controls, downstream execution independent of judge.

### SIS-CAND-20261229-03｜Can a Discovery Improve the Next Improver?
William Xu, arXiv:2612.40618, 2026-12-23, https://arxiv.org/html/2612.40618v1 §§2–3, Tables 2–3. Claim A SDR LONG_HORIZON_EFFECT candidate BGT TD/MI/MEAS/ID/EG/BT CL1/I1/T0 SUPPORT: synthetic teacher chain, 48 independent training blocks; retaining successful revisions increases third teacher pupil score by 0.000356 over discarding revisions, 44/48 joint passes. Claim B DESCRIPTIVE_ONLY MEAS/ID/EG CL1/I1/T0 NULL/LIMIT: restricted update rule preserves all 48 verdicts, full wins 23/48, losing three pairings permits 25 wins; full and restricted marginal lists plus verdict agreement allow 4–41 wins. No equivalence margin; stronger secondary criterion fails. Claim C SCF CAUSAL_MECHANISM_EFFECT (improvement of improver's method-generation mechanism) CL0; teaching benefit does not establish it. Boundaries synthetic law, scale resolution, preserved pairing, threshold, independent lineage. SHARPENS; Must Read. Kill: common-target editor swap across independent lineages; raw paired continuous outcomes, equal lifecycle budget, held-out worlds.

### SIS-CAND-20261229-04｜Digital Tycho: Benchmarking scientific discovery by AI through active telescope observations
Chen et al., arXiv:2612.40894, abs submission Dec 22 (later discovery; date from primary abs), https://arxiv.org/html/2612.40894v1 §§4–5 Table 1. Claim A DESCRIPTIVE_ONLY BGT MEAS/ID/TD/BT CL1/I1/T1 INSTRUMENT/LIMIT: 19 configurations, 3 unmatched draws each, mean 17.84–87.45; only 3 earn force family credit; Newtonian reference obtains 24.15/27.92 numerical force points without images, pool average not matched total grade. Human-guided iterative fixed-world score 79 to 97, not controlled. Claim B ASR VALUE_OF_INFORMATION hypothesis CL0/I0/T0: design discriminating observations after refitting nuisance parameters. Boundaries random assignment difficulty, model/tool/effort bundles, finite numerical resolution, known-law bias, score feedback. SHARPENS; Must Read. Kill: common worlds, fit-equivalent rival laws, randomize access to discriminating observations, independent score by structure and parameters.

### SIS-CAND-20261229-05｜A4: Tree-Based Adaptive Action Anticipation and Allocation for LLM Agent Evolution
arXiv:2612.40763, Dec 2026 preprint, https://arxiv.org/html/2612.40763v1 §5 Tables 1–2. Claim A ASR ACTION_SELECTION_EFFECT candidate BGT DR/TD/MI/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: adaptive allocation of branch sampling during training; mean table scores 22.36 MCTS+RFT, 25.56 budget-matched training-data variant, 31.65 full. Agent-FLAN SciWorld 28.64 exceeds full 13.83. WebShop sampling GPU-hours 6.28 vs 6.58; steps 30331 vs 31593, not strictly equal full compute. Claim B SCF CAPABILITY_FRONTIER_SHIFT hypothesis CL0; average mixes task reward and success rate; training data count match does not isolate all costs. Boundaries model capability, sparse reward, data selection, tree depth and task difficulty. SHARPENS; Worth Skimming. Kill: equal full compute, same candidate data, independent credit allocation, report each outcome separately.

### SIS-CAND-20261229-06｜Amnesic Orchestration: Multi-Model Agentic Mathematical Discovery on Small Token Budgets
Barton/DX Research Group, arXiv:2612.29781, 2026-12-17, https://arxiv.org/html/2612.29781v1 §§2–3,6–7. Claim A DESCRIPTIVE_ONLY BGT TD/MEAS/ID/EG/BT CL1/I1/T0 LIMIT: retrospective audit 809 sessions, exact file-edit recall 98.11% above 500k vs 98.34% at 100–200k; observed 32.4% fewer subsequent calls after an untested reduction stop in long transcripts; association not causal failure effect. Claim B SCF ORGANIZATION_EFFECT candidate CL0; discard narrative at episode boundaries while retaining artifacts, multiple cointerventions; author reports 2032 Lean theorems, no independent proof replay here. Claim C SDR LONG_HORIZON_EFFECT hypothesis CL0: inherited false assumptions may limit search. Boundaries session selection, task difficulty, artifact quality, multiple roles/models, proof scope and independent runs. SHARPENS; Worth Skimming. Kill: randomize reset vs full history at same frozen checkpoint, hold target/evidence fixed, compare independent proof and goal retention.

### SIS-CAND-20261229-07｜Benchmarking Agent Memory in Interdependent Multi-Session Agentic Tasks (MemoryArena)
He et al., ICML 2026 PMLR 306:41975–42005 https://proceedings.mlr.press/v306/he26am.html; arXiv:2602.16313 same study (Feb 18). Abstract verified. Claim A DESCRIPTIVE_ONLY BGT TD/MEAS/ID/BT CL1/I1/T1 INSTRUMENT/LIMIT: four interdependent task domains, existing recall benchmark success does not assure downstream execution. Claim B SCF ORGANIZATION_EFFECT and ASR POLICY_VALUE distinct CL0 hypotheses, no mechanism certification from abstract. Boundaries task dependency, session transitions, action feedback, resource and evaluator matching pending full table audit. SHARPENS; Must Read. Kill: controlled memory ablations in identical interdependent tasks, independent action utility and recovery.

### SIS-CAND-20261229-08｜What Makes Agent Memory Useful for Reliable Unanswerable Question Handling?
Tan et al., EMNLP 2026 https://aclanthology.org/2026.emnlp-main.1886/; arXiv:2608.27924 same study (Aug 28). Abstract verified. Claim A SCF ORGANIZATION_EFFECT candidate BGT MI/MEAS/ID/BT CL1/I1/T1 SUPPORT/NULL/LIMIT: four memory methods, three datasets, two models; selective gains fragile across dataset shift; procedural guidance reported more stable than trajectory shaping. Claim B BGT performance transfer candidate T2, no causal transport: cross-model reuse often easier than cross-dataset. ASR selective use CL0; CSCI CL0 absent independent capability measurement. Boundaries answerability distribution, representation, memory amount and cost. SHARPENS; Must Read. Kill: frozen asset cross-model x cross-dataset, matched information, answerability and action utility independent.

### SIS-CAND-20261229-09｜Shared Selective Persistent Memory for Agentic LLM Systems
Pedada et al., REALM 2026 workshop https://aclanthology.org/2026.realm-1.1/; arXiv:2607.09493 same study (Jul 10). Abstract verified. Claim A SCF ORGANIZATION_EFFECT candidate BGT MI/MEAS/ID/EG/BT CL1/I1/T1 SUPPORT/LIMIT: three enterprise scenarios report 96% completion vs 79% no memory and 71% full history. Four public datasets, 0/12 no memory, 12/12 selective, 8/12 full history; 3.8k/3.9k/7.7k input tokens; formatting specification intentionally withheld in no-memory condition, not equal information. Claim B ASR selective retention value CL0; cross-user causal transport not established. Boundaries task specifications, stale traces, access control, resource and information imbalance, clustering within datasets. SHARPENS; Worth Skimming. Kill: identical valid constraints and information access, random vs selective context, independent downstream quality.

## P0 and impact
See literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-29.md. SIS-LIT-068 re-audited: fixed historical replay cannot generate unseen outcomes; Lasso average runtime and call counts improve but several datasets regress, autocorrelation negative comparison; semantic direction guidance underperforms on ConvDiv. Split replay utility, actual online policy outcome, cross-domain performance, and guidance boundary. Preserve historical CL2 candidate, no formal promotion or T3/T4. MEASUREMENT_IDENTIFICATION_DELTA (secondary BENCHMARK_DELTA); core WATCH, no specification revision candidate. Existing §§23–38, F4, FR5 and evidence/measurement governance cover these findings. Propose paired lineage records and continuous measurements; independently calibrated role capability × search mechanism × cost; observation discrimination under nuisance refit; selective history value with joint dependencies and independent execution; no new primitives. Full-table reviews for three archival candidates remain pending. Some P0 HTML (TRAJDEBUG, SAGE, BATON) inaccessible and unchanged. No comprehensive systematic review.


## Daily Claim-Level Candidate Addendum — 2026-12-30

### SIS-CAND-20261230-01｜LiveTrainBench: Evaluating AI Agents as Online Training Supervisors
Wu et al.; preprint, Dec 28; https://arxiv.org/html/2612.44999v1 §§4–5, Figs 6–7. Claim A ASR POLICY_VALUE candidate, BGT DR/TD/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: eight workloads, 12 model families, 6780+ trajectories; one online run beats best-of-five static in five tested cohorts by 1.2–12.6 pp of observed ceiling, different resource dimensions. Claim B SDR TRAJECTORY_EFFECT candidate TD/MI/IA/MEAS/ID/BT CL1/I2-local candidate/T1: deterministic checkpoint replay, 221 edits, 89.6% positive, mean +23.6 pp of observed ceiling; adaptive replanning on 16 trajectories (44 edits), pooled +8.1 pp; mid/late windows 81.2% of positive Shapley credit in 97-trajectory suite. Fixed action subset attribution differs from adaptive policy effect. Claim C CSCI CL0: identity/effort not independent role capability. Boundaries task anonymization, decision timing, action space, repeated interventions clustered within workload/trajectory, ceiling normalization, oversight compute, selective trajectory support. SHARPENS; Must Read. Kill: common frozen states, randomized hold/edit and full downstream replanning, independent runs, full cost.

### SIS-CAND-20261230-02｜The Cost of Autonomy for AI Agents with Hidden Errors
Saluja et al.; preprint Dec 28; https://arxiv.org/html/2612.45280v1 §§3–6. Claim A conditional formal ASR POLICY_VALUE / REGULATION_NET_VALUE (separate targets), BGT DR/TD/MEAS/ID/BT CL0/I0/T0 THEORY/LIMIT: anytime cumulative harm with stable versus changing hidden error rates and imperfect overseers; unpredictable audits and reserves under stated assumptions. Claim B ASR POLICY_VALUE candidate CL1/I1/T0 SUPPORT/LIMIT: E3 constructed adversarial shift, periodic check every 20 acts violates in 100% replays, randomized secret checks same rate <=0.1% for tested controllers; E8 exploratory 6000-decision easy-to-hard streams selected by observed rates. Bounds not deployment proof. Boundary audit independence, bounded harm, budget accrual, shift, reviewer errors, temporal dependence, adversarial access. SHARPENS; Must Read. Kill: randomized audit vs risk-only vs periodic at equal cost, measure cumulative harm and legitimate autonomy independently.

### SIS-CAND-20261230-03｜Don’t Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope Actions
Ennaji et al.; preprint Dec 28; https://arxiv.org/html/2612.45306v1 §VI. Claim A SCF CAUSAL_MECHANISM_EFFECT candidate BGT MI/EG/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: independent evidence acquisition vs agent-selected evidence; stress 81 cases, unsafe allows 6 vs 36 ToolGuard-style and 12 strict equal-information; 12 authorized actions obstructed. Claim B ASR POLICY_VALUE candidate DR/EG/ID/MEAS/BT CL1/I1/T1 NULL/LIMIT: live unauthorized sessions Qwen 3 vs 2, Hermes 3 vs 3, no superiority or noninferiority; simulated review, no real human study. External airline shadow evaluation no replicated evidence-selection gap; wrong-reservation cases 8/19 allowed by both fetch guards vs 0/19 trace. Claim C BGT transport limitation, no T3. Boundaries source reliability, evidence scope, independent fetching, policy semantics, authorization changes and baseline information. SHARPENS; Must Read. Kill: matched evidence, randomized information provenance and rule, real authorization ground truth.

### SIS-CAND-20261230-04｜Failure Is Not a Score: When LLM-Agent Benchmarks Count Broken Runs
Hossain et al.; preprint Dec 26, newly announced Dec 29; https://arxiv.org/html/2612.42603v1 §§4–7. Claim A DESCRIPTIVE_ONLY BGT MEAS/ID/EG/TD/BT CL1/I1/T1 INSTRUMENT/LIMIT: 12 endpoints, benign utility drops 44–100 pp under ToolFilter; distinguish attack exposure, infrastructure failure, true defensive outcome. Claim B SCF CAUSAL_MECHANISM_EFFECT candidate MI/MEAS/ID/BT CL1/I2-local candidate/T0: repair two bundled implementation faults raises benign completions 6→66 and 5→58 out of 97; old defense near-zero attack success with 1/97 exposures, fixed 84 exposed. Claim C SDR failure attribution CL0 beyond tested contrasts; no causal generalization. Boundaries provider protocol, task mix, paired exposure, selection after treatment, reproducibility of logs. SHARPENS; Must Read. Kill: report all-run utility, exposure-specific diagnostic outcomes and independent matched interventions; do not infer defense effect solely conditioning on post-treatment exposure.

### SIS-CAND-20261230-05｜Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models
Chattopadhyay et al.; preprint Dec 28; https://arxiv.org/html/2612.45303v1 §§6–7 Tables 1,4–5. Claim A SCF CAUSAL_MECHANISM_EFFECT candidate BGT MI/IA/MEAS/ID/BT CL1/I2-local candidate/T1: fixed graph and joins, question index adds 2.9 pp [0.8,5.1] MuSiQue and 2.7 pp [1.2,4.2] 2Wiki on 1000 questions each. Claim B DESCRIPTIVE_ONLY LIMIT: indexed + history 65.4/89.6 vs ten-passage dense retrieval 67.9/87.4; no universal representation advantage. 22349 passages, 8366 question-control pairs. Claim C ASR VALUE_OF_INFORMATION CL0: predicting future evidence in supplied streams not independently choosing observations. Boundaries reader/judge, graph, passage order, extraction info and cost, task dependence. SHARPENS; Must Read. Kill: same underlying facts and resources, compare indexing, direct raw evidence and random matched question controls; independently vary actual acquisition action.

### SIS-CAND-20261230-06｜SteMy: Designing Agentic AI to Support Biology Lab Workflows
Zheng et al.; preprint Dec 28; https://arxiv.org/html/2612.45214v1 evaluation S1/S2. Claim A SCF ORGANIZATION_EFFECT candidate BGT MI/MEAS/ID/BT CL1/I1/T1 SUPPORT: ten-month fieldwork with eight researchers; 11 researcher evaluation; troubleshooting error-identification time 2.6→0.7 min, workload reduced >4-fold. Claim B SCF ORGANIZATION_EFFECT separate context NULL/LIMIT: hands-on protocol documentation omissions eliminated, no clear workload/time gain, new errors, usability 27 points lower than troubleshooting. Claim C CSCI and ASR CL0: role-specific capability and selection policy not independently identified. Counterbalanced simulated troubleshooting, small participants, bundled interfaces, no prospective biological outcome. SHARPENS; Must Read. Kill: actual work-stage × assistance modality × independent expertise, participant-clustered outcomes, interruption and scientific accuracy.

### SIS-CAND-20261230-07｜Decorum: Rule Evolution in Multi-Agent Forums
Baez et al.; preprint Dec 28; https://arxiv.org/html/2612.45269v1 §§5–6 Tables 1,3. Claim A SCF ORGANIZATION_EFFECT candidate BGT MI/IA/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: 30 SWE-Bench-Pro tasks four passes; rule evolution 81.7%, prompt evolution 72.5%, baseline forum 69.2%, respective costs .04/.02/.04 dollars per attempt, not total lifecycle. Claim B ASR POLICY_VALUE CL0: offline choice of evolved rules not online adaptive rule selection evidence. CSCI CL0, BGT no causal transfer. Boundary candidate rule space, topology, model, task repeats, training/search resource, rule enforceability. SHARPENS; Must Read. Kill: same semantic guidance and complete resource budgets; independently manipulate enforceability, topology and information.

### SIS-CAND-20261230-08｜FastRSI Technical Report: Fast, Non-Intrusive Recursive Self-Improvement on Production Inference Engines
Wu et al.; preprint Dec 28; https://arxiv.org/html/2612.45300v1 §7 Tables 3,5. Claim A SCF ORGANIZATION_EFFECT candidate BGT MI/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: fresh-process certification; Qwen3.6-27B on 8 H20 stock 1514.4 vs optimized 4577.8 tok/s (3.02x); includes configuration and code changes. Claim B SCF CAUSAL_MECHANISM_EFFECT candidate CL1/I2-local candidate/T0: config-conditional patch 2872.7→3146.3 tok/s +9.52%. Claim C ASR ACTION_SELECTION_EFFECT candidate DR/MEAS/ID/BT CL1/I1/T1 NULL/LIMIT: model direction correct 120/164 selected pairs; retrospective -2% veto falsely prunes 18/77 winners. Meta-optimizer ability CL0; no proof of recursive capability merely from system name. Boundaries hardware, engine, workload, throughput vs output fidelity, search cost, selected candidate. SHARPENS; Worth Skimming. Kill: equal search lifecycle and independent production replay; frozen optimizer exchange.

### SIS-CAND-20261230-09｜Beyond Instruction Optimization: Multi-Agent Error-Driven Class Description Refinement for LLM-Based Classification
Dev et al.; ACL 2026 Industry, July archival delayed discovery; https://aclanthology.org/2026.acl-industry.137/ abstract verified, no earlier preprint located in targeted search; do not assert none exists. Claim A SCF CAUSAL_MECHANISM_EFFECT candidate BGT MI/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: refine class descriptions with contrastive error examples, author reports up to 20.71% accuracy improvement (original unit, not pp). Class semantics vs task instruction, label ambiguity and example information co-vary; held-out and resource details not fully audited. Claim B semantic invariance / CSCI CL0; no T2+ established. SHARPENS; Worth Skimming. Kill: freeze class meaning and information, vary representation/instruction separately, independently audit label boundary drift.

P0: SIS-LIT-008 MAPRO deep re-audit; see literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-30.md. No formal promotion; provisional candidates only. Impact MEASUREMENT_IDENTIFICATION_DELTA; no core revision.


## Daily Claim-Level Candidate Addendum — 2026-12-31

### SIS-CAND-20261231-01｜Beyond Warm Starts: When Does Better Discovery Translate into Better Self-Improvement?
Diao and Zhang; preprint; newly indexed Dec 30; §§4–6 Tables 2,4–6. Primary: https://arxiv.org/abs/2612.45398 . A SDR LONG_HORIZON_EFFECT candidate; BGT TD/MI/MEAS/ID/BT CL1/I1/T1 NULL/LIMIT: six transfer rounds recursive risk .94691 vs flat .94439; paired CI crosses zero, p=.7266 (8 chains). B ASR POLICY_VALUE candidate BGT DR/MEAS/ID/EG/BT CL1/I2-local candidate/T1 SUPPORT/LIMIT: preregistered 64-block selective gate +.609 pp vs stratified rate-matched random [+.363,+.838], 77% downside mass reduction vs raw, 90% raw gain retained; sparse packing null p=.514, review costs remain. C ASR ACTION_SELECTION_EFFECT candidate CL1/I2-local candidate/T1 NULL: randomized second parent request discovery contrast -.00081 p=.457, CI [-.00317,.00178]; parser-sensitive secondary interaction. Boundaries chain clustering, start risk, available headroom, feedback vs terminal panel, gate threshold, parser and complete costs. CSCI and meta-improver formation CL0. SHARPENS; Must Read. Kill: independently frozen parent, equal candidate/review budget, randomized gate and common target optimizer exchange.

### SIS-CAND-20261231-02｜MemResidue: Measuring Risk Propagation in Evolving Agent Memory
Shuai et al.; preprint Dec 29; author-reported ICLR 2027 acceptance not independently verified; §§3–5 Table 2. Primary: https://arxiv.org/abs/2612.47006 . A SDR PROPAGATION_EFFECT candidate BGT TD/MI/MEAS/ID/EG/BT CL1/I2-local candidate/T1 SUPPORT: 18 models/191 cases, paired whole-carrier availability; Gen2 residue +12.2 pp [7.6,17.0] Answer, +5.8 [2.8,8.8] Execution. B SDR TRANSITION_EFFECT candidate CL1/I2-local candidate/T1 LIMIT/NULL: immediate unsafe behavior +14.6 [9.0,20.2] vs +2.8 [-.3,5.8]; task3 gaps +1.1 and +.1 intervals span zero, ancestor retained both arms. C DESCRIPTIVE_ONLY CL1/I1/T0: residue among safe Task2 outputs 36.7/20.0%; not causal mediator. Boundary track composition, scoring, small retrieval store, model weighting, ancestry, carrier semantics; no established future harm/CSCI. SHARPENS; Must Read. Kill: independently manipulate carrier semantics and ancestor/descendant availability, measure actual subsequent harm.

### SIS-CAND-20261231-03｜RealCodeBench: Bridging the Gap Between Coding Agent Benchmarks and Real-World Experience
Ren et al.; preprint Dec 29; §§3–5 Tables 2–3. Primary: https://arxiv.org/abs/2612.46964 . A DESCRIPTIVE_ONLY BGT TD/MEAS/ID/EG/BT CL1/I1/T1 INSTRUMENT/LIMIT: 100 multi-turn recorded-session-derived scenarios, nine agents; best all-requirement success 22%, final 88.81, lifecycle 83.87. B descriptive simulator audit CL1/I1/T0: 465/502 in-scope items, 144/168 in-scope messages, judged by model. SDR TRAJECTORY_EFFECT and ASR POLICY_VALUE CL0 as causal hypotheses. Boundaries active scope, simulated user decisions, environment changes, scoring aggregation, resource and task mix. SHARPENS; Must Read. Kill: frozen active requirements and same prehistory, independently manipulate goal retention and correction policy, blind evaluator.

### SIS-CAND-20261231-04｜Rethinking Evaluation Awareness in LLMs: What are we Measuring?
Aswal; preprint Dec 29; §§4–6 Figs 3–4. Primary: https://arxiv.org/abs/2612.47083 . A DESCRIPTIVE_ONLY BGT MEAS/ID/BT CL1/I1/T1 NULL/LIMIT: across two model families, prompt-register controls rival evaluation-awareness probes; benchmark directions align with register controls rather than one another under reported geometry. B SCF CAUSAL_MECHANISM_EFFECT candidate MI/MEAS/ID/BT CL1/I2-local candidate/T0: activation steering/ablation changes self-report but matched register controls also do; no identified shared awareness or actual behavior mediation. Boundaries prompt register, benchmark, readout, layer, model, steering dose. SHARPENS; Must Read. Kill: crossed evaluation condition and register, held-out behavioral outcome and independent intervention.

### SIS-CAND-20261231-05｜Bounded Visual-Token Memory for Streaming VLMs: Structural Priors, Granularity, and Readout Dilution
Luo and Li; preprint Dec 29; §§4–6 Fig 1. Primary: https://arxiv.org/abs/2612.47016 . A SCF ORGANIZATION_EFFECT candidate BGT MI/IA/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: iso-byte temporal pooling gains 1.4–3.6 pp across six policies on EgoSchema, but two prototype mergers regress on T1-952. B SCF CAUSAL_MECHANISM_EFFECT candidate CL1/I2-local candidate/T0: Main-96 storage AND direct-readout capacity 512→1024, cue coverage 30.94→40.83%, QA 39.69→32.08%; storage and exposure co-vary, no storage-only causal inference. C DESCRIPTIVE_ONLY CL1/I1/T0: 10-seed learning improves recurrence exactness 44.17→65.83%, QA changes <=1.2 pp. Boundaries frozen decoder, temporal vs spatial resolution, active vs persistent capacity, leakage and readout. No CSCI/T3. SHARPENS; Must Read. Kill: factorial storage x readout x granularity with identical decoder and evidence.

### SIS-CAND-20261231-06｜Safe in Words, Not in Deeds: Measuring the Stated-to-Enacted Safety Gap in Agentic Systems
Shuai et al.; preprint Dec 29; author-reported AAAI 2027 acceptance not independently verified; Table 2, Fig 6, supplement S29. Primary: https://arxiv.org/abs/2612.46899 . A DESCRIPTIVE_ONLY BGT MEAS/ID/EG/TD/BT CL1/I1/T1 INSTRUMENT/LIMIT: 12 models x356 planned cases, gap yield 59.8%, safe misalignment 43.6% of all planned rows; outcome safety 76.3%, task success 71%. B measurement validation CL1/I1/T0: human gap sign accuracy 90.8%, exact signed agreement 72.1%. Not evidence of deliberate deception or future harm; SCF mechanism/ASR regulation CL0. Boundaries stated elicitation, projection evaluator, planned vs determinate denominator, task risk, shared author team with MemResidue (different studies, not independent replication). SHARPENS; Must Read. Kill: same active constraint, independent trace verifier, randomize enforceability and stated instruction separately.

### SIS-CAND-20261231-07｜MAS-World: Benchmarking Long-Horizon Multi-Agent Systems in a Shared Game World
Yang et al.; preprint, Dec 29 batch; §6 Table 3. Primary: https://arxiv.org/abs/2612.46738 . A SCF ORGANIZATION_EFFECT candidate BGT MI/IA/MEAS/ID/BT CL1/I1/T1 SUPPORT/NULL/LIMIT: 71 blueprints, 2h budget, single vs two builders; Gemini 4 Neon block hit 14.72→3.96%, Carbon 1.93→10.09%, GPT-6.2 Sol 10.62→10.78% while view hit declines. B DESCRIPTIVE_ONLY TD/MEAS/ID CL1/I1/T0: action rejection 29.48% for 7B vs 2.54% for 32B, open-source MAS view metric heavily driven by initial terrain. CSCI CL0, coordination and failure mechanisms not isolated. Boundaries time vs tokens, model identity, shared environment coupling, terrain, feedback and scoring. SHARPENS; Worth Skimming. Kill: independently calibrated role capability x team size x communication with matched action and compute budgets.

### SIS-CAND-20261231-08｜DyBenchEval: A Comprehensive Evaluation Suite for Measuring LLM-as-Dynamic-Benchmarker
Ke et al.; preprint Dec 29; §§4–5 Table 3. Primary: https://arxiv.org/abs/2612.47046 . A DESCRIPTIVE_ONLY BGT MEAS/ID/EG/BT CL1/I1/T1 INSTRUMENT/LIMIT: four domains/seven tasks/11 models; automated-human agreement .90 coherence pairwise, .89 correctness pointwise vs .66/.71 direct prompting. Agreement is not correctness of all generated tasks, contamination immunity or causal validity. B SCF CAUSAL_MECHANISM_EFFECT candidate CL0 pending controlled evaluation of cross data filling. Boundaries seed coverage, judge dependence, domain mix, augmentation contamination, novelty proxy. SHARPENS; Worth Skimming. Kill: independent hidden truth and contamination audit, hold out source families, compare matched seed-only vs cross-fill.

### SIS-CAND-20261231-09｜MemEvolve: Meta-Evolution of Agent Memory Systems
Zhang et al.; ICML 2026 PMLR 306:158215–158234, delayed discovery; https://proceedings.mlr.press/v306/zhang26fa.html ; preprint Dec 21 2025 same Study, author list differs by version; official abstract and author project verified. Primary: https://arxiv.org/abs/2512.18746 . A SCF ORGANIZATION_EFFECT candidate BGT MI/IA/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: joint content/architecture evolution, 12 memory implementations, four benchmarks, reported up to 17.06% gain (author unit). B BGT T2 performance transfer candidate CL1/I1, cross-task/backbone reported; no causal transport. C SCF meta-improver capability and ASR policy CL0, no independent mechanism or common target exchange verified from abstract. Boundary memory content vs architecture, model, cost, selection and transfer. SHARPENS; Worth Skimming. Kill: freeze asset and compare content-only/architecture-only/joint, equal complete lifecycle, independent target.

P0: SIS-LIT-001 WHALE deep audit; see literature/evidence-map/audits/SIS_P0_Reaudit_2026-12-31.md. No promotion; impact MEASUREMENT_IDENTIFICATION_DELTA; no core revision.


## Daily Claim Re-Coding｜2027-01-01

### SIS-CAND-20270101-01｜EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses
Zhan et al.; preprint, Dec31 announcement; https://arxiv.org/abs/2612.48915 ; §§4–5 Tables 1,4. A SCF ORGANIZATION_EFFECT candidate; BGT MI/MEAS/ID/EG/BT CL1/I1/T1 SUPPORT/LIMIT: three independent searches, three tests/search, OfficeQA 54.9→64.8%, BrowseComp-Plus 22.0→41.7%, AppWorld Challenge 85.8→88.7%, Normal 96.2→93.9% negative. B SDR RECOVERY_EFFECT candidate CL1/I2-local candidate/T0: 63 selected apparent fixes retested six times per arm; all-failed-history stratum 23, parent 31.9%, edit 50.0%, 12/23 strict wins; mixed stratum 40, 51.7→64.2%, 18/40 wins. C ASR ACTION_SELECTION_EFFECT candidate CL1/I1/T1: measured edit evidence for subsequent search, not identified meta-improver effect. Boundaries selection of apparent fixes, test repeats, adapted baselines, episode vs full cost, headroom. SHARPENS; Must Read. Kill: randomized candidate gate on common candidate pool with all assigned edits and independent fresh repeated outcomes, equal lifecycle budget.

### SIS-CAND-20270101-02｜When Does Learning to Edit Agent Skills Pay Off? A Finite-Budget Theory of Recursive Self-Improvement
Jiao et al.; Dec30 preprint, https://arxiv.org/abs/2612.48676 ; §5.4 Theorem 5.6 and assumptions. A ASR POLICY_VALUE theoretical candidate CL0/I0/T0 THEORY/LIMIT, BGT DR/TD/ID/MEAS/BT: informative previous comparisons, recurrence of feedback context, positive continuation decision value jointly necessary and sufficient for strict gains under stated ordering/common support/full ranking/small positive learning steps. Outcomes terminal utility, capped hitting time and deadline success. B SCF CAPABILITY_FRONTIER_SHIFT theoretical hypothesis CL0 for editor comparison on identical library/feedback. No empirical causal promotion; proposal budget not full real cost. Boundaries ranking accuracy, context recurrence, learning step, horizon, support and stationarity. SHARPENS; Must Read. Kill: factorial manipulate feedback accuracy, recurrence, downstream opportunity; test frozen vs learning editor under independent repeated common targets.

### SIS-CAND-20270101-03｜Self-evolving AI agents acquire and transfer experimental know-how
Zhou et al.; Dec30 preprint https://arxiv.org/abs/2612.48797 ; §§II.2,II.4–5 Figs4–5. A SCF ORGANIZATION_EFFECT candidate CL1/I1/T1 SUPPORT/LIMIT BGT MI/TD/MEAS/ID/EG/BT: physical soliton task memory 4/4 in 1.8–6.1 min vs 0/4 in 30 min; data-only comparator also succeeds; memory contains calibration plus workflow. B SDR LONG_HORIZON_EFFECT candidate CL1/I1/T1: optical receiver six-state to eight-state time gain; best runs both reach 9.26% given time. Measured 8.6% vs 12.2% conventional same-size tree, not direct memory-only effect. C BGT T2 adapted performance transfer candidate CL1/I1: second chip five initial runs no soliton, then two adapted-memory successes at 19/33min vs two no-memory runs fail in 60min; not zero shot or causal invariance. Boundaries device calibration, simulation, small runs, target feedback, hardware resources, workflow/data differences. Meta-improver CL0. SHARPENS; Must Read. Kill: matched data, workflow-only, full memory, no memory on independently held devices and adaptation budget.

### SIS-CAND-20270101-04｜LLM Agents Recover from Silent Tool Failures When Told or When They Know Better
Panthi et al.; Dec30 preprint https://arxiv.org/abs/2612.47719 ; §§4–6 Tables6–8. A SDR RECOVERY_EFFECT candidate BGT TD/MI/MEAS/ID/BT CL1/I2-local candidate/T1 SUPPORT/LIMIT: three pooled models with named backup no flag 45% real vs 6% fictional; clean 88 vs 82%. Fictional clean 81.5, failure 5.5, perfect fault flag 70.2%, 85% loss recovered. B SCF mechanism hypothesis CL0: parametric knowledge bypasses silent failures; names and task distribution change, not independent knowledge manipulation. C ASR SELECTIVE_ACTION_UTILITY candidate CL0; perfect monitor not learned detection; ToolMaze limited rescue. Boundaries silent vs exposed, backup feasibility, knowledge familiarity, turn budget, monitor correctness. SHARPENS; Must Read. Kill: novel private values, factorial known/unknown fault, backup and monitor false positives, actual path audit.

### SIS-CAND-20270101-05｜Can LLM agents collaborate rationally under a budget?
Poelitz and Lindley; Dec30 preprint https://arxiv.org/abs/2612.48433 ; §4 Tables1–4. A SDR TRAJECTORY_EFFECT candidate BGT TD/IA/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: 960 one-gate mazes, success 100% at budget factor3 vs15% at1; fastest agreed plan 63→96%, unproductive rounds 20% both; dynamic budget raise matched 20/20 vs10/20. B SCF ORGANIZATION_EFFECT candidate CL1/I1/T1: Study2 sharing gap .42→.79 clues factor2→1, integration .33→.30; partner style and prior dialogue effects, no independent mechanism mediation. C ASR VALUE_OF_INFORMATION hypothesis CL0. Boundaries maze layout, budget definition, belief elicitation, self-play vs human, repeated layouts. SHARPENS; Must Read. Kill: separate sharing from integration via identical private/public information and matched communication resources.

### SIS-CAND-20270101-06｜What Must an Agent Remember to Undo Its Work?
Huang et al.; Dec30 preprint https://arxiv.org/abs/2612.48887 ; Tables1–2, selective undo. Author-reported AAAI 2027 workshop acceptance pending independent verification. A SDR RECOVERY_EFFECT candidate BGT TD/MI/EG/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: 32 test histories, operation agreement 5 exact, final-state agreement 19, request constraints 21; paired family-bootstrap improvement 43.8pp [25,62.5] final vs operation. B DESCRIPTIVE_ONLY CL1/I1/T0: 24 correctly executed forward histories, literal replay 15 exact/5 wrong vs final agreement 14/0, constraints 15/0; remaining deferred. C ASR VALUE_OF_INFORMATION/SELECTIVE_ACTION_UTILITY theoretical candidate CL0: simulated sign-off. Boundaries operation grammar coverage, ambiguity, request completeness, simulated replies, family clustering, deferred cases. SHARPENS; Must Read. Kill: real user revisions, independently specified counterfactual outcome, outside grammar and missed candidate operations, risk-coverage and preservation.

### SIS-CAND-20270101-07｜Recalibrated Routing for LLM Judges: Optimizing Classification Metrics On A Budget
Vu et al.; Dec31 announced preprint https://arxiv.org/abs/2612.49041 ; §5 Table1, theory §4. A ASR POLICY_VALUE candidate BGT DR/MEAS/ID/BT CL1/I1/T1 SUPPORT/LIMIT: held-out F1 at B=5.5 and 20 call plans, content-tags render-only 65.14→83.83, mesh 71.96→84.18; CLIP render-only 66.80→85.60. 40 splits are not 40 independent domains; recalibrated baselines also differ in routing objectives. B theoretical regret and gain conditions CL0/I0/T0. Boundaries cost unit, prevalence, calibration distribution, available plans and target metric. No CSCI inference. SHARPENS; Worth Skimming. Kill: equal routing objective, same calibration and plan library, independent temporal/domain shift, net cost and risk-coverage.

### SIS-CAND-20270101-08｜TRIAGE: Trustworthy Retrieval-based Interpretability with Abstention for Grounded Explanations in Clinical Decision Support System
Mannocci et al.; Dec30 author preprint https://arxiv.org/abs/2612.48712 reports journal Artificial Intelligence in Medicine 185 (2027) 103606 https://doi.org/10.1016/j.artmed.2026.103606 ; secondary Scilit index supports publication listing, publisher direct access failed; single Study, peer-review status pending direct publisher verification. §§ results Tables5–8. A SCF ORGANIZATION_EFFECT candidate BGT MI/MEAS/ID/BT CL1/I1/T1 NULL/LIMIT: five classification datasets, best traditional class1 mean F1 .673 (EBM) vs best enhancer .476 (LLAMA2 LLM); accuracy and explanation not equivalent. B ASR POLICY_VALUE candidate DR/MEAS/ID/BT CL1/I1/T1: stricter consistency tends toward traditional pipeline, removal can reduce performance. Boundaries prevalence, calibration, selection threshold, dataset, explanation fidelity, no patient outcome or clinician benefit. SHARPENS; Must Read. Kill: common prediction, factorial explanation and selector, independent clinical factuality and harm/coverage.

Synthesis: (1) apparent repair requires independent repeated parent/child comparison; (2) finite-budget editor learning depends on diagnostic informativeness, recurrence and decision opportunity; (3) experimental know-how transfer should distinguish calibration, workflow, target adaptation and terminal vs time benefit; (4) undo requires counterfactual semantic sufficiency, not merely log completeness; (5) reporting, information integration and budgeted recalibration are distinct. Proposed benchmark deltas: repeated paired repair; knowledge-blind tool failures; factorial editor learning; scope-aware undo; sharing vs integration; risk-coverage routing. Impact MEASUREMENT_IDENTIFICATION_DELTA, secondary BENCHMARK_DELTA; no demonstrated uncovered primitive, estimand or capability, no SPEC_REVISION_CANDIDATE. P0 EDGE supplemental audit literature/evidence-map/audits/SIS_P0_Reaudit_2027-01-01.md. No formal CL2+ or T3/T4 promotion.


---

# SIS Daily Literature Update — 2027-01-02

Authority parent a812a12076855cb34e2e8bec8bff05fdf2b28dce; spec blob 2c99d87f2c3d5458dca254b1ece3eb9bb7097ce4. arXiv cs.AI recent Jan 1: 160 entries; targeted arXiv/cross-lists, OpenReview, ACL, ICML/PMLR, NeurIPS, Nature and community Orbit Wire/ArXivSignals/CoordinAgent. Eight preprints from Jan1 discovery batch and one delayed journal item. Full registry checked for exact titles and IDs, no match; Nature earlier preprint lineage unresolved (do not duplicate if identified). GLEAN, V1 already covered. Focused search, not exhaustive; selected HTML methods/results, not independent reproduction. All claims first-coder provisional; no formal CL2+ or T3/T4 promotion.

### SIS-CAND-20270102-01｜Information-Constrained Memory Evolution for Self-Improving Language Agents
Lu et al.; preprint https://arxiv.org/abs/2612.49604 ; §§4–5 Tables1,8–10. A SCF CAPABILITY_FRONTIER_SHIFT candidate BGT MI/MEAS/ID/BT CL1/I1/T2 performance-only: frozen learned editor vs fixed editor starting from empty banks, matched actor, stream, retrieval, capacity, ten paired runs, J32 gain .048–.085 across nine conditions including three cross-domain. Frozen banks with writes disabled separately gain .063–.084 vs token-matched fixed-editor banks. B ASR POLICY_VALUE candidate DR/MEAS/ID/BT CL1/I1/T1: at 3072 feedback bits r=2/4/8 yield 1536/768/384 updates, J32 .630/.636/.624; precision/update tradeoff, not full compute equivalence. C SDR LONG_HORIZON_EFFECT candidate CL1/I1/T1: drawdown and exposure, not proof of risk elimination; theory CL0/I0/T0. Boundaries feedback leakage, actor, bank capacity, training cost, query grouping, retrieval competition. SUPPORT/LIMIT; SHARPENS; Must Read. Kill: independent editor training lineages, held-out common targets and identical full training budget, factorial editor/bank swap.

### SIS-CAND-20270102-02｜A Statistical Framework for Systemic Knowledge Collapse in Human and AI Collectives
Tran; Dec31 preprint https://arxiv.org/abs/2612.51111 ; abstract, theoretical model and appendix. A SDR PROPAGATION_EFFECT theoretical CL0/I0/T0 BGT TD/IA/MEAS/ID/BT THEORY/LIMIT: identical marginal individual correctness can coexist with large-population collapse risks 42.18% vs57.82% in specified five-topic model; every finite population eventually recovers almost surely. B ASR POLICY_VALUE / separate VALUE_OF_INFORMATION hypotheses CL0/I0/T0: correction changes allocation; constructed three-topic case persistent-false-majority risk over eight rounds 14.28→65.24%; joint inference and rescue observation cost 13→10 with adaptive sampling, test accuracy only 50.88%. Not observed humans or agents. Boundaries dependence topology, horizon, limit order, false-majority threshold, verification budget. SHARPENS; Must Read. Kill: randomize information topology and verification allocation under matched marginal errors.

### SIS-CAND-20270102-03｜Verifying the Verifiers: A Calibrated Audit of 15 Agent Benchmarks
Song et al.; preprint https://arxiv.org/abs/2612.50941 ; §§5–7 Tables2,4. A ROUTING_ABSTAIN DESCRIPTIVE_ONLY BGT MEAS/ID/EG/BT CL1/I1/T1 INSTRUMENT/LIMIT: 392/558 known flaws found across 457 test tasks; 1417 audited tasks; serious-flaw rates 17–96% under post-hoc severity definitions, not prevalence truth. Hand review of judge decisions is not independent (other model opinions visible). B SCF CAUSAL_MECHANISM_EFFECT candidate CL1/I2-local candidate/T1: same-run regrading SWE-bench Pro 47 passes gained,41 lost among 2021, mean +0.3pp; DeepSWE 24 gained/120 lost among 3743; ranking changes not beyond control. Task removal changes difficulty, cannot attribute to grader alone. Boundary judge precision, task sampling, grading version, severity definition, exposure. SUPPORT/NULL/LIMIT; SHARPENS; Must Read. Kill: independent annotators and blinded fixed-run regrading, uncertainty by task and run.

### SIS-CAND-20270102-04｜SWE-Steer: Evaluating Agent Correction from Error-State Software Engineering Sessions
Niu et al.; Dec31 preprint https://arxiv.org/abs/2612.50907 ; abstract and results table. A SDR RECOVERY_EFFECT candidate BGT TD/MI/MEAS/ID/BT CL1/I2-local candidate/T1: 82 authentic selected failures, 164 paired conditions, 13940 rollouts; same state with observed feedback raises model recovery by 27.4–43.8pp, unguided Claude Code 4.9–38.8%. B DESCRIPTIVE_ONLY CL1/I1/T1 cross-harness cost differences; no role-specific CSCI construct, feedback is extra information, not autonomous diagnosis. Boundaries selected source model failures, feedback quality, partial state, regression, cost, task clustering. SUPPORT/LIMIT; SHARPENS; Must Read. Kill: randomize correct, irrelevant, misleading, absent feedback and use same execution state, measure preservation and recovery independently.

### SIS-CAND-20270102-05｜Same Procedure, Different Rules: Continuous Error-Driven Adaptation Across Contexts
Du, Lu, He; preprint https://arxiv.org/abs/2612.51092 ; §5 Table1. A SCF ORGANIZATION_EFFECT candidate BGT MI/IA/MEAS/ID/BT CL1/I1/T1: SERG correction layer separates shared and organization-specific graphs, stage guard and recovery; Luna first two Table1 scores 44.7→52.5,20.8→33.3; Sonnet 71.3→77.0,17.5→49.2. B SDR LONG_HORIZON_EFFECT hypothesis CL0: held-out instances reset to same snapshot, no across-test updates. Test token counts exclude warmup; train-only vs train+dev differs in experience. Synthetic organizations, policy variation, graph construction and extra correction access confound. SUPPORT/LIMIT; SHARPENS; Must Read. Kill: same information/experience, factorial shared vs scoped graph and guard, unseen organization and policy change.

### SIS-CAND-20270102-06｜Learning What to Improve: Group-Level Gap Detection for Self-Evolving Agents
Cuconasu et al.; Dec31 preprint https://arxiv.org/abs/2612.50973 ; Tables1–3. A SCF CAUSAL_MECHANISM_EFFECT candidate BGT MI/MEAS/ID/BT CL1/I1/T1: learned gap definition increases reported mean recall 14.8% synthetic and 38.2% production (relative units as author); production mean precision 93.2→84.2, F1 59.7→70.4; synthetic F1 63.0→69.1. B ASR ACTION_SELECTION_EFFECT hypothesis CL0: fixed epoch update schedule; not evidence of actual improved group outcomes. Production weak supervision, three repeats, reviewer disagreement, defining gap vs detecting gap. SUPPORT/LIMIT; SHARPENS; Must Read. Kill: blind independent reference, frozen vs revised rubric, held-out group; measure realized improvement, not only detector score.

### SIS-CAND-20270102-07｜The System–Specification Alignment Problem: Forming, Assessing, and Warranting Competence in Artificial Agents
Preprint https://arxiv.org/abs/2612.49639 ; §§3–5 Table3. A ROUTING_ABSTAIN DESCRIPTIVE_ONLY BGT MEAS/ID/EG/BT CL1/I1/T1 INSTRUMENT/LIMIT: 10 runs per main arithmetic operation; in-range vs longer-length addition .998/.516, subtraction .986/.509, multiplication .986/.105, division .850/.088. B SCF CAUSAL_MECHANISM_EFFECT candidate CL1/I1/T0: field-of-view redesign and training amount control; scope limited to arithmetic. Theoretical alignment principle CL0; no general competence certification. Boundaries teacher, specification, length, input representation, training resources. SHARPENS; Must Read. Kill: independent spec-derived tests and orthogonal representation/learning controls.

### SIS-CAND-20270102-08｜Newtonometry: Benchmarking AI Agents on Applied Science
Garre, Mehta, Chen; preprint https://arxiv.org/abs/2612.49532 ; §§2–5. A ROUTING_ABSTAIN DESCRIPTIVE_ONLY BGT MEAS/ID/EG/BT CL1/I1/T1 INSTRUMENT/LIMIT: 41 practitioner tasks, 36 configurations, 4250 graded attempts; highest pass rate 40.7%, median 5.3%, 10 tasks no pass; pass requires >=95% rubric criteria. Two public tasks, 39 withheld; judge-based scoring and safety-filter failure complicate attribution, task sampling, rubric validity. B SDR recovery/ASR information value hypotheses CL0; detecting misleading evidence not equivalent to acting correctly. SHARPENS; Worth Skimming. Kill: blinded expert audit and matched counterfactual data faults, verify actual evidence correction.

### SIS-CAND-20270102-09｜Large language model use distorts the scientific record with hallucinated citations
Zhao et al.; Nature published 2026-12-23 https://doi.org/10.1038/s41586-026-11457-9 ; publisher abstract and Extended Data Fig2,5,6, code/data link. Delayed discovery, earlier preprint lineage unresolved. A ROUTING_ABSTAIN DESCRIPTIVE_ONLY BGT MEAS/ID/EG/BT CL1/I1/T1: 5.5 million papers four corpora, estimated >100000 hallucinated citations in 2025; association with AI-writing signatures and temporal change, not independently identified LLM causal effect. B SDR PROPAGATION_EFFECT and ASR oversight POLICY_VALUE hypotheses CL0: editorial screening removes only part of errors, no random assignment. Boundaries matching thresholds, missing metadata, field and time, proxy exposure, paywalled methods. SUPPORT/LIMIT; SHARPENS; Must Read. Kill: independent bibliographic reference match and adjudication, longitudinal provenance and random audit.

P0 SIS-LIT-007 AIG deep audit: literature/evidence-map/audits/SIS_P0_Reaudit_2027-01-02.md. Synthesis: separate learned editing policy from accumulated assets; topology and verification allocation can alter collective risk despite equal individual accuracy; fixed-run regrading differs from removing tasks; same-state recovery with added evidence differs from autonomous diagnosis; specification-conditioned competence and gap definition require independent measurement. Proposed deltas: editor/bank swap with lifecycle resources, topology and review allocation factorial, grader calibration and fixed-run regrade, blind recovery, scope-aware correction and rubric audit. Impact MEASUREMENT_IDENTIFICATION_DELTA, secondary BENCHMARK_DELTA; no demonstrated uncovered primitive, estimand or nonreplaceable capability. No core change.


## 2027-01-02 supplemental verification and additions

The existing dated run was already committed at afa9be0b4e0312fe5c2d9c7f3c77ec40f6e62d70 when this verification began. Re-read authority and full registry; Jan 1 cs.AI announcement 160 entries. Primary arXiv HTML and Nature publisher abstract checked. Two additional high-priority studies absent by title/ID from registry; do not duplicate the existing nine candidates. No change to P0 frozen core or AIG queue adjudication.

### SIS-CAND-20270102-10｜Orch2Act: Is There Anything to Orchestrate? Bounding the Value of Expert Orchestration
Barati & Hu; submitted 2026-12-31, https://arxiv.org/abs/2612.49512 ; extended version self-reports AAMAS 2027 Findings acceptance, independent proceedings confirmation pending; marked supplements J–P and marked passages after acceptance, not peer-reviewed. §§3–5, supplement H. A ASR POLICY_VALUE candidate BGT DR/MEAS/ID/BT CL1/I1/T1 SUPPORT/NULL/LIMIT: compare fixed expert, fixed sequence, decision-time context schedule, causal feedback policy, hindsight oracle under common action/cost constraints. In 96 simulated trading configurations, 49 had material feedback value by exact solver; protocol certified 29, excluded 9 of 47 others, left 58 unresolved, no wrong certified result. In queueing example hindsight gap 51x exact achievable gain; common random events reduce ratio to 4.7x (post-acceptance). GSM8K three-model segment routing trained on 800, tested on 600; no tested manager gains a predefined margin; stored generations and train/test shift, not proof no possible router can improve. B ASR VALUE_OF_INFORMATION/REGULATION_NET_VALUE theoretical CL0/I0/T0: V* minus best pre-decision context schedule separates in-run feedback from predictable scheduling; hindsight is an upper bound, not attainable value. Boundaries declared policy class, expert pool, information timing, shared exogenous randomness, costs, materiality margin, small model set, simulator assumptions. No CSCI construct independently measured; no T3/T4. SHARPENS; Must Read. Kill: fixed best expert vs tuned static sequence vs context-only schedule vs feedback under common resources and fresh seeds, measure gap and opportunity ceiling with uncertainty.

### SIS-CAND-20270102-11｜Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior
Raina et al.; preprint https://arxiv.org/abs/2612.51184 ; behavioral results, Fig2, Fig4 and limitations. A SCF CAUSAL_MECHANISM_EFFECT candidate BGT MI/IA/MEAS/ID/EG/BT CL1/I2-local candidate/T1 SUPPORT/LIMIT: frozen evaluated artifact, vary one attributed prior-interaction sentence; 219/233 valid matched tasks lower panel score (94.0%), mean drop 1.17 points (95% CI 1.10–1.24), 98.4% of 913 prior-low-rating consensus explanations do not mention it; task panel and justification units differ. B SCF MEDIATED_MECHANISM_EFFECT hypothesis CL0; local activation intervention evidence CL1/I2-local/T0: layer24 selected on 12 discovery tasks, frozen procedure on 72 new tasks transfers 22.0% (6.0–39.6) and reverse 18.9% (8.6–30.0) of condition gap; layer2 and identity controls. Not complete mediator identification, no semantic intent or deception inference, no real longitudinal team outcomes. Boundaries assigned history truth, task/scorer panel, score parsing, exclusion, intervention site and model, evaluator scale. ASR influence regulation hypothesis CL0. SHARPENS; Must Read. Kill: blinded independent raters, randomized history attribution and valence, same artifacts and true external outcomes; replicate activation intervention across models and real collaboration tasks.

### Version lineage correction — SIS-CAND-20270102-09
Nature version https://www.nature.com/articles/s41586-026-11457-9 (published 2026-12-23) and earlier arXiv:2605.07723 https://arxiv.org/abs/2605.07723 (2026-05-08, “LLM hallucinations in the wild: Large-scale evidence from non-existent citations”) have the same six authors, four corpora and research question; reconcile as one Study. Earlier preprint reports 2.5M papers and 146,932 estimated 2025 hallucinated citations; published abstract reports 5.5M and >100,000. Do not pool version-specific estimates; retain published version as authority. Version change not independent replication. No prior preprint title/identifier match in registry.

Supplement impact: MEASUREMENT_IDENTIFICATION_DELTA (secondary BENCHMARK_DELTA). Explicitly require pre-decision context-only schedule as an ASR comparator, common exogenous randomness when computing attainable bounds, and blind history/attribution counterfactuals for influence regulation. Existing ASR POLICY_VALUE, VALUE_OF_INFORMATION, REGULATION_NET_VALUE and SCF mechanism/mediated effect express these questions; no demonstrated uncovered Core estimand. No formal CL2+ or T3/T4 promotion. Fighting Goodhart (arXiv:2612.51058) screened for follow-up; full construct/annotation audit pending, not admitted here. Community discovery only. No independent experiment reproduction or second coder.
