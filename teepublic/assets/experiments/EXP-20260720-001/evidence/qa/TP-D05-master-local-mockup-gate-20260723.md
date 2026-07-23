# TP-D05 母版本地 Mockup Gate

## 样本

- 设计：`TP-D05 Moonlit Astrolabe Navigator`
- 母版：[`../../../../products/tp-d05-moonlit-astrolabe-navigator-master-6000x6600-300dpi-v2.png`](../../../../products/tp-d05-moonlit-astrolabe-navigator-master-6000x6600-300dpi-v2.png)
- 母版校验：[`../../../../products/tp-d05-moonlit-astrolabe-navigator-master-6000x6600-300dpi-v2.validation.json`](../../../../products/tp-d05-moonlit-astrolabe-navigator-master-6000x6600-300dpi-v2.validation.json)
- 本地 Mockup 记录：[`mockups/TP-D05-master-mockup-gate-20260723.json`](mockups/TP-D05-master-mockup-gate-20260723.json)
- 日期：2026-07-23

## 结论

- 本地 T-shirt 模拟预览：Pass with limitations
- 黑色 T-shirt：Pass，建议作为默认颜色
- Navy T-shirt：Pass，可作为深色备选
- Dark Heather T-shirt：Pass，可保留
- White T-shirt：Conditional pass；主体可读，但顶部和外圈细粉紫装饰线在浅色底上更明显，需在 TeePublic 官方预览中复核
- 裁切 / 位置：Pass in local simulation
- 当前决策：`LOCAL_MOCKUP_PASS_WITH_LIMITATIONS`

本地模拟图显示，TP-D05 母版在保守胸前印花区域内没有裁切；圆环左右刚好吃满宽度但未越界，顶部月牙没有撞领口，底部挂坠和小灯没有压到衣摆。黑色、Navy 和 Dark Heather 上的蓝金主体最稳；White 可读但不建议优先设为默认颜色。

## 技术记录

| 项目 | 结果 |
|---|---|
| Mockup 类型 | 本地模拟 T-shirt 预览，不是 TeePublic 官方商品图 |
| 画布 | `1600×2000 px` |
| 保守胸前印花区 | `[425, 495, 1175, 1495]` |
| 源母版非透明 bbox | `[284, 209, 5681, 6441]` |
| Crop box | `[164, 89, 5801, 6561]` |
| 置入图案区域 | `[425, 564, 1175, 1425]` |
| 置入图案尺寸 | `[750, 861]` |
| 是否落在印花区内 | `true` |
| 顶部余量 | `69 px` |
| 底部余量 | `70 px` |
| 源母版 SHA-256 | `d036421895c8ade4d925d1018cedb2dab47ab7b0e9e4d95c611c06a3bdbf076e` |

## 预览

- 总览：[`mockups/TP-D05-master-mockup-contact-sheet-20260723.png`](mockups/TP-D05-master-mockup-contact-sheet-20260723.png)
- Black：[`mockups/TP-D05-master-mockup-black-tshirt-1600x2000.png`](mockups/TP-D05-master-mockup-black-tshirt-1600x2000.png)
- Navy：[`mockups/TP-D05-master-mockup-navy-tshirt-1600x2000.png`](mockups/TP-D05-master-mockup-navy-tshirt-1600x2000.png)
- Dark Heather：[`mockups/TP-D05-master-mockup-dark-heather-tshirt-1600x2000.png`](mockups/TP-D05-master-mockup-dark-heather-tshirt-1600x2000.png)
- White：[`mockups/TP-D05-master-mockup-white-tshirt-1600x2000.png`](mockups/TP-D05-master-mockup-white-tshirt-1600x2000.png)
- 放置诊断：[`mockups/TP-D05-master-mockup-placement-diagnostic-1600x2000.png`](mockups/TP-D05-master-mockup-placement-diagnostic-1600x2000.png)

## 限制

- 这不是 TeePublic 官方 mockup，只能作为本地预审。
- 源图来自 `1196×1315 px` ChatGPT 图片放大，低源分辨率警告仍然存在。
- ChatGPT 源图背景不是严格纯 `#FF00FF`；v2 本地 Alpha 已清除洋红类像素，但官方预览仍需检查残边和浅色底分离。
- 公开相似表达初筛已完成，但不能替代上传式 Google Lens / TinEye 真反向图片搜索。

## 下一步

1. 使用 [`TP-D05-upload-package-conditional-20260723.md`](TP-D05-upload-package-conditional-20260723.md) 手工上传 TeePublic。
2. TeePublic 上传后检查官方 Black / Navy / Dark Heather / White 预览，默认颜色建议 Black 或 Navy。
3. 发布后 24-48 小时内把 TP-D05 纳入批量 Google Lens / TinEye 上传式真反向图片补检。
