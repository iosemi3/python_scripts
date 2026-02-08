# scRNA–scATAC GRN Project

Canonical Python pipelines for:
- scRNA-seq (DE → correlation-based GRN → Walktrap/Infomap → GO:BP)
- scATAC-seq (DA peaks → motif deviations → motif GRN → Walktrap/Infomap → GO:BP)
- RNA–ATAC integration (DE genes ∩ differential motifs, correlation)
- Supervised learning exercise (GLM + Random Forest)

All scripts are **templates** with explicit placeholders for data paths.

## Requirements
- scanpy
- numpy, pandas, scipy
- igraph
- gseapy
- scikit-learn
- matplotlib

## Usage
Run scripts in this order:
1. `scrna_canonical_grn.py`
2. `scatac_canonical_grn.py`
3. `integration_rna_atac_correlation.py`
4. `exercise_glm_random_forest.py`

Outputs are written to `out_rna/`, `out_atac/`, and project root.
