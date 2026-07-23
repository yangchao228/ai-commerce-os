# Decision Log

关键决策必须记录原因、证据和替代方案。

## 模板

### D-YYYYMMDD-001：决策标题

- 日期：
- 状态：Proposed / Accepted / Reversed / Superseded
- 决策：
- 背景：
- 候选方案：
- 选择理由：
- 已知风险：
- 需要验证的假设：
- 复审日期：
- 证据与链接：

---

## 初始决策

### D-20260711-001：第一阶段以第一笔订单为目标

- 日期：2026-07-11
- 状态：Accepted
- 决策：第一阶段目标为 30 天内跑通第一笔跨境订单。
- 背景：项目发起人具备较强 AI 和工程能力，但没有跨境电商经验。
- 候选方案：
  1. 先开发电商 Agent/SaaS
  2. 先建立内容品牌
  3. 先手工跑通一笔订单
- 选择理由：真实交易能最早暴露需求、平台、供应链、合规和履约问题。
- 已知风险：为了追求第一单而忽视利润和可持续性。
- 需要验证的假设：低库存/POD 模式能在可控预算内完成交易闭环。
- 复审日期：完成第一单或第 30 天。
- 证据与链接：项目初始讨论。

### D-20260711-002：自动化遵循人工到 Agent 的演进

- 日期：2026-07-11
- 状态：Accepted
- 决策：先人工执行，重复后沉淀 SOP，再决定是否开发 Loop 或 Agent。
- 选择理由：防止技术探索替代商业验证。
- 复审日期：每完成 5 次同类任务后。

### D-20260712-001：首发平台暂定 eBay + Printful

- 日期：2026-07-12
- 状态：Superseded
- 决策：暂定 eBay.com 个人卖家 + Payoneer + Printful，目标市场美国，首发基础款 T 恤。
- 选择理由：兼顾个人准入、平台流量、POD、低库存和完整经营链路。
- 已知风险：账户审核、新卖家限额、款项保留、退货、POD 毛利和热点侵权。
- 转为 Accepted 的条件：Day 0 三个账户 Gate 全部通过。
- 证据：`docs/08-platform-research-2026-07.md`
- 后续：2026-07-19 已确认 eBay 与 Payoneer 收款链路，但 Printful 的海外生产地点不符合当前大陆个人卖家物品所在地权限；供应商部分由 `D-20260719-003` 替代，eBay + Payoneer 主链路保留。

### D-20260719-001：用真实经营证据驱动 Human 3.0 + 一人公司商业实践系列

- 日期：2026-07-19
- 状态：Accepted
- 决策：建立“经营证据 → 周复盘 → 单一母稿 → 多平台分发包 → 反馈回流”的内容闭环，作为“Human 3.0 + 一人公司的商业实践”系列。
- 背景：项目章程已把“个人品牌内容和公开案例”列为第四类长期资产，但现有仓库只有业务决策、实验和证据记录，缺少稳定的公开表达出口。
- 候选方案：
  1. 在实验之外单独运营一套日更选题流水线
  2. 每周从已有业务证据中提炼一篇母稿，再做多平台适配
  3. 等第一单完成后再集中总结
- 选择理由：方案 2 不新造内容任务，能保持证据可追溯，同时将真实失败、判断和方法沉淀为长期数字资产。
- 执行口径：
  - 每周最多一篇母稿，真实案例约占 70%，可复用方法约占 30%。
  - 公众号和知乎共用单一长文正文源；小红书使用 8 页、3:4 图文卡片脚本。
  - AI 负责整理、初稿和平台适配，人负责事实核验、隐私和知识产权审查、最终批准和手工发布。
  - 经营数据在“数据产生后 7 天”和“实验观察窗口结束”中更晚的时点之后公开。
- 已知风险：内容工作挤占经营时间；过早公开细分市场和商品可能污染实验数据；未脱敏记录可能泄露账户、客户和支付信息。
- 风险控制：每周内容投入限制为 3–5 小时；活跃实验的链接、精确关键词和细分市场延迟公开；敏感原始资料只保存在 Git 忽略的 `private/`。
- 需要验证的假设：每周一篇母稿能在不延误业务 Gate 的前提下稳定执行；读者对有证据的实践复盘会产生高质量反馈和有效连接。
- 复审日期：2026-08-18，或连续完成 5 个内容周期后。
- 证据与链接：`docs/00-project-charter.md`、`docs/04-experiment-log.md`、`teepublic/docs/09-teepublic-ai-business-playbook.md`、`content/README.md`

### D-20260719-002：将 TeePublic 定义为设计需求验证辅链路

- 日期：2026-07-19
- 状态：Accepted
- 决策：保留 eBay + Payoneer + Printful 为完整经营主链路；将 TeePublic 定义为更轻的设计需求验证辅链路，不替代主链路。
- 背景：主链路能验证选题、定价、客服、履约和复盘等完整经营能力，但账户验证环节更多；TeePublic 承接更多商城、定价、生产和履约工作，更适合先回答原创设计能否获得真实需求信号。
- 选择理由：两条链路分别验证“一个人能否借助 AI 管理完整跨境经营链”和“原创设计能否更快获得需求信号”，可以减少用单一平台结果解释所有商业问题的偏差。
- 执行边界：TeePublic 真实上架仍需单独完成账户、收款和税务验证；未经单独批准，不得因辅链路延误主链路账户 Gate、上架和第一单实验。
- 已知风险：并行链路会分散时间；TeePublic 的账户分类、搜索资格、定价权和可见数据会限制结论范围。
- 需要验证的假设：在不延误主链路的前提下，TeePublic 能用更低的经营复杂度提供有效的设计需求信号。
- 复审日期：完成首次 TeePublic 账户分类验证，或 2026-08-18。
- 证据与链接：`docs/08-platform-research-2026-07.md`、`teepublic/docs/09-teepublic-ai-business-playbook.md`

### D-20260719-003：在 china 分支验证 eBay + CJdropshipping 中国履约

- 日期：2026-07-19
- 状态：Accepted
- 决策：保留 eBay Personal + Payoneer，首单供应商候选改为 CJdropshipping 中国 POD；第一阶段只验证一个中国生产、中国发货的原创 T 恤 SKU，并以手工刊登、手工下单和人工上传/复核物流为默认路径。
- 背景：Printful 商品从海外生产地点发货，推送 eBay 时触发物品所在地限制；当前个人卖家没有海外仓刊登权限。CJ 提供中国仓和 POD 能力，但其官方帮助同时说明，从 CJ 直接向 eBay 刊登要求 eBay Business 账户，因此不能把自动集成当作个人账户已具备的能力。
- 候选方案：
  1. 把 Printful 海外发货商品所在地改成中国
  2. 等待 eBay 人工开放个人卖家的海外履约权限
  3. 转为商业账户后继续海外 POD
  4. 使用中国生产、中国首扫的 POD 供应商，先手工跑通一单
- 选择理由：方案 4 不虚报物品所在地，不要求当前无法提供的营业执照，且能继续验证 eBay 收款、刊登、客服、履约和复盘完整链路。
- 执行边界：
  - 不把 CJ 自动刊登、订单同步或自动回传物流写成已验证能力。
  - 未取得具体 SKU 的中国生产/发货证据前，不创建真实刊登。
  - 未确认所选线路属于 eBay 集成或认可的物流服务，并能在处理时间内产生揽收扫描前，不接受订单。
  - 必须取得 CJ 作为批发供应商允许转售和代发的书面条款或客服确认；不能采用下单后从普通零售平台采购的模式。
  - 只使用原创图案，不使用动漫角色、作品名称、Logo、截图、台词或可识别官方视觉元素。
- 已知风险：CJ 对个人 eBay 账户的直接刊登限制；POD 生产时间和中国直邮时效；SpeedPAK/认可物流适配；尺码、印花质量、退货成本；供应商缺货或线路变化。
- 需要验证的假设：
  - CJ 存在适合当前图案和目标市场的中国生产 POD T 恤 SKU。
  - CJ 能为该 SKU 提供符合 eBay 大中华区直邮政策的物流线路和及时揽收扫描。
  - 手工创建的 eBay 中国所在地刊登能通过个人卖家账户校验。
  - 首单毛利和履约时效在项目预算与风险边界内。
- 复审日期：完成 SKU/物流 Gate，或 2026-07-26。
- 证据与链接：`docs/08-platform-research-2026-07.md`、`cjdropshipping/docs/10-cj-ebay-china-pilot.md`、eBay Direct Shipping Policy、eBay Dropshipping Policy、CJ eBay/POD/仓库官方帮助（均核验于 2026-07-19）。

### D-20260720-001：将 Google Trends 作为机会发现到商业评估之间的证据 Gate

- 日期：2026-07-20
- 状态：Accepted
- 决策：在 `DISCOVER → EVALUATE` 之间加入 Google Trends 实时需求证据节点；使用个人 `$collect-google-trends-evidence` Skill 保存官方 CSV、确定性摘要、采集状态和语义污染记录。该节点提供证据结论，不自动决定 Go / Hold / Reject。
- 对应人工步骤：人工选择母市场词和精确商品表达词，打开 Google Trends，等待图表加载，下载 CSV，检查相关查询，区分观察事实与商业推断。
- 已重复次数：已完成 2 批美国过去 12 个月五词比较，并取得两份各 53 周的官方 CSV；同时验证了 HTTP 429、页面部分加载和现有 Chrome 会话接管路径。
- 稳定输入：候选热点、目标市场、每批最多 5 个词、地区、时间范围、类别、搜索类型和证据目录。
- 稳定输出：原始 CSV、计算摘要、`success / insufficient_data / rate_limited / partial` 状态、相关查询风险及 `supports / weak / conflicts / unusable` 证据结论。
- 验证方式：校验表头、日期顺序、行数和字段完整性；用首末窗口、非零周期及相关查询语义复核；不同查询批次禁止直接比较相对指数。
- 人工接管：程序化入口或新浏览器 profile 返回 429 时停止高频重试；优先复用已正常工作的 Chrome 会话并通过 Computer Use 下载 CSV。无法取得数据时记录证据缺口，由人工决定 Hold 或批准最小实验。
- 执行边界：不复制主 Chrome Cookie，不为自动化强制重启浏览器，不用趋势指数替代销量和购买意图，不根据该节点自动生图、上架或发布。
- 已知风险：Google Trends 可能遗漏社交平台早期热点和极小众词；相关查询可能被影视、游戏、品牌和作品标题污染；自动化入口可能限流。
- 复审日期：完成 5 个商品机会的实际使用，或 2026-08-18。
- 证据与链接：`loops/opportunity-to-order-loop.md`、`prompts/opportunity-scout.md`、`templates/product-opportunity-card.md`、`teepublic/assets/experiments/EXP-20260720-001/evidence/trends/`、`~/.codex/skills/collect-google-trends-evidence/`。

### D-20260720-002：按业务玩法拆分平台专属执行资产

- 日期：2026-07-20
- 状态：Accepted
- 决策：在仓库根目录使用 `teepublic/`、`cjdropshipping/` 和 `printful/` 维护三套业务玩法；平台专属执行文档和实验附件归入对应目录，跨玩法决策、实验索引、指标、模板、Loop、Prompt 和内容系统继续由根目录统一维护。
- 背景：三套路线的角色和状态已经分化，专属资料继续散落在根 `docs/` 和 `assets/` 会增加入口识别、路径维护和实验归属成本。
- 候选方案：
  1. 所有资料继续按文档类型集中在根目录
  2. 每套玩法复制一份完整的决策、实验和模板体系
  3. 平台执行资产分目录维护，根目录保留共享治理层
- 选择理由：方案 3 能明确业务边界，同时避免复制 Decision Log、Experiment Log 和通用能力资产形成多份事实源。
- 执行边界：迁移只改变目录和引用，不改变既有业务决策、实验状态和人工 Gate；后续平台专属资料优先写入对应目录，跨平台结论仍先写入根目录 Decision Log。
- 已知风险：历史内容和 JSON 校验记录可能保留旧路径；通过全仓扫描、链接检查和 JSON 解析校验控制。
- 需要验证的假设：三个稳定入口能降低后续维护和新成员定位成本，且不会削弱跨项目复盘能力。
- 复审日期：三套玩法各新增一次维护记录后，或 2026-08-20。
- 证据与链接：`README.md`、`project.json`、`teepublic/README.md`、`cjdropshipping/README.md`、`printful/README.md`。

### D-20260720-003：从 TeePublic 运营 SOP 提炼通用商品化 Gate

- 日期：2026-07-20
- 状态：Accepted
- 决策：将 TeePublic SOP 中已经结构化的购买意图、品牌匹配、原创空间、缩略图辨识度、标准设计 Brief、发布配置检查和 Winner / Potential / Weak 学习分流吸收到共享 Opportunity-to-Order Loop；把原执行手册的 7 项评分与参考 SOP 的 6 项评分合并为唯一的 `TeePublic Opportunity Profile v1.1`，平台节奏、账户分类和首批数量继续由 TeePublic 专属文档维护。
- 背景：现有共享流程已经覆盖实时需求证据和人工 Go / Hold / Reject，但从机会进入设计后的商品化判断较粗，且“价格已计算”无法覆盖 TeePublic 这类平台统一定价模式。
- 选择理由：把跨平台稳定的判断点沉淀为共享 Gate，可以提高每个设计的可追溯性和复盘质量；将平台权重留在 Profile 中，可以避免把 TeePublic 的运营假设误写成所有渠道的事实。
- 执行边界：不把周产量、首批 10 款、90 天商品数或发布节奏升级为通用 KPI；`TeePublic Opportunity Profile v1.1` 只适用于 TeePublic，不作为其他渠道的默认权重；不因新增 Brief 和 QA 清单自动生成更多图片；人工继续决定最终方向、原创性、知识产权安全和发布。
- 数据口径：真实测得为零记 `0`，平台不提供或不适用记 `N/A`，应该采集但缺失记 `Unknown`；缺少触达证据时实验保持 `Inconclusive`。
- 迁移口径：`2026-07-20-us-opportunity-scan.md` 中的 88/85/76 属于 `Legacy Opportunity Profile v1.0`，只保留为历史排序；下一款进入 DESIGN 前必须用 v1.1 重评，两个版本的分数不可直接比较。
- 实验层级：每个细分市场使用 1 张总实验卡并在首件发布前冻结四类学习阈值；每个设计使用独立 Brief 和 listing 记录，不为 10 个设计复制 10 张总实验卡。
- 状态落点：总实验结论写入总实验卡；单设计的 `Winner / Potential / Weak / Inconclusive` 写入 listing 记录；机会卡只引用总实验卡路径，不维护第二套学习阈值。
- 已知风险：评分项增加后可能产生填表负担；通过只在进入 DESIGN 的机会填写完整 Brief、未入选机会保留轻量机会卡控制成本。
- 需要验证的假设：品牌匹配、缩略图辨识度和明确的设计 Brief 能减少低商品感设计，并让发布后的优化动作更容易归因。
- 复审日期：完成 3 个新设计的机会卡、Brief 和发布复盘后，或 2026-08-18。
- 证据与链接：`teepublic/docs/TeePublic 单人 POD 运营 SOP v1.0.md`、`loops/opportunity-to-order-loop.md`、`templates/product-opportunity-card.md`、`templates/design-brief.md`、`docs/05-metrics.md`、`docs/07-first-order-sop.md`。

### D-20260720-004：批准 TP-O01 与方向 A 并冻结实验阈值

- 日期：2026-07-20
- 状态：Accepted
- 决策：将 `TP-O01 Celestial Realm Reading Society` 设为人工 Go，采用 `A — Open Book Portal Crest`；冻结 `EXP-20260720-001` 的 Winner / Potential / Weak / Inconclusive 阈值后再生成第二件设计初稿。
- 选择理由：TP-O01 的 v1.1 加权得分为 4.50，是当前 Top 3 中唯一同时通过需求、IP、系列延展与平台经济性硬 Gate 的机会；方向 A 的读者身份、200px 轮廓和 T-Shirt 商品化表达优于 B / C，并能与首件圆形宝剑全景形成清楚差异。
- 执行边界：首轮只生成一个无文字视觉初稿；不得自动发布；不得加入 `Immortal`、现有作品名称、角色、Logo、伪文字或随机符号；初稿必须经过人工修改、200px、深浅底色、透明背景、原创性、反向图片搜索和最终 IP 检查。
- 冻结阈值：Winner、Potential、Weak 与 Inconclusive 的定义以 `docs/04-experiment-log.md` 中 `EXP-20260720-001` 为唯一事实源，2026-07-20 后不得根据初稿质量或发布后早期数据追溯修改；若业务条件改变，新增版本并记录理由。
- 复审日期：TP-D02 发布满 30 天、实验提前触发有效失败条件，或 2026-08-18。
- 证据与链接：`teepublic/assets/experiments/EXP-20260720-001/evidence/2026-07-20-top3-rescore-v1.1.md`、`teepublic/assets/experiments/EXP-20260720-001/opportunities/TP-O01-celestial-realm-reading-society.md`、`teepublic/assets/experiments/EXP-20260720-001/design-briefs/TP-D02-celestial-realm-reading-society.md`、`teepublic/assets/experiments/EXP-20260720-001/prompts/TP-D02-direction-a-chatgpt-image-prompt-v1.md`、`docs/04-experiment-log.md`。

### D-20260720-005：采用生图视觉自检与本地技术检查双层 Gate

- 日期：2026-07-20
- 状态：Accepted
- 决策：所有后续商品生图提示词都应包含生成后逐项视觉自检、失败时同轮内部纠错和透明背景降级协议；下载后的 Alpha、透明角、ICC、DPI、尺寸和 fidelity 继续由本地工具验证。
- 背景：TP-D02 v1 的核心构图与 200px 可读性通过，但模型返回了烘焙棋盘格、无 Alpha 和过密装饰。把可见问题留到下一轮返修会增加人工往返，而让模型声称自检又无法证明二进制文件属性。
- 选择理由：把模型能判断的视觉内容前置到同一轮，把模型无法可靠判断的文件属性交给确定性工具，可以减少明显返修次数，同时避免把自然语言自检误当作技术验收。
- 透明降级：原生 Alpha 不可用时，禁止绘制棋盘格；改用与主体高反差的纯色背景并在图片外声明，便于后续确定性处理。TP-D02 当前使用纯 `#FF00FF`。
- 执行边界：自检结果不触发自动上架；模型不得声称未经实际文件检查的 DPI、ICC、尺寸或 Alpha 已通过；最终视觉、原创性、IP 和发布决定仍由人工批准。
- 复审日期：完成 3 次使用，或 2026-08-18。
- 证据与链接：`templates/design-brief.md`、`teepublic/assets/experiments/EXP-20260720-001/prompts/TP-D02-direction-a-chatgpt-image-prompt-v2-self-check.md`、`teepublic/assets/experiments/EXP-20260720-001/evidence/qa/TP-D02-chatgpt-v1-qa.md`。

### D-20260720-006：TeePublic 优先，并保留未来平台复用母版

- 日期：2026-07-20
- 状态：Accepted
- 决策：当前 SOP、设计 Gate 和实验结论继续只面向 TeePublic；TP-D02 使用一份 `6000×6600 px / 300 dpi / RGBA sRGB` 可复用项目母版，并先生成 TeePublic 发布文件。Printful、CJdropshipping 只保留未来复用入口，必须等各自业务流程启用并选择具体 SKU 后才生成派生文件。
- 背景：TeePublic 以透明 PNG、150 dpi 和 5000×5500 全品类门槛为主；Printful 的实际尺寸和 DPI 随印刷方式、商品与 placement 变化，DTFlex 建议 300 dpi，且半透明效果在深色 DTG 上存在风险；CJ 公开通用要求只明确大于 1000×1000 px，具体 POD 商品使用固定印刷区。
- 选择理由：TeePublic 是当前已运行的设计需求验证实验，应保持单一变量和清楚的成功标准；高分辨率、sRGB、真实 Alpha、无大面积半透明的母版可以在不增加当前平台流程的前提下保留未来复用价值。
- 适用范围：标准正面独立图案；不覆盖满版印花、刺绣、内领标、手机壳、杯子、海报及其他产品模板图。
- 执行边界：母版规格是项目标准，不伪装成平台共同官方规格；TeePublic SOP 不增加 Printful、CJ 的上架、SKU 或样品步骤；未来启用其他平台时必须重新核验具体 SKU / 印刷方式；不得因母版或 TeePublic 文件合格自动发布到任何平台。
- 复审日期：TeePublic TP-D02 发布复盘，或未来首次启用 Printful / CJ 具体 SKU 时。
- 证据与链接：`knowledge/platforms/pod-placement-artwork-cross-platform-spec-2026-07.md`、`templates/design-brief.md`、`loops/opportunity-to-order-loop.md`、`teepublic/assets/experiments/EXP-20260720-001/prompts/TP-D02-direction-a-teepublic-primary-master-v3.md`。

### D-20260722-001：批准 TP-O18 与方向 A

- 日期：2026-07-22
- 状态：Accepted
- 决策：将 `TP-O18 Celestial Scribe Guild` 设为人工 Go，采用 `A — Celestial Scribe Stack`；Codex 冻结可复制的 ChatGPT 手工生图提示词，由用户在 ChatGPT 中生成无文字视觉初稿并返回原始 PNG，之后再进入 Codex QA 与人工排版。
- 候选方案：
  1. A — Celestial Scribe Stack
  2. B — Moonlit Quill Sigil
  3. C — Guild Archive Stamp
- 选择理由：TP-O18 的 v1.1 加权得分为 `3.90/5` 并通过硬 Gate；方向 A 的 writer identity 最直接，能补足前两件商品缺少的字体 / 身份型角色，且在 200px 下更容易保留完整词块与中心图标。
- 放弃其他方向的理由：B 的身份表达弱于 A，羽笔也更容易落入通用复古素材感；C 的横向印章结构在窄商品区域和缩略图中风险更高，也更接近现成 label 模板。
- 执行边界：Codex 不直接调用生图工具；模型生成阶段不得生成最终文字、伪文字或随机符号；`SCRIBE` 不得脱离完整短语成为单独品牌字标；不得自动上传或发布；用户返回的候选必须经过系列一致性、200px、深浅底色、Alpha、字体许可、原创性、反向图片和最终 IP 检查。
- 已知风险：当前需求证据只到最低 Go 线；字体主导构图容易模板化；单独 `SCRIBE` 存在有效 IC 025 记录，最终使用必须保持完整短语整体表达。
- 需要验证的假设：字体主导的写作者身份设计，能在保持蓝金东方幻想系列语言的同时，比前两件场景型插画形成更清楚的商品组合差异。
- 复审日期：TP-D03 发布复盘，或 2026-08-18。
- 证据与链接：`teepublic/assets/experiments/EXP-20260720-001/opportunities/TP-O18-celestial-scribe-guild.md`、`teepublic/assets/experiments/EXP-20260720-001/evidence/2026-07-21-tp-d03-shortlist-v1.1.md`、`teepublic/assets/experiments/EXP-20260720-001/design-briefs/TP-D03-celestial-scribe-guild.md`、`teepublic/assets/experiments/EXP-20260720-001/prompts/TP-D03-direction-a-visual-components-v1.md`。

### D-20260722-002：TP-D03 允许 Codex 本地版式修复一次

- 日期：2026-07-22
- 状态：Accepted
- 决策：针对 `TP-D03` 本次 `REJECT_LAYOUT`，允许 Codex 直接生成一个本地确定性版式修复 v2，用于替代继续把返修提示词交给 ChatGPT；该例外只覆盖无文字视觉组件重排，不覆盖最终字体、发布文件、上传或发布。
- 背景：`tp-d03-chatgpt-manual-v1.png` 的月牙、钢笔尖、灯笼和 200px 主轮廓通过，但封闭卷草占满中轴，无法放置 `CELESTIAL / SCRIBE / GUILD` 三段文字；用户明确询问是否可以直接修复，并批准按 Codex 建议继续。
- 候选方案：
  1. 继续用 ChatGPT v2 返修提示词重新生成
  2. 使用内置 imagegen 参考 v1 / D01 / D02 重生图
  3. 本地提取 v1 已通过对象并确定性重排
  4. 放弃 TP-D03 或改方向
- 选择理由：方案 3 能最小化外部往返，直接解决已确认的版式合同问题，并保留每一步可审计记录；方案 2 已尝试但平台侧返回网络错误；方案 1 仍可保留为备选，但当前不必把确定性版式问题交回生成模型。
- 执行边界：v2 不包含最终英文；不得把本机系统字体预览当作发布素材；必须先记录可商用字体、完成正式排版、200px、深浅底色、反向图片、相似表达和最终 IP 检查；不得自动上传或发布 TeePublic。
- 已知风险：本地重排的视觉精致度弱于完整重生图；侧边括号线仍可能带来轻微边框感；使用 v1 对象会继承 v1 的局部细节和边缘质量。
- 需要验证的假设：三段留白通过后，正式字体排版能让 TP-D03 成为可读的身份型商品，并与 TP-D01 / TP-D02 形成系列差异。
- 复审日期：TP-D03 字体排版 Gate，或 TP-D03 发布复盘。
- 证据与链接：`teepublic/assets/products/tp-d03-codex-layout-repair-v2.png`、`teepublic/assets/products/tp-d03-codex-layout-repair-v2.processing.json`、`teepublic/assets/products/tp-d03-codex-layout-repair-v2.validation.json`、`teepublic/assets/experiments/EXP-20260720-001/evidence/qa/TP-D03-codex-layout-repair-v2-qa.md`。

### D-20260722-003：TP-D03 允许 ChatGPT 生成带字视觉方向稿但不作为最终文字

- 日期：2026-07-22
- 状态：Accepted
- 决策：针对 `TP-D03` 这类 typography-led 设计，允许 ChatGPT 生成包含 `CELESTIAL / SCRIBE / GUILD` 的完整视觉方向稿，用于判断商品构图和系列感；初始严格路线要求模型生成字形不得直接作为最终发布文字，后续 `D-20260722-006` 已对 TP-D03 做验证期例外。
- 背景：无文字组件和本地版式底版都能验证空间，但不能判断一件字体主导 T-shirt 的真实商品感；v3 带字方向稿显著改善了系列一致性和 200px 可读性。
- 选择理由：把带字生成限定为视觉方向稿，可以更早判断“这件商品是否值得做”，同时保留最终字体和发布权在人工可审计流程内。
- 执行边界：不把 ChatGPT 字形、透明状态、DPI、ICC 或字体许可写成已验证；不得因 v3 视觉方向通过而上传 TeePublic；如果源图返回棋盘格、无 Alpha 或低分辨率，必须返修或重建。
- 后续更新：`D-20260722-006` 对 TP-D03 做了验证期例外，允许当前 AI 字形作为 PNG 图案的一部分用于小规模验证，但仍不声明字体授权。
- 已知风险：模型可能拼错字、加入额外伪文字、模仿不可追溯字体或产生无法干净去底的背景；通过 exact text QA、许可证记录和本地技术检查控制。
- 需要验证的假设：v3 的带字视觉方向可以被转换成透明、可放大、可授权的发布文件，并在不突出单独 `SCRIBE` 的前提下保持完整短语表达。
- 复审日期：TP-D03 透明源图 Gate，或 TP-D03 字体排版 Gate。
- 证据与链接：`teepublic/assets/products/tp-d03-v3.png`、`teepublic/assets/products/tp-d03-v3.validation.json`、`teepublic/assets/experiments/EXP-20260720-001/evidence/qa/TP-D03-chatgpt-v3-visual-direction-qa.md`、`teepublic/assets/experiments/EXP-20260720-001/prompts/TP-D03-chatgpt-v4-transparent-source.md`。

### D-20260722-004：TP-D03 v3 优先采用本地 Alpha 修复

- 日期：2026-07-22
- 状态：Accepted
- 决策：在 `TP-D03` v3 已通过视觉方向但返回烘焙棋盘格背景后，优先采用 Codex 本地确定性 Alpha 修复，而不是继续向 ChatGPT 请求 v4 透明源图；v4 提示词保留为本地 Alpha 失败时的备选。
- 背景：v3 的棋盘格背景与白色字面、冰蓝高光接近，简单删白会伤字；Codex 采用边界连通低饱和背景分割，并额外删除两个大块内部棋盘格组件，黑底、白底和 200px 预览均未见明显残底或伤字。
- 选择理由：本地路径可审计、可复现、减少外部返修往返，并保留源图、处理结果、校验 JSON 和预览证据。
- 执行边界：本地 Alpha 通过不等于最终发布批准；低源分辨率放大、模型字形许可证、反向图片、相似表达、商品 Mockup 和最终 IP Gate 仍需逐项通过；不得自动上传 TeePublic。
- 已知风险：`1196×1315 px` 源图放大到 `6000×6600 px` 不会增加真实细节；模型生成字形不可追溯到具体字体；局部细线和高光边缘可能在实际商品预览中暴露瑕疵。
- 需要验证的假设：本地 Alpha 母版在 TeePublic 黑色、Navy、Dark Heather 和 White 商品 Mockup 中无明显残底、裁切或文字可读性问题。
- 复审日期：TP-D03 商品 Mockup Gate，或最终发布前。
- 证据与链接：`teepublic/assets/products/tp-d03-v3-local-alpha-v2.png`、`teepublic/assets/products/tp-d03-v3-local-alpha-v2.validation.json`、`teepublic/assets/products/tp-d03-v3-local-alpha-master-6000x6600-300dpi-v1.png`、`teepublic/assets/products/tp-d03-v3-local-alpha-master-6000x6600-300dpi-v1.validation.json`、`teepublic/assets/experiments/EXP-20260720-001/evidence/qa/TP-D03-v3-local-alpha-v2-qa.md`。

### D-20260722-005：ChatGPT 生产源图默认纯洋红背景

- 日期：2026-07-22
- 状态：Accepted
- 决策：后续 TeePublic ChatGPT 生图流程分为“视觉方向稿”和“生产源图”；生产源图默认要求纯 `#FF00FF` 背景，不再把 native transparent PNG 写成首选项。Alpha、DPI、ICC、母版和预览由本地确定性流程处理。
- 背景：TP-D03 v3 证明 ChatGPT 能生成更好的完整带字视觉方向稿，但把透明写进提示词容易返回烘焙棋盘格；棋盘格会增加去底复杂度，尤其会伤到白色字面和冰蓝高光。
- 选择理由：纯 `#FF00FF` 背景比棋盘格更容易稳定去底；将视觉生成与素材化分离，可以减少返工，同时保留本地 QA 和人工发布边界。
- 执行边界：ChatGPT 不负责声明 print-ready；不得把模型声明的透明、DPI、ICC 或字体许可证写成事实；本地技术 Gate 通过后仍需反向图片、相似表达、商品 Mockup、字体 / 字形决策和最终人工批准。
- 已知风险：纯洋红若进入主体或 glow spill 会导致去底误伤；提示词必须禁止 `#FF00FF` 出现在图案内部，并要求 glow 收敛在主体边界内。
- 需要验证的假设：连续 3 个后续设计使用纯洋红生产源图后，返修次数少于棋盘格或透明优先路径。
- 复审日期：完成 3 个后续 TeePublic 设计源图处理后，或 2026-08-18。
- 证据与链接：`teepublic/docs/10-chatgpt-to-pod-asset-sop.md`、`templates/design-brief.md`、`teepublic/assets/experiments/EXP-20260720-001/prompts/TP-D03-chatgpt-v4-transparent-source.md`。

### D-20260722-006：TP-D03 验证期接受 AI 生成字形

- 日期：2026-07-22
- 状态：Accepted
- 决策：`TP-D03 Celestial Scribe Guild` 在当前业务验证期接受 ChatGPT v3 生成的 `CELESTIAL / SCRIBE / GUILD` 字形作为 PNG 图案的一部分，不再要求本轮先用可商用字体重排。该决策只适用于 TP-D03 当前 TeePublic 小规模验证，不扩展为通用字体策略。
- 背景：TP-D03 是字体主导设计，v3 的字形、笔尖、月牙和灯笼已经高度融合；本地 Alpha、母版、本地 Mockup 和公开相似表达初筛均已完成。若此阶段强行重排字体，会增加返工并可能破坏商品感。
- 选择理由：当前目标是验证 writer identity + celestial fantasy 审美是否有需求信号；接受 AI 字形可以更快进入手工草稿预览，同时通过记录“不声明字体授权、不复用为字体资产、不自动发布”控制风险。
- 执行边界：不得写成“已授权字体”或“commercial font verified”；不得把当前字形抽出为字体、模板或系列通用资产；发布后仍需补上传式 Google Lens / TinEye 真反向图片复查；不得由 Codex 自动上传或发布 TeePublic。
- 已知风险：模型字形来源不可追溯，可能与公开 fantasy display type 或其他 AI 商品存在相似；源图仍来自低分辨率 ChatGPT 输出，放大不会增加真实细节。
- 复审日期：TP-D03 发布复盘、平台提出字形问题、真反向图片发现高相似结果，或该设计进入长期复用 / 放量前。
- 证据与链接：`teepublic/assets/experiments/EXP-20260720-001/evidence/qa/TP-D03-ai-lettering-acceptance-20260722.md`、`teepublic/assets/experiments/EXP-20260720-001/evidence/ip/2026-07-22-tp-d03-public-similarity-screening.md`、`teepublic/assets/experiments/EXP-20260720-001/evidence/qa/TP-D03-publish-gate-2026-07-22.md`。

### D-20260722-007：批准 TP-O13 与方向 A

- 日期：2026-07-22
- 状态：Accepted
- 决策：将 `TP-O13 Celestial Moth Apothecary` 设为人工 Go，采用 `A — Lantern Moth Apothecary Sigil`；由用户在 ChatGPT 中手工生成纯 `#FF00FF` 生产源图，返回原始 PNG 后再进入 Codex 本地 Alpha、母版、Mockup、反向图片和发布前 QA。
- 背景：TP-D01 / TP-D02 / TP-D03 已分别覆盖宝剑仙山、书页传送门和文字身份徽章。第四件需要补充一个不重复前三件的无文字强剪影符号，用来测试 moth / herbalist / mystical nature 买家身份。
- 候选方案：
  1. A — Lantern Moth Apothecary Sigil
  2. B — Apothecary Bottle With Starwing Moth
  3. C — Nocturne Specimen Study
- 选择理由：TP-O13 的 v1.1 加权得分为 `3.80/5`，刚好通过最低设计 Gate；方向 A 的 moth 外轮廓、中心灯瓶和月牙在 200px 下最容易保留，且与前三件视觉角色差异最大。
- 放弃其他方向的理由：B 的药瓶概念更清楚但小尺寸轮廓弱于 A；C 的 botanical / specimen 气质更强，但更接近科学插画或现成 wall art，T-shirt 2 秒钩子弱。
- 执行边界：这是最低线 Go，不是强需求证明；`celestial moth` 当前公开竞争拥挤，不能写成低竞争空位。不得使用 skull、tarot、sacred geometry、alchemy symbols、crystals、真实物种图照临摹、现成 moth clipart 或任何具体 IP。不得自动上传或发布 TeePublic。
- 已知风险：moth + moon phase 在 POD 平台已有大量常见表达；纯 `#FF00FF` 背景若进入主体或 glow spill 会影响本地去底；ChatGPT 可能生成过度 occult、过密药草、伪符号或通用纹身感。
- 需要验证的假设：无文字 moth-apothecary 强剪影图案，能在保持蓝金夜色系列语言的同时，测试出与场景型和文字型设计不同的点击或购买信号。
- 复审日期：TP-D04 源图 QA、TP-D04 发布复盘，或 2026-08-18。
- 证据与链接：`teepublic/assets/experiments/EXP-20260720-001/evidence/2026-07-22-tp-d04-shortlist-v1.1.md`、`teepublic/assets/experiments/EXP-20260720-001/opportunities/TP-O13-celestial-moth-apothecary.md`、`teepublic/assets/experiments/EXP-20260720-001/design-briefs/TP-D04-celestial-moth-apothecary.md`、`teepublic/assets/experiments/EXP-20260720-001/prompts/TP-D04-direction-a-chatgpt-flat-magenta-source-v1.md`。

### D-20260722-008：批准 TP-O21 与方向 A

- 日期：2026-07-22
- 状态：Accepted
- 决策：将 `TP-O21 Moonlit Astrolabe Navigator` 设为人工 Go，采用 `A - Moonlit Astrolabe Lantern`；Codex 冻结可复制的 ChatGPT 纯 `#FF00FF` 生产源图提示词，由用户在 ChatGPT 中手工生成原始 PNG，之后再进入 Codex QA 与本地素材处理。
- 背景：TP-D01 / TP-D02 / TP-D03 / TP-D04 已分别覆盖宝剑仙山、书页传送门、文字身份徽章和 moth-apothecary 生物符号。第五件需要补充工具型 / 导航型中心图标，避免继续重复剑、书门、文字徽章、moth、生物强剪影和远山门洞。
- 候选方案：
  1. `Celestial Compass` / `Celestial Star Compass`
  2. `Astral Cartographer` / `Portal Cartographer`
  3. `Star Map` / `Star Chart`
  4. `Moonlit Astrolabe Navigator`
- 选择理由：`TP-O21` 的 v1.1 加权得分为 `4.15/5`，通过硬 Gate；完整短语和三词扩展在 USPTO live + IC 025 查询中均为 `No results found`；astrolabe 圆环、中心指针和小金灯在 200px 下有清楚轮廓，并能保持蓝金夜色系列语言。
- 放弃其他方向的理由：`celestial compass` 竞争拥挤且靠近 stock vector、sacred geometry、masonic / all-seeing-eye 和山景罗盘；`astral cartographer` 容易落入 RPG / DnD NPC、猫墙画和场景化地图塔语义；`star map` / `star chart` 容易落入 astrology、zodiac、历史天图复刻和具体 IP 衍生。
- 执行边界：Codex 不直接调用生图工具；用户返回原始 PNG 前，不建立 Alpha、母版或 TeePublic 派生文件；不得自动上传或发布 TeePublic。后续成图必须避开 zodiac signs、NASA、Avatar / ATLA、Dungeons & Dragons、真实历史天图复刻、真实馆藏照片、sacred geometry、all-seeing eye、masonic symbols、tarot、skull、crystals、品牌 Logo 和 stock compass emblem。
- 已知风险：需求证据只到最低 Go 线；`astrolabe` 近邻可被 zodiac astrology、历史复刻和 dark academia 商品污染；工具型题材可能比 moth / reader gift 的购买语义更窄。
- 需要验证的假设：工具型 / 导航型中心图标能在保持 Mortal Lantern Studio 蓝金东方幻想语言的同时，为首批 10 款提供新的点击信号。
- 复审日期：TP-D05 源图 QA、TP-D05 发布复盘，或 2026-08-18。
- 证据与链接：`teepublic/assets/experiments/EXP-20260720-001/evidence/2026-07-22-tp-d05-shortlist-v1.1.md`、`teepublic/assets/experiments/EXP-20260720-001/opportunities/TP-O21-moonlit-astrolabe-navigator.md`、`teepublic/assets/experiments/EXP-20260720-001/design-briefs/TP-D05-moonlit-astrolabe-navigator.md`、`teepublic/assets/experiments/EXP-20260720-001/prompts/TP-D05-direction-a-chatgpt-flat-magenta-source-v1.md`。

### D-20260723-001：TP-D05 采用本地 Alpha v2 作为发布前候选

- 日期：2026-07-23
- 状态：Accepted
- 决策：TP-D05 使用 `tp-d05-moonlit-astrolabe-navigator-local-alpha-v2.png`、`tp-d05-moonlit-astrolabe-navigator-master-6000x6600-300dpi-v2.png` 和 `tp-d05-moonlit-astrolabe-navigator-teepublic-6000x6600-150dpi-v2.png` 作为后续发布前候选；v1 仅保留为处理轨迹。
- 背景：用户返回的 ChatGPT 源图符合方向 A 的视觉合同，但背景不是严格纯 `#FF00FF`。v1 连通背景去除后仍残留 2227 个洋红类不透明像素；v2 额外按阈值清除全部洋红类像素，深浅底和 200px 预览未见主体明显误删。
- 候选方案：
  1. 继续使用 v1 本地 Alpha
  2. 采用 v2 全局洋红类像素清理结果
  3. 要求用户重新生成严格纯 `#FF00FF` 源图
- 选择理由：方案 2 在不做生成式重绘的前提下解决残留洋红问题，保留圆形 astrolabe、中心指针、小灯和月牙的 200px 识别度；比重新生成更快，且符合当前低成本验证期。
- 执行边界：v2 通过本地素材 Gate 和公开相似表达初筛不等于发布批准；仍需用户上传式 Google Lens / TinEye 真反向图片复查、TeePublic 官方商品预览和人工最终确认；不得由 Codex 自动上传或发布。
- 已知风险：源图为 `1196×1315 px`，放大到 `6000×6600 px` 不会增加真实细节；源图含少量粉紫装饰弧线，当前判断为画面装饰而非背景残边，但官方预览仍需复核；工具型 astrolabe 题材的真实购买需求仍未验证。
- 需要验证的假设：v2 本地候选在 TeePublic 官方 Black / Navy / Dark Heather / White 预览中无明显残边、误删、裁切或浅色分离问题。
- 复审日期：TP-D05 官方预览 Gate、真反向图片复查，或 TP-D05 发布复盘。
- 证据与链接：`teepublic/assets/products/tp-d05-moonlit-astrolabe-navigator-local-alpha-v2.png`、`teepublic/assets/products/tp-d05-moonlit-astrolabe-navigator-master-6000x6600-300dpi-v2.validation.json`、`teepublic/assets/products/tp-d05-moonlit-astrolabe-navigator-teepublic-6000x6600-150dpi-v2.validation.json`、`teepublic/assets/experiments/EXP-20260720-001/evidence/qa/TP-D05-source-local-alpha-v2-qa.md`、`teepublic/assets/experiments/EXP-20260720-001/evidence/qa/TP-D05-master-local-mockup-gate-20260723.md`、`teepublic/assets/experiments/EXP-20260720-001/evidence/ip/2026-07-23-tp-d05-public-similarity-screening.md`。

### D-20260723-002：TP-D05 允许条件发布并后置批量真反向图片复查

- 日期：2026-07-23
- 状态：Accepted
- 决策：TP-D05 可进入 TeePublic 手工条件发布，状态记为 `CONDITIONAL_PUBLISH_REVERSE_BATCH_PENDING`；上传式 Google Lens / TinEye 真反向图片复查后置到批量补检，但发布后不得做付费推广，若补检发现高相似或 IP 风险即下架 / 删除 / 改稿。
- 背景：TP-D05 已通过本地视觉、Alpha、母版、TeePublic 候选文件、mockup、USPTO live + IC 025 knock-out 和公开关键词 / 图片搜索初筛；剩余 Gate 是上传式真反向图片复查和 TeePublic 官方预览。当前业务验证期目标是低成本跑完首批 10 个设计，免费真反向图片搜索不适合稳定全自动化，逐件发布前手工检查会增加摩擦。
- 候选方案：
  1. 继续坚持每件发布前必须手工 Google Lens / TinEye 真反向图片复查
  2. TP-D05 条件发布，真反向图片复查后置批处理
  3. 接入付费 TinEye / Google Vision / SerpApi 自动化
- 选择理由：方案 2 在当前低成本验证期更合适；TP-D05 不属于 dragon、动漫 / 游戏 / 影视、名人、Logo、真实馆藏复刻、zodiac / sacred geometry / tarot 等高风险题材，且已完成公开初筛。方案 3 不符合当前“不付费、不复杂自动化”的约束。
- 执行边界：该例外只适用于 TP-D05 这类低风险、已通过公开初筛的原创工具型图案；高风险题材仍必须先查再发。Codex 不自动上传、不点击 Terms、不发布；用户手工上传后必须复核官方 Black / Navy / Dark Heather / White 预览。
- 已知风险：免费公开初筛不等于真反向图片；后置复查会产生短时间暴露风险。通过不付费推广、快速补检和异常即下架控制。
- 需要验证的假设：对低风险原创图案采用条件发布 + 批量真反向图检，能减少人工摩擦，同时不显著增加 IP 风险。
- 复审日期：TP-D05 发布后补检，完成首批 10 个设计，或出现任一高相似结果。
- 证据与链接：`teepublic/assets/experiments/EXP-20260720-001/evidence/qa/TP-D05-upload-package-conditional-20260723.md`、`teepublic/assets/experiments/EXP-20260720-001/evidence/ip/2026-07-23-tp-d05-public-similarity-screening.md`、`teepublic/assets/experiments/EXP-20260720-001/evidence/qa/TP-D05-source-local-alpha-v2-qa.md`、`teepublic/assets/experiments/EXP-20260720-001/evidence/qa/TP-D05-master-local-mockup-gate-20260723.md`。
