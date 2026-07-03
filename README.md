# A Weighting Framework for the 2023 Population and Housing Census

A **Quarto book** (HTML) version of the methodological report *A Weighting Framework for the 2023 Population and Housing Census — A Doubly Robust Estimation Approach for Non-Response Correction and Administrative Record Integration*.

**Authors:** Juan Pablo Ferreira · Juan José Goyeneche — Instituto Nacional de Estadística (INE), Uruguay.

## Structure

```
census-2023-weighting-framework/
├── index.qmd                    # cover / preface
├── 01-introduction.qmd
├── 02-census-undercoverage.qmd
├── 03-empirical-diagnosis.qmd
├── 04-correction-strategy.qmd
├── 05-impact.qmd
├── 06-quality-measures.qmd
├── 07-assumptions-limitations.qmd
├── 08-user-guide-r.qmd
├── 09-glossary.qmd
├── 10-abbreviations.qmd
├── 11-references.qmd
├── _quarto.yml                  # book configuration
├── theme.scss                   # modern/serious theme
└── images/figures/              # figures used across chapters
```

All mathematical formulas were transcribed to real **LaTeX/MathJax** (selectable, crisp), not left as images.

## Rendering

Requires [Quarto](https://quarto.org). From this folder:

```bash
quarto render          # builds the whole book into docs/
quarto preview         # live preview while editing
```

## Publishing to GitHub Pages

```bash
quarto render          # outputs HTML into docs/
git add . && git commit -m "Build book"
git push
# then enable Pages: Settings → Pages → Deploy from a branch → main → /docs
```

The site will be served at `https://<user>.github.io/census-2023-weighting-framework/`.

## Notes

- Theme colors and fonts live in `theme.scss` (Source Serif 4 for headings, Inter for body, JetBrains Mono for code).
- Original numbering (1, 2, 3, …) from the source document is preserved.
- Figures are stored in `images/figures/`.
