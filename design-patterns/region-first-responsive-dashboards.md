# Region-first responsive dashboards / 区域优先的响应式仪表盘

## Problem / 问题

Dashboards become noisy when global navigation, page controls, filters, KPIs, charts and details all compete at the same visual level. On mobile, shrinking desktop columns creates cramped tables and unclear navigation. / 全局导航、页面操作、筛选、KPI、图表和详情争抢同一层级；移动端缩小桌面列会造成拥挤与导航不清。

## Context / 适用场景

SaaS, admin systems, enterprise portals, analytics, monitoring and game/platform operations. / SaaS、后台、企业门户、分析监控与游戏平台运营。

## Structural model / 结构模型

1. Global navigation: product areas and account context only. / 全局导航只放产品区域和账户上下文。
2. Page header: title, scope and one primary action. / 页面头部放标题、范围和一个主操作。
3. Main work surface: the table, chart or workflow that answers the page's main question. / 主工作区承载回答核心问题的表格、图表或流程。
4. Supporting context: filters, secondary metrics and explanations, visually quieter but still discoverable. / 辅助上下文视觉降权但可发现。
5. Detail layer: optional side pane, drawer or route; avoid nested cards and competing scroll containers. / 详情使用侧栏、抽屉或独立路由，避免卡片套卡片和多重滚动。

## Responsive rules / 响应式规则

- Reflow columns and order based on content pressure, not device labels. / 根据内容压力重排，而非按设备标签。
- Keep the primary action visible and reachable. / 主操作保持可见可达。
- Convert secondary navigation to an explicitly labeled drawer or route. / 次级导航明确收纳。
- For dense tables, prioritize essential columns and preserve access to the rest through row details or purposeful horizontal scroll. / 表格优先关键列，其余进入行详情或受控横向滚动。
- Keep active filters and sort state visible and reversible. / 筛选与排序状态可见、可撤销。

## Visual rules / 视觉规则

- Use a consistent spacing scale; MUI's default 8px scale is one documented example, not a universal requirement. / 使用统一间距比例尺，8px 是可选参考。
- Reserve saturated accent colors for primary actions, selection and meaningful status. / 强调色用于主操作、选中和语义状态。
- Use typography and whitespace to establish groups before adding borders or surfaces. / 先用排版和留白分组，再加边框与背景。
- Keep chart encoding distinct from UI decoration; always label units and time ranges. / 图表编码与装饰区分，标注单位和时间范围。

## Interaction and accessibility / 交互与无障碍

- Define loading, empty, stale, error, success, disabled and permission states. / 定义完整状态。
- Support keyboard operation, visible focus, semantic labels and reduced motion. / 支持键盘、焦点、语义标签与减少动效。
- Never hide critical alerts or destructive-action consequences for visual minimalism. / 不为极简隐藏关键告警与破坏性操作后果。

## Evidence / 证据

- Linear UI refresh: consistent headers and controls, quieter navigation. https://linear.app/changelog/2026-03-12-ui-refresh
- MUI Grid: responsive columns, sizes and spacing. https://mui.com/material-ui/react-grid/
- MUI spacing: default 8px scale. https://mui.com/material-ui/customization/spacing/
- shadcn-admin: inspectable open-source dashboard starter. https://github.com/satnaing/shadcn-admin
- Square UI: multi-layout open-source collection. https://github.com/zerostaticthemes/square-ui
- Evidence accessed 2026-12-20; no independent browser test completed.

## Acceptance checklist / 验收清单

- Can a user state the page's primary question within five seconds? / 五秒内能说出页面核心问题？
- Is there one obvious primary action? / 是否只有一个清晰主操作？
- Are filters and active state visible? / 筛选状态是否可见？
- Are nested surfaces and duplicate labels removed? / 是否去除嵌套容器和重复标签？
- Does mobile recompose rather than squeeze? / 移动端是否重组而非挤压？
- Can keyboard users reach every action and recover focus? / 键盘用户能否操作并恢复焦点？
- Are charts meaningful without relying on color alone? / 图表是否不依赖颜色单独传达信息？
- Were desktop, tablet and mobile screenshots and task flows actually tested? / 是否真实截图并测试任务流程？

## Bilingual summary / 双语总结

中文：先划分区域职责，再分配视觉权重。主工作区回答一个核心问题，辅助信息按需呈现；移动端改变结构，不要压缩桌面界面。

English: Define region ownership before visual styling. Let the main work surface answer one primary question, disclose supporting information when needed, and change the structure—not merely the scale—on mobile.
