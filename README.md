# ECG-Signal-Denoising-SVD

## Overview

This project implements an ECG (Electrocardiogram) signal denoising system using Singular Value Decomposition (SVD). It explores matrix-based signal processing techniques to remove different types of noise from ECG signals while preserving the important characteristics of the original signal.

The implementation uses the MIT-BIH Arrhythmia Database and compares two denoising approaches:

- **SVD with Optimal Hard Thresholding (OHT)**
- **Tikhonov Regularization**

The project evaluates the reconstructed signals using Signal-to-Noise Ratio (SNR), Mean Squared Error (MSE), and frequency-domain analysis.

## Objectives

- Load and visualize real-world ECG signals.
- Introduce synthetic noise to simulate noisy ECG recordings.
- Construct a Hankel matrix representation of the noisy signal.
- Apply Singular Value Decomposition to separate dominant signal components from noise.
- Determine the optimal rank using Optimal Hard Thresholding.
- Implement Tikhonov regularization for singular value filtering.
- Reconstruct denoised ECG signals.
- Compare denoising performance using quantitative metrics and visualizations.

## Dataset

**MIT-BIH Arrhythmia Database**

The project uses Record 100 from the MIT-BIH Arrhythmia Database.

The ECG signal is loaded using the `wfdb` Python library. The first signal channel is selected, and a 10-second segment is used for processing.

Dataset: https://physionet.org/content/mitdb/1.0.0/

## Methodology

### 1. ECG Signal Acquisition

The original ECG signal is loaded using WFDB and visualized in the time domain.

### 2. Noise Generation

Three types of synthetic noise are introduced:

- **Power Line Interference (PLI):** 50 Hz sinusoidal noise.
- **Baseline Wander:** Low-frequency sinusoidal noise at 0.3 Hz.
- **Gaussian Noise:** Random noise following a Gaussian distribution.

The noisy signal is obtained by adding these noise components to the original ECG signal.

### 3. Hankel Matrix Construction

The noisy ECG signal is transformed into a Hankel matrix.

This matrix representation captures the temporal structure of the signal and enables matrix decomposition techniques to be applied.

### 4. Singular Value Decomposition (SVD)

The Hankel matrix is decomposed into three matrices:

H = UΣVᵀ

Where:
- U represents the left singular vectors.
- Σ contains the singular values.
- Vᵀ represents the right singular vectors.

The singular values are used to identify dominant signal components.

### 5. Optimal Hard Thresholding (OHT)

An optimal threshold is estimated from the singular values using the matrix dimensions and an estimate of noise intensity.

Singular values above the threshold are retained, while the remaining values are discarded.

The retained components are used to reconstruct the denoised Hankel matrix.

The notebook also calculates Cumulative Energy Retention (CER) at a 95% threshold for rank analysis.

### 6. Tikhonov Regularization

Tikhonov regularization provides an alternative approach to filtering singular values.

A smooth filtering factor is applied:

f(σ) = σ² / (σ² + λ)

The filtered singular values are then used to reconstruct the signal.

### 7. Signal Reconstruction

The denoised Hankel matrices are converted back into one-dimensional ECG signals using diagonal averaging.

This reconstructs the ECG waveform from the matrix representation.

### 8. Performance Evaluation

The denoising techniques are evaluated using:

- **Signal-to-Noise Ratio (SNR):** Measures signal quality relative to noise.
- **Mean Squared Error (MSE):** Measures the average squared difference between the original and reconstructed signals.
- **FFT Analysis:** Examines frequency components and the reduction of 50 Hz power line interference.

The notebook also visualizes the clean, noisy, and denoised ECG signals for comparison.

## Technologies Used

- Python
- NumPy
- SciPy
- Matplotlib
- WFDB
- Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_NAME>
```

Install the required libraries:

```bash
pip install numpy scipy matplotlib wfdb jupyter
```

## Execution

1. Open Jupyter Notebook:

```bash
jupyter notebook
```

2. Open `MFC_FINAL.ipynb`.
3. Execute the notebook cells in the correct order.
4. Observe the signal visualizations, frequency analysis, and performance metrics.

The MIT-BIH record is retrieved through WFDB, so an internet connection is required when the dataset is not already cached.

## Project Structure

```text
ECG-Signal-Denoising/
│
├── MFC_FINAL.ipynb
└── README.md
```

## Conclusion

This project demonstrates the application of matrix decomposition and regularization techniques for ECG signal denoising.

By combining Hankel matrix construction with SVD, Optimal Hard Thresholding, and Tikhonov regularization, the implementation explores two approaches to suppressing noise while retaining the underlying ECG signal structure.

Quantitative evaluation and frequency-domain analysis provide a basis for comparing the reconstructed signals.

---

**Project Focus:** Signal Processing | Linear Algebra | SVD | ECG Denoising | Numerical Methods
