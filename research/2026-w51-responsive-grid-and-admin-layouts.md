# Responsive grid and open-source admin layouts / 响应式网格与开源后台布局

- Category / 分类: Admin dashboards, SaaS, component libraries, responsive systems / 后台、SaaS、组件库、响应式系统
- Access date / 访问日期: 2026-12-20
- Evidence / 证据: original GitHub repository descriptions and official MUI Grid/spacing documentation. No independent rendered browser test was completed.
- Attribution / 署名: shadcn-admin by satnaing; Square UI by zerostaticthemes; MUI documentation by MUI team.
- License / 许可: shadcn-admin repository states MIT. Verify each dependency and asset license independently. Square UI repository license must be checked at the source before reuse.

## Context / 背景

Dashboard starters accelerate implementation, but often ship many screens and widgets that can create a feature-inventory homepage. MUI's responsive Grid API provides layout primitives, not information architecture. / 后台模板能加快实现，但容易把大量页面和组件堆到首页。MUI Grid 解决布局，不解决信息优先级。

## Evidence / 证据

- shadcn-admin: https://github.com/satnaing/shadcn-admin — repository describes a shadcn + Vite admin UI, responsiveness and accessibility goals, and MIT license; demo URL: https://shadcn-admin.netlify.app/
- Square UI: https://github.com/zerostaticthemes/square-ui — repository describes open-source shadcn/ui layouts including dashboards, email, chat, calendar and file manager.
- MUI Grid: https://mui.com/material-ui/react-grid/ — responsive values for columns, size, direction and spacing; known-column layout; Flexbox implementation.
- MUI spacing: https://mui.com/material-ui/customization/spacing/ — default 8px scaling factor.
- MUI responsive UI: https://mui.com/material-ui/guides/responsive-ui/

## Layout and hierarchy / 布局与层级

Start with one primary task surface. Global navigation, page context and optional detail are separate semantic regions. Do not elevate every template module into primary navigation. / 主工作区优先；全局导航、页面上下文、辅助详情分开；不要让每个模板模块都占一级入口。

## Typography, color and spacing / 排版、色彩与间距

The repository summaries do not support exact font or color measurements. Define semantic tokens and use a spacing scale consistently. MUI's 8px default is a useful baseline, not a universal requirement. / 仓库摘要不足以确认具体字体和颜色；建议定义语义令牌并统一间距。8px 可作为起点，不是硬性标准。

## Interaction / 交互

Test the actual demo: filters, table sorting, pagination, dialogs, form validation, keyboard focus, empty/loading/error states. A component appearing in a template does not prove the full state flow is implemented. / 实测筛选、排序、分页、弹窗、表单、键盘焦点和各类状态；组件存在不代表流程完整。

## Responsive / 响应式

Use breakpoints to change column count, content order and region visibility. On narrow screens, choose a drawer, separate detail route or stacked layout based on task frequency. Check 390px and 768px layouts and 200% zoom. / 断点下调整列数、内容顺序与区域显隐；小屏根据任务频率选择抽屉、详情页或纵向布局。

## Strengths and weaknesses / 优缺点

Strengths: inspectable source, reusable patterns, explicit layout APIs. Weaknesses: starter breadth can create navigation overload; a clean grid can still organize irrelevant content; real interaction and accessibility must be verified. / 优点：源码可审查、模式可复用、布局 API 明确。缺点：模板功能多易造成导航拥挤；网格整齐不代表内容正确；交互与无障碍需实测。

## Reusable principles / 可复用原则

1. Define task hierarchy before component selection. / 先任务层级，再组件。
2. Keep one dominant work surface. / 保持一个主工作面。
3. Treat spacing as a tokenized system, not one-off margins. / 间距令牌化。
4. Recompose mobile layouts rather than shrinking desktop columns. / 移动端重组，不缩小桌面。
5. Validate states and tasks in the live demo. / 在真实演示中验收状态和任务。

## Bilingual summary / 双语总结

中文：开源后台模板是实现参考，不是信息架构答案。先明确用户任务，再选择布局组件；通过断点重组内容，并在真实演示中检查交互状态。

English: Open-source admin starters are implementation references, not information-architecture answers. Define user tasks first, choose layout primitives second, recompose at breakpoints, and validate interaction states in the live demo.
