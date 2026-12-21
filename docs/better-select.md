[All skills](../README.md)

# Better Select

[Better Select](../skills/better-select/SKILL.md) helps a coding agent audit, fix or build web select controls, listboxes and comboboxes. It compares native `<select>` against custom primitives, checks chevron and long-label spacing, traces keyboard and form submission behavior, and inspects popup animation glitches. It reports evidence, proposes fixes or control options and waits for your approval before editing files.

## Install

View [Better Select on skills.sh](https://www.skills.sh/nrmadi02/skills/better-select) or install it directly from your project directory. Select your agent when prompted.

```sh
npx skills add nrmadi02/skills --skill better-select
```

## Try it

Invoke `/better-select` in Claude Code or `$better-select` in Codex. Describe an existing field to audit or a new field to build.

> Inspect the shipping select at checkout. Measure the icon inset from the inside border edge and the clearance for the longest label. Click directly on the arrow, navigate by keyboard, cancel with Esc and check FormData. Show me the findings before editing.

Approve individual findings by ID. For example, “Apply S1 only and keep the existing form contract and design tokens.”

## Try building a select from scratch

> I need a destination city field for 17 cities with one disabled option and a few long labels. Compare native and custom options for keyboard use, touch, required validation and reset. Explain your recommendation and wait for my approval before writing code.

A finding includes a stable ID, impact, supporting evidence, a proposed change and a repeatable check. Automated scans and code inspection cannot replace testing with real screen readers and touch hardware.

## What the review covers

- [Architecture and form contracts](../skills/better-select/references/architecture.md)
- [Interaction, keyboard, touch and scrolling](../skills/better-select/references/interaction.md)
- [Accessibility evidence, WCAG 2.2 and forced colors](../skills/better-select/references/accessibility.md)
- [Motion, interruption glitches and performance](../skills/better-select/references/motion.md)
- [Visual quality, chevron geometry and verification](../skills/better-select/references/quality.md)

The skill contains Markdown instructions and references. It runs no installation scripts.
