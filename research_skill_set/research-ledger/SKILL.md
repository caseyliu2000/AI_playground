---
name: research-ledger
description: Manage a resumable, evidence-based research or decision process using an assumption and decision ledger. Use for multi-round research, technical selection, feasibility assessment, vendor evaluation, or architecture decisions where evidence may change, uncertainties must be tracked, or the user wants to continue from a prior research record.
---

# 可续接调研台账

把调研组织成“提出假设 → 核验 → 标注状态 → 决策 → 续接”的循环。不要把内部信息猜成事实。

## 工作流

1. 判断是否存在旧台账；有则续接，没有则建立 v1。
2. 提取主题、约束、目标和时限。仅在缺少会改变结论的内部信息时提出简短问题。
3. 在检索或下结论前，列出使方案成立的关键假设；高风险假设优先。
4. 核验公开事实：需要时使用可用的网页检索、官方文档、源码或用户提供资料。记录来源和检索日期。
5. 为每条假设标注：✅ 已验证、⚠️ 证据不足/矛盾、❓ 需要用户输入。
6. 仅基于已验证证据给出决策。区分不可绕过的架构性问题与可通过适配解决的工程性问题。
7. 续接时更新受影响假设，并检查已有决策是否需要级联重评；版本号递增。

## 输出模板

```markdown
# [主题] 调研台账

## 元信息
- 调研目的：
- 约束/背景：
- 当前版本：v[N]
- 上一轮遗留问题：
- 最后更新：YYYY-MM-DD

## 假设与决策台账
| 编号 | 假设/待验证点 | 状态 | 依据或待确认信息 | 决策 | 决策理由 | 最后更新 |
|---|---|---|---|---|---|---|
| A1 |  | ✅/⚠️/❓ |  |  |  |  |

## 本轮分析

## 需要用户补充的信息

## 下一步行动
```

默认在对话中输出 Markdown。只有用户明确要求持久化文档时才创建文件；如需 `.docx`，遵循当前可用的文档处理 skill。

## 自检

- 假设是否先于结论列出，并且高风险项被优先处理？
- 每个关键事实是否有证据，未知内部信息是否保留为 ❓？
- 决策是否说明理由和适用边界？
- 续接时是否检查了受影响决策？
