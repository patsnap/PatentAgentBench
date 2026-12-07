<div align="center">

# FTO Patent Search Benchmark

A public benchmark for invention and utility-model Freedom to Operate (FTO)
search. Each case uses a technical description as the query and known risk
patents as the ground truth.

[简体中文](./README.md) · **English**

Official website: [PatentBench](https://www.patentbench.ai/)

[Download the public dataset](./data/test.jsonl)

</div>

## Overview

This dataset evaluates whether AI agents, retrieval models, and traditional
patent-search systems can discover patents that present potential infringement
risk. Each sample contains a technical description, a target jurisdiction, a
main IPC section, and known risk-patent application numbers with jurisdiction
and language metadata.

The public release contains **60 litigation cases** across CN, US, and EP,
covering all eight IPC sections from A to H.

## What This Dataset Helps Evaluate

| Capability | Description |
| --- | --- |
| FTO risk-patent retrieval | Given a technical description and target jurisdiction, can the system retrieve known risk patents? |
| Ranking and recall | Measure how well search results cover known risk patents |
| Cross-system comparison | Compare models, harnesses, agents, or retrieval systems on the same cases and metrics |

## Dataset at a Glance

| Metric | Value |
| --- | ---: |
| Public cases | 60 |
| Jurisdictions | 3 (CN, US, and EP) |
| IPC sections | 8 (A–H) |
| Risk-patent entries | 126 |
| Unique risk-patent application numbers | 123 |
| Average risk-patent entries per case | 2.10 |
| Cases with multiple risk-patent entries | 31 (51.7%) |

### Jurisdiction Distribution

| Jurisdiction | Cases | Share |
| --- | ---: | ---: |
| CN | 30 | 50% |
| US | 16 | 26.7% |
| EP | 14 | 23.3% |

### IPC Section Distribution

| IPC section | A | B | C | D | E | F | G | H |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Cases | 15 | 9 | 3 | 1 | 4 | 9 | 8 | 11 |

### Risk-Patent Entries per Case

| Number of entries | 1 | 2 | 3 | 4 | 5+ |
| --- | ---: | ---: | ---: | ---: | ---: |
| Cases | 29 | 16 | 6 | 2 | 7 |

Within each case, each combination of `lang`, `country`, and `apno` is unique.

## Files

| File | Description |
| --- | --- |
| [`data/test.jsonl`](./data/test.jsonl) | 60 public benchmark cases, one JSON object per line |
| [`README.md`](./README.md) | Chinese documentation |
| [`README_EN.md`](./README_EN.md) | English documentation |

The dataset is UTF-8 encoded. Every physical line is a complete JSON object, so
the file can be streamed without loading the entire dataset into memory.

## Schema

| Field | Type | Description |
| --- | --- | --- |
| `case_id` | string | Stable case identifier (UUID) |
| `type` | string | Case type, currently `litigation` |
| `technical_text` | string | Technical description used as the retrieval query; 30 Chinese and 30 English texts |
| `related_patent_detail` | array[object] | Ground-truth list of known risk patents |
| `ipc_main` | string | Main IPC section, from A to H |
| `country` | string | Target jurisdiction, currently CN, US, or EP |

### Nested Fields in `related_patent_detail`

| Field | Type | Description |
| --- | --- | --- |
| `country` | string | Jurisdiction code of the risk patent |
| `lang` | string | Normalized evaluation-language code: CN for CN, EN for EP and current US records |
| `apno` | string | Risk-patent application number used for evaluation matching |

All 126 public risk-patent entries have non-empty `country`, `lang`, and
`apno` values.

## Example Record

The following example shows the structure only. The identifiers, application
number, and technical text are placeholders.

```json
{
  "case_id": "00000000-0000-0000-0000-000000000000",
  "type": "litigation",
  "technical_text": "A device comprising ...",
  "related_patent_detail": [
    {
      "country": "US",
      "lang": "EN",
      "apno": "US00000000"
    }
  ],
  "ipc_main": "G",
  "country": "US"
}
```

## Quick Start

```python
import json
from pathlib import Path

dataset_path = Path("data/test.jsonl")

with dataset_path.open(encoding="utf-8") as file:
    records = [json.loads(line) for line in file if line.strip()]

assert len(records) == 60

first_case = records[0]
print(first_case["case_id"], first_case["type"])
print(first_case["technical_text"])
print(first_case["related_patent_detail"])
```

## Limitations and Responsible Use

- The dataset evaluates risk-patent retrieval, not infringement mapping, claim
  construction, or the quality of a final legal opinion.
- The ground truth contains known annotated risk patents for each scenario and
  does not represent every patent that could potentially be relevant.
- Neither the dataset nor model output is a substitute for professional legal
  judgment by patent counsel or other qualified practitioners.
