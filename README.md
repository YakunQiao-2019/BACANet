# BRCC-Net: Boundary-Region Collaborative Constraint Network with Frozen Edge Priors for Medical Image Segmentation

> **Publication status and code availability (October 2026).** This manuscript is currently in the **journal submission and peer-review process**. During this period, we are releasing **model prediction results and selected portions of the code only**. The **complete source code**, including the full training and inference implementations, **will be released after the manuscript is accepted**. The manuscript has not yet been accepted or published. We appreciate your interest and patience.

**BRCC-Net** is a boundary-aware medical image segmentation framework that combines **frozen edge priors** with **boundary–region collaborative constraints**. The method is designed to preserve lesion-region integrity while improving contour localization in images with low contrast, blurred boundaries, and irregular lesion shapes.

This repository accompanies the manuscript:

**Ya-Kun Qiao, Guang-Hai Liu, Ming-Yu Guo, Bo-Jian Zhang, and Zuoyong Li.**  
*Boundary-Region Collaborative Constraint Network with Frozen Edge Priors for Medical Image Segmentation.*  

## Contents

- [Method](#method)
- [Experimental Results](#experimental-results)
- [Datasets and Download Links](#datasets-and-download-links)
- [Implementation Details](#implementation-details)
- [Prediction Results](#prediction-results)
- [Citation](#citation)
- [Acknowledgments and Contact](#acknowledgments-and-contact)

## Method

The proposed framework consists of a **frozen edge prior extractor** and a **lesion segmentation network**. A lightweight, separately pre-trained **MobileNet-V3-Small** supplies a boundary-probability map; its parameters remain fixed during segmentation-network training. The segmentation network uses **PVTv2** as its encoder and integrates three complementary methods:

1. **Multi-scale Cross-layer Aggregation (MCA):** Aggregates hierarchical features to obtain a coarse target-region representation and strengthen global semantic information.
2. **Adaptive Weight Fusion (AWF):** Adaptively coordinates features at different spatial resolutions to combine semantic information with local structural details.
3. **Boundary Attention Constraint (BAC):** Applies iterative erosion to reduce redundant boundary responses and uses dual-branch interactive attention to collaboratively refine boundary and region features.

Unlike jointly optimized boundary/region branches, the edge-prior extractor is pre-trained **using only the corresponding training samples for each dataset** and is subsequently frozen. This avoids additional boundary-branch gradient optimization during segmentation training; the separate pre-training and frozen-branch inference costs still exist.

### Overall architecture
![Overall architecture of BRCC-Net](asset/BRCCNet_Architecture.png)

### Motivation and boundary–region collaboration
![Motivation for boundary-region collaborative segmentation](asset/Motivation.png)

### Qualitative segmentation comparison

![Qualitative segmentation comparison across imaging modalities](asset/Qualitative_Comparison.png)

*Representative segmentation results across endoscopy, dermoscopy, CT, ultrasound, and MRI.*

### P-R curve comparison

![P-R curves across datasets](asset/P-R_Curves.png)

*Precision–Recall curves of BRCC-Net and the compared methods on the evaluated datasets.*

### Boundary prior visualization
![Hierarchical boundary responses](asset/Boundary_Prior_Visualization.png)

*Visualization of boundary responses from different prior extractors.*

### Ablation analysis
![Ablation analysis of MCA AWF and BAC](asset/Ablation_Analysis.png)

*Relative performance degradation when MCA, AWF, or BAC is removed.*

## Experimental Results

BRCC-Net was evaluated on **five medical lesion segmentation tasks** spanning **seven evaluation groups** and **11 public datasets**. The results below are from the manuscript (Tables 1, 4, and 5). All numbers are **test-set averages**; the Polyp row is the **sample-size-weighted average over five test sets**.

| Evaluation group | Modality | mDice ↑ | mIoU ↑ | HD95 ↓ | ASD ↓ |
|:-----------------|:---------|--------:|-------:|-------:|------:|
| Polyp | Endoscopy | **0.859** | **0.795** | **50.54** | **17.69** |
| ISIC2016 | Dermoscopy | **0.934** | **0.881** | **43.03** | **17.14** |
| ISIC2017 | Dermoscopy | **0.920** | **0.862** | **84.41** | **30.96** |
| ISIC2018 | Dermoscopy | **0.910** | **0.847** | **129.74** | **48.85** |
| COVID-19 | Lung CT | **0.823** | **0.748** | **33.18** | **16.07** |
| BUSI | Breast ultrasound | **0.844** | **0.768** | **39.47** | **13.61** |
| BRISC2025 | Brain MRI | **0.892** | **0.828** | **11.73** | **3.29** |

**Metric definitions:** mDice and mIoU measure lesion-region overlap (higher is better); HD95 and ASD measure boundary discrepancies (lower is better). The method achieves competitive or superior results across the evaluated tasks; **not every boundary metric is the best on every dataset**.

**Model complexity:** 27.39 M parameters and 36.94 G FLOPs, as reported in the manuscript's overall model comparison.

### mDice comparison with state-of-the-art methods

Model complexity (Years, Parameter, FLOPs) is from Table 1 of the manuscript; mDice scores are test-set results across the seven evaluation groups (Tables 1, 4, and 5). The Polyp column is the sample-size-weighted average over the five polyp test sets. The best mDice in each column is shown in bold.

| Method | Years | Parameter (M) | FLOPs (G) | Polyp | ISIC2016 | ISIC2017 | ISIC2018 | COVID-19 | BUSI | BRISC2025 |
|:-------|------:|--------------:|----------:|------:|---------:|---------:|---------:|---------:|-----:|----------:|
| UNet | 2015 | 28.96 | 46.80 | 0.662 | 0.903 | 0.885 | 0.878 | 0.700 | 0.748 | 0.865 |
| UNet++ | 2019 | 38.50 | 142.82 | 0.554 | 0.917 | 0.894 | 0.887 | 0.765 | 0.742 | 0.879 |
| nn-UNet | 2021 | 46.33 | 33.61 | 0.715 | 0.899 | 0.817 | 0.832 | 0.788 | 0.817 | 0.876 |
| MDPNet | 2025 | 25.04 | 41.38 | 0.758 | 0.918 | 0.901 | 0.889 | 0.711 | 0.772 | 0.866 |
| Swin-UNet | 2022 | 27.15 | 5.91 | 0.775 | 0.920 | 0.889 | 0.885 | 0.763 | 0.810 | 0.849 |
| Cascade | 2023 | 35.27 | 15.40 | 0.839 | 0.930 | 0.915 | 0.903 | 0.808 | 0.829 | 0.867 |
| TransUNet | 2024 | 92.23 | 61.00 | 0.799 | 0.924 | 0.905 | 0.895 | 0.747 | 0.809 | 0.848 |
| Sim-MPNet | 2025 | 93.56 | 128.03 | 0.816 | 0.929 | 0.909 | 0.899 | 0.747 | 0.822 | 0.851 |
| SurgicalSAM | 2024 | 641.68 | 5967.34 | 0.679 | 0.893 | 0.865 | 0.850 | 0.555 | 0.767 | 0.778 |
| ASPS | 2025 | 694.41 | 2784.51 | 0.827 | 0.927 | 0.909 | 0.901 | 0.761 | 0.828 | 0.869 |
| Nora | 2025 | 93.95 | 33.34 | 0.802 | 0.927 | 0.908 | 0.901 | 0.759 | 0.827 | 0.863 |
| SACM | 2026 | 325.29 | 1538 | 0.816 | 0.928 | 0.907 | 0.901 | 0.793 | 0.809 | 0.865 |
| CFANet | 2023 | 25.24 | 56.12 | 0.788 | 0.916 | 0.896 | 0.884 | 0.767 | 0.812 | 0.866 |
| MEGANet | 2024 | 28.85 | 44.19 | 0.814 | 0.927 | 0.911 | 0.900 | 0.808 | 0.824 | 0.884 |
| BGNet | 2024 | 9.37 | 79.42 | 0.668 | 0.905 | 0.883 | 0.874 | 0.778 | 0.778 | 0.696 |
| CIFGNet | 2024 | 30.68 | 15.43 | 0.838 | 0.925 | 0.909 | 0.894 | 0.763 | 0.829 | 0.838 |
| BFNet | 2025 | 25.49 | 11.11 | 0.842 | 0.927 | 0.907 | 0.900 | 0.786 | 0.821 | 0.863 |
| LODNet | 2025 | 27.23 | 15.65 | 0.842 | 0.927 | 0.916 | 0.901 | 0.804 | 0.835 | 0.870 |
| **BRCC-Net (Ours)** | - | 27.39 | 36.94 | **0.859** | **0.934** | **0.920** | **0.910** | **0.823** | **0.844** | **0.892** |

### Generalization and robustness

- **Cross-dataset polyp evaluation:** Train on the designated CVC-ClinicDB and Kvasir-SEG training sets; evaluate on CVC-300, CVC-ColonDB, and ETIS-LaribPolypDB without using those test datasets for training.
- **Independent runs:** The manuscript reports five independent runs for Polyp, ISIC2016, COVID-19, BUSI, and BRISC2025, together with image-level statistical comparisons.
- **Component ablations:** Removing MCA, AWF, or BAC individually helps assess their contributions to region-overlap and boundary-accuracy performance.

## Datasets and Download Links

**All datasets belong to their respective providers and are not redistributed in this repository.** Please obtain them from the original sources, follow applicable terms of use, and cite their dataset papers.

### 1. Polyp segmentation

The Polyp benchmark uses **five datasets**:

| Dataset | Role in the manuscript | Dataset/download page |
|:--------|:-----------------------|:----------------------|
| CVC-ClinicDB | 550 training / 62 testing | [CVC-ClinicDB (Grand Challenge)](https://polyp.grand-challenge.org/CVCClinicDB/) |
| Kvasir-SEG | 900 training / 100 testing | [Kvasir-SEG (Simula)](https://datasets.simula.no/kvasir-seg/) |
| CVC-300 | 60 cross-dataset test images | [EndoScene / CVC-300](http://adas.cvc.uab.es/endoscene/) |
| CVC-ColonDB | 380 cross-dataset test images | [CVC-ColonDB (CVC)](https://pages.cvc.uab.es/CVC-Colon/index.php/databases/) |
| ETIS-LaribPolypDB | 196 cross-dataset test images | [ETIS-LaribPolypDB (Grand Challenge)](https://polyp.grand-challenge.org/EtisLarib/) |

For convenience, the established **PraNet benchmark split**, which provides the same 550/900 training and 62/100/60/380/196 testing partitions, can be accessed using its [training set](https://drive.google.com/file/d/1YiGHLw4iTvKdvbT6MgwO9zcCv8zJ_Bnb/view?usp=sharing) and [testing set](https://drive.google.com/file/d/1Y2z7FD5p5y31vkZwQQomXFRB0HutHyao/view?usp=sharing). The links are maintained by the original [PraNet project](https://github.com/DengPingFan/PraNet); availability is controlled by its maintainers.

### 2. Skin lesion segmentation

- **ISIC2016:** [ISIC Challenge datasets — 2016](https://challenge.isic-archive.com/data/#2016) (900 training / 379 testing images in the manuscript).
- **ISIC2017:** [ISIC Challenge datasets — 2017](https://challenge.isic-archive.com/data/#2017) (1,500 training / 650 testing images in the manuscript).
- **ISIC2018:** [ISIC Challenge datasets — 2018](https://challenge.isic-archive.com/data/#2018) (1,886 training / 808 testing images in the manuscript).

**Important:** The manuscript's ISIC2017 and ISIC2018 counts reflect the splits used in this study; these need not match the original challenge's *official* train/validation/test partition. Follow the manuscript's data selection and preprocessing rather than assuming that the original challenge partition reproduces the reported results.

### 3. COVID-19 lung infection segmentation

- **Dataset provenance:** [Inf-Net / COVID-19 infection segmentation resources](https://github.com/DengPingFan/Inf-Net) and [COVID-19 CT Segmentation dataset](https://medicalsegmentation.com/covid19/).
- **Experimental partition reported in the manuscript:** **894 training / 383 testing CT images** (1,277 images in total), sampled from two public resources as described in the manuscript.

**Reproducibility note:** The public Inf-Net repository offers several COVID-19 datasets and partitions. Its default downloads are **not guaranteed to be the exact 894/383 partition** reported here. Use the study-specific sample list and preprocessing information when released; do not substitute a different split and expect identical results.

### 4. Breast ultrasound lesion segmentation (BUSI)

- **Original dataset:** [Breast Ultrasound Images Dataset (BUSI), Cairo University](https://scholar.cu.edu.eg/?q=afahmy/pages/dataset).
- **Dataset paper:** [Al-Dhabyani et al., *Data in Brief* (2020)](https://doi.org/10.1016/j.dib.2019.104863).
- **Experimental partition:** From 780 images, use the **647 benign and malignant images with lesion annotations**; **453 training / 194 testing**. The 133 normal images are excluded from lesion segmentation experiments.

### 5. Brain tumor MRI segmentation (BRISC2025)

- **Dataset:** [BRISC2025 on Kaggle](https://www.kaggle.com/datasets/briscdataset/brisc2025/).
- **Dataset publication:** [BRISC: Annotated Dataset for Brain Tumor Segmentation and Classification](https://www.nature.com/articles/s41597-026-06753-y).
- **Experimental partition:** **3,933 training / 860 testing** images, using the 4,793 lesion-containing T1-weighted MRI images selected in the manuscript.

## Implementation Details

The following settings are those reported in the manuscript. They are provided for transparency; the complete executable training and evaluation pipeline will be released after acceptance.

### Inputs and batch sizes

| Task | Input resolution | Batch size |
|:-----|:-----------------|-----------:|
| Polyp | 352 × 352 | 10 |
| ISIC2016 / ISIC2017 / ISIC2018 | 256 × 256 | 12 |
| COVID-19 | 512 × 512 | 4 |
| BUSI | 512 × 512 | 4 |
| BRISC2025 | 256 × 256 | 12 |

### Frozen edge prior extractor

- **Backbone:** MobileNet-V3-Small, pre-trained **independently for each dataset** using only that dataset's training samples.
- **Boundary targets:** Ground-truth segmentation masks processed with 3 × 3 morphological dilation minus erosion.
- **Optimization:** AdamW; 12 pre-training epochs; initial learning rate `1e-4`, multiplied by `0.1` every three epochs.
- **Output:** A boundary probability map used as a structural prior in BAC; **not** an intermediate feature map.
- **Segmentation phase:** All edge extractor parameters remain frozen.

### Lesion segmentation network

- **Encoder:** PVTv2.
- **Feature fusion and refinement:** MCA, AWF, and BAC.
- **BAC erosion iterations:** `T = 3` (5 × 5 local erosion neighborhood).
- **Optimization:** AdamW; 100 epochs; initial learning rate `1e-4`, multiplied by `0.1` every 40 epochs.
- **Loss:** Weighted binary cross-entropy + weighted IoU, with deep supervision over four decoder predictions.
- **Inference:** Use the final decoder prediction; resize predictions to the original image resolution for evaluation, without additional post-processing.

## Prediction Results

| Prediction Dataset | Download Link |
|:---------|:-------------|
| Polyp | [Google Drive](https://drive.google.com/drive/folders/1c5RWebNp6IOcPCk0F1K7G-O5dvw1xUZg?usp=drive_link) \| [Baidu](https://pan.baidu.com/s/1i6J0--9afKEfCcdG433cYA?pwd=k5n5) |
| ISIC2016 | [Google Drive](https://drive.google.com/drive/folders/1iYUL0rkF_DtyvwihxT85M0CIplOE2IKY?usp=drive_link) \| [Baidu](https://pan.baidu.com/s/1b92GAlCSlR5gHgSBS0uKEQ?pwd=zq49) |
| ISIC2017 | [Google Drive](https://drive.google.com/drive/folders/1sh6uaLVyH0bmvxqJEsQUWPLoa3i5bpbr?usp=drive_link) \| [Baidu](https://pan.baidu.com/s/17Q2JxxURJlWzwidpjuIpJA?pwd=djv5) |
| ISIC2018 | [Google Drive](https://drive.google.com/drive/folders/1cexpIVzU7fw0lC9DlfnYn7ylt0e5aI4h?usp=drive_link) \| [Baidu](https://pan.baidu.com/s/1PJFoAUBH-mNKxZzBDCqP1g?pwd=c4id) |
| COVID-19 | [Google Drive](https://drive.google.com/drive/folders/1UcwrxcgHxKLeK35at89YLxF5z2C3p3fd?usp=drive_link) \| [Baidu](https://pan.baidu.com/s/1OJsdB3bGVYqommWEhYqGPw?pwd=rnc3) |
| BUSI | [Google Drive](https://drive.google.com/drive/folders/12BvFptZuMUo41MgTDR7PXCMjynBaBPxk?usp=drive_link) \| [Baidu](https://pan.baidu.com/s/1lUQrc-3OZNDbmtVGmzG20g?pwd=5v7i) |
| BRISC2025 | [Google Drive](https://drive.google.com/drive/folders/1KGfjMENdNe31JQwF6o8Ktu_jFhra5HfD?usp=drive_link) \| [Baidu](https://pan.baidu.com/s/1uN1HFV9gI0k-YNeHbHf8bg?pwd=wv38) |

*Download the predictions via Google Drive or Baidu Netdisk and place them under the `prediction_result` directory to evaluate the BRCC-Net results.*

## Citation

If you use the currently released materials, please acknowledge this work. **The entry below is temporary** and will be replaced with the final bibliographic citation after publication.

```bibtex
@unpublished{qiao2026brccnet,
  title  = {Boundary-Region Collaborative Constraint Network with Frozen Edge Priors for Medical Image Segmentation},
  author = {Qiao, Ya-Kun and Liu, Guang-Hai and Guo, Ming-Yu and Zhang, Bo-Jian and Li, Zuoyong},
  year   = {2026},
  note   = {Manuscript under submission and review}
}
```

Please also cite the **original publications of any datasets** used in your experiments.

## Acknowledgments and Contact

We thank the creators of the public medical imaging datasets and the authors of relevant open-source segmentation frameworks.

**Corresponding author:** Ya-Kun Qiao  
**E-mail:** [yakun_qiao2019@163.com](mailto:yakun_qiao2019@163.com)

---

