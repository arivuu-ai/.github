# .github

# Arivuu AI — Deterministic & Physics-Grounded AI Systems

**Independent R&D lab of [Vikram Sivakumar, PhD](https://linkedin.com/in/viksivakumar)** (MIT PhD · Ex-Intel, Enphase · Author of *Vision Language AI*).

Frontier models have made generating plausible code and prototypes cheap—shifting the real engineering bottleneck to **unattended execution, physical correctness, and deterministic verification**. The repositories here explore a single architectural principle across semiconductors, scientific instrumentation, and physical systems:

> **Models propose; solvers, physical invariants, and deterministic runtime shields decide.**

All public repositories in this organization are clean-room, self-contained benchmarks built on open simulators, public physics formulations, and synthetic fault suites.

---

## Featured Open-Source Repositories

### Silicon, EDA & Verification Automation
Headless, solver-in-the-loop workflows built on open-source EDA and simulation toolchains.

| Repository | Focus | Core Mechanism |
| :--- | :--- | :--- |
| **[agentic-sta-constraint-closure](https://github.com/arivuu-ai/agentic-sta-constraint-closure)** | Static Timing Analysis & Closure | CLI-first agent loop around `OpenSTA` that triages timing-violation clusters into constraint bugs, ECO-fixable paths, or RTL changes—verifying candidate fixes against the solver rather than trusting model guesses. |
| **[autonomous-regression-triage](https://github.com/arivuu-ai/autonomous-regression-triage)** | Verification & CI Triage | Collapses a 156-failure nightly `Icarus Verilog` simulation regression into 4 culprit commits, each paired with a ranked suspect line and minimal reproducible testcase. |

### Physical AI & Runtime Safety
Deterministic verification harnesses for closed-loop and sensor-driven agents.

| Repository | Focus | Core Mechanism |
| :--- | :--- | :--- |
| **[physical-ai-safety-harness](https://github.com/arivuu-ai/physical-ai-safety-harness)** | Fault Injection & Runtime Shields | Dependency-free Python harness that stress-tests tool-using physical agents against sensor faults and hard physical invariants—quantifying exactly what a deterministic runtime shield buys and costs. |

### Accelerated Physics & Scientific Instrumentation
Physics-constrained surrogates and solver-grounded multimodal reasoning.

| Repository | Focus | Core Mechanism |
| :--- | :--- | :--- |
| **[visual-intelligence-for-scientific-instrumentation](https://github.com/arivuu-ai/visual-intelligence-for-scientific-instrumentation)** | Solver-Grounded Scientific VLMs | Interprets powder XRD patterns with strict numerical separation: the LLM/VLM selects analyses and explains results, **never writes a number**—every quantitative claim comes directly from the solver. |
| **[fusion-turbulence-surrogate](https://github.com/arivuu-ai/fusion-turbulence-surrogate)** | Physics-Informed Surrogates | Fast, transport-consistent surrogate modeling for compact fusion reactors designed for out-of-distribution stability and accelerated design sweeps. |
| **[magneto-ionic-oxide-screener](https://github.com/arivuu-ai/magneto-ionic-oxide-screener)** | Computational Materials Screening | Screening pipeline identifying transition-metal oxides whose magnetism can be reversibly switched at room temperature via lithium-ion intercalation. |

---

## Published Book & Companion Code

* ***Vision Language AI*** (BPB Publications, Nov 2026) — 470-page production systems and architecture guide covering VLM internals, multimodal data pipelines, distributed scaling, edge/mobile deployment, and agentic systems.
* **Official Code Repository:** [bpbpublications/Vision-Language-AI](https://github.com/bpbpublications/Vision-Language-AI)

---

## Contact

* **LinkedIn:** [linkedin.com/in/viksivakumar](https://linkedin.com/in/viksivakumar)
* **Email:** vikram.sivakumar@gmail.com
