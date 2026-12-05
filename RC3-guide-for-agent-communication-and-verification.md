Sanskrit Computational Language (SCL) is being developed as a language that AI agents can use directly with people and with one another. RC2 studied how an agent could turn a supported request into an approved plan. RC3 connects that plan to an ordered sequence of actions. A second agent can check which object each action concerned, what permission applied and what the execution record says happened. [Download the RC3 research release](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.3).

## A task shared by two agents

Suppose one agent asks another, “Give the letter to Rama, then read it.” The registry contains two letters with identical text. The receiving agent can identify the recipient from the giving clause, but the description alone cannot identify the letter. In the supported English interface, SCL asks for its registry ID. If the reader is unspecified, that role can also be clarified. The requester reviews the resolved plan before approval. Selecting a letter identifies the object. Permission to deliver it and permission to read it are checked separately.

| Delivery | Read | What the requesting agent can report after replay |
|---|---|---|
| Failed | Blocked | Delivery failed, so the dependent read never ran. |
| Completed | Denied | The selected letter reached the recipient. Permission to read it was denied. |
| Completed | Completed | Both actions completed for the selected letter. |

The longer-term goal is for independently built agents to use this exchange when delegating work. RC3 offers a local, signed simulation in which developers can implement and test their part of that exchange. [Agent protocol](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.3/docs/PROTOCOL_V1_RC.md) · [Give-and-read API](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.3/RELEASE_RC3.md).

## What grammar contributes and what SCL adds

Pāṇinian kāraka analysis helps bind the participants in a supported clause, including who acts (*kartā*), what the action concerns (*karman*) and who receives the object (*sampradāna*). A grammatical role alone cannot settle which of two identical letters the sender intended or whether its recipient may read it. SCL uses registry IDs, clarification, signed approvals and replay to answer those questions across steps.

RC3 includes 15 operational rules authored in SCL. Programs import them with `(upayoga rc3_rules)`. The handover example tests two receipts. The first names the selected letter and recipient. The second names the other letter and fails the check. [Operational rules and executable examples](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.3/SCL_OPERATIONAL_RULES.md).

## Working beyond two actions

An implementer can review, execute and replay an ordered document workflow through `core080.rc3`. Declarative verbs specify arguments and effects, and each step uses the state left by earlier steps. Typed workflows support operations such as observing, sharing or transferring declared objects. A reviewer can query a verified snapshot with `held_by` or `is_on`, including the initial state at step zero. The Sanskrit give-and-read frontend recognizes *dadāti* and *paṭhati* in its supported fragment. Additional types and operations use structured input. [Workflow guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.3/WORKFLOW_START_HERE.md) · [Declarative verbs](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.3/DECLARATIVE_START_HERE.md) · [Typed objects and predicates](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.3/TYPED_OBJECTS_START_HERE.md).

## What the tests established

Across 384 resolved give-and-read cases, execution and replay agreed with a separately written finite specification. The outcomes were 192 failed deliveries with blocked reads, 96 completed deliveries with denied reads, and 96 cases in which both actions completed. The study recorded zero counterexamples. All 12 unresolved-reference cases prompted for clarification and were counted separately.

| Property | Passing checks |
|---|---:|
| Changing nominal word order preserves the roles | 64 / 64 |
| Actions retain the selected object’s identity | 384 / 384 |
| Failed delivery blocks the dependent read | 192 / 192 |
| A denied read preserves the completed delivery | 96 / 96 |
| Replay agrees with the finite specification | 384 / 384 |

The release also passed 660 regression tests, 64 bilingual four-action cases, 38 declarative-verb checks and 33 typed-object checks. These counts measure the engine on the documented tasks. Independent model prediction asks a different question: can an agent infer the outcome before it sees the replay? The package includes blind inputs for that experiment. Human annotation is a separate evaluation. [Release evidence](https://github.com/alankarkhara/Sanskrit-Computational-Language/tree/v1.0.0-rc.3/release_evidence) · [Research materials](https://github.com/alankarkhara/Sanskrit-Computational-Language/tree/v1.0.0-rc.3/research).

## Reproduce RC3

Download the research ZIP from the release page. Extract it and open the directory containing `verify_rc3.py`. Run the commands below with a fresh output directory. The handover example evaluates the two receipts described above. The verification command writes reports that another researcher can inspect.

```sh
python -m pip install -r requirements-rc2.txt
python core080_cli.py core080/examples/rc3_handover.scl
python verify_rc3.py --output ../rc3-verification
```

Inspect the per-case observations, property counts, replay transcripts and counterexample report. When reporting results, cite the [RC3 Zenodo archive](https://doi.org/10.5281/zenodo.24857216) and record the Python version used for the run. [Tagged implementation guide](https://github.com/alankarkhara/Sanskrit-Computational-Language/blob/v1.0.0-rc.3/RC3_START_HERE.md) · [Release and archive checksum](https://github.com/alankarkhara/Sanskrit-Computational-Language/releases/tag/v1.0.0-rc.3).

## Citation

Khara, A. S. S. (2026). *Sanskrit Computational Language (SCL)* (v1.0.0-rc.3) [Computer software]. Zenodo. [10.5281/zenodo.24857216](https://doi.org/10.5281/zenodo.24857216).

Use the DOI for the exact release evaluated: [RC3](https://doi.org/10.5281/zenodo.24857216) · [RC2](https://doi.org/10.5281/zenodo.24709063) · [RC1](https://doi.org/10.5281/zenodo.24708992). Use the [all-versions DOI](https://doi.org/10.5281/zenodo.24708990) when citing the software series.
