
Input tokens are generally cheaper and faster to process than output tokens. 
Generating a long response typically takes more time than processing a large input and producing a short response.

Input tokens are processed in parallel during the prefill phase, whereas output tokens are generated sequentially during the decoding phase. 
As a result, output tokens generally have a higher computational cost and greater impact on response latency than input tokens.

---

Temperature controls randomness during token generation in Large Language Models. Lower temperatures favor high-probability tokens, producing more focused and consistent responses, while higher temperatures increase the likelihood of selecting less probable tokens, producing more diverse outputs.

At temperature 0, the model generally selects the highest-probability token (greedy decoding). However, **temperature 0 does not guarantee deterministic output**, because floating-point computations, GPU execution, and backend changes can introduce variations. Temperature controls sampling randomness, not complete system-level determinism.

The supported temperature range depends on the model and provider. Common values range from 0 to 2, with lower values preferred for predictable tasks and higher values useful for creative generation.
