# LaTeX Journal-Article Template

A self-contained template for a generic journal manuscript. It uses the standard
`article` class, a one-inch A4 margin, and only packages that ship with a normal
TeX Live installation.

## Compile

```bash
latexmk -pdf main.tex
```

`latexmk` runs the full `pdflatex → biber → pdflatex → pdflatex` cycle, including
the bibliography. Remove intermediate files with `latexmk -c` (add `-C` to remove
the PDF as well). The template needs a TeX Live installation with `pdflatex`,
`biber`, and `siunitx`; no project-local build script or external image is
required. Figures use framed rule placeholders, so the document compiles in a
fresh, empty directory.

## Bibliography wiring

The template loads `biblatex` with the `biber` backend and the
`numeric-comp` style:

```latex
\usepackage[backend=biber, style=numeric-comp, sorting=nyt,
            giveninits=true, doi=true, url=true, eprint=true]{biblatex}
\addbibresource{references.bib}
```

`style=numeric-comp` produces compact bracketed numbers, which is the common
convention for journals that number references; `sorting=nyt` orders the list by
name, year, and title. For an author–year journal, change the style to
`authoryear-comp`; the citation commands (`\cite`, `\parencite`, `\textcite`)
stay the same. `references.bib` is added with its `.bib` extension, and the list
is printed with `\printbibliography`.

`references.bib` is treated as **externally managed**. It is expected to be a
**Zotero export via the Better BibTeX plugin** with **"Keep updated"** enabled,
so Zotero rewrites the file whenever the library changes. Do not hand-edit it:
any manual change is overwritten on the next sync. Fix metadata in Zotero
instead, and let `biblatex` consume the export as-is.

The file currently contains three placeholder entries so the template builds;
replace it with your own export. The placeholder is clearly marked in the file.

### Recommended Better BibTeX export settings

- Export format: **Better BibTeX** (biblatex), with **"Keep updated"** enabled.
- Use `journaltitle` (not `journal`), `date`, and `pages` field names.
- Omit machine-local fields such as `file`, `abstract`, and `urldate` when they
  are not needed.
- Let Better BibTeX handle title casing and capitalization protection; do not
  add manual `{{...}}` braces or LaTeX markup in Zotero fields.

## What the example demonstrates

- Title block with authors, affiliations, corresponding email, abstract, and
  keywords.
- Sections for introduction, methods, results, discussion, conclusion, and the
  usual back matter (acknowledgments, funding, conflict of interest, data
  availability).
- `amsmath`/`mathtools` equations with `\eqref`.
- `siunitx` quantities and units (`\qty`, `\unit`), including aligned `S`
  columns; no deprecated `\SI` or removed `\angstrom`.
- Consistent chemistry through `\ce{...}` (`mhchem`).
- `booktabs` tables, one with `tabularx` and `multirow`.
- A two-panel placeholder figure built with `subcaption` and framed rules, so no
  image files are needed.
- `hyperref` loaded last with `colorlinks=true` and explicit link colors (not
  combined with `hidelinks`).
