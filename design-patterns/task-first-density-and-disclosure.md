# Task-first density and progressive disclosure / 任务优先密度与渐进披露

## Problem / 解决的问题
Interfaces become crowded when every feature claims a panel, icon, badge or heading. Conversely, excessive whitespace or hidden actions can make expert tasks slower. / 功能不断占用面板、图标、徽标与标题，形成堆积；过度留白和隐藏也会降低效率。

## Context / 适用场景
Administrative tools, SaaS, game catalogs, monitoring, editorial portals. / 后台、SaaS、游戏目录、监控、内容门户。

## Not suitable / 不适用场景
Do not hide safety-critical states, legal disclosures, errors, primary task actions or frequent expert controls for aesthetic reasons. / 不得仅因美观隐藏安全状态、法定说明、错误、主操作或专家高频操作。

## Structural rule / 结构规则
Classify visible information as primary task, supporting context, optional details, or redundant decoration. Keep the first visible, make context quieter but legible, disclose details at the point of need, remove redundant decoration. One primary content surface; use semantic sections and spacing before adding nested containers. / 主任务可见，辅助上下文低权重但可读，详情按需披露，删除重复装饰。主区保持浅层结构。

## Interaction rule / 交互规则
Keep active filters, sort, selection and pending changes visible. A collapsed region needs a clear trigger, explicit label, return route and focus restoration. Preserve search/list position after returning from detail. Avoid hover-only actions on touch devices. / 当前筛选、排序、选择、待保存状态必须可见；折叠有明确入口、返回与焦点恢复。

## Responsive rule / 响应式规则
Change the region model rather than squeezing columns: use one column, separate detail route, or explicit auxiliary sheet as appropriate. Test 320 and 390px widths, 200% zoom, tablet and desktop. / 小屏转换结构，不硬缩列；测试窄屏、缩放、平板与桌面。

## Accessibility / 可访问性
Use visible labels and semantic controls, keyboard operability, visible focus, and adequate contrast. WCAG 2.2 AA target-size minimum is generally 24×24 CSS pixels with specified exceptions; prefer larger touch targets where practical. Do not confuse glyph size with hit area. Honor reduced motion. / 保持语义、键盘、焦点、对比度与触控范围。规范： https://www.w3.org/TR/WCAG22/#target-size-minimum (reference for subsequent implementation validation; not independently opened this run).

## Evidence / 真实案例证据
- Linear official refresh, 2026-03-12: quieter supporting chrome and more consistent controls. https://linear.app/now/behind-the-latest-design-refresh
- Primer PageLayout and layout guidance: separate regions and responsive alternatives. https://primer.style/product/components/page-layout/ ; https://primer.style/product/getting-started/foundations/layout/
- GOV.UK: responsive reading width and spacing scale. https://design-system.service.gov.uk/styles/layout/ ; https://design-system.service.gov.uk/styles/spacing/
- Steam public search: comparable result attributes plus long taxonomy; complexity must be managed rather than deleted. https://store.steampowered.com/search
Evidence accessed 2026-12-13; live interactions were not independently verified.

## Alternatives and tradeoffs / 替代与取舍
Always-visible filters support experts but consume width. A sheet saves space but adds an action. Compact rows facilitate comparison; image-rich cards facilitate browsing. Large whitespace emphasizes important items but can reduce throughput. Choose by task frequency and risk. / 常驻筛选适合专家，抽屉节省空间但增加操作；列表适合比较，卡片适合发现；留白不应损害吞吐量。

## Acceptance checks / 验收检查
- Can users identify the primary next action without guessing? / 能否识别下一步？
- Do active filters remain visible, removable and reversible? / 当前筛选可见且可清除？
- Does deleting a border or badge remove meaning? / 删除装饰是否损失语义？
- Are there competing scroll regions, clipped focus or hidden status? / 是否有多重滚动、焦点遮挡、状态隐藏？
- Compare baseline and candidate using task completion, error/retry rate, time and observed confusion; do not claim improved metrics without actual tests. / 对照任务完成率、错误、耗时与困惑；未测试不宣称提升。
