# Linear interface refresh / Linear 界面降噪改版

- Category / 分类: Modern SaaS, administrative workflows / 现代 SaaS、后台工作流
- Official URL / 官方地址: https://linear.app/
- Repository or demo / 仓库或演示: https://linear.app/now/behind-the-latest-design-refresh (official design account, not a public source repository)
- Creator / 团队: Linear; design account by Charlie Aufmann and Maxime Heckel
- Access date / 访问日期: 2026-12-13
- Evidence reviewed / 检查证据: official refresh article and changelogs dated 2026-03-12 and 2024-03-27, including published image descriptions; no authenticated app or rendered screenshot test.
- License and attribution / 许可与署名: commercial product, images and brand not copied; original analysis and links only.

## Context / 项目背景
A mature issue-tracking product accumulated controls as workflows expanded. The 2026 refresh addresses consistency and visual competition without discarding task density. / 产品功能增长后，工具栏、图标和分隔线逐渐累积；此次改版减少噪声而非削减必要任务信息。

## Intended users and tasks / 用户与任务
Product teams locate projects, review issues, manage work and navigate documents. Frequent users need rapid scanning and stable control positions. / 产品团队高频检索、查看问题、管理项目与文档，需要稳定位置和快速扫描。

## Information architecture / 信息架构
Keep navigation context, view configuration and work content distinguishable. Consolidate repeated header patterns. / 导航上下文、视图控制、实际工作内容分工。

## Layout and grid / 布局与网格
The official account describes compact tabs and consistent header controls. Prefer one main work surface with subordinate navigation; exact grid dimensions unknown. / 主工作区优先；标签与导航紧凑，不臆测网格数值。

## Typography / 字体排版
Official descriptions support compact tab labels, not an exact type scale. Keep body text and critical labels readable; do not reduce all typography uniformly. / 标签可以紧凑，正文与关键操作不能统一缩小。

## Color roles / 色彩角色
The official account documents a quieter neutral palette and reduced sidebar salience. Reserve accent color for selection and meaningful state; contrast ratios require testing. / 中性色降低框架存在感，强调色用于选择与状态；对比度待测。

## Spacing and whitespace / 间距与留白
Use vertical spacing within navigation groups and softer structural separation. Group spacing should communicate relationships before borders. / 分组依靠间距与弱分隔，避免每组再套卡片。

## Components / 组件
Header, sidebar, tabs, icons and separators are the main redesign subjects. Remove ornamental backgrounds before removing actual action labels. / 先删装饰背景，再检查是否存在无意义控件，保留动作语义。

## Interaction and motion / 交互与动效
Keep actions stable across object types. The release team used feature flags to compare revisions; independent keyboard and animation tests remain pending. / 跨对象动作位置统一，通过开关对照改版前后；键盘与动效未验收。

## Responsive behavior / 响应式表现
No authenticated mobile test. Recommended narrow behavior: hide auxiliary pane behind explicit control, keep primary action and return context. / 小屏建议独立收纳辅助面板，保留主动作和返回上下文。

## What works and why / 优点及原因
The documented approach changes emphasis rather than simply deleting functionality. Consistency reduces unnecessary mental remapping; restrained decoration leaves attention for work data. / 调整视觉权重而非盲目减功能；一致性减少重复学习。

## Weaknesses and tradeoffs / 缺点与取舍
Potential risks: icon-only actions, dim labels, low-contrast boundaries, and hidden navigation discoverability. These are test hypotheses, not confirmed accessibility failures. / 图标无文字、导航过弱、低对比边界均为待测试风险。

## Reusable principles / 可复用原则
1. Prioritize task content above chrome. / 工作数据优先于框架。
2. Keep control location consistent across related views. / 同类视图操作位置统一。
3. Remove redundant separators and badges before reducing necessary data. / 先删多余分隔与徽标，再谈信息精简。
4. Separate visual glyph size from interactive hit area. / 图标尺寸与点击范围分开。
5. Compare old/new task flows behind reversible feature flags. / 用可回退开关比较任务流程。

## Unsuitable contexts / 不适用场景
Emergency response, unfamiliar one-time transactions, destructive operations and safety-critical status displays cannot blindly adopt low-salience controls. / 应急、一次性办理、高风险操作不得机械弱化关键状态。

## Evidence and source links / 证据与来源
All accessed 2026-12-13:
- https://linear.app/now/behind-the-latest-design-refresh — 2026-03-12 official retrospective.
- https://linear.app/changelog/2026-03-12-ui-refresh — 2026-03-12 release.
- https://linear.app/changelog/2024-03-20-new-linear-ui — 2024-03-27 historical comparison.

## Bilingual summary / 双语总结
中文：高密度工具也能安静。让必要数据成为视觉主体，导航、边界与装饰服从工作流；保留可发现性与可访问性验证。
English: Dense productivity software can remain calm when task content commands attention and supporting chrome is consistent and restrained. Validate discoverability, contrast, target size and mobile behavior before adopting the changes.
