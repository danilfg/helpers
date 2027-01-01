**EN** | [RU](README.ru.md) | [Home](../../README.md)

# Sales automation, CRM & lead research

A curated list of ten repositories for market research, inbound lead management, newsletters, remote-job discovery and workflow automation. They are complementary tools, not a single turnkey CRM.

## 1. Research, discovery and data quality

| Tool / upstream repository | Purpose | Practical example | Limitations |
| --- | --- | --- | --- |
| [Google Maps Scraper](https://github.com/gosom/google-maps-scraper) | Business listing research; exports CSV/JSON; local CLI, UI, API and MCP. | Compare public company websites and service categories for a small market study. | Use only sources you are permitted to collect and reuse; coverage and speed vary. |
| [Huginn](https://github.com/huginn/huginn) | Self-hosted event-driven agents for feeds, webhooks, scheduled checks and notifications. | Track changes to a public RSS feed or an allowed careers page and send a digest to Telegram. | Not inherently an LLM agent; Reddit/X integrations depend on access and platform limits. |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | Web content extraction and crawling for structured research and AI; local, self-hosted and cloud options. | Summarize service descriptions from company websites you are authorized to process. | Cloud capabilities and costs may differ from local/self-hosted editions; validate extracted facts. |
| [Check If Email Exists (Reacher)](https://github.com/reacherhq/check-if-email-exists) | Email-address validation using a CLI, Rust library or HTTP backend without delivering a message. | Check addresses voluntarily supplied through your own registration form before importing them. | SMTP restrictions and catch-all servers can lead to uncertain results; verification does not imply consent or guarantee inbox delivery. |
| [Remote In Tech / Remote Jobs](https://github.com/remoteintech/remote-jobs) | Community-maintained directory of remote-friendly tech companies ([directory](https://remoteintech.company)). | Shortlist employers for remote roles; confirm country, contract and hiring restrictions on official careers pages. | Not a live vacancy guarantee; company counts and policies change. |

## 2. CRM, communication and automation

| Tool / upstream repository | Purpose | Practical example | Limitations |
| --- | --- | --- | --- |
| [Listmonk](https://github.com/knadh/listmonk) | Self-hosted newsletter and subscriber manager backed by PostgreSQL (AGPLv3). | Send a monthly course newsletter to subscribed learners; manage segments and unsubscribes. | Requires infrastructure and a mail delivery provider; maintain opt-in and suppression lists. |
| [Twenty](https://github.com/twentyhq/twenty) | Extensible CRM with records, configurable objects and views; cloud and self-hosted options. | Track inbound service inquiries and move deals through New → Qualified → Meeting → Won/Lost. | Review which features are included in each edition; maintain access controls and backups. |
| [n8n](https://github.com/n8n-io/n8n) | Visual workflow automation with code, connectors, AI nodes and self-hosting. | On a website form submission, validate fields, create a CRM record and notify a manager. | Fair-code/source-available, not conventional OSI open source; review its [license model](https://docs.n8n.io/n8n-community-license/). External services may cost extra. |
| [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Agent platform for delegating multi-step tasks and building research/automation workflows. | Prepare a research brief from approved sources and draft a response for human review. | Review current component licenses, model costs and tool permissions; agent outputs need verification. |
| [Browser Use](https://github.com/browser-use/browser-use) | AI-driven browser automation for navigation, interaction and structured task completion. | On an authorized staging site, fill a test form and verify the resulting CRM record; compare against deterministic Playwright tests. | Use authorized sites/accounts; require human confirmation before external submissions or irreversible actions. |

## 3. Example architectures

### Inbound sales inquiries

```mermaid
flowchart TD
    A[Website form: voluntary inquiry] --> B[n8n: validate and deduplicate]
    B --> C[Twenty: person and opportunity]
    C --> D[Notify sales manager]
    D --> E[Human review and response]
    B --> F{Newsletter opt-in?}
    F -->|Yes| G[Listmonk: subscribed audience]
    F -->|No| H[No newsletter]
```

Example: a customer submits a service inquiry with contact details. Keep optional marketing consent separate; record the source and status in the CRM.

### Market research

1. Form a research question (e.g., which companies offer a particular service in a region).
2. Gather permitted public company-level information from official websites or approved data sources.
3. Use Firecrawl or Google Maps Scraper where access and reuse are permitted, then review results for accuracy.
4. Save only relevant company-level data, with source URLs and verification dates.
5. Use Huginn to monitor allowed feeds; use AutoGPT to draft a summary, not to send unsolicited messages.

### Remote job search

Use Remote In Tech to create a company shortlist; use official careers pages and permitted feeds to find relevant positions. Track role, required skills, location restrictions, contract terms, job URL, last checked date, and application status. Use Huginn or n8n for alerts, but verify eligibility and submit applications manually.

## 4. Recommended starting stack

| Need | Start with | Add later |
| --- | --- | --- |
| Track inquiries and opportunities | Twenty | n8n |
| Newsletter for consenting subscribers | Listmonk | n8n |
| Monitor job announcements or updates | Huginn + Remote In Tech | Firecrawl |
| AI-assisted web research | Firecrawl | AutoGPT / Browser Use |

Avoid deploying all ten at once. Start with one use case, measure time saved, and add components only when needed.

## 5. Costs, reliability and operational checklist

- Free source code does not mean zero operating costs: hosting, storage, backups, SMTP delivery, API usage and LLM tokens may incur charges.
- Check upstream license and feature boundaries before hosting a tool for customers; n8n is fair-code/source-available and some projects have mixed or commercial components.
- Keep secrets out of repositories and logs; restrict agent/browser permissions and use test accounts for testing.
- Respect website access restrictions, applicable privacy rules and communication preferences. Do not treat publicly listed contacts as permission for unsolicited campaigns.
- Do not interpret email verification as a guarantee of accuracy, consent or delivery. Record uncertain results separately.
- Deduplicate records, check sources, provide unsubscribe handling, and require human approval before messages or external actions.
- Measure qualified inquiries, response time, opted-in subscribers, delivery failures, and hours saved; avoid rewarding sheer message volume.

## Sources

Each tool name links to its upstream GitHub repository and documentation. Descriptions were checked against the upstream READMEs on 2026-12-29. Additional documentation: [Firecrawl](https://docs.firecrawl.dev/), [Listmonk](https://listmonk.app/docs/), [Twenty](https://docs.twenty.com/), [n8n](https://docs.n8n.io/), [Browser Use](https://docs.browser-use.com/).

Discovery source: screenshots of a Threads post by @anna.khobta. No direct post URL was provided. The claims about extraction in 10 minutes, 877+ companies and free operation are not independently established; this guide uses the upstream project descriptions instead. Google Maps Scraper and Remote Jobs are generic names, so the matching repositories were selected by their documented purpose.

> This is a research and reference guide, not an endorsement, installation test, security audit or legal assessment.
