# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

## 2026-12-04: Apply shared report design system and repair CSV path resolution

- **Asked:** "Apply the following design system consistently across the entire site. Do not create a separate visual style for each question. Use the same layout, spacing, and styling for Q1 through Q10; only the chart type and data should vary by question.

Use the warm orange shown in the reference images as the site-wide accent color, approximately #C9653B. Apply it consistently to key results, highlighted chart data, selected filters, links, and focus states. Use calm gray tones for comparison data. Keep the rest of the palette simple: warm off-white backgrounds, white cards, and dark charcoal text.

Make the site feel like a polished, professional data report. Use a readable serif font for the main title and section headings, and a clean sans-serif font for body text and controls. Choose free, open-source fonts. Keep the type scale consistent across headings, body text, labels, and captions.

Use one shared layout for every question section:

- Place the Q number and question heading at the top.
- On desktop, place a written-answer panel labeled “Answer” on the left and the chart on the right.
- Keep the answer panel readable, with the result and a short explanation.
- On mobile, stack the answer panel above the chart.
- If a question includes a table, place it below the chart and use the same table style and spacing throughout.
- Prevent content from overlapping or being cut off. Avoid horizontal scrolling across the page on phones.

Highlight only the answer or key data in the orange accent color. Use gray for comparison data. Apply the same highlighting rules to charts, tables, answer panels, selected controls, and other interactive elements. Keep chart types appropriate to each question, but make chart titles, labels, axes, units, legends, tooltips, and value formatting visually consistent.

Group the filters and key metrics into a clear explore area. Use the same colors, fonts, spacing, borders, and control styles for the map, comparison area, table, filters, and buttons. Put labels close to their controls, and make selected and focused states easy to see.

At the top of the page, organize the title, short introduction, Q1–Q10 navigation, and theme toggle. Use even spacing between sections. Keep the written answers, charts, and tables visually aligned.

Maintain the same design in light and dark modes. Check that charts, maps, answer panels, tooltips, filters, and tables remain readable in both themes.

These instructions are for the site’s overall design and layout. Keep the existing analysis rules and calculations. Q1–Q6 must continue to use the full dataset as specified. Q7–Q10 must update their written answers and charts when their settings change. Also fix the CSV 404 error shown on the live page; do not hide the error. Check that the site loads and calculates from the real CSV."
- **Agent produced:** Reworked all ten sections to a shared heading/answer/chart layout; applied the warm orange and gray palette in light/dark themes; added Source Serif 4 and DM Sans with system fallbacks; grouped Q7–Q10 inputs into Explore panels; highlighted key values consistently; normalized the page-directory URL before requesting the CSV and kept a visible error with status and URL details.
- **Checked or changed:** Read the project instructions and data description sheet. `node --check` and `git diff --check` pass. A local page served the real 9,036,239-byte CSV with HTTP 200 and rendered all ten questions and calculations; Q7 changed from its default to one-bedroom results in both its answer and table. Checked screenshots in light and dark modes. The initial chart minimum width made labels small in the split layout; the screenshot exposed this and I increased the contained chart width so text stays legible without widening the page. The live `github.io` host could not be reached from this environment because the outbound tunnel failed, so I verified the local CSV load and made the path robust for Pages URLs with or without a trailing slash; I did not suppress the visible failure message.

## 2026-12-04: Add shared explore filters and refine Q2

- **Asked:** "For question2, show each city’s median and mean as connected markers, sorted by the percentage gap, with the largest gap highlighted in orange and the other cities in gray. Keep the answer concise but include the city, mean, median, gap, and what causes it. Calculate all values from the CSV, and stack the answer above the chart on mobile."

- **Also asked:** "For every question section, use a compact, consistent desktop layout with the written answer on the left and the chart on the right, so both are easy to scan together. On mobile, stack the answer above the chart. Use the warm orange accent from the reference images for key results, with neutral gray for comparisons.

Include these ten required features:

1. Filters and key numbers: Add filters for campus area, city, sale year, bedrooms, and minimum and maximum sale price. Update key metrics, including sales count, median sale price, median days on market, and median price per square foot, when filters change.
2. Map filter: Let visitors select a campus area on a U.S. map or from a campus list. Show each campus area’s matching sales count and scale its map marker by that count.
3. Range filter: Add a draggable range slider and synchronized minimum and maximum number inputs for living area, campus distance, or year built. A price range alone does not count.
4. Home feature filters: Add garage, basement, and fireplace filters, each with Any, Yes, No, and Unknown. Treat blank data as Unknown.
5. Shareable filters: Save filter selections in the page URL and add a “Copy link to this view” control that restores those selections when opened.
6. Side-by-side comparison: Let visitors compare any two cities or campus areas. Show sales count and median sale price, plus available median days on market, median price per square foot, and median distance to campus.
7. Sortable table: Let visitors sort the results by clicking column headings, and visibly indicate the sorted column and direction.
8. Responsive layout: Make the page work on desktop, tablet, and phone without horizontal page scrolling on phones.
9. Light and dark modes: Add a theme toggle and keep the charts, map, controls, tables, and tooltips readable in both modes.
10. Data and methods: Explain the dataset citation, valid-price rule, date handling, missing values, days-on-market definition, and which records each metric uses. State that repeated street addresses are retained and listing_id identifies each sale. Use at least three chart types across Q1–Q10.

Keep Q1–Q6 fixed to the full dataset and independent of filters. Make Q7–Q10 calculate from their controls, with both written answers and charts updating together. Use valid prices from $10,000 to $5,000,000 inclusive, except where a question specifies all rows.

Retain Q1–Q10 navigation, add loading and no-results states, and make the browser-tab title descriptive. Update README.md and AGENT_LOG.md. Commit the changes on a feature branch and open a pull request into main; do not merge it."
- **Agent produced:** Updated Q2 with connected mean/median markers, exact cent-formatted values, a concise CSV-derived explanation, sorted gap table, and an orange leader with gray comparisons. Added the Explore panel with the requested filters, four metrics, campus marker map, shareable URL, comparisons, and sortable results table; documented methods in the page and README.
- **Checked or changed:** Kept Q1–Q6 calculations isolated from Explore filters and retained Q7–Q10's per-question inputs. On Q2, the chart initially clipped the far-right exact-value annotations in the split layout; I replaced those annotations with accessible focusable tooltips and kept exact values in the adjacent table. Served the page locally and confirmed the real CSV returned HTTP 200 and populated the dashboard. Selecting University of Georgia updated Explore to 2,805 valid-price sales, $370,000 median price, 27 median days, and $196.82/sq ft while Q1–Q6 retained their full-dataset results. The URL reflected the campus and other filter states; the map and sortable table reflected the matching rows. `node --check` passed for both inline scripts, HTML parsing succeeded, and `git diff --check` passed.

## Codex sandbox CSV loading

Added a sandbox-only retry using the full CSV at a pinned repository revision. The report identifies the failed request and fallback source. The repository-root preview and remote fallback both returned files identical to the checked-in CSV. Direct access to the published Pages host was blocked by the environment's network policy.

## Sortable results and methods navigation

Added direct links, sortable column indicators, and pagination for every matching sale. Moved methods into a labeled section and documented the eligible records for each metric. Chromium verified ascending and descending order in all eight columns, navigation to the second page, and no page overflow at 390 pixels. The PR workflow also exercises price sorting on the published site.

## Methods panels

Split Data and methods into six visible panels. Price and geographic counts use the full CSV and remain independent of Explore selections. Added the requested Sortable table link and extended the published-site check to use both navigation links.

## Insights

Added linked P1 and P2 notes on living area by campus distance and summer versus winter closings in 2025. Both use the full CSV and the report’s valid-price rule. Checked the counts and medians independently and followed the Insights link in Chromium to confirm both headings and notes rendered alongside all ten populated questions.
