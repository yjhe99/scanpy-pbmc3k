# Notes: decisions, reasons, and interview answers

## Walk-through (say this when asked "walk me through your analysis")

> I analyzed public PBMC data from Kang et al. 2018: about 29,000 cells from 8 lupus patients, control and interferon-β stimulated.
> I removed empty droplets and cells with very high gene counts, and detected doublets with Scrublet per sample.
> The automatic threshold failed on the stimulated sample, so I applied the control sample's threshold to both, since their score distributions were nearly identical.
> I normalized each cell to 10,000 counts, log-transformed, and picked 2,000 highly variable genes per sample.
> In PCA, PC2 separated control from stimulated cells, and clustering split most cell types by condition, so I integrated the samples with Harmony.
> After that, all 13 Leiden clusters contained both conditions. I annotated them with canonical markers, checking lineage genes such as CD3E first.
> Then I compared stimulated and control cells within each cell type. All cells switched on a core interferon program, but monocytes and dendritic cells responded most strongly, and monocytes induced extra genes such as the chemokine CXCL11.
> Finally, I checked my results against the authors' labels and their genetic doublet calls: about 90% of cells agreed.

## Decisions and why

### PBMC 3k
| Step | Choice | Why |
|---|---|---|
| Min genes | 250 | Below the main cloud: likely empty droplets or broken cells |
| Max genes | 1,600 | Edge of the main cloud: likely doublets. Tighter than the tutorial's 2,500, so it may remove some large real cells (monocytes) |
| Max % mito | 5% | Above this, cells are likely dying (cytoplasmic RNA leaked out, mitochondrial RNA left behind) |
| Genes | in ≥ 3 cells | Genes almost never detected add only noise |
| HVGs | 1,814 (dispersion method) | Genes varying more than expected for their mean carry the cell-type signal |
| PCs | 9 | Elbow of the variance plot |
| Resolution | 0.5 | Highest resolution where each cluster still had its own markers and matched a known type |

Result: 2,589 cells, 13,714 genes, 8 cell types.

### Kang 2018
| Step | Choice | Why |
|---|---|---|
| Min genes | 200 | Removes empty droplets **before** Scrublet, so it doesn't simulate doublets from junk |
| Doublets | Scrublet per sample, threshold 0.157 for both | Doublets only form within one run. The automatic threshold failed for stim (0.582, no clear dip); both samples had nearly identical score distributions (mean 0.065), so I used ctrl's threshold. Removed 8.2% ctrl, 5.8% stim |
| Max genes | 1,800 | Edge of the main cloud. Checked that it didn't remove one condition more than the other (ctrl 13,328, stim 13,514 kept) |
| % mito | none | No MT- genes in the provided gene list (probably removed by the authors). Stated as a limitation |
| HVGs | 2,000, `seurat_v3`, per sample | Picks genes variable **within** each sample, not just between ctrl and stim. Only 785 genes were in both samples' top 2,000: stimulation changes which genes vary |
| PCs | 27 | Elbow around 22, kept a few more (too few PCs can merge small populations) |
| Integration | Harmony on condition | PC2 = stimulation, and 17 clusters before integration were mostly single-condition. After Harmony all 13 clusters were about 50/50 |
| Resolution | 0.5 | Separated rare types (pDC, cDC, megakaryocytes, RBC) |
| RBC cluster | removed | Hemoglobin genes (HBB, HBA1): contamination, not immune cells |

### Annotation of the hard clusters
- **CD4 vs. CD8 T:** CD4 mRNA is poorly detected in 10x data, so I relied on CD8A/CD8B.
- **NK vs. CD8 T:** NKG7 and GNLY are in both. CD3E decides: high means CD8 T, low means NK.
- **Cluster 11 (cDC):** I first called it CD4 T because of CCR7 and IL7R, but activated DCs also express CCR7. Its top genes were MHC class II (HLA-DR/DP/DQ, CD74) plus CST3 and LYZ. **Lesson: check the lineage gene (CD3E) before subtype genes.**
- **Cluster 4 (pDC):** top genes GZMB, TSPAN13 and ER/secretion genes; confirmed with LILRA4, IL3RA, IRF7.
- **Cluster 2 (stress-high CD4 T):** same markers as other CD4 T, but defined by heat-shock and ubiquitin genes (HSPA8, HSP90AB1, UBC). Likely a dissociation artifact.
- **Cluster 7 (naive T):** ribosomal genes, LDHB, GIMAP7, high CCR7/SELL; CD8A in between CD4 and CD8 clusters. The authors' labels confirmed a mix (72% CD4, 22% CD8).
- **Naive vs. memory CD4:** S100A4 was low everywhere (shallow data, ~500 genes per cell), so I compared CCR7/SELL/LEF1 between clusters instead.

## Results

- Interferon score change (stim − ctrl): CD14 Mono 3.18, cDC 3.15, FCGR3A Mono 2.81 ... CD4 T 1.89.
- Up-regulated genes (adj. p < 0.05, log2 fold change > 1): CD14 Mono 518, cDC 335, FCGR3A Mono 324, CD4 T 200.
- Cluster size doesn't explain this: cDC has 448 cells and 335 genes, CD4 T has 10,800 cells and 200 genes.
- Monocyte-specific genes (up in CD14 Mono, not in CD4 T): CXCL11 (recruits T and NK cells), IDO1, IL4I1, WARS, IL1RN (immune brakes), DEFB1 (antimicrobial), HLA-E, SLAMF7 (signals to NK cells).
- Caveat: "monocyte-only" includes genes T cells don't express at all (e.g. MNDA, CST3).

## Checking against the authors (kang2018_compare.ipynb)
- Of 2,007 cells removed by Scrublet, 66% were doublets by demuxlet (6.8% among kept cells).
- I removed 42% of demuxlet doublets. Scrublet only sees doublets of two **different cell types**; demuxlet only sees doublets of two **different donors**. Neither is complete.
- About 90% of cells match the authors' labels. Differences were at hard boundaries (CD8 T/NK, CD14/FCGR3A monocytes) or where I split further (pDC, naive T).

## Concepts (short answers)

- **Why normalize?** Cells differ in how much RNA was captured (sequencing depth), a technical effect. Scaling each cell to the same total makes cells comparable.
- **Why log?** It compresses the huge range of counts so a few very high genes don't dominate, and turns fold changes into differences.
- **Highly variable genes:** genes whose amount differs between cells more than expected for their average level. Same gene, different amount of mRNA, not different sequence.
- **Why scale before PCA?** So each gene has variance 1 and high-variance genes don't dominate the PCs.
- **Elbow plot:** variance explained per PC; keep PCs up to where it flattens, plus a few.
- **Leiden:** community detection on the k-nearest-neighbor graph built in PCA space. Maximizes links inside clusters beyond what's expected by chance; refines clusters so each is well connected (the fix over Louvain). Resolution controls cluster size. It clusters the graph, not the UMAP picture.
- **Choosing resolution:** no single right answer. Highest resolution where every cluster has distinct markers and matches a known type.
- **Doublets:** two cells in one droplet. Scrublet simulates doublets from random pairs and scores each cell by how many simulated doublets are near it.
- **Batch/condition effects and integration:** when a sample-level effect is larger than cell-type differences, cells cluster by sample. Harmony adjusts the PCA coordinates so the same cell type from different samples lines up. Expression values are not changed, so DE still uses the original data. Risk: over-correction can hide a cell type that truly exists in only one sample.
- **Why compare within cell types?** Bulk averages mix composition changes with expression changes. Single-cell lets you compare T cells to T cells.
- **Pseudobulk:** cells from the same donor aren't independent. Summing counts per donor and cell type, then testing across donors (e.g. DESeq2), gives honest p-values. My per-cell Wilcoxon test overstates significance.
- **mRNA ≠ protein:** mRNA only moderately predicts protein; CITE-seq measures surface proteins too.

## Immunology cheat sheet

| Cell | Job | Markers |
|---|---|---|
| CD4 T | Helpers, coordinate the response | CD3E, IL7R; naive: CCR7, SELL, LEF1; memory: S100A4 |
| CD8 T | Kill infected cells | CD3E, CD8A, CD8B (+ NKG7, GZMK) |
| NK | Kill without prior training | GNLY, NKG7, no CD3E |
| B | Make antibodies | MS4A1, CD79A |
| CD14 monocyte | Eat microbes, inflammation | CD14, LYZ, S100A8/9 |
| FCGR3A monocyte | Patrolling monocytes | FCGR3A, MS4A7 |
| cDC | Show antigen to T cells | FCER1A, CD1C, HLA-DR |
| pDC | Main interferon producers | LILRA4, IL3RA, IRF7 |
| Megakaryocyte / platelet | Clotting | PPBP, PF4 |
| RBC (contamination) | Oxygen | HBB, HBA1 |

| Gene family | Meaning |
|---|---|
| HLA-D…, CD74 | MHC class II, antigen presentation (DCs, monocytes, B; not resting T) |
| GZM…, PRF1, GNLY, NKG7 | Killing machinery |
| ISG15, IFI…, IFIT…, MX1 | Interferon response |
| HSP…, UBB, UBC | Stress, often a handling artifact |
| RPL…/RPS… | Ribosome; usually uninformative, but high in naive T cells |
| MT-… | Mitochondria (QC) |
