# TeePublic 设计需求验证

TeePublic 是 AI Commerce OS 的设计需求验证辅链路。平台负责商城、定价、促销、生产和履约，本项目负责机会研究、原创设计、上架资料、合规复核和实验复盘。

## 当前状态

- 角色：辅实验，不替代 eBay + CJdropshipping 中国履约主实验。
- 状态：执行中。
- 已完成：4 件原创东方幻想设计已发布，Payoneer 已激活；TP-D02、TP-D03 与 TP-D04 公开直链返回 HTTP 200，默认 Black T-Shirt 商品图通过裁切检查；TP-D05 已完成源图、本地 Alpha v2、母版、TeePublic 候选文件、本地 mockup 预审、公开相似表达初筛和条件上架资料。
- 待验证：账户仍为 `Pending`，TP-D05 手工上传 / 官方预览 / 发布后批量真反向图片补检、其余首批 5 个设计、站内搜索资格和真实需求信号仍需继续观察；TP-D02、TP-D03 与 TP-D04 公开页当前为 `noindex`。

当前状态以根目录 [`docs/04-experiment-log.md`](../docs/04-experiment-log.md) 中的 `EXP-20260720-001` 为准。

## 关键入口

- [`docs/09-teepublic-ai-business-playbook.md`](docs/09-teepublic-ai-business-playbook.md)：30 天实验框架、账户 Gate、指标和停止条件。
- [`docs/TeePublic 单人 POD 运营 SOP v1.0.md`](<docs/TeePublic 单人 POD 运营 SOP v1.0.md>)：Mortal Lantern Studio 日常运营 SOP。
- [`docs/10-chatgpt-to-pod-asset-sop.md`](docs/10-chatgpt-to-pod-asset-sop.md)：ChatGPT 视觉稿转可用 POD 素材的背景、Alpha、母版和 QA 流程。
- [`assets/reference-images/mortal-lantern-series-v1/`](assets/reference-images/mortal-lantern-series-v1/)：后续 ChatGPT 生图统一使用的自有系列风格参考图。
- [`assets/products/first-order/`](assets/products/first-order/)：首件商品源文件、印刷文件和校验记录。
- [`assets/experiments/EXP-20260720-001/`](assets/experiments/EXP-20260720-001/)：趋势研究与实验附件。

## 下一步

1. TP-D05 可按条件上架资料手工上传：[`assets/experiments/EXP-20260720-001/evidence/qa/TP-D05-upload-package-conditional-20260723.md`](assets/experiments/EXP-20260720-001/evidence/qa/TP-D05-upload-package-conditional-20260723.md)。上传文件使用 [`assets/products/tp-d05-moonlit-astrolabe-navigator-teepublic-6000x6600-150dpi-v2.png`](assets/products/tp-d05-moonlit-astrolabe-navigator-teepublic-6000x6600-150dpi-v2.png)。
2. 用户手工上传后复核官方 Black / Navy / Dark Heather / White 预览，默认颜色建议 Black 或 Navy；确认 Terms 后发布，并把公开 URL 交给 Codex 做发布后证据收口。
3. TP-D05 发布后 24-48 小时内纳入批量上传式 Google Lens / TinEye 真反向图片补检；补检完成前不做付费推广，异常则下架 / 删除 / 改稿。
4. TP-D04 进入发布后观察：<https://www.teepublic.com/t-shirt/96231044-celestial-moth-apothecary-witchy-herbalist-gift>，发布证据见 [`assets/experiments/EXP-20260720-001/evidence/qa/TP-D04-publish-gate-2026-07-22.md`](assets/experiments/EXP-20260720-001/evidence/qa/TP-D04-publish-gate-2026-07-22.md)。
5. 如 TeePublic 允许编辑，考虑将 TP-D04 公开页 Applied Tag 中的 `mystica` 改为 `mystical` 或删除。
6. 等待账户分类结果，记录搜索资格、销售和 Earnings Report 信号；到达观察窗口后更新实验结论。

## 人工决策 Gate

- 未通过原创性、知识产权和印刷质量检查，不上传。
- 未经人工确认，不批量生成、批量上传或自动发布。
- TeePublic 工作不得延误当前主实验的账户、SKU、物流和首单 Gate。
- 账户截图、收款资料和其他敏感证据只保存在 Git 忽略的 `private/`。
