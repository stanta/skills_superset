# Sparse PPMI-SVD reference workflow
Python example (SciPy, NumPy, scikit-learn); test against installed versions. X is a sparse count matrix built from training documents only.
```python
import numpy as np
from scipy import sparse
from sklearn.utils.extmath import randomized_svd

def sppmi(X, beta=.75, shift=1.):
    if not sparse.issparse(X):
        raise TypeError("expected sparse counts")
    if not (0 < beta <= 1 and shift >= 1):
        raise ValueError("invalid smoothing or shift")
    X = X.astype(np.float64).tocsr(copy=True)
    if not np.isfinite(X.data).all() or (X.data < 0).any():
        raise ValueError("invalid counts")
    X.sum_duplicates()
    X.eliminate_zeros()
    r = np.asarray(X.sum(axis=1)).ravel()
    c = np.asarray(X.sum(axis=0)).ravel()
    if not np.isfinite(r).all() or not np.isfinite(c).all() or X.nnz == 0:
        raise ValueError("empty or overflowing counts")
    q = c ** beta
    q /= q.sum()
    coo = X.tocoo()
    values = np.maximum(0., np.log(coo.data) - np.log(r[coo.row])
                        - np.log(q[coo.col]) - np.log(shift))
    M = sparse.csr_matrix((values, (coo.row, coo.col)), shape=X.shape)
    M.eliminate_zeros()
    return M

def factor(M, d=100, seed=42):
    if not 0 < d <= min(M.shape) or M.nnz == 0:
        raise ValueError("invalid rank or empty transformed matrix")
    U, s, Vt = randomized_svd(M, n_components=d, n_oversamples=20,
                              n_iter=5, random_state=seed)
    keep = s > np.finfo(s.dtype).eps * max(M.shape) * s[0]
    return U[:, keep], s[keep], Vt[keep]

def embeddings(U, s, Vt, alpha=.5):
    if not 0 <= alpha <= 1 or (s <= 0).any():
        raise ValueError("invalid exponent or singular values")
    W = U * s**alpha
    C = Vt.T * s**(1-alpha)
    return W, C
```
For normalization use an explicit nonzero-row mask; never normalize zero rows into valid semantic coordinates. For unseen documents use the trained projection and identical feature transform; new words need observed contexts in the existing context basis, and fold-in must be evaluated separately. For nonzero retained s, a transformed new row x maps to x V diag(s^(alpha-1)); regularize small modes.
## Tests to execute
- Toy count matrix with hand-calculated margins and PMI, duplicate entries, zero rows/columns, invalid counts and empty input.
- Compare exact dense SVD on a small matrix, descending s and orthogonality; relative residuals and full-norm energy.
- Check W C^T equals U diag(s) Vt for alpha=0,.5,1 on toy input; do not materialize full reconstruction at scale.
- Check permutation equivariance up to subspace/sign ambiguity and deterministic vocabulary mapping.
- Run multiple seeds and document splits, record coverage and geometry by frequency.
## Evaluation plan
Pilot rank 50/100, alpha 0/.5/1, beta 1/.75, shift 1/5; expand only if validation warrants. Fixed corpus/contexts for GloVe comparisons; report preprocessing and solver time separately. Use sparse CSR/CSC, local SSD staging, bounded blocks and checkpoint manifests; no dense all-pairs distances. At 100k x 300 two float32 factors occupy about 240 MB before workspace and copies. Benchmark actual peak memory. Save raw factors to permit exponent/rank sensitivity without rerunning the solver (within fitted rank); slicing an approximate large-rank factorization is not necessarily identical to independently fitting each smaller rank.
