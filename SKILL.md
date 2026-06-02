---
name: numerical-optimization-notes-public
description: >-
  Use this skill when maintaining this GitHub-ready Numerical Optimization
  lecture-notes repository: edit the main XeLaTeX notes, preserve the current
  Chinese lecture-note style, keep the repository clean, and verify builds.
---

# Numerical Optimization Notes Skill

This repository is a cleaned public copy of the graduate Numerical Optimization notes.
It contains only the main notes and the assets needed to build them.

## Project Map

- Main entry: `main.tex`.
- Front matter: `frontmatter/cover.tex`.
- Lecture sections: `sections/01-course-overview.tex` through `sections/13-duality-applications.tex`.
- Coverage report: `sections/99-coverage-report.tex`.
- Preamble: `preamble/packages.tex`, `preamble/theoremstyle.tex`, `preamble/macros.tex`.
- Back matter: `backmatter/afterword.tex`, `backmatter/textbooks.tex`, `backmatter/bibliography.tex`.
- Bibliography database: `refs/references.bib`.
- Figures: `figures/`.
- Published PDF: `Numerical_Optimization_Graduate_Course_Notes.pdf`.

## Build

Use XeLaTeX through latexmk:

```bash
latexmk -xelatex -interaction=nonstopmode -file-line-error -outdir=out main.tex
```

The generated PDF should be `out/main.pdf`. Do not commit `out/` or LaTeX intermediate files.

## Current Main Notes Structure

`main.tex` includes, in order:

```latex
\input{sections/01-course-overview}
\input{sections/02-basic-theory-differentials}
\input{sections/03-line-search-steepest-descent}
\input{sections/04-conjugate-gradient-newton}
\input{sections/05-constrained-optimality}
\input{sections/06-linear-programming}
\input{sections/07-unconstrained-nonsmooth-overview}
\input{sections/08-nonlinear-programming}
\input{sections/09-unconstrained-nonsmooth-subdifferential}
\input{sections/10-unconstrained-nonsmooth-algorithms}
\input{sections/11-unconstrained-nonsmooth-proximal-gradient}
\input{sections/12-duality}
\input{sections/13-duality-applications}
\input{sections/99-coverage-report}
```

## Writing Style

- Main lecture content should be Chinese mathematical prose.
- Keep section titles in the existing `Lecture X: ...` convention.
- Use concise explanations focused on definitions, algorithms, proof logic, and review value.
- Keep professional terms bilingual at first use when helpful, for example `线搜索（line search）`.
- Do not add conversational AI-style narration inside LaTeX content.

## LaTeX Style

Use the existing theorem-like environments:

```latex
\begin{Definition}{Title}{}
...
\end{Definition}

\begin{Theorem}{Title}{}
...
\end{Theorem}

\begin{Remark}{Title}{}
...
\end{Remark}
```

Also available: `Proposition`, `Lemma`, `AlgorithmBox`, `Example`, `Exercise`, `proof`, and `solution`.

Use project macros from `preamble/macros.tex`, such as `\R`, `\argmin`, `\grad`, `\hess`, `\trace`, `\diag`, and `\norm{...}`.

## Repository Hygiene

- Do not add slide source folders, homework folders, final review materials, reference-book extracts, or local process files.
- Do not commit `.aux`, `.log`, `.toc`, `.out`, `.xdv`, `.synctex.gz`, `.bcf`, `.run.xml`, `.fls`, `.fdb_latexmk`, or `out/`.
- If public content scope changes, update `README.md` and `sections/99-coverage-report.tex`.
