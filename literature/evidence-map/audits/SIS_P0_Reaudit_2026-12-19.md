# SIS P0 Deep Claim-Level Re-Audit — 2026-12-19

Base 55e07d48609644d32177a38906785dfc1b588f63. First coder only; prior 2026-11-02 audit preserved.
## SIS-LIT-077 Chronicle: Cut-Point Replay for Regression Testing of LLM Agents
Chawla & Koul, REALM 2026 Oct 29, pp.1026–1031, same lineage as arXiv:2609.20625; source https://aclanthology.org/2026.realm-1.71/pdf (canonical PDF https://aclanthology.org/2026.realm-1.71.pdf). Checked §5, Limitations and Table 2 pp.1029–1030 including page images. arXiv HTML inaccessible. Prior audit already recognized workshop identity; no new Study.

| Claim | Anchor and observation | Routing / capability | Provisional decision |
|---|---|---|---|
| 077-C1 | §5 Table 2: full replay 20 repetitions no divergences, no live provider calls, model boundaries deterministic stubs | DESCRIPTIVE_ONLY/BGT; TD/EG/MEAS/ID; REPLAY_ENVELOPE_DETERMINISM_CONFORMANCE | CL0 implementation + CL1 observation I1/T0; refine route, not natural stochastic trajectory recovery |
| 077-C2a | Table 2: both cut-point and full-stub detect unguarded 6/6; cut-point accepts fix+benign edit 6/6 vs full-stub 0/6; tolerates 30/30 rewordings | SCF CAUSAL_MECHANISM_EFFECT candidate BGT; TD/MI/MEAS/ID/EG; CUT_POINT_REGRESSION_DETECTION | CL1/I2-local candidate/T0 SUPPORT/LIMIT, fixture-specific |
| 077-C2b | §5 mutation study: 51/192 mutants killed vs 0/192; 51/82 behavior-changing mutants; 110 cannot be killed on recorded input, 31 survivors change output fields outside assertion but block unsafe action | DESCRIPTIVE_ONLY BGT; MEAS/ID/TD; ASSERTION_SCOPED_MUTATION_COVERAGE | CL1/I1/T0, boundary/negative coverage. Not general causal recovery rate |
| 077-C3 | §5 latency: 23 microseconds in-memory per crossing; real Qwen mean on/off 3136/3045 ms, difference +91 ms CI −59 to +241 | DESCRIPTIVE_ONLY cost; MEAS/BT; RECORDING_OVERHEAD; ASR REGULATION_NET_VALUE hypothesis | CL1/I1/T0; actual deployment net utility CL0 |

Boundary: six jointly designed three-step fixtures, simulated model calls, no concurrency/retries/loops, count-preserving reorder not detected, interface snapshot omits side effects, judge not reliability-tested, input and assertion coverage. Distinguish intervention on test mechanism vs live recovery and distinguish all mutants, behavior-changing mutants and safety-violating mutants. Prior C2 split; C1 and C3 refined to descriptive; old CL2 study label retained as historical metadata, final adjudication unchanged. Kill: independently sampled real incidents with nondeterministic providers, reset external state and validate side effects; compare full-stub/partial/live replay, multiple inputs and fault injection, matched cost, independent Gold. No final promotion, no T3/T4, no second coder.
