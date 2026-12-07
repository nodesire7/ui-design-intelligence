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
- GHStats profile card: `https://ghstats.dev/api/card?username={username}&theme=default&bg=fffafd&text=514652&title_color=d86f92&icon_color=e88eaa&border_color=f3dce5`
- GHStats language card: `https://ghstats.dev/api/langs?username={username}&theme=default&layout=bar&bg=fffafd&text=514652&title_color=d86f92&border_color=f3dce5`
- GHStats activity sparkline: `https://ghstats.dev/api/sparkline?username={username}&days=30`

These are third-party services. GHStats currently documents built-in themes such as Default, Light, Radical, Tokyo Night, Dracula, Nord, Gruvbox, Catppuccin, Ocean, Sunset, Forest, Midnight, Night Owl, Solarized, Ayu, Rose Pine, Kanagawa, and Material Palenight; `sakura` is not a documented built-in theme. Use `theme=default` with custom pink color overrides for a sakura palette. Verify availability periodically, link to provider documentation/source, and consider self-hosting or GitHub Actions-generated SVGs if uptime, privacy, or rate limits become important. Do not assume private contributions are public; GitHub profile visibility settings control that. GitHub contribution attribution follows GitHub's contribution rules.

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


## Focus section pattern
For a developer profile with four broad disciplines, prefer a 2×2 grid of compact rows over a four-column fixed-width SVG infographic. Use individual 48–64px SVG icons and keep labels/descriptions as text so they remain readable on mobile. Limit each item to one heading and one short description. Avoid English subtitle + Chinese title + extra caption all competing for attention.


## Profile activity and stats: avoid duplicate timelines
- Prefer GitHub's native contribution calendar and Activity Overview as the canonical activity record.
- Do not embed a second annual contribution heatmap or a second recent-activity timeline in the README unless it provides a distinct, necessary view.
- Keep README stats concise: a small set of live repository/follower/star badges is sufficient.
- Do not depend on one third-party SVG card service for the entire stats area. Check its public status page before adopting it.
- If an external card API is degraded, remove the broken cards rather than stacking more providers. Use documented Shields.io GitHub endpoints for simple metrics, with restrained styling.
- Keep technology categories in the Toolbox section; do not repeat the same tech logos again under About.
- For the Focus section, use individual small SVG icons with text labels. Prefer a single-column list in Markdown if a 2-column HTML table makes mobile cells too narrow.


## Technology toolbox pattern
- Group tools by their role: languages, frontend/application, data, infrastructure, engineering workflow.
- Keep the number of groups small and the category names meaningful.
- Use recognizable public SVG brand icons at a consistent 24–32px size, with the technology name as readable text.
- Keep runtime tools (for example Node.js) distinct from frontend frameworks.
- Do not show a technology merely because it is fashionable; include it only when supported by actual project use or an explicit user statement.
- Avoid a dense wall of logos, skill-level meters, and decorative progress bars.
- Use a custom section-heading SVG if it adds identity, but keep all technology names as text so they wrap naturally on mobile.
- Verify every external icon URL before committing.


## Project subject covers and detail
- Treat each featured project as a curated subject, not a generic equal-size feature card.
- Give each project an original cover illustration that communicates its actual product category and interface: media discovery/player, resource dashboard, or automation/news publishing.
- Keep cover dimensions and visual grammar consistent while giving each project a distinct pastel accent.
- The project copy should state what it does, what value it provides, and the real product/source links.
- Include a short technology line only when verified from the project's own README or source. Do not invent stack items or claim proficiency levels.
- Keep one primary product link and one source link; avoid repeating the same project again in multiple lists.

## Seamless Sakura animation on GitHub
- Use a small, transparent SVG with SMIL `<animateTransform>`; GitHub sanitization removes scripts and CSS animation, while SMIL animation is supported in SVG images.
- Stagger each petal's start time and vary duration/drift to avoid mechanical synchronized movement.
- Loop each petal from above the visible viewport to below it, so the reset occurs off-canvas and does not create a visible jump.
- Keep motion subtle, decorative, low-contrast, and lightweight. Do not animate text or essential controls.
- Verify the SVG in a real browser and on GitHub's rendered README; do not infer animation playback solely from XML validity.

## Technology toolbox visual consistency
- Keep technology logos and names in one consistent badge language (same height, radius, palette, and spacing).
- Group badges by actual role: languages, application development, data/search, infrastructure/delivery.
- Use public Simple Icons slugs through Shields.io SVG badges when a uniform appearance is more important than mixed logo tile styles.
- Verify logo slugs and project usage; do not include a logo just to fill a row.
- Keep the category labels as text and allow badges to wrap naturally on mobile.


## Corrected Sakura integration rule
- Do not insert a separate narrow animated strip between README sections; it reads as an unrelated banner/widget.
- If the target is a GitHub Profile README, integrate blossom branches and falling petals into the existing hero SVG itself.
- Use a recognizable five-petal cherry blossom motif for flowers and a tapered asymmetrical petal silhouette for falling petals; avoid symmetric heart-shaped silhouettes.
- Stagger independent falling paths and durations. Keep resets outside the visible hero viewport so each cycle does not visibly snap.
- Be explicit about the platform limitation: a GitHub README cannot reliably host a fixed, page-wide animated overlay because arbitrary CSS positioning and scripts are sanitized. A hero-integrated animated SVG is the reliable design compromise; a true full-page effect requires a separately hosted webpage.


## Motion placement rules for this profile
Use motion only where it adds meaning or a natural sense of life:
- **Hero:** the main sakura blossom branch and a small number of drifting petals. This is the primary ambient motion layer.
- **Cinema project cover:** a slow, soft pulse around the play control to reinforce playback.
- **PanIndex cover:** barely perceptible vertical drift on resource folders to suggest organized, active content.
- **60s cover:** a subtle pulse on the progress/collection indicator to suggest an automated pipeline.
Avoid animating section headers, technology badges, body text, statistics, or every decorative element. Keep motion low-amplitude, staggered, and continuous. The animation must not communicate a live operational status unless the data is actually live.


## Sakura illustration refinement
- Use a five-petal flower with broad rounded lobes and a shallow distal cleft; avoid five ellipses that read as a generic star or a single heart-like silhouette.
- Add a visible central stamen cluster with fine filaments and warm anthers.
- Draw a restrained woody branch with a clear main bough, secondary twigs, and a few unopened buds so flowers look botanically attached rather than floating.
- Vary blossom scale and rotation slightly; avoid identical repeated flower stamps.
- Falling petals should be smaller than flowers, tapered with a shallow cleft, and have a visible midrib at low contrast.
- Use several independent drifting paths with staggered start phases, gentle lateral drift, low-amplitude rotation, and spline easing.
- Place the reset points outside the viewport so looping is not visible. Keep petals away from primary text.
- Do not turn the whole hero into a flower wall; retain open negative space around the name and positioning statement.


## Realistic Sakura asset strategy
- When a hand-drawn SVG reads as an icon rather than a botanical subject, switch to a licensed botanical illustration instead of adding more primitive paths.
- Current profile hero uses the FreeSVG/OpenClipart pink cherry blossom branch preview asset: https://freesvg.org/pink-cherry-blossom-branch
- Asset page states CC0 / public domain; source image URL: https://freesvg.org/img/1553444947.png
- Keep the branch illustration static and animate only a few independent loose petals. This preserves the flower's fine detail and avoids making the whole branch wobble.
- Place the botanical artwork on the right side of the hero and protect the left-side identity text with clear negative space.
- Verify that GitHub's SVG sanitizer permits the nested external image reference. If it does not, vendor the CC0 SVG/PNG file into the repository and reference it locally; do not silently fall back to the previous geometric flower.


## Pure-SVG botanical sakura implementation
- When the deliverable is explicitly SVG, keep the entire flower illustration vector-native. Do not call image generation or embed remote PNG/JPEG assets.
- Construct blossoms from five independently rotated organic petal paths with subtle scallops, translucent gradients, low-contrast veins, central stamens and warm anthers.
- Add a tapered branch, secondary twigs, buds, and a restrained number of leaves to establish botanical structure.
- Use a separate small loose-petal path for motion; do not animate the full branch or flower clusters.
- Use low-amplitude independent falling paths with staggered durations and infinite loops. Keep the text-safe area clear.
- Verify the actual SVG file has no external raster image references before publishing.
