# Weekly UI Design Research / 每周 UI 设计研究

- Week / 周期: 2026-W52 (2026-12-21 — 2026-12-27, ISO)
- Research date / 研究日期: 2026-12-27
- Sources checked / 检索来源: GitHub, Awwwards, Dribbble, Behance, CSS Design Awards, Webby Awards, official production pages, Carbon Design System and W3C.
- Theme / 主题: 让筛选、搜索与动效服务于任务 / Task-preserving discovery, filters and motion
- Evidence scope / 证据范围: public page extraction, repository README, official product illustrations/descriptions, official specifications, award records and creator descriptions. Local HTTP requests to two live sites failed DNS resolution on this date; no independent rendered screenshots, computed styles, keyboard, mobile, logged-in or motion tests were completed. All visual interpretations below are limited to the available evidence; proposed measurements are not measured site values.

## 1. Executive summary / 执行摘要

本周不重复 W50 的视觉降噪或 W51 的区域划分，而研究用户进入复杂内容之后，如何保持方向感。六个主案例分别覆盖分析 SaaS、企业表格、游戏发现、文化档案、商业活动官网及 B2B 企业门户。核心结论：保留任务上下文比把界面做空更重要。筛选需要可解释、可撤销；搜索需要可返回的结果；动效需要可跳过的任务路径。12 月 27 日 CSSDA 获奖案例 The Rechabite 是很好的对照：品牌表现可强烈，但票务的名称、时间、地点和动作仍须明确。

This week builds on W50's visual restraint and W51's region ownership without simply repeating them. The six main cases examine analytics, enterprise tables, game discovery, an archive, an events website and a B2B portal. The guiding principle is preserving task context rather than making a screen empty. Filters need reversible state; exploration needs a way back; motion needs a direct alternative. The Rechabite, CSSDA's December 27 winner, provides a useful contrast between expressive branding and concrete event information.

## 2. Selection methodology / 筛选方法

- A: publicly retrieved page structure, repository or normative specification; B: official product/creator/award claims; C: portfolio concepts. These are evidence categories, not scores. / A 为公开结构、仓库或规范，B 为官方或创作者陈述，C 为概念稿。
- Select by transferable task logic and counterexamples rather than popularity. Separate current discoveries from publication dates; older products may be newly researched this week. / 按可迁移的任务逻辑筛选，不按热度；旧案例不冒充本周上线。
- No numeric rating for unobserved visual/accessibility dimensions. Hierarchy, content and documented interaction are evaluated; actual type, color contrast, spacing, responsive and animation measurements remain unknown unless explicitly documented. / 不为未观察维度打分。
- Copyright: original criticism and links only, no proprietary screenshots or files; Umami's repository declares MIT, but this does not automatically license all marketing assets. / 不复制商业素材。

## 3. Top discoveries / 本周重点发现

| Case / 案例 | Domain / 范围 | Evidence | Why / 价值 | Main risk / 风险 |
|---|---|---|---|---|
| [Umami](https://umami.is/) | SaaS, analytics, web, visualization | A/B | Metric context and overview-to-analysis | Scope and filter ambiguity |
| [Carbon data table](https://www.carbondesignsystem.com/building-blocks/core/components/data-table/guidelines) | Admin, components, design systems | A | Density as a deliberate control | Compact rows and hidden actions |
| [itch.io](https://itch.io/games) | Games, discovery, mobile web | A | Real multidimensional catalog | Long filter groups |
| [Pentagram Archive](https://www.pentagram.com/archive) | Portfolio, creative discovery | A/B | Visual attributes as search inputs | AI results and orientation |
| [The Rechabite](https://therechabite.com.au/) | Commercial website, mobile web | A/B | Event tasks alongside expressive brand | Repeated animated labels |
| [DEScycle](https://www.descycle.com/) | Corporate portal | A | Separate buyer-intent paths | Jargon and competing claims |
| [Georgi Valkov portfolio](https://koigeorgi.com/) | Personal portfolio, WebGL | B only | Immersive metaphor with claimed fallback | Live page inaccessible to retrieval |
| [Dribbble: Microsurvey Builder](https://dribbble.com/shots/27668637-Modern-SaaS-Analytics-Dashboard-Design) | SaaS concept | C | Separate setup and monitoring | No demonstrated production behavior |
| [Behance: Shape](https://www.behance.net/gallery/251764655/Shape-Business-Management-Dashboard-UIUX-Design?l=37) | Enterprise concept | C | Muted palette and unified operations | Unverified outcome claims |

## 4. Deep case studies / 深度案例拆解

### 4.1 Umami — scope before numbers / 先定义数据范围

**Evidence / 证据:** original MIT repository [S1], official v3 docs [S2], commercial product presentation [S3]. The marketing example is not an independently tested logged-in workspace. Documentation distinguishes acquisition, behavior and conversion, and provides further reporting paths.

**IA and layout / 信息架构与布局:** 官方示例先呈现站点、时间范围与访问人群，再呈现关键数值和趋势；产品区域区分流量与行为，分析主题进一步拆分。优点是同一任务内可以形成“概览—趋势—原因”路径。风险是功能扩展后，导航和每张卡片都可能争抢注意力；多个站点或分群上下文不清时，正确数字也会被误读。
The product presentation places site/time/audience context around a metric summary and trend, while docs expose deeper analytic tasks. The benefit is a path from overview to explanation; the risk is proliferating controls or silently changing scope.

**Typography, color, spacing / 排版、色彩与留白:** 建议将数字、单位、变化值、日期区分权重；指标名称可小于数字但不可低对比；用中性画布和有语义的系列色，图表不能只靠颜色区分。统一指标行基线、图表轴线和区间间距，不用每个数值套一个重卡片。以上是建议，官网实际字号、色值与间距未测。
Suggested hierarchy: emphasize the metric, retain readable units and time context, align baselines, use semantic chart colors plus labels, and group related metrics without unnecessary card borders. Actual fonts, colors and gaps were not measured.

**Interaction, motion, responsive / 交互、动效与响应式:** 任何图表下钻应显示继承的时间、站点、分群；加载时保持结构稳定，错误时区分无数据与加载失败。移动端建议先显示目标与趋势，再显示来源排名；图表 tooltip 应有触控及键盘等价路径。未测试真实操作和转场。
A drill-down should carry explicit scope, with stable loading layout and distinct error/empty states. On mobile, put the key outcome and trend before breakdowns; provide non-hover access to chart details. These are proposed acceptance checks, not observed behavior.

**Tradeoff / 取舍:** 适合分析与运维工作台；不宜把营销展示直接当作交易后台。需用长名称、多站点、异常数值、空数据测试信息密度。 / Useful for analytic workflows, not a ready-made transaction UI. Test long names, many sites, outliers and empty data.

### 4.2 IBM Carbon — tables are work surfaces / 表格是主工作区

**Evidence / 证据:** current Carbon guidelines and specifications [S4–S5], updated guideline date 2026-09-30. These are documented components, not executed tests.

**IA, layout and spacing / 信息架构、布局与间距:** Carbon separates table-level controls, column headings, data rows and pagination. Its documented row options are 24/32/40/48/64 px, with 40 px the ordinary default; headings share row sizing. Specification includes 16 px edge padding. This is a concrete density ladder, not a universal mandate. / 将整体操作与行级操作分离，避免一行复制一组全局功能。紧凑尺寸用于高频扫描，不应成为所有后台的默认值。

**Typography and color / 排版与色彩:** 保持列名与内容的语义区别，数字右对齐是本研究对比较型数据的建议；使用弱分隔、可选交替背景、可见选中状态，避免彩色状态成为唯一提示。规范可约束结构，但最终字体和对比需验收。
Use clear column labels, aligned numeric values where appropriate, restrained separators and non-color-only status encoding. Actual rendered contrast and type remain untested.

**Interaction and motion / 交互与动效:** 文档支持排序、行扩展、选择、批量操作以及触摸场景保留溢出菜单；建议批量选择后显示数量、取消选择和后果，展开内容仅放低频细节。避免展开行中再塞入可滚动表格。加载骨架可以维持空间连续性。
Documented interactions provide a useful vocabulary. Our rule: show selection scope and consequences, keep expanded content shallow, and keep loading geometry stable.

**Responsive / 响应式:** 触摸菜单保留是文档证据，不证明整个表格在小屏可用；关键列优先，必要二维表格可独立横向滚动，其他详情进入单独区域。测试键盘焦点、24px minimum criterion with exceptions [S6], long translations and pagination after filter changes.
**Strength / 优点:** density and affordance are independently configurable. **Weakness / 缺点:** indiscriminate compactness reduces touch comfort and can obscure actions. **Unsuitable / 不适用:** spreadsheet editing, complex free-form visualization or workflows better modeled as forms.

### 4.3 itch.io — rich catalog facets / 游戏目录的多维发现

**Evidence / 证据:** public catalog [S7] retrieved on 2026-12-27; it exposes platform, AI assistance, price, recency, genre, input methods, session length, multiplayer and accessibility facets, plus sorting and result count.

**IA and layout / 信息架构与布局:** 内容目录不是只有封面网格。平台和输入方式等直接影响是否可玩，时长和无障碍也是真实筛选维度。公开结构先呈现筛选分组，再给出排序和结果列表。优势是玩家可定义自己的发现路径；风险是多组长标签给低频用户带来扫描成本。
A catalog serves feasibility and preference, not just visual browsing. The extracted page exposes meaningful facets and result controls; a long inventory of facets can nonetheless tax novice users.

**Typography, color, spacing / 排版、色彩与间距:** 建议封面之外保留标题、类型、价格/可玩状态；标签组标题清晰，长尾标签收纳到“更多”，组间距应大于组内间距。避免每个标签都使用高饱和彩色胶囊。当前网站实际网格、字号、颜色未测。
Keep the title, type and access information legible independently of artwork; use stronger spacing between facet groups than within groups. These are proposals rather than measured itch.io styles.

**Interaction and responsiveness / 交互与响应式:** 推荐 URL 保存可分享筛选、显式已选项、结果数量、清除全部、返回恢复位置；验证筛选组合无结果以及排序变化。手机可采用带已选数量的筛选入口和可关闭面板，不能把所有侧栏压成窄列。未验证当前站点的这些操作。
Preserve shareable state and return position; test empty intersections and sort changes. On mobile, use a clear filter entry with visible active state. Do not infer current functionality from the extracted listing.

**Tradeoff / 取舍:** 适合大型游戏、媒体、资源目录；单一产品营销页不需要大量维度。目录的必要密度不应被当成缺陷。 / Rich facets fit large catalogs, not one-product landing pages.

### 4.4 Pentagram Archive — discovery beyond keywords / 从关键词搜索到属性探索

**Evidence / 证据:** Webby 2026 Best User Experience winner [S8], AREA 17 account [S9], public archive result example with a color query [S10]. The canonical homepage extraction returned only a tag-manager link, so no rendered landing page or actual AI ranking was verified.

**IA and layout / 信息架构与布局:** 创作者描述按视觉特征与主题探索跨年代作品。公开结果 URL 可见颜色参数和项目/设计师名称。启发在于让不知道作品名称的用户也可进入；风险是结果相关性不透明、浏览后难以回到上一组条件。
Attribute-based discovery supports users who do not know a title. A color-query route exposes a plausible state representation; it does not prove ranking quality or back-navigation behavior.

**Typography, color, spacing / 排版、色彩与间距:** 建议视觉作品承担主要展示权重，界面自身保持安静；色彩筛选样本配文字、名称和可访问标签，网格对齐但允许图像比例差异；项目标题与作者应不依赖 hover。未获得可靠的实际渲染测量。
Let work be the visual focus while keeping author/title persistent. Give swatches text equivalents, allow image proportions, and do not require hover for essential labels. No pixel-level observation is claimed.

**Interaction, motion, responsive / 交互、动效与响应式:** 推荐同时支持明确名称搜索和探索式属性搜索；保留查询路径、结果解释、清除、失败回退、无动画路径。在移动端将探索条件与结果分区，避免全屏介绍阻断访问。AI 与动效的实际行为待测。
Use complementary known-item search and exploratory search, preserve query history, offer reset and fallback, and test narrow viewports. Exploratory AI is not a substitute for deterministic search in transactional systems.

**Tradeoff / 取舍:** 适合设计档案、影视图库和灵感发现；精确库存、订单、下载任务不能依赖语义搜索作为唯一入口。 / Strong fit for creative archives; weak as the sole interface for exact retrieval.

### 4.5 The Rechabite — expressive brand, explicit task / 强品牌与明确任务并存

**Evidence / 证据:** homepage [S11], event listing [S12], Awwwards Honorable Mention dated Nov 12 [S13], CSSDA WOTD dated Dec 27 [S14]. The latter is a new award this week, not a claim of a new site launch.

**IA and layout / 信息架构与布局:** 首页文本呈现活动与预订入口、活动列表、餐饮、场地等区域；活动项具备名称、时间、场地和票务链接。地点楼层本身为有意义的组织隐喻。风险是首页促销、节目和空间介绍相互竞争，用户可能需要滚动过长才找到目标。
Event metadata and ticket actions supply task anchors within a strongly branded venue site. The building/floor metaphor maps to real places, but multiple promotions can compete.

**Typography, color and motion / 排版、色彩与动效:** Awwwards records expressive typography, animated lettering, transitions and interactive illustrations; CSSDA describes bold color and scroll motion. Extracted homepage contains repeated fragments of animated names and links. This is a concrete review signal, not proof of an accessibility failure: DOM duplication may be hidden correctly. 建议展示字体服务品牌，日期与票务用稳定、清晰的正文样式；给动效克隆元素 aria-hidden，保留一个语义标题或链接。
The extracted repetition is a reason to inspect the accessibility tree. Keep expressive type in identity, legible stable text for event data, and hide decorative duplicates from assistive technology. Contrast, spacing and animation timing remain unmeasured.

**Responsive and interaction / 响应式与交互:** 检查窄屏票务入口、触控按钮、减少动效、键盘焦点及第三方购票返回。滚动叙事可以增强空间连续性，但不能要求等待动画才能购票。 / Test ticket access without animation, on touch and keyboard, including third-party return behavior.

**Tradeoff / 取舍:** 适合文化、活动和品牌体验；不适合复制到运维后台、支付或高频工作界面。 / Borrow the relationship between real-world structure and motion, not its entire aesthetic.

### 4.6 DEScycle — audience-aware corporate navigation / 面向不同受众的企业门户

**Evidence / 证据:** company homepage, two audience landing pages, FAQ [S15–S18]. The source contains business claims; research assesses presentation, not factual efficacy of its technology.

**IA and layout / 信息架构与布局:** 首页建立行业问题、平台与应用，再分别面向回收商和制造商/数据中心解释价值。专页可改变信息顺序而保持公司身份一致。相比把所有客户需求堆进一个长首页，这种受众路径更能让用户定位。
The homepage introduces the problem and platform, while audience-specific pages explain value in different terms. This reduces the need for one undifferentiated message.

**Typography, color, spacing / 排版、色彩与留白:** 建议一个页面只有一个主张，技术术语首次解释；数字大标题必须同时标明来源、年份、单位与范围。使用连续阅读节奏、章节标题和段落间距，避免每个营销观点套卡片。实际字体、颜色和留白未测。
Use a single proposition per section, define jargon, contextualize quantitative claims and rely on editorial spacing before card decoration. Actual visual tokens were not verified.

**Interaction and responsive / 交互与响应式:** 建议受众入口直接可达，FAQ 可分享深链接，联系方式与主要任务一致；手机端先放问题与受众入口，再放长技术解释。测试两个不同角色能否迅速找到合适方案。 / Validate audience routing, contact discovery and narrow-screen reading order.

**Tradeoff / 取舍:** 适合多角色 B2B 门户；简单工具无需按角色增加导航层级。 / Useful for multi-audience B2B, not a reason to add layers to simple products.

### 4.7 Discovery-only references / 仅发现级参考

- Georgi Valkov: CSSDA WOTD Dec 26 [S19]; creator describes a first-person WebGL portfolio with a readable fallback [S20]. Direct live page retrieval failed. Treat the fallback as a claim, not a verified pass. / 游戏化作品集可以传达作者能力，但项目与联系方式必须有可直接访问的普通页面。
- Dribbble: Alamgir Hossain's concept [S21] describes a staged survey builder and status table. Good question: should setup and monitoring share a screen? No independent prototype or outcome verification. / 静态作品只作为流程与视觉方向候选。
- Behance: Shape by IdeaDotz [S22] describes sage/off-white and Neue Montreal, and claims improved decisions. No independent methodology verified; numerical outcomes excluded. / 柔和配色不是低认知负荷的证据。
- CSSDA Looking for D. V., Dec 23 WOTD [S23], a game-like recruiting site. Not promoted to deep case because direct task flow and fallback were not verified. / 游戏式招聘仅作候选。

## 5. Cross-case patterns / 跨案例设计规律

1. **Visible query scope / 查询范围可见:** object, time, filters, sorting and result count must not silently diverge. Keep controls close to the work surface; distinguish global scope from local selection.
2. **Density by task / 任务驱动的密度:** operational scanning benefits from aligned compact rows; exploration and long reading need stronger inter-group spacing. Do not use one card radius or row height everywhere.
3. **Direct path alongside discovery / 探索与直达并存:** creative AI search and immersive motion can enrich discovery, while known-item search and ordinary navigation remain available.
4. **Motion maintains continuity / 动效维持连续性:** transition explains origin/destination or state change. Decorative animation must not delay actions or duplicate semantic content.
5. **Semantic data / 有语义的数据:** unit, time window, comparison baseline, source and status travel with a number. Missing data is not zero.

## 6. Anti-patterns / 反面模式

| Risk / 问题 | Root cause / 根因 | Fix and verification / 修复及验收 |
|---|---|---|
| Filter maze / 筛选迷宫 | Too many equally weighted facets | Prioritize feasibility facets; test a 3-filter task and clear/reset |
| Invisible scope / 范围隐身 | Filters applied only inside panels | Show active query and count in main region; verify URL/back |
| Card nesting / 卡片套卡片 | Layout confused with grouping | Align within one surface; compare depth and visible rows |
| Meaningless badges / 无意义徽标 | Every metadata field promoted | Keep only decision-affecting statuses; use text for other fields |
| Motion gating / 动效挡路 | Branding precedes core task | Direct navigation + reduced motion, test with keyboard |
| Repeated labels / 重复标签 | Animation clones leak to semantics | Inspect accessibility tree and unique focusable actions |
| Mobile squeeze / 移动端挤压 | Desktop grid scaled down | Reflow around user tasks; test 390px and 320px equivalent |
| Decorative chart overload / 图表装饰泛滥 | More widgets mistaken for insight | One question per plot; preserve units, labels and tabular alternative |

## 7. Practical recommendations / 实践建议

These are generic proposed implementation rules, not audited changes to other repositories. / 以下为可落地建议，不代表其他项目已修改。

- P1 game catalog: title and feasibility metadata remain readable, offer explicit active filter summary and reset; test switching platform/genre, no results, detail/back and mobile.
- P1 analytics/admin: align key values and scope; implement loading/empty/error/permission states; use 40px as an initial table-row candidate, 48px where touch comfort is needed; compact 32px only after task testing.
- P1 corporate site: role-based entry points where real audiences differ; accessible heading structure, visible CTA and source-backed claims.
- P2 portfolio: optional immersive presentation, direct project/contact list, keyboard and reduced motion; no automatic audio required for access.
- Suggested original tokens (not extracted site metrics): 4/8/12/16/24/32/48 spacing, 14–16px reading text as a starting point, accessible contrast verified against WCAG, 44px touch targets as a design preference rather than a WCAG AA universal rule.

### Acceptance matrix / 验收矩阵

| Task / 任务 | Proposed check / 验收 |
|---|---|
| Known item / 精确查找 | Search a known name; result and return state preserved |
| Exploration / 探索 | Apply 3 filters; visible context, clear individual/all, stable back |
| Dense table / 密集表格 | 100 rows, long labels, sort, select, batch action and empty result |
| Chart / 图表 | Identify metric and units, compare time windows, access details without hover |
| Responsive / 响应式 | 1440×900, 1024×768, 390×844; 320 CSS px reflow where applicable |
| Accessibility / 无障碍 | Keyboard-only, visible focus, screen-reader labels, WCAG target size and contrast |
| Motion / 动效 | Reduced motion, no blocking intro, no duplicated focus or unexpected sound |

No check above is marked passed on a production interface this week. / 以上均为待执行验收，不冒充实测通过。

## 8. Knowledge-base changes / 知识库更新

- This independent W52 report (does not replace W50/W51).
- Companion case: [itch.io catalog discovery](../research/2026-w52-itchio-catalog-discovery.md).
- Reusable pattern: [Visible query scope and reversible discovery](../design-patterns/visible-query-scope-and-reversible-discovery.md).
- README and CHANGELOG updated as publication indexes; connector readback is the publication verification, not a UX test.

## 9. Sources and access dates / 来源与访问日期

All URLs below were retrieved via public web evidence on 2026-12-27 unless explicitly marked failed. Source publication dates are distinct from access dates. / 以下统一访问日期为 2026-12-27；发布日期不等于访问日。

- S1 GitHub Umami (MIT): https://github.com/umami-software/umami?pubDate=20260424
- S2 Official Umami v3 docs: https://docs.umami.is/docs
- S3 Umami public product presentation: https://umami.is/
- S4 Carbon data table guidelines (updated 2026-09-30): https://www.carbondesignsystem.com/building-blocks/core/components/data-table/guidelines
- S5 Carbon specifications: https://www.carbondesignsystem.com/building-blocks/core/components/data-table/specifications
- S6 W3C WCAG 2.2 Recommendation (2024-12-12): https://www.w3.org/TR/WCAG22/
- S7 itch.io public catalog: https://itch.io/games
- S8 Webby 2026 winner: https://winners.webbyawards.com/2026/websites-and-mobile-sites/features-design/best-user-experience/363516/pentagram-archive
- S9 AREA 17 project discussion: https://area17.com/ideas/area-17-pentagram
- S10 Pentagram public color-query example: https://www.pentagram.com/archive/results?color=fdcf30
- S11 The Rechabite homepage: https://therechabite.com.au/
- S12 Events: https://therechabite.com.au/whats-on/
- S13 Awwwards Honorable Mention (2026-11-12): https://www.awwwards.com/sites/the-rechabite
- S14 CSSDA current winners (2026-12-27): https://www.cssdesignawards.com/ ; historical list: https://www.cssdesignawards.com/wotd-award-winners
- S15 DEScycle homepage: https://www.descycle.com/
- S16 Recyclers: https://www.descycle.com/recyclers-and-itads
- S17 Manufacturers: https://www.descycle.com/for-manufacturers-and-data-centres
- S18 FAQ: https://www.descycle.com/faqs
- S19 CSSDA Dec 26 record: https://www.cssdesignawards.com/?preview=true ; winner history at S14
- S20 Creator portfolio statement: https://contra.com/p/R3WgrYWl-koi-georgi-3-d-portfolio
- S21 Dribbble concept: https://dribbble.com/shots/27668637-Modern-SaaS-Analytics-Dashboard-Design
- S22 Behance concept (2026-06-26): https://www.behance.net/gallery/251764655/Shape-Business-Management-Dashboard-UIUX-Design?l=37
- S23 CSSDA Dec 23 WOTD: https://www.cssdesignawards.com/sites/looking-for-d-v/50883/
- Additional direct attempts: https://koigeorgi.com/ (retrieval failed); https://www.pentagram.com/archive (only tag-manager link extracted). Local DNS failed for https://therechabite.com.au/ and https://itch.io/games despite successful web-service retrieval.

## 10. Open questions / 待验证问题

1. Actual spacing, typography, colors, contrast and responsive layout require rendered screenshots and computed styles; local DNS was unavailable this run. / 视觉测量待补。
2. Verify production filter persistence, scroll restoration, selected-state visibility and accessibility tree. / 筛选状态、返回位置、语义树待测。
3. Verify WebGL fallback, animation timing, reduced-motion support and real device performance. / WebGL 回退与动效待测。
4. Verify logged-in Umami workflows with authorized demo/test data; no production account was accessed. / 未登录真实产品。
5. Do not infer usability gains from award scores or creator-reported percentages. / 不用奖项或自述代替验收。

**Bilingual conclusion / 双语结论:** 让用户始终知道自己正在看什么、如何到达这里、如何返回以及下一步能做什么。 / Users should always know what they are looking at, how they arrived, how to return and what they can do next.
