# MaskAudit notebooks: leakage-safe masked gene prediction in spatial transcriptomics

This repository holds the Jupyter notebooks behind the paper's results on masked gene prediction in 10x Visium
spatial transcriptomics: clear cell renal cell carcinoma (ccRCC) from HEST-1k, an independent ccRCC study
(Li et al. 2022) and a prostate cancer cohort (Kiviaho et al. 2024). Each notebook states its question, its
leakage safeguards and its pre-declared decision rules in markdown before any code runs. The small result
tables the figures are drawn from are in `paper_results/`.

Archived release: DOI to be added after the Zenodo release (`10.5281/zenodo.XXXXXXX`).

## Repository layout and run order

```
maskaudit-notebooks/
├── README.md
├── requirements.txt
├── .gitignore
├── 01_qc_preprocessing/
│   ├── histology_qc.ipynb
│   ├── independent_leakage_audit_v2.ipynb
│   ├── leakage_safe_preprocessing.ipynb
├── 02_baselines_spatial_ridge/
│   ├── baseline_training.ipynb
│   ├── corrected_training.ipynb
│   ├── fair_gnn_retest.ipynb
│   ├── linear_graph_ceiling.ipynb
│   ├── neighborhood_ridge.ipynb
│   ├── signal_ceiling.ipynb
│   ├── spatial_neighborhood_testing.ipynb
│   ├── strong_expression_baselines.ipynb
├── 03_replication_controls/
│   ├── fair_network_comparison.ipynb
│   ├── normalization_sensitivity.ipynb
│   ├── replication_models.ipynb
│   ├── replication_preprocessing.ipynb
│   ├── ring_calibration_diagnostics.ipynb
│   ├── slide_mean_depth_controls.ipynb
├── 04_target_visibility_external/
│   ├── L_li2022_visium_inspection.ipynb
│   ├── external_validation_li2022.ipynb
│   ├── target_visibility_baselines.ipynb
├── 05_published_models/
│   ├── pretrained_sagefm.ipynb
│   ├── published_model_audit.ipynb
│   ├── published_model_fidelity_check.ipynb
│   ├── published_models_li2022.ipynb
│   ├── spackle_extension.ipynb
├── 06_robustness_biology/
│   ├── gene_level_biology.ipynb
│   ├── robustness_panels_graphs.ipynb
├── 07_noise_ceiling_leakage_depth_compute/
│   ├── compute_cost_profile.ipynb
│   ├── decoupled_nois_ceiling.ipynb
│   ├── depth_tracking_target_free_depth.ipynb
│   ├── larger_inputs_denoising.ipynb
│   ├── leakage_ablation.ipynb
│   ├── noise_ceiling_reframing.ipynb
│   ├── published_models_matched_preprocessing.ipynb
├── 08_prostate/
│   ├── prostate_generality.ipynb
│   ├── prostate_noise_ceiling.ipynb
├── 09_misty_cancerstformer/
│   ├── cancerstformer.ipynb
│   ├── misty_multiview.ipynb
├── 10_figures/
│   ├── make_figures_jbcb.ipynb
└── paper_results/              result tables, one folder per notebook (stageNN_...)
```

Run the notebooks in the order of the table below. Later notebooks read the output folders written by earlier
ones and stop with a clear message when a required folder is missing.

The markdown inside the notebooks, and the paper, refer to notebooks by their number (for example "notebook 29"
or "notebook 30a v1.1"). The **No.** column gives that number for each file.

| Run order | No. | File | Original file name | Hardware |
|---|---|---|---|---|
| 1 | 15 | `01_qc_preprocessing/histology_qc.ipynb` | `15_HEST_ccRCC_Histology_QC.ipynb` | CPU |
| 2 | 16 | `01_qc_preprocessing/leakage_safe_preprocessing.ipynb` | `16_HEST_ccRCC_Stage2_LeakageSafe_Preprocessing_(1).ipynb` | CPU |
| 3 | 17 | `01_qc_preprocessing/independent_leakage_audit_v2.ipynb` | `17_HEST_ccRCC_Stage2_Corrected_Independent_Audit_v2.ipynb` | CPU |
| 4 | 18 | `02_baselines_spatial_ridge/baseline_training.ipynb` | `18_HEST_ccRCC_Stage3_Baseline_Training.ipynb` | CPU (saved run); GPU optional for GCN/GAT |
| 5 | 19 | `02_baselines_spatial_ridge/corrected_training.ipynb` | `19_HEST_ccRCC_Stage3B_Corrected_Training.ipynb` | CPU or GPU |
| 6 | 20 | `02_baselines_spatial_ridge/strong_expression_baselines.ipynb` | `20_HEST_ccRCC_Stage4A_Strong_Expression_Baselines.ipynb` | CPU |
| 7 | 21 | `02_baselines_spatial_ridge/spatial_neighborhood_testing.ipynb` | `21_HEST_ccRCC_Stage4B_Spatial_Molecular_Neighborhood_Testing.ipynb` | CPU |
| 8 | 22 | `02_baselines_spatial_ridge/neighborhood_ridge.ipynb` | `22_HEST_ccRCC_Stage4B_v1_1_Neighborhood_Ridge.ipynb` | CPU |
| 9 | 23 | `02_baselines_spatial_ridge/linear_graph_ceiling.ipynb` | `23_HEST_ccRCC_Stage4D_Linear_Graph_Ceiling.ipynb` | CPU |
| 10 | 24 | `02_baselines_spatial_ridge/fair_gnn_retest.ipynb` | `24_HEST_ccRCC_Stage5_Fair_GNN_Retest.ipynb` | T4 GPU |
| 11 | 25 | `02_baselines_spatial_ridge/signal_ceiling.ipynb` | `25_HEST_ccRCC_Stage6A_Signal_Ceiling.ipynb` | CPU |
| 12 | 26 | `03_replication_controls/replication_preprocessing.ipynb` | `26_HEST_ccRCC_Stage7_Replication_Preprocessing.ipynb` | CPU |
| 13 | 27 | `03_replication_controls/replication_models.ipynb` | `27_HEST_ccRCC_Stage7_Replication_Models.ipynb` | T4 GPU (recommended) |
| 14 | 27b | `03_replication_controls/fair_network_comparison.ipynb` | `27b_HEST_ccRCC_Fair_Network_Comparison.ipynb` | T4 GPU |
| 15 | 27c | `03_replication_controls/slide_mean_depth_controls.ipynb` | `27c_HEST_ccRCC_SlideMean_Depth_Controls.ipynb` | CPU |
| 16 | 27d | `03_replication_controls/ring_calibration_diagnostics.ipynb` | `27d_HEST_ccRCC_Ring_Calibration_Diagnostics.ipynb` | CPU |
| 17 | 27e | `03_replication_controls/normalization_sensitivity.ipynb` | `notebooks/27e_HEST_ccRCC_Normalization_Sensitivity.ipynb` | CPU |
| 18 | 28 | `04_target_visibility_external/target_visibility_baselines.ipynb` | `28_HEST_ccRCC_Target_Visibility_Baselines.ipynb` | CPU |
| 19 | 28L | `04_target_visibility_external/L_li2022_visium_inspection.ipynb` | `28L_v1_1_Li2022_ccRCC_Visium_Inspection.ipynb` | CPU |
| 20 | 29 | `04_target_visibility_external/external_validation_li2022.ipynb` | `29_HEST_ccRCC_External_Validation_Li2022.ipynb` | CPU (High-RAM helps) |
| 21 | 30a | `05_published_models/published_model_fidelity_check.ipynb` | `30a_v1_1_Published_Model_Fidelity_Check.ipynb` | T4 GPU preferred, CPU works |
| 22 | 30 | `05_published_models/published_model_audit.ipynb` | `30_v1_1_HEST_ccRCC_Published_Model_Audit.ipynb` | T4 GPU |
| 23 | 30b | `05_published_models/published_models_li2022.ipynb` | `30b_HEST_ccRCC_Published_Models_Li2022.ipynb` | T4 GPU |
| 24 | 30c | `05_published_models/spackle_extension.ipynb` | `30c_HEST_ccRCC_SpaCKLE_Extension.ipynb` | T4 GPU |
| 25 | 30d | `05_published_models/pretrained_sagefm.ipynb` | `30d_v1_1_HEST_ccRCC_Pretrained_SAGEFM_ScaleFix.ipynb` | T4 GPU |
| 26 | 33 | `06_robustness_biology/robustness_panels_graphs.ipynb` | `33_HEST_ccRCC_Robustness_Panels_Graphs.ipynb` | CPU |
| 27 | 34 | `06_robustness_biology/gene_level_biology.ipynb` | `34_HEST_ccRCC_Gene_Level_Biology.ipynb` | CPU |
| 28 | 37 | `07_noise_ceiling_leakage_depth_compute/noise_ceiling_reframing.ipynb` | `notebooks/37_real_executed_from_uploaded_outputs.ipynb` | CPU (reads stored outputs) |
| 29 | 38 | `07_noise_ceiling_leakage_depth_compute/larger_inputs_denoising.ipynb` | `38_HEST_ccRCC_Larger_Inputs_Denoising.ipynb` | CPU |
| 30 | 39 | `07_noise_ceiling_leakage_depth_compute/decoupled_nois_ceiling.ipynb` | `39_HEST_ccRCC_Decoupled_Noise_Ceiling.ipynb` | CPU |
| 31 | 40 | `07_noise_ceiling_leakage_depth_compute/published_models_matched_preprocessing.ipynb` | `40_HEST_ccRCC_Published_Models_Matched_Preprocessing.ipynb` | T4 GPU |
| 32 | 41 | `07_noise_ceiling_leakage_depth_compute/leakage_ablation.ipynb` | `41_HEST_ccRCC_Leakage_Ablation.ipynb` | CPU; T4 GPU for the optional network tier |
| 33 | 42 | `07_noise_ceiling_leakage_depth_compute/depth_tracking_target_free_depth.ipynb` | `42_v1_1_HEST_ccRCC_Depth_Tracking_TargetFreeDepth.ipynb` | CPU |
| 34 | 44 | `07_noise_ceiling_leakage_depth_compute/compute_cost_profile.ipynb` | `44_Compute_Cost_Profile.ipynb` | T4 GPU (Ridge part on CPU) |
| 35 | 35 | `08_prostate/prostate_generality.ipynb` | `35_v1_2_Prostate_Kiviaho2024_Generality.ipynb` | CPU |
| 36 | 43 | `08_prostate/prostate_noise_ceiling.ipynb` | `43_Prostate_Kiviaho2024_Noise_Ceiling.ipynb` | CPU |
| 37 | 45 | `09_misty_cancerstformer/misty_multiview.ipynb` | `45_v1_1_HEST_ccRCC_MISTy_Multiview.ipynb` | CPU |
| 38 | 46 | `09_misty_cancerstformer/cancerstformer.ipynb` | `46_HEST_ccRCC_CancerSTFormer.ipynb` | T4 GPU |
| 39 | figures | `10_figures/make_figures_jbcb.ipynb` | `manuscript/jbcb/figure_export/JBCB_Make_Figures_v2.ipynb` | CPU |

Notebook versions: where a notebook had several versions, the one used for the paper is included
(for example 30 v1.1, 30a v1.1, 30d v1.1, 35 v1.2, 42 v1.1, 45 v1.1, 28L v1.1). Earlier versions are not included.

## Data

No data are redistributed here. All inputs are public:

| Data | Used in | Source |
|---|---|---|
| HEST-1k ccRCC Visium sections INT1–INT24 (expression `.h5ad`, H&E patches) | 15–27e, 28, 30–46 | HEST-1k (Jaume et al., NeurIPS Datasets and Benchmarks 2024), Hugging Face dataset `MahmoodLab/hest` |
| Original study and sample provenance for INT1–INT24 (Meylan et al., *Immunity* 2022) | 15, 16, 26 | GEO [GSE175540](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE175540) |
| Independent ccRCC Visium study (Li et al., *Cancer Cell* 2022) | 28L, 29, 30b, 30d, 41 | Mendeley Data, doi:[10.17632/g67bkbnhhg.1](https://doi.org/10.17632/g67bkbnhhg.1) |
| Prostate cancer Visium cohort (Kiviaho et al., *Nat. Commun.* 2024) | 35, 43 | GEO [GSE278936](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE278936) |

Notebooks 16, 19, 26, 28L and 35 download their inputs if they are missing (Hugging Face login needed for HEST).
The published-model notebooks use the authors' released code; the pretrained SAGE-FM (30a, 30d) and CancerSTFormer
(46) checkpoints must be downloaded from the authors' releases, and the notebooks say where to set their paths.

### Folder layout (`BASE_DIR`)

Every notebook builds its paths from one setting, `BASE_DIR`, defined in the "Data location" cell at the top.
The default is `/content/drive/MyDrive`, the Google Drive root used for the paper. To use another location,
set the environment variable `MASKAUDIT_BASE_DIR` before starting Jupyter, or edit that one line. Under `BASE_DIR`
the notebooks expect:

```
BASE_DIR/
├── CSE799B_HEST/raw/ccRCC_FFPE/        INT13–INT24 .h5ad (cohort 1, FFPE)
├── CSE799B_HEST/raw/ccRCC_INT1_12/     INT1–INT12 .h5ad (cohort 2, fresh frozen)
├── CSE799B_HEST/raw/ccRCC_patches/     HEST H&E patch files (notebook 19)
└── HEST_CCRCC_Validation/              all stage output folders (created by the notebooks)
    ├── External_Li2022/raw/            Li 2022 files (downloaded by 28L)
    └── External_Kiviaho2024/raw/       GSE278936 files (downloaded by 35)
```

Many notebooks from 22 onward also accept `HEST_ROOT` (the path of `HEST_CCRCC_Validation`) and a few
notebook-specific variables such as `S35_RAW_DIR`; these are documented in each notebook's configuration cell.

### Running outside Google Colab

The notebooks were written for Colab and call `google.colab.drive.mount`. From notebook 20 onward that call is
wrapped so the notebooks also run locally. In notebooks 15–19 (`histology_qc`, `leakage_safe_preprocessing`, `independent_leakage_audit_v2`,
`baseline_training`, `corrected_training`) and in `make_figures_jbcb`, skip or comment out the `drive.mount(...)` lines when you run them outside Colab.

## Hardware used

- **CPU notebooks:** Google Colab free tier, CPU runtime (2 cores, about 12.7 GB RAM).
- **GPU notebooks:** Google Colab, NVIDIA Tesla T4 runtime.
- **Software:** Python 3.13.18; package versions in `requirements.txt` (pinned where the runs recorded them).
- Notebook 37 fits no model; it was run outside Colab on the stored outputs of notebooks 25, 27 and 34, which is why
  its printed paths differ.

Run times, peak memory and parameter counts for the main models are measured in
`07_noise_ceiling_leakage_depth_compute/compute_cost_profile.ipynb` (notebook 44).

## Saved outputs

Notebooks 15–21 and 37 keep the printed outputs of the runs used for the paper. In the copies of notebooks
22–46 and the figures notebook included here, the outputs were not saved; their results are in `paper_results/`
and are reproduced by re-running the notebooks. Paths printed in saved outputs are shown as `<BASE_DIR>`.

## `paper_results/`

Small CSV and JSON result tables (plus a few PNG previews) copied from the notebooks' output folders, one folder
per notebook (for example `stage41_leakage_ablation/`). The figures notebook (`10_figures/make_figures_jbcb.ipynb`)
reads the original output folders under `HEST_CCRCC_Validation/` first and falls back to `paper_results/`, which it
expects at `HEST_CCRCC_Validation/paper_results` (set `GLBIO_RESULTS` to point elsewhere). Output folders of
notebooks 16, 23, 26, 27, 27b–27d, 29 and 30d are not included in `paper_results/`, so a full figure rebuild needs
those notebooks to have been run.

## Edits made for this release

The notebooks are the versions used for the paper. For the public copy, only the following were changed;
no analysis logic, protocol rule or result was changed.

- Removed the per-notebook "How to run" cells and the "send back" instructions (notes for the original
  working process). The "Reading" notes in those end sections are kept; the section is now titled "Output files".
- Removed notes saying a notebook had so far been tested only on synthetic stand-in data. Those notes were written
  before the real runs.
- Reworded approval notes to the date the protocol was fixed ("protocol fixed on 2026-12-07").
- Notebook 15: removed a helper cell that zipped the QC montages for download.
- Notebook 16: removed a cell that searched the whole Drive for `.h5ad` files and a duplicate file-finding cell.
- Notebook 19: removed a Drive-wide file search and a duplicate patch-finding cell; cleared the Hugging Face login output.
- Notebook 17: cleared a pip dependency-resolver message from the install cell output.
- Replaced "your model" with "spatial 2-hop Ridge" (the main model) in markdown and in purely printed messages, and
  reworded three printed working-process messages (notebooks 27c, 41, 43). Where "your model" is a label stored in
  result tables or used to look rows up (for example `model='your model (19 slides)'` in 30b/30d, the verdict strings
  in 30–46), it was left unchanged so the code still matches the saved results in `paper_results/`.
- Replaced hard-coded `/content/drive/MyDrive/...` paths with `BASE_DIR` (one added cell per notebook).

## Installation

```bash
pip install -r requirements.txt
```

## Citation

If you use these notebooks, please cite the paper and the archived release (DOI above), and the data sources listed in the Data section.


