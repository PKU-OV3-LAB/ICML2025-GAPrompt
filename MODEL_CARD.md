---
language:
- en
tags:
- arxiv:2505.04119
- point-cloud
- point-cloud-classification
- visual-prompting
- parameter-efficient-fine-tuning
library_name: pytorch
---

# GAPrompt: Geometry-Aware Point Cloud Prompt for 3D Vision Model

Point cloud classifiers group points before embedding them. GAPrompt changes the geometry at this early stage: a shared set of learnable points augments each shape, an instance-conditioned shift adjusts observed points, and Prompt Propagation carries geometry into the frozen network.

[ICML 2025 paper](https://proceedings.mlr.press/v267/ai25a.html) · [arXiv](https://arxiv.org/abs/2505.04119) · [Project](https://pku-ov3-lab.github.io/ICML2025-GAPrompt/) · [Code](https://github.com/PKU-OV3-LAB/ICML2025-GAPrompt)

## Model and weight availability

The authors publish 12 task-tuned checkpoints across Point-MAE, ReCon and Point-FEMAE, with four classification settings per backbone. [Download checkpoints, configurations and logs](https://github.com/PKU-OV3-LAB/ICML2025-GAPrompt#checkpoint-release). Upstream pretraining files initialize training and are separate from these models.

This card documents the implementation and its release status. No model binary is hosted in this card repository.

## Intended use and evaluation

Table 1 · Overall accuracy (%), no test-time voting. Compare methods within a backbone. Percentages of trainable parameters use the corresponding full backbone as denominator.

| Backbone | Method | Trainable (%) | PB_T50_RS | ModelNet40 |
| --- | --- | --- | --- | --- |
| Point-MAE | Full fine-tuning | 100 | 85.18 | 93.2 |
| Point-MAE | GAPrompt | 2.71 | 85.57 | 94.2 |
| Point-FEMAE | Full fine-tuning | 100 | 90.22 | 94.0 |
| Point-FEMAE | GAPrompt | 2.19 | 90.67 | 94.5 |

The ICML paper evaluates object classification. GSModel60, uCO3D80, the instance-specific Keypoint Prompter and the broader segmentation experiments belong to the journal extension.

## Reproduction

[Quick start and configuration](https://github.com/PKU-OV3-LAB/ICML2025-GAPrompt#quick-start) · [Machine-readable results](https://github.com/PKU-OV3-LAB/ICML2025-GAPrompt/blob/main/docs/data/results.json)

## Citation

```bibtex
@InProceedings{pmlr-v267-ai25a,
  title = {{GAP}rompt: Geometry-Aware Point Cloud Prompt for 3{D} Vision Model},
  author = {Ai, Zixiang and Liu, Zichen and Lei, Yuanhang and Cui, Zhenyu and Zou, Xu and Zhou, Jiahuan},
  booktitle = {Proceedings of the 42nd International Conference on Machine Learning},
  pages = {796--808},
  year = {2025},
  editor = {Singh, Aarti and Fazel, Maryam and Hsu, Daniel and Lacoste-Julien, Simon and Berkenkamp, Felix and Maharaj, Tegan and Wagstaff, Kiri and Zhu, Jerry},
  volume = {267},
  series = {Proceedings of Machine Learning Research},
  month = {13--19 Jul},
  publisher = {PMLR},
  pdf = {https://raw.githubusercontent.com/mlresearch/v267/main/assets/ai25a/ai25a.pdf},
  url = {https://proceedings.mlr.press/v267/ai25a.html}
}
```
