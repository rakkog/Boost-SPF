<div align="center">

# BOOST-SPF: A Differential Operator-Based Boosting Method for Salt-and-Pepper Noise Filters

[![Paper](https://img.shields.io/badge/ScienceDirect-Signal%20Processing%3A%20Image%20Communication-orange)](https://www.sciencedirect.com/science/article/pii/S0923596526003413)
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.image.2026.117818-blue)](https://doi.org/10.1016/j.image.2026.117818)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[📊 Quantitative Tables](results/tables) · [🖼️ Visual Outputs](results/figs_png) · [📝 Citation](CITATION.cff)

</div>

---

## ✨ Key Highlights

- **Model-Free & Training-Free:** Requires no additional training or large datasets, directly attaching as a refinement stage to any existing salt-and-pepper denoising filter, from classical median filters to deep learning models.
- **Two-Stage Refinement:** Combines an initial denoised estimate with **approximate differential operators** and informative pixels identified via a binary noise mask.
- **Robust Under Extreme Noise:** Delivers systematic PSNR/SSIM/MS-SSIM gains across low, moderate, and extreme salt-and-pepper noise densities.
- **Lightweight & Interpretable:** Adds minimal, predictable computational overhead across diverse baseline methods.

---

## 📌 Abstract

This paper introduces **BOOST-SPF**, a model-free mathematical framework designed to enhance salt-and-pepper noise removal methods, ranging from median-based filters to deep learning architectures. The framework operates in two stages: an existing denoising method first produces an initial estimate, which is then refined using approximate differential operators and informative pixels identified through a binary noise mask. Extensive experiments on four datasets comprising grayscale, color, and medical images demonstrate that BOOST-SPF provides systematic performance gains across all noise densities. Notably, the framework enables traditional filters to achieve results competitive with state-of-the-art methods while exhibiting strong robustness under extreme noise conditions. By delivering consistent gains across diverse denoising approaches and noise levels, BOOST-SPF offers a robust, lightweight, and adaptable solution for high-fidelity image restoration. The framework requires neither additional training nor large training datasets and provides an interpretable, computationally efficient refinement step with relatively stable processing overhead across baseline methods.

---

## 🧠 Methodology

BOOST-SPF operates as a two-stage post-processing boosting framework. Below are its overview and flowchart:

<p align="center">
  <img src="results/figs_png/fig_method1.png" width="85%" alt="BOOST-SPF Framework Stage 1" />
  <br>
  <em><b>Figure 1:</b> Overview of the proposed BOOST-SPF framework.</em>
</p>

<p align="center">
  <img src="results/figs_png/fig_method2.png" width="85%" alt="BOOST-SPF Framework Stage 2" />
  <br>
  <em><b>Figure 2:</b> Flowchart of the proposed BOOST-SPF method.</em>
</p>

---

## 📁 Datasets

The proposed BOOST-SPF method is evaluated on four datasets covering grayscale, color, and medical images:

- **12STI:** 12 grayscale images of 512 × 512 pixels.
- **[BSD68](https://www2.eecs.berkeley.edu/Research/Projects/CS/vision/bsds/):** 68 grayscale images of 321 × 481 or 481 × 321 pixels.
- **[McMaster](https://www4.comp.polyu.edu.hk/~cslzhang/CDM_Dataset.htm):** 18 RGB color images of 500 × 500 pixels.
- **Medical:** 16 medical images of varying resolutions.

---

## 📊 Quantitative Results

<p align="center">
  <em><b>Table 1:</b> Average performance of BOOST-SPF for the 12STI dataset.</em>
  <br>
  <img src="results/tables/table_12sti.png" width="90%" alt="Average performance of BOOST-SPF for the 12STI dataset" />
</p>

<p align="center">
  <em><b>Table 2:</b> Average performance of BOOST-SPF for the BSD68 dataset.</em>
  <br>
  <img src="results/tables/table_bsd68.png" width="90%" alt="Average performance of BOOST-SPF for the BSD68 dataset" />
</p>

<p align="center">
  <em><b>Table 3:</b> Average performance of BOOST-SPF for the McMaster dataset.</em>
  <br>
  <img src="results/tables/table_mcmaster.png" width="90%" alt="Average performance of BOOST-SPF for the McMaster dataset" />
</p>

<p align="center">
  <em><b>Table 4:</b> Average performance of BOOST-SPF for the Medical dataset.</em>
  <br>
  <img src="results/tables/table_medical.png" width="90%" alt="Average performance of BOOST-SPF for the Medical dataset" />
</p>

<p align="center">
  <em><b>Table 5:</b> Average runtime on 12STI and BSD68 datasets (in seconds).</em>
  <br>
  <img src="results/tables/table_time.png" width="90%" alt="Average computational cost of base and boosted denoising methods for the 12STI and BSD68 datasets (in seconds)" />
</p>

*(Additional tables are available in [`HERE`](results/tables).)*

---

---

## 🖼️ Visual Outputs

<p align="center">
  <em><b>Figure 3:</b> Visual comparison on Plane image (12STI).</em>
  <br>
  <img src="results/figs_png/fig_plane.png" width="90%" alt="Visual comparison on Plane image" />
</p>

<p align="center">
  <em><b>Figure 4:</b> Visual comparison on Man image (BSD68).</em>
  <br>
  <img src="results/figs_png/fig_man.png" width="90%" alt="Visual comparison on Man image" />
</p>

<p align="center">
  <em><b>Figure 6:</b> Visual comparison on Window image (McMaster).</em>
  <br>
  <img src="results/figs_png/fig_window.png" width="90%" alt="Visual comparison on Window image" />
</p>

<p align="center">
  <em><b>Figure 5:</b> Visual comparison on Chest image (Medical).</em>
  <br>
  <img src="results/figs_png/fig_chest.png" width="90%" alt="Visual comparison on Chest image" />
</p>


*(Additional PNG figures are available in [`HERE`](results/figs_png), and PDF versions are in [`HERE`](results/figs_pdf).)*

---

## 📂 Repository Structure

```text
Boost-SPF/
├── datasets/                    # 4 benchmark datasets
│   ├── 12STI/                   # 12 grayscale images (512×512)
│   ├── BSD68/                   # 68 grayscale images (321×481 or 481×321)
│   ├── McMaster/                # 18 RGB color images (500×500)
│   └── Medical/                 # 16 medical images (varying resolutions)
├── results/
│   ├── figs_pdf/                # High-resolution vector PDF versions of all 12 figures
│   ├── figs_png/                # 12 figures in PNG format (2 methodology, 10 visual outputs)
│   └── tables/                  # 12 quantitative comparison tables (PNG)
├── CITATION.cff
├── LICENSE
└── README.md
