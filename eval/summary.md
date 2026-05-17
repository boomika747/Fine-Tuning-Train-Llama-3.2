# Baseline Summary

**Baseline Parse Success Rate: 0.0%**

The base Llama 3.2 model completely failed to meet the strict parse success criteria (Valid JSON *AND* all required keys present). 

Key failure modes observed:
1. Reverting to conversational prose ("Here is the JSON...").
2. Wrapping outputs in markdown code fences (` ```json ... ``` `), which breaks strict JSON parsers.
3. Returning valid JSON, but hallucinating a simpler key structure rather than adhering to the required schema.
