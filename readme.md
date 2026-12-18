# Single-cell RNA-seq analysis of public PBMC data (Scanpy)

Personal learning project with two analyses of human peripheral blood mononuclear cells (PBMCs):

| Notebook | Data | What it does |
|---|---|---|
| [`pbmc3k.ipynb`](pbmc3k.ipynb) | 10x Genomics PBMC 3k (2,700 cells) | Standard workflow: QC, normalization, HVGs, PCA, Leiden clustering, marker-based annotation |
| [`kang2018.ipynb`](kang2018.ipynb) | Kang et al. 2018, GEO [GSE96583](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE96583) batch 2 (29,065 cells, 8 lupus patients, control vs. interferon-β stimulated) | Done without a tutorial: doublet detection, per-sample HVGs, Harmony integration, annotation, and the interferon response per cell type |
| [`kang2018_compare.ipynb`](kang2018_compare.ipynb) | Authors' published metadata | Checks my cell labels and doublet calls against the authors' (demuxlet doublets, their cell types) |

## Main finding (Kang 2018)

All PBMC types switched on a shared core interferon program (ISG15, IFI6, IFIT genes), but **myeloid cells responded most strongly**:
CD14 monocytes (518 up-regulated genes) and conventional DCs (335) versus CD4 T cells (200), even though CD4 T cells were the largest population.
CD14 monocytes also induced about 355 genes that CD4 T cells did not, including the chemokine CXCL11 and an immunoregulatory set (IDO1, IL4I1, IL1RN).

## Key choices

**PBMC 3k**
- QC: 250–1,600 genes per cell, < 5% mitochondrial reads → 2,589 cells, 13,714 genes
- 1,814 HVGs, 9 PCs (elbow plot), Leiden resolution 0.5
- 8 clusters: CD4 T naive and memory, CD8 T, NK, B, CD14 and FCGR3A monocytes, platelets

**Kang 2018**
- QC: ≥ 200 genes per cell, < 1,800 genes per cell; no mitochondrial genes in the provided gene list
- Doublets: Scrublet per sample, with the control sample's threshold (0.157) applied to both, because the automatic threshold failed on the stimulated sample → 8.2% (ctrl) and 5.8% (stim) removed
- 26,842 cells after QC; 2,000 HVGs (`seurat_v3`, selected per sample)
- 27 PCs; PC2 separated control from stimulated cells, so samples were integrated with **Harmony** before clustering
- Leiden resolution 0.5 → 13 clusters, all containing both conditions; red blood cells (contamination) removed before the comparison
- Control vs. stimulated: Wilcoxon test within each cell type, plus an interferon-response score (10 classic ISGs)

**Check against the authors:** about 90% of cells match the authors' labels. 66% of the cells removed by Scrublet were also doublets by demuxlet.

## Limitations

- The per-cell Wilcoxon test treats cells as independent samples, which overstates significance. A pseudobulk test per donor would be more rigorous.
- No mitochondrial QC was possible for Kang 2018.
- Scrublet misses doublets of the same cell type; about 6.8% of kept cells are doublets by demuxlet.

## Setup

```bash
conda env create -f environment.yml
conda activate scell
jupyter lab
```

The Kang 2018 files are downloaded from GEO by the first cell of `kang2018.ipynb` into `data/kang2018/` (not tracked by git).
