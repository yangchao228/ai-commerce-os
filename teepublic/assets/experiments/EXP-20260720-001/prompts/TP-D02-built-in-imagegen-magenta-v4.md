# TP-D02 built-in imagegen 洋红底提示词 v4

## 用途

- 设计：`TP-D02 Celestial Realm Reading Society`
- 工具路径：Codex built-in `image_gen`
- 透明策略：先生成纯洋红底，再用本地 helper 转为 Alpha
- 状态：已执行；首个候选未通过视觉 Gate，后续编辑和重新生成因图像服务网络错误未完成

## 首次生成提示词

```text
Use case: stylized-concept
Asset type: original TeePublic front-placement T-shirt artwork; project-bound production candidate for TP-D02
Primary request: Create one original fantasy-reader apparel graphic for the approved concept "Celestial Realm Reading Society". An antique open book forms a strong V-shaped base. From the center of the pages rises one tall celestial portal made from controlled electric-azure and ice-blue shapes. The portal is an open pointed arch, never a complete circle or closed badge. Inside the portal are exactly 3 to 5 simplified layered mountain silhouettes from an imagined celestial realm. Exactly one small antique-gold lantern floats at the visual center of the entrance and is the only dominant gold focal point.
Scene/backdrop: one perfectly flat solid #FF00FF chroma-key field for local background removal. The background must be uniform edge-to-edge with no texture, gradient, shadow, reflection, vignette, glow spill, floor plane, checkerboard, or lighting variation. Do not use #FF00FF anywhere in the artwork.
Style/medium: premium original xianxia-inspired fantasy-reader apparel illustration; refined hand-painted and vector hybrid finish; bold connected opaque shapes; crisp print-safe contours; limited palette of Midnight Navy, Electric Azure, Ice Blue, and Antique Gold.
Composition/framing: portrait 10:11 silhouette, front-facing and vertically centered; wider at the open book and narrower toward the portal top; visible artwork fills about 84% to 88% of the canvas with generous clean margin; strong readable silhouette at 200x200.
Garment compatibility: readable on Black, Navy, Dark Heather, and White. Add a restrained ice-blue or antique-gold separation edge around the dark navy book for dark garments. Add a restrained midnight-navy contour around the brightest portal shapes for white garments. Avoid a heavy sticker border.
Print construction: all visible subject shapes opaque. Opaque RGB color changes inside solid shapes are allowed. No broad translucent glow, transparent shadows, haze, feathered opacity, fade effects, drop shadows, low-opacity overlays, hairlines, isolated micro-particles, or tiny detached islands.
Simplification: 3 to 5 bold mountain layers. Each side of the portal uses a small number of thick connected light shapes, not dense flame filigree. At most two simple star points. The book has simple antique-gold edge accents only, with no symbols or ornaments on the cover or spine.
Constraints: exactly one open book, one main pointed portal, one central lantern. No text, letters, numbers, pseudo-text, calligraphy, runes, seals, signatures, watermark, logo, people, characters, swords, dragons, animals, buildings, library interior, complete circular frame, closed badge, rectangular scenery panel, garment mockup, product photo, franchise element, recognizable copyrighted character, or imitation of a living artist. No second lantern. No random symbols. No checkerboard. Return only the isolated centered artwork on the perfectly flat #FF00FF field.
Internal self-check before returning: silently verify object counts, pointed open portal, 3-5 mountains, no excluded elements, at most two stars, strong 200px readability, dark/light garment separation, opaque construction, safe margins, uniform #FF00FF background. If any item fails, correct or regenerate internally and return only the first passing candidate.
```

## 下一次重试的单一修正

重新生成时只收紧两项：

1. 门框每侧最多 3 条粗、连续、平滑的蓝色带，不允许火焰卷须和分叉。
2. 门内只保留 2 颗清晰四角星，删除全部微小星点、云雾和粒子。

内置编辑端点连续两次返回网络错误；按相同约束重新生成也返回网络错误。未获得新文件，不得把失败响应记为候选版本。
