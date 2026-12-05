# Sanskrit Computational Language (SCL)

<img src="https://alankarkhara.github.io/Sanskrit-Computational-Language/scl-logo.jpg" alt="SCL project logo" width="104" height="104">

SCL is an experimental computational language designed for AI agents to use with people and with one another. Its goal is for one agent to delegate a task, another to ask for any missing details, and both to check the approved plan and the resulting record. SCL draws on Pāṇinian grammar to identify who acts, which object is involved and who receives it. The language adds rules for object identity, permission and the effects of each step. Alankar Sukhdev Singh Khara develops SCL at the Natural Philosophy Research Centre as Apache-2.0 research software.

## Current research release · RC3

When two letters have identical text, an instruction to deliver “the letter” still leaves a choice. In RC3’s supported workflow, an agent can ask which letter the sender means, carry that letter’s ID through delivery and reading, and replay the signed record. A successful delivery can stand even if the read is denied. Across 384 resolved scenarios, replay agreed with the finite specification in every case. All 12 unresolved-reference cases prompted for clarification.

The RC3 guide explains the two-agent exchange, the 15 operational rules written in SCL, declarative verbs, typed objects, and the five properties tested. It also shows how to reproduce the results from the released source. [Read the RC3 guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC3-guide-for-agent-communication-and-verification) · [Download v1.0.0-rc.3](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.3).

## Start here

| Resource | What you’ll find |
| --- | --- |
| [RC3 · v1.0.0-rc.3](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC3-guide-for-agent-communication-and-verification) | Agent workflows, permissions, replay evidence and reproduction instructions |
| [Project site](https://alankarkhara.github.io/Sanskrit-Computational-Language/) | An overview, examples, and direct release links |
| [RC2 · v1.0.0-rc.2](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.2) | Semantic mediation, structured clarification, and replayable execution certificates |
| [RC1 · v1.0.0-rc.1](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.1) | The original reproducibility baseline for the grammatical layer, computational core, and agent protocol |
| [Repository README](https://github.com/alankarkhara/Sanskrit-Computational-Language#readme) | Setup, validation commands, project status, and implementation scope |

## Grammar and derivation certificates

In the sandhi example **dadhi + atra → dadhyatra**, the final *i* in *dadhi* becomes *y* before a vowel under Aṣṭādhyāyī 6.1.77, *iko yaṇ aci*. A derivation certificate records the rule, inputs, and output for checking. The implementation includes selected pratyāhāras, four executable sandhi transformations, bounded verbal paradigms, and restricted kāraka analysis. The release also documents structured sūtra-premise recognizers, which identify applicability conditions.

## Task interpretation and execution

RC2 preserves the original task specification and checks proposed interpretations against the supported task fragment. A request can proceed when it has an admissible interpretation. Missing or ambiguous details can trigger structured clarification. Approved tasks require explicit authority before execution. A verifier can replay an execution certificate to check the reported result.

## Reproduce the RC2 experiment

1. Open the [RC2 release](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.2) and use its tagged source and release assets for the experimental baseline.
2. Follow the [experiment instructions](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/main/experiments/README.md) for the notebook and setup. Use the [source README](https://github.com/alankarkhara/Sanskrit-Computational-Language#readme) for local validation commands.
3. Compare the outcomes with the [E003 evidence report](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/main/publication/E003_RELEASE_EVIDENCE.md). The release reports 20/20 correct initial gate decisions and 6/6 authorized executions with independently replayed certificates in a bounded token-counting pilot.

## Scope and citation

RC1, RC2 and RC3 are research pre-releases. The linguistic implementation covers selected constructions, and the reported live results apply to the pilot tasks. See the [license](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/main/LICENSE) and the repository’s contribution and security policies for reuse and reporting.

Khara, A. S. S. (2026). *Sanskrit Computational Language (SCL)* (v1.0.0-rc.3) [Computer software]. Zenodo. [10.5281/zenodo.24857216](https://doi.org/10.5281/zenodo.24857216).

Use the DOI for the exact release evaluated: [RC3](https://doi.org/10.5281/zenodo.24857216) · [RC2](https://doi.org/10.5281/zenodo.24709063) · [RC1](https://doi.org/10.5281/zenodo.24708992). Use the [all-versions DOI](https://doi.org/10.5281/zenodo.24708990) when citing the software series.
