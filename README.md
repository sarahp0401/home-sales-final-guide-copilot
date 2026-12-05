# College-town home sales report

An interactive report and data explorer for completed home sales across 18 cities near 11 U.S. campuses. It answers ten questions about sale prices, time on market, property taxes, and distance to campus, then lets visitors filter, map, compare, and sort the underlying sales.

## Run and publish

The site is plain HTML, CSS, and JavaScript. Serve the repository root over HTTP so the page can load `data/college_town_home_sales.csv`; GitHub Pages publishes the repository root through `.github/workflows/pages.yml`.

Live site: <https://sarahp0401.github.io/home-sales-final-guide-copilot/>

## Questions and filters

- Q1–Q6 always calculate from the full CSV and are independent of the Explore filters.
- Q7 filters valid-price sales by exact bedroom count and compares city medians.
- Q8 filters valid-price sales by the entered price interval and compares median days on market, using rows with both list and contract dates.
- Q9 uses all rows with a sale date, including months with zero sales.
- Q10 filters valid-price sales by campus area, budget, and minimum bedrooms.
- The Explore area filters campus, city, sale year, bedrooms, price, a chosen living-area/distance/year-built range, and garage/basement/fireplace status. It updates summary metrics, a count-scaled campus map, side-by-side comparisons, and a sortable table. Filter selections are stored in the URL and can be copied.

## Data and methods

The valid sale-price interval is $10,000 through $5,000,000, inclusive. Question-specific all-row scopes are stated in their section. Cities combine city and state. Sale year and month come from `sale_date`. Days on market is `contract_date - list_date`; missing dates are omitted. Explore median price per square foot requires positive `living_area_sqft`. Blank garage, basement, and fireplace values are treated as Unknown. The range filter excludes missing values when a narrower range is selected; with the full extent selected, unknown range values remain in the results.

Repeated street addresses are retained. `listing_id` is the key for each sale. Values are as reported by the collection source and have not been independently checked against county records. See [docs/data_description_sheet.md](docs/data_description_sheet.md) for field-level notes and data quality details.

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.

## How it was built

This report was built with HTML, CSS, and JavaScript. The page calculates its results from the included home sales CSV.

- Coding agent: ChatGPT Codex Cloud
- Model: ChatGPT Luna Medium + ChatGPT 6.2 Astra Medium

## Tools

Built with HTML, CSS, JavaScript, and inline SVG charts. The page computes its values in the browser from the repository CSV; no precomputed analytical results are hardcoded.

Codex sandbox previews first request the same relative CSV as GitHub Pages. If the preview omits the data directory, it displays the load error and retries with the complete CSV pinned to repository revision `9bdb2cd`. Update that revision if the dataset changes.
