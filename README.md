# DS-GMMVAE: Dual-Shell Gaussian Mixture Variational Autoencoder for Open-Set Domain Adaptation

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![PyTorch 2.0+](https://img.shields.io/badge/PyTorch-2.0%2B-ee4c2c.svg)](https://pytorch.org/)

Official PyTorch implementation of **DS-GMMVAE** (*Dual-Shell Gaussian Mixture Variational Autoencoder*), a cross-modality generative framework for Open-Set Domain Adaptation (OSDA) trained under a strict **zero-target-leakage** protocol with a **single locked algorithmic hyperparameter configuration**.

**Authors:** Hai-Long Doan<sup>1,2</sup>, Son T. Luu<sup>1,2,*</sup>  
<sup>1</sup> University of Information Technology, Ho Chi Minh City, Vietnam  
<sup>2</sup> Vietnam National University Ho Chi Minh City, Ho Chi Minh City, Vietnam  
<sup>*</sup> Corresponding author

<p align="center">
  <img src="assets/overview.png" width="95%" alt="DS-GMMVAE Architecture Overview"/>
</p>

---

## Overview

DS-GMMVAE addresses open-set domain adaptation across both visual and cross-platform biomedical vector modalities without target-label supervision or prior knowledge of the unknown-class proportion:

- **Dual-Decoder $K$-GMM Generative Backbone:** Pairs a shared LayerNorm MLP encoder with domain-specific source and target decoders anchored to a class-signature-conditioned $K$-component Gaussian mixture prior.
- **Unsupervised Adaptive Verifier Gating:** Combines stationary input feature-signature affinity with cross-domain reconstruction consistency from the source decoder to assign continuous three-zone weights (*Pull / Neutral / Repel*).
- **Dual-Shell Geometric Separation:** Aligns confident target inliers onto an outer directional shell of known prototypes while contracting confident OOD samples via joint angular–radial repulsion into a bounded inner core counterbalanced by target reconstruction.
- **Decoupled Multi-Cue `2-GMM-ML` Inference:** Separates known-class assignment from unknown rejection using angular, radial, and cross-reconstruction cues thresholded automatically on the target score distribution.

---

## Repository Structure

```text
DS-GMMVAE/
├── assets/
│   └── overview.png             # Framework architecture diagram
├── notebooks/
│   ├── run_MNIST.ipynb          # Within-domain MNIST openness benchmark (40%, 20%, 10%)
│   ├── run_office31.ipynb       # Canonical Office-31 (10/0/11) benchmark & baseline audit
│   └── run_starmap.ipynb        # Cross-platform VISp scRNA-seq -> STARmap benchmark
├── model.py                     # DS-GMMVAE architecture, 3-phase curriculum & 2-GMM-ML inference
├── requirements.txt             # Python dependencies
├── .gitignore
├── LICENSE                      # MIT License
└── README.md
