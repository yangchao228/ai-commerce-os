# TP-D05 源图、本地 Alpha 与母版 QA

## 样本

- 设计：`TP-D05 Moonlit Astrolabe Navigator`
- 方向：`A - Moonlit Astrolabe Lantern`
- 源图：[`../../../../products/tp-d05-moonlit-astrolabe-navigator-flat-magenta-source-v1.png`](../../../../products/tp-d05-moonlit-astrolabe-navigator-flat-magenta-source-v1.png)
- 本地 Alpha v1：[`../../../../products/tp-d05-moonlit-astrolabe-navigator-local-alpha-v1.png`](../../../../products/tp-d05-moonlit-astrolabe-navigator-local-alpha-v1.png)
- 本地 Alpha v2：[`../../../../products/tp-d05-moonlit-astrolabe-navigator-local-alpha-v2.png`](../../../../products/tp-d05-moonlit-astrolabe-navigator-local-alpha-v2.png)
- 母版：[`../../../../products/tp-d05-moonlit-astrolabe-navigator-master-6000x6600-300dpi-v2.png`](../../../../products/tp-d05-moonlit-astrolabe-navigator-master-6000x6600-300dpi-v2.png)
- TeePublic 候选文件：[`../../../../products/tp-d05-moonlit-astrolabe-navigator-teepublic-6000x6600-150dpi-v2.png`](../../../../products/tp-d05-moonlit-astrolabe-navigator-teepublic-6000x6600-150dpi-v2.png)
- 检查日期：2026-07-23

## 结论

- 视觉方向：Pass
- 背景合同：Pass with warning
- 本地 Alpha：Pass with warning，采用 v2 作为主候选
- 母版与 TeePublic 文件：Pass with warning
- 当前决策：`LOCAL_ASSET_GATE_PASS_WITH_WARNINGS_TRUE_REVERSE_PENDING`

源图符合 TP-D05 方向 A：蓝金圆形 astrolabe / celestial navigation tool、中心 alidade / 指针、底部金色小灯、顶部月牙和有限星图刻度均清楚；未见文字、伪文字、人物、龙、moth、剑、书门、远山门洞、品牌 Logo、NASA、Avatar / ATLA、Dungeons & Dragons、zodiac signs、tarot、skull、crystal 或明显 stock compass emblem。200px 预览仍能读出圆环、中心指针、小灯和月牙。

主要警告有两个：第一，ChatGPT 源图背景不是严格纯 `#FF00FF`，边框有 185 种相近洋红色且只有 1 个精确 `#FF00FF` 像素；第二，母版从 `1196×1315 px` 源图确定性放大到 `6000×6600 px`，印刷尺寸合格但不会增加真实源细节。v1 本地 Alpha 后仍有 2227 个洋红类不透明像素；v2 额外按阈值移除全部洋红类像素，未见主体被明显误删，因此 v2 作为后续候选。

## 技术记录

| 项目 | 结果 |
|---|---|
| 源文件格式 | PNG / RGB / `1196×1315 px` |
| 源文件 SHA-256 | `96f281f64709ea107afdac2a27e8be836809e767a9fdc9a8f350a004559a0074` |
| 背景合同 | `requested_flat_#FF00FF_but_actual_non_uniform_magenta` |
| 源图边框唯一颜色数 | `185` |
| 精确 `#FF00FF` 像素 | `1` |
| v1 本地 Alpha 状态 | `LOCAL_ALPHA_CREATED_WITH_NON_UNIFORM_MAGENTA_WARNING` |
| v1 残留洋红类不透明像素 | `2,227`，占比 `0.001416` |
| v2 本地 Alpha 文件 | PNG / RGBA / `1196×1315 px` / 300 dpi / sRGB |
| v2 本地 Alpha SHA-256 | `158a7f323bd9367ddc1cf0f0e10792ef638eabc397c3507146b5b06c8e4a9e21` |
| 背景连通像素移除 | `915,098`，占比 `0.58185` |
| v2 全局洋红类像素移除 | `917,325`，最终残留 `0` |
| v2 透明像素占比 | `0.58327` |
| 前景 bbox | `[59, 44, 1130, 1281]` |
| 透明角 | `[0, 0, 0, 0]` |
| 母版 | `6000×6600 px / 300 dpi / RGBA / sRGB` |
| TeePublic 候选 | `6000×6600 px / 150 dpi / RGBA / sRGB` |
| 母版 SHA-256 | `d036421895c8ade4d925d1018cedb2dab47ab7b0e9e4d95c611c06a3bdbf076e` |
| TeePublic 候选 SHA-256 | `6f48a0ffbf214797ffc8e93d26de308f479cb02806ef0501fcf6e2b8e5d7041e` |

## 技能校验

| 文件 | 状态 | 说明 |
|---|---|---|
| [`../../../../products/tp-d05-moonlit-astrolabe-navigator-master-6000x6600-300dpi-v2.validation.json`](../../../../products/tp-d05-moonlit-astrolabe-navigator-master-6000x6600-300dpi-v2.validation.json) | `PASS_WITH_WARNING` | `technical_pass=true`，`fidelity_pass=true`，`source_detail_warning=true` |
| [`../../../../products/tp-d05-moonlit-astrolabe-navigator-teepublic-6000x6600-150dpi-v2.validation.json`](../../../../products/tp-d05-moonlit-astrolabe-navigator-teepublic-6000x6600-150dpi-v2.validation.json) | `PASS_WITH_WARNING` | `technical_pass=true`，`fidelity_pass=true`，`source_detail_warning=true` |

关键指标：

- `source_effective_dpi`: `59.8`
- `candidate_effective_dpi`: `300.0`
- `bbox_max_delta`: `0.0020172798216275822`
- `alpha_roundtrip_mae`: `0.47971247631522057`
- `black_composite_roundtrip_mae`: `0.9869440170233691`
- `white_composite_roundtrip_mae`: `1.051053575288986`
- `black_composite_ahash_distance`: `1`
- `white_composite_ahash_distance`: `0`

## 预览

- 源图 200px：[`previews/TP-D05-flat-magenta-source-v1-200.png`](previews/TP-D05-flat-magenta-source-v1-200.png)
- Alpha v1 深浅底总览：[`previews/TP-D05-local-alpha-v1-contact-sheet.jpg`](previews/TP-D05-local-alpha-v1-contact-sheet.jpg)
- Alpha v2 200px：[`previews/TP-D05-local-alpha-v2-200.png`](previews/TP-D05-local-alpha-v2-200.png)
- Alpha v2 深浅底总览：[`previews/TP-D05-local-alpha-v2-contact-sheet.jpg`](previews/TP-D05-local-alpha-v2-contact-sheet.jpg)
- 母版 v2 200px：[`previews/TP-D05-master-v2-200.png`](previews/TP-D05-master-v2-200.png)
- 母版 v2 深浅底总览：[`previews/TP-D05-master-v2-contact-sheet.jpg`](previews/TP-D05-master-v2-contact-sheet.jpg)

## 风险与下一步

- v2 已清除洋红类背景像素，但源图本身有少量粉紫装饰弧线；当前判断它们属于画面装饰，不是背景残边，上传后仍需复核 TeePublic 官方预览。
- 低源分辨率警告必须保留，不把 `6000×6600` 母版描述成新增真实细节。
- 公开相似表达初筛另见 [`../ip/2026-07-23-tp-d05-public-similarity-screening.md`](../ip/2026-07-23-tp-d05-public-similarity-screening.md)，但它不替代上传式 Google Lens / TinEye 真反向图片复查。
- TP-D05 已改为条件发布：官方商品预览和用户手工确认仍需在发布前完成，上传式 Google Lens / TinEye 真反向图片复查后置为发布后 24-48 小时内批量补检。
