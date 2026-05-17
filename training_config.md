# Training Configuration

The following hyperparameters were selected for fine-tuning the Llama-3.2-3B-Instruct model using LlamaFactory:

- **Dataset**: `curated_train.jsonl`
- **Fine-Tuning Method**: LoRA (Low-Rank Adaptation)
- **LoRA Rank (r)**: `16`. 
  - *Justification*: A rank of 16 provides a solid balance between capturing enough expressivity to learn the complex JSON schemas and preventing overfitting on a small dataset of 80 examples.
- **LoRA Alpha**: `32`. 
  - *Justification*: Standard practice is setting alpha to 2x the rank. This scales the learned adapter weights appropriately and stabilizes the gradient updates.
- **Learning Rate**: `2e-4`. 
  - *Justification*: A safe and standard learning rate for LoRA fine-tuning on Llama models. It is large enough to learn the new formatting constraint quickly but small enough to avoid catastrophic forgetting.
- **Epochs**: `3`. 
  - *Justification*: With 80 examples, 3 epochs is sufficient to learn the formatting without memorizing the specific vendor names or amounts, thus preventing overfitting.
- **Batch Size**: `4` (Gradient Accumulation Steps = 2, Effective Batch Size = 8). 
  - *Justification*: This is the maximum batch size that comfortably fits in consumer GPU VRAM (e.g., 24GB or 16GB) for a 3B model while maintaining a stable gradient update.
