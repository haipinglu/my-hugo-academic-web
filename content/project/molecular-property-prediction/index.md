---
title: Molecular property prediction with Galformer
summary: Predict molecular properties with geometry-aware line graph transformer pre-training

tags:
- Multimodal AI
- AI4Science
date: "2026-06-11"

authors:
- Peizhen Bai
- Xianyuan Liu
- Wenrui Fan
- Tianyi Jiang
- William K. Cheung
- Haiping Lu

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
# url_code: ""
url_pdf: "https://eprints.whiterose.ac.uk/id/eprint/242638/2/Galformer_TNNLS2026.pdf"
doi: "10.1109/TNNLS.2026.3698579"
# url_slides: ""
url_video: "https://www.youtube.com/embed/ieiN7-vFPDE?start=1689&end=1982"

# Slides (optional).
#   Associate this project with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
# slides: example
---

**Galformer** learns from two complementary descriptions of a molecule, its 2D connectivity and its 3D geometry. We use a geometry-aware line graph transformer and two self-supervised pretraining tasks to learn relationships within and between these representations.

In our [2026 paper in *IEEE Transactions on Neural Networks and Learning Systems*](https://doi.org/10.1109/TNNLS.2026.3698579), we compared Galformer with ten baselines across 15 molecular property prediction benchmarks. The [earlier preprint](https://arxiv.org/abs/2309.00483) describes the initial study.
