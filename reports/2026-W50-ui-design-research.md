# Weekly UI Design Research / 每周 UI 设计研究

- Week / 周期: 2026-W50 (2026-12-07 — 2026-12-13, ISO week)
- Research date / 研究日期: 2026-12-13
- Sources checked / 检索来源: GitHub, official live public pages and design documentation, Awwwards, CSS Design Awards, Webby Awards, Dribbble, Behance.
- Theme / 主题: 有结构的留白、任务优先的密度与可验证的交互 / Structured whitespace, task-first density and verifiable interaction.
- Evidence scope / 证据范围: public-page text and heading structure, source repository documentation, component API and source listings, official product redesign descriptions and award records. No independent screenshot, computed CSS, viewport, keyboard or motion playback test was completed: the available local browser environment could not resolve the external demo hostname. This is a desk-research report, not a completed visual or accessibility audit. / 本期为公开网页、源码与官方文档研究；本地浏览器环境外网域名解析失败，未完成独立截图、实际尺寸、键盘、动画和响应式操作验收。

## 1. Executive summary / 执行摘要

本周最值得复用的是 Linear 的视觉降噪、Primer 的区域职责划分、GOV.UK 的小屏优先，以及 Grafana 的问题驱动仪表盘。它们说明：好的界面不是统一降低密度，而是让每一单位信息密度与当前任务相关。Steam 的筛选体验则提醒我们，复杂目录不能靠删除关键筛选来制造简洁。两个 12 月 12 日的设计奖发现进一步说明创意表现与可用性应独立评价。

The strongest transferable lessons are Linear's visual-noise reduction, Primer's semantic page regions, GOV.UK's small-screen-first layout, and Grafana's question-driven dashboards. Good design does not indiscriminately lower density; it gives task-relevant information the space it deserves. Steam illustrates why simplifying catalogs must not remove essential filters. Two December 12 award discoveries also demonstrate why creative expression and usability deserve separate evaluation.

## 2. Selection methodology / 筛选方法

- A: public content or source/API directly retrieved; supports structure and documented behavior, not pixel-level claims. / 直接访问公开内容或源码/API，可支持结构及文档化行为。
- B: official product retrospective or design specification; supports stated intent, not independent task success. / 官方回顾或规范，可支持设计意图，不等于实际验收。
- C: awards, designer portfolios or concepts; discovery only unless a live product can be verified. / 奖项与概念仅作发现线索。
- Scope: cover all requested domains through nine cases, including negative examples. No ranking by stars, votes or awards. / 九个案例覆盖要求的领域，含反面参考，不按热度排名。
- Score only dimensions supported by evidence (1–5 per repository rubric). “?” means untested, not zero. Scores are researcher judgments for the specific documented scope, not measured user outcomes. / 仅评分有证据的维度，未知项不参与平均分。

## 3. Top discoveries / 本周重点发现

| Candidate / 案例 | Domain / 分类 | Evidence | Why selected / 理由 | Main limitation / 限制 |
|---|---|---|---|---|
| [Linear](https://linear.app/now/behind-the-latest-design-refresh) | SaaS, admin UI / SaaS 后台 | B | Reduce chrome, keep useful density / 降低界面框架噪声 | Authenticated workflows untested / 登录态未测 |
| [Primer PageLayout](https://primer.style/product/components/page-layout/) | Component systems / 组件系统 | A+B | Separate navigation, work area and auxiliary pane / 区域职责 | Consumer implementation varies / 集成结果不一定一致 |
| [GOV.UK](https://www.gov.uk/) | Portal, mobile web / 门户、移动端 | A+B | Search and task-first IA; responsive rules / 任务优先 | Long category scan / 分类较多 |
| [Grafana](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/best-practices/) | Analytics, admin / 数据可视化、运维 | B | Questions before charts / 问题先于图表 | Live JS dashboard not rendered / 未渲染仪表盘 |
| [AstroPaper](https://astro-paper.pages.dev/) | Personal site / 个人网站 | A | Content-oriented editorial hierarchy / 内容优先 | Not a rich visual portfolio / 非重视觉作品集 |
| [Steam Search](https://store.steampowered.com/search) | Games platform / 游戏平台 | A | Comparable result metadata and facets / 可比元数据与筛选 | Long filter taxonomy / 筛选长尾 |
| [Ethiack](https://ethiack.com/) | SaaS marketing, enterprise / 企业官网 | A+C | Verifiable fresh award plus live content / 新鲜奖项与官网 | Repetition and motion risks / 重复和动效风险 |
| [Google Store](https://store.google.com/?hl=en-US) | Commercial web / 商业网站 | A+C | Product grouping and editorial merchandising / 产品分类 | Promotional competition / 促销竞争 |
| [About Google](https://about.google/) | Corporate portal / 企业门户 | A | Separate organizational routes from editorial stories / 企业入口与资讯区分 | Current campaigns can dominate / 活动可能抢占注意力 |

## 4. Deep case studies / 深度案例拆解

### 4.1 Linear — quiet chrome, dense work / 安静框架、高密度工作区

Evidence: official March 12, 2026 refresh article and changelog, and March 27, 2024 redesign changelog. Creator: Linear. Commercial assets are not reused.

- IA/layout: consistent controls across issue, project, review and document views reduce relearning. Sidebar supports orientation; content owns the dominant plane. / 统一不同对象的操作位置，导航与工作区分工。
- Typography/color: the official article describes more compact tabs, fewer/smaller icons and a less saturated neutral palette. Exact font sizes, contrast ratios and line lengths are unverified. / 官方说明缩小标签和图标、降低色彩饱和度；字号与对比度未实测。
- Spacing/grid: sidebar padding and quieter separators create grouping without adding containers; do not shrink actual targets merely because glyphs shrink. / 通过间距与弱分隔建立分组，图标变小不代表点击区可缩小。
- Interaction/motion: keep global context and view actions predictable; compare the old and new UI behind feature flags. This is a release technique, not evidence of motion usability. / 位置与视图控制稳定，通过开关比较版本；未验证实际交互动效。
- Responsive: no authenticated mobile or narrow-view test. Recommendation: collapse context navigation independently and preserve primary actions. / 移动端待测；建议独立收纳导航、保留主操作。
- Tradeoff: low-salience navigation may make inactive items hard to discover; icon-only tabs can be ambiguous; subtle separators may hurt orientation at low contrast. These are risks to test, not confirmed failures. / 导航过弱、图标无标签、分隔太淡可能产生可发现性问题。
- Transfer: first remove repeated decoration and redundant dividers; retain meaningful status, permissions and actions. Not suitable for emergency controls if the same reduction hides critical state. / 先删装饰，不能删必要状态和高风险操作。

Sources: https://linear.app/now/behind-the-latest-design-refresh ; https://linear.app/changelog/2026-03-12-ui-refresh ; https://linear.app/changelog/2024-03-20-new-linear-ui

### 4.2 Primer — semantic regions / 语义区域

Evidence: GitHub's PageLayout API and layout guidelines; Primer Docs accessibility conformance report dated September 8, 2026.

- IA/grid: distinguish header, content, pane, footer and full-height sidebar. A pane beside content is not the same as global navigation. / 主导航与辅助详情不是同一层级，先定义区域再选择组件。
- Typography/spacing/color: region padding and divider choices are explicitly configurable. The examples use semantic tokens; they do not establish a universal visual theme. / 以语义令牌、区域内边距与分隔控制关系，不能直接套用示例皮肤。
- Interaction: resizable sidebar, optional persisted width and keyboard resize callback documented. Give the handle a visible affordance and accessible name. / 支持调整侧栏与可选宽度持久化，需验证键盘和焦点。
- Responsive: API documents a fullscreen sidebar variant below 768px. Guidelines distinguish page drill-down, bottom sheet and vertical stacking depending on the pane's purpose. / 小屏可改为独立页面、底部面板或纵向排列，而不是机械压缩。
- Tradeoff: a drawer introduces another navigation state; persistent resize can starve content at narrow widths. The conformance report concerns docs, not every downstream product. / 抽屉增加状态，持久宽度可能挤压主区；文档合规报告不能替代产品测试。
- Transfer: maintain one main scroll surface where possible, minimize nested cards, restore focus and route context after closing overlays. / 优先单一滚动主区，恢复焦点与导航位置。
- Motion: transition only to explain region changes; reduced-motion behavior untested. / 动效用于交代区域切换，不做无关入场动画。

Sources: https://primer.style/product/components/page-layout/ ; https://primer.style/product/getting-started/foundations/layout/ ; https://accessibility.github.com/conformance/primer-docs/

### 4.3 GOV.UK — task routing and readable widths / 任务分流与可读宽度

Evidence: public homepage plus official layout and spacing rules. Owner: UK Government Digital Service.

- IA: search, popular services, categorized services, then featured content and government activity. Categories are described with examples rather than relying solely on institutional names. / 搜索、热门办事、主题分类，再到精选与政务信息。
- Layout/type: the official guidance starts with one column and commonly uses two-thirds or two-thirds/one-third desktop layouts; suggests roughly 75 characters maximum per line, default maximum page width 1020px. These are guidance values, not measured homepage dimensions. / 正文行宽受控，不用大屏无限拉伸。
- Spacing: smallest spacing units stay stable across sizes; larger section gaps expand on desktop (640px breakpoint in the spacing guidance). / 小间距稳定，大段落间距随屏幕扩展。
- Color/interaction: semantic links and search make task destinations explicit in the retrieved markup; exact colors, focus states and contrast not measured. / 文字链接与搜索入口明确；颜色、焦点、对比度未实测。
- Tradeoff: many categories still require scanning, and users must understand unfamiliar labels; add synonyms in search and test category findability. / 大型分类仍有扫描成本，应验证自然语言检索和分类可发现性。
- Motion: no independent playback test; service completion should not depend on animation. / 办事流程不应依赖动效。
- Transfer: show the most common user actions before organizational publicity. Use content-driven breakpoints and reading measure, not device labels. / 高频办事优先，按内容需求决定断点。
- Not suitable: expressive brand showcases may require a different visual voice, though navigation principles still apply. / 品牌展示不必照搬政务视觉。

Sources: https://www.gov.uk/ ; https://design-system.service.gov.uk/styles/layout/ ; https://design-system.service.gov.uk/styles/spacing/ ; https://design-system.service.gov.uk/

### 4.4 Grafana — a question before every chart / 每张图先有问题

Evidence: official dashboard best practices and Grafana Play redesign retrospective (2025-11-17). Public Play endpoint returned a JavaScript requirement, so no real rendered dashboard was inspected.

- IA/layout: organize from overall state to affected entities and detailed evidence. Separate overview, diagnosis and investigation. / 总览、异常对象、诊断证据逐层展开。
- Typography/color: recommended design, not measured: title charts with the question, label time range and units, use tabular numbers for comparable values and reserve saturated alert colors for exceptions. / 图表标题回答问题，时间与单位明确，异常色保留给异常。
- Spacing/grid: recommended: align charts with shared time windows; avoid nested borders around every KPI and every chart. / 同时间窗口对齐，减少双重卡片边框。
- Interaction/motion: show loading, no data, stale and error as distinct states; preserve active time range during drill-down; do not animate a changing alert away. / 加载、无数据、过期、错误分开，跳转保留时间范围。
- Responsive: proposed narrow layout orders incidents first, then trend and detail; mobile table may need controlled horizontal scrolling with visible labels. Untested. / 小屏先异常后趋势，复杂表允许受控横向滚动。
- Tradeoff: reducing overview metrics too aggressively removes context; operators need access to detailed diagnosis. / 不应以简约为由删除诊断依据。
- Transfer: chart removal test—if the chart never changes a decision, demote or delete it. / 若图表不影响判断，移入详情或删除。

Sources: https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/best-practices/ ; https://grafana.com/blog/grafana-play-updates-a-redesigned-homepage-to-celebrate-our-community/ ; https://play.grafana.org/

### 4.5 AstroPaper — editorial hierarchy / 编辑式内容层级

Evidence: accessible public demo's heading/link structure, upstream repository README (MIT), homepage source listing. Creator: satnaing.

- IA: concise identity/introduction, social routes, curated posts, recent posts, archive. Featured and recent serve different editorial intents; avoid duplicating entries without a reason. / 身份、精选、最新、归档顺序自然。
- Layout/type: textual list of linked headings, dates and descriptions gives repeatable scan rhythm. Font family, actual line length and contrast not measured. / 标题、日期、摘要构成稳定扫描节奏；实际字号等未测。
- Color/spacing: README documents light/dark and customizable schemes. Proposed: constrain accents to links/current state, reserve large gaps between sections, keep item metadata close. / 亮暗主题不等于对比度自动合规；推荐组内紧凑、组间有节奏。
- Interaction: repository documents static search via Pagefind and accessibility support; demo links retrieved but search/focus not operated. / 静态搜索是可复用方向，实际键盘未测。
- Responsive/motion: upstream claims responsive behavior; independent narrow/zoom and reduced-motion tests pending. / 响应式为上游声明，未独立验收。
- Tradeoff: plain article lists are insufficient for photography, game art or visual case-study portfolios. / 纯文本列表不适合主要依赖视觉作品的项目。
- Transfer: use one clear identity and a short selection of work; replace redundant counters with paths to useful content. / 个人主页优先身份与代表作，弱化无实际任务的统计信息。

Sources: https://astro-paper.pages.dev/ ; https://github.com/satnaing/astro-paper ; https://github.com/satnaing/astro-paper/blob/main/src/pages/index.astro

### 4.6 Steam Search — dense but comparable / 密集但可比较

Evidence: public search results and filter text, including multiple sorting criteria and extensive tags. Owner: Valve. No game art copied.

- IA: search/sort, result entries with title, release date and price, then categorical constraints. / 搜索排序、结果和筛选共同支持大型游戏目录。
- Layout/type: repeated metadata enables cross-item comparison; exact row width, artwork dimensions, fonts and spacing not measured. / 一致元数据利于对比，不宣称实际视觉尺寸。
- Color: proposed rule: discount and compatibility have different semantic roles; never depend only on green/red or a promotional badge to convey meaning. / 折扣和兼容性分别编码，不靠颜色单独传达。
- Interaction: long tag list can create scanning cost; make active constraints visible, support removal/reset, and preserve list position. These are recommendations; actual filter operation not tested. / 筛选应可搜索、可清除、保留返回位置。
- Responsive: recommend mobile filter sheet with result count and explicit apply/reset, keep basic sort and active-filter summary outside. / 小屏筛选收纳，但当前条件不能隐藏。
- Motion: avoid resetting scroll or unnecessary list entrance animation during filter changes. / 筛选变化不应引起无意义动效。
- Tradeoff: dense comparison is useful for catalog tasks; long taxonomy can overload new users. / 高密度合理，但分类过长需渐进披露。
- Transfer: use compact, aligned game rows for search; use imagery-rich cards for discovery, not every result. / 检索页偏可比列表，发现页可使用大图。
 
Source: https://store.steampowered.com/search

### 4.7 Ethiack — expressive enterprise storytelling with guardrails / 企业叙事的边界

Evidence: live public content and Awwwards homepage showing Site of the Day for December 12, 2026, by Bürocratik. Dedicated award detail did not load; homepage is the award evidence. Award is not a security or usability certification.

- IA: service proposition, product explanation, three action-oriented capability stages, platform details, customer evidence, and trial/demo routes. / 价值、能力、案例、转化构成完整企业叙事。
- Layout/type: public extraction includes split-letter text and a duplicated product introduction; may represent animation layers, hidden variants or DOM duplication. Actual visual duplication not established. / 文本提取存在拆字与重复，不能直接认定画面重复。
- Color/spacing: exact palette and measured whitespace unknown. Recommendation: one dominant reading focal point per section, distinct section spacing and semantic headings. / 一段只设一个主要阅读焦点。
- Interaction/motion: customer selector buttons and trial/demo routes exist. Animated copy or canvas should have static alternatives and pause/reduced-motion support; not tested. / 动态展示应有静态替代、暂停及减弱动效方案。
- Responsive: test meaningful content order with images or motion unavailable, and ensure CTA is not obscured by sticky effects. / 图片或动效失效时内容仍需可读，CTA 不被遮挡。
- Tradeoff: repetition, promotional metrics and kinetic text may compete with the core promise or burden assistive technology. Verify with rendered and accessibility trees; marketing metrics are not independently validated. / 营销数据与动态叙事可能争夺焦点，待验证。
- Transfer: distinctive motion can strengthen a portfolio or marketing identity, but must not gate navigation or important content. / 品牌可以有动效，任务不能被动效阻挡。

Sources: https://ethiack.com/ ; https://www.awwwards.com/ (award dated 2026-12-12)

### 4.8 Google Store — merchandising versus decision support / 商品陈列与决策支持

Evidence: public US English storefront content and 2026 Webby Best User Interface People's Voice record. Owner: Google; award credits BASIC/DEPT. No assets copied.

- IA: seasonal promotions, popular products, category discovery and product routes. / 季节性推广、人气商品、产品线与详情入口。
- Layout/type: names and short product descriptions provide a repeated semantic structure; actual image grid, heading scale and whitespace unmeasured. / 标题和短描述形成语义结构，实际视觉参数未测。
- Color/spacing: recommended separate campaign colors from persistent commerce states and use consistent spacing for comparable product groups. / 营销色不替代交易状态色。
- Interaction/motion: product links and campaign routes visible in extraction; compare, checkout and carousel operation untested. / 商品链接可验证，比价、购买和轮播操作未验收。
- Responsive: require product labels and relevant CTA remain visible under touch layout and zoom; never make the only next action depend on hover. / 小屏不能依赖悬停。
- Tradeoff: repeated promotion text in extracted content may reflect responsive/animated variants, not necessarily visible redundancy. Multiple promotions may compete; test with actual viewports. / 文本重复不能直接推断画面重复，活动竞争待测。
- Transfer: separate discovery storytelling from comparison and purchase tasks. / 发现、比较、购买各有清晰界面职责。

Sources: https://store.google.com/?hl=en-US ; https://winners.webbyawards.com/winners/websites-and-mobile-sites/features-design/best-user-interface

### 4.9 About Google — corporate routes and editorial content / 企业入口与编辑内容

Evidence: public corporate portal retrieved with top-level navigation for About, Products, Company Info and News, editorial feature stories, categorized footer and video play/pause text controls.

- IA/layout: corporate navigation is separated from changing editorial features; footer offers specialized organizational routes. / 稳定企业入口与时效资讯分离。
- Type/color/spacing: recurring article headings and short descriptions support scanning; exact visual grid, contrast, and spacing unmeasured. / 内容结构清晰，实际设计参数待测。
- Interaction/motion: play/pause text controls are present in extraction; keyboard, playback and focus behavior untested. / 存在播放暂停控件文本，不等于操作已验证。
- Responsive: recommended persistent access to company info and contact on mobile, even when large editorial media is deprioritized. / 移动端保持企业信息与联系方式可达。
- Tradeoff: timely campaigns can dominate the homepage; visitors seeking jobs, press or company information should not need to scan every story. / 新闻活动可能喧宾夺主，招聘、媒体、联系方式需稳定可达。
- Transfer: provide parallel stable navigation and editorial stream rather than burying corporate tasks under campaign blocks. / 稳定入口与新闻流并行。

Source: https://about.google/

### Evidence-limited rubric / 有限证据评分

| Case | Hierarchy | Restraint | Space | Type | Grid | Color | Interaction | Responsive | A11y | Consistency | Motion |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Linear (documented redesign) | 5 | 5 | 4 | 3 | ? | ? | 4 | ? | ? | 5 | ? |
| Primer (spec/API) | 5 | 4 | 4 | ? | 5 | ? | 4 | 5 | ? | 4 | ? |
| GOV.UK (content/spec) | 5 | 4 | 5 | 4 | 4 | ? | 4 | 5 | ? | ? | ? |
| AstroPaper (public content) | 4 | 4 | ? | ? | ? | ? | ? | ? | ? | 4 | ? |
| Steam (public content) | 4 | 3 | ? | ? | ? | ? | ? | ? | ? | 4 | ? |

Rationale: Linear's hierarchy, reduced decoration and consistent headers are documented; typography score reflects compact control text, not readability measurement. Primer and GOV.UK scores assess explicit structural rules and responsive specifications, not measured rendering. AstroPaper and Steam have repetitive semantic item structures; Steam's long taxonomy limits restraint. Grafana, Ethiack and the two Google surfaces are not given numerical scores because the available evidence does not support a meaningful visual audit. No average or accessibility pass is claimed. / 评分只反映上述证据范围，未知项不计算平均值，不给未经渲染的案例强行打分。

## 5. Cross-case patterns / 跨案例设计规律

1. **Task-first density / 任务优先密度**: useful rows may be compact; unrelated chrome should recede. Linear + Steam. Dense is not synonymous with clutter.
2. **Semantic page regions / 语义区域**: navigation, work content and details must have distinct responsibilities; choose route, sheet or inline pane on mobile. Primer + GOV.UK.
3. **Question-driven metrics / 问题驱动指标**: specify decision, data and next action before selecting a chart. Grafana.
4. **Spacing as grammar / 留白是结构语法**: prototype 4/8/12/16/24/32/48 spacing tokens as an illustrative starting point, not a copied system or universal requirement. Smaller within groups, larger between groups. GOV.UK + Linear.
5. **Separate editorial and task navigation / 编辑内容与任务导航分离**: AstroPaper, Google Store and About Google. Keep stable routes visible.
6. **Motion requires a source and purpose / 动效须有来源与目的**: do not animate decoration as if it were state. For a decorative petal, the emission origin must match a visible blossom; for a dialog, motion should explain its relation to the trigger. Preserve reduced-motion and static fallbacks. This is a recommended design rule, not an observed behavior of these cases.

## 6. Anti-patterns / 反面模式

| Problem / 问题 | Root cause / 根因 | Correction / 修正 | Validation / 验收 |
|---|---|---|---|
| Card inside card inside panel / 卡片套卡片 | Components replace hierarchy / 组件代替层级 | One primary region; group by spacing / 主区与留白分组 | Inspect container depth and reading order / 检查层级 |
| Same emphasis for every statistic / 指标同权重 | No decision model / 无决策模型 | Promote exceptions and action-critical metrics / 异常优先 | Can operator identify next action? / 能否找到下一步 |
| Decorative badges repeat labels / 徽标重复标签 | Decoration mistaken for information / 装饰当信息 | Remove redundant badges, retain true states / 保留真实状态 | Compare comprehension and density / 对比理解效率 |
| Icon-only critical actions / 关键操作仅图标 | Space saved at expense of meaning / 牺牲语义 | Text label and accessible name / 明确文字与语义 | Keyboard, touch and first-use task / 键盘触屏首次任务 |
| Mobile desktop shrink / 桌面硬缩小 | No change of layout model / 缺乏布局转换 | Single column, route or sheet / 单列、路由或面板 | 320/390px and zoom tests / 小屏缩放 |
| Motion as visual filler / 动效填空 | No relation to object or state / 无状态关联 | Define source, destination and fallback / 明确来源终点替代 | Reduced motion, loop continuity / 减弱动效与循环 |

## 7. Practical recommendations / 实践建议

For a game catalog: align title, platform, release information and download/action columns; preserve cover ratios without cropping meaningful art; make mobile filter state persistent. / 游戏目录：信息对齐，封面不盲目裁切，筛选状态可见。

For a forum/article page: separate title, author/time, article content and discussion; do not repeat section labels, avoid decorative nested cards. / 论坛文章：标题、作者时间、正文、讨论分层，移除无效卡片。

For a personal profile: one identity hero, representative work, clear contact paths; decorative motion confined to its source region and subordinate to identity text. / 个人展示：身份、代表作、联系路径，装饰动效有来源且不盖文字。

For a monitoring dashboard: show service health, affected targets, time context, then diagnostic details. No number should lack units or freshness context. / 监控后台：健康状态、异常对象、时间窗口、诊断详情，指标含单位与新鲜度。

Acceptance plan / 验收计划 (not executed): 1440×900, 1024×768, 390×844 and 320px width; 200% zoom; keyboard tab/focus/escape; clear active filters, zero results, errors and loading; reduced motion; contrast and meaningful DOM order. For each product measure task completion and compare the baseline before removing controls. / 检查桌面、平板、移动端、缩放、键盘、状态与动效；先测再断言改善。

## 8. Knowledge-base changes / 知识库更新

- This report: [2026-W50](2026-W50-ui-design-research.md).
- Reusable case: [Linear refresh](../research/2026-w50-linear-interface-refresh.md).
- Reusable pattern: [Task-first density and disclosure](../design-patterns/task-first-density-and-disclosure.md).
- Changelog records the report and evidence limitations. No external proprietary images or full commercial designs are stored. / 不复制商业素材。

## 9. Sources and access dates / 来源与访问日期

All entries accessed or attempted on 2026-12-13. Publication dates are distinguished from access dates; cases are studied this week, not necessarily launched this week. / 全部为本期访问或尝试访问，不等于本周发布。

| Source | Evidence / 证据 | Publication/event date |
|---|---|---|
| https://linear.app/now/behind-the-latest-design-refresh | Official design retrospective / 官方回顾 | 2026-03-12 |
| https://linear.app/changelog/2026-03-12-ui-refresh | Refresh changelog / 更新日志 | 2026-03-12 |
| https://linear.app/changelog/2024-03-20-new-linear-ui | Previous refresh / 旧版对照 | 2024-03-27 |
| https://primer.style/product/components/page-layout/ | API examples / 组件规范 | Living docs |
| https://primer.style/product/getting-started/foundations/layout/ | Responsive guidance / 响应式规范 | Living docs |
| https://accessibility.github.com/conformance/primer-docs/ | Docs conformance / 文档合规范围 | 2026-09-08 |
| https://www.gov.uk/ | Public homepage / 官网 | Living page |
| https://design-system.service.gov.uk/styles/layout/ | Layout guidance / 布局 | Living docs |
| https://design-system.service.gov.uk/styles/spacing/ | Spacing tokens / 间距 | Living docs |
| https://design-system.service.gov.uk/ | Official design system / 设计系统 | 2026-10-15 release mentioned |
| https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/best-practices/ | Dashboard guidance / 仪表盘规范 | Living docs |
| https://grafana.com/blog/grafana-play-updates-a-redesigned-homepage-to-celebrate-our-community/ | Official redesign article / 改版回顾 | 2025-11-17 |
| https://play.grafana.org/ | JS shell only / 仅 JS 提示 | Living page |
| https://github.com/satnaing/astro-paper | Open source repository / 开源仓库 | Living repo |
| https://github.com/satnaing/astro-paper/blob/main/src/pages/index.astro | Source listing / 源码页面 | Living repo |
| https://astro-paper.pages.dev/ | Public demo / 公开演示 | Living page |
| https://store.steampowered.com/search | Public catalog / 游戏目录 | Living page |
| https://ethiack.com/ | Public commercial site / 商业官网 | Living page |
| https://www.awwwards.com/ | Ethiack award on homepage / 首页奖项 | 2026-12-12 |
| https://www.awwwards.com/sites/ethiack | Attempted; inaccessible detail / 详情未取到 | Unverified |
| https://www.awwwards.com/sites/yehor-herasymenko-26 | Portfolio discovery only / 作品集线索 | 2026 |
| https://www.cssdesignawards.com/ | Adrien Quechon WOTD homepage / 当日奖 | 2026-12-12 |
| https://www.cssdesignawards.com/sites/adrien-quechon-2026-website/50647/ | Award entry; animated/one-page/WebGL classification / 奖项与技术标签 | 2026-11-04 nomination |
| https://winners.webbyawards.com/winners/websites-and-mobile-sites/features-design/best-user-interface | Award record / 奖项记录 | 2026 |
| https://store.google.com/?hl=en-US | Commercial store / 商业网站 | Living page |
| https://about.google/ | Corporate portal / 企业门户 | Living page |
| https://dribbble.com/search/saas-dashboard | Discovery catalog / 发现目录 | Living page |
| https://dribbble.com/shots/27663724-SaaS-Analytics-Platform-Dashboard | Zajno concept/reference / 设计参考 | Date not established |
| https://www.behance.net/gallery/250637633/Supabase-SaaS-Dashboard-UIUX-Case-Study | Robiul Islam, designer case, not official Supabase UI / 非官方界面 | 2026-06-06 |
| https://www.behance.net/gallery/253218185/ERP-System-Dashboard-Enterprise-SaaS-UIUX-Case-Study?l=13 | Pickolab Studio/Kurnia Majid, concept/process / 概念与过程 | 2026-07-24 |

Licensing / 许可: AstroPaper upstream lists MIT; other projects retain their own license, brand and asset terms. Only links, factual notes, and original analysis are included. Awwwards, CSSDA and Webby rankings are not accessibility or performance evidence. / 不复制截图、不转载商业资产，不以奖项替代实测。

## 10. Open questions / 待验证问题

- Render public demos at multiple viewports and inspect actual whitespace, typography, CSS values, color contrast, mobile nav and focus order. / 待真实浏览器验收。
- Linear authenticated states and Grafana dynamic charts are not independently tested. / 登录态及 JS 图表未验收。
- CSSDA Adrien Quechon and Awwwards Yehor portfolio are candidates for future rendered research; this week excludes them from strong cases because live interface behavior was not verified. / 创意作品待真实页面及动效验证。
- Dribbble and Behance are not production usability evidence. No conversion, accessibility compliance, or performance improvements are asserted for them. / 不把概念作品当作生产产品。
- The source CSS listing for AstroPaper was inaccessible at the attempted path; no inferred CSS token values are presented. / CSS 路径未取到，不编造设计令牌。
