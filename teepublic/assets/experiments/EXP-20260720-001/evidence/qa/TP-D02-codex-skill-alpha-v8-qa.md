# TP-D02 Codex skills 本地透明背景加工 v8 QA

## 样本与处理边界

- 设计：`TP-D02 Celestial Realm Reading Society`
- 处理日期：2026-07-21
- 输入文件：[`../../../../products/tp-d02-chatgpt-manual-v6.png`](../../../../products/tp-d02-chatgpt-manual-v6.png)
- 透明源文件：[`../../../../products/tp-d02-celestial-realm-transparent-source-v1.png`](../../../../products/tp-d02-celestial-realm-transparent-source-v1.png)
- 可复用母版：[`../../../../products/tp-d02-celestial-realm-master-6000x6600-300dpi-v1.png`](../../../../products/tp-d02-celestial-realm-master-6000x6600-300dpi-v1.png)
- TeePublic 发布文件：[`../../../../products/tp-d02-celestial-realm-teepublic-6000x6600-150dpi-v1.png`](../../../../products/tp-d02-celestial-realm-teepublic-6000x6600-150dpi-v1.png)
- 处理方式：依据 `imagegen` 的本地 Alpha Gate 和 `product-artwork-upscale` 的 identity 保真流程，执行确定性去底、前景边缘颜色回填、premultiplied-alpha Lanczos 放大、sRGB 与 DPI 写入
- 生成式模型：未调用
- CLI 生图：未调用
- Photoshop / Photopea：未使用

## 结论

- Alpha / 边缘 Gate：Pass
- 主体保真 Gate：Pass
- 母版技术 Gate：Pass with source-detail warning
- TeePublic 文件技术 Gate：Pass with source-detail warning
- Black / Navy / Dark Heather / White 预览：Pass
- 200×200 主轮廓：Pass
- 当前决策：`READY_FOR_HUMAN_GATE`

这次直接加工 v6，不重新生成画面。标准 chroma helper 的 `despill` 会改变灯笼和书本金色，因此最终采用高置信前景颜色回填，只修改背景与抗锯齿边缘；书、灯笼、山境、蓝色能量丝带和天体线保持原构图。

## 透明源文件检查

| 检查项 | 结果 | 判定 |
|---|---|---|
| 模式 | RGBA | Pass |
| 尺寸 | `1196×1315 px` | Source only |
| ICC | sRGB | Pass |
| Alpha bbox | `[89, 11, 1106, 1305]` | Recorded |
| 透明像素 | `861678` | Recorded |
| 半透明像素 | `31389` | 正常抗锯齿边缘 |
| 四角透明 | 是 | Pass |
| 可见像素中的近洋红残色 | `0`（与 Key 距离 ≤ 40） | Pass |
| 主体丢失 | 未发现 | Pass |

完整参数、SHA-256 和像素统计见 [`../../../../products/tp-d02-celestial-realm-transparent-source-v1.processing.json`](../../../../products/tp-d02-celestial-realm-transparent-source-v1.processing.json)。

## 母版与 TeePublic 文件检查

| 检查项 | 母版 | TeePublic 文件 | 判定 |
|---|---:|---:|---|
| 画布 | `6000×6600` | `6000×6600` | Pass |
| DPI | `300` | `150` | Pass |
| 模式 / 色彩 | RGBA / sRGB | RGBA / sRGB | Pass |
| 非透明主体边界 | `5125×6515` | `5125×6515` | Pass；高于 `5000×5500` |
| 透明角 | 是 | 是 | Pass |
| bbox 最大漂移 | `0.00192` | `0.00192` | Pass；阈值 `0.005` |
| Alpha round-trip MAE | `0.3884` | `0.3884` | Pass；阈值 `3.0` |
| 黑底 / 白底 aHash 距离 | `0 / 0` | `0 / 0` | Pass；阈值 `4 / 4` |
| 技能校验 | `PASS_WITH_WARNING` | `PASS_WITH_WARNING` | Pass |

警告只表示 identity 放大不会增加原始 `1196×1315` 文件的真实细节，不代表尺寸、透明度或保真失败。对应报告：

- [`../../../../products/tp-d02-celestial-realm-master-6000x6600-300dpi-v1.skill-validation.json`](../../../../products/tp-d02-celestial-realm-master-6000x6600-300dpi-v1.skill-validation.json)
- [`../../../../products/tp-d02-celestial-realm-teepublic-6000x6600-150dpi-v1.skill-validation.json`](../../../../products/tp-d02-celestial-realm-teepublic-6000x6600-150dpi-v1.skill-validation.json)

## 人工预览

- 四底色总览：[`previews/TP-D02-four-backgrounds-contact-sheet.png`](previews/TP-D02-four-backgrounds-contact-sheet.png)
- 200px 黑底：[`previews/TP-D02-black-200x200.png`](previews/TP-D02-black-200x200.png)
- 200px 白底：[`previews/TP-D02-white-200x200.png`](previews/TP-D02-white-200x200.png)

Codex 检查结果：黑色、海军蓝、深麻灰和白色背景上均未发现矩形底图、洋红边圈或主体缺损；200px 下仍可识别打开的书、蓝色入口和中央金灯。

## 剩余人工 Gate

1. 用户确认最终视觉接受，不要求继续精简外圈星点或细线。
2. 完成反向图片搜索与最终知识产权复核。
3. 在 TeePublic 上传器中检查实际位置、缩放、默认颜色和需关闭的商品。
4. 用户人工批准后发布。
