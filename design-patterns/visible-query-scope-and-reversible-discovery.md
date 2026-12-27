# Visible query scope and reversible discovery / 查询范围可见与可逆发现

## Problem / 问题
A user changes scope or filters, opens a detail, and loses the context that produced the result. Hidden state causes more confusion than a visibly dense toolbar. / 筛选后进入详情丢失上下文，隐藏状态比有组织的工具栏更容易造成困惑。

## Context / 适用场景
Game/media catalogs, analytics, enterprise tables, archives and search interfaces. / 游戏、影视、分析、企业表格、档案与搜索。

## State model / 状态模型
- Shareable query: object/site, search term, facets, sort, time window, pagination where appropriate. / 可分享查询包含对象、搜索、筛选、排序、时间与必要页码。
- Local UI state: open panel, focus and scroll position; restore on detail/back where appropriate. / 本地界面状态保留面板、焦点与滚动。
- Distinguish selected records from filtered records; bulk actions must show exact scope. / 选中记录与筛选结果不同，批量操作明确范围。
- Never encode secrets, sensitive personal data or privileged access tokens in URLs. / URL 不存秘密或敏感个人信息。

## Layout / 布局
One result toolbar: scope summary, result count, sort, filter entry, clear. Keep global navigation separate. / 结果工具栏承载范围、数量、排序、筛选与清除；全局导航另设。
Mobile: show filter label and selected count, collapse long facets into a labeled panel, retain direct route to results. / 手机端收纳长筛选并保留结果入口。

## Interaction / 交互
For immediate filters, debounce where needed, cancel or ignore stale requests, update count and keep focus stable. For expensive queries use an explicit apply action and distinguish draft from committed filters. / 实时筛选处理旧请求；高成本查询使用明确应用按钮并区分草稿与生效状态。
Define loading, no results, failure, invalid parameters, disabled/permission states and reset. Empty results offer a clear recovery action; failures do not masquerade as zero. / 定义完整状态，失败不伪装成零结果。
Known-item search stays available alongside AI discovery; direct task links remain available when animation is disabled. / 精确搜索与探索并存；关闭动效仍可完成任务。

## Visual rules / 视觉规则
Typography before boxes; strongest visual weight on the result and active query; secondary facets quieter. Use text labels and accessible selected states, not color alone. / 先排版后容器，重点突出结果与范围，状态不能只靠颜色。
Suggested group spacing 16–24 px and item spacing 8–12 px as starting tokens, not measured source values. / 间距仅为建议起点。

## Evidence / 证据
- itch.io public catalog: https://itch.io/games
- Carbon data table: https://www.carbondesignsystem.com/building-blocks/core/components/data-table/guidelines
- Umami product docs: https://docs.umami.is/docs
- Pentagram query example: https://www.pentagram.com/archive/results?color=fdcf30
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
Accessed 2026-12-27. Public source-based synthesis, not a verified usability improvement. / 来源综合，未实证效率提升。

## Acceptance checklist / 验收清单
- Apply three facets, remove one and reset all; scope and results stay consistent. / 多条件可逐个撤销及全部清除。
- Copy a safe query URL to a new tab; equivalent query appears. / 安全查询可分享。
- Open detail and return; filter and relevant scroll/focus state survive. / 返回保留条件与位置。
- Simulate slow responses in reverse order; only the newest query wins. / 模拟请求竞态。
- Test keyboard, touch, reduced motion and 390px/320 CSS px where applicable. / 键盘、触控、减少动效与窄屏。
- Test bulk actions and permission failure without unintended scope expansion. / 验证批量范围和权限失败。
- No test is marked passed without direct execution. / 未执行不标记通过。

## Bilingual summary / 双语总结
中文：筛选与搜索不是独立控件，而是结果的上下文；让上下文可见、可恢复、可撤销。
English: Filters and search are the context of a result, not isolated controls. Make that context visible, recoverable and reversible.
