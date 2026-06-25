# Assignment Summary

Source PDF: `C:\Users\KonstantinosTasiopou\Downloads\algo_fall26_project.pdf`

## Required Algorithms

- Least Recently Used (LRU)
- Least Frequently Used-k (LFU-k), with `k = 2`
- Least Frequently Used (LFU)
- Belady's Optimal offline / Furthest-in-the-Future (OPT / FF)
- Least Recently-Frequently Used (LRFU), for two or three non-extreme lambda values
- Low Inter-reference Recency Set (LIRS)
- 2Q
- Adaptive Replacement Cache (ARC)

## Required Experiments

Run every algorithm on the MetaCDN request streams:

- `meta_rprn.oracleGeneral`
- `meta_rnha.oracleGeneral`
- `meta_reag.oracleGeneral`

For each stream:

1. Count the total number of distinct requested objects.
2. Use cache capacities equal to `0.05%`, `0.5%`, `1%`, `5%`, and `10%` of the distinct object count.
3. Compute cache hit rate for each algorithm and cache capacity.
4. Plot the average execution time for each algorithm, stream, and cache capacity.

## Required Report Sections

- Pseudocode for each algorithm.
- Computational complexity for the steps of each algorithm.
- Explanation of the data structures used by each algorithm.
- Cache hit rate tables/plots for all traces and cache capacities.
- Average execution-time plots.

## Submission Notes

- Delivery is by email to both `dkatsar@uth.gr` and `efragkou@uth.gr`.
- Subject must be exactly `ECE216-Project: AEMx-AEMy`, replacing the placeholders with the team member AEM values.
- The PDF says generated AI code is not allowed. We should treat Codex as a planning, explanation, review, and scaffolding assistant unless you confirm what help is acceptable under your course rules.

