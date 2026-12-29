---
title: Multimodal AI for cancer detection and prognosis
summary: Which data improve estimates of cancer risk and survival?
date: "2025-04-01"
weight: 20
tags:
- Multimodal AI
- AI4Health
- Selected
links:
- name: CD3
  url: https://www.cd3.org.uk/
- name: KaleCancer
  url: https://github.com/pykale/cancer
---

The information available about a person changes as they move from screening to diagnosis and treatment. We study which sources improve prediction and how to assess models when some of those sources are missing.

### Cancer risk and early detection

I lead Sheffield’s contribution to [Cancer Data Driven Detection (CD3)](https://www.cd3.org.uk/), a [£10 million programme](https://news.cancerresearchuk.org/2025/01/22/10m-funding-cancer-data-driven-detection-programme/) funded by Cancer Research UK, NIHR and EPSRC. The programme brings together information such as health records, family history and genomic data to improve estimates of individual cancer risk.

Our research asks how risk models can adapt to the [different combinations of data](https://www.cd3.org.uk/about-cd3/cd3-research-approach/) available for each person.

### Prognosis and open-source software

For people already diagnosed with cancer, we ask a different question. How much does a pathology slide or a radiology scan add to what we can learn from clinical records alone?

Our [KaleCancer](https://github.com/pykale/cancer) library builds on [PyKale](/project/pykale/) to help researchers compare models that use these sources separately or together for survival analysis. It is available as an alpha release for research.

Our [work on benchmarking](/project/omaib/) asks how to test such models when data availability differs between hospitals.
