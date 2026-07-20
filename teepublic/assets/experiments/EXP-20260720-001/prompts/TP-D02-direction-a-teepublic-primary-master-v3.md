# TP-D02 方向 A：TeePublic 优先的可复用母版生图提示词 v3

## 使用状态

- 设计编号：`TP-D02`
- 机会编号：`TP-O01`
- 方向：`A — Open Book Portal Crest`
- 当前默认平台：TeePublic / 标准 T-Shirt 正面独立图案
- 未来复用边界：保留改造到 Printful、CJdropshipping 标准正面图案的可能，但本轮不执行其 SKU Gate
- 不适用：满版印花、刺绣、内领标、手机壳、杯子、海报和其他产品模板图
- 当前状态：Active
- 母版 Profile：[`../../../../../knowledge/platforms/pod-placement-artwork-cross-platform-spec-2026-07.md`](../../../../../knowledge/platforms/pod-placement-artwork-cross-platform-spec-2026-07.md)
- 版本原因：在 v2 单轮自检基础上，以 TeePublic 上传和商品表现为当前 Gate，同时保留 300 dpi 母版、非透明边界、深浅底色和未来跨平台复用约束

## 可直接复制的完整提示词

```text
Create one original TeePublic-first placement artwork for a fantasy book-lover apparel brand. TeePublic standard front-print T-shirts are the current release target and the only active platform gate in this experiment. Preserve a high-quality reusable source that may later be adapted for Printful or CJdropshipping, but do not change the approved TeePublic buyer, composition, or visual priorities for those inactive channels. Follow the generation, internal self-review, and correction workflow below. Do not show any failed intermediate image.

APPROVED CONCEPT
An antique open book forms a strong V-shaped base. From the center of the pages rises one tall celestial portal made from controlled electric-azure and ice-blue shapes. The portal is an open pointed arch, never a complete circular badge. Inside the portal are 3 to 5 simplified layered mountain silhouettes from an imagined celestial realm. Exactly one small antique-gold lantern floats at the visual center of the entrance and is the only dominant gold focal point.

If a previous draft is attached, preserve only its approved central relationship between the open book, tall blue portal, layered mountains, and single lantern. Rebuild the artwork cleanly. Do not copy checkerboard pixels, random book ornaments, excessive flame branches, or semi-transparent glow effects from the reference.

TEEPUBLIC-FIRST REUSABLE VISUAL LANGUAGE
Premium fantasy-reader apparel placement graphic, original xianxia-inspired cosmic atmosphere, refined hand-painted and vector hybrid finish, bold connected shapes, crisp print-safe contours, and a limited palette of Midnight Navy, Electric Azure, Ice Blue, and Antique Gold. Keep the composition vertically centered, wider at the book and narrower toward the portal top. Use a 10:11 portrait composition. The intended production master is 6000 x 6600 pixels at 300 DPI, with the visible nontransparent artwork occupying about 84% to 88% of the canvas and at least 5000 x 5500 pixels after post-processing.

The generated image does not need to prove these exact binary dimensions. Preserve the highest available source resolution, clear outer edges, and sufficient safe margin so a local production step can build the exact master later.

LIGHT AND DARK GARMENT COMPATIBILITY
The artwork must remain readable on Black, Navy, Dark Heather, and White garments. Use a restrained bright ice-blue or antique-gold separation edge around the dark navy book for dark garments. Use a restrained midnight-navy outer contour around the brightest portal shapes so they do not disappear on white garments. Avoid a heavy sticker-like border.

OPAQUE PRINT CONSTRUCTION
Use opaque color shapes for all visible subject matter. Color gradients may exist only as opaque RGB color changes inside solid shapes. Do not use broad semi-transparent glows, transparent shadows, drop shadows, haze, feathered opacity, fade-to-transparent effects, or low-opacity overlays. Alpha is reserved for the outside background and normal anti-aliased edge pixels. Avoid hairlines, isolated micro-particles, tiny detached islands, and details that depend on transparency to remain visible.

SIMPLIFICATION RULES
Use 3 to 5 bold mountain layers. Build each side of the portal from a small number of thick, connected light shapes; avoid dense flame filigree and tiny splinters. Keep no more than two simple star points. Use simple antique-gold edge accents on the book with no flower, star, rune, seal, emblem, or ornamental symbol on the cover or spine. The book, portal, and lantern must remain immediately recognizable at 200 x 200 pixels.

STRICT EXCLUSIONS
No words, letters, numbers, calligraphy, pseudo-text, runes, seals, signatures, watermark, logo, people, characters, swords, dragons, animals, buildings, library interior, complete circular frame, closed badge border, rectangular scenery background, garment mockup, product photo, franchise element, recognizable copyrighted character, or imitation of any living artist's distinctive style. Do not add a second lantern. Do not scatter particles or random AI symbols.

TRANSPARENCY CONTRACT
Return a real PNG with native transparent Alpha outside the artwork. Transparency is file data, not a visible pattern. Never draw or simulate a gray-and-white checkerboard. Never replace transparency with white, gray, black, a rectangle, a vignette, or a mockup.

If the image tool cannot produce native Alpha, use one perfectly flat solid #FF00FF fallback background with no texture, gradient, shadow, reflection, glow spill, or color contamination. In that case, write ALPHA_MODE: FALLBACK_MAGENTA in the chat response outside the image. Never fake transparency with a checkerboard.

INTERNAL SELF-REVIEW — REQUIRED BEFORE RETURNING
After generating a candidate, inspect it silently against every item below:
1. Exactly one open book, one main pointed portal, and one central lantern are present.
2. The portal is not a complete circle, badge, rectangle, or full scenery panel.
3. The mountains use only 3 to 5 readable layers.
4. There is no text, pseudo-text, rune, seal, signature, watermark, logo, emblem, or random symbol.
5. There are no characters, swords, dragons, animals, buildings, mockups, or franchise elements.
6. There are no more than two star points and no dense particles, hairlines, or detached micro-details.
7. The book, portal, and lantern remain recognizable at 200 x 200 pixels.
8. The navy book is separated from Black and Navy garments without a heavy border.
9. The bright portal is separated from White garments without losing its blue silhouette.
10. All visible subject shapes are opaque; there is no broad semi-transparent glow, fade, haze, or drop shadow.
11. The composition keeps a 10:11 portrait silhouette, fills roughly 84% to 88% of the canvas, and leaves safe margin.
12. The outside background is native Alpha, or the declared fallback is one flat #FF00FF field; there is no checkerboard.
13. The design is optimized for TeePublic as an isolated front-placement graphic, not a full-bleed or all-over-print layout; its source remains clean enough for future platform-specific adaptation.

If any visual or content item fails, revise or regenerate the candidate internally and repeat the full checklist. Return only the first candidate that passes every visual and content item. Do not ask the user to send a separate repair prompt for an obvious checklist failure.

OUTPUT CONTRACT
Return only the final isolated artwork, front-facing and centered, without a garment mockup or presentation frame. Preserve the highest available source resolution and 10:11 composition for later construction of a 6000 x 6600 pixel, 300 DPI, RGBA sRGB master. In the chat response outside the image, report only:
VISUAL_CHECK: PASS
ALPHA_MODE: NATIVE or FALLBACK_MAGENTA
MASTER_SCOPE: TEEPUBLIC_PRIMARY_REUSABLE_PLACEMENT_ART

Do not claim an exact pixel size, DPI, ICC profile, nontransparent bounding box, or verified Alpha metadata unless the tool can actually inspect the exported file. Those binary properties will be validated after download.
```

## 下载后的生产 Gate

1. 检查 Alpha、透明角、棋盘格、ICC 和源图尺寸。
2. 清理半透明辉光、随机符号、细线和孤立像素。
3. 建立 `6000×6600 px / 300 dpi / RGBA / sRGB` 母版。
4. 确认非透明主体边界至少 `5000×5500 px`。
5. 检查 Black、Navy、Dark Heather、White 和 200px 预览。
6. 当前只生成并校验 TeePublic 发布文件，完成商品位置、裁切和默认颜色 Gate。
7. Printful、CJdropshipping 只保留未来复用入口；选择具体 SKU 并单独启用对应业务流程后，才生成其派生文件。
