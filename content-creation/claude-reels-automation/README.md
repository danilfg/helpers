**EN** | [RU](README.ru.md) | [Back to catalog](../../README.md)

# Automated Reels editing with Claude

A reusable workflow for turning your own talking-head footage into vertical social videos using an AI agent, media-processing tools, and a supervised publishing step. Suitable for Reels, Shorts, educational content and personal brands.

## Tools and requirements

| Tool | Purpose |
| --- | --- |
| [Claude Desktop](https://claude.ai/download) / [Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) | Coordinate tasks, use connected folders and produce files. |
| [Claude Code](https://code.claude.com/docs/en/overview) | Alternative for a repeatable, developer-controlled local pipeline. |
| [Claude Skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) | Save editing preferences and instructions for reuse. |
| [FFmpeg](https://ffmpeg.org/documentation.html) | Trim, crop, speed up, mix audio, add captions and export. |
| [Whisper](https://github.com/openai/whisper) | Transcribe speech and provide approximate word timestamps. |
| [Claude in Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome) | Assist with websites and browser publishing workflows, subject to permissions and platform support. |

Claude orchestrates editing; a renderer performs the actual media processing. The original post recommends Pro, but available plans and usage limits depend on the features selected. Claude in Chrome is documented as a paid-plan feature. Cowork tasks on individual paid plans may run in the cloud even when connected to desktop folders; do not assume video remains exclusively on your device. For sensitive footage use a genuinely local media pipeline and share only necessary information with the agent.

See also [AI Video Editing](../../ai/video-editing/README.md) for practical FFmpeg, HyperFrames and Remotion examples.

## 1. Prepare the workspace

On macOS, for example:

```bash
mkdir -p ~/Desktop/reels/{input,output,done,music,fonts,inserts,library}
```

```text
reels/
├── input/    # Original footage, read-only by convention
├── output/   # Drafts and approved exports
├── done/     # Archived source copies after approval
├── music/    # Original or appropriately licensed tracks
├── fonts/    # Fonts licensed for the intended use
├── inserts/  # Screenshots and images for the current video
└── library/  # Reusable brand graphics, overlays and stickers
```

Grant access only to this project folder, not the entire desktop, home directory or credential stores. Keep originals and backups. Never archive, overwrite or delete source footage automatically.

Install prerequisites deliberately (review commands and dependencies before approving installation). For example:

```bash
brew install ffmpeg
python3 -m venv .venv
source .venv/bin/activate
pip install openai-whisper
```

These are illustrative macOS commands; Whisper requires a compatible Python/PyTorch setup. The execution environment used by Cowork may differ from your local shell. Verify tool availability, writable destinations and resource limits before processing.

## 2. Create a reusable editing skill

Create a custom skill through Claude's supported skills workflow, or save the following as `.claude/skills/reels-editor/SKILL.md` in a Claude Code project. For other Claude surfaces, check their custom-skill packaging and import requirements.

```markdown
---
name: reels-editor
description: Edit authorized talking-head footage into reviewable vertical short videos.
---

1. Inspect input and list available media tools. Ask before installing software.
2. Transcribe speech and propose a timeline with selected segments and cuts.
3. Remove unnecessary silence while preserving natural speech and meaning.
4. Use adjustable pacing (try 1.0–1.3x only when speech stays intelligible).
5. Create readable, accurately timed captions near the lower safe area.
6. Show a short, large opening hook in the first two seconds.
7. Add relevant images from inserts at the requested timecodes.
8. Use only supplied, authorized music, quietly beneath speech if requested.
9. Render a 9:16 MP4 (1080×1920, H.264/AAC) to output.
10. Preserve sources; report cuts, files, captions and validation results.
11. Stop at a reviewable draft. Never publish without explicit approval.
```

Use a consistent font, text colors and safe areas. Treat word-level timestamps and automatic silence detection as suggestions; correct errors and preserve meaning before rendering. Omit music when licensed or original audio is unavailable.

## 3. Edit one video from a single brief

Put one short source clip in `input/` and provide the hook, call to action, insert cues and desired style in one message.

```text
Use the reels-editor workflow.
Source: input/clip.mp4
Target: 30–45 seconds, vertical 1080×1920, Russian captions.
Hook: [specific audience question].
CTA: [relevant resource or next step].
Insert: show inserts/example.png at the relevant point.
Keep speech natural; remove dead air, not meaningful pauses.
Use only cleared assets. Do not change the original.
First produce an edit plan, then render output/clip-draft.mp4.
Do not publish. Report any missing assets or transcription uncertainty.
```

Example technical checkpoints:

```bash
ffprobe -v error -show_format -show_streams input/clip.mp4
ffmpeg -i input/clip.mp4 -af silencedetect=n=-35dB:d=0.5 -f null -
whisper input/clip.mp4 --model small --language ru --word_timestamps True --output_dir output
```

Use timestamped transcription and silence markers to design the cuts; these commands themselves do not create the finished edit. Review the rendered result for caption accuracy, sync, framing, pacing and speech/music balance. Archive source copies only after approval.

### Reduce wasted usage

- Start a fresh task per video if the existing conversation is bloated; keep the skill and assets reusable.
- Preselect a short, relevant clip when you already know the desired segment.
- Put editing requirements in one clear brief rather than a chain of tiny revisions.
- Save drafts, editing plans and transcripts for incremental revisions instead of rerendering everything unnecessarily.
- Check quotas and execution limits; no subscription guarantees a certain number of edits.

## 4. Publish as an Instagram Trial Reel (where available)

Instagram's [Trial Reels](https://about.fb.com/news/2024/12/trial-reels-try-content-non-followers-first-see-what-perfoms-best/) feature tests a reel with an audience that primarily does not follow the account. It is not a guarantee of zero follower exposure: a follower might encounter a shared reel or other discovery surfaces. Eligibility and available interfaces vary.

1. Review the approved video and caption.
2. If using Claude in Chrome, install the official extension, sign in yourself and grant only necessary permissions.
3. Open your own Instagram account and check whether Reel upload and the Trial option are available in that interface.
4. If supported, ask the agent to prepare the upload and enable Trial, but stop before sharing.
5. Confirm the account, video, caption and Trial toggle yourself, then publish. If the setting or file upload is unavailable, use Instagram's supported manual publishing interface instead.

Example instruction:

```text
Prepare output/clip-approved.mp4 for my Instagram account.
Caption: [accurate caption for the video].
Enable Trial only if the official UI offers it.
Stop before Share/Publish and show the settings for my approval.
If Trial is missing or upload fails, tell me; do not publish a regular Reel.
```

Browser automation is not a dedicated guaranteed publishing integration. The [Claude Code Chrome integration](https://code.claude.com/docs/en/chrome) documents a 10 MB total limit for its file-upload operation, which can be below the size of a normal video. Do not assume that limit applies to every interface; use a supported manual upload rather than workarounds that bypass restrictions. Never share credentials, permit unrelated browser access, bypass platform controls, or automate unsolicited mass posts.

## 5. Turn reach into useful engagement

Use Reels and Threads to introduce a useful topic, then offer a relevant resource in Telegram rather than relying on views alone.

```mermaid
flowchart LR
    A["Own footage"] --> B["Claude + media tools"]
    B --> C["Draft and QA"]
    C --> D["Approved Reel / Trial Reel"]
    D --> E["Relevant Telegram resource"]
    E --> F["Qualified inquiries"]
```

Track watch time/retention, views, saves, shares, follows and attributable Telegram joins or inquiries. Trial Reel insights typically become available within about 24 hours; compare clips over consistent measurement windows. Treat growth claims as hypotheses, not guarantees.

## Sources and limitations

- Idea: screenshots (nine-part Threads post by `@julia_sanginova`, supplied 2026-12-28). The direct post URL is not visible; the creator's reported growth is anecdotal and unverified.
- [Claude Desktop](https://support.claude.com/en/articles/10065433-install-claude-desktop), [Cowork setup](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) and [Cowork across devices / cloud processing](https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile).
- [Custom Skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) and [Claude Code Skills](https://code.claude.com/docs/en/skills).
- [Claude in Chrome setup](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome), [security guidance](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely) and [Claude Code Chrome upload limitations](https://code.claude.com/docs/en/chrome).
- [Meta Trial Reels announcement](https://about.fb.com/news/2024/12/trial-reels-try-content-non-followers-first-see-what-perfoms-best/) and [Instagram eligibility and insights](https://help.instagram.com/1013292530224018).

Documentation reviewed on 2026-12-28. The sample is an implementation guide, not an end-to-end tested Claude-to-Instagram integration.
