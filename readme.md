# PAD Gene-Environment Interaction Reanalysis

## Project Overview
This bioinformatics project reanalyzes GWAS summary statistics to validate the gene-environment interaction between smoking status and genetic susceptibility to Peripheral Artery Disease (PAD). By explicitly mapping statistical risk (GWAS filtering, LD clumping) to functional biology (target gene mapping, Reactome/GO pathway enrichment, and GTEx tissue expression), this pipeline models how smoking unlocks genetic risk.

## Phase 1: Baseline Replication (Completed)
* **GWAS Filtering:** Isolated 130 significant variants ($p \le 5 \times 10^{-8}$) in ever-smokers (0 in never-smokers), validating the *CHRNA3* locus interaction.
* **Gene Mapping:** Mapped variants to 7 unique genes (*PSMA4, CDKN2B-AS1, HYKK, CHRNA3, IREB2, CHRNA5, LPA*).
* **Enrichment:** Identified biological mechanisms including nicotinic acetylcholine receptor activity, LDL remodeling, and smooth muscle contraction regulation.

## Phase 2: QC, Interaction Testing, LD Clumping, GTEx (`Phase2_Analysis.ipynb`)
* **QC:** λ<sub>GC</sub> = 1.04 (ever-smokers), 1.01 (never-smokers), 1.00 (interaction). No meaningful inflation (`figures/qq_plots.png`, `figures/miami_plot.png`).
* **LD clumping** (Ensembl REST, 1000 Genomes EUR, r² ≥ 0.1, ±500 kb): 131 significant variants → **4 independent loci**: 9p21 (*CDKN2B-AS1*), 15q25 (*CHRNA5/A3*), 6q25 (*LPA*), 6p21 (HLA).
* **Interaction test** (z-test on log ORs, cross-checked against the published `p_int`, r = 0.99): no variant is genome-wide significant for interaction (min p_int = 3.6×10⁻⁷).
  At the 4 lead SNPs (Bonferroni α = 0.0125), the **CHRNA3/5 locus shows the strongest interaction** (ROR 0.84, p_int = 3.9×10⁻⁵). *LPA* does not pass (p_int = 0.049).
* **GTEx v8:** the PAD risk allele at rs12910984 raises *CHRNA5/CHRNA3* expression in brain reward regions (nucleus accumbens, caudate), consistent with a nicotine-behavior mechanism.
* **Regional plots** of 15q25 and *LPA*, ever- vs never-smokers (`figures/regional_*.png`).
* **Replication in MVP** (243k veterans): 9p21 and *LPA* replicate (p ≈ 10⁻²⁶). 15q25 is supportive (p = 5×10⁻⁷), consistent with dilution by non-smokers.
* **GWAS Catalog:** proxies (r² = 1) of the 15q25 lead are top hits for cigarettes per day (p = 4×10⁻¹⁶⁷), nicotine dependence, lung cancer and COPD.
* Outputs: `results/*.csv` (tables) and `figures/*.png` (plots). API responses are cached in `results/cache/` (git-ignored).

---

## Phase 3: Diabetes Interaction (`Diabetes_Interaction.ipynb`)
* The same workflow, stratified by type 2 diabetes. Note that this file codes missing values as **−9**, which the notebook handles.
* No genome-wide significant interaction after the NEFF ≥ 4000 filter. Three loci (15q25, *HDAC9*, *SH2B3*) are significant only in non-diabetics. A low-frequency chr4 variant is tentative.
* **Specificity check:** the 4 smoking leads are *not* modified by diabetes (p_int 0.14–0.80).
* Outputs: `results/diabetes/` and `figures/diabetes/`.

---

## Quick Start & Setup Instructions for the Team

### 1. Clone the Repository
```bash
git clone https://github.com/andrechu408/PAD-Smoking.git
cd PAD-Smoking
```

### 2. Recreate the Conda Environment
This project uses a Python 3.10 environment that installs on macOS, Linux, and Windows.
```bash
conda env create -f environment.yml
conda activate pad_gwas_v2
```
*Note: `gseapy` and `myvariant` are installed via `pip` inside the environment. Conda handles this automatically.*

### 3. Download the Raw Data
Due to GitHub file size limits, the raw summary statistics are not tracked in this repository.
Figshare provides a single 1.8 GB tarball ([PAD meta-analysis, van Zuydam et al. 2020](https://figshare.com/articles/dataset/PAD_meta-analysis_van_Zuydam_et_al_2020/12723404)):
```bash
curl -L -o pad.vanzuydametal.2020.tar.gz https://ndownloader.figshare.com/files/24085532
tar -xzf pad.vanzuydametal.2020.tar.gz final_meta/pad_eversmoker.txt.gz final_meta/pad_neversmoker.txt.gz \
    final_meta/pad_eversmokervsneversmoker.txt.gz final_meta/pad_primary.txt.gz \
    final_meta/pad_diabetes.txt.gz final_meta/pad_nodiabetes.txt.gz final_meta/pad_diabetesvsnodiabetes.txt.gz
mv final_meta/*.txt.gz Data/      # keep them gzipped; pandas reads .gz directly
```
*Note:* in a synced folder (Google Drive, OneDrive) the data (~1 GB, plus the 1.7 GB tarball if kept) will sync too.
**MVP replication file:** download dbGaP analysis **pha004826** (study phs001672, "PAD_Trans") from the dbGaP Analysis Browser and save it as `Data/phs001672.pha004826.txt`.

A `.gitignore` already prevents these files from being pushed.

### 4. Run the notebooks
Open `Data_Exploration.ipynb` (Phase 1), `Phase2_Analysis.ipynb` (Phase 2), then `Diabetes_Interaction.ipynb` (Phase 3) in JupyterLab using the `pad_gwas_v2` environment, and choose **Restart & Run All**.
Phase 2 needs internet access the first time it runs (Ensembl and GTEx APIs). After that it works from the cache.
