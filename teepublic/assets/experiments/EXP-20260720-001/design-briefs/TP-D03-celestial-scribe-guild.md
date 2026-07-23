# 商品设计 Brief：TP-D03 Celestial Scribe Guild

## 关联信息

- 设计编号：`TP-D03`
- 机会编号：`TP-O18`
- 实验编号：`EXP-20260720-001`
- 品牌 / 系列：Mortal Lantern Studio / Celestial Scribes
- 目标平台与品类：TeePublic / T-Shirt 为主；其他派生商品只要 Mockup 无裁切、文字可读且不影响主商品，就保留开启
- 证据编号：`E-GT-TP-20260720-PARENT`、`E-PIN-POETCORE-2026`、`E-TP-SEARCH-20260721-SCRIBE`、`E-IP-TP-20260721-D03`

## 用户与购买理由

- 目标用户：英语写作者、手账和日记用户、幻想文学读者
- 购买场景：日常穿着、写作小组、读书会、写作期、生日或节日礼物
- 用户想表达的身份或情绪：我是一个在现实中写作、在想象中建造世界的人
- 核心购买理由：用清楚的 writer identity 表达替代通用 book lover 文字衫，同时保留东方幻想星夜气质
- 礼物节点：gift for writer、journaler gift、fantasy author friend、writing club

## 视觉定义

- 设计主题：属于幻想写作者的天界书写者公会章
- 主体：完整大字组 `CELESTIAL SCRIBE GUILD`、一个原创羽笔或钢笔尖、蓝色月相 / 星轨、一个小型金色灯笼
- 设计隐喻：书写是一种把看不见的世界带入现实的修行
- 3 秒视觉钩子：大字组 + 金色笔尖 + 蓝色月相
- 构图：竖向居中、上中下三段；文字占主导，图标为单一中心锚点，不做复杂背景和完整风景
- 主色：Midnight Navy、Electric Azure、Ice Blue、Antique Gold；可加入少量暖白字面
- 适合的商品底色：Black、Navy、Dark Heather；White 版本需加深外轮廓后复核
- 必须包含：完整短语作为一个整体、一个主羽笔 / 笔尖、一个小灯、有限星点、清楚外轮廓、真实透明背景
- 禁止包含：只突出 `SCRIBE`、伪拉丁文、格言、年份、随机 AI 符号、现成学院盾徽、宝剑、书页传送门、仙山、龙、人物、品牌 Logo、复杂全景
- 与现有作品的差异：TP-D01 是圆形宝剑仙山；TP-D02 是书页传送门；TP-D03 用字体和单符号完成身份表达，明显降低场景密度
- 与同系列其他设计的关系：作为 Celestial Scribes 的首个身份型设计，为月档案、星图书写和灯笼印刷所等后续概念建立排版语言
- 缩小到 200×200 时必须保留：主词块、中央笔尖 / 羽笔和金灯；小星点与细线允许被删除

## 方向探索

### 方向 A：Celestial Scribe Stack（AI 推荐）

- 核心表达：`CELESTIAL`、`SCRIBE`、`GUILD` 三段堆叠成竖向字组，中间以原创金色笔尖切入，顶部保留一弯蓝月，底部悬一盏小灯
- 商品化优势：身份表达最直接；与前两件差异最大；200px 仍能保留主词块和中心图标；适合 T-Shirt、Sticker 和 Tote
- 风险：字重和字距处理不当会像普通模板；验证期已选择接受当前 AI 字形作为 PNG 图案的一部分，长期复用或放量前再复审是否改用可商用字体重排

### 方向 B：Moonlit Quill Sigil

- 核心表达：一支竖直羽笔穿过月相与星轨，完整短语以两条直线排在上下，不使用环形徽章
- 商品化优势：图标感强，文字更少，容易适配较窄商品区域
- 风险：writer identity 不如方向 A 强；羽笔容易落入常见复古素材感，必须原创轮廓并限制装饰

### 方向 C：Guild Archive Stamp

- 核心表达：矩形档案印章结构，左侧是笔尖与灯笼，右侧是完整三行文字，边角用少量星图刻度连接
- 商品化优势：复古文具和手账气质最强；与 Poetcore 的视觉关联最直接
- 风险：小尺寸印章细节和横向比例更难适配部分商品；容易接近现成 label 模板

## 人工选择

- AI 推荐方向：A — Celestial Scribe Stack
- 人工选择方向：A — Celestial Scribe Stack
- 选择理由：writer identity 最直接，与 TP-D01 / TP-D02 的场景型插画差异最大；三段词块、中心笔尖和小灯在 200px 下仍有机会保持清楚层级
- 放弃其他方向的理由：B 的身份表达弱且羽笔容易通用素材化；C 的横向印章更难适配窄商品区域，也更接近现成 label 模板
- 必须完成的人工修改：验证期接受 AI 生成字形；检查三词整体层级，不让 `SCRIBE` 单独形成品牌字标；删除伪文字和多余星点；人工校准笔尖与灯笼结构；检查 200×200 可读性
- 人工批准人：Chao
- 批准日期：2026-07-22

## 来源与原创性记录

- 生成工具 / 模型：v1 使用 ChatGPT，由用户在手工会话中执行；v2 经用户批准改为 Codex 本地确定性版式修复，未切换到需 API Key 的 CLI 生图路径；v3 改为 ChatGPT 生成完整带字视觉方向稿；v3 本地 Alpha v2 由 Codex 从烘焙棋盘格图中确定性提取
- 提示词路径：v1 [`../prompts/TP-D03-direction-a-visual-components-v1.md`](../prompts/TP-D03-direction-a-visual-components-v1.md)；ChatGPT 返修提示词保留为备选 [`../prompts/TP-D03-chatgpt-manual-v2-layout-repair.md`](../prompts/TP-D03-chatgpt-manual-v2-layout-repair.md)；本地 v2 处理记录见 [`../../../products/tp-d03-codex-layout-repair-v2.processing.json`](../../../products/tp-d03-codex-layout-repair-v2.processing.json)；v4 透明源图返修提示词保留为备选 [`../prompts/TP-D03-chatgpt-v4-transparent-source.md`](../prompts/TP-D03-chatgpt-v4-transparent-source.md)
- 参考资料及授权状态：只使用自有品牌色彩和公开趋势证据，不复制竞品构图或现成徽章模板
- 初稿路径：[`../../../products/tp-d03-chatgpt-manual-v1.png`](../../../products/tp-d03-chatgpt-manual-v1.png)；`REJECT_LAYOUT`
- 返修路径：[`../../../products/tp-d03-codex-layout-repair-v2.png`](../../../products/tp-d03-codex-layout-repair-v2.png)；`PASS_FOR_TYPESETTING`
- 视觉方向稿：[`../../../products/tp-d03-v3.png`](../../../products/tp-d03-v3.png)；`VISUAL_DIRECTION_PASS_TECH_FAIL`
- 本地 Alpha：[`../../../products/tp-d03-v3-local-alpha-v2.png`](../../../products/tp-d03-v3-local-alpha-v2.png)；`LOCAL_ALPHA_PASS_WITH_WARNING`
- 母版路径：[`../../../products/tp-d03-v3-local-alpha-master-6000x6600-300dpi-v1.png`](../../../products/tp-d03-v3-local-alpha-master-6000x6600-300dpi-v1.png)；`PASS_MASTER_TECHNICAL_WITH_LOW_SOURCE_WARNING`
- 人工修改记录：v1 对象数量与 200px 主轮廓通过，但缺少三块文字安全区；v2 提取 v1 的月牙、笔尖和灯笼，重排到 6000×6600 透明底版，证明三块文字安全区可行但商品视觉偏弱；v3 改为完整带字视觉方向稿，视觉方向通过，但源文件为 RGB 烘焙棋盘格背景；Codex 本地 Alpha v2 已移除棋盘格并建立 6000×6600 母版；公开相似表达初筛已完成；用户已确认验证期接受 AI 字形；用户于 2026-07-22 手工发布，公开页返回 HTTP 200
- 反向图片 / 相似表达结果：`PUBLIC_SIMILARITY_SCREEN_PASS_WITH_NOTES_TRUE_REVERSE_PASS_USER_REPORTED`；公开网页、商品平台和图片关键词初筛未发现完整同名商品或高置信视觉撞车，详见 [`../evidence/ip/2026-07-22-tp-d03-public-similarity-screening.md`](../evidence/ip/2026-07-22-tp-d03-public-similarity-screening.md)。用户反馈已手工完成 Google Lens / TinEye 上传式真反向图片复查，结果无问题；Codex 未保存截图证据。
- 核心短语 / 商标检索结果：`PASS_WITH_GENERIC_TERM_NOTE`；完整短语与三词扩展组合在 USPTO 有效 IC 025 查询中均无结果，单独 `SCRIBE` 存在有效 IC 025 记录；详见 [`../evidence/2026-07-21-tp-d03-shortlist-v1.1.md`](../evidence/2026-07-21-tp-d03-shortlist-v1.1.md)
- 字体与素材许可证：`AI_LETTERING_ACCEPTED_FOR_VALIDATION_PERIOD`；不声明字体授权，不把 AI 字形作为可复用字体资产。接受记录见 [`../evidence/qa/TP-D03-ai-lettering-acceptance-20260722.md`](../evidence/qa/TP-D03-ai-lettering-acceptance-20260722.md)

## 生成自检合同

- 提示词是否要求模型在返回前逐项自检：是；已写入 v1 提示词
- 视觉自检项：一个主羽笔 / 笔尖、一个小灯、有限月相与星点、无宝剑 / 书门 / 山景 / 龙 / 人物 / Logo / 伪文字、三段层级清楚、200px 主轮廓可读、深浅底分离
- 文字约定：历史严格路线要求最终英文使用已记录许可字体；当前 TP-D03 验证期例外为接受 AI 字形作为 PNG 图案的一部分，但不得声明字体授权或复用为字体资产
- 自动纠错约定：任一视觉项不合格时，在同一轮内部调整或重新生成，只返回首个视觉合格版本
- 透明背景降级：禁止棋盘格；无法输出原生 Alpha 时只允许预先指定的高反差纯色背景，并在图片外报告降级状态
- 技术验证边界：模型自检不得替代下载后的 Alpha、透明角、ICC、DPI、尺寸、字体许可证和 fidelity 检查
- 自检结果记录：v1 未通过三段留白合同，详见 [`../evidence/qa/TP-D03-chatgpt-manual-v1-qa.md`](../evidence/qa/TP-D03-chatgpt-manual-v1-qa.md)；v2 通过排版底版 Gate 但视觉质量不足，详见 [`../evidence/qa/TP-D03-codex-layout-repair-v2-qa.md`](../evidence/qa/TP-D03-codex-layout-repair-v2-qa.md)；v3 通过视觉方向 Gate 但技术失败，详见 [`../evidence/qa/TP-D03-chatgpt-v3-visual-direction-qa.md`](../evidence/qa/TP-D03-chatgpt-v3-visual-direction-qa.md)；本地 Alpha v2 与母版技术通过，详见 [`../evidence/qa/TP-D03-v3-local-alpha-v2-qa.md`](../evidence/qa/TP-D03-v3-local-alpha-v2-qa.md)

## 跨平台复用

- 母版 Profile / 版本：`TeePublic-Primary Reusable POD Placement Master v1.0`
- 当前默认平台与商品类型：TeePublic / 标准 T-Shirt 正面独立图案
- 未来复用平台：Printful、CJdropshipping；当前不进入其 SKU 和发布 Gate
- 不适用商品类型：满版印花、刺绣、内领标和其他必须使用单独模板的品类
- 母版画布 / DPI / 色彩 / Alpha：目标 `6000×6600 px / 300 dpi / RGB sRGB / RGBA`
- 非透明主体边界：待方向确认和成图后实测；保持四周安全边距
- 半透明与最小细节限制：主体使用不透明色块；避免细于最终印刷可辨阈值的星图线和孤立微粒
- 深色、浅色和 200px 检查：Black、Navy、Dark Heather、White 与 200px 均必须通过
- 平台派生文件及 SKU / 模板：Pending；先完成 TeePublic 文件，其他平台等各自流程启用后再建立
- 规格来源与核验日期：[`../../../../../knowledge/platforms/pod-placement-artwork-cross-platform-spec-2026-07.md`](../../../../../knowledge/platforms/pod-placement-artwork-cross-platform-spec-2026-07.md)，2026-07-20

## 发布前检查

- [x] 200×200 缩略图中主体清楚
- [x] 深色和浅色商品上均已完成本地检查
- [x] 没有错误文字、伪文字或随机生成符号
- [x] 公开相似表达初筛未发现高置信视觉撞车
- [x] 源文件、生成记录、人工修改和最终候选文件可追溯
- [x] 本地商品尺寸、位置、默认颜色和裁切已检查
- [x] TeePublic 官方 Black T-shirt 公开商品图已复核
- [ ] TeePublic 官方 Navy / Dark Heather / White 商品预览未在 Codex 侧单独保存
- [x] 上传式 Google Lens / TinEye 真反向图片复查由用户手工完成，结果无问题
- [ ] 不适配的商品已经关闭；无影响的派生商品保持开启
- [ ] 跨平台母版与平台 / SKU 派生文件没有混为同一事实源

- AI QA：v1 `REJECT_LAYOUT`；v2 `PASS_FOR_TYPESETTING` 但视觉质量不足；v3 `VISUAL_DIRECTION_PASS_TECH_FAIL`；本地 Alpha v2 `LOCAL_ALPHA_PASS_MASTER_TECHNICAL_WITH_WARNINGS`；本地 Mockup `LOCAL_MOCKUP_PASS_WITH_LIMITATIONS`；公开相似表达初筛 `PUBLIC_SIMILARITY_SCREEN_PASS_WITH_NOTES_TRUE_REVERSE_PASS_USER_REPORTED`；AI 字形 `AI_LETTERING_ACCEPTED_FOR_VALIDATION_PERIOD`；发布状态 `PUBLISHED_HTTP_200_NOINDEX_TRUE_REVERSE_PASS_USER_REPORTED`
- 人工视觉审核：Pending
- 人工合规审核：Pending
- 最终发布批准：用户已手工发布，2026-07-22
- 发布边界：Codex 未点击 Terms 或 Publish；用户手工发布后提供公开 URL，Codex 已补公开页 HTTP 200 和 Black T-shirt 商品图证据
- 证据路径：[`../evidence/qa/TP-D03-publish-gate-2026-07-22.md`](../evidence/qa/TP-D03-publish-gate-2026-07-22.md)
