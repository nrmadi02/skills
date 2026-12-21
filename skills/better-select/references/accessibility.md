# Accessibility evidence and web standards

Start with one field and the [interaction model](interaction.md) it actually uses. Record the browser, OS, viewport width, input method, and whether the control is native HTML or a custom widget.

## Decide what supports the finding

- **Web requirement.** Cite the relevant [WCAG 2.2 criterion](https://www.w3.org/TR/WCAG22/) or [WAI-ARIA specification](https://www.w3.org/TR/wai-aria-1.2/). Check applicability, conformance level, and exceptions before calling a failure. If evidence is incomplete, describe the risk and the missing check.
- **Pattern guidance.** The [WAI-ARIA Authoring Practices Guide (APG)](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/examples/combobox-select-only/) documents interaction conventions for custom comboboxes and listboxes. A minor shortcut difference alone does not establish a WCAG failure if the field remains operable and predictable.
- **Product choice.** Separate design preferences (such as a `12 px` chevron inset, a `44 px` touch target on desktop, or a specific popup easing curve) from standards failures.

## Web checks by symptom

These are high-signal checks for select controls, not a full site conformance audit. Follow each link for normative definitions and exceptions.

| WCAG 2.2 | What to verify on a select |
| --- | --- |
| [1.3.1 Info and Relationships, A](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html) | Associate a real `<label for>` or `aria-labelledby`, option groups (`<optgroup>` or `role="group"`), helper text, and error messages (`aria-describedby`). A placeholder alone is not a label. |
| [1.4.3 Contrast (Minimum), AA](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) | Measure actual text vs background contrast across idle, hover, highlighted, selected, and error states (4.5:1 normal text, 3:1 large text). Check exceptions for inactive/disabled controls. |
| [1.4.10 Reflow, AA](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) | Test at 320 CSS px width (or 400% zoom at 1280 px): no horizontal page scroll, readable trigger value, and usable popup list. |
| [1.4.11 Non-text Contrast, AA](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) | Check 3:1 contrast for boundaries, chevrons, checkmarks, and custom focus indicators needed to identify the control or state. Exclude inactive controls and unmodified user-agent appearance. |
| [2.1.1 Keyboard, A](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html) | Open, browse, cancel, select, and submit/reset by keyboard without timed keystrokes. |
| [2.1.2 No Keyboard Trap, A](https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html) | `Tab` and `Shift+Tab` exit a non-modal select cleanly; `Escape` dismisses an open list. |
| [2.4.3 Focus Order, A](https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html) | Preserve logical focus order when opening portaled lists, dismissing with `Escape`, confirming with `Enter`, or tabbing onward. |
| [2.4.7 Focus Visible, AA](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html) | Confirm a clear visible focus indicator on the trigger and on the active option during keyboard use. |
| [2.4.11 Focus Not Obscured (Minimum), AA](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html) | Ensure sticky headers, footers, or an open popup do not completely hide the focused trigger or the next focused control. Record partial obstruction separately. |
| [2.5.8 Target Size (Minimum), AA](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) | Check trigger, option rows, and any clear button meet at least 24×24 CSS px (or spacing/exception rules). Verify a decorative arrow does not create a dead click zone over part of the trigger. |
| [3.3.1 Error Identification, A](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html) | Identify invalid or missing required selections in text and programmatically (`aria-invalid`), not by border color alone. Explain how to recover. |
| [3.3.2 Labels or Instructions, A](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html) | Provide persistent visible labels and clear required/format cues that do not disappear once a value is chosen. |
| [4.1.2 Name, Role, Value, A](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html) | Inspect computed accessible name, role (`combobox`, `listbox`, `option`), current value, `aria-expanded`, `aria-selected`, `aria-disabled`, and `aria-required`. Prefer native `<select>` semantics where they fit. |

## Forced colors and high contrast

Test `@media (forced-colors: active)` (Windows High Contrast or browser emulation):

- **Native `<select>` with custom chevron:** restore `appearance: auto`, reset extra icon padding if needed, and hide the decorative SVG (`display: none`) so the system arrow renders cleanly.
- **Custom select:** use real borders or transparent borders that become visible in forced colors, `currentColor` for chevrons and checkmarks, and distinct focus/selection outlines (`Highlight` / `CanvasText`) rather than background-fill-only cues.

## Collect evidence

Record the test environment and mark every check as **observed**, **inferred from code**, or **untested**.

1. **Keyboard.** Start on the control before the select. Tab in, open, move across a disabled option, press `End`, cancel with `Escape` and verify focus plus `FormData`; reopen, commit with `Enter`, then `Tab` to the next control.
2. **Accessibility tree.** Inspect closed, open, highlighted, selected, disabled, and invalid states. Verify hidden/closed popups expose no stray interactive options and `aria-activedescendant` points to a real mounted option when open.
3. **Assistive technology.** Where available, test a real pairing (VoiceOver + Safari, NVDA + Firefox, TalkBack + Chrome). Listen for field label, current value, expanded/collapsed announcement, highlighted option, position/count, disabled state, error text, and result after `Escape`. A DOM or accessibility-tree snapshot cannot prove speech output.
4. **Display and touch.** Test 200% zoom, 320–360 px viewport, forced colors, reduced motion, and touch scrolling/tapping without hover. Distinguish browser emulation from real hardware.
5. **Automation.** Run axe or the project's accessibility check on both the closed state and the settled open state (avoid measuring contrast mid-fade when opacity is transitioning). Never claim full WCAG conformance from automated scans or code inspection alone.

Avoid installing audit packages during a read-only audit pass.
