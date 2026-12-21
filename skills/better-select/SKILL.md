---
name: better-select
description: Audit, fix, or build select fields, dropdown pickers, listboxes, and comboboxes. Use for native vs custom decisions, cramped chevrons and long-label collisions, keyboard and screen reader issues, list scrolling and positioning, popup animation glitches and interrupted transitions, form submission bugs, or refactoring select code for SOLID readability. Review or recommend first and wait for approval before editing. Also applies to requests like "rapikan select" and "buat select dari awal". Excludes action menus, SQL SELECT, and text selection.
---

# Better Select

Help the user audit, fix, or build a select control that fits their product. Preserve the project's component library, visual tokens, and form contracts.
Write to the user in their language. Keep implementation names and code in the project's conventions.

## 1. Establish scope

- A bare invocation means a read-only audit of the select in the current project.
- For a focused fix, trace the affected field, its shared primitive or wrapper, and its form callers. Keep unrelated fields out of the proposal.
- For a new select from scratch, inspect surrounding forms, expected option scale, validation, target devices, and installed primitives before proposing native vs custom options.
- If several unrelated selects exist, anchor on the user's route, file, or screenshot. Ask only if choosing a target would change the work.
- With only a screenshot, label visual findings as visual. Request the relevant code or a runnable page before diagnosing keyboard, ARIA, or exact CSS causes.
- If the user already approved a concrete proposal in this conversation, resume that scope at step 4.

## 2. Trace one real task

Start with a real form task: locating the field by its visible label, opening it, scanning options, cancelling or confirming a choice, and submitting or resetting the form.

1. Identify who owns the option catalog, committed form value, transient highlight and open state, validation, and popup presentation.
2. Follow the field across closed, open, highlighted, selected, disabled, error, and narrow-screen states using mouse, keyboard, and touch where available.
3. Inspect adjacent form controls, spacing tokens, and installed UI primitives to establish the visual and technical baseline.
4. Reproduce the problem when possible (or map the required form contract for a new field). Record the trigger, expected outcome, observed result, and evidence.
5. Separate intentional design differences from defects. Keep a working native `<select>` native when no custom behavior is justified.

During this pass, use inspection and non-mutating checks only. Do not edit files, install packages, or mutate persistent data.
Distinguish observed behavior from code inference. Label any untested hypothesis and give a concrete way to confirm it.

### Read only the references the task needs

| Question | Reference |
| --- | --- |
| Native `<select>` vs custom primitive? Wrong `FormData`, reset, async data, or tangled SOLID boundaries? | [Architecture and form contracts](references/architecture.md) |
| Keyboard flow, highlight vs commit, `Esc`, scrolling, touch, or popup placement inside dialogs? | [Interaction and state](references/interaction.md) |
| Which WCAG 2.2 criteria or APG combobox/listbox patterns apply? How to test screen readers, contrast, or forced colors? | [Accessibility evidence and web standards](references/accessibility.md) |
| Popup jumps, flashes, clips abruptly, blocks clicks during exit, or lags on large lists? | [Motion and performance](references/motion.md) |
| Cramped chevron, overlapping long text, misaligned borders, RTL/zoom checks, or regression matrix? | [Visual quality and verification](references/quality.md) |

For a broad audit or a new build, cover all relevant areas proportionally. Follow evidence across areas when a symptom crosses boundaries.
Keep simple controls simple; never replace a native select solely to restyle its arrow.

## 3. Recommend and stop

Open with the highest-impact finding, or state that no actionable problem was found.
Keep each finding short and give it a stable ID. Rank blocked clicks, corrupted form values, lost focus, and keyboard traps ahead of cosmetic spacing. Rate impact independently of evidence or WCAG level.

- **ID, impact and symptom.** High for blocked actions, broken submission, or wrong saved values; medium for a degraded task with a workaround; low for minor friction. Say who is affected.
- **Evidence.** Cite the file and symbol when available. Give the shortest reproduction, expected vs actual results, and distinguish observed behavior from code inference. Name any missing check.
- **Basis.** Separate applicable web requirements from APG interaction conventions and visual preferences. For a standards claim cite the specific criterion, scope, and exceptions.
- **Change and check.** Give the smallest effective fix, what stays intact, trade-offs, and a repeatable check that fails before the fix. Offer alternatives only when they change the outcome.

For a new build, compare native and custom options (and alternatives like radios or an editable combobox when relevant) with concrete costs for this task, recommend one, and list proposed behavior, assumptions, and acceptance checks.

Example with fictional evidence

> **S1 · High · Decorative chevron blocks clicks and crowds long labels.** In `ShippingSelect.tsx`, the `<ChevronDown>` SVG sits at `right: 0` without `pointer-events: none`, while the `<select>` reserves only `12 px` of end padding. In Chromium, clicking directly on the arrow never opens the picker, and long labels run under the icon at `360 px`.
> Preserve the native `<select>`, add `pointer-events: none` and `aria-hidden="true"` to the icon, and derive both icon inset and `padding-inline-end` from shared tokens (`inset + icon + gap`). Verify `elementFromPoint` on the arrow center reaches the `<select>` and the longest label keeps visible clearance at `360 px`.

**Stop here.** Ask which IDs (or which proposed control design) the user approves. Wait for their response before making changes.
An initial request to fix or build starts the review. Approval concerns the recommendations the user has seen.
For an audit-only request, deliver the review and finish. If nothing needs changing, say so and finish.
Answer questions without treating them as approval. If the user approves only S1, leave all other findings untouched.

## 4. Implement approved work

Recheck the affected code for intervening changes. Preserve unrelated fields and existing public contracts.
Reuse installed accessible primitives before writing custom listbox or keyboard logic. Keep simple native controls small and dependency-free.
Derive icon placement and text clearance from the same spacing tokens, and keep form value ownership separate from transient highlighting.
When a new dependency or scope expansion is necessary, explain why and obtain approval before adding it.

## 5. Verify the same journey

Repeat the original interaction under comparable conditions: clicking directly on the arrow, selecting the longest label, navigating by keyboard, cancelling with `Escape`, confirming with `Enter`, checking `FormData` and reset, and reversing motion mid-flight if animated.
Inspect narrow and wide viewports, zoom, forced colors, reduced motion, and RTL where relevant.
Run the project's applicable checks and add a focused regression test when the behavior is reproducible.
Report the approved IDs completed, measured evidence, remaining manual checks (such as real screen readers, physical touch devices, or untested browsers), and anything explicitly deferred.
Never claim a runtime, accessibility, or animation smoothness result from code inspection alone.
