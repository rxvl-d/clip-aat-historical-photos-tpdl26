# Additional results: Recall@K and NDCG@K for K=1,5,10

The paper (Section 4, "Metrics") reports NDCG@10 only, for space. This directory
gives the full per-term results for Recall@K and NDCG@K at K ∈ {1, 5, 10}, for
all three model conditions, plus the correlation analysis behind that decision
(R1.3 / R1.5 in review).

Source data: `/Users/rsebastian/Science/phd/histclipprobe/results/recall_zeroshot_withinterm.csv`
and the corresponding LoRA/progressive-unfreezing files, computed by
`compute_recall_hierarchy.py` in that repository. 563 AAT terms, pooled across
the three collections (GermanColonial, Sagarra, FAIR Photos) with each term
counted once at its highest-frequency archive, matching Table 6 in the paper
(zero-shot NDCG@10 mean = 0.1137 ≈ 0.114 as reported).

## Files

- `zeroshot_per_term.csv`, `lora_per_term.csv`, `progressive_per_term.csv` —
  one row per AAT term with `recall@{1,5,10}` and `ndcg@{1,5,10}`, plus
  `facet`, `depth`, `n_images`, `pool_size`.
- `summary_by_facet.csv` — mean of each metric/K per root facet per model
  condition (extends Table 6 to Recall and to K=1,5).
- `k_value_correlations.csv` — Spearman rho between K=1/5/10 for each metric
  and model condition (see below).

## Correlation with NDCG@10

Spearman correlation between K values, computed on the same 563-term pool used
in Table 6:

| model | metric | ρ(K=1,K=5) | ρ(K=1,K=10) | ρ(K=5,K=10) |
|---|---|---|---|---|
| zero-shot | ndcg | 0.682 | 0.612 | 0.890 |
| zero-shot | recall | 0.592 | 0.485 | 0.804 |
| LoRA | ndcg | 0.727 | 0.689 | 0.932 |
| LoRA | recall | 0.481 | 0.384 | 0.780 |
| progressive | ndcg | 0.752 | 0.698 | 0.924 |
| progressive | recall | 0.547 | 0.433 | 0.776 |

NDCG@5 and NDCG@10 correlate strongly (ρ = 0.89–0.93) in all three model
conditions, and NDCG@1 correlates moderately-to-strongly with both (ρ =
0.61–0.75). Recall shows the same pattern at somewhat lower magnitude. Since
the ranking of terms and facets is largely stable across K, we report NDCG@10
in the paper body and give the full breakdown here.
