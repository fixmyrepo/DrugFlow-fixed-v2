# DrugFlow Fix Report

**Status:** SUCCESS
**Attempts:** 2
**Inputs:** protein=examples/kras.pdb, ref_ligand=examples/kras_ref_ligand.sdf, checkpoint=drugflow.ckpt
**Outputs:** samples.sdf (22KB, 10 molecules), metrics.csv (20KB)
**Config Edits:** DrugFlow_modal_config.json: setup_method "conda_env_file" → "conda_env_yaml"
**Repo Edits:** none
**Error:** none

## Execution Summary

**Attempt 1:** Failed - Image build error due to invalid setup_method value causing fallback to pip_install mode which tried to install conda packages with pip.

**Attempt 2:** Success - Fixed setup_method typo, successfully built conda environment with PyTorch+CUDA, downloaded checkpoint (168MB) and gnina executable (306MB) using Python urllib, generated 10 molecules in ~100 seconds with full metrics evaluation.
