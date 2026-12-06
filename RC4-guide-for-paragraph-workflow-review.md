[Download the RC4 research ZIP and release notes](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.4) · [Project website](https://alankarkhara.github.io/Sanskrit-Computational-Language/)

RC4 extends RC3 from individual ambiguities to paragraph-level workflow review. For its controlled paragraph fragment, SCL retains competing interpretations, asks the smallest next question that changes the plan, or explains the conflict. It does not silently select an object ID, widen a deadline, or reschedule an action.

### Worked example

Sita is asked to share a draft with Rama at 17:30 UTC, before 18:00, and Rama is asked to read it at 18:15. If the deadline governs both actions, the read conflicts with the cutoff. If it governs only the share, SCL still distinguishes scheduled order from a requirement that sharing actually succeed. Identical drafts retain distinct IDs. Answers are tied to the active clarification; stale answers are rejected. Resolving the final reading enters review, not approval or execution.

### What changed

- **Workflow semantics:** Explicit and inherited scope, local exceptions, guarded branches, typed object identities, planned order versus verified success, and separate policy and actor approval.
- **Sanskrit grammar:** Bounded case and roles, voice and person, noun and verb inflection, selected sandhi and inverse analysis, compounds, nonfinite relations and causal-role contrasts. The catalog separates Pāṇinian references, contextual examples and SCL policies; it does not count references as complete implementations.
- **Vocabulary and computation:** Audits cover 19 workflow surface forms, 288 nominal cells and 37 math/compute aliases. Exact numeric and collection operations require declared imports; reference-only concepts cannot execute.
- **Evidence:** Source wording, candidate readings, clarifications, admitted plans and execution records stay distinct. Two-agent examples run as local peers with fictional state, not independent LLMs or live operations.

### Verification

| Check | Result |
|---|---|
| Clean-extraction regression suite | 1,366/1,366 on Python 3.12 and 3.13 |
| Controlled language contract | 17/17 |
| Stepwise workflow demonstrations | 9/9 |
| Separately frozen, developer-authored cases | 12/12 plus 2/2 safe rejections |
| Preservation | Exact RC1 and RC2 snapshots; 476 RC3 file pins matched |

These results do not establish unrestricted prose understanding, exhaustive Sanskrit coverage, or readiness for external automation. RC4 is research software with a local simulator, not a live scheduler.

### Reproduce the results

Extract **SCL_v1.0.0-rc.4_Final_Research_Release.zip**, then read `RC4_START_HERE.md` and run the gate with a fresh output directory.

```sh
python -m pip install -r requirements-rc4.txt
python -B verify_rc4.py --output ../rc4-verification
```

**Research ZIP SHA-256:** `e4f707e9dd0075eed8d568e4be3f76b4fe89e916e2b872f03374254f2868d29b`

[RC4 source](https://github.com/alankarkhara/Sanskrit-Computational-Language/tree/v1.0.0-rc.4/rc4) · [Rule and vocabulary catalog](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.4/rc4/docs/RC4_RULE_AND_VOCABULARY_CATALOG.md) · [RC3 predecessor](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.3)

Alankar Sukhdev Singh Khara · Apache-2.0 · Research pre-release

### Zenodo archive and citation

Khara, A. S. S. (2026). *Sanskrit Computational Language (SCL)* (v1.0.0-rc.4) [Computer software]. Zenodo. [10.5281/zenodo.24884508](https://doi.org/10.5281/zenodo.24884508).

Cite the version you evaluated: [RC4](https://doi.org/10.5281/zenodo.24884508) · [RC3](https://doi.org/10.5281/zenodo.24857216) · [RC2](https://doi.org/10.5281/zenodo.24709063) · [RC1](https://doi.org/10.5281/zenodo.24708992). The [all-versions DOI](https://doi.org/10.5281/zenodo.24708990) refers to the software series.