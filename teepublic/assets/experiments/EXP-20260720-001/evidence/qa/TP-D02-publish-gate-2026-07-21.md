# TP-D02 TeePublic 上架 Gate

## 当前结论

- 检查日期：2026-07-21
- 设计：`TP-D02 Celestial Magic Book Portal - Fantasy Reader Gift`
- 平台草稿 ID：`96154768`
- 草稿编辑页：`https://www.teepublic.com/designs/96154768/edit`
- 当前状态：`PUBLISHED_HTTP_200_NOINDEX`
- 发布决定：`Publish`
- 公开商品页：<https://www.teepublic.com/t-shirt/96154768-celestial-magic-book-portal-fantasy-reader-gift>
- 公开页核验时间：`2026-07-21T14:55:47+08:00`

TeePublic 已接收 [`../../../../products/tp-d02-celestial-realm-teepublic-6000x6600-150dpi-v1.png`](../../../../products/tp-d02-celestial-realm-teepublic-6000x6600-150dpi-v1.png)，上传器读取到 `6000×6600 px / 150 dpi`。用户于 2026-07-21 手工发布；公开页返回 HTTP 200，默认商品为 Black T-Shirt，公开商品图显示主体居中且没有明显裁切。

## 反向图片与合规复核

- 检查方式：Google Lens 使用 TeePublic 草稿生成的预览图 URL 进行视觉检索。
- 最强近似结果：Muna Anderson 的 [Magical Book with Stars](https://displate.com/displate/7503123)。
- 相似点：打开的魔法书、蓝色能量、金色星点和深蓝幻想氛围。
- 实质差异：近似作品是矩形水彩夜景，书页含乐谱、蓝色烟雾向右上延伸，并以植物装饰包围；TP-D02 是透明独立图案，以纵向山境、中央金灯、对称蓝色门框和金色天体线为核心。
- 未发现：完全一致的画面、具体角色、品牌 Logo、作品名称、台词、人物肖像或可识别的现有 IP 道具。
- 判定：`PASS_WITH_SIMILARITY_NOTE`。这是发布前风险筛查，不构成法律意见。

## 发布前候选资料

- Title：`Celestial Book Portal`
- Main Tag：`fantasy book club`
- Supporting Tags：`xianxia`、`eastern fantasy`、`fantasy reader`、`book lover`、`progression fantasy`、`celestial`、`magic book`、`mystical mountains`、`glowing lantern`
- Description：`An original Eastern fantasy illustration featuring an open book portal, celestial mountains, and a glowing lantern. Created for fantasy readers, xianxia fans, book club members, and progression fantasy fans as part of the Mortal Lantern Studio collection.`
- Mature Content：`No`

## 公开页最终资料

- Title：`Celestial Magic Book Portal - Fantasy Reader Gift`
- Main Tag：`fantasy`
- Supporting Tags：`book`、`book lover`、`bookish`、`bookworm`、`celestial`、`fantasy art`、`magic book`、`mystical art`、`reading gift`、`eastern fantasy`、`fantasy reader`、`progression fantasy`
- Description：与发布前候选一致，共 2 个英文句子
- 默认商品：Black T-Shirt
- 搜索状态：公开页可访问，但 HTML 为 `robots=noindex`、`googlebot=none`；与当前 Pending 账户状态一致，不记为站内收录成功
- 人工调整：用户在手工发布阶段调整了 Title、Main Tag 和 Supporting Tags；`listings.csv` 以公开页最终值为准

## 商品配置 Gate

T-Shirt 是本轮核心验证商品。用户于 2026-07-21 决定保留适合居中透明图的低风险派生品，不再把“仅启用 T-Shirt”作为发布硬 Gate。

- [x] T-Shirt：启用
- [x] Print side：Front
- [x] 派生品范围：由用户在手工发布阶段最终确认；公开页可见多个派生商品入口
- [x] T-Shirt 默认颜色：Black
- [x] T-Shirt 颜色：未单独冻结为四色，以用户手工发布结果为准
- [x] 公开商品图检查：主体居中，书本、山境、灯笼和上方火焰均完整
- [x] 用户手工确认 Terms 并点击 Publish
- [x] 保存公开商品 URL、发布日期和 HTTP 200 证据

## 浏览器执行记录

Codex 在发布前同步了标题、两句描述、主标签和 9 个辅助标签，并确认 T-Shirt 为 Front、默认 Black、缩放 100、位置参数为 `top=0 / left=0`。逐色收口在编辑器中超时后，用户要求停止自动操作并手工接管；Codex 未点击 Terms 或 Publish。用户随后完成发布并提供公开 URL。公开 HTML 确认最终 Title、Main Tag、12 个 Supporting Tags、Description、Black 默认商品和 `noindex` 状态；公开 T-Shirt 商品图完成裁切复核。
