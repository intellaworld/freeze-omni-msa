# Results

All results are on the held-out test set, evaluated turn by turn.

## Speech understanding, generation and latency (descriptive)

| System | Und. CER (%) | Und. WER (%) | Gen. CER (%) | Gen. WER (%) | Latency (s) |
|---|---|---|---|---|---|
| E2E – Dynamic chunk | 2.89 | 7.50 | 12.02 | 21.04 | 0.349 |
| E2E – Fixed chunk | 2.58 | 6.67 | 9.84 | 18.77 | 0.331 |
| Cascade (non-streaming) | 13.43 | 23.50 | 21.96 | 23.73 | 11.852 |

## Content quality (GPT-5.4 judge)

| System | Relevance Acc. (%) | Hallucination (%) | Mean Relevance (%) | Mean Similarity |
|---|---|---|---|---|
| E2E – Dynamic chunk | 98.95 | 1.05 | 78.86 | 64.29 |
| E2E – Fixed chunk | 97.89 | 2.11 | 76.11 | 63.82 |
| Cascade | 98.95 | 1.05 | 85.81 | 69.05 |

Pairwise tests on mean relevance:

| Comparison | Mean Diff. | t-test p | Wilcoxon p | Significant |
|---|---|---|---|---|
| E2E-dynamic vs. E2E-fixed | −2.76 | 0.293 | 0.087 | No |
| E2E-dynamic vs. Cascade | +6.95 | 0.009 | 0.013 | Yes |
| E2E-fixed vs. Cascade | +9.71 | < 0.001 | < 0.001 | Yes |

## Human ratings (MOS, 1–5)

| System | Naturalness | Intelligibility | Prosody |
|---|---|---|---|
| E2E – Dynamic chunk | 3.232 | 4.337 | 3.695 |
| E2E – Fixed chunk | 3.232 | 3.200 | 3.768 |
| Cascade | 3.368 | 4.674 | 4.484 |

- **Naturalness:** no pair differs (p ≥ 0.068).
- **Intelligibility:** all pairs differ (p ≤ 0.0019).
- **Prosody:** the cascade is highest (p < 0.001).

**CMOS** (positive favors fixed-chunk):
- Raters prefer the cascade over fixed-chunk (−1.537, p < 0.001).
- Dynamic vs. fixed shows no preference (+0.190, p = 0.301).

## How to read these results

| Asymmetry in the setup | Favors | Result affected | How to read it |
|---|---|---|---|
| E2E speech modules were fine-tuned on the test voice; the cascade first hears it at test | E2E | WER and CER | The gap is inflated; compare relatively |
| E2E prompt embeddings were trained on the corpus task; the cascade had none | E2E | Relevance | The cascade leads despite this |
| The cascade does not stream | E2E | Latency | Describes this build, not cascades in general |
| Intella Voice also transcribes every system's output | Unclear | Generation WER | A relative comparison only |
| A single GPT-5.4 judge saw the systems in a fixed A/B/C order | Unclear | Relevance | Needs a second judge and random order |
| Only five raters; tests use item-level means | Neither | Human ratings | Significance is over items, not raters |

**Conclusion:** on this benchmark, the frozen-LLM approach trades some relevance and speech quality for lower latency. It is a reasonable low-latency alternative to cascaded pipelines for MSA, not a replacement.
