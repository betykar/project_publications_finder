# Project Outputs — CrossRef Widget

A single-page tool that looks up a **project code** (award number) in CrossRef,
lists the publications that cite it in their funding metadata, and exports the
results to CSV.

Everything lives in `index.html` — HTML, CSS and JavaScript in one file, with no
build step and no dependencies.

## Usage

Open `index.html` in a browser, or visit the hosted version: https://betykar.github.io/project_publications_finder/

Published via GitHub Pages from the `main` branch. Pages serves over HTTPS,
which CrossRef requires to route requests to its faster "polite pool".

## Configuration

At the top of the script in `index.html`:

```js
var CONTACT_EMAIL = "";      // your email — enables CrossRef's polite pool
var ROWS_PER_PAGE = 100;     // CrossRef page size
var MAX_RECORDS   = 2000;    // safety cap on total records fetched
```

The CrossRef API is free and needs no API key. Setting `CONTACT_EMAIL` is
optional but recommended: it gives you higher rate limits and more stable
response times.

## Data

Source: CrossRef REST API (`api.crossref.org/works`, filtered by
`award.number`). Records are deduplicated by DOI and sorted by year.

**Coverage is incomplete by nature.** Only publications whose publisher actually
recorded the project code in the funding metadata will appear, so this is not a
substitute for checking against IS MU or RIV. Citation counts come from
CrossRef references, so they will differ from Scopus or Web of Science.

CSV export is UTF-8 with BOM (so Czech diacritics open correctly in Excel).

## AI use statement

This tool was built with the help of **Claude Opus 5** (Anthropic), which was
used to draft the widget's structure and styling, write parts of the JavaScript
that queries the CrossRef API, and prepare this documentation. All generated
code was reviewed, tested and adjusted by the author, who takes full
responsibility for the result.

## License

MIT — see `LICENSE`.
