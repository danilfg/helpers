**EN** | [RU](README.ru.md)

# Speech Recognition

[← Back to Helpers](../../README.md)

## TinyASR — Offline speech recognition

| Resource | Link |
| --- | --- |
| Source code | [dkaraush/tinyasr](https://github.com/dkaraush/tinyasr) |
| Model weights | [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) |
| Browser demo | [Try TinyASR](https://dkaraush.github.io/tinyasr/web/) |
| Benchmarks | [ASR benchmark](https://dkaraush.github.io/tinyasr/benchmark.html) |

A compact automatic speech recognition (ASR) library with INT4-quantized models published by Telegram Messenger. It converts speech into text locally on mobile devices, computers and in browsers via WebAssembly. Once the necessary model and assets are available locally, inference does not require an internet connection.

### Key features

| Feature | Details |
| --- | --- |
| Language coverage | 75 languages and script variants |
| Compressed model size | ~30–38 MiB per pack |
| English, Russian, Ukrainian | One 31.9 MiB pack |
| Recognition modes | Live streaming and recorded audio |
| Text formatting | Punctuation, capitalization, word timestamps, paragraphs |
| Integration | Rust, C API, WebAssembly |
| License | GPL-3.0 |

The authors report approximately 39× real-time speed on a Galaxy Z Fold7 in the Hugging Face model card. The GitHub README reports an updated figure of around 48× for full-context processing (beam=4). Actual throughput depends on hardware and settings.

### Russian recognition accuracy

FLEURS Russian benchmark, word error rate (WER); lower is better.

| Model | WER |
| --- | ---: |
| Whisper Large v3 | 3.37% |
| TinyASR | 5.11% |
| Apple Dictation | 10.75% |
| Google ML Kit Basic | 11.57% |

Source: [benchmark published by TinyASR authors](https://dkaraush.github.io/tinyasr/benchmark.html). These are not independent measurements; accuracy may differ on noisy audio, technical vocabulary, accents and spontaneous speech.

### Use cases

- Transcribe voice notes and recorded interviews locally.
- Draft subtitles for educational videos and podcasts.
- Add voice input to a mobile app or a browser tool.
- Convert meeting recordings into text for subsequent summarization.
- Build a private speech-to-text workflow without a cloud ASR API.

### Quick start

**1. Browser demo**

Open the [web demo](https://dkaraush.github.io/tinyasr/web/), select the language pack, and try a recording or microphone input.

**2. Download English/Russian/Ukrainian model**

Requires the Hugging Face CLI.

```bash
pip install -U huggingface_hub
hf download TelegramMessenger/TinyASR models/en-ru-uk.tzf.gz --local-dir .
```

**3. Build native library**

Requires Git and a Rust toolchain.

```bash
git clone https://github.com/dkaraush/tinyasr.git
cd tinyasr
cargo build --release --features c-api
```

The build produces a native library for integration; see the upstream documentation for API usage.

> TinyASR performs transcription, not translation or summarization. Review the GPL-3.0 license before distributing an integrated product.
