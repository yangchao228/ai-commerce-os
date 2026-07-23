# TP-D02 ChatGPT 背景返修提示词 v7

> 执行结果：Reject。返回文件宽度改变，背景含 277 种绿色且精确 `#00FF00` 占比为 0；标准去绿后主体大面积丢失。停止继续更换色键背景，等待用户选择原生透明 CLI 或人工蒙版路径。

## 使用方式

1. 在 ChatGPT 新对话上传：
   `teepublic/assets/products/tp-d02-chatgpt-manual-v6.png`
2. 将图片标记为 `Image 1: edit target`。
3. 完整粘贴下面的提示词。
4. 下载原始 PNG，建议保存为：
   `teepublic/assets/products/tp-d02-chatgpt-background-repair-v7.png`
5. 暂不放大、抠图或上传 TeePublic，先交给 Codex 做保真和 Alpha QA。

## 可直接复制的返修提示词

```text
Image 1 is the EDIT TARGET. Perform one background-only repair.

CHANGE ONLY THE BACKGROUND
- Replace every magenta/pink background pixel outside the artwork with one perfectly flat, uniform solid #00FF00 chroma-key field.
- The #00FF00 field must be exact and uniform edge-to-edge.
- No gradient, texture, lighting variation, color noise, shadow, reflection, vignette, glow spill, floor plane, checkerboard, or compression-like variation.

SUBJECT IS IMMUTABLE
- Preserve the complete book, mountains, lantern, blue-white energy ribbons, gold celestial lines, stars, ornaments, colors, proportions, coordinates, line widths, detail density, and canvas composition exactly as in Image 1.
- Do not redraw, repaint, simplify, sharpen, upscale, recolor, move, crop, extend, clean up, or regenerate any part of the subject.
- Preserve every fine ribbon tip and every deliberate gold line.
- Do not add or remove stars, particles, symbols, objects, or details.
- Do not change the image dimensions or aspect ratio.
- Do not use #00FF00 anywhere inside the subject.

STRICT OUTPUT
- Return the edited artwork on the exact flat #00FF00 background.
- No mockup, no presentation frame, no text, no watermark, and no checkerboard.
- If the tool cannot preserve the subject while changing only the background, do not generate a replacement image. Reply only: BACKGROUND_REPAIR_UNAVAILABLE.

SILENT SELF-CHECK BEFORE RETURNING
1. Compare the subject with Image 1 and confirm that its geometry, color, details, padding, and composition are unchanged.
2. Confirm that all former magenta background is now exact #00FF00.
3. Confirm that the four corners and the full outer border are the same exact #00FF00 value.
4. Confirm that no green spill or green pixels were added to the subject edge.
5. Confirm that the canvas dimensions and aspect ratio are unchanged.

After the image, report only:
SUBJECT_FIDELITY: PASS
BACKGROUND_UNIFORMITY: PASS
BACKGROUND_MODE: EXACT_00FF00
```
