**EN** | [RU](README.ru.md)

# Unslop Dashboard

[← Back to Helpers](../../README.md)

[Unslop Dashboard](https://github.com/yasirnoori/unslop-dashboard) is an MIT-licensed Claude skill that refines the visual design of AI-generated product interfaces. It is intended for dashboards, admin panels and boards rather than marketing landing pages.

## What it does

The skill takes an existing UI (code, screenshot or Figma frame) and applies a consistent design approach while checking that the original content is preserved.

| Stage | Design goal |
| --- | --- |
| Layout | Consistent spacing, purposeful card grouping and clear hierarchy. |
| Color | Restrained surfaces, subtle borders, one primary accent and meaningful status colors. |
| Icons | A consistent icon family and stroke weight. |
| Typography | Prominent metrics, readable labels and coherent text styles. |
| Data visualization | Compact charts based on actual data rather than decorative placeholders. |

The upstream project provides design tokens and components in `assets/unslop.css`, component guidance in `references/components.md`, the procedure in `SKILL.md`, and three dependency-free charts in `assets/charts.js`. It uses Geist and Inter fonts and Hugeicons. Existing brand colors can replace the default accent.

## Install

For Claude Code, review the repository and then install the skill for the current user:

```bash
git clone https://github.com/yasirnoori/unslop-dashboard.git
mkdir -p ~/.claude/skills
cp -r unslop-dashboard/unslop-dashboard ~/.claude/skills/
```

For the Claude app, package the inner `unslop-dashboard` directory as a ZIP and upload it through the skills management interface, if available.

## Practical examples

| Scenario | Example request |
| --- | --- |
| SaaS analytics | Apply the unslop-dashboard skill to this analytics page. Improve KPI hierarchy and chart readability. Keep the existing numbers and filters. |
| Admin panel | Refine the layout of the user management screen. Keep all actions, permissions and table columns unchanged. |
| Logistics dashboard | Make shipment status, delays and delivery costs easier to scan. Use the existing data and preserve all status distinctions. |
| Kanban board | Standardize card spacing and typography, preserving every column, card and workflow action. |

The upstream repository includes a delivery dashboard demonstration: compare `examples/before.html` and `examples/after.html`.

## Browser QA checklist

A design skill does not replace testing the rendered interface. After applying it:

- Compare the original and updated screens at desktop and mobile widths.
- Check KPI alignment, overflow, spacing and text wrapping with long labels and large values.
- Test empty, loading, error and populated states.
- Verify chart values, units, labels and dates against the data source.
- Check contrast, keyboard focus and status indicators that do not rely solely on color.
- Confirm that filtering, sorting, navigation and existing actions still work.

## Sources

- [Official repository, installation guide and demonstrations](https://github.com/yasirnoori/unslop-dashboard).

