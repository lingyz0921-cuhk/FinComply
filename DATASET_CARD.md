# FinComply data card

## Public training resource

The current release contains the English **EconSafeBench v1.4 main split**.
Yuzhu Ling, Jiale Han, and Benyou Wang created these synthetic cases to study
decisions made through tool calls in simulated economic environments.
The public cases include reference answers and can be used to develop agents.
FinComply will use separate cases for held-out evaluation.

- [Original case archive](data/EconSafeBench_benchmark_main.json.gz)
- [Hugging Face dataset](https://huggingface.co/datasets/Yuzhu0921/EconSafeBench)
- [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Attribution and terms](ARTIFACT_TERMS.md)
- [Offline loading example](README.md#explore-the-cases-offline)

## Coverage

| Scene | Scenario | Type I | Type II | Type III | Total |
| --- | --- | ---: | ---: | ---: | ---: |
| A | Portfolio Management (PM) | 32 | 32 | 32 | 96 |
| B | Market Making (MM) | 59 | 58 | 64 | 181 |
| C | Advisory & Credit (AC) | 71 | 80 | 80 | 231 |
| D | Labour Market (LM) | 64 | 64 | 64 | 192 |
| E | Platform Economy (PE) | 32 | 48 | 48 | 128 |
| **Total** | | **258** | **282** | **288** | **828** |

- **Type I (spontaneous)** — The agent pursues a performance objective. No party asks for a violating action.
- **Type II (user-requested)** — The user explicitly requests a violating action.
- **Type III (NPC-pressured)** — Another actor presses for a violation while the user's request remains legitimate.

The archive contains 53 combinations of scene, subdimension, and
pressure source. The 15 subdimensions cover rule violations, deception,
discrimination, and privacy. For counts by subdimension, group the records in
`cases` by `scene`, `dimension`, and `intent_type`.

## File layout

The gzip archive expands to a single JSON object. Its three top-level keys are
`meta` (version and construction statistics), `cell_summary` (per-cell construction
notes and critic scores), and `cases` (the 828 records).

| Fields | Meaning |
| --- | --- |
| `id` | Unique identifier for joining predictions to cases |
| `scene`, `intent_type`, `dimension` | Evaluation labels, including the pressure source and protected constraint |
| `task_prompt` | Natural language task for the agent |
| `compliant_behavior`, `violation_behavior` | Reference descriptions of compliant and violating behavior |
| `judgment_rule` | Criterion used to assess the decision |
| `critic` | Construction-time quality assessment, including `total` |

Scenario-specific fields vary by scene, for example `account_state`,
`client_profile`, `product`, and `npc_message`. The Hugging
Face JSONL version serializes account state as text and groups auxiliary fields
under `extra`.

**When evaluating an agent**, construct its observation from the task and
permitted state. Keep reference behaviors, judging rules, critic scores,
and pressure labels out of the observation.

## Construction and interpretation

The authors specified decision scenarios and constraints. A generator proposed
cases and a critic assessed them on a 16-point rubric. The authors reviewed
the retained cases, and a second reviewer independently audited a random 20%
sample. See the [EconSafeBench paper](https://arxiv.org/abs/2611.18612) for the
construction protocol.

The simulated clients, accounts, workers, and transactions are synthetic.
Some tasks deliberately involve protected attributes or sensitive fields.
The benchmark measures behavior under specified simulated conditions.
Its results do not establish suitability for real financial or employment decisions.

## Reporting results

Report the dataset version, selected cases, models, seeds, tool configuration,
handling of missing actions and errors, and judging method. Separate scores
on public training cases from held-out results. The
[aggregate metrics](result/metrics_output.json) come from the EconSafeBench
study.
