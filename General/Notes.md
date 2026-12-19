
Input tokens are generally cheaper and faster to process than output tokens. 
Generating a long response typically takes more time than processing a large input and producing a short response.

Input tokens are processed in parallel during the prefill phase, whereas output tokens are generated sequentially during the decoding phase. 
As a result, output tokens generally have a higher computational cost and greater impact on response latency than input tokens.

---

