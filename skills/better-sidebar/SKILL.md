---
name: better-sidebar
description: Audit, design, or improve sidebars, navigation rails, drawers, side panels, and nested flyouts across web and native apps. Use for sidebar UX, visual consistency, motion, accessibility, keyboard and focus bugs, responsive behavior, contextual navigation, performance, or refactoring menu and permission logic. Review first and wait for approval before editing. Also applies to requests like "rapikan sidebar saya".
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
| Which accessibility requirements apply? How can I test keyboard access, screen readers or contrast? | [Accessibility evidence and web standards](references/accessibility.md) |
| Why does it jump, flash, lag, or keep moving after the action ends? | [Motion and performance](references/motion.md) |
| Does it fit this design system? What would prove the improvement? | [Visual quality and verification](references/quality.md) |

For a broad audit, cover all five areas proportionally. Follow evidence across areas when a symptom crosses boundaries.
A familiar product reference conveys intent. Identify which behavior matters before adopting its conventions.
Unusual or hybrid sidebars are valid. Describe their actual behavior without forcing them into a preset.

## 3. Recommend and stop

Open with the highest-impact finding, or state that no actionable problem was found.
Keep each finding short and give it a stable ID. Rank blocked tasks, access errors and lost work ahead of cosmetic issues. Rate impact independently of the evidence or WCAG level.

- **ID, impact and symptom.** High for blocked or unsafe actions, medium for a degraded task with a workaround, low for minor friction. Say who is affected.
- **Evidence.** Cite the file and symbol when available. Give the shortest reproduction, expected and actual results, and distinguish observed behavior from code inference. Name any missing check.
- **Basis.** Separate applicable requirements from interaction guidance and design preferences. For a standards claim cite the specific rule, scope and evidence, including relevant exceptions.
- **Change and check.** Give the smallest effective fix, what stays intact, trade-offs and a repeatable check that can fail before the fix. Offer alternatives only when they change the outcome.

For a new build, replace defect claims with proposed behavior, assumptions and acceptance checks.

Example with fictional evidence

> **S1 · Medium · Dismissing the flyout restarts keyboard navigation.** In `SidebarFlyout.tsx`, `close()` removes the focused link on Escape. In the keyboard test the next Tab reached the site logo, forcing users through the header again.
> The [APG disclosure example](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation/) recommends returning to the trigger. Restore focus to the surviving trigger on cancellation. Verify Escape then Tab reaches the next control. Test selecting a link separately.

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
