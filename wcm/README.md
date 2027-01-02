# DG-WCM | Directional gap water cloud model

This directory contains the Jupyter analysis for plot-scale surface soil moisture retrieval in mountain tea plantations. The analysis uses Sentinel-1 VH observations and path distributions derived from airborne LiDAR. UAV optical predictors supply cross-fitted calibration targets.

## Inputs and scope

This is a code release. Obtain the companion DG-WCM supplementary archive (COMPAG_Supplement_15.zip) distributed with the manuscript. The shared profiles in the repository alone cannot reproduce the radar retrievals. The supplement supplies all derived arrays, CSV inputs and reference tables. The original field records, imagery, point clouds and exact geographic coordinates are excluded. The workflow starts after geospatial feature extraction. No private service or online API is required for these notebooks.

## Reproduction

1. Create a Python 3.11 environment and install dependencies with `python -m pip install -r wcm/requirements.txt` from the repository root.
2. Extract the supplementary archive to a fresh working directory outside the repository. Copy the notebooks from this directory's `code/` folder into that directory, replacing the executed copies. Check that `inputs/` and `Data_S1.csv` are beside the notebooks.
3. Start JupyterLab there. Run each notebook from top to bottom in a fresh kernel, in the order below. The analysis writes regenerated tables into that working directory. Keep the downloaded archive for comparison.

| Order | Notebook | Purpose |
|---|---|---|
| 1 | Teachers | Rebuild cross-fitted targets and compare with the frozen lineage |
| 2 | Ablations | Refit matched canopy and geometry controls |
| 3 | Calibration | Estimate parameter mixtures, regional offsets and alternative inversions |
| 4 | Verify | Check both refits, core measurements and reference sensitivity |
| 5 | Equation_check | Reconstruct transmittance, predicted VH and moisture |
| 6 | Path_substitution | Generate transmission and path substitution tables S6 and S7 |
| 7 | Bulk_control | Fit the homogeneous WCM and generate S8 |
| 8 | Support_check | Refit spatial exclusions and generate S9 |
| 9 | Variance_check | Check the variance decomposition and Taylor remainders |
| 10 | Recalculate | Summarize the derived tables |
| 11 | Diagnostics | Generate S10 to S12 and check the moisture derivative |
| 12 | Precision_test | Repeat auxiliary training with the harmonized target encoding and fixed forest seeds |

The archived key Directional denotes DG-WCM. The run_15 and run_17 output directories identify the ablation and calibration experiments. The calibration targets in the optical archive are numerically equivalent to the harmonized field means within 1e-12. Float representation can affect forest splits and model selection. Teachers verifies the original floating-point encoding, and Precision_test tests sensitivity to reconstructing it. The notebooks compare against reference files using numerical tolerances. Library versions and numerical backends can affect nonlinear optimization.

The individual-ray reference uses the same LiDAR paths. It measures aggregation error and provides no independent microwave transmission observations.
