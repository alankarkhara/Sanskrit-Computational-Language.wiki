# Sanskrit Computational Language (SCL)

SCL is Apache-2.0 research software by Alankar Sukhdev Singh Khara at the Natural Philosophy Research Centre. It studies how Pāṇinian-inspired grammatical rules, explicit task semantics, and verifiable execution can support communication between AI agents in a bounded computational domain.

## Start here

| Resource | What you’ll find |
| --- | --- |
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

RC1 and RC2 are research pre-releases. The linguistic implementation covers selected constructions, and the reported live results apply to the pilot tasks. Use **Cite this repository** on the repository home page and record the exact release tag when reporting results. See the [license](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/main/LICENSE) and the repository’s contribution and security policies for reuse and reporting.
