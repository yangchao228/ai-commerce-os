# TP-D03 方向 A 无文字视觉组件提示词 v1

> 执行结果：`REJECT_LAYOUT`。月、笔尖、灯笼、星点数量和 200px 主轮廓通过，但主体与卷草占满中轴，没有为三行最终文字保留三块清楚的横向区域。下一轮使用 [`TP-D03-chatgpt-manual-v2-layout-repair.md`](TP-D03-chatgpt-manual-v2-layout-repair.md)。

## 状态与用途

- 设计编号：`TP-D03`
- 方向：`A — Celestial Scribe Stack`
- 状态：Frozen；用户于 2026-07-22 确认机会 Go 与方向 A
- 用途：供用户在 ChatGPT 中手工生成月相、原创笔尖、灯笼和有限星轨组成的无文字视觉组件，随后返回 Codex 做 QA
- 生成边界：本文件不生成最终文字，不构成发布批准

## 使用方式

1. 在 ChatGPT 新对话中上传下面列出的两张自有原创参考图，并明确标为 `Image 1`、`Image 2`。
2. 完整粘贴“可直接执行的完整提示词”，不要让 ChatGPT 自行缩写。
3. 下载 ChatGPT 返回的原始 PNG，不截图、不压缩、不自行抠图。
4. 建议保存为：`teepublic/assets/products/tp-d03-chatgpt-manual-v1.png`。
5. 将原始 PNG 交给 Codex 做视觉、背景、Alpha、200px 和系列一致性 QA。
6. QA 前不要上传 TeePublic，也不要自行加入最终英文。

## 输入图片

- Image 1：`teepublic/assets/products/first-order/celestial-cultivation-transparent-v1.png`，自有 TP-D01 原创作品，只作为系列风格参考
- Image 2：`teepublic/assets/products/tp-d02-celestial-realm-teepublic-6000x6600-150dpi-v1.png`，自有 TP-D02 原创作品，只作为系列风格参考

不得编辑、描摹或复制两张参考图的构图、宝剑、书门、仙山或具体装饰。只提取蓝金夜色、发光层级、细线节奏、受控星点和精致服装印花质感。

## 可直接执行的完整提示词

```text
Use case: stylized-concept
Asset type: original POD apparel artwork visual components for a text-led T-shirt design

REFERENCE ROLE
Image 1 and Image 2 are my own original apparel designs and are STYLE REFERENCES ONLY. Do not edit, trace, reproduce, or remix their compositions. Preserve only the collection language: midnight navy, royal blue, electric azure, ice-blue highlights, antique gold, elegant thin-to-medium celestial linework, controlled luminous energy, deliberate star geometry, dark negative space, and a premium intricate apparel-art finish.

PRIMARY REQUEST
Create the original non-text visual component set for “Celestial Scribe Stack,” a vertical fantasy-writer identity design. The final words will be typeset later with a separately licensed font. Generate no text of any kind.

COMPOSITION
- Use a vertical 10:11 portrait composition with generous outer padding.
- Build one coherent centered ornamental spine, not a collection of disconnected icons.
- At the top, place exactly one slim electric-blue crescent moon, open enough to remain legible at thumbnail size.
- At the center, place exactly one original antique-gold fountain-pen nib as the strongest symbol. It must be front-facing, vertically aligned, elegant, and clearly a writing nib.
- At the bottom, suspend exactly one small antique-gold lantern with a restrained warm ice-white core.
- Connect the moon, nib, and lantern with a few deliberate blue-and-gold celestial lines and 6–8 intentional star points.
- Preserve three broad horizontal negative-space bands for later typography: one upper band, one middle band, and one lower band. Decorations may frame these bands but must not cross through their central reading areas.
- Keep the silhouette compact, balanced, and readable at 200 × 200 pixels.

STYLE AND PRINT BEHAVIOR
- Match the collection’s luminous blue-and-gold celestial atmosphere, fine-line rhythm, controlled symmetry, and premium finish.
- Use mostly opaque, crisp shapes with a small amount of tightly contained glow inside the artwork.
- Keep every thin line connected to the main structure; remove isolated particles and hairline debris.
- Maintain strong separation on Black, Navy, Dark Heather, and White garments without a thick sticker outline.
- The result should feel like an original fantasy writers’ guild ornament, not a generic school crest, stock vector, or premade badge template.

STRICT EXCLUSIONS
- No words, letters, numbers, calligraphy, pseudo-text, runes, seals, signatures, watermark, or logo.
- No shield, circular badge, rectangular stamp, academy crest, coat of arms, laurel wreath, ribbon banner, or year.
- No feather quill; use one fountain-pen nib only.
- No sword, open book, doorway, portal, mountains, dragon, animal, person, building, compass, astrolabe, complete circle, franchise element, recognizable copyrighted character, or imitation of a living artist’s distinctive style.
- No random AI symbols, scattered particle noise, broad transparent fog, garment mockup, T-shirt photo, hanger, product scene, presentation frame, or rectangular background panel.
- Never draw or simulate a gray-and-white transparency checkerboard.

BACKGROUND FOR LOCAL ALPHA REMOVAL
- Render the artwork on one perfectly flat solid #FF00FF chroma-key background across the entire canvas.
- The background must contain no gradient, texture, lighting variation, shadow, reflection, vignette, glow spill, floor plane, or color noise.
- Do not use #FF00FF anywhere inside the artwork.
- Keep all visible glow tightly contained inside opaque component boundaries so the chroma-key edge can be removed cleanly.

SILENT SELF-CHECK BEFORE RETURNING
Inspect the candidate against every item below. If any item fails, revise or regenerate internally before responding.

1. It belongs beside Images 1 and 2 through palette, luminosity, line rhythm, celestial detail, and premium apparel finish, while copying none of their compositions or main subjects.
2. It contains exactly one blue crescent, one gold fountain-pen nib, one small gold lantern, and only 6–8 deliberate star points.
3. Three broad horizontal negative-space bands remain clear for later typesetting.
4. There is no text, pseudo-text, shield, badge, stamp, sword, book, portal, mountain, dragon, person, logo, random symbol, or isolated debris.
5. The main silhouette remains readable at 200 × 200 pixels.
6. The background is one uniform #FF00FF field with no visual variation, and #FF00FF does not occur inside the artwork.

Return only the single strongest candidate. Do not claim verified Alpha, DPI, ICC, pixel dimensions, font licensing, or print readiness; those are checked after download.
```

## 下载后的 Gate

1. 视觉检查：系列一致性、对象数量、三段留白、无伪文字、200px 主轮廓。
2. 技术检查：背景颜色分布、Alpha、透明角、边缘、ICC、尺寸和主体边界。
3. 视觉组件通过后再选择字体；字体名称、版本、许可证文件和来源必须可追溯。
4. 完整短语必须作为整体排版，不让 `SCRIBE` 脱离上下文成为单独品牌字标。
5. 未通过字体、原创性、反向图片、深浅底色和商品 Mockup Gate 前不得上传 TeePublic。
