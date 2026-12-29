---
title: Learn via tensor modelling
summary: Learn low-dimensional representations of high-dimensional data from their natural tensors
tags:
- Multimodal AI
- Dimension Reduction
- Interpretable Machine Learning
date: "2013-12-16"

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
url_code: "https://www.mathworks.com/matlabcentral/profile/authors/2144689"
url_pdf: "https://www.dsp.toronto.edu/~haiping/Publication/SurveyMSL_PR2011.pdf"
# url_slides: ""
# url_video: ""

# Slides (optional).
#   Associate this project with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
# slides: example
---

[Multilinear Subspace Learning: Dimensionality Reduction of Multidimensional Data](https://www.routledge.com/Multilinear-Subspace-Learning-Dimensionality-Reduction-of-Multidimensional/Lu-Plataniotis-Venetsanopoulos/p/book/9781439857243) is a book published December 16, 2013 by Chapman and Hall/CRC in the [Chapman & Hall/CRC Press Machine Learning and Pattern Recognition Series](https://www.routledge.com/Chapman--HallCRC-Machine-Learning--Pattern-Recognition/book-series/CRCMACLEAPAT). This page provides an overview of resources concerned with theories and applications of multilinear subspace learning (MSL). 
<img style="height:260px; float: right; margin-right: 10px" src="MSLbook_CRC_Cover.png" alt="Multilinear Subspace Learning Book">

The origin of MSL traces back to multi-way analysis in the 1960s and they have been studied extensively in face and gait recognition. With more connections revealed and analogies drawn between multilinear algorithms and their linear counterparts, MSL has become an exciting area to explore for applications involving large-scale multidimensional
(tensorial) data as well as a challenging problem for machine learning researchers to tackle.
***
   \[ [Book/Survey](#books) \| [Software](#code) \| [Data](#data) \| [Related Sites](#related) \| [Research Papers](#references) \]
  

<a id='books'></a>
## <a id='booksd'>Book and Survey</a>

[Multilinear Subspace Learning: Dimensionality Reduction of Multidimensional Data](https://doi.org/10.1201/b16252), [Haiping Lu](/), [K. N. Plataniotis](https://www.dsp.toronto.edu/~kostas/), and [A. N. Venetsanopoulos](https://www.dsp.toronto.edu/~anv/), Chapman & Hall/CRC Press Machine Learning and Pattern Recognition Series, Taylor and Francis, ISBN: 978-1-4398572-4-3, December 2013.

[Print edition](https://www.routledge.com/Multilinear-Subspace-Learning-Dimensionality-Reduction-of-Multidimensional/Lu-Plataniotis-Venetsanopoulos/p/book/9781439857243) | [Google Books preview](https://books.google.com/books?id=4F_vAgAAQBAJ) | [Computing Reviews](https://www.computingreviews.com/review/review_review.cfm?review_id=142849)

[A Survey of Multilinear Subspace Learning for Tensor
Data](https://www.dsp.toronto.edu/~haiping/Publication/SurveyMSL_PR2011.pdf), Haiping Lu, K. N. Plataniotis, and A. Venetsanopoulos, Pattern Recognition, Vol. 44, No. 7, pp. 1540-1551, Jul. 2011.

## <a id='code'>Software</a>

Open source software on multilinear subspace learning algorithms:

- The [Tensor Toolbox for MATLAB](https://www.tensortoolbox.org/)
- [MPCA](https://www.mathworks.com/matlabcentral/fileexchange/26168): the multilinear principal component analysis algorithm, a     multilinear extension of PCA, including code, data and paper.
- [UMPCA](https://www.mathworks.com/matlabcentral/fileexchange/35432): the uncorrelated multilinear principal component analysis algorithm, including code, data and paper.
- [UMLDA](https://www.mathworks.com/matlabcentral/fileexchange/35782) : the uncorrelated multilinear discriminant analysis algorithm, including code, data and paper.

## <a id='data'>Data</a>

Our experiments used 2D face images from FERET and CMU PIE, and 3D gait tensors from USF. The original downloads are no longer hosted here.

- **FERET** training and test partitions included C70A15S8, C80A45S6, C160A45S6, C240A45S6 and C320A45S6. C denotes the number of subjects, A the maximum angle and S the number of samples per subject.
- **CMU PIE** used the PIEP3I3 partition.
- **USF gait** version 1.7 used tensors of size 128 × 88 × 20, 64 × 44 × 20 and 32 × 22 × 10.

## <a id='related'>Related Web Sites</a>

[Wikipedia entry](https://en.wikipedia.org/wiki/Multilinear_subspace_learning) on Multilinear Subspace Learning. 

## <a id='references'>Bibliography</a>

Papers relevant to MSL are ordered below according to topic, with
occasional papers occurring under multiple headings.
***
   \[ [Tutorials](#tut) \|  [Tensor2Tensor](#ttp) \| [Tensor2Vector](#tvp) \]
  
### <a id='tut'>Tutorials</a>

Tutorial materials suitable for a first introduction to MSL.
Prerequisites: elementary probability theory, statistics and linear
algebra.

H. Lu, K. N. Plataniotis, and A. N. Venetsanopoulos, [Multilinear Subspace Learning: Dimensionality Reduction of Multidimensional
Data](https://doi.org/10.1201/b16252), Chapman & Hall/CRC Press Machine Learning and Pattern Recognition Series, Taylor and Francis, ISBN: 978-1-4398572-4-3, 2013.

H. Lu, K. N. Plataniotis, and A. N. Venetsanopoulos, [A Survey of Multilinear Subspace Learning for Tensor Data](https://www.dsp.toronto.edu/~haiping/Publication/SurveyMSL_PR2011.pdf),
Pattern Recognition, Vol. 44, No. 7, pp. 1540-1551, Jul.
2011.

T. G. Kolda, B. W. Bader, [Tensor decompositions and applications](https://doi.org/10.1137/07070111X), SIAM Review, Vol. 51, No. 3, pp. 455-500, 2009.

L. D. Lathauwer, B. D. Moor, J. Vandewalle, [On the best rank-1 and rank-(R1, R2, \..., RN ) approximation of higher-order tensors](https://doi.org/10.1137/S0895479898346995),
SIAM Journal of Matrix Analysis and Applications 21 (4) (2000)
1324-1342.

L.D. Lathauwer, B.D. Moor, J. Vandewalle, [A multilinear singular value decomposition](https://doi.org/10.1137/S0895479896305696),
SIAM Journal of Matrix Analysis and Applications vol. 21, no. 4, pp.
1253-1278, 2000.

### <a id='ttp'>MSL through Tensor-to-Tensor Projection</a>

MSL algorithms that project a tensor directly to another tensor of
lower dimension.

H. Lu, K. N. Plataniotis, and A. N. Venetsanopoulos, [MPCA: Multilinear Principal Component Analysis of Tensor
Objects](https://www.dsp.toronto.edu/~haiping/Publication/MPCA_TNN08_rev2010.pdf), IEEE Trans. on Neural Networks, Vol. 19, No. 1, Page: 18-39, Jan. 2008.

D. Tao, X. Li, X. Wu, and S. J. Maybank, [General tensor discriminant analysis and gabor features for gait recognition](https://doi.org/10.1109/TPAMI.2007.1096), IEEE Trans. Pattern Anal. Mach. Intell., vol. 29, no. 10, pp. 1700-1715, Oct. 2007.

S. Yan, D. Xu, Q. Yang, L. Zhang, X. Tang, and H.-J. Zhang, [Discriminant analysis with tensor representation](https://doi.org/10.1109/CVPR.2005.131), in Proc. IEEE Conference on Computer Vision and Pattern Recognition, vol. I, June 2005, pp. 526-532.

X. He, D. Cai, P. Niyogi, [Tensor subspace analysis](https://papers.nips.cc/paper_files/paper/2005/file/332647f433a1c10fa2e2ae04abfdf83e-Paper.pdf), in Advances in Neural Information Processing Systems 18 (NeurIPS), 2005.

### <a id='tvp'>MSL through Tensor-to-Vector Projection</a>

MSL algorithms that project a tensor directly to a vector of lower
dimension.

H. Lu, K. N. Plataniotis, and A. N. Venetsanopoulos, [Uncorrelated Multilinear Principal Component Analysis for Unsupervised Multilinear Subspace Learning](https://doi.org/10.1109/TNN.2009.2031144), IEEE Trans. on Neural Networks, Vol. 20, No. 11, Page: 1820-1836, Nov. 2009.

H. Lu, K. N. Plataniotis, and A. N. Venetsanopoulos, [Uncorrelated Multilinear Discriminant Analysis with Regularization and
Aggregation for Tensor Object Recognition](https://doi.org/10.1109/TNN.2008.2004625), IEEE Trans. on Neural Networks, Vol. 20, No. 1, Page: 103-123, Jan. 2009.

***
***
This page is maintained by [Haiping Lu](/). Its layout follows [the Gaussian Process pages](https://www.gaussianprocess.org/).\
Links updated on 29 December 2026.
