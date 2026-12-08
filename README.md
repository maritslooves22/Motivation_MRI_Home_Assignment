# Brain regions associated with motivation

Author: Marit Slooves
Date: 28-11-2026
Course: Programming for Psychologists 2026
Data source: Neurosynth https://neurosynth.org/analyses/terms/motivation/

## Project description
This project visualizes brain regions associated with the psychological concept of motivation using Neurosynth fMRI data. The functional data are visualized on top of an anatomical MRI scan using Nilearn. A historgram is made to examine the distribution of positive z-score in the data.


## Table of Contents

| File | Description |
| --- | --- |
| `Motivation_analysis.ipynb` | Jupyter Notebook containing the Python code and visualizations. |
| `anatomical.nii.gz` | Structural MRI data used as the anatomical background. |
| `motivation_uniformity-test_z_FDR_0.01.nii.gz` | Functional statistical map for motivation. |
| `README.md` | Project documentation. |
| `Pull_request.png` | Screenshot of the submitted peer feedback. |



Packages used in Python
- os: used to manage file paths.
- glob: used to automatically locate MRI files.
- numpy: used to process numerical data.
- nibabel: used to load MRI data.
- nilearn: used to visualize the statistical brain map.
- matplotlib: used to create the histogram.

## Results
The motivation MRI project includes two figures
1. A brain map showing the brain regions that are associated with motivation
2. A histrogram showing the distribution of positive z-score in the functional data of the motivation brain.
