# Paper

LaTeX source for the ShatterNet paper.

## Structure

- `main.tex` — top-level document; assembles sections and sets up packages.
- `macros.tex` — shared custom commands (`\shatternet`, `\amorpheus`, etc.).
- `sections/` — one file per section, `\input` from `main.tex`.
- `figures/` — plots/diagrams referenced via `\includegraphics`; export from
  `results/` rather than duplicating raw data here.
- `references.bib` — BibTeX entries, cited with `\citep`/`\citet` (natbib).

## Editing on Overleaf

No local LaTeX install is needed — Overleaf compiles in the cloud.

1. Create a new Overleaf project ("Upload Project") and upload this `paper/`
   folder as a zip, **or** link the project to this git repo via Overleaf's
   Git integration (Menu → Git) so you can `git push`/`git pull` between
   Overleaf and this repo.
2. Set the compiler to pdfLaTeX (default) and `main.tex` as the root document
   if Overleaf doesn't detect it automatically.
3. Keep figures and bibliography in sync by re-uploading/pushing this folder
   as it changes.

If you ever do want to compile locally, any TeX Live distribution (e.g.
`brew install --cask mactex-no-gui` on macOS) plus `latexmk -pdf main.tex`
will work — but it isn't required for the Overleaf workflow.
