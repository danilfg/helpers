**EN** | [RU](README.ru.md) | [← Helpers](../../README.md)

# ChatGPT for Marketing

> Official OpenAI Marketing plugin, announced on December 18, 2026. Documentation reviewed December 27, 2026.

[Open Marketing plugin](https://chatgpt.com/plugins/plugin_connector_1p_d0f81c9e5630819183c5619932542f94?open_in_app=) · [Official announcement](https://openai.com/index/market-beyond-your-means/) · [Setup guide](https://help.openai.com/en/articles/20001758-getting-started-with-chatgpt-for-marketing)

## What is it?

ChatGPT for Marketing is a specialized workflow plugin, not a new GPT model or an independent social network. It combines brand references, marketing-specific skills and optional external apps. It is designed to help individuals and teams work from research to campaign review without having to reconstruct their brand context for each task.

The Marketing Space is a shared collection of references and working documents. You decide which materials are authoritative and update them over time. A connected app provides access to its own data and supported actions; the Marketing plugin coordinates the workflow.

## Availability and setup

According to the [official setup guide](https://help.openai.com/en/articles/20001758-getting-started-with-chatgpt-for-marketing), the initial rollout covers eligible Plus, Pro, Business, Enterprise and Edu users worldwide, on the web and macOS. Free and Go are not listed for this rollout. Individual integrations, supported surfaces, workspace permissions and provider subscriptions may differ.

1. Open ChatGPT on the web or macOS and navigate to **Plugins → Marketing**, or use the direct link above.
2. Install the plugin if prompted and select the intended workspace.
3. Create a new marketing Space or select an existing one. Check sharing permissions before adding confidential files.
4. Connect relevant tools (e.g. Google Drive, Canva) when needed. Authorize the correct account and only grant necessary permissions.
5. Provide brand guidelines, templates, past work, research or links. Check that the selected references are correct.
6. Start a chat with `@Marketing` and describe the deliverable. Attach files manually if no integration is connected.

If the plugin is missing, verify your plan and workspace and open the direct page on the web. For repeated install prompts, refresh and check linked references. If an app cannot access a file, check that the connected account can open it in the provider's interface. If an external action fails, verify the destination before retrying.

## What to put in the Marketing Space

| Reference | What to include |
|---|---|
| Brand identity | Mission, positioning, value proposition, voice, prohibited wording, logo, colors, fonts |
| Product facts | Features, pricing, actual limitations, approved claims, public links |
| Audience | Personas, interview notes, survey results, objections, jobs to be done |
| Creative library | Approved imagery, ads, email templates, prior landing pages |
| Campaign history | Goals, channels, content calendar, experiments, reports and learnings |
| Review rules | Owners, approval stages, privacy restrictions, claims that need evidence |

Suggested structure: Brand Guide → Audience Research → Product Facts → Campaigns → Creative Assets → Performance → Templates. Record last-reviewed dates and keep old material clearly marked.

## Core workflows

| Stage | Example deliverables |
|---|---|
| Research | Market map, competitor comparison, customer objections, SEO/GEO hypotheses with source links |
| Strategy | Positioning, audience segments, campaign brief, channel plan, content calendar |
| Copy | Landing-page copy, ad variants, email drafts, social posts, presentation narrative |
| Design | Visual directions, moodboards, ad formats, design briefs or editable assets where supported |
| Video and audio | Scripts, storyboards, captions, edits of supplied footage, original audio where supported |
| Distribution | Draft newsletters and social content; supported external actions only with appropriate access |
| Measurement | Channel comparison, attribution gaps, experiment hypotheses and reports |

The official plugin page lists skills for campaign emails, marketing briefs, video editing/export, visual ads, email templates, market research and initial setup, among others. This is not a guarantee of any particular provider action.

## Integration map

The list below combines names visible in the supplied interface screenshot with partner examples in the [OpenAI launch announcement](https://openai.com/index/market-beyond-your-means/). Descriptions are practical interpretations of each tool's role, not a guarantee that its full product functionality is exposed to ChatGPT. The screenshot has collapsed “+N” entries; the list is not exhaustive. Check the [plugin directory](https://openai.com/business/plugins/) and the specific app card for current availability, permissions and pricing.

### Brand assets & context

| Tool | Purpose |
|---|---|
| Airtable | Organize brand assets and campaign records |
| Brandfolder | Find approved creative assets |
| Dropbox | Retrieve shared files |
| Google Drive | Find briefs, brand guides and reports |
| Notion | Reference brand guidelines and templates |
| Slack | Use team discussions and decisions |
| SharePoint / WorkIQ | Find approved enterprise resources |

### Market & audience research

| Tool | Purpose |
|---|---|
| Ahrefs | SEO keywords and competitor research |
| Exa | Web research and discovery |
| Meltwater | Media monitoring and social listening |
| Profound | Visibility in AI-powered search |
| Semrush | SEO, search demand and competitive insights |
| SurveyMonkey | Analyze survey feedback |
| TinyFish | Web research across sites |

### Planning & briefs

| Tool | Purpose |
|---|---|
| Adobe CX Enterprise Coworker | Customer experience workflows |
| Asana | Campaign tasks and deadlines |
| Beautiful.ai | Presentation creation |
| Hightouch | Audience activation and marketing data |
| monday.com | Campaign planning and collaboration |
| Gamma | Pitch decks and presentations |

### Design & landing pages

| Tool | Purpose |
|---|---|
| Adobe | Creative design and asset editing |
| Canva | Branded graphics and layouts |
| Figma | Design files and prototypes |
| Framer | Landing pages and websites |
| Lovable | Prototype web applications |
| Replit | Build working page prototypes |

### Multimedia & ads

| Tool | Purpose |
|---|---|
| Adobe Express | Social and promotional creative |
| CapCut | Edit short videos |
| Creative Claw | Creative production; inspect the app card for supported actions |
| Descript | Transcript-based video and audio editing |
| Runway | AI video creation |
| Higgsfield | AI visual and video production |
| Magnific | AI visual creation and enhancement |
| vidIQ | YouTube topic, packaging and retention insights |
| Remotion | Programmatic video production |
| Suno | Music creation, subject to applicable rights |

### Distribution & performance

| Tool | Purpose |
|---|---|
| ActiveCampaign | Email marketing and automation |
| Adspirer | Advertising workflows and performance |
| HubSpot | CRM and marketing workflows |
| Intuit Mailchimp | Email campaigns and newsletters |
| Salesforce Marketing Cloud | Marketing channels and customer journeys |
| Postiz | Social content management |
| Adobe Customer Journey Analytics | Customer journey analysis |
| Supermetrics | Cross-channel reporting |

Some tools cover several stages; Airtable, for example, can also organize campaign planning. The announcement includes examples such as Slack and Notion for context and multiple video editors. Install only what you need.

## Practical prompts

### 1. Brand identity

> @Marketing Review my website, approved brand guidelines and previous campaigns. Produce a brand guide with positioning, target audiences, tone, vocabulary, visual rules and prohibited claims. Link every factual rule to its source; list conflicts separately.

### 2. Competitor & SEO research

> @Marketing Compare five competitors for [product] in [market]. Summarize audiences, offers, price evidence, keywords, positioning, channels and underserved needs. Add source URLs, dates and unknowns. Separate evidence from hypotheses.

### 3. Launch plan

> @Marketing Build a 30-day launch plan for [product] based on our templates and research. Include a campaign brief, audience segments, funnel, calendar, deliverables, owners, budget assumptions and measurable goals. Draft only; do not publish or spend.

### 4. Content & YouTube

> @Marketing Create five original YouTube video concepts for [audience] about [topic]. Use vidIQ if available. For each give audience intent, hook, three titles, thumbnail brief, outline, CTA, and Shorts ideas. Mark search-volume and performance claims that lack data.

### 5. Landing page & ad creative

> @Marketing Draft a landing page for [course], with headline, benefits, curriculum, FAQ and CTA. Use Canva or Figma if available to create three distinct ad concepts (1:1, 4:5, 9:16). Use approved proof only. Provide editable outputs where supported.

### 6. Email sequence

> @Marketing Draft a five-email onboarding sequence using the approved tone and customer segments. Include subject-line pairs, preheaders, a single CTA per email and mobile review notes. Save drafts or templates if supported; never send without approval.

### 7. Video repurposing

> @Marketing Turn my supplied 20-minute tutorial into three original Shorts. Identify timestamps in my footage, write captions, propose visual cuts and a CTA, and use an available editor if supported. Preserve the source and verify the exported result.

### 8. Campaign reporting

> @Marketing Analyze the attached advertising and CRM exports. Compare results with targets by channel and period. Calculate CTR, CPC, CPA, ROAS and conversion rates with explicit denominators. Flag attribution gaps and propose three testable experiments, without changing budgets.

## Metrics and reporting

| Metric | Formula |
|---|---|
| CTR | Clicks / impressions × 100% |
| CPC | Ad spend / clicks |
| Conversion rate | Conversions / explicitly defined eligible visits or clicks × 100% |
| CPA | Ad spend / attributed acquisitions |
| CAC | Defined acquisition costs / new customers |
| ROAS | Attributed revenue / ad spend |
| Email unsubscribe rate | Unsubscribes / delivered emails × 100% |

Use a consistent reporting window, currency, conversion event and attribution model. Flag missing data, zero denominators and inconsistent reporting definitions. For YouTube, examine impressions CTR, average view duration, retention and subscriber gains alongside traffic sources.

## Review and limitations

- The plugin's rollout does not guarantee every integration is available, included in a ChatGPT subscription, or free of third-party limits.
- Connecting an external app does not give access to resources outside the provider account's permissions. A shared Space page may expose copied text to readers, while a link remains subject to source permissions.
- Read connected-app data policies and avoid sending customer personal data, credentials or confidential assets unnecessarily. Use anonymized or aggregated research where practical.
- Verify citations, product claims, copyright/license status, prices and metrics before using outputs publicly.
- Keep publication, email sending, ad spend, CRM changes and external edits under human approval. A draft is not proof of an executed action.
- Do not use results as a guarantee of clicks, revenue or search rankings. Test against real data.
- The Marketing plugin is separate from **ChatGPT Ads Manager**; drafting a campaign does not automatically purchase placements in ChatGPT.

## Sources

- [OpenAI announcement — 18 Dec 2026](https://openai.com/index/market-beyond-your-means/)
- [Marketing plugin — features and skills](https://openai.com/business/plugins/marketing/)
- [Getting started with ChatGPT for Marketing](https://help.openai.com/en/articles/20001758-getting-started-with-chatgpt-for-marketing)
- [Direct plugin page](https://chatgpt.com/plugins/plugin_connector_1p_d0f81c9e5630819183c5619932542f94?open_in_app=)
- [Plugins documentation](https://learn.chatgpt.com/docs/plugins)
- [Connected apps and data sharing](https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt)
- [Managing app accounts](https://help.openai.com/en/articles/20001494-connecting-and-managing-app-accounts-in-chatgpt)
- [Managing app permissions](https://help.openai.com/en/articles/20001495-managing-app-permissions-in-chatgpt)
- [Launch campaign kit example](https://learn.chatgpt.com/use-cases/launch-campaign-kit)
- [Creative Production plugin](https://openai.com/business/plugins/creative-production/)
- [Plugin directory](https://openai.com/business/plugins/)
