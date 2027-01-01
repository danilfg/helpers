**EN** | [RU](README.ru.md)

# Unsloth Creative Studio

[← Back to Helpers](../../README.md) · [AI Video Generation](../video-generation/README.md) · [Local Russian TTS & Audio QA](../local-russian-tts/README.md)

[Official site](https://unsloth.ai/creative) · [GitHub](https://github.com/unslothai/unsloth) · [Releases](https://github.com/unslothai/unsloth/releases) · [Download](https://unsloth.ai/download) · [Model catalog](https://unsloth.ai/docs/get-started/unsloth-model-catalog)

Unsloth Creative Studio is a desktop interface for AI media creation and editing; the broader Unsloth Studio also runs language models. The 0.1.944 beta release introduced a unified creative interface. Windows, Linux and Apple Silicon macOS installers are published. Compatible local models work offline after downloading their files and dependencies.

## Model overview

| Task | Model families | Example |
| --- | --- | --- |
| Text and chat | Qwen, Gemma | Draft an original script or summarize text |
| Image creation and editing | FLUX.3, Qwen-Image-2.1, MiniMax-H3-Image | Create a thumbnail, replace a background or retouch a picture |
| Video | [MiniMax-H3](https://huggingface.co/unsloth/MiniMax-H3-GGUF), [LTX-2.5](https://huggingface.co/unsloth/LTX-2.5-GGUF) | Animate a still frame with matching sound |
| Speech | Qwen3-TTS, VoxCPM2, PocketTTS, Kokoro | Narration or an authorized voice reference |
| Transcription | Whisper, Qwen3-ASR | Generate a transcript and subtitles |

The model list in the application and the [official audio guide](https://unsloth.ai/docs/basics/audio) provide additional variants. These are families/checkpoints, not a promise that every combination is supported on every device.

## Quick start

1. Download the installer for the operating system from the official website and open the desktop app.
2. Select a task: chat, image creation/editing, video or audio. Pick a recommended compatible model and review its download size and license.
3. Download the model. Start with a short input or a low-resolution image/video to measure performance.
4. Save the output locally. For transcription, export SRT or VTT when available.
5. For offline use, confirm the selected model and dependencies are installed; cloud models still require internet and send inputs to the provider.

## Practical example: educational media

- Draft a short explanation in a Qwen or Gemma chat.
- Generate an original cover image; remove its background if needed.
- Animate a still into a short video with MiniMax-H3 or LTX-2.5.
- Synthesize narration using an authorized voice; transcribe it to produce subtitles.
- Review the result for factual accuracy, continuity, pronunciation and text legibility.

The studio also documents OpenAI-compatible endpoints for image, video, speech and transcription integrations. Use the official API guide linked from the product page to obtain the correct endpoints and model IDs.

## Limits

- The application is free/open-source, but checkpoints have independent licenses and usage restrictions.
- Local inference requires storage, RAM/VRAM, compute and electricity. Video generation may require substantial resources even with compressed checkpoints.
- Small speech models such as PocketTTS and Kokoro may run without a GPU; check languages and performance before selecting them.
- Use only voices and media you have rights or permission to use. Examples were not tested on hardware.

Sources: official site, GitHub releases, model catalog and audio documentation linked above; the model selection idea was discovered in a public Threads post by @antonovam_.
