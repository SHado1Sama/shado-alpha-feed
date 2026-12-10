# SHado Alpha Feed design system

Actual tokens as shipped in styles.css (audit 2026-12-10). Brand: purple #5A3691 on cream #F8F1E7.

## Color tokens and contrast (WCAG relative luminance)

| Token | Value | On cream #F8F1E7 | On card #FFFDF4 | On bg2 #F1E7D2 | Use |
|---|---|---|---|---|---|
| --text | #17181C | 15.82:1 | 16.9:1 | 14.5:1 | body text |
| --muted | #54564C | 6.66:1 | 7.33:1 | 6.08:1 | secondary text |
| --faint | #636457 | 5.36:1 | 5.90:1 | 4.90:1 | meta, labels, footer |
| --accent / --accent-solid | #5A3691 | 7.90:1 | 8.69:1 | 7.21:1 | links, primary buttons, focus ring |
| --accent-ink | #FFFFFF | 8.86:1 on accent | n/a | n/a | text on accent |
| --green | #0F6B3E | 5.87:1 | 6.45:1 | 5.36:1 | positive states, Agentic tag |
| --amber | #8A5E0B | 5.08:1 | 5.59:1 | 4.64:1 | scores, drafted badge |
| AI tag | #6C5CE7 | 4.4:1 | 4.77:1 | 4.0:1 | AI tag text on card |
| --bg | #F8F1E7 | n/a | n/a | n/a | page background |
| --bg2 | #F1E7D2 | n/a | n/a | n/a | inputs, reward blocks |
| --card / --elev | #FFFDF4 | n/a | n/a | n/a | cards, modal |
| --line | #D8CEAF | n/a | n/a | n/a | borders |
| --line-soft | #E5DABE | n/a | n/a | n/a | soft borders |

Floor: body text at least 4.5:1, large text and UI at least 3:1. All text tokens pass 4.5:1 on their surfaces after the 2026-12-10 fix (faint was #8B8C7C at 3.01:1, green #1E9E66 at 3.36:1, amber #B97F16 at 3.37:1; all failed and were darkened).

## Type scale

Font: Inter, system-ui fallback. Body 17px / 1.7. H1 35px (23px under 640px), H2 23px, card H3 18 to 20px, body copy 14.5 to 16.5px, meta 12.5px, tags 12px uppercase. Headings use text-wrap: balance, prose uses text-wrap: pretty. Counts, scores and money figures use tabular-nums.

## Spacing, radii, shadows

Spacing follows a 4px scale in practice (gaps 6 to 22px, section rhythm 44 to 60px, card padding 22 to 26px). Radii: --r-sm 6px, --r-md 10px, --r-lg 14px, modal 16px, pills 999px; inner blocks step down one radius from their container (concentric). Shadows: cards carry a two-layer shadow (0 1px 2px plus 0 6px 18px at 5 percent black), hover deepens to 0 2px 4px plus 0 10px 24px, modal uses 0 2px 6px plus 0 24px 64px.

## Interaction

Transitions run 180ms ease-out on transform, opacity, background, border-color and shadow only. Press feedback: scale(0.97) on :active for buttons, button-links and chips. Focus: 3px solid accent outline with 2px offset on :focus-visible. Touch targets: nav links, chips, buttons and toggles are at least 44px tall; checkbox hit area is 20px inside a 44px label. prefers-reduced-motion disables smooth scroll, collapses transitions and animations, and removes the press scale. Sticky topbar (58px, 96px under 640px) plus sticky toolbar; sections carry scroll-margin-top so anchors clear both bars.

## Breakpoints

900px: top signals grid collapses to one column. 640px: topbar stacks, hero and headings shrink, boards go single column, stat cards flex. Grids use minmax(min(315px, 100%), 1fr) and minmax(min(300px, 100%), 1fr) so no horizontal scroll occurs at 320px. Skeletons carry aspect-ratio 16/6 to limit layout shift; the site ships no raster images.

## Floor checklist (2026-12-10)

| Item | Before | After |
|---|---|---|
| Body text contrast at least 4.5:1 | Fail (faint, green, amber) | Pass |
| Large text / UI contrast at least 3:1 | Pass | Pass |
| Visible keyboard focus | Pass (2px) | Pass (3px) |
| Keyboard operability (tabs, filters, search, modal) | Partial (no modal Esc or trap) | Pass (Esc, focus trap, focus return, aria-pressed) |
| prefers-reduced-motion | Pass | Pass |
| No horizontal scroll 320 to 428px | Risk (300px min grid) | Pass |
| Touch targets at least 44px where feasible | Fail (30 to 38px) | Pass |
| One h1, landmarks, labels | Partial (unlabelled nav and inputs) | Pass |
| Image dimensions / layout shift | No images; skeletons fixed height | Pass (aspect-ratio) |
| Polish values (wrap, tabular-nums, press scale, 150 to 250ms ease-out, concentric radii, layered shadows) | Partial | Pass |
| SEO (title, meta, OG, Twitter, canonical, robots, sitemap, JSON-LD) | Partial (title and meta only) | Pass |
| Data shapes and handlers preserved | n/a | Pass (verified by render check) |

## Sloplint audit (Hallmark, 2026-12-10)

Command: `node ~/workspace/custom-skills/hallmark/scripts/sloplint.mjs index.html --tier floor`. Before fixes: 33 FAIL, 0 WARN. After fixes: clean, 0 FAIL, 0 REFLEX, 0 WARN on index.html, and clean on money.html, saved.html and sources.html as well.

Fixed: Hallmark stamp added as CSS line 1 (rule 20); overflow-x: clip on html and body (rule 34); focus rings moved from border to 3px outline (rule 39a); all colour literals lifted into :root tokens, including shadows, badges, hovers and the backdrop (rule 48); tag and pill labels changed from tracked capitals to sentence case, untracked (rule 67); emoji icons replaced, brand mark is now an inline SVG umbrella mark in purple and cream, nav and section headings use words alone (rule 30a); footer middle-dot string split into two lines with one dot at most (rule 63). JS-generated emoji (score bolt, track pin, deadline clock, drafted and posted badges, watch group icons) were also replaced with words.

Deliberate keeps, with reasons:
- The ↗ glyph on source and Original links stays. It marks an external destination, a standard affordance readers rely on to know a tap leaves the board. It is a typographic arrow, not an emoji icon.
- Single middle dots inside card meta lines (source, then time) stay. One dot per meta line sits inside the rule's own allowance and keeps the row scannable.
- Emoji inside signal and opportunity data (titles and summaries written by sources and sweeps) are data content, not interface icons. This polish task does not edit data.
