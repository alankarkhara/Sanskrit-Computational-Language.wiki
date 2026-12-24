# Sanskrit Computational Language (SCL)

<img src="https://alankarkhara.github.io/Sanskrit-Computational-Language/scl-logo.jpg" alt="SCL project logo" width="104" height="104">

SCL is an experimental computational language designed for AI agents to use with people and with one another. Its goal is for one agent to delegate a task, another to ask for any missing details, and both to check the approved plan and the resulting record. SCL draws on Pāṇinian grammar to identify who acts, which object is involved and who receives it. The language adds rules for object identity, permission and the effects of each step. Alankar Sukhdev Singh Khara develops SCL at the Natural Philosophy Research Centre as Apache-2.0 research software.

## Current public research release · RC6

**SCL v1.0.0-rc.6 (CERT97)** is the public successor to RC5 and a substantial consolidation of Pāṇinian grammar, the original Alankar Rule system, and contextual computational analysis. RC6 preserves all 22 RC5 public interfaces as identical callable objects and adds 38 interfaces, for a total of 60.

[Read the comprehensive RC6 guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC6-guide-for-consolidated-architecture-and-verification) · [Download RC6](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.6) · [Release notes](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_RELEASE_NOTES.md) · [Developer guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_DEVELOPER_GUIDE.md)

### RC6 consolidated architecture

```mermaid
flowchart TD
    A[Unrestricted Unicode English input] --> B[Unified source and context gateway]
    B --> C[Clause analysis: Paninian grammar + Alankar clause rules]
    C --> D[Alankar sentence analysis]
    D --> E[Alankar paragraph analysis]
    E --> F[Alankar workflow analysis]
    F --> G{Complete replay-verified review?}
    G -->|Yes| H[Typed SCL review and replay]
    G -->|No| I[Original English via RC5 ordinary callback]
    J[Alankar special services: math, clarification, authority, provenance] --- C
    J --- D
    J --- E
    J --- F
```

Unrestricted Unicode English enters the unified gateway. Applicable grammatical and semantic review profiles analyse clause, sentence, paragraph and workflow structure; cross-cutting Alankar special rules support computation, clarification and verification. When complete replay-verified review is available, SCL returns a typed representation; otherwise the original English, context and inherited annotations pass unchanged to the ordinary RC5 backend. A review is distinct from independently authorized execution.

### RC6 at a glance

| Measurement | RC6 |
| --- | ---: |
| Pāṇinian initial native rule-ledger evidence | 3,983/3,983 |
| Alankar registered entries | 172 |
| RC5 public interfaces preserved | 22/22 |
| Total public interfaces | 60 |
| Historical native inflection parity | 4,243/4,243 |
| Source assertion accounting | 10,118/10,118 |
| Enabled RC5 and RC6 regressions | 419 + 574 |

The 172 Alankar register entries comprise 24 clause, 31 sentence, 21 paragraph, 36 workflow and 60 special records, preserving 128 historical entries and adding 44 RC6 extension records. Native grammar adds source-conditioned derivational and historical forms, required intermediate states and trace-backed source accounting. Contextual workflow profiles add typed object and actor identity, scope, approvals, explicit ordering and local-calendar deadlines.

- [Pāṇinian rule register](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_PANINIAN_REGISTER.csv) — one evidence anchor per native ledger identifier.
- [Alankar rule register](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_ALANKAR_REGISTER.json) — detailed specifications, aliases and provenance.
- [Architecture](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_ARCHITECTURE.md) · [All public APIs](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_PUBLIC_API.json) · [Construction inventory](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_CONSTRUCTIONS.md).
- [Verification dossier](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_VERIFICATION.md) · [Release CI](https://github.com/alankarkhara/Sanskrit-Computational-Language/actions/runs/51510996123) — separately scoped evidence measures; independent normative certification remains tracked separately.

## Earlier milestone · RC5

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
| [RC6 · v1.0.0-rc.6](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC6-guide-for-consolidated-architecture-and-verification) | Current guide: consolidated architecture, both rule registers, English gateway, examples and verification |
| [RC5 · v1.0.0-rc.5](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC5-guide-for-ambiguity-resolution-and-verification) | Historical guide: architecture, rules, ambiguity evidence, citation and reproduction |
| [RC4 · v1.0.0-rc.4](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC4-guide-for-paragraph-workflow-review) | Paragraph scope, precise clarification, success guards, and reproduction |
| [RC3 · v1.0.0-rc.3](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC3-guide-for-agent-communication-and-verification) | Agent workflows, permissions, replay evidence and reproduction instructions |
| [Project site](https://alankarkhara.github.io/Sanskrit-Computational-Language/) | An overview, examples, and direct release links |
| [RC2 · v1.0.0-rc.2](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.2) | Semantic mediation, structured clarification, and replayable execution certificates |
| [RC1 · v1.0.0-rc.1](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.1) | The original reproducibility baseline for the grammatical layer, computational core, and agent protocol |
| [Repository README](https://github.com/alankarkhara/Sanskrit-Computational-Language#readme) | Setup, validation commands, project status, and implementation scope |

## Grammar and derivation certificates

In the sandhi example **dadhi + atra → dadhyatra**, the final *i* in *dadhi* becomes *y* before a vowel under Aṣṭādhyāyī 6.1.77, *iko yaṇ aci*. A derivation certificate records the rule, inputs, and output for checking. Earlier releases implemented selected pratyāhāras, four executable sandhi transformations, bounded verbal paradigms, and restricted kāraka analysis. Earlier releases also documented structured sūtra-premise recognizers. RC6 expands these foundations with native derivational evidence across the selected rule ledger; see the [RC6 guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC6-guide-for-consolidated-architecture-and-verification).

## Task interpretation and execution

RC2 preserves the original task specification and checks proposed interpretations against the supported task fragment. A request can proceed when it has an admissible interpretation. Missing or ambiguous details can trigger structured clarification. Approved tasks require explicit authority before execution. A verifier can replay an execution certificate to check the reported result.

## Reproduce the RC2 experiment

1. Open the [RC2 release](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.2) and use its tagged source and release assets for the experimental baseline.
2. Follow the [experiment instructions](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/main/experiments/README.md) for the notebook and setup. Use the [source README](https://github.com/alankarkhara/Sanskrit-Computational-Language#readme) for local validation commands.
3. Compare the outcomes with the [E003 evidence report](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/main/publication/E003_RELEASE_EVIDENCE.md). The release reports 20/20 correct initial gate decisions and 6/6 authorized executions with independently replayed certificates in a bounded token-counting pilot.

## Scope and citation

RC1 through RC6 are research release candidates. RC6 is the current public GitHub release, with exact evidence and certification scope documented in the [RC6 guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC6-guide-for-consolidated-architecture-and-verification). The historical live results apply to their original pilot tasks. See the [license](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/main/LICENSE) and the repository’s contribution and security policies for reuse and reporting.

For RC6, cite Khara, A. S. S. (2026). *Sanskrit Computational Language (SCL)* (v1.0.0-rc.6) [Computer software]. GitHub, [tagged release](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.6), commit dfe1f3e505f33dc3bacba0b2dbf571e97703d552. See [CITATION.cff](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/CITATION.cff).

Historical RC5 citation: Khara, A. S. S. (2026). *Sanskrit Computational Language (SCL)* (v1.0.0-rc.5) [Computer software]. Zenodo. [10.5281/zenodo.25031371](https://doi.org/10.5281/zenodo.25031371).

Use the DOI for the exact release evaluated: [RC5](https://doi.org/10.5281/zenodo.25031371) · [RC4](https://doi.org/10.5281/zenodo.24884508) · [RC3](https://doi.org/10.5281/zenodo.24857216) · [RC2](https://doi.org/10.5281/zenodo.24709063) · [RC1](https://doi.org/10.5281/zenodo.24708992). Use the [all-versions DOI](https://doi.org/10.5281/zenodo.24708990) when citing the software series.
