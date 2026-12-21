# Agent skills by Nur Ahmadi

A collection of skills for reviewing and improving UI components in web and native apps. Pick the component you’re working on and give your coding agent a task to trace. The agent checks your existing code and design system, explains what it found, and waits for your approval before making changes.

## Available skills

| Skill | When to use it | Links |
| --- | --- | --- |
| [Better Sidebar](docs/better-sidebar.md) | Fix a flyout that closes too early, trace lost keyboard focus, or check why two views show different menu items for the same role. | [Source](skills/better-sidebar/SKILL.md) · [skills.sh](https://www.skills.sh/nrmadi02/skills/better-sidebar) |
| [Better Select](docs/better-select.md) | Audit cramped chevrons, long-label collisions, keyboard or FormData bugs, and glitchy popup animations, or choose between native and custom selects from scratch. | [Source](skills/better-select/SKILL.md) · [skills.sh](https://www.skills.sh/nrmadi02/skills/better-select) |

## Installation

From your project directory, choose which skills to install and which agents to use.

```sh
npx skills add nrmadi02/skills
```

List available skills without installing them.

```sh
npx skills add nrmadi02/skills --list
```

Install a single skill by name.

```sh
npx skills add nrmadi02/skills --skill better-sidebar
npx skills add nrmadi02/skills --skill better-select
```

## Getting a useful review

Describe the action you took, what you expected, and what happened instead. Include a route, file, or screenshot when the app has several versions of the same component.

> When I dismiss the popup with Escape, I expect focus to return to its trigger. Instead, the next Tab takes me to the top of the page. Trace the focus change and recommend the smallest fix.

Review the findings and choose which ones to apply. You can approve a single fix and ask the agent to repeat the original steps to verify it.
