# 最小 Labels + Assignee 流转方案

## 最小 Labels 集合

### 类型
- `kind:feature`
- `kind:bug`

### 阶段
- `stage:todo`
- `stage:doing`
- `stage:review`
- `stage:qa`
- `stage:done`

### 风险
- `risk:blocker`

## 使用规则
- 每个 Issue / PR 至少有 1 个 `kind:*`
- 每个 Issue / PR 在任一时刻应只有 1 个 `stage:*`
- 发现阻塞性问题时增加 `risk:blocker`

## Assignee 流转方案

### 1）产品君
适用阶段：Issue 建立阶段
职责：
- 创建需求 Issue
- 补充背景、目标、范围、验收标准
- 确认初始 labels
- 将任务推进到开发 / 设计 / 测试入口

### 2）开发君
适用阶段：PR 开发与修复阶段
职责：
- 从 Issue 承接任务
- 创建分支并提交 PR
- 根据 Review / QA 意见修复
- 回挂交付说明与自测结果

### 3）测试君
适用阶段：QA 验收与回归阶段
职责：
- 基于 Issue / PR 执行测试
- 输出测试范围、风险点、缺陷记录、验收结论
- 必要时标记阻塞并推动 reopen / bug issue

## 推荐流转顺序
1. 产品君：`stage:todo`
2. 开发君：`stage:doing`
3. Review 阶段：`stage:review`
4. 测试君：`stage:qa`
5. 完成：`stage:done`

## 阻塞规则
出现以下情况时，加上 `risk:blocker`：
- P0 / P1 缺陷
- 核心流程不可用
- 无法完成必要验收
- 关键环境 / 权限 / 数据缺失

## 最小闭环示意
Issue 建立（产品君）
→ PR 开发（开发君）
→ Review（产品 / 开发 / 设计按需）
→ QA 验收（测试君）
→ Done
