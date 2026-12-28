# Datasets and baselines

| Dataset | Images | Annotations |
|---|---|---|
| CheXpert | 224,316 | 0 / 1 / -1 labels for 14 categories |
| NIH | 112,120 | Comma-separated disease list |
| OpenI | 7,470 | Text reports |

- Common diagnoses: Atelectasis, Cardiomegaly, Consolidation, Edema, Pleural Effusion
- Split: 70-20-10 (train, test, holdout), with stratified sampling

## Baseline performance (macro F1 / macro AUROC)
| Model | CheXpert | NIH | OpenI |
|---|---|---|---|
| BiomedCLIP | 0.41 / 0.706 | 0.503 / 0.760 | 0.445 / 0.751 |
| Qwen2-VL Instruct (2B) | 0.175 / 0.543 | 0.140 / 0.544 | 0.195 / 0.525 |

Also explored later: VQA-RAD, PadChest, and BRAX as a target for CHIP.
Follow each dataset's terms of use; never commit images, reports or patient metadata.
