# OAR 审查意见答复基准数据集

中文 | [英文版](Readme.en.md)

**[访问 PatentBench 官网，查看 OAR 排行榜和更多专利评测](https://www.patentbench.ai/)**

本数据集用于专利审查意见答复（Office Action Response，OAR）任务。开源包包含产品数据中标记为 `is_public = 1` 的 40 条案例。其中中国（CN）13 条、欧洲（EP）13 条、美国（US）14 条。每条案例提供一份审查意见通知书（OA）PDF，40 份 PDF 共 229 页。

## 文件结构

```text
oar-bench/
├── Readme.md
├── Readme.en.md
├── asset/
│   └── OAR-<原案例编号>/
│       └── oa.pdf
└── data/
    └── test.jsonl
```

[`data/test.jsonl`](data/test.jsonl) 使用 UTF-8 编码，每行是一个完整的 JSON 对象，共 40 行。每条案例的模型输入由 `task_instruction` 和 `input_files` 中列出的 OA PDF 组成。CN 案例要求中文答复，EP 和 US 案例要求英文答复，均输出 Markdown 正文。

## 数据字段

| 字段 | 类型 | 含义 |
|---|---|---|
| `id` | 整数 | 产品导出的案例编号 |
| `apno` | 字符串 | 专利申请号 |
| `country` | 字符串 | 法域，取值为 `CN`、`EP` 或 `US` |
| `q_mrdt` | 字符串 | 审查意见日期，格式为 `YYYYMMDD` |
| `ipc` | 字符串 | IPC 部，取值为 `A` 至 `H` |
| `task_instruction` | 字符串 | 给模型的任务指令及输出要求 |
| `input_files` | JSON 编码的字符串 | 解码为相对于数据包根目录的文件路径数组，每条包含一个 OA PDF 路径 |
| `layer_weights` | JSON 编码的字符串 | 解码为 `{"common": 1.0}` |
| `general_rubrics` | JSON 编码的字符串 | 解码为 19 项英文通用评分指标的数组 |
| `is_public` | 整数 | 公开标记，开源包内均为 `1` |

附件目录使用原案例编号。请以 `input_files` 为准定位附件。例如，产品记录 `id = 3` 对应的文件是 [`asset/OAR-13/oa.pdf`](asset/OAR-13/oa.pdf)。

## 评分标准

40 条案例共用 19 项通用评分指标，由评审模型按 `levels` 中的描述给出 0、0.5 或 1 分。各指标的 `kind` 均为 `subjective`，`layer` 均为 `common`。

| `weight_group` | 含义 | 指标 |
|---|---|---|
| `foundation` | 基础质量 | G1、G2、G7、G8、G9、G10、G11 |
| `amendment` | 修改质量 | G3、G4、G5 |
| `argument` | 实质论证 | G6.1.1–G6.1.4、G6.2–G6.6 |

