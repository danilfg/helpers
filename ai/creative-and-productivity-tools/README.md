**EN** | [RU](README.ru.md)

# AI tools for video, diagrams, CAD, agents and finance

[← Back to Helpers](../../README.md)

A cross-category catalog of tools that can automate selected workflows normally handled by video editors, diagramming software, CAD applications and hosted assistants. They are not necessarily full replacements for those products.

| Tool | Purpose | Output or workflow |
| --- | --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Agent-assisted video composition by HeyGen | HTML/CSS animation and MP4 |
| [Diagram Design](https://github.com/cathrynlavery/diagram-design) | Brand-consistent diagrams from a coding agent | Self-contained HTML/SVG |
| [text-to-cad](https://github.com/earthtojake/text-to-cad) | Parametric CAD from natural-language briefs | STEP, STL, 3MF, GLB |
| [OpenDots](https://github.com/CopilotKit/OpenDots) | Self-hostable persistent agent template | Tasks across chat, voice and Slack |
| [Open Net Worth](https://github.com/open-net-worth-ai/open-net-worth) | Self-hosted finance and asset tracking with an AI agent | Budget, ledger, holdings and net-worth reports |

## 1. HyperFrames — video and motion graphics

HeyGen's video composition framework describes scenes with web technologies. It can reuse a site's approved brand colors and typography, combine footage and animated text, preview the composition in a browser and encode the result with FFmpeg.

**Example brief:** Create an original 20-second product explainer from an authorized landing page and supplied screenshots. Use three scenes: problem, demonstration and call to action. Preview timing and render MP4 after review.

See the existing [AI Video Editing guide](../video-editing/README.md) for a CLI workflow. Official sources: [repository](https://github.com/heygen-com/hyperframes), [quick start](https://hyperframes.heygen.com/quickstart).

## 2. Diagram Design — architecture and visual explanations

An agent skill for producing diagrams with reusable visual rules: colors, labels, typography, spacing and diagram-specific layouts. The upstream README lists 54 diagram types at the time of review, including architecture, sequence, and axonometric illustrations; the number can change. Install according to the upstream instructions:

```bash
npx skills add cathrynlavery/diagram-design
```

**Example brief:** Draw a service architecture with a web client, API gateway, application service, queue and database. Add a legend for synchronous and asynchronous paths and output a standalone HTML/SVG file using the supplied brand palette.

Sources: [repository and documentation](https://github.com/cathrynlavery/diagram-design), [gallery](https://cathrynlavery.github.io/diagram-design/). This is a diagram-generation skill, not evidence of full Lucidchart feature parity.

## 3. text-to-cad — engineering models

The agent plugin uses tools including build123d and OpenCASCADE to produce editable model scripts, solid and mesh exports, engineering drawings and manufacturing checks. It supports workflows for printing and machining; actual fabrication is separate.

**Example brief:** Model a simple desk cable holder with a 60 × 30 mm base, 4 mm thickness and rounded edges. Expose dimensions as parameters, create a STEP file for CAD editing and an STL or 3MF for slicing. Verify dimensions and fit before production.

Sources: [repository](https://github.com/earthtojake/text-to-cad), [documentation](https://www.texttocad.dev/), [build123d export guide](https://build123d.readthedocs.io/en/stable/how_to/import_export.html). Generated designs must be checked by a qualified person for safety-critical and load-bearing applications.

## 4. OpenDots — persistent AI coworkers

An MIT-licensed template from CopilotKit for customizable agents with roles, instructions, tools and computer environments. The upstream project describes chat, calls and Slack integration. Model inference, hosting and integrations need configuration; external services can incur costs.

**Example workflow:** Configure an operations agent with read-only access to sample tickets, generate a daily status digest and submit proposed replies for approval before sending.

Sources: [OpenDots repository](https://github.com/CopilotKit/OpenDots), [project announcement](https://www.copilotkit.ai/blog/introducing-opendots). This is distinct from [OpenAI dots](https://openai.com/index/introducing-dots/), a managed ChatGPT feature rather than the open-source repository. Voice calls in an app should not be assumed to include arbitrary autonomous telephone answering.

## 5. Personal finance — Open Net Worth and Monarch Money

The original description is ambiguous: it names Monarch but describes a local AI finance assistant. [Monarch Money](https://www.monarch.com/) is a subscription product ([official pricing](https://help.monarch.com/hc/en-us/articles/9136169422996-Pricing)), not a verified free local-only GitHub project.

[Open Net Worth](https://github.com/open-net-worth-ai/open-net-worth) is a separately identified AGPL-3.0 self-hosted alternative, not a confirmed match to the original post. It combines budgeting, accounts, assets and liabilities with an agent; a local model or an external model provider can be configured.

**Example workflow:** Import a synthetic CSV of accounts and transactions, reconcile the balances, compute net worth as assets minus liabilities and ask for an explanation of month-to-month changes. Review results against the source records.

Local hosting is not the same as complete offline operation: external model APIs, bank connectors and market-data services may send data outside the device. Inspect permissions, use encryption and keep financial integrations read-only when possible.

## Verification notes

- The discovery post did not provide repository URLs; the first four project matches were identified from their documented features. The fifth remains uncertain.
- GitHub stars are changing popularity indicators, not independent quality or security benchmarks, so the numbers from the post are omitted.
- Open-source code does not guarantee free inference, hosting, stock assets, external services or feature parity with paid software.
- Review licenses, install scripts, dependencies and data permissions before running unfamiliar agent skills.
