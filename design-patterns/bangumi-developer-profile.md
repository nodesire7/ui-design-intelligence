# Bangumi-Inspired Developer Profile / 番组风格开发者主页

A profile README pattern that combines editorial identity, illustrated project subjects, and live engineering activity without turning the page into a dashboard full of decorative widgets.

## Visual language
- Sakura pink as the primary accent, supported by warm white, pale lavender, mint, and peach.
- Use original SVG artwork for the hero, section headings, and project cover illustrations.
- Project artwork should share a coherent illustration system while using distinct subject palettes.
- Use compact category metadata, a clear subject title, one concise description, and explicit product/source links.
- Keep the page calm: avoid excessive badges, trophy walls, counters, and repeated sections.

## Recommended information architecture
1. Identity / About — one clear positioning statement and concise description.
2. Development focus — product engineering, automation, game utilities, infrastructure.
3. Featured projects — curated subject entries with original SVG covers.
4. Technology — grouped by role, not an unstructured icon wall.
5. GitHub activity — contribution calendar, profile stats, language distribution, and a small recent activity trend.
6. Ecosystem — one compact overview of related services.
7. English — collapsed or otherwise secondary to avoid duplicating the full page.

## Activity visualization
Use real, refreshable sources rather than hard-coded contribution counts or fabricated heatmaps.

Potential embeds:
- GitHub contribution chart: `https://ghchart.rshah.org/{hex-color}/{username}`
- GHStats profile card: `https://ghstats.dev/api/card?username={username}&theme=sakura`
- GHStats language card: `https://ghstats.dev/api/langs?username={username}&theme=sakura&layout=bar`
- GHStats activity sparkline: `https://ghstats.dev/api/sparkline?username={username}&days=30`

These are third-party services. Verify availability periodically, link to provider documentation/source, and consider self-hosting or GitHub Actions-generated SVGs if uptime, privacy, or rate limits become important. Do not assume private contributions are public; GitHub profile visibility settings control that. GitHub contribution attribution follows GitHub's contribution rules.

## SVG guidance
- Use SVG for original illustration, section identity, and compact diagrams.
- Do not place long paragraphs or small essential text inside a fixed 1200px SVG; it becomes unreadable on mobile.
- Keep essential information as Markdown/HTML text so it wraps naturally.
- Give every image meaningful alt text.
- Prefer local repository SVG assets for owned artwork; external SVG endpoints should be used only for data that must stay live.

## Responsive rules
- Avoid fixed-width layouts and multi-column tables for essential content.
- Test 1440px desktop and ~390px mobile.
- Project rows must not leave text in a narrow column beside a large cover on mobile; adjust image width or stack content.
- Every external image should be checked for availability and sensible intrinsic dimensions.

## Content quality
- Prefer a small number of strong projects over exhaustive repository lists.
- Do not invent "currently building", release, achievement, or metric claims.
- A metric should add useful context; omit vanity counters that do not help understand the work.
- Do not repeat projects in both the featured-project list and ecosystem section unless the second appearance explains a different relationship.

## References
- PandaBangumi: https://github.com/mikusaa/Typecho-Plugin-PandaBangumi
- PandaBangumi usage/design article: https://www.himiku.com/archives/pandabangumi.html
- GitHub profile contributions: https://docs.github.com/en/account-and-profile/concepts/contributions-on-your-profile
- GHStats: https://github.com/rowkavdev/GitHub-profile-stats
