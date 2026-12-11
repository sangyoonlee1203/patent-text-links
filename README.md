# US published application full-text links (equipment makers)

`latest.txt` : tab-separated list covering the last 8 publication Thursdays (rolling).
Columns: application_no, skey, publication_no, publication_date, applicant, title, url

Use `skey` (unique per document) to skip documents already processed; `publication_date` tells which week a row belongs to.

## URL
Static HTML pages on GitHub Pages (from publication 2026-12-03 on):
`https://sangyoonlee1203.github.io/patent-text-links/p/<YYMM>/<application_no 8 digits>.html`
(bibliographic data, English abstract, claims, full description — no scripts). Works as a NotebookLM website source.
November 2026 publications (former Google Docs links) were removed after analysis.

## Monthly folders (GitHub Pages)
- Index of months: https://sangyoonlee1203.github.io/patent-text-links/
- Per month: `p/<YYMM>/index.html` (table with links) and `p/<YYMM>/list.tsv` (same columns as latest.txt). YYMM = publication month.
