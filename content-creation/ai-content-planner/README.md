**EN** | [RU](README.ru.md)

# AI content planner with human approval

[← Back to Helpers](../../README.md) · [AI video production workflow](../../ai/video-production-workflow/README.md)

## Idea

A content workspace where AI prepares a weekly editorial plan and a human editor reviews, rearranges and approves publications without switching between spreadsheets, chats and individual social networks. The key design principle is **human-in-the-loop approval**, not autonomous publishing.

A public Threads demo from @karima.digital introduces this concept under the interface name “The Office”. The screenshots show a weekly calendar, Board / Calendar / Library views, media previews, drag-and-drop rescheduling, a review dialog, Approve and Redo actions, a weekly review counter and a Parked count. They show approval changing a post to Ready to post, not actual external publication. The backend, integrations, full functionality and implementation are not established by the demo.

## Workflow

1. **Brief:** specify brand voice, audience, objectives, platforms, content pillars, frequency, date range and available assets.
2. **Generate:** an LLM such as Claude proposes posts, hooks, captions, scripts, carousel outlines, media briefs and suggested dates.
3. **Validate and save:** the application checks platform rules, missing assets and date conflicts, then creates editable drafts.
4. **Review the week:** cards show preview, platform, format, date/time and approval status. Drag a card to another day; show an immediate confirmation and keep its time unless the editor chooses another slot. A parked backlog holds unscheduled ideas.
5. **Approve or request changes:** review content without leaving the calendar. No publication occurs simply because a draft was generated.
6. **Schedule:** validated, approved versions become eligible for manual publishing or a supported platform integration.
7. **Measure:** record publication results and performance, then use verified aggregate metrics to inform the next plan.

## The most useful feature: approval inside the content card

The demo opens a compact review overlay directly from the calendar. A carousel preview with slide navigation sits next to the caption, platform, format, scheduled time and status. The editor can approve or choose Redo. Approval immediately changes the status to Ready to post and updates the pending-review counter. No separate review page is necessary.

A generalized implementation could offer:

- A global counter such as “10 posts this week · 2 awaiting review”; click it to filter pending items.
- A single card with format-specific previews: playable video, carousel slides, image, text or newsletter; show the exact caption and destination account.
- **Approve:** record reviewer, timestamp and content revision; update card and counter immediately. Approval is separate from sending or publishing.
- **Request changes / Redo:** enter actionable feedback, for example “replace slide 3, remove unsupported claim, simplify the CTA”; regenerate only affected components and submit a new version.
- **Next pending:** move to the next item without returning to a list. A side-by-side diff helps reviewers inspect changed copy and assets.
- **Park / reschedule:** postpone an item without discarding it. Clear scheduling and approval states prevent confusing a date change with editorial consent.
- **Optional batch approval:** only explicit selected, validated revisions; show destinations and dates before applying the decision. Never silently approve everything.

### Example: approving a carousel

1. The planner creates a draft “5 ways to organize a weekly menu”, six slides, Wednesday 10:00, Instagram.
2. The reviewer opens the card, navigates through all slides and reads the caption.
3. Slide 4 contains an unsupported statistic. The reviewer requests a replacement and preserves the other slides.
4. AI returns revision 2; the reviewer compares both versions and approves revision 2.
5. The card becomes Approved/Ready; pending reviews go from 2 to 1. The scheduler may publish only that approved revision at the authorized time.
6. Editing the caption or a media asset creates a new revision and invalidates the previous approval. A timing-only change follows an explicit policy; if date changes require client sign-off, it returns to review as well.

## Example weekly plan

Illustrative fictional brand: a cooking education newsletter. Times are examples, not claims about optimal engagement.

| Day / time | Platform | Format | Topic | Goal | Initial state |
| --- | --- | --- | --- | --- | --- |
| Mon 09:00 | Instagram | Reel | Three quick meal-prep tips | Reach | Needs review |
| Tue 12:00 | Threads | Text | What makes weekday cooking difficult? | Conversation | Draft |
| Wed 10:00 | Instagram | Carousel | Five ways to organize a weekly menu | Saves | Needs review |
| Thu 17:00 | LinkedIn | Text | Lessons from planning an editorial week | Awareness | Approved |
| Fri 08:00 | Email | Newsletter | Weekly recipes and shopping list | Retention | Draft |
| Sat 11:00 | YouTube | Short | One useful kitchen technique | Reach | Draft |
| Sun 16:00 (suggested) | Instagram | Photo | Next week's menu preview | Engagement | Parked (no scheduled date until placed) |

Each platform gets an adapted version, not an identical automatic copy. A Reel can yield a short Threads tip and an email section; each variant keeps independent approval and publication states.

## Example prompt

```text
Act as an editorial planner. Create a 7-day plan for a fictional
cooking education brand. Audience: busy home cooks.
Goals: useful tips, saves and newsletter signups.
Platforms: Instagram, Threads, YouTube and email.
Use the supplied approved brand guide and available assets only.
Return structured items with:
platform, format, title, hook, caption, CTA, media brief,
scheduled local time, timezone, goal, required assets,
assumptions and claims requiring verification.
Avoid repeated topics and invented statistics.
Set every generated item to DRAFT. Do not approve or publish.
```

## Implementation concept (not the demo's verified architecture)

- **Planner UI:** calendar, status board, reusable asset library, responsive post-preview dialog, drag-and-drop with a keyboard-accessible reschedule action.
- **Content service:** stores briefs, platform variants, assets, revisions, scheduled timestamps and editorial decisions.
- **AI worker:** produces structured data; validates output with a schema and business rules. Claude's structured outputs are one possible integration.
- **Approval service:** roles for editor and approver, revision-bound approvals, decision history, comments and concurrency checks.
- **Scheduler and platform adapters:** durable queue, timezone handling, media validation, credential protection, retries, deduplication and rate-limit handling. Use platform-supported APIs and permissions where available; otherwise create a manual publishing task.
- **Analytics:** store external post identifiers and actual results; compare planned versus published, review turnaround, first-pass approval rate, rework and publishing failures. Never invent performance data.

### Example data record

```json
{
  "id": "post_001",
  "platform": "instagram",
  "format": "carousel",
  "title": "Five ways to organize a weekly menu",
  "scheduled_at": "2027-01-13T10:00:00+00:00",
  "timezone": "Europe/London",
  "revision": 2,
  "editorial_status": "APPROVED",
  "publishing_status": "UNSCHEDULED",
  "approval": {
    "revision": 2,
    "reviewer_role": "editor",
    "approved_at": "2027-01-12T15:00:00Z"
  }
}
```

### State machine

- Editorial: DRAFT → IN_REVIEW → APPROVED; IN_REVIEW → CHANGES_REQUESTED → DRAFT; substantive post-approval edits → DRAFT.
- Publishing: UNSCHEDULED → SCHEDULED → PUBLISHING → PUBLISHED or FAILED. Only an authorized, valid approved revision can enter SCHEDULED. Reject stale approvals and duplicate publishing attempts.
- Parking an item removes it from the active calendar and cancels any future publication job; it does not delete the content.

Illustrative endpoints: `POST /plans/generate`, `PATCH /posts/{id}/schedule`, `POST /posts/{id}/review`, `POST /posts/{id}/approve`, `POST /posts/{id}/request-changes`, `POST /posts/{id}/publish`. Include the expected revision in mutations and use idempotency keys for publish requests.

## MVP vs extensions

| MVP | Later |
| --- | --- |
| AI-generated editable weekly plan | Insights-backed topic recommendations |
| Weekly calendar and drag-and-drop | Content repurposing across platforms |
| Preview, approve, request changes | Separate client approval links and roles |
| Drafts, parked backlog, filters and review count | Brand-specific reusable templates and asset generation |
| Manual publishing checklist | Authorized publishing adapters and performance reports |

Success criteria: no unapproved publication, accurate pending count, no lost content on reschedule, revision-safe approvals, clear publication errors and an auditable decision history. Example metrics: median review time, first-pass approval rate, time from brief to approved plan and planned-vs-published ratio.

## Sources

- Inspiration: public Threads demo by [@karima.digital](https://www.threads.com/@karima.digital). The supplied screenshots show the interaction; profile link is not the exact post URL. No original screenshots or account details from the viewer are reproduced.
- [Claude structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) — possible schema-based planning integration.
- [Claude API messages](https://platform.claude.com/docs/en/api/messages) — developer reference.

The proposed architecture, sample posts, approval safeguards, states and endpoints are original illustrative extensions of the observed interaction, not claims about the demonstrated product. No integration was implemented or tested.
