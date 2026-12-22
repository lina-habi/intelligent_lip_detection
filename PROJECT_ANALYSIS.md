# Intelligent Lip Detection - Project Analysis and Progress Report

**Repository:** `lina-habi/intelligent_lip_detection`  
**Branch:** `main`  
**Report date:** 2026-12-21  

## 1. Executive Summary

This repository is an early-stage computer vision and deep-learning project intended to detect faces and lips in videos, track lip landmarks, segment the lip region, and analyze mouth movement over time.

So far, the project has:

- established a Python/Jupyter development environment;
- created the intended source-package structure;
- defined and pinned the main image-processing dependencies;
- downloaded and extracted 1,000 videos from the GRID corpus for Speaker 1;
- verified the downloaded videos with OpenCV;
- generated a CSV containing metadata for all 1,000 videos;
- performed basic resolution, FPS, frame-count, and duration analysis;
- documented the project objective and planned workflow in `README.md`.

The project has not yet reached a complete implementation. At the current HEAD, there is no implemented face detection, lip landmark extraction, segmentation, tracking, movement analysis, model training, or evaluation pipeline in the `src/` package.

The commit history indicates that a notebook named `03_face_and_lip_detection.ipynb` was created and then deleted. The notebook's blob is not available in the current local object database, so its exact implementation cannot be recovered or verified from the repository state available for this report.

## 2. Project Goal

The README describes the system as an intelligent lip detection and movement analysis system using deep learning.

The intended pipeline is:

```text
Video input
  -> Face detection
  -> Lip detection
  -> Lip segmentation
  -> Lip-movement analysis
  -> Results
```

The long-term objectives are to:

1. detect faces in video sequences;
2. locate the lip region;
3. extract and track lip landmarks;
4. segment lips;
5. analyze lip movement over time;
6. evaluate the proposed methods.

## 3. Repository Structure

### 3.1 Tracked Project Files

```text
.gitignore
README.md
requirements.txt
notebooks/
  00_environment_test.ipynb
  01_download_dataset.ipynb
  02_dataset_inspection.ipynb
results/
  dataset_inspection/
    video_information.csv
src/
  __init__.py
  analysis/
    __init__.py
  detection/
    __init__.py
  segmentation/
    __init__.py
  tracking/
    __init__.py
  utils/
    __init__.py
```

### 3.2 Directory Roles

- `src/detection/`: intended for face and lip detection code.
- `src/segmentation/`: intended for lip-region segmentation.
- `src/tracking/`: intended for temporal tracking across frames.
- `src/analysis/`: intended for movement metrics and time-series analysis.
- `src/utils/`: intended for shared helper functions.
- `notebooks/`: experiments and step-by-step setup/inspection work.
- `results/dataset_inspection/`: generated dataset metadata.
- `data/`: datasets and private video files are excluded through `.gitignore`.
- `models/`: described in the README but not currently present as a tracked directory.
- `report/`: described in the README but not currently present.

### 3.3 Ignored Data and Artifacts

The `.gitignore` is designed to exclude:

- `.venv/` and `venv/`;
- Python caches and compiled files;
- Jupyter checkpoints;
- VS Code configuration;
- dataset and processed-video directories;
- `.mp4`, `.avi`, and `.mov` video files;
- model weight formats `.pth`, `.pt`, and `.onnx`;
- temporary results.

The repository therefore does not contain the GRID videos themselves or a committed virtual environment. The local dataset remains under `data/datasets/GRID/speaker_01/raw_videos/`.

## 4. Environment and Dependencies

The environment notebook reports:

- Python: `3.11.9`, 64-bit;
- kernel executable: `.venv/Scripts/python.exe`;
- OpenCV: `4.11.0`;
- MediaPipe: `0.10.21`;
- NumPy: `1.26.4`;
- Matplotlib: `3.9.2`;
- Pandas: `2.2.3`;
- PyTorch: `2.15.0+cpu`;
- Torchvision: `0.29.2+cpu`;
- scikit-learn: `1.9.1`;
- CUDA: unavailable.

The pinned and declared dependencies are:

- NumPy `1.26.4`;
- OpenCV Contrib `4.11.0.86`;
- MediaPipe `0.10.21`;
- Matplotlib `3.9.2`;
- Pandas `2.2.3`;
- scikit-learn;
- Jupyter;
- `ipykernel`;
- `huggingface_hub >= 0.26.0`.

The environment notebook successfully imported all required libraries and ran a basic PyTorch tensor operation. Both environment-test notebook cells confirmed:

```text
All libraries imported successfully!
```

and:

```text
Everything is working!
```

The observed PyTorch build is CPU-only, and CUDA was reported as unavailable.

## 5. Dataset Work

### 5.1 GRID Corpus

The project downloaded Speaker 1 of the GRID corpus from:

```text
https://spandh.dcs.shef.ac.uk/gridcorpus/s1/video/s1.mpg_vcd.zip
```

The download notebook:

1. locates the project root using `Path.cwd().parent`;
2. creates `data/datasets/GRID/speaker_01/downloads`;
3. creates `data/datasets/GRID/speaker_01/raw_videos`;
4. downloads the archive in streaming chunks;
5. skips the download if the ZIP file already exists;
6. extracts the archive;
7. searches for supported video extensions.

The notebook verified 1,000 `.mpg` videos in the extracted dataset. A frame from `bbaf2n.mpg` was successfully decoded.

### 5.2 First-Frame Verification

For the first inspected video:

- width: `360` pixels;
- height: `288` pixels;
- FPS: `25`;
- frame count: `75`;
- duration: `3.0` seconds.

The decoded frame was displayed using Matplotlib and OpenCV with BGR-to-RGB conversion.

### 5.3 Dataset Metadata

The dataset-inspection notebook opened every discovered `.mpg` file and created a pandas DataFrame with:

- `filename`;
- `width`;
- `height`;
- `fps`;
- `frames`;
- `duration_seconds`.

The metadata was saved to [video_information.csv](results/dataset_inspection/video_information.csv).

Verified metadata:

| Metric | Result |
|---|---|
| Total videos | 1,000 |
| Readable videos | 1,000 |
| Resolution | 360 x 288 for all videos |
| FPS | 25.0 for all videos |
| Mean frame count | 74.995 |
| Minimum frame count | 74 |
| Maximum frame count | 75 |
| Mean duration | 2.9998 seconds |
| Minimum duration | 2.96 seconds |
| Maximum duration | 3.0 seconds |

The duration distribution was visualized with a Matplotlib histogram.

## 6. Git and Development History

| Date | Commit | Work recorded |
|---|---|---|
| 2026-11-26 01:00 | `c116d40` | Initial repository commit containing initial README and `.gitignore` |
| 2026-11-26 01:25 | `23e364b` | Added the dependency manifest and refined project setup files |
| 2026-11-26 02:27 | `cbc9882` | Created the virtual environment workflow, environment notebook, and package directories |
| 2026-11-26 02:47 | `d86e445` | Expanded environment validation and library checks |
| 2026-11-26 23:13 | `f1110b0` | Added dataset download and inspection notebooks, dataset metadata, and a face/lip notebook |
| 2026-12-21 15:37 | `0c0649c` | Deleted `03_face_and_lip_detection.ipynb` |

The repository is currently on `main` and is clean: no uncommitted source changes were reported during this analysis.

### Deleted Lip Detection Notebook

The commit `f1110b0` explicitly added:

- `notebooks/01_download_dataset.ipynb`;
- `notebooks/02_dataset_inspection.ipynb`;
- `notebooks/03_face_and_lip_detection.ipynb`;
- `results/dataset_inspection/video_information.csv`.

The follow-up commit `0c0649c` deleted the third notebook. Its exact commit-tree object is unavailable in the local repository database, so this report does not claim to know any model architecture or detection code that may have been in it.

## 7. Current Implementation Status

### 7.1 Completed

- project identity and objectives;
- basic package structure;
- dependencies and virtual environment setup;
- library import validation;
- CPU PyTorch smoke test;
- GRID archive download automation;
- archive extraction;
- dataset video discovery;
- frame decoding;
- metadata extraction;
- CSV export;
- basic duration visualization.

### 7.2 Not Implemented in the Current Repository

The current `src/` package contains only empty `__init__.py` files. No tracked `.py` implementation is present for:

- face detection;
- MediaPipe face or lip landmark extraction;
- landmark normalization;
- lip-region cropping;
- lip segmentation;
- inter-frame tracking;
- mouth-aspect or contour-distance calculation;
- optical-flow movement estimation;
- sequence dataset preparation;
- PyTorch model definition;
- model training;
- model inference;
- evaluation metrics;
- experiment configuration;
- reusable CLI or application entry point.

No model weights, training datasets, test suite, evaluation outputs, or model checkpoints are currently tracked.

### 7.3 Readiness Assessment

| Area | Status |
|---|---|
| Project documentation | Basic, but placeholders remain |
| Environment setup | Complete for initial experimentation |
| Dataset acquisition | Complete for GRID Speaker 1 |
| Dataset inspection | Complete at a basic metadata level |
| Face/lip detection | Not implemented in current tracked state |
| Segmentation | No implementation |
| Temporal tracking | No implementation |
| Movement analysis | No implementation |
| Deep-learning training | Not started in tracked code |
| Evaluation | Not started |
| Reproducible source pipeline | Not present |
| Automated tests | Not present |

## 8. Technical Risks and Gaps

1. **No reusable source code**

   The workflows are notebook-only. Re-running a notebook from an arbitrary working directory may depend on the notebook server location.

2. **Unsafe assumptions about dataset structure**

   The notebooks use `Path.cwd().parent` to locate the project. This requires the Jupyter kernel working directory to be `notebooks/`; it is implicit rather than centrally configured.

3. **No environment lock beyond manual requirements**

   `requirements.txt` does not pin `requests`, `huggingface_hub`, or `jupyter` subdependencies, and no fully resolved lock file is present.

4. **CPU-only PyTorch**

   Training or high-volume processing may be slow on this environment. No GPU was detected.

5. **Notebook output is not sufficient validation**

   The environment notebook confirms imports, but no tests verify face detection, correct file discovery, frame processing, output schemas, or movement calculations.

6. **No dataset split**

   No train, validation, or test split is defined.

7. **No labels or transcripts integration**

   Speaker 1 was downloaded as a video set, but no alignment to GRID labels or metadata is currently implemented.

8. **No data-quality report**

   The notebook verifies readability of all 1,000 videos but does not yet measure corrupt frames, scene diversity, face visibility, or landmark confidence.

9. **Missing project team and report details**

   `README.md` contains team placeholders and no names or role assignments.

10. **Deleted implementation**

   Because the face/lip notebook is absent and its blob is unavailable locally, prior work cannot be audited or rerun.

## 9. Recommended Next Steps

### Phase 1: Stabilize the Dataset Pipeline

- move notebook logic into reusable modules under `src/`;
- centralize project paths in a configuration helper;
- validate the dataset layout and required files;
- inspect the 1,000 decoded frames for readability and consistent face presence;
- record checksums and dataset provenance;
- add downloader recovery and partial-download handling;
- integrate GRID annotations or sentence metadata if they are needed for supervised learning.

### Phase 2: Implement Face and Lip Detection

- choose and document one implementation baseline;
- define the face/lip landmark coordinate schema;
- implement a MediaPipe inference module;
- crop and normalize lip regions;
- handle missing faces or low-confidence detections;
- save an annotated sample frame for visual verification;
- add unit tests for frame conversion and landmark parsing.

### Phase 3: Add Tracking and Movement Analysis

- track detections across adjacent frames;
- reject unstable or implausible landmark sequences;
- implement and document at least one lip-movement metric;
- visualize landmark trajectories and feature time series;
- evaluate temporal behavior against a held-out subset.

### Phase 4: Add Deep-Learning Capabilities

- decide whether the task is segmentation, landmark prediction, or lip-reading/movement classification;
- build a labeled dataset and explicit train/validation/test split;
- define the model and preprocessing pipeline;
- add deterministic training configuration;
- record metrics and confusion/error analysis;
- save versioned model checkpoints.

### Phase 5: Reproducibility and Delivery

- add a test suite;
- add package entry points or scripts;
- add a complete setup guide;
- add model-card-style documentation;
- generate final figures and evaluation reports;
- complete README team and project status sections.

## 10. Suggested Project Workflow

```text
Configuration
  -> Dataset discovery and validation
  -> Frame extraction
  -> Face detection
  -> Lip landmark extraction
  -> Lip-region normalization
  -> Temporal tracking
  -> Feature extraction or segmentation
  -> Training / evaluation
  -> Metrics and visual reports
```

## 11. Deliverable Interpretation

At this point, the repository represents a **dataset-preparation and environment-validation milestone**, not yet a finished lip-detection or lip-movement-analysis system.

The strongest verified accomplishments are the successful setup of the Python environment and the reproducible acquisition and metadata inspection of 1,000 GRID Speaker 1 videos. The main missing milestone is implementation of the core visual pipeline and a measurable evaluation stage.
