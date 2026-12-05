# Neural Coordinates Associated with Addiction

- **Author:** Cristiana Parapeanu
- **Date:** December 5th, 2026
- **Neurosynth Concept Page:** [Addiction Meta-Analysis (135 studies)](https://neurosynth.org/analyses/terms/addiction/)

---

## Project Description

This project investigates and visualizes the brain regions consistently associated with **addiction** using functional MRI meta-analysis data from Neurosynth (synthesizing 135 neuroimaging studies). Using a reproducible Python pipeline, the code dynamically locates the structural and statistical NIfTI files and overlays the functional activation map onto a high-resolution anatomical brain scan. Additionally, it extracts all positive voxel z-scores from the statistical map to plot their frequency distribution in a customized histogram.

## Table of Contents

| File | Description |
| :--- | :--- |
| `Addiction.ipynb` | Main Jupyter Notebook containing the Python analysis code, brain visualizations, and Markdown explanations. |
| `anatomical.nii` | Structural MRI scan providing the high-resolution anatomical brain background. |
| `addiction_uniformity-test_z_FDR_0.01.nii` | Functional MRI statistical map (uniformity test z-scores, FDR-corrected at 0.01) showing brain activation linked to addiction. |
| `README.md` | Overview and documentation of the project, repository structure, and Python dependencies. |

## Python Packages Used

- **`pathlib`**: Dynamically searches for `.nii` files in the project directory using filename keywords and wildcards.
- **`nilearn`**: Visualizes the functional statistical map overlaid on the anatomical brain scan (`nilearn.plotting.plot_stat_map`).
- **`nibabel`**: Loads NIfTI (`.nii`) neuroimaging files and extracts the underlying 3D voxel data arrays (`get_fdata()`).
- **`matplotlib`**: Builds and customizes the frequency distribution histogram of positive voxel z-scores (`matplotlib.pyplot`).
