# 真实实践内容系统

## 定位

> Human 3.0 + 一人公司的商业实践。

这套系统记录一个人如何把 AI 能力、长期兴趣和收入需求放进真实商业实验，再把已经发生的实践整理成可追溯、可分发、可复用的内容资产。内容不单独制造选题，也不为追求更新频率虚构结论。

## 内容闭环

```text
决策 / 实验 / 证据
        ↓
脱敏周复盘
        ↓
单一母稿
        ↓
公众号 / 知乎 / 小红书发布包
        ↓
发布后 24 小时、7 天反馈
        ↓
下一周选题与业务复盘
```

业务的真实记录仍以 Decision Log、Experiment Log、机会卡和证据目录为准。关键事件先进入对应业务记录，再在当周 `journal` 中用一行摘要引用；不属于决策或实验的原始观察，先保存到证据目录或仓库根目录的 `private/`。`content/` 不再建第二套业务台账。

## 目录职责

```text
content/
├── README.md
├── series-plan.md
├── journal/
│   └── YYYY-Www.md
└── topics/
    └── CNT-NNN-topic-slug/
        ├── source.md
        └── publish-pack.md
```

- `journal/`：每周一份脱敏复盘，分开事实、推断和待验证假设。
- `source.md`：唯一正式长文源，只保留读者可见内容。
- `publish-pack.md`：保存平台标题、导语、摘要、CTA、小红书卡片脚本、发布链接和反馈数据，不复制母稿正文。
- 仓库根目录的 `private/`：保存账号、订单明细、支付、税务、客户信息和原始截图。该目录已被 Git 忽略，不属于 `content/`。

## 统一字段

每个主题必须包含：

| 字段 | 说明 |
|---|---|
| `content_id` | `CNT-NNN` 形式的唯一编号 |
| `period` | 实践时间范围 |
| `status` | `Captured / Draft / Reviewed / Published / Archived` |
| `business_stage` | 对应的项目阶段 |
| `core_question` | 文章只回答的一个核心问题 |
| `evidence_refs` | `D-*`、`EXP-*`、文档或证据路径 |
| `disclosure` | `Public / Redacted / Delayed / Private` |
| `publish_targets` | `wechat / zhihu / xiaohongshu` |
| `human_approved` | 保存在 `publish-pack.md`；只有 `true` 才能进入手工发布 |

待发布主题还必须记录：

| 字段 | 说明 |
|---|---|
| `observation_window_end` | 业务实验观察窗口结束日；不涉及活跃实验时写 `N/A` |
| `release_after` | 可公开日期，取“数据产生后 7 天”和 `observation_window_end` 中更晚的日期 |
| `approved_by` | 人工批准者；未批准时写 `N/A` |
| `approved_at` | 人工批准时间；未批准时写 `N/A` |
| `approved_source_body_sha256` | 批准时 `source.md` 正文区的 SHA-256；不包括 YAML frontmatter，正文修改后必须重新审批 |
| `dynamic_sources` | 动态平台事实的 `claim / url / verified_at` 列表；没有时写空列表 |

外部平台未提供的数据统一写 `N/A`，不能写成 `0`。

状态只按以下方式流转：

```text
Captured  已记录选题或周记，证据可能尚不足
Draft     母稿或发布包已形成，尚未通过人工闸门
Reviewed  事实、隐私、知识产权和延迟日期已审查，可安排手工发布
Published 至少一个目标平台已回填实际日期和链接
Archived  主题已结束或被替代，保留历史证据
```

`source.md` 是正文、证据和公开口径的权威源；`publish-pack.md` 是批准和发布记录的权威源。两者的 `content_id / period / status / business_stage / core_question / evidence_refs / dynamic_sources / disclosure / observation_window_end / release_after / publish_targets` 必须一致，不一致时禁止发布。

`Reviewed` 需要 `publish-pack.md` 中的 `human_approved: true` 和完整批准字段。批准时只计算 `source.md` 第二个 `---` 之后全部正文的 SHA-256，写入 `approved_source_body_sha256`。批准后只要正文修改，哈希即失效：两个文件的状态回退到 `Draft`，发布包的批准字段清空后重新审查。

计算正文哈希：

```bash
ruby -rdigest -e 's=File.read(ARGV[0]); body=s.split(/^---\s*$\n/, 3).fetch(2); puts Digest::SHA256.hexdigest(body)' content/topics/CNT-NNN-topic-slug/source.md
```

## 每周节奏

| 时间 | 动作 | 最大投入 |
|---|---|---:|
| 业务执行中 | 关键事件记录：事实、证据、意外、判断、公开级别 | 每次 5 分钟 |
| 周五 | 完成周复盘，选定一个真实问题 | 45 分钟 |
| 周六 | 完成母稿、事实核验和脱敏 | 2 小时 |
| 周日 | 人工发布公众号 | 30 分钟 |
| 周一 | 人工发布知乎 | 30 分钟 |
| 周二 | 人工发布小红书 | 45 分钟 |

每周总投入控制在 3–5 小时。账户 Gate、上架和真实实验优先级更高。

## 平台分工

- 公众号：完整故事、关键决策、数据和方法；发布包记录搜一搜核心词和扩展词，标题、摘要与前 200 字自然覆盖。
- 知乎：使用问题导向标题和答案导语，正文主体引用母稿；记录推荐关联话题和搜索关键词，优先复用目标问题已有话题。
- 小红书：每篇只提炼一个核心判断，默认 8 页、3:4 图文卡片；记录内容标签池、首发组合和系列标签。

关键词和话题属于动态分发资产。发布包保存候选词，不把“热门”写成长期事实；发布当天必须在对应平台站内确认话题仍存在、内容相关且语义一致。公众号不在文末堆叠 Hashtag，知乎不为覆盖热词创建重复问题，小红书不使用与正文无关的热点标签。自媒体内容分发词与活跃商品实验词严格分开，商品的精确标题、标签、关键词和细分市场仍按 `Delayed` 处理。

知乎实际发布内容固定为“回答导语 + `source.md` 正文 + 结尾 CTA”。如果需要改动核心论证，先修改 `source.md` 并重新审批，不另存一份知乎长文。

小红书一期的交付边界是 8 页卡片脚本和成品检查表。手工或后续工具生成的图片统一存放到 `assets/content/CNT-NNN/xiaohongshu/`，按 `01-cover.png` 至 `08-cta.png` 命名。本阶段不自动生图。

这三个中文平台用于个人 IP 和方法沉淀，不计入美国消费者获客数据。

## 公开边界

- 经营数据的公开日期取“数据产生后 7 天”和“实验观察窗口结束”中更晚的日期。
- 活跃实验的商品链接、精确关键词和细分市场使用 `Delayed`。
- 客户、身份、支付、税务、账户和订单明细使用 `Private`，永不公开。订单数、收入、成本和毛利等脱敏汇总数据可在 `release_after` 之后公开。
- 涉及平台规则、费用、税务、知识产权和供应商的动态信息，必须附核验日期和来源。
- 只公开已发生的事实。推断必须标记为推断，待验证假设不得改写成市场结论。

## 发布闸门

发布前必须同时满足：

- [ ] `human_approved: true`
- [ ] `approved_by`、`approved_at` 和 `approved_source_body_sha256` 已填写，且当前正文哈希一致
- [ ] 当前日期不早于 `release_after`
- [ ] 核心判断有明确证据引用
- [ ] 事实、推断和假设已分开
- [ ] 已删除身份、账户、订单、客户和支付信息
- [ ] 活跃实验信息已延迟或模糊化
- [ ] 已完成知识产权和平台规则检查
- [ ] `source.md` 中没有内部复盘、旧稿对比或发布检查语句

## 内容指标

一期使用以下可判定口径：

- 有效实践内容：有业务证据、有人工批准、至少在一个目标平台实际发布，并完成 24 小时数据回填。
- 发布完成率：有实际发布日期和链接的平台数 ÷ 计划发布平台数。没有发布时必须记录 `not_published_reason`。
- 高质量反馈：包含具体问题、事实纠错、反例或读者自身实践；纯表情和泛化赞扬不计入。
- 有效连接：读者因内容发起了具体后续讨论、协作或资源交换。公开仓库只记数量和类型，不记身份信息。
- 内容成本可接受：5 个周期平均每周不超过 300 分钟，且没有因内容工作延误账户 Gate、上架或实验观察。
- 自动化候选：同一格式步骤已人工重复至少 5 次，每周消耗超过 30 分钟，输入输出稳定，错误可检测且可人工接管。

不设粉丝数硬目标。连续完成 5 个周期后，再评估是否自动生成格式资产；发布动作仍保留人工批准。

## 快速开始

1. 复制 [`templates/weekly-practice-review.md`](../templates/weekly-practice-review.md) 到 `journal/YYYY-Www.md`。
2. 只引用已有决策、实验和证据，完成周复盘。
3. 复制 [`templates/content-source.md`](../templates/content-source.md) 到 `topics/CNT-NNN-topic-slug/source.md`，写一份干净母稿。
4. 复制 [`templates/content-publish-pack.md`](../templates/content-publish-pack.md) 完成多平台发布包。
5. 完成人工闸门后手工发布，并在 24 小时、7 天后回填数据。

30 天验收“1 篇缘起 + 4 个周度周期”，缘起算第 1 个内容周期。第 30 天只验收内容资产、发布记录和已到期反馈；最后一篇的 7 天数据允许在发布后第 7 天补录。
