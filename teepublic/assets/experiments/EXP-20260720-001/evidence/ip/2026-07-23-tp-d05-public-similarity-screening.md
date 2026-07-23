# TP-D05 公开关键词 / 图片搜索相似表达初筛

## 样本

- 设计：`TP-D05 Moonlit Astrolabe Navigator`
- 本地 200px 参照：[`../qa/previews/TP-D05-master-v2-200.png`](../qa/previews/TP-D05-master-v2-200.png)
- TeePublic 候选文件：[`../../../../products/tp-d05-moonlit-astrolabe-navigator-teepublic-6000x6600-150dpi-v2.png`](../../../../products/tp-d05-moonlit-astrolabe-navigator-teepublic-6000x6600-150dpi-v2.png)
- 检索日期：2026-07-23
- 检索方式：公开 Web Search、Image Search、TeePublic 公开页面文本结果；未上传本地图片

## 结论

- 公开 exact phrase：Pass with limitations
- 公开相似表达：Pass with notes
- TeePublic 竞争 / 语义污染：Medium risk
- 当前决策：`PUBLIC_SIMILARITY_PASS_WITH_NOTES_TRUE_REVERSE_PENDING`

本轮未发现与 TP-D05 高置信同构的公开商品：没有看到同时包含“蓝金圆形 astrolabe / 中心长指针 / 底部金灯 / 顶部月牙 / 无文字 / 东方幻想细线”的近似成品。可见风险主要来自大类拥挤：TeePublic 的 navigation / celestial compass / celestial navigation 近邻已经有 compass、sextant、astrolabe、moon phases、mandala、all-seeing eye、pentagram、Disney / Avatar 等污染表达。TP-D05 仍可继续进入上架资料草案，但 listing 需要避开 `celestial compass`、`celestial navigator`、`sacred geometry`、`mandala`、`all seeing eye`、`pentagram`、`zodiac`、`NASA`、`Avatar`、`Dungeons & Dragons` 等相邻词。

本结论不替代上传式 Google Lens / TinEye 真反向图片复查。真反向图检未完成前，不进入最终发布批准。

## 检索记录

| 查询 / 来源 | 观察事实 | 风险判断 |
|---|---|---|
| `"Moonlit Astrolabe Navigator"`、`"Moonlit Astrolabe Navigator" t-shirt`、`"moonlit astrolabe" t-shirt` | 当前 Web Search 未返回高置信 exact phrase 商品结果 | 完整短语未见直接撞名，但搜索覆盖有限 |
| [TeePublic `navigation` T-shirts](https://www.teepublic.com/t-shirts/navigation) | 页面相关词含 `compass`、`maps`、`one piece`、`skull` 等；可见多种 compass / navigation 商品 | `navigation` 大词污染明显，不能作为主标签 |
| [TeePublic `navigation` T-shirts](https://www.teepublic.com/t-shirts/navigation) | 可见 `Avatar Navigation`、`Jungle Navigation Company` 等 IP / 乐园近邻，也有普通 compass rose 和 nautical navigation | Listing 避开 `avatar`、`jungle navigation`、`navigation company` 等词 |
| [TeePublic `navigation` T-shirts](https://www.teepublic.com/t-shirts/navigation) | 可见 `Celestial Navigation Dark Sky Stargazer`，描述为 vintage astrolabe design，标签含 `celestial navigation`、`constellation`、`dark academia` 等 | astrolabe / celestial navigation 已有平台近邻；TP-D05 需靠蓝金、小灯、月牙和无文字工具图标差异化 |
| [TeePublic `celestial compass` T-shirts](https://www.teepublic.com/t-shirts/celestial-compass) | 可见 celestial compass、moon phases mandala、all-seeing eye、pentagram 等相邻表达 | `celestial compass` 拥挤且 occult / sacred geometry 污染较重 |
| 图片搜索：`moonlit astrolabe navigator blue gold lantern crescent moon t-shirt` | 返回过 crescent moon + lantern T-shirt 近邻，但无 astrolabe / 指针 / 星盘主体 | 月牙 + 灯笼是常见符号组合；TP-D05 的 astrolabe 圆盘降低同构风险 |
| 图片搜索：`"astrolabe" "crescent moon" "t-shirt"` | 可见 Astrolabe Celestial T-Shirt 类结果，通常是多彩 astrolabe / sextant / galaxy 工具图 | 大类相似但构图、色彩、无金灯焦点和月牙位置不同 |
| 图片搜索：`"Celestial Navigator"` / celestial gold shirt 近邻 | 可见 `Celestial Navigator` 文字衫、compass、sextant、山营地和星座组合 | 后续标题不使用 `Celestial Navigator` 单独主表达 |
| 图片搜索：star chart / moon phases T-shirt 近邻 | 可见圆形星图、月相和吊坠装饰类 T-shirt | 避免真实星图复刻、zodiac wheel 和过密 moon phases mandala |

## 最强近似项

### 1. TeePublic - Celestial Navigation Dark Sky Stargazer

- 来源：[`navigation` T-shirts 页面](https://www.teepublic.com/t-shirts/navigation)
- 相似点：astrolabe / celestial navigation / stargazer / dark academia 语义接近
- 差异点：公开文本显示其方向是 vintage astrolabe / dark sky 环保或天文语义；TP-D05 是蓝金幻想 astrolabe、中心金灯指针、顶部月牙和无文字徽章式工具图标
- 结论：`SIMILAR_THEME_NOT_SAME_COMPOSITION`

### 2. Crescent moon + lantern T-shirt 近邻

- 来源：公开图片搜索结果
- 相似点：月牙和灯笼是可见符号组合
- 差异点：近邻通常只有大月牙和独立灯笼，没有 astrolabe 圆环、星图刻度、中心 alidade 或蓝金东方幻想线条
- 结论：`SHARED_SYMBOLS_LOW_COMPOSITION_OVERLAP`

### 3. Astrolabe / star chart T-shirt 近邻

- 来源：公开图片搜索结果、TeePublic navigation / celestial compass 页面
- 相似点：圆形天文工具、星图、深色 T-shirt 场景接近
- 差异点：TP-D05 的关键差异在于中心长指针连接底部金灯、顶部月牙和蓝金发光工具轮廓；未使用真实星图、zodiac signs、文字或历史复刻
- 结论：`CATEGORY_NEIGHBOR_WITH_DIFFERENT_EXECUTION`

## Listing 约束

- 标题可继续保留工作方向 `Moonlit Astrolabe Navigator`，但发布前需再做最终标题和标签复查。
- 不建议使用 `Celestial Navigator` 作为标题主短语，因为公开图片搜索出现文字衫近邻。
- 主标签优先考虑较泛但不污染的 `stargazer` 或 `astronomy`；不要用 `navigation`、`celestial compass`、`zodiac`、`sacred geometry`、`mandala`、`alchemy`、`tarot`、`all seeing eye`、`NASA`、`Avatar`、`Dungeons & Dragons`。
- 描述只写原创 fantasy astrolabe / star path / lantern pointer，不写真实历史仪器复刻、真实星图可用性或任何 IP 关联。

## 下一步

1. 使用 [`../qa/TP-D05-upload-package-conditional-20260723.md`](../qa/TP-D05-upload-package-conditional-20260723.md) 手工上传 TeePublic。
2. TeePublic 上传后必须复核官方 Black / Navy / Dark Heather / White 商品预览，重点看顶部月牙、粉紫弧线、外圈细线和底部挂坠是否残边或裁切。
3. 发布后 24-48 小时内把 TP-D05 纳入批量 Google Lens / TinEye 上传式真反向图片补检；若发现高相似商品、stock 图、具体艺术作品或 IP 近似，立即下架 / 删除 / 改稿。
