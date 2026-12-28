# SUS: Selective Unlearning System

Hospital-level machine unlearning for medical vision-language models: remove one hospital's contribution while preserving model utility, without full retraining. A team project with RAID, the AI Society of IIT Jodhpur.

**Status: ongoing. This repository holds project notes and preliminary results; code has not been added.**

## Preliminary results (CheXpert)
| Model | Stage | Forget F1 | Retain F1 | Forget AUROC | Retain AUROC |
|---|---|---|---|---|---|
| BiomedCLIP | Fine-tuned | 0.770 | 0.775 | 0.892 | 0.892 |
| BiomedCLIP | Unlearned | 0.340 | 0.683 | 0.462 | 0.750 |
| Qwen2-VL (2B) | Fine-tuned | 0.258 | 0.276 | 0.575 | 0.576 |
| Qwen2-VL (2B) | Unlearned | 0.256 | 0.276 | 0.568 | 0.581 |

BiomedCLIP forgot much of the target data at some cost to retained performance. Qwen2-VL showed almost no change.

## Notes
- [Datasets and baselines](docs/datasets.md)
- [Unlearning methods](docs/methods.md)
- [Evaluation](docs/evaluation.md)

No medical data or model weights are stored in this repository.
