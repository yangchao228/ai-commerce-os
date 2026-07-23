# TP-D03 ChatGPT 手工生图 v1 QA

## 样本

- 设计：`TP-D03 Celestial Scribe Guild`
- 方向：`A — Celestial Scribe Stack`
- 提供日期：2026-07-22
- 源图：[`../../../../products/tp-d03-chatgpt-manual-v1.png`](../../../../products/tp-d03-chatgpt-manual-v1.png)
- SHA-256：`feecfd23285adbc2606eadda7e77ade13d93ae5abb87bcc688baf2009ced0505`
- 提示词：[`../../prompts/TP-D03-direction-a-visual-components-v1.md`](../../prompts/TP-D03-direction-a-visual-components-v1.md)

## 结论

- 对象合同：Pass
- 禁止元素：Pass
- 200px 主轮廓：Pass
- 系列配色：Conditional Pass
- 三段文字留白：Reject
- Alpha / 技术属性：Not Run；视觉 Gate 已阻塞
- 母版与发布文件：Blocked
- 当前决策：`REJECT_LAYOUT`

v1 已正确生成一弯蓝月、一个金色钢笔尖、一盏小灯和 7 个主星芒，没有文字或明显现有 IP 元素。关键问题是钢笔尖和两侧卷草形成贯穿全高的封闭装饰框，只有上下两块明显空区；方向 A 需要 `CELESTIAL / SCRIBE / GUILD` 三行文字占主导，当前构图无法在不覆盖笔尖与卷草的情况下完成排版。

## 源文件检查

| 检查项 | 结果 | 判定 |
|---|---|---|
| 格式 | PNG | Pass |
| 模式 | RGB，无 Alpha | 需要去底；本轮不执行 |
| 尺寸 | `1196×1315 px` | Source only |
| DPI | 系统读取为 `72 dpi` | Fail for production |
| ICC | 未嵌入 | Fail for production |
| 精确 `#FF00FF` | 背景抽样占比 `0` | Fail；模型未遵守精确色键 |
| 左右背景抽样 | 379 种颜色；众数 `#F305EC` | Fail；存在轻微渐变 / 噪声 |
| 四角 | `#E50CDF`、`#E911E2`、`#E122DA`、`#E81DE1` | Fail；不一致 |
| 15 英寸源有效 DPI | 约 `79.7 dpi` | Source-detail warning |

## 视觉检查

### 已通过

- 一个蓝色月牙、一个金色钢笔尖、一盏金色灯笼，主对象数量正确。
- 共 7 个清楚主星芒，落在 Brief 的有限星点范围内。
- 没有文字、伪文字、人物、宝剑、书门、仙山、龙、Logo、商品 Mockup 或明显现有 IP 元素。
- 蓝、冰蓝、深夜蓝与古金配色符合系列方向；钢笔尖与灯笼有足够细节。
- [`previews/TP-D03-chatgpt-manual-v1-200.png`](previews/TP-D03-chatgpt-manual-v1-200.png)（`182×200 px`）中月牙、钢笔尖、灯笼和主星芒仍能辨认。

### 未通过

- 中央钢笔尖过高，卷草从月牙连续包围到灯笼，视觉角色更接近一个完整装饰徽记。
- 只形成上下两块明显空区，没有三块可独立容纳完整英文词组的横向文字区。
- 图形仍是主角，后续加入三行文字只能覆盖主体或缩小到不可读，违背方向 A 的“字体 / 身份型商品”定位。
- 封闭卷草结构带有通用装饰模板感；应保留蓝金语言，同时大幅减少围框和卷草。

## 为什么不继续去底

`product-artwork-upscale` 的顺序是先通过视觉与透明前置 Gate，再进入版本化加工和放大。本图即使能从近似洋红背景中提取 Alpha，也不能解决三行文字无处排版的问题；继续加工只会制造无效派生文件。

## 下一步

1. 使用 [`../../prompts/TP-D03-chatgpt-manual-v2-layout-repair.md`](../../prompts/TP-D03-chatgpt-manual-v2-layout-repair.md) 重新生成构图。
2. 返回 ChatGPT 原始 PNG，不截图、不抠图、不放大。
3. v2 先复核三块文字安全区、对象数量、系列一致性和 200px 主轮廓。
4. 视觉 Gate 通过后才进入 Alpha、深浅底色、字体许可和母版处理。
