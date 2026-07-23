# TP-D03 v3 母版本地 Mockup Gate

## 样本

- 设计：`TP-D03 Celestial Scribe Guild`
- 母版：[`../../../../products/tp-d03-v3-local-alpha-master-6000x6600-300dpi-v1.png`](../../../../products/tp-d03-v3-local-alpha-master-6000x6600-300dpi-v1.png)
- 母版校验：[`../../../../products/tp-d03-v3-local-alpha-master-6000x6600-300dpi-v1.validation.json`](../../../../products/tp-d03-v3-local-alpha-master-6000x6600-300dpi-v1.validation.json)
- 本地 Mockup 记录：[`mockups/TP-D03-v3-master-mockup-gate-20260722.json`](mockups/TP-D03-v3-master-mockup-gate-20260722.json)
- 日期：2026-07-22

## 结论

- 本地 T-shirt 模拟预览：Pass with limitations
- 黑色 T-shirt：Pass，建议作为默认颜色
- Navy T-shirt：Pass，可作为深色备选
- Dark Heather T-shirt：Pass，可保留
- White T-shirt：Conditional pass；可读，但白色字面与衣服底色边界变薄，必须在 TeePublic 官方预览中二次复核
- 裁切 / 位置：Pass in local simulation
- 最终发布：Published by user on 2026-07-22; public Black T-shirt preview passed
- 当前决策：`LOCAL_MOCKUP_PASS_WITH_LIMITATIONS`

本地模拟图显示，TP-D03 母版在胸前印花区域内没有明显裁切；月牙未撞领口，底部灯笼未压到衣摆。黑色、Navy 和 Dark Heather 上的文字与蓝金主体都清楚，白色底虽然仍可读，但冰蓝线条和白色字面边界会弱一些，不建议设为默认颜色。

## 技术记录

| 项目 | 结果 |
|---|---|
| Mockup 类型 | 本地模拟 T-shirt 预览，不是 TeePublic 官方商品图 |
| 画布 | `1600×2000 px` |
| 保守胸前印花区 | `[425, 495, 1175, 1495]` |
| 置入图案区域 | `[425, 513, 1175, 1447]` |
| 是否落在印花区内 | `true` |
| 顶部余量 | `18 px` |
| 底部余量 | `48 px` |
| 源母版 SHA-256 | `620be031eedbbfd0ab54121bc23adf5b97a0d08c280a9c292be9aa0d9de4d3a3` |

## 预览

- 总览：[`mockups/TP-D03-v3-master-mockup-contact-sheet-20260722.png`](mockups/TP-D03-v3-master-mockup-contact-sheet-20260722.png)
- Black：[`mockups/TP-D03-v3-master-mockup-black-tshirt-1600x2000.png`](mockups/TP-D03-v3-master-mockup-black-tshirt-1600x2000.png)
- Navy：[`mockups/TP-D03-v3-master-mockup-navy-tshirt-1600x2000.png`](mockups/TP-D03-v3-master-mockup-navy-tshirt-1600x2000.png)
- Dark Heather：[`mockups/TP-D03-v3-master-mockup-dark-heather-tshirt-1600x2000.png`](mockups/TP-D03-v3-master-mockup-dark-heather-tshirt-1600x2000.png)
- White：[`mockups/TP-D03-v3-master-mockup-white-tshirt-1600x2000.png`](mockups/TP-D03-v3-master-mockup-white-tshirt-1600x2000.png)
- 放置诊断：[`mockups/TP-D03-v3-master-mockup-placement-diagnostic-1600x2000.png`](mockups/TP-D03-v3-master-mockup-placement-diagnostic-1600x2000.png)

## 限制

- 这不是 TeePublic 官方 mockup，只能作为本地预审。
- 母版来自 `1196×1315 px` ChatGPT 源图放大，低源分辨率警告仍然存在。
- 当前字形已按验证期例外接受为 AI 生成图案的一部分，不声明字体许可证。
- 公开相似表达初筛已完成，结论为 `PUBLIC_SIMILARITY_SCREEN_PASS_WITH_NOTES_TRUE_REVERSE_PASS_USER_REPORTED`；公开 Black T-shirt 官方商品图已保存并复核，用户反馈上传式真反向图片复查无问题，其他颜色官方预览未在 Codex 侧单独保存。

## 下一步

1. 观察公开商品页、账户分类、搜索资格和真实需求信号。
2. 后续如发现其他颜色边界弱或裁切问题，再关闭对应颜色。
3. 继续观察 TP-D03 公开页、账户分类、搜索资格和真实需求信号。
