# Intelligent Lip Detection and Movement Analysis

This repository contains an early research prototype for detecting faces and lip landmarks in video, exploring mouth movement, and assessing whether simple 2D face alignment changes image-plane measurements. The work is currently notebook-based; it is **not** a trained lip-detection, lip-segmentation, or lip-reading system.

## Current progress

- Environment setup and import checks are documented in `notebooks/00_environment_test.ipynb`.
- Dataset download and inspection steps are in `notebooks/01_download_dataset.ipynb` and `notebooks/02_inspect_dataset.ipynb`.
- Face/lip landmark extraction, mouth-movement experiments, face-reference/alignment experiments, and batch processing are in notebooks `03` through `10`.
- The saved pilot results show MediaPipe Face Mesh working on GRID and Lombard front-view samples. It did not detect faces in the tested Lombard side-view samples.
- There is no trained model, pixel-level lip segmentation, ground-truth landmark evaluation, or reusable production pipeline yet.

See [PROJECT_ANALYSIS.md](PROJECT_ANALYSIS.md) for the detailed notebook-by-notebook review, current result figures, limitations, and recommended next steps.

## Datasets and existing files

The local, ignored `data/` directory currently contains:

- GRID speakers 01–03: 1,000 videos per speaker (3,000 total).
- Lombard GRID front view: 5,390 videos.
- Lombard GRID side view: 5,390 videos.

The dataset files are not tracked by Git. **Do not rerun notebook 01 just to continue working** when these files are already present; its downloads can take a long time. The notebook checks for existing archives, but if you are unsure whether a download is complete, inspect the archive and extracted-video counts before deleting or redownloading anything.

The saved `results/dataset_inspection/video_information.csv` is an earlier 1,000-video GRID Speaker 01 report. Notebook 02 currently performs counts and sample readability checks; it does not regenerate that full CSV for the current GRID and Lombard inventory.

## Setup

Use the project `.venv` as the Jupyter kernel. From the repository root in PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --user --name intelligent-lip-detection --display-name "Intelligent Lip Detection (.venv)"
```

The requirements file pins the CPU PyTorch wheels used by the project and includes the PyTorch CPU wheel index. If `.venv` already works, do not recreate it unnecessarily.

## Notebook order

1. `00_environment_test.ipynb` — optional environment/import verification.
2. `01_download_dataset.ipynb` — run only when a required dataset/archive is missing or you intentionally need to download it.
3. `02_inspect_dataset.ipynb` — inspect dataset counts and a small sample of videos.
4. `03_face_and_lip_landmark_detection.ipynb` — single-video face/lip landmark baseline.
5. `04_lip_tracking_and_movement_analysis.ipynb` and `05_advanced_lip_movement_analysis.ipynb` — exploratory temporal measurements on a very small sample.
6. `06_face_reference.ipynb`, `07_head_movement_analysis.ipynb`, and `08_evaluate_head_alignment_and_mouth_measurements.ipynb` — reference-point and 2D alignment experiments.
7. `09_batch_face_and_lip_landmark_detection.ipynb` — small pilot using the first lexically sorted clips, not a representative sample.
8. `10_balanced_video_selection_and_landmark_detection.ipynb` — selects up to five lexically sorted clips per speaker and processes them. It is balanced by speaker within each dataset, not by dataset.

Run notebooks from the repository so paths resolve consistently. The two dataset notebooks are intentionally not required to rerun when the existing local files are complete.

## Important limitations

- MediaPipe Face Mesh landmarks are not pixel-level lip masks or segmentation labels.
- The side-view pilot had no face detections; side-view analysis is not supported by the current baseline.
- Movement labels are relative, per-video exploratory labels, not phoneme or speech annotations.
- The first batch pilot is small and not speaker-balanced. The later pilot is speaker-balanced within each dataset, but takes the first sorted filenames and uses very different dataset sample counts.
- The mouth opening-to-width ratio is invariant to a uniform-scale 2D similarity transform when both measurements use the same transformed landmarks. Its unchanged value after alignment is therefore not evidence that alignment improved measurement accuracy.
- The saved CSVs are historical outputs. The detection cells in notebooks 09 and 10 were updated to reset MediaPipe tracking for each video; rerun those cells when you are ready to refresh their metrics. No download or full detection run was performed as part of this audit.

## Repository layout

- `notebooks/` — setup, data inspection, and experiments.
- `src/` — package structure only; reusable processing modules have not yet been implemented.
- `data/` — local datasets (ignored by Git).
- `results/` — tracked exploratory outputs and CSVs.
- `models/`, `report/` — reserved directories; no trained model or final report is present.
