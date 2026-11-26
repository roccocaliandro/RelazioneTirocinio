# Relazione di Tirocinio Curricolare / Curricular Internship Report

Relazione di tirocinio curricolare svolta presso **Fragments S.r.l. (Getapper)** per il Corso di Laurea in **Ingegneria Informatica** presso il **Politecnico di Torino** (A.A. 2024/2025).

## Repository Structure

- `RelazioneTirocinio.tex` / `RelazioneTirocinio.pdf` — Italian LaTeX source and compiled PDF
- `RelazioneTirocinio_EN.tex` / `RelazioneTirocinio_EN.pdf` — English LaTeX source and compiled PDF
- `images/` — Figures and screenshots included in the report (`images/unused/` contains unreferenced images)
- `.latexmkrc` — Configuration to store intermediate build files in `build/`

## Build

Using `latexmk` (recommended; automatically reads `.latexmkrc` and stores intermediate files in `build/`):

```bash
latexmk RelazioneTirocinio.tex
latexmk RelazioneTirocinio_EN.tex
```

Or manually with `pdflatex`:

```bash
mkdir -p build
pdflatex -output-directory=build RelazioneTirocinio_EN.tex
pdflatex -output-directory=build RelazioneTirocinio_EN.tex
cp build/RelazioneTirocinio_EN.pdf .
```
