

## Performance Evaluation

### Classification Results

- Top-1 prediction: Egyptian cat
- Top-1 confidence: 67.24%
- Inference time: 23.89 ms

### Top-5 Predictions

1. Egyptian cat: 67.24%
2. Tabby cat: 22.39%
3. Tiger cat: 9.61%
4. Lynx: 0.30%
5. Persian cat: 0.04%

### Attention Masking Validation

- Original confidence: 67.24%
- High-attention masked confidence: 18.72%
- Low-attention masked confidence: 55.99%
- High-attention confidence drop: 48.52 percentage points

Masking high-attention patches caused a larger reduction
in prediction confidence than masking low-attention patches.

This is a single-image diagnostic experiment, not a
general accuracy or causal-importance measurement.
