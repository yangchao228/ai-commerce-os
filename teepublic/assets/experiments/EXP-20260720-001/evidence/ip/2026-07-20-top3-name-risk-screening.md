# TeePublic Top 3 名称与明显 IP 风险初筛

- 实验：`EXP-20260720-001`
- 日期：2026-07-20
- 范围：`TP-O01`、`TP-O03`、`TP-O04` 的工作名、主要语义及服装相关明显冲突
- 方法：Google 精确短语检索、USPTO Trademark Search 的 Wordmark 查询、公开结果语义复核
- 结论边界：这是上线前初筛，用于淘汰明显高风险表达，不构成法律意见或完整商标清查

## 查询结果

| 候选 | 查询 | 观察事实 | 处理 |
|---|---|---|---|
| TP-O01 | `"Immortal Realm Reading Society"` | Google 精确短语没有返回匹配结果 | 精确组合未发现公开占用，但继续检查组成词 |
| TP-O01 | USPTO Wordmark：`Immortal Realm Reading Society` | 查询会按组成词宽泛返回结果；可见结果中存在仍有效的 `IMMORTAL` 服装类注册，Serial `75934049` | 不把 `Immortal` 用作醒目服装文字或主标题 |
| TP-O01 | `"Celestial Realm Reading Society"` | Google 精确短语没有返回匹配结果；USPTO 可见首批结果未出现完整同名 Wordmark，但查询仍是宽泛匹配 | 改为内部工作名；首轮主视觉不放文字，最终 listing 标题发布前再次复核 |
| TP-O03 | `"Astral Dragon Keeper"` | 搜索语义明显关联 Dungeons & Dragons、Pathfinder、Magic: The Gathering、House of the Dragon 和 `Dragonkeeper` 动画电影 | 当前名称和语义污染过高，不进入设计 |
| TP-O04 | `"Mistbound Realm Explorer"` | `Mistbound` 已与 Guild Wars 世界观的新卡牌项目形成当前公开关联；官方论坛结果可见但自动访问被安全验证拦截 | 当前名称直接淘汰；概念若重做必须完全换名并降低与首件仙山场景的重叠 |

## 推荐候选的风险控制

`TP-O01` 保留“东方幻想读者身份”概念，执行以下限制：

1. 工作名改为 `Celestial Realm Reading Society`，只作为内部概念名。
2. 第一轮生成无文字主视觉，不生成 `Immortal`、`Reading Society` 或其他随机 AI 文字。
3. 画面只使用原创的书、传送门、山形、星轨和灯笼，不引用具体小说、宗门、角色、台词或平台名称。
4. 英文排版、最终标题、Main Tag 和辅助标签在发布前单独清查。
5. 核心画面完成后执行反向图片搜索；没有完成前不得把 IP 审核写为最终 Pass。

## 查询入口

- [Google：Immortal Realm Reading Society 精确短语](https://www.google.com/search?q=%22Immortal+Realm+Reading+Society%22)
- [Google：Celestial Realm Reading Society 精确短语](https://www.google.com/search?q=%22Celestial+Realm+Reading+Society%22)
- [Google：Astral Dragon Keeper 与 Mistbound Realm Explorer](https://www.google.com/search?q=%22Astral+Dragon+Keeper%22+OR+%22Mistbound+Realm+Explorer%22)
- [USPTO Trademark Search](https://tmsearch.uspto.gov/search/search-results)
