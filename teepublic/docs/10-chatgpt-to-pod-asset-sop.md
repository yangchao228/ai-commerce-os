# ChatGPT 视觉稿到 POD 可用素材 SOP

## 适用范围

- 适用于 TeePublic 当前手工验证阶段的单张原创 POD 图案。
- 适用于 ChatGPT 生成的 fantasy / typography / emblem / illustration 类 PNG。
- 不适用于批量上架、自动发布、真实平台账户操作或侵权素材修复。

## 核心原则

ChatGPT 负责视觉方向，本地流程负责素材化。

- ChatGPT 不负责声明 Alpha、DPI、ICC、字体许可证或 print-ready。
- 本地工具必须检查文件属性、背景、透明角、尺寸、ICC、200px、深浅底色和商品 Mockup。
- 任何通过本地技术 Gate 的文件，也不得自动上传 TeePublic。

## 推荐生成策略

### 1. 视觉方向稿

用于判断商品是否值得继续做。

- 可以允许 ChatGPT 生成完整文字视觉方向稿，尤其是 typography-led 设计。
- 对文字型设计，提示词必须明确 exact text，不允许额外词、伪文字、年份、签名或 Logo。
- 视觉方向稿可以暂时不满足透明、DPI 和最终字体许可。
- 视觉方向通过后再进入生产源图或本地素材化。

### 2. 生产源图

用于后续本地 Alpha 和母版处理。

默认要求 ChatGPT 输出纯洋红背景：

```text
Use one perfectly flat solid #FF00FF background across the full canvas.
Do not create native transparency.
Do not draw or simulate any gray-and-white checkerboard.
The #FF00FF field must contain no gradient, texture, noise, shadow, vignette, reflection, floor plane, glow spill, checkerboard, or lighting variation.
Do not use #FF00FF anywhere inside the artwork.
Keep all visible glow tightly contained inside the artwork boundaries.
```

不要再把 `native transparent PNG` 写成首选项。实践中 ChatGPT 容易把透明画成灰白棋盘格，后处理更容易伤到白色字面和浅色高光。

## 本地处理分支

### 输入文件检查

记录以下信息：

- 文件路径
- SHA-256
- 格式、模式、尺寸
- Alpha 是否存在
- DPI
- ICC
- 四角像素 / 透明角
- 背景类型：`real_alpha`、`flat_magenta`、`baked_checkerboard`、`other`

### 背景处理

| 背景类型 | 默认处理 | 说明 |
|---|---|---|
| `real_alpha` | 只验证，不重复去底 | 重点查透明角和边缘 |
| `flat_magenta` | 标准 chroma key 去底 | 最稳定，优先要求 ChatGPT 这样输出 |
| `baked_checkerboard` | 边界连通低饱和背景分割 | 只在视觉方向足够好时使用 |
| `other` | 先返修，不硬抠 | 避免制造不可控边缘 |

棋盘格处理只能删除从边界连通的低饱和背景，或经人工确认的大块内部棋盘格组件；禁止全局删除白色，因为会伤到字面和冰蓝高光。

### 母版处理

通过 Alpha 后再建立母版：

- 画布：`6000×6600 px`
- DPI：`300 dpi`
- 模式：`RGBA`
- 色彩：`sRGB ICC`
- 保留透明角
- 输出预览：Black、Navy、Dark Heather、White、200px

如果源图低于 3000 px 宽或高，母版可以用于小规模验证，但必须记录 `LOW_SOURCE_RESOLUTION_WARNING`。放大不会增加真实细节。

## QA 结论枚举

- `VISUAL_DIRECTION_PASS_TECH_FAIL`：视觉方向可用，但技术文件失败。
- `LOCAL_ALPHA_PASS_WITH_WARNING`：本地去底可用，但仍有源细节或字形风险。
- `PASS_MASTER_TECHNICAL_WITH_LOW_SOURCE_WARNING`：母版技术属性通过，但低源分辨率需要人工接受。
- `READY_FOR_MOCKUP_GATE`：可进入商品 Mockup，不代表可发布。
- `BLOCKED_PENDING_IP_OR_FONT_DECISION`：字体、相似表达或 IP Gate 未完成。
- `READY_FOR_MANUAL_UPLOAD`：所有发布前检查通过，仍由用户手工上传。

## 字体与文字口径

Typography-led 设计有两条路线：

1. 快速实验路线：接受 ChatGPT 生成字形作为 AI 图案的一部分。
   - 必须做 exact text、反向图片、相似表达和商标 / IP 检查。
   - 必须记录人工接受理由。
2. 严格授权路线：ChatGPT 只作为方向稿，最终用可商用字体重排。
   - 必须记录字体名、版本、来源和许可证。

默认不把 ChatGPT 字形写成“已授权字体”。

## 发布边界

- 本 SOP 不允许自动上传 TeePublic。
- 不点击 Terms 或 Publish。
- 用户手工发布后，再由 Codex 根据公开 URL 补证据记录。
- 未完成反向图片、Mockup、商品范围裁切和最终人工批准前，不得把文件状态写成 `READY_FOR_MANUAL_UPLOAD`。
