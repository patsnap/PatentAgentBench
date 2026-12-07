<div align="center">

# 专利防侵权检索评测数据集

面向发明与实用新型专利防侵权（Freedom to Operate, FTO）检索系统的公开 Benchmark，
以技术方案文本为检索输入，以已知风险专利为标准答案。

**简体中文** · [English](./README_EN.md)

官方网站：[PatentBench](https://www.patentbench.ai/)

[下载公开数据集](./data/test.jsonl)

</div>

## 数据集简介

本数据集用于评估 AI Agent、检索模型和传统专利检索系统发现潜在侵权风险专利的能力。
每条样本包含待检索的技术方案文本、目标国家或地区、IPC 主分类部，以及已知风险专利的
申请号、国家或地区和语言信息。

公开版本包含 **60 条**诉讼案例，覆盖 CN、US、EP 及 IPC 的 A–H 八个部。

## 这份数据可以用来评估什么

| 能力 | 说明 |
| --- | --- |
| FTO 风险专利检索 | 给定技术方案文本和目标国家或地区，系统能否找到已知风险专利 |
| 排序与召回 | 衡量已知风险专利在检索结果中的命中和覆盖程度 |
| 系统横向对比 | 在同一份数据和同一套指标下比较不同模型、Harness、Agent 或检索系统 |

## 数据概览

| 指标 | 数值 |
| --- | ---: |
| 公开样本 | 60 |
| 国家或地区 | 3（CN、US、EP） |
| IPC 部 | 8（A–H） |
| 风险专利记录条目 | 126 |
| 去重后的风险专利申请号 | 123 |
| 平均每条样本的风险专利记录数 | 2.10 |
| 含多个风险专利记录的样本 | 31（51.7%） |

### 国家或地区分布

| 国家或地区 | 样本数 | 占比 |
| --- | ---: | ---: |
| CN | 30 | 50% |
| US | 16 | 26.7% |
| EP | 14 | 23.3% |

### IPC 部分布

| IPC 部 | A | B | C | D | E | F | G | H |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 样本数 | 15 | 9 | 3 | 1 | 4 | 9 | 8 | 11 |

### 每条样本的风险专利记录数

| 记录数 | 1 | 2 | 3 | 4 | 5+ |
| --- | ---: | ---: | ---: | ---: | ---: |
| 样本数 | 29 | 16 | 6 | 2 | 7 |

同一样本中的标准答案按 `lang`、`country`、`apno` 的组合唯一。

## 文件

| 文件 | 说明 |
| --- | --- |
| [`data/test.jsonl`](./data/test.jsonl) | 60 条公开 Benchmark 数据，一行一个 JSON 对象 |
| [`README.md`](./README.md) | 中文介绍 |
| [`README_EN.md`](./README_EN.md) | English documentation |

数据文件使用 UTF-8 编码。每个物理行都是一个完整 JSON 对象，可以流式读取，无需
一次性加载全部数据。

## 数据结构

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `case_id` | string | 稳定的样本标识（UUID） |
| `type` | string | 案例类型，当前为 `litigation`（诉讼案例） |
| `technical_text` | string | 用作检索输入的技术方案文本；中文 30 条、英文 30 条 |
| `related_patent_detail` | array[object] | 已知风险专利标准答案列表 |
| `ipc_main` | string | IPC 主分类部，取值为 A–H |
| `country` | string | 检索目标国家或地区，当前为 CN、US 或 EP |

### `related_patent_detail` 嵌套字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `country` | string | 风险专利的国家或地区代码 |
| `lang` | string | 评测用标准化语言代码；CN 为 CN，EP 为 EN，当前 US 为 EN |
| `apno` | string | 风险专利申请号，用作评测匹配标识 |

公开数据中的 126 条风险专利记录均具有非空 `country`、`lang` 和 `apno`。

## 记录示例

下面的示例仅展示结构，标识符、申请号和技术文本均为占位内容：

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

## 快速开始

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

## 使用限制

- 数据集评估的是风险专利检索能力，不直接评估侵权比对、权利要求解释或最终法律意见。
- 标准答案是各场景中已知并经标注的风险专利，不代表所有可能相关的风险专利。
- 数据集及模型输出不能替代专利律师或其他专业人员的法律判断。
