# Epiclock Challenge - ENSIMAG Project

This repository contains my solution for the Epiclock challenge on Codabench, completed as part of an ENSIMAG project for the Statistical Learning and Applications course.

## Overview

### The Epigenetic Clock Challenge

#### What is an epigenetic clock?

DNA methylation is a biochemical process in which a methyl group is added to cytosine bases in DNA, mostly at CpG dinucleotide sites. These modifications regulate gene activity without changing the DNA sequence itself.

Methylation profiles evolve in a predictable way with age, making it possible to estimate chronological age from molecular measurements. This principle is known as an epigenetic clock.

Seminal studies by Steve Horvath (2013) and Gregory Hannum et al. showed that age can be predicted with high accuracy from a reduced set of CpG sites.

The difference between predicted age and real age is often called epigenetic age acceleration, and has been associated with health outcomes, mortality risk, and disease susceptibility.

### Biological context

This challenge is inspired by dataset GSE42861 (Liu and Feinberg, 2013), based on genome-wide DNA methylation profiling in peripheral blood leukocytes with the Illumina HumanMethylation450 BeadChip.

Key points:

- The array measures methylation at more than 450,000 CpG sites.
- DNA samples undergo bisulfite conversion before hybridization.
- Measured methylation values (beta values) range from 0 to 1.

### Challenge objective

You are given:

- X_train: CpG methylation features for training individuals.
- y_train: chronological age for training individuals.
- X_test: CpG methylation features for test individuals.

Goal: train a regression model in Python to learn the relationship between methylation profiles and age, then predict age for X_test and produce y_pred.csv.

This task is a supervised regression problem in a high-dimensional regime (p >> n), where the number of features is much larger than the number of samples.

Typical approaches include:

- Regularized linear models (Ridge, Lasso, Elastic Net).
- Support Vector Regression.
- Tree-based models (Random Forest, Gradient Boosting).
- Neural networks.
- PCA + regression pipelines.


## Repository structure

```text
challenge_1_isla/
├── challenge.ipynb          # Notebook for experiments and exploration
├── README.md                # Project description and usage
├── requirements.txt         # Python dependencies
├── input_data/
│   ├── X_train.csv          # Training features
│   ├── y_train.csv          # Training targets (age)
│   └── X_test.csv           # Test features
└── output_data/
	└── y_pred.csv           # Generated predictions for submission
```

## Setup

Create and activate a virtual environment, then install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run

Execute the Jupyter Notebook and use the correct kernel in Jupyter Lab.

```
jupyter-lab challenge.ipynb
```

## Submission format

Expected prediction file:

- Path: output_data/y_pred.csv
- Column: age
- One row per sample in X_test

## Acknowledgements

The Epiclock challenge was originally created by Florent Chuffart:

https://github.com/fchuffar/starting_kit_epiclock1.0

This work was supported by the RIS (Reseau Inter-disciplinaire autour de la Statistique).