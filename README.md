# HD-Caudate-Transcriptomics
Gene level differential expression and pathway enrichment analysis
# Transcriptomic Re-Analysis of Synaptic Signaling in the Huntington’s Disease Caudate Nucleus (GSE3790)

[![DOI](https://zenodo.org/badge/github/1520579003.svg)](https://doi.org/10.5281/zenodo.25870256)


## Overview
This repository contains an independent, gene-level differential expression and pathway enrichment re-analysis of post-mortem human caudate nucleus microarray data from [Hodges et al. (2006)](https://oup.com "Hodges et al. 2006 Human Molecular Genetics GSE3790") (NCBI GEO Accession: **GSE3790**).

**Research Question:** *Does bulk Huntington's disease (HD) caudate nucleus tissue show lower expression of genes annotated to synaptic signaling pathways compared to neurologically normal controls?*

## Key Findings
* **Cohort:** 70 caudate nucleus (`CN`) samples on the Affymetrix HG-U133A (`GPL96`) platform (**32 Controls**, **38 HD Grades 1–3**), collapsed from 22,283 probes into **13,237 unique genes**.
* **Differential Expression (`limma`, FDR < 0.05, |log2FC| > 0.5):**
  * **857 Downregulated genes** in HD (including *PPP1R1A*, *ADORA2A*, *DRD2*, *CAMK2B*, and *GRIA3*).
  * **722 Upregulated genes** in HD (including *ERBB2IP*, *TCF4*, and *GFAP*).
* **Pathway Enrichment (KEGG 2026):** Downregulated genes are strongly enriched for **Long-Term Potentiation** (`FDR = 6.62e-09`), **Glutamatergic Synapse** (`FDR = 8.79e-06`), **Dopaminergic Synapse** (`FDR = 1.48e-05`), and **Calcium Signaling** (`FDR = 1.62e-05`). Upregulated genes showed no statistically significant pathway enrichment (`FDR > 0.05`).

## Results & Visualizations

### 1. Global Sample Clustering (PCA)
Principal Component Analysis across 13,237 unique genes shows clear separation between HD and Control caudate samples along PC1 (15.3% variance).

![PCA of Caudate Nucleus Unique-Gene Expression](1_HD_PCA_Plot.png)

### 2. Differential Gene Expression (Volcano Plot)
Differential expression testing (`limma`, FDR < 0.05, |log2FC| > 0.5) identified 857 downregulated and 722 upregulated genes in HD caudate tissue.

![Volcano Plot of Caudate Nucleus Dysregulation in HD](2_HD_Volcano_Plot.png)

### 3. Top Altered Transcript (*C20orf27*)
*C20orf27* was the single most statistically significant altered gene (`log2FC = -1.66`, `FDR = 1.93e-12`).

![Expression of Top Altered Gene C20orf27](3_Top_Gene_Boxplot.png)

### 4. KEGG 2026 Pathway Enrichment
Over-representation analysis (Enrichr, KEGG 2026) of the top 100 downregulated genes confirmed strong suppression of synaptic plasticity and signaling cascades, whereas the top 100 upregulated genes showed no pathways passing the `FDR < 0.05` threshold.

![Top Enriched KEGG 2026 Pathways Downregulated in HD](4_Enrichr_Downregulated_KEGG_Axes.png)

![Top Enriched KEGG 2026 Pathways Upregulated in HD](4_Enrichr_Upregulated_KEGG_Axes.png)


## Repository Structure
```text
├── HD_Caudate_Transcriptomics.ipynb      # Main Google Colab R notebook
├── HD_Caudate_UniqueGenes_DE.csv         # Complete limma differential expression table (13,237 genes)
├── Enrichr_Downregulated_KEGG_2026.txt   # Enrichr KEGG 2026 output (Top 100 downregulated genes)
├── Enrichr_Upregulated_KEGG_2026.txt     # Enrichr KEGG 2026 output (Top 100 upregulated genes)
├── figures/
│   ├── 1_HD_PCA_Plot.png
│   ├── 2_HD_Volcano_Plot.png
│   ├── 3_Top_Gene_Boxplot.png
│   ├── 4_Enrichr_Downregulated_KEGG_Axes.png
│   └── 5_Enrichr_Upregulated_KEGG_Axes.png
└── README.md
```

## Reproducibility Instructions
1. Open `HD_Caudate_Transcriptomics.ipynb` in [Google Colab](https://google.com "Google Colab") and set the runtime language to **R**.
2. Run Cells 1–6 and 8 to download `GSE3790` directly from NCBI GEO, run quantile normalization and `limma` differential expression, and print the top upregulated and downregulated gene lists.
3. Upload those gene lists to [Enrichr](https://maayanlab.cloud "Enrichr"), export the `KEGG_2026` tables, and save them in your working directory as `Enrichr_Downregulated_KEGG_2026.txt` and `Enrichr_Upregulated_KEGG_2026.txt` before running the final bar chart cells (cells 7 and 9).

## AI Tools Disclosure
This project was completed as an independent student bioinformatics study. **Google Gemini** was used to help write, troubleshoot, and debug the R code in Google Colab. **All data processing steps, statistical outputs, and biological interpretations were verified by the author**.

## References
* Hodges, A., et al. (2006). Regional and cellular gene expression changes in human Huntington's disease brain. *Human Molecular Genetics*, 15(6), 965–977.
* Ritchie, M. E., et al. (2015). limma powers differential expression analyses for RNA-sequencing and microarray studies. *Nucleic Acids Research*, 43(7), e47.
* McColgan, P. and Tabrizi, S.J. (2018), Huntington's disease: a clinical review. Eur J Neurol, 25: 24-34. https://doi.org/10.1111/ene.13413
