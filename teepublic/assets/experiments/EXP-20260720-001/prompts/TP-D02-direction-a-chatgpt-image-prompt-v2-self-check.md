# TP-D02 方向 A：ChatGPT 生图提示词 v2（单轮自检版）

## 使用状态

- 设计编号：`TP-D02`
- 机会编号：`TP-O01`
- 方向：`A — Open Book Portal Crest`
- 版本原因：v1 虽满足核心构图，但生成了烘焙棋盘格、过密门框和无语义装饰
- 当前状态：Superseded by TeePublic-primary v3；v1、v2 均保留为实验过程证据
- 使用方式：可从零生成；也可附上 v1 图片，只保留其构图关系，不复制背景像素

## 可直接复制的完整提示词

```text
Create one original, print-ready apparel illustration for a fantasy book-lover brand. Follow the generation, self-review, and correction workflow below. Do not show any failed intermediate image.

APPROVED CONCEPT
An antique open book forms a strong V-shaped base. From the center of the pages rises one tall celestial portal made from controlled electric-azure and ice-blue light. The portal is an open pointed arch, never a complete circular badge. Inside the portal are 3 to 5 simplified layered mountain silhouettes from an imagined celestial realm. Exactly one small antique-gold lantern floats at the visual center of the entrance and is the only dominant gold focal point.

If a previous draft is attached, preserve only its approved central relationship between the open book, tall blue portal, layered mountains, and single lantern. Rebuild the background and edges; do not copy checkerboard pixels, random ornaments, or excessive flame branches from the reference.

VISUAL LANGUAGE
Premium fantasy-reader apparel graphic, original xianxia-inspired cosmic atmosphere, clean screen-print-friendly silhouette, refined hand-painted and vector hybrid finish, crisp outer contours, controlled soft gradients, and a limited palette of Midnight Navy, Electric Azure, Ice Blue, and Antique Gold. Keep the composition vertically centered, wider at the book and narrower toward the portal top. Fill about 80% of a 10:11 portrait canvas and leave safe transparent margin around the silhouette.

SIMPLIFICATION RULES
Use 3 to 5 bold mountain layers. Build each side of the portal from a small number of thick, connected light shapes; avoid dense flame filigree and tiny splinters. Keep no more than two simple star points. Use simple antique-gold edge accents on the book with no flower, star, rune, seal, emblem, or ornamental symbol on the cover or spine. Add a restrained ice-blue or gold separation edge so the navy book remains visible on black, navy, and dark-heather garments.

STRICT EXCLUSIONS
No words, letters, numbers, calligraphy, pseudo-text, runes, seals, signatures, watermark, logo, people, characters, swords, dragons, animals, buildings, library interior, complete circular frame, closed badge border, rectangular scenery background, garment mockup, product photo, franchise element, recognizable copyrighted character, or imitation of any living artist's distinctive style. Do not add a second lantern. Do not scatter particles or random AI symbols.

TRANSPARENCY CONTRACT
Return a real PNG with native transparent Alpha outside the artwork. Transparency is file data, not a visible pattern. Never draw or simulate a gray-and-white checkerboard. Never replace transparency with white, gray, black, a rectangle, a vignette, or a mockup.

If the image tool cannot produce native Alpha, use one perfectly flat solid #FF00FF fallback background with no texture, gradient, shadow, reflection, glow spill, or color contamination. In that case, write ALPHA_MODE: FALLBACK_MAGENTA in the chat response outside the image. Never fake transparency with a checkerboard.

INTERNAL SELF-REVIEW — REQUIRED BEFORE RETURNING
After generating a candidate, inspect it silently against every item below:
1. Exactly one open book, one main portal, and one central lantern are present.
2. The portal is a pointed open arch and not a complete circle or badge.
3. The mountains use only 3 to 5 readable layers.
4. The design contains no text, pseudo-text, rune, seal, signature, watermark, logo, or random symbol.
5. There are no characters, swords, dragons, animals, buildings, mockups, or franchise elements.
6. There are no more than two star points and no dense particles or micro-details.
7. The book, portal, and lantern would remain recognizable at 200 x 200 pixels.
8. The dark navy book has enough edge separation for black and navy garments.
9. The artwork has safe margin and no rectangular or circular background plate.
10. The outside background is native Alpha, or the declared fallback is one flat #FF00FF field; there is no checkerboard.

If any visual or content item fails, revise or regenerate the candidate internally and repeat the full checklist. Return only the first candidate that passes every visual and content item. Do not ask the user to send a separate repair prompt for an obvious checklist failure.

OUTPUT CONTRACT
Return only the final isolated artwork, front-facing and centered, without a garment mockup or presentation frame. Preserve the highest available source resolution and the 10:11 portrait ratio for later production at 5000 x 5500 pixels. In the chat response outside the image, report only:
VISUAL_CHECK: PASS
ALPHA_MODE: NATIVE or FALLBACK_MAGENTA

Do not claim an exact pixel size, DPI, ICC profile, or verified Alpha metadata unless the tool can actually inspect the exported file. Those binary properties will be validated after download.
```

## 双层 Gate 边界

- 提示词自检负责：主体数量、构图、细节密度、禁止元素、视觉透明表现和可读性。
- 本地技术 Gate 负责：真实 Alpha、透明角像素、ICC、DPI、像素尺寸、放大 fidelity 和深浅底图合成。
- ChatGPT 报告 `VISUAL_CHECK: PASS` 不能替代本地文件检查。
