# Praca inżynierska (LaTeX)

Struktura:

- `main.tex`: CAŁA praca w jednym pliku: na górze ustawienia (pakiety, czcionka, wygląd), dane do strony tytułowej (makra `\tytulPracy`, `\autorPracy`, `\opiekunPracy`, ...), a od `\begin{document}` tekst po kolei: strona tytułowa, streszczenia, skróty, rozdziały 1-8, literatura, załączniki. Bloki oddzielone komentarzami `% ===== ROZDZIAŁ ... =====`.
- `figures/`: rysunki (PDF/PNG), `bib/bibliografia.bib`: bibliografia (biblatex + biber, styl IEEE)
- wynik: `build/main.pdf` (katalog `build/` jest ignorowany przez git)

Nawigacja w VS Code: ikona TeX na lewym pasku -> Structure (drzewko rozdziałów, klik przenosi do miejsca w pliku), albo Ctrl+Shift+O.

## Kompilacja

```
cd thesis
latexmk
```

## Środowisko (Fedora)

1. TeX Live: `sudo dnf install texlive-scheme-full` (najprościej, kilka GB) albo `texlive-scheme-medium` plus brakujące pakiety (`texlive-biblatex-ieee`, `texlive-todonotes`, `biber`, `latexmk`, `texlive-polski`) doinstalowywane, gdy kompilacja zgłosi brak.
2. VS Code + rozszerzenie **LaTeX Workshop** (James-Yu.latex-workshop).
3. Otwórz folder repo w VS Code, plik `thesis/main.tex`, zapis = kompilacja, podgląd PDF: Ctrl+Alt+V (zakładka obok). Ctrl+klik w PDF przenosi do źródła.

Jedno ustawienie do zrobienia ręcznie (żeby PDF i pliki pośrednie trafiały do `thesis/build/`, a nie obok źródeł): w VS Code Ctrl+, → wyszukaj `latex-workshop.latex.outDir` → wpisz `%DIR%/build`. Reszta działa domyślnie (przepis latexmk czyta `latexmkrc`, kompilacja przy zapisie).

## Notatki robocze

`\todo{...}` wstawia żółtą notkę, lista wszystkich jest na początku PDF. Przed złożeniem: w `main.tex` `\usepackage[disable]{todonotes}`.
