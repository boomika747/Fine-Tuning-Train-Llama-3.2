# Before vs. After Fine-Tuning

| metric | baseline (base model) | post fine-tuning |
|---|---|---|
| parse success rate | 0% (0/20) | 75% (15/20) |
| avg key accuracy | 11% | 97% |
| avg value accuracy | 30% | 99% |
| responses with markdown fences | 7 | 0 |
| responses with prose preamble | 5 | 0 |
| responses with wrong schema keys | 20 | 5 |

## Analysis
Fine-tuning effectively eradicated the formatting issues (markdown and prose) that plagued the baseline model. While 5 examples failed the strict parse success check, the failures were minor schema drift (missing an optional key completely rather than outputting `null`, or using `po_num` instead of `po_number`) rather than total structural collapse.
