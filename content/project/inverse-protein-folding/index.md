---
title: Inverse protein folding with MapDiff
summary: Which amino acid sequences are compatible with a given protein structure?
tags:
- AI4Science
- Protein Engineering
- Generative AI
- Selected
weight: 30
date: "2025-06-16"

authors:
- Peizhen Bai
- Filip Miljkovic
- Xianyuan Liu
- Leonardo De Maria
- Rebecca Croasdale-Wood
- Owen Rackham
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
url_code: "https://github.com/peizhenbai/MapDiff"
url_pdf: "https://eprints.whiterose.ac.uk/id/eprint/228531/1/s42256-025-01042-6.pdf"
doi: "10.1038/s42256-025-01042-6"
# url_slides: ""
# url_video: ""

# Slides (optional).
#   Associate this project with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
# slides: example
---

Given a protein backbone, which amino acid sequences are likely to fold into that shape? Some positions, such as those in flexible loops, are harder to predict than others. **MapDiff** uses a diffusion model to refine candidate sequences and estimate where its predictions are less certain.

In our [*Nature Machine Intelligence* paper](https://doi.org/10.1038/s42256-025-01042-6), we evaluated MapDiff on four benchmarks. The sequences it generated shared many structural and physicochemical properties with naturally occurring proteins. The [source code](https://github.com/peizhenbai/MapDiff) is available for researchers to explore the method.

### From protein design to drug discovery

Predicting a sequence is one step. A related question is whether a particular molecule will interact with a target protein. Our [DrugBAN project](/project/drug-target-interaction-prediction/) investigates how to predict such interactions for unfamiliar drug–target pairs.
