# IAGO

**Insider and Agent Governance & Oversight**

A framework for mapping, detecting, and governing insider risk across both human and AI actors.

## Thesis

We built insider risk frameworks assuming every actor was human. AI agents break that assumption, and introduce risk without equivalent control planes. IAGO treats AI agents as insider threat actors: entities with legitimate access but without human accountability or lifecycle controls.

## Status

Early development. The architecture, reference tooling, and accompanying whitepaper are in active progress. This repository reserves the project namespace and will grow as the work is published.

## Scope

IAGO is the framework. Several independent open-source tools implement parts of it:

- **LLMDR** (LLM Detection and Response): forensic audit and evidence layer for LLM API traffic.
- **LLMDrive**: cross-model memory portability with audit.
- **IAGO Behavior Engine**: the behavior detection layer (user and entity behavior analytics extended to AI agents).

Each tool keeps its own name, repository, and identity. IAGO is the conceptual umbrella, not a prefix.

## Independence

IAGO is an open framework, independently developed. It is not affiliated with, endorsed by, or representative of any commercial product or any author's employer. Any resemblance to similarly named commercial products is coincidental.

## License

The framework specification, documentation, and written materials in this repository are licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. See `LICENSE-docs`.

Any source code in this repository is licensed under the **MIT License**. See `LICENSE`.

## Citation

If you reference IAGO, please cite it as:

> Geller, B. (2026). IAGO: Insider and Agent Governance & Oversight. https://iagoframework.com
