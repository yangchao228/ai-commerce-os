# TP-D02 ChatGPT 手动生图 v6 QA

> 历史记录：本文件记录标准 chroma helper 的失败结果。2026-07-21 已由 Codex skills 使用确定性前景颜色回填完成 Alpha 加工，当前结论见 [`TP-D02-codex-skill-alpha-v8-qa.md`](TP-D02-codex-skill-alpha-v8-qa.md)。

## 样本

- 设计：`TP-D02 Celestial Realm Reading Society`
- 提供日期：2026-07-21
- 源图：[`../../../../products/tp-d02-chatgpt-manual-v6.png`](../../../../products/tp-d02-chatgpt-manual-v6.png)
- 源图 MD5：`46edada182a180340f7c10f1d4de8ba5`
- 第一次 Alpha 候选：[`../../../../products/tp-d02-chatgpt-manual-v6-alpha-v1.png`](../../../../products/tp-d02-chatgpt-manual-v6-alpha-v1.png)
- `edge-contract 1` 候选：[`../../../../products/tp-d02-chatgpt-manual-v6-alpha-v2-edge-contract-1.png`](../../../../products/tp-d02-chatgpt-manual-v6-alpha-v2-edge-contract-1.png)

## 结论

- 系列一致性 Gate：Pass
- 200px 主轮廓 Gate：Pass
- 视觉 Gate：Conditional Pass
- Alpha / 边缘 Gate：Reject
- 母版与发布文件 Gate：Blocked
- 当前决策：`BACKGROUND_REPAIR`

v6 已经恢复第一款的蓝金光感、能量丝带、精细天体线、山境纵深和高密度细节，同时用书、灯笼和纵向开放轮廓形成新的构图。当前阻塞不在概念方向，而在洋红背景并非严格纯色，去色后仍有可见残边。

## 源文件检查

| 检查项 | 结果 | 判定 |
|---|---|---|
| 格式 | PNG | Pass |
| 模式 | RGB，无 Alpha | 需要去底 |
| 尺寸 | `1196×1315 px` | Source only |
| DPI | 无有效元数据；系统读取为 72 dpi | Fail for production |
| ICC | 无嵌入 profile | Fail for production |
| 四角背景 | 颜色不一致 | Fail；不是真正单色背景 |
| 本地 Key 采样 | `#F705E3` | Recorded |
| 15 英寸源有效 DPI | 约 `79.7 dpi` | Source-detail warning |

## 视觉检查

### 已通过

- 与第一款共享蓝金配色、流动蓝白能量、金色天体几何和发光山境。
- 一本书、一座上升的能量门、一盏中央灯笼和山境主关系清楚。
- 没有复用第一款的宝剑、完整圆形星盘、左右圆形节点和四向罗盘构图。
- `182×200 px` 预览中书、灯笼、山境和门户轮廓仍可辨认。
- 没有文字、人物、动物、建筑、商品 Mockup 或明显现有 IP 元素。

### 后续仍需复核

- 外圈存在细小菱形、星点和断续线，透明背景修复后需确认没有变成孤立印刷噪点。
- 书封金色装饰和中央天体线需要在最终反向图片搜索与 IP 检查中再次确认。
- 深色、浅色商品预览必须等 Alpha 边缘通过后执行。

## Alpha 去色结果

### v1：soft matte + despill

- 透明像素：`869691 / 1572740`
- 半透明像素：`42250 / 1572740`
- 可见洋红近似像素：`9759`
- 结果：明显粉边，Reject

### v2：增加 `edge-contract 1`

- 透明像素：`898385 / 1572740`
- 半透明像素：`60598 / 1572740`
- Alpha bbox：`[90, 18, 1105, 1304]`
- 四角：完全透明
- 可见洋红近似像素：`286`
- 结果：丝带尖端、书角和外圈细线仍可见洋红残边，Reject

按照 `imagegen` skill，出现残边时只允许一次 `edge-contract 1` 重试；继续加大收缩会侵蚀细丝带和天体线。按照 `product-artwork-upscale` skill，真实 Alpha 和透明边缘未通过时不得进入放大。

## 下一步

1. 使用 [`../../prompts/TP-D02-chatgpt-background-repair-v7.md`](../../prompts/TP-D02-chatgpt-background-repair-v7.md) 在 ChatGPT 中只替换背景。
2. 返回原始修复文件，不截图、不放大、不重绘主体。
3. 本地重新比较主体保真度、背景均匀性和 Alpha 边缘。
4. 通过后再生成深浅底色、200px 预览和 `6000×6600 / 300 dpi / RGBA sRGB` 母版。
