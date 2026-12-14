# Project Outputs — CrossRef + DataCite Widget

A single-page tool that looks up a **project code** (award number) in CrossRef
and DataCite, lists the publications, datasets, software and other outputs that
cite it in their funding metadata, and exports the results to CSV or Excel.

The HTML, CSS and JavaScript live in `index.html`, with no build step. The only
dependency is SheetJS (for Excel export), bundled in `vendor/`.

## Usage

Open `index.html` in a browser, or visit the hosted version: https://betykar.github.io/project_publications_finder/

Published via GitHub Pages from the `main` branch. Pages serves over HTTPS,
which CrossRef requires to route requests to its faster "polite pool".

## Configuration

At the top of the script in `index.html`:

```js
var CONTACT_EMAIL = "";      // your email — sent to CrossRef and DataCite
var ROWS_PER_PAGE = 100;     // page size for both APIs
var MAX_RECORDS   = 2000;    // safety cap on records fetched per source
```

Both APIs are free and need no API key. Setting `CONTACT_EMAIL` is
optional but recommended: it gives you higher rate limits and more stable
response times.

## Data

| Source | Endpoint | Matched field |
|---|---|---|
| CrossRef | `api.crossref.org/works` | `award.number` |
| DataCite | `api.datacite.org/dois` | `fundingReferences.awardNumber` |

Versions of the same DataCite output are merged into one record. If one source
fails, the results of the other are shown and marked as incomplete.

**Coverage is incomplete by nature.** Only outputs whose publisher or repository
recorded the project code in the funding metadata will appear, so this is not a
substitute for checking against IS MU or RIV. DataCite matches the code exactly
(the tool tries it as typed and in upper case), so differently written variants
are missed. Citation counts come from each source and will differ from Scopus or
Web of Science.

CSV export is UTF-8 with BOM (so Czech diacritics open correctly in Excel).

## AI use statement

This tool was built with the help of **Claude Opus 5** (Anthropic), which was
used to draft the widget's structure and styling, write parts of the JavaScript
that queries the CrossRef API, and prepare this documentation. All generated
code was reviewed, tested and adjusted by the author, who takes full
responsibility for the result.

The DataCite integration was added with the help of **Claude Sonnet 5.5**.

## License

MIT — see `LICENSE`. The bundled SheetJS library is Apache-2.0 — see
`vendor/LICENSE-sheetjs.txt`.
