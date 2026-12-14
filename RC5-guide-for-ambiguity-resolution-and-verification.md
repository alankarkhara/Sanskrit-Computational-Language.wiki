**Current research prerelease · Sanskrit Computational Language (SCL) v1.0.0-rc.5 · E4.46 public source**

[GitHub release and source](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.5) · [Zenodo archive and version DOI](https://doi.org/10.5281/zenodo.25031371) · [Repository README](https://github.com/alankarkhara/Sanskrit-Computational-Language#readme)

SCL is a Sanskrit-inspired **intermediary language** for human-to-AI and AI-to-AI workflows. Pāṇinian analysis supplies bounded clause-level evidence about grammatical relationships. SCL extends those bindings across sentences and paragraphs to represent which version of an object is meant, how actions depend on each other, where a condition or deadline applies, and what still needs a human answer. A well-formed interpretation is not proof of intent or permission to act.

## What changed since RC4

- **Three routes for input.** A supported whole request enters full SCL review. Hybrid review keeps the original prose and adds only applicable local hypotheses. Ordinary fallback passes the original text without SCL annotations when no formal rules apply. Accepting valid Unicode prose does not mean formally interpreting unrestricted English, translating every language to Sanskrit, or verifying the fallback model’s answer.
- **Clause-to-paragraph review.** Bounded sound and word-form rules, grammatical roles and agreement help bind participants in a clause. SCL adds cross-sentence references, implicit actors, typed object versions, temporal and conditional scope, quantification, dependencies and source-grounded alternatives. Unsupported and conflicting readings remain distinct from confirmed ones.
- **Clarification with explicit alternatives.** Questions identify the choices that change the plan. The planner uses exact minimax for up to 16 candidates, then bounded balanced partitions for up to 256 when discriminating fields exist. Signed answers and freshness checks keep clarification tied to the applicable review. The tested deadline display change does not change the protected candidate set or grant authority.
- **Typed computation and local transactions.** The mathematical runtime includes exact integer and rational arithmetic, vector and matrix operations, linear systems, Boolean operations, dependency graphs, branching and replay. Local transactions and their receipts use versioned objects and authority bound to the relevant state; effects are simulated, not external actions.
- **Communication and replay.** Canonical transport, signed review records, independent permits and execution certificates make the separate stages auditable. Review or replay uses independently supplied trust inputs. The project does not establish production authentication or security.

### Worked example: one deadline, two scopes

Suppose Sita is to share a named note at 17:30 UTC, and Rama is to read it 45 minutes later only if the share succeeds. A cutoff of **before 18:00 UTC** could apply to sharing alone or to both steps. RC5’s display question names the two readings. If it applies to sharing alone, 18:15 is not ruled out for the read, but verified share success is still required. If it applies to both, the read conflicts with the deadline. The tool does not reschedule either action or silently turn “before” into “by.” If two notes have identical text, their registered IDs remain distinct. Resolving an ambiguity is a review result, not approval, a signature or execution.

## Twelve architectural subsystems

| # | Subsystem | Role |
| --- | --- | --- |
| 1 | Universal communication gateway | Native and prose entry; whole-source, hybrid and ordinary routes |
| 2 | Pāṇinian grammatical architecture | Bounded phonology, morphology, kāraka, agreement, compounds and subordinate forms |
| 3 | SCL sentence architecture | Typed roles, identity, predicates, conditions, quantification and temporal scope |
| 4 | SCL paragraph architecture | Discourse inheritance, reference, event graphs and step dependencies |
| 5 | Semantic constraint system | Preserves viable readings and distinguishes ambiguity, conflict and unsupported input |
| 6 | Decision trees and clarification | Distinguishing questions, signed answers and freshness checks |
| 7 | Formal mathematical foundations | Bounded semantics, typed effects, rewriting, critical-pair checks and proof kernel |
| 8 | Mathematical computation runtime | Exact arithmetic, collections, linear systems, dependency and replay |
| 9 | Execution and authority system | Independent permissions, expiry, revocation, delegation and state binding |
| 10 | Transactional agent architecture | Registered object versions, simulated operations, atomic local effects and replay |
| 11 | Communication and verification | Canonical transport, signatures, semantic replay and execution certificates |
| 12 | Experimental and assurance architecture | Regression and adversarial tests, benchmark runners and paired no-SCL comparison |

[Architecture specification](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/RC5_ARCHITECTURE.md) · [All components, sources and tests](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/RC5_COMPONENT_INDEX.md) · [Language specification](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/RC5_LANGUAGE_SPECIFICATION.md) · [API and examples](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/RC5_API.md)

## Grammar, rule registers and vocabulary

**119 Pāṇinian references** are classified as 20 directly verified bounded operations, 4 joint bounded attributions, 8 grammatical constraint profiles, 36 structured-premise recognizers, 6 definition/local-frame witnesses, 34 bounded review witnesses and 11 contextual dependencies or exclusions. References, recognizers and witnesses are not complete implementations of the corresponding sūtras. Scholarly validation is distinct from implementation testing.

**Direct-operation sūtra IDs (20):** 1.3.3, 1.3.9, 3.1.68, 3.2.123, 3.4.78, 6.1.73, 6.1.77, 6.1.78, 6.1.87, 6.1.88, 6.1.97, 6.1.101, 7.1.3, 7.3.77, 7.3.84, 7.3.101, 8.2.39, 8.2.66, 8.3.15, 8.4.40.

**Joint bounded attributions (4):** 1.3.8, 8.4.1, 8.4.2, 8.4.37. A bounded example is *dadhi + atra → dadhyatra*, where 6.1.77 supplies the vowel-to-glide operation before a vowel.

**SCL catalogue:** 45 executable native functions across two libraries (16 RC3 and 29 RC4) and 83 policy entries or groups (40 historical named policies, 37 architectural groups and 6 assurance groups). This is 128 catalogue rows, not 128 independent executable rules. The mathematical vocabulary has 35 canonical operators, 37 executable aliases and 4 reference-only terms. An alias is not a separate operator.

[Complete Pāṇinian register: IDs, scope, source and tests](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/PANINIAN_RULE_REGISTER.csv) · [Complete SCL register: policies, functions, source and evidence](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/SCL_RULE_REGISTER.csv) · [Rule accounting](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/RC5_RULE_ACCOUNTING.md) · [Machine-readable counts](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/RULE_COUNTS.json) · [RC3 native library](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/language/rc3_rules.scl) · [RC4 native library](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/language/rc4_rules.scl) · [Mathematical vocabulary](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/MATH_VOCABULARY.json)

## Controlled ambiguity-resolution experiment

| Model interface | Without SCL | With repaired RC5 display | Paired gains | Paired losses |
| --- | ---: | ---: | ---: | ---: |
| ChatGPT (default web) | 24/30 | 30/30 | 6 | 0 |
| Grok (Expert) | 20/30 | 29/30 | 9 | 0 |
| Meta AI (Instant) | 19/30 | 30/30 | 11 | 0 |
| Total model–case outcomes | 63/90 | 89/90 | 26 | 0 |

The outcome was **correctly confirmed meaning after a distinguishing clarification**, not a correct guess, authorization, action completion or token savings. The 30 frozen fictional cases covered deadline scope, conditional scope, the meaning of “send,” and document versions. They were repeated across three model interfaces, not 90 independent cases. Grok's remaining miss turned the strict threshold “before 11:00” into “by 11:00.” The comparison used a saved no-SCL run, a later assisted run, scripted clarifications and one blinded AI-assisted adjudicator. This design does not isolate the wording repair, independently confirm human intent, establish performance on unrestricted prose, or demonstrate actual model-token savings. Only six question wordings changed from the preceding assisted run.

[Full method and graph](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/experiments/ambiguity-resolution-30.md) · [Graph image](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/experiments/ambiguity-resolution-30.png) · [Case-level outcome CSV](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/experiments/ambiguity-resolution-30.csv) · [Comparative protocol](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/RC5_COMPARATIVE_PROTOCOL.md)

## Verification and how to reproduce it

| Evidence | Result |
| --- | --- |
| Public source CI at the reviewed commit and after merging | 410 RC5 tests + 1,362 inherited source tests passed; 4 named fixture-dependent exclusions; 2,013 manifest hashes checked across 2,014 tracked paths |
| Earlier packaging audit | 1,770/1,770 unit regression tests; a different run and not added to public CI |
| Separate private historical replay | 68/68 inherited release-verification components; not part of public CI |

See the [reviewed-source CI](https://github.com/alankarkhara/Sanskrit-Computational-Language/actions/runs/48456928480), [post-merge CI](https://github.com/alankarkhara/Sanskrit-Computational-Language/actions/runs/48457713210), [public verifier source](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/verify_rc5_public.py) and [validation evidence](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/RC5_VALIDATION.md). The public gate was also reproduced from a fresh checkout of the tag. **Use a Git checkout, not the standalone Zenodo ZIP or tarball, for the full verifier.** The tag’s historical README and validation notes may show the older private gate; the public instructions below supersede it for this distribution.

```sh
git clone --branch v1.0.0-rc.5 --depth 1 https://github.com/alankarkhara/Sanskrit-Computational-Language.git scl-rc5
cd scl-rc5
git rev-parse --short HEAD  # expected 9a10bd0
# Use Python 3.13.5 in a clean virtual environment.
python -m pip install -r requirements-rc5.txt
PYTHONTZPATH='' python -B tools/rc5_quickstart.py
PYTHONTZPATH='' python -B verify_rc5_public.py --output ../rc5-public-verification
```

Use a fresh output directory outside the checkout. On PowerShell set `$env:PYTHONTZPATH = ''` before running the Python commands and omit the POSIX prefix. Fixtures and example keys are not for real authentication. The [SCL RC5 Instruction Lab](https://alankarkhara.github.io/Sanskrit-Computational-Language/simulator/rc5/) previews full review, hybrid review, and plain-prose fallback with fictional examples. It accepts up to 4,096 characters, runs in the browser, and does not send unsupported prose to an AI model or perform real actions. The [SCL RC4 Lab](https://alankarkhara.github.io/Sanskrit-Computational-Language/simulator/lab/) remains a separate legacy demo. Use the tagged SCL RC5 source and the quickstart above to reproduce the release checks.

## Citation, archive integrity and limits

Khara, A. S. S. (2026). *Sanskrit Computational Language (SCL)* (Version v1.0.0-rc.5) [Computer software]. Zenodo. [10.5281/zenodo.25031371](https://doi.org/10.5281/zenodo.25031371).

- Tagged commit: `9a10bd0844e95ae1fa00c59686cae86beea49b69`.
- Zenodo source ZIP SHA-256: `e08847fa7ee3b74992662ae107082c83c03626f688ce5670a19e5606203cfd07`.
- [All-versions DOI](https://doi.org/10.5281/zenodo.24708990) identifies the series. Cite the version DOI above when evaluating RC5. [Author ORCID](https://orcid.org/0009-0000-1757-6450) · [Citation file](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/CITATION.cff).
- Project-owned source is Apache-2.0; separate third-party terms and provenance limits apply. Documented Sanskrit-UFAL artifacts and private research captures are not included in the RC5 source archive. No exhaustive rights review, production assurance, or universal Sanskrit/English coverage is claimed.

[Third-party notices](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/THIRD_PARTY_NOTICES.md) · [Source exclusions](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/PUBLIC_SOURCE_EXCLUSIONS.json) · [Evidence exclusions](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/PUBLIC_EVIDENCE_EXCLUSIONS.json) · [Authority and security boundaries](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/RC5_SECURITY.md) · [Communication and replay](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/RC5_COMMUNICATION.md) · [Clarification](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/RC5_CLARIFICATION.md) · [Mathematical boundaries](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.5/docs/rc5/RC5_MATHEMATICS.md)
