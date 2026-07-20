# TP-D02 方向 A：ChatGPT 生图提示词 v1

## 使用状态

- 设计编号：`TP-D02`
- 机会编号：`TP-O01`
- 方向：`A — Open Book Portal Crest`
- 人工批准：Chao，2026-07-20
- 目标：先生成一个无文字、可修改的透明背景视觉初稿
- 当前状态：Prompt Frozen；尚未记录实际生成工具、模型和初稿

## 主提示词

将下面整段直接复制到 ChatGPT 生图：

```text
Create one original, print-ready apparel illustration for a fantasy book-lover brand.

CORE CONCEPT
An antique open book forms a strong V-shaped base. From the center of the pages rises one tall, open celestial portal made from controlled electric-azure and ice-blue light. The portal must be an open arch, not a complete circle and not enclosed by a badge border. Inside the portal, show only 3 to 5 simplified layered mountain silhouettes inspired by an imagined celestial realm. Float exactly one small antique-gold lantern at the visual center of the entrance. The lantern is the only dominant gold focal point.

VISUAL LANGUAGE
Premium fantasy-reader apparel graphic, original xianxia-inspired cosmic atmosphere, clean screen-print-friendly silhouette, refined hand-painted and vector hybrid finish, crisp outer contours, controlled soft gradients, limited color palette. Use Midnight Navy, Electric Azure, Ice Blue, and Antique Gold. The book, portal, and lantern must remain immediately recognizable when the artwork is reduced to 200 x 200 pixels. Keep the composition vertically centered, wider at the book and narrower toward the portal top. The artwork should fill about 80% of a 10:11 portrait canvas.

PRINT REQUIREMENTS
Design for black, navy, and dark-heather garments. Use clear ice-blue or restrained gold edge separation so the outer silhouette does not disappear on dark fabric. Keep the number of tiny stars, sparks, mist trails, and decorative lines very low. Create clean connected shapes and practical print edges. Outside the artwork must be truly transparent.

STRICT EXCLUSIONS
No words, letters, numbers, calligraphy, pseudo-text, runes, seals, signatures, watermark, logo, people, characters, swords, dragons, animals, buildings, library interior, complete circular frame, closed badge border, rectangular background, scenery backdrop, garment mockup, product photo, existing franchise elements, recognizable copyrighted characters, or imitation of any living artist's distinctive style. Do not add a second lantern. Do not scatter random AI symbols or excessive particles.

OUTPUT
Return only the isolated artwork, front-facing and centered, with a genuine transparent background. No T-shirt mockup and no presentation frame. Use a 10:11 portrait composition intended for final production at 5000 x 5500 pixels. Preserve clean edges suitable for later transparent PNG export and upscaling.
```

## 透明背景修正提示词

如果 ChatGPT 返回棋盘格、白底、矩形底图或商品 Mockup，继续发送：

```text
Keep the approved artwork and composition, but remove the entire background and all mockup elements. Export only the isolated book, open portal, simplified mountains, and single lantern on a genuine transparent alpha background. Do not simulate transparency with a checkerboard. Do not add any text, border, rectangle, shadow plate, or new decorative symbol.
```

## 细节过载修正提示词

如果 200×200 缩略图中主体不清楚，继续发送：

```text
Simplify this design for apparel printing. Preserve only the three recognition layers: the open-book V silhouette, one tall azure portal, and one central gold lantern. Reduce the inner mountains to 3 to 5 bold shapes. Remove at least 70% of small stars, particles, mist curls, ornamental lines, and micro-details. Strengthen the outer contour while keeping the transparent background and the same limited blue-and-gold palette.
```

## 生成后的人工检查

- [ ] 只有一本打开的书、一个主传送门和一盏灯笼
- [ ] 没有文字、伪文字、符号、签名或水印
- [ ] 背景为真实 Alpha 透明，不是棋盘格图片
- [ ] 没有完整圆框、矩形底图或商品 Mockup
- [ ] 200×200 下仍能识别书、门、灯三层轮廓
- [ ] 黑色、深蓝和 Dark Heather 底色上外轮廓清楚
- [ ] 没有明显对应现有小说、游戏、动漫、影视或品牌 IP
- [ ] 保留原始生成文件，并记录工具、模型、日期和人工修改

## 文件处理边界

ChatGPT 通常不会直接生成精确的 `5000×5500 px` 成品。通过视觉 Gate 后，再执行以下独立步骤：

1. 人工清理随机装饰、书页边缘、左右山形和灯笼结构。
2. 转为真实透明 RGBA PNG。
3. 按 `10:11` 比例放大或排版到 `5000×5500 px`。
4. 写入 `150 dpi` 元数据并运行透明边界、尺寸和缩略图检查。
5. 完成反向图片搜索与最终 IP 复核后，才能进入商品配置。
