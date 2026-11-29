
# CARDIAC CARE: TFL-Based rPPG and HRV Estimation

## Project Overview

CARDIAC CARE is a project focused on estimating physiological parameters, particularly heart rate (HR) and heart rate variability (HRV), from facial video recordings using remote photoplethysmography (rPPG).

This implementation is based on the research paper:

**Time-Frequency Learning Framework for rPPG Signal Estimation Using Scalogram-Based Feature Map of Facial Video Data**

The project explores the use of facial video signals, time-frequency scalogram representations and deep learning for contactless physiological monitoring.

## Project Objective

To implement and evaluate a time-frequency learning framework that processes facial video data, estimates rPPG waveforms and derives HR and HRV parameters.

## Methodology

The proposed pipeline consists of the following stages:

1. Facial video acquisition
2. Facial landmark detection using MediaPipe Face Mesh
3. Facial skin-region extraction using convex hull
4. RGB signal extraction through spatial pooling
5. Signal interpolation to 256 Hz
6. Continuous Wavelet Transform (CWT) using Gauss-2 wavelet
7. Scalogram generation and normalization
8. TFL-based CNN model implementation
9. rPPG waveform estimation
10. HR and HRV parameter estimation
11. Performance evaluation against reference signals

## Datasets

The project uses the following datasets:

- UBFC Dataset 1
- UBFC Dataset 2
- In-house exercise dataset

The in-house dataset contains synchronized facial video and Polar H10 ECG recordings from four subjects performing two exercises each.

No additional datasets are planned for this implementation.

## Project Structure

```text
CARDIAC-CARE-TFL/
│
├── notebooks/
│   ├── person1_video_preprocessing.ipynb
│   ├── person2_scalogram_processing.ipynb
│   ├── person3_tfl_model.ipynb
│   └── master_pipeline.ipynb
│
├── src/
│   ├── video_processing/
│   ├── signal_processing/
│   ├── model/
│   └── evaluation/
│
├── configs/
├── results/
├── docs/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Team Responsibilities

| Member | Responsibility |
|---|---|
| Person 1 | Video preprocessing and RGB signal extraction |
| Person 2 | Signal processing and scalogram generation |
| Person 3 | TFL architecture, model training and evaluation |

## Development Environment

- Python
- Google Colab
- PyTorch
- OpenCV
- MediaPipe
- NumPy
- SciPy
- PyWavelets
- Matplotlib

## Repository Workflow

- GitHub is used for source-code management and version control.
- Each team member works on an individual branch.
- Google Colab is used for code development and execution.
- Google Drive is used for datasets and large generated outputs.
- Reviewed code is merged into the main branch.

## Important Note

The TFL model is designed to estimate an rPPG waveform. UBFC reference PPG signals will be used for supervised training and evaluation.

Polar H10 provides ECG recordings. ECG-derived reference measurements will be kept distinct from PPG waveform targets during in-house evaluation.

## Project Status

Implementation and experimental validation are in progress.
