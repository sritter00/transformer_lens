### What We Find
Based on the heatmap visualizations and token predictions, we observe a few key patterns:
* **Early Layers:** The Standard Logit Lens often outputs gibberish or heavily favors high-frequency structural tokens (like "the" or punctuation). The Tuned Lens, however, is able to extract much more meaningful predictions earlier in the network, showing that the model is already forming concepts before they are aligned with the final vocabulary space.
* **Middle Layers:** This is where factual recall typically occurs. Both lenses start to narrow in on the correct conceptual category, but the Tuned Lens usually converges on the final answer a few layers earlier than the standard approach.
* **Final Layers:** Both lenses converge perfectly, as the residual stream is now formatted to be natively decoded by the final unembedding matrix.

### Why This is Useful
* **Opening the Black Box:** Lenses allow us to treat the LLM as a transparent pipeline rather than an opaque matrix. We can pinpoint exactly *where* in the network a specific fact is retrieved or a decision is made.
* **Debugging Hallucinations:** A tuned lens can show us if the model actually "knew" the correct fact in early layers but overwrote it later due to poor attention heads or conflicting biases.
* **Understanding Model Architecture:** It helps prove that transformers process information hierarchically—starting with shallow syntax in early layers, moving to semantic meaning in the middle, and finalizing output formatting at the end.

### What Problems it Has
* **The "Decoding" Assumption (Standard Lens):** The standard logit lens assumes that intermediate representations share the exact same basis as the final layer. This is mathematically flawed; early layers do not natively "speak" in the vocabulary space.
* **Computation and Overfitting (Tuned Lens):** Training a tuned lens requires running thousands of forward passes and optimizing a separate linear layer for every single transformer block. Furthermore, a tuned lens can easily overfit to its specific training dataset.
* **The "Observer Effect":** There is an ongoing debate in interpretability about whether a Tuned Lens is simply "translating" the hidden state, or if the affine transformation itself is doing extra computation that the model didn't actually do.