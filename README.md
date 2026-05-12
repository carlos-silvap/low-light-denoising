# Deep Learning for Extreme Low-Light Image Denoising

A comparative study of CNN architectures for extreme low-light image denoising, evaluated on the [Learning to See in the Dark (SID)](https://github.com/cchen156/Learning-to-See-in-the-Dark) dataset.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)

---

## 📄 Report

[Read the full paper](report.pdf)

---

## Overview

Capturing meaningful images under extreme low-light conditions is challenging due to very low signal-to-noise ratios and signal-dependent noise. This project compares two deep learning approaches and investigates the effect of architectural depth under limited training data:

- **SID (U-Net)**: encoder-decoder architecture operating directly on raw sensor data ([Chen et al., CVPR 2018](https://openaccess.thecvf.com/content_cvpr_2018/papers/Chen_Learning_to_See_CVPR_2018_paper.pdf))
- **Residual CNN + SE blocks**: residual learning with squeeze-and-excitation channel attention (EDSR-style, N ∈ {16, 32} residual blocks)

## Research Questions

1. Do residual networks with SE blocks offer a better quality-efficiency trade-off compared to U-Net methods?
2. How well do models trained on SID generalize to unseen low-light images under different sensor conditions?
3. How does residual-network depth (32 vs. 16 blocks) affect performance under limited training data?

---

## Results

### Quantitative Comparison: Residual CNN (32 blocks) vs. SID — Inference Only (N=72)

| Metric | Median Δ | p-value | Effect size (r) |
|--------|----------|---------|-----------------|
| PSNR (dB) | +0.200 | 0.0605 | 0.25 (small) |
| SSIM | +0.00221 | **0.001659** | 0.43 (moderate) |
| LPIPS | +0.000445 | 0.8862 | -0.02 (negligible) |

The residual model achieves a **statistically significant SSIM improvement**, while PSNR gains are not significant at the 5% level and LPIPS differences are not systematic. Paired comparison using Wilcoxon signed-rank tests (normality rejected via Shapiro-Wilk).

### Residual Depth Comparison: 32 vs. 16 Blocks (10% Retraining)

| Metric | 16 Blocks | 32 Blocks | Δ (32-16) |
|--------|-----------|-----------|-----------|
| PSNR (dB) | 23.247 | 23.393 | +0.145 |
| SSIM | 0.621 | 0.635 | +0.014 |
| LPIPS | 0.750 | 0.735 | -0.015 |
| Avg. Inference Time (s) | 0.013 | 0.053 | +0.040 |

Deeper residual models improve quality but at a substantial inference-time cost — relevant for deployment-constrained scenarios.

### Efficiency Summary (Tesla P100 GPU)

| Model | Parameters | Avg. Inference Time (s) |
|-------|------------|-------------------------|
| SID (U-Net) | 7,760,268 | 0.190 |
| Residual CNN + SE (32 blocks) | 2,570,691 | 0.053 |
| Residual CNN + SE (16 blocks) | 1,379,715 | 0.013 |

The 32-block residual model achieves a statistically significant SSIM gain over SID with **~3x fewer parameters** and **~3.6x lower inference time**.

### Generalization to Unseen Data

Both models show limited generalization to low-light images captured outside the SID dataset under different sensor conditions, producing visible artifacts and incomplete noise suppression. Results evaluated qualitatively (no ground truth available for unseen images).

---

## Methods

### SID (U-Net)
U-Net encoder-decoder processing packed raw Bayer data, jointly learning noise suppression and intensity amplification. Skip connections preserve spatial detail across scales. Evaluated using pretrained weights (inference-only).

### Residual CNN + SE Blocks
EDSR-style residual network estimating the noise component, augmented with squeeze-and-excitation blocks for channel-wise feature recalibration. Two depth configurations evaluated: 32 and 16 residual blocks, both with 64 feature channels.

### Training Strategy
The SID vs. Residual (32-block) comparison uses pretrained weights in inference-only mode to isolate architectural differences. The depth comparison (32 vs. 16 blocks) uses controlled retraining on 10% of the SID training data with a fixed random seed to ensure reproducibility.

### Evaluation Metrics
- **PSNR**: pixel-wise reconstruction fidelity
- **SSIM**: structural consistency
- **LPIPS**: perceptual similarity (correlates with human perception)

---

## Dataset

[Learning to See in the Dark (SID)](https://github.com/cchen156/Learning-to-See-in-the-Dark), Sony subset. Short-exposure raw images paired with long-exposure ground truth at ×100, ×250, and ×300 amplification ratios. N=72 paired test items evaluated at (scene, ratio) level.

---

## Project Structure

```
├── notebooks/
│   ├── 01_train_residual_cnn.ipynb     # Residual CNN + SE training on SID dataset
│   ├── 02_test_residual_cnn.ipynb      # Residual CNN + SE evaluation (PSNR, SSIM, LPIPS)
│   ├── 03_test_sid_unet.ipynb          # SID U-Net evaluation on SID dataset
│   └── 04_generalization_test.ipynb    # Generalization test on unseen phone images
├── report.pdf
├── requirements.txt
└── README.md
```

---

## Key Findings

- Residual CNN + SE blocks achieves a statistically significant SSIM improvement over SID (p=0.002) with ~3x fewer parameters and ~3.6x lower inference time
- SSIM gains are most pronounced at ×100 amplification and diminish at higher exposure ratios
- Deeper residual models (32 vs. 16 blocks) improve reconstruction quality under limited training data at the cost of higher inference latency
- Both architectures show limited generalization to unseen sensor conditions, motivating future work on sensor-agnostic training and domain adaptation

---

## References

- Chen et al., *Learning to See in the Dark*, CVPR 2018
- Zhang et al., *Beyond a Gaussian Denoiser*, IEEE TIP 2017
- Hu et al., *Squeeze-and-Excitation Networks*, CVPR 2018
- Maharjan et al., *Improving Extreme Low-Light Image Denoising via Residual Learning*, ICME 2019
