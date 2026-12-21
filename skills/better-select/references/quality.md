# Visual quality and verification

## Establish the project's visual baseline

Compare the select directly against neighboring text inputs, buttons, and form labels at every size the product supports (compact, regular, large). Check:

- Control height, baseline alignment of value text, font metrics, line height, border width/color, corner radius, shadow/elevation, and focus ring style and offset.
- Spacing between `<label>`, field box, helper/error text, and adjacent actions (such as Reset or Submit).
- Consistency across themes, densities, and responsive breakpoints.

Use the project's existing tokens and component primitives. Replace vague critiques ("looks cramped") with concrete measurements ("chevron sits 0 px from the right border while sibling inputs use a 12 px inset and 8 px icon gap"). Avoid unsolicited redesigns.

## Inspect closed-field geometry and chevron clearance

Cramped arrows and colliding long labels are the most frequent defects in AI-generated selects. Measure both gaps separately:

1. **Inside border inset.** Measure from the **inside edge of the border** (`rect.right - borderRightWidth` in LTR, or `rect.left + borderLeftWidth` in RTL) to the icon bounding box. Account for border width, SVG `viewBox` internal whitespace, and the icon's positioning ancestor.
2. **Text-to-icon gap.** Separately measure from the end of the text content area to the inner edge of the icon box. Moving an icon inward without increasing `padding-inline-end` can push the icon straight onto the text.
3. **Overlay icon rule (native `<select>` or absolute icon):**
   - Derive icon offset and text padding from the same tokens:
     - `padding-inline-end: calc(var(--inset) + var(--icon) + var(--gap))` (plus any clear button width and its gap).
     - Example: `12 px` inset + `16 px` icon + `8 px` text gap = `36 px` reserved end padding (sample dimensions; adapt to the project's tokens).
   - Use logical CSS properties (`padding-inline`, `inset-inline-end`, `margin-inline-end`) so RTL layouts mirror automatically.
   - Ensure exactly one visible arrow (`appearance: none`), a positioned wrapper, `aria-hidden="true"`, and `pointer-events: none` on the decorative SVG.
   - Verify `document.elementFromPoint(iconCenterX, iconCenterY)` resolves to the `<select>` itself.
   - Restore `appearance: auto` and hide the decorative SVG under `@media (forced-colors: active)`.
4. **Flex or grid custom trigger rule:**
   - Give the value container `min-inline-size: 0` with `overflow: hidden; text-overflow: ellipsis; white-space: nowrap` (or clean wrapping if multi-line triggers are intended).
   - Keep the chevron non-shrinking (`flex-shrink: 0`) with an explicit `gap` between text and icon.
5. **Discoverable full text.** Inspect the longest translated option in a narrow container (240–360 px), at 200% zoom, and in RTL. When the closed trigger truncates a very long label, allow wrapping inside the open listbox or provide a readable detail cue so the full label stays accessible.

## Verification matrix

Pick the exercises that match the task and could fail before the fix. Record which checks actually ran and which remain manual. For accessibility evidence, follow the [evidence procedure](accessibility.md#collect-evidence).

| Exercise | Observable outcome |
| --- | --- |
| Click directly on the center of the chevron | Hit test reaches the field (`elementFromPoint`) and opens the picker on the first click |
| Choose the longest label at 320–360 px and 200% zoom | Measured inside inset matches token; text stays clear of the icon with zero overlap and zero horizontal page overflow |
| Switch document direction to `dir="rtl"` | Chevron moves to the inline-end (left) side with matching inset and text padding |
| Highlight a different option by hover or keyboard, then press `Escape` | Popup closes, focus stays on or returns to trigger, and `new FormData(form).getAll(name)` remains unchanged |
| Navigate past a disabled option, press `End`, then `Enter` | Disabled option is skipped and cannot commit; list scrolls to the last option; `FormData` updates to one stable value |
| Open the list and press `Tab` (non-modal select) | Popup closes cleanly and focus advances to the next focusable control with a visible focus ring |
| Submit empty required field, select valid option, submit, then click Reset | Empty submit is blocked and focuses the field; valid submit sends one value; Reset restores the initial state |
| Open popup, close at ~35% entry, then reopen rapidly | Only one listbox exists, last intent wins, panel reverses without jumping, and outgoing layer never blocks clicks |
| Hover an option with mouse, then press `ArrowDown` or `End` | Keyboard highlight takes over cleanly without the stationary cursor stealing highlight back |
| Open long list on touch viewport, scroll to end, tap last row | Vertical scroll does not prematurely commit; tap selects the row and shows the selected indicator on reopen |
| Enable `forced-colors: active` and `prefers-reduced-motion: reduce` | Native arrow or high-contrast borders/checkmarks stay visible; transitions drop to `0 ms` without breaking close or focus |
| Open inside a scrolled container, a `<dialog>`, and near the bottom viewport edge | Popup is not clipped by ancestors, flips cleanly when space below is tight, and keeps the active row in view |

Use the project's existing test runner for regression tests. Report observed results, code inferences, and untested platforms honestly.
