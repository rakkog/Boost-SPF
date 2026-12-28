<div align="center">

# BOOST-SPF: A Differential Operator-Based Boosting Method for Salt-and-Pepper Noise Filters

[![Journal](https://img.shields.io/badge/Signal%20Processing%3A%20Image%20Communication-Vol.%20151%2C%20117818-orange?style=flat-square)](https://www.sciencedirect.com/science/article/pii/S0923596526003413)
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.image.2026.117818-blue?style=flat-square)](https://doi.org/10.1016/j.image.2026.117818)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

**Gokceana Karadag**, **Burcu Tunga**, **Ahmet Kiris**  
*Istanbul Technical University (İTÜ)*

[📄 Read Paper (ScienceDirect)](https://www.sciencedirect.com/science/article/pii/S0923596526003413) · [📊 Quantitative Tables](#-quantitative-results) · [🖼️ Visual Outputs](#-visual-comparisons) · [📝 Citation](#-citation)

</div>

---

## ✨ Key Highlights

* **Model-Free & Training-Free:** Requires no additional training or large datasets — directly attaches as a refinement stage to any existing salt-and-pepper denoising filter (from classical median filters to deep learning models).
* **Two-Stage Refinement:** Combines an initial denoised estimate with **approximate differential operators** and informative pixels identified via a binary noise mask.
* **Robust Under Extreme Noise:** Delivers systematic PSNR/SSIM gains across low, moderate, and extreme salt-and-pepper noise densities.
* **Lightweight & Interpretable:** Adds minimal, predictable computational overhead across diverse baseline methods.

---

## 🧠 Methodology

BOOST-SPF operates as a two-stage post-processing boosting framework. Below are the two core schematics illustrating the workflow and differential operator refinement mechanism:

<p align="center">
  <img src="results/figs_png/fig_method1.png" width="48%" alt="BOOST-SPF Framework Stage 1" />
  &nbsp;&nbsp;
  <img src="results/figs_png/fig_method2.png" width="48%" alt="BOOST-SPF Framework Stage 2" />
  <br>
  <em><b>Figure 1 (left):</b> Overall pipeline of the proposed BOOST-SPF framework. &nbsp;|&nbsp; <b>Figure 2 (right):</b> Differential operator-based refinement process using the binary noise mask.</em>
</p>

---

## 📌 Abstract

This paper introduces **BOOST-SPF**, a model-free mathematical framework designed to enhance salt-and-pepper noise removal methods, ranging from median-based filters to deep learning architectures. The framework operates in two stages: an existing denoising method first produces an initial estimate, which is then refined using approximate differential operators and informative pixels identified through a binary noise mask. Extensive experiments on four datasets comprising grayscale, color, and medical images demonstrate that BOOST-SPF provides systematic performance gains across all noise densities. Notably, the framework enables traditional filters to achieve results competitive with state-of-the-art methods while exhibiting strong robustness under extreme noise conditions. By delivering consistent gains across diverse denoising approaches and noise levels, BOOST-SPF offers a robust, lightweight, and adaptable solution for high-fidelity image restoration. The framework requires neither additional training nor large training datasets and provides an interpretable, computationally efficient refinement step with relatively stable processing overhead across baseline methods.

---

## 📂 Repository Structure

```text
Boost-SPF/
├── datasets/                    # Benchmark datasets used in the study
│   ├── 12sti/                   # 12 Standard Test Images (Grayscale)
│   ├── bsd68/                   # Berkeley Segmentation Dataset (68 images)
│   ├── mcmaster/                # McMaster Color Image Dataset
│   └── medical/                 # Medical Image Dataset
├── results/
│   ├── figs_png/                # 12 figures in PNG (fig_method1, fig_method2 + 10 output comparisons)
│   ├── figs_pdf/                # High-resolution vector PDF versions of all 12 figures
│   └── tables/                  # 12 quantitative comparison tables (PNG)
├── LICENSE
└── README.md
