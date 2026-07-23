# TP-D03 ChatGPT v3 视觉方向 QA

## 样本

- 设计：`TP-D03 Celestial Scribe Guild`
- 方向：`A — Celestial Scribe Stack`
- 提供日期：2026-07-22
- 源图：[`../../../../products/tp-d03-v3.png`](../../../../products/tp-d03-v3.png)
- 技术校验：[`../../../../products/tp-d03-v3.validation.json`](../../../../products/tp-d03-v3.validation.json)
- SHA-256：`b320353235eb5f782b62bfba527396c579158de26e4dfd049eb554f126dc7457`

## 结论

- 视觉方向：Pass with notes
- 系列一致性：Pass
- 字组可读性：Pass
- 200px 缩略图：Pass
- 禁止元素：Pass with notes
- Alpha / 技术属性：Fail
- 字体 / 最终发布：Accepted for validation period with restrictions
- 当前决策：`VISUAL_DIRECTION_PASS_TECH_FAIL`

v3 比 v1 / 本地 v2 更接近 TP-D03 应有方向：它是完整的字体主导 T-shirt graphic，`CELESTIAL / SCRIBE / GUILD` 成为主视觉，月牙、笔尖、灯笼和蓝金能量服务字组，而不是形成空边框或无文字组件。

该图不能直接上传 TeePublic。源文件是 `1196×1315 px` 的 RGB PNG，无 Alpha、无 DPI、无 ICC，且背景是烘焙棋盘格。当前应把它作为视觉方向稿，要求 ChatGPT 返一个保持构图的透明或纯 `#FF00FF` 源图，再进入本地 Alpha、母版和字体许可 Gate。

## 技术检查

| 检查项 | 结果 | 判定 |
|---|---:|---|
| 格式 | PNG | Pass |
| 模式 | RGB | Fail；无 Alpha |
| 尺寸 | `1196×1315 px` | Source only |
| DPI | 无 | Fail for production |
| ICC | 未嵌入 | Fail for production |
| 透明角 | 不适用；无 Alpha | Fail |
| 背景 | 烘焙灰白棋盘格 | Fail |
| 200px 预览 | [`previews/TP-D03-v3-chatgpt-visual-direction-200.png`](previews/TP-D03-v3-chatgpt-visual-direction-200.png) | Pass |

背景边框主色包含 `#FEFEFE`、`#F0F0F0`、`#FDFDFD`、`#F1F1F1`、`#EFEFEF` 等多个接近白灰的棋盘格颜色。该背景与字面白色、冰蓝高光接近，直接本地抠底有较高伤字风险。

## 视觉检查

### 已通过

- 完整短语 `CELESTIAL / SCRIBE / GUILD` 三行可读，200px 下仍能识别。
- 字组是主角，方向 A 的 writer identity 比 v1 和本地 v2 更成立。
- 蓝、冰蓝、深夜蓝、古金和暖光语言与 TP-D01 / TP-D02 更接近。
- 金色笔尖和灯笼已成为辅助锚点，没有抢占三行大字。
- 没有宝剑、书门、仙山、龙、人物、Logo、商品 Mockup 或额外口号。

### 仍需注意

- 背后深蓝云形和外侧弧线带有轻徽章感，但没有形成明确学院盾徽、封闭印章或矩形标签；可作为方向稿接受。
- 模型生成的字形看起来像高质量 fantasy display type，但字体来源不可追溯，不能直接作为最终可上传字形。
- `SCRIBE` 视觉权重最大；当前通过上下两行和整体轮廓把三词作为完整短语处理，后续 listing 不把 `SCRIBE` 单独当作品牌词。
- 棋盘格烘焙背景不能作为透明背景处理，必须返修源图。

## 下一步

1. Codex 已完成本地 Alpha v2，详见 [`TP-D03-v3-local-alpha-v2-qa.md`](TP-D03-v3-local-alpha-v2-qa.md)。
2. [`../../prompts/TP-D03-chatgpt-v4-transparent-source.md`](../../prompts/TP-D03-chatgpt-v4-transparent-source.md) 保留为备选；只有本地 Alpha 后续检查失败时再回到 ChatGPT 返修。
3. 下一步优先对本地母版执行反向图片、相似表达、深浅底色、商品 Mockup 和最终 IP 检查。
4. 用户已确认验证期接受 AI 生成字形，记录见 [`TP-D03-ai-lettering-acceptance-20260722.md`](TP-D03-ai-lettering-acceptance-20260722.md)；最终发布仍需官方商品预览、上传式真反向图片复查和人工批准。
