# Single-cell RNA-seq analysis of PBMC 3k (Scanpy)

Personal learning project: QC, normalization, HVG selection, PCA, Leiden clustering,
and marker-based annotation of 2,700 human PBMCs (10x Genomics public data).

## Setup
conda env create -f environment.yml
conda activate scell
jupyter lab   # open pbmc3k.ipynb

## Key choices
- QC: 250–1600 genes per cell, <5% mitochondrial reads
- 9 PCs (elbow plot), Leiden resolution=0.5
- 8 clusters annotated as CD4 T, CD8 T, NK, B, CD14 & FCGR3A monocytes, platelets