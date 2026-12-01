This directory is intentionally empty.

It is the pipeline's output folder: every stage in reproduce.sh writes here
(out/apptrips/, out/app_cells.parquet, out/app_features.parquet,
out/app_mdn_results.csv, and so on).

It ships empty because these files are regenerated, not distributed. The
published numbers to check your rebuild against are in results/, and

    python3 src/check_results.py

compares what you produce in out/ against them.
