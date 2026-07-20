# TeePublic 跨境电商 AI 项目执行手册

> 用 AI 辅助完成细分市场研究、原创设计、商品资料和流量素材；先完成账户 Gate，获得 Artisan 后启动 30 天美国 POD 需求观察。

## 0. 文档状态

- 适用对象：中国大陆个人创业者
- 目标市场：美国
- 销售平台：TeePublic
- 业务模式：平台型 Print-on-Demand（POD）
- 首发品类：T 恤
- 首轮规模：1 个细分人群、10 个原创设计
- 核验日期：2026-07-15
- 文档状态：Draft / 可执行实验方案

本手册是 `docs/08-platform-research-2026-07.md` 中 TeePublic 辅链路的执行方案，不自动取代 `cjdropshipping/docs/10-cj-ebay-china-pilot.md` 定义的 eBay + CJ 中国履约主实验。

只有出现以下情况之一，才把本方案升级为当前主实验：

1. eBay、Payoneer 或 CJ 中国履约的关键 Gate 未通过。
2. 项目负责人明确决定先用 TeePublic 验证设计需求。
3. 单独批准一个不影响 eBay 主线的小规模 TeePublic 实验。

---

## 1. 项目目标

### 1.1 两个观察时钟

- **启动与账户时钟**：从机会确认到首批 10 个设计发布，并获得 Artisan / Apprentice 结果或 Pending 到达内部等待上限，单独记录耗时。
- **需求观察时钟**：获得 Artisan 后开始计算 30 天；若人工批准 Pending 直链小实验，只能验证外部触达，不能验证站内搜索需求。

启动阶段完成以下闭环：

```text
需求证据
→ 细分人群
→ 关键词簇
→ 10 个设计 Brief
→ AI 初稿与人工修订
→ 合规检查
→ TeePublic 上架
→ Artisan 分类验证
→ 站内搜索与外部冷启动
→ 销售或失败证据
→ 下一轮决策
```

### 1.2 成功标准

必须完成：

- TeePublic 账户可以正常使用。
- PayPal 或 Payoneer 收款信息完成配置并通过平台验证。
- 店铺头像、Banner、简介和社交链接完整。
- 选择 1 个有真实需求证据的细分人群。
- 完成并上架 10 个原创、风格统一、概念独立的设计。
- 记录账户分类、搜索收录、商品链接和上架截图。
- 发布至少 10 张 Pinterest Pin 和 3 条短视频测试素材。
- 完成 4 次周复盘。
- 获得第一笔订单，或形成能够定位问题的失败证据。

### 1.3 Guardrail

- 侵权投诉：0
- 平台警告：0
- 未经人工审核的商品：0
- 无需求证据的设计：0
- 无法解释来源的图片元素：0
- 批量低质量铺货：0
- 公开仓库中的身份证、账户、税务和收款信息：0
- 第一轮付费广告预算：0

---

## 2. 业务模型

### 2.1 各方职责

| 角色 | 职责 |
|---|---|
| TeePublic | 商城、结账、定价、促销、生产、发货和售后体系 |
| 我们 | 市场研究、原创设计、合规、商品资料、外部流量和复盘 |
| AI | 生成候选、聚类、初稿、格式转换和分析建议 |
| 人 | 选择方向、核验事实、判断原创性、审查侵权和批准发布 |

TeePublic 使用平台自己的生产与履约体系，本方案不使用 Printful。

### 2.2 收入逻辑

TeePublic 统一控制商品零售价和站内促销，设计者不能自行修改商品价格。设计者按平台公布的 Artist Earnings 获得收益；账户分类和促销状态会影响单笔收入。

执行前必须核对：

- [当前 Artist Earnings](https://www.teepublic.com/earnings)
- [账户分类如何影响收益](https://teepublic.zendesk.com/hc/en-us/articles/15382498334231-How-does-my-Account-Category-determine-my-earnings)
- [平台定价规则](https://teepublic.zendesk.com/hc/en-us/articles/115012518668-Can-I-change-the-price-of-my-products)

收益不能只看成交数量。每周应下载 Earnings Report，记录商品类型、促销状态、实际收益和取消订单。

### 2.3 收款

截至核验日期，TeePublic 官方说明设计者通过 PayPal 或 Payoneer 按月收款，通常在每月 15 日支付上一个自然月的销售收益。

官方来源：

- [How do I get paid?](https://teepublic.zendesk.com/hc/en-us/articles/115012518628-How-do-I-get-paid)
- [How much do I get paid?](https://teepublic.zendesk.com/hc/en-us/articles/115012361187-How-much-do-I-get-paid)

中国大陆个人能否顺利完成注册、身份、税务和收款验证，必须以实际账户 Gate 为准。不要使用虚假所在地、借用身份或不属于自己的收款账户。

---

## 3. TeePublic 最关键的账户 Gate

### 3.1 账户分类

TeePublic 当前将设计者账户分为：

- `Artisan`：有资格进入站内搜索，通常收益也高于 Apprentice。
- `Apprentice`：不能进入站内搜索。
- `Pending`：店铺可以通过直接链接访问，但不能进入站内搜索，收益按 Apprentice 口径处理。

TeePublic 官方明确把高量上传、缺少选择、自动化感较强的 vector pack 或 clip art 内容列为 Apprentice 的典型信号。平台不接受主动申请升级，因此第一批作品会直接影响后续经营价值。

官方来源：

- [What are Account Categories?](https://teepublic.zendesk.com/hc/en-us/articles/14297563940375-What-are-Account-Categories)
- [Why does my Account Category say Pending?](https://teepublic.zendesk.com/hc/en-us/articles/22603722577431-Why-does-my-account-category-say-Pending-Is-my-shop-active)

### 3.2 首批账户验收

首次上传前完成：

- [ ] 使用真实身份注册
- [ ] 邮箱和账户安全设置完成
- [ ] PayPal 或 Payoneer 配置完成
- [ ] 税务/身份资料按平台要求提交
- [ ] 头像完成
- [ ] Banner 完成
- [ ] 英文店铺简介完成
- [ ] 至少一个真实社交主页链接
- [ ] 10 个首批设计已全部通过内部 QA
- [ ] 每个设计的证据和源文件已归档

TeePublic 官方建议完善上述店铺资料并至少上传 10 个设计，以启动账户分类审核。上传前应重新打开官方说明核对规则是否变化。

### 3.3 分类决策

| 结果 | 动作 |
|---|---|
| Artisan | 继续执行 30 天流量实验 |
| Pending | 等待平台分类，同时只做少量外部直链验证；首批 10 个设计上传后等待 7 个日历日仍未分类，则暂停新增设计并把账户 Gate 记为 Inconclusive |
| Apprentice | 停止继续铺设计，复盘首批质量；需要继续时转测 Spreadshirt |
| 无法完成账户/收款验证 | 停止方案并记录 Gate 失败证据 |

7 个日历日是本项目控制继续投入的内部等待上限，不代表 TeePublic 官方处理承诺。

---

## 4. 第一轮市场策略

### 4.1 只选一个细分人群

细分公式：

```text
具体人群 × 使用场景 × 情绪或身份 × 礼物节点
```

候选示例：

- birdwatching mom × birthday × identity gift
- night shift nurse × coffee × workplace humor
- retired RV mechanic × retirement × pride
- introvert gardener × weekend gardening × quiet identity

示例只用于说明结构，不代表已经验证的市场机会。

### 4.2 需求证据要求

AI 可以生成候选，不能单独证明需求。每个进入设计阶段的细分市场至少需要 2 类实时证据：

- TeePublic 搜索自动补全、结果数量和现有商品形态
- Google Trends 的趋势变化
- Pinterest Trends 或相关关键词表现
- Amazon、Etsy 等平台的搜索联想和评价语言
- Reddit、Facebook Group、论坛里的真实人群表达
- 节日、职业纪念周或礼物场景的明确时间窗口

每条证据记录：

```text
来源 URL
核验日期
搜索词
截图路径
观察事实
推断
置信度
```

观察事实和推断必须分开。例如：

```text
事实：搜索结果中出现 120 个相关设计。
推断：存在需求，但竞争强度尚未确认。
```

### 4.3 机会评分

使用 `TeePublic Opportunity Profile v1.1`。每项 1–5 分，先写观察依据，再评分：

| 维度 | 权重 | 判断问题 |
|---|---:|---|
| 需求证据 | 15% | 是否有可追溯的实时搜索、讨论或购买信号？ |
| 购买意图 | 20% | 用户是否愿意把这个表达穿在身上或作为礼物购买？ |
| 品牌匹配 | 15% | 是否符合 Mortal Lantern Studio 的东方幻想世界观？ |
| 原创空间 | 15% | 是否能形成与现有商品明显不同的视觉表达？ |
| 缩略图辨识度 | 10% | 缩小到 200×200 后是否仍有明确主体和视觉钩子？ |
| 低竞争程度 | 10% | 是否存在尚未被满足的表达角度？ |
| 系列延展性 | 10% | 是否能产生 10 个概念独立的设计？ |
| IP 安全性 | 5% | 是否能完全避开品牌、人物和受保护表达？ |

加权总分 = 各项 1–5 分 × 对应权重后求和，结果仍为 1–5 分。

进入设计阶段的最低条件：

- 加权总分不低于 3.8/5。
- 需求证据不低于 3 分。
- IP 安全性必须为 5 分。
- 能写出至少 10 个不同概念。
- 平台账户、定价收益和当前实验预算的经济性 Gate 没有未解决的阻塞项。

IP 安全性或平台经济性 Gate 未通过时直接 Reject，不允许人工 Exception。只有需求证据不足但风险可控时，才可由人工批准一个带证据缺口的最小实验。

礼物节点、时效窗口和长期性仍必须写入机会卡，但不重复进入加权分数。评分使用根目录 `templates/product-opportunity-card.md`，AI 推荐后仍由人工确认 Go / Hold / Reject。

这些阈值是项目内部实验规则，不是行业基准。

---

## 5. AI 工作流

### 5.1 工作流总览

```text
实时证据输入
→ AI 生成机会候选
→ 人工选择一个细分人群
→ AI 生成关键词簇
→ 人工核验搜索与商标
→ AI 生成 10 个设计 Brief
→ 人工批准 Brief
→ AI 生成视觉初稿
→ 人工编辑与原创性审查
→ AI 生成上架资料
→ 人工合规复核
→ 手工发布
→ AI 汇总数据并提出复盘建议
→ 人工作出 Continue / Pivot / Stop / Inconclusive 决策
```

### 5.2 自动化边界

| 环节 | AI 可做 | 人必须做 |
|---|---|---|
| 市场研究 | 生成候选、整理证据、聚类评论 | 打开来源、确认实时性、选择市场 |
| 关键词 | 扩展长尾词、分类搜索意图 | 检查真实搜索结果和商标风险 |
| 设计 | 生成概念、构图和初稿 | 判断原创性、修图、检查印刷效果 |
| 文案 | 生成标题、标签和描述草稿 | 确认相关性、真实性和自然表达 |
| 合规 | 根据清单标记风险 | 完成最终侵权判断和发布批准 |
| 发布 | 校验字段完整、准备发布包 | 登录账户并手动上传 |
| 流量 | 生成 Pin、短视频脚本和素材变体 | 选择渠道、发布、处理互动 |
| 复盘 | 汇总数据、识别漏斗问题 | 判断继续、调整或停止 |

第一轮禁止：

- 自动登录并批量发布。
- 自动抓取并复制其他设计。
- 用无关热门标签获取曝光。
- 未核验需求就批量生成数百个商品。
- 让 AI 自动作出侵权安全结论。
- 用平台账号分类机制做规避性操作。

### 5.3 细分市场 Prompt 框架

```text
你是美国 POD 商品机会研究助手。

目标：基于我提供的实时证据，生成适合 TeePublic T 恤的细分人群机会。

约束：
1. 不使用影视、动漫、球队、品牌、名人、歌词、台词或未经授权的流行 IP。
2. 不把模型记忆中的趋势当作实时事实。
3. 每个判断必须引用我提供的证据编号。
4. 优先长期身份、职业、兴趣和礼物场景。
5. 输出候选，不替我决定上架。

输入：
- 目标市场：美国
- 品类：T-shirt
- 实时证据：[粘贴证据]

输出 JSON：
- niche_id
- audience
- scene
- identity_or_emotion
- gift_event
- evidence_ids
- opportunity
- differentiation
- risks
- profile_name: TeePublic Opportunity Profile v1.1
- dimension_evidence_and_scores
- weighted_formula
- weighted_score
- hard_gates
- gate_result: Pass / Fail / Exception
- recommendation: Go / Hold / Reject
```

### 5.4 关键词 Prompt 框架

```text
基于已确认的细分人群和搜索证据，生成一个 TeePublic 商品关键词簇。

要求：
- 只生成与设计内容直接相关的词。
- 一个主搜索词。
- 5–10 个辅助标签。
- 区分人群、场景、风格、礼物节点。
- 标记可能涉及商标或热门 IP 的词，禁止自动采用。
- 不虚构搜索量。

输出：
- main_keyword
- supporting_tags
- buyer_intent
- risky_terms
- manual_checks
```

### 5.5 设计 Brief Prompt 框架

正式进入视觉探索前，先用根目录 `templates/design-brief.md` 建立可追溯 Brief；以下 Prompt 只负责生成候选内容。

```text
为同一个细分人群生成 10 个风格统一、概念独立的 T 恤设计 Brief。

统一风格：
- 色板：[填写]
- 线条：[填写]
- 字体方向：[填写]
- 构图规则：[填写]
- 品牌气质：[填写]

要求：
1. 10 个设计不能只替换一句文字。
2. 至少包含文字排版、徽章、物品插画和场景表达等不同构图。
3. 不引用现有品牌、人物、影视、歌词、台词和知名商品视觉。
4. 每个 Brief 说明原创角度、目标买家和购买场景。
5. 输出禁止元素和人工检查点。

输出：
- design_id
- concept
- buyer
- occasion
- visual_composition
- text_if_any
- original_angle
- forbidden_elements
- manual_review_points
```

### 5.6 上架资料 Prompt 框架

```text
根据已经通过人工审核的设计 Brief 和关键词证据，生成 TeePublic 上架资料。

要求：
- 标题自然、具体，不堆关键词。
- 主标签与核心购买意图一致。
- 辅助标签只描述真实存在的画面、风格、人群和场景。
- 描述用 2–3 句英文解释设计和适用人群。
- 不使用无法验证的销量、质量或官方授权表述。
- 输出必须保留人工审核状态。

输出 JSON：
- design_id
- title
- main_tag
- supporting_tags
- description
- evidence_ids
- ip_review_status
- human_approved
```

---

## 6. 首批 10 个设计标准

### 6.1 系列结构

建议分布：

- 3 个文字排版设计
- 3 个物品或角色插画设计
- 2 个徽章式设计
- 2 个场景或身份表达设计

系列统一项：

- 3–5 个固定主色
- 一致的线条和阴影逻辑
- 一致的字体类别
- 一致的幽默或情绪强度
- 统一的店铺头像、Banner 和商品视觉语言

每个设计必须变化：

- 核心概念
- 构图
- 文案或视觉叙事
- 购买场景
- 主搜索词

### 6.2 设计 QA

视觉检查：

- [ ] 缩小到商品列表尺寸仍然清楚
- [ ] 深色和浅色服装均有可读方案
- [ ] 文字拼写、语法和标点正确
- [ ] 手指、肢体、物体结构和透视正常
- [ ] 没有残留水印、签名、伪文字或生成噪点
- [ ] 没有明显模仿某位在世艺术家的专属风格
- [ ] 文件符合 TeePublic 上传页当日公布的尺寸、格式、颜色和透明背景要求
- [ ] 最终导出文件已实际打开检查

原创性检查：

- [ ] 保存设计 Brief、提示词、初稿和修改记录
- [ ] 对核心画面做反向图片搜索
- [ ] 对核心短语做通用网页搜索
- [ ] 对美国市场相关名称和短语做 USPTO 商标检索
- [ ] 没有复制竞品构图、文案和视觉组合
- [ ] 所有字体、素材和模型输出具备商业使用依据

合规检查：

- [ ] 无品牌 Logo、商品外观或商标词
- [ ] 无影视、动漫、游戏和球队元素
- [ ] 无名人姓名、肖像和标志性形象
- [ ] 无未授权歌词、台词、书摘和艺术作品
- [ ] 无误导性的官方、正版、认证或联名表达
- [ ] 无仇恨、违法、骚扰和平台限制内容

最终发布审批：

```text
AI QA：Pass / Fail
人工视觉审核：Pass / Fail
人工合规审核：Pass / Fail
发布批准人：
批准日期：
证据路径：
```

---

## 7. 搜索与流量方案

### 7.1 站内搜索

TeePublic 官方说明标签驱动商城搜索，主标签尤其重要：

- [What are tags?](https://teepublic.zendesk.com/hc/en-us/articles/115012521088-What-are-tags)

每个设计使用：

- 1 个主标签
- 5–10 个高度相关辅助标签
- 1 个自然英文标题
- 2–3 句英文描述

不要：

- 添加与设计无关的热门词
- 把同一组标签机械复制到全部设计
- 使用品牌、人名或流行 IP 吸引搜索
- 用数十个近义词堆砌标题

### 7.2 外部冷启动

第一轮不买广告。原因：平台定价和单笔收益不可控，尚无转化数据，付费流量难以判断能否回本。

最低内容包：

| 对象 | 数量 | 目的 |
|---|---:|---|
| Pinterest Pin | 每个设计 1 张，共 10 张 | 测试视觉搜索和长期流量 |
| 额外 Pin | 信号最好的 3 个设计各 1 张 | 测试不同标题和版式 |
| Instagram/TikTok Short | 最好的 3 个设计各 1 条 | 测试人群共鸣和短视频表达 |
| 商品直达链接 | 每个设计 1 个 | 减少跳转 |

短视频模板：

```text
0–2 秒：点名目标人群或场景
2–6 秒：展示设计细节
6–10 秒：展示商品效果
10–12 秒：轻量行动提示
```

禁止在无关社区群发链接。优先发布有信息价值、能代表目标人群身份的内容。

官方参考：

- [How can I promote my designs?](https://teepublic.zendesk.com/hc/en-us/articles/115012364847-How-can-I-promote-my-designs)
- [What Is Off-Site Marketing?](https://teepublic.zendesk.com/hc/en-us/articles/4406677147927-What-Is-Off-Site-Marketing)

### 7.3 数据缺口

不要默认 TeePublic 会提供完整的商品曝光、点击和转化漏斗。第一轮使用以下证据：

- 账户分类状态
- 用无痕窗口执行的搜索收录检查
- 商品和店铺直接链接
- 固定日期的搜索位置截图
- Pinterest/Instagram/TikTok 的曝光和外链点击
- TeePublic 商品销售计数
- TeePublic Earnings Report
- 收到的销售通知和取消记录

平台未提供的数据写 `N/A`，不能写 `0`。

---

## 8. 30 天执行路线

### Day 0：账户可行性 Gate

- 注册 TeePublic
- 完成真实身份、邮箱和安全设置
- 配置 PayPal 或 Payoneer
- 查看并保存当前账户规则、收益表和收款规则
- 确认账户可以创建店铺和上传草稿

输出：

- Gate 结果：Pass / Fail
- 失败原因截图
- 平台规则核验日期

### Week 1：选择市场并建立设计系统

#### Day 1–2：机会池

- 收集 30 个细分机会
- 每个机会至少记录一条初步证据
- 淘汰明显侵权和无法触达的人群

#### Day 3：选定细分人群

- 对候选机会评分
- 选 1 个主细分市场
- 冻结目标人群、场景和礼物节点

#### Day 4：关键词证据

- 建立 1 个主关键词簇
- 对 10 个设计分别定义主搜索词
- 完成商标和竞品初筛

#### Day 5–6：视觉系统

- 生成 3 个风格方向
- 人工选择 1 个
- 固定色板、线条、字体、构图和禁用元素

#### Day 7：周复盘

- 需求是否有真实证据？
- 是否能够产生 10 个独立概念？
- 最大的合规风险是什么？
- 是否出现为了凑数量而降低质量？

Week 1 Gate：细分市场评分通过，视觉规范完成。

### Week 2：生产首批 10 个设计

#### Day 8–9：设计 Brief

- AI 生成 20 个候选概念
- 人工选择 10 个
- 每个概念记录原创角度和购买场景

#### Day 10–12：生成和修订

- 每个 Brief 生成 2–3 个视觉草案
- 人工选择并修改
- 完成缩略图、深浅衣服和拼写检查

#### Day 13：合规 QA

- 反向图片搜索
- 短语和商标搜索
- 字体、素材、模型许可记录
- 人工发布批准

#### Day 14：店铺和上架包

- 完成头像、Banner、简介和社交链接
- 生成 10 份标题、标签和描述
- 确认图片满足上传页当日规格
- 建立或冻结 1 张总实验卡的四类学习阈值
- 为 10 个设计分别建立 Brief 和 listing 记录，不重复创建 10 个总实验

Week 2 Gate：10 个设计全部通过 QA，且没有待解决的高风险合规项。

### 阶段 3：发布与账户分类

#### Day 15：手工发布

- 人工逐个上传 10 个设计
- 记录 URL、发布时间、主标签和截图
- 不追加第二批设计

#### Day 16 起：账户分类

- 记录 Pending / Artisan / Apprentice
- Artisan：结束启动时钟，进入需求观察 Day 1
- Pending：等待并准备外部素材；第 10 个设计上传满 7 个日历日仍未分类时，账户 Gate 记为 Inconclusive 并暂停新增设计
- Apprentice：停止发布并复盘

账户 Gate 不强行截止在 Day 21。它在获得 Artisan / Apprentice，或第 10 个设计上传满 7 个日历日后结束；只有 Artisan 进入完整站内搜索与 30 天需求观察。

### 阶段 4：Artisan 后需求观察 Day 1–30

#### 需求 Day 1–3：搜索与外部内容

- 用无痕窗口检查准确标题和主标签
- 发布 10 张 Pinterest Pin
- 为 3 个最佳设计制作短视频
- 记录外部链接点击

#### 需求 Day 4–15：建立基线

- 固定标题、主标签、商品配置和内容渠道
- 按预设时间点记录搜索状态、外部点击、收藏、订单与收益
- 不因短期焦虑频繁修改

#### 需求 Day 16–29：一次只改一个变量

可测试：

- 主标签
- 标题表达
- Pinterest Pin 版式
- 短视频 Hook

保持不变：

- 目标细分人群
- 核心设计概念
- 同一实验中的其他变量

同时集中胜出信号：

- 对有搜索、点击、收藏或互动信号的设计追加内容
- 不给无信号设计继续堆相似变体
- 下载并保存销售/收益数据

#### 需求 Day 30：复盘

回答：

- 账户 Gate 是否通过？
- 是否获得 Artisan？
- 哪些设计被搜索收录？
- 外部内容带来多少有效点击？
- 是否产生订单和实际收益？
- 问题出在准入、流量、设计、商品还是人群？
- 下一轮 Continue、Pivot、Stop，还是因触达或数据不足记为 Inconclusive？

---

## 9. 指标与诊断

### 9.1 第一轮指标

以下是项目内部实验目标，不是行业平均值：

| 指标 | 目标 |
|---|---:|
| 机会候选 | 30 |
| 选定细分市场 | 1 |
| 设计 Brief | 10 |
| 通过人工审核的设计 | 10 |
| 实际上架设计 | 10 |
| 账户分类 | Artisan |
| 可通过准确标题/独特标签定位的设计 | ≥ 8 |
| Pinterest Pin | ≥ 10 |
| 短视频 | ≥ 3 |
| 可归因的外部商品点击 | ≥ 30 |
| 订单 | ≥ 1 |
| 合规事故 | 0 |

### 9.2 诊断树

```text
账户无法通过
→ 准入问题，停止设计投入

账户为 Apprentice
→ 首批质量/原创呈现/平台匹配问题
→ 停止铺货，复盘或转平台

账户为 Artisan，但商品搜不到
→ 收录、标题或标签问题

商品可搜索，但没有外部点击
→ 内容分发或细分人群触达问题

有外部点击，没有订单
→ 设计吸引力、商品适配或购买意图问题

有订单，收益过低
→ 平台经济性问题

有订单且可重复
→ 扩展同一人群的相邻概念
```

### 9.3 30 天决策规则

`Continue`：

- 获得 Artisan。
- 至少 8 个设计能被定位。
- 出现订单，或出现明显优于其他设计的稳定点击信号。
- 没有合规事故。

`Pivot`：

- 获得 Artisan，但累计至少 30 个可归因商品点击后仍无订单。
- 更换设计角度或细分人群，不增加平台数量。

`Stop`：

- 账户或收款 Gate 无法通过。
- 账户被分为 Apprentice，且平台没有升级路径。
- 出现无法接受的侵权或账户风险。
- 连续两轮细分市场实验没有有效信号。

`Inconclusive`：

- 外部商品点击不足 30。
- 缺少搜索收录或销售证据。
- 数据缺口无法判断设计是否被真实用户看到。

没有流量时，不能把结论写成“设计没有需求”。

---

## 10. 资产与证据结构

建议使用以下目录，不保存敏感账户资料：

```text
teepublic/assets/experiments/
└── EXP-YYYYMMDD-001/
    ├── evidence/
    │   ├── search/
    │   ├── trends/
    │   └── account-status/
    ├── style-guide/
    ├── design-briefs/
    ├── source/
    ├── final/
    ├── mockups/
    ├── promotion/
    ├── listings.csv
    └── results.csv
```

### 10.1 `listings.csv` 字段

```text
experiment_id
design_id
niche
buyer
occasion
evidence_ids
title
main_tag
supporting_tags
description
ip_review_status
human_approved
publish_date
product_url
account_category
search_check_date
search_status
sales
actual_earnings
human_publish_decision
learning_state
state_decided_at
state_evidence_path
```

`human_publish_decision` 只能是 `Go / Hold / Reject`；`learning_state` 只能是 `Winner / Potential / Weak / Inconclusive`。总实验结论写入总实验卡，单设计学习状态写入该设计的 listing 记录。

### 10.2 `results.csv` 字段

```text
experiment_id
design_id
metric
value
status
collected_at
evidence_path
observation_window
account_category
notes
```

`status` 只能是 `Measured`、`N/A` 或 `Unknown`；Measured 的数值可以为 0，`N/A` 和 `Unknown` 不填写伪造数值，也不参与转化率计算。

### 10.3 每周复盘记录

```text
本周完成：
本周真实数据：
新增事实：
此前错误判断：
最大风险：
胜出设计：
淘汰设计：
下周只验证的一个假设：
是否值得自动化：
```

---

## 11. 风险管理

### 11.1 AI 生成内容

当前方案不能假设平台会长期接受所有 AI 生成内容。每次正式上传前重新核对 TeePublic Terms、账户分类和内容政策。

内部执行口径：

- AI 输出只作为初稿。
- 人工对构图、文字、细节和商品适配进行实质修订。
- 保存生成与修改过程。
- 不上传明显批量模板、素材包或低选择性内容。
- 不使用“某某在世艺术家风格”作为生产指令。

### 11.2 知识产权

每个商品必须同时检查：

- 画面版权
- 文案和歌词版权
- 商标
- 姓名与肖像权
- 字体和素材许可证
- AI 工具的商业使用条款

参考入口：

- [TeePublic Terms](https://www.teepublic.com/terms)
- [USPTO Trademark Search](https://tmsearch.uspto.gov/)

检索通过只代表未发现明显风险，不等于获得法律保证。高风险方向直接放弃。

### 11.3 平台依赖

TeePublic 控制定价、搜索、账户分类、促销、生产和客户关系。这个渠道适合验证设计需求，不适合作为唯一长期资产。

长期可沉淀资产应包括：

- 细分人群研究
- 原创设计源文件
- 视觉风格系统
- 关键词和文案库
- 外部受众和内容账号
- 实验数据和决策记录
- 可迁移到其他平台的商品发布包

### 11.4 财务和税务

- 平台公布收益可能变化，每轮实验重新核对。
- 收入按 Earnings Report 的实际到账口径记录。
- 保存收款、汇率和相关费用记录。
- 税务义务按个人所在地和实际经营情况咨询专业人士。
- 不在仓库保存身份证、税号、银行账号和完整收款截图。

---

## 12. 自动化升级条件

第一轮只做人工执行 + AI 辅助。

某个步骤满足以下全部条件后，才进入半自动化：

- 人工重复至少 5 次。
- 输入和输出已经稳定。
- 正确标准可以写成 Checklist。
- 错误可以被发现。
- 失败时可以人工接管。
- 自动化不会绕过合规或平台规则。

优先自动化顺序：

1. 机会卡和证据整理
2. 关键词聚类与重复检查
3. 设计 Brief 生成
4. 文件规格和命名校验
5. 上架资料包生成
6. 推广素材尺寸变体
7. 数据汇总与周报

暂不自动化：

- 账户注册、身份和收款配置
- 侵权最终判断
- 发布批准
- 自动批量上架
- 客诉、法律通知和账号申诉

---

## 13. 立即执行清单

1. 在 `docs/03-decision-log.md` 确认是否正式启用 TeePublic 实验。
2. 完成 Day 0 账户和收款 Gate。
3. 创建 1 张 `EXP-YYYYMMDD-001` 总实验卡，并在首件发布前冻结 Winner / Potential / Weak / Inconclusive 阈值。
4. 收集 30 个细分机会，不先生成图片。
5. 选择 1 个细分人群并记录至少 2 类证据。
6. 建立关键词簇和视觉风格规范。
7. 生成 20 个概念，人工选择 10 个 Brief。
8. 完成设计、原创性和合规 QA。
9. 手工上传首批 10 个设计并等待账户分类。
10. Artisan 后再启动 30 天流量与销售验证；Pending 到达内部等待上限则记录 Inconclusive，不追加第二批设计。

---

## 14. 官方资料

以下链接均应在执行当天重新核验：

- [TeePublic Account Categories](https://teepublic.zendesk.com/hc/en-us/articles/14297563940375-What-are-Account-Categories)
- [TeePublic Pending 与账户审核](https://teepublic.zendesk.com/hc/en-us/articles/22603722577431-Why-does-my-account-category-say-Pending-Is-my-shop-active)
- [TeePublic Tags](https://teepublic.zendesk.com/hc/en-us/articles/115012521088-What-are-tags)
- [TeePublic Artist Earnings](https://www.teepublic.com/earnings)
- [TeePublic 收款方式](https://teepublic.zendesk.com/hc/en-us/articles/115012518628-How-do-I-get-paid)
- [TeePublic 推广设计](https://teepublic.zendesk.com/hc/en-us/articles/115012364847-How-can-I-promote-my-designs)
- [TeePublic Off-Site Marketing](https://teepublic.zendesk.com/hc/en-us/articles/4406677147927-What-Is-Off-Site-Marketing)
- [TeePublic Terms](https://www.teepublic.com/terms)
- [USPTO Trademark Search](https://tmsearch.uspto.gov/)

---

## 15. 最终判断

这个项目值得使用 AI，因为研究、设计、商品资料、推广素材和复盘都具有重复结构。

当前阶段的正确形态是：

```text
人提供目标、证据和判断
AI 扩展候选、生成初稿和整理数据
人审核风险并批准发布
真实市场数据决定下一轮
```

第一轮真正要验证的是：一个明确的美国细分人群，是否愿意为一组原创表达付费。10 个设计只是实验载体，AI 工作流只有在帮助获得更快、更可靠的商业结论时才有价值。
