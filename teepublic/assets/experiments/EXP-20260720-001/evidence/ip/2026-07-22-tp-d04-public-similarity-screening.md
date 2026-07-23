# TP-D04 公开相似表达与图片关键词初筛

- 设计：`TP-D04 Celestial Moth Apothecary`
- 实验：`EXP-20260720-001`
- 核验日期：2026-07-22
- 核验范围：公开网页搜索、TeePublic 关键词搜索、图片关键词搜索、相邻商品目测
- 边界：本文件是发布前风险初筛，不是法律意见；本轮没有执行需要上传本地图像的 Google Lens / TinEye 真反向图片搜索

## 查询组合

| 查询 | 范围 | 结果摘要 |
|---|---|---|
| `site:teepublic.com "Celestial Moth Apothecary"` | TeePublic | 未发现完整短语商品结果；搜索结果回到泛 `celestial moth` / `witchy moon` / botanical moth 相邻页面 |
| `site:teepublic.com "celestial moth" "apothecary"` | TeePublic | 未发现完整短语；可见相邻标签和描述包含 luna moth、moon phase、botanical、cottagecore、witchy aesthetic |
| `"Celestial Moth Apothecary" t-shirt` | 全网 | 未发现高置信同名服装商品；返回泛 moth / celestial / apothecary 相邻结果 |
| `"Lantern Moth Apothecary"` | 全网 | 未发现高置信同名服装商品 |
| `"blue gold celestial moth lantern t-shirt"` | 图片关键词 | 返回多件 moth + crescent / moon phase / botanical / sacred geometry 相邻商品，但未见“灯笼 / 药瓶作为 moth body”的高置信近似 |

## 最接近结果

| 来源 | 观察 | 风险判断 |
|---|---|---|
| [TeePublic：Celestial Moth T-Shirts](https://www.teepublic.com/t-shirts/celestial-moth) | 搜索结果可见 luna moth、moon phase、botanical、dark cottagecore、witchy aesthetic 等相邻商品表达 | 题材拥挤；TP-D04 不把 `celestial moth` 当低竞争空位 |
| [TeeTurtle：Ethereal Moth](https://teeturtle.com/products/ethereal-moth) | 中央 moth + 月相 + 星空，偏可爱 / 清亮的 mint 与 lavender 方向 | 共享 moth + moon + stars；TP-D04 使用蓝金宽翼、灯笼 / 药瓶身体、药草下摆，风格与构图不同 |
| [Target：Women's Instant Message Celestial Moth Oversized Graphic T-Shirt](https://www.target.com/p/-/A-1011542945) | 黑衣白线 moth，搭配月相、星点和双手 | 共享 celestial moth 题材；TP-D04 不使用手势、白线神秘学符号或月相环 |
| [Etsy：Mother Mother / Gothic Moth / Death Moth Shirt](https://www.etsy.com/listing/852896303/mother-mother-shirt-gothic-moth-shirt) | death moth / skull / occult / geometric / moon phases 方向，且页面推荐大量 death moth 相邻商品 | TP-D04 必须继续排除 skull、death's-head、occult geometry 和 moon phase circle |
| [Tattoo Unleashed：Moth and Crescent Moon Neo-Traditional Tattoo T-Shirt](https://tattoounleashed.com/products/moth-with-crescent-moon-neo-traditional-tattoo-unisex-t-shirt) | moth + crescent moon + stars，偏 neo-traditional tattoo | 共享单只 moth 与月牙；TP-D04 的差异点是灯笼身体、星图蓝翼和药草，而非纹身式 moth |
| [GeoCuriosity：Vintage Moth Cottagecore T-Shirt](https://geocuriosity.com/products/vintage-moth-cottagecore-t-shirt-logo) | 野花、星点、自然图鉴感 moth | 共享 botanical moth；TP-D04 更偏夜色幻想徽记，不使用写实物种图鉴或野花场景 |

## 视觉相似判断

TP-D04 当前母版的核心组合是：

- 一只原创正面展开蓝金 moth
- 中央金色灯笼 / 药瓶身体
- 顶部单个月牙
- 蓝色星图翼纹
- 少量紫蓝药草和星点
- 无文字、无 skull、无 sacred geometry、无 tarot / alchemy / crystal

公开关键词和图片搜索中没有发现同时满足这些条件的高置信商品。相邻市场确实存在大量 `celestial moth`、luna moth、moon phase、botanical、witchy / gothic 和 tattoo 方向商品，因此 TP-D04 的 listing 不能强调“低竞争”，只能强调本店自己的蓝金夜色、灯笼身体和 apothecary fantasy 差异化。

## 风险控制

继续保留以下限制：

- Listing 标题和标签不使用 `death moth`、`death's-head`、`skull moth`、`skeleton moth`。
- 不使用 `sacred geometry`、`tarot`、`alchemy symbols`、`pentagram`、`crystal` 等相邻高拥挤 / 高误读词。
- 不使用具体 moth 物种名，避免让生成图被解读为真实物种图照临摹。
- 不使用 `Book of Hours`、`Cultist Simulator`、游戏 lore 里的 Lantern / Moth / Apothecary 组合语境。
- 不上传或参考竞品 moth 商品图；只使用本项目自有系列参考图。

## 初筛结论

- 完整短语公开商品冲突：`PASS_NO_HIGH_CONFIDENCE_PRODUCT_MATCH`
- 相似表达：`PASS_WITH_COMPETITION_NOTES`
- 视觉相似：`PASS_NO_HIGH_CONFIDENCE_VISUAL_MATCH_IN_KEYWORD_SEARCH`
- 真反向图片上传搜索：`PENDING_USER_MANUAL_REVIEW`
- 当前总状态：`PUBLIC_KEYWORD_AND_IMAGE_SEARCH_PASS_WITH_COMPETITION_NOTES_TRUE_REVERSE_PENDING`

下一步是用户手工完成 Google Lens / TinEye 上传式真反向图片复查；通过后再进入 TeePublic 上架资料和官方预览 Gate。
