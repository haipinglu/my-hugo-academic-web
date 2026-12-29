---
title: Drug–target interaction prediction with DrugBAN
summary: Can models predict interactions for unfamiliar drugs and protein targets?
tags:
- Multimodal AI
- AI4Health
- AI4Science
- Selected
weight: 50
date: "2023-02-01"

authors:
- Peizhen Bai
- Filip Miljkovic
- Bino John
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
links:
- name: Reuse study
  url: https://doi.org/10.1038/s42256-024-00822-w
url_code: "https://github.com/peizhenbai/DrugBAN"
url_pdf: "https://eprints.whiterose.ac.uk/195230/1/DrugBAN_NatMachIntell_2022.pdf"
# url_slides: ""

# Slides (optional).
#   Associate this project with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
# slides: example
---

A model may predict interactions accurately for familiar drugs and proteins. How well does it perform when the molecules differ from those it saw during training?

**DrugBAN** represents a drug as a molecular graph and a protein as an amino acid sequence. It learns which parts of the two may interact and uses domain adaptation to improve predictions for unfamiliar pairs. In our [*Nature Machine Intelligence* paper](https://doi.org/10.1038/s42256-022-00605-1), we compared DrugBAN with five other methods on three benchmark datasets.

### Independent evaluation

In a 2024 [*Nature Machine Intelligence* reusability report](https://doi.org/10.1038/s42256-024-00822-w), Xu and colleagues tested DrugBAN under different data splits and extended the approach to cell line–drug responses and mutation–drug associations. They also shared their [evaluation code and data](https://github.com/vshy-dream/DrugBAN-reusability).

[Watch the DrugBAN presentation](https://www.youtube.com/embed/ieiN7-vFPDE?start=1992&end=2350) or explore our work on [protein design with MapDiff](/project/inverse-protein-folding/).
