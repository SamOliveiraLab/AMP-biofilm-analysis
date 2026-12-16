# AMP Biofilm Analysis

![Python 3](https://img.shields.io/badge/Python-3-blue)
![Dataset DOI reserved: 10.5281/zenodo.25298694](https://img.shields.io/badge/Dataset_DOI_reserved-10.5281%2Fzenodo.25298694-blue)

Workflow for quantifying biofilm responses to antimicrobials under flow.

**Which Treatments Keep Biofilms from Growing Back? A Platform for Comparing Antimicrobial Peptides**  
Nona Hashemi, Thuanny Borba Rios, Jianna Evans, Mahboobeh Nasiri, Octávio Luiz Franco, and Samuel M. D. Oliveira

The study used a microfluidic platform to compare antimicrobial peptides, an antibiotic, and their combinations against established *Escherichia coli* and *Staphylococcus aureus* biofilms. It measured how many cells remained attached, the membrane status of those cells, and what recovered overnight. These measurements capture different aspects of treatment response.

## Workflow at a glance

### Microscopy: cell counts and membrane classification

![Phase-contrast image with cell outlines, background-subtracted fluorescence merge, and membrane classification map for the same field](assets/cell-classification.png)

Phase-contrast segmentation defines the cells measured in the SYTO 9 and propidium iodide (PI) channels. The workflow reports membrane-intact, membrane-compromised, or undefined classifications and summarizes counts and fractions by field.

### Liquid regrowth: OD₆₀₀

<img src="assets/od600-normalized.png" alt="Normalized liquid regrowth comparison for Media and PBS" width="300">

Raw well readings are blank-corrected and normalized to the matched growth-medium control. The example compares Media and PBS using the normalized readout. The notebook takes the plate-reader CSV.

### Plate regrowth: colony-area segmentation

![Agar plate photograph, segmented colony area, and isolated colonies highlighted for area calibration](assets/plate-segmentation.png)

The workflow divides segmented colony area by a reference area per colony to estimate colony-forming units (CFU). Multiple views of the same plate are averaged before summarizing by condition.

## Run the notebooks

Install JupyterLab and the analysis dependencies in a Python environment:

```bash
python3 -m pip install jupyterlab numpy scipy pandas pillow
python3 -m jupyterlab
```

Open a notebook in `scripts/`. Set the input path and a results folder in the final cell, then run the notebook. For plate regrowth, set `RUN_SYNTHETIC = False` for the real-data run.

| Analysis | Input | CSV outputs |
| --- | --- | --- |
| Microscopy | `amp_dataset/microscopy/fields.csv` and the TIFFs and masks it references | Per-cell classifications and per-field counts and fractions |
| Liquid regrowth | `amp_dataset/od600/od600_well_inputs.csv` | Raw, corrected, and normalized well readings; condition summaries |
| Plate regrowth | `amp_dataset/plates/manifest.csv`, `references.csv`, and the plate images and masks | Estimates by photo view, plate, and condition; reference areas |

## Data availability

The microscopy example dataset is archived separately on Zenodo (reserved DOI: `10.5281/zenodo.25298694`). Once available, extract `microscopy.zip` into `amp_dataset/` so `fields.csv`, `images/`, and `masks/` are together inside `amp_dataset/microscopy/`. Keep the filenames and relative paths unchanged.
