<div align="center">

# Freeze-Omni for Modern Standard Arabic

### A Comparative Evaluation of Frozen-LLM and Cascaded Speech-to-Speech Architectures

**NeurIPS 2026 Workshop on Real-Time Multimodal Conversational AI ([ReMuCAI](https://sites.google.com/view/remucai)) · Paris, 13 December 2026**

Omar Mansour · Eman Aboelela · Clara Nimr
Intella, Cairo, Egypt

[Paper (OpenReview)](https://openreview.net/forum?id=LRWr3ldU0S) · [Poster](docs/poster.pdf)

</div>

## Overview

There is relatively little research on Modern Standard Arabic (MSA) speech-to-speech systems compared with English and Chinese. This repository documents the framework from our paper, an adaptation of [Freeze-Omni](https://openreview.net/forum?id=s1EImzs5Id), a speech-to-speech architecture that keeps its LLM fully frozen, to MSA. We fine-tune it in a **fixed-chunk** and a **dynamic-chunk** mode on a 2,115-hour synthetic MSA question-answer speech corpus, and compare it with a non-streaming cascaded pipeline (ASR → LLM → TTS) that uses **the same frozen Qwen2-7B-Instruct**.

> This repository documents the framework (architecture, training recipe, data pipeline, evaluation protocol and results) as described in the paper. It does not contain source code or model weights.

To our knowledge, this is the first frozen-LLM system covering both speech understanding and speech generation for Arabic.

**Key findings**

- The end-to-end system is much faster to first output: **0.33–0.35 s** versus **11.85 s** for the non-streaming cascade.
- It has lower WER/CER on both understanding and generation, though it was fine-tuned on the test voice and the cascade was not.
- The cascade gives **more relevant answers** (mean relevance 85.81% vs. 78.86% dynamic and 76.11% fixed, significant) and **better intelligibility and prosody** as judged by human raters. Naturalness shows no significant difference.
- Lower WER did not mean better answers. The frozen-LLM approach is a reasonable **low-latency alternative to, not a replacement for**, cascaded pipelines for MSA at this data scale.

## Architecture

```
End-to-end (fixed chunk 160 ms, or dynamic chunk up to 640 ms)
  Speech in → Encoder + adapter ─┐                    ┌─ NAR/AR decoder + codec → Speech out
                                 ├→ Qwen2-7B-Instruct ┤
  (trained on corpus)            │  (frozen, shared)  │  (trained on corpus)
Cascade (non-streaming baseline) │                    │
  Speech in → Intella Voice ASR ─┘                    └─ Zilla TTS → Speech out
  (used as released)                                     (used as released)
```

**Speech encoder.** Conv subsampling (4×) followed by a 12-layer Transformer (8 heads, 256-dim attention), trained in three stages:
1. Character-level Arabic CTC ASR.
2. Encoder and adapter connected to the frozen LLM, trained to transcribe (adapter output is 3,584-dim).
3. Encoder and adapter frozen; trainable prompt embeddings teach the frozen LLM to answer spoken questions.

**Speech decoder.** Also three stages:
1. Single-codebook TiCodec-based codec (1,024 codes, 40 tokens/s, 24 kHz).
2. NAR and AR decoders (hidden size 896), trained as standalone TTS with teacher forcing.
3. A prefix decoder conditioned on the frozen LLM's hidden states, fed as a KV-cache prefix to the NAR decoder.

The LLM is never updated (`requires_grad = False`, `llm.eval()`). All training ran on a single NVIDIA H100 PCIe.

## Framework documentation

| Document | Contents |
|---|---|
| [Architecture](docs/architecture.md) | Frozen backbone, speech encoder and adapter, speech decoder and codec, cascade baseline |
| [Training recipe](docs/training-recipe.md) | Three-stage encoder and decoder training, optimizer and hyperparameters |
| [Data](docs/data.md) | Source datasets, normalization, Edge TTS synthesis, split, limitations |
| [Evaluation protocol](docs/evaluation.md) | WER/CER back-transcription, latency, GPT-5.4 judge, human MOS/CMOS, statistics |
| [Results](docs/results.md) | Full tables, significance tests, and how to read them |
| [Reference configs](configs/) | Paper hyperparameters in YAML (documentation only) |

## Results

Held-out test set, turn-based (not live full-duplex).

| System | Und. CER | Und. WER | Gen. CER | Gen. WER | Latency (s) |
|---|---|---|---|---|---|
| E2E – Dynamic chunk | 2.89 | 7.50 | 12.02 | 21.04 | 0.349 |
| E2E – Fixed chunk | **2.58** | **6.67** | **9.84** | **18.77** | **0.331** |
| Cascade (non-streaming) | 13.43 | 23.50 | 21.96 | 23.73 | 11.852 |

| System | Relevance Acc. (%) | Hallucination (%) | Mean Relevance (%) | Similarity |
|---|---|---|---|---|
| E2E – Dynamic chunk | **98.95** | **1.05** | 78.86 | 64.29 |
| E2E – Fixed chunk | 97.89 | 2.11 | 76.11 | 63.82 |
| Cascade | **98.95** | **1.05** | **85.81** | **69.05** |

| System | Naturalness | Intelligibility | Prosody |
|---|---|---|---|
| E2E – Dynamic chunk | 3.23 | 4.34 | 3.70 |
| E2E – Fixed chunk | 3.23 | 3.20 | 3.77 |
| Cascade | 3.37 | **4.67** | **4.48** |

Relevance was scored by a GPT-5.4 judge, with systems shown blind. Human ratings come from five native MSA raters on a 1–5 scale. Significance uses paired t-tests with Wilcoxon checks, at a Bonferroni-corrected α = 0.0167.

**Read with care:**
- The E2E modules were fine-tuned on the test voice; the cascade was not.
- Intella Voice also transcribes every system's output, so compare WER only relatively.
- The cascade does not stream, so the latency gap describes this build, not cascades in general.

See [Results](docs/results.md) for significance tests and the full asymmetry table.

## Limitations

- The data is a single synthetic voice.
- There is no diacritics or dialect modeling.
- The evaluation is turn-based only.
- 2,115 h is far below the 110k h used to pre-train the original Freeze-Omni.

Next steps are unseen human speakers, an optimized streaming cascade, more judges and raters, dialects, and live full-duplex.

## Citation

```bibtex
@inproceedings{mansour2026freezeomnimsa,
  title     = {Freeze-Omni for Modern Standard Arabic: A Comparative Evaluation of Frozen-LLM and Cascaded Speech-to-Speech Architectures},
  author    = {Mansour, Omar and Aboelela, Eman and Nimr, Clara},
  booktitle = {NeurIPS 2026 Workshop on Real-Time Multimodal Conversational AI (ReMuCAI)},
  url       = {https://openreview.net/forum?id=LRWr3ldU0S},
  year      = {2026}
}
```

## Acknowledgements

Built on [Freeze-Omni](https://github.com/VITA-MLLM/Freeze-Omni) (Wang et al., ICML 2025) and [Qwen2](https://huggingface.co/Qwen/Qwen2-7B-Instruct).

## License

The documentation in this repository is licensed under [CC BY 4.0](LICENSE). Intella Voice and Zilla are proprietary Intella components and are not included.

Corresponding author: Eman Aboelela (eman.aboelela@intellaworld.com)
