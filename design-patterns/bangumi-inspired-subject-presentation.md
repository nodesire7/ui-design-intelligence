# Bangumi-Inspired Subject Presentation / 番组式条目展示

A reusable visual pattern for personal project portfolios, media libraries, and curated collections. Inspired by the information presentation principles found in PandaBangumi; do not copy proprietary assets or reproduce its implementation verbatim.

## Core visual language
- Soft, restrained pastel accents (especially pink), warm white surfaces, and readable dark text.
- Rounded subject surfaces with a consistent radius; use subtle shadows only when they clarify grouping.
- Cover art is a meaningful visual anchor, not a decorative thumbnail.
- Category/type labels are compact and secondary.
- Subject title is the strongest text element.
- Description is concise and explains purpose or value, not a pile of feature keywords.
- Actions are explicit and placed next to the subject they belong to.
- Use pills for genuine status/type metadata only; do not turn every word into a badge.

## Subject row anatomy
1. Cover / artwork
2. Type or category
3. Subject title
4. One concise summary
5. Optional status, score, or progress (only if real and useful)
6. One or two clear actions

## Responsive behavior
- Desktop: cover and text can sit side by side with comfortable spacing.
- Mobile: stack cover above content or reduce cover width while preserving readable text.
- Never scale a wide fixed SVG containing small text down to phone width.
- Preserve natural image aspect ratio and ensure text wraps without horizontal scrolling.

## Content restraint
Do not repeat the same project in multiple sections unless the second appearance adds a genuinely different relationship (for example, a brand ecosystem overview rather than another project card).
Avoid nested cards inside cards, redundant subtitles, decorative ratings, fake status, and unverified metrics.

## Motion and states
Use small hover elevation or border-color changes only when the environment supports them. Respect reduced-motion preferences. Provide clear focus states.

## When not to use
Do not force this pattern onto dense admin tables, operational dashboards, or workflows where compact data comparison is more important than editorial browsing.

## Evidence
- PandaBangumi project: https://github.com/mikusaa/Typecho-Plugin-PandaBangumi
- Design and usage article: https://www.himiku.com/archives/pandabangumi.html
- Pattern characteristics reviewed from project documentation and changelog: responsive subject cards, collection lists and calendar; unified colors/radii/shadows; solid card surfaces, cover art, compact badges, and responsive skeleton states.
