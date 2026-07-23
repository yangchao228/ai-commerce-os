# TP-D03 Codex 本地版式修复 v2 QA

## 样本

- 设计：`TP-D03 Celestial Scribe Guild`
- 方向：`A — Celestial Scribe Stack`
- 修复日期：2026-07-22
- 修复方式：Codex 本地确定性重排；不使用 ChatGPT 返修提示词
- 源图：[`../../../../products/tp-d03-chatgpt-manual-v1.png`](../../../../products/tp-d03-chatgpt-manual-v1.png)
- 输出：[`../../../../products/tp-d03-codex-layout-repair-v2.png`](../../../../products/tp-d03-codex-layout-repair-v2.png)
- 处理记录：[`../../../../products/tp-d03-codex-layout-repair-v2.processing.json`](../../../../products/tp-d03-codex-layout-repair-v2.processing.json)
- 技术校验：[`../../../../products/tp-d03-codex-layout-repair-v2.validation.json`](../../../../products/tp-d03-codex-layout-repair-v2.validation.json)
- SHA-256：`b8a41bc48047e9032698a298959e423d319b6250c96b92797634083b311514e9`

## 结论

- 对象合同：Pass
- 禁止元素：Pass
- 三段文字留白：Pass
- Alpha / 技术属性：Pass for source component
- 200px 主轮廓：Conditional Pass；无文字底版本身偏空，带字预览可读
- 系列一致性：Conditional Pass
- 字体 / 最终文字：Blocked；未记录可商用字体许可证
- 当前决策：`PASS_FOR_TYPESETTING`

v2 解决了 v1 的核心阻塞：`CELESTIAL / SCRIBE / GUILD` 三段文字区不再被钢笔尖和卷草占用。当前文件是透明视觉组件，不是可上传发布文件；最终英文仍需使用有明确商用许可的字体单独排版，并完成字体、原创性、反向图片和商品 Mockup Gate。

## 修复记录

- 内置 `imagegen` 曾按 v2 版式合同尝试生成参考图，但平台侧返回 `network error`，本轮未切换到需要 `OPENAI_API_KEY` 的 CLI 生图路径。
- 本地方案从 v1 中提取已通过对象合同的月牙、钢笔尖和灯笼，重新放置到 `6000×6600 px` 透明画布。
- 三段文字安全区按固定坐标保留，侧边只保留断开的蓝金括号线和 7 个主星点。
- 文字预览文件仅用于版式判断：[`previews/TP-D03-codex-layout-repair-v2-typeset-preview-not-for-upload-1000x1100.jpg`](previews/TP-D03-codex-layout-repair-v2-typeset-preview-not-for-upload-1000x1100.jpg)。该预览未记录字体许可，不得上传 TeePublic。

## 技术检查

| 检查项 | 结果 | 判定 |
|---|---:|---|
| 格式 | PNG | Pass |
| 模式 | RGBA | Pass |
| 尺寸 | `6000×6600 px` | Pass |
| DPI | `299.9994×299.9994` | Pass |
| ICC | 已嵌入 sRGB | Pass |
| 透明角 | 四角 Alpha 均为 `0` | Pass |
| 非透明主体边界 | `[293, 377, 5708, 6162]` | Pass |
| 非透明像素占比 | `0.049769` | Source component |

## 三段文字安全区检查

| 区域 | 中央安全区坐标 | Alpha 占用 | 判定 |
|---|---|---:|---|
| `CELESTIAL` | `[840, 1188, 5160, 2112]` | `0.00118922` | Pass |
| `SCRIBE` | `[840, 2376, 5160, 3300]` | `0.00093945` | Pass |
| `GUILD` | `[840, 4026, 5160, 4950]` | `0.00045645` | Pass |

阈值口径：中央 72% 宽度内 Alpha 占用低于 `0.005` 视为可进入排版。本轮三段均通过。

## 视觉检查

### 已通过

- 三块横向中央区域已经明显留空，能容纳完整英文词组。
- v1 的贯穿式卷草和封闭徽记结构已移除，侧边装饰不再压住文字。
- 仍保留一个蓝色月牙、一个金色钢笔尖、一个金色灯笼和蓝金系列语言。
- 没有文字、伪文字、人物、宝剑、书门、仙山、龙、Logo、商品 Mockup 或明显现有 IP 元素。
- 带字预览中三行词组成为主角，200px 缩略图仍能读出完整短语。

### 仍需注意

- 当前图是本地确定性重排，精致度弱于完整 AI 重生图；它适合做排版底版或下一轮高质量视觉参考。
- 侧边括号线在带字预览中仍有轻微边框感，最终排版时可按商品 Mockup 再缩短或减淡。
- `SCRIBE` 处于中间最大视觉权重，最终字体排版必须保持三词整体表达，不能让 `SCRIBE` 脱离上下文成为单独品牌字标。
- 当前文字预览使用本机系统字体，仅用于判断，不是授权发布素材。

## 下一步

1. 选择并记录一个可商用字体：字体名、版本、来源和许可证。
2. 在 v2 透明底版上正式排版 `CELESTIAL / SCRIBE / GUILD`。
3. 重新生成 200px、Black、Navy、Dark Heather、White 商品底色预览。
4. 完成字体许可、反向图片、相似表达和最终 IP 检查。
5. 通过后再生成 TeePublic 发布文件和 listing 记录；不得因本 QA 直接上传。
