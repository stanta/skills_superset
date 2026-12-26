---
name: svd-semantic-embeddings
description: >-
  Build, compare and evaluate SVD, LSA/LSI, PPMI and shifted PMI word, context, document and n-gram embeddings; symmetric singular-value weighting, GloVe alternatives, lexical semantics and semantic graph integration.
metadata:
  category: machine-learning
---
# SVD semantic embeddings
## Define the representation
Use rows as target lexical units, columns as contexts. For LSA use term-document or document-term TF-IDF with explicit orientation. For word-context use window counts or dependency contexts (relation, direction, lemma). Unigrams, bigrams and trigrams are different units; document boundaries, overlap policy, normalization, lemmatization and phrase construction must be explicit. Split documents before building training vocabulary and counts for held-out evaluation. Preserve stable IDs and corpus hashes; do not identify a lexical type with a unique sense.
## Transform sparse counts
Let X_ij>0 be weighted count, r_i=sum_j X_ij, c_j=sum_i X_ij, N=sum X. PMI=log(X_ij*N/(r_i*c_j)). Smoothed context probability q_j=c_j^beta/sum(c^beta), beta=0.75 as a candidate; shifted PPMI M_ij=max(0, log(X_ij/r_i)-log(q_j)-log(k_shift)). Natural log; k_shift=1 is no shift. Only evaluate observed positive entries; implicit zeros remain zero, not log(0). Coalesce duplicates before margins; remove explicit zeros, reject negative or nonfinite counts, handle empty rows/columns, track dropped mass and zero rows. Rare counts can inflate PMI; tune min_count and window. Compare raw counts, log1p counts, PPMI and smoothed/shifted PPMI as distinct objectives.
## Factor and export
M approximately U_d diag(s) V_d^T. Define W=U_d diag(s^alpha), C=V_d diag(s^(1-alpha)) with alpha in [0,1]. For positive retained s, W C^T equals truncated reconstruction for every alpha; geometry W W^T changes. At alpha=0.5 both factors share sqrt(s); this is a strong starting candidate, not a universal optimum. Discard numerically zero modes or explicitly define zero-power convention. Compare alpha=0,0.25,0.5,0.75,1, rank 50/100/200/300 or a resource-appropriate grid. sklearn TruncatedSVD.fit_transform is U*s (approximately for randomized solver), not U*sqrt(s); use direct factors or divide by sqrt(s) only for nonzero modes. Sum W+C only for identical aligned target/context vocabularies and evaluate separately; symmetry of M does not imply positive semidefiniteness. Save raw and normalized vectors separately; mask zero rows and OOV.
## Sparse example
See references/workflow.md for implementation and evaluation. Use ../svd-numerical-methods/SKILL.md for solver choice and checks.
## Compare fairly
GloVe uses weighted biased regression of log observed counts, not ordinary SVD; SGNS has a different objective as well. Match corpus, vocab, contexts, split, dimension budget, candidate pool and tuning budget; compare GloVe, SGNS, raw PPMI and SVD. Evaluate similarity (Spearman and coverage), relatedness separately, retrieval Recall@k/MRR/nDCG, analogy only with explicit OOV handling, frequency slices and domain transfer. Tune on validation not test. Report uncertainty using document/block resampling or paired test as appropriate. For n-grams distinguish independently counted phrase vectors from compositions of word vectors. Check anisotropy, hubness, norm-frequency correlations, nearest neighbors and leakage. Do not treat cosine as edge probability.
## SemMap
Map concept ID to language-aware lexical label/phrase with OOV mask. Compare lexical-only, topology-only and fused features. For Wishart, FGW, typed graphs and nSBM retain relation type and direction; kNN graph is a derived representation. Apply ../svd-multiscale-research/SKILL.md for independent controls.
## Sources
- Levy, Goldberg, Dagan (2015): https://aclanthology.org/Q15-1016/ (context smoothing, weighting, controlled comparison; no universal winner).
- Yin, Shen (2018): https://papers.neurips.cc/paper_files/paper/2018/hash/b534ba68236ba543ae44b22bd110a1d6-Abstract.html (PIP loss and rank bias–variance).
- GloVe companion: ../glove-embeddings/SKILL.md.
