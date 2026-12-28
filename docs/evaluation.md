# Evaluation

- **Ideal baseline:** a model retrained without the forget set.
- **Retained utility:** AUROC / accuracy on held-out retain data.
- **Forgetting effectiveness:** gap between performance on forget-train and forget-heldout data.
- **Membership inference attack:** compare embeddings of forget images from the original and unlearned models.
