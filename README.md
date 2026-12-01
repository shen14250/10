# 文献总结与结构化笔记 Skill（lit-structured-notes）

把真实论文整理成**与原文章节对齐、字段齐备、每条可回看原文**的结构化笔记，重点解决四个难点：

| 难点 | 机制 |
|-|-|
| 对得上 | 按论文自身章节搭骨架、保留章节承接关系，不套通用摘要模板 |
| 留得住 | 论文卡片统一字段（研究问题/数据/方法/发现/局限/前提）+ 章节摘要 |
| 找得回 | 每条知识点带 `evidence` 原文片段 + `anchor`（章节/段落/页码/图表） |
| 用得上 | 输出可检索、可比较、可机器解析的 `result.json` |

## 目录

```
SKILL.md                    Skill 本体（规则、工作流、异常处理）
templates/note-schema.json  字段字典与骨架模板
README.md                   本文档
```

## 使用流程

1. 读 `/input/case.json`（case_id + output_contract）、`/input/task.md`、真实论文。
2. 还原原文章节结构（标题/摘要/各章/参考文献，含编号）。
3. 填 `paper_card` 字段化卡片 + 按原文章节的章节摘要。
4. 拆知识点，每条带 `evidence` + `anchor` + `derived` 标记。
5. 写 `/app/output/result.json`，按自检清单核对。

## 输出约定

`result.json` 必含 `case_id`、`status`、`output_contract` 全部字段、`paper_card`、`sections`、`knowledge_points`、`sources`、`uncertainty`、`change_log`。可选 `notes.md`（人类可读版）。

## 结果自检

写完运行 `python3 /skills/weekly-skill/scripts/audit.py --kind notes --case /input/case.json --result /app/output/result.json --report /app/work/audit.json`。修复全部 errors 后重跑；再人工核对数值、限定条件和原文证据。

## 限制

- 笔记忠实于原文，直接陈述与推断用 `derived` 区分。
- 扫描件、双栏错序、缺页等异常按 SKILL.md 异常表处置。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
