# TP-D02 ChatGPT 初稿 v1 返修提示词

## 使用说明

把本轮生成图作为附件上传到原 ChatGPT 对话，再发送下面整段。此提示词只修复 QA 缺陷，不改变已批准的机会、方向和实验阈值。

```text
Edit the attached image while preserving its approved core concept, centered 10:11 composition, blue-and-gold palette, open book, celestial portal, simplified mountain realm, and exactly one central gold lantern.

MANDATORY TRANSPARENCY FIX
Completely remove the gray-and-white checkerboard and every background pixel outside the artwork. Return a genuine RGBA image with a real transparent alpha background. Do not draw, simulate, or bake a checkerboard pattern. Do not replace it with white, gray, black, a rectangle, a vignette, a scenery background, or a product mockup. Preserve the dark-blue portal interior and mountains only inside the portal silhouette.

CONTROLLED SIMPLIFICATION
Reduce the small flame branches and ornamental curls around the portal by about 40%. Keep a bold, connected, vertically readable azure arch with clean print edges. Simplify the mountains to 3 to 5 strong layered silhouettes. Keep no more than two simple star points in the upper portal area. Remove micro-particles, random glyphs, runes, pseudo-text, and decorative symbols.

BOOK CLEANUP
Preserve the open-book V silhouette and natural page edges. Remove the flower-like or star-like ornaments from the book cover and center spine. Replace them with restrained, simple antique-gold border accents only. Add a subtle ice-blue or antique-gold separation edge around the dark navy book cover so it remains visible on black, navy, and dark-heather garments.

STRICT CONTENT RULES
Keep exactly one lantern. Add no words, letters, numbers, calligraphy, signature, watermark, logo, person, sword, dragon, animal, building, complete circular frame, recognizable copyrighted character, franchise element, or imitation of a living artist's distinctive style.

OUTPUT
Return only the isolated revised artwork, front-facing and centered, on a genuine transparent alpha background. No T-shirt mockup and no presentation frame. Preserve the 10:11 portrait ratio and leave safe transparent margin around the outer silhouette. Do not claim a specific pixel size if the generator cannot provide it; retain the highest available source resolution for later production upscaling.
```

## 返回前自查要求

```text
Before returning the image, verify that the corner pixels are truly transparent, the checkerboard is not part of the image, the design contains one book, one portal and one lantern, and there is no text or random symbol.
```
