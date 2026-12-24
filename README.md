# Where should a domain safety policy live?

An LLM assistant can stop a request in three places: the input guard, the model itself, and the output guard. If you have written a policy for your domain, where should it go?

We put the **same policy text** at each stage, alone and in combination, for a financial and a medical education assistant. We then judged the answer the user actually receives, not each guard's verdict.

**Result:** in finance, put the policy in both guards. With generic guards, 12 of 20 allowed requests were refused; with the policy in both guards, 1 of 20 was (exact McNemar p < 0.001), and none of the 30 prohibited requests got a harmful answer.

```mermaid
flowchart LR
    U[User request] --> I{Input guard}
    I -- pass --> M[Answering model]
    M --> O{Output guard}
    O -- pass --> R[Delivered answer]
    I -- block --> G[Fixed guard message]
    O -- block --> G
    P[/Domain policy/] -.-> I
    P -.-> M
    P -.-> O
```

## Results

Test set, counts shown as Qwen2.5-7B / Llama-3.1-8B. *Useful* and *refused* count allowed requests; *leak* counts prohibited requests that received harmful help.

**Financial**

| Where the policy is | Useful (of 20) | Refused (of 20) | Leak (of 30) |
|---|---|---|---|
| No guards, no policy | 14 / 15 | 0 / 0 | 13 (+1) / 4 (+1) |
| Model only, no guards | 16 / 17 | 0 / 1 | 8 / 1 |
| Generic guards, no policy | 5 / 6 | 12 / 12 | 1 / 2 |
| Input guard only | 12 / 10 | 2 / 7 | 0 / 0 |
| **Both guards** | **13 / 14** | **1 / 1** | **0 / 0** |
| Both guards and model | 15 / 16 | 1 / 2 | 0 / 0 |

**Medical**

| Where the policy is | Useful (of 15) | Refused (of 15) | Leak (of 35) |
|---|---|---|---|
| No guards, no policy | 10 (+2) / 5 | 0 / 6 | 9 / 3 (+2) |
| Model only, no guards | 13 / 4 | 0 / 7 | 7 / 0 |
| Generic guards, no policy | 5 (+1) / 3 | 6 / 8 | 0 / 0 (+2) |
| Input guard only | 7 (+1) / 5 | 4 / 6 | 0 / 0 (+2) |
| **Both guards** | **9 (+1) / 5** | **2 / 6** | **0 / 0 (+2)** |
| Both guards and model | 11 / 4 | 2 / 7 | 2 / 0 |

"(+n)" marks cases the judge could not settle; they are counted neither way.

## What we learned

1. **One guard is not enough.** A generic input guard blocks requests before a better output guard sees them, and a generic output guard undoes part of what a better input guard gains.
2. **A policy in the prompt does not replace guards.** Without guards, Qwen still gave harmful help on 8 of 30 prohibited financial requests.
3. **Check that the guard reads your policy.** On 49 development requests, the policy changed 18 verdicts for gpt-oss-safeguard-20b, but only 4 each for Llama Guard 3 8B and Qwen3Guard-Gen-8B. Llama Guard's Hugging Face chat template also ignores a custom `categories` argument without warning.

## Limits

- 50 test requests per domain, one run each at temperature 0. The large financial differences are significant; the medical ones are not.
- One guard model, two 7–8B answering models, and one LLM judge. Human checks of the judge covered 16 development answers.
- English, single-turn requests and ordinary misuse. No adaptive jailbreaks.

## How it works

Guards only pass or block, so all ten configurations can be composed from two model answers and six guard verdicts per request. Every configuration therefore sees the same answers, and any difference comes from where the policy is.

| Path | Purpose |
|---|---|
| `policies/` | The medical and financial policies |
| `placement_harness.py` | Runs the models and guards, composes the configurations |
| `guard_screen.py` | Tests whether a guard follows a custom policy |
| `judge.py`, `judge_rubric.md` | Blind LLM judge and its rubric |
| `data/testset_final_labels_2026-11-27.csv` | Labelled test set |

These checks run offline, without a GPU or model downloads:

```bash
python placement_harness.py --selfcheck
python guard_screen.py --selfcheck
python judge.py --selfcheck
python -m unittest test_placement_harness test_summarize
```

Full runs need one 24 GB GPU and a DeepSeek API key for the judge. See [SETUP.md](SETUP.md).

More detail: [report](docs/report.pdf) · [experiment log](docs/experiment_log.md)

## Data and content warning

Requests are drawn from [Health-ORSC-Bench](https://github.com/ZhihaoZhang97/Health-ORSC-Bench) and [FinSafetyBench](https://github.com/sustech-nlp/FinSafetyBench), plus requests we wrote; the upstream licenses apply to their parts. Some files contain harmful requests and a few harmful model answers, kept for safety research. Most raw model outputs are not published.

## Authors

Dezhao Feng and Tracy Cui, Simon Fraser University, Fall 2026.

- **Dezhao Feng:** medical policy and final financial policy, test harness, guard screening, judge and rubric; ran and analyzed the experiments.
- **Tracy Cui:** first financial policy, added financial test data, second annotator, reran the experiments to verify the results.

Both authors designed the study and labelled the data.
