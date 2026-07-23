# TP-D04 源图、本地 Alpha 与母版 QA

## 样本

- 设计：`TP-D04 Celestial Moth Apothecary`
- 方向：`A — Lantern Moth Apothecary Sigil`
- 源图：[`../../../../products/tp-d04-celestial-moth-apothecary-flat-magenta-source-v1.png`](../../../../products/tp-d04-celestial-moth-apothecary-flat-magenta-source-v1.png)
- 本地 Alpha：[`../../../../products/tp-d04-celestial-moth-apothecary-local-alpha-v1.png`](../../../../products/tp-d04-celestial-moth-apothecary-local-alpha-v1.png)
- 母版：[`../../../../products/tp-d04-celestial-moth-apothecary-master-6000x6600-300dpi-v1.png`](../../../../products/tp-d04-celestial-moth-apothecary-master-6000x6600-300dpi-v1.png)
- TeePublic 候选文件：[`../../../../products/tp-d04-celestial-moth-apothecary-teepublic-6000x6600-150dpi-v1.png`](../../../../products/tp-d04-celestial-moth-apothecary-teepublic-6000x6600-150dpi-v1.png)
- 检查日期：2026-07-22

## 结论

- 视觉方向：Pass
- 背景合同：Pass with warning
- 本地 Alpha：Pass with warning
- 母版与 TeePublic 文件：Pass with warning
- 当前决策：`LOCAL_ASSET_GATE_PASS_WITH_WARNINGS_TRUE_REVERSE_PENDING`

这张源图符合 TP-D04 方向 A 的核心要求：一只正面展开的蓝金 moth、中心金色灯笼 / 药瓶身体、顶部月牙、少量药草和星点；未见文字、伪文字、skull、tarot、sacred geometry、alchemy symbols、pentagram、crystals、人物、品牌 Logo 或明显现成 clipart。200px 预览仍能读出 moth 外轮廓、中心灯体和月牙。

主要警告有两个：第一，ChatGPT 输出的背景不是严格纯 `#FF00FF`，边框存在 263 种相近洋红色；第二，最终母版是从 `1196×1315 px` 源图确定性放大，印刷尺寸合格但不会增加真实源细节。

## 技术记录

| 项目 | 结果 |
|---|---|
| 源文件格式 | PNG / RGB / `1196×1315 px` |
| 源文件 SHA-256 | `f7a1999cba511280416fd8eb4256cc1eaa4c8371abef6ffa3febdf62b510b32e` |
| 背景合同 | `requested_flat_#FF00FF_but_actual_non_uniform_magenta` |
| 源图边框唯一颜色数 | `263` |
| 精确 `#FF00FF` 像素 | `0` |
| 本地 Alpha 文件 | PNG / RGBA / `1196×1315 px` / 300 dpi / sRGB |
| 本地 Alpha SHA-256 | `48465e26f7d41f977533d7d2ef3e107571d2512840f44a8376e5d6631914edbd` |
| 背景连通像素移除 | `1,106,286`，占比 `0.7034` |
| 前景 bbox | `[68, 182, 1129, 1137]` |
| 透明角 | `[0, 0, 0, 0]` |
| 残留洋红类不透明像素 | `1,656`，占比 `0.00105`；预览未见明显残边 |
| 母版 | `6000×6600 px / 300 dpi / RGBA / sRGB` |
| TeePublic 候选 | `6000×6600 px / 150 dpi / RGBA / sRGB` |
| 母版 SHA-256 | `96afbf44e57264e97643b55a0cd7a17fed42ce0a5b20ae4a89bc8336635f6003` |
| TeePublic 候选 SHA-256 | `642b7f9cad82e48c7f041bf5bfb3ab3f0ea7f7ceeabe91ea48f22b3c2dda4f88` |

## 技能校验

| 文件 | 状态 | 说明 |
|---|---|---|
| [`../../../../products/tp-d04-celestial-moth-apothecary-master-6000x6600-300dpi-v1.validation.json`](../../../../products/tp-d04-celestial-moth-apothecary-master-6000x6600-300dpi-v1.validation.json) | `PASS_WITH_WARNING` | `technical_pass=true`，`fidelity_pass=true`，`source_detail_warning=true` |
| [`../../../../products/tp-d04-celestial-moth-apothecary-teepublic-6000x6600-150dpi-v1.validation.json`](../../../../products/tp-d04-celestial-moth-apothecary-teepublic-6000x6600-150dpi-v1.validation.json) | `PASS_WITH_WARNING` | `technical_pass=true`，`fidelity_pass=true`，`source_detail_warning=true` |

关键指标：

- `bbox_max_delta`: `0.0020228539576365653`
- `alpha_roundtrip_mae`: `0.3589836845250963`
- `black_composite_roundtrip_mae`: `1.170201262340459`
- `white_composite_roundtrip_mae`: `1.09677441916655`
- `black_composite_ahash_distance`: `0`
- `white_composite_ahash_distance`: `0`

## 预览

- 源图 200px：[`previews/TP-D04-flat-magenta-source-v1-200.png`](previews/TP-D04-flat-magenta-source-v1-200.png)
- Alpha 200px：[`previews/TP-D04-local-alpha-v1-200.png`](previews/TP-D04-local-alpha-v1-200.png)
- Alpha 深浅底总览：[`previews/TP-D04-local-alpha-v1-contact-sheet.jpg`](previews/TP-D04-local-alpha-v1-contact-sheet.jpg)
- 母版 200px：[`previews/TP-D04-master-v1-200.png`](previews/TP-D04-master-v1-200.png)
- 母版深浅底总览：[`previews/TP-D04-master-v1-contact-sheet.jpg`](previews/TP-D04-master-v1-contact-sheet.jpg)

## 风险与下一步

- 背景不是精确纯洋红，但本地去底结果通过透明角、深浅底和 200px 目测；上传后仍需检查 TeePublic 官方预览是否出现洋红残边。
- 低源分辨率警告必须保留，不把 6000×6600 母版描述成新增真实细节。
- 公开相似表达初筛见 [`../ip/2026-07-22-tp-d04-public-similarity-screening.md`](../ip/2026-07-22-tp-d04-public-similarity-screening.md)。
- 仍需用户手工完成上传式 Google Lens / TinEye 真反向图片复查；未完成前不进入最终发布批准。
