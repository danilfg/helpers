**EN** | [RU](README.ru.md)

# Agentic AI, Automation & Startup Research

[← Back to Helpers](../../README.md)

A practical learning path for building AI agents, shipping software, automating business processes, and discovering customer problems.

## Learning resources

Inspired by a four-topic Threads recommendation from [@polishuk01](https://www.threads.com/@polishuk01). The screenshots contain no direct video links. The resources below were independently located; the exact four recommended videos could not be confirmed.

| Topic | Resource | What to learn |
| --- | --- | --- |
| Agentic AI in ~2 hours | [AI Agents FULL COURSE 2027 — Nick Saraev](https://www.youtube.com/watch?v=EsTrWCV0Ph4) | Agent setup, tools, reusable skills, MCP, orchestration, context and verification. |
| Claude Code: build and sell | [Claude Code Full Course: Build & Sell — Nick Saraev](https://www.youtube.com/watch?v=QoQBzR1NIqI) | Project instructions, hooks, skills, subagents, Git workflows and deployment. |
| 500 ready-made AI workflows | [n8n AI workflow library](https://n8n.io/workflows/categories/ai) · [Ready-to-use n8n workflows (video)](https://www.youtube.com/watch?v=7GPQtu1QDzI) | Reuse automation templates instead of starting from scratch. These are alternatives; the specific 500-workflow video is unidentified. |
| AI + Reddit for startup ideas | [How I use Reddit and AI to find winning startup ideas — Greg Isenberg](https://www.youtube.com/watch?v=8vXoI7lUroQ) | Identify recurring pain points, underserved niches, competing solutions and prototype ideas. |

## 1. Agentic AI

An agent combines a language model with a goal, tools, instructions, and a feedback loop. Use deterministic workflows when the sequence is predictable; use an agent when it needs to choose between actions.

## 2. Claude Code

- [Official documentation](https://code.claude.com/docs/en/overview)
- [Claude Code repository](https://github.com/anthropics/claude-code)

Store project conventions in project instructions, run checks locally and in CI, use a feature branch, and review changes before merging.

## 3. Reusable automation workflows

- [n8n template catalog](https://n8n.io/workflows/)
- [n8n AI-specific templates](https://n8n.io/workflows/categories/ai)
- [n8n source repository](https://github.com/n8n-io/n8n)

| Workflow | Example design |
| --- | --- |
| Customer support | Form → classify request → suggest reply → human approval |
| Content preparation | Topic backlog → draft → fact-check → editor approval |
| Research digest | Approved sources → extract facts and links → deduplicate → report |

Before importing community templates, inspect nodes, external endpoints, credentials, data handling and licensing. Set rate limits, retries, cost caps and error handling; test with synthetic data before connecting production accounts.

## 4. Finding startup ideas with AI and Reddit

1. Choose a narrow audience.
2. Search relevant public communities for that audience.
3. Record recurring complaints, existing workarounds, dates and source URLs. Do not collect sensitive personal information; follow platform rules.
4. Ask AI to cluster the evidence, separate facts from hypotheses, and propose the smallest testable solution.
5. Interview potential customers and validate willingness to pay with a prototype or transparent waitlist. Reddit mentions alone do not prove demand.

Example prompt:

> Analyze only the supplied public discussion links and excerpts. Group recurring problems by audience, frequency, impact, existing alternatives and evidence. Return a table with URLs, uncertainty, a proposed MVP and one validation experiment per problem. Do not invent quotes or market-size estimates.

## 5. Pomerado — reusable website integrations vs. computer use

[Open-source repository (MIT)](https://github.com/Pomerado/pomerado) · [Official documentation](https://docs.pomerado.ai/) · [YC company and launch](https://www.ycombinator.com/companies/pomerado) · [OpenAI Skydive](https://openai.com/index/meet-skydive/)

Pomerado (YC F26) creates reusable, parameterized integrations for websites without suitable APIs. An AI-assisted build (called minting) explores a site with Chromium, generalizes a sample task into source code and exposes it through MCP. The resulting integration can run without a model request, although an agent calling it may still use AI. The hosted cloud adds managed deployment, REST APIs and maintenance; the open-source core supports local execution.

| Approach | Best fit |
| --- | --- |
| Pomerado | Repeated, well-defined operations; initial integration creation and subsequent maintenance are required. |
| OpenAI Skydive | New or changing tasks across desktop apps using AI-driven screen interaction. |
| Playwright | Explicit developer-written UI automation with precise assertions, fixtures and CI control. |
| Official API | Prefer when the service offers an appropriate authorized API. |

The YC launch describes vendor-reported 2–4× speed, 10–1000× lower costs and +30% reliability versus browser use. The screenshot's claim of up to 10× against Skydive is not independently substantiated here. OpenAI reports its own speedups versus earlier computer use, a different comparison. A fair benchmark includes the build, failed runs, maintenance, model costs and equivalent task completion quality. For repeat tasks, compare `T_build + N * T_replay` with `N * T_agent`, plus maintenance.

### Local setup

Requirements per the upstream guide: macOS/Linux, Node 24.21 or later in the Node 24 line, OpenAI API key for minting, Chromium and a local MCP client.

```bash
npx -y -p pomerado pomerado-mcp --help
npx -y -p pomerado playwright install chromium
codex mcp add pomerado -- npx -y -p pomerado pomerado-mcp mint --root "$HOME/pomerado-integrations"
```

Configure Codex to forward `OPENAI_API_KEY` from the environment using its MCP settings (see upstream client instructions). Never paste credentials into an agent prompt. Restart/reload and check for the four tools: `mint`, `get_job`, `provide_input`, `cancel_job`.

Review the generated code and schema and validate responses against known values. Compare correctness, latency, retries and cost; use an isolated environment and explicit authorization for writes.

Site changes can break deterministic recipes; no general claim of replacing QA automation or bypassing access controls is justified. Respect site terms and use authorized accounts and data.
