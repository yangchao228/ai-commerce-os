# TP-D03 ChatGPT v4 纯洋红源图返修提示词

> 文件名保留历史路径；当前实际口径是纯 `#FF00FF` 生产源图，不再优先要求 ChatGPT 输出透明 PNG。

## 使用方式

1. 在 ChatGPT 中上传：
   - `Image 1`：`teepublic/assets/products/tp-d03-v3.png`，作为已通过的视觉方向参考。
2. 完整粘贴下面提示词，不让 ChatGPT 缩写。
3. 下载返回的原始 PNG，不截图、不抠图、不放大。
4. 建议保存为：`teepublic/assets/products/tp-d03-v4-flat-magenta-source.png`。
5. 先交给 Codex 做 QA，不上传 TeePublic。

## 可直接复制的完整提示词

```text
Create a clean source remake of Image 1 for POD apparel production on a flat chroma-key background.

REFERENCE ROLE
- Image 1 is the approved visual direction draft for "Celestial Scribe Guild".
- Preserve its overall composition, three-line text hierarchy, blue-gold fantasy lettering, crescent moon, fountain-pen nib, lantern, star accents, and premium magical apparel-art feeling.
- The goal is not a new concept. The goal is a cleaner production source with a flat removable chroma-key background.

EXACT TEXT TO PRESERVE
CELESTIAL
SCRIBE
GUILD

TEXT REQUIREMENTS
- Keep exactly these three words and no other text:
  CELESTIAL
  SCRIBE
  GUILD
- Keep the three stacked uppercase lines large, centered, bold, readable, and visually dominant.
- Do not misspell, deform, crop, obscure, or add any letters.
- Do not add slogans, years, signatures, seals, pseudo-text, watermarks, or logos.
- Keep the phrase as one complete visual unit; do not make SCRIBE feel like a separate standalone brand mark.

VISUAL PRESERVATION
- Preserve the design's main look from Image 1:
  - one slim blue crescent moon above the text
  - one antique-gold fountain-pen nib integrated near the center
  - one small antique-gold lantern below the text
  - dark midnight-blue internal fill behind the words
  - antique-gold outlines, ice-blue highlights, and controlled luminous energy
  - 6 to 10 deliberate star points
- Keep it as a finished-looking typography-led fantasy T-shirt graphic.
- It should remain visually close to Image 1, but cleaner and more production-ready.

BACKGROUND CONTRACT
- Use one perfectly flat solid #FF00FF background across the full canvas.
- Do not create native transparency.
- Do not draw or simulate any gray-and-white checkerboard.
- The #FF00FF field must contain no gradient, texture, noise, shadow, vignette, reflection, floor plane, glow spill, checkerboard, or lighting variation.
- Do not use #FF00FF anywhere inside the artwork.
- Keep all visible glow tightly contained inside the artwork boundaries so Codex can remove the #FF00FF field cleanly.

STRICT EXCLUSIONS
- No sword, open book, portal, doorway, mountains, dragon, animal, person, building, compass, astrolabe, franchise element, copyrighted character, or living artist imitation.
- No shield, academy crest, coat of arms, laurel wreath, ribbon banner, rectangular stamp, circular seal, or full school badge.
- No random symbols, fake runes, fake letters, extra text, watermark, logo, signature, product mockup, T-shirt photo, hanger, presentation board, or background panel.
- No broad fog, smoky haze, messy particles, or fragile hairline debris.

QUALITY SELF-CHECK BEFORE RETURNING
Before returning the image, inspect and internally revise if needed:
1. The exact text CELESTIAL / SCRIBE / GUILD is present, correctly spelled, and readable.
2. No extra text, fake text, random symbols, watermark, or logo appears.
3. The design remains close to Image 1's approved visual direction.
4. The gray-and-white checkerboard is completely gone.
5. The background is exactly one uniform #FF00FF field, not transparent and not checkerboard.
6. The crescent moon, fountain-pen nib, lantern, and main text remain readable at 200 x 200 pixels.

Return only the single strongest PNG candidate. Do not claim verified Alpha, DPI, ICC, font licensing, or print readiness; Codex will inspect and process the downloaded file.
```
