# TP-D02 built-in imagegen 候选 v2 QA

## 样本

- 设计：`TP-D02 Celestial Realm Reading Society`
- 生成日期：2026-07-20
- 生成方式：Codex built-in `image_gen`，洋红色背景降级路径
- 洋红底源图：[`../../../../products/tp-d02-generated-magenta-v2-reject.png`](../../../../products/tp-d02-generated-magenta-v2-reject.png)
- Alpha 验证图：[`../../../../products/tp-d02-alpha-v2-reject-edge-contract-1.png`](../../../../products/tp-d02-alpha-v2-reject-edge-contract-1.png)
- 提示词：[`../../prompts/TP-D02-built-in-imagegen-magenta-v4.md`](../../prompts/TP-D02-built-in-imagegen-magenta-v4.md)
- 源图 MD5：`04271f6c06871b8b44847e61bd440852`
- 当前状态：失败候选留证；不得建立母版或上传 TeePublic

## 结论

- 核心概念：保留
- 视觉 Gate：Reject
- 技术 Gate：Reject
- Alpha 去色管线：Proof completed；不代表商品文件通过
- 本轮决策：`REVISE`

候选正确表达了打开的书、蓝色尖拱门、山境和单个金色灯笼，但没有遵守简化合同：门框仍有大量火焰分叉，门内存在超过两颗的星点和微粒。洋红背景可被本地 helper 转为 Alpha，但源背景并非严格统一色，去色后仍可见细洋红边，因此不能放大为正式母版。

## 技术检查

| 检查项 | 结果 | 判定 |
|---|---|---|
| 文件格式 | PNG | Pass |
| 像素尺寸 | `1196×1315 px` | Source only |
| 色彩模式 | 源图 RGB；去色后 RGBA | Alpha 管线可行 |
| ICC profile | 无 | Fail |
| DPI 元数据 | 无 | Fail |
| 源图背景 | 四角像素不一致，约为 `#EE09D6` 至 `#F40FDA` 等 | Fail；不是真正单一 `#FF00FF` |
| 去色工具采样 Key | `#FA03E5` | Recorded |
| Alpha 边界 | `x=75..1116, y=32..1285` | Recorded |
| 透明角 | 四角均为 `(0,0,0,0)` | Pass |
| Alpha 范围 | `0..255` | Pass |
| 边缘 | `edge-contract 1` 后仍有细洋红边 | Fail |
| 母版规格 | 未建立 | Blocked by visual and source Gate |

## 视觉检查

### 保留项

- 一本书、一个尖拱门和一盏灯的主关系成立。
- 蓝金品牌语言、纵向构图和深色书本外轮廓成立。
- 没有文字、人物、宝剑、龙、Logo 或具体 IP 元素。

### 拒绝项

1. 门框每侧的火焰卷须和分叉明显多于约定的 3 条粗连接带。
2. 门内有两颗主星之外的多个细小星点和微粒。
3. 背景不是严格统一洋红色，导致去色边缘不够干净。
4. 原图尺寸、ICC 和 DPI 不满足母版建立条件。

## 重试记录

- 第一次定向编辑：图像服务网络错误，无输出。
- 第二次定向编辑：图像服务网络错误，无输出。
- 收紧约束后重新生成：图像服务网络错误，无输出。

根据 `imagegen` skill，内置生成路径不可用时，切换 CLI/API 路径需要用户显式确认且本地需配置 `OPENAI_API_KEY`。在获得确认前，本轮停止生成，不用失败稿绕过 Gate。

## 下一步 Gate

1. 恢复 built-in `image_gen` 后按 v4 的两个单一修正重新生成；或由用户显式确认 CLI fallback。
2. 新候选先通过门框复杂度、星点数量和纯色背景检查。
3. 再执行本地去色、Alpha 边缘、深浅底色和 200px 检查。
4. 视觉与源图 Gate 都通过后，才建立 `6000×6600 / 300 dpi / RGBA sRGB` 母版。
