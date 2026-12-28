# Unlearning methods studied

- **Gradient ascent:** maximize loss on the forget set. Risk: retain-set performance may drop.
- **CHIP:** removes only target-specific components by subtracting information shared with sibling nodes. Steps: collect activations, select target neurons, compute sibling-differential directions, aggregate with SVD, project to forget. Used in the MedForget benchmark.
- **SISA:** shard the data, train isolated models, train in slices with checkpoints, aggregate predictions at inference.
- **Forget-MI:** multimodal unlearning with four weighted losses that push forget image/text embeddings away from the original model's outputs on perturbed inputs, and keep retain embeddings close to it.
