# Structured Output Fine-Tuning: Llama 3.2

This repository contains the dataset, schemas, evaluations, and analysis for fine-tuning Llama 3.2 3B to reliably extract structured JSON from unstructured business documents (invoices and purchase orders) using LlamaFactory.

## Directory Structure
- `schema/`: Defines the exact JSON schemas for the extraction (`invoice_schema.md`, `po_schema.md`).
- `data/`: Contains the curated 80-example `curated_train.jsonl` dataset and the manual `curation_log.md`.
- `eval/`: Contains the baseline and fine-tuned evaluations, comparing parse success rates.
  - `failures/`: Detailed failure analysis of the fine-tuned model.
- `prompts/`: Prompt engineering experiments on the base model.
- `screenshots/`: LlamaFactory configuration and loss curve images.
- `training_config.md`: Justification for LoRA hyperparameters.
- `report.md`: Final analysis comparing prompting vs fine-tuning.
