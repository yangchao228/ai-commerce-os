# CJdropshipping + eBay 中国履约试点

核验日期：2026-07-19
适用分支：`china`
当前状态：准备 Gate，尚未允许真实刊登

## 目标

用一个原创 POD T 恤 SKU 验证下面这条最小链路：

```text
中国生产
→ 中国仓/供应商发货
→ eBay.com 手工刊登
→ 买家真实下单
→ CJ 手工履约
→ 合规物流揽收与跟踪
→ 买家签收
→ eBay 发款至 Payoneer
```

本试点不验证批量刊登、自动订单同步或自动化运营。

## 已知事实与未决问题

### 已知事实

- eBay Personal 卖家和 Payoneer 已完成连接。
- Printful 海外生产商品无法通过当前账户的物品所在地校验。
- eBay 允许与批发供应商事先达成协议后的第三方代发，卖家仍承担交付和买家体验责任。
- 中国大陆所在地商品必须满足 eBay 大中华区直邮、认可物流、跟踪号和揽收扫描要求。
- CJ 提供 POD、中国仓、样品和直接下单能力。
- CJ 官方帮助说明，从 CJ 直接向 eBay 刊登要求 eBay Business 账户。

### 未决问题

- 哪个具体 T 恤 SKU 在中国生产，并从哪里完成首个承运扫描？
- 该 SKU 到美国可用的 CJ 线路是否被 eBay 认可？
- 生产加物流交接能否稳定落在 eBay 刊登处理时间内？
- CJ 是否能书面确认供货、转售、代发及买家数据仅用于履约？
- eBay Personal 是否允许手工创建该中国所在地 POD 刊登？

## 默认执行模式

第一单采用人工路径：

1. 在 CJ 选择并设计一个中国 POD SKU。
2. 取得 SKU、供货和物流书面证据。
3. 在 eBay 手工创建一条草稿，不立即发布。
4. 人工核对价格、所在地、处理时间、物流和退货政策。
5. 通过 Gate 后，由人确认发布。
6. 真实订单产生后，在 CJ 手工下单。
7. 人工核对收件信息、SKU、尺码、颜色和设计版本。
8. CJ 发货后，人工确认承运商名称和跟踪号已正确进入 eBay。

CJ 自动刊登、订单同步和跟踪回传只能作为后续独立实验，不能作为首单前提。

## Gate 1：CJ 账户

- [ ] 使用真实个人信息创建 CJ 账户。
- [ ] 开启双重验证或可用的账户安全措施。
- [ ] 配置生产费用支付方式；不在仓库保存卡号、Cookie 或 Token。
- [ ] 确认可以进入 POD、样品、订单和客服模块。
- [ ] 将账户截图和原始证明保存在 Git 忽略的 `private/`。

通过标准：可以创建 POD 设计并生成样品订单，但尚不需要连接 eBay。

## Gate 2：SKU 与生产地

首选只保留一个基础款 T 恤 SKU，并记录：

| 字段 | 待验证值 |
|---|---|
| CJ 商品 URL / SKU | TBD |
| 空白衫品牌/型号 | TBD |
| 面料与克重 | TBD |
| 可售颜色 | TBD |
| 尺码范围 | TBD |
| 印花工艺 | TBD |
| POD 生产城市 | TBD |
| 发货仓/供应商城市 | TBD |
| 商品成本 | TBD |
| 印花费用 | TBD |
| 生产时间 | TBD |
| 缺货处理 | TBD |

- [ ] 商品页或 CJ 客服确认 POD 在中国生产。
- [ ] 客服确认美国订单从中国发货，不自动切换到海外仓。
- [ ] 取得可用于 eBay 物品所在地的真实城市、省份和邮编。
- [ ] 确认所有准备刊登的尺码与颜色均由同一履约路径供应。
- [ ] 确认包装不会出现其他零售平台的名称、价格或促销材料。

通过标准：每个关键字段都有商品页、客服工单或订单页面证据；不能只依赖平台宣传页。

## Gate 3：供货关系与数据边界

向 CJ 客服取得书面确认：

```text
I am an individual eBay seller based in mainland China. I plan to sell one
original print-on-demand T-shirt that will be produced and shipped from China.

Before listing, please confirm in writing:
1. I am allowed to list and resell this exact SKU on eBay.
2. CJ will act as the wholesale supplier and fulfill orders directly to buyers.
3. Buyer order data will be used only to fulfill the relevant order.
4. The parcel will not contain another retailer's invoice, price, or promotion.
5. The exact production location and first carrier acceptance-scan location.
```

- [ ] 取得客服工单编号或正式条款链接。
- [ ] 供货确认覆盖选定的具体 SKU。
- [ ] 买家信息用途限制清楚。

通过标准：满足 eBay 在刊登前已经与批发供应商达成供货安排的要求。

## Gate 4：物流合规

针对“该 SKU → 美国”的实际线路记录：

| 字段 | 待验证值 |
|---|---|
| CJ 物流线路名称 | TBD |
| eBay 承运商显示名称 | TBD |
| 是否为 SpeedPAK/认可服务 | TBD |
| 跟踪号格式 | TBD |
| 预计首次揽收时间 | TBD |
| 预计送达时间 | TBD |
| 运费 | TBD |
| 可追踪节点 | TBD |
| 丢件/延误赔付条件 | TBD |

- [ ] 在 eBay Direct Shipping Policy 的认可服务中找到对应线路，或取得 eBay 的书面确认。
- [ ] 确认跟踪号能以 eBay 接受的承运商名称上传。
- [ ] 确认首次揽收扫描能落在计划设置的处理时间内。
- [ ] 处理时间覆盖 POD 生产、质检、打包和交运，不使用供应商最乐观值。
- [ ] 物流服务等级不低于买家结账时选择的服务。

通过标准：路线、承运商名称、跟踪格式和揽收时限全部明确。仅有“可发美国”不足以通过。

## Gate 5：样品与成本

- [ ] 下单一件真实样品，核对设计版本和尺码。
- [ ] 检查面料、尺寸误差、印花位置、色差、包装和异味。
- [ ] 保存商品、包装、标签和订单时间线照片。
- [ ] 记录样品商品费、印花费、运费、支付费和汇率损耗。
- [ ] 建立第一版单件毛利表，预留退款、重发和汇率缓冲。

通过标准：样品质量可售，且按真实成本定价后仍有非负的风险调整毛利。

## Gate 6：eBay 草稿

- [ ] 手工创建一个固定价格草稿，只保留已验证的颜色和尺码。
- [ ] 物品所在地填写 CJ 实际中国发货地，不填写上海住址，也不填写海外地址。
- [ ] 标题和描述只描述原创星盘、修行、宇宙等通用主题，不出现受保护作品或角色名称。
- [ ] 处理时间采用 Gate 4 的保守值。
- [ ] 运送服务与 Gate 4 的实际服务匹配。
- [ ] 退货地址、期限、运费承担和瑕疵处理可以执行。
- [ ] 草稿通过 eBay 类目、账户和所在地校验。

通过标准：草稿无平台错误，所有承诺均有供应商和物流证据支撑。

## 发布前人工确认

满足以下全部条件后，才允许点击发布：

- [ ] Gate 1–6 全部通过。
- [ ] 商品图和文案通过知识产权检查。
- [ ] 用户确认最终售价、库存数量、处理时间、运费和退货政策。
- [ ] 用户确认首单履约周转资金可用。
- [ ] 已建立 `EXP-20260719-001` 的证据目录和观察窗口。

## 首单履约

```text
eBay 真实订单
→ 人工核对付款状态和地址
→ CJ 按准确 SKU/设计/尺码/颜色下单
→ 人工复核费用和预计时间
→ CJ 生产与质检
→ 取得认可承运商和跟踪号
→ 在处理时间内确认 eBay 跟踪状态
→ 跟踪异常时主动联系 CJ 和买家
→ 签收
→ 记录 eBay 发款与 Payoneer 到账
→ 计算真实毛利并复盘
```

不得使用朋友虚构订单、自买自卖或其他操纵交易方式测试。

## 停止条件

出现任一情况立即停止发布或结束实验：

- CJ 无法确认具体 SKU 的中国生产和中国首扫。
- 可用线路不属于 eBay 集成或认可物流。
- 首次揽收无法稳定落在处理时间内。
- CJ 无法提供刊登前的供货/转售安排证据。
- 手工刊登仍要求 Business 账户或营业执照。
- 风险调整毛利为负，或超出项目预算。
- 样品质量、尺码或包装不可接受。
- 商品设计存在不可消除的知识产权风险。

停止不是失败；必须把阻塞点、截图、客服工单和下一方案写入 Experiment Log。

## 官方来源

以下页面于 2026-07-19 核验：

- [eBay Direct Shipping Policy](https://export.ebay.com/sea-en/policies/direct-shipping-policy/)
- [eBay Dropshipping Policy](https://www.ebay.com/help/policies/listing-policies/drop-shipping-policy?id=4176)
- [eBay Drop Shipping Guide](https://export.ebay.com/en/services-tools/shipping/shipping-tips-and-best-practice/drop-shipping/)
- [CJ：连接 eBay](https://cjdropshipping.com/article-details/44)
- [CJ：eBay 刊登失败原因](https://cjdropshipping.com/article-details/69)
- [CJ：POD 使用说明](https://cjdropshipping.com/article-details/42?menuActiveIdx=0&menuOpenIdx=2)
- [CJ：兼容平台](https://www.cjdropshipping.com/article-details/Compatible-Platforms-to-Which-You-Can-List-CJ-s-Products)
- [CJ：仓库 FAQ](https://www.cjdropshipping.com/help-center?faqType=5&navType=faq&pageNum=9&scrollToNum=400)
- [CJ POD](https://cjdropshipping.com/printonDemand/home)
