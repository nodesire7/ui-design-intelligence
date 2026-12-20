# Steam, Epic Games Store and Docusign / Steam、Epic 与 Docusign 界面研究

- Access date / 访问日期: 2026-12-20
- Scope / 范围: game discovery, enterprise portal and task-first SaaS homepages.
- Evidence / 证据: public Steam and Epic browse/search pages; official Epic and Docusign help/release notes; 2026 Webby official winner record. No independent viewport or keyboard test was performed.

## Steam Store / Steam 游戏商店

Sources: https://store.steampowered.com/search/main.php ; https://store.steampowered.com/search/index.shtml ; https://store.steampowered.com/news/posts/?enddate=1687393980

Steam's search surface exposes multiple sort modes and filters for product type, player mode, features, OS, language and accessibility-related game features. Its high density is task-justified: users compare a large catalog. The challenge is to make facets scannable, selected filters visible and reset behavior clear. Long taxonomies can overwhelm new users, so do not copy the full density into unrelated products. Official search updates describe tag, category, developer and publisher suggestions; current responsive and keyboard behavior still needs testing.

中文：Steam 的高密度来自真实的目录比较任务。设计重点应是筛选分类清晰、已选条件可见、重置路径明确，而不是删掉有价值的筛选。长分类对新用户仍有负担。

## Epic Games Store / Epic 游戏商店

Sources: https://store.epicgames.com/browse?lang=en-US ; https://www.epicgames.com/help/c-32735058/c-Trending_0/how-to-use-filters-in-the-epic-games-store-a26699735 ; https://www.epicgames.com/help/c-32735058/c-31292734/how-do-i-find-a-game-in-the-epic-games-store-a24207506

Browse separates popular genres from keyword, event, price, genre, feature, type, platform and subscription filters. This separates exploratory browsing from precise narrowing. The filter taxonomy is long; on mobile, selected counts and panel state should be obvious. That is a risk to test, not a confirmed defect.

中文：热门类型负责启发探索，筛选负责精确缩小范围。小屏需要明确的筛选开关、已选数量和返回列表后的条件保持。

## Docusign / Docusign 企业 SaaS 首页

Sources: https://support.docusign.com/s/document-item?_LANG=enus&anchor=xvj1728656455508__section_mfq_xld_ddc&bundleId=mapdbdc110b-42e6-4b61-9a85-d607b5c9c901&language=fr&topicId=cona546c4df-1d09-410b-90eb-dcd958efe1df.html ; https://winners.webbyawards.com/2026/websites-mobile-sites/features-design/best-practices/372657/docusign

The December 2026 official homepage refresh brings key account information forward, shows dynamic overview counters, up to three recommended actions and a Tasks widget for recently assigned work. Profile and signature imagery move to Manage Profile, reducing low-frequency decoration on the task surface. The 30-day counter window is more immediate than a six-month overview. A risk to validate: personalized/recommended actions must not hide the full action set or make navigation unpredictable.

中文：Docusign 把登录后最重要的账户信息、待办与下一步操作放在前面，把头像和签名图片移至资料管理。值得借鉴的是按当前任务安排首页，而非单纯展示产品模块。

## Reusable rules / 可复用原则

1. Keep exploratory browse separate from precision filters. / 浏览探索与精细筛选分层。
2. Make active filters visible, reversible and persistent when returning from details. / 已选筛选可见、可撤销、返回后保留。
3. Put assigned tasks and next actions ahead of generic activity counters. / 待办与下一步优先于泛化计数。
4. Move low-frequency profile decoration away from task-critical surfaces. / 低频个人装饰退出任务关键区。
5. Test long filter panels and personalized action menus at mobile widths and with keyboard. / 在移动端和键盘下测试长筛选与个性化操作菜单。

