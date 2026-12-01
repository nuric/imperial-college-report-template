# Imperial College London Project Report Template

[![Compile LaTeX](https://github.com/nuric/vscode-latex-docker-template/actions/workflows/compile-latex.yml/badge.svg)](https://github.com/nuric/vscode-latex-docker-template/actions/workflows/compile-latex.yml)

A clean, modern LaTeX template for student project reports. It uses standard `pdflatex` and `biber` defaults so it works out of the box in VS Code (with Docker), on Overleaf, in college labs, or on GitHub Actions.

## Features

- **Clean Structure**:
  - **Page 1**: Customisable title page ([title/title.tex](title/title.tex)) using `\title`, `\author`, and `\date`, with the Imperial College London logo ([title/logo.pdf](title/logo.pdf)).
  - **Page 2**: Abstract, Acknowledgements, and Declaration of Originality.
  - **Main Report**: Standard sections (`Introduction`, `Background`, `Methodology`, `Evaluation`, `Conclusion`), `References` on a new page, and an example `Appendix`.
- **Modern LaTeX Stack**:
  - **Typography**: `libertinus`, `microtype`, `csquotes`, and `parskip`.
  - **Citations**: `biblatex` with `biber` configured for Harvard (`authoryear`) referencing ([references.bib](references.bib)), demonstrating both `\parencite` and `\textcite`.
  - **Cross-Referencing**: `hyperref` (using Imperial Navy `#003E74`) and `cleveref` (`capitalise,noabbrev`).
  - **Figures, Tables & Code**: Side-by-side figures with `subcaption`, clean tables with `booktabs`, and syntax-highlighted code listings with `minted`.
  - **Accessibility**: Tagged PDF metadata (`\DocumentMetadata{lang=en-GB, pdfstandard=ua-2, tagging=on}`) and `alt` text examples on all figures.
- **Built-in Living Documentation**: Compiling [main.tex](main.tex) produces a short example report demonstrating each feature.
- **Reproducible Tooling**:
  - VS Code + [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) configured to compile and format (`latexindent`) inside `ghcr.io/xu-cheng/texlive-full`.
  - Spell checking (`en-GB`) via [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker).
  - GitHub Actions workflow ([.github/workflows/compile-latex.yml](.github/workflows/compile-latex.yml)) to compile on push and upload `main.pdf` as an artifact.

## Repository Structure

```text
.
├── main.tex              # Entry point and report content
├── references.bib        # BibLaTeX bibliography database
├── title/
│   ├── title.tex         # Title page layout (update degree, department, supervisors)
│   └── logo.pdf          # Imperial College London logo
├── figures/              # Vector PDF figures (e.g., matplotlib tight-cropped PDFs)
├── .vscode/              # VS Code extensions and LaTeX Workshop Docker settings
└── .github/workflows/    # CI workflow to build the PDF on push
```

## Getting Started

### Option 1: VS Code with Docker (Recommended)

1. Click **Use this template** on GitHub (or clone the repository) and open the folder in VS Code.
2. When prompted, click **Install All** to install the recommended extensions ([.vscode/extensions.json](.vscode/extensions.json)).
3. Open [main.tex](main.tex), open the **TEX** sidebar in VS Code, and click **Build LaTeX project** (or save a file to trigger build/format).
4. Click **View LaTeX PDF** to preview the generated PDF in `out/main.pdf`.

### Option 2: Overleaf or Local TeX Live

Upload the repository files (or copy `main.tex`, `references.bib`, `title/`, and `figures/`) into Overleaf or compile locally with a modern TeX Live distribution (`pdflatex` + `biber`).

### Figures & Plots

Place figures in `figures/` as vector PDFs whenever possible (for example, using `fig.savefig("figures/my_plot.pdf", bbox_inches="tight")` in Matplotlib) and include descriptive `alt={...}` text in `\includegraphics`.
