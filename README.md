<p align="center">
  <img src="https://lithomd.tech/api/svg/banner.svg?title=template-uet-thesis&amp;tagline=Official%20UET%20thesis%20and%20FYP%20template&amp;kicker=TEMPLATE&amp;theme=dark" alt="template-uet-thesis — Official UET thesis and FYP template">
</p>

<p align="center">
  <a href="https://lithomd.tech"><img src="https://lithomd.tech/api/svg/button.svg?label=Website&amp;num=01&amp;theme=dark" alt="Litho Website"></a>
  <a href="https://docs.lithomd.tech"><img src="https://lithomd.tech/api/svg/button.svg?label=Docs&amp;num=02&amp;theme=dark" alt="Litho Docs"></a>
  <a href="https://editor.lithomd.tech"><img src="https://lithomd.tech/api/svg/button.svg?label=Editor&amp;num=03&amp;theme=dark" alt="Litho Editor"></a>
  <a href="https://download.lithomd.tech"><img src="https://lithomd.tech/api/svg/button.svg?label=Download&amp;num=04&amp;theme=dark" alt="Litho Download"></a>
  <a href="https://marketplace.lithomd.tech"><img src="https://lithomd.tech/api/svg/button.svg?label=Marketplace&amp;num=05&amp;theme=dark" alt="Litho Marketplace"></a>
</p>

Full declarative Litho replacement for `uet_thesis.tex` / `uet_thesis.cls`.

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
