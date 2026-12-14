# 6-Transition Score Calculation and Reference Curve Visualization

## About 6-transition score

In our study (under submission), we identified a 6-year transcriptional transition that is highly prominent and broadly distributed across multiple peripheral immune cell types during childhood.

Anchoring this transcriptional transition, we developed an age-referenced immune transition score and a set of reference curves for standardized benchmarking of individual immune states in pediatric cohorts.

## Project Overview

This repository implements a workflow for deriving an individual immune transition score from single-cell RNA-seq data (`.h5ad` files) and visualizing the results on reference curves.

## Repository Structure

1. 🔢 `1_calculate_6transition_score/` — A Docker-based pipeline for calculating individual transition scores from single-cell RNA-seq data.
2. 📈 `2_visualize_reference_curves/` — A Jupyter notebook demonstrating reference curve visualization.

## System requirements


**Score calculation (`1_calculate_6transition_score/`)**

- Docker Engine 20.10 or newer, or Docker Desktop 
- About 2 GB of free disk space

**Reference curve visualization (`2_visualize_reference_curves/`)**

- Jupyter
- Python ≥ 3.10
- pandas>=2.0.0
- matplotlib>=3.7.0

## Installation guide

### 🔢 Score calculation

Pull the prebuilt image, or build it locally from the `Dockerfile`:

```bash
docker pull zjyplus/6transition_scoring_env

cd 1_calculate_6transition_score
docker build -t 6transition_scoring_env .
```

Running without Docker is also possible by installing R 4.4 and Python 3.10 with the packages listed in `1_calculate_6transition_score/env/`.

### 📈 Reference curve visualization

```bash
pip install pandas matplotlib jupyter
```

## Demo

### 🔢 Score calculation

Example data are provided in `1_calculate_6transition_score/data/example/` (7 Crohn's disease samples). Run the whole pipeline on it:

```bash
cd 1_calculate_6transition_score
docker run --rm \
    -v "$PWD/data":/data \
    -v "$PWD/results/example":/results \
    zjyplus/6transition_scoring_env \
    ./run.sh --run-all \
    --qc-h5ad /data/example/CD_QC.h5ad \
    --neighbors-h5ad /data/example/CD_preprocessed.h5ad \
    --clinical-csv /data/example/CD_cli.csv \
    --batch-col batch \
    --output-path /results
```

Expected output under `1_calculate_6transition_score/results/example/`:

- `ct_pseudobulk/` — pseudobulk expression of the 28 annotated cell types.
- `preprocess/preprocessed_matrix.csv` — preprocessed expression matrixes.
- `transition_score/transition_scores.csv` — resulted `6_transition_score` of 7 individuals with CD.

Expected run time: about 20 seconds end to end(annotation ≈ 11 s, preprocessing ≈ 3 s, scoring ≈ 1 s). Run time grows with the number of cells in the input.

### 📈 Reference curve visualization

Start Jupyter inside `2_visualize_reference_curves/` and run all cells of `visualize_reference_curves.ipynb`. It reads `data/reference_curve.csv` and the scores produced above, and draws the reference curves (z = −2 … 2) with the 7 demo samples on top. 
Expected run time: a few seconds.

## Instructions for use

### 🔢 Score calculation

Required inputs:

- `--qc-h5ad` — QC-filtered `.h5ad` with raw counts, containing a `sample` column in `obs`.
- `--neighbors-h5ad` — `.h5ad` carrying the neighbor graph: `uns["neighbors"]`, `obsp["connectivities"]` and `obsp["distances"]`.
- `--clinical-csv` — CSV whose first column holds the sample IDs; it must contain `age`, `sex` and the batch column named by `--batch-col`.

To run on your own data, replace the paths:

```bash
docker run --rm \
    -v /path/to/input:/data \
    -v /path/to/output:/results \
    zjyplus/6transition_scoring_env \
    ./run.sh --run-all \
    --qc-h5ad /data/my_QC.h5ad \
    --neighbors-h5ad /data/my_neighbors.h5ad \
    --clinical-csv /data/my_clinical.csv \
    --batch-col batch \
    --output-path /results
```

 The sample IDs in the clinical table must match the `sample` values in the `.h5ad` files. `--batch-col` can be omitted, in which case age and sex are fitted without a batch term.

### 📈 Reference curve visualization

Replace the path in the cell that loads the scores with your own `transition_scores.csv` and run the notebook from inside `2_visualize_reference_curves/`.

## Data source

For testing and demonstration, this repository uses single-cell RNA-seq data from:

_Keever-Keigher, M. R., et al. Front Immunol. 2024_ (PMID: 39192974).

The dataset includes seven Crohn's disease (CD) patients.
