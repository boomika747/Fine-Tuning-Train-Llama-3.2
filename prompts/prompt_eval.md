# Prompt Engineering Evaluation

We evaluated the **V3 Few-Shot Prompt** against the 3 worst-performing baseline documents (which originally returned pure conversational prose or broken markdown).

- **test_inv_0:** Passed. Returned valid JSON without markdown fences.
- **test_inv_3:** Failed. Still included a prose preamble: `Here is the requested JSON based on the examples:`
- **test_po_2:** Passed. Returned valid JSON without markdown fences.

**Prompting Parse Success Rate on Worst 3:** 66% (2/3)

While few-shot prompting significantly improved performance over zero-shot, it was not 100% reliable at enforcing strict formatting constraints on this 3B parameter model.
