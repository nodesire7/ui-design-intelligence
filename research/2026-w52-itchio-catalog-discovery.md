# itch.io — Catalog discovery / 游戏目录发现

- Category / 分类: Game platform, catalog, mobile web
- Official URL / 官方地址: https://itch.io/games
- Repository or demo / 仓库或演示: public production listing above; no source repository reviewed
- Creator / 团队: itch.io
- Access date / 访问日期: 2026-12-27
- Evidence reviewed / 检查证据: public page text and links, not rendered screenshots or executed tasks
- License and attribution / 许可与署名: itch.io and respective creators retain rights; links only, no artwork or code copied.

## Context / 项目背景
Large game catalog where users differ by platform, price, input device and play preferences. / 大型独立游戏目录的用户设备、预算、输入方式和玩法偏好各异。

## Intended users and tasks / 用户与任务
Known-item finders, exploratory players, players with accessibility/device requirements. / 精确查找、探索式浏览、设备与无障碍需求用户。

## Information architecture / 信息架构
Observed public extraction groups platform, AI assistance, price, recency, genre, input, session duration, multiplayer and accessibility; sort and count are also present. / 公开文本可确认上述筛选分组、排序和结果数量。先满足能否玩，再满足想玩什么；不要把所有标签等权呈现。

## Layout and grid / 布局与网格
The extracted content orders facets before results. Actual grid columns and visual order were not measured. Proposed desktop model: stable facets, result toolbar, cover grid; narrow screens: explicit filter entry and reflowed cards. / 实际网格未测；建议桌面分区，移动端重排而非挤压。

## Typography / 字体排版
Proposed: game title stronger than creator and genre; price and playability readable without image; truncate secondary labels only with full accessible names. / 标题优先，次级信息降权但可读。未测原站字号。

## Color roles / 色彩角色
Use artwork as visual interest; reserve accent for selected filters and primary actions, use text for status. / 让封面承担视觉，强调色表达筛选与动作。未测原站色彩。

## Spacing and whitespace / 间距与留白
Group gap larger than item gap; keep a consistent metadata baseline, do not wrap every label in a colored pill. / 组间距大于组内，元数据基线一致，避免标签堆积。未测原站间距。

## Components / 组件
Facet group, sort control, result count, game tile, active-filter summary and reset. First three are visible in extracted content; active-filter summary/reset are proposed for adoption, not confirmed production features. / 明确区分已观察与建议。

## Interaction and motion / 交互与动效
Proposed state contract: encode shareable filters and sort in URL, preserve detail/back location, cancel stale requests, announce result updates, keep loading geometry stable. / 建议状态可分享、可撤销、可返回；加载不跳动。未执行原站交互。

## Responsive behavior / 响应式表现
Test 1440/1024/390 and 320 CSS px reflow; use a labeled filter panel with active count, keyboard escape and focus restore. / 测试不同视口、面板关闭与焦点恢复。原站移动端未实测。

## What works and why / 优点及原因
Observed meaningful facets (input, session length, accessibility) help distinguish playable games from merely attractive ones. / 筛选维度与真实可玩性相关，信息密度有任务价值。

## Weaknesses and tradeoffs / 缺点与取舍
Long facet inventory creates potential scanning overhead; grouping, ranking and progressive disclosure need usability testing. / 长筛选列表可能提高扫描成本；不是已确认的移动端缺陷。

## Reusable principles / 可复用原则
1. Prefer feasibility filters (platform, input, accessibility) before taste filters. / 先可用性后偏好。
2. Show scope and undo next to results. / 结果旁显示范围与撤销。
3. Preserve selection and return position. / 保留选择与返回位置。
4. No cover-only access to essential information. / 核心信息不依赖封面。

## Unsuitable contexts / 不适用场景
Small catalogs and single-product pages do not require deep facet trees. / 小目录和单产品页避免照搬复杂筛选。

## Evidence and source links / 证据与来源
- itch.io public catalog: https://itch.io/games (2026-12-27)
- W3C reflow and pointer target requirements: https://www.w3.org/TR/WCAG22/ (2026-12-27)
- Local HTTP attempt to itch.io failed DNS resolution on 2026-12-27. No screenshot, accessibility or responsive pass claimed. / 本地 DNS 失败，未完成渲染和操作验收。

## Bilingual summary / 双语总结
中文：大型目录需要有意义的密度，核心是让用户知道哪些结果可用、当前筛选是什么以及怎样撤销，而不是消除所有信息。
English: A large catalog needs purposeful density. Make feasibility, active scope and reversibility clear rather than removing every secondary detail.
