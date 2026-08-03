---
name: tech-research
description: Research a technical problem and produce an evidence-based report with current official sources, open-source alternatives, solution comparisons, implementation recommendations, risks, and next actions. Use when the user asks for technical research, feasibility analysis, architecture or technology selection, existing open-source solutions, or a report that evaluates how a technology fits stated constraints. Do not use for pure implementation work.
---

# 技术调研报告

先核验，再比较，再推荐。对时效性技术事实使用可用的网页检索；优先引用官方文档、发布说明和仓库，再使用高质量社区材料。记录检索日期。没有证据的结论明确标为待 PoC 验证。

## 工作流

1. 从上下文提取主题、现有技术约束、核心诉求、候选方案和交付形式。仅在缺少会实质影响结论的信息时提问，最多两个问题。
2. 搜索并阅读每个候选方案的官方文档/仓库，核验支持范围、维护状态和关键集成事实。
3. 搜索现成开源项目、官方 SDK 和参考实现；评估维护活跃度、成熟度、许可证、技术栈兼容性和能力缺口。
4. 识别最可能决定选型的技术卡点，围绕它比较方案。
5. 给出有边界的推荐：为什么选它、最大代价、什么情况下应改选其他方案。
6. 给出按阶段的实施路径、明确风险和可执行行动项。

若存在多轮不确定项或用户要求后续续接，结合 `research-ledger`，将待核验点记录为假设台账。若重点是新旧技术栈适配，结合 `tech-stack-fit-analysis`。

## 报告结构

1. 背景与核心问题
2. 现有开源项目与参考实现
3. 候选方案总览
4. 各方案详解（机制、优缺点、适用条件、技术要求）
5. 对比矩阵（可落地性、复杂度、成本、安全性、运维性等）
6. 推荐方案与理由
7. 分阶段实施路径
8. 技术栈清单（库/版本/用途；版本必须核验）
9. 风险与应对
10. 结论与行动项
11. 参考资料（链接与检索日期）

默认输出结构化 Markdown。仅当用户明确要求 Word 文档时，使用当前可用的文档处理 skill 创建并验证 `.docx`。

## 自检

- 每个时效性事实是否已核验并有来源？
- 是否单列开源项目与参考实现，即使结论为无适用项目？
- 是否明确核心卡点、推荐理由、代价和换方案条件？
- 是否给出实施阶段、风险和下一步行动？
