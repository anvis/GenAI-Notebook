
Input tokens are generally cheaper and faster to process than output tokens. 
Generating a long response typically takes more time than processing a large input and producing a short response.

Input tokens are processed in parallel during the prefill phase, whereas output tokens are generated sequentially during the decoding phase. 
As a result, output tokens generally have a higher computational cost and greater impact on response latency than input tokens.

---

Temperature controls randomness during token generation in Large Language Models. Lower temperatures favor high-probability tokens, producing more focused and consistent responses, while higher temperatures increase the likelihood of selecting less probable tokens, producing more diverse outputs.

At temperature 0, the model generally selects the highest-probability token (greedy decoding). However, **temperature 0 does not guarantee deterministic output**, because floating-point computations, GPU execution, and backend changes can introduce variations. Temperature controls sampling randomness, not complete system-level determinism.

The supported temperature range depends on the model and provider. Common values range from 0 to 2, with lower values preferred for predictable tasks and higher values useful for creative generation.

---

### KV Cache (Key-Value Cache)

**KV Cache** is an optimization technique used during LLM inference to speed up token generation by avoiding repeated calculations. LLMs generate text one token at a time, and the self-attention mechanism uses **Query (Q), Key (K), and Value (V)** vectors to determine which previous tokens are relevant. Without KV Cache, the model repeatedly recalculates attention representations for previously processed tokens. With KV Cache, the model stores the previously calculated **K and V vectors** for each Transformer attention layer and reuses them when generating subsequent tokens. Only the current token's Q, K, and V need to be calculated, because previous Queries are not required for the current attention calculation. During the **prefill phase**, the model processes the input prompt and builds the KV Cache. During the **decode phase**, it reuses cached K and V vectors, calculates new ones, and appends them to the cache as tokens are generated. This reduces computation and improves inference speed, but consumes additional memory that grows with the context length. KV Cache is temporary computational memory, not permanent LLM knowledge or conversational memory. It is **enabled by default in most modern LLM inference frameworks**. In Hugging Face Transformers, it can be disabled using `use_cache=False` in `model.generate()`. In OpenAI and Azure OpenAI, internal KV caching is managed by the provider without a publicly documented option to disable it. In vLLM, prefix caching can be disabled separately, but that does not disable the normal KV Cache used during token generation.

---
