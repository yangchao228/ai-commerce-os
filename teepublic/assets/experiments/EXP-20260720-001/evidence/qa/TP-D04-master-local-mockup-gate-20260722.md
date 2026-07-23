# TP-D04 母版本地 Mockup Gate

## 样本

- 设计：`TP-D04 Celestial Moth Apothecary`
- 母版：[`../../../../products/tp-d04-celestial-moth-apothecary-master-6000x6600-300dpi-v1.png`](../../../../products/tp-d04-celestial-moth-apothecary-master-6000x6600-300dpi-v1.png)
- 母版校验：[`../../../../products/tp-d04-celestial-moth-apothecary-master-6000x6600-300dpi-v1.validation.json`](../../../../products/tp-d04-celestial-moth-apothecary-master-6000x6600-300dpi-v1.validation.json)
- 本地 Mockup 记录：[`mockups/TP-D04-master-mockup-gate-20260722.json`](mockups/TP-D04-master-mockup-gate-20260722.json)
- 日期：2026-07-22

## 结论

- 本地 T-shirt 模拟预览：Pass with limitations
- 黑色 T-shirt：Pass，建议作为默认颜色
- Navy T-shirt：Pass，可作为深色备选
- Dark Heather T-shirt：Pass，可保留
- White T-shirt：Conditional pass；白底分离度好于 TP-D03，但仍需在 TeePublic 官方预览中复核浅色星点和月牙边缘
- 裁切 / 位置：Pass in local simulation
- 当前决策：`LOCAL_MOCKUP_PASS_WITH_LIMITATIONS`

本地模拟图显示，TP-D04 母版在保守胸前印花区域内没有明显裁切；左右翼尖吃满宽度但未超出区域，上方月牙没有撞领口，底部药草和灯笼没有压到衣摆。黑色、Navy 和 Dark Heather 上的蓝金主体最稳；White 可读，但不建议优先设为默认颜色。

## 技术记录

| 项目 | 结果 |
|---|---|
| Mockup 类型 | 本地模拟 T-shirt 预览，不是 TeePublic 官方商品图 |
| 画布 | `1600×2000 px` |
| 保守胸前印花区 | `[425, 495, 1175, 1495]` |
| 源母版非透明 bbox | `[329, 902, 5676, 5717]` |
| Crop box | `[209, 782, 5796, 5837]` |
| 置入图案区域 | `[425, 655, 1175, 1334]` |
| 置入图案尺寸 | `[750, 679]` |
| 是否落在印花区内 | `true` |
| 顶部余量 | `160 px` |
| 底部余量 | `161 px` |
| 源母版 SHA-256 | `96afbf44e57264e97643b55a0cd7a17fed42ce0a5b20ae4a89bc8336635f6003` |

## 预览

- 总览：[`mockups/TP-D04-master-mockup-contact-sheet-20260722.png`](mockups/TP-D04-master-mockup-contact-sheet-20260722.png)
- Black：[`mockups/TP-D04-master-mockup-black-tshirt-1600x2000.png`](mockups/TP-D04-master-mockup-black-tshirt-1600x2000.png)
- Navy：[`mockups/TP-D04-master-mockup-navy-tshirt-1600x2000.png`](mockups/TP-D04-master-mockup-navy-tshirt-1600x2000.png)
- Dark Heather：[`mockups/TP-D04-master-mockup-dark-heather-tshirt-1600x2000.png`](mockups/TP-D04-master-mockup-dark-heather-tshirt-1600x2000.png)
- White：[`mockups/TP-D04-master-mockup-white-tshirt-1600x2000.png`](mockups/TP-D04-master-mockup-white-tshirt-1600x2000.png)
- 放置诊断：[`mockups/TP-D04-master-mockup-placement-diagnostic-1600x2000.png`](mockups/TP-D04-master-mockup-placement-diagnostic-1600x2000.png)

## 限制

- 这不是 TeePublic 官方 mockup，只能作为本地预审。
- 源图来自 `1196×1315 px` ChatGPT 图片放大，低源分辨率警告仍然存在。
- ChatGPT 源图背景不是严格纯 `#FF00FF`；本地 Alpha 预览通过，但官方预览仍需检查残边。
- 公开相似表达初筛未替代上传式 Google Lens / TinEye 真反向图片搜索。

## 下一步

1. 用户手工完成 Google Lens / TinEye 上传式真反向图片复查。
2. 建立 TP-D04 上架资料，标题和标签避免 `skull`、`sacred geometry`、`tarot`、`alchemy symbols`、`crystal` 等拥挤或高风险相邻词。
3. TeePublic 上传后检查官方 Black / Navy / Dark Heather / White 预览，默认颜色建议 Black 或 Navy。
