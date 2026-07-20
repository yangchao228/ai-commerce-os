# TeePublic 设计需求验证

TeePublic 是 AI Commerce OS 的设计需求验证辅链路。平台负责商城、定价、促销、生产和履约，本项目负责机会研究、原创设计、上架资料、合规复核和实验复盘。

## 当前状态

- 角色：辅实验，不替代 eBay + CJdropshipping 中国履约主实验。
- 状态：执行中。
- 已完成：首件原创东方幻想 T 恤已发布，Payoneer 已激活。
- 待验证：账户仍为 `Pending`，首批 10 个设计、站内搜索资格和真实需求信号仍需继续观察；第二款 TP-D02 当前候选未通过视觉与技术 Gate，尚未形成可上传文件。

当前状态以根目录 [`docs/04-experiment-log.md`](../docs/04-experiment-log.md) 中的 `EXP-20260720-001` 为准。

## 关键入口

- [`docs/09-teepublic-ai-business-playbook.md`](docs/09-teepublic-ai-business-playbook.md)：30 天实验框架、账户 Gate、指标和停止条件。
- [`docs/TeePublic 单人 POD 运营 SOP v1.0.md`](<docs/TeePublic 单人 POD 运营 SOP v1.0.md>)：Mortal Lantern Studio 日常运营 SOP。
- [`assets/products/first-order/`](assets/products/first-order/)：首件商品源文件、印刷文件和校验记录。
- [`assets/experiments/EXP-20260720-001/`](assets/experiments/EXP-20260720-001/)：趋势研究与实验附件。

## 下一步

1. 按统一风格完成首批 10 个原创设计，逐款保留来源和人工修改记录。
2. 复核标题、主标签、辅助标签、商品配置和知识产权风险。
3. 等待账户分类结果，记录搜索资格、销售和 Earnings Report 信号。
4. 到达观察窗口后，在根目录实验日志更新结论和下一轮动作。

## 人工决策 Gate

- 未通过原创性、知识产权和印刷质量检查，不上传。
- 未经人工确认，不批量生成、批量上传或自动发布。
- TeePublic 工作不得延误当前主实验的账户、SKU、物流和首单 Gate。
- 账户截图、收款资料和其他敏感证据只保存在 Git 忽略的 `private/`。
