# TP-D03 TeePublic 上架 Gate

## 当前结论

- 检查日期：2026-07-22
- 设计：`TP-D03 Celestial Scribe Guild`
- 平台设计 ID：`96224551`
- 当前状态：`PUBLISHED_HTTP_200_NOINDEX`
- 发布决定：`Publish`
- 公开商品页：<https://www.teepublic.com/t-shirt/96224551-celestial-scribe-guild-fantasy-writer-gift>
- 公开页核验时间：`2026-07-22T15:17:06+08:00`
- 上传候选文件：[`../../../../products/tp-d03-celestial-scribe-guild-teepublic-6000x6600-150dpi-v1.png`](../../../../products/tp-d03-celestial-scribe-guild-teepublic-6000x6600-150dpi-v1.png)
- 候选文件校验：[`../../../../products/tp-d03-celestial-scribe-guild-teepublic-6000x6600-150dpi-v1.validation.json`](../../../../products/tp-d03-celestial-scribe-guild-teepublic-6000x6600-150dpi-v1.validation.json)

用户于 2026-07-22 手工发布。公开商品页返回 HTTP 200，默认商品为 Black T-Shirt，公开商品图显示主体居中，月牙、三行字组、笔尖和灯笼均完整，没有明显裁切。公开 HTML 当前为 `robots=noindex`、`googlebot=none`，与 Pending 账户阶段一致，不记录为站内收录成功。

## 公开页最终资料

- Title：`Celestial Scribe Guild - Fantasy Writer Gift`
- Main Tag：`writer`
- Applied Tags：`writer`、`author`、`bookish`、`celestial`、`fantasy art`、`journal`、`journaling`、`moon`、`writing`、`creative writing`、`fantasy author`、`fantasy writer`
- Description：`An original blue and gold celestial writing emblem featuring the phrase CELESTIAL SCRIBE GUILD, a golden pen nib, crescent moon, stars, and lantern. Created for fantasy writers, journalers, authors, and creative writing groups as part of the Mortal Lantern Studio collection.`
- 默认商品：Black T-Shirt
- 公开页价格信号：公开 HTML `og:price:amount` 为 `16.00` USD；页面 analytics 中 `price_usd` 为 `23.0`，价格受 TeePublic 促销和商品上下文影响，不用于收益计算
- 搜索状态：公开页可访问，但 HTML 为 `robots=noindex`、`googlebot=none`

## 公开页证据

- HTTP：`200`
- Canonical：`https://www.teepublic.com/t-shirt/96224551-celestial-scribe-guild-fantasy-writer-gift`
- Title：`Celestial Scribe Guild - Fantasy Writer Gift - Writer - T-Shirt | TeePublic`
- OG Title：`Celestial Scribe Guild - Fantasy Writer Gift by mortal-lantern-studio`
- OG Image：`https://images.teepublic.com/derived/production/designs/96224551_0/1784704100/i_p:c_191919,s_630,q_90.jpg`
- 公开 Black T-shirt 商品图：[`previews/TP-D03-public-teepublic-black-tshirt-20260722.jpg`](previews/TP-D03-public-teepublic-black-tshirt-20260722.jpg)
- 公开 Black 设计预览：[`previews/TP-D03-public-teepublic-design-preview-black-20260722.jpg`](previews/TP-D03-public-teepublic-design-preview-black-20260722.jpg)

## 发布前候选资料

- Title：`Celestial Scribe Guild - Fantasy Writer Gift`
- Main Tag：`writer`
- Supporting Tags 候选：`author`、`writing`、`creative writing`、`fantasy writer`、`fantasy author`、`journaling`、`journal`、`celestial`、`moon`、`fantasy art`、`bookish`、`writing gift`
- Description：与公开页最终资料一致
- Mature Content：`No`

公开页最终 Applied Tags 未展示 `writing gift`，其余候选标签和主标签已在公开 HTML 中确认。`listings.csv` 以公开页最终可见标签为准。

## 商品配置 Gate

- [x] T-Shirt：启用
- [x] Print side：Front
- [x] T-Shirt 默认颜色：Black
- [x] Black 公开商品图检查：主体居中，无明显裁切
- [x] 用户手工确认 Terms 并点击 Publish
- [x] 保存公开商品 URL、发布日期和 HTTP 200 证据
- [ ] Navy / Dark Heather / White 官方商品预览：未在 Codex 侧单独保存；如后续发现边界弱或裁切，再回滚关闭对应颜色
- [x] 上传式 Google Lens / TinEye 真反向图片复查：用户手工完成并反馈无问题；Codex 未保存截图证据

## 合规与质量边界

- AI 字形：验证期接受，状态为 `AI_LETTERING_ACCEPTED_FOR_VALIDATION_PERIOD`；不声明字体授权，不复用为字体资产
- 公开相似表达初筛：`PUBLIC_SIMILARITY_SCREEN_PASS_WITH_NOTES_TRUE_REVERSE_PASS_USER_REPORTED`
- 低源分辨率：仍保留 `PASS_WITH_LOW_SOURCE_RESOLUTION_WARNING`
- 官方商品图：Black T-shirt 公开图通过裁切和主体完整性检查
- 当前结论：`PUBLISHED_HTTP_200_NOINDEX_TRUE_REVERSE_PASS_USER_REPORTED`

## 浏览器 / 抓取记录

Codex 未点击 Terms 或 Publish。用户完成手工发布并提供公开 URL。Codex 随后使用公开 URL 抓取页面并保存 Black T-shirt 商品图；公开 HTML 确认最终 Title、Main Tag、Applied Tags、Description、Black 默认商品和 `noindex` 状态。用户随后反馈已手工完成 Google Lens / TinEye 上传式真反向图片复查，结果无问题；Codex 仅按用户报告记录该 Gate。
