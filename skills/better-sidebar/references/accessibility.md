# Accessibility review

Start with one task and the [interaction pattern](interaction.md) the product actually uses. Record the platform, route, panel state, role, input method and expected destination. Keep the audit within the requested scope.

## Decide what supports the finding

- **Web requirement.** Identify the relevant [WCAG 2.2 criterion](https://www.w3.org/TR/WCAG22/) or [WAI-ARIA requirement](https://www.w3.org/TR/wai-aria-1.2/). Check applicability, conformance level and exceptions before calling a failure. Cite the criterion and observed barrier. If evidence is incomplete, describe the risk and the missing test.
- **Pattern guidance.** The [ARIA Authoring Practices Guide (APG)](https://www.w3.org/WAI/ARIA/apg/about/introduction/) illustrates interaction conventions. A different key binding alone does not establish a WCAG failure. Check whether the task is still operable and predictable.
- **Product choice.** Label preferences such as a wider row, a different focus style or an optional shortcut separately. Keep them out of a focused defect report unless they affect the task.
- **Native controls.** Use the platform's accessibility semantics, navigation and back behavior, text scaling, target units and testing tools. Apply the web checks to web content within a hybrid app. Trace focus across the boundary. Avoid prescribing DOM attributes or CSS pixels for native controls.

## Web checks by symptom

These are common checks for sidebars, not a full conformance evaluation. Follow each link for definitions and exceptions. Apply the project's target level and identify any additional recommendations.

| WCAG 2.2 | What to verify |
| --- | --- |
| [1.4.3 Contrast (Minimum), AA](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) | Measure actual text and background colors in each state, including badges. Minimum 4.5:1 for normal text and 3:1 for large text. Check exceptions such as logos, purely decorative text and inactive controls. |
| [1.4.11 Non-text Contrast, AA](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) | Check cues needed to identify controls and states, including meaningful icons and custom focus indicators, at 3:1 against adjacent colors. Exclude inactive controls, unmodified browser appearance and decorative dividers. |
| [1.4.13 Content on Hover or Focus, AA](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html) | For additional content shown and hidden by hover or focus, test moving onto hover content and keeping it visible until dismissal, loss of hover or focus, or invalidation. Allow dismissal without moving focus or pointer unless it reports an input error or obscures/replaces nothing. Exclude unmodified browser content. |
| [2.1.1 Keyboard, A](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html) | Complete the task with a keyboard without timed keystrokes. Check hover-only destinations and drag handles. A keyboard alternative can use a different control. The path-dependent exception rarely applies to navigation. |
| [2.1.2 No Keyboard Trap, A](https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html) | Enter and leave by keyboard. If exit requires an unusual method, provide instructions. A modal may contain focus while open if users can close it by keyboard. |
| [2.4.3 Focus Order, A](https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html) | Trace forward and reverse steps after expand, dismiss, selection or removal. Where sequence matters, preserve meaning and operability. A different visual order or focus destination alone is insufficient evidence. |
| [2.4.7 Focus Visible, AA](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html) | Verify a mode with a visible keyboard indicator, including on the current link, icon-only rows and the last scrolled item. The active page highlight alone cannot identify focus as it moves. |
| [2.4.11 Focus Not Obscured (Minimum), AA](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html) | Check whether authored headers, footers or panels completely hide a component when it receives keyboard focus. Account for user-opened or repositionable content per the criterion. Record partial obstruction separately. |
| [2.5.8 Target Size (Minimum), AA](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) | Measure the pointer hit area in CSS pixels. If either dimension is under 24, test whether a 24px diameter circle centered on the target bounds intersects any other target or another undersized target's circle. Also check equivalent, inline, user-agent and essential exceptions. A 44px design token is a separate choice. |
| [4.1.2 Name, Role, Value, A](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html) | Inspect computed names and roles, user-settable values and exposed state changes. Check collapsed controls, updated expansion and the removal of hidden duplicates. Prefer native HTML semantics. |

## Collect evidence

Use available checks in proportion to the task. Record the test environment and mark each relevant check as observed, inferred from code or untested.

1. **Keyboard.** Start outside the sidebar. Record the actual focus target before and after each key, including the next Tab after dismissal. Repeat through a portal, route change or breakpoint if relevant. Check keyboard focus and current selection independently.
2. **Accessibility tree.** Inspect the rendered navigation, button, link and dialog names and states before and after opening. Confirm a collapsed group exposes no hidden interactive children. Inspect the tree again when a transition ends.
3. **Assistive technology.** Where available, use a relevant pairing such as VoiceOver with Safari, NVDA with Firefox or TalkBack on Android. Locate the group, expand, select, dismiss and continue. Record what was announced and where reading focus landed. A tree snapshot cannot establish speech output.
4. **Display and touch.** Try zoom and larger text, forced colors where supported, reduced motion and direct touch without hover. Check clipping, focus visibility, reachable targets and a usable close action. Record emulation separately from real device tests.
5. **Automation.** If already available, run axe or the project's equivalent with the rail collapsed, submenu open and modal active. Record the scope, filters and findings. Add regression coverage for the original journey after approval. A clean scan or one passing route cannot certify WCAG conformance.

If a tool or device is unavailable, give a short manual check and leave the result unverified. Avoid installing audit dependencies during the read-only pass.
