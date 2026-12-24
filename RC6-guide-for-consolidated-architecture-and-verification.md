# Sanskrit Computational Language RC6 — consolidated architecture and developer guide

**Current public research release: v1.0.0-rc.6 (CERT97).** Created by Alankar Sukhdev Singh Khara, Natural Philosophy Research Centre. Project-owned source is Apache-2.0; upstream components retain their own terms.

[Download RC6](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.6) · [README](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/README.md) · [Architecture specification](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_ARCHITECTURE.md) · [Developer guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_DEVELOPER_GUIDE.md) · [Release notes](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_RELEASE_NOTES.md)

## Purpose and the RC6 advance

SCL is an experimental computational semantic layer for human-to-AI and AI-to-AI communication. It is designed to preserve the expressed intent of an unrestricted English instruction, make consequential ambiguity visible, bind references and permissions, and support reproducible review and handoffs. It combines classical Pāṇinian grammatical reasoning with original Alankar Rules for computational and semantic structure. It is not merely transliteration, a prompt template, or a wire format.

RC6 is the additive successor to RC5: its public facade preserves all 22 RC5 callable objects and adds 38 interfaces for document review, construction analysis, source variants, historical grammar, taxonomy and the unified contextual English gateway. RC5's exact mathematical operations, clarification, amendment, handoff, replay and separately authorized transaction paths remain available.

## Consolidated architecture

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

The diagram represents logical analytical layers. The gateway selects applicable profiles; it does not require every input to pass through every grammar function. Valid Unicode English is accepted without a vocabulary restriction. A complete, replay-verified review can return a typed SCL representation. Otherwise, the original source, context and inherited annotations are passed unchanged to the ordinary RC5 backend callback; any partial RC6 hypotheses are recorded separately. Review is not permission to act.

| Layer | What it contributes |
| --- | --- |
| Unified intake | Source preservation, typed context, applicable profile selection and ordinary fallback |
| Pāṇinian grammar | Morphology, sandhi, derivation, kāraka, grammatical designations, compounds, inflection, accent and native traces |
| Alankar clause | Typed participants and role bindings, predicates, speech force, agreement, local attachment, quantifiers |
| Alankar sentence | Scope, connectives, negation, conditions, temporal composition and competing readings |
| Alankar paragraph | Discourse context, object identity and version, antecedents, cross-sentence reference and candidate composition |
| Alankar workflow | Ordered actions, dependencies, approvals, negative instructions, actor/resource identity, deadlines and independent authority |
| Alankar special | Exact computation, clarification, source binding, canonical transport, replay, interoperability and assurance |

### Example: two-agent handoff

Given “Nora, read the brief. Then Liam, review it.” with an explicit versioned document and two typed people, SCL-CW2 binds the role of each participant, carries the brief's identity through the pronoun, preserves the sequence and produces a replayable review. The review does not independently authorize reading or reviewing a real document. If the necessary context is missing or multiple interpretations remain, the engine preserves uncertainty rather than inventing a binding.

## Pāṇinian grammar: native evidence and source provenance

The RC6 Pāṇinian native evidence ledger has 3,983 distinct rule identifiers across the Aṣṭādhyāyī's eight chapters. Each identifier is linked to its native evidence checkpoint. The Rust/Vidyut-backed engine records typed operations and derivational witnesses, distinguishing initial evidence from independently established normative correctness.

| Chapter | Native ledger IDs |
| --- | ---: |
| 1 | 351 |
| 2 | 268 |
| 3 | 631 |
| 4 | 635 |
| 5 | 555 |
| 6 | 736 |
| 7 | 438 |
| 8 | 369 |
| **Total** | **3,983** |

RC6 extends native grammar with source-conditioned kṛdanta (primary derivatives), taddhitānta (secondary derivatives), strī (feminine formations), nested construction support, required intermediate-form constraints, alternative derivation histories, historical inflection profiles and source-separated sandhi analysis. In particular, a required intermediate grammatical state cannot silently be replaced with a different state just because its surface form resembles the expected result. Source-assertion identities and benchmark conditions are retained.

[Complete Pāṇinian rule register (CSV)](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_PANINIAN_REGISTER.csv) · [Native runner](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/rc6-native/README.md) · [Construction inventory](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_CONSTRUCTIONS.md)

## The Alankar Rule system

The Alankar Rules consolidate the previous SCL computational and semantic rules under five primary scopes. The taxonomy maintains the original identifiers, aliases, specifications, implementation locations, provenance and evidence.

| Family | Registered entries | Responsibility |
| --- | ---: | --- |
| Clause | 24 | Typed roles, local agreement, attachment and speech force |
| Sentence | 31 | Composition, scope, quantification, conditions and polarity |
| Paragraph | 21 | Reference, identity, discourse and cross-sentence scope |
| Workflow | 36 | Dependency, guards, transactions, state and authority |
| Special | 60 | Mathematics, clarification, interoperability, replay and assurance |
| **Total** | **172** | **128 historical + 44 RC6 extension records** |

Classical grammar remains Pāṇinian; SCL's classical-linked integration adapters belong to the Alankar register without redefining a sūtra. The inventory contains 159 SCL extension records, 6 classical-linked adapters and 7 assurance records; grouped entries are not counted as independent grammatical laws.

[Rule taxonomy](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_RULES.md) · [Complete Alankar register (JSON)](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_ALANKAR_REGISTER.json) · [60 public interfaces (JSON)](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_PUBLIC_API.json)

## Sentence, paragraph and workflow advances

The bilingual bounded construction profiles add embedded and reported speech, relative clauses, nonfinite forms, restrictive descriptions, quotation, object control, explicit ellipsis and coreference evidence, compound and genitive relations, joined sandhi, agreement/distribution and competing candidate products. Contextual workflows bind versioned documents and people to exact source spans and support global and local guards, nested approval scopes, negation, explicit prior-step dependencies and absolute or host-local calendar deadlines under a pinned timezone database. CW1 remains available alongside the opt-in CW2 profile.

The design separates grammar review, clarification, authorization, execution and verification. A verified review wire is not an execution permit; separately authorized mathematical and transactional effects use the original RC5 interfaces and controls.

## Installation and integration

Use the tagged Git checkout and Python 3.13.5 for the pinned verification environment. For example:

```sh
git clone --branch v1.0.0-rc.6 --depth 1 https://github.com/alankarkhara/Sanskrit-Computational-Language.git scl-rc6
cd scl-rc6
python -m venv .venv
# Activate your virtual environment.
python -m pip install -r requirements-rc5.txt vidyut==0.4.0
PYTHONTZPATH='' python -B tools/rc5_quickstart.py
PYTHONTZPATH='' python -B research/rc6/cert97/smoke_public.py
```

For the ordinary-language fallback callback:

```python
from rc6.runtime import interpret_unified_prose

def ordinary_backend(source, context, annotations):
    # Connect the ordinary AI backend here.
    return {"source": source}

result = interpret_unified_prose(
    {"language": "english", "source": "Explain whether elegance implies scientific truth.",
     "context": {}}, ordinary_backend)
```

See the [complete executable contextual example](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_DEVELOPER_GUIDE.md) for source-bound workflow review with versioned documents and people, and the [complete facade inventory](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_PUBLIC_API.json) for integration. The native engine can be built using locked Cargo dependencies:

```sh
(cd rc6-native && cargo build --locked -p scl-cert-runner --bins)
export SCL_NATIVE_BINARY="$PWD/rc6-native/target/debug/scl-cert-runner"
export PYTHONTZPATH=''
python -B -m unittest discover -s rc6 -p 'test*.py'
python -B research/rc6/cert97/build_public_registers.py --check
```

## Evidence and reproducibility

| Separate evidence measure | CERT97 release |
| --- | ---: |
| RC5 public API objects retained | 22/22 |
| Total public RC6 facade | 60 |
| Pāṇinian initial native rule-ledger evidence | 3,983/3,983 |
| Alankar registered entries | 172 |
| Native historical inflection parity (includes empty/rejected outcomes) | 4,243/4,243 |
| Source assertions accounted for | 10,118/10,118 |
| Source-derived translation plans | 10,113/10,118 |
| CERT87 source-scoped case accounting | 197/197 |
| Vedic case accounting | 1,613/1,613 |
| Enabled RC5 regression | 419/419 |
| Enabled RC6 regression | 574/574 |

The RC6 public release is a research release candidate. Evidence measures have separate denominators and are not interchangeable accuracy claims. CERT87 raw exact matches remain 155/197; the strict Vedic result remains 1,430/1,613. The machine-readable CERT49 certification criteria are unchanged by publication; independent normative certification and strict residual gates are tracked separately. The register documents the discrepancy between archived source-index identifier 8.3.199 and native evidence-ledger identifier 8.3.119. No historical score has been adjusted to represent conditional evidence as unconditional success.

[Exact GitHub Actions verification](https://github.com/alankarkhara/Sanskrit-Computational-Language/actions/runs/51510996123) · [Verification dossier](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_VERIFICATION.md) · [Strict acceptance contract](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/docs/rc6/RC6_RELEASE_GATES.md)

## Citation, licensing and release history

Cite Khara, Alankar Sukhdev Singh (2026), Sanskrit Computational Language (SCL), v1.0.0-rc.6, GitHub, commit dfe1f3e505f33dc3bacba0b2dbf571e97703d552. See [CITATION.cff](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/CITATION.cff). The [RC5 DOI](https://doi.org/10.5281/zenodo.25031371) identifies the earlier exact release, not RC6. The [RC5 guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC5-guide-for-ambiguity-resolution-and-verification), [RC4 guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC4-guide-for-paragraph-workflow-review), and [RC3 guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/wiki/RC3-guide-for-agent-communication-and-verification) remain historical reference points. Review the [third-party notices](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.6/THIRD_PARTY_NOTICES.md) for upstream components.
