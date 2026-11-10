# PAD Gene-Environment Interaction Reanalysis

## Project Overview
This bioinformatics project reanalyzes GWAS summary statistics to validate the gene-environment interaction between smoking status and genetic susceptibility to Peripheral Artery Disease (PAD). By explicitly mapping statistical risk (GWAS filtering, LD clumping) to functional biology (target gene mapping, Reactome/GO pathway enrichment, and GTEx tissue expression), this pipeline models how smoking unlocks genetic risk.

## Phase 1: Baseline Replication (Completed)
* **GWAS Filtering:** Isolated 130 significant variants ($p \le 5 \times 10^{-8}$) in ever-smokers (0 in never-smokers), validating the *CHRNA3* locus interaction.
* **Gene Mapping:** Mapped variants to 7 unique genes (*PSMA4, CDKN2B-AS1, HYKK, CHRNA3, IREB2, CHRNA5, LPA*).
* **Enrichment:** Identified biological mechanisms including nicotinic acetylcholine receptor activity, LDL remodeling, and smooth muscle contraction regulation.

## Phase 2: Implementation Tasks
1. **Statistical Quality Control (Q-Q Plot):** Verify signal integrity and calculate genomic inflation.
2. **Signal Refinement (LD Clumping):** Collapse variants into independent risk loci.
3. **Tissue Specificity (GTEx):** Profile gene expression across human tissues (e.g., vascular vs. lung/brain).

---

## Quick Start & Setup Instructions for the Team

### 1. Clone the Repository
```bash
git clone https://github.com/andrechu408/PAD-Smoking.git
cd PAD-Smoking
```

### 2. Recreate the Conda Environment
This project uses a strict Python 3.10 environment to ensure dependency reproducibility across all machines.
```bash
conda env create -f environment.yml
conda activate pad_gwas_v2
```
*Note: The environment file includes packages installed via `pip` (e.g., `gseapy`, `myvariant`). Conda will automatically handle these during the creation process.*

### 3. Download the Raw Data
Due to GitHub file size limits, the raw summary statistics are not tracked in this repository. 
1. Verify there is a `Data/` folder in your local repository root (create it if it doesn't exist).
2. Download the original GWAS summary statistics from the van Zuydam et al. Figshare repository: [PAD meta-analysis summary statistics](https://figshare.com/articles/dataset/PAD_meta-analysis_van_Zuydam_et_al_2020/12723404)
3. Download the `pad_eversmoker.txt.gz` and `pad_neversmoker.txt.gz` files.
4. Extract and place the `.txt.gz` files directly into your local `Data/` folder. Do not unzip them; the `pandas` code handles gzip compression automatically.
*Note: A `.gitignore` file is already configured to prevent these large files from being accidentally pushed.*