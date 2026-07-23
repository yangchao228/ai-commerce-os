# 平台调研与首发方案（初版 2026-07-12，更新 2026-07-19）

适用对象：中国大陆个人创业者  
当前目标：用 POD、低库存方式跑通第一笔真实跨境订单。

## 2026-07-19 路线更新：china 分支

当前主链路调整为：

- 销售平台：eBay.com
- 卖家主体：中国大陆个人卖家
- 收款：Payoneer，已与 eBay 连接
- 供应商候选：CJdropshipping 中国 POD
- 首发品类：一个原创基础款 T 恤 SKU
- 执行方式：手工刊登、手工履约优先；不把自动集成视为已验证能力

调整原因：Printful 使用海外生产地点，商品推送 eBay 时触发当前个人卖家账户的物品所在地限制。将海外实际发货商品虚报为中国发货不符合 eBay 对物品所在地、物流和揽收扫描的要求。

这条路线当前为“有条件接受”：eBay + Payoneer 已通过账户 Gate，但 CJ 的具体 SKU、供货关系、生产地、物流线路和首扫时效仍需逐项验证。执行清单见 `cjdropshipping/docs/10-cj-ebay-china-pilot.md`。

## 2026-07-12 初步结论（历史快照）

推荐首发组合：

- 目标市场：美国
- 销售平台：eBay.com
- 卖家主体：个人卖家
- 收款：Payoneer
- POD：Printful
- 首发品类：基础款 Unisex T-shirt
- 首批实验：10 个商品

最终选择仍需通过实际账户审核验证。

该初步结论的 Printful 供应商部分已被 `D-20260719-003` 替代，保留本节用于记录路线变化依据。

## 平台对比

| 平台/组合 | 个人起步 | 平台流量 | POD | 经营链路 | 当前判断 |
|---|---:|---:|---:|---:|---|
| eBay + Printful | 支持，需审核 | 有 | 高 | 完整 | 首选 |
| TeePublic | 全球设计师，需验证 | 有 | 平台自带 | 中低 | Plan B |
| Spreadshirt | Partner 模式，需验证 | 有 | 平台自带 | 中低 | 备用 |
| Redbubble | 艺术家账户 | 有 | 平台自带 | 中低 | 费用偏高，不推荐 |
| Shopify + Printful | 可搭站 | 无 | 高 | 完整 | 第二阶段 |
| Amazon | 大陆卖家需营业执照 | 有 | 中 | 完整 | 当前排除 |
| TikTok Shop 跨境 | 大陆主体需企业营业执照 | 有 | 中 | 完整 | 当前排除 |
| Etsy | 中国大陆不能新开店 | 有 | 高 | 完整 | 排除 |
| Printify + eBay US | 要求美国公民/美国企业及美国银行 | - | - | - | 排除 |

## 为什么首选 eBay + Printful

eBay 负责流量、支付、订单、消息和评价；Printful 负责按需生产、包装与发货；我们负责选题、合规、设计、定价、客服、退货和数据复盘。

这条路线既不囤货，又能真实验证完整的跨境电商链路，比只上传设计、由平台包办经营的创作者 POD 平台更符合 AI Commerce OS 的目标。

## 关键风险

1. 账户审核：eBay、Payoneer、Printful 均可能追加身份验证。
2. 资金时间差：eBay 新卖家款项可能被保留，但 Printful 会先扣生产和运费。
3. 新卖家限额：初期无法大量刊登。
4. 退货责任：POD 不代表卖家不承担售后。
5. 热点侵权：动漫、名人、品牌、台词、歌词和商标词暂不触碰。
6. T 恤尺码：需实物样品、明确尺码表并预留退货损耗。

建议首轮实验预算上限为人民币 1500–2500 元，用于样品、订单履约周转和意外成本。这是项目建议，不是平台强制收费。

## Day 0：账户可行性验证

### Gate A：Payoneer

- 注册中国大陆个人账户
- 完成身份验证
- 确认可用于 eBay 平台收款

### Gate B：eBay

- 使用真实大陆个人信息注册
- 选择 Personal
- 完成卖家和管理支付验证
- 绑定 Payoneer
- 查看初始刊登/销售限额
- 暂不购买店铺订阅

### Gate C：Printful

- 创建账户
- 添加信用卡或 PayPal 作为生产费用支付方式
- 连接 eBay
- 创建一个未发布商品草稿
- 核对商品所在地、处理时间、物流和退货规则

结果：账户和付款方式可配置，但海外生产地点无法通过当前 eBay Personal 账户的所在地校验，供应商 Gate 未通过。

三个 Gate 全部通过后，正式把首发方案状态从 Proposed 改为 Accepted。

## Gate D：CJdropshipping 中国履约

以下条件必须同时满足：

- CJ 账户可正常使用 POD、样品和订单功能。
- 选定 SKU 明确在中国生产，并从可核验的中国仓或供应商地址发货。
- CJ 书面确认允许卖家在 eBay 转售该 SKU，并按订单直接发给买家。
- 物流服务属于 eBay 集成或认可服务，且美国订单能在刊登处理时间内产生揽收扫描。
- 商品成本、印花费、运费、平台费、退款风险和汇率损耗已进入毛利表。
- 样品的面料、尺码、印花、包装通过人工检查。
- 手工创建的 eBay 中国所在地草稿通过账户和类目校验。

注意：CJ 官方帮助页说明，从 CJ 直接向 eBay 刊登要求 Business 账户。当前个人卖家不能把 CJ 的“一键刊登”作为前置假设，第一单默认手工创建 eBay 刊登并手工履约。

## Plan B

如果 eBay 个人卖家审核或连接失败，转向 TeePublic：

- 平台自带生产和履约
- 可使用 PayPal 或 Payoneer 收益
- 适合快速验证设计需求

但 TeePublic 的账户分类会影响站内搜索曝光；Pending 和 Apprentice 账户不能获得正常站内搜索曝光，因此首批约 10 个设计必须保持原创、完整和高质量。

## 本轮直接依据的官方资料

核验日期：2026-07-19。

- [eBay Direct Shipping Policy](https://export.ebay.com/sea-en/policies/direct-shipping-policy/)：中国大陆所在地商品涉及 SpeedPAK/认可物流、跟踪号上传和处理时间内揽收扫描要求。
- [eBay Dropshipping Policy](https://www.ebay.com/help/policies/listing-policies/drop-shipping-policy?id=4176)：允许通过批发供应商代发；不允许成交后从其他零售商或市场采购并直发买家。
- [eBay Drop Shipping Guide](https://export.ebay.com/en/services-tools/shipping/shipping-tips-and-best-practice/drop-shipping/)：要求卖家拥有库存，或在刊登前已与批发供应商达成供货协议。
- [CJ：连接 eBay](https://cjdropshipping.com/article-details/44)：CJ 支持 eBay 授权和订单履约，但本项目仍需实测个人账户边界。
- [CJ：eBay 刊登失败原因](https://cjdropshipping.com/article-details/69)：CJ 官方说明其直接刊登路径要求 eBay Business 账户。
- [CJ：POD 使用说明](https://cjdropshipping.com/article-details/42?menuActiveIdx=0&menuOpenIdx=2)：支持选择 POD 商品、上传设计、保存并直接下单。
- [CJ：兼容平台](https://www.cjdropshipping.com/article-details/Compatible-Platforms-to-Which-You-Can-List-CJ-s-Products)：列出 eBay 对接，同时说明不支持的平台可手工刊登和下单；是否适用于个人 eBay 必须以实际 Gate 为准。
- [CJ：仓库 FAQ](https://www.cjdropshipping.com/help-center?faqType=5&navType=faq&pageNum=9&scrollToNum=400)：列出中国仓；具体 SKU 的实际生产和发货地址仍需单独确认。
- [CJ POD](https://cjdropshipping.com/printonDemand/home)：支持按单生产、样品和 POD 履约。

早期其他平台与供应商资料仍保留在项目调研证据中，但不作为 china 分支当前执行依据。
