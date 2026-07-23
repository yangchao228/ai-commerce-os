# TP-D02 ChatGPT 手动生图提示词 v6｜系列风格锚点版

> 执行结果：系列一致性与 200px 主轮廓通过；洋红背景不均匀，去色后仍有残边。当前进入 [`TP-D02-chatgpt-background-repair-v7.md`](TP-D02-chatgpt-background-repair-v7.md) 背景返修，不重新生成主体。

## 使用方式

1. 在 ChatGPT 新对话中上传第一款原创设计：
   `teepublic/assets/products/first-order/celestial-cultivation-transparent-v1.png`
2. 将上传图片明确作为 `Image 1`，再完整粘贴下面的提示词。
3. 不上传 `02.png`、棋盘格失败稿或 Codex 自动生成的 Reject 稿。
4. 下载 ChatGPT 返回的原始 PNG，不截图、不压缩、不二次抠图。
5. 建议保存为：
   `teepublic/assets/products/tp-d02-chatgpt-manual-v6.png`
6. 暂不上传 TeePublic；先交给 Codex 做系列一致性、视觉、Alpha 和印刷 QA。

## 可直接复制的完整提示词

```text
Create the second original apparel artwork in the same visual collection as Image 1.

REFERENCE ROLE
Image 1 is my own original first design and is a STYLE REFERENCE ONLY. Do not edit it, trace it, reproduce its composition, or reuse its central sword and circular celestial frame. Extract and preserve the collection’s visual DNA: luminous blue-and-gold celestial energy, elegant fine linework, layered fantasy depth, controlled ornamental geometry, flowing motion, and a premium intricate finish.

SERIES CONTINUITY — HIGHEST PRIORITY
The new artwork must look unmistakably like a companion piece to Image 1 when displayed side by side.

Preserve these qualities from Image 1:
- Midnight navy, royal blue, electric azure, ice white, and antique gold palette.
- Luminous blue-white mountain depth with bright focal highlights.
- Elegant thin-to-medium gold celestial lines and precise ornamental accents.
- Flowing blue energy ribbons with tapered, calligraphic movement.
- Dense but ordered secondary detail, with a strong readable central silhouette.
- Refined xianxia-inspired cosmic atmosphere and premium apparel-art finish.
- A balance of delicate linework, glowing energy, dark negative space, and crisp transparent outer edges.

Avoid these visual directions:
- Flat clip-art.
- Children’s-book illustration.
- Thick stained-glass or Gothic-window framing.
- Heavy uniform outlines around every shape.
- Simplified corporate vector icons.
- A static architectural doorway.
- A large solid dark rectangle behind the scenery.

NEW CONCEPT — CELESTIAL REALM READING SOCIETY
Create a new composition built around reading as a portal into another realm:
- Exactly one antique open book forms a strong V-shaped base at the bottom.
- From the center of the pages rises one tall, open, celestial portal made from flowing blue-white energy ribbons and restrained gold celestial linework.
- The portal must feel like moving spiritual energy, not a stone arch, church window, stained-glass frame, or rigid building.
- Inside the portal, show layered luminous celestial mountains with the same depth, blue tonal range, and ethereal atmosphere as Image 1.
- Exactly one small antique-gold lantern floats at the visual center of the entrance.
- The lantern is the main warm focal point and replaces the sword as the central symbolic object.
- Add a restrained set of deliberate gold-and-white stars and celestial points. Arrange them as meaningful visual rhythm or geometry; do not scatter random particle noise.

COMPOSITION DIFFERENCE FROM IMAGE 1
- Use a vertical 10:11 portrait silhouette.
- Keep the open book clearly visible as the wide base.
- Let the portal rise upward in an open pointed or flame-like shape.
- Do not create a complete circle, closed badge, round mandala, compass, astrolabe, or circular border.
- Do not reuse the sword, side medallions, four-direction compass points, or the original radial layout.
- The new composition should be visibly different while the rendering language remains part of the same series.

DETAIL AND PRINT BALANCE
- Preserve the sophisticated detail density of Image 1, especially in energy ribbons, gold linework, mountain lighting, and celestial ornament.
- Keep the primary shapes readable at 200 × 200 pixels: open book, rising portal, mountains, and central lantern.
- Secondary detail may be delicate, but it must remain organized and connected to the main composition.
- Avoid isolated hairline fragments, meaningless micro-symbols, muddy haze, accidental pseudo-text, and disconnected AI debris.
- Use opaque visible colors. Small anti-aliased edge transparency is acceptable, but avoid broad semi-transparent fog and fade-to-transparent shadows.
- Ensure the design remains readable on Black, Navy, Dark Heather, and White garments without adding a heavy sticker outline.

STRICT EXCLUSIONS
- No words, letters, numbers, calligraphy, pseudo-text, runes, seals, signatures, watermark, or logo.
- No people, characters, swords, dragons, animals, buildings, library interior, franchise elements, recognizable copyrighted characters, or imitation of a living artist’s distinctive style.
- No garment mockup, T-shirt photo, hanger, product scene, presentation frame, or rectangular background panel.
- Never draw or simulate a gray-and-white transparency checkerboard.

BACKGROUND / ALPHA
- Preferred output: a real PNG with native transparent Alpha outside the artwork.
- If native Alpha is unavailable, use one perfectly flat solid #FF00FF background across the entire canvas.
- The fallback background must contain no gradient, texture, lighting variation, shadow, reflection, vignette, glow spill, or color noise.
- Do not use #FF00FF inside the artwork.

SILENT SELF-CHECK BEFORE RETURNING
Inspect the final candidate against every item below. If any item fails, revise or regenerate internally before responding.

1. When placed beside Image 1, the palette, luminosity, line rhythm, detail density, energy movement, and premium finish clearly belong to the same collection.
2. The image does not look like flat clip-art, a Gothic window, stained glass, a children’s illustration, or a corporate vector icon.
3. The composition contains one open book, one rising energy portal, layered celestial mountains, and one central gold lantern.
4. The portal is made from flowing energy and celestial linework, with no stone architecture and no closed circular frame.
5. The sword, radial compass layout, side medallions, and complete circular composition from Image 1 are not reused.
6. The open book, portal, mountains, and lantern remain recognizable at 200 × 200 pixels.
7. Decorative stars and celestial lines are deliberate and ordered, with no random particle noise, pseudo-text, or AI debris.
8. There are no excluded characters, weapons, animals, buildings, logos, mockups, copyrighted elements, or checkerboard pixels.
9. The outside is native transparent Alpha or one strictly uniform #FF00FF field.
10. The final result feels like a genuine second design in the same series, with a new reading-portal concept rather than a simplified replacement style.

Return only the first image that passes all ten checks.

After the image, report only these three lines:
SERIES_CHECK: PASS
VISUAL_CHECK: PASS
ALPHA_MODE: NATIVE or FALLBACK_MAGENTA
```

## 返回后不要自行处理

- 不要在 ChatGPT 中继续放大、抠图或转换格式。
- 不要用截图软件保存。
- 不要先上传 TeePublic。
- 保留原始下载文件和生成对话，由本地 QA 判断是否进入母版生产。
