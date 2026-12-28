# BOOST-SPF: A Differential Operator-Based Boosting Method for Salt-and-Pepper Noise Filters

[![Paper](https://img.shields.io/badge/ScienceDirect-Signal%20Processing%3A%20Image%20Communication-orange)](https://www.sciencedirect.com/science/article/pii/S0923596526003413)
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.image.2026.117818-blue)](https://doi.org/10.1016/j.image.2026.117818)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Official repository for the paper **"BOOST-SPF: A differential operator-based boosting method for salt-and-pepper noise filters"** published in *Signal Processing: Image Communication* (Vol. 151, 2027, Article 117818).

---

## 📌 Abstract

This paper introduces **BOOST-SPF**, a model-free mathematical framework designed to enhance salt-and-pepper noise removal methods, ranging from median-based filters to deep learning architectures. The framework operates in two stages: an existing denoising method first produces an initial estimate, which is then refined using approximate differential operators and informative pixels identified through a binary noise mask. Extensive experiments on four datasets comprising grayscale, color, and medical images demonstrate that BOOST-SPF provides systematic performance gains across all noise densities. Notably, the framework enables traditional filters to achieve results competitive with state-of-the-art methods while exhibiting strong robustness under extreme noise conditions. The framework requires neither additional training nor large training datasets and provides an interpretable, computationally efficient refinement step with relatively stable processing overhead across baseline methods.

---

## 📂 Repository Structure

```text
Boost-SPF/
├── datasets/                # 4 benchmark datasets 
│   ├── 12STI/
│   ├── BSD68/
│   ├── McMaster/
│   └── Medical/
├── results/
│   ├── figs_png/            # 12 figures in PNG format (2 methodology, 10 visual outputs)
│   ├── figs_pdf/            # High-resolution vector PDF versions of all figures
│   └── tables/              # 12 quantitative comparison tables (PNG)
├── LICENSE
└── README.md
