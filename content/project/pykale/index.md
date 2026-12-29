---
title: PyKale for multimodal machine learning
summary: Can one library support research across disciplines?
tags:
- Multimodal AI
- AI4Health
- AI4Science 
- Selected
weight: 60
date: "2022-10-17"

authors:
- Haiping Lu
- Xianyuan Liu
- Shuo Zhou
- Robert Turner
- Peizhen Bai
- Raivo Koot
- Mustafa Chasmai
- Lawrence Schobs
- Hao Xu

# Optional external URL for project (replaces project detail page).
external_link: ""

image:
  caption: 
  focal_point: Smart

# links:
# - icon: twitter
#   icon_pack: fab
#   name: Follow
#   url: https://twitter.com/georgecushen
links:
- name: Docs
  url: https://pykale.readthedocs.io/en/latest/
url_code: "https://github.com/pykale/pykale"
url_pdf: "https://eprints.whiterose.ac.uk/192608/1/PyKale_CIKM22_CameraReady.pdf"
url_slides: ""

# Slides (optional).
#   Associate this project with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
# slides: example
---

[PyKale](https://github.com/pykale/pykale) is an open-source Python library for learning from multiple sources of data. It is part of the [PyTorch ecosystem](https://landscape.pytorch.org/?item=training--multimodal--pykale). I lead its development with colleagues in the KALE group and Sheffield’s [AI Research Engineering team](https://shef-aire.github.io/).

### Reusing research software

An independent team used PyKale’s multilinear principal component analysis implementation as a baseline in their [PHNet study](https://pubmed.ncbi.nlm.nih.gov/40168536/), published in *IEEE Transactions on Medical Imaging* in 2025. Their [comparison code](https://github.com/gy-xinchen/PHNet/blob/main/compared_ML_model/MPCA/MPCA_raw_code/main_ours.py) shows how they trained the baseline on cardiac MRI data.

We also reuse PyKale’s data processing, modelling and evaluation tools in [KaleCancer](https://github.com/pykale/cancer), our alpha-stage library for [multimodal cancer research](/project/multimodal-cancer/).

### Getting started

Browse the [documentation](https://pykale.readthedocs.io/en/latest/) and [worked examples](https://github.com/pykale/pykale/tree/main/examples), or [raise an issue](https://github.com/pykale/pykale/issues) if you would like to contribute or discuss a use case.

[Watch the PyKale introduction](https://www.youtube.com/watch?v=nybYgw-T2bM&list=PLuRoUKdWifzzXGInKdWG2VDeINBJ2MCYq).
