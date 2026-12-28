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

---

## 📊 Quantitative Results

### Average performance of BOOST-SPF for the 12STI dataset

| Methods | 0.2 PSNR↑ | 0.2 SSIM↑ | 0.2 MS-SSIM↑ | 0.4 PSNR↑ | 0.4 SSIM↑ | 0.4 MS-SSIM↑ | 0.6 PSNR↑ | 0.6 SSIM↑ | 0.6 MS-SSIM↑ | 0.8 PSNR↑ | 0.8 SSIM↑ | 0.8 MS-SSIM↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| MF | 28.81 | 0.8168 | 0.9573 | 26.41 | 0.7801 | 0.9382 | 18.49 | 0.4954 | 0.6920 | 10.17 | 0.0749 | 0.2253 |
| **BOOST-SPF_MF** | **41.28** | **0.9853** | **0.9979** | **36.74** | **0.9635** | **0.9938** | **31.14** | **0.8911** | **0.9696** | **22.46** | **0.5275** | **0.7510** |
| AMF | 34.36 | 0.9552 | 0.9930 | 30.40 | 0.9134 | 0.9835 | 26.06 | 0.8296 | 0.9508 | 15.40 | 0.3874 | 0.5405 |
| **BOOST-SPF_AMF** | **41.38** | **0.9852** | **0.9979** | **37.10** | **0.9639** | **0.9940** | **33.26** | **0.9279** | **0.9847** | **25.45** | **0.7300** | **0.8740** |
| DAMF | 37.44 | 0.9783 | 0.9968 | 33.16 | 0.9471 | 0.9911 | 30.15 | 0.9016 | 0.9809 | 26.99 | 0.8215 | 0.9554 |
| **BOOST-SPF_DAMF** | **41.37** | **0.9853** | **0.9979** | **37.11** | **0.9642** | **0.9940** | **33.56** | **0.9303** | **0.9858** | **29.43** | **0.8611** | **0.9619** |
| HDMRMF | 37.75 | 0.9794 | 0.9969 | 33.99 | 0.9524 | 0.9920 | 30.80 | 0.9096 | 0.9825 | 27.29 | 0.8276 | 0.9566 |
| **BOOST-SPF_HDMRMF** | **41.37** | **0.9853** | **0.9979** | **37.12** | **0.9643** | **0.9941** | **33.56** | **0.9306** | **0.9858** | **29.44** | **0.8613** | **0.9620** |
| TVFFS&P | 39.19 | 0.9831 | 0.9975 | 35.08 | 0.9587 | 0.9929 | 31.98 | 0.9212 | 0.9837 | 28.65 | 0.8535 | 0.9594 |
| **BOOST-SPF_TVFFS&P** | **40.93** | **0.9850** | **0.9978** | **36.66** | **0.9636** | **0.9939** | **33.26** | **0.9290** | **0.9856** | **29.34** | **0.8617** | **0.9624** |
| SeConvNet | 41.96 | 0.9869 | 0.9982 | 36.38 | 0.9560 | 0.9905 | 34.93 | 0.9437 | 0.9893 | 30.96 | 0.8856 | 0.9707 |
| **BOOST-SPF_SeConvNet (w/o Sobel)** | 42.60 | 0.9879 | 0.9983 | 37.94 | 0.9675 | 0.9949 | 35.19 | 0.9444 | 0.9894 | 31.16 | 0.8868 | 0.9712 |
| **BOOST-SPF_SeConvNet (w/ Sobel)** | **42.67** | **0.9881** | **0.9984** | **38.11** | **0.9678** | **0.9949** | **35.28** | **0.9453** | **0.9896** | **31.21** | **0.8877** | **0.9717** |

### Average performance of BOOST-SPF for the BSD68 dataset

| Methods | 0.2 PSNR↑ | 0.2 SSIM↑ | 0.2 MS-SSIM↑ | 0.4 PSNR↑ | 0.4 SSIM↑ | 0.4 MS-SSIM↑ | 0.6 PSNR↑ | 0.6 SSIM↑ | 0.6 MS-SSIM↑ | 0.8 PSNR↑ | 0.8 SSIM↑ | 0.8 MS-SSIM↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| MF | 25.42 | 0.7029 | 0.9246 | 23.88 | 0.6679 | 0.9007 | 17.57 | 0.4301 | 0.6600 | 9.90 | 0.0739 | 0.2157 |
| **BOOST-SPF_MF** | **35.67** | **0.9752** | **0.9953** | **31.51** | **0.9361** | **0.9859** | **27.55** | **0.8425** | **0.9504** | **20.96** | **0.5007** | **0.7357** |
| AMF | 30.72 | 0.9264 | 0.9856 | 27.54 | 0.8709 | 0.9699 | 23.89 | 0.7675 | 0.9269 | 14.84 | 0.3636 | 0.5252 |
| **BOOST-SPF_AMF** | **35.66** | **0.9750** | **0.9953** | **31.50** | **0.9358** | **0.9858** | **28.27** | **0.8722** | **0.9655** | **23.04** | **0.6615** | **0.8413** |
| DAMF | 32.57 | 0.9560 | 0.9867 | 28.69 | 0.9068 | 0.9741 | 25.98 | 0.8380 | 0.9542 | 23.32 | 0.7278 | 0.9109 |
| **BOOST-SPF_DAMF** | **35.03** | **0.9705** | **0.9903** | **30.79** | **0.9296** | **0.9787** | **27.63** | **0.8677** | **0.9586** | **24.62** | **0.7621** | **0.9146** |
| HDMRMF | 31.63 | 0.9573 | 0.9831 | 28.44 | 0.9129 | 0.9733 | 25.92 | 0.8472 | 0.9553 | 23.21 | 0.7350 | 0.9127 |
| **BOOST-SPF_HDMRMF** | **33.34** | **0.9661** | **0.9846** | **29.62** | **0.9271** | **0.9754** | **26.80** | **0.8664** | **0.9570** | **24.02** | **0.7617** | **0.9141** |
| TVFFS&P | 34.86 | 0.9722 | 0.9948 | 30.97 | 0.9315 | 0.9853 | 27.95 | 0.8691 | 0.9652 | 24.94 | 0.7669 | 0.9213 |
| **BOOST-SPF_TVFFS&P** | **35.52** | **0.9749** | **0.9952** | **31.49** | **0.9367** | **0.9862** | **28.26** | **0.8757** | **0.9664** | **25.06** | **0.7711** | **0.9224** |
| SeConvNet | 37.36 | 0.9794 | 0.9956 | 33.14 | 0.9445 | 0.9881 | 30.41 | 0.9015 | 0.9763 | **27.23** | 0.8109 | 0.9433 |
| **BOOST-SPF_SeConvNet (w/o Sobel)** | **37.61** | **0.9805** | **0.9963** | 33.04 | 0.9438 | 0.9882 | 30.46 | 0.9022 | 0.9765 | 27.21 | 0.8104 | 0.9434 |
| **BOOST-SPF_SeConvNet (w/ Sobel)** | 37.50 | 0.9802 | 0.9958 | **33.21** | **0.9457** | **0.9885** | **30.49** | **0.9028** | **0.9766** | **27.23** | **0.8113** | **0.9438** |

### Average performance of BOOST-SPF for the McMaster dataset

| Methods | 0.2 PSNR↑ | 0.2 SSIM↑ | 0.2 MS-SSIM↑ | 0.4 PSNR↑ | 0.4 SSIM↑ | 0.4 MS-SSIM↑ | 0.6 PSNR↑ | 0.6 SSIM↑ | 0.6 MS-SSIM↑ | 0.8 PSNR↑ | 0.8 SSIM↑ | 0.8 MS-SSIM↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| MF | 27.81 | 0.8151 | 0.9552 | 25.71 | 0.7764 | 0.9358 | 17.79 | 0.5095 | 0.6926 | 9.51 | 0.0898 | 0.2337 |
| **BOOST-SPF_MF** | **39.71** | **0.9856** | **0.9977** | **35.28** | **0.9624** | **0.9932** | **30.36** | **0.8852** | **0.9667** | **22.02** | **0.5305** | **0.7520** |
| AMF | 33.79 | 0.9552 | 0.9928 | 29.77 | 0.9111 | 0.9830 | 25.34 | 0.8247 | 0.9506 | 14.76 | 0.4139 | 0.5502 |
| **BOOST-SPF_AMF** | **39.75** | **0.9855** | **0.9977** | **35.43** | **0.9629** | **0.9934** | **31.80** | **0.9230** | **0.9832** | **24.89** | **0.7262** | **0.8720** |
| DAMF | 36.76 | 0.9780 | 0.9966 | 32.45 | 0.9456 | 0.9905 | 29.42 | 0.8982 | 0.9797 | 26.26 | 0.8139 | 0.9528 |
| **BOOST-SPF_DAMF** | **39.77** | **0.9856** | **0.9977** | **35.44** | **0.9630** | **0.9934** | **31.94** | **0.9255** | **0.9841** | **28.10** | **0.8503** | **0.9588** |
| HDMRMF | 37.34 | 0.9800 | 0.9970 | 33.29 | 0.9516 | 0.9916 | 30.04 | 0.9062 | 0.9814 | 26.55 | 0.8196 | 0.9543 |
| **BOOST-SPF_HDMRMF** | **39.76** | **0.9856** | **0.9977** | **35.45** | **0.9631** | **0.9935** | **31.95** | **0.9256** | **0.9842** | **28.11** | **0.8504** | **0.9591** |
| TVFFS&P | 38.04 | 0.9827 | 0.9974 | 33.93 | 0.9565 | 0.9924 | 30.94 | 0.9167 | 0.9827 | 27.66 | 0.8453 | 0.9571 |
| **BOOST-SPF_TVFFS&P** | **40.14** | **0.9870** | **0.9981** | **35.67** | **0.9650** | **0.9940** | **32.12** | **0.9278** | **0.9849** | **28.22** | **0.8535** | **0.9598** |
| SeConvNet | 34.14 | 0.9409 | 0.9811 | 32.57 | 0.9162 | 0.9828 | 24.19 | 0.8292 | 0.9018 | 25.33 | 0.7619 | 0.9125 |
| **BOOST-SPF_SeConvNet (w/o Sobel)** | **39.48** | **0.9859** | **0.9968** | 35.50 | **0.9638** | **0.9933** | **31.82** | **0.9204** | **0.9807** | 28.28 | **0.8488** | **0.9567** |
| **BOOST-SPF_SeConvNet (w/ Sobel)** | 39.13 | 0.9815 | 0.9955 | **35.58** | 0.9636 | 0.9931 | 31.10 | 0.8981 | 0.9654 | **28.32** | 0.8459 | 0.9532 |

### Average performance of BOOST-SPF for the Medical dataset

| Methods | 0.2 PSNR↑ | 0.2 SSIM↑ | 0.2 MS-SSIM↑ | 0.4 PSNR↑ | 0.4 SSIM↑ | 0.4 MS-SSIM↑ | 0.6 PSNR↑ | 0.6 SSIM↑ | 0.6 MS-SSIM↑ | 0.8 PSNR↑ | 0.8 SSIM↑ | 0.8 MS-SSIM↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| MF | 31.08 | 0.8362 | 0.9570 | 27.65 | 0.8014 | 0.9391 | 18.11 | 0.5155 | 0.6912 | 9.69 | 0.0792 | 0.2175 |
| **BOOST-SPF_MF** | **44.02** | **0.9862** | **0.9974** | **39.33** | **0.9660** | **0.9928** | **32.04** | **0.8901** | **0.9654** | **22.10** | **0.5091** | **0.7400** |
| AMF | 36.68 | 0.9587 | 0.9925 | 32.23 | 0.9208 | 0.9833 | 26.63 | 0.8414 | 0.9515 | 14.95 | 0.4046 | 0.5366 |
| **BOOST-SPF_AMF** | **44.12** | **0.9862** | **0.9974** | **39.95** | **0.9667** | **0.9930** | **35.61** | **0.9325** | **0.9828** | **25.49** | **0.7287** | **0.8689** |
| DAMF | 38.11 | 0.9743 | 0.9938 | 34.00 | 0.9451 | 0.9870 | 31.09 | 0.9023 | 0.9755 | 27.90 | 0.8272 | 0.9490 |
| **BOOST-SPF_DAMF** | **43.62** | **0.9846** | **0.9962** | **39.35** | **0.9643** | **0.9909** | **35.82** | **0.9321** | **0.9809** | **31.34** | **0.8689** | **0.9566** |
| HDMRMF | 37.66 | 0.9755 | 0.9917 | 34.35 | 0.9503 | 0.9863 | 31.46 | 0.9103 | 0.9761 | 28.17 | 0.8344 | 0.9502 |
| **BOOST-SPF_HDMRMF** | **41.73** | **0.9831** | **0.9933** | **38.12** | **0.9638** | **0.9889** | **35.03** | **0.9322** | **0.9797** | **30.97** | **0.8698** | **0.9563** |
| TVFFS&P | 41.06 | 0.9825 | 0.9966 | 37.18 | 0.9598 | 0.9915 | 33.96 | 0.9248 | 0.9812 | 29.62 | 0.8598 | 0.9535 |
| **BOOST-SPF_TVFFS&P** | **44.07** | **0.9861** | **0.9974** | **39.90** | **0.9667** | **0.9929** | **36.37** | **0.9352** | **0.9835** | **31.36** | **0.8719** | **0.9578** |
| SeConvNet | 33.05 | 0.9166 | 0.9573 | 29.48 | 0.8923 | 0.9488 | 28.14 | 0.8740 | 0.9410 | 26.66 | 0.8282 | 0.9204 |
| **BOOST-SPF_SeConvNet (w/o Sobel)** | **43.15** | **0.9869** | **0.9976** | **39.32** | **0.9645** | **0.9928** | **36.25** | **0.9292** | **0.9837** | **32.09** | **0.8555** | **0.9531** |
| **BOOST-SPF_SeConvNet (w/ Sobel)** | 39.03 | 0.9315 | 0.9771 | 35.69 | 0.9152 | 0.9714 | 32.97 | 0.8813 | 0.9647 | 30.38 | 0.8339 | 0.9417 |

*(Additional PNG comparison tables are available in [`results/tables`](results/tables).)*

---

## 📂 Repository Structure

```text
Boost-SPF/
├── datasets/                    # Benchmark datasets used in the study
│   ├── 12STI/                  
│   ├── BSD68/                   
│   ├── McMaster/                
│   └── Medical/                 
├── results/
|   ├── figs_pdf/                # High-resolution vector PDF versions of all 12 figures
│   ├── figs_png/                # 12 figures in PNG (fig_method1, fig_method2 + 10 output comparisons)
│   └── tables/                  # 12 quantitative comparison tables (PNG)
├── CITATION.cff
├── LICENSE
└── README.md
