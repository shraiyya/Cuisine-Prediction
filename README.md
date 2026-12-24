# Cuisine classification from ingredients

A decision-tree experiment that classifies recipes into five cuisines using ingredient features.

## Project scope

Follow ingredient preprocessing, train/test preparation, tree fitting, and confusion-matrix analysis. Dataset availability and the historical environment limit reproducibility.

## Repository guide

- [sushi1.ipynb](sushi1.ipynb)

## Technical design

The notebook loads data, prepares features, fits models, and inspects evaluation outputs. Processing runs in the notebook kernel.

## Technology

Python, pandas, NumPy, scikit-learn, matplotlib, Graphviz.

## Setup and usage

The notebook downloads recipes.csv from the Cognitive Class URL in its first data-loading cell. That external dataset is not bundled. Graphviz diagrams also require the Graphviz system executable.

Start with [sushi1.ipynb](sushi1.ipynb).

Use an isolated Python environment and Jupyter. Inspect imports, install the selected notebook dependencies, then run cells in order. A fully pinned historical environment is not supplied.

## Results and limitations

Follow ingredient preprocessing, train/test preparation, tree fitting, and confusion-matrix analysis. Dataset availability and the historical environment limit reproducibility.

## Next improvements

- Record a reproducible environment and verification steps for the selected artifact.
- Keep historical results distinct from newly measured outcomes.

## Attribution and reuse

This repository preserves historical coursework or project material. Third-party datasets, course material, and libraries retain their original terms. No new project-wide license is asserted.

[Historical project notes](HISTORICAL_README.md) retain the earlier description and credits.
