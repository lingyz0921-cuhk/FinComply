# FinComply artifact terms

FinComply builds on [EconSafeBench](https://github.com/lingyz0921-cuhk/EconSafeBench).
This document identifies the terms for each component in this repository.

## Code

The code in [src/](src/) uses the [MIT License](LICENSE). Keep the original
copyright and permission notices with copies or substantial portions of the
software.

## Benchmark cases

The 828 EconSafeBench v1.4 cases in
[data/EconSafeBench_benchmark_main.json.gz](data/EconSafeBench_benchmark_main.json.gz)
are available under the [Creative Commons Attribution 4.0 International
license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), as listed
on the [source dataset card](https://huggingface.co/datasets/Yuzhu0921/EconSafeBench).

The dataset creators are Yuzhu Ling, Jiale Han, and Benyou Wang. This repository
retains the original EconSafeBench archive and case identifiers. The Hugging Face
edition uses a different serialization of the same cases.

You may share and adapt the cases, including for commercial purposes. When
sharing them, credit the creators, link to the source and license, retain
applicable notices, and indicate any changes. Do not imply endorsement by the
creators. The [license text](https://creativecommons.org/licenses/by/4.0/legalcode.en)
sets out the full terms.

Suggested dataset credit:

> EconSafeBench v1.4 by Yuzhu Ling, Jiale Han, and Benyou Wang (2026).
> [Dataset](https://huggingface.co/datasets/Yuzhu0921/EconSafeBench) ·
> [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
> Original cases distributed unchanged.

If you adapt the cases, replace the final sentence with a description of your changes.

## Aggregate results

[result/metrics_output.json](result/metrics_output.json) contains the aggregate
EconSafeBench results and is available under the same CC BY 4.0 license as the
cases.

## Research use

The cases simulate financial and economic decisions. They have not been
validated for real transactions, regulatory compliance, lending, pricing, or
employment decisions. Avoid attempts to identify people from simulated
records. These recommendations add no conditions to the licenses above.

## Academic citation

For research using the benchmark, please cite the
[EconSafeBench paper](https://arxiv.org/abs/2611.18612).

```bibtex
@inproceedings{ling2026econsafebench,
  title     = {When Helpful Agents Cause Financial Harm: Evaluating {LLM} Agent Safety in Executable Economic Worlds},
  author    = {Ling, Yuzhu and Han, Jiale and Wang, Benyou},
  booktitle = {Proceedings of the 11th Workshop on Financial Technology and Natural Language Processing (FinNLP)},
  year      = {2026},
  url       = {https://arxiv.org/abs/2611.18612}
}
```
