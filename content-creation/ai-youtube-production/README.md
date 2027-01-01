**EN** | [RU](README.ru.md)

# AI-assisted YouTube production: from raw footage to a private upload

[← Back to Helpers](../../README.md) · [AI Video Editing](../../ai/video-editing/README.md) · [AI Video Production Workflow](../../ai/video-production-workflow/README.md) · [Content Hooks](../content-hooks/README.md)

A repeatable workflow for producing YouTube episodes and Shorts from your own recordings, with an AI agent coordinating transcription, editing, graphics, packaging and uploads. The agent plans the work; media tools and explicitly authorized integrations execute it.

## Inspiration: a creator's experience

Threads creator [@kazak.shimanskii](https://www.threads.com/@kazak.shimanskii) describes using Claude to edit a talking-head video, add animated graphics and text, understand the context of jokes, select short standalone clips, download footage from Google Drive, create a thumbnail with ChatGPT, prepare the description and upload to YouTube while waiting for the creator's approval before public release.

The author reports a turnaround of 20–30 minutes and previously paying from $150 for an edit, sometimes $500 or more. These are personal claims, not independently verified benchmarks or general market prices. The exact tools, configuration, source footage duration and final video were not provided in the screenshots. The author says talking-head formats were easier than complex travel videos. No tool can guarantee views, humor comprehension or a particular edit quality.

## Suggested toolchain (not the author's verified setup)

| Tool | Responsibility | Practical use |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/overview) / [ChatGPT](https://chatgpt.com/) / [Codex](https://openai.com/codex/) | Agent and editorial planning | Analyze a timestamped transcript, propose edits, write scripts and validate outputs |
| [Google Drive API](https://developers.google.com/workspace/drive/api/guides/manage-downloads) | Authorized footage import | Import the selected raw video by file ID |
| [Whisper](https://github.com/openai/whisper) | Speech-to-text | Timestamped transcription and draft captions; check names and technical terms |
| [FFmpeg / ffprobe](https://ffmpeg.org/documentation.html) | Media processing | Detect silence, execute approved cuts, normalize audio and export |
| [Remotion](https://www.remotion.dev/docs/) or [HyperFrames](https://github.com/heygen-com/hyperframes) | Programmatic motion graphics | Original title cards, lower thirds, animated diagrams and overlays |
| ChatGPT or an authorized image editor | Thumbnail production | Generate a distinct illustration or use your own photo; add readable text |
| [YouTube Data API](https://developers.google.com/youtube/data/reference/rest/v3/videos/insert) | Upload and metadata | Upload a private video, set title and description, attach a thumbnail |
| [YouTube Studio](https://studio.youtube.com/) / [Analytics API](https://developers.google.com/youtube/analytics/reference/reports/query) | Review and feedback | Evaluate retention, click-through rate (where available), watch time and conversions |

Choose one agent and one graphics engine. Ordinary chat alone does not automatically access local files, run FFmpeg or log into external accounts; set up a suitable execution environment and scoped integrations. No need to install every tool or use all paid services.

## End-to-end workflow

```mermaid
flowchart TD
    A["Own footage: local file or Drive"] --> B["Transcribe + inspect video"]
    B --> C["Timecoded edit plan + Shorts candidates"]
    C --> D["Approve edit plan"]
    D --> E["Render main video + vertical clips"]
    E --> F["QA: watch drafts + fix captions"]
    F --> G["Title, thumbnail, description, chapters"]
    G --> H["Approve private upload"]
    H --> I["Upload privately + verify processing"]
    I --> J{"Creator approves public release?"}
    J -->|No| F
    J -->|Yes| K["Publish in YouTube Studio"]
    K --> L["Analyze performance and improve next episode"]
```

1. **Import.** Keep original source files unchanged. Use an authorized Drive file or a local folder.
2. **Analyze.** Transcribe with timestamps; inspect frames and audio around relevant moments. Identify main thesis, repetitions, pauses, mistakes, demonstrations and jokes. Do not remove context needed to understand technical or humorous statements.
3. **Plan.** Produce source-relative cut boundaries and reasons, caption text, graphic ideas, and 3–5 candidate Shorts. Each candidate should stand alone with a hook, a clear point and a natural ending. Review candidates before rendering.
4. **Render.** Produce the main episode (16:9) and vertical versions (9:16) of approved clips, reframe around the subject and keep essential code/UI visible. Preserve speech timing and use original or authorized assets only.
5. **Package.** Suggest several accurate titles, a thumbnail concept, description, chapters from the final timeline and relevant links. Verify facts; avoid clickbait and unsupported promises.
6. **Upload.** With explicitly granted account access, set the video to private. Keep publication separate from upload; verify channel identity, processing state and visibility.
7. **Approve & learn.** Watch the complete draft, review mobile readability and metadata, then have the creator publish manually. Compare actual performance across comparable videos rather than guessing which clip will go viral.

## Example project structure

```text
youtube-production/
  raw/                   # immutable input footage
  brand/                 # fonts, palette, authorized logos/assets
  analysis/
    transcript.json      # timestamped speech
    edit-plan.json       # source-relative cuts + reasons
    shorts-plan.json     # candidate clips + rationale
  output/
    episode.mp4
    shorts/
    thumbnail.png
    metadata.json        # title, description, chapters, etc.
  reports/
    qa-checklist.md
    upload-receipt.json  # channel/video IDs and visibility
  CLAUDE.md              # reusable production instructions
```

## Getting started on macOS

Install Homebrew if needed. Run in a new project directory; the commands assume an existing recording at `raw/episode.mp4`.

```bash
brew install ffmpeg
python3 -m venv .venv
source .venv/bin/activate
pip install openai-whisper
mkdir -p analysis output/shorts
ffprobe -v error -show_format -show_streams raw/episode.mp4
whisper raw/episode.mp4 --model small --language Russian \
  --output_format json --output_dir analysis
ffmpeg -i raw/episode.mp4 -af silencedetect=n=-35dB:d=0.5 -f null -
```

Change the language/model as appropriate. Silence detection only proposes candidates; never cut all detected silence blindly. Inspect a draft of one 30-second vertical clip using example timestamps (replace after review):

```bash
ffmpeg -n -ss 00:01:20 -i raw/episode.mp4 -t 30 \
  -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1" \
  -c:v libx264 -crf 20 -c:a aac -movflags +faststart output/shorts/draft.mp4
```

This center crop can cut off a speaker or screen recording; adapt framing per shot. For captions, overlays and reusable visual templates, see [AI Video Editing](../../ai/video-editing/README.md). These commands are examples, not a fully tested automated editor.

## Reusable agent instructions

Save in `CLAUDE.md` for Claude Code or adapt to another coding agent.

```text
You are my YouTube production assistant.
Work only on the designated project directory.
Never overwrite source footage or expose credentials.

Audience: [target audience].
Tone: clear, practical, honest. Preserve my voice and contextual humor.
Use the brand guide and only original/authorized visual assets.

1. Inspect footage and the timestamped transcript.
2. Return an edit plan with source start/end times, intent and reasons.
3. Keep meaningful pauses, examples, technical details and punchlines.
4. Suggest 3–5 standalone Shorts, explaining the hook and payoff.
5. Wait for edit-plan approval, then render non-destructive drafts.
6. Propose titles, original thumbnail concepts, description and chapters.
7. Run technical QA and request human review of content.
8. Only after explicit upload approval, upload as PRIVATE.
9. Never publish, schedule, delete or change visibility automatically.
   Return the private video ID and URL for human verification.

If an operation is not supported or a timestamp is uncertain,
report it instead of inventing a successful result.
```

## Safe upload and quality gate

Use the Google Drive API only for files you are authorized to download. Set up a Google Cloud project, enable the YouTube Data API and obtain OAuth consent for the intended channel. Use the minimum scopes needed for the selected operations, keep tokens outside version control, and separate editing from publishing permissions.

Pseudocode (requires an authorized API client; not runnable as-is):

```python
assert human_approved_upload
assert selected_channel_id == expected_channel_id

video = youtube.videos().insert(
    part="snippet,status",
    body={
        "snippet": {"title": title, "description": description},
        "status": {"privacyStatus": "private"},
    },
    media_body=approved_video_media,
).execute()

# Save video["id"] in a receipt; check current visibility and processing.
# Upload the approved thumbnail with thumbnails.set when eligible.
# Stop here. The creator publishes from YouTube Studio.
```

Never rely on API defaults for privacy. When using resumable uploads, persist the upload session or returned ID to avoid duplicate uploads after failures. Channel eligibility, OAuth consent and quotas can affect uploads and custom thumbnails; check current official documentation.

| Quality gate | Acceptance criterion |
| --- | --- |
| Integrity | Originals unchanged; output decodes successfully; audio synchronized |
| Editorial | No lost meaning, false claims, awkward jump cuts or truncated punchlines |
| Captions | Speech matches text; technical terms and timestamps checked |
| Framing | Speaker and important screen content visible; captions legible on mobile |
| Rights & privacy | Authorized footage/assets, no credentials or private details in frames, relevant AI disclosure considered |
| Publication | Correct channel; correct metadata; private visibility verified; no automatic public release |

For a pilot, track total preparation/render/review time, manual corrections, cost per approved video, and watch-time/retention after publication. Compare with your existing workflow; include setup, compute costs, subscription/API fees and QA time.

## Sources and limitations

- Inspiration: screenshots of a nine-part Threads post by [@kazak.shimanskii](https://www.threads.com/@kazak.shimanskii). The link is the profile, not a verified permalink to the post.
- [Claude Code capabilities and extensions](https://code.claude.com/docs/en/features-overview).
- [Google Drive: download files](https://developers.google.com/workspace/drive/api/guides/manage-downloads).
- [Whisper repository](https://github.com/openai/whisper) and [FFmpeg documentation](https://ffmpeg.org/documentation.html).
- [YouTube: authentication](https://developers.google.com/youtube/documentation/authentication), [video upload](https://developers.google.com/youtube/data/reference/rest/v3/videos/insert), [custom thumbnails](https://developers.google.com/youtube/data/reference/rest/v3/thumbnails/set), [video resource/visibility](https://developers.google.com/youtube/data/reference/rest/v3/videos), [analytics reports](https://developers.google.com/youtube/analytics/reference/reports/query).
- [YouTube guidance on synthetic or altered content](https://support.google.com/youtube/answer/14328491).

The proposed stack, instructions and examples are practical additions, not a reconstruction of the author's exact setup. This workflow has not been tested end to end. AI may misread humor, crop incorrectly, choose weak highlights or produce inaccurate transcripts; final human review remains essential.
