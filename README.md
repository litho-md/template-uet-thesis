# UET Thesis & FYP Document Template (`template-uet-thesis`)

Full declarative Litho replacement for `uet_thesis.tex` / `uet_thesis.cls` (`FR-44`).

## Included Official Layout
- `book` class (`a4paper, 12pt, oneside`), UET margins (`left=1.5in, top=0.6in, right=1.0in, bottom=0.8in`), 1.5x line spacing, `lmodern`, `microtype`, `fancyhdr`, `titlesec`, and bundled `assets/uet_logo.pdf`.
- Automatic Title Page, TOC, List of Figures, List of Tables, and optional frontmatter pages defined in `uet_thesis.cls` (`abstract`, `declaration`, `dedication`, `acknowledgements`).

## Tier-2 Built-in Shortcodes (Available in Every Template)
- `:::figure` / `:::diagram src="..." caption="..." width="75%" label="..."`
- `:::table caption="..." label="..." cols="0.14 X"`
- `:::callout title="..." tone="info|warning|important"`
- `:::appendix`, `:::references`, `:::pagebreak`, `:::columns` / `:::col`
- `{{ref id="..." kind="..."}}` or shorthand `[#fig:id]`, `[#tab:id]`, `[#eq:id]`

## Tier-3 UET-Specific Shortcodes (from `uet_thesis.cls`)
- `:::abstract`, `:::declaration`, `:::acknowledgements`, `:::dedication`, `:::certification`, `:::abbreviations`
