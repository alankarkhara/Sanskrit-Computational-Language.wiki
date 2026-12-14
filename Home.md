# Sanskrit Computational Language (SCL)

<img src="https://alankarkhara.github.io/Sanskrit-Computational-Language/scl-logo.jpg" alt="SCL project logo" width="104" height="104">

SCL is an experimental computational language designed for AI agents to use with people and with one another. Its goal is for one agent to delegate a task, another to ask for any missing details, and both to check the approved plan and the resulting record. SCL draws on Pāṇinian grammar to identify who acts, which object is involved and who receives it. The language adds rules for object identity, permission and the effects of each step. Alankar Sukhdev Singh Khara develops SCL at the Natural Philosophy Research Centre as Apache-2.0 research software.

## Current research release · RC5

**SCL v1.0.0-rc.5** is the E4.46-based research prerelease. It routes supported instructions to full SCL review, preserves the original text alongside bounded hypotheses in hybrid review, or falls back to ordinary prose without SCL annotations. It extends clause-level grammatical evidence into cross-sentence reference, deadlines and conditions, signed clarification, typed computation and auditable local workflows. Review, authorization, execution and replay remain separate.

[Read the RC5 guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC5-guide-for-ambiguity-resolution-and-verification) · [GitHub release](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.5) · [Cite or download the RC5 Zenodo archive](https://doi.org/10.5281/zenodo.25031371)

- [Architecture and component index](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/RC5_COMPONENT_INDEX.md): all 12 subsystems, from the communication gateway to verification and assurance.
- [Pāṇinian register](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/PANINIAN_RULE_REGISTER.csv) and [SCL register](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/SCL_RULE_REGISTER.csv): 119 classified Pāṇinian references, 45 native SCL functions and 83 policy entries or groups.
- [Ambiguity-resolution experiment and graph](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/experiments/ambiguity-resolution-30.md): 89/90 confirmed model–case outcomes with RC5 assistance versus 63/90 without it, across the same 30 controlled cases and three model interfaces. This is not unrestricted-English accuracy or a token-savings result.
- [Reproduce the public checks](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC5-guide-for-ambiguity-resolution-and-verification#verification-and-how-to-reproduce-it): 1,772 tests passed with four documented fixture exclusions. Use a checkout of the Git tag for the public verifier. Try the [SCL RC5 Instruction Lab](https://alankarkhara.github.io/Sanskrit-Computational-Language/simulator/rc5/) in your browser with fictional inputs. It previews the three input routes; it does not call an AI model or execute real actions. The [SCL RC4 Lab](https://alankarkhara.github.io/Sanskrit-Computational-Language/simulator/lab/) remains available as a separate legacy demo.

## Earlier milestone · RC4

RC4 asks stepwise questions when a controlled paragraph supports more than one workflow. It can distinguish a deadline for sharing from a deadline for both sharing and reading, and distinguish the scheduled sequence from a dependency on verified success. Reaching review still does not authorize execution.

[Read the RC4 guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC4-guide-for-paragraph-workflow-review) · [Download the research release](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.4) · [Cite the RC4 Zenodo archive](https://doi.org/10.5281/zenodo.24884508).

## Earlier milestone · RC3

When two letters have identical text, an instruction to deliver “the letter” still leaves a choice. In RC3’s supported workflow, an agent can ask which letter the sender means, carry that letter’s ID through delivery and reading, and replay the signed record. A successful delivery can stand even if the read is denied. Across 384 resolved scenarios, replay agreed with the finite specification in every case. All 12 unresolved-reference cases prompted for clarification.

The RC3 guide explains the two-agent exchange, the 15 operational rules written in SCL, declarative verbs, typed objects, and the five properties tested. It also shows how to reproduce the results from the released source. [Read the RC3 guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC3-guide-for-agent-communication-and-verification) · [Download v1.0.0-rc.3](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.3).

## Start here

| Resource | What you’ll find |
| --- | --- |
| [RC5 · v1.0.0-rc.5](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC5-guide-for-ambiguity-resolution-and-verification) | Current guide: architecture, rules, ambiguity evidence, citation and reproduction |
| [RC4 · v1.0.0-rc.4](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC4-guide-for-paragraph-workflow-review) | Paragraph scope, precise clarification, success guards, and reproduction |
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

RC1 through RC5 are research prereleases. The linguistic implementation covers selected constructions, and the reported live results apply to the pilot tasks. See the [license](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/main/LICENSE) and the repository’s contribution and security policies for reuse and reporting.

Khara, A. S. S. (2026). *Sanskrit Computational Language (SCL)* (v1.0.0-rc.5) [Computer software]. Zenodo. [10.5281/zenodo.25031371](https://doi.org/10.5281/zenodo.25031371).

Use the DOI for the exact release evaluated: [RC5](https://doi.org/10.5281/zenodo.25031371) · [RC4](https://doi.org/10.5281/zenodo.24884508) · [RC3](https://doi.org/10.5281/zenodo.24857216) · [RC2](https://doi.org/10.5281/zenodo.24709063) · [RC1](https://doi.org/10.5281/zenodo.24708992). Use the [all-versions DOI](https://doi.org/10.5281/zenodo.24708990) when citing the software series.
