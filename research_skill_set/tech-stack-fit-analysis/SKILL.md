---
name: tech-stack-fit-analysis
description: Evaluate whether a proposed technology, component, framework, agent, middleware, SDK, or architecture change fits an existing technical stack. Use when the user asks whether a solution can integrate with current systems, reuse existing capabilities, compare new and old approaches, or prepare evidence for a technical alignment decision. Do not use for greenfield architecture with no existing system to assess.
---

# 技术栈匹配度分析

按协议与框架、业务架构、实现细节三个层次由下至上分析。下层未成立时，不要把上层推测写成结论。

## 分析步骤

### 1. 技术框架/协议层：能不能接入

- 明确现有通信协议、RPC、服务发现、部署基础设施。
- 核验新方案的原生支持情况；不支持时说明适配层。
- 评估适配的延迟、故障点、维护和调试成本。
- 输出“可直接接入 / 需适配 / 无法接入”及证据。

### 2. 业务架构层：能不能适配

- 核验多租户、权限、数据合规、SLA、状态隔离等约束。
- 对比新方案的默认模型，指出冲突环节。
- 说明原生防护、所需改造和改造代价。
- 输出“完全适配 / 部分适配需改造 / 根本冲突”。

### 3. 实现细节层：怎么落地

- 比较接口/模块粒度、部署形态和可观测性。
- 说明关键机制在现有约束下的边界。
- 列出开发、调试、运维难点和可复用能力。
- 给出落地路径与风险清单。

涉及无法从公开资料确认的内部情况时，明确列为待确认问题；不要自行假设答案。若有多个不确定点或需要多轮推进，结合 `research-ledger` 记录台账。

## 输出模板

```markdown
## 方案匹配度分析：[新方案] vs [现有技术栈]

### 技术框架层
- 结论：
- 依据：
- 适配成本：

### 业务架构层
- 结论：
- 满足的约束：
- 冲突与弥补代价：

### 实现细节层
- 接口与部署匹配：
- 关键机制与边界：
- 已知难点与可复用能力：

### 综合判断
- 建议：
- 需要确认的关键问题：
```
