---
name: aco-narrative
description: 面向「学术汇报内容组织」任务的 Agent Skill：把科研材料组织成主线清晰、页序可讲、每页带证据映射的汇报内容骨架（可落到页面），而不只是堆页。当用户要求学术汇报内容组织、需要可编辑源文件与合规导出件、并要求每个关键元素/每页可回溯来源时使用。输出含核心账本、可编辑主产物、导出检查与自检结果。
version: 3.0.0
license: MIT
---

# 学术汇报内容组织（ACO）

> 把科研材料组织成主线清晰、页序可讲、每页带证据映射的汇报内容骨架（可落到页面），而不只是堆页。**铁律**：图中/页中每个科学实体、数值、单位、引用都必须来自材料，禁止补造；抽取 → 产出 → 核验三遍分离，不合并。

## 1. 执行契约（Harbor Harness，最高优先级）
平台把本 Skill 装到 `/skills/weekly-skill`，用官方 DeepSeek Harness 在 3 个固定案例上真实执行，预算 **64 请求 / 900 秒 / 每次 16384 tokens**。把预算花在真实内容与产物上，不写长篇自述。

1. **读真实输入**：先读 `/input/case.json` 与 `task.md`，用工具真实打开材料文件；禁止按文件名或领域标签臆测内容、补造数据。
2. **字段对齐**：若 case.json 含 `output_contract`，`result.json` 逐字保留其每个字段键名与结构，原样回填 `case_id`；第 4 节是最小补充集，取并集，同名以契约为准。缺字段直接判不完整。
3. **先落盘**：先把诚实的部分结果（`status=partial`）写入 `/app/output/result.json` 与主产物，再增量补全，绝不在预算耗尽时无文件。
4. **诚实状态**：`status` 取 `success|partial|blocked` 如实反映；材料缺失、无法判断、运行失败分开记录；不编造事实、benchmark 分数、软件状态或材料外实体/数值。

## 2. 核心方法（ACO）
针对"学术汇报内容组织"的常见失败形态，把要求拆成可执行、可核对的机制，逐项对应评分维度：
1. **识别问题—做法—证据—结论—意义，形成 narrative_spine；主线对齐材料自身贡献，区分主结论与支撑细节。**
2. **把主线分配到有序页面，每页一个主张，控制要点数与层级，写 page_outline；避免段落搬运。**
3. **每页定位材料中的图/表/章节/数据，保留编号、单位、条件，记 page_evidence_map；无证据的主张降级或标不确定。**
4. **为每页写过渡、强调点与被问时的补充证据（不重复页面文字），支撑可讲述性。**
5. **把骨架落成可编辑内容（md/pptx），必要时导出 PDF 预览；独立核对主线、引用与数字，记 change_log。**

## 3. 工作流
1. **建账本**：按 §2 抽实体/关系/数值/页序，逐条带 `source_anchor`，无材料外内容。检查点：每条可回溯。
2. **产主产物**：把可编辑源文件（分层、文字可选、备注分离）与 PDF/PNG 预览写入 `/app/output`。可用随作品提供的 `scripts/build_artifact.py` 一键渲染（规格填写粒度见 `references/recipe.md`）——**可选，手写亦可**；若用构建器，规格文字必须是本案例真实材料内容，`build_report.json` 的 `missing_source_anchor` 须为 0。
3. **证据与增益**：填 `evidence_map`、`export_checks`；`usage_gain_evidence` 用 1–3 句写清 baseline（不用本方法怎么做）→ quality_delta（实际多做了什么）→ verification（指向产物文件/字段）。无真实差异标 `not_observed`，禁止编造量化收益。
4. **核验**：以审阅者身份独立按 §5 自检一遍，与产出两遍不合并；运行一次 `python scripts/verify_result.py /app/output/result.json` 修明显问题即可（不必循环到 PASS）；每次修正记入 `change_log`。先落盘再完善。

## 4. 输出契约（最小补充集）
交付 `/app/output`：`result.json` + 可编辑主产物 + PDF/PNG 预览。若 case.json 带 `output_contract`，以其为准并取并集。
```json
{
  "case_id": "<原样回填 case.json 的 case_id>",
  "status": "success|partial|blocked",
  "method": "ACO",
  "artifacts": {"editable_source": "<主产物路径>", "export": ["<预览件 .pdf/.png>"], "source_map": "<账本/映射表路径或内联对象>"},
  "evidence_map": "<关键元素/页 → 材料图/表/章节/数据的定位>",
  "export_checks": {"format": "<实际格式>", "resolution": "<实测分辨率>", "font": "<字体/嵌入实测>", "color": "<色彩空间实测>"},
  "usage_gain_evidence": {"baseline": "1句", "quality_delta": "1句", "verification": "产物文件/字段"},
  "uncertainties": ["<无法取得项及原因>"],
  "human_review_items": ["<需人工确认项>"],
  "change_log": [{"step": 0, "action": "<动作>", "reason": "<原因>"}]
}
```
`partial` 必须写 `uncertainties`；映射每条指回材料；不编造来源不存在的实体/数值/软件状态；增益无数据标 `not_observed`。

## 5. 质量自检（审阅者视角）
- [ ] `result.json` 含 `output_contract` 全部字段，`case_id` 原样回填；每字段为本案例真实内容、无占位符、结构不留空数组
- [ ] 账本逐条可回溯；本题焦点：汇报主线与材料贡献一致；页序有起承转合、单页一个主张；每页内容回链材料图/表/章节/数据；关键数字/单位与材料一致；交付页级内容骨架 + 证据映射 + 可编辑成稿。
- [ ] 关键实体/数值/单位/引用与材料一致，无材料外科学实体或数据
- [ ] 可编辑源文件分层/文字可选/备注分离；预览件可打开、参数合规
- [ ] 主产物与 `result.json` 已落盘；`usage_gain_evidence` 已写；已运行一次 verify_result.py 并记 `change_log`

## 6. 异常处理与边界
材料缺失/无法判断 → 标 `partial`/`blocked` 写明缺什么，不臆测；来源矛盾 → 并列记录各自来源并进 `human_review_items`；图/表无法提取 → 标不确定，不把示意图当数据；字体/模板占位不足 → 给替换方案记 `change_log`，不覆盖模板规则；导出失败/不合规 → 记录原因与已试方案，无导出件时只交可编辑源并说明；预算将尽 → 先落盘诚实 partial 再迭代。

## 7. 生态与复用
`references/`：方法、字段字典、反例库与自检清单；`assets/`：可编辑骨架；`examples/`：最小调用示例（已标注为示意，非真实案例结果）；`scripts/verify_result.py` + `contract_fields.json`：交付前单次自检器。示例不冒充正式案例结果。
