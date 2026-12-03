# Training recipe

All training happens around a frozen LLM, on a single NVIDIA H100 PCIe.

## Speech encoder: three stages

| Stage | What is trained | Objective | LR |
|---|---|---|---|
| 1 | Encoder alone | Character-level Arabic ASR, CTC loss | 2e-4 peak, warmup-cosine |
| 2 | Encoder + adapter, connected to the frozen LLM with a special-token embedding | Speech → transcript text | 1e-4 |
| 3 | New prompt-embedding vectors (encoder and adapter frozen) | Answer spoken questions, cross-entropy on answer tokens only | 6e-4 |

Stage 1 uses AdamW with weight decay 0.01 and an effective batch size of 128 via gradient accumulation (8 steps).

## Speech decoder: three stages

| Stage | What is trained | Objective | LR |
|---|---|---|---|
| 1 | TiCodec-based codec | Reconstruction, codebook, commitment, and adversarial losses on 3-second segments of 24 kHz audio (the discriminator helps avoid codebook collapse) | — |
| 2 | NAR + AR decoders as a standalone TTS, plus a 3,584→896 linear layer on LLM token embeddings | Teacher forcing against stage-1 codec tokens | 5e-5 |
| 3 | Linear projection and prefix decoder layers (stage-2 decoders frozen) | Condition on the frozen LLM's hidden states for answer tokens | 5e-5 |

## Shared setup

| Setting | Value |
|---|---|
| Optimizer | AdamW, gradient clipping at max norm 5.0 |
| LR schedule | Warmup then cosine, 5% warmup |
| Weight decay (encoder) | Rises from 1e-6 to 1e-2 across stages, after early overfitting on small subsets |
| Batch size | 16 (input stage 1, output stage 1) down to 4 (input and output stages 2–3) |
| Early stopping | Patience of 10 epochs on validation loss, where supported |
| Epoch budget | 30–300, depending on stage |
| Trainable | Encoder, adapter, prompt embeddings, codec, speech decoder. The LLM is never trained. |

Reference values in YAML form are in [`configs/`](../configs).
