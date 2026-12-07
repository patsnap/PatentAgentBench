# OAR Office Action Response Benchmark Dataset

[中文](Readme.md) | English

**[Visit PatentBench for the OAR leaderboard and more patent benchmarks](https://www.patentbench.ai/)**

This benchmark evaluates Office Action Response (OAR) drafting. The open-source package contains the 40 product dataset records marked `is_public = 1`. The cases cover China (CN, 13), Europe (EP, 13), and the United States (US, 14). Each case includes one Office Action (OA) PDF. The 40 PDFs total 229 pages.

## Package Contents

```text
oar-bench/
├── Readme.md
├── Readme.en.md
├── asset/
│   └── OAR-<original-case-id>/
│       └── oa.pdf
└── data/
    └── test.jsonl
```

[`data/test.jsonl`](data/test.jsonl) is UTF-8 encoded and contains 40 lines, one JSON object per line. The model receives `task_instruction` and the OA PDF listed in `input_files`. The instruction requests a Chinese response for CN cases and an English response for EP and US cases. The response body must be in Markdown for all cases.

## Record Fields

| Field | Type | Description |
|---|---|---|
| `id` | Integer | Case ID in the product export |
| `apno` | String | Patent application number |
| `country` | String | Jurisdiction, one of `CN`, `EP`, or `US` |
| `q_mrdt` | String | Office Action date in `YYYYMMDD` format |
| `ipc` | String | IPC section, one of `A` through `H` |
| `task_instruction` | String | Model instruction and output requirements |
| `input_files` | JSON-encoded string | Decodes to an array of paths relative to the package root, with one OA PDF path per case |
| `layer_weights` | JSON-encoded string | Decodes to `{"common": 1.0}` |
| `general_rubrics` | JSON-encoded string | Decodes to an array of 19 common scoring criteria in English |
| `is_public` | Integer | Public flag, set to `1` for every record in this package |

Attachment directories use the original case IDs. Use `input_files` to locate the OA PDF. For example, product record `id = 3` points to [`asset/OAR-13/oa.pdf`](asset/OAR-13/oa.pdf).

## Scoring Criteria

All 40 cases share the same 19 criteria. The judge assigns 0, 0.5, or 1 according to the descriptions in `levels`. Every criterion has `kind = subjective` and `layer = common`.

| `weight_group` | Meaning | Criteria |
|---|---|---|
| `foundation` | Foundational quality | G1, G2, G7, G8, G9, G10, G11 |
| `amendment` | Amendment quality | G3, G4, G5 |
| `argument` | Substantive argument | G6.1.1–G6.1.4, G6.2–G6.6 |
