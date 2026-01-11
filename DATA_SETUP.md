# Data Setup Guide

This project requires several datasets and pre-trained models that are not included in the git repository due to their large size.

## Required Data Directories

### 1. Datasets (`data/datasets/`)
The following datasets should be placed in `data/datasets/`:
- BCN20000
- CheXpert-race
- COVID-QU
- HAM10000
- ISIC-age, ISIC-color, ISIC-hospital, ISIC-sex, ISIC-site
- Melanoma
- MIMIC-CXR
- NIH-age, NIH-CheXpert, NIH-CXR, NIH-pos, NIH-sex
- open-i
- PAD-UFES-20
- pneumonia
- UWaterloo
- vindr-cxr

### 2. Model Weights (`data/model_weights/`)
Pre-trained model weights:
- `densenet_skin.pt`
- `whylesionclip_PubMed.pt`
- `whyxrayclip_PubMed.pt`

### 3. Features (`data/features/`)
Pre-extracted features (optional, can be regenerated):
- `whylesionclip/`
- `whyxrayclip/`

### 4. Grounding Functions (`data/grounding_functions/`)
Pre-computed grounding functions for:
- `skin/`
- `xray/`

## Data Already Included

The following data files are tracked in git (small text files):
- `data/bottlenecks/*.txt` - Prompt and text data
- `data/bottlenecks/*.json` - Concept priors
- Dataset split files in `data/datasets/*/splits/`

## Setup Instructions

1. Download the required datasets from their respective sources
2. Extract them into the `data/datasets/` directory
3. Download or train the model weights
4. (Optional) Run `extract_features.sh` to generate features
5. (Optional) Run grounding function generation if needed

## Note
Results generated during experiments will be stored in `data/results/` and are also excluded from git tracking.
