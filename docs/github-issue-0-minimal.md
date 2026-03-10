# 0 号 Issue 精简发布版

## 标题
建立多代理小队 GitHub 协同基线，并将 GitHub 协作能力固化到各 Agent

## 正文
```md
## 背景
当前目标是搭建一条由多代理协作完成 **需求 → 设计 → 开发 → 测试 → 运维 → 文档** 的流水线。为保证跨代理协作可追踪、可审计、可交接，需要先在 GitHub 层建立统一协同基线，并将 GitHub 能力固化到各 Agent 的职责与工作流中。

## 目标
- 明确各 Agent 在 GitHub 中的职责边界
- 明确 Issue / PR / Comment / Label / Assignee 的使用规范
- 让需求沉淀、任务流转、评审反馈、验收闭环默认发生在 GitHub 中
- 为后续真实业务任务提供统一模板与最小可行协作流程

## In Scope
- 确认 GitHub 为多代理协作的默认留痕载体
- 固化各 Agent 的 GitHub 职责与交接边界
- 统一需求 Issue / PR / QA 留痕模板
- 定义最小 labels 方案与 assignee 流转规则
- 完成一次最小闭环验证：Issue → PR → QA → 验收结论

## Out of Scope
- 不在本 Issue 内完成所有自动化集成开发
- 不在本 Issue 内建立复杂 GitHub Actions / CI/CD 流程
- 不在本 Issue 内重构完整权限体系
- 不在本 Issue 内默认创建新 repo

## 验收标准
- [ ] 已明确 GitHub 是多代理协作的默认留痕载体
- [ ] 已形成可复用的需求 Issue 结构
- [ ] 已形成可复用的开发 PR 模板
- [ ] 已形成可复用的测试评论模板
- [ ] 已形成最小 labels 与 assignee 流转方案
- [ ] 已完成一次最小协作链验证：产品 → 开发 → 测试

## 协作规则
- 所有任务优先从 Issue 开始
- 所有关键改动通过 branch + PR 交付
- 所有评审与验收结论优先回挂 GitHub
- 无代码任务也必须留痕，不允许仅靠聊天闭环

## 完成定义（DoD）
当以下条件全部满足时，本 Issue 可关闭：
1. GitHub 协同基线已明确且可复用
2. 核心 Agent 的 GitHub 角色职责已完成固化
3. labels 与 assignee 流转规则已确定
4. 已验证产品 / 开发 / 测试三类核心角色可按 GitHub 工作流协作
5. 后续新任务可直接基于该基线创建和推进
```
