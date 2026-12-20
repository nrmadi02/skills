---
name: better-sidebar
description: Audit, design, or improve sidebars, navigation rails, drawers, side panels, and nested flyouts across web and native apps. Use for sidebar UX, visual consistency, motion, keyboard and focus bugs, responsive behavior, contextual navigation, performance, or refactoring menu and permission logic. Review first and wait for approval before editing. Also applies to requests like "rapikan sidebar saya".
---

# Better Sidebar

Help the user improve their own sidebar. Preserve the product's navigation model, visual language, and technology choices.
Write to the user in their language. Keep implementation names and code in the project's conventions.

## 1. Establish scope

- A bare invocation means a read-only audit of the sidebar in the current project.
- For a focused request, trace the affected behavior and its immediate dependencies. Keep unrelated work out of the proposal.
- For a new sidebar, inspect the surrounding app and propose a design that fits its tasks, data, and interaction patterns.
- If several unrelated sidebars exist, use the user's route, screenshot, or file as the anchor. Ask only if choosing a target would change the work.
- With only a screenshot, review what is visible. Request the relevant code or a runnable example before diagnosing implementation details.
- If the user already approved a concrete proposal in this conversation, resume that scope at step 4.

## 2. Trace one real task

Start with a user journey, such as opening a nested destination from a collapsed rail.
For a tool or inspector panel, follow an action, a selection, or an unsaved edit instead of assuming routes.

1. Identify who owns the shell, destinations, access decisions, current selection, and transient UI.
2. Follow the task through each relevant presentation. Check shared layouts and alternate entry points.
3. Inspect the project's components, tokens, and analogous interactions to establish the visual baseline.
4. Reproduce the problem when possible. Record the trigger, expected outcome, observed result, and evidence.
5. Separate intentional product differences from defects. Keep working behavior and explain when no change is justified.

During this pass, use inspection and non-mutating checks only. Do not edit files, install packages, or change persistent user data.
Distinguish observed behavior from code inference. Label any untested hypothesis and give a way to confirm it.

### Read only the references the task needs

| Question | Reference |
| --- | --- |
| Why is a destination present, missing, stale, or active? Is the code hard to change? | [Architecture and permissions](references/architecture.md) |
| How should the panel respond to hover, touch, focus, keyboard, and viewport changes? | [Interaction and accessibility](references/interaction.md) |
| Why does it jump, flash, lag, or keep moving after the action ends? | [Motion and performance](references/motion.md) |
| Does it fit this design system? What would prove the improvement? | [Visual quality and verification](references/quality.md) |

For a broad audit, cover all four areas proportionally. Follow evidence across areas when a symptom crosses boundaries.
A familiar product reference conveys intent. Identify which behavior matters before adopting its conventions.
Unusual or hybrid sidebars are valid. Describe their actual behavior without forcing them into a preset.

## 3. Recommend and stop

Open with the highest-impact finding, or state that no actionable problem was found.
For each material recommendation give it a stable ID and include the following details.

- **Evidence** — file and symbol or a reproducible interaction, expected versus observed behavior.
- **Impact** — who is affected and whether a task is blocked, degraded, or merely less polished.
- **Change** — the smallest effective fix, what stays intact, and any meaningful trade-off or dependency.
- **Check** — a concrete success condition that can fail before the change.

Rank access errors, unreachable destinations, and lost work ahead of cosmetic details.
Separate confirmed defects from optional design choices. Present alternatives only when they change the outcome.
For a new build, replace defect claims with the proposed behavior, assumptions, and acceptance checks.

Use this example only as a guide to the level of detail.

> **S1 · High** — Selecting a child rebuilds the compact list with its parent expanded for one frame.
> Icons below it move before settling. Keep the rail mounted and update selection independently.
> Check the icons' vertical positions throughout selection and verify the correct branch opens later.

**Stop here.** Ask which IDs the user approves. Wait for their response before making changes.
An initial request to fix or build starts the review. Approval concerns the recommendations the user has seen.
For an audit-only request, deliver the review and finish. If nothing needs changing, say so and finish.
Answer questions without treating them as approval. If the user approves only S1, leave all other findings untouched.

## 4. Implement approved work

Recheck the affected code for intervening changes. Preserve unrelated work and existing public contracts.
Use project primitives first. Keep new abstractions proportional to demonstrated duplication or independent responsibilities.
Keep route, permission, and data changes outside a visual-only request.
When a new dependency or scope change is necessary, explain why and obtain approval for that addition.
Continue any independent approved work.

## 5. Verify the same journey

Repeat the original interaction under comparable conditions. Include interruption and recovery where relevant.
Run the project's applicable checks and add a focused regression test when the behavior is reproducible.
Compare behavior before and after, including unaffected variants that share the changed code.
Report the approved IDs completed, evidence, remaining uncertainties, and anything explicitly deferred.
Never claim a runtime, accessibility, security, or performance result from code inspection alone.
