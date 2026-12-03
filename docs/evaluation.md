# Evaluation protocol

All three systems (E2E dynamic-chunk, E2E fixed-chunk, and the cascade) are evaluated on the same held-out test set, turn by turn.

## 1. Automatic metrics

**Speech understanding: WER and CER on the question audio.**
- For the E2E system, the transcript comes from the stage-2 encoder checkpoint in transcription mode. This is valid because the encoder and adapter are frozen and unchanged in stage 3.
- For the cascade, the transcript comes from Intella Voice.

**Speech generation: WER and CER on the answer audio.**
- The generated answer audio is back-transcribed with Intella Voice and compared with each system's own answer text before synthesis.
- Because Intella Voice is also the cascade's recognizer, these numbers are comparisons between systems, not absolute error rates.

WER = (S + D + I) / N × 100, and CER = character edit distance / reference characters × 100.

**Latency: time from the end of the question audio to the first output.**
- For the E2E system, this is the time to the first speech token.
- For the cascade, it is the ASR time, plus the full LLM answer, plus Zilla's first audio chunk. The cascade does not stream.

## 2. LLM-as-judge (GPT-5.4)

Systems are anonymized as A, B and C. The judge sees the question, with the reference answer given as context only.

| Output | Definition |
|---|---|
| Relevance score | 0–100. 100 means fully relevant and consistent, 50–99 partially relevant, 1–49 weakly relevant, 0 irrelevant. |
| Hallucinated / correct | "Hallucinated" means a score of 0 (off-topic or nonsensical). It measures topical relevance, not factual accuracy. |
| Relevance accuracy | The percentage of answers scored above 0 |
| Hallucination rate | The percentage of answers scored exactly 0 |
| Mean relevance | The average score |
| Mean similarity | Cosine similarity between `text-embedding-3-large` embeddings of the question and the answer, independent of the judge |

## 3. Human evaluation

Five native MSA raters, blind to the system, rated the speech quality of each system's output. They did not rate content.

| Scale | 1 | 5 |
|---|---|---|
| Naturalness | Very artificial | Sounds like natural human speech |
| Intelligibility | Most words not understood | Every word clear without effort |
| Prosody | Broken into individual words | Normal conversational flow |

Ratings are averaged into an item-level MOS.

**CMOS (−3 to +3)** was collected for two pairs: dynamic vs. fixed, and fixed vs. cascade. Scores are reported so that a positive value favors the fixed-chunk system.

## 4. Statistics

- A paired t-test over test items is run on relevance scores and on item-level MOS. A Wilcoxon signed-rank test is used as a robustness check, and it agreed with the t-test in all 12 comparisons.
- CMOS is tested against 0 with a one-sample t-test.
- The significance threshold is Bonferroni-corrected to α = 0.05/3 ≈ 0.0167, with the uncorrected 0.05 also reported.
- The tests do not model individual listeners, and a non-significant result does not mean the systems are equivalent.
