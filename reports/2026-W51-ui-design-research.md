# Weekly UI Design Research / 每周 UI 设计研究

- Week / 周期: 2026-W51 (2026-12-14 — 2026-12-20, ISO week)
- Research date / 研究日期: 2026-12-20
- Sources checked / 检索来源: GitHub, Awwwards, Dribbble, Behance, CSS Design Awards, Webby Awards, official commercial product pages, Material UI documentation.
- Theme / 主题: 让信息密度可控：区域职责、主次节奏与真实任务 / Making density legible: region ownership, visual rhythm and real tasks.
- Evidence scope / 证据范围: primary product pages, official award records, repository READMEs and design-system APIs were retrieved as of 2026-12-20. This is a source-based desk study; no independent browser screenshot, authenticated product, responsive viewport, keyboard, assistive technology or animation playback test was completed. Do not interpret design descriptions or concept shots as verified usability outcomes.

## 1. Executive summary / 执行摘要

本周最强的共同信号不是“极简”，而是**把复杂度放在正确的层级**。Linear 通过统一工作区控件、降低导航视觉权重，让内容区成为注意力中心；MUI 的响应式 Grid 则说明布局应按断点重排，而不是把桌面列简单缩小。开源项目 shadcn-admin 与 Square UI 提供真实代码和可运行演示线索，但模板的功能数量不等于信息架构质量。CSS Design Awards 的 12 月 19 日 Daiki Fujita 作品集、12 月 18 日 BBF、Webby 2026 的功能型视觉设计与响应式类别，适合作为发现入口，不应代替交互验收。

Dribbble 与 Behance 本周发现了大量“clean dashboard”概念。它们适合观察配色、图表造型、圆角与排版方向；但多数是 Figma/视觉提案，没有公开可验证的任务流、错误状态、真实数据密度或小屏行为。本报告因此将其列为灵感证据，不把静态概念写成生产级成功案例。

The strongest shared signal this week is not minimalism; it is **placing complexity at the correct level**. Linear makes the work surface more prominent through consistent controls and quieter navigation. MUI's responsive Grid demonstrates that layouts should reflow at breakpoints rather than merely shrink desktop columns. Open-source projects such as shadcn-admin and Square UI provide source code and live-demo leads, but page count is not proof of good information architecture. The December 19 CSS Design Awards portfolio, December 18 BBF, and 2026 Webby categories are useful discovery inputs, not substitutes for interaction testing.

Dribbble and Behance surfaced many “clean dashboard” concepts. They are useful for palette, chart styling, radius and typography exploration, but most do not expose verifiable task flows, error states, realistic data density or narrow-screen behavior. They are treated as inspiration evidence, not production UX proof.

## 2. Selection methodology / 筛选方法

- Primary evidence: official product pages, official design documentation, original repositories, award organizers and creators' own case pages. / 优先官方产品、规范、原始仓库、奖项主办方与创作者原始案例。
- Evidence labels: A = source/API/page content retrieved; B = official product or award statement; C = portfolio or concept statement. A/B/C describe evidence type, not quality rank. / A 为公开页面或 API 内容；B 为官方说明或奖项记录；C 为作品集/概念陈述。
- Evaluate layout, hierarchy, type, color roles, spacing, interaction, motion, responsiveness, tradeoffs and context. Do not rank by stars, likes or awards. / 评估布局、层级、排版、色彩职责、间距、交互、动效、响应式与取舍，不按热度排名。
- Exclude unsupported claims: no assumed conversion lift, speed improvement, accessibility compliance or mobile success without direct test evidence. / 不推断转化提升、效率提升、无障碍合规或移动端成功。
- Copyright: no proprietary screenshots, design files, icons or illustrations copied into the repository. Links and original analysis only. / 不复制商业截图、设计文件、图标或插画，只保存来源链接与原创分析。

## 3. Top discoveries / 本周重点发现

| Candidate / 案例 | Domain / 分类 | Evidence | Why selected / 入选理由 | Key logic / 设计逻辑 | Weakness / 局限 |
|---|---|---|---|---|---|
| [Linear UI refresh](https://linear.app/changelog/2026-03-12-ui-refresh) | SaaS, admin | B | Current official product rationale | Consistent headers; quiet chrome | Authenticated behavior untested |
| [shadcn-admin](https://github.com/satnaing/shadcn-admin) | Admin, component library | A | Public MIT source and demo | Reusable component vocabulary | Template screens need task-specific pruning |
| [Square UI](https://github.com/zerostaticthemes/square-ui) | Admin, SaaS | A | Multiple real page layouts and source | Complete workflow starting points | Breadth can encourage feature stuffing |
| [MUI Grid + spacing](https://mui.com/material-ui/react-grid/) | Design system, responsive web | A | Explicit breakpoints and spacing APIs | Reflow and tokenized gaps | Grid is not an information architecture |
| [Daiki Fujita — Portfolio V2](https://daikifujita.com/) | Portfolio | B | CSSDA WOTD 2026-12-19 | Narrative/immersive portfolio concept | 3D/dream navigation may obscure work access |
| [BBF](https://www.cssdesignawards.com/) | Brand/corporate web | B | CSSDA WOTD 2026-12-18 | Fresh current award discovery | Deep page and responsive review pending |
| [Metricable dashboard concept](https://dribbble.com/shots/27663724-SaaS-Analytics-Platform-Dashboard) | SaaS/data visualization | C | Explicitly discusses hierarchy and dense metrics | Neutral canvas + blue accent + consistent shapes | Static portfolio shot; not production proof |
| [TiriVelo Admin Dashboard](https://www.behance.net/gallery/254204749/TiriVelo-Admin-Dashboard-UXUI-Case-Study) | Admin/enterprise | C | Identifies IA inconsistency and 226 color values | Rebuild structure before polish | Pre-launch case; no live operational validation |
| [Webby 2026 responsive and functional visual design winners](https://winners.webbyawards.com/winners/websites-and-mobile-sites) | Mobile, corporate, product | B | Official award category records | Separate aesthetic from functional design | Awards do not prove every interaction is accessible |

## 4. Deep case studies / 深度案例拆解

### 4.1 Linear — consistent controls, quieter chrome / 操作一致、框架降噪

Evidence: Linear official March 12, 2026 changelog. / 证据：Linear 2026-03-12 官方更新说明。

- IA/layout: headers, navigation and view controls are made consistent across projects, issues, reviews and documents. This reduces context switching between object types. Main content gains emphasis because sidebars are slightly dimmer. / 项目、问题、评审、文档的头部和视图控件保持一致；侧栏降低视觉权重，主内容更突出。
- Typography: official note confirms icon redraw and resize, but not a complete type scale. Do not infer exact font sizes or line-height. / 官方确认图标重绘与尺寸调整，未公开完整字体比例，不能臆测数值。
- Color: dimmer navigation is a hierarchy decision, not permission to reduce contrast below accessible thresholds. / 导航弱化是层级调整，不代表可以牺牲对比度。
- Spacing: consistency across headers matters more than adding another panel. Repeated separators and controls should be removed before useful data. / 先统一头部和控件，不再叠加容器；先删重复分隔，不删有效信息。
- Interaction: stable placement supports learned behavior. Validate icon-only discoverability, keyboard focus and hit-area size in the real product. / 位置稳定有利于熟练操作；图标可发现性、键盘焦点和点击范围仍需实测。
- Motion: no motion claim in the cited changelog; do not invent animation rationale. / 此证据未描述动效，不虚构动效结论。
- Responsive: authenticated mobile and narrow breakpoints were not tested. Suggested validation: preserve primary action, collapse secondary navigation explicitly, retain current view/filter context. / 移动端未验收；建议保留主操作，显式收纳次级导航，并保持筛选上下文。
- Strength: visual emphasis is adjusted without claiming to remove core functionality. / 优点：调整视觉权重而非盲目删功能。
- Risk: dim navigation or unlabeled icons can reduce discoverability. These are test hypotheses, not confirmed defects. / 风险：导航过弱或无标签图标降低可发现性，需测试确认。
- Reusable: keep control location stable across related views; distinguish icon glyph size from hit area; reduce decorative chrome before reducing information. / 可复用：同类视图操作位置稳定；图标大小与点击范围分开；先减装饰框架。

Sources: https://linear.app/changelog/2026-03-12-ui-refresh ; https://linear.app/now/behind-the-latest-design-refresh

### 4.2 shadcn-admin — inspect source, not just the hero screenshot / 看源码，不只看首屏图

Evidence: public GitHub README and MIT license statement; public demo URL listed by repository. / 证据：公开仓库 README、MIT 许可说明及项目列出的演示地址。

- Layout: dashboard template built with shadcn and Vite; repository describes responsiveness and accessibility as goals. Treat those as project claims until independently tested. / 基于 shadcn 与 Vite；响应式和无障碍属于项目声明，尚未独立验收。
- Component system: source provides a reusable starting vocabulary, but component reuse does not guarantee good information architecture. / 源码可复用，但组件复用不等于信息架构合理。
- Typography/color/spacing: inspect tokens and actual CSS before adopting; repository summary does not provide enough evidence to prescribe exact values. / 仓库摘要不足以确认字号、色值与间距，需看源码与实机。
- Interaction: validate menus, tables, filtering, forms, empty/loading/error states and keyboard behavior in the demo. Do not assume each is implemented because the project is called a dashboard. / 应逐项验证菜单、表格、筛选、表单、空/加载/错误态和键盘行为。
- Responsive: test the real demo at 1440×900, 1024×768 and 390×844; specifically check sidebar collapse, table overflow and dialog height. / 建议在桌面、平板、手机尺寸测试侧栏、表格溢出和弹窗高度。
- Strength: an open implementation is more inspectable than a Dribbble mockup; MIT licensing is useful for reuse subject to license terms. / 优点：实现可检查；MIT 许可可按条款复用。
- Weakness: starter templates often accumulate generic pages and widgets. Remove irrelevant modules and reduce nested cards before adapting. / 缺点：模板容易堆积通用页面与组件；移植时先删无关模块与卡片套卡片。
- Reusable: treat the repository as an implementation reference and critique its page hierarchy independently. / 可复用：把它当实现参考，独立审查页面层级。

Sources: https://github.com/satnaing/shadcn-admin ; https://shadcn-admin.netlify.app/

### 4.3 Square UI — page coverage versus navigation cost / 页面覆盖与导航成本

Evidence: public repository description identifies free open-source shadcn/ui layouts including dashboard, email, chat, calendar and file manager. / 证据：公开仓库描述列出仪表盘、邮件、聊天、日历和文件管理等布局。

- Layout/IA: useful for comparing common SaaS task surfaces, but each module should not automatically become a permanent top-level navigation item. / 可比较常见 SaaS 任务界面，但不应把每个模块都变成常驻一级导航。
- Typography/color/spacing: repository description alone is insufficient for exact visual measurements. Inspect source and demo before extracting tokens. / 仓库说明不足以量化字体、颜色和间距。
- Interaction: workflow completeness needs real testing; a page existing in a template does not prove state transitions work. / 页面存在不代表状态流完整。
- Responsive: verify whether navigation becomes a drawer, bottom navigation or separate route based on task frequency and hierarchy; do not copy blindly. / 根据任务频率决定抽屉、底栏或独立路由，不机械照搬。
- Strength: breadth helps identify reusable page patterns. / 优点：页面覆盖面有助于发现模式。
- Weakness: breadth can encourage “feature inventory” dashboards where every tool competes for attention. / 缺点：容易把功能清单误当成产品首页。
- Reusable: start with the user's top 3 recurring tasks; keep secondary modules one step away. / 可复用：从前三个高频任务开始，次级模块后置。

Source: https://github.com/zerostaticthemes/square-ui

### 4.4 MUI Grid and spacing — responsive structure is a system / 响应式结构应系统化

Evidence: MUI v9.6.0 official Grid and spacing documentation retrieved 2026-12-20. / 证据：MUI v9.6.0 官方 Grid 与 spacing 文档。

- Grid: supports responsive values for column count, child size, direction and gap. It is implemented with Flexbox and suits known column structures; CSS Grid is recommended when row spanning or auto-placement is needed. / 支持断点列数、子项宽度、方向与间距；已知列结构适合 Flexbox，跨行和自动布局考虑 CSS Grid。
- Spacing: default theme uses an 8px scaling factor; spacing tokens are generated through theme.spacing(). This is a coherent default, not a universal mandate. / 默认 8px 比例尺，通过主题令牌生成；不是所有产品必须使用的唯一方案。
- Typography/color: Grid docs do not prescribe type or color; define these separately through semantic tokens and accessible contrast. / Grid 不负责字体和色彩，应独立定义语义令牌与对比度。
- Interaction: Grid is a layout component, not a data grid. Do not confuse responsive layout with sorting/filtering behavior. / Grid 是布局组件，不是数据表格组件。
- Responsive: adapt column count and content order at breakpoints. For example, a 12-column desktop composition can become 8 columns on small tablets and 4 on mobile; select breakpoints from content pressure, not device marketing categories. / 断点依据内容拥挤程度选择，不按设备标签生搬。
- Strength: makes spacing and reflow explicit and repeatable. / 优点：间距与重排可系统复用。
- Weakness: a perfect grid can still organize the wrong information. / 缺点：网格整齐不代表信息优先级正确。
- Reusable: define page max width, columns, gutters and spacing tokens first; then decide what content deserves a column. / 可复用：先定义最大宽度、列、沟槽和间距令牌，再决定内容分配。

Sources: https://mui.com/material-ui/react-grid/ ; https://mui.com/material-ui/customization/spacing/ ; https://mui.com/material-ui/guides/responsive-ui/

### 4.5 Daiki Fujita — Portfolio V2 / 作品集的沉浸叙事

Evidence: CSS Design Awards official page lists Daiki Fujita — Portfolio V2 as Website of the Day on 2026-12-19, with judge scores and creator description; creator's site is linked. / 证据：CSSDA 官方 2026-12-19 WOTD 页面及创作者官网。

- Concept/layout: the award description frames the portfolio as a choice between a direct reading path and a 3D/dream-like exploration. That creates a memorable narrative hook. / 作品集提供直接阅读与 3D 梦境探索的叙事入口。
- Hierarchy: the key design question is whether work, role and outcomes remain immediately discoverable before the immersive layer. / 核心问题是沉浸体验之前，作品、职责和成果是否足够易找。
- Typography/color/spacing: not independently measured from a browser capture; do not infer a precise system from the award blurb. / 未做浏览器实测，不推断具体字号、颜色和间距。
- Interaction/motion: 3D exploration can communicate personality, but it adds orientation, performance and input-method risks. A visible “skip to projects” path and reduced-motion alternative are prudent validation requirements. / 3D 可表达个性，但增加方向感、性能与输入方式风险；应提供直达作品和减少动效路径。
- Responsive: touch and low-power devices may not support the same exploration affordances. Verify a linear fallback. / 触屏和低性能设备需验证线性替代方案。
- Strength: strong concept can make a portfolio distinctive. / 优点：概念鲜明。
- Weakness: novelty can hide the actual work or slow scanning. / 缺点：新奇感可能遮挡作品本身。
- Reusable: give visitors two routes—fast evidence scan and optional immersive storytelling. / 可复用：同时提供快速查看证据与可选沉浸叙事。

Sources: https://www.cssdesignawards.com/ ; https://daikifujita.com/

### 4.6 Metricable — dashboard concept, not verified product / 仪表盘概念，不是已验证产品

Evidence: Dribbble creator description for a SaaS analytics dashboard concept. / 证据：Dribbble 创作者对概念项目的说明。

- Layout/hierarchy: concept uses an almost-white canvas and a blue accent to distinguish key metrics and active states; repeated rounded shapes unify cards, badges and chart marks. / 近白画布、蓝色强调色与统一圆角造型建立视觉系统。
- Typography/color: rounded geometric typography is described as a way to soften a finance-oriented interface. The color palette is creator-supplied; contrast and semantic color mapping are untested. / 圆润字体降低金融界面冷硬感；色彩语义与对比度未验证。
- Spacing: generous spacing is intended to reduce overwhelm, but static compositions can hide scroll length and real data variance. / 大留白有助于平静感，但静态图看不出长列表与真实数据波动。
- Interaction/motion: no production interactions documented. Expand/collapse, chart drill-down, hover tooltips, keyboard and loading states remain unknown. / 真实交互、动效、加载与键盘状态均未知。
- Responsive: no evidence of working breakpoints. / 无真实断点证据。
- Strength: useful visual language reference for a finance analytics direction. / 优点：可作为金融分析产品视觉方向参考。
- Weakness: card repetition and pill-shaped chart language can blur distinction between data series and controls; too many KPI cards still create overload. / 缺点：圆角语言过度统一会模糊图表与控件区别，KPI 卡片仍可能过量。
- Reusable: use one accent for active/primary signals; keep chart encoding distinct from UI chrome; limit first-screen KPIs to decision-critical metrics. / 可复用：强调色用于主信号，图表编码与界面框架区分，首屏 KPI 只留决策关键项。

Source: https://dribbble.com/shots/27663724-SaaS-Analytics-Platform-Dashboard

### 4.7 TiriVelo — fix system debt before visual polish / 先解决系统债，再做视觉润色

Evidence: Behance case published 2026-08-13; creator describes an upcoming pet-care marketplace admin, fragmented screens, outdated sitemap, inconsistent components and 226 color values. This is a design case study, not a live production interface. / 证据：Behance 2026-08-13 案例，创作者描述预上线管理后台存在站点地图过时、组件不一致与 226 个颜色值等问题。

- IA: bookings, payments, support tickets and disputes need task-based grouping, not a flat feature dump. / 预约、支付、工单、争议应按管理任务组织。
- Visual system: 226 color values are a signal of token drift, not proof that every unique color is wrong. Consolidate semantic roles, preserve necessary status distinctions. / 226 个色值提示令牌漂移，但不能把所有独特色彩一刀切；保留状态语义。
- Layout/spacing/type: rebuild sitemap and shared components before choosing final density. Use consistent page headers, predictable table filters and clear section spacing. / 先重建结构与组件，再决定密度。
- Interaction: disputes and payments need explicit state, ownership and next action. A visually clean row that hides risk state is a regression. / 争议与支付必须展示状态、负责人和下一步。
- Motion/responsive: not evidenced in the case description. / 动效与响应式未证实。
- Strength: recognizes that inconsistent IA and components are root causes, not surface styling problems. / 优点：抓到结构与组件一致性才是根因。
- Weakness: no public production validation or measured outcomes. / 缺点：缺少上线与量化验证。
- Reusable: audit token count, component duplication and sitemap drift before a redesign; measure workflow completeness after implementation. / 可复用：改版前审查令牌、组件重复和结构漂移，改版后验收流程。

Source: https://www.behance.net/gallery/254204749/TiriVelo-Admin-Dashboard-UXUI-Case-Study

### 4.8 Webby 2026 — separate aesthetic from functional excellence / 美感与功能分别评估

Evidence: official 2026 Webby category pages. The official site lists Best Responsive/Adaptive Design for Mobile, Best Visual Design—Function, Best Visual Design—Aesthetic and Best Practices as separate categories. / 证据：Webby 2026 官方分类页面。

- The separation is useful: a visually expressive site is not automatically a strong task interface; functional visual design must support use, and responsive design has its own evaluation lens. / 分类拆分提醒：视觉美感、功能型视觉与响应式应分别评价。
- The Best Practices category explicitly references content, structure, navigation, visual design, interactivity, functionality and overall experience. / Best Practices 评价内容、结构、导航、视觉、交互、功能与整体体验。
- Awards identify noteworthy candidates; they do not provide a substitute for direct keyboard, screen-reader, contrast or task testing. / 奖项不能替代键盘、读屏、对比度与任务测试。
- Reusable: maintain separate scorecards for aesthetic impact, task clarity and responsive behavior. / 可复用：美感、任务清晰度、响应式独立打分。

Sources: https://winners.webbyawards.com/winners/websites-and-mobile-sites/mobile-features-design/best-responsiveadaptive-design-for-mobile ; https://winners.webbyawards.com/winners/websites-and-mobile-sites/features-design/best-visual-design-function ; https://winners.webbyawards.com/winners/websites-and-mobile-sites/features-design/best-practices

## 5. Cross-case patterns / 跨案例设计规律

1. **One dominant work surface / 一个主工作面** — Linear and dashboard references suggest that navigation and metadata should support, not compete with, the current task. / 导航与元数据服务于当前任务，不与任务争夺主视觉。
2. **Responsive means re-composition / 响应式是重组，不是缩小** — MUI's breakpoint API supports changes in columns and spacing; choose reflow based on content pressure. / 断点下调整列数、间距和内容顺序。
3. **Tokens reduce accidental complexity / 令牌降低意外复杂度** — TiriVelo's reported color proliferation illustrates why semantic color roles and controlled component variants matter. / 语义色与组件变体受控，避免色值漂移。
4. **Visual concepts need task evidence / 视觉概念必须补任务证据** — Dribbble/Behance can inspire, but production adoption requires real states, data, keyboard and mobile checks. / 灵感图必须补充真实状态、数据、键盘与移动端验证。
5. **Awards are filters, not verdicts / 奖项是筛选器，不是结论** — CSSDA and Webby categories can surface candidates, but suitability depends on the product's user and task. / 奖项发现候选，适用性仍取决于产品任务。

## 6. Anti-patterns / 反面模式

- KPI card wall: many equal-sized cards, no primary question. Fix: choose one decision-critical metric and group supporting context nearby. / KPI 卡墙：每项同权；改为一个核心问题与辅助上下文。
- Card-inside-card: nested surfaces duplicate boundaries. Fix: use headings, spacing and one parent surface. / 卡片套卡片：边界重复；改用标题、间距和单一容器。
- Feature-list homepage: every module competes for first-level navigation. Fix: prioritize top recurring tasks and group low-frequency modules. / 功能清单式首页：所有模块抢一级入口；按高频任务分组。
- Color-token sprawl: each screen invents new shades. Fix: semantic tokens for text, surface, border, action, success, warning and danger. / 色值泛滥：按语义角色定义令牌。
- Decorative chart encoding: pill/gradient treatment obscures series meaning. Fix: maintain distinct encodings, labels, units and accessible contrast. / 装饰性图表：造型掩盖数据含义；优先清晰编码与单位。
- Desktop shrink-to-fit: tiny tables and stacked navigation on mobile. Fix: recompose, select key columns, allow purposeful detail route or horizontal table scroll. / 桌面缩小版：移动端表格挤压；改为重组、精选列或详情页。
- Award-driven motion: animation becomes the content. Fix: motion must show causality, state or hierarchy; honor reduced motion. / 为奖项堆动效：动效需表达因果、状态或层级。

## 7. Practical recommendations / 实践建议

For a new or redesigned admin/SaaS page:
1. Write the page's one primary user question and top three recurring actions. / 写出一个核心问题与三个高频动作。
2. Sketch semantic regions before components: global navigation, page context, main work, optional detail. / 先画区域职责，再选组件。
3. Use a consistent spacing scale and responsive grid; let content determine breakpoints. / 使用间距比例尺和响应式网格，断点由内容决定。
4. Limit first-view KPIs to the few that change a decision; move secondary metrics to context or drill-down. / 首屏 KPI 只留影响决策的指标。
5. Specify loading, empty, stale, error, success, disabled and permission states. / 定义完整状态。
6. Test keyboard, touch, 200% zoom and widths 390px, 768px, 1024px and 1440px. / 测试键盘、触控、缩放和多尺寸。
7. Compare task completion, error/retry rate and time before claiming improvement. / 未实测不宣称效率提升。

## 8. Knowledge-base changes / 知识库更新

- Added this bilingual W51 report. / 新增 W51 双语报告。
- Added research case: responsive grid and dashboard template evidence, including the shadcn-admin and Square UI source references. / 新增响应式网格与开源后台模板案例。
- Added design pattern: region-first responsive dashboards. / 新增区域优先响应式仪表盘模式。
- Updated README and CHANGELOG. / 更新 README 与变更日志。
- No commercial assets copied. / 未复制商业素材。

## 9. Sources and access dates / 来源与访问日期

All links below were accessed 2026-12-20. Award and portfolio descriptions are cited as discovery evidence; not all were independently rendered.

### GitHub / 开源
- https://github.com/satnaing/shadcn-admin — repository README and MIT license statement.
- https://shadcn-admin.netlify.app/ — demo URL listed by project.
- https://github.com/zerostaticthemes/square-ui — repository overview and layout collection.

### Official product and design documentation / 官方产品与设计规范
- https://linear.app/changelog/2026-03-12-ui-refresh — Linear UI refresh, 2026-03-12.
- https://linear.app/now/behind-the-latest-design-refresh — Linear design rationale.
- https://mui.com/material-ui/react-grid/ — responsive Grid API, current docs show MUI v9.6.0.
- https://mui.com/material-ui/customization/spacing/ — 8px default spacing scale.
- https://mui.com/material-ui/guides/responsive-ui/ — responsive layout helpers.

### Awards / 奖项
- https://www.cssdesignawards.com/ — official page lists Daiki Fujita — Portfolio V2 WOTD 2026-12-19 and BBF WOTD 2026-12-18.
- https://daikifujita.com/ — creator's portfolio.
- https://winners.webbyawards.com/winners/websites-and-mobile-sites/mobile-features-design/best-responsiveadaptive-design-for-mobile — 2026 responsive/adaptive mobile category.
- https://winners.webbyawards.com/winners/websites-and-mobile-sites/features-design/best-visual-design-function — 2026 functional visual design.
- https://winners.webbyawards.com/winners/websites-and-mobile-sites/features-design/best-practices — 2026 best practices.

### Dribbble / Behance — concept evidence / 概念参考
- https://dribbble.com/shots/27663724-SaaS-Analytics-Platform-Dashboard — Metricable by Zajno; creator-described analytics concept.
- https://dribbble.com/shots/27127563-High-Fidelity-SaaS-Analytics-Dashboard-UI — dashboard concept, not production evidence.
- https://www.behance.net/gallery/254204749/TiriVelo-Admin-Dashboard-UXUI-Case-Study — pre-launch admin case, published 2026-08-13.
- https://www.behance.net/gallery/250637633/Supabase-SaaS-Dashboard-UIUX-Case-Study — dashboard concept, published 2026-06-06.
- https://www.behance.net/gallery/251764655/Shape-Business-Management-Dashboard-UIUX-Design — creator case, published 2026-06-26.

## 10. Open questions / 待验证问题

- Browser-rendered screenshots and actual interaction tests for the selected demos were not completed. / 尚未完成真实浏览器截图与交互测试。
- Daiki Fujita's 3D navigation, motion, reduced-motion and mobile fallback need direct inspection. / 需实测 3D 导航、减少动效与移动端降级。
- shadcn-admin and Square UI need task-based demo audits, including table density, filter persistence, focus and empty/error states. / 需对开源模板进行任务型审计。
- Dribbble/Behance concept designs need implementation evidence before being treated as reusable product patterns. / 概念作品需补实现证据。
- No CSS Design Awards or Webby winner was treated as automatically accessible or usable. / 未把获奖等同于无障碍或可用性通过。


## 11. Additional verified product surfaces / 补充验证的产品界面

### Steam Store — dense catalog, explicit comparison facets / Steam：高密度目录与明确筛选维度

Evidence: public Steam search and advanced search pages retrieved 2026-12-20. / 证据：2026-12-20 检索的 Steam 搜索与高级搜索页面。

- Information architecture: search results expose sort choices such as relevance, release date, name, price and user reviews. Filters cover product type, player modes, features, operating systems, languages and accessibility-related game features. / 搜索结果支持相关性、日期、名称、价格和评价排序；筛选覆盖产品类型、玩家模式、功能、系统、语言与部分无障碍特性。
- Layout/density: catalog pages necessarily carry high information density because users compare many products. The correct design goal is not to remove filters, but to keep the filter taxonomy scannable and selected criteria understandable. / 游戏目录需要高密度比较，重点不是删除筛选，而是让筛选分类可扫描、已选条件可理解。
- Typography/color/spacing: the retrieved text confirms labels and categories but not computed typography, color contrast or spacing. / 页面文本可验证标签和分类，无法验证实际字号、对比度和间距。
- Interaction: sorting and multi-dimensional filtering are explicit. Search suggestions and tag/category discovery are described in Steam's 2023 official search update; current keyboard and mobile behavior were not independently tested. / 排序与多维筛选明确；官方 2023 更新描述了搜索建议和标签/分类发现，当前键盘与移动端未实测。
- Responsive: Steam says search improvements are also available in mobile web and app, but this report did not independently test current responsive rendering. / 官方说明移动网页与 App 支持相关搜索改进，本期未独立验收响应式。
- Strength: comparison facets map to real purchase/discovery decisions. / 优点：筛选维度对应真实发现与购买决策。
- Weakness: the taxonomy is extensive; inexperienced users may face filter overload. / 缺点：筛选分类很长，新用户可能感到负担。
- Reusable: separate broad browse categories from precise filters; expose active filter chips and a clear reset path; prioritize high-impact facets first. / 可复用：浏览分类与精细筛选分层；显示已选条件和重置入口；高价值筛选优先。
- Not suitable: copying Steam's density into a low-frequency enterprise form or editorial homepage. / 不适用：不可把游戏目录密度直接套入低频后台表单或内容首页。

Sources: https://store.steampowered.com/search/main.php ; https://store.steampowered.com/search/index.shtml ; https://store.steampowered.com/news/posts/?enddate=1687393980

### Epic Games Store — filter taxonomy as product discovery / Epic：以筛选分类组织游戏发现

Evidence: public Browse page and official support articles on search and filters, retrieved 2026-12-20. / 证据：Epic Games Store 浏览页及官方筛选帮助文档。

- IA: Browse separates popular genres from filters for keywords, events, price, genre, features, types, platform and subscription. / 浏览页把热门类型与关键词、活动、价格、类型、功能、产品类型、平台和订阅筛选区分。
- Layout: browse taxonomy helps exploration; filter groups narrow the result set. This separation prevents the user from needing to understand every filter before seeing content. / 浏览分类负责启发探索，筛选负责缩小结果集。
- Interaction: official help explains keyword, event, price, genre and feature filters. / 官方帮助说明关键词、活动、价格、类型和功能筛选。
- Weakness: the filter list is long; on narrow screens, the filter panel's open/close state and selected count need clear feedback. This is a design risk, not a confirmed defect. / 筛选很长，小屏需清楚显示面板状态和已选数量；这是待验风险。
- Reusable: show high-frequency filters first, group the rest, preserve selections when users return from a product detail page. / 可复用：高频筛选优先，低频折叠，返回详情后保留条件。

Sources: https://store.epicgames.com/browse?lang=en-US ; https://www.epicgames.com/help/c-32735058/c-Trending_0/how-to-use-filters-in-the-epic-games-store-a26699735 ; https://www.epicgames.com/help/c-32735058/c-31292734/how-do-i-find-a-game-in-the-epic-games-store-a24207506

### Docusign — task-first homepage refresh / Docusign：任务优先的首页改版

Evidence: official December 15, 2026 eSignature release notes and 2026 Webby Best Practices winner record. / 证据：2026-12-15 官方版本说明及 2026 Webby Best Practices 获奖记录。

- Layout/hierarchy: official rollout describes bringing key account information forward, dynamic overview counters, up to three recommended actions and a Tasks widget showing recently assigned tasks. / 官方说明把账户信息、动态概览计数、最多三个推荐操作与待办组件前置。
- Content restraint: profile photo and signature image are removed from the homepage and moved to Manage Profile. This is a useful example of relocating low-frequency personalization content away from the task surface. / 头像与签名图片从首页移至个人资料管理，减少低频内容对任务区的干扰。
- Interaction: overview counters use a 30-day window instead of six months; task visibility avoids an extra navigation step into Action Required. / 概览计数改为近 30 天；任务直接呈现，减少额外点击。
- Strength: homepage information is selected around what a user needs immediately after login. / 优点：首页围绕登录后的即时任务组织。
- Weakness/tradeoff: recommended actions that change based on prior choices can reduce predictability; the user needs a stable path to the full action list. / 风险：推荐操作随行为变化可能降低可预测性，需保留完整操作入口。
- Motion/responsive: not described in the cited release note; no independent browser test. / 动效和响应式未被来源说明，未实测。
- Reusable: move profile decoration out of task-critical space; show assigned work and next actions before broad activity metrics. / 可复用：个人装饰退出任务区；待办与下一步优先于宽泛活动数据。

Sources: https://support.docusign.com/s/document-item?_LANG=enus&anchor=xvj1728656455508__section_mfq_xld_ddc&bundleId=mapdbdc110b-42e6-4b61-9a85-d607b5c9c901&language=fr&topicId=cona546c4df-1d09-410b-90eb-dcd958efe1df.html ; https://support.docusign.com/s/document-item?_LANG=enus&bundleId=mapdbdc110b-42e6-4b61-9a85-d607b5c9c901&language=en_US&topicId=cona546c4df-1d09-410b-90eb-dcd958efe1df.html ; https://winners.webbyawards.com/2026/websites-mobile-sites/features-design/best-practices/372657/docusign

