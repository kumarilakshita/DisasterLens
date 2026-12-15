# FloodMapper — kumarilakshita

Individual contributor workspace for **DisasterLens / FloodMapper** (Issue #1).

## Workspace structure

```
Flood-Mapping/kumarilakshita/
├── flood_mapper_eda.ipynb   # starter notebook for exploration
└── README.md                # this file
```

## Dataset source

This workspace will use the **STURM-Flood** dataset — Sentinel-1 SAR and Sentinel-2 optical satellite imagery paired with Copernicus EMS flood-water segmentation masks:

- **Original Dataset (Zenodo):** https://zenodo.org/records/12748983 (DOI: `10.5281/zenodo.12748983`)
- **Official Repository:** https://github.com/STURM-WEO/STURM-Flood
- **Kaggle Mirror:** https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping

Raw dataset files and model weights will stay local and will not be committed to this repository.

## Planned approach

1. **Explore the data** — load sample chips, inspect bands, shapes, dtypes, and class distributions in the masks.
2. **Preprocessing** — normalize imagery, handle NoData values, and align inputs with their flood masks.
3. **Baseline modelling** — start with simple baselines (thresholding / classical ML) before moving to deep learning segmentation.
4. **Evaluation & visualisation** — compute basic metrics and overlay predicted flood extents on the imagery.

## Issue requirements checklist

- [x] Individual contributor folder created (`Flood-Mapping/kumarilakshita/`)
- [x] Jupyter Notebook added (`flood_mapper_eda.ipynb`)
- [x] README added
- [x] Dataset source documented in README
- [x] Required PR description format followed (`Issue : #1`)
