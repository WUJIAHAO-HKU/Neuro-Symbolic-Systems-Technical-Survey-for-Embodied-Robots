<div align="center">
  <h1>Neuro-Symbolic Systems Technical Survey for Embodied Robots</h1>
</div>

<p align="center">
  <a href="https://github.com/WUJIAHAO-HKU/Neuro-Symbolic-Systems-Technical-Survey-for-Embodied-Robots/stargazers"><img src="https://img.shields.io/github/stars/WUJIAHAO-HKU/Neuro-Symbolic-Systems-Technical-Survey-for-Embodied-Robots?style=social" alt="GitHub stars"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome"></a>
  <img src="https://img.shields.io/badge/Topic-neuro--symbolic%20robotics-1f77b4" alt="topic">
  <img src="https://img.shields.io/badge/Focus-embodied%20robots-2ca02c" alt="focus">
  <img src="https://img.shields.io/badge/Status-survey%20under%20preparation-orange" alt="status">
</p>

This repository maintains the figures, references, and reading list for the technical survey **Neuro-Symbolic Systems Technical Survey for Embodied Robots**.

The survey is organized around a simple deployment question:

> While a robot acts, how can its symbolic states, rules, and plans keep matching the current world?

We argue that interpretability, generalization, and reasoning are not three independent labels. They form a causal chain:

1. **Interpretability** exposes the physical evidence behind a robot decision.
2. **Generalization** tests whether that evidence and symbolic state keep the same meaning when the scene, task, or robot body changes.
3. **Reasoning** checks and repairs the plan against the current world state during execution.

<p align="center">
  <img src="assets/figures/figure1-capability-map.png" width="900" alt="Capability map">
</p>

## News

- **2026-06-08**: Initial public repository structure prepared with survey figures, paper PDF, bibliography, and a capability-oriented reading list.

## Overview

- [News](#news)
- [Overview](#overview)
- [Paper and Figures](#paper-and-figures)
- [Core Claim](#core-claim)
- [Method Families](#method-families)
- [Reading List](#reading-list)
  - [Interpretability](#interpretability)
  - [Generalization](#generalization)
  - [Reasoning](#reasoning)
  - [Benchmarks and Foundation Models](#benchmarks-and-foundation-models)
- [Citation](#citation)
- [Contributing](#contributing)

## Paper and Figures

| Item | File |
|---|---|
| English manuscript PDF | [assets/paper/main-nature-nmi.pdf](assets/paper/main-nature-nmi.pdf) |
| Supplementary information | [assets/paper/supplementary-information.pdf](assets/paper/supplementary-information.pdf) |
| Full bibliography | [bib/references_table.bib](bib/references_table.bib) |

| Figure | Preview | Main Message |
|---|---|---|
| Figure 1 | <img src="assets/figures/figure1-capability-map.png" width="260" alt="Figure 1"> | The survey follows a causal chain from evidence to transfer to closed-loop repair. |
| Figure 2 | <img src="assets/figures/figure2-closed-loop.png" width="260" alt="Figure 2"> | Robot symbols must be observed, checked, executed, and updated in a loop. |
| Figure 3 | <img src="assets/figures/figure3-evidence-chain.png" width="180" alt="Figure 3"> | Interpretability requires a trace from sensors to symbolic state to explanation. |
| Figure 4 | <img src="assets/figures/figure4-generalization.png" width="180" alt="Figure 4"> | Generalization separates stable task structure from changing low-level implementation. |
| Figure 5 | <img src="assets/figures/figure5-reasoning-loop.png" width="220" alt="Figure 5"> | Reasoning must maintain state, detect drift, and repair plans during execution. |

## Core Claim

Neuro-symbolic robotics is valuable when it makes robot behavior more inspectable, transferable, verifiable, and repairable under real deployment constraints. Hybridization alone is not the contribution.

In a kitchen task, a robot should not only say "I will grasp the handle." It should be able to show:

- which image region supported the handle judgment;
- whether the measured width and surface condition made the grasp safe;
- whether the dishwasher door was open when the plan was checked;
- how the world state changed after execution;
- how the plan was repaired if someone closed the door mid-task.

## Method Families

The review groups representative methods into six diagnostic families.

| Method Family | Representative Work | Interpretability | Generalization | Reasoning | Typical Limitation |
|---|---|---:|---:|---:|---|
| Evidence-chain explanation | CRAFT-E; Yuasa et al. | ✓✓ | ✓ | - | Fixed vocabulary and limited machine-checkable reuse. |
| Symbolic-state learning | Silver et al.; Chitnis et al.; Kumar et al. | - | ✓✓ | ✓ | Requires demonstrations or carefully scoped domains. |
| Language-model proposal plus verification | CLMASP; SayCan | - | ✓ | ✓✓ | Verification depends on grounded facts and hand-specified rules. |
| State maintenance | Inner Monologue; Statler | - | - | ✓✓ | Dialogue context or text state can remain stale without explicit update rules. |
| Failure repair | RECOVER; Namasivayam et al. | ✓ | - | ✓✓ | Repair can remain local unless failure causes update future state and explanations. |
| Neuro-symbolic vision-language-action | NS-VLA; Christie et al. | ✓ | ✓✓ | ✓ | New systems; evaluation protocols are still limited. |

## Reading List

The list below is not meant to be exhaustive. It mirrors the capability structure of the survey and prioritizes robot-facing neuro-symbolic work cited in the manuscript.

### Interpretability

| Year | Paper | Venue / Source | Why It Matters |
|---|---|---|---|
| 2025 | [CRAFT-E: A Neuro-Symbolic Framework for Embodied Affordance Grounding](https://arxiv.org/abs/2512.04231) | arXiv | Exposes object, property, and grasp-feasibility evidence behind affordance decisions. |
| 2026 | Neuro-Symbolic Generation of Explanations for Robot Policies With Weighted Signal Temporal Logic | IEEE RA-L | Uses temporal logic to generate policy explanations for robot behavior. |
| 2024 | Real-world Application Facilitating Trustworthy Human-Robot Collaboration with Innovative Explainable Neuro-symbolic Reasoning | ICDMW | Applies explainable neuro-symbolic reasoning in human-robot collaboration. |
| 2024 | [Multimodal Coherent Explanation Generation of Robot Failures](https://arxiv.org/abs/2410.00659) | IROS | Studies multimodal explanations for robot failure. |
| 2023 | A Causal-Based Approach to Explain, Predict and Prevent Failures in Robotic Tasks | Robotics and Autonomous Systems | Connects robot failure explanation to causal variables. |

### Generalization

| Year | Paper | Venue / Source | Why It Matters |
|---|---|---|---|
| 2020 | Concept2Robot: Learning Manipulation Concepts from Instructions and Human Demonstrations | RSS | Links natural-language manipulation concepts to robot skills. |
| 2021 | [Deep Affordance Foresight: Planning Through What Can Be Done in the Future](https://arxiv.org/abs/2011.08424) | arXiv | Learns affordance models for long-horizon planning. |
| 2021 | [Learning Symbolic Operators for Task and Motion Planning](https://arxiv.org/abs/2103.00589) | arXiv | Learns symbolic operators for task and motion planning. |
| 2022 | [Learning Neuro-Symbolic Relational Transition Models for Bilevel Planning](https://arxiv.org/abs/2105.14074) | arXiv | Learns relational transition models that support planning and transfer. |
| 2023 | [Learning Efficient Abstract Planning Models that Choose What to Predict](https://arxiv.org/abs/2208.07737) | CoRL | Learns abstract planning models that preserve task-relevant state. |
| 2024 | GOALNET: Interleaving Neural Goal Predicate Inference with Classical Planning for Generalization in Robot Instruction Following | AAAI | Combines learned goal predicate inference with planning for instruction generalization. |
| 2025 | Neuro-Symbolic Imitation Learning: Discovering Symbolic Abstractions for Skill Learning | ICRA | Learns symbolic task structure from demonstrations. |
| 2026 | [Build on Priors: Vision-Language-Guided Neuro-Symbolic Imitation Learning for Data-Efficient Real-World Robot Manipulation](https://arxiv.org/abs/2604.03759) | arXiv | Builds planning domains and body-specific controllers from vision-language priors and few demonstrations. |
| 2026 | [NS-VLA: Towards Neuro-Symbolic Vision-Language-Action Models](https://arxiv.org/abs/2603.09542) | arXiv | Explores neuro-symbolic structure in vision-language-action models. |

### Reasoning

| Year | Paper | Venue / Source | Why It Matters |
|---|---|---|---|
| 2018 | From Skills to Symbols: Learning Symbolic Representations for Abstract High-Level Planning | JAIR | Classic bridge from continuous skills to symbolic planning representations. |
| 2022 | [Do As I Can, Not As I Say: Grounding Language in Robotic Affordances](https://arxiv.org/abs/2204.01691) | arXiv | Separates language plausibility from what a robot can actually do. |
| 2022 | [Inner Monologue: Embodied Reasoning through Planning with Language Models](https://arxiv.org/abs/2207.05608) | arXiv | Feeds observations and feedback into language-based embodied planning. |
| 2023 | [Code as Policies: Language Model Programs for Embodied Control](https://arxiv.org/abs/2209.07753) | arXiv | Uses language models to generate robot policy code. |
| 2023 | [Statler: State-Maintaining Language Models for Embodied Reasoning](https://arxiv.org/abs/2306.17840) | arXiv | Maintains a world-state estimate for embodied reasoning. |
| 2024 | [CLMASP: Coupling Large Language Models with Answer Set Programming for Robotic Task Planning](https://arxiv.org/abs/2406.03367) | arXiv | Uses symbolic logic to check and complete LLM-generated robot plans. |
| 2024 | RECOVER: A Neuro-Symbolic Framework for Failure Detection and Recovery | IROS | Detects failures and repairs manipulation plans. |
| 2024 | Learning to Recover from Plan Execution Errors during Robot Manipulation: A Neuro-symbolic Approach | IROS | Learns recovery from plan execution errors. |
| 2025 | NeSyPr: Neurosymbolic Proceduralization For Efficient Embodied Reasoning | NeurIPS | Compiles symbolic reasoning into efficient procedures for embodied tasks. |

### Benchmarks and Foundation Models

| Year | Paper / Benchmark | Venue / Source | Role in the Survey |
|---|---|---|---|
| 2023 | [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://arxiv.org/abs/2307.15818) | arXiv | Shows semantic transfer in generalist robot policies. |
| 2024 | [Octo: An Open-Source Generalist Robot Policy](https://arxiv.org/abs/2405.12213) | arXiv | Open generalist robot policy. |
| 2024 | LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning | NeurIPS | Benchmark for lifelong robot learning and transfer. |
| 2026 | The Price Is Not Right: Neuro-Symbolic Methods Outperform VLAs on Structured Long-Horizon Manipulation Tasks with Significantly Lower Energy Consumption | ICRA | Compares neuro-symbolic methods with VLA models on structured long-horizon manipulation. |
| 2026 | Brain Inspired Probabilistic Occupancy Grid Mapping with Vector Symbolic Architectures | npj Unconventional Computing | Nature Portfolio example of compact symbolic world representation. |
| 2025 | SAILOR: Perceptual Anchoring for Robotic Cognitive Architectures | Scientific Reports | Nature Portfolio example of maintaining symbol-percept links over time. |

## Citation

If this repository or survey is useful, please cite the manuscript. The metadata below is a placeholder until the public preprint or publication page is available.

```bibtex
@article{wu2026neurosymbolicembodiedrobots,
  title   = {Neuro-Symbolic Systems Technical Survey for Embodied Robots},
  author  = {Wu, Jiahao and others},
  journal = {Manuscript under preparation},
  year    = {2026}
}
```

## Contributing

Pull requests are welcome. Please use [CONTRIBUTING.md](CONTRIBUTING.md) for proposed additions, corrections, or missing robot-facing neuro-symbolic papers.

Useful contributions include:

- new papers on neuro-symbolic robotics;
- benchmark protocols that test explanation, transfer, closed-loop state update, or recovery;
- corrections to venue, DOI, arXiv, or code links;
- examples of deployment failures and repair loops.

