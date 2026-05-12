# Deep Learning for Extreme Low-Light Image Denoising

A comparative study of two CNN architectures for extreme low-light image denoising, evaluated on the [Learning to See in the Dark (SID)](https://github.com/cchen156/Learning-to-See-in-the-Dark) dataset.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)

---

## Overview

Capturing meaningful images under extreme low-light conditions is challenging due to very low signal-to-noise ratios and signal-dependent noise. This project benchmarks two deep learning approaches:

- **SID (U-Net)**: encoder-decoder architecture operating directly on raw sensor data ([Chen et al., CVPR 2018](https://openaccess.thecvf.com/content_cvpr_2018/papers/Chen_Learning_to_See_CVPR_2018_paper.pdf))
- **Residual CNN + SE blocks**: residual learning with squeeze-and-excitation channel attention, targeting a better quality-efficiency trade-off

## Research Questions

1. Do residual networks with SE blocks offer a better quality-efficiency trade-off compared to U-Net methods for extreme low-light denoising?
2. How well do these models generalize to images outside the training distribution?

---

## Results

Models evaluated on the Sony subset of the SID dataset (N=72 matched test samples) under ×100, ×250, and ×300 exposure amplification ratios.

### Quantitative Comparison (Residual CNN + SE vs. SID)

| Metric | Median Δ | Wilcoxon p | Effect size (r) |
|--------|----------|------------|-----------------|
| PSNR (dB) | +0.200 | 0.0605 | 0.25 (small) |
| SSIM | +0.00221 | **0.001659** | 0.43 (moderate) |
| LPIPS | +0.000445 | 0.8862 | -0.02 (negligible) |

The residual model achieves a **statistically significant structural improvement (SSIM)**, while PSNR gains are smaller and LPIPS differences are not systematic.

### Generalization to Unseen Data

SID shows **limited generalization** to low-light images captured outside the training distribution, producing visible artifacts and incomplete noise suppression, highlighting strong sensor and dataset dependency.

---

## Methods

### SID (U-Net)
U-Net encoder-decoder processing raw Bayer data packed into multiple channels, jointly learning noise suppression and intensity amplification. Skip connections preserve spatial detail across scales.

### Residual CNN + SE Blocks
Residual network estimating the noise component, augmented with squeeze-and-excitation blocks for adaptive channel-wise feature recalibration. Designed for competitive performance at lower architectural complexity.

### Evaluation Metrics
- **PSNR**: pixel-wise reconstruction fidelity
- **SSIM**: structural consistency
- **LPIPS**: perceptual similarity (correlates with human perception)

Statistical significance tested with Wilcoxon signed-rank tests (normality rejected via Shapiro-Wilk for all metrics).

---

## Dataset

[Learning to See in the Dark (SID)](https://github.com/cchen156/Learning-to-See-in-the-Dark), Sony subset. Short-exposure raw images paired with long-exposure ground truth references at ×100, ×250, and ×300 amplification ratios.

---

## Project Structure

```
├── notebooks/
│   ├── 01_train_residual_cnn.ipynb     # Residual CNN + SE training on SID dataset
│   ├── 02_test_residual_cnn.ipynb      # Residual CNN + SE evaluation (PSNR, SSIM, LPIPS)
│   ├── 03_test_sid_unet.ipynb          # SID U-Net evaluation on SID dataset
│   └── 04_generalization_test.ipynb    # Generalization test on unseen phone images
├── requirements.txt
└── README.md
```

---

## Key Findings

- Residual CNN + SE blocks achieves a moderate, consistent SSIM improvement over SID (p=0.002)
- SSIM gains are most pronounced at ×100 amplification and diminish at higher ratios
- SID generalizes poorly to unseen sensor conditions, a known limitation of sensor-specific raw-domain training
- For deployment-constrained scenarios, residual architectures offer a favorable quality-efficiency trade-off

---

## References

- Chen et al., *Learning to See in the Dark*, CVPR 2018
- Zhang et al., *Beyond a Gaussian Denoiser*, IEEE TIP 2017
- Hu et al., *Squeeze-and-Excitation Networks*, CVPR 2018
- Maharjan et al., *Improving Extreme Low-Light Image Denoising via Residual Learning*, ICME 2019
