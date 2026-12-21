# Interaction and state

## Separate committed value from transient interaction

Track independent facts in their proper owner so hovering, arrow navigation, or animation cleanup never corrupts the user's choice.

| Fact | Typical owner | Common mistake |
| --- | --- | --- |
| Committed value | Form or field controller | Hovering or pressing ArrowDown overwrites the saved value before confirmation |
| Highlighted candidate | Select primitive | Pressing `Escape` leaves the previewed option saved or wipes the checkmark |
| Open and presence state | Select primitive | A delayed close callback unmounts a freshly reopened popup |
| Validation and error state | Form or constraint validation | Error disappears only on submit instead of clearing on valid selection, or never focuses on error |
| List scroll position | Listbox scroll container | Reopening starts at row 1 instead of revealing the selected option, or scrolls the page |
| Visual transition | CSS or animation driver | Input, value commit, or focus restoration waits on an animation timer |

## Map every visual and interactive state

Verify each applicable state maps to a real source and stays distinguishable without color alone:

- **Trigger:** idle, hover, pressed, `focus-visible`, open, disabled, required/empty, invalid, loading.
- **Option row:** idle, hover, highlighted (active candidate), selected (committed checkmark or indicator), disabled, group label.

A checkmark (selected) can remain on the saved option while a different row is highlighted. Keep outlines visible, avoid layout shifts on state change, and gate hover visuals behind `@media (hover: hover) and (pointer: fine)` so touch devices do not stick in hover state.

## Keyboard navigation and focus models

Respect platform differences on native `<select>` controls rather than intercepting OS keys.

For custom controls, follow the established [WAI-ARIA APG combobox](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/) and [listbox](https://www.w3.org/WAI/ARIA/apg/patterns/listbox/) conventions:

| Control pattern | Expected keyboard behavior |
| --- | --- |
| Select-only combobox | `Tab` and `Shift+Tab` enter and leave without trapping. `Enter`, `Space`, `ArrowDown`, or `ArrowUp` opens the popup. `ArrowDown`/`ArrowUp` move highlight while skipping disabled rows. `Home`/`End` jump to first/last enabled option. Printable characters match prefixes. `Enter` or `Space` commits the highlighted option and closes. `Escape` closes without committing and keeps or restores focus on the trigger. |
| Editable combobox | Preserves standard text-input keys (`ArrowLeft`/`ArrowRight`, `Home`/`End` within text, Backspace, Delete, clipboard shortcuts) and IME composition (`event.isComposing`). Clarify whether `Enter` commits an active suggestion or submits the form when closed. |
| Multi-select | Toggles the active option (`Space` or `Enter`) without unexpectedly trapping focus; keeps removal chips and clear actions reachable by keyboard. |

### Verify the focus model

- **Virtual focus (`aria-activedescendant`):** DOM focus stays on the trigger/combobox while `aria-activedescendant` points to the unique `id` of a currently mounted, visible option inside the open listbox. Clear it when closed.
- **Moving focus:** DOM focus moves into the open listbox/options; verify traversal stays valid while open and reliably returns to the trigger on `Escape` or selection.
- **Never nest interactive controls** (buttons, links, checkboxes with separate tab stops) inside `role="option"`.
- **Use unique, stable IDs per instance** so two selects on the same page never collide on `aria-controls`, `aria-labelledby`, or option IDs.
- **Never trap `Tab`** inside a non-modal select popup: pressing `Tab` while open should dismiss the popup cleanly and land on the next focusable control (state clearly whether `Tab` cancels or commits, and keep it consistent).

## Pointer, touch, and input handoff

1. **Click on the arrow.** On a native `<select>` with a custom chevron, clicks on the SVG must pass through (`pointer-events: none`) to open the control.
2. **Hover vs commit.** Moving the pointer over rows highlights candidates only; committing happens on explicit click/tap (or `Enter`/`Space` by keyboard).
3. **Mouse-to-keyboard handoff.** Hover an option, then press `ArrowDown` or `End`. Keyboard navigation must immediately take over without a stationary pointer yanking the highlight back during scroll.
4. **Touch scrolling vs tapping.** On touch screens, scrolling a long popup list must not accidentally select the option where the finger started or lifted.
5. **Outside dismissal.** Clicking outside closes the popup without mutating the committed value. Re-clicking the trigger toggles cleanly without immediately reopening on pointer-up.

## Scrolling, positioning, and boundaries

Test the open popup under realistic layout constraints:

- **Viewport height cap.** Constrain popup `max-block-size` to available viewport space (including when the mobile on-screen keyboard shrinks the visual viewport) with `overflow-y: auto` and `overscroll-behavior: contain`.
- **Keep the active row visible.** On reopen and during `Arrow`/`Home`/`End`/typeahead navigation, scroll the active option into view within the listbox without unexpectedly scrolling the outer page. Check the first row, last row, and multi-line wrapped rows.
- **Edge flipping and overflow.** Test near the bottom and side edges of the viewport, after window resize, and in RTL. Flip placement above the trigger when space below is insufficient, and ensure the popup never causes horizontal page overflow.
- **Scroll containers and dialogs.** Test inside an `overflow: hidden` or scrollable card and inside a `<dialog>` / modal drawer. Ensure the popup portals or uses the top layer cleanly without being clipped, trapped behind a backdrop, or fighting the modal's focus trap.
