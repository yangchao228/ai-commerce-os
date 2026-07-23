# TP-D02 ChatGPT 背景返修 v7 QA

> 历史记录：v7 绿色背景路径保持 Reject。2026-07-21 已回到 v6，由 Codex skills 直接加工并通过 Alpha 与母版技术 Gate，当前结论见 [`TP-D02-codex-skill-alpha-v8-qa.md`](TP-D02-codex-skill-alpha-v8-qa.md)。

## 样本

- 设计：`TP-D02 Celestial Realm Reading Society`
- 提供日期：2026-07-21
- 返修源图：[`../../../../products/tp-d02-chatgpt-background-repair-v7.png`](../../../../products/tp-d02-chatgpt-background-repair-v7.png)
- 返修源图 MD5：`0cf9142b5de448ae9bd8ecd5785dcd79`
- 去绿候选：[`../../../../products/tp-d02-chatgpt-background-repair-v7-alpha-v1.png`](../../../../products/tp-d02-chatgpt-background-repair-v7-alpha-v1.png)
- 去绿候选 MD5：`80627adde64b31c69135ec7337dced38`

## 结论

- 背景均匀性 Gate：Reject
- 主体保真 Gate：Reject
- Alpha Gate：Reject
- 母版与发布文件 Gate：Blocked
- 当前决策：`STOP_CHROMA_REPAIR`

v7 把洋红背景改成了绿色，但没有执行“严格纯 `#00FF00`、画布和主体不变”的返修合同。标准去绿后出现大面积主体丢失，因此该文件不能继续收缩边缘、放大或作为发布源。

## 返修源图检查

| 检查项 | v6 | v7 | 判定 |
|---|---:|---:|---|
| 尺寸 | `1196×1315` | `1197×1315` | Fail；宽度改变 |
| 模式 | RGB | RGB | 仍无 Alpha |
| ICC | 无 | 无 | Fail |
| DPI | 72 / 无有效生产元数据 | 72 / 无有效生产元数据 | Fail |
| 边框颜色数 | 洋红背景不均匀 | 277 种绿色 | Fail |
| 精确 `#00FF00` 边框占比 | N/A | `0%` | Fail |
| 四角 | 洋红且不一致 | 绿色且不一致 | Fail |

v7 的四角约为 `(34,233,31)`、`(31,233,24)`、`(36,235,28)`、`(32,236,26)`，并非提示词要求的 `(0,255,0)`。

## 去绿结果

- 本地 Key 采样：`#0EF10F`
- 透明像素：`867108 / 1574055`
- 半透明像素：`13121 / 1574055`
- Alpha bbox：`[89, 13, 1108, 1305]`
- 四角：完全透明
- 手工检查：大面积门户内部、山境、灯笼和书本区域被错误移除，主体结构严重破坏
- 结论：Reject

## 停止原因

`imagegen` skill 规定：色键去除失败或复杂边缘无法干净处理时，不得继续扩大阈值侵蚀主体；切换原生透明 CLI 路径必须先获得用户明确确认。`product-artwork-upscale` skill 规定：真实 Alpha、透明角和主体保真未通过时，不得进入放大。

## 可选后续路径

1. 用户明确确认 CLI fallback，使用支持原生透明输出的 `gpt-image-1.5` 路径处理，并对主体变化做严格对比；环境需要配置 `OPENAI_API_KEY`。
2. 用户使用 Photoshop、Photopea 等图层蒙版工具，从 v6 洋红原图人工精修 Alpha，并返回保留原尺寸的透明 PNG。

在用户选择前，不继续生成第三种色键背景，也不建立母版。
