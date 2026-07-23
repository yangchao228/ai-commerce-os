# TP-D03 ChatGPT 手工生图提示词 v2｜三段排版留白修复

## 使用方式

1. 在 ChatGPT 新对话中上传：
   - `Image 1`：`teepublic/assets/products/tp-d03-chatgpt-manual-v1.png`，本轮构图返修参考
   - `Image 2`：`teepublic/assets/products/first-order/celestial-cultivation-transparent-v1.png`，自有系列风格参考
   - `Image 3`：`teepublic/assets/products/tp-d02-celestial-realm-teepublic-6000x6600-150dpi-v1.png`，自有系列风格参考
2. 完整粘贴下面的提示词，不让 ChatGPT 缩写。
3. 下载返回的原始 PNG，不截图、不抠图、不放大。
4. 建议保存为：`teepublic/assets/products/tp-d03-chatgpt-manual-v2-layout-repair.png`。
5. 先交给 Codex 做 QA，不上传 TeePublic，也不自行加入最终英文。

## 可直接复制的完整提示词

```text
Create a new layout-repaired version of the original apparel artwork.

REFERENCE ROLES
- Image 1 is the rejected layout reference. Preserve its blue crescent, gold fountain-pen nib, small gold lantern, blue-and-gold palette, clean rendering quality, and limited star language. Do not preserve its full-height scrollwork frame or oversized nib proportions.
- Images 2 and 3 are my own original collection references. Use them only for the collection’s Midnight Navy, Electric Azure, Ice Blue, Antique Gold, luminous celestial line rhythm, and premium apparel-art finish. Do not copy their sword, book, portal, mountains, circular frame, or composition.

PRIMARY GOAL
Rebuild “Celestial Scribe Stack” as a typography-first vertical layout. Generate no text. The final licensed words CELESTIAL / SCRIBE / GUILD will be added later, so three large empty horizontal text-safe bands must dominate the composition.

MANDATORY LAYOUT MAP
- Use a vertical 10:11 portrait canvas with generous outer padding.
- Keep exactly one slim blue crescent in the top 6%–16% of the canvas.
- Reserve text-safe band 1 across 18%–32% canvas height for CELESTIAL.
- Reserve text-safe band 2 across 36%–50% canvas height for SCRIBE.
- Place exactly one smaller gold fountain-pen nib between the second and third bands, centered near 54% canvas height. The nib must use no more than 16% of canvas height and 14% of canvas width.
- Reserve text-safe band 3 across 61%–75% canvas height for GUILD.
- Keep exactly one small gold lantern in the bottom 82%–94% of the canvas.
- Each text-safe band must leave at least 72% of total canvas width completely empty through its center. No line, star, scroll, glow, or symbol may cross that central empty area.
- The three empty bands must be visibly separate even before text is added.

ORNAMENT REDUCTION
- Remove at least 75% of Image 1’s scrollwork.
- Do not create a closed frame around the design.
- Use only a few short blue-and-gold celestial side brackets outside the text-safe bands.
- Keep 6–8 deliberate star points total, placed outside the central reading areas.
- All secondary lines must support the three-line stack and remain subordinate to the future words.

SERIES AND PRINT BEHAVIOR
- Preserve the collection’s blue, ice-blue, midnight-navy and antique-gold palette.
- Use mostly opaque, crisp connected shapes with tightly contained glow.
- Keep moon, nib and lantern recognizable at 200 × 200 pixels.
- The composition must feel like a companion to Images 2 and 3 while being clearly lighter, more typographic and less scenic.

STRICT EXCLUSIONS
- No words, letters, numbers, calligraphy, pseudo-text, runes, seals, signature, watermark, or logo.
- No shield, academy crest, closed badge, surrounding bottle shape, rectangular stamp, coat of arms, laurel wreath, ribbon banner, or full-height decorative frame.
- No sword, open book, doorway, portal, mountains, dragon, animal, person, building, compass, astrolabe, complete circle, franchise element, recognizable copyrighted character, or imitation of a living artist’s distinctive style.
- No random AI symbols, scattered particle noise, broad transparent fog, garment mockup, product scene, checkerboard, or presentation frame.

BACKGROUND
- Preferred: native transparent PNG outside the artwork.
- If native Alpha is unavailable, use one flat solid #FF00FF background across the full canvas.
- The fallback field must contain no gradient, texture, noise, shadow, reflection, vignette, glow spill, floor plane, or lighting variation.
- Do not use #FF00FF inside the artwork.

SILENT SELF-CHECK BEFORE RETURNING
If any item fails, revise or regenerate internally before returning one candidate:
1. Three distinct horizontal empty bands dominate the composition at the specified heights.
2. At least 72% of each band’s canvas width is clear through the center.
3. Exactly one crescent, one smaller fountain-pen nib, one small lantern, and only 6–8 deliberate star points are present.
4. At least 75% of Image 1’s scrollwork is gone and there is no closed surrounding frame.
5. No text, pseudo-text, prohibited motif, random symbol, or mockup is present.
6. Moon, nib and lantern remain readable at 200 × 200 pixels.
7. The background is native transparent or one uniform #FF00FF field.

Return only the single strongest candidate. Do not claim verified Alpha, dimensions, DPI, ICC, font licensing, or print readiness; Codex will inspect the downloaded file.
```
