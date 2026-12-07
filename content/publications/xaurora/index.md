---
title: "Xaurora: Generative Weather Forecasting with Denoising Stochastic Interpolants from a Foundation Model Prior"

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
- Eliot Walt
- admin
- Nikolaj T. Mücke
- Efstratios Gavves
- Dim Coumou

# Author notes (optional)
author_notes:
- Vrije Universiteit Amsterdam, University of Amsterdam
- Vrije Universiteit Amsterdam
- Delft University of Technology, Centrum Wiskunde & Informatica
- University of Amsterdam
- Vrije Universiteit Amsterdam

date: "2026-10-05T00:00:00Z"
doi: ""

# Schedule page publish date (NOT publication's date).
publishDate: "2026-10-05T00:00:00Z"

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ["article"]

# Publication name and optional abbreviated publication name.
publication: Preprint

publication_short: Preprint

abstract: Deep learning has revolutionised weather forecasting in recent years, especially through atmospheric foundation models, which offer competitive skill for a fraction of the computational costs of classic physics-based models. However, most existing foundation models are deterministic, limiting the generation of large ensembles for accurate uncertainty quantification, extreme weather risk assessment, and long-range weather forecasting. Furthermore, these models incur a large, often prohibitive, computational overhead to train from scratch. To address these shortcomings, we turn a pretrained deterministic prior model, namely the Aurora foundation model, into a generative ensemble-prediction model. To that end, we introduce a novel generative method, Denoising Stochastic Interpolants, combined with a replay buffer for Stochastic Differential Equation (SDE) rollout, enabling probabilistic training of SDE trajectories. Our stochastic foundation model, Xaurora, is finetuned from the small Aurora version, yet it approaches the state-of-the-art on global ensemble metrics and is competitive with the large version of Aurora. Our method is parameter and sample efficient, and generates skilful 15-day forecasts in 7 minutes. Our results demonstrate that deterministic foundation models can be efficiently extended into even stronger stochastic models.

# Summary. An optional shortened abstract.
summary: "Xaurora: Generative Weather Forecasting with Denoising Stochastic Interpolants from a Foundation Model Prior"

tags:
  - AI for Climate
  - Foundations Models
  - Stochastic Interpolants
  - Vision Transformers
  - DLWP

# Display this page in the Featured widget?
featured: true

# Custom links (uncomment lines below)
links:
- icon: custom/arxiv
  name: arXiv
  url: https://arxiv.org/pdf/2610.06509

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  caption: 'Xaurora rollout'
  focal_point: ""
  preview_only: false
---
