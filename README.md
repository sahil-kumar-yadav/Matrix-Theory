# Matrix Theory – Concept Notes

LaTeX notes that explain *why* each concept exists, *what* it means and *how* it works.
Edit in Overleaf (synced with this repo) or build locally: `latexmk -pdf main.tex`.

## Structure

```
main.tex                      document root (includes every chapter)
preamble.tex                  packages, notation macros, theorem and box environments
templates/concept_template.tex  skeleton for a new topic (copy, then delete unused headings)
chapters/
  preface.tex                 the five questions, section headings, notation table
  ch01_foundations.tex        vectors, matrices (A x as a combination of columns)
  ch02_matrix_operations.tex  planned
  ch03_determinants.tex       planned
  ch04_inverse_and_rank.tex   row operations, echelon form, pivots, rank
  ch05_linear_systems.tex     Ax = b, consistency, structure of solutions
  ch06_vector_spaces_and_transformations.tex
                              vector spaces, subspaces, span, independence, basis,
                              dimension, four fundamental subspaces, rank-nullity,
                              orthogonality, linear transformations, invertible matrix theorem
  ch07_eigenvalues_eigenvectors.tex  planned
```

Chapters marked *planned* contain only a list of topics to be written.

## Writing rules

Every topic answers: What is it? Why does it exist? What does it mean? What does it do?
How does it work? Use only the headings that help (see `templates/concept_template.tex`).
No unexplained formulas, no skipped steps in key derivations, examples explain their reasoning.

To compile a single chapter while writing, uncomment `\includeonly{...}` in `main.tex`.
