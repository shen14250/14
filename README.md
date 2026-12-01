# Nanopublication 抽取 Skill（nanopub-extractor）

把论文关键结论拆成**可独立判断真假的科研断言**，为每条绑定**最小充分证据**与**原文位置**，导出**可机器读取**的 Nanopublication 结构。重点解决四个难点：

| 难点 | 机制 |
|-|-|
| 拆得细 | 主语+受控关系词+宾语+条件/限定，一条断言只表达一个可验证命题 |
| 对得上 | 每条断言绑定最小充分证据片段 + `anchor`，区分 direct/indirect |
| 追得回 | 断言→证据→论文→作者→年份→版本的完整来源链路 |
| 读得懂 | 受控字段 + 受控关系词表 + JSON 序列化（可选 .trig RDF） |

## 目录

```
SKILL.md                      Skill 本体（规则、工作流、质量检查、异常处理）
templates/nanopub-schema.json  字段字典 + 关系受控词表 + 示例
README.md                     本文档
```

## 使用流程

1. 读 `/input/case.json`（case_id + output_contract）、`/input/task.md`、真实论文。
2. 从摘要/结果/结论识别可验证论断。
3. 拆成单条断言（主语/谓语/宾语/限定/上下文），关系词用受控词表。
4. 为每条绑定最小充分证据 + 位置 + 来源元数据。
5. 质量检查（over_broad/no_evidence/wrong_relation/subject_confusion/missing_source）。
6. 写 `/app/output/result.json`，按自检清单核对。

## 输出约定

`result.json` 必含 `case_id`、`status`、`output_contract` 全部字段、`nanopubs[]`（每项含 assertion/evidence/provenance/confidence/flags）、`sources`、`uncertainty`、`change_log`。可选 `nanopub.trig`（Assertion + Provenance + Pubinfo 三命名图）。

## 结果自检

写完运行 `python3 /skills/weekly-skill/scripts/audit.py --kind nanopub --case /input/case.json --result /app/output/result.json --report /app/work/audit.json`。修复全部 errors 后重跑；再核对每条断言是否确由所引证据支撑。

## 限制

- 断言忠实于原文；找不到证据标 `evidence: null` + `confidence: low`，不编造。
- 关系方向/主体/条件以原文为准，冲突在 `flags` 记录。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
