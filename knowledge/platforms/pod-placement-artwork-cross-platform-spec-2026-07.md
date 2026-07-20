# TeePublic 优先的可复用 POD 图案母版标准

- 核验日期：2026-07-20
- 当前默认平台：TeePublic
- 适用范围：TeePublic T-Shirt 等商品的标准正面独立图案（placement artwork）；Printful、CJdropshipping 仅作为未来复用目标
- 不适用范围：满版印花、裁片印花、刺绣、内领标、手机壳、杯子、海报和其他必须使用产品模板的品类
- 置信度：TeePublic、Printful 为高；CJdropshipping 通用门槛为中，具体 SKU 仍需在设计器中复核

## 结论

当前 SOP、机会评分和实验结论只针对 TeePublic。项目先完成 TeePublic 设计、文件和发布 Gate，同时保留一份质量足够的可复用母版；Printful 或 CJdropshipping 只有在各自业务流程选择具体 SKU 后，才从母版生成平台派生文件。不能把未来可复用写成三个平台已经验证。

## 官方要求与边界

| 平台 | 已核实要求 | 项目解释 |
|---|---|---|
| TeePublic | 高分辨率透明 PNG、150 dpi；最低 1500×1995 px，外部透明像素不计；启用全部商品至少 5000×5500 px；PNG 使用 RGB | 母版的非透明主体边界按至少 5000×5500 px 控制，不能只看透明画布尺寸 |
| Printful | 文件需匹配实际印刷尺寸；DTG 至少 150 dpi，DTFlex 建议 300 dpi；推荐 sRGB；半透明阴影、辉光和淡出在深色服装上可能异常；文件上限 200 MB、单边 20000 px | 统一使用 300 dpi 母版，避免大面积半透明效果；发布前进入具体产品的 File guidelines / Design Maker 检查 |
| CJdropshipping | 通用 POD 教程要求设计图片大于 1000×1000 px；每个 POD 商品的可印区域固定 | 母版像素足够，但必须先选择具体 SKU，再在 CJ 设计器中检查位置、缩放和裁切；公开通用资料不足以证明所有 SKU 共用同一 DPI、比例或透明规则 |

## TeePublic 优先的可复用母版 Profile v1.0

- 文件：PNG
- 色彩：RGB，嵌入 sRGB IEC61966-2.1
- 透明：RGBA，外部背景真实 Alpha
- 目标母版画布：`6000×6600 px`，比例 `10:11`
- 目标元数据：`300 dpi`
- 非透明主体边界：至少 `5000×5500 px`
- 主体占画布：约 `84%–88%`，同时保留完整安全边距
- Alpha 使用：背景和正常抗锯齿边缘可透明；主体内部禁止大面积半透明辉光、阴影或淡出
- 缩略图：`200×200` 下主体仍可辨识
- 底色：Black、Navy、Dark Heather、White 均需预览
- 细节：避免发丝线、孤立微粒和依赖半透明度才能成立的效果
- 合规：无未经许可的角色、Logo、作品名、商标短语、名人肖像或在世艺术家专属风格模仿

`6000×6600 / 300 dpi` 是项目内部的可复用母版标准，不是三个平台共同发布的官方统一规格。当前只从它生成 TeePublic 发布文件；未来平台启用后再按具体 SKU 生成派生文件。

## 平台派生文件

### TeePublic

- 从母版导出透明 RGB(A) PNG。
- 保持非透明主体边界至少 `5000×5500 px`。
- 写入 `150 dpi` 元数据并在当日上传器复核实际启用商品。
- 检查默认颜色、位置、比例和不适配商品。

### Printful（未来启用时）

- 使用具体商品的 File guidelines 或模板确定实际印刷区域。
- 默认从 300 dpi 母版生成；DTFlex 和细节型设计不降到 150 dpi。
- 删除大面积半透明辉光、drop shadow 和 fade-to-transparent 效果。
- 在 Design Maker 中检查深浅底色、白色底墨和小尺码缩放。

### CJdropshipping（未来启用时）

- 先冻结中国生产 / 发货的具体 POD SKU。
- 在 CJ Design Layer 中上传母版，按固定印刷区调整比例与位置。
- 图片保持大于 `1000×1000 px`；若 SKU 提供更具体模板或客服规格，以 SKU 规格为准。
- 未完成实物样品或客服规格确认前，不把颜色、印花尺寸和边缘效果写成已验证。

## 来源

- [TeePublic：Designing for Specific Product Dimensions](https://teepublic.zendesk.com/hc/en-us/articles/4409831531031-Designing-for-Specific-Product-Dimensions)
- [TeePublic：RGB or CMYK](https://teepublic.zendesk.com/hc/en-us/articles/115013698627-Does-my-design-have-to-be-in-RGB-or-CMYK)
- [Printful：150 与 300 DPI](https://help.printful.com/hc/en-us/articles/360014067019-Is-there-a-difference-in-quality-between-150-and-300-DPI)
- [Printful：DPI、分辨率和实际尺寸](https://help.printful.com/hc/en-us/articles/360014007920-What-is-DPI-resolution-and-actual-print-file-size)
- [Printful：Color Matching Disclaimer](https://help.printful.com/hc/en-us/articles/360014007700-Color-Matching-Disclaimer)
- [Printful：半透明设计风险](https://help.printful.com/hc/en-us/articles/360019930999-Why-does-my-design-look-different-from-what-I-intended)
- [Printful：最大文件尺寸](https://help.printful.com/hc/en-us/articles/360014066319-What-is-the-maximum-file-size-of-a-print-file)
- [CJdropshipping：POD 使用教程](https://cjdropshipping.com/help-center?keyWord=POD&navType=search&searchType=content)
- [CJdropshipping：POD FAQ 与固定印刷区](https://cjdropshipping.com/help-center?keyWord=print+on+demand&navType=search&pageNum=1&searchType=faq)

## 可能过期的条件

- 平台调整上传器、印刷方式、文件上限或商品模板。
- Printful 商品从 DTG 切换为 DTFlex，或改变具体 placement。
- CJ 更换供应商、SKU、印刷区域或中国仓生产条件。
- TeePublic 调整全品类尺寸门槛或外部透明像素计算方式。

正式发布前必须重新打开具体商品 / 上传器核对，不以本文件替代当日平台配置。
