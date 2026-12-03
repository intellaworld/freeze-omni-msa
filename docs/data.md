# Data

## Sources

The text question-answer pairs come from three Arabic instruction datasets:

| Dataset | Description |
|---|---|
| [Alpaca-Arabic](https://huggingface.co/datasets/arbml/alpaca_arabic) | Arabic translation of Stanford Alpaca |
| Evol-Instruct-Arabic | Arabic translation of Evol-Instruct-70k (AceGPT project) |
| [CIDAR](https://huggingface.co/datasets/arbml/CIDAR) | Culturally aligned Arabic instructions, human-reviewed |

## Text normalization

1. Strip punctuation and collapse whitespace.
2. Transliterate non-Arabic words into Arabic script.
3. Spell out numerals as Arabic words.
4. Remove diacritics (tashkeel, tatweel, and so on).

## Speech synthesis

The audio was generated with Microsoft Edge TTS ([edge-tts](https://github.com/rany2/edge-tts)) using the single voice `ar-EG-SalmaNeural`, for both questions and answers.

| | Hours |
|---|---|
| Questions | 523.3 |
| Answers | 1,591.8 |
| **Total** | **2,115** |

The split is 90% train and 10% held-out test. All results are on the held-out test set, evaluated turn by turn.

## Limitations

- **Single synthetic voice.** The end-to-end speech modules are fine-tuned on this voice, while the cascade first hears it at test time. The evaluation is therefore not speaker-independent.
- **No diacritics or diglossia modeling.** An Egyptian-locale voice reads undiacritized MSA, and the data contains no dialect or code-switching.
- **Small scale.** 2,115 h is far below the 110k h used to pre-train the original Freeze-Omni.
