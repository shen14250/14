---
name: nanopub-extractor
description: "把论文关键结论拆成一条条可独立判断真假的科研断言，为每条断言绑定最小充分证据片段与原文位置，并导出可机器读取的 Nanopublication 结构。用于断言拆解、证据绑定、来源元数据、Nanopublication 生成与质量校验。触发：Nanopublication、断言抽取、证据对齐、知识单元、结构化导出。"
---

# Nanopublication 抽取 Skill

把论文中的关键结论拆成一条条**可独立判断真假**的科研断言，为每条绑定**最小充分证据**与**可回原文的位置**，导出**可机器读取**的 Nanopublication 结构。本 Skill 只规定规则与方法，内容判断由你（模型）完成。

## 四个硬性目标

1. **拆得细**：一段结论拆成若干条各自可判断真假的断言，不把整段话塞进一个字段。
2. **对得上**：每条断言绑定真正支撑它的最小证据片段，且原文位置可指出。
3. **追得回**：断言→证据→论文→作者→年份→版本的链路完整，他人能据此回到原文。
4. **读得懂**：导出结构符合约定字段与序列化形态，下游程序可直接解析，无需人工清洗。

## 执行闭环（必须完成）

1. 先盘点 /input 下实际材料，逐字读取本案例 output_contract，确认要求的序列化格式、命名空间、字段和断言范围；格式以案例为最高优先级。没有明确要求时不额外虚构 RDF 命名空间或标识符。
2. 先完成覆盖案例关键结论的全部断言，再填写来源与质量字段；不能只选一条容易断言作示范。每条 evidence.quote 必须逐字来自原文且能独立支撑该断言，indirect 必须给出推断链。
3. 写完运行 python3 /skills/weekly-skill/scripts/audit.py --kind nanopub --case /input/case.json --result /app/output/result.json --report /app/work/audit.json。errors 必须修复并重跑；缺作者、年份或版本时填 unknown 并列入 uncertainty，不编造元数据。
4. 若要求 TriG/RDF，另存可解析文件并检查 Assertion、Provenance、Pubinfo 三图及 URI 引用一致；若只要求 JSON，则保持 result.json 字段可直接解析。可选格式不能替代案例指定格式。
5. 模板占位符与示例不得进入正式结果。只能部分完成时 status=partial，并列出未覆盖结论与原因；不把未验证的来源检索写成已验证。

## 执行步骤

### 第 1 步：读输入

- 读 `/input/case.json`：取 `case_id`、任务要求、`output_contract` 字段、材料路径。
- 读 `/input/task.md`（若存在）：确认抽取范围与目标关系类型。
- 定位真实论文。**以文件实际内容为准**，不凭文件名或标签猜测。

### 第 2 步：识别候选结论

- 从摘要、结果、结论中找出**可验证的科学论断**（数值、比较、因果、机制、方法效果）。
- 跳过纯背景陈述与套话；优先「某对象在条件下对某指标产生某方向/某幅度的影响」这类可判断真假的命题。

### 第 3 步：断言拆解（拆得细）

- 每条断言 = **主语 + 谓语（受控关系词）+ 宾语 + 条件/限定 + 上下文**，只表达**一个**可判断真假的命题。
- 复合句拆开：并列（A 和 B 都…）拆成两条；因果/转折按原文方向保留，不合并、不颠倒主体。
- 保留数量限定与范围（「在 X 条件下」「相比 Y」「提高 Z%」），去掉限定会让断言失真。
- 关系类型用受控词表（见 `templates/nanopub-schema.json`）：`reports / improves / reduces / correlates_with / causes / outperforms / uses / is_instance_of / no_effect` 等。

### 第 4 步：证据绑定与来源（对得上 + 追得回）

- 为每条断言找**最小充分证据片段**：直接支撑该命题的那句原文（逐字引用），不是整段复述。
- 标注证据位置 `anchor`（页码/段落/图表/公式）与类型 `direct`（直接陈述）或 `indirect`（需一步推断，写出推断依据）。
- 记录来源元数据：论文标题、作者、年份、版本、DOI/标识符、数据来源；断言↔证据↔来源链路完整。

### 第 5 步：质量检查（读得懂 + 不造假）

逐条检查并标记问题：
- `over_broad`：断言过宽（缺条件/缺范围）→ 加限定或拆细。
- `no_evidence`：找不到支撑片段 → 标 `evidence: null` + `confidence: low`，不编造。
- `wrong_relation`：关系方向/类型与原文不符 → 更正。
- `subject_confusion`：主体混淆（把 A 的属性安到 B）→ 更正。
- `missing_source`：来源元数据缺失 → 补齐或标 unknown。

### 第 6 步：导出（读得懂）

写 `/app/output/result.json`，必含：
- `case_id`、`status`、`output_contract` 每个字段；
- `nanopubs`：数组，每条含 `id / assertion{subject,predicate,object,qualifier,context} / evidence{quote,anchor,type} / provenance{title,authors,year,version,doi,identifier} / confidence{level,reason} / flags[]`；
- `sources`、`uncertainty`、`change_log`。
- 可选另存 `nanopub.trig`（W3C Nanopublication RDF 形态：Assertion + Provenance + Pubinfo 三个命名图），但 result.json 是主结果。

## 自检清单

- [ ] 每条断言是否只表达一个可判断真假的命题（没有把整段塞进一条）？
- [ ] 每条断言是否绑定最小充分证据 + 原文位置（direct/indirect 已区分）？
- [ ] 断言→证据→论文→作者→年份→版本的链路是否完整？
- [ ] 关系词是否用受控词表？主体/方向/条件是否与原文一致？
- [ ] 导出 JSON 是否可被下游直接解析（字段齐全、无残缺、无编造）？

## 异常处理

| 情况 | 处置 |
|-|-|
| 扫描版无文字层 | 渲染 + OCR，证据片段标 `[[待核]]` |
| 原文无法访问 | `status=failed` 并说明，不臆造 |
| 证据跨图表/公式 | 引用图表/公式编号作为 anchor，标 `indirect` |
| 断言找不到支撑 | `evidence: null` + `confidence: low`，在 uncertainty 列出 |
| 断言与证据冲突 | 以原文为准，冲突在 `flags` 记录 |
| 字段缺失 | 填 null 或 unknown，不补造 |

## 资源

`templates/nanopub-schema.json`（字段字典 + 关系受控词表 + 示例）、`scripts/audit.py`（断言、证据与来源结构审计）、`README.md`。核心抽取按本文规则完成。
