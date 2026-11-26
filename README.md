# Relazione di Tirocinio Curricolare

Relazione di tirocinio curricolare svolta presso **Fragments S.r.l. (Getapper)** per il Corso di Laurea in **Ingegneria Informatica** presso il **Politecnico di Torino** (A.A. 2024/2025).

## Struttura del repository

- `RelazioneTirocinio.tex` — Sorgente LaTeX della relazione
- `RelazioneTirocinio.pdf` — Documento PDF compilato
- `RelazioneTirocinio.md` — Esportazione Markdown del testo
- `images/` — Figure e screenshot inclusi nella relazione (`images/unused/` contiene immagini non referenziate)
- `.latexmkrc` — Configurazione per salvare i file ausiliari di compilazione in `build/`

## Compilazione

Con `latexmk` (consigliato, usa automaticamente `.latexmkrc` e salva i file intermedi in `build/`):

```bash
latexmk RelazioneTirocinio.tex
```

Oppure manualmente con `pdflatex`:

```bash
mkdir -p build
pdflatex -output-directory=build RelazioneTirocinio.tex
pdflatex -output-directory=build RelazioneTirocinio.tex
cp build/RelazioneTirocinio.pdf .
```
