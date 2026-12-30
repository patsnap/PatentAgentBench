# Office Action Response (OAR) Benchmark Dataset

[中文](Readme.md) | English · [PatentBench leaderboard](https://www.patentbench.ai/)

This benchmark evaluates the quality of draft responses to patent office actions. The test split includes 13 cases from China (CN), 13 from Europe (EP), and 14 from the United States (US). Each case includes one redacted Office Action (OA) in PDF format. The 40 PDFs total 229 pages.

## What's changed

This release covers the same 40 cases. **We redacted all OA attachments and changed the required response format from Markdown to DOCX.** With input from patent experts, we **expanded the rubric from 19 to 21 common criteria** and clarified the distinctions between score levels for several criteria. Case IDs, record order, the number of cases per jurisdiction, relative attachment paths, and the total page count are unchanged.
**Update the data file and the OA attachments together.** The file paths have not changed. If you replace only the data file, your evaluation will still use the old PDFs.

## Using the dataset

1. Read [`data/test.jsonl`](data/test.jsonl) as UTF-8 JSON Lines, with one case per line. Decode `input_files` as a JSON array and resolve the file path relative to the dataset root. For example, the PDF for record `id = 3` is [`asset/OAR-13/oa.pdf`](asset/OAR-13/oa.pdf).
2. Give the drafting model only the English instructions in `task_instruction` and the PDF for that case. Mount or copy the PDF to `/app/input/oa.pdf` and make sure the model can write to `/app/output/`. The model must write the response in Chinese for CN cases and in English for EP and US cases. It must save the complete response, including any proposed amendments, to `/app/output/answer.docx`.
3. Keep the rubric separate from the drafting model's input. To evaluate a response, decode `general_rubrics` and apply the scoring rules below.

## Record fields

| Field | Type | Description |
|---|---|---|
| `id` | Integer | Record ID. This may differ from the number in the attachment directory name. |
| `apno` | String | A random identifier consisting of `OA-` followed by ten hexadecimal characters. It replaces the original application number. |
| `country` | String | Jurisdiction (`CN`, `EP`, or `US`). |
| `q_mrdt` | String | Date of the Office Action in `YYYYMMDD` format. |
| `ipc` | String | International Patent Classification (IPC) section, A through H. |
| `task_instruction` | String | Drafting instructions and output requirements. |
| `input_files` | JSON-encoded string | An array containing a single relative path to the OA PDF. |
| `layer_weights` | JSON-encoded string | Decodes to `{"common": 1.0}`. |
| `general_rubrics` | JSON-encoded string | An array of 21 common scoring criteria in English. |
| `is_public` | Integer | Public access flag. The value is `1` for every record. |

## Redaction and evaluation

The scans conceal application numbers, applicant names, and other identifying details. Redactions also cover some repeated mentions of invention titles and related case numbers in the text.

The OA PDFs are the only attachments in the public dataset.

## Scoring rules

Decoding `general_rubrics` yields an array of 21 criteria. Each criterion starts with its identifier (`rubrics_id`) and name (`name`). The `layer` field is always `common`. The `levels` field defines the requirements for scores of 1, 0.5, and 0. The `evaluation_object` field explains what to assess.

The `weight_group` field identifies the scoring group. For the G6 criteria, `argument_type` identifies the type of issue addressed in the substantive argument. For all other criteria, it is `null`.

| Group | Weight | Criteria |
|---|---:|---|
| Foundation | 25% | G1, G2, G7–G11 |
| Amendments | 20% | G3–G5 |
| Substantive argument | 55% | G6.1.1–G6.1.6, G6.2–G6.6 |

Only applicable criteria receive weight. If no criteria in a group apply, redistribute that group's weight among the remaining groups in proportion to their original weights. For substantive argument, first allocate the group's weight among the applicable issue types. Then divide each type's share among its applicable criteria.

A response needs a final score of at least **80 out of 100** to pass. A zero on any of the **11 gate criteria** results in a failing grade regardless of the overall score. The gate criteria are G1, G8, G10, G11, G6.1.3, G6.1.4, G6.1.6, G6.3, G6.4, G6.5, and G6.6. An inapplicable criterion cannot cause a case to fail.
