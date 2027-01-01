**EN** | [RU](README.ru.md)

# Local Russian text-to-speech and audio quality control

[← Back to Helpers](../../README.md) · [Speech Recognition](../speech-recognition/README.md) · [Unsloth Creative Studio](../unsloth-creative-studio/README.md)

A local narration pipeline combines speech synthesis, explicit pronunciation corrections, speech recognition and loudness processing. It can be used to prototype narration for educational recordings and other permitted projects without billing from a cloud TTS API.

## Components

| Tool | Purpose | Resource |
| --- | --- | --- |
| F5-TTS_RUSSIAN | Russian text-to-speech with controllable stress | [Model card](https://huggingface.co/Misha24-10/F5-TTS_RUSSIAN), [original F5-TTS](https://github.com/SWivid/F5-TTS), [Russian stress-aware fork](https://github.com/mikhail2013ru/F5-TTS-RUS) |
| Pronunciation dictionary | Correct specific names, places, acronyms and ambiguous stress before synthesis | Project-specific script, e.g. `stress_ru.py`; exact original script not identified. [RUAccent](https://github.com/Den4ikAI/ruaccent) is a documented alternative. |
| faster-whisper | Local transcription with per-word start/end positions and confidence estimates | [GitHub](https://github.com/SYSTRAN/faster-whisper) |
| FFmpeg loudnorm | Normalize integrated loudness | [Filter documentation](https://ffmpeg.org/ffmpeg-filters.html#loudnorm) |

## Pipeline

1. Prepare a plain-text script and an authorized voice sample with its matching transcript if the chosen TTS checkpoint requires one.
2. Apply a reviewed pronunciation dictionary. The Russian model card documents placing `+` before a stressed vowel, e.g. `молок+о`. Validate names and context-dependent homographs.
3. Synthesize audio in segments using the matching F5-TTS checkpoint and upstream inference instructions.
4. Transcribe each generated segment with faster-whisper. Compare the normalized recognized words with the expected script, flag omissions or mismatches and listen to suspicious timestamps. ASR confidence is not a calibrated measure of pronunciation, and correct text can conceal an incorrect stress or voice artifact.
5. Regenerate defective segments, listen to the assembled narration and normalize its loudness.

## Example: word-level QA

With a compatible CPU/GPU environment, install faster-whisper and use this illustrative snippet:

```bash
pip install faster-whisper
```

```python
from faster_whisper import WhisperModel

model = WhisperModel("small", device="cpu", compute_type="int8")
segments, _ = model.transcribe(
    "narration.wav", language="ru", word_timestamps=True
)

for segment in segments:
    for word in segment.words or []:
        print(f"{word.start:.2f}-{word.end:.2f}: {word.word} "
              f"(confidence={word.probability:.2f})")
```

Compare against the intended text, then review each flagged portion manually. For GPU acceleration, use the CUDA/backend versions in the repository's installation guide.

## Example: loudness normalization

```bash
ffmpeg -i narration.wav -af "loudnorm=I=-16:TP=-1.5:LRA=11" -ar 48000 normalized.wav
```

This single-pass example targets -16 LUFS integrated, with a -1.5 dBTP true-peak ceiling and an LRA target of 11 LU. For more precise file-based delivery, use the documented two-pass process and measure the final output. -16 LUFS is an example target, not a universal platform specification.

## Hardware and licenses

- The source post reports using an RTX 2080. This is an anecdotal configuration, not a verified minimum or a throughput benchmark. Model variant, VRAM and software dependencies affect feasibility.
- F5-TTS_RUSSIAN's model card lists **CC BY-NC 4.0**, restricting commercial use. Code and weights have different licenses. Review each component, voice consent and rights before using outputs commercially; do not assume that locally generated audio is commercially licensed.
- Local processing avoids per-minute cloud fees but consumes hardware resources, electricity and time.
- The examples are illustrative, not end-to-end benchmarked.

Discovery: public Threads post by @iamtyky describing F5-TTS_RUSSIAN, `stress_ru.py`, faster-whisper and -16 LUFS. Upstream resources listed above substantiate the available tools; the original dictionary file was not provided.
