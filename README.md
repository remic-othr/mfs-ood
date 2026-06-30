# MFS-OOD: Distribution-Aware Feature Selection for Post-hoc Out-of-Distribution Detection

| :exclamation: This repository contains the code for **Distribution-Aware Feature Selection for Post-hoc Out-of-Distribution Detection**. It is based on [OpenMIBOOD](https://github.com/remic-othr/OpenMIBOOD), which itself extends [OpenOOD](https://github.com/Jingkang50/OpenOOD). If you use this repository, please cite the MFS-OOD paper, [OpenMIBOOD](https://openaccess.thecvf.com/content/CVPR2025/html/Gutbrod_OpenMIBOOD_Open_Medical_Imaging_Benchmarks_for_Out-Of-Distribution_Detection_CVPR_2025_paper.html), and the original OpenOOD benchmarks. |
|-----------------------------------------|

## Overview

Post-hoc out-of-distribution (OOD) detectors are attractive because they can be applied to already trained models without retraining. However, many feature-based OOD detectors operate on the full penultimate feature representation and implicitly treat all dimensions as equally useful.

This repository implements **Marginal Feature Selection (MFS)** for post-hoc OOD detection. MFS ranks feature dimensions by how strongly their in-distribution (ID) and proxy-OOD feature distributions differ. The default ranking metric is the **Wasserstein-1 distance**. The highest-ranking dimensions are retained, and the original OOD detector is then applied unchanged in this reduced feature space.

MFS is designed as a lightweight add-on for existing feature-based detectors:

- **kNNMFS**: k-nearest-neighbor OOD detection with marginal feature selection.
- **MDSMFS**: Mahalanobis-distance OOD detection with marginal feature selection.
- **MDS++MFS**: MDS++ with marginal feature selection and normalized features.

The method requires no retraining and does not modify the base detector's scoring function.

## Method Summary

MFS consists of a one-time setup step before evaluation:

1. Extract ID training features from the pretrained classifier.
2. Construct proxy-OOD samples using cross-domain mixup
3. Extract proxy-OOD features.
4. Compute a feature-wise discrepancy score between ID and proxy-OOD distributions.
5. Select the top fraction `alpha` of feature dimensions.
6. Run the base detector in the selected feature subspace.

```text
x_ood = r * x_id + (1 - r) * x_cross_domain,
r in {0.25, 0.5, 0.75}
```

This produces proxy shifts without requiring curated OOD validation data from the target deployment domain.

## Repository Context

This repository is derived from **OpenMIBOOD**, which provides medical imaging benchmarks for OOD detection. OpenMIBOOD is itself based on **OpenOOD**. This repository keeps the OpenMIBOOD benchmark structure and adds the MFS-based postprocessors used in the new paper.

The relevant new postprocessors are:

```text
openood/postprocessors/knn_mfs_postprocessor.py
openood/postprocessors/mds_mfs_postprocessor.py
openood/postprocessors/mdspp_mfs_postprocessor.py
```

---

## Citation

If you find this repository useful, please cite the MFS-OOD paper and the underlying benchmark papers.

```bibtex
@misc{gutbrod_distribution_aware_mfs,
  author = {Gutbrod, Max and Rauber, David and Palm, Christoph},
  title = {Distribution-Aware Feature Selection for Post-hoc Out-of-Distribution Detection},
  note = {Manuscript},
  TODO
}
```

```bibtex
@InProceedings{gutbrod2025openmibood,
  author    = {Gutbrod, Max and Rauber, David and Nunes, Danilo Weber and Palm, Christoph},
  title     = {OpenMIBOOD: Open Medical Imaging Benchmarks for Out-Of-Distribution Detection},
  booktitle = {Proceedings of the Computer Vision and Pattern Recognition Conference (CVPR)},
  month     = {June},
  year      = {2025},
  pages     = {25874-25886}
}
```

Also cite OpenOOD and all datasets used in your experiments.
