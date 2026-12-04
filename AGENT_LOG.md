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
