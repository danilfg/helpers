**EN** | [RU](README.ru.md) | [Home](../../README.md)

# Qwen-Audio-4 — Live, ASR and TTS

Alibaba's cloud audio model family supports conversational agents, multilingual transcription and speech synthesis. The three models are separate services, not three modes of a single offline checkpoint.

| Model | Purpose | Key capabilities |
| --- | --- | --- |
| [Qwen-Audio-4-Live](https://www.qwencloud.com/models/qwen-audio-4-live) | Interactive speech agents | Full-duplex audio, interruptions, conversation while background tools execute |
| [Qwen-Audio-4-ASR](https://www.qwencloud.com/models/qwen-audio-4-asr) | Speech-to-text | 153 languages, code-switching, speaker labels and timestamps |
| [Qwen-Audio-4-TTS](https://docs.qwencloud.com/models/qwen-audio-4-tts) | Text-to-speech | Announced coverage of 138 languages, voice/style controls and multilingual narration |

The official [voice list](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-tts-voice-list) includes Russian and English; check supported combinations by voice and model, including accents and dialects.

## Independent benchmark snapshot (2026-12-31)

| Metric | Qwen-Audio-4 result |
| --- | ---: |
| [Artificial Analysis non-streaming ASR AA-WER](https://artificialanalysis.ai/speech-to-text/non-streaming/) | 1.58% |
| [TTS Controlled Voice English arena](https://artificialanalysis.ai/embed/text-to-speech-leaderboard/leaderboard/controlled-voice) | 1274 ± 19 Elo |
| [TTS Provider Voice English arena](https://artificialanalysis.ai/embed/text-to-speech-leaderboard/leaderboard/provider-voice) | 1370 ± 18 Elo |

ASR led the listed accuracy comparison at review time. Both TTS point estimates were first, with overlapping uncertainty intervals for competing models; provider-voice rank range was 1–2. AA-WER measures errors on a particular benchmark corpus; it does not guarantee 1.58% errors for Russian or noisy recordings. Elo measures human preferences, not factual accuracy. Rankings change.

## Practical applications

- Voice assistant for a product or internal help desk: ask clarifying questions while a backend searches an authorized knowledge base.
- Transcribe consented meetings and interviews with speaker attribution; pass transcripts to a separate summarizer to generate action items.
- Generate instructional narration and subtitles for educational content with authorized voices.
- Language-learning app: conversational practice and feedback based on the transcript.

### Example integration workflow (Live)

1. Create a Model Studio workspace and obtain an API key; keep long-lived credentials server-side.
2. Follow the [Live API quickstart](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-live) and establish a WebSocket session (or WebRTC for browser media).
3. Stream microphone audio and play responses as they arrive. Handle user interruptions; use a backend tool for authorized requests.
4. Example: retrieve a requested record through an authorized API and report the result in the conversation.
5. For QA, test overlapping speech, cancellation, latency, speaker attribution, Russian/English code-switching, denied tool access, disconnect/reconnect and privacy.

## Limitations and sources

These documented endpoints are cloud services; this is not evidence that the models can run fully offline on iOS or a local computer. Check region, pricing, retention and terms before sending sensitive audio. Obtain recording and voice-use consent, and independently validate transcripts and generated speech.

- [Alibaba Cloud Live documentation](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-live)
- [Alibaba Cloud ASR model list](https://help.aliyun.cn/en/model-studio/asr-model)
- [QwenCloud TTS documentation](https://docs.qwencloud.com/models/qwen-audio-4-tts)
- [TTS supported voices and languages](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-tts-voice-list)
- [Launch coverage: announced language counts](https://aicoder.com/news/news-20261231-alibaba-qwen-audio-4-live-asr-tts-153-languages)
- Benchmark sources are linked in the table above.

Discovery: Threads posts by @axdigitalru and @neuralmyth, supplied by the user. Reviewed 2026-12-31; no API calls or local benchmarks were run.
