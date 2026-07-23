# TP-D03 公开相似表达与图片关键词初筛

- 设计：`TP-D03 Celestial Scribe Guild`
- 实验：`EXP-20260720-001`
- 核验日期：2026-07-22
- 核验范围：公开网页搜索、商品平台关键词搜索、图片关键词搜索、相邻商品目测
- 边界：本文件是发布前风险初筛，不是法律意见；本轮没有执行需要上传本地图像的 Google Lens / TinEye 真反向图片搜索

## 查询组合

| 查询 | 范围 | 结果摘要 |
|---|---|---|
| `"Celestial Scribe Guild"` | 全网 | 未发现高置信同名商品；发现一条 Zhihu / Stellaris 用户生成内容中使用 `The Celestial Scribe Guild` |
| `"CELESTIAL SCRIBE GUILD"` | 全网 | 未发现高置信同名商品 |
| `site:teepublic.com "Celestial Scribe Guild"` | TeePublic | 未发现完整短语商品结果 |
| `site:redbubble.com "Celestial Scribe Guild"`、`site:etsy.com "Celestial Scribe Guild"`、`site:amazon.com "Celestial Scribe Guild"`、`site:zazzle.com "Celestial Scribe Guild"` | 主要 POD / marketplace | 未发现完整短语商品结果 |
| `"celestial scribe" shirt`、`"celestial scribe" "t-shirt"`、`"celestial scribe" "hoodie"` | 相邻服装表达 | 发现 `The Celestial Scribe Chronicles Of The Cosmos` hoodie 和 `Cosmic Scribe Chronicles` shirt 等相邻表达 |
| `"scribe guild" "shirt"`、`"Celestial Scribes" shirt` | 相邻组合 | 未发现与当前三行字组 + 笔尖 + 月牙 + 灯笼构图相同的商品 |

## 最接近结果

| 来源 | 观察 | 风险判断 |
|---|---|---|
| [SHEIN：The Celestial Scribe Chronicles Of The Cosmos hoodie](https://us.shein.com/1pc-Mens-The-Celestial-Scribe--Chronicles-Of-The-Cosmos-Space-Graphic-Hoodie-Regular-Fit-Drawstring-Hooded-Sweatshirt--Midweight-Slightly-Stretchy--Comfortable-Fleece--Lined-Casual-Streetwear-For-Autumn--Winter-Everyday-Wear-p-247820935.html) | 商品标题含 `The Celestial Scribe`，搜索摘要显示为黑色连帽衫、字母图案 | 相邻短语风险；不是完整 `Celestial Scribe Guild`，未发现三行公会字组 + 笔尖 + 灯笼构图 |
| [TeeWorks USA：Thoth from Egyptian mythology Cosmic Scribe Chronicles shirt](https://teeworksusa.com/product/thoth-from-egyptian-mythology-cosmic-scribe-chronicles-shirt/) | 服装商品，核心是埃及神话 Thoth / Cosmic Scribe Chronicles；页面图像为鸟首人物、卷轴 / 书写主题、月亮背景 | 题材相邻但视觉差异大；TP-D03 不使用 Thoth、埃及神话、人物或 `Cosmic Scribe Chronicles` |
| [The Celestial Scribe](https://www.thecelestialscribe.com.au/) | 澳大利亚占星 / 数字命理服务站点，名称含 `The Celestial Scribe` | 非服装商品；避免把 `The Celestial Scribe` 用作店铺或主标题 |
| [Aetherrose Alchemy：The Celestial Scribe](https://www.aetherrosealchemy.com/copy-of-eternal-heralds) | 神秘学 / 灵魂原型内容，语义涉及 cosmic record、divine memory 等 | 语义相邻；listing 不使用 `Akashic`、`divine record`、`Metatron`、`soul archetype` 等词 |
| [TeePublic：Scribe T-Shirts](https://www.teepublic.com/t-shirts/scribe) | `scribe` 标签下包含周期表拼字、楔形文字、medical scribe、ancient texts 等商品 | `scribe` 是拥挤通用词；TP-D03 必须始终使用完整三词短语，不把 `SCRIBE` 单独当主品牌 |
| [TeePublic：Celestial T-Shirts](https://www.teepublic.com/t-shirts/celestial) | `celestial` 标签下有大量月亮、太阳、星星、占星类商品 | 月相 / 星点是通用视觉素材；TP-D03 的差异点必须保持为三行 writer identity、笔尖和灯笼 |
| [Zhihu：Stellaris 用户内容](https://www.zhihu.com/en/answer/2254302538) | 搜索结果可见 `The Celestial Scribe Guild` 作为用户自创 Stellaris 国家 / 种族描述 | 非商品、非服装、无可见商业标识；保留低风险同词组使用记录 |

## 视觉相似判断

TP-D03 当前母版的核心组合是：

- 三行大字组 `CELESTIAL / SCRIBE / GUILD`
- 中央金色笔尖
- 顶部蓝色月牙
- 底部金色灯笼
- 蓝金星轨和少量星芒

公开搜索中没有发现同时满足这些条件的高置信商品。最接近的 Teeworks 结果使用人物 / 埃及神话 / Cosmic Scribe 叙事，构图、文字、主体对象和买家语义均不同。

## 风险控制

继续保留以下限制：

- Listing 标题和标签不使用 `The Celestial Scribe` 作为独立品牌式表达。
- 不使用 `Metatron`、`Thoth`、`Akashic`、`sacred geometry`、`Cosmic Scribe Chronicles`、`Chronicles of the Cosmos` 等相邻神秘学或竞品短语。
- 不使用 `Guild Wars`、`Dungeons & Dragons`、`Writers Guild of America` 等具体 IP / 组织相关标签。
- 不把 `SCRIBE` 单独放大为主品牌；三词必须作为完整短语出现。
- AI 生成字形已按验证期例外接受，必须在最终发布记录中保留人工接受理由；长期复用或放量前再复审可商用字体重排路线。

## 初筛结论

- 完整短语公开商品冲突：`PASS_NO_HIGH_CONFIDENCE_PRODUCT_MATCH`
- 相似表达：`PASS_WITH_SIMILARITY_NOTES`
- 视觉相似：`PASS_NO_HIGH_CONFIDENCE_VISUAL_MATCH_IN_KEYWORD_SEARCH`
- 真反向图片上传搜索：`PASS_USER_REPORTED`
- 当前总状态：`PUBLIC_SIMILARITY_SCREEN_PASS_WITH_NOTES_TRUE_REVERSE_PASS_USER_REPORTED`

用户已于 2026-07-22 手工发布 TP-D03，并反馈已手工完成 Google Lens / TinEye 上传式真反向图片复查，结果无问题。下一步不是继续返图，而是继续观察公开页、账户分类、搜索资格和真实需求信号。
