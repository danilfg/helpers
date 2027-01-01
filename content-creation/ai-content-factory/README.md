**EN** | [RU](README.ru.md)

# AI Content Factory: an agent-based production pipeline

[← Back to Helpers](../../README.md) · [AI Video Production Workflow](../../ai/video-production-workflow/README.md) · [AI-assisted YouTube Production](../ai-youtube-production/README.md)

An AI content factory is a coordinated workflow that turns researched ideas into original, reviewed, platform-ready videos and uses performance data to inform the next production cycle. Each stage has a defined role, inputs, outputs and status. A dashboard makes progress and bottlenecks visible.

## Inspiration

A Threads screenshot describes a content factory that discovers video ideas, adapts them to an established editorial style, writes scripts, creates and edits videos, distributes them to Instagram, TikTok, YouTube and Threads, assists with comment replies and sends a daily Telegram report at 10:00. Its dashboard shows eight production departments with task and file counts and statuses such as ready, in progress, waiting and under review.

These are reported features, not independently verified capabilities. The implementation and exact post URL are unavailable. The architecture below is an illustrative design, not a reconstruction of the original software.

## Eight production stages

| Stage | Agent role | Responsibilities | Example output |
| --- | --- | --- | --- |
| 1. Research | Trend analyst | Discover relevant topics from permitted public sources, check evidence, filter duplicates and rank ideas | Topic shortlist with sources and rationale |
| 2. Episode brief | Style guardian | Adapt the selected idea to audience, tone, brand rules, format and objective; define an original angle | Approved brief and style constraints |
| 3. Script | Scriptwriter | Write a hook, narrative, shot list, captions and call to action | Versioned script and storyboard |
| 4. Voiceover | Narrator | Read the approved script using an authorized voice or a recording; check pronunciation | Audio and timing data |
| 5. Editing | Video editor | Produce original visuals, assemble footage, synchronize voice, add captions and export formats | Preview video and platform variants |
| 6. Editorial review | Editor | Verify facts, rights, captions, audio, framing, quality and disclosures | Review checklist and revision requests |
| 7. Distribution | Publisher | Prepare platform-specific titles, captions, thumbnails and schedule; publish only approved versions | Publishing receipts and per-platform status |
| 8. Analytics | Analyst | Collect available metrics, summarize performance and propose new experiments | Daily report and next-cycle hypotheses |

## Workflow and approvals

```mermaid
flowchart TD
    A[Research] --> B[Episode brief]
    B --> C{Approve idea and brief}
    C -->|Revise| B
    C -->|Approve| D[Script]
    D --> E{Approve script}
    E -->|Revise| D
    E -->|Approve| F[Voiceover and editing]
    F --> G[Editorial QA]
    G --> H{Approve exact release}
    H -->|Request changes| F
    H -->|Approve| I[Schedule or publish]
    I --> J[Analytics and daily report]
    J --> A
```

The dashboard should provide one card per stage, with responsible role, task and artifact counts, progress, errors and links to the latest outputs. Use explicit states: waiting, in progress, awaiting review, changes requested, approved, published and failed. A release must remain blocked until the authorized reviewer approves its exact version.

**Approval experience:** show the video preview, script, source links, platform captions, target accounts and proposed publication times together. Offer Approve, Request changes (with notes), and Reject. Store the decision and artifact version; invalidate approval if the video, metadata, destination or other approved release details change. Reviewers should be able to resume only the affected stage instead of rerunning the whole pipeline.

## Example: one original educational video

1. Research identifies interest in reducing food waste and records reliable sources.
2. The brief proposes a 30-second vertical clip showing three practical ways to store leftover vegetables, with a friendly tone and no unsupported promises.
3. The script starts with a concise question, demonstrates the three tips and ends with a relevant call to action.
4. The narrator records the approved text; the editor uses authorized footage, readable captions and original graphics.
5. The editor checks accuracy, readability and platform-specific formats. A reviewer requests a caption correction and approves the revised preview.
6. The publisher prepares separate captions for Reels, TikTok, YouTube Shorts and Threads, then submits the approved release through available official integrations or hands off for manual publication.
7. The analytics agent records actual results and suggests testing a different opening question in the next video.

## Suggested technical architecture

| Component | Example | Purpose |
| --- | --- | --- |
| Workflow orchestration | [n8n](https://docs.n8n.io/) or a job queue | Schedule work, pause for review, retry transient failures |
| Agent layer | An LLM with scoped tools | Research, briefs, scripts, checks and analysis |
| Data and artifacts | Database + object storage | Versioned briefs, scripts, previews, approvals and receipts |
| Media processing | [FFmpeg](https://ffmpeg.org/documentation.html), authorized image/video/TTS tools | Render and validate media |
| Publishing adapters | Official platform APIs | Authorized posting, draft uploads and status checks |
| Reporting | [Telegram Bot API](https://core.telegram.org/bots/api) | Deliver aggregated daily reports to an authorized chat |

Separate per-stage worker permissions from publishing credentials. Use an idempotency key such as release version + platform + destination; persist remote IDs and reconcile status before retrying to avoid duplicate posts. Record failures separately for each platform. Keep access tokens outside version control.

## Distribution and comment moderation

| Platform | Official reference |
| --- | --- |
| Instagram | [Instagram Platform content publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing/) |
| TikTok | [Content Posting API](https://developers.tiktok.com/docs/en/content-posting-api-overview) |
| YouTube | [YouTube video upload](https://developers.google.com/youtube/data/guides/uploading_a_video) |
| Threads | [Meta's Threads API collection](https://www.postman.com/meta/threads/documentation/dht3nzz/threads-api) |

Account type, app review, scopes, quotas and each platform's rules can limit publishing, moderation or analytics. Prefer official APIs; use drafts or manual handoff where automatic operations are not supported. Do not assume one endpoint or identical formats for all platforms.

For comments, classify questions, spam and sensitive messages. Draft context-aware replies; allow only narrowly defined, reviewed automation where supported and permitted. Escalate complaints, sensitive questions and uncertain answers to a human. Avoid spam and deceptive engagement.

## Example daily report (illustrative data)

At 10:00 in the configured time zone, send a summary for the preceding calendar day:

- Production: 5 ideas, 2 approved briefs, 2 rendered videos, 1 approved release.
- Distribution: 3 confirmed posts; 1 platform awaiting manual publication.
- Performance: 2,400 views on one video and 32 measured saves on supported platforms; report metrics separately where definitions differ.
- Moderation: 6 reply drafts, 2 comments requiring review.
- Next experiment: compare two opening hooks based on available retention data.

Include reporting period, missing data, source platform and errors. Distinguish posted media from successful processing and views from actual conversions.

## Implementation roadmap

1. Start with one format and one platform: idea → script → preview → human approval → manual publication.
2. Add reusable templates, stage statuses, artifact versioning and review history.
3. Add authorized publishing adapters, retry-safe jobs and per-platform validation.
4. Add daily reporting and supervised comment handling; use observed metrics to refine future content.

## Sources and limitations

- Inspiration: supplied screenshots of a Threads discussion; the exact public post URL is not visible.
- [n8n human approval for AI tools](https://docs.n8n.io/build/integrate-ai/ai-examples/human-in-the-loop-for-tools) and [workflow waiting](https://docs.n8n.io/build/flow-logic/wait).
- [FFmpeg documentation](https://ffmpeg.org/documentation.html).
- Official publishing references are linked in the distribution table; [Telegram Bot API](https://core.telegram.org/bots/api) is a possible reporting integration.

This is a conceptual reference architecture, not a tested turnkey application. Tools and examples are proposed additions. Verify platform policies, permissions, media rights and AI disclosure requirements before implementation. AI research and generated content require editorial review; automation does not guarantee reach or quality.
