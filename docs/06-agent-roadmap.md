# Agent Roadmap

## 演进原则

```text
人工执行
→ Checklist
→ SOP
→ Prompt
→ 半自动 Loop
→ Agent
→ 多 Agent 协作
```

只有满足以下条件，才考虑 Agent 化：

- 任务高频重复
- 输入输出稳定
- 判断标准明确
- 错误可检测
- 失败可人工接管
- 自动化收益高于维护成本

## A1：Opportunity Scout

职责：

- 收集趋势、热点、节日和需求信号
- 输出结构化机会卡
- 不直接决定上架

前置条件：

- 人工已完成至少 30 次机会收集
- 明确有效信号来源
- 有合规过滤规则

## A2：Commercial Evaluator

职责：

- 评估需求、竞争、差异化、毛利和合规
- 输出 Go / Hold / Reject 和原因

前置条件：

- 人工评分与真实数据有一定关联
- 评分规则可复现

## A3：Product Pack Generator

职责：

- 生成商品概念、文案、标签、设计 brief 和 mockup 需求
- 不绕过人工合规审核

## A4：Listing Assistant

职责：

- 生成结构化上架资料
- 校验字段完整性
- 第一阶段不自动发布

## A5：Performance Analyst

职责：

- 汇总曝光、点击、收藏、订单、毛利
- 识别异常和胜出商品
- 生成复盘建议

## A6：Knowledge Curator

职责：

- 将实验结论沉淀到知识库
- 标记规则日期、来源和过期风险
- 避免重复踩坑

## 暂不规划

- 无人值守自动追热点并发布
- 大规模批量铺货
- 自动处理高风险版权判断
- 自动修改店铺财务和支付配置
