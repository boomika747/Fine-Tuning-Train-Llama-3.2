# Prompt Engineering Iterations

## V1: Base Instruction
"Extract all invoice fields and return ONLY a valid JSON object. No explanation, no markdown, no code fences."

**Result:** The model still frequently produced markdown wrappers and conversational prose for about 70% of the baseline documents. 

## V2: Stricter format constraints
"You are a strict JSON API. Extract the fields into the precise JSON schema required. Output raw JSON only. DO NOT wrap in ```json."

**Result:** Slightly better. It stopped using conversational prose but still occasionally used markdown code fences, or hallucinated different JSON keys entirely.

## V3: Few-Shot Prompting
We added two complete Input-Output pairs directly into the prompt to demonstrate exactly what we meant by "strict JSON, no markdown".

```
You are a strict JSON parser. Output ONLY valid JSON matching the schema.

Example 1:
Input: Vendor: Acme, Total: 100 USD
Output: {"vendor": "Acme", "total": 100.0, "currency": "USD"}

Example 2:
Input: Vendor: Globex, Total: 200 EUR
Output: {"vendor": "Globex", "total": 200.0, "currency": "EUR"}

Now process this input:
<raw document text>
```

**Result:** Parse success improved significantly. The model mostly stopped using markdown fences, but it still struggled with edge cases (like omitting keys when the field was missing, instead of outputting `null`).
