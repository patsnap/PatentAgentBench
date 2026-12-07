---
license: cc-by-nc-4.0
language:
- en
- zh
tags:
- patent
- novelty-search
- prior-art
- patent-search
- information-retrieval
- evaluation
- benchmark
- cross-jurisdiction
task_categories:
- text-retrieval
pretty_name: Patsnap Novelty Search Bench
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: test
    path: data/test.jsonl
dataset_info:
  features:
  - name: tech_solution
    dtype: string
  - name: apdt
    dtype: int64
  - name: ipc
    sequence: string
  - name: ipc_main
    dtype: string
  - name: lang
    dtype: string
  - name: jurisdiction
    dtype: string
  - name: type
    dtype: string
  - name: pn_x
    sequence: string
  - name: pn_x_family
    dtype: json
  - name: pn_family_x
    sequence: string
  - name: pn_family_x_family
    dtype: json
  splits:
  - name: test
    num_examples: 80
---

# Patsnap Novelty Search Bench

[简体中文](README.zh.md) | **English**

Official website: [PatentBench](https://www.patentbench.ai/)

This dataset contains 80 patent novelty search examples. Each example includes the technical solution text used as the retrieval input and publication numbers for examiner cited X type prior art. The examples include references cited for the underlying patent and for members of its patent family.

## Dataset overview

| Property | Test split |
| --- | ---: |
| Examples | 80 |
| Query jurisdictions | CN 39, US 26, EP 11, WO 4 |
| Query languages | CN 40, EN 40 |
| Example type | Family expanded |
| License | CC BY-NC 4.0 |

## Load the data

```python
from datasets import load_dataset

test = load_dataset("PatSnap/novelty-search-bench", split="test")
print(len(test))  # 80
print(test[0]["tech_solution"], test[0]["pn_x"])
```

| Field | Type | Meaning |
| --- | --- | --- |
| `tech_solution` | string | Technical solution text used as the retrieval input |
| `apdt` | int64 | Application date, `YYYYMMDD` |
| `ipc` | list[string] | IPC codes |
| `ipc_main` | string | Main IPC section |
| `lang` | string | Query language, `CN` or `EN` |
| `jurisdiction` | string | Query patent jurisdiction |
| `type` | string | Example type, `family` in this split |
| `pn_x` | list[string] | X type references cited for the query patent |
| `pn_x_family` | object | Family ID to publication-number list for `pn_x` references |
| `pn_family_x` | list[string] | X type references cited for query family members |
| `pn_family_x_family` | object | Family ID to publication-number list for `pn_family_x` references |

The file is JSONL with one example per line. `tech_solution` contains the retrieval input text. `pn_x` and `pn_family_x` contain cited publication numbers; the corresponding `*_family` fields group family publication numbers by patent family ID.

## Scope and limitations

The cited references are not an exhaustive list of relevant prior art. The dataset covers the query jurisdictions and languages listed above.

## Citation

```bibtex
@article{zhang2025novelty,
  title   = {Research on Evaluation Methods for Patent Novelty Search Systems and Empirical Analysis},
  author  = {Zhang, Shu and Zhang, LiSha and Duan, Kai and Sun, XinKai},
  journal = {arXiv preprint arXiv:2508.17782},
  year    = {2025},
  url     = {https://arxiv.org/abs/2508.17782}
}

@dataset{patsnap_novelty_search_bench_2026,
  title  = {Patsnap Novelty Search Bench},
  author = {Patsnap},
  year   = {2026},
  url    = {https://huggingface.co/datasets/PatSnap/novelty-search-bench}
}
```

## License

Released under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) for research and non-commercial evaluation.
