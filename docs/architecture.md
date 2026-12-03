# Architecture

The framework compares two speech-to-speech systems. Both are built on **the same pre-trained Qwen2-7B-Instruct checkpoint**, with no text fine-tuning, the same settings, and temperature 1.0.

```
End-to-end (Freeze-Omni MSA)
  question audio → speech encoder → adapter ─┐                              ┌→ prefix decoder → NAR/AR decoder → codec → answer audio
                                             ├→ Qwen2-7B-Instruct (frozen) ─┤
  learned prompt embeddings ─────────────────┘                              └ (hidden states, 3,584 → 896)

Cascade (non-streaming baseline)
  question audio → Intella Voice ASR → text → Qwen2-7B-Instruct (frozen) → full answer text → Zilla TTS → answer audio
```

## Frozen backbone

- **LLM:** Qwen2-7B-Instruct, a decoder-only transformer pre-trained on a multilingual corpus that includes Arabic. It has a hidden size of 3,584.
- **Frozen:** the model is loaded once, put in `eval()` mode, and set to `requires_grad = False` throughout. Only the speech modules around it are trained.

## Speech input (encoder + adapter)

| Component | Setting |
|---|---|
| Front-end | Convolutional subsampling, 4× downsampling |
| Encoder | 12-layer Transformer, 8 heads, 256-dim attention. The original Freeze-Omni uses 24 layers, which is too many for this data scale. |
| Chunking | **Fixed-chunk:** chunk size 4 (160 ms) in both training and decoding. **Dynamic-chunk:** variable chunk size up to 16 (640 ms) in training, which allows flexible inference. |
| Adapter | Projects encoder output into the LLM embedding space (3,584-dim). |
| Prompt embeddings | Trainable vectors that make the frozen LLM answer spoken questions instead of transcribing them. |

## Speech output (decoder + codec)

| Component | Setting |
|---|---|
| Codec | Single-codebook, TiCodec-based: 1,024 codes, 40 tokens/s, 24 kHz audio |
| NAR + AR decoders | Hidden size 896, in a VALL-E-style token decoder |
| Text projection | A trainable linear layer projects LLM token embeddings from 3,584 to 896 dimensions. |
| Prefix decoder | Takes LLM contextual hidden states through a linear projection and prefix layers, and feeds the result as a KV-cache prefix to the NAR decoder. This aligns training with inference. |

## Duplex turn-taking (inherited from Freeze-Omni)

A lightweight classification head on the LLM's last layer predicts, per chunk, whether the user has finished speaking or is interrupting. It is trained without changing LLM parameters. Note that the paper's evaluation is **turn-based**, not live full-duplex.

## Cascade baseline

| Stage | Component | Notes |
|---|---|---|
| ASR | Intella Voice | Proprietary. Trained on about 30k h of dialectal Arabic and MSA, with about 8% WER and 5% CER on its internal test set. Not adapted to the corpus or voice. |
| LLM | Qwen2-7B-Instruct | Same checkpoint and settings as the end-to-end system. |
| TTS | Zilla (TTS component only) | Proprietary black box, used without streaming. Synthesis starts only after the LLM has generated the full answer. Uses one voice for all outputs. |

Intella Voice and Zilla are proprietary production components developed at Intella, the authors' affiliation.
