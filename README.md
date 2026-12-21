# Matrix Theory – Notes

LaTeX notes. Build with `latexmk -pdf main.tex` (or edit in Overleaf).

Layout: **Main topic** (`\chapter`) → **Subtopic** (`\section`) → definition, example, important points.

```
main.tex          document root
preamble.tex      packages, notation, definition/example/theorem/keyresult environments
chapters/
  ch01_vector.tex
  ch02_vector_space.tex           (vector space, properties, examples, subspace)
  ch03_span.tex                   (span, spanning set, span vs spanning set)
  ch04_linear_independence.tex
  ch05_basis_dimension.tex
  ch06_matrix_rank_nullity.tex
  ch07_four_fundamental_subspaces.tex  (4 subspaces, rank-nullity, worked question)
  ch08_homogeneous_systems.tex
  ch09_invertible_matrix_theorem.tex
  ch10_important_formulas.tex     (formula sheet)
templates/concept_template.tex    skeleton for a new topic
```
