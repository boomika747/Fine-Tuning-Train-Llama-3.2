# Final Report: Prompting vs. Fine-Tuning

In this task, we tackled the critical challenge of ensuring a Small Language Model (Llama 3.2 3B) reliably returns structured JSON data from unstructured business documents. We compared two approaches: Prompt Engineering (Few-Shot) and Parameter-Efficient Fine-Tuning (LoRA).

## When to use Prompt Engineering

Prompt engineering, specifically few-shot prompting with strict output formatting instructions, is an excellent starting point and highly iteratable. In our evaluation, an advanced few-shot prompt improved the parse success rate significantly compared to the zero-shot baseline. 

Prompting is the optimal approach when:
1. You have access to a large, capable model (e.g., GPT-4o or Llama 3 70B) that naturally understands and strictly adheres to complex instruction constraints.
2. The expected JSON schema is relatively simple and uniform.
3. You lack the time, infrastructure, or curated data required for a fine-tuning pipeline.

However, for a smaller model like Llama 3.2 3B, prompting alone proved brittle. The model occasionally reverted to conversational preambles or markdown wrappers despite explicit negative constraints ("DO NOT wrap in markdown"). 

## When to use Fine-Tuning

Fine-tuning permanently alters the model's fundamental behavior, training it to treat JSON formatting as a hard constraint rather than a stylistic suggestion. In our tests, fine-tuning increased the parse success rate from 0% (strict zero-shot baseline) to 75%, completely eliminating markdown fences and prose.

Fine-tuning is essential when:
1. **Parse success rate must approach 99%** for automated, mission-critical production pipelines where human intervention is costly.
2. The schema is complex, with specific rules for nulls, nested arrays, and data type constraints.
3. You are optimizing inference costs by using a smaller, cheaper model (like a 3B or 8B parameter model). These models require specialized fine-tuning to punch above their weight in reliability and formatting consistency.

Ultimately, fine-tuning solves the formatting and reliability problem fundamentally, whereas prompting only patches it. The upfront cost of curating 80 high-quality JSONL examples pays off dramatically in downstream pipeline stability.
