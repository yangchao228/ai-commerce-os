# TP-D03 v3 本地 Alpha v2 QA

## 样本

- 设计：`TP-D03 Celestial Scribe Guild`
- 源图：[`../../../../products/tp-d03-v3.png`](../../../../products/tp-d03-v3.png)
- Alpha 试验图：[`../../../../products/tp-d03-v3-local-alpha-v2.png`](../../../../products/tp-d03-v3-local-alpha-v2.png)
- Alpha 校验：[`../../../../products/tp-d03-v3-local-alpha-v2.validation.json`](../../../../products/tp-d03-v3-local-alpha-v2.validation.json)
- 母版：[`../../../../products/tp-d03-v3-local-alpha-master-6000x6600-300dpi-v1.png`](../../../../products/tp-d03-v3-local-alpha-master-6000x6600-300dpi-v1.png)
- 母版校验：[`../../../../products/tp-d03-v3-local-alpha-master-6000x6600-300dpi-v1.validation.json`](../../../../products/tp-d03-v3-local-alpha-master-6000x6600-300dpi-v1.validation.json)
- 日期：2026-07-22

## 结论

- 本地去底：Pass with warning
- 透明角：Pass
- 深色底预览：Pass
- 浅色底预览：Pass
- 200px 预览：Pass
- 母版技术属性：Pass
- 源细节：Pass with low-source-resolution warning
- 最终发布：Published by user on 2026-07-22; public page HTTP 200
- 当前决策：`LOCAL_ALPHA_PASS_MASTER_TECHNICAL_WITH_WARNINGS`

本地可以处理 v3 的烘焙棋盘格背景。v2 本地 Alpha 采用“边界连通低饱和背景分割 + 大块内部棋盘格组件删除”，没有全局删除白色，因此保住了字面白色和冰蓝高光。

当前文件可作为 TP-D03 的本地透明源和母版试验；它仍来自 `1196×1315 px` 的低分辨率 ChatGPT 输出，放大到 `6000×6600 px` 时不会增加真实细节。用户已确认验证期接受 AI 字形，并于 2026-07-22 手工发布。公开 Black T-shirt 商品图通过裁切复核；用户反馈上传式真反向图片复查无问题；Navy / Dark Heather / White 官方预览未在 Codex 侧单独保存。

## 技术检查

| 文件 | 结果 | 判定 |
|---|---|---|
| `tp-d03-v3-local-alpha-v2.png` | `1196×1315 / RGBA / 300 dpi / sRGB ICC` | Pass source trial |
| `tp-d03-v3-local-alpha-master-6000x6600-300dpi-v1.png` | `6000×6600 / RGBA / 300 dpi / sRGB ICC` | Pass master technical |
| 透明角 | 四角 Alpha 均为 `0` | Pass |
| Alpha 主体边界 | `[113, 40, 1106, 1290]` | Pass |
| 母版主体边界 | `[555, 190, 5560, 6484]` | Pass |
| 母版缩放倍率 | `5.016722×` | Warning |

## 背景清理记录

- v1 本地 Alpha 只移除了边界连通棋盘格，但顶部字组后方仍残留内部棋盘格。
- v2 在 v1 基础上额外移除两个大块低饱和内部棋盘格组件：
  - `[438, 256, 610, 316]`，面积 `5293`
  - `[610, 256, 781, 311]`，面积 `5039`
- 未全局删除白色或浅蓝高光，避免损伤字面。

## 预览

- 200px：[`previews/TP-D03-v3-local-alpha-v2-200.png`](previews/TP-D03-v3-local-alpha-v2-200.png)
- 黑底：[`previews/TP-D03-v3-local-alpha-v2-black-1000x1100.jpg`](previews/TP-D03-v3-local-alpha-v2-black-1000x1100.jpg)
- Navy 底：[`previews/TP-D03-v3-local-alpha-v2-navy-1000x1100.jpg`](previews/TP-D03-v3-local-alpha-v2-navy-1000x1100.jpg)
- 白底：[`previews/TP-D03-v3-local-alpha-v2-white-1000x1100.jpg`](previews/TP-D03-v3-local-alpha-v2-white-1000x1100.jpg)
- 母版 200px：[`previews/TP-D03-v3-local-alpha-master-v1-200.png`](previews/TP-D03-v3-local-alpha-master-v1-200.png)
- 母版黑底：[`previews/TP-D03-v3-local-alpha-master-v1-black-1000x1100.jpg`](previews/TP-D03-v3-local-alpha-master-v1-black-1000x1100.jpg)

## 仍需注意

- 模型生成字形不可追溯到具体字体许可证；如果严格执行字体许可 Gate，应把 v3 作为方向稿并用授权字体重排。
- 用户已选择把 v3 字形作为 AI 生成图案的一部分用于验证期，接受记录见 [`TP-D03-ai-lettering-acceptance-20260722.md`](TP-D03-ai-lettering-acceptance-20260722.md)。
- 当前已完成公开相似表达初筛、本地模拟 Mockup Gate 和公开 Black T-shirt 商品图复核。Mockup Gate 详见 [`TP-D03-v3-master-local-mockup-gate-20260722.md`](TP-D03-v3-master-local-mockup-gate-20260722.md)，相似表达初筛详见 [`../ip/2026-07-22-tp-d03-public-similarity-screening.md`](../ip/2026-07-22-tp-d03-public-similarity-screening.md)，发布证据详见 [`TP-D03-publish-gate-2026-07-22.md`](TP-D03-publish-gate-2026-07-22.md)。

## 下一步

1. 观察公开商品页、账户分类、搜索资格和真实需求信号。
2. 后续如发现 Navy / Dark Heather / White 边界弱或裁切问题，再回到 TeePublic 关闭对应颜色。
3. 继续观察 TP-D03 公开页、账户分类、搜索资格和真实需求信号。
