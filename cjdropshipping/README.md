# CJdropshipping + eBay 中国履约

CJdropshipping 目录维护当前跨境首单主实验：由中国大陆 Personal 卖家在 eBay.com 手工刊登一个中国生产、中国发货的原创 POD T 恤，并由 CJ 手工履约。

## 当前状态

- 角色：当前主实验。
- 状态：有条件执行，尚未允许真实刊登。
- 已完成：eBay Personal 与 Payoneer 收款链路已建立。
- 待验证：具体 SKU、供货关系、中国生产地、实际发货地、认可物流、首扫时效、样品质量和毛利。

当前状态以根目录 [`docs/03-decision-log.md`](../docs/03-decision-log.md) 中的 `D-20260719-003` 和 [`docs/04-experiment-log.md`](../docs/04-experiment-log.md) 中的 `EXP-20260719-001` 为准。

## 关键入口

- [`docs/10-cj-ebay-china-pilot.md`](docs/10-cj-ebay-china-pilot.md)：完整执行 Gate、客服确认模板、停止条件和人工接管路径。
- [`../docs/08-platform-research-2026-07.md`](../docs/08-platform-research-2026-07.md)：平台、收款和供应商对比证据。

## 下一步

1. 注册或登录 CJ，确认 POD、样品、订单和客服模块可用。
2. 只选择一个中国生产的基础款 POD T 恤 SKU。
3. 取得供货、转售、生产地、发货地和买家数据用途书面确认。
4. 确认美国线路符合 eBay 认可物流和揽收扫描要求。
5. 下单样品，核对质量、包装、成本和时效。
6. Gate 全部通过后手工创建 eBay 草稿，最后由人决定是否发布。

## 人工决策 Gate

- SKU、供货、生产地、物流、样品、价格或退货任一项无法确认，即停止。
- 不把 CJ 自动刊登、订单同步或跟踪回传视为已验证能力。
- 未经人工批准，不创建真实刊登、不接受订单、不连接生产环境。
- 账户截图、客服工单和订单信息只保存在 Git 忽略的 `private/`。
