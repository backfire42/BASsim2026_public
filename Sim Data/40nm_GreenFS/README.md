# Simulated 40 nm GreenFS Data

This folder contains BASsim-generated timestamp files packaged to resemble the real acquisition files in [Real Data/40nm_GrBeads](</Users/puchalla/Desktop/Github_testing/BASsim2026/Real Data/40nm_GrBeads>).

## What These Files Are

- `Sim_40nm_GreenFS_1.txt` through `Sim_40nm_GreenFS_10.txt`
  - simulated photon-arrival timestamp files
  - two-column ASCII format matching the real-data style
  - the first column contains MT-clock cycle counts
  - the second column is filled with zeroes

- `SimData.par`
  - companion file listing the acquisitions and acquisition settings
  - intended for use by the same real-data analysis pathway

- `run_settings.json`
  - copied from the validated BASsim source run
  - records the workflow inputs used to generate the simulation template

- `simulation_snapshot_metadata.json`
  - copied from the validated BASsim source run
  - records the resolved simulation snapshot settings used by that run

- `SimData_metadata.json`
  - written by `06_createfiles`
  - records the source results folder, file-generation settings, MT-clock convention, and per-file summary info

- `SimData_40nm_GreenFS_analysis.ipynb`
  - inline analysis notebook for this simulated dataset
  - can also optionally export the plotted figures to a PDF in this folder

## How These Files Were Created

These files were generated from a previously validated BASsim run and then exported using:

- [BASsim_createfiles.ipynb](/Users/puchalla/Desktop/Github_testing/BASsim2026/notebooks/06_createfiles/BASsim_createfiles.ipynb)

The createfiles workflow is intentionally second-stage:
1. choose parameters
2. run one normal simulation
3. inspect the plots and exported outputs
4. confirm the single-run behavior is what you want
5. then generate many repeat acquisition files from that validated setup

## Time-Base Convention

The file headers report:

- `MT Clock: 82.31 psec`

The simulated cycle counts were intentionally written so that the real-data analysis notebook can apply the same factor-of-2 MT-clock correction used for the measured data.

So these files are meant to be analyzed with:

- [RealData_40nm_GrBeads_analysis.ipynb](</Users/puchalla/Desktop/Github_testing/BASsim2026/Real Data/40nm_GrBeads/RealData_40nm_GrBeads_analysis.ipynb>)

or with the simulated-data-specific copy:

- [SimData_40nm_GreenFS_analysis.ipynb](</Users/puchalla/Desktop/Github_testing/BASsim2026/Sim Data/40nm_GreenFS/SimData_40nm_GreenFS_analysis.ipynb>)

using the same explicit MT-clock correction factor currently used there.

## Intended Use

Use this folder when you want to:

- test the real-data analysis pipeline on known simulated inputs
- compare simulated and measured 40 nm bead data through the same downstream analysis path
- share simulated timestamp files without requiring access to the full BASsim simulation workflow
