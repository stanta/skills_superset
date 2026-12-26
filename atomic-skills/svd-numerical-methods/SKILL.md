---
name: svd-numerical-methods
description: >-
  Select, compute and validate singular value decompositions, truncated or randomized SVD, low-rank approximation, numerical rank, denoising, sparse matrices and large-scale CPU/GPU workflows.
metadata:
  category: machine-learning
---
# Numerical SVD
## Contract
For a real m by n matrix A, A = U diag(s) V^T; thin factors have shapes (m,k), (k,), (k,n). Singular values are nonnegative and sorted descending. For complex data use conjugate transpose. Truncation minimizes unweighted Frobenius and spectral reconstruction errors (Eckart–Young–Mirsky), not arbitrary task loss or missing-entry loss. PCA requires centering; uncentered truncated SVD is not PCA. Do not equate rank with intrinsic dimension.
## Select and execute
1. Inspect shape, nnz, dtype, finite values, missing-versus-zero semantics, target rank, spectral decay, RAM and disk. Estimate dense input bytes m*n*itemsize and factor bytes (m+n)*k*itemsize, plus solver workspace. For 100k square float32 input alone is 40 GB.
2. Small dense: scipy.linalg.svd(full_matrices=False), LAPACK gesdd; gesvd fallback. Large sparse: scipy.sparse.linalg.svds with ARPACK or PROPACK; sort singular values and corresponding vectors together. For approximate leading modes use sklearn.utils.extmath.randomized_svd with seeded RNG, oversampling and power iterations; compare accuracy and runtime to an iterative solver on pilot. For implicit matrices use a LinearOperator with correct forward and adjoint products; check solver supports it. For streaming use block sketches or out-of-core products, not independent chunk SVDs concatenated as if exact.
3. Avoid explicitly forming A^T A or AA^T: it squares the condition number and can densify. For symmetric indefinite A, eigendecomposition preserves eigenvalue signs; singular values alone do not. For GPU confirm actual device residency and peak memory, check backend support for sparse matrices; dense GPU SVD is not a sparse solver. Do not claim acceleration without measurements.
4. Select rank by validation task, reconstruction tail, gap stability and resource constraints; use rank grid and sensitivity analysis. Energy fraction sum(s[:k]**2)/||A||_F**2 needs the full norm, not only returned singular values. Stable rank ||A||_F**2/||A||_2**2 and entropy effective rank are distinct quantities. Noise thresholds (Gavish–Donoho) require their noise model; not universal for sparse counts.
5. Check orthogonality U^T U and V^T V, relative triplet residuals A V-U diag(s) and A^T U-V diag(s), descending values, convergence, reconstruction error on manageable inputs or sampled/probed residuals. For exact truncated factors, squared residual equals ||A||_F^2-sum(s^2); for approximate factors use actual cross term or residual probes. Handle zero norm, rank deficiency and nonconvergence explicitly. Signs are arbitrary; near repeated values compare subspaces via principal angles, not individual vectors.
## Reproducibility
Store matrix and index hashes, shape, nnz, solver/version, rank, tolerances, seed, oversampling, iterations, dtype, hardware, runtime and peak RAM/VRAM; persist U,s,Vt with manifest and atomic completion marker. Resume only from compatible completed stages. Report failures and approximations.
## Sources
- Halko, Martinsson, Tropp (2011), Finding Structure with Randomness: https://arxiv.org/abs/0909.4061
- SciPy dense SVD: https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.svd.html
- SciPy partial SVD: https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.linalg.svds.html
- Randomized SVD: https://scikit-learn.org/stable/modules/generated/sklearn.utils.extmath.randomized_svd.html
- Gavish & Donoho, hard threshold: https://arxiv.org/abs/1305.5870
## Handoffs
For lexical counts read ../svd-semantic-embeddings/SKILL.md; for hierarchy and scaling read ../svd-multiscale-research/SKILL.md.
