**EN** | [RU](README.ru.md)

# AI Video Editing

[← Back to Helpers](../../README.md)

An agent-assisted workflow for turning your own recorded footage into Shorts, Reels, tutorials, and product demos. The AI agent plans edits and writes code; local media tools perform the actual processing and rendering.

## Tools

| Tool | Purpose | Example |
| --- | --- | --- |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) · [Docs](https://ffmpeg.org/documentation.html) | Cut and join clips, crop, encode, add subtitles, analyze audio. | Turn a horizontal recording into a vertical clip |
| [HyperFrames](https://github.com/heygen-com/hyperframes) · [Quick start](https://hyperframes.heygen.com/quickstart) | HTML/CSS-based video compositions and agent-assisted editing. | Animated headline cards and captions |
| [Remotion](https://github.com/remotion-dev/remotion) · [Docs](https://www.remotion.dev/docs/) | Programmatic video with React; reusable compositions and batch renders. | Generate a consistent series of branded educational videos |
| [gdown](https://github.com/wkentaro/gdown) | Download files or folders from accessible Google Drive share links. | Import your raw footage from Drive |
| [Claude Code](https://github.com/anthropics/claude-code) · [Docs](https://code.claude.com/docs/en/overview) | Coding agent that can run media tools and edit project files. | Build a repeatable editing script from a brief |
| [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) · [Video Understanding](https://help.openai.com/en/articles/20001708-analyze-uploaded-videos-with-video-understanding) | Analyze attached videos, speech and visual changes where supported, and assist with editing plans. | Analyze pacing, propose cut points and create an original editing plan |

HyperFrames and Remotion are alternative composition engines; using both is optional. Astra and Claude Code are AI services, not local video codecs.

## Quick start (macOS)

Install Homebrew first if necessary.

```bash
brew install ffmpeg node
python3 -m venv .venv
source .venv/bin/activate
pip install gdown
```

### 1. Import footage

Replace FILE_ID with your own accessible file ID. Local files can be used directly, with no need to upload to Drive.

```bash
gdown "https://drive.google.com/uc?id=FILE_ID" -O raw.mp4
ffprobe -v error -show_format -show_streams raw.mp4
```

### 2. Inspect and trim

Detect pauses first, review the timestamps manually, then select the cuts.

```bash
ffmpeg -i raw.mp4 -af silencedetect=n=-35dB:d=0.5 -f null -
ffmpeg -ss 5 -i raw.mp4 -t 25 \
  -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1" \
  -c:v libx264 -crf 20 -c:a aac -movflags +faststart vertical.mp4
```

This example uses a center crop; adjust framing to keep the speaker and important text visible.

### 3. Add motion graphics

**HyperFrames:**

```bash
npx hyperframes init my-video
cd my-video
npx hyperframes skills update
npx hyperframes preview
npx hyperframes render --output output.mp4
```

**Remotion (alternative):**

```bash
npx create-video@latest
# Open the generated project
npx remotion studio
# Replace MyComp with your composition ID
npx remotion render MyComp out/video.mp4
```

Use the selected engine to implement captions, graphics, timing and transitions. Commands and templates can change; consult the upstream docs.

For offline speech transcription, see [Speech Recognition](../speech-recognition/README.md).

## End-to-end workflow

1. Provide your raw footage and an authorized reference (or a written brief).
2. Analyze the reference: scene lengths, typography, transitions, pace, captions and sound cues.
3. Transcribe the raw speech; choose meaningful excerpts and build a timecoded edit plan.
4. Cut footage with FFmpeg; build original overlays in HyperFrames or Remotion.
5. Render a draft, review it, correct captions and framing, then export the final MP4.

## Example prompt

> Create a 30-second vertical Reel from my own talking-head footage. Analyze the reference for general pacing, framing, and caption readability, but create an original design. Start with a clear hook, remove unnecessary pauses without changing the meaning, add accurate Russian subtitles, create original animated headings and export a 1080×1920 MP4. First propose a timecoded edit plan. Keep the raw files unchanged and save the rendered draft separately. Do not copy reference music, graphics or other protected assets.

## Limitations

- AI video analysis is not guaranteed to inspect every frame or recognize every sound; manually review critical cuts and captions.
- Subscription prices, plan availability and generation limits can change. A subscription alone does not guarantee automated rendering or a specific number of Reels.
- Check software and asset licenses, particularly for commercial distribution (including Remotion's licensing terms), and only give agents access to files they need.

**Source:** screenshots from Threads (discussion by @debroni17, replies by @aleksashin_ilya and @wo_goncharova). Product claims are anecdotal, not comparative benchmarks.
