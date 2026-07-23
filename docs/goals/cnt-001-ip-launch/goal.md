# CNT-001 个人 IP 启动引导篇

## Objective

基于仓库现有 CNT-001 内容资产和真实业务证据，完成一套可交给用户人工终审并立即发布的个人 IP 启动引导篇，包括正式母稿、公众号资料、知乎资料、8 页小红书卡片脚本、配套文案和发布前审核清单。

## Original Request

准备一个可直接执行但不自动启动的 GoalBuddy board，完成 AI Commerce OS 第一篇个人 IP / 自媒体引导文章及公众号、知乎、小红书发布包，保持人工最终发布权。

## Intake Summary

- Input shape: `existing_plan`
- Audience: 希望用 AI 把能力或兴趣变成真实产品和收入的个人生产者；关注 Human 3.0、一人公司、个人系统和数字资产沉淀的人；对跨境电商感兴趣但不熟悉平台和供应链的人。
- Authority: `approved`
- Proof type: `review`
- Completion proof: 最终 Judge 依据 Goal Oracle 审核母稿、发布包、验证结果和最终 diff，确认内容可以交给用户人工终审，并记录 `full_outcome_complete: true`。
- Goal oracle: 一个不了解项目的读者可以仅凭正文回答七个核心问题；三平台资产完整一致；事实、隐私、知识产权、发布边界、本地链接和 diff 全部通过审核。
- Likely misfire: 把现有内容重新写成另一套来源、把首件商品发布夸大成需求验证成功、沿用公开内容中被用户明确排除的账户或活跃实验细节，或因旧延迟规则继续阻塞这篇高层引导文章。
- Blind spots considered: 目标文件已存在未提交修改；用户本次明确允许 2026-07-20 后发布高层引导内容，同时继续禁止商品 URL、精确实验进度、账户和收款状态；计划发布日期不代表自动发布；正文和发布包必须维持单一母稿关系。
- Existing plan facts: 用户已指定真实时间线、公开和保密边界、1800–2500 中文字符、三平台交付格式、元数据、允许文件、任务顺序、验证要求、停止条件和最终交付格式，执行时必须保留并由 Scout/Judge 先验证。

## Goal Oracle

The oracle for this goal is:

`最终 Judge 用仓库证据和陌生读者测试确认：读者能准确回答作者动机、AI/国漫/收入关系、Printful 停止原因、CJ 与 TeePublic 分工、已完成事项、未验证事项及持续关注价值；正文可独立用于公众号和知乎；小红书 8 页叙事完整；公开边界、元数据、本地链接和 git diff 验证全部通过。`

The PM must keep comparing task receipts to this oracle. Planning, discovery, a passing tiny slice, or a clean-looking board is not enough. The goal finishes only when a final Judge/PM audit maps receipts and verification back to this oracle and records `full_outcome_complete: true`.

## Goal Kind

`existing_plan`

## Current Tranche

连续执行 T001–T999：核对证据、冻结公开口径、在三个允许文件内完成整套内容、审核并修正剩余问题，直到最终 Judge 证明内容达到“可交给用户人工终审并立即发布”的完整结果。Goal Prep 本轮只准备 board，不执行这些任务。

## Non-Negotiable Constraints

- 只使用仓库中的真实证据；冲突时以 Decision Log、Experiment Log 和日期较新的证据为准。
- Worker 只允许修改 `content/topics/CNT-001-project-origin/source.md`、`content/topics/CNT-001-project-origin/publish-pack.md`、`todo.md`。
- 不修改其他文件；需要扩大范围时停止 Worker，由 Judge 说明原因。
- 公开内容不包含商品 URL、精确标题/标签/关键词/细分市场、`1/10`、`Pending`、Payoneer Active、账户截图、支付/税务/身份资料、CJ 未公开供应商证据和未到公开时间的经营数据。
- 可以公开首件 TeePublic 原创商品已发布、Printful 物品所在地限制、CJ 中国履约调整、两条路线分工及人机分工。
- 元数据按用户给定口径统一为 `Draft`、`observation_window_end: N/A`、`release_after: 2026-07-20`；发布包保持 `human_approved: false` 和空批准字段。
- 不生成图片或视频，不连接平台账号，不实际发布，不提交或推送 Git，不暂存文件，不覆盖、清理或回滚现有未提交改动。

## Stop Rule

Stop only when a final audit proves the full original outcome is complete, or when an attachment-defined stop condition requires owner judgment:关键公开事实无法由仓库确认；完成文章必须公开敏感信息；必须修改允许文件以外内容；并行修改与目标文件冲突；Judge 无法确认对活跃实验的影响；连续两次修改仍无法通过事实或隐私检查。

Do not stop after planning, discovery, or Judge selection while a safe bounded task remains. If an exact human decision is the only remaining blocker, preserve it in the blocked receipt and stop once.

## Slice Sizing

T003 一次完成母稿、三平台发布包和 todo Review；T005 只处理 T004 明确确认的剩余问题。避免把同一篇内容按平台拆成多个小 Worker。

## Canonical Board

Machine truth lives at:

`docs/goals/cnt-001-ip-launch/state.yaml`

## Run Command

```text
/goal Follow docs/goals/cnt-001-ip-launch/goal.md.
```
