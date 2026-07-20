# TP-D02 ChatGPT 初稿 v1 QA

## 样本

- 设计：`TP-D02 Celestial Realm Reading Society`
- 方向：`A — Open Book Portal Crest`
- 提供日期：2026-07-20
- 来源：用户从 ChatGPT 保存到仓库的生图结果
- 原始文件：[`../../../../products/teepublish-02.png`](../../../../products/teepublish-02.png)
- MD5：`e9eb1d6e6d19b33d178337435fdc8de3`
- 像素对比：与先前 Clipboard 附件尺寸相同且 RGB 像素逐像素一致；文件哈希差异来自导出元数据，不代表取得了新的透明源图
- 当前处理状态：未纳入正式发布资产；等待返修版

## 结论

- 机会与方向：保留
- 视觉 Gate：Conditional Pass
- 技术 Gate：Reject
- 本轮决策：`REVISE`，不得直接放大或上传 TeePublic

拒绝原因是源文件没有 Alpha 通道，画面中的灰白棋盘格已经被烘焙进 RGB 像素。直接放大会把棋盘格一并印到商品上；普通选色抠图还会破坏蓝白火焰和书页边缘，因此不把该文件作为正式放大源。

## 技术检查

| 检查项 | 结果 | 判定 |
|---|---|---|
| 文件格式 | PNG | Pass |
| 像素尺寸 | `1196×1315 px` | Source only；不足以直接作为 6000×6600 跨平台母版 |
| 画布比例 | 约 `10:11` | Pass |
| 色彩配置 | 未嵌入 ICC profile | Fail；正式文件需嵌入 sRGB |
| DPI 元数据 | `72×72 dpi` | Fail；正式文件目标为 150 dpi |
| Alpha 通道 | `hasAlpha: no`，RGB | Fail |
| 透明角像素 | 不存在；四周为可见棋盘格 | Fail |
| 200px 缩略图 | `182×200 px` 下仍能识别书、门、灯 | Pass |
| 深浅底色预览 | 因无 Alpha 无法可靠合成 | Pending |

## 视觉检查

### 已通过

- 一本打开的书、一个蓝色门形主体和一盏金色灯笼清楚成立。
- 200px 下三层识别顺序仍然稳定，金灯焦点有效。
- 没有文字、人物、宝剑、龙、Logo 或具体作品角色。
- 蓝金品牌语言和纵向 `10:11` 商品构图符合 Brief。
- 与第一件圆形宝剑仙山作品有明显构图差异。

### 需要返修

1. 将外部棋盘格替换为真实透明 Alpha；不能生成新的棋盘格图片。
2. 门框火焰分叉偏多，减少约 40%，保留更粗、更连续的左右轮廓。
3. 删除书封和书脊中央无语义的花形 / 星形装饰，只保留简单金边。
4. 山体控制为 3–5 个粗层次，避免放大后继续生成微小纹理。
5. 最多保留天空中的两颗简单星点，不新增符号、粒子或伪文字。
6. 给深蓝书封外缘保留一条克制的冰蓝或金色分离线，供黑色和 Navy 商品使用。

## 后续 Gate

返修版必须先通过以下检查，才进入 `6000×6600 px / 300 dpi` 跨平台母版处理：

- RGBA PNG 和真实透明角像素
- 不包含烘焙棋盘格、白底或矩形底图
- 200px 轮廓复测
- Black、Navy、Dark Heather 和白色底图预览
- 源图与放大图 fidelity 校验
- 最终反向图片搜索与 IP 复核

## 返修提示词

见 [`../../prompts/TP-D02-chatgpt-v1-repair-prompt.md`](../../prompts/TP-D02-chatgpt-v1-repair-prompt.md)。

后续流程改进：优先使用包含生成后内部自检、失败自动重生成和未来复用约束的 [`../../prompts/TP-D02-direction-a-teepublic-primary-master-v3.md`](../../prompts/TP-D02-direction-a-teepublic-primary-master-v3.md)；当前只执行 TeePublic Gate，v2 自检版与独立返修提示词保留为历史过程资产。
