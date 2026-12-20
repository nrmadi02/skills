[All skills](../README.md)

# Better Sidebar

[Better Sidebar](../skills/better-sidebar/SKILL.md) helps a coding agent review navigation in your application. It follows a concrete task through the existing components, routes and access rules. It reports evidence, proposes fixes and waits for your approval before editing files.

## Install

View [Better Sidebar on skills.sh](https://www.skills.sh/nrmadi02/skills/better-sidebar) or install it directly from your project directory. Select your agent when prompted.

```sh
npx skills add nrmadi02/skills --skill better-sidebar
```

## Try it

Invoke `/better-sidebar` in Claude Code or `$better-sidebar` in Codex. Describe a task the agent can reproduce.

> Collapse the sidebar and open Transactions with the keyboard. Select Pending, then check where focus lands. Compare the links shown to a cashier and an auditor. Show me the findings before editing.

Approve individual findings by ID. For example, “Apply S1 only and keep the existing router and design tokens.”

## What the review covers

- [Architecture and permissions](../skills/better-sidebar/references/architecture.md)
- [Keyboard, pointer and touch interactions](../skills/better-sidebar/references/interaction.md)
- [Animation and performance](../skills/better-sidebar/references/motion.md)
- [Visual quality and verification](../skills/better-sidebar/references/quality.md)

The skill contains Markdown instructions and references. It runs no installation scripts.
