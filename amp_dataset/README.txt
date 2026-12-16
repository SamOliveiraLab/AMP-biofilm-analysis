AMP Notebook Inputs
===================
Microscopy: set MANIFEST to microscopy/fields.csv. Each row points to a full phase-contrast, SYTO 9, and PI TIFF and its matching full-field instance mask. Images retain their original detector values and masks retain original label IDs. These eight fields are a representative subset (hosted on Zenodo).
OD600: set INPUT_CSV to od600/od600_well_inputs.csv (84 wells including blanks; 24 condition summaries). The assignment_caveat column flags uncertainty in reference or condition assignments.
Plates: set MANIFEST to plates/manifest.csv and REFERENCES to plates/references.csv. These are complete 300 × 300 plate-analysis photographs with aligned binary masks, not original camera-resolution photos.
Paths in the microscopy and plate manifests are relative to the manifest. Use separate output directories for results.
