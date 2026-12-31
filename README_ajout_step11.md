<!-- Paste this block into README.md, under "Pipeline (Steps 6-10)" -->

## Step 11 – Analyses per performer

`Step_11_per_performer.ipynb` reads `Network_Results/corr_matrices.npz` and `recording_metrics_17nodes.csv` (run Steps 6-10 first) and writes to `Network_Results/per_performer/`.

- Within-performer Kruskal-Wallis across the 7 emotions (Benjamini-Hochberg across performers): the expression changes mean strength significantly for 25/29 performers, arms–upper trunk coupling for 27/29.
- Consistency: sad > neutral for 21/29 performers, happy < sad for 27/29 (mean strength).
- Variance shares (mean strength): performer 10 %, emotion 9 %, performer × emotion 13 %, recording-level residual 69 %.
- Communities are largely shared: median ARI between individual and group partitions 0.70–0.80.
- (0,0,0) frames stay masked as missing, as in Steps 6-10.
