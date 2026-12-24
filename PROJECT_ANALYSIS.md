# Project Analysis and Audit

**Repository:** `lina-habi/intelligent_lip_detection`
**Branch / audited revision:** `main` / `6e6672d`
**Audit date:** 2026-12-24

## Executive summary

The project has advanced beyond environment setup and dataset preparation. It now contains notebook experiments for face/lip landmark detection, temporal mouth measurements, face references, 2D alignment, and batch processing. Saved outputs show a promising baseline on frontal GRID and Lombard clips, but this is still an exploratory notebook project—not a completed or validated lip-detection system.

The current work does **not** include pixel-level lip segmentation, a trained model, ground-truth landmark evaluation, or an implemented application in `src/`. Face Mesh landmarks and rectangular mouth crops are useful intermediate signals, but they are not segmentation masks. Side-view face detection failed on all the samples tested so far.

This audit did not download, delete, or re-extract any dataset, nor did it run the large detection batches. The first two notebooks' code was left unchanged. Their saved outputs (and those in other notebooks) had machine-specific project-root paths replaced with `<project-root>`. The main portability issue in tracked result CSVs was fixed, the selection inventories now identify the selected clips, and the two batch notebooks now create a fresh MediaPipe Face Mesh tracker for each video. Because those detection cells were not rerun, their old metrics remain historical and must be refreshed before treating them as results of the corrected code.

## What is in the repository

### Notebooks

| Notebook | Purpose and audit findings |
|---|---|
| `00_environment_test.ipynb` | Imports the project dependencies and runs a small PyTorch CPU check. The project `.venv` previously passed these checks after repair. |
| `01_download_dataset.ipynb` | Downloads/extracts GRID and Lombard data. Current GRID selection is speakers 01–03. Do not rerun merely to continue; the existing local datasets are present. |
| `02_inspect_dataset.ipynb` | Counts datasets and checks a small sample (10 sorted clips per group). Its saved `video_information.csv` is still an older report for GRID Speaker 01 only. |
| `03_face_and_lip_landmark_detection.ipynb` | Single-video MediaPipe Face Mesh baseline and mouth/lip landmark visualization. This is landmark extraction, not pixel-level lip segmentation. |
| `04_lip_tracking_and_movement_analysis.ipynb` | Exploratory temporal mouth measurements and relative movement states on a very small sample. |
| `05_advanced_lip_movement_analysis.ipynb` | Further feature and movement experiments; the evidence remains limited to the small sample. |
| `06_face_reference.ipynb` | Tests face-reference landmarks on frontal and side-view examples. The tested side-view clips had no face detections. |
| `07_head_movement_analysis.ipynb` | Measures image-plane movement and compares an alignment-based result on two clips. The change is not consistent across the two clips. |
| `08_evaluate_head_alignment_and_mouth_measurements.ipynb` | Compares mouth measurements before/after 2D alignment. Its conclusion now explains that the opening-to-width ratio is invariant to uniform-scale similarity transforms and is not an accuracy metric. |
| `09_batch_face_and_lip_landmark_detection.ipynb` | Small pilot: first 20 lexically sorted clips from each of GRID and Lombard front view. It is not representative or speaker-balanced. The processing cell now resets Face Mesh for each video and writes relative paths. |
| `10_balanced_video_selection_and_landmark_detection.ipynb` | Selects up to five lexically sorted clips per speaker and runs landmark extraction. It is balanced within each dataset by speaker, not by dataset. The processing cell now resets Face Mesh per video; the selection CSV includes each clip path. |
| `11_download_and_inspect_celebamask_hq.ipynb` | Downloads and inspects a 3.15 GB CelebAMask-HQ mirror. Saved outputs show 30,000 images, 29,870 upper-lip masks, 29,896 lower-lip masks, and 29,836 complete pairs. The notebook now matches zero-padded image IDs, reports missing masks, checks ZIP paths before extraction, and skips complete extracted files. |
| `12_prepare_grid_lombard_test_samples.ipynb` | Uses Notebook 10's saved selection and landmarks to create 36 crops from 12 videos and 6 speakers (18 crops per dataset). The crops are unlabeled, so they support visual or inference checks but cannot measure segmentation accuracy. The notebook now preserves old sample images and reports skipped videos/frames. |

### Source, data, and outputs

- `src/` contains package `__init__.py` files only; reusable processing modules have not yet been implemented.
- `data/` is local and ignored by Git. Dataset videos and virtual-environment files are not tracked.
- `results/` contains tracked experiment outputs and CSVs. These are exploratory artifacts, not a held-out evaluation.
- There is no trained model or checkpoint in the repository.
- `README.md` now describes the actual current status, notebook order, and major limitations.

## Dataset state and inspection

The local dataset inventory observed during the audit:

| Dataset | Local files | Notes |
|---|---:|---|
| GRID speakers 01–03 | 3,000 `.mpg` videos | 1,000 per speaker |
| Lombard GRID front | 5,390 `.mov` videos | The downloaded archive contains 5,390, ten fewer than the 5,400 figure published on the dataset page. |
| Lombard GRID side | 5,390 `.mov` videos | Same archive-count discrepancy; extraction count matches the archive. |
| CelebAMask-HQ | 30,000 `.jpg` images; 372,767 `.png` masks | Saved inspection found 29,836 image IDs with both upper- and lower-lip masks; 130 images lack an upper-lip mask and 104 lack a lower-lip mask. |

Notebook 02 checked 10 sorted sample videos per group (30 total); all sampled videos decoded. Example metadata from saved outputs:

| Sample group | Resolution | FPS | Sample frame count |
|---|---:|---:|---:|
| GRID | 360 × 288 | 25 | 75 |
| Lombard front | 720 × 480 | 24.08 | 60 |
| Lombard side | 864 × 480 | 24 | 61 |

`results/dataset_inspection/video_information.csv` contains 1,000 rows from an earlier GRID Speaker 01 inspection. It is **not** a fresh complete inventory for the current 3,000 GRID and 10,780 Lombard files. Notebook 02 currently does not regenerate that full CSV. This audit intentionally did not run a full metadata scan or alter the first two notebooks' code.

### Running the dataset notebook safely

1. Keep the existing `data/` directory and downloaded archives/videos. Do not delete anything just because the notebooks are being reviewed.
2. Select the project's `.venv` kernel.
3. Run notebook 00 if you want to confirm imports.
4. Run notebook 01 only if a required archive/dataset is actually missing or incomplete. It is not a prerequisite for running notebooks that use the existing files.
5. Run notebook 02 to perform its small count/sample checks; it does not need to redownload the data.

The notebooks locate the project root from either the repository folder or its `notebooks/` subfolder. The dataset code was not changed in this audit.

## Saved experiment results

### Face and lip landmarks

- Saved baseline samples show face/landmark detections on GRID and Lombard front-view clips.
- The tested Lombard side-view clips produced **0 detections across 61 frames** in the inspected example, and the side-view examples in the face-reference notebook also failed. Do not interpret the current method as side-view capable.
- Landmark coordinates and rectangular mouth crops do not provide pixel-accurate lip boundaries or segmentation labels.

### Temporal movement

- Notebooks 04 and 05 analyze only two example videos: one GRID clip and one Lombard front clip (135 detected frames in total).
- Mouth-state labels are derived from relative per-video measurements/quantiles. They are exploratory labels, not speech, phoneme, or word annotations.

### Head movement and alignment

- In notebook 07, average lip-center step changed from `0.001405` to `0.001118` for the GRID example (about 20.5% lower), but from `0.001628` to `0.002067` for the Lombard-front example (about 27.0% higher). This is mixed evidence from only two clips, not proof that alignment consistently reduces movement.
- In notebook 08, the saved mouth opening-to-width ratios are effectively unchanged by alignment: approximately `0.061354` for GRID and `0.155747` for Lombard front. This is expected when a uniform-scale similarity transform is applied to both measurements; it does not demonstrate improved accuracy.
- The recorded alignment errors (about `0.00378` and `0.00481`) measure fit to the selected reference points, not correctness against ground-truth landmarks or pose.

### Batch results

| Saved run | Selected clips | Saved landmark frames | What the outputs show |
|---|---:|---:|---|
| Notebook 09 pilot | 40 (20 GRID, 20 Lombard front) | 2,828 | 39 clips at 100% detection and one at 98.33%; first sorted clips, not a representative speaker sample. |
| Notebook 10 v2 | 285 (15 GRID, 270 Lombard front) | 17,950 | Saved detection summary reports 100% for these selected frames; GRID includes 3 speakers and Lombard front 54 speakers. |

The v2 run is speaker-balanced within each dataset (up to five clips per speaker), but the dataset totals are very unequal (15 versus 270 clips), and the first sorted filenames are selected rather than a randomized or utterance-stratified sample. A 100% detector rate is not a measure of landmark accuracy or generalization.

The CSVs now store project-relative paths and can be reopened on another checkout with the same data layout. Missing video identity was reconstructed in the v1/v2 selection CSVs from the existing detection summaries; no inference was rerun for this repair. The references were checked against the local files: all 22,543 video-path references in the migrated output tables resolve.

### CelebAMask-HQ and video crops

The saved Notebook 11 run found 30,000 face images, 372,767 annotation masks, 29,870 upper-lip masks, and 29,896 lower-lip masks. Matching image IDs after zero-padding showed 29,836 complete lip-mask pairs. This is the usable paired-image count from the saved local dataset; an image without either mask is not a complete segmentation example.

Notebook 12's saved manifest contains 36 existing crops: 18 from GRID and 18 from Lombard Front, sampled from 3 speakers and 6 videos per dataset. Crop sizes vary from 61–257 pixels wide and 37–214 pixels high. These crops have no ground-truth lip masks. They can be used to inspect model predictions, but not to calculate accuracy or to claim a held-out test result. The sample uses the first sorted speakers and clips, so it is not representative. A future training pipeline should apply matching crop and resize steps to training images, their masks, and video model inputs.

## Environment and dependencies

The earlier environment repair used the project's `.venv`. The verified environment included Python 3.11.9, CPU-only PyTorch, OpenCV, MediaPipe, NumPy, Pandas, Matplotlib, and scikit-learn. The environment notebook's import and CPU smoke checks passed, and `pip check` reported no broken requirements at that time. CUDA was unavailable.

`requirements.txt` now lists the direct notebook dependencies, pins the versions already observed in the working environment, and uses the PyTorch CPU wheel index for the CPU-only `torch` and `torchvision` packages. To install into the project environment:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

The manifest change itself was not installed or tested as a fresh environment during this audit; the existing environment was used for the earlier checks.

## Corrections made in this audit

1. **Portable saved paths:** converted absolute local paths in the three tracked landmark tables to paths relative to the repository. Added paths to the batch detection summary and rebuilt the balanced selection inventories with dataset, speaker, filename, and relative path.
2. **Per-video tracking state:** notebooks 09 and 10 now create and close a `FaceMesh` instance for each clip instead of sharing tracking state across unrelated videos. Capture handles are also released if frame processing raises.
3. **Dataset discovery:** notebook 09 now identifies GRID using the exact top-level dataset folder. Its prior substring check also counted Lombard GRID as GRID (13,780 instead of 3,000); the saved discovery and later outputs were cleared to avoid presenting the incorrect count.
4. **Sampling documentation:** clarified that notebook 09 is a first-sorted-clips pilot and notebook 10 is speaker-balanced within, but not between, datasets.
5. **Alignment interpretation:** corrected notebook 08's explanation of ratio invariance and reference-fit error.
6. **Machine-specific output paths:** replaced the local project-root string in saved notebook outputs with `<project-root>`. Notebook 01/02 source code and execution were not changed.
7. **Project guide and dependencies:** replaced the README template and declared the direct notebook dependencies in `requirements.txt`.
8. **New dataset and sample notebooks:** corrected Notebook 11's heading and mask-pair accounting, made ZIP download/extraction safer to rerun, and clarified that Notebook 12 creates unlabeled visual/inference samples rather than an accuracy test set. Removed the code that deleted existing sample PNG files.

The changed detection cells in notebooks 09 and 10 have their old downstream cell outputs cleared so they are not presented as output from the new code. Existing result CSVs were retained; their metrics are still from the earlier execution and have not yet been regenerated with per-video trackers.

## Remaining gaps and recommended next work

1. **Refresh batch outputs when ready.** Rerun the detection and save cells in notebooks 09 and 10 to regenerate metrics with a separate tracker per video. This processes the selected clips and can take time; it was deliberately not run during this audit.
2. **Make a small validation protocol.** Choose a manageable, representative sample across speakers, dataset types, and frontal/side views. Record failures and inspect annotated frames; do not rely only on detection percentages.
3. **Add ground truth before claiming accuracy.** Define the target (landmarks, masks, or movement classes), annotate or obtain appropriate labels, and use speaker-separated train/validation/test splits.
4. **Decide the modeling task.** The current repository does not yet implement a trained model. Specify whether the eventual goal is lip segmentation, landmark prediction, or movement classification before designing training.
5. **Build reusable code and tests later.** Once the notebook workflow stabilizes, move shared processing into `src/` and add focused tests for path discovery, missing frames/faces, coordinate conversion, and output schemas.
6. **Refresh dataset metadata if needed.** The saved 1,000-row metadata CSV is stale relative to the current dataset inventory; a full scan should be a deliberate separate run.

There is no need to rerun dataset downloads to address the current code/documentation issues. No files were removed from `data/`, no download or full detection batch was run during this follow-up, no model was added, and Git history was not rewritten. Existing Notebook 11/12 saved outputs and the sample manifest remain from their earlier successful runs; rerun the edited cells when ready to refresh their displayed summary and skip counts.
