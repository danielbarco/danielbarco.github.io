---
layout: project
title: "Projected Energy Matching for Generative 3D Priors"
description: "A frozen velocity-field teacher stabilizes energy-based model training, scaling EBMs to 3D CT generation and zero-shot sparse-view CBCT reconstruction."
authors: '<span class="author-me">Daniel Barco</span><sup>1,2</sup>, Michal Balcerak<sup>3,4</sup>, Suprosanna Shit<sup>1</sup>, Philipp Denzel<sup>2</sup>, Chinmay Prabhakar<sup>1</sup>, Bjoern Menze<sup>1†</sup>, Frank-Peter Schilling<sup>2†</sup>'
author_note: '<sup>†</sup> equal advising.'
affiliations: '<sup>1</sup>University of Zurich &nbsp; <sup>2</sup>ZHAW Zurich University of Applied Sciences &nbsp; <sup>3</sup>Harvard University &nbsp; <sup>4</sup>Kempner Institute'
venue: ICLR 2027
actions:
  - { name: Paper,      sub: PDF,            icon: PDF,  url: "https://openreview.net/pdf?id=tKtFDcetwK" }
  - { name: OpenReview, sub: Reviews & discussion, icon: OR, url: "https://openreview.net/forum?id=tKtFDcetwK" }
  # - { name: Code, sub: GitHub, icon: "&lt;/&gt;", url: "https://github.com/danielbarco/..." }   # add when public
tldr: "Projected Energy Matching uses a frozen velocity-field teacher to stabilize the learning of energy landscapes that capture transport dynamics, enabling energy-based models to scale to 3D generation and zero-shot sparse-view CT reconstruction."
hero_video:
  src: /assets/img/pem-langevin.mp4
  poster: /assets/img/pem-langevin-poster.jpg
  alt: Langevin sampling from noise to a 3D CT volume over 500 steps
  caption: "From pure noise to a 3D chest CT in 500 Langevin steps (volume rendering)."
bibtex: |
  @inproceedings{barco2027projected,
    title     = {Projected Energy Matching for Generative 3D Priors},
    author    = {Barco, Daniel and Balcerak, Michal and Shit, Suprosanna and Denzel, Philipp
                 and Prabhakar, Chinmay and Menze, Bjoern and Schilling, Frank-Peter},
    booktitle = {International Conference on Learning Representations (ICLR)},
    year      = {2027},
    url       = {https://openreview.net/forum?id=tKtFDcetwK}
  }
---

## Abstract

Transport-based generative models, which learn a time-dependent vector field that moves noise to data, have become a dominant paradigm. However, these models typically do not explicitly encode the data distribution. Energy-based models (EBMs) instead represent the data distribution explicitly through a scalar energy landscape, which Energy Matching learns by combining transport learning with contrastive refinement. Its transport objective, however, fits energy gradients to stochastic targets, whose variance degrades the training signal at scale. We introduce Projected Energy Matching, which learns this landscape through a more stable route: we first train a time-independent transport teacher, then freeze it and fit the negative energy gradient to its predicted velocities. This projection replaces noisy transport targets with deterministic supervision, while contrastive refinement shapes the landscape near the data manifold. On CIFAR-10, gradient-noise analysis reveals a cleaner training signal, accompanied by lower FID than Energy Matching at comparable training cost. In the latent space of CT volumes, our method enables 3D CT generation with FID competitive with flow models using the same backbone. As a prior for sparse-view cone-beam CT reconstruction, the learned scalar potential outperforms a flow prior trained on the same data. By making explicit energy landscapes practical at volumetric scale, this work opens a path to wider adoption of energy-based formulations, bringing their flexibility to high-dimensional generation and inverse problems.

## Method

PEM trains a single, time-independent scalar energy $E_\theta(x)$ in three phases:

1. **Flow teacher.** Train an unconstrained, time-independent velocity field on OT-coupled noise–data pairs (first-order gradients only, cheap and stable).
2. **Projection.** Freeze the teacher and fit $-\nabla E_\theta$ to its predicted velocities. Deterministic targets replace the noisy stochastic targets of Energy Matching.
3. **Contrastive refinement.** Shape low-energy basins near the data with Langevin negatives, while keeping the teacher supervision active.

<figure class="project-figure">
  <img src="{{ '/assets/img/pem-teaser.png' | relative_url }}" alt="Flow teacher field projected onto a PEM energy landscape">
  <figcaption>The frozen flow teacher's velocity field $v(x)$ is projected onto the gradient of a scalar energy $\phi(x)$ by minimising $\lVert -\nabla\phi(x) - v(x) \rVert^2$. Samples then descend the learned landscape.</figcaption>
</figure>

## Results

**Cleaner training signal.** On CIFAR-10 with the same backbone and including teacher pretraining, PEM reaches FID 10.23 vs. 14.17 for Energy Matching at comparable total compute (100.4 h vs. 102.5 h).

**3D CT generation.** In the latent space of CT-RATE volumes, PEM reaches FID 40.87, on par with its flow teacher (41.90) and with OT Flow Matching (42.94) and Rectified Flow (42.39) on the same U-Net backbone, while providing an explicit energy.

**Sparse-view CBCT reconstruction.** Used as a prior, the energy improves every metric on all 10 test volumes over a flow prior trained on the same data:

| Prior | PSNR ↑ | SSIM ↑ | LPIPS ↓ |
|---|---|---|---|
| OT Flow Matching (DPS) | 29.29 | 0.820 | 0.201 |
| OT Flow Matching (MAP) | 31.92 | 0.888 | 0.096 |
| **PEM (MAP, ours)** | **32.55** | **0.916** | **0.062** |

<figure class="project-figure">
  <img src="{{ '/assets/img/pem-cbct.jpg' | relative_url }}" alt="Sparse-view CBCT reconstruction: ground truth, initial reconstruction, PEM reconstruction and error map in axial, coronal and sagittal views">
  <figcaption>Sparse-view CBCT reconstruction of one test volume with the PEM prior, in axial, coronal and sagittal views: PSNR rises from 21.67 dB (initial reconstruction) to 33.32 dB. Right: error map in HU.</figcaption>
</figure>

The same potential also scores distribution shift in a single forward pass.
