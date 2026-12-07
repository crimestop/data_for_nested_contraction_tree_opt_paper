# Data for Nested Contraction Tree Optimization Paper

This repository contains the numerical data for *Nested Local Optimization of
Tensor-Network Contraction Trees*. The [NestOpt source code](https://github.com/IAI-USTC-Quantum/NestOpt)
is maintained separately.

- [Version 5 data](main_paper_v5_raw_data.tar.gz): data for the figures and tables in the revised paper. For Fig. 4, `lo_window_sizes/seed_costs.tsv` contains the lowest cost reached in 600 seconds for each of 96 seeds, for each window size from 3 through 16 and each of the two initializations (Random and Cotengra/KaHyPar). Use the `best_log10_F` column to reproduce the distributions; `lo_window_sizes/statistics.tsv` contains the group summaries.
- [Version 4 data](main_paper_v4_raw_data.tar.gz): the earlier release, unchanged. [SHA256SUMS.txt](SHA256SUMS.txt) applies to this version.

To unpack version 5:

```bash
tar -xzf main_paper_v5_raw_data.tar.gz
```
