# AI Commerce OS

> 像开发软件一样构建生意。

AI Commerce OS 是一个以真实跨境电商业务为试验场的开源创业框架。  
第一阶段不追求复杂自动化，而是用 30 天跑通第一笔真实跨境订单；随后再把经过验证的人工流程，逐步沉淀为 SOP、Prompt、Skill、Loop 和 Agent。

## 当前目标

**30 天内跑通第一笔跨境订单。**

第一阶段只验证一条最小链路：

`发现机会 → 商业评估 → 生成商品 → 上架 → 获取流量 → 成交 → 复盘`

## 为什么做这个项目

传统跨境电商新手通常缺少选品、设计、内容、运营和数据分析能力。  
AI 能显著降低这些环节的试错成本，但前提是：

1. 先验证业务，而不是先开发系统。
2. 先人工跑通，再沉淀 SOP。
3. 只有重复、稳定、可判断的步骤，才升级为 Agent。
4. 每个实验都留下数据、证据和决策记录。

## 核心原则

- **商业优先**：第一单比第一个 Agent 更重要。
- **单点验证**：第一阶段只选一个平台、一个供应链模式、一个主品类。
- **低风险试错**：优先使用按需印刷、预售或低库存模式。
- **合规优先**：不直接使用动漫角色、明星肖像、品牌标识、影视台词等受保护素材。
- **实验驱动**：用点击、收藏、加购、成交和利润数据做决策。
- **AI 是产品经理，不只是设计师**：先判断需求，再生成素材。
- **人工 → SOP → Loop → Agent**：不为自动化而自动化。

## 第一阶段建议范围

- 平台：eBay.com，中国大陆 Personal 卖家
- 收款：Payoneer
- 供应链候选：CJdropshipping 中国生产/中国发货的 Print-on-Demand（POD）
- 首个品类：一个原创基础款 T 恤 SKU
- 选题方向：热点快反、情绪表达、职业身份、兴趣圈层、节日场景
- 禁止方向：明显侵权 IP、未经许可的名人肖像、品牌 Logo、政治敏感及高争议内容

当前路线在 `china` 分支执行。eBay + Payoneer 账户链路已建立；CJ 的具体 SKU、供货关系、中国生产地、认可物流和样品质量仍需通过 Gate，不能把自动集成当作已验证能力。

## 三套业务玩法

| 玩法 | 角色 | 当前状态 | 入口 |
|---|---|---|---|
| CJdropshipping + eBay | 首单完整经营主实验 | 有条件执行，供应商与履约 Gate 待验证 | [`cjdropshipping/`](cjdropshipping/) |
| TeePublic | 原创设计需求验证辅实验 | 执行中，账户分类与需求信号待验证 | [`teepublic/`](teepublic/) |
| Printful + eBay | 海外 POD 历史候选路线 | 已暂停，被中国履约方案替代 | [`printful/`](printful/) |

各玩法的执行文档和实验附件在对应目录维护；跨玩法的决策、实验索引、指标、模板和内容系统继续由根目录统一维护。

## 业务 Loop

```text
Discover
  ↓
Evaluate
  ↓
Design
  ↓
Publish
  ↓
Measure
  ↓
Learn
  └────────→ Discover
```

每个环节必须有明确输入、输出和验收标准。

## 真实实践内容系统

项目使用“经营证据 → 周复盘 → 单一母稿 → 多平台分发包 → 反馈回流”的方式，持续记录“Human 3.0 + 一人公司的商业实践”。

- 公开内容只使用已脱敏、可追溯的业务证据。
- 公众号和知乎共用一份正式长文源，小红书单独维护 8 页图文卡片脚本。
- AI 可辅助整理和适配，发布前必须经人工核验和批准。
- 内容系统不代替第一单目标，每周投入限制为 3–5 小时。

入口：[`content/README.md`](content/README.md)

## 仓库结构

```text
ai-commerce-os/
├── README.md
├── AGENTS.md
├── CONTRIBUTING.md
├── LICENSE
├── docs/
│   ├── 00-project-charter.md
│   ├── 01-prd.md
│   ├── 02-30-day-roadmap.md
│   ├── 03-decision-log.md
│   ├── 04-experiment-log.md
│   ├── 05-metrics.md
│   ├── 06-agent-roadmap.md
│   ├── 07-first-order-sop.md
│   └── 08-platform-research-2026-07.md
├── cjdropshipping/
│   ├── README.md
│   └── docs/
│       └── 10-cj-ebay-china-pilot.md
├── teepublic/
│   ├── README.md
│   ├── docs/
│   └── assets/
├── printful/
│   └── README.md
├── content/
│   ├── README.md
│   ├── series-plan.md
│   ├── journal/
│   └── topics/
├── knowledge/
│   └── README.md
├── loops/
│   └── opportunity-to-order-loop.md
├── prompts/
│   └── opportunity-scout.md
├── templates/
│   ├── experiment-card.md
│   ├── product-opportunity-card.md
│   ├── weekly-practice-review.md
│   ├── content-source.md
│   └── content-publish-pack.md
└── assets/
    └── .gitkeep
```

## 30 天成功标准

### 必须完成

- 完成平台、供应商、品类选择
- 建立合规筛查清单
- 产出至少 20 个商品机会
- 上架至少 10 个有效商品实验
- 获取真实曝光与点击数据
- 完成第一笔真实订单，或形成明确的失败证据和下一轮调整方案
- 至少完成 4 次周复盘

### 暂不做

- 不开发全自动上架系统
- 不开发完整 SaaS
- 不同时经营多个平台
- 不铺数百个低质量商品
- 不把 AI 生成图片数量当作成果

## 立即开始

1. 阅读 `docs/00-project-charter.md`
2. 执行 `docs/02-30-day-roadmap.md` 的 Day 1–3
3. 用 `templates/product-opportunity-card.md` 记录第一批机会
4. 每次关键选择写入 `docs/03-decision-log.md`
5. 每次上架测试写入 `docs/04-experiment-log.md`

当前主实验按 [`cjdropshipping/docs/10-cj-ebay-china-pilot.md`](cjdropshipping/docs/10-cj-ebay-china-pilot.md) 验证 eBay + CJ 中国履约；TeePublic 仍是独立的设计需求验证辅链路，执行手册见 [`teepublic/docs/09-teepublic-ai-business-playbook.md`](teepublic/docs/09-teepublic-ai-business-playbook.md)。

## 项目阶段

- **M0：项目初始化**
- **M1：第一批商品上线**
- **M2：第一笔订单**
- **M3：形成稳定 SOP**
- **M4：自动化高频环节**
- **M5：抽象为工具、课程、开源项目或 SaaS**

## License

MIT
