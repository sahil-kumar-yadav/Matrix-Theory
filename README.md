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
  ch11_norm_inner_product.tex     (norm, seminorm, inner product, Cauchy-Schwarz, parallelogram)
  ch12_types_of_norms.tex         (L1, L2, Linf, Lp, L0)
  ch13_equivalent_norms_continuity.tex  (equivalence, continuity, unit sphere, pre-norm)
  ch14_dual_norm.tex
  ch15_holder_inequality.tex
  ch16_norm_formulas.tex          (formula sheet)
  ch17_matrix_norms.tex           (matrix norm, examples, induced norm, comparison)
  ch18_standard_induced_norms.tex  (column sum, row sum, spectral norm)
  ch19_similarity_transformation.tex
  ch20_spectral_radius.tex
  ch21_equivalent_matrix_norms.tex
  ch22_matrix_convergence.tex     (A^k -> 0, Gelfand formula)
  ch23_neumann_diagonal_dominance.tex
  ch24_adjoint_dual_norms.tex
  ch25_perturbation_inverse.tex
  ch26_condition_number.tex       (condition number, a priori error bound)
  ch27_applications.tex           (ZF/MIMO and other applications)
  ch28_matrix_norm_formulas.tex   (formula sheet)
  ch29-ch41: eigenvalues & eigenvectors, properties, multiplicity/eigenspaces, independence,
             similarity (+Schur), diagonalization, polynomial of a matrix, existence, simultaneous
             diagonalization, AB vs BA, left eigenvectors, Hermitian matrices, Rayleigh quotient
  ch42_eigenvalue_formulas.tex    (formula sheet)
  ch43-ch49: unitary matrices, Householder matrices, QR factorization, unitary similarity,
             Cayley-Hamilton, density of distinct-eigenvalue matrices, Hessian matrix
  ch50_unitary_decomposition_formulas.tex  (formula sheet)
  ch51-ch58: skew-Hermitian and Hermitian-skew decomposition, normal matrices, PSD/PD matrices,
             Rayleigh-Ritz and Courant-Fischer, Jordan form, minimal polynomial and
             derogatory matrices, SVD, Cholesky
  ch59_decomposition_summary.tex           (comparison table, key facts, connections)
templates/concept_template.tex    skeleton for a new topic
```
